# Plan: aislar el acceso privilegiado del monitor (`monitor-aislamiento`)

Objetivo: el servicio `web` (expuesto en Tailscale) no debe tener acceso ni al API de Docker ni al sistema de
archivos del host. Todo lo privilegiado (SMART, Docker, uso de disco) lo recolecta el servicio `smart`, que no tiene
red, y lo deja en JSON en el volumen compartido. Se elimina `dockerproxy`.

## Diagnóstico

Hallazgos de la revisión automática de seguridad sobre `docker-compose.yml` (commit b73a4e3, vigente en HEAD):

1. `dockerproxy` (tecnativa 0.3.0, `CONTAINERS=1`) publica `127.0.0.1:23750`. `CONTAINERS=1` también deja pasar
   `GET /containers/{id}/json` (inspect), que devuelve las variables de entorno de cada contenedor, con sus
   secretos. Cualquier proceso local de cualquier usuario (p. ej. la cuenta `ollama`, si la comprometen) podría
   leer los secretos de los 55 contenedores. El proxy no permite filtrar por subruta.
2. `web` monta `/:/host/root:ro,rslave` y `/proc:/host/proc:ro`: un RCE en el proceso expuesto a la red leería
   todo archivo del host con permisos de lectura para todos.

Código actual:
- `app/main.py:42` `DOCKER_API`; `app/main.py:224-254` `_docker_json`, `_docker_stats`, `_collect_docker` (HTTP al proxy,
  `ThreadPoolExecutor(16)`); `app/main.py:306-315` `_docker_loop` (hilo cada 10 s, `_docker_cache`).
- `app/main.py:44-45,181-190` `HOST_ROOT`, `DISK_PATHS`, `_collect_disks` (usa `/host/root`).
- `app/main.py:97` `_read_smart()` lee `SMART_FILE`.
- `app/smart.py:83` `write_snapshot(snapshot, path)` (escritura atómica 0644), `app/smart.py:101` `run_forever` (SMART cada 60 s).
- `docker-compose.yml`: servicios `web`, `smart`, `dockerproxy`; bloque `networks.default` con subred `10.255.0.0/24`
  (solo existía por `dockerproxy`).

Un socket Unix montado funciona en un contenedor con `network_mode: none` (no depende del netns). `smart` corre
como root (uid 0, dueño de `/var/run/docker.sock`), así que no necesita `CAP_DAC_OVERRIDE`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es mover la recolección privilegiada a un proceso sin red y
  compartir archivos; la inyección de la función `get_json` para tests es un parámetro, no un patrón.

## Tarea 1: cliente Docker por socket Unix con lista blanca de rutas (`app/dockerapi.py`)

Archivos: `app/dockerapi.py`, `tests/test_dockerapi.py`.

Contratos:
- `ALLOWED_PATH = re.compile(r"^/containers/json$|^/containers/[0-9a-f]{12,64}/stats\?stream=false$")`.
- `class UnixDockerClient:` `__init__(self, socket_path: str = "/var/run/docker.sock", timeout: float = 8.0)`;
  `get_json(self, path: str)` — si `path` no calza `ALLOWED_PATH` → `ValueError` ANTES de abrir el socket.
  Implementación con `http.client.HTTPConnection` sobrescribiendo `connect()` para usar `socket.AF_UNIX`
  (`settimeout(timeout)`), petición `GET` con `Host: docker`, status != 200 → `OSError(f"docker {status}")`,
  cuerpo → `json.loads`. Cerrar la conexión siempre.
- `summarize_containers(get_json, max_workers: int = 16) -> dict` — mueve aquí la lógica de
  `app/main.py:230-254`: lista `/containers/json`, en `ThreadPoolExecutor(max_workers)` pide
  `/containers/{Id}/stats?stream=false` por contenedor y arma
  `{"name","state","status","cpu","mem","mem_limit"}` (+ `"error": type(e).__name__` si falló ese contenedor, con
  cpu 0.0, mem 0, mem_limit 0), usando `collect.docker_cpu_pct` y `collect.docker_mem`. Ordena por `cpu` desc.
  Devuelve `{"containers": [...], "updated": time.time()}`. Si falla el listado: `{"containers": [], "error": type(e).__name__, "updated": time.time()}`.
  Nunca devuelve campos del inspect ni variables de entorno.

