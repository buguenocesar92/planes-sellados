# Plan: plane-scrum-bridge — puente de Ops y CVE municipales hacia Plane CE MUNICIPAL (Xeon)

Entidad: **Municipalidad de Graneros (muni)**, y solo esa. Repo: ai-core. Worktree
`/home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge`, rama `feature/plane-scrum-bridge` (base `935ff86`).
Slug `plane-scrum-bridge`. Python 3.12, solo stdlib más lo que ai-core ya trae; **cero dependencias nuevas**.

Tests desde el worktree (comprobado: `conftest.py` mete la raíz del worktree en `sys.path` y pytest mete `tests/`,
así `from fakes import …` ya funciona hoy; no hace falta `PYTHONPATH`):
`cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q <tests>`
Línea base medida el 2026-11-26: **569 passed** en la suite completa; `ruff check .` → `All checks passed!`.
Los tests de este plan se validaron por el arquitecto contra un prototipo desechable fuera del repo (scratch): los 75
pasan y la suite completa da 644 passed; `ruff check` de los tests embebidos, limpio. El prototipo NO se entrega:
el constructor implementa desde los contratos.

## Diagnóstico

Fuentes de eventos (todas locales y de la entidad muni):

- **Incidentes de Ops.** `muni_ops_watcher.py:322` fija `destino = informes_root() / "muni" / "ops"` y
  `muni_ops_watcher.py:382-383` escribe el estado en `muni_ops_<AAAA-MM-DD>.json` (se sobrescribe en cada corrida,
  cron `*/30`, `install_xeon.py:25`). Forma: `{"timestamp", "entity": "muni", "status": OK|ALERT|ERROR, "summary",
  "details": {"docker": {"issues": ["<servicio>: <motivo>"], "errors": [...], "severity": {servicio: "critica"|"alta"}},
  "endpoints": {...}, "self_healing": [{"container","action","success","reason"}], "diagnostics": {...}}}`.
  Severidad: `muni_ops_watcher.py:104-110` (`critica` si `active_prod`, `alta` si no); se calcula en `:342`.
  El sanado arranca en `:347` (`_sanar` → `muni_healer.sanar`, acciones en `muni_healer.py:130-131`; las que tocan
  Docker son `start|restart|network_connect`, igual que el filtro de `muni_ops_watcher.py:356-359`).
  Los logs de diagnóstico ya pasan por `redactar` en `:349` y todo `details` por `redactar_datos` en `:375`.
- **Ojo (riesgo, otro carril):** el cron instala el watcher con `--sin-auto-heal` (`install_xeon.py:82-83`), así que
  hoy `self_healing` solo trae `diagnostico_solo` y la transición a *In Progress* no ocurrirá hasta que el carril
  `ai-core-watcher-autoheal` quite ese flag (decisión de César: auto-heal activado). Este plan no toca el watcher.
- **CVE muni.** `cve_estado.py:47-49` guarda en `state_dir("muni")/cve_vistos.json`; `cve_watcher.py:1351-1353`
  marca cada advisory nuevo con `{"advisory","paquete","severidad","origen","fecha"}`, clave
  `repo|paquete[@versión]|advisory` (`cve_estado.py:34-36`). Hoy hay **653** claves en el archivo real: la primera
  corrida del puente debe tomarlas como **línea base** y no crear 653 tickets.
- **PR del auto-remediador.** `~/.local/state/ci-xeon/cve-autofix.json` → `remediados[
  "repo|develop|eco|paquete|advisory"] = {"pr_numero","pr_url","rama",...}` (leído en el archivo real; PR con
  etiqueta `security` hacia `develop`, skill `cve-auto-fix` paso 4).
- **Merge.** `~/.local/state/ai-core/muni/cve-merge-gate/merges.jsonl` = `state_dir("muni")/"cve-merge-gate"/
  "merges.jsonl"`. **Aún no existe ni hay plan que fije su formato** (otro carril). Se lee tolerante (una línea JSON
  por merge con `repo` y `pr`/`pr_numero`/`numero`); si no está, respaldo con
  `gh pr view N -R muni-graneros/<repo> --json state,baseRefName,mergedAt,statusCheckRollup` con
  `GH_TOKEN="$(gh auth token --user muni-graneros)"` (nunca `gh auth switch`). Error o vacío de `gh` = no fusionado
  (falso verde conocido: 403 vacía salidas).

Piezas reutilizables:

- Separación de entidades: `entidades.py:37-42` (`state_dir`) y `:45-48` (`validar_entidad`).
- Escritura atómica: `daemon_common.py:40-54` (`escribir_atomico`, `guardar_json`); `informes_root` en `:32-33`.
- Redacción: `muni_redaccion.py:62-77` (`redactar`).
- Candado: `muni_healer.py:186-194` (`con_candado`, flock no bloqueante; `None` si ocupado).
- Telegram muni: `telegram_bot.py:61-71` (`cargar_credenciales`, muni nunca cae al chat genérico) y `:81-100`
  (`send_message`, `parse_mode="HTML"`). `muni_notifier.py:15-27` falla cerrado si muni y personal comparten chat:
  el puente replica esa comprobación para el chat.
- Sin redirecciones: patrón `muni_ops_watcher.py:206-208` (`redirect_request` devuelve `None`).
- Fakes y aislamiento de tests: `tests/conftest.py:19-60` (HOME falso, `AI_CORE_*` a tmp, `subprocess.run` y
  `urllib.request.urlopen` prohibidos) y `tests/fakes.py`.
- Instalador versionado de schedules del Xeon: `install_xeon.py:20-29` (`JOBS`) y `:33-96` (`construir_cron`,
  bloque `# >>> ai-core xeon daemons`); test existente `tests/test_xeon_daemons.py:239-251`.

Diseño reutilizado de la rama local `feature/claude-plane-radar` (commit `a4e13e4`, `plane_radar.py`, Plane
PERSONAL, **no se fusiona ni se importa**): token leído con `fstat` sobre el descriptor abierto y 0600
(`plane_radar.py:113-124`), rechazo de token con caracteres no imprimibles antes de ponerlo en una cabecera,
verificación de proyecto antes de escribir (`:184-197`), `external_id`+`external_source` y tope de peticiones por
corrida (`:200-218`, tope 40 con límite 60/min). Lo que NO se reutiliza: su cola de "crear y olvidar" (aquí hay
transiciones, así que el estado durable es un **mapa** `external_id → work item` con estado), y su host fijo en código
(aquí el host viene del archivo 0600 y se valida contra una lista cerrada).

Alineación con el despliegue (`/home/cesar/Dev/muni/plane-graneros/.superpowers/minimax/plane-graneros/plan.md`):
Plane CE **v1.5.1**, URL `http://100.88.136.51:8290` (bind solo a la IP Tailscale del Xeon, `:51`, `:289`, `:620`),
`API_KEY_RATE_LIMIT: 60/minute` (`:127`), workspace fijo `graneros` creado en la UI, proyectos nombre/identificador
`MUNI-OPS`/`MUNIOPS` y `MUNI-SEC`/`MUNISEC` (el identificador no admite guion, `:63-64`), estados
Backlog/Todo/In Progress/In Review/Done, etiquetas `SLA-BREACH`, `cve`, `incidente` sembradas (`:770-775`), lista
de hosts permitidos `{"100.88.136.51","127.0.0.1","localhost","xeon-x99.tail864b6d.ts.net"}` (`:769`). El seed usa
su propia clave en `~/.config/plane-graneros/api.key`; **el puente usa `~/.config/ai-core/plane-muni.env` (0600)**,
con una API key propia del bot (César la genera en la UI de Plane para un usuario de servicio):

```
PLANE_MUNI_URL=http://100.88.136.51:8290
PLANE_MUNI_API_KEY=<api key de Plane, generada en la UI; nunca en el repo>
PLANE_MUNI_WORKSPACE=graneros
```

Los proyectos se resuelven por identificador (`MUNIOPS`, `MUNISEC`) dentro del workspace `graneros` y se verifica
también el nombre: no hace falta copiar UUIDs al archivo.

API REST de Plane verificada en la documentación oficial (developers.plane.so, 2026-11-26): base `/api/v1`,
cabecera `X-API-Key`, 60 req/min; `GET /api/v1/workspaces/{slug}/projects/`;
`GET …/projects/{id}/states/` (`group` ∈ backlog|unstarted|started|completed|cancelled);
`GET|POST …/projects/{id}/labels/` (`name`, `color`); `POST …/projects/{id}/work-items/` (`name`,
`description_html`, `state`, `priority` ∈ urgent|high|medium|low|none, `target_date` `AAAA-MM-DD`, `labels`,
`external_id`, `external_source`); `GET …/work-items/?external_id=&external_source=` (filtro documentado);
`GET|PATCH …/work-items/{id}/`; `POST …/work-items/{id}/comments/` (`comment_html`, admite `external_id` y
`external_source`); `POST …/work-items/{id}/links/` (`url`, `title`). Las rutas `/issues/` del encargo son las
antiguas: la doc vigente solo publica `/work-items/`, y es lo que se usa. **No confirmado en la doc:** respuesta
ante `external_id` duplicado (se trata 409 como "ya existe" y se re-busca), flujo de adjuntos binarios (página 404)
y URL web del ticket (se usa `/{ws}/projects/{pid}/issues/{id}/`, solo para el enlace de Telegram).

**Por qué polling y no FastAPI/webhooks.** Todas las fuentes son archivos locales del Xeon (JSON del watcher, estado
del CVE watcher, estado del auto-remediador, recibos del merge gate) y `gh`; no hay ningún emisor externo que
necesite empujar eventos. Un receptor de webhooks obligaría a abrir un puerto HTTP en el Xeon (hoy sin Caddy, acceso
solo por Tailscale), a autenticar y validar cuerpos entrantes (superficie de SSRF/inyección nueva), y a mantener un
servicio residente en un host con la RAM justa (zram con 11 GB usados). Un cron `*/10` con `flock` no expone nada,
reintenta solo por diseño (el mapa durable es idempotente) y su latencia (≤10 min) es irrelevante frente a SLAs de
4 h a 7 días. Plane tampoco necesita llamarnos: el puente solo escribe.

**Captura PNG:** fuera de alcance (ver abajo): los adjuntos binarios de Plane no están confirmados en la doc y su
subida presignada apunta a otro host (MinIO), lo que rompe "host fijo"; además Playwright no está en las
dependencias. La evidencia va como **comentario** redactado (logs, inspect resumido, CPU/RAM) y el PR como
**enlace** del work item: esos son los "adjuntos" del test de ciclo completo.

## Patrones de diseño (Refactoring Guru)

**No.** Un solo cliente HTTP y dos fuentes de eventos con transiciones distintas; no hay ≥3 variantes ni acoplamiento
probado que justifique un patrón: funciones y una clase de cliente bastan.

## Reglas transversales para el constructor

- No edites nada fuera de los archivos de cada tarea. No toques `muni_ops_watcher.py`, `cve_watcher.py`,
  `muni_healer.py`, `muni_redaccion.py`, `telegram_bot.py` ni `tests/conftest.py`.
- Ningún secreto en código, tests ni logs: el token solo vive en `ConfigPlane.token` (con `repr=False`) y en la
  cabecera; las excepciones llevan códigos HTTP o nombres de tipo, nunca el token, la URL completa con query, ni el
  texto de una excepción de red (puede arrastrar datos). Re-lanzar con `from None`.
- Commit local por tarea: `git commit --only -- <rutas de la tarea>`, mensaje en español con el porqué, **sin**
  líneas `Co-Authored-By` ni atribución a IA. Sin push.
