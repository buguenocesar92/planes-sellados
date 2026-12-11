# Plan: Muni_Ops_Watcher v2 con auto-heal activo, auto-promoción planned→activo e inventario completo

Worktree: `/home/cesar/Dev/worktrees/ai-core-watcher-autoheal`, rama `feature/watcher-autoheal`. Entidad: **muni**.
Todos los comandos (incluido `verificar.sh`, cuyo estado se indexa por la ruta del repo) se corren desde el worktree con
`cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q …`.
Lo comprobé: funciona sin `PYTHONPATH` porque `tests/conftest.py:11-12` agrega la raíz a `sys.path`. Línea base:
`569 passed` en la suite completa (2026-11-26).

## Diagnóstico

Leí el código del worktree. Los datos de Docker salen de `docker ps -a --format '{{json .}}'` (solo lectura) del
2026-11-26.

**(1) Auto-heal apagado en producción**
- La línea del cron vive en el instalador versionado `install_xeon.py`, no en `instalar-schedules.sh`, que no menciona
  el watcher. Programación en `install_xeon.py:26` (`*/30 * * * *`). El flag está en `install_xeon.py:82-83`:
  `argv += ["--sin-auto-heal", "--solo-cambios"]`.
- `crontab -l`, línea 38: `… muni_ops_watcher.py --sin-auto-heal --solo-cambios >> …/muni-ops.log`.
- `tests/test_muni_ops_cambios.py:111-121` (`test_cron_generado_observa_cada_media_hora_sin_sanar`) fija hoy el flag.
- Documentación: `XEON-DAEMONS.md:133-134` dice «el cron lo usa, junto a `--sin-auto-heal`».
- El sanador ya existe: `muni_healer.sanar` (`muni_healer.py:125-183`) usa el breaker persistente
  (`muni_healer.py:30-59`, 3 intentos en 900 s). Al agotarse registra `breaker_abierto` con
  `reason="escalar: …"` (`muni_healer.py:181-182`).
- **Brecha de la escalada.** `huella()` (`muni_ops_watcher.py:270-282`) ignora `self_healing`. Supongamos que la
  anomalía ya se avisó en una corrida anterior y el breaker se abre después. Con `--solo-cambios` la huella no cambia
  y no se manda nada a Telegram (`muni_ops_watcher.py:410-412`). La escalada queda callada. El aviso por Telegram muni
  ya pasa por `dispatch_muni` (`muni_ops_watcher.py:413`) y el formateador ya muestra `self_healing`
  (`formateador_daemons.py:547-556`). Basta con que la huella cambie.

**(2) Auto-promoción planned→activo inexistente**
- `check_container_health` solo añade el nombre a `planned_running` (`muni_ops_watcher.py:176-177`). No guarda salud,
  ruta ni servicio Compose, así que no hay con qué promover.
- `tests/test_muni_ops_v2.py:71-76` fija que una sola verificación no promueve. Esa propiedad se conserva: la
  promoción la decide `main` con una racha persistida.
- El `.md` del informe (`muni_ops_watcher.py:384-404`) no muestra `planned_running` ni `unclassified`.
- **Corrección al objetivo:** las notificaciones sí muestran `planned_running`
  (`formateador_daemons.py:216` y `:230-231`). Lo que falta es el `.md` y un aviso de lo promovido.
- `Inventario` es `frozen` (`muni_inventario.py:50-54`). `_validar_servicio` (`muni_inventario.py:189-211`) exige
  `stack` existente. Por eso la promoción se aplica como overlay en memoria (`aplicar`) y no reescribe `inventory.yaml`.
- `entidades.state_dir("muni")` (`entidades.py:37-42`) da el state_dir por entidad. Los tests ya lo aíslan con
  `AI_CORE_STATE_DIR` (`tests/conftest.py:38`).

**(3) Inventario incompleto**
- `config/inventory.yaml:3-8` declara 4 stacks y `:9-28` 19 servicios `active_internal`. No hay ningún `active_prod`
  (comentario en `:2`) y así sigue.
- Hoy el watcher deja **5 sin clasificar**: `inventario-graneros-app-{frankenphp,mariadb,redis,reverb,worker}`. Su
  `working_dir` es `/home/cesar/Dev/muni/inventario-graneros` y solo usan `docker-compose.yml` (label `config_files`).
  Puertos: app `127.0.0.1:8021->8000`, con `/up` que responde 200 (verificado con `curl`); db
  `127.0.0.1:8022->3306`, sin healthcheck. Redis tiene healthcheck con ACL, así que va `docker_health` y no
  `redis-cli ping`. worker y reverb tienen healthcheck y `depends_on: [db, redis]`
  (`~/Dev/muni/inventario-graneros/docker-compose.yml:55-57,103-105,154-156`).
- **`recordatorios-app-*` NO es municipal.** Su `working_dir` es `/home/cesar/Dev/personal/recordatorios`, el remoto
  es `buguenocesar92/recordatorios` y su README dice «MVP de KraftDo SpA … No es un servicio del Estado ni de ningún
  municipio». Es Hefesto. Meterlo al inventario municipal mezclaría entidades, y eso está prohibido. El watcher ya lo
  excluye porque está bajo `personal/` (`muni_ops_watcher.py:71-72`). El plan **lo deja fuera** y agrega tests que lo
  impiden.