Test completo, escribir primero (`tests/test_dockerapi.py`):
```python
import pytest

from app.dockerapi import UnixDockerClient, summarize_containers

A, B, C = "a" * 12, "b" * 12, "c" * 12


def _stats(total, mem, extra=None):
    s = {"cpu_stats": {"cpu_usage": {"total_usage": total}, "system_cpu_usage": 20_000, "online_cpus": 4},
         "precpu_stats": {"cpu_usage": {"total_usage": 1_000}, "system_cpu_usage": 10_000},
         "memory_stats": {"usage": mem, "limit": 4_000}}
    if extra:
        s["memory_stats"]["stats"] = extra
    return s


def test_summarize_ordena_por_cpu_y_tolera_fallo_por_contenedor():
    listing = [{"Id": B, "Names": ["/web"], "State": "running", "Status": "Up 2h"},
               {"Id": A, "Names": ["/ci-1"], "State": "running", "Status": "Up 1h"},
               {"Id": C, "Names": ["/roto"], "State": "running", "Status": "Up"}]
    stats = {A: _stats(2_000, 1_000, {"inactive_file": 200}), B: _stats(1_500, 500)}

    def get_json(path):
        if path == "/containers/json":
            return listing
        assert path.endswith("/stats?stream=false")
        cid = path.split("/")[2]
        if cid not in stats:
            raise OSError("boom")
        return stats[cid]

    r = summarize_containers(get_json)
    assert [c["name"] for c in r["containers"]] == ["ci-1", "web", "roto"]
    assert r["containers"][0]["cpu"] == 40.0 and r["containers"][0]["mem"] == 800
    assert r["containers"][2]["cpu"] == 0.0 and r["containers"][2]["error"] == "OSError"
    assert "updated" in r and "error" not in r


def test_summarize_listado_falla():
    def get_json(path):
        raise OSError("sin socket")

    r = summarize_containers(get_json)
    assert r["containers"] == [] and r["error"] == "OSError"


@pytest.mark.parametrize("path", ["/containers/" + A + "/json", "/containers/../exec", "/images/json",
                                  "/containers/" + A + "/stats", "/containers/json?all=1"])
def test_cliente_rechaza_rutas_fuera_de_lista_blanca(path):
    with pytest.raises(ValueError):
        UnixDockerClient("/no/existe.sock").get_json(path)


def test_cliente_socket_inexistente_da_oserror():
    with pytest.raises(OSError):
        UnixDockerClient("/no/existe.sock", timeout=0.5).get_json("/containers/json")
```

Verificación:
```
docker run --rm -v "$PWD":/srv -w /srv python:3.11-slim sh -c "pip install -q --root-user-action=ignore -r requirements.txt -r requirements-dev.txt && PYTHONDONTWRITEBYTECODE=1 python -m pytest -q -p no:cacheprovider tests/test_dockerapi.py"
```
Salida esperada: `8 passed`.

## Tarea 2: `smart` recolecta Docker y discos; `web` solo lee archivos

Archivos: `app/smart.py`, `app/main.py`, `tests/test_aislamiento.py`.

`app/smart.py`:
- Nuevas variables: `DOCKER_FILE` (`/shared/docker.json`), `DISKS_FILE` (`/shared/disks.json`),
  `DOCKER_SOCKET` (`/var/run/docker.sock`), `HOST_ROOT` (`/host/root`), `DISK_PATHS` (`/,/boot/efi`),
  `FAST_INTERVAL_SEC` (10).
- `collect_disks(paths: list[str], host_root: str) -> list[dict]` — misma salida que `app/main.py:181-190` hoy
  (`path,total,used,free,percent` o `error: "sin datos"`); devuelve la lista. El envoltorio
  `{"disks": [...], "updated": ...}` lo pone el bucle.
- `run_forever()`: un solo bucle cada `FAST_INTERVAL_SEC`: escribe `DOCKER_FILE` con
  `summarize_containers(UnixDockerClient(DOCKER_SOCKET).get_json)` y `DISKS_FILE` con
  `{"disks": collect_disks(...), "updated": time.time()}`; SMART se refresca cuando pasaron ≥ `SMART_INTERVAL_SEC`
  desde el último. Cada bloque en su propio `try/except` (un fallo de Docker no impide SMART ni discos). Escribe con
  `write_snapshot(..., path)`.

`app/main.py`:
- Eliminar `DOCKER_API`, `HOST_ROOT`, `DISK_PATHS`, `_docker_json`, `_docker_stats`, `_collect_docker`,
  `_docker_loop`, `_docker_cache`/`_docker_lock` y el hilo de Docker, y `_collect_disks`. Sin import de
  `ThreadPoolExecutor` si queda sin uso.
- Nueva `_read_shared(path: str, max_age: float) -> dict`: lee JSON; si no existe o es inválido →
  `{"error": "sin datos"}`; si `time.time() - data.get("updated", 0) > max_age` → el dict con
  `"error": "dato desactualizado"` añadido. Nuevas variables `DOCKER_FILE` (`/shared/docker.json`) y `DISKS_FILE`
  (`/shared/disks.json`).