- `ruff check` limpio en cada archivo nuevo (line-length 120, reglas `E,F,W,I,B,UP,S,BLE`; `urlopen`/`Request`
  con `# noqa: S310` y comentario de por qué el host es fijo).

## Tarea 1 — Fake de Plane y configuración municipal que falla cerrado (`plane_muni.cargar_config`)

**Archivos:** `tests/fake_plane.py` (nuevo, compartido por las tareas 1-6), `plane_muni.py` (nuevo),
`tests/test_plane_muni_config.py` (nuevo).

**Contrato (`plane_muni.py`, parte 1):**

```python
ENTIDAD = "muni"
WORKSPACE = "graneros"
HOSTS_PERMITIDOS = frozenset({"100.88.136.51", "127.0.0.1", "localhost", "xeon-x99.tail864b6d.ts.net"})
ORIGEN = "ai-core-muni"          # external_source de todo lo que crea el puente
PROYECTOS = {"ops": ("MUNI-OPS", "MUNIOPS"), "sec": ("MUNI-SEC", "MUNISEC")}   # (name, identifier)
ESTADOS = ("Backlog", "Todo", "In Progress", "In Review", "Done")
TIEMPO_MAXIMO = 15
REINTENTOS = 3
TOPE_PETICIONES = 40
RESPUESTA_MAXIMA = 1024 * 1024
PATRON_TOKEN = re.compile(r"[\x21-\x7e]{16,256}")

class ErrorPlane(Exception): ...
class DestinoNoMunicipal(ErrorPlane): ...      # NO hereda de ValueError

@dataclass(frozen=True)
class ConfigPlane:
    base_url: str                               # esquema://host[:puerto], sin barra final
    token: str = field(repr=False)
    workspace: str = WORKSPACE

def ruta_env() -> Path        # AI_CORE_PLANE_MUNI_ENV o ~/.config/ai-core/plane-muni.env (Path.home() en tiempo de llamada)
def cargar_config(entidad: str, ruta: Path | None = None) -> ConfigPlane
```

Reglas de `cargar_config`, en este orden:
1. `validar_entidad(entidad)` (ValueError para desconocidas); si `entidad != "muni"` → `DestinoNoMunicipal`
   **antes de abrir ningún archivo**.
2. Abrir con `Path.open("rb")`; ausente → `FileNotFoundError` (se deja pasar); `os.fstat(fd).st_mode & 0o077` →
   `PermissionError("plane-muni.env debe tener permisos 0600")`.
3. Parsear `CLAVE=valor` por línea, sin shell, ignorando vacías y `#`. **Las variables de entorno no cuentan**: el
   host sale solo del archivo.
4. `PLANE_MUNI_URL` obligatoria (si falta → `ErrorPlane`). `urlsplit`: esquema `http|https`; sin `username` ni
   `password`; `path` vacío o `/`; sin `query` ni `fragment`; `hostname` (minúsculas) ∈ `HOSTS_PERMITIDOS`. Si no
   → `DestinoNoMunicipal`. `base_url` = URL con la barra final quitada.
5. `PLANE_MUNI_WORKSPACE` opcional; si está y ≠ `graneros` → `DestinoNoMunicipal`.
6. `PLANE_MUNI_API_KEY` debe cumplir `PATRON_TOKEN.fullmatch` (si falta o no → `ErrorPlane` sin el valor en el
   mensaje).

**Test compartido `tests/fake_plane.py`:**

```python
"""Plane CE falso en memoria y sustituto de subprocess para el puente municipal (sin red)."""

from __future__ import annotations

import re
import uuid
from pathlib import Path
from typing import Any
from urllib.parse import parse_qs, urlsplit

PID_OPS = "11111111-1111-4111-8111-111111111111"
PID_SEC = "22222222-2222-4222-8222-222222222222"
TOKEN_FALSO = "test-token-no-real-0123456789abcdef"
NOMBRES_ESTADO = (
    ("Backlog", "backlog"),
    ("Todo", "unstarted"),
    ("In Progress", "started"),
    ("In Review", "started"),
    ("Done", "completed"),
)
_LISTA = re.compile(r"^/api/v1/workspaces/(?P<ws>[^/]+)/projects/$")
_RUTA = re.compile(r"^/api/v1/workspaces/(?P<ws>[^/]+)/projects/(?P<pid>[0-9a-f-]{36})/(?P<resto>.*)$")
_ITEM = re.compile(r"work-items/([0-9a-f-]{36})/(comments/|links/)?")


def escribir_env_muni(home: Path, **cambios: str | None) -> Path:
    """Escribe ~/.config/ai-core/plane-muni.env (0600); un valor None omite la clave."""
    valores: dict[str, str | None] = {
        "PLANE_MUNI_URL": "http://100.88.136.51:8290",
        "PLANE_MUNI_API_KEY": TOKEN_FALSO,
        "PLANE_MUNI_WORKSPACE": "graneros",
    }
    valores.update(cambios)
    ruta = home / ".config" / "ai-core" / "plane-muni.env"
    ruta.parent.mkdir(parents=True, exist_ok=True)
    ruta.write_text("# plane municipal\n" + "".join(f"{k}={v}\n" for k, v in valores.items() if v is not None))
    ruta.chmod(0o600)
    return ruta


class FakePlane:
    """Rutas de la API v1 que usa el puente: proyectos, estados, etiquetas, work-items, comentarios y enlaces."""

    def __init__(self, workspace: str = "graneros", proyectos: dict[str, tuple[str, str]] | None = None) -> None:
        self.workspace = workspace
        self.proyectos = proyectos or {PID_OPS: ("MUNI-OPS", "MUNIOPS"), PID_SEC: ("MUNI-SEC", "MUNISEC")}
        self.estados: dict[str, list[dict[str, Any]]] = {
            pid: [{"id": str(uuid.uuid4()), "name": n, "group": g} for n, g in NOMBRES_ESTADO]
            for pid in self.proyectos
        }
        self.etiquetas: dict[str, list[dict[str, Any]]] = {pid: [] for pid in self.proyectos}
        self.items: dict[str, dict[str, Any]] = {}
        self.comentarios: list[tuple[str, dict[str, Any]]] = []
        self.enlaces: list[tuple[str, dict[str, Any]]] = []
        self.llamadas: list[tuple[str, str, Any]] = []

    def nombre_estado(self, item_id: str) -> str:
        item = self.items[item_id]
        return next(e["name"] for e in self.estados[item["project"]] if e["id"] == item["state"])

    def posts_work_items(self) -> list[tuple[str, str, Any]]:
        return [c for c in self.llamadas if c[0] == "POST" and urlsplit(c[1]).path.endswith("/work-items/")]

    def __call__(self, metodo: str, ruta: str, cuerpo: dict[str, Any] | None = None) -> tuple[int, Any]:
        self.llamadas.append((metodo, ruta, cuerpo))
        partes = urlsplit(ruta)
        lista = _LISTA.match(partes.path)
        if lista and metodo == "GET":
            if lista["ws"] != self.workspace:
                return 404, {"error": "not found"}
            resultados = [{"id": p, "name": n, "identifier": i} for p, (n, i) in self.proyectos.items()]
            return 200, {"results": resultados, "next_page_results": False}
        m = _RUTA.match(partes.path)
        if not m or m["ws"] != self.workspace or m["pid"] not in self.proyectos:
            return 404, {"error": "not found"}
        pid, resto = m["pid"], m["resto"]
        q = {k: v[0] for k, v in parse_qs(partes.query).items()}
        cuerpo = dict(cuerpo or {})
        if resto == "states/" and metodo == "GET":
            return 200, {"results": self.estados[pid], "next_page_results": False}
        if resto == "labels/" and metodo == "GET":
            return 200, {"results": self.etiquetas[pid], "next_page_results": False}
        if resto == "labels/" and metodo == "POST":
            etiqueta = {"id": str(uuid.uuid4()), **cuerpo}
            self.etiquetas[pid].append(etiqueta)
            return 201, etiqueta
        if resto == "work-items/" and metodo == "GET":
            resultados = [
                i
                for i in self.items.values()
                if i["project"] == pid
                and i.get("external_id") == q.get("external_id", i.get("external_id"))
                and i.get("external_source") == q.get("external_source", i.get("external_source"))
            ]
            return 200, {"results": resultados, "next_page_results": False}
        if resto == "work-items/" and metodo == "POST":
            for i in self.items.values():
                par = (i.get("external_id"), i.get("external_source"))
                if i["project"] == pid and cuerpo.get("external_id") and par == (
                    cuerpo.get("external_id"),
                    cuerpo.get("external_source"),
                ):
                    return 409, {"error": "already exists", "id": i["id"]}
            item = {"id": str(uuid.uuid4()), "project": pid, "labels": [], **cuerpo}
            self.items[item["id"]] = item
            return 201, item
        m2 = _ITEM.fullmatch(resto)
        if m2 and m2[1] in self.items and self.items[m2[1]]["project"] == pid:
            item_id, sub = m2[1], m2[2]
            if sub is None and metodo == "GET":
                return 200, self.items[item_id]
            if sub is None and metodo == "PATCH":
                self.items[item_id].update(cuerpo)
                return 200, self.items[item_id]
            if sub == "comments/" and metodo == "POST":
                self.comentarios.append((item_id, cuerpo))
                return 201, {"id": str(uuid.uuid4()), **cuerpo}
            if sub == "links/" and metodo == "POST":
                self.enlaces.append((item_id, cuerpo))
                return 201, {"id": str(uuid.uuid4()), **cuerpo}
        return 404, {"error": "not found"}


class FakeEjecutar:
    """Sustituto de docker/gh: responde por prefijo de argv; lo no previsto sale con rc=1."""

    def __init__(self, respuestas: dict[tuple[str, ...], tuple[int, str]] | None = None) -> None:
        self.respuestas = dict(respuestas or {})
        self.llamadas: list[list[str]] = []
        self.entornos: list[dict[str, str] | None] = []

    def __call__(self, argv: list[str], env_extra: dict[str, str] | None = None) -> tuple[int, str]:
        self.llamadas.append(list(argv))
        self.entornos.append(env_extra)
        for prefijo, salida in self.respuestas.items():
            if tuple(argv[: len(prefijo)]) == prefijo:
                return salida
        return 1, "comando no previsto"
```

**Test `tests/test_plane_muni_config.py` (escribir primero, ver rojo):**