- **Contenedores efímeros de test.** `seg-mfa-*` (42), `cve-sym-*`, `fugamem-*`, `seg-int11*`, `mfa1261*`,
  `scaffold-test-*`, etc. no tienen label `com.docker.compose.project.working_dir` ni `ai-core.entity`. Por eso
  `es_municipal("")` devuelve False (`muni_ops_watcher.py:65-66`) y nunca llegan a `inv.clasificar`. Hoy `pw-int11-*`
  no existe en el host. Un patrón `on_demand` para ellos sería configuración muerta: el esquema solo admite
  `on_demand`/`planned` (`muni_inventario.py:16`), no `ignore`, y los nombres cambian a diario. **Decisión:** no se
  agregan patrones. El test de regresión con el snapshot real fija que no aparecen en ninguna salida.
- Verifiqué el inventario propuesto contra el snapshot real: `issues=[]`, `errors=[]`, `identity_mismatch=[]`,
  `unclassified=[]`, `severity={}`, 32 contenedores municipales y 24 activos.

**(4) Fixture del snapshot**
- Ya generé el snapshot anonimizado:
  `.superpowers/minimax/watcher-autoheal/docker_ps_xeon_20261126.jsonl`.
  - 226 filas, porque entre el listado de 224 y la captura aparecieron 2 contenedores.
  - Solo conserva `ID` (secuencial falso), `Names`, `State`, `HealthStatus` y 4 labels: `project`, `working_dir`,
    `service` y `ai-core.entity`.
  - `/home/cesar/Dev` se reemplazó por `@DEV@` y `/home/cesar` por `@HOME@`. Sin imágenes, puertos, IPs, montajes ni
    comandos. `grep -c cesar` da 0.
- `test_inventory_silences_on_demand_and_planned_containers` ya existe (`tests/test_muni_ops_v2.py:55-68`) y pasa. Se
  conserva intacto y entra en las verificaciones.

- **Decisión del arquitecto (prevalece sobre las tareas de abajo):** `inventario-graneros` está en desarrollo activo
  por otra sesión (hace `docker compose stop/up` a menudo). Con el auto-heal activo, un `active_internal` pelearía con
  ese trabajo. Por eso sus 5 contenedores se clasifican como **on_demand** (patrón `inventario-graneros-*` o el
  mecanismo on_demand equivalente del esquema), no como services `active_internal`: no generan anomalía si están
  exited y el healer nunca los toca. Los tests de la Tarea que los agrega deben afirmar eso (clasificados como
  on_demand, 0 anomalías, y el healer no emite acciones sobre ellos). Promoverlos a active_internal es una decisión
  posterior de César.

## Patrones de diseño (Refactoring Guru)

**No.** La promoción son cuatro funciones puras sobre un dict y un overlay del `Inventario`. Hay un solo caso de uso y
no hay acoplamiento probado que justifique un patrón.

## Tarea 1 — Inventario completo y regresión con el snapshot real

**Archivos**
- `config/inventory.yaml` (editar)
- `tests/fixtures/docker_ps_xeon_20261126.jsonl` (copiar, no editar):
  `cp .superpowers/minimax/watcher-autoheal/docker_ps_xeon_20261126.jsonl tests/fixtures/`
- `tests/test_muni_ops_snapshot.py` (nuevo)
- `tests/test_muni_inventario.py` (actualizar `test_inventario_real_contiene_exactamente_las_decisiones_de_cesar`)

**Cambio exacto en `config/inventory.yaml`**

Después de la línea del stack `plataforma`, añadir:

```yaml
  inventario: {working_dir: ~/Dev/muni/inventario-graneros, project: inventario-graneros, compose_files: [docker-compose.yml]}
  # Stack sin servicios: solo permite la auto-promoción de rrhh-graneros-* (planned) cuando corra sano.
  rrhh: {working_dir: ~/Dev/muni/rrhh-graneros, project: rrhh-graneros, compose_files: [docker-compose.yml]}
```

Antes de `patterns:`, al final de `services:`, añadir:

```yaml
  inventario-graneros-app-mariadb: {lifecycle: active_internal, stack: inventario, service: db, level: 1, probe: {type: tcp, port: 3306, banner: true}}
  inventario-graneros-app-redis: {lifecycle: active_internal, stack: inventario, service: redis, level: 1, probe: {type: docker_health}}
  inventario-graneros-app-frankenphp: {lifecycle: active_internal, stack: inventario, service: app, level: 3, depends_on: [inventario-graneros-app-mariadb, inventario-graneros-app-redis], probe: {type: http, url: "http://127.0.0.1:8021/up"}}
  inventario-graneros-app-worker: {lifecycle: active_internal, stack: inventario, service: worker, level: 3, depends_on: [inventario-graneros-app-mariadb, inventario-graneros-app-redis], probe: {type: docker_health}}
  inventario-graneros-app-reverb: {lifecycle: active_internal, stack: inventario, service: reverb, level: 3, depends_on: [inventario-graneros-app-mariadb, inventario-graneros-app-redis], probe: {type: docker_health}}
```

