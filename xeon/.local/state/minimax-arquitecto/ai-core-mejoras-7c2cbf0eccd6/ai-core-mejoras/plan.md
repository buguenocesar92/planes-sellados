# Plan: mejoras de ai-core (sanador municipal, ledger CVE, puente Scrum, ruff)

- Slug: `ai-core-mejoras` · Rama: `feature/mejoras-1127` (desde `origin/feature/delta-cve-y-hunter-seguridad` 933d447)
- Worktree: `/home/cesar/Dev/worktrees/ai-core-mejoras`
- Python de los tests: `/home/cesar/Dev/ai-core/.venv/bin/python` (3.11: nada de sintaxis exclusiva de 3.12)
- Línea base medida hoy: `pytest -q tests` = 740 passed; `ruff check .` (ruff 0.15.22 del PATH) = 10 errores;
  `.venv/bin/ruff check .` (0.17.2) = verde.
- Entidad: solo `muni` y código común. Ningún test usa Docker real, red ni credenciales (el `conftest.py` lo impide).
- Los cinco archivos de test de este plan fueron ejecutados contra el HEAD (rojos por la razón correcta) y contra
  un prototipo desechable fuera del repo (verdes, sin romper ningún test existente salvo el que la Tarea 2 elimina).

## Diagnóstico

Todo lo de abajo se leyó en el worktree o se midió en el sistema vivo en modo solo lectura (27-nov).

### D1. El sanador reinició keycloak mientras arrancaba (evidencia en vivo, hoy 14:30)

- `~/Dev/reports/muni/ops/muni_ops_2026-11-27.json` (corrida 14:30:01): issue `plataforma-graneros-keycloak: starting`,
  endpoint `DOWN (ConnectionResetError)` y acción `{"action": "restart", "success": true, "reason": "sonda_fallida"}`.
- `docker inspect`: `plataforma-graneros-kc-db` StartedAt `17:29:29Z` (otra sesión la recreó 38 s antes) y
  `plataforma-graneros-keycloak` StartedAt `17:30:17Z` (el reinicio del sanador). `healer_state.json` registra el
  intento en `1795800607` = 14:30:07.
- Causa: `muni_healer.py:78-79` devuelve `sonda_fallida` para todo contenedor cuya sonda no responde, sin mirar si
  está arrancando; `muni_ops_watcher.py:196-197` mete `starting` en `issues` y `:366-370` lo pasa a `sanar`.
  `muni_docker.py:17-23` (`_FORMATO`) no pide `State.StartedAt`, así que el sanador no puede saber la edad.
- Agravante: `muni_healer.py:159-178` reintenta hasta 3 veces en la MISMA corrida con `espera=30` s. Un servicio que
  tarda más de 30 s en arrancar (keycloak) recibe tres reinicios seguidos, cada uno interrumpiendo el arranque
  anterior, y termina en `breaker_abierto` sin haber estado nunca caído.

### D2. «No pude verificar» se trata como «está caído»

- `muni_docker.py:213-221`: las sondas `pg_isready` y `redis` corren por `docker exec`; si el exec no llega a
  correr (`TimeoutExpired`/`OSError` → `DockerNoVerificable` en `:50-53`), el `except Exception` de `:220` lo
  convierte en `False` → `sonda_fallida` → reinicio de una base sana en un host con memoria justa. Contradice la
  definición de la propia excepción (`:26-27`: «no permite concluir nada»).
- `muni_healer.py:87` (`evaluar`), `:105`, `:137` y `:172` llaman a `md.inspeccionar` sin capturar: un timeout de
  UN contenedor (o de `docker restart`, `muni_docker.py:93-94`, 30 s) aborta toda la corrida;
  `muni_ops_watcher.py:394-396` la reduce a `ERROR` con `details = {"error": "DockerNoVerificable"}`: se pierden el
  estado de los otros 31 contenedores, las acciones ya hechas y la sanación de los servicios siguientes.
- Sobre la candidata «keycloak, kc-db y mariadb sin healthcheck»: verificado y solo parcialmente cierto. Hoy
  `keycloak`, `kc-db`, `ferias-api-…-mariadb` y `cas-…-postgres` tienen healthcheck (`healthy`); solo
  `seguridad-graneros-app-mariadb` reporta `health=none`. Las sondas del inventario (`config/inventory.yaml:14-32`)
  son adecuadas: http a `/realms/master` para keycloak, `pg_isready` para kc-db y tcp con banner a la IP del
  contenedor para mariadb. El hueco real no es la sonda sino D1 y D2.

### D3. El breaker no retiene nada entre ciclos y la traza del sanador se pierde

- `muni_healer.py:31`: `ventana=900` s. El cron corre cada 30 min (`install_xeon.py:26`, y el crontab vivo). Entre
  dos corridas siempre pasaron 1800 s > 900 s: el breaker nunca «recuerda». Un servicio roto de forma permanente
  recibe 3 reinicios cada 30 min (144 al día) y, como la huella (`muni_ops_watcher.py:275-293`) no cambia, Telegram
  solo avisa la primera vez. El escalamiento sí existe (acción `breaker_abierto`, `formateador_daemons.py:550-557`,
  huella `:287-291`): lo que falla es la ventana.
- `muni_healer.py:114,116,119,121`: se ignora el `bool` de `md.conectar/iniciar/reiniciar`. Un `docker restart`
  con rc≠0 se anota igual que uno correcto; `muni_ops_watcher.py:430-431` ya sabe mostrar `act["detail"]`, pero
  nadie lo escribe.
- `muni_ops_watcher.py:405-406`: el informe es `muni_ops_<fecha>.json` y se sobrescribe cada 30 min. La acción de
  las 14:30 desaparece a las 15:00; `muni-ops.log` solo guarda conteos («1 acciones (1 reinicios, 1 con éxito)»),
  sin el contenedor. No queda traza durable de qué reinició el sanador ni cuándo.

### D4. El ledger SLA de CVE acumula incidentes que nadie cerrará y oculta sus propios errores

- `~/.local/state/ai-core/muni/cve-sla-ledger.json` (hoy): 257 incidentes, 241 `ABIERTO`; **162 son de 18
  worktrees** de `inventario-graneros-wt/*` (repos «dominio», «base-verde», «acta-exportador»…) y 7 de
  `ferias-api-despliegue-20261026`. `cve_sla_ledger.py:121-122` los guarda por basename.
- La rama `feature/cve-watcher-exclusiones` (otra sesión, commit 4978cab, ya en uso: log 12:44 «worktree enlazado
  omitido») deja de auditarlos. Pero `cve_sla_ledger.py:327` solo remedia si el repo está en `repos_ok`: un repo
  que desaparece de los resultados queda `ABIERTO` para siempre, pasa a `VENCIDO` a las 168 h (4-dic) y contamina
  `KPI_Dashboard`. Además `:279-285` sigue consultando a GitHub cada día por 19 repos que no existen.
- `cve_sla_ledger.py:243-259`: un JSON ilegible «se parte vacío» y `:364` (`guardar`) lo sobrescribe: se pierden
  todas las `fecha_deteccion` (los relojes del SLA vuelven a cero) y la secuencia de IDs. El sanador ya resolvió el
  mismo caso al revés (`muni_healer.py:22-23`, falla cerrado).
- `cve_sla_ledger.py:366` devuelve `{"ok", "ledger", "kpi"}` sin `error`; `cve_watcher.py:1619` busca `error` y
  siempre registra `RESPUESTA_NO_CONFIRMADA`. En `cve-watcher.log` del 27-nov 06:05 la línea de `CVE_Estado` dice
  `NO_CONFIGURADA: falta la credencial de Google` y la del ledger, para la misma causa, `RESPUESTA_NO_CONFIRMADA`.

### D5. Un ticket borrado a mano en Plane detiene el puente Scrum para siempre

- `plane_muni.py:307-311` y `:301-305`: cualquier HTTP distinto del esperado es `ErrorPlane`, incluido el 404.
- `ops_scrum_bridge.py:261,279,438,447,487,547,552`: esas llamadas no se capturan; `main` (`:573`, `:609-613`)
  imprime `[MUNI SCRUM] error: ErrorPlane` y sale 2. La entrada sigue en `mapa.json` con estado abierto, así que
  cada corrida (cada 10 min, `install_xeon.py:34-35`) tropieza con el mismo ticket y no sincroniza nada más: ni
  Ops, ni CVE, ni alertas de SLA. Reproducido con `tests/fake_plane.py` (los 8 tests de la Tarea 5 fallan hoy con
  `ErrorPlane: Plane respondió HTTP 404`). El puente aún no está agendado (falta `plane-muni.env`): se corrige
  antes de activarlo.

### D6. `ruff check .` en rojo con el ruff del PATH

- ruff 0.15.22 (`/home/cesar/.local/bin/ruff`) marca 10 errores: `BLE001` en `formateador_daemons.py:124`,
  `open_source_hunter.py:73,79,130,296`, `release_radar.py:201,205`, `xeon_notifier.py:438,506`, y `S310` en
  `open_source_hunter.py:170` (el `noqa` está en la línea 171, una más abajo de donde ruff lo reporta).