```python
"""Configuración del Plane municipal: host fijo del archivo 0600 y fallo cerrado ante cualquier destino ajeno."""

from __future__ import annotations

from pathlib import Path

import pytest
from fake_plane import TOKEN_FALSO, escribir_env_muni

import plane_muni


def test_carga_config_municipal_valida(aislado):
    escribir_env_muni(aislado["home"])
    cfg = plane_muni.cargar_config("muni")
    assert cfg.base_url == "http://100.88.136.51:8290"
    assert cfg.workspace == "graneros"
    assert cfg.token == TOKEN_FALSO
    assert TOKEN_FALSO not in repr(cfg)


def test_entidad_personal_rechazada_sin_leer_archivo(aislado, monkeypatch):
    escribir_env_muni(aislado["home"])
    leidos: list[Path] = []
    abrir_real = Path.open

    def espia(self, *a, **k):
        leidos.append(self)
        return abrir_real(self, *a, **k)

    monkeypatch.setattr(Path, "open", espia)
    with pytest.raises(plane_muni.DestinoNoMunicipal):
        plane_muni.cargar_config("personal")
    assert leidos == []
    with pytest.raises(ValueError):
        plane_muni.cargar_config("muni-kit")


@pytest.mark.parametrize(
    "url",
    [
        "https://plane.hefesto-studio.cl",
        "http://hefesto.tail864b6d.ts.net:8290",
        "https://plane.example.com",
        "http://10.77.0.1",
        "http://100.101.102.103:8290",
        "http://user:pw@127.0.0.1:8290",
        "http://127.0.0.1:8290/otra/ruta",
        "http://127.0.0.1:8290?x=1",
        "ftp://127.0.0.1",
        "http://xeon-x99.tail864b6d.ts.net.evil.com",
        "http://169.254.169.254",
    ],
)
def test_host_no_municipal_falla_cerrado(aislado, url):
    escribir_env_muni(aislado["home"], PLANE_MUNI_URL=url)
    with pytest.raises(plane_muni.DestinoNoMunicipal):
        plane_muni.cargar_config("muni")


@pytest.mark.parametrize(
    "url",
    [
        "http://100.88.136.51:8290",
        "http://127.0.0.1:8290",
        "http://localhost:8290",
        "https://xeon-x99.tail864b6d.ts.net",
    ],
)
def test_hosts_internos_aceptados(aislado, url):
    escribir_env_muni(aislado["home"], PLANE_MUNI_URL=url)
    assert plane_muni.cargar_config("muni").base_url == url


def test_barra_final_se_normaliza(aislado):
    escribir_env_muni(aislado["home"], PLANE_MUNI_URL="http://100.88.136.51:8290/")
    assert plane_muni.cargar_config("muni").base_url == "http://100.88.136.51:8290"


def test_archivo_con_permisos_abiertos_rechazado(aislado):
    ruta = escribir_env_muni(aislado["home"])
    ruta.chmod(0o644)
    with pytest.raises(PermissionError):
        plane_muni.cargar_config("muni")


def test_archivo_ausente_falla(aislado):
    with pytest.raises(FileNotFoundError):
        plane_muni.cargar_config("muni")


@pytest.mark.parametrize(
    "cambio",
    [
        {"PLANE_MUNI_WORKSPACE": "hefesto"},
        {"PLANE_MUNI_API_KEY": "corto"},
        {"PLANE_MUNI_API_KEY": "token con espacios 0123456789"},
        {"PLANE_MUNI_API_KEY": None},
        {"PLANE_MUNI_URL": None},
    ],
)
def test_config_incompleta_o_ajena_falla(aislado, cambio):
    escribir_env_muni(aislado["home"], **cambio)
    with pytest.raises(plane_muni.ErrorPlane) as exc:
        plane_muni.cargar_config("muni")
    assert "token con espacios" not in str(exc.value)


def test_variables_de_entorno_no_cambian_el_host(aislado, monkeypatch):
    escribir_env_muni(aislado["home"])
    monkeypatch.setenv("PLANE_MUNI_URL", "https://plane.hefesto-studio.cl")
    monkeypatch.setenv("PLANE_MUNI_API_KEY", "otro-token-de-entorno-000000000")
    cfg = plane_muni.cargar_config("muni")
    assert cfg.base_url == "http://100.88.136.51:8290"
    assert cfg.token == TOKEN_FALSO


def test_ruta_alternativa_por_variable(aislado, monkeypatch, tmp_path):
    ruta = escribir_env_muni(tmp_path / "otro")
    monkeypatch.setenv("AI_CORE_PLANE_MUNI_ENV", str(ruta))
    assert plane_muni.cargar_config("muni").workspace == "graneros"
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 1 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_plane_muni_config.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check plane_muni.py tests/fake_plane.py tests/test_plane_muni_config.py'`
Salida esperada: `27 passed` y `All checks passed!`.

**Criterios:** `personal` falla sin abrir archivos; ningún host fuera de la lista; el token nunca aparece en `repr`
ni en mensajes. Commit `git commit --only -- plane_muni.py tests/fake_plane.py tests/test_plane_muni_config.py`.

## Tarea 2 — Transporte HTTP acotado y cliente mínimo de Plane (`plane_muni.Transporte`, `ClientePlane`)

**Archivos:** `plane_muni.py` (añadir), `tests/test_plane_muni_cliente.py` (nuevo).

**Contrato (`plane_muni.py`, parte 2):**

```python
Llamada = Callable[[str, str, dict[str, Any] | None], tuple[int, Any]]

class SinRedireccion(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl): return None   # 3xx -> HTTPError, no se sigue

class Transporte:
    def __init__(self, cfg: ConfigPlane, *, abrir: Callable[..., Any] | None = None,
                 dormir: Callable[[float], None] = time.sleep, tope: int = TOPE_PETICIONES) -> None
    def __call__(self, metodo: str, ruta: str, cuerpo: dict[str, Any] | None = None) -> tuple[int, Any]

class ClientePlane:
    def __init__(self, cfg: ConfigPlane, llamar: Llamada) -> None
    def preparar(self, clave: str) -> None            # "ops" | "sec"
    def estado_id(self, clave: str, nombre: str) -> str
    def buscar_externo(self, clave: str, external_id: str) -> dict[str, Any] | None
    def crear(self, clave: str, *, external_id: str, name: str, description_html: str, state: str,
              priority: str, target_date: str) -> str        # devuelve el id
    def obtener(self, clave: str, item_id: str) -> dict[str, Any]
    def actualizar(self, clave: str, item_id: str, campos: dict[str, Any]) -> None
    def comentar(self, clave: str, item_id: str, html: str, external_id: str) -> None
    def enlazar(self, clave: str, item_id: str, url: str, titulo: str) -> None
    def etiqueta_id(self, clave: str, nombre: str, color: str = "#DC2626") -> str
    def url_web(self, clave: str, item_id: str) -> str
```

Reglas de `Transporte`:
- Ruta válida solo si `re.fullmatch(rf"/api/v1/workspaces/{re.escape(cfg.workspace)}/[A-Za-z0-9/_.:%?=&-]*", ruta)`
  y no contiene `..` ni `//`. Si no → `ErrorPlane` **sin** llamar a `abrir`.
- Cuenta peticiones; la `tope+1`-ésima → `ErrorPlane("tope de peticiones a Plane alcanzado")`.
- `urllib.request.Request(cfg.base_url + ruta, method=metodo, data=json.dumps(cuerpo).encode() o None)`, cabeceras
  `X-API-Key: cfg.token`, `Accept: application/json` y, con cuerpo, `Content-Type: application/json`.
- `abrir` por defecto = `urllib.request.build_opener(urllib.request.ProxyHandler({}), SinRedireccion()).open`
  (sin proxies del entorno, sin redirecciones), llamado como `abrir(req, timeout=TIEMPO_MAXIMO)`.
- Reintentos: `HTTPError` 429/502/503/504, `URLError`, `TimeoutError` → hasta `REINTENTOS` intentos en total,
  `dormir(2 ** intento)` entre ellos (1, 2). Agotado → `raise ErrorPlane("Plane no disponible") from None`.
- Otro `HTTPError` (incluido 3xx) → devuelve `(code, json o None)` leyendo el cuerpo con `exc.read(RESPUESTA_MAXIMA)`
  solo si `exc.fp` existe. Respuesta OK → `(status, json o None)`; cuerpo > `RESPUESTA_MAXIMA` → `ErrorPlane`.

Reglas de `ClientePlane`:
- `preparar(clave)`: `GET /api/v1/workspaces/graneros/projects/` (acepta lista o dict con `results`; si
  `next_page_results` es verdadero → `ErrorPlane`), busca el proyecto cuyo `identifier` (mayúsculas) es
  `PROYECTOS[clave][1]`; si no existe, o su `name` ≠ `PROYECTOS[clave][0]` → `DestinoNoMunicipal`. Luego
  `GET …/{pid}/states/?per_page=100` y `GET …/{pid}/labels/?per_page=100`; exige los 5 `ESTADOS` por nombre
  (`casefold`), si falta uno → `ErrorPlane`. Guarda pid, estados y etiquetas por clave.
- Cualquier método distinto de `preparar` (incluido `url_web`) sobre una clave no preparada → `ErrorPlane` sin red.
- `estado_id` compara por `casefold`.
- `buscar_externo`: `GET …/work-items/?` + `urlencode({"external_id": x, "external_source": ORIGEN})`; filtra
  localmente por igualdad exacta de ambos campos (no confía en que el servidor filtre); primer match o `None`.
- `crear`: primero `buscar_externo`; si existe devuelve su id sin POST. Si no, `POST …/work-items/` con los campos +
  `external_source=ORIGEN`; 201 → id; 409 → `buscar_externo` otra vez y devuelve su id (si sigue sin aparecer →
  `ErrorPlane`); otro código → `ErrorPlane(f"Plane rechazó el work item: HTTP {code}")`.
- `actualizar` (PATCH, exige 200), `comentar` (POST `comment_html`, `external_id`, `external_source=ORIGEN`, exige
  201), `enlazar` (POST `url`, `title`, exige 201), `obtener` (GET, exige 200 y dict); si no → `ErrorPlane` con el
  código.
- `etiqueta_id`: busca por nombre (`casefold`) en las etiquetas cargadas; si falta, `POST …/labels/`
  `{"name", "color"}` (exige 201) y la añade a la caché.
- `url_web` = `f"{cfg.base_url}/{cfg.workspace}/projects/{pid}/issues/{item_id}/"`.

**Test `tests/test_plane_muni_cliente.py`:**