No tocar `patterns:`. No agregar nada de `recordatorios` ni de `personal/` (salvo `cas`, que ya existe).

**Test nuevo `tests/test_muni_ops_snapshot.py` (escribir primero, debe fallar con 5 `unclassified`)**

```python
from __future__ import annotations

import json
import subprocess
from pathlib import Path

import muni_ops_watcher as watcher
from muni_inventario import cargar_inventario

AI_CORE = Path(__file__).resolve().parent.parent
FIXTURE = AI_CORE / "tests" / "fixtures" / "docker_ps_xeon_20261126.jsonl"
REAL = AI_CORE / "config" / "inventory.yaml"
# Rutas legadas ~/Dev/<x> que en el Xeon tienen proyecto homónimo en ~/Dev/muni (se aceptan como municipales).
LEGADOS_MUNICIPALES = ("network_discovery", "dahua-reports")
EFIMEROS = ("seg-mfa-", "cve-sym-", "fugamem-", "seg-int11", "mfa1261", "scaffold-test-", "admiring_brown")
INVENTARIO = {
    "inventario-graneros-app-frankenphp",
    "inventario-graneros-app-mariadb",
    "inventario-graneros-app-redis",
    "inventario-graneros-app-reverb",
    "inventario-graneros-app-worker",
}


def _preparar(aislado, monkeypatch, tmp_path):
    home = aislado["home"]
    for nombre in LEGADOS_MUNICIPALES:
        (home / "Dev" / "muni" / nombre).mkdir(parents=True, exist_ok=True)
    salida = FIXTURE.read_text(encoding="utf-8").replace("@DEV@", str(home / "Dev")).replace("@HOME@", str(home))
    monkeypatch.setattr(watcher, "_docker_ps", lambda: subprocess.CompletedProcess([], 0, salida, ""))
    config = {
        "municipal_root": (home / "Dev" / "muni").resolve(),
        "legacy_dev_root": (home / "Dev").resolve(),
        "endpoints": {},
        "timeout": 5,
        "self_healing": True,
        "alivio_state_dir": tmp_path / "sin-alivio",
    }
    return config, salida


def test_fixture_anonimizado_sin_rutas_reales():
    texto = FIXTURE.read_text(encoding="utf-8")
    assert len(texto.splitlines()) == 226
    assert "cesar" not in texto
    for fila in texto.splitlines():
        assert set(json.loads(fila)) == {"HealthStatus", "ID", "Labels", "Names", "State"}


def test_snapshot_real_del_xeon_no_produce_anomalias_falsas(aislado, monkeypatch, tmp_path):
    config, _ = _preparar(aislado, monkeypatch, tmp_path)
    res = watcher.check_container_health(config, cargar_inventario(REAL))
    assert res["issues"] == []
    assert res["errors"] == []
    assert res["identity_mismatch"] == []
    assert res["unclassified"] == []
    assert res["planned_running"] == []
    assert res["severity"] == {}
    assert len(res["containers"]) == 32
    assert {n for n in res["containers"] if n.startswith("inventario-graneros-")} == INVENTARIO
    assert watcher.estado_operaciones(res, {"x": {"status": "OK"}}) == "OK"
    texto = json.dumps(res)
    assert "recordatorios" not in texto  # Hefesto: nunca entra al vigilante municipal
    for prefijo in EFIMEROS:
        assert prefijo not in texto


def test_inventario_real_no_contiene_nada_de_hefesto():
    inv = cargar_inventario(REAL)
    assert all("recordatorios" not in str(s.working_dir) for s in inv.stacks.values())
    assert inv.clasificar("recordatorios-app-redis") == "sin_clasificar"
    personales = {n for n, s in inv.stacks.items() if "/personal/" in str(s.working_dir)}
    assert personales == {"cas"}  # única excepción nominal documentada en el YAML
```

**Cambio en `tests/test_muni_inventario.py::test_inventario_real_contiene_exactamente_las_decisiones_de_cesar`**

Reemplazar las líneas `assert len(activos) == 19` y
`assert {s.stack for s in inv.activos()} == {"seguridad", "ferias-api", "cas", "plataforma"}` por:

```python
    assert len(activos) == 24
    assert {s.stack for s in inv.activos()} == {"seguridad", "ferias-api", "cas", "plataforma", "inventario"}
    assert inv.servicios["inventario-graneros-app-worker"].depends_on == (
        "inventario-graneros-app-mariadb",
        "inventario-graneros-app-redis",
    )
    assert inv.servicios["inventario-graneros-app-frankenphp"].probe == {
        "type": "http", "url": "http://127.0.0.1:8021/up"}
    assert str(inv.stacks["rrhh"].working_dir).endswith("Dev/muni/rrhh-graneros")
    assert not any(s.stack == "rrhh" for s in inv.servicios.values())
```

