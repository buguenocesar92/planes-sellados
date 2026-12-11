# Plan deployfix: el CD despliega el mismo stack que se instala a mano, mide salud real y respalda la base

## Diagnóstico

Auditoría del 23-nov (18:30) sobre develop `feffa42`. El CD **no está instalado ni activo** y este carril no lo
instala ni lo corre: solo corrige el script y su contrato.

- `scripts/cd_deploy.sh:30,82-85`: `compose()` usa `-p "$PROYECTO"` con `PROYECTO="hefesto-home-sentinel"`, pero
  `deploy/docker-compose.yml:17` declara `name: sentinel`, que es lo que usan el README y la instalación manual. Si
  el stack manual está arriba, chocan `127.0.0.1:8443`, el UDP de WebRTC y la red fija `sentinel`; si no, se crean
  volúmenes nuevos y vacíos (base de core sin historia, `agent_models` vacío) y el despliegue falla.
- `deploy/docker-compose.yml:192-194`: el healthcheck de core en compose solo mira `8080/health` y **reemplaza** al
  de `services/core/Dockerfile:28-29`, que exige `8080/ready` (base y MQTT) y `8443/health`. Con MQTT caído o el
  puerto de la PWA muerto, `up --wait` da verde y el CD marca «desplegado».
- `scripts/cd_deploy.sh:228-243` (pasos 9 y 10): se levanta el código nuevo sin respaldar antes la SQLite de core
  (`DB_PATH=/data/core.sqlite3` en el volumen `core_data`, `deploy/docker-compose.yml:184,189`). Si una versión
  nueva altera el esquema y falla, la vuelta atrás corre el código viejo sobre la base ya cambiada.
- `scripts/cd_deploy.sh:193,201-204,237`: un commit que falla **nunca** se reintenta. Un primer despliegue lento
  (descarga de modelos que supera `HHS_ESPERA_S=600`) deja el commit marcado como fallido para siempre.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambios en un script de shell y en el compose.

## Tarea 1: el CD usa el proyecto compose `sentinel`

Archivos: `scripts/cd_deploy.sh`, `scripts/tests/cd_deploy.bats`, `README.md` o `docs/` donde se describa el CD (solo
si dice el nombre del proyecto).

Contrato:
- Variable nueva `readonly PROYECTO_COMPOSE="sentinel"`; `compose()` usa `-p "$PROYECTO_COMPOSE"`. `PROYECTO` sigue
  nombrando los directorios de estado, checkout y configuración (no se mueven).
- El comentario de cabecera dice «solo toca el proyecto compose `sentinel` (el `name:` de
  deploy/docker-compose.yml)».
- Test bats nuevo: el valor de `PROYECTO_COMPOSE` en el script es igual al `name:` de primer nivel de
  `deploy/docker-compose.yml` (leerlo con `grep -E '^name:'`, sin depender de yq). Ajustar «toda llamada a docker es
  del proyecto compose propio» y «con CI verde y commit nuevo despliega una vez, con el comando exacto» a `-p sentinel`.

Verificación:
- Rojo: `bash $S/verificar.sh deployfix 1 --rojo 'bats scripts/tests/cd_deploy.bats'`
- Verde: `bash $S/verificar.sh deployfix 1 'bats scripts/tests && shellcheck scripts/cd_deploy.sh'`

## Tarea 2: el healthcheck de core en compose mide lo mismo que el del Dockerfile

Archivos: `deploy/docker-compose.yml`, `deploy/tests/test_compose.py`.

Contrato:
- El `test` del healthcheck de core es el mismo comando del `HEALTHCHECK` de `services/core/Dockerfile`
  (`8080/ready` y `8443/health`, ambos con status 200), conservando `<<: *app-healthcheck`.
- bot, voice y agent: no cambian (bot hereda el `HEALTHCHECK` de su imagen; dejarlo dicho en un comentario).

Tests (pytest, en `test_compose.py` con los fixtures que ya usa el archivo):

```python
def test_healthcheck_de_core_mide_ready_y_el_puerto_de_la_pwa(services: dict[str, dict[str, Any]]) -> None:
    prueba = " ".join(services["core"]["healthcheck"]["test"])
    assert "http://127.0.0.1:8080/ready" in prueba
    assert "http://127.0.0.1:8443/health" in prueba


def test_healthcheck_de_core_igual_al_del_dockerfile(services: dict[str, dict[str, Any]]) -> None:
    dockerfile = (REPO / "services/core/Dockerfile").read_text(encoding="utf-8")
    for url in ("http://127.0.0.1:8080/ready", "http://127.0.0.1:8443/health"):
        assert url in dockerfile
```

(`REPO` o la ruta raíz que ya use el archivo.)