```python
"""Transporte y cliente mínimo del Plane municipal (API v1 work-items), siempre contra fakes."""

from __future__ import annotations

import io
import json
import urllib.error

import pytest
from fake_plane import PID_OPS, PID_SEC, TOKEN_FALSO, FakePlane, escribir_env_muni

import plane_muni

BASE_RUTA = "/api/v1/workspaces/graneros/projects/"


class Respuesta:
    def __init__(self, status: int, cuerpo: object) -> None:
        self.status = status
        self._bytes = json.dumps(cuerpo).encode()

    def read(self, n: int = -1) -> bytes:
        return self._bytes if n < 0 else self._bytes[:n]

    def __enter__(self) -> Respuesta:
        return self

    def __exit__(self, *_a: object) -> bool:
        return False


@pytest.fixture
def cfg(aislado):
    escribir_env_muni(aislado["home"])
    return plane_muni.cargar_config("muni")


def test_transporte_reintenta_acotado_y_envia_api_key(cfg):
    vistas, esperas = [], []

    def abrir(req, timeout):
        vistas.append((req, timeout))
        if len(vistas) < 3:
            raise urllib.error.HTTPError(req.full_url, 503, "no", {}, None)
        return Respuesta(200, {"ok": True})

    t = plane_muni.Transporte(cfg, abrir=abrir, dormir=esperas.append)
    assert t("GET", BASE_RUTA) == (200, {"ok": True})
    assert len(vistas) == 3 and esperas == [1, 2]
    req, timeout = vistas[-1]
    assert req.get_header("X-api-key") == TOKEN_FALSO
    assert req.full_url == "http://100.88.136.51:8290" + BASE_RUTA
    assert timeout == plane_muni.TIEMPO_MAXIMO


def test_transporte_envia_json_en_post(cfg):
    vistas = []

    def abrir(req, timeout):
        vistas.append(req)
        return Respuesta(201, {"id": "x"})

    t = plane_muni.Transporte(cfg, abrir=abrir, dormir=lambda _s: None)
    assert t("POST", BASE_RUTA + PID_OPS + "/work-items/", {"name": "n"}) == (201, {"id": "x"})
    assert json.loads(vistas[0].data) == {"name": "n"}
    assert vistas[0].get_header("Content-type") == "application/json"
    assert vistas[0].get_method() == "POST"


def test_transporte_agota_reintentos_sin_filtrar_token(cfg):
    vistas = []

    def abrir(req, timeout):
        vistas.append(req)
        raise urllib.error.URLError(f"caido {TOKEN_FALSO}")

    t = plane_muni.Transporte(cfg, abrir=abrir, dormir=lambda _s: None)
    with pytest.raises(plane_muni.ErrorPlane) as exc:
        t("GET", BASE_RUTA)
    assert len(vistas) == plane_muni.REINTENTOS
    assert TOKEN_FALSO not in str(exc.value)
    assert exc.value.__cause__ is None


def test_transporte_devuelve_error_http_no_reintentable(cfg):
    vistas = []

    def abrir(req, timeout):
        vistas.append(req)
        raise urllib.error.HTTPError(req.full_url, 409, "conflict", {}, io.BytesIO(b'{"id": "abc"}'))

    t = plane_muni.Transporte(cfg, abrir=abrir, dormir=lambda _s: None)
    assert t("POST", BASE_RUTA + PID_OPS + "/work-items/", {}) == (409, {"id": "abc"})
    assert len(vistas) == 1


@pytest.mark.parametrize(
    "ruta",
    [
        "/api/v1/workspaces/hefesto/projects/",
        "https://evil.com/api/v1/workspaces/graneros/",
        "/api/v1/workspaces/graneros/../hefesto/",
        "//evil.com/api/v1/workspaces/graneros/",
        "/api/v1/workspaces/graneros/projects/\r\nHost: evil.com",
    ],
)
def test_transporte_rechaza_rutas_fuera_del_workspace(cfg, ruta):
    vistas = []
    t = plane_muni.Transporte(cfg, abrir=lambda req, timeout: vistas.append(req), dormir=lambda _s: None)
    with pytest.raises(plane_muni.ErrorPlane):
        t("GET", ruta)
    assert vistas == []


def test_transporte_respeta_tope_de_peticiones(cfg):
    t = plane_muni.Transporte(cfg, abrir=lambda req, timeout: Respuesta(200, {}), dormir=lambda _s: None, tope=2)
    t("GET", BASE_RUTA)
    t("GET", BASE_RUTA)
    with pytest.raises(plane_muni.ErrorPlane):
        t("GET", BASE_RUTA)


def test_redirecciones_no_se_siguen():
    assert plane_muni.SinRedireccion().redirect_request(None, None, 302, "Found", {}, "https://evil.com/") is None


def test_cliente_verifica_proyecto_y_estados(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("ops")
    assert c.estado_id("ops", "In Progress") == fake.estados[PID_OPS][2]["id"]
    assert c.estado_id("ops", "in review") == fake.estados[PID_OPS][3]["id"]


def test_cliente_rechaza_proyecto_ajeno(cfg):
    fake = FakePlane(proyectos={PID_OPS: ("PERSONAL-INFRA", "MUNIOPS"), PID_SEC: ("MUNI-SEC", "MUNISEC")})
    c = plane_muni.ClientePlane(cfg, fake)
    with pytest.raises(plane_muni.DestinoNoMunicipal):
        c.preparar("ops")
    c.preparar("sec")


def test_cliente_rechaza_proyecto_ausente(cfg):
    fake = FakePlane(proyectos={PID_SEC: ("MUNI-SEC", "MUNISEC")})
    c = plane_muni.ClientePlane(cfg, fake)
    with pytest.raises(plane_muni.DestinoNoMunicipal):
        c.preparar("ops")


def test_cliente_exige_los_cinco_estados(cfg):
    fake = FakePlane()
    fake.estados[PID_SEC] = [e for e in fake.estados[PID_SEC] if e["name"] != "In Review"]
    c = plane_muni.ClientePlane(cfg, fake)
    with pytest.raises(plane_muni.ErrorPlane):
        c.preparar("sec")


def test_cliente_sin_preparar_no_escribe(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    with pytest.raises(plane_muni.ErrorPlane):
        c.crear("ops", external_id="x", name="n", description_html="", state="s", priority="high",
                target_date="2026-11-27")
    assert fake.llamadas == []


def _campos(c):
    return {
        "external_id": "ops:app:1",
        "name": "x",
        "description_html": "<p>x</p>",
        "state": c.estado_id("ops", "Todo"),
        "priority": "high",
        "target_date": "2026-11-27",
    }


def test_crear_es_idempotente_por_external_id(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("ops")
    a = c.crear("ops", **_campos(c))
    b = c.crear("ops", **_campos(c))
    assert a == b and len(fake.posts_work_items()) == 1
    assert fake.items[a]["external_source"] == plane_muni.ORIGEN
    assert fake.items[a]["project"] == PID_OPS


def test_crear_ante_409_recupera_el_existente(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("ops")
    existente = c.crear("ops", **_campos(c))
    real = c.buscar_externo
    consultas = []

    def buscar(clave, external_id):
        consultas.append(external_id)
        return None if len(consultas) == 1 else real(clave, external_id)

    c.buscar_externo = buscar
    assert c.crear("ops", **_campos(c)) == existente
    assert len(fake.posts_work_items()) == 2


def test_actualizar_comentar_enlazar(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("ops")
    item = c.crear("ops", **_campos(c))
    c.actualizar("ops", item, {"state": c.estado_id("ops", "Done")})
    c.comentar("ops", item, "<p>hola</p>", "ops:app:1:cierre")
    c.enlazar("ops", item, "https://github.com/muni-graneros/app/pull/1", "PR #1")
    assert fake.nombre_estado(item) == "Done"
    assert fake.comentarios == [
        (item, {"comment_html": "<p>hola</p>", "external_id": "ops:app:1:cierre", "external_source": plane_muni.ORIGEN})
    ]
    assert fake.enlaces == [(item, {"url": "https://github.com/muni-graneros/app/pull/1", "title": "PR #1"})]
    assert c.obtener("ops", item)["id"] == item


def test_error_http_al_escribir_es_error_plane(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("ops")
    with pytest.raises(plane_muni.ErrorPlane):
        c.actualizar("ops", "33333333-3333-4333-8333-333333333333", {"priority": "urgent"})


def test_etiqueta_se_crea_una_vez(cfg):
    fake = FakePlane()
    c = plane_muni.ClientePlane(cfg, fake)
    c.preparar("sec")
    a = c.etiqueta_id("sec", "SLA-BREACH")
    b = c.etiqueta_id("sec", "sla-breach")
    assert a == b and len(fake.etiquetas[PID_SEC]) == 1


def test_url_web_usa_el_host_de_config(cfg):
    c = plane_muni.ClientePlane(cfg, FakePlane())
    c.preparar("ops")
    assert c.url_web("ops", "abc") == f"http://100.88.136.51:8290/graneros/projects/{PID_OPS}/issues/abc/"
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 2 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_plane_muni_config.py tests/test_plane_muni_cliente.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check plane_muni.py tests/test_plane_muni_cliente.py'`
Salida esperada: `49 passed` y `All checks passed!`.

**Criterios:** ninguna petición sale fuera de `/api/v1/workspaces/graneros/`; sin redirecciones ni proxies; tope y
reintentos acotados; idempotencia por `external_id`. Commit `git commit --only -- plane_muni.py tests/test_plane_muni_cliente.py`.

## Tarea 3 — Mapa durable e incidentes de Ops → MUNI-OPS (`ops_scrum_bridge.sincronizar_ops`)

**Archivos:** `ops_scrum_bridge.py` (nuevo), `tests/test_ops_scrum_bridge_ops.py` (nuevo).

**Contrato (`ops_scrum_bridge.py`, parte 1):**

```python
SLA_OPS = {"critica": timedelta(hours=4), "alta": timedelta(hours=24)}
PRIORIDAD_OPS = {"critica": "high", "alta": "medium"}
REPORTE_MAX_EDAD = timedelta(hours=2)
ACCIONES_SANADO = frozenset({"start", "restart", "network_connect"})
NOMBRE_CONTENEDOR = re.compile(r"[A-Za-z0-9][A-Za-z0-9_.-]{0,127}")
Ejecutar = Callable[..., tuple[int, str]]      # ejecutar(argv, env_extra=None) -> (rc, stdout+stderr)

class Mapa:
    def __init__(self, ruta: Path | None = None) -> None   # por defecto state_dir("muni")/"plane_bridge"/"mapa.json"
    ruta: Path
    items: dict[str, dict[str, Any]]           # external_id -> entrada
    cve_linea_base: bool
    cve_conocidos: set[str]
    def cargar(self) -> Mapa                   # ausente -> vacío; JSON inválido o entidad != "muni" -> ErrorPlane
    def guardar(self) -> None                  # guardar_json + chmod 0600; directorio 0700
    def abierto(self, tipo: str, campo: str, valor: str) -> tuple[str, dict[str, Any]] | None

def ejecutar(argv: list[str], env_extra: dict[str, str] | None = None) -> tuple[int, str]
def metricas_host() -> str
def evidencia(nombre: str, acciones: list[dict[str, Any]], ejecutar: Ejecutar) -> str
def ultimo_reporte_ops(raiz: Path | None = None) -> dict[str, Any] | None
def sincronizar_ops(cliente: ClientePlane, mapa: Mapa, reporte: dict[str, Any], ahora: datetime,
                    ejecutar: Ejecutar) -> list[str]
```

Formato del mapa en disco: `{"entidad": "muni", "version": 1, "items": {...}, "cve_linea_base": bool,
"cve_conocidos": [ordenados]}`. Entrada: `{"tipo": "ops"|"cve", "clave": "ops"|"sec", "item_id", "titulo",
"estado", "abierto_en" (ISO), "vence_en" (ISO), "alertas_sla": [], ...campos del origen}`. Para Ops: `servicio`.
El mapa se guarda **después de cada escritura exitosa en Plane** (no al final), para no repetir transiciones.

`ejecutar` (por defecto): `subprocess.run(argv, capture_output=True, text=True, timeout=20, check=False,
env={**os.environ, "DBUS_SESSION_BUS_ADDRESS": "unix:path=/nonexistent", **(env_extra or {})})`;
`OSError`/`TimeoutExpired` → `(127, type(exc).__name__)`. Nunca registra `env_extra`.

`metricas_host`: `os.getloadavg()`, `os.cpu_count()`, `MemAvailable`/`MemTotal` de `/proc/meminfo` →
`"carga 1m {l1:.2f} de {cpus} CPU; RAM disponible {disp:.1f} de {total:.1f} GiB"`; si falla, `"métricas no disponibles"`.

`evidencia(nombre, acciones, ejecutar)` → HTML. Pasos: `ejecutar(["docker","logs","--tail","60",nombre])`;
`ejecutar(["docker","inspect",nombre])` y de su JSON (lista, primer elemento) **solo** `State.Status`,
`State.Health.Status`, `State.StartedAt`, `State.ExitCode`, `RestartCount`, `Config.Image` (jamás `Config.Env`,
`Mounts`, `Labels` ni nada más: el inspect completo trae secretos), mostrados como `clave: valor`; `metricas_host()`;
las acciones de sanado (`action`, `success`, `reason`). Todo el texto pasa por `redactar` y después por
`html.escape`; logs en `<pre>` y truncados a los últimos 4000 caracteres. Error de docker → texto
`"logs no disponibles (rc=N)"` / `"inspect no disponible (rc=N)"`.

`ultimo_reporte_ops(raiz)`: `raiz` por defecto `informes_root()/"muni"/"ops"`; toma el último por nombre de
`muni_ops_*.json`; `None` si no hay o es ilegible.

`sincronizar_ops` (devuelve eventos en orden, `"creado:<s>"`, `"en_progreso:<s>"`, `"cerrado:<s>"`):
1. `reporte.get("entity") != "muni"` → `ErrorPlane` (antes de cualquier escritura).
2. `ts = datetime.fromisoformat(reporte["timestamp"])`. Incidentes = `details.docker.severity` filtrado a nombres
   que cumplen `NOMBRE_CONTENEDOR.fullmatch` (los demás se ignoran en silencio y **nunca** llegan a docker). Motivo =
   texto tras `": "` en la línea de `issues` que empieza por `"<s>: "` (o `"anomalía"`).