Deja intacto el resto del test.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal 1 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_snapshot.py tests/test_muni_inventario.py "tests/test_muni_ops_v2.py::test_inventory_silences_on_demand_and_planned_containers"'
```
Salida esperada: todo `passed`, 0 failed. El rojo previo se registra con `--rojo`, antes de editar el YAML:
`test_snapshot_real_del_xeon_no_produce_anomalias_falsas` falla con `unclassified` de 5 elementos.

**Aceptación:** 24 activos, 0 `active_prod`, nada de `personal/recordatorios`, fixture idéntico al de `.superpowers`
(`cmp` sale 0).

## Tarea 2 — Módulo `muni_promocion.py` (racha persistida y overlay)

**Archivos:** `muni_promocion.py` (nuevo, ≤ 110 líneas) y `tests/test_muni_promocion.py` (nuevo).

**Contrato**

```python
ARCHIVO = "muni_ops_promociones.json"
UMBRAL = 2
VERSION = 1

def ruta_por_defecto() -> Path:           # entidades.state_dir("muni") / ARCHIVO
def vacio() -> dict:                       # {"version": 1, "rachas": {}, "promovidos": {}}
def cargar(ruta: Path) -> dict:
    """Ausente → vacio(). Ilegible o mal formado → ValueError (falla cerrado, NUNCA reescribe el archivo).
    Válido: dict con version == 1 (no bool); rachas: dict[str, int>=1, no bool];
    promovidos: dict[str, dict] con claves EXACTAS {"stack", "service", "since"}, todas texto no vacío."""
def guardar(ruta: Path, estado: dict) -> None:   # daemon_common.guardar_json (atómico)
def aplicar(inv: Inventario, estado: dict) -> Inventario:
    """Devuelve un Inventario NUEVO: el YAML más cada promovido como
    Servicio(nombre, "active_internal", stack, service, level=3, probe={"type": "docker_health"}, depends_on=()).
    Solo si: el nombre NO está ya en inv.servicios (el YAML manda), inv.clasificar(nombre) == "planned"
    (quitar el patrón del YAML anula la promoción) y el stack existe en inv.stacks. No muta `inv`."""
def actualizar(estado: dict, inv: Inventario, candidatos: dict[str, dict[str, str]], ahora: str,
               umbral: int = UMBRAL) -> list[str]:
    """candidatos: {nombre: {"working_dir": str, "service": str}}, que son los planned running+healthy de esta
    corrida. Muta `estado` y devuelve los recién promovidos, ordenados.
    Un candidato cuenta solo si: no está ya promovido, inv.clasificar(nombre) == "planned", service no vacío y
    Path(working_dir).resolve() coincide con el working_dir.resolve() de un stack declarado (ese es el stack).
    Racha nueva = racha previa + 1. Si llega a `umbral`, pasa a promovidos {"stack", "service", "since": ahora}.
    Las rachas de quien NO fue candidato válido en esta corrida se borran (deben ser corridas SEGUIDAS)."""
```

El nivel 3 sin `depends_on` es deliberado. No se adivinan dependencias, y un servicio sin healthcheck nunca está
`healthy`, así que nunca se autopromueve.

**Test `tests/test_muni_promocion.py` (completo)**

```python
from __future__ import annotations

import pytest

import muni_promocion as promo
from muni_inventario import Inventario, Servicio, Stack

PROMOVIDO = "rrhh-graneros-app-worker"


def inventario(tmp_path):
    return Inventario(
        {"seg-app": Servicio("seg-app", "active_internal", "seg", "app", 3, {"type": "docker_health"})},
        {
            "seg": Stack(tmp_path / "Dev/muni/seg", "seg", ("docker-compose.yml",)),
            "rrhh": Stack(tmp_path / "Dev/muni/rrhh-graneros", "rrhh-graneros", ("docker-compose.yml",)),
        },
        (("rrhh-graneros-*", "planned"), ("escaneo-*", "planned"), ("seg-*", "planned"), ("web-*", "on_demand")),
    )


def cand(tmp_path, servicio="worker", ruta="Dev/muni/rrhh-graneros"):
    return {"working_dir": str(tmp_path / ruta), "service": servicio}


def test_estado_ausente_es_vacio(tmp_path):
    assert promo.cargar(tmp_path / "no.json") == {"version": 1, "rachas": {}, "promovidos": {}}


@pytest.mark.parametrize("contenido", [
    "truncado",
    "[]",
    '{"version": 2, "rachas": {}, "promovidos": {}}',
    '{"version": true, "rachas": {}, "promovidos": {}}',
    '{"version": 1, "rachas": {"a": "x"}, "promovidos": {}}',
    '{"version": 1, "rachas": {"a": 0}, "promovidos": {}}',
    '{"version": 1, "rachas": {}, "promovidos": {"a": {"stack": "s"}}}',
    '{"version": 1, "rachas": {}, "promovidos": {"a": {"stack": "s", "service": "", "since": "t"}}}',
    '{"version": 1, "rachas": {}, "promovidos": {"a": {"stack": "s", "service": "w", "since": "t", "x": 1}}}',
])
def test_estado_corrupto_falla_cerrado_sin_sobrescribir(tmp_path, contenido):
    ruta = tmp_path / "p.json"
    ruta.write_text(contenido)
    with pytest.raises(ValueError):
        promo.cargar(ruta)
    assert ruta.read_text() == contenido