Verificación:
- Rojo: `bash $S/verificar.sh deployfix 2 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_compose.py'`
- Verde: `bash $S/verificar.sh deployfix 2 'cd deploy && uv run --extra dev pytest -q'`

## Tarea 3: respaldo de la base de core antes de cada despliegue

Archivos: `scripts/cd_deploy.sh`, `scripts/tests/cd_deploy.bats`, `README.md` (sección del CD: dónde quedan los
respaldos y cómo restaurar uno a mano).

Contrato:
- Función `respaldar_core`: si el contenedor de core del proyecto está corriendo (`compose ps --status running -q
  core` no vacío), ejecuta `compose exec -T core python -c '<código>'` que hace
  `sqlite3.connect("/data/core.sqlite3").backup(sqlite3.connect("/data/backups/core-<UTC %Y%m%dT%H%M%SZ>.sqlite3"))`
  (crear `/data/backups` si falta) y deja solo los 7 respaldos más nuevos. La ruta de la base sale de
  `HHS_CORE_DB` (por defecto `/data/core.sqlite3`); se valida con `^/data/[A-Za-z0-9_.-]+\.sqlite3$` antes de usarla.
- Se llama en el paso 9 justo antes de `levantar`. Si core no está corriendo (primer despliegue), registra «sin
  core corriendo: no hay base que respaldar» y sigue. Si el respaldo **falla** con core corriendo: no despliega,
  `error "no se pudo respaldar la base de core"` y sale 1 (sin marcar el commit como fallido).
- No imprime contenido de la base.

Tests bats (con el stub de `docker` del archivo; el stub debe poder simular `ps` con y sin core y un `exec` que
falla):
- con core corriendo, el orden en `STUB_LOG` es `... compose ... exec -T core python -c ...` antes de `... up -d
  --build --wait ...`;
- sin core corriendo despliega igual y el log dice que no había base que respaldar;
- si el `exec` falla, sale 1, no hay `up` en `STUB_LOG` y no se escribe `fallido`.

Verificación:
- Rojo: `bash $S/verificar.sh deployfix 3 --rojo 'bats scripts/tests/cd_deploy.bats'`
- Verde: `bash $S/verificar.sh deployfix 3 'bats scripts/tests && shellcheck scripts/cd_deploy.sh'`

## Tarea 4: un commit fallido se reintenta una vez pasado un plazo

Archivos: `scripts/cd_deploy.sh`, `scripts/tests/cd_deploy.bats`.

Contrato:
- `HHS_REINTENTO_S="${HHS_REINTENTO_S:-3600}"` (entero positivo; si no lo es, salida 2 como las demás
  configuraciones inválidas).
- El archivo `fallido` guarda `<sha> <epoch> <intentos>`. Un `fallido` del formato viejo (solo el sha) se lee como
  `<sha> 0 1`.
- Si el commit nuevo es el fallido: con `intentos >= 2`, o con menos de `HHS_REINTENTO_S` desde `epoch`, no hace
  nada (log como hoy). Si no, lo reintenta una vez; si vuelve a fallar queda `intentos = 2` y ya no se reintenta.
- Para los tests, la hora sale de `HHS_AHORA` si está definida (entero), si no de `date +%s`.

Tests bats:
- falla, y en la corrida siguiente antes del plazo no llama a `up`;
- con `HHS_AHORA` pasado el plazo, reintenta una vez (`up` aparece) y, si vuelve a fallar, una tercera corrida aún
  más tarde no reintenta;
- un `fallido` de formato viejo se respeta (no reintenta antes del plazo desde 0 = sí reintenta: dejar fijado el
  comportamiento elegido en el test).

Verificación:
- Rojo: `bash $S/verificar.sh deployfix 4 --rojo 'bats scripts/tests/cd_deploy.bats'`
- Verde: `bash $S/verificar.sh deployfix 4 'bats scripts/tests && shellcheck scripts/cd_deploy.sh scripts/install_cd.sh'`

## Verificación final

- `bash $S/verificar.sh deployfix final 'bats scripts/tests && shellcheck scripts/*.sh && cd deploy && uv run --extra dev pytest -q'`
- `bash $S/verificar.sh deployfix final 'red-team-fuzzer .'`
- `bash $S/verificar.sh deployfix final 'universal-pattern-detector --with-semgrep .'`

**Prohibido** en este carril: instalar o activar el timer o el servicio del CD, correr `scripts/cd_deploy.sh` o
`scripts/install_cd.sh` fuera de bats, y cualquier `docker compose up`.

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Persistencia de Mosquitto y QoS de las transcripciones (cambia el agente: carril posterior).
- Restaurar el respaldo automáticamente en la vuelta atrás.
- Healthcheck de go2rtc por stream.
- Código de los servicios y la PWA.

PLAN_LISTO