- En `_collect_fast`: `docker = _read_shared(DOCKER_FILE, 60)`, `disks = _read_shared(DISKS_FILE, 60).get("disks", [])`.
  El payload de `/api/metrics` conserva las mismas claves (`docker` = `{"containers": [...]}` o con `error`;
  `disks_usage` = lista). El dashboard no cambia.

Test completo (`tests/test_aislamiento.py`):
```python
import json
import os
import time

os.environ["XM_DISABLE_COLLECTOR"] = "1"
os.environ.setdefault("TAILSCALE_BIND_IP", "100.88.136.51")

from app import main, smart  # noqa: E402


def test_web_no_habla_con_docker():
    assert not hasattr(main, "DOCKER_API")
    assert not hasattr(main, "_docker_json")
    assert not hasattr(main, "HOST_ROOT")


def test_read_shared(tmp_path):
    p = tmp_path / "d.json"
    assert main._read_shared(str(p), 60) == {"error": "sin datos"}
    p.write_text("{no json")
    assert main._read_shared(str(p), 60) == {"error": "sin datos"}
    data = {"updated": time.time(), "containers": [{"name": "x"}]}
    p.write_text(json.dumps(data))
    assert main._read_shared(str(p), 60) == data
    p.write_text(json.dumps({"updated": time.time() - 120, "containers": []}))
    assert main._read_shared(str(p), 60)["error"] == "dato desactualizado"


def test_collect_disks(tmp_path):
    r = smart.collect_disks(["/", "/no-existe-xm"], str(tmp_path))
    assert r[0]["path"] == "/" and r[0]["total"] > 0 and r[0]["percent"] is not None
    assert r[1]["path"] == "/no-existe-xm" and r[1]["error"] == "sin datos"
```

Verificación: comando de la tarea 1 con `tests` completo. Salida esperada: `29 passed` (18 previos + 8 + 3).

## Tarea 3: compose sin proxy ni montajes del host en `web`, y redespliegue

Archivos: `docker-compose.yml`, `README.md`.

Cambios exactos en `docker-compose.yml`:
- `web`: quitar `depends_on: [dockerproxy, smart]` → `depends_on: [smart]`; quitar de `environment`
  `DOCKER_API` y `HOST_ROOT`; quitar los volúmenes `/proc:/host/proc:ro` y `/:/host/root:ro,rslave`. Quedan
  `/sys:/sys:ro` y `smart:/shared:ro`.
- `smart`: agregar volúmenes `/var/run/docker.sock:/var/run/docker.sock:ro` y `/:/host/root:ro,rslave`;
  agregar a `environment` `DISK_PATHS: /,/boot/efi`, `HOST_ROOT: /host/root`, `FAST_INTERVAL_SEC: "10"`.
  Sigue con `network_mode: none`.
- Eliminar el servicio `dockerproxy` y el bloque `networks:` (ya no hay red de proyecto).
- `README.md`: actualizar la sección de seguridad (dos servicios; por qué `web` no ve Docker ni `/`).

Verificación (cada una con `verificar.sh 3 '<cmd>'`):
1. `docker compose config -q && echo compose-ok` → `compose-ok`.
2. `docker compose up -d --build --remove-orphans && sleep 20 && docker compose ps --format '{{.Service}} {{.State}}'`
   → `smart running` y `web running`, sin `dockerproxy`.
3. `ss -ltn | grep -c ':23750 ' || true` → `0`.
4. `docker inspect xeon-monitor-web-1 --format '{{range .Mounts}}{{.Source}}->{{.Destination}} {{end}}' | grep -cE 'docker.sock|->/host/root' || true` → `0`.
5. `curl -s --max-time 5 http://100.88.136.51:8095/api/metrics | python3 -c 'import json,sys;j=json.load(sys.stdin);assert len(j["cpu_temps"])==2;assert j["docker"].get("containers") and "error" not in j["docker"],j["docker"];assert j["disks_usage"] and j["disks_usage"][0]["total"]>0,j["disks_usage"];assert any(d.get("temp") for d in j["smart"]["disks"]);print("metrics-ok")'`
   → `metrics-ok`.
6. `ss -ltn | grep ':8095 '` → solo `100.88.136.51:8095`.
7. `docker compose logs --no-color | grep -ciE 'bot[0-9]+:|traceback' || true` → `0`.

## Final

`verificar.sh final`: suite completa, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Cambiar el dashboard, los umbrales o las alertas.
- Quitar `pid: host` de `web` (lo exige el top de procesos pedido por César; los procesos de otros uid no exponen
  `environ` sin `CAP_SYS_PTRACE`, que `web` no tiene).
- Push (repo sin remoto).

PLAN_LISTO