def test_dos_corridas_sanas_seguidas_promueven(tmp_path):
    inv, estado = inventario(tmp_path), promo.vacio()
    candidatos = {PROMOVIDO: cand(tmp_path)}
    assert promo.actualizar(estado, inv, candidatos, "t1") == []
    assert estado["rachas"] == {PROMOVIDO: 1}
    assert promo.actualizar(estado, inv, candidatos, "t2") == [PROMOVIDO]
    assert estado["rachas"] == {}
    assert estado["promovidos"] == {PROMOVIDO: {"stack": "rrhh", "service": "worker", "since": "t2"}}
    assert promo.actualizar(estado, inv, candidatos, "t3") == []  # no se re-promueve ni re-avisa


def test_una_corrida_sin_salud_reinicia_la_racha(tmp_path):
    inv, estado = inventario(tmp_path), promo.vacio()
    candidatos = {PROMOVIDO: cand(tmp_path)}
    promo.actualizar(estado, inv, candidatos, "t1")
    promo.actualizar(estado, inv, {}, "t2")
    assert estado["rachas"] == {}
    assert promo.actualizar(estado, inv, candidatos, "t3") == []
    assert estado["rachas"] == {PROMOVIDO: 1} and estado["promovidos"] == {}


def test_sin_stack_declarado_o_sin_servicio_no_se_promueve(tmp_path):
    inv, estado = inventario(tmp_path), promo.vacio()
    candidatos = {
        "escaneo-archivos-clamav": cand(tmp_path, ruta="Dev/muni/escaneo-archivos"),
        "rrhh-graneros-app-redis": cand(tmp_path, servicio=""),
        "rrhh-graneros-app-impostor": cand(tmp_path, ruta="Dev/personal/impostor"),
    }
    for _ in range(3):
        assert promo.actualizar(estado, inv, candidatos, "t") == []
    assert estado == promo.vacio()


def test_lo_que_no_es_planned_no_se_promueve(tmp_path):
    inv, estado = inventario(tmp_path), promo.vacio()
    candidatos = {
        "web-app": cand(tmp_path, servicio="app"),
        "seg-app": cand(tmp_path, servicio="app", ruta="Dev/muni/seg"),  # ya es servicio del YAML
        "nuevo-app": cand(tmp_path, servicio="app"),
    }
    for _ in range(3):
        assert promo.actualizar(estado, inv, candidatos, "t") == []
    assert estado == promo.vacio()


def test_aplicar_agrega_activo_interno_con_sonda_docker_health(tmp_path):
    inv = inventario(tmp_path)
    estado = promo.vacio() | {"promovidos": {PROMOVIDO: {"stack": "rrhh", "service": "worker", "since": "t"}}}
    nuevo = promo.aplicar(inv, estado)
    s = nuevo.servicios[PROMOVIDO]
    assert (s.lifecycle, s.stack, s.service, s.level, s.probe, s.depends_on) == (
        "active_internal", "rrhh", "worker", 3, {"type": "docker_health"}, ())
    assert nuevo.clasificar(PROMOVIDO) == "active_internal"
    assert PROMOVIDO in {x.nombre for x in nuevo.activos()}
    assert PROMOVIDO not in inv.servicios  # no muta el inventario original
    assert nuevo.patrones == inv.patrones and nuevo.stacks == inv.stacks


def test_aplicar_ignora_promociones_que_el_yaml_ya_no_respalda(tmp_path):
    inv = inventario(tmp_path)
    estado = promo.vacio() | {"promovidos": {
        "rrhh-graneros-app-x": {"stack": "inexistente", "service": "x", "since": "t"},
        "web-app": {"stack": "rrhh", "service": "app", "since": "t"},       # on_demand en el YAML
        "otro-app": {"stack": "rrhh", "service": "app", "since": "t"},      # sin patrón planned
        "seg-app": {"stack": "rrhh", "service": "otro", "since": "t"},      # el YAML manda
    }}
    nuevo = promo.aplicar(inv, estado)
    assert nuevo.servicios == inv.servicios
    assert nuevo.servicios["seg-app"].service == "app"


def test_guardar_y_cargar_ida_y_vuelta(tmp_path):
    ruta = tmp_path / "sub" / "p.json"
    estado = promo.vacio() | {"rachas": {"a": 1},
                              "promovidos": {PROMOVIDO: {"stack": "rrhh", "service": "worker", "since": "t"}}}
    promo.guardar(ruta, estado)
    assert promo.cargar(ruta) == estado