3. Por cada incidente sin entrada abierta (`mapa.abierto("ops", "servicio", s)`, abierta = estado ≠ `Done`):
   `external_id = f"ops:{s}:{ts.strftime('%Y%m%dT%H%M%S')}"`; `titulo = redactar(f"[{sev}] {s}: {motivo}")[:255]`;
   `cliente.crear("ops", …, state=estado_id("ops","Todo"), priority=PRIORIDAD_OPS[sev],
   target_date=(ts + SLA_OPS[sev]).date().isoformat(), description_html=<p> escapado con resumen redactado y hora>)`;
   entrada con `abierto_en=ts`, `vence_en=ts+SLA`; evento `creado:s`. (Severidad desconocida → `alta`.)
4. Si `details.self_healing` tiene una acción con `container == s` y `action ∈ ACCIONES_SANADO` y la entrada está en
   `Todo`: `actualizar(state=In Progress)`, `comentar(evidencia(s, acciones_de_s, ejecutar),
   external_id + ":evidencia")`; estado `In Progress`; evento `en_progreso:s`.
5. Cierre: solo si el reporte está **verificado** (`status != "ERROR"`, `docker.errors` vacío y
   `ahora - ts <= REPORTE_MAX_EDAD`). Cada entrada Ops abierta cuyo servicio no está en los incidentes:
   `mttr = int((ts - abierto_en).total_seconds() // 60)`; `actualizar(state=Done)`;
   `comentar(f"<p>Recuperación verificada por Muni_Ops_Watcher. MTTR: {mttr} min</p>", external_id + ":cierre")`;
   entrada `estado="Done"`, `mttr_min`, `cerrado_en`; evento `cerrado:s`.
6. Volver a procesar el mismo reporte no produce eventos ni escrituras.

**Test `tests/test_ops_scrum_bridge_ops.py`:**

```python
"""Incidentes del Muni_Ops_Watcher -> MUNI-OPS: Todo, In Progress con evidencia redactada, Done con MTTR."""

from __future__ import annotations

import json
from datetime import datetime, timedelta, timezone

import pytest
from fake_plane import PID_OPS, FakeEjecutar, FakePlane, escribir_env_muni

import ops_scrum_bridge
import plane_muni

AHORA = datetime(2026, 11, 26, 10, 0, tzinfo=timezone(timedelta(hours=-3)))
LOGS = (
    "arranque\n"
    "DB_PASSWORD=supersecreto123\n"
    "Authorization: Bearer abc.def.ghi\n"
    "token ghp_ABCDEFGHIJKLMNOPQRSTUVWXYZ0123\n"
    "contacto vecino@example.cl\n"
    "<script>alert(1)</script>\n"
    "listo"
)
INSPECT = json.dumps(
    [
        {
            "State": {
                "Status": "running",
                "Health": {"Status": "starting"},
                "StartedAt": "2026-11-26T13:05:00Z",
                "ExitCode": 0,
            },
            "RestartCount": 2,
            "Config": {
                "Image": "ghcr.io/muni-graneros/app-seguridad:1.2",
                "Env": ["APP_KEY=base64:QUJDREVGR0hJSktMTU5PUA==", "MAIL_PASSWORD=otrosecreto"],
            },
        }
    ]
)
REINICIO = [{"container": "app-seguridad", "action": "restart", "success": True, "reason": "unhealthy"}]


def reporte(ts, issues=(), severity=None, healing=None, status=None, errors=(), entity="muni"):
    detalles = {
        "docker": {"issues": list(issues), "errors": list(errors), "severity": dict(severity or {})},
        "endpoints": {},
    }
    if healing:
        detalles["self_healing"] = healing
    return {
        "timestamp": ts.isoformat(),
        "entity": entity,
        "status": status or ("ALERT" if issues else "OK"),
        "summary": "resumen",
        "details": detalles,
    }


def ejecutar_docker():
    return FakeEjecutar(
        {
            ("docker", "logs", "--tail", "60", "app-seguridad"): (0, LOGS),
            ("docker", "inspect", "app-seguridad"): (0, INSPECT),
        }
    )


@pytest.fixture
def puente(aislado, monkeypatch):
    escribir_env_muni(aislado["home"])
    cfg = plane_muni.cargar_config("muni")
    fake = FakePlane()
    cliente = plane_muni.ClientePlane(cfg, fake)
    cliente.preparar("ops")
    monkeypatch.setattr(
        ops_scrum_bridge, "metricas_host", lambda: "carga 1m 0.50 de 72 CPU; RAM disponible 30.0 de 60.0 GiB"
    )
    return cliente, fake, ops_scrum_bridge.Mapa().cargar()


def test_scrum_bridge_transitions_plane_issue_across_full_lifecycle_with_attachments(puente):
    cliente, fake, mapa = puente
    ej = ejecutar_docker()
    sev = {"app-seguridad": "critica"}

    r0 = reporte(AHORA, ["app-seguridad: unhealthy"], sev)
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r0, AHORA, ej) == ["creado:app-seguridad"]
    (item_id,) = fake.items
    item = fake.items[item_id]
    assert fake.nombre_estado(item_id) == "Todo"
    assert item["project"] == PID_OPS and item["priority"] == "high"
    assert item["target_date"] == (AHORA + timedelta(hours=4)).date().isoformat()
    assert item["external_source"] == plane_muni.ORIGEN
    assert item["external_id"].startswith("ops:app-seguridad:")
    assert "app-seguridad" in item["name"]
    assert fake.comentarios == []

    t1 = AHORA + timedelta(minutes=30)
    r1 = reporte(t1, ["app-seguridad: unhealthy"], sev, REINICIO)
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r1, t1, ej) == ["en_progreso:app-seguridad"]
    assert fake.nombre_estado(item_id) == "In Progress"
    ((destino, comentario),) = fake.comentarios
    adjunto = comentario["comment_html"]
    assert destino == item_id
    assert comentario["external_id"] == item["external_id"] + ":evidencia"
    assert "restart" in adjunto and "RestartCount" in adjunto
    assert "ghcr.io/muni-graneros/app-seguridad:1.2" in adjunto and "starting" in adjunto
    assert "72 CPU" in adjunto and "arranque" in adjunto and "listo" in adjunto
    assert ["docker", "logs", "--tail", "60", "app-seguridad"] in ej.llamadas
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r1, t1, ej) == []
    assert len(fake.comentarios) == 1

    t2 = t1 + timedelta(minutes=30)
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(t2), t2, ej) == ["cerrado:app-seguridad"]
    assert fake.nombre_estado(item_id) == "Done"
    cierre = fake.comentarios[-1][1]
    assert "MTTR: 60 min" in cierre["comment_html"]
    assert cierre["external_id"] == item["external_id"] + ":cierre"
    entrada = mapa.items[item["external_id"]]
    assert entrada["estado"] == "Done" and entrada["mttr_min"] == 60
    assert ops_scrum_bridge.Mapa().cargar().items[item["external_id"]]["estado"] == "Done"
    assert len(fake.posts_work_items()) == 1


def test_evidencia_adjunta_redacta_secretos_y_escapa_html(puente):
    cliente, fake, mapa = puente
    r = reporte(AHORA, ["app-seguridad: unhealthy"], {"app-seguridad": "alta"}, REINICIO)
    eventos = ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, ejecutar_docker())
    assert eventos == ["creado:app-seguridad", "en_progreso:app-seguridad"]
    adjunto = fake.comentarios[0][1]["comment_html"]
    for secreto in (
        "supersecreto123",
        "abc.def.ghi",
        "ghp_ABCDEFGHIJKLMNOPQRSTUVWXYZ0123",
        "vecino@example.cl",
        "QUJDREVGR0hJSktMTU5PUA",
        "otrosecreto",
        "MAIL_PASSWORD",
        "APP_KEY",
    ):
        assert secreto not in adjunto
    assert "[SECRETO]" in adjunto and "[EMAIL]" in adjunto
    assert "<script>" not in adjunto and "&lt;script&gt;" in adjunto


def test_idempotencia_reproceso_y_mapa_perdido(puente):
    cliente, fake, mapa = puente
    r = reporte(AHORA, ["app-seguridad: exited"], {"app-seguridad": "alta"})
    ej = ejecutar_docker()
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, ej) == ["creado:app-seguridad"]
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA + timedelta(minutes=10), ej) == []
    (item_id,) = fake.items
    assert fake.items[item_id]["priority"] == "medium"
    assert fake.items[item_id]["target_date"] == (AHORA + timedelta(hours=24)).date().isoformat()
    # Caída entre el POST y el guardado del mapa: el external_id evita el duplicado.
    perdido = ops_scrum_bridge.Mapa(mapa.ruta.with_name("otro.json")).cargar()
    ops_scrum_bridge.sincronizar_ops(cliente, perdido, r, AHORA, ej)
    assert len(fake.posts_work_items()) == 1 and len(fake.items) == 1
    assert next(iter(perdido.items.values()))["item_id"] == item_id


def test_reincidencia_tras_cierre_abre_otro_ticket(puente):
    cliente, fake, mapa = puente
    ej = ejecutar_docker()
    sev = {"app-seguridad": "alta"}
    ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(AHORA, ["app-seguridad: exited"], sev), AHORA, ej)
    t1 = AHORA + timedelta(minutes=30)
    ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(t1), t1, ej)
    t2 = t1 + timedelta(minutes=30)
    eventos = ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(t2, ["app-seguridad: exited"], sev), t2, ej)
    assert eventos == ["creado:app-seguridad"]
    assert len(fake.items) == 2


def test_no_cierra_sin_recuperacion_verificada(puente):
    cliente, fake, mapa = puente
    ej = ejecutar_docker()
    ops_scrum_bridge.sincronizar_ops(
        cliente, mapa, reporte(AHORA, ["app-seguridad: exited"], {"app-seguridad": "alta"}), AHORA, ej
    )
    (item_id,) = fake.items
    t1 = AHORA + timedelta(minutes=30)
    caido = reporte(t1, status="ERROR", errors=["Docker no verificable (rc=1)"])
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, caido, t1, ej) == []
    viejo = reporte(AHORA + timedelta(minutes=1))
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, viejo, AHORA + timedelta(hours=3), ej) == []
    assert fake.nombre_estado(item_id) == "Todo"


def test_reporte_de_otra_entidad_falla_cerrado(puente):
    cliente, fake, mapa = puente
    r = reporte(AHORA, ["app-seguridad: exited"], {"app-seguridad": "alta"}, entity="personal")
    with pytest.raises(plane_muni.ErrorPlane):
        ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, ejecutar_docker())
    assert fake.posts_work_items() == []


def test_nombre_de_contenedor_invalido_no_llega_a_docker(puente):
    cliente, fake, mapa = puente
    ej = FakeEjecutar()
    malo = "app;rm -rf /"
    r = reporte(AHORA, [f"{malo}: exited"], {malo: "alta"}, [{"container": malo, "action": "restart", "success": True}])
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, ej) == []
    assert ej.llamadas == [] and fake.items == {}


def test_mapa_persistente_0600_y_ajeno_o_corrupto_falla(puente, aislado):
    _cliente, _fake, mapa = puente
    mapa.guardar()
    assert mapa.ruta == aislado["state"] / "muni" / "plane_bridge" / "mapa.json"
    assert mapa.ruta.stat().st_mode & 0o777 == 0o600
    mapa.ruta.write_text(json.dumps({"entidad": "personal", "items": {}}))
    with pytest.raises(plane_muni.ErrorPlane):
        ops_scrum_bridge.Mapa().cargar()
    mapa.ruta.write_text("{no json")
    with pytest.raises(plane_muni.ErrorPlane):
        ops_scrum_bridge.Mapa().cargar()


def test_ultimo_reporte_ops_lee_el_mas_reciente(aislado):
    destino = aislado["reports"] / "muni" / "ops"
    destino.mkdir(parents=True)
    (destino / "muni_ops_2026-11-25.json").write_text(json.dumps(reporte(AHORA - timedelta(days=1))))
    (destino / "muni_ops_2026-11-26.json").write_text(json.dumps(reporte(AHORA)))
    (destino / "notificacion.json").write_text("{}")
    assert ops_scrum_bridge.ultimo_reporte_ops()["timestamp"] == AHORA.isoformat()
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 3 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_ops.py tests/test_plane_muni_cliente.py tests/test_plane_muni_config.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check ops_scrum_bridge.py tests/test_ops_scrum_bridge_ops.py'`
Salida esperada: `58 passed` y `All checks passed!`.