- ruff 0.17.2 (el del venv) no los marca porque exime los `except Exception` que registran con `exc_info`. Los
  nueve manejadores ya registran el fallo: no hay falla silenciosa que corregir, hay que dejar constancia de la
  excepción a la regla para que ambas versiones den verde.

### Revisado y sin tarea (para no repetir el análisis)

- `muni_inventario.py` y `muni_promocion.py`: validación estricta y falla cerrada; sin hallazgos.
- `install_xeon.py`: sin hallazgos que justifiquen cambio.
- Logs: `muni-ops.log` y `daily-digest.log` sin trazas de excepción; el `ERROR` diario «La entidad personal apunta
  a la credencial de Google municipal» y el «Código de salida: 2» del CVE watcher son configuración de la entidad
  personal (falta su credencial), no un defecto de código: se informa, no se toca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cinco correcciones locales sobre funciones existentes
  (dos motivos nuevos en una tabla de escalas, tres parámetros de configuración, un estado más en el ledger y una
  subclase de excepción). El breaker ya es un Circuit Breaker y no cambia de forma; introducir State o Strategy
  para dos ramas nuevas sería sobre-ingeniería.

## Reglas para el constructor

- Transcribe los tests TAL CUAL están aquí (archivo nuevo por tarea). No los adaptes para que pasen.
- Orden estricto 1 → 5 (las tareas 2 y 3 tocan los mismos archivos). Un commit local por tarea con
  `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No toques `cve_watcher.py` ni `entidades.py` (los lleva la rama `feature/cve-watcher-exclusiones`), ni nada de
  `.superpowers/` salvo lo que escriben los scripts de la skill.
- No hagas push, PR, ni toques cron, timers o contenedores. No ejecutes `docker`.
- Cada verificación se registra con `verificar.sh`; primero el rojo (`--rojo`), después el verde.

## Tarea 1 — `ruff check .` en verde con las dos versiones de ruff

**Archivos:** `formateador_daemons.py`, `open_source_hunter.py`, `release_radar.py`, `xeon_notifier.py`.
Ningún cambio de comportamiento: solo comentarios `noqa` con su motivo.

**Test primero (rojo hoy, sale 1 con «Found 10 errors»):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 1 --rojo 'ruff check .'
```

**Cambio exacto** (agregar el comentario al final de la línea indicada; los números son del HEAD 933d447):

| Archivo:línea | Línea actual | Comentario a agregar |
|---|---|---|
| `formateador_daemons.py:124` | `except Exception:` | `# noqa: BLE001 - el detalle es opcional: se registra y se sigue con lo cargado` |
| `open_source_hunter.py:73` | `except Exception:` | `# noqa: BLE001 - token opcional: se registra y se prueba la fuente siguiente` |
| `open_source_hunter.py:79` | `except Exception:` | `# noqa: BLE001 - token opcional: se registra y se sigue sin token` |
| `open_source_hunter.py:130` | `except Exception:` | `# noqa: BLE001 - historial ilegible: se registra y se parte vacío` |
| `open_source_hunter.py:170` | `req = urllib.request.Request(url, headers=headers)` | `# noqa: S310 (host fijo)` |
| `open_source_hunter.py:296` | `except Exception as exc:` | `# noqa: BLE001 - una búsqueda fallida se registra y no detiene las demás` |
| `release_radar.py:201` y `:205` | `except Exception:` | `# noqa: BLE001 - la hoja es un canal secundario: se registra y el ciclo sigue` |
| `xeon_notifier.py:438` | `except Exception:` | `# noqa: BLE001 - reintento de respaldo: se registra y se devuelve el fallo original` |
| `xeon_notifier.py:506` | `except Exception:` | `# noqa: BLE001 - el formateador nunca debe impedir la entrega: formato de respaldo` |

Dos espacios antes de `#`. El `noqa: S310` que ya existe en `open_source_hunter.py:171` se conserva.