def test_ruta_por_defecto_vive_en_el_state_dir_muni(aislado):
    assert promo.ruta_por_defecto() == aislado["state"] / "muni" / "muni_ops_promociones.json"
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal 2 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_promocion.py && ruff check muni_promocion.py tests/test_muni_promocion.py'
```
Salida esperada: todo `passed` y `All checks passed!`.

**Aceptación:** solo usa stdlib, `entidades.state_dir` y `daemon_common.guardar_json`. No llama a subprocess, Docker
ni la red.

## Tarea 3 — Integración en el watcher: candidatos, promoción, `.md` informativo y huella que escala

**Archivos:** `muni_ops_watcher.py`, `tests/test_muni_ops_v2.py` (agregar tests) y `tests/test_muni_ops_cambios.py`
(agregar un test).

**Cambios exactos en `muni_ops_watcher.py`**
1. `import muni_promocion as promocion`.
2. `check_container_health`:
   - Inicializar `"planned_healthy": {}` en `resultado` (junto a `planned_running`, `:125`).
   - En la rama `if ciclo == "planned":` (`:176-177`), si `state == "running" and health == "healthy"`, hacer
     `resultado["planned_healthy"][nombre] = {"working_dir": wd, "service": labels.get("com.docker.compose.service", "")}`.
3. `main`, dentro del `try`:
   - Tras `inv = cargar_inventario(ruta_inv)`:
     `ruta_promos = promocion.ruta_por_defecto()`, `estado_promos = promocion.cargar(ruta_promos)` e
     `inv = promocion.aplicar(inv, estado_promos)`. Si el archivo está corrupto se lanza `ValueError`, el informe
     queda en ERROR y no se sana, igual que con un inventario ilegible.
   - Tras `docker = check_container_health(config, inv)`:
     `candidatos = docker.pop("planned_healthy", {})` y `docker["promoted"] = []`.
   - Al comienzo de `if not docker["errors"]:`, guardar `antes = json.dumps(estado_promos, sort_keys=True)` y llamar
     `docker["promoted"] = promocion.actualizar(estado_promos, inv, candidatos, fecha.isoformat())`.
     `promocion.guardar(ruta_promos, estado_promos)` solo si cambió el `json.dumps` respecto de `antes`. Después,
     `docker["planned_running"] = [n for n in docker.get("planned_running", []) if n not in docker["promoted"]]`.
4. `.md`: después del bucle de endpoints (`:389-390`) y antes de «Auto-recuperación», agregar la sección
   `## Informativo` cuando haya algo. Va con líneas `- Promovidos a active_internal: a, b`,
   `- Propuestas de promoción (planned en ejecución): …` y `- Sin clasificar: …`, leídas con `.get(..., [])`.
5. `huella`: agregar al dict `base` estas dos claves:
   - `"promoted": sorted(docker.get("promoted", []))`
   - `"escalated": sorted(a.get("container", "") for a in details.get("self_healing", []) if isinstance(a, dict) and a.get("action") == "breaker_abierto")`

   El `isinstance` es necesario porque `tests/test_muni_ops_cambios.py:28` pasa `self_healing: [1]`.

**Tests nuevos en `tests/test_muni_ops_v2.py`** (al final; el import de `Stack` ya existe en `:12`)

```python
def fila_svc(nombre, ruta, servicio, state="running", health="healthy"):
    return json.dumps({"Names": nombre, "State": state, "HealthStatus": health, "ID": f"id-{nombre}",
                       "Labels": f"com.docker.compose.project.working_dir={ruta},com.docker.compose.service={servicio}"})


PLANNED = "rrhh-graneros-app-worker"


def test_check_expone_planned_sanos_con_ruta_y_servicio(monkeypatch, entorno):
    rrhh = entorno["dev"] / "muni/rrhh-graneros"
    docker(monkeypatch, activo(entorno), fila_svc(PLANNED, rrhh, "worker"),
           fila_svc("rrhh-graneros-app-redis", rrhh, "redis", health="starting"))
    res = watcher.check_container_health(entorno["config"], entorno["inv"])
    assert res["planned_healthy"] == {PLANNED: {"working_dir": str(rrhh), "service": "worker"}}
    assert res["planned_running"] == ["rrhh-graneros-app-redis", PLANNED]
    assert res["issues"] == []


def test_main_promueve_tras_dos_corridas_sanas_y_avisa(monkeypatch, entorno, aislado):
    rrhh = entorno["dev"] / "muni/rrhh-graneros"
    entorno["inv"].stacks["rrhh"] = Stack(rrhh, "rrhh-graneros", ("docker-compose.yml",))
    docker(monkeypatch, activo(entorno), fila_svc(PLANNED, rrhh, "worker"))
    enviados = []
    monkeypatch.setattr(watcher, "dispatch_muni",
                        lambda *a: enviados.append(a) or {"delivery_status": "COMPLETE", "event_id": "e"})
    assert watcher.main(["--solo-cambios"]) == 0
    primero = informe(entorno)["details"]["docker"]
    assert primero["promoted"] == [] and primero["planned_running"] == [PLANNED]
    md = next(entorno["ops"].glob("muni_ops_*.md")).read_text()
    assert "## Informativo" in md and f"Propuestas de promoción (planned en ejecución): {PLANNED}" in md
    assert watcher.main(["--solo-cambios"]) == 0
    segundo = informe(entorno)["details"]["docker"]
    assert segundo["promoted"] == [PLANNED]
    assert PLANNED not in segundo["planned_running"]
    assert "planned_healthy" not in segundo
    assert len(enviados) == 2  # la promoción cambia la huella: se avisa aunque no haya anomalías
    md = next(entorno["ops"].glob("muni_ops_*.md")).read_text()
    assert f"Promovidos a active_internal: {PLANNED}" in md
    estado = json.loads((aislado["state"] / "muni" / "muni_ops_promociones.json").read_text())
    assert estado["promovidos"][PLANNED]["stack"] == "rrhh"
    assert entorno["inv"].clasificar(PLANNED) == "planned"  # el inventario del YAML no se reescribe
    assert watcher.main(["--sin-notificar"]) == 0
    tercero = informe(entorno)["details"]["docker"]
    assert tercero["planned_running"] == [] and tercero["promoted"] == []
    assert PLANNED in tercero["containers"] and tercero["issues"] == []


def test_promociones_corruptas_es_error_y_no_sana(monkeypatch, entorno, aislado):
    ruta = aislado["state"] / "muni" / "muni_ops_promociones.json"
    ruta.parent.mkdir(parents=True)
    ruta.write_text("truncado")
    monkeypatch.setattr(healer, "sanar", lambda *_a, **_k: pytest.fail("no debe sanar"))
    docker(monkeypatch, activo(entorno))
    assert watcher.main(["--sin-notificar"]) == 2
    assert informe(entorno)["status"] == "ERROR"
    assert ruta.read_text() == "truncado"


def test_main_solo_cambios_avisa_cuando_se_abre_el_breaker(monkeypatch, entorno):
    docker(monkeypatch, activo(entorno))
    monkeypatch.setattr(healer, "evaluar", lambda _inv: {ACTIVO: "sonda_fallida"})
    monkeypatch.setattr(watcher, "_docker_logs", lambda *_a: "")
    acciones = [
        [{"container": ACTIVO, "action": "restart", "success": False, "reason": "sonda_fallida"}],
        [{"container": ACTIVO, "action": "breaker_abierto", "success": False, "reason": "escalar: sonda_fallida"}],
    ]
    monkeypatch.setattr(healer, "sanar", lambda *_a, **_k: acciones.pop(0))
    enviados = []
    monkeypatch.setattr(watcher, "dispatch_muni",
                        lambda *a: enviados.append(a) or {"delivery_status": "COMPLETE", "event_id": "e"})
    assert watcher.main(["--solo-cambios"]) == 1
    assert watcher.main(["--solo-cambios"]) == 1
    assert len(enviados) == 2
    assert "breaker_abierto" in json.dumps(enviados[1], ensure_ascii=False)
```