**Criterios:** ciclo Todo → In Progress (con evidencia) → Done (con MTTR); evidencia sin secretos ni `Config.Env` y
con HTML escapado; idempotente aunque se pierda el mapa. Commit `git commit --only -- ops_scrum_bridge.py tests/test_ops_scrum_bridge_ops.py`.

## Tarea 4 — CVE muni → MUNI-SEC: Todo, In Review con enlace al PR, Done al fusionar (`sincronizar_cve`)

**Archivos:** `ops_scrum_bridge.py` (añadir), `tests/test_ops_scrum_bridge_cve.py` (nuevo).

**Contrato (`ops_scrum_bridge.py`, parte 2):**

```python
SLA_CVE = {"CRITICAL": timedelta(hours=24), "HIGH": timedelta(hours=72), "MEDIUM": timedelta(hours=168)}
PRIORIDAD_CVE = {"CRITICAL": "urgent", "HIGH": "high", "MEDIUM": "medium"}
TOPE_CVE_POR_CORRIDA = 10
PR_URL = re.compile(r"https://github\.com/muni-graneros/([A-Za-z0-9_.-]{1,100})/pull/(\d{1,7})")
ID_ADVISORY = re.compile(r"GHSA(?:-[0-9a-z]{4}){3}|CVE-\d{4}-\d{4,}|PYSEC-\d{4}-\d+", re.IGNORECASE)

def ruta_autofix() -> Path   # AI_CORE_CVE_AUTOFIX_STATE o ~/.local/state/ci-xeon/cve-autofix.json
def ruta_merges() -> Path    # state_dir("muni") / "cve-merge-gate" / "merges.jsonl"
def resumen_pr(repo: str, numero: int, ejecutar: Ejecutar) -> tuple[str, str]   # (state, resumen checks)
def sincronizar_cve(cliente: ClientePlane, mapa: Mapa, ahora: datetime, ejecutar: Ejecutar, *,
                    autofix_ruta: Path | None = None, merges_ruta: Path | None = None) -> list[str]
```

Reglas:
- Hallazgos: `EstadoCVE("muni").cargar().advisories` (`cve_estado.py`). Hash de clave:
  `hashlib.sha256(clave.encode()).hexdigest()[:32]`.
- **Línea base:** si `not mapa.cve_linea_base`: todos los hashes actuales a `cve_conocidos`, `cve_linea_base=True`,
  guardar, devolver `[f"linea_base:{n}"]` sin tocar Plane.
- Nuevos (hash no conocido): severidad `meta["severidad"].upper()`; fuera de `SLA_CVE` → a `cve_conocidos` sin
  ticket. Si no, hasta `TOPE_CVE_POR_CORRIDA` por corrida (el resto queda para la siguiente, sin marcar):
  `repo, paquete, advisory = clave.split("|", 2)`; `corto = ID_ADVISORY.search(advisory)` (mayúsculas) o
  `advisory[:60]`; `paquete_base` = `paquete` sin el `@versión` final (`paquete.rsplit("@", 1)[0]` si el `@` no está
  en la posición 0, cuidando los scoped de npm); `external_id = f"cve:{hash}"`;
  `titulo = f"{sev} {corto} en {paquete_base} ({repo})"[:255]`; `crear("sec", state=Todo,
  priority=PRIORIDAD_CVE[sev], target_date=(ahora+SLA).date())`; entrada `tipo="cve"`, `repo`, `paquete_base`,
  `advisory`, `corto`, `vence_en=ahora+SLA`; marcar conocido; evento `creado:<repo>:<corto>`.
- **PR abierto:** si `autofix_ruta` existe y es JSON con `remediados` dict: por cada `(clave_fix, meta)` con
  `PR_URL.fullmatch(meta["pr_url"])` cuyo grupo 1 == `clave_fix.split("|")[0]`: `repo_f, _base, _eco, paq_f,
  adv_f = clave_fix.split("|", 4)`; la entrada CVE en `Todo` o `In Progress` con `repo == repo_f`,
  `paquete_base.lower() == paq_f.lower()` y `adv_f.lower() in advisory.lower()` pasa a `In Review`:
  `enlazar(url, f"PR #{n}")`, `estado, checks = resumen_pr(repo, n, ejecutar)`,
  `comentar(f"<p>PR del auto-remediador: {url}. Checks: {checks}</p>" escapado, external_id + ":pr")`; entrada
  `pr = {"repo", "numero", "url"}`; evento `en_revision:<repo>:<corto>`. URL que no cumple `PR_URL` → se ignora.
  JSON ilegible → evento `autofix_ilegible` y se sigue.
- `resumen_pr`: token con `ejecutar(["gh","auth","token","--user","muni-graneros"])` (una vez por corrida, rc≠0 o
  vacío → `("DESCONOCIDO", "checks no verificables")`); luego `ejecutar(["gh","pr","view",str(n),"-R",
  f"muni-graneros/{repo}","--json","state,baseRefName,mergedAt,statusCheckRollup"], env_extra={"GH_TOKEN": token})`.
  Conteo por `(c.get("conclusion") or c.get("state") or "PENDING").upper()`, formato `"CANCELLED=1, SUCCESS=2"`
  (orden alfabético). rc≠0, JSON inválido o rollup vacío → `"checks no verificables"`. **Nunca** devuelve el token.
- **Fusionado:** recibos en `merges_ruta` (JSONL, líneas inválidas ignoradas; `repo` + `pr`|`pr_numero`|`numero`).
  Entrada en `In Review` con `pr` que coincide → Done. Si no hay recibo, `resumen_pr` y `state == "MERGED"` → Done.
  Cualquier otro resultado (incluido error de `gh`) → sigue en `In Review`. Al cerrar: `actualizar(state=Done)`,
  `comentar("<p>PR fusionado: …</p>", external_id + ":cierre")`; evento `cerrado:<repo>:<corto>`.
- Volver a correr sin cambios no produce eventos.

**Test `tests/test_ops_scrum_bridge_cve.py`:**

```python
"""CVE del CVE_Watcher muni -> MUNI-SEC: Todo con SLA, In Review con enlace al PR, Done al fusionar."""

from __future__ import annotations

import json
from datetime import datetime, timedelta, timezone

import pytest
from fake_plane import PID_SEC, FakeEjecutar, FakePlane, escribir_env_muni

import ops_scrum_bridge
import plane_muni
from cve_estado import EstadoCVE

AHORA = datetime(2026, 11, 26, 10, 0, tzinfo=timezone(timedelta(hours=-3)))
CLAVE = "app-seguridad|symfony/yaml@v8.1.9|GHSA-hwfg-qwvh-2wfx"
META = {"advisory": "GHSA-hwfg-qwvh-2wfx", "paquete": "symfony/yaml@v8.1.9", "severidad": "HIGH",
        "origen": "auditoria", "fecha": "2026-11-26"}
URL_PR = "https://github.com/muni-graneros/app-seguridad/pull/151"
VISTA_ABIERTA = json.dumps({"state": "OPEN", "baseRefName": "develop", "mergedAt": None, "statusCheckRollup": [
    {"conclusion": "SUCCESS"}, {"conclusion": "SUCCESS"}, {"conclusion": "CANCELLED"}]})
VISTA_FUSIONADA = json.dumps({"state": "MERGED", "baseRefName": "develop", "mergedAt": "2026-11-26T15:00:00Z",
                              "statusCheckRollup": [{"conclusion": "SUCCESS"}]})


def marcar(entradas):
    estado = EstadoCVE("muni").cargar()
    for clave, meta in entradas.items():
        estado.marcar(clave, meta)
    estado.guardar()


def autofix(ruta, url=URL_PR, repo="app-seguridad"):
    ruta.write_text(json.dumps({"remediados": {
        f"{repo}|develop|composer|symfony/yaml|GHSA-hwfg-qwvh-2wfx": {
            "pr_numero": 151, "pr_url": url, "rama": "bugfix/cve-auto-symfony-yaml-ghsa-hwfg-qwvh-2wfx"}}}))


def gh(vista=VISTA_ABIERTA, rc=0):
    return FakeEjecutar({
        ("gh", "auth", "token", "--user", "muni-graneros"): (0, "gho_tokenfalsodeprueba\n"),
        ("gh", "pr", "view"): (rc, vista),
    })


@pytest.fixture
def sec(aislado, tmp_path):
    escribir_env_muni(aislado["home"])
    cfg = plane_muni.cargar_config("muni")
    fake = FakePlane()
    cliente = plane_muni.ClientePlane(cfg, fake)
    cliente.preparar("sec")
    mapa = ops_scrum_bridge.Mapa().cargar()
    rutas = {
        "autofix": tmp_path / "cve-autofix.json",
        "merges": aislado["state"] / "muni" / "cve-merge-gate" / "merges.jsonl",
    }
    marcar({"otro|lodash@4.17.0|GHSA-aaaa-bbbb-cccc": {**META, "severidad": "CRITICAL"}})
    eventos = ops_scrum_bridge.sincronizar_cve(cliente, mapa, AHORA, gh(), autofix_ruta=rutas["autofix"])
    assert eventos == ["linea_base:1"]
    assert fake.items == {}
    return cliente, fake, mapa, rutas


def correr(cliente, mapa, rutas, ejecutar, ahora=AHORA):
    return ops_scrum_bridge.sincronizar_cve(
        cliente, mapa, ahora, ejecutar, autofix_ruta=rutas["autofix"], merges_ruta=rutas["merges"]
    )


def test_cve_muni_todo_review_done_con_enlace_al_pr(sec):
    cliente, fake, mapa, rutas = sec
    marcar({CLAVE: META})
    assert correr(cliente, mapa, rutas, gh()) == ["creado:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    (item_id,) = fake.items
    item = fake.items[item_id]
    assert item["project"] == PID_SEC and fake.nombre_estado(item_id) == "Todo"
    assert item["priority"] == "high"
    assert item["target_date"] == (AHORA + timedelta(hours=72)).date().isoformat()
    assert "GHSA-HWFG-QWVH-2WFX" in item["name"] and "symfony/yaml" in item["name"] and "@v8" not in item["name"]

    autofix(rutas["autofix"])
    ej = gh()
    assert correr(cliente, mapa, rutas, ej) == ["en_revision:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    assert fake.nombre_estado(item_id) == "In Review"
    assert fake.enlaces == [(item_id, {"url": URL_PR, "title": "PR #151"})]
    comentario = fake.comentarios[-1][1]["comment_html"]
    assert "CANCELLED=1, SUCCESS=2" in comentario
    assert all("gho_tokenfalsodeprueba" not in c["comment_html"] for _i, c in fake.comentarios)
    vista = next(a for a in ej.llamadas if a[:3] == ["gh", "pr", "view"])
    assert vista[3:6] == ["151", "-R", "muni-graneros/app-seguridad"]
    assert {"GH_TOKEN": "gho_tokenfalsodeprueba"} in ej.entornos

    assert correr(cliente, mapa, rutas, gh()) == []
    rutas["merges"].parent.mkdir(parents=True, exist_ok=True)
    rutas["merges"].write_text("no json\n" + json.dumps({"repo": "app-seguridad", "pr": 151, "base": "develop"}) + "\n")
    assert correr(cliente, mapa, rutas, gh()) == ["cerrado:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    assert fake.nombre_estado(item_id) == "Done"
    assert correr(cliente, mapa, rutas, gh()) == []
    assert len(fake.posts_work_items()) == 1


def test_cve_fusion_detectada_por_gh_sin_recibo(sec):
    cliente, fake, mapa, rutas = sec
    marcar({CLAVE: META})
    correr(cliente, mapa, rutas, gh())
    autofix(rutas["autofix"])
    correr(cliente, mapa, rutas, gh())
    (item_id,) = fake.items
    assert correr(cliente, mapa, rutas, gh(vista="", rc=1)) == []
    assert correr(cliente, mapa, rutas, gh(vista="{}")) == []
    assert fake.nombre_estado(item_id) == "In Review"
    assert correr(cliente, mapa, rutas, gh(VISTA_FUSIONADA)) == ["cerrado:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    assert fake.nombre_estado(item_id) == "Done"


def test_cve_severidad_baja_o_desconocida_no_abre_ticket(sec):
    cliente, fake, mapa, rutas = sec
    marcar({
        "app-a|x@1|GHSA-1111-2222-3333": {**META, "severidad": "LOW"},
        "app-b|y@1|PYSEC-2026-1": {**META, "severidad": "DESCONOCIDA"},
    })
    assert correr(cliente, mapa, rutas, gh()) == []
    assert fake.items == {}


def test_cve_pr_de_otro_dueno_se_ignora(sec):
    cliente, fake, mapa, rutas = sec
    marcar({CLAVE: META})
    correr(cliente, mapa, rutas, gh())
    autofix(rutas["autofix"], url="https://github.com/evil/app-seguridad/pull/151")
    assert correr(cliente, mapa, rutas, gh()) == []
    assert fake.enlaces == []


def test_cve_tope_por_corrida(sec):
    cliente, fake, mapa, rutas = sec
    marcar({f"app-{i}|pkg@1|GHSA-{i:04d}-aaaa-bbbb": META for i in range(12)})
    assert len(correr(cliente, mapa, rutas, gh())) == ops_scrum_bridge.TOPE_CVE_POR_CORRIDA
    assert len(correr(cliente, mapa, rutas, gh())) == 2
    assert len(fake.items) == 12


def test_cve_critical_vence_en_24h(sec):
    cliente, fake, mapa, rutas = sec
    marcar({"app-x|@scope/pkg@2.0.0|CVE-2026-12345": {**META, "severidad": "CRITICAL"}})
    assert correr(cliente, mapa, rutas, gh()) == ["creado:app-x:CVE-2026-12345"]
    (item,) = fake.items.values()
    assert item["priority"] == "urgent" and "@scope/pkg" in item["name"]
    assert item["target_date"] == (AHORA + timedelta(hours=24)).date().isoformat()
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 4 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_cve.py tests/test_ops_scrum_bridge_ops.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check ops_scrum_bridge.py tests/test_ops_scrum_bridge_cve.py'`
Salida esperada: `15 passed` y `All checks passed!`.