**Verificación (verde):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 1 'ruff check . && /home/cesar/Dev/ai-core/.venv/bin/ruff check . && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
```

Salida esperada: `All checks passed!` dos veces y `740 passed`.

**Criterios:** las dos versiones de ruff dan verde sobre todo el repo; `git diff --stat` muestra solo esos
cuatro archivos y únicamente líneas con `noqa`; ningún `except` cambia de tipo ni de cuerpo.

## Tarea 2 — El sanador no actúa sobre lo que está arrancando ni sobre lo que no pudo verificar

**Archivos:** `muni_docker.py`, `muni_healer.py`, `tests/test_muni_healer.py` (solo borrar un test),
`tests/test_muni_healer_arranque.py` (nuevo).

**Contratos**

1. `muni_docker._FORMATO` agrega al final el campo `"started_at":{{json .State.StartedAt}}` (el test exige
   esa subcadena exacta). `Contenedor` gana el campo `started_at: str = ""` (último, con valor por defecto:
   los tests existentes lo construyen con 6 argumentos posicionales). `inspeccionar` lo llena con
   `str(datos.get("started_at") or "")`.
2. `muni_docker.sondear`: un `DockerNoVerificable` (el `docker exec` de `pg_isready`/`redis` no llegó a
   correr) se **propaga**; cualquier otra excepción sigue siendo `False` (timeout o rechazo de http/tcp = caída).
3. `muni_healer`:
   - Constante `GRACIA_ARRANQUE = 120` (segundos) y función `_ahora() -> float` que devuelve `time.time()`
     (los tests la sustituyen con `monkeypatch.setattr(healer, "_ahora", ...)`; toda lectura del reloj para la
     gracia pasa por ella).
   - Un contenedor está «en arranque» si `state == "running"` y (`health == "starting"` **o**
     `0 <= _ahora() - inicio < GRACIA_ARRANQUE`, con `inicio` = `datetime.fromisoformat(started_at)`). Una
     fecha vacía, ilegible, `0001-01-01T00:00:00Z` o futura **no** concede gracia. Python 3.11 ya acepta los 9
     decimales y la `Z` de Docker.
   - `verificar`: después de identidad y redes (sin cambios), si la sonda lanza `DockerNoVerificable` devuelve
     `"no_verificable"`; si la sonda responde devuelve `None` (aunque esté en arranque); si no responde
     devuelve `"en_arranque"` cuando aplica la gracia y `"sonda_fallida"` en caso contrario.
   - `_ESCALAS` suma `"en_arranque": "en_arranque"` y `"no_verificable": "no_verificable"`: se anotan con
     `success=False`, **no** ejecutan Docker y **no** consumen intentos del breaker (igual que `ausente`).
   - `evaluar` y `sanar`: un `DockerNoVerificable` de `md.inspeccionar` para UN servicio equivale al motivo
     `"no_verificable"` de ese servicio; no aborta la corrida. `md.redes_existentes()` fallando sí sigue
     propagándose (sin redes no se puede concluir nada de nadie): `test_docker_no_verificable_es_error_y_no_sana`
     no cambia.
   - En el bucle de reintentos de `sanar`: (a) si `_actuar` lanza `DockerNoVerificable` (p. ej. `docker
     restart` agotó el tiempo) se anota `{"action": "no_verificable", "success": False, "reason": "docker no
     respondió: <motivo>"}` y se deja de reintentar ese servicio en esta corrida; el intento ya quedó persistido
     en el breaker antes de actuar. (b) si tras una acción la verificación termina en `en_arranque` o
     `no_verificable`, se anota la acción con `success=False`, a continuación se anota la escala
     correspondiente y **no** se reintenta en esta corrida ni se registra otro intento en el breaker.
4. En `tests/test_muni_healer.py` se **elimina** `test_intento_se_persiste_antes_de_actuar`: afirmaba que la
   excepción aborta la sanación, que es justo el defecto D2. Su garantía útil («el intento se persiste antes de
   actuar») la conserva `test_docker_que_no_responde_al_reiniciar_queda_anotado_y_la_corrida_sigue`. Ningún otro
   test existente se modifica.

**Test primero** — crear `tests/test_muni_healer_arranque.py` con este contenido exacto:

```python
"""El sanador no actúa sobre lo que está arrancando ni sobre lo que no pudo verificar."""

from __future__ import annotations

import json
import subprocess

import pytest

import muni_docker as md
import muni_healer as healer
from muni_inventario import Inventario, Servicio, Stack

DB, KC, VW = "plataforma-graneros-kc-db", "plataforma-graneros-keycloak", "plataforma-graneros-vaultwarden"
AHORA = 1_795_800_607.0  # 2026-11-27 14:30:07 -03: el reinicio real de keycloak mientras arrancaba
AHORA_ISO = "2026-11-27T17:30:07.000000000Z"
RECIEN = "2026-11-27T17:29:29.582232562Z"  # 38 s antes (StartedAt real de kc-db)
PASADA_LA_GRACIA = "2026-11-27T17:27:00.000000000Z"  # 187 s antes
VIEJO = "2026-11-27T10:00:00.000000000Z"


class Mundo:
    def __init__(self, monkeypatch, tmp_path):
        self.llamadas: list[tuple[str, str]] = []
        self.estado = {n: "running" for n in (DB, KC, VW)}
        self.health = {n: "none" for n in self.estado}
        self.inicio = {n: VIEJO for n in self.estado}
        self.vivos = set(self.estado)
        self.revive = True
        self.sonda_no_verificable: set[str] = set()
        self.inspect_caido: set[str] = set()
        self.ruta = str(tmp_path)
        sonda = {"type": "docker_health"}
        self.inv = Inventario(
            {
                DB: Servicio(DB, "active_internal", "s", "kc_db", 1, sonda),
                KC: Servicio(KC, "active_internal", "s", "keycloak", 3, sonda, (DB,)),
                VW: Servicio(VW, "active_internal", "s", "vaultwarden", 3, sonda),
            },
            {"s": Stack(tmp_path, "p", ("docker-compose.yml",))},
            (),
        )
        monkeypatch.setattr(md, "inspeccionar", self.inspeccionar)
        monkeypatch.setattr(md, "redes_existentes", lambda: {"red": "id1"})
        monkeypatch.setattr(md, "redes_declaradas", lambda *_a: frozenset({"red"}))
        monkeypatch.setattr(md, "sondear", self.sondear)
        monkeypatch.setattr(md, "iniciar", lambda n: self.actua("start", n))
        monkeypatch.setattr(md, "reiniciar", lambda n: self.actua("restart", n))
        monkeypatch.setattr(healer, "_ahora", lambda: AHORA)

    def inspeccionar(self, n):
        if n in self.inspect_caido:
            raise md.DockerNoVerificable(f"docker inspect {n}: TimeoutExpired")
        return md.Contenedor(
            state=self.estado[n], health=self.health[n], networks={"red": "id1"}, working_dir=self.ruta,
            id=f"id-{n}", ips={}, started_at=self.inicio[n],
        )

    def sondear(self, servicio, contenedor, *_a, **_k):
        if servicio.nombre in self.sonda_no_verificable:
            raise md.DockerNoVerificable("docker exec: TimeoutExpired")
        return bool(contenedor and contenedor.state == "running" and servicio.nombre in self.vivos)

    def actua(self, verbo, n):
        self.llamadas.append((verbo, n))
        self.estado[n] = "running"
        self.inicio[n] = AHORA_ISO
        if self.revive:
            self.vivos.add(n)
        return True


@pytest.fixture
def mundo(monkeypatch, tmp_path):
    return Mundo(monkeypatch, tmp_path)


@pytest.fixture
def breaker(tmp_path):
    return healer.Breaker(tmp_path / "healer_state.json", reloj=lambda: 1000.0)


def sanar(mundo, breaker, afectados):
    return healer.sanar(mundo.inv, set(afectados), breaker, espera=0, dormir=lambda _s: None)


def pares(acciones):
    return [(a["container"], a["action"]) for a in acciones]


def test_no_reinicia_un_contenedor_con_health_starting(mundo, breaker):
    # Caso real del 27-nov 14:30: keycloak en `starting` (kc-db recién recreada) y el sanador lo reinició.
    mundo.health[KC] = "starting"
    mundo.vivos.discard(KC)
    assert healer.evaluar(mundo.inv) == {KC: "en_arranque"}
    acciones = sanar(mundo, breaker, [KC])
    assert mundo.llamadas == []
    assert acciones == [{"container": KC, "action": "en_arranque", "success": False, "reason": "en_arranque"}]
    assert not breaker.ruta.exists(), "esperar un arranque no consume intentos del breaker"


def test_arranque_reciente_sin_healthcheck_espera_y_bloquea_al_dependiente(mundo, breaker):
    # seguridad-graneros-app-mariadb no tiene healthcheck: su única señal de arranque es StartedAt.
    mundo.inicio[DB] = RECIEN
    mundo.vivos -= {DB, KC}
    acciones = sanar(mundo, breaker, [KC])
    assert mundo.llamadas == []
    assert pares(acciones) == [(DB, "en_arranque"), (KC, "bloqueado_por_dependencia")]


def test_un_contenedor_que_ya_responde_esta_sano_aunque_acabe_de_arrancar(mundo):
    mundo.inicio[KC] = RECIEN
    mundo.health[KC] = "starting"
    assert healer.evaluar(mundo.inv) == {}


@pytest.mark.parametrize("health", ["none", "unhealthy"])
def test_pasada_la_gracia_si_se_reinicia(mundo, breaker, health):
    mundo.inicio[KC] = PASADA_LA_GRACIA
    mundo.health[KC] = health
    mundo.vivos.discard(KC)
    acciones = sanar(mundo, breaker, [KC])
    assert mundo.llamadas == [("restart", KC)]
    assert acciones == [{"container": KC, "action": "restart", "success": True, "reason": "sonda_fallida"}]


@pytest.mark.parametrize("inicio", ["", "no-es-fecha", "0001-01-01T00:00:00Z", "2026-11-27T18:30:07.000000000Z"])
def test_fecha_de_inicio_ilegible_o_futura_no_concede_gracia(mundo, breaker, inicio):
    mundo.inicio[KC] = inicio
    mundo.vivos.discard(KC)
    acciones = sanar(mundo, breaker, [KC])
    assert mundo.llamadas == [("restart", KC)]
    assert acciones[0]["reason"] == "sonda_fallida"


def test_arranque_lento_tras_el_reinicio_no_encadena_tres_reinicios(mundo, breaker):
    mundo.vivos.discard(KC)
    mundo.revive = False  # keycloak tarda más que la espera en responder
    acciones = sanar(mundo, breaker, [KC])
    assert mundo.llamadas == [("restart", KC)]
    assert pares(acciones) == [(KC, "restart"), (KC, "en_arranque")]
    assert not any(a["success"] for a in acciones)
    assert json.loads(breaker.ruta.read_text())["attempts"][KC] == [1000.0]


def test_sonda_que_no_pudo_correr_no_es_una_caida(mundo, breaker):
    mundo.sonda_no_verificable.add(DB)
    assert healer.evaluar(mundo.inv) == {DB: "no_verificable"}
    acciones = sanar(mundo, breaker, [DB])
    assert mundo.llamadas == []
    assert acciones == [{"container": DB, "action": "no_verificable", "success": False, "reason": "no_verificable"}]
    assert not breaker.ruta.exists()


def test_inspect_caido_de_un_servicio_no_aborta_la_evaluacion_ni_la_sanacion(mundo, breaker):
    mundo.inspect_caido.add(DB)
    mundo.vivos.discard(VW)
    assert healer.evaluar(mundo.inv) == {DB: "no_verificable", VW: "sonda_fallida"}
    acciones = sanar(mundo, breaker, [DB, VW])
    assert mundo.llamadas == [("restart", VW)]
    assert pares(acciones) == [(DB, "no_verificable"), (VW, "restart")]


def test_docker_que_no_responde_al_reiniciar_queda_anotado_y_la_corrida_sigue(mundo, breaker, monkeypatch):
    mundo.vivos -= {DB, VW}

    def reiniciar(n):
        if n == DB:
            raise md.DockerNoVerificable("docker restart: TimeoutExpired")
        return mundo.actua("restart", n)

    monkeypatch.setattr(md, "reiniciar", reiniciar)
    acciones = sanar(mundo, breaker, [DB, VW])
    assert pares(acciones) == [(DB, "no_verificable"), (VW, "restart")]
    assert acciones[0]["success"] is False and acciones[1]["success"] is True
    intentos = json.loads(breaker.ruta.read_text())["attempts"]
    assert intentos[DB] == [1000.0], "el intento se persiste antes de actuar"


# ------------------------------------------------------------------ muni_docker


def contenedor(**k):
    base = {"state": "running", "health": "none", "networks": {"p_red": "id1"}, "working_dir": "/srv",
            "id": "abc", "ips": {"p_red": "10.0.0.2"}}
    return md.Contenedor(**(base | k))


def servicio(probe):
    return Servicio("svc", "active_internal", "s", "db", 1, probe)


@pytest.mark.parametrize("tipo", ["pg_isready", "redis"])
def test_sonda_por_exec_que_no_llega_a_correr_es_no_verificable(monkeypatch, tipo):
    def cuelga(argv, **_k):
        raise subprocess.TimeoutExpired(argv, 10)

    monkeypatch.setattr(subprocess, "run", cuelga)
    with pytest.raises(md.DockerNoVerificable):
        md.sondear(servicio({"type": tipo}), contenedor())


def test_sonda_de_red_que_falla_sigue_siendo_caida(monkeypatch):
    def cae(*_a):
        raise TimeoutError

    monkeypatch.setattr(md, "_tcp", cae)
    monkeypatch.setattr(md, "_http", cae)
    assert md.sondear(servicio({"type": "tcp", "port": 3306, "banner": True}), contenedor()) is False
    assert md.sondear(servicio({"type": "http", "url": "http://127.0.0.1:8180/realms/master"}), contenedor()) is False


def test_inspeccionar_expone_la_fecha_de_inicio(monkeypatch):
    datos = {"state": "running", "health": "starting", "networks": {}, "working_dir": "/srv", "id": "abc"}

    def docker(salida):
        monkeypatch.setattr(subprocess, "run", lambda argv, **_k: subprocess.CompletedProcess(argv, 0, salida, ""))

    docker(json.dumps(datos | {"started_at": RECIEN}))
    assert md.inspeccionar("x").started_at == RECIEN
    docker(json.dumps(datos))
    assert md.inspeccionar("x").started_at == ""
    assert '"started_at":{{json .State.StartedAt}}' in md._FORMATO
    assert contenedor().started_at == ""
```

**Rojo (hoy: 16 failed, 1 passed):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 2 --rojo '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_healer_arranque.py'
```

**Verificación (verde):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 2 '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_healer_arranque.py tests/test_muni_healer.py tests/test_muni_docker.py tests/test_muni_docker_real.py tests/test_muni_ops_v2.py && ruff check . && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
```

Salida esperada: verde; la suite completa da `756 passed` (740 − 1 eliminado + 17).

**Criterios:** ningún `docker start/restart` sobre un contenedor `starting` o iniciado hace menos de 120 s;
como máximo un reinicio por servicio y corrida cuando el arranque es lento; un inspect o exec que no responde no
reinicia nada ni aborta la corrida; el breaker no pierde ni gana intentos por esperar.

## Tarea 3 — Breaker efectivo entre ciclos, detalle del fallo de Docker y bitácora durable del sanador

**Archivos:** `muni_ops_watcher.py`, `muni_healer.py`, `muni_ops_watcher.toml` (solo un comentario),
`XEON-DAEMONS.md` (una línea), `tests/test_muni_ops_traza.py` (nuevo).

**Contratos**

1. `muni_ops_watcher.cargar_configuracion` devuelve dos claves nuevas leídas de `[self_healing]`:
   - `breaker_window` ← `breaker_window_seconds`, por defecto `21600` (6 h); entero entre `1800` y
     `86400`. El mínimo es el período del cron: una ventana menor no retiene nada (defecto D3).
   - `breaker_max` ← `breaker_max_attempts`, por defecto `3`; entero entre `1` y `10`.
   - `bool`, `float`, texto o fuera de rango → `ValueError` (falla cerrado, como el resto de la función).
2. `muni_ops_watcher._sanar` construye `healer.Breaker(destino / "healer_state.json", maximo=…, ventana=…)`
   con `config.get("breaker_window", 21600)` y `config.get("breaker_max", 3)` (los tests existentes inyectan
   un `config` sin esas claves). La firma de `healer.Breaker` y sus valores por defecto **no cambian**
   (`tests/test_muni_healer.py` sigue probando la ventana de 900 s de la clase).
3. `muni_healer`: cuando `md.reiniciar`, `md.iniciar` o `md.conectar` devuelven `False`, la acción
   anotada lleva además la clave `"detail"` con el texto exacto `"docker restart devolvió error"`,
   `"docker start devolvió error"` o `"docker network connect devolvió error"`. Con rc 0 la clave no existe.
   El éxito sigue decidiéndolo solo la sonda. `muni_ops_watcher.py:430-431` ya la muestra en el `.md`.
4. Bitácora: después de `guardar_json(path, report)`, si `details["self_healing"]` (ya redactado por
   `redactar_datos`) no está vacío, se agrega una línea JSON por acción a
   `<informes>/muni/ops/healer_history.jsonl`: `{"timestamp": fecha.isoformat(), **accion}`,
   `ensure_ascii=False`. Solo se agrega (`O_APPEND`), el archivo se crea con modo `0600` y sin acciones no
   se crea. Un error de escritura se trata igual que el del informe (se propaga).
5. `muni_ops_watcher.toml`: agregar un comentario que documente las dos claves opcionales (sin activarlas: el
   test exige que el TOML real siga dando 21600 y 3). `XEON-DAEMONS.md`: una línea que nombre
   `healer_history.jsonl` y la ventana de 6 h.

**Test primero** — crear `tests/test_muni_ops_traza.py` con este contenido exacto:

```python
"""Breaker efectivo entre ciclos del cron, detalle del fallo de Docker y bitácora durable del sanador."""

from __future__ import annotations

import json
import subprocess
from datetime import datetime
from pathlib import Path

import pytest
from test_muni_healer import APP, Mundo

import muni_docker as md
import muni_healer as healer
import muni_ops_watcher as watcher
from muni_inventario import Inventario, Servicio, Stack

ACTIVO = "seguridad-graneros-app-frankenphp"
BASE_TOML = 'timeout_seconds = 5\n[docker]\nmunicipal_root = "~/Dev/muni"\nlegacy_dev_root = "~/Dev"\n'
RESTART = {"container": ACTIVO, "action": "restart", "success": True, "reason": "sonda_fallida"}


@pytest.fixture
def entorno(aislado, monkeypatch):
    dev = aislado["dev"]
    (dev / "muni" / "seguridad-graneros").mkdir(parents=True)
    tipo = {"type": "http", "url": "http://127.0.0.1:8071/up"}
    inv = Inventario(
        {ACTIVO: Servicio(ACTIVO, "active_internal", "s", "app", 3, tipo)},
        {"s": Stack(dev / "muni/seguridad-graneros", "seguridad-graneros", ("docker-compose.yml",))},
        (),
    )
    config = {"municipal_root": dev / "muni", "legacy_dev_root": dev, "endpoints": {}, "timeout": 5,
              "self_healing": True, "alivio_state_dir": aislado["state"] / "alivio"}
    fila = json.dumps({"Names": ACTIVO, "State": "running", "HealthStatus": "healthy", "ID": f"id-{ACTIVO}",
                       "Labels": f"com.docker.compose.project.working_dir={dev / 'muni/seguridad-graneros'}"})
    monkeypatch.setattr(watcher, "cargar_configuracion", lambda *_a: config)
    monkeypatch.setattr(watcher, "cargar_inventario", lambda *_a: inv)
    monkeypatch.setattr(watcher, "_endpoint_status", lambda *_a: 200)
    monkeypatch.setattr(watcher, "_docker_ps", lambda: subprocess.CompletedProcess([], 0, fila, ""))
    monkeypatch.setattr(watcher, "_docker_logs", lambda *_a: "")
    monkeypatch.setattr(healer, "evaluar", lambda _inv: {ACTIVO: "sonda_fallida"})
    return {"config": config, "ops": aislado["reports"] / "muni" / "ops"}


def escribir_toml(tmp_path, extra=""):
    ruta = tmp_path / "watcher.toml"
    ruta.write_text(BASE_TOML + extra, encoding="utf-8")
    return ruta


def historia(entorno):
    ruta = entorno["ops"] / "healer_history.jsonl"
    return [json.loads(linea) for linea in ruta.read_text(encoding="utf-8").splitlines()]


# ------------------------------------------------------------------ breaker


def test_ventana_del_breaker_por_defecto_cubre_varios_ciclos_del_cron(tmp_path):
    config = watcher.cargar_configuracion(escribir_toml(tmp_path))
    assert (config["breaker_window"], config["breaker_max"]) == (21600, 3)
    real = watcher.cargar_configuracion(Path(watcher.__file__).with_suffix(".toml"))
    assert (real["breaker_window"], real["breaker_max"]) == (21600, 3)


def test_ventana_y_maximo_del_breaker_son_configurables(tmp_path):
    extra = "[self_healing]\nbreaker_window_seconds = 3600\nbreaker_max_attempts = 2\n"
    config = watcher.cargar_configuracion(escribir_toml(tmp_path, extra))
    assert (config["breaker_window"], config["breaker_max"], config["self_healing"]) == (3600, 2, True)


@pytest.mark.parametrize(
    "linea",
    [
        "breaker_window_seconds = 900",  # menor que el período del cron (*/30): el breaker no retendría nada
        "breaker_window_seconds = 1799",
        "breaker_window_seconds = 86401",
        "breaker_window_seconds = true",
        'breaker_window_seconds = "3600"',
        "breaker_max_attempts = 0",
        "breaker_max_attempts = 11",
        "breaker_max_attempts = 2.5",
    ],
)
def test_configuracion_del_breaker_invalida_falla_cerrado(tmp_path, linea):
    with pytest.raises(ValueError):
        watcher.cargar_configuracion(escribir_toml(tmp_path, f"[self_healing]\n{linea}\n"))


@pytest.mark.parametrize(
    "config, esperado", [({}, (21600, 3)), ({"breaker_window": 7200, "breaker_max": 2}, (7200, 2))]
)
def test_main_arma_el_breaker_con_la_configuracion(monkeypatch, entorno, config, esperado):
    entorno["config"].update(config)
    vistos = []

    def sanar(inv, afectados, breaker, **_k):
        vistos.append((breaker.ventana, breaker.maximo))
        return []

    monkeypatch.setattr(healer, "sanar", sanar)
    assert watcher.main(["--sin-notificar"]) == 1
    assert vistos == [esperado]


# ------------------------------------------------------------------ detalle del fallo de Docker


@pytest.fixture
def mundo(monkeypatch, tmp_path):
    return Mundo(monkeypatch, tmp_path)


@pytest.fixture
def breaker(tmp_path):
    return healer.Breaker(tmp_path / "healer_state.json", reloj=lambda: 1000.0)


def sanar(mundo, breaker, afectados):
    return healer.sanar(mundo.inv, set(afectados), breaker, espera=0, dormir=lambda _s: None)


def test_docker_que_devuelve_error_deja_el_detalle_en_la_accion(mundo, breaker, monkeypatch):
    mundo.cae(APP)
    mundo.revive.discard(APP)
    monkeypatch.setattr(md, "reiniciar", lambda n: mundo.llamadas.append(("restart", n)) or False)
    acciones = sanar(mundo, breaker, [APP])
    reinicios = [a for a in acciones if a["action"] == "restart"]
    assert len(reinicios) == 3
    assert all(a["detail"] == "docker restart devolvió error" and a["success"] is False for a in reinicios)
    assert acciones[-1]["action"] == "breaker_abierto" and "detail" not in acciones[-1]


def test_start_y_connect_con_error_tambien_dejan_detalle(mundo, breaker, monkeypatch):
    mundo.cae(APP, "exited")
    mundo.revive.discard(APP)
    monkeypatch.setattr(md, "iniciar", lambda _n: False)
    assert sanar(mundo, breaker, [APP])[0]["detail"] == "docker start devolvió error"


def test_accion_con_rc_cero_no_lleva_detalle(mundo, breaker):
    mundo.cae(APP)
    acciones = sanar(mundo, breaker, [APP])
    assert acciones == [{"container": APP, "action": "restart", "success": True, "reason": "sonda_fallida"}]


# ------------------------------------------------------------------ bitácora durable


def test_cada_accion_queda_en_la_bitacora_y_sobrevive_al_informe_siguiente(monkeypatch, entorno):
    monkeypatch.setattr(healer, "sanar", lambda *_a, **_k: [dict(RESTART)])
    assert watcher.main(["--sin-notificar"]) == 1
    monkeypatch.setattr(healer, "evaluar", lambda _inv: {})
    assert watcher.main(["--sin-notificar"]) == 0
    informe = json.loads(next(entorno["ops"].glob("muni_ops_*.json")).read_text(encoding="utf-8"))
    assert "self_healing" not in informe["details"], "el informe del día se sobrescribe en cada ciclo"
    (linea,) = historia(entorno)
    assert {k: linea[k] for k in RESTART} == RESTART
    assert datetime.fromisoformat(linea["timestamp"]).tzinfo is not None
    assert ((entorno["ops"] / "healer_history.jsonl").stat().st_mode & 0o777) == 0o600


def test_la_bitacora_acumula_corridas_y_conserva_el_detalle(monkeypatch, entorno):
    fallo = {"container": ACTIVO, "action": "restart", "success": False, "reason": "sonda_fallida",
             "detail": "docker restart devolvió error"}
    abierto = {"container": ACTIVO, "action": "breaker_abierto", "success": False, "reason": "escalar: sonda_fallida"}
    corridas = [[dict(fallo), dict(abierto)], [dict(abierto)]]
    monkeypatch.setattr(healer, "sanar", lambda *_a, **_k: corridas.pop(0))
    assert watcher.main(["--sin-notificar"]) == 1
    assert watcher.main(["--sin-notificar"]) == 1
    lineas = historia(entorno)
    assert [x["action"] for x in lineas] == ["restart", "breaker_abierto", "breaker_abierto"]
    assert lineas[0]["detail"] == "docker restart devolvió error"
    assert lineas[0]["timestamp"] <= lineas[2]["timestamp"]


def test_la_bitacora_no_guarda_secretos(monkeypatch, entorno):
    sucia = {"container": ACTIVO, "action": "restart", "success": False, "reason": "DB_PASSWORD=valor-simulado"}
    monkeypatch.setattr(healer, "sanar", lambda *_a, **_k: [sucia])
    assert watcher.main(["--sin-notificar"]) == 1
    texto = (entorno["ops"] / "healer_history.jsonl").read_text(encoding="utf-8")
    assert "valor-simulado" not in texto and ACTIVO in texto


def test_sin_acciones_no_se_crea_la_bitacora(monkeypatch, entorno):
    monkeypatch.setattr(healer, "evaluar", lambda _inv: {})
    assert watcher.main(["--sin-notificar"]) == 0
    assert not (entorno["ops"] / "healer_history.jsonl").exists()
```

**Rojo (hoy: 17 failed, 2 passed):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 3 --rojo '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_traza.py'
```

**Verificación (verde):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 3 '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_muni_ops_traza.py tests/test_muni_healer.py tests/test_muni_healer_arranque.py tests/test_muni_ops_v2.py tests/test_muni_ops_watcher.py tests/test_muni_ops_cambios.py tests/test_muni_ops_formato.py && ruff check . && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
```

Salida esperada: verde; la suite completa da `775 passed` (756 + 19).

**Criterios:** con la configuración por defecto un servicio roto recibe como máximo 3 reinicios cada 6 h (antes:
3 cada 30 min); un `docker restart` con rc≠0 queda identificado en el informe; toda acción del sanador sobrevive
al informe siguiente en `healer_history.jsonl`, sin secretos y con modo 0600.

## Tarea 4 — Ledger SLA de CVE: repos que ya no se auditan, estado ilegible y error a la vista

**Archivos:** `cve_sla_ledger.py`, `tests/test_cve_sla_huerfanos.py` (nuevo). **No** se toca `cve_watcher.py`
ni `xeon_notifier.py`.

**Contratos**

1. Constantes nuevas: `DESCARTADO = "DESCARTADO"`, `VIA_REPO_AUSENTE = "REPO_AUSENTE"`,
   `AUSENCIAS_PARA_DESCARTAR = 3`. Excepción nueva `LedgerCorrupto(RuntimeError)`.
2. `repos_auditados(resultados, entidad) -> set[str]`: nombre público (`_repo_publico`) de TODOS los
   resultados, incluidos los que tienen `ERROR_AUDITORIA`. Valida la entidad.
3. `LedgerCVE.actualizar(..., auditados: set[str] | None = None)` (parámetro nuevo, solo por nombre o al final;
   las llamadas existentes sin él no cambian de comportamiento):
   - Toda observación deja `inc["ausencias"] = 0`. Si el incidente estaba `DESCARTADO` se reabre exactamente
     como hoy se reabre lo remediado por `DESAPARICION` (`estado=ABIERTO`, nueva `fecha_deteccion`, se
     vacían PR/remediación/actor/via, `reaperturas += 1`, se conserva el `id`).
   - Para un incidente `ABIERTO`/`PR_ABIERTO` que, tras las reglas actuales de PR y de desaparición, sigue
     abierto: si `auditados` no está vacío y su repo está en `auditados` → `ausencias = 0`; si `auditados`
     no está vacío y su repo **no** está → `ausencias += 1` y, al llegar a `AUSENCIAS_PARA_DESCARTAR`,
     `estado = DESCARTADO`, `via = REPO_AUSENTE` (sin `fecha_remediacion` ni actor: no es una remediación).
   - `auditados` `None` o vacío (auditoría que no vio ningún repo) → no se cuenta nada.
   - Un PR fusionado sigue remediando por `PR` aunque el repo ya no se audite (regla actual, va primero).
4. `cumple_sla` devuelve `""` para un incidente `DESCARTADO`. `formulas_fila(n)`: la fórmula de
   `Cumple_SLA` pasa a empezar por `=IF(OR(H{n}="",K{n}="DESCARTADO"),"",` (el resto igual); la de MTTR **no
   cambia** (un test existente la compara carácter a carácter). `KPI_Dashboard` cuenta sobre la columna P, así
   que los descartados dejan de contar como vencidos sin tocar `kpi_filas`.
5. `claves_por_consultar` no incluye incidentes `DESCARTADO` (ya es así por construcción: comprobarlo).
6. `LedgerCVE.cargar`: archivo ausente → vacío (igual). JSON ilegible, raíz que no es objeto, `secuencia` que
   no es entero o `incidentes` que no es objeto → `LedgerCorrupto`, **sin** tocar el archivo. Objeto válido de
   OTRA entidad → vacío con `log.error` (igual que hoy: `test_estado_es_por_entidad_y_privado` no cambia).
7. `sincronizar`: materializa `resultados` una vez (`list(...)`), pasa
   `auditados=repos_auditados(resultados, entidad)`; ante `LedgerCorrupto` registra el error y devuelve
   exactamente `{"ok": False, "error": "LEDGER_CORRUPTO"}` sin guardar y sin llamar a `upsert_ledger` ni a
   `escribir_kpi`. Cuando la hoja falla, el resultado agrega `"error"`: el del ledger si falló el ledger, si
   no el del KPI, y `"RESPUESTA_NO_CONFIRMADA"` si el que falló no trae código. Con todo bien no hay clave
   `error`. Así `cve_watcher.py:1619` registra la causa real sin modificarse.
8. Actualizar el docstring del módulo (sección «Decisiones») con el estado `DESCARTADO`.

**Test primero** — crear `tests/test_cve_sla_huerfanos.py` con este contenido exacto:

```python
"""Ledger CVE: incidentes de repos que ya no se auditan, estado ilegible y error de la hoja a la vista."""

from __future__ import annotations

from datetime import datetime, timedelta
from pathlib import Path
from typing import Any
from zoneinfo import ZoneInfo

import pytest

import cve_sla_ledger as led
from cve_watcher import Hallazgo, ResultadoRepo

TZ = ZoneInfo("America/Santiago")
T0 = datetime(2026, 11, 27, 6, 4, tzinfo=TZ)
IDX = {c: i for i, c in enumerate(led.LEDGER_HEADERS)}
CVE_WT, CVE_WEB = "CVE-2026-133743", "CVE-2026-133761"


@pytest.fixture(autouse=True)
def _zona_por_defecto(monkeypatch: pytest.MonkeyPatch) -> None:
    for var in ("AI_CORE_LEDGER_TZ", "AI_CORE_GH_OWNER_MUNI"):
        monkeypatch.delenv(var, raising=False)


def _repo(nombre: str, *cves: str, errores: list[str] | None = None) -> ResultadoRepo:
    hallazgos = [Hallazgo(paquete="symfony/http-kernel", cve=c, titulo="", severidad="HIGH", ecosistema="composer")
                 for c in cves]
    return ResultadoRepo(entidad="muni", nombre=nombre, hallazgos=hallazgos, errores=list(errores or []))


def _corrida(ledger: led.LedgerCVE, resultados: list[ResultadoRepo], ahora: datetime) -> None:
    obs, ok = led.observaciones(resultados, "muni")
    ledger.actualizar(obs, ok, ahora, prs={}, recibos={}, auditados=led.repos_auditados(resultados, "muni"))


class Dispatcher:
    def __init__(self, ledger: dict[str, Any] | None = None, kpi: dict[str, Any] | None = None) -> None:
        self.filas: list[list[str]] = []
        self.escrituras = 0
        self._ledger, self._kpi = ledger or {"ok": True}, kpi or {"ok": True}

    def upsert_ledger(self, filas: list[list[str]]) -> dict[str, Any]:
        self.filas, self.escrituras = filas, self.escrituras + 1
        return self._ledger

    def escribir_kpi(self, actualizado: str) -> dict[str, Any]:
        self.escrituras += 1
        return self._kpi


class Gh:
    def __init__(self) -> None:
        self.repos: list[str] = []

    def __call__(self, argv: list[str]) -> tuple[int, str]:
        self.repos.append(argv[argv.index("-R") + 1])
        return 0, "[]"


# ------------------------------------------------------------------ repos que dejaron de auditarse


def test_repos_auditados_incluye_los_que_fallaron_y_usa_el_nombre_publico() -> None:
    resultados = [_repo("inventario-graneros-wt/dominio", CVE_WT), _repo("web", errores=["composer falló"])]
    assert led.repos_auditados(resultados, "muni") == {"dominio", "web"}
    assert led.AUSENCIAS_PARA_DESCARTAR == 3


def test_incidente_de_repo_que_ya_no_se_audita_se_descarta_a_la_tercera_corrida(tmp_path: Path) -> None:
    # Caso real: 162 de 257 incidentes del ledger muni eran de worktrees (repo «dominio», «base-verde»…).
    ledger = led.LedgerCVE("muni", tmp_path).cargar()
    _corrida(ledger, [_repo("inventario-graneros-wt/dominio", CVE_WT), _repo("web", CVE_WEB)], T0)
    solo_web = [_repo("web", CVE_WEB)]
    for dia in (1, 2):
        _corrida(ledger, solo_web, T0 + timedelta(days=dia))
        inc = ledger.incidente(CVE_WT, "dominio")
        assert inc is not None and inc["estado"] == "ABIERTO" and inc["ausencias"] == dia
    ledger.guardar()
    ledger = led.LedgerCVE("muni", tmp_path).cargar()  # el conteo sobrevive al reinicio
    _corrida(ledger, solo_web, T0 + timedelta(days=3))
    inc = ledger.incidente(CVE_WT, "dominio")
    assert inc is not None
    assert inc["estado"] == "DESCARTADO" and inc["via"] == "REPO_AUSENTE"
    assert inc["fecha_remediacion"] == "" and inc["actor"] == ""
    assert led.mttr_horas(inc) is None
    assert led.cumple_sla(inc, T0 + timedelta(days=30)) == "", "un descartado no cuenta como vencido ni en plazo"
    web = ledger.incidente(CVE_WEB, "web")
    assert web is not None and web["estado"] == "ABIERTO" and web.get("ausencias", 0) == 0
    assert "dominio" not in ledger.claves_por_consultar([]), "no se sigue consultando GitHub por un repo retirado"


def test_repo_auditado_con_error_no_cuenta_como_ausente(tmp_path: Path) -> None:
    ledger = led.LedgerCVE("muni", tmp_path).cargar()
    _corrida(ledger, [_repo("web", CVE_WEB)], T0)
    for dia in range(1, 6):
        _corrida(ledger, [_repo("web", errores=["composer falló"])], T0 + timedelta(days=dia))
    inc = ledger.incidente(CVE_WEB, "web")
    assert inc is not None and inc["estado"] == "ABIERTO" and inc.get("ausencias", 0) == 0


def test_ausencia_intermitente_reinicia_el_conteo(tmp_path: Path) -> None:
    ledger = led.LedgerCVE("muni", tmp_path).cargar()
    con, sin = [_repo("api", CVE_WT), _repo("web", CVE_WEB)], [_repo("web", CVE_WEB)]
    _corrida(ledger, con, T0)
    _corrida(ledger, sin, T0 + timedelta(days=1))
    _corrida(ledger, sin, T0 + timedelta(days=2))
    _corrida(ledger, con, T0 + timedelta(days=3))
    _corrida(ledger, sin, T0 + timedelta(days=4))
    inc = ledger.incidente(CVE_WT, "api")
    assert inc is not None and inc["estado"] == "ABIERTO" and inc["ausencias"] == 1
    assert inc["fecha_deteccion"] == "2026-11-27 06:04:00", "volver a verlo no reinicia el reloj del SLA"


def test_corrida_sin_ningun_repo_o_sin_auditados_no_descarta_nada(tmp_path: Path) -> None:
    ledger = led.LedgerCVE("muni", tmp_path).cargar()
    _corrida(ledger, [_repo("web", CVE_WEB)], T0)
    for dia in range(1, 6):
        _corrida(ledger, [], T0 + timedelta(days=dia))  # auditoría vacía: no prueba que el repo se retiró
        ledger.actualizar([], set(), T0 + timedelta(days=dia), prs={}, recibos={})  # firma anterior
    inc = ledger.incidente(CVE_WEB, "web")
    assert inc is not None and inc["estado"] == "ABIERTO" and inc.get("ausencias", 0) == 0


def test_descartado_que_reaparece_se_reabre(tmp_path: Path) -> None:
    ledger = led.LedgerCVE("muni", tmp_path).cargar()
    con, sin = [_repo("api", CVE_WT), _repo("web", CVE_WEB)], [_repo("web", CVE_WEB)]
    _corrida(ledger, con, T0)
    id_original = ledger.incidente(CVE_WT, "api")["id"]  # type: ignore[index]
    for dia in (1, 2, 3):
        _corrida(ledger, sin, T0 + timedelta(days=dia))
    assert ledger.incidente(CVE_WT, "api")["estado"] == "DESCARTADO"  # type: ignore[index]
    _corrida(ledger, con, T0 + timedelta(days=10))
    inc = ledger.incidente(CVE_WT, "api")
    assert inc is not None and inc["estado"] == "ABIERTO" and inc["id"] == id_original
    assert inc["fecha_deteccion"] == "2026-12-07 06:04:00" and inc["reaperturas"] == 1
    assert inc["via"] == "" and inc["ausencias"] == 0


def test_la_formula_de_la_hoja_deja_en_blanco_a_los_descartados() -> None:
    mttr, cumple = led.formulas_fila(7)
    assert cumple.startswith('=IF(OR(H7="",K7="DESCARTADO"),"",')
    for trozo in ('G7="CRITICAL",24', '"VENCIDO"', '"EN_PLAZO"', "NOW()"):
        assert trozo in cumple
    assert mttr.startswith('=IF(OR(H7="",J7=""),"",'), "la fórmula del MTTR no cambia"


def test_sincronizar_descarta_y_deja_de_consultar_github(tmp_path: Path) -> None:
    d, gh = Dispatcher(), Gh()
    led.sincronizar("muni", [_repo("inventario-graneros-wt/dominio", CVE_WT), _repo("web", CVE_WEB)], d, gh=None,
                    ahora=T0, base=tmp_path)
    for dia in (1, 2, 3):
        led.sincronizar("muni", [_repo("web", CVE_WEB)], d, gh=gh, ahora=T0 + timedelta(days=dia), base=tmp_path)
    assert gh.repos.count("muni-graneros/dominio") == 3
    fila = next(f for f in d.filas if f[IDX["Repositorio"]] == "dominio")
    assert fila[IDX["Estado"]] == "DESCARTADO" and fila[IDX["Fecha_Remediacion"]] == ""
    gh.repos.clear()
    led.sincronizar("muni", [_repo("web", CVE_WEB)], d, gh=gh, ahora=T0 + timedelta(days=4), base=tmp_path)
    assert gh.repos == ["muni-graneros/web"]


# ------------------------------------------------------------------ estado ilegible


@pytest.mark.parametrize(
    "contenido",
    ['{"entidad": "muni", "incidentes": {', "[]", '{"entidad": "muni", "secuencia": "7", "incidentes": {}}',
     '{"entidad": "muni", "secuencia": 7, "incidentes": []}'],
)
def test_ledger_ilegible_falla_cerrado_y_no_se_sobrescribe(tmp_path: Path, contenido: str) -> None:
    ruta = tmp_path / "muni" / "cve-sla-ledger.json"
    ruta.parent.mkdir(parents=True)
    ruta.write_text(contenido, encoding="utf-8")
    with pytest.raises(led.LedgerCorrupto):
        led.LedgerCVE("muni", tmp_path).cargar()
    d = Dispatcher()
    resultado = led.sincronizar("muni", [_repo("web", CVE_WEB)], d, gh=None, ahora=T0, base=tmp_path)
    assert resultado == {"ok": False, "error": "LEDGER_CORRUPTO"}
    assert ruta.read_text(encoding="utf-8") == contenido, "las fechas de detección no se pierden por un archivo roto"
    assert d.escrituras == 0, "con el estado roto no se toca la hoja"


def test_ledger_ausente_parte_vacio(tmp_path: Path) -> None:
    assert led.LedgerCVE("muni", tmp_path).cargar().filas() == []


# ------------------------------------------------------------------ el error de la hoja llega al log


@pytest.mark.parametrize(
    "ledger, kpi, esperado",
    [
        ({"ok": False, "error": "NO_CONFIGURADA: falta la credencial de Google"}, {"ok": True},
         "NO_CONFIGURADA: falta la credencial de Google"),
        ({"ok": True}, {"ok": False, "error": "APIError"}, "APIError"),
        ({"ok": False}, {"ok": True}, "RESPUESTA_NO_CONFIRMADA"),
    ],
)
def test_sincronizar_propaga_el_codigo_de_error_de_la_hoja(
    tmp_path: Path, ledger: dict[str, Any], kpi: dict[str, Any], esperado: str
) -> None:
    resultado = led.sincronizar("muni", [_repo("web", CVE_WEB)], Dispatcher(ledger, kpi), gh=None, ahora=T0,
                                base=tmp_path)
    assert resultado["ok"] is False and resultado["error"] == esperado


def test_sincronizar_bien_no_lleva_error(tmp_path: Path) -> None:
    resultado = led.sincronizar("muni", [_repo("web", CVE_WEB)], Dispatcher(), gh=None, ahora=T0, base=tmp_path)
    assert resultado["ok"] is True and "error" not in resultado
```

**Rojo (hoy: 15 failed, 2 passed):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 4 --rojo '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_cve_sla_huerfanos.py'
```

**Verificación (verde):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 4 '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_cve_sla_huerfanos.py tests/test_cve_sla_ledger.py tests/test_cve_sla_hoja.py tests/test_cve_sla_integracion.py && ruff check . && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
```

Salida esperada: verde; la suite completa da `792 passed` (775 + 17).

**Criterios:** un incidente cuyo repo falta en 3 corridas seguidas queda `DESCARTADO`, no `VENCIDO`, y deja de
generar consultas a GitHub; si el repo reaparece se reabre; un ledger roto no se sobrescribe ni toca la hoja; el
log del watcher muestra el código real del fallo de la hoja.

## Tarea 5 — Un work item borrado en Plane no detiene el puente Scrum

**Archivos:** `plane_muni.py`, `ops_scrum_bridge.py`, `tests/test_ops_scrum_bridge_huerfanos.py` (nuevo).

**Contratos**

1. `plane_muni.ItemInexistente(ErrorPlane)`: la lanzan `ClientePlane.obtener`, `actualizar`, `comentar` y
   `enlazar` cuando Plane responde **404** sobre la ruta de un work item. Cualquier otro código sigue siendo
   `ErrorPlane` a secas; un 404 en `preparar`, `buscar_externo`, `crear` o `etiqueta_id` también
   (no son rutas de un item y ahí un 404 es configuración rota: debe seguir fallando cerrado).
2. `ops_scrum_bridge`: en `sincronizar_ops` (paso a In Progress y cierre), `_pasar_a_revision`,
   `_cerrar_fusionados` y `sla_watchdog`, un `ItemInexistente` sobre una entrada del mapa:
   - marca la entrada `estado = "Done"`, `huerfano = True`, `cerrado_en = <ISO>` (en `sincronizar_ops` el
     `ts` del reporte; en `sla_watchdog` el `ahora` recibido; en CVE la hora actual con zona), **sin**
     `mttr_min`;
   - guarda el mapa, agrega el evento `huerfano:<external_id>` y **continúa** con las demás entradas;
   - no reintenta ni recrea nada en esa corrida. Si el incidente de Ops sigue vigente, la corrida siguiente abre
     un ticket nuevo por el camino normal (`mapa.abierto` ya ignora los `Done`). Un CVE huérfano no se
     reabre (su hash ya está en `cve_conocidos`).
   Cualquier otro `ErrorPlane` conserva el comportamiento actual (aborta la corrida, salida 2).
3. `main` no cambia: un evento `huerfano:` se imprime como los demás y no altera el código de salida.

**Test primero** — crear `tests/test_ops_scrum_bridge_huerfanos.py` con este contenido exacto:

```python
"""Un work item borrado a mano en Plane (HTTP 404) no puede dejar el puente detenido para siempre."""

from __future__ import annotations

from datetime import datetime, timedelta, timezone

import pytest
from fake_plane import FakeEjecutar, FakePlane, escribir_env_muni
from test_ops_scrum_bridge_cve import CLAVE, META, VISTA_FUSIONADA, autofix, correr, gh, marcar

import ops_scrum_bridge
import plane_muni

AHORA = datetime(2026, 11, 26, 10, 0, tzinfo=timezone(timedelta(hours=-3)))
REINICIO_A = [{"container": "app-a", "action": "restart", "success": True, "reason": "exited"}]


def reporte(ts, issues=(), severity=None, healing=None):
    detalles = {"docker": {"issues": list(issues), "errors": [], "severity": dict(severity or {})}, "endpoints": {}}
    if healing:
        detalles["self_healing"] = healing
    return {"timestamp": ts.isoformat(), "entity": "muni", "status": "ALERT" if issues else "OK",
            "summary": "resumen", "details": detalles}


@pytest.fixture
def plane(aislado):
    escribir_env_muni(aislado["home"])
    fake = FakePlane()
    cliente = plane_muni.ClientePlane(plane_muni.cargar_config("muni"), fake)
    cliente.preparar("ops")
    cliente.preparar("sec")
    return cliente, fake, ops_scrum_bridge.Mapa().cargar()


@pytest.fixture
def dos_abiertos(plane):
    cliente, fake, mapa = plane
    r = reporte(AHORA, ["app-a: exited", "app-b: unhealthy"], {"app-a": "alta", "app-b": "critica"})
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r, AHORA, FakeEjecutar()) == ["creado:app-a", "creado:app-b"]
    por_servicio = {i["external_id"].split(":")[1]: dict(i) for i in fake.items.values()}
    return cliente, fake, mapa, por_servicio


def borrar(fake, item):
    del fake.items[item["id"]]


# ------------------------------------------------------------------ cliente


def test_item_borrado_es_item_inexistente_en_las_cuatro_operaciones(plane):
    cliente, fake, _mapa = plane
    item_id = cliente.crear("ops", external_id="ops:x:1", name="n", description_html="<p>d</p>",
                            state=cliente.estado_id("ops", "Todo"), priority="high", target_date="2026-11-27")
    del fake.items[item_id]
    operaciones = (
        lambda: cliente.obtener("ops", item_id),
        lambda: cliente.actualizar("ops", item_id, {"priority": "low"}),
        lambda: cliente.comentar("ops", item_id, "<p>x</p>", "ops:x:1:c"),
        lambda: cliente.enlazar("ops", item_id, "https://github.com/muni-graneros/a/pull/1", "PR #1"),
    )
    for operacion in operaciones:
        with pytest.raises(plane_muni.ItemInexistente):
            operacion()
    assert issubclass(plane_muni.ItemInexistente, plane_muni.ErrorPlane)


def test_un_404_que_no_es_de_un_item_sigue_siendo_error_generico(aislado):
    escribir_env_muni(aislado["home"])
    cliente = plane_muni.ClientePlane(plane_muni.cargar_config("muni"), FakePlane(workspace="otro"))
    with pytest.raises(plane_muni.ErrorPlane) as error:
        cliente.preparar("ops")
    assert not isinstance(error.value, plane_muni.ItemInexistente)


def test_otro_error_http_sobre_un_item_no_lo_da_por_borrado(plane):
    cliente, fake, _mapa = plane
    item_id = cliente.crear("ops", external_id="ops:x:2", name="n", description_html="<p>d</p>",
                            state=cliente.estado_id("ops", "Todo"), priority="high", target_date="2026-11-27")
    caido = plane_muni.ClientePlane(cliente.cfg, lambda metodo, ruta, cuerpo=None: (500, {"error": "boom"}))
    caido._pid, caido._estados, caido._etiquetas = cliente._pid, cliente._estados, cliente._etiquetas
    with pytest.raises(plane_muni.ErrorPlane) as error:
        caido.actualizar("ops", item_id, {"priority": "low"})
    assert not isinstance(error.value, plane_muni.ItemInexistente)


# ------------------------------------------------------------------ incidentes de Ops


def test_ticket_borrado_no_impide_cerrar_los_demas(dos_abiertos):
    cliente, fake, mapa, items = dos_abiertos
    borrar(fake, items["app-a"])
    t1 = AHORA + timedelta(minutes=30)
    eventos = ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(t1), t1, FakeEjecutar())
    assert eventos == [f"huerfano:{items['app-a']['external_id']}", "cerrado:app-b"]
    assert fake.nombre_estado(items["app-b"]["id"]) == "Done"
    guardado = ops_scrum_bridge.Mapa().cargar().items[items["app-a"]["external_id"]]
    assert guardado["estado"] == "Done" and guardado["huerfano"] is True and guardado["cerrado_en"] == t1.isoformat()
    assert "mttr_min" not in guardado, "un huérfano no aporta MTTR"
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, reporte(t1), t1, FakeEjecutar()) == []


def test_incidente_vigente_con_ticket_borrado_abre_uno_nuevo_en_la_corrida_siguiente(dos_abiertos):
    cliente, fake, mapa, items = dos_abiertos
    borrar(fake, items["app-a"])
    sev = {"app-a": "alta", "app-b": "critica"}
    t1 = AHORA + timedelta(minutes=30)
    r1 = reporte(t1, ["app-a: exited", "app-b: unhealthy"], sev, REINICIO_A)
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r1, t1, FakeEjecutar()) == [
        f"huerfano:{items['app-a']['external_id']}"
    ]
    t2 = t1 + timedelta(minutes=10)
    r2 = reporte(t2, ["app-a: exited", "app-b: unhealthy"], sev, REINICIO_A)
    assert ops_scrum_bridge.sincronizar_ops(cliente, mapa, r2, t2, FakeEjecutar()) == [
        "creado:app-a", "en_progreso:app-a"
    ]
    nuevos = [i for i in fake.items.values() if ":app-a:" in i["external_id"]]
    assert len(nuevos) == 1 and nuevos[0]["external_id"] != items["app-a"]["external_id"]


# ------------------------------------------------------------------ SLA


def test_sla_watchdog_salta_el_ticket_borrado_y_alerta_los_demas(dos_abiertos):
    cliente, fake, mapa, items = dos_abiertos
    borrar(fake, items["app-b"])
    enviados: list[str] = []
    eventos = ops_scrum_bridge.sla_watchdog(
        cliente, mapa, AHORA + timedelta(hours=21), lambda texto: enviados.append(texto) or True
    )
    assert eventos == [f"por_vencer:{items['app-a']['external_id']}", f"huerfano:{items['app-b']['external_id']}"]
    assert len(enviados) == 1 and "app-a" in enviados[0]
    assert ops_scrum_bridge.Mapa().cargar().items[items["app-b"]["external_id"]]["huerfano"] is True
    assert ops_scrum_bridge.sla_watchdog(cliente, mapa, AHORA + timedelta(hours=22), lambda _t: True) == []


# ------------------------------------------------------------------ CVE


@pytest.fixture
def cve_en_revision(plane, aislado, tmp_path):
    cliente, fake, mapa = plane
    rutas = {"autofix": tmp_path / "cve-autofix.json",
             "merges": aislado["state"] / "muni" / "cve-merge-gate" / "merges.jsonl"}
    assert correr(cliente, mapa, rutas, gh()) == ["linea_base:0"]
    marcar({CLAVE: META})
    assert correr(cliente, mapa, rutas, gh()) == ["creado:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    (item_id,) = fake.items
    return cliente, fake, mapa, rutas, item_id, fake.items[item_id]["external_id"]


def test_cve_borrado_antes_del_pr_no_bloquea_el_paso_a_revision(cve_en_revision):
    cliente, fake, mapa, rutas, item_id, external_id = cve_en_revision
    del fake.items[item_id]
    autofix(rutas["autofix"])
    assert correr(cliente, mapa, rutas, gh()) == [f"huerfano:{external_id}"]
    assert mapa.items[external_id]["estado"] == "Done" and mapa.items[external_id]["huerfano"] is True
    assert correr(cliente, mapa, rutas, gh()) == []
    assert fake.items == {}, "un advisory ya conocido no vuelve a abrir ticket"


def test_cve_borrado_en_revision_no_bloquea_el_cierre(cve_en_revision):
    cliente, fake, mapa, rutas, item_id, external_id = cve_en_revision
    autofix(rutas["autofix"])
    assert correr(cliente, mapa, rutas, gh()) == ["en_revision:app-seguridad:GHSA-HWFG-QWVH-2WFX"]
    del fake.items[item_id]
    assert correr(cliente, mapa, rutas, gh(VISTA_FUSIONADA)) == [f"huerfano:{external_id}"]
    assert ops_scrum_bridge.Mapa().cargar().items[external_id]["huerfano"] is True
    assert correr(cliente, mapa, rutas, gh(VISTA_FUSIONADA)) == []
```

**Rojo (hoy: 8 failed):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 5 --rojo '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_huerfanos.py'
```

**Verificación (verde):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras 5 '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests/test_ops_scrum_bridge_huerfanos.py tests/test_ops_scrum_bridge_ops.py tests/test_ops_scrum_bridge_cve.py tests/test_ops_scrum_bridge_sla.py tests/test_ops_scrum_bridge_cli.py tests/test_plane_muni_cliente.py tests/test_plane_muni_config.py && ruff check . && /home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
```

Salida esperada: verde; la suite completa da `800 passed` (792 + 8).

**Criterios:** con un ticket borrado en Plane, la misma corrida sigue cerrando, comentando y alertando los demás;
la entrada queda `Done` + `huerfano` y persistida; errores que no son 404 siguen fallando cerrado.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras final '/home/cesar/Dev/ai-core/.venv/bin/python -m pytest -q tests'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras final 'ruff check . && /home/cesar/Dev/ai-core/.venv/bin/ruff check .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ai-core-mejoras final 'git status --short && git log --oneline origin/feature/delta-cve-y-hunter-seguridad..HEAD'
```

Esperado: `800 passed`; ruff verde en las dos versiones; los dos escáneres con salida 0 (salida 1 = hallazgo
alto: se corrige y se repite); árbol limpio y cinco commits locales (uno por tarea), sin push.

## Fuera de alcance

- `cve_watcher.py`, `entidades.py` y el formato del digest CVE: los lleva `feature/cve-watcher-exclusiones`
  (worktrees enlazados, severidad NVD, secretos). Este plan solo cierra en el ledger lo que esa rama deja huérfano.
- Limpiar a mano los 162 incidentes de worktrees del ledger vivo o las filas de la hoja: la Tarea 4 los descarta
  sola en tres corridas del watcher una vez desplegada.
- La credencial de Google de la entidad personal (causa del «Código de salida: 2» diario y del `ERROR` del
  notificador): es configuración que decide César, no código.
- Agregar healthcheck a `seguridad-graneros-app-mariadb`: es de `seguridad-graneros`, que lleva otra sesión.
- Tiempos de `docker restart` (30 s) y de espera tras la acción (30 s): no hay evidencia de que falten.
- Aviso por Telegram cuando el puente Scrum falla de forma persistente, y tickets para CVE de severidad
  `DESCONOCIDA` (574 de 815 advisories vistos): decisiones de producto para cuando el puente esté activo.
- Rotación de `healer_history.jsonl` (crece ~7 KB/día en el peor caso).
- Despliegue, cron, timers, push, PR y cualquier operación sobre contenedores.

PLAN_LISTO