**Test nuevo en `tests/test_muni_ops_cambios.py`**

```python
def test_huella_escala_con_breaker_abierto_y_con_promociones():
    base = {"docker": {"issues": ["a: sonda_fallida"], "errors": []}, "endpoints": {}}
    abierto = base | {"self_healing": [{"container": "a", "action": "breaker_abierto", "success": False,
                                        "reason": "escalar: sonda_fallida"}]}
    reinicio = base | {"self_healing": [{"container": "a", "action": "restart", "success": False, "reason": "x"}]}
    assert watcher.huella("ALERT", abierto) != watcher.huella("ALERT", base)
    assert watcher.huella("ALERT", reinicio) == watcher.huella("ALERT", base)
    sano = {"docker": {"issues": [], "errors": []}, "endpoints": {}}
    promovido = {"docker": {"issues": [], "errors": [], "promoted": ["p"]}, "endpoints": {}}
    assert watcher.huella("OK", promovido) != watcher.huella("OK", sano)
```

`test_planned_corriendo_propone_promocion_sin_aplicarla` (`tests/test_muni_ops_v2.py:71`) sigue igual y debe seguir
verde.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal 3 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_v2.py tests/test_muni_ops_cambios.py tests/test_muni_ops_watcher.py tests/test_muni_ops_identidad.py tests/test_muni_ops_snapshot.py tests/test_muni_promocion.py && ruff check muni_ops_watcher.py'
```
Salida esperada: todo `passed`, 0 failed, y `All checks passed!`.

## Tarea 4 — El digest muestra lo promovido como informativo

**Archivos:** `formateador_daemons.py` y `tests/test_muni_ops_formato.py` (agregar un test).

**Cambios**
- En `parsear_muni_ops` (`formateador_daemons.py:209-218`), agregar `"promoted": list(docker.get("promoted", []))`.
- En `_lineas_informativas_muni` (`:225-234`), agregar primero
  `if data["promoted"]: lineas.append("Promovidos a active_internal (auto-promoción): " + ", ".join(data["promoted"]))`.
  Sigue siendo texto plano: cada canal escapa lo suyo.

**Test**

```python
def test_digest_muestra_promovidos_como_informativo_escapado():
    details = {
        "docker": {"containers": {}, "issues": [], "errors": [], "without_healthcheck": [],
                   "on_demand_stopped": [], "planned_running": [], "unclassified": [], "promoted": ["rrhh-<i>"]},
        "endpoints": {"a": {"status": "OK", "http_status": 200}},
    }
    tg, correo, doc, _ = formatear_para_canales("Muni_Ops_Watcher", "OK", "resumen", details, "muni", "", "")
    for texto in (tg, correo, doc):
        assert "Promovidos a active_internal (auto-promoción)" in texto
    assert "rrhh-<i>" not in tg and "rrhh-<i>" not in correo
    assert "rrhh-&lt;i&gt;" in tg
    assert "Anomalías detectadas" not in tg