**Criterios:** primera corrida = línea base sin tickets; SLA 24/72/168 h; In Review solo con PR de
`muni-graneros`; Done solo con recibo o `MERGED` confirmado por `gh`; el token de `gh` nunca sale. Commit
`git commit --only -- ops_scrum_bridge.py tests/test_ops_scrum_bridge_cve.py`.

## Tarea 5 — `sla_watchdog`: urgent + SLA-BREACH + alerta Telegram muni mínima

**Archivos:** `ops_scrum_bridge.py` (añadir), `tests/test_ops_scrum_bridge_sla.py` (nuevo).

**Contrato:**

```python
UMBRAL_SLA = timedelta(hours=4)
ETIQUETA_SLA = "SLA-BREACH"

def enviar_telegram_muni(texto: str) -> bool
def sla_watchdog(cliente: ClientePlane, mapa: Mapa, ahora: datetime,
                 enviar: Callable[[str], bool] | None = None) -> list[str]
```

Reglas:
- `enviar_telegram_muni`: `_, chat_muni = telegram_bot.cargar_credenciales("muni")`, `_, chat_personal =
  telegram_bot.cargar_credenciales("personal")`; si `not chat_muni` o `chat_muni == chat_personal` → `False` sin
  enviar; si no, `telegram_bot.send_message(texto, "muni")` (llamar por el módulo, `import telegram_bot`).
- `sla_watchdog` (`enviar` por defecto `enviar_telegram_muni`): para cada entrada con `estado != "Done"`:
  `restante = vence_en - ahora`; si `restante >= UMBRAL_SLA` nada; `etapa = "vencida" if restante <= 0 else
  "por_vencer"`; si `etapa in alertas_sla` nada. Si no: `item = cliente.obtener(clave, item_id)`;
  `labels = item["labels"] + [etiqueta_id(clave, ETIQUETA_SLA)]` sin duplicados;
  `cliente.actualizar(clave, item_id, {"priority": "urgent", "labels": labels})`;
  texto = `html.escape` de cada parte: `f"SLA {etapa}: {titulo}\nEstado: {estado}\n{cliente.url_web(clave, item_id)}"`
  (**solo** título, estado y enlace; nada de logs, evidencia ni datos). Si `enviar(texto)` → agrega la etapa a
  `alertas_sla`, guarda el mapa, evento `f"{etapa}:{external_id}"`; si falla → evento
  `f"alerta_fallida:{external_id}"` y no marca (se reintenta en la siguiente corrida; el PATCH es idempotente).

**Test `tests/test_ops_scrum_bridge_sla.py`:**

```python
"""sla_watchdog: tickets abiertos que vencen en <4 h o vencidos -> urgent, SLA-BREACH y aviso muni mínimo."""

from __future__ import annotations

from datetime import datetime, timedelta, timezone

import pytest
from fake_plane import PID_OPS, FakeEjecutar, FakePlane, escribir_env_muni

import ops_scrum_bridge
import plane_muni
import telegram_bot

AHORA = datetime(2026, 11, 26, 10, 0, tzinfo=timezone(timedelta(hours=-3)))


def reporte(ts, issues, severity):
    return {"timestamp": ts.isoformat(), "entity": "muni", "status": "ALERT" if issues else "OK", "summary": "resumen",
            "details": {"docker": {"issues": issues, "errors": [], "severity": severity}, "endpoints": {}}}


@pytest.fixture
def abiertos(aislado):
    escribir_env_muni(aislado["home"])
    fake = FakePlane()
    cliente = plane_muni.ClientePlane(plane_muni.cargar_config("muni"), fake)
    cliente.preparar("ops")
    mapa = ops_scrum_bridge.Mapa().cargar()
    r = reporte(AHORA, ["app-a: exited", "app-b: unhealthy"], {"app-a": "alta", "app-b": "critica"})
    ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, FakeEjecutar())
    por_servicio = {i["external_id"].split(":")[1]: i for i in fake.items.values()}
    return cliente, fake, mapa, por_servicio


def test_sla_watchdog_alerts_on_expiring_plane_tickets(abiertos):
    cliente, fake, mapa, items = abiertos
    enviados: list[str] = []

    def enviar(texto):
        enviados.append(texto)
        return True

    eventos = ops_scrum_bridge.sla_watchdog(cliente, mapa, AHORA + timedelta(hours=1), enviar)
    b, a = items["app-b"], items["app-a"]
    assert eventos == [f"por_vencer:{b['external_id']}"]
    etiqueta = next(e for e in fake.etiquetas[PID_OPS] if e["name"] == "SLA-BREACH")
    assert b["priority"] == "urgent" and b["labels"] == [etiqueta["id"]]
    assert a["priority"] == "medium" and a["labels"] == []
    (texto,) = enviados
    assert "app-b" in texto and "Estado: Todo" in texto and cliente.url_web("ops", b["id"]) in texto
    assert "resumen" not in texto and "docker" not in texto and len(texto.splitlines()) == 3

    assert ops_scrum_bridge.sla_watchdog(cliente, mapa, AHORA + timedelta(hours=1, minutes=30), enviar) == []
    assert len(enviados) == 1

    assert ops_scrum_bridge.sla_watchdog(cliente, mapa, AHORA + timedelta(hours=5), enviar) == [
        f"vencida:{b['external_id']}"
    ]
    assert b["labels"] == [etiqueta["id"]] and len(fake.etiquetas[PID_OPS]) == 1

    eventos = ops_scrum_bridge.sla_watchdog(cliente, mapa, AHORA + timedelta(hours=21), enviar)
    assert eventos == [f"por_vencer:{a['external_id']}"]
    assert ops_scrum_bridge.Mapa().cargar().items[b["external_id"]]["alertas_sla"] == ["por_vencer", "vencida"]


def test_sla_watchdog_ignora_cerrados_y_reintenta_si_telegram_falla(abiertos):
    cliente, fake, mapa, items = abiertos
    t1 = AHORA + timedelta(minutes=30)
    r1 = reporte(t1, ["app-a: exited"], {"app-a": "alta"})
    ops_scrum_bridge.sincronizar_ops(cliente, mapa, r1, t1, FakeEjecutar())
    assert fake.nombre_estado(items["app-b"]["id"]) == "Done"
    enviados: list[str] = []
    t23 = AHORA + timedelta(hours=23)
    eventos = ops_scrum_bridge.sla_watchdog(cliente, mapa, t23, lambda t: enviados.append(t) and False)
    assert eventos == [f"alerta_fallida:{items['app-a']['external_id']}"]
    eventos = ops_scrum_bridge.sla_watchdog(cliente, mapa, t23, lambda t: enviados.append(t) or True)
    assert eventos == [f"por_vencer:{items['app-a']['external_id']}"]
    assert len(enviados) == 2


def test_enviar_telegram_muni_no_usa_chat_personal(aislado, monkeypatch):
    llamadas = []
    monkeypatch.setattr(telegram_bot, "send_message", lambda *a, **k: llamadas.append(a) or True)
    monkeypatch.setenv("TELEGRAM_BOT_TOKEN_MUNI", "no-real")
    assert ops_scrum_bridge.enviar_telegram_muni("x") is False
    monkeypatch.setenv("TELEGRAM_CHAT_ID_MUNI", "-100")
    monkeypatch.setenv("TELEGRAM_CHAT_ID_PERSONAL", "-100")
    assert ops_scrum_bridge.enviar_telegram_muni("x") is False
    assert llamadas == []
    monkeypatch.setenv("TELEGRAM_CHAT_ID_PERSONAL", "-200")
    assert ops_scrum_bridge.enviar_telegram_muni("x") is True
    assert llamadas == [("x", "muni")]
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 5 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_sla.py tests/test_ops_scrum_bridge_cve.py tests/test_ops_scrum_bridge_ops.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check ops_scrum_bridge.py tests/test_ops_scrum_bridge_sla.py'`
Salida esperada: `18 passed` y `All checks passed!`.

**Criterios:** un aviso por etapa y ticket; urgent + etiqueta sin duplicar; el mensaje solo lleva título, estado y
enlace; nunca al chat personal. Commit `git commit --only -- ops_scrum_bridge.py tests/test_ops_scrum_bridge_sla.py`.