def test_digest_de_informe_antiguo_sin_promoted_no_falla():
    details = {"docker": {"containers": {}, "issues": [], "errors": []},
               "endpoints": {"a": {"status": "OK", "http_status": 200}}}
    tg, _, _, _ = formatear_para_canales("Muni_Ops_Watcher", "OK", "resumen", details, "muni", "", "")
    assert "Promovidos" not in tg
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal 4 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_formato.py tests/test_formateador_digest.py'
```
Salida esperada: todo `passed` (no se lintea `formateador_daemons.py`: trae un BLE001 previo en `:124`).

## Tarea 5 — Auto-heal activo en el cron versionado y documentación

**Archivos:** `install_xeon.py`, `tests/test_muni_ops_cambios.py` y `XEON-DAEMONS.md`.

**Cambios**
- `install_xeon.py:83`: `argv += ["--solo-cambios"]`. Se quita `--sin-auto-heal`; el auto-heal es el default del
  watcher (`muni_ops_watcher.py:302-308`).
- `tests/test_muni_ops_cambios.py`: renombrar `test_cron_generado_observa_cada_media_hora_sin_sanar` a
  `test_cron_generado_observa_cada_media_hora_y_sana` y reemplazar la aserción de la línea 120 por:

```python
    assert "muni_ops_watcher.py --solo-cambios >>" in muni[0]
    assert "--sin-auto-heal" not in cron
```

  El resto del test queda igual (incluido `assert "--s" not in ops[0]`).
- `XEON-DAEMONS.md`:
  - En `:133-134`, cambiar «(el cron lo usa, junto a `--sin-auto-heal`)» por «(el cron lo usa; el auto-heal va activo)».
  - Añadir, tras el párrafo de auto-recuperación (`:170-181`), un párrafo **Escalada**: si se abre el breaker
    (`breaker_abierto`), la huella cambia y el aviso sale por los canales muni (Telegram incluido) aunque la anomalía
    ya se hubiera avisado.
  - Añadir un párrafo **Auto-promoción**. Un contenedor `planned` que corre `healthy` 2 corridas seguidas, cuyo
    `working_dir` coincide con un stack declarado en `inventory.yaml`, se promueve a `active_internal` (sonda
    `docker_health`, nivel 3, sin dependencias). La promoción queda en `~/.local/state/ai-core/muni/muni_ops_promociones.json`,
    sin reescribir el YAML, y se avisa como informativo. El YAML manda: declarar el servicio o quitar el patrón
    `planned` anula la promoción. Para despromover a mano se borra la entrada de ese JSON. Un archivo corrupto deja
    el informe en ERROR y no se reescribe.
  - Añadir una línea que explique que `recordatorios-*` es de Hefesto (`personal/`) y nunca entra al inventario
    municipal.

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal 5 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_cambios.py tests/test_muni_ops_watcher.py tests/test_xeon_daemons.py && ! grep -n -- "--sin-auto-heal" install_xeon.py'
```
Salida esperada: todo `passed` y ninguna coincidencia de grep (salida 0 del `!`).

## Verificación final

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh watcher-autoheal final 'cd /home/cesar/Dev/worktrees/ai-core-watcher-autoheal && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q && ruff check muni_promocion.py muni_ops_watcher.py install_xeon.py tests/test_muni_promocion.py tests/test_muni_ops_snapshot.py tests/test_muni_ops_v2.py tests/test_muni_ops_cambios.py tests/test_muni_ops_formato.py tests/test_muni_inventario.py && cmp tests/fixtures/docker_ps_xeon_20261126.jsonl .superpowers/minimax/watcher-autoheal/docker_ps_xeon_20261126.jsonl && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```
Salida esperada: suite completa en verde (línea base 569 + los nuevos), `ruff` limpio en los archivos tocados (`ruff check .` ya trae 10 errores previos ajenos, uno en `formateador_daemons.py:124`, por eso ese archivo no se lintea aquí), `cmp` sin salida y ambos
escáneres con salida 0. Hoy los dos escáneres salen 0 sobre la base. Con salida 1, se corrige el hallazgo alto.

## Fuera de alcance

- **Reinstalar el cron real.** No forma parte de la construcción. Va como paso post-merge, cuando el código esté en el
  checkout `~/Dev/ai-core` desplegado. Primero `bash ~/Dev/setup_xeon_daemons.sh --seco` para revisar que la línea de
  `muni_ops_watcher.py` ya no lleva `--sin-auto-heal`, y después `bash ~/Dev/setup_xeon_daemons.sh`. No editar
  `crontab` a mano.
- No se agrega `recordatorios-app-*`: es Hefesto (`~/Dev/personal/recordatorios`). Si César lo quiere vigilado, va en
  un vigilante personal aparte, nunca en el municipal.
- No se agregan patrones para contenedores efímeros de test ni un ciclo de vida `ignore`. Ya quedan fuera por no
  tener `working_dir` Compose. El snapshot lo fija.
- No se crea ningún `active_prod` (la producción vive en AncondaWeb).
- La promoción automática no deduce `depends_on`, sondas HTTP/TCP ni niveles distintos de 3. Para eso, una persona
  declara el servicio en `inventory.yaml`.
- No hay CLI de despromoción (se borra la entrada del JSON). No hay `compose up`, ni creación de redes, ni borrado de
  contenedores.
- No se toca `muni_healer.py` ni el breaker (3/15 min), ni el resto de daemons, ni Plane, ni el merge gate.
- Push, PR y merge siguen el gitflow (feature→develop) y no forman parte de esta construcción.

PLAN_LISTO