## Tarea 6 — CLI con candado y cron en el instalador versionado (desactivado sin plane-muni.env)

**Archivos:** `ops_scrum_bridge.py` (añadir `main`), `install_xeon.py`, `tests/test_ops_scrum_bridge_cli.py`
(nuevo), `XEON-DAEMONS.md` (sección nueva, sin secretos).

**Contrato `main(argv: list[str] | None = None) -> int`:**
- argparse: `--entidad` (por defecto `muni`), grupo exclusivo obligatorio `--sincronizar` | `--sla`.
- Orden: `cfg = plane_muni.cargar_config(args.entidad)` **primero** (personal → `DestinoNoMunicipal`, sin red, sin
  crear directorios de estado). Excepciones `ErrorPlane`, `PermissionError`, `FileNotFoundError`, `ValueError` →
  `print(f"[MUNI SCRUM] error: {type(exc).__name__}")` y return 2 (solo el tipo, nunca el mensaje).
- Luego `muni_healer.con_candado(state_dir("muni")/"plane_bridge"/"bridge.lock", trabajo)`; ocupado (`None`) →
  `print("[MUNI SCRUM] otra instancia en curso")`, return 3.
- `trabajo`: `ahora = datetime.now().astimezone()`; `cliente = construir_cliente(cfg)` (función de módulo:
  `plane_muni.ClientePlane(cfg, plane_muni.Transporte(cfg))`); `mapa = Mapa().cargar()`. `--sincronizar`:
  `preparar("ops")`, `preparar("sec")`; si `ultimo_reporte_ops()` no es `None` → `sincronizar_ops(…, ejecutar)`;
  después `sincronizar_cve(…, ejecutar)`. `--sla`: prepara los dos y `sla_watchdog(cliente, mapa, ahora)`.
  `ejecutar` se busca como global del módulo en tiempo de llamada (para que el test lo sustituya). Imprime
  `[MUNI SCRUM] eventos: N` y los eventos (no contienen datos sensibles). Return 0; si hubo `alerta_fallida` → 2.
  Un `ErrorPlane` dentro del trabajo → mismo manejo que arriba (return 2).

**`install_xeon.py`:**

```python
PLANE_SCRIPT = "ops_scrum_bridge.py"
PLANE_JOBS = [
    ("*/10 * * * *", "--sincronizar", "muni-scrum-bridge"),
    ("*/30 * * * *", "--sla", "muni-sla-watchdog"),
]

def plane_muni_listo(ruta: Path) -> bool      # is_file() y (st_mode & 0o077) == 0

def construir_cron(anterior: str, core: Path, plane_env: Path | None = None) -> tuple[str, list[str]]
```
`plane_env` por defecto `Path.home()/".config"/"ai-core"/"plane-muni.env"` (evaluado en la llamada). Después del
bucle de `JOBS` y antes de `mcp-skill-sync`: si falta `core/PLANE_SCRIPT` → `faltantes.append(PLANE_SCRIPT)`; si no
`plane_muni_listo(plane_env)` → `faltantes.append("plane-muni.env")`; si ambos están, por cada job:
`argv = [python, core/PLANE_SCRIPT, "--entidad", "muni", flag]`, mismo `prefix` flock con
`logs/<log>.lock`, mismo `env PATH=…`, línea `f"{horario} cd {core} && {cmd} >> {logs}/<log>.log 2>&1"` (mismo
formato que los demás). En `main()`, `"scheduled"` incluye `PLANE_SCRIPT` cuando se agendó. `JOBS` no se toca
(el digest diario itera `JOBS`).

**`XEON-DAEMONS.md`:** sección "Puente Scrum municipal (Plane)": qué hace, archivos de estado
(`~/.local/state/ai-core/muni/plane_bridge/mapa.json`), claves de `~/.config/ai-core/plane-muni.env` (0600, sin
valores), cron `*/10` y `*/30`, que sin el archivo el instalador no agenda nada, y la prueba manual
`~/Dev/ai-core/.venv/bin/python ~/Dev/ai-core/ops_scrum_bridge.py --entidad muni --sla`.

**Test `tests/test_ops_scrum_bridge_cli.py`:**

```python
"""CLI del puente (falla cerrado con entidad personal) e instalación del cron desactivada sin plane-muni.env."""

from __future__ import annotations

import json
from datetime import datetime

from fake_plane import FakeEjecutar, FakePlane, escribir_env_muni

import muni_healer
import ops_scrum_bridge
import plane_muni
from install_xeon import BEGIN, construir_cron


def test_main_entidad_personal_falla_cerrado_sin_red(aislado, monkeypatch, capsys):
    escribir_env_muni(aislado["home"])
    construidos = []
    monkeypatch.setattr(ops_scrum_bridge, "construir_cliente", lambda cfg: construidos.append(cfg))
    assert ops_scrum_bridge.main(["--entidad", "personal", "--sincronizar"]) == 2
    assert ops_scrum_bridge.main(["--entidad", "personal", "--sla"]) == 2
    assert construidos == []
    assert "DestinoNoMunicipal" in capsys.readouterr().out
    assert not (aislado["state"] / "personal").exists()
    assert not (aislado["state"] / "muni" / "plane_bridge").exists()


def test_main_sin_config_sale_2(aislado, capsys):
    assert ops_scrum_bridge.main(["--sincronizar"]) == 2
    assert "FileNotFoundError" in capsys.readouterr().out


def test_main_sincroniza_ops_y_cve_con_fake(aislado, monkeypatch, capsys):
    escribir_env_muni(aislado["home"])
    fake = FakePlane()
    monkeypatch.setattr(ops_scrum_bridge, "construir_cliente", lambda cfg: plane_muni.ClientePlane(cfg, fake))
    monkeypatch.setattr(ops_scrum_bridge, "ejecutar", FakeEjecutar())
    monkeypatch.setattr(ops_scrum_bridge, "metricas_host", lambda: "x")
    destino = aislado["reports"] / "muni" / "ops"
    destino.mkdir(parents=True)
    ahora = datetime.now().astimezone()
    reporte = {"timestamp": ahora.isoformat(), "entity": "muni", "status": "ALERT", "summary": "s",
               "details": {"docker": {"issues": ["app-x: exited"], "errors": [], "severity": {"app-x": "alta"}},
                           "endpoints": {}}}
    (destino / f"muni_ops_{ahora.date().isoformat()}.json").write_text(json.dumps(reporte))
    assert ops_scrum_bridge.main(["--sincronizar"]) == 0
    assert ops_scrum_bridge.main(["--sincronizar"]) == 0
    assert len(fake.items) == 1 and len(fake.posts_work_items()) == 1
    assert "creado:app-x" in capsys.readouterr().out


def test_main_candado_ocupado(aislado, monkeypatch):
    escribir_env_muni(aislado["home"])
    monkeypatch.setattr(muni_healer, "con_candado", lambda ruta, funcion: None)
    assert ops_scrum_bridge.main(["--sla"]) == 3


def _core(tmp_path):
    core = tmp_path / "Dev" / "ai-core"
    (core / ".venv" / "bin").mkdir(parents=True)
    (core / ".venv" / "bin" / "python").touch()
    (core / "ops_scrum_bridge.py").touch()
    return core


def test_cron_no_agenda_puente_sin_plane_muni_env(tmp_path):
    cron, faltantes = construir_cron("", _core(tmp_path), plane_env=tmp_path / "no-existe.env")
    assert "ops_scrum_bridge.py" not in cron and "plane-muni.env" in faltantes


def test_cron_no_agenda_puente_con_env_legible_por_otros(tmp_path):
    env = tmp_path / "plane-muni.env"
    env.write_text("X=1\n")
    env.chmod(0o644)
    cron, faltantes = construir_cron("", _core(tmp_path), plane_env=env)
    assert "ops_scrum_bridge.py" not in cron and "plane-muni.env" in faltantes


def test_cron_por_defecto_lee_plane_env_del_home(aislado, tmp_path):
    cron, faltantes = construir_cron("", _core(tmp_path))
    assert "ops_scrum_bridge.py" not in cron and "plane-muni.env" in faltantes


def test_cron_agenda_puente_y_watchdog_con_env_0600(tmp_path):
    env = tmp_path / "plane-muni.env"
    env.write_text("X=1\n")
    env.chmod(0o600)
    core = _core(tmp_path)
    cron, faltantes = construir_cron("", core, plane_env=env)
    lineas = [linea for linea in cron.splitlines() if "ops_scrum_bridge.py" in linea]
    assert len(lineas) == 2
    assert lineas[0].startswith("*/10 * * * * ") and "--sincronizar" in lineas[0]
    assert "muni-scrum-bridge.lock" in lineas[0] and lineas[0].endswith("muni-scrum-bridge.log 2>&1")
    assert lineas[1].startswith("*/30 * * * * ") and "--sla" in lineas[1] and "muni-sla-watchdog.lock" in lineas[1]
    assert all("--entidad muni" in linea and "flock" in linea for linea in lineas)
    assert "plane-muni.env" not in faltantes
    segundo, _ = construir_cron(cron, core, plane_env=env)
    assert segundo == cron and segundo.count(BEGIN) == 1
```

**Verificación:**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge 6 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_cli.py tests/test_xeon_daemons.py && /home/cesar/Dev/ai-core/.venv/bin/ruff check ops_scrum_bridge.py install_xeon.py tests/test_ops_scrum_bridge_cli.py'`
Salida esperada: todos en verde (8 nuevos + los de `test_xeon_daemons.py`, que siguen pasando) y `All checks passed!`.

**Criterios:** `personal` → rc 2 sin red ni directorios; cron solo con `plane-muni.env` 0600; idempotente; JOBS
intacto. Commit `git commit --only -- ops_scrum_bridge.py install_xeon.py tests/test_ops_scrum_bridge_cli.py XEON-DAEMONS.md`.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-scrum-bridge final 'cd /home/cesar/Dev/worktrees/ai-core-plane-scrum-bridge && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q && /home/cesar/Dev/ai-core/.venv/bin/ruff check . && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Esperado: suite completa en verde, **644 passed** (569 de base + 75 nuevos), sin fallos, `All checks passed!`, y los dos escáneres
con salida 0 (salida 1 = hallazgo alto: se corrige, no se silencia). Comprobar además a mano:
`git diff 935ff86 --stat` solo muestra los archivos de las tareas; `grep -rn "100.88.136.51" *.py` solo en
`plane_muni.py` (lista de hosts) y tests; ningún `Co-Authored-By` en `git log 935ff86..`.

## Fuera de alcance

- Desplegar Plane, crear el workspace, los proyectos, estados o etiquetas (carril `plane-graneros`), y generar la
  API key o escribir `~/.config/ai-core/plane-muni.env` real (lo hace César; el puente queda inactivo hasta entonces).
- Ejecutar `install_xeon.py` contra el crontab real, o cualquier corrida contra el Plane real.
- Quitar `--sin-auto-heal` del cron del watcher (carril `ai-core-watcher-autoheal`), producir `merges.jsonl` (carril
  del merge gate) o cambiar `cve-autofix.py`.
- Captura PNG con Playwright y adjuntos binarios en Plane (flujo de adjuntos no confirmado en la doc; host de subida
  distinto; dependencia nueva). Si se quiere, va en otro plan detrás de un flag y solo con URLs del `inventory.yaml`.
- Tech_Radar, PERSONAL-INFRA y cualquier Plane de Hefesto; la rama `feature/claude-plane-radar` no se fusiona.
- Bitácora SLA en hojas (carril `ai-core-cve-sla-ledger`), webhooks, FastAPI, servicios residentes.
- Push, PR y merge.

PLAN_LISTO
