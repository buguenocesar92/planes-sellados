# Plan: plane-graneros-mejoras — cerrar la ventana de toma, preflight, RAM sostenida y prueba de restauración

Entidad: **Municipalidad de Graneros (muni)**. Repo `/home/cesar/Dev/muni/plane-graneros`, rama
`feature/mejoras-1127` (desde `develop`, sin remoto). Plane CE v1.5.1, **aún no desplegado** (lo enciende César).
Nada de Hefesto ni muni-kit entra ni sale de este repo.

Constructor: Claude headless. **No** arranca ni detiene contenedores, no corre `bin/up`, `bin/preflight` real,
`docker compose up/pull`, `systemctl` ni `tailscale`: todo se prueba con stubs y con `docker compose config` (que no
necesita demonio). Todos los comandos se corren desde la raíz del repo.

Si un test de este plan resulta internamente inconsistente al transcribirlo, **no se debilita**: se detiene la tarea
y se reporta. Los bloques «implementación de referencia» fueron razonados contra los tests pero **no ejecutados**
(el arquitecto no escribe código en el repo); si chocan con un test, manda el test.

## Diagnóstico

Línea base verificada el 2026-11-27 en esta rama: `bin/check` → `compose OK`; `python3 -m pytest -q tests` →
`46 passed`; `bats tests/bats` → 24 ok (11 `backup.bats` + 13 `scripts.bats`); `shellcheck bin/*` sin salida.

### 1. Ventana de toma de la instancia (seguridad)

- `compose.yaml:204` publica el proxy directo en la tailnet (`ports: ["100.88.136.51:8290:80"]`) y `bin/up:19` hace
  `up -d` sin más. Desde ese instante y hasta crear el administrador, cualquiera en la tailnet puede reclamar la
  instancia: el propio plan original lo admite en el paso 5 de la Tarea 5
  (`.superpowers/minimax/plane-graneros/plan.md:1308`, «hasta entonces cualquiera en la tailnet puede reclamar la
  instancia») y lo deja a la rapidez del operador.
- Evidencia en el código de Plane v1.5.1 (leído de `raw.githubusercontent.com/makeplane/plane/v1.5.1`):
  - `apps/api/plane/license/api/views/admin.py:91-92,114`: `InstanceAdminSignUpEndpoint` es `AllowAny` y solo se
    cierra cuando `instance.is_setup_done or InstanceAdmin.objects.exists()`; al crear el admin fija
    `instance.is_setup_done = True`.
  - `apps/api/plane/license/api/views/instance.py:28-45,150-158`: `GET /api/instances/` es `AllowAny` y devuelve
    `{"config": …, "instance": {…, "is_setup_done": bool}}`; sin fila de instancia devuelve
    `{"is_activated": false, "is_setup_done": false}`. Ese campo es exactamente la compuerta que hay que comprobar.
    El `GET` se cachea 2 h pero el alta del admin lo invalida (`admin.py:95`, `invalidate_cache(path="/api/instances/")`).
  - `apps/api/plane/utils/host.py:25,40-43`: tras el alta redirige a `WEB_URL + /god-mode/`. Con `WEB_URL` en la IP
    Tailscale y el proxy solo en loopback, esa redirección no carga: **es esperado** y el admin queda creado.
  - `apps/api/plane/settings/common.py:95,455-458`: `ALLOWED_HOSTS="*"`, `CSRF_TRUSTED_ORIGINS` = orígenes CORS. La
    verificación de origen de Django acepta además el origen igual al `Host` de la petición, y el Caddy del proxy
    (`apps/proxy/Caddyfile.ce:14`) conserva el `Host`. Por eso el formulario debería funcionar por túnel
    (`http://localhost:8290`). **No se probó en vivo** (no hay instancia): ver Riesgos.
- **Registro abierto:** `apps/api/plane/utils/instance_config_variables/core.py:10-11` carga
  `ENABLE_SIGNUP = os.environ.get("ENABLE_SIGNUP", "1")` y `configure_instance.py:29-37` solo lo escribe al **crear**
  la fila (`get_or_create`). Hoy `compose.yaml:14-42` no define `ENABLE_SIGNUP`: al publicar, cualquiera de la tailnet
  podría registrarse hasta que el admin lo apague a mano (segunda ventana, misma causa). Como la instancia no existe
  aún, fijar `ENABLE_SIGNUP: "0"` en el entorno lo cierra desde el primer arranque. El alta del admin no depende de
  esa variable (`admin.py:96-260` no la consulta).
- `docker compose config` (v5.8.0, comprobado con un YAML mínimo): `"${PLANE_BIND_IP:-127.0.0.1}:8290:80"` da
  `host_ip` `127.0.0.1` sin la variable y `100.88.136.51` con ella; el entorno del shell gana al `--env-file`.
- **Decisión (sin estado en disco):** el compose escucha en loopback por defecto (falla cerrado también ante un
  `docker compose up` a mano). `bin/up` consulta `bin/claim-admin` y solo si este confirma `is_setup_done == true`
  exporta `PLANE_BIND_IP=100.88.136.51`. No hay marcador que pueda quedar obsoleto: si se borran los volúmenes, la
  API no confirma y `bin/up` vuelve a loopback. `bin/check:40-41` hoy acepta cualquiera de las dos IP; pasará a exigir
  loopback por defecto y Tailscale solo vía variable.

### 2. Compuertas previas manuales

- El paso 1 de la Tarea 5 (`.superpowers/minimax/plane-graneros/plan.md:1301-1302`) son tres comandos a mano y el
  paso 2 es `bin/check`. Nada los ata a un código de salida.
- La compuerta de subred es `grep -c '^10\.213\.90\.'`: compara texto, no redes. Una red `10.213.0.0/16` o
  `10.213.88.0/22` se solapa con `10.213.90.0/27` (`compose.yaml:215`) y ese `grep` no la ve.
- `free -g` redondea hacia abajo y en este host sale traducido (`Inter:` en vez de `Swap:`); la fila `Mem:` se
  conserva, pero conviene `LC_ALL=C free -m` y comparar en MiB (6144).
- Con la mejora 1 el proxy puede escuchar en `127.0.0.1:8290` o en `100.88.136.51:8290`: hay que comprobar ambas y
  los comodines (`0.0.0.0`, `*`, `[::]`). Formato real de `ss -ltnH` en el Xeon: la dirección local es la columna 4
  (`100.88.136.51:8090`, `100.88.136.51%tailscale0:54607`, `0.0.0.0:22`).
- Hoy (solo lectura): 8290 libre, 18 redes Docker, en `10.213/16` solo `10.213.21.0/24`; 29583 MiB disponibles.

### 3. Consumo sostenido de RAM (evaluación; orden: nada que consuma RAM de forma sostenida)

- **Bajar `mem_limit`: no.** La instancia nunca arrancó: no existe ninguna medición de RSS. `mem_limit` es un tope,
  no un consumo; bajarlo no ahorra RAM, solo acerca el OOM. La documentación de Plane
  (`developer-docs/docs/self-hosting/methods/overview.md`, «System requirements») pide **4 GB (8 GB recomendados)**
  y el presupuesto actual ya es 4032 MiB (`compose.yaml:51-207`). Cualquier recorte sería inventado; se ajusta con
  los datos de `docker stats` del paso 4 del despliegue.
- **Servicios opcionales, según la documentación** (`developer-docs/docs/self-hosting/plane-architecture.md`):
  - **Space**: «powers public sharing. It lets you publish projects, views, pages to the web, so others can view
    without needing to log in». `apps/space/README.md` (v1.5.1): sirve `/spaces`, la vista pública de proyectos
    publicados. En una instancia que solo existe dentro de la tailnet, «publicar a la web» no tiene audiencia.
    `apps/space/Dockerfile.space:114` lo corre como **proceso Node** (`react-router-serve`): RSS residente permanente
    por una función sin uso. → **se apaga por defecto**.
  - **Live**: «Real-time collaboration service powered by WebSockets. Handles cursor positions, live updates, and
    presence indicators». También es Node (`apps/live/Dockerfile.live:85`), pero la documentación **no** dice que el
    editor de páginas funcione sin él. → **no se toca** (apagarlo sería adivinar).
  - `web` y `admin` son estáticos servidos por Caddy (`apps/web/Dockerfile.web:108,128`,
    `apps/admin/Dockerfile.admin:110,130`): consumo marginal, no hay nada que ganar.
- **Mecanismo:** `SPACE_REPLICAS` es la variable oficial (`deployments/cli/community/docker-compose.yml:85`,
  documentada en `self-hosting/govern/environment-variables.md`, «Scaling and performance»). Se añade
  `deploy.replicas: ${SPACE_REPLICAS:-0}` a `space` y `bin/up --con-space` lo enciende. Se invierte la propuesta
  (`--minimo` opcional) porque una bandera que hay que recordar en cada `bin/up` falla hacia más RAM; así falla hacia
  menos. `proxy.depends_on` (`compose.yaml:206`) deja de listar `space` (Caddy resuelve el upstream al atender la
  petición; sin `space`, `/spaces/*` responde 502 y el resto no se ve afectado).
- Ahorro: hasta 192 MiB de tope (`compose.yaml:58`); el RSS real se conocerá al medir. Los topes y el presupuesto
  de 4 GiB no cambian.

### 4. Prueba de restauración manual

- `bin/backup-db:28-35` solo valida que el dump empiece por `PGDMP`. La restauración es el paso 9 de la Tarea 5
  (`.superpowers/minimax/plane-graneros/plan.md:1316-1320`), a mano y una sola vez: un respaldo que no restaura
  pasaría inadvertido.
- Trampa conocida de la imagen oficial de PostgreSQL: durante `initdb` levanta un servidor temporal que solo escucha
  por socket y luego reinicia. `pg_isready` por socket da verde antes de tiempo; hay que sondear por TCP
  (`-h 127.0.0.1`, que existe aun con `--network none`).
- La imagen debe ser la misma de `compose.yaml:135` (con digest), leída del compose para no duplicarla.

### 5. Runbook

- Los pasos de despliegue viven solo en `.superpowers/` (no versionado, `git status`: `?? .superpowers/`) y quedan
  obsoletos con las tareas 1-4 (el orden cambia: preflight → arranque en loopback → reclamar → publicar).
  `README.md` tiene 4 líneas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres scripts de shell lineales y dos variables de
  interpolación en un compose; no hay familias de variantes ni objetos que coordinar, y una abstracción añadiría más
  código que el problema.

## Tarea 1 — Arranque en loopback, `bin/claim-admin` y registro cerrado

**Archivos:** `compose.yaml`, `bin/up`, `bin/check`, `bin/claim-admin` (nuevo, 0755), `.env.example` (solo el
comentario de la línea 2), `tests/test_compose.py`, `tests/bats/scripts.bats`.

**Contratos**

- `compose.yaml`:
  - `proxy.ports` pasa a ser exactamente la línea `    ports: ["${PLANE_BIND_IP:-127.0.0.1}:8290:80"]`. Ninguna otra
    línea del archivo (comentarios incluidos) puede contener el texto `8290:80`.
  - `x-app-env` gana `ENABLE_SIGNUP: "0"` con un comentario que cite el motivo (se lee solo al crear la instancia).
- `bin/claim-admin` (sin argumentos; con cualquier argumento sale 2 sin llamar a `curl`): consulta en orden
  `http://127.0.0.1:8290/api/instances/` y `http://100.88.136.51:8290/api/instances/` con
  `curl --silent --fail --noproxy '*' --max-time 5 <url>` (**la URL es el último argumento**; nunca `-L`). No recibe
  URL, credenciales ni variables: los dos destinos son constantes (sin vector SSRF). La primera respuesta válida
  decide:
  - `.instance.is_setup_done == true` (booleano) → imprime `administrador confirmado (<host>)`, sale **0**.
  - `.instance.is_setup_done == false`, o `{"is_activated": false, "is_setup_done": false}` → sale **1** e imprime
    cómo reclamar (túnel a `127.0.0.1:8290` y `/god-mode/`).
  - sin respuesta o respuesta que no es ese JSON → prueba la siguiente dirección; si ninguna sirve, sale **3**.
- `bin/up` (sin argumentos; cualquier argumento → sale 2 sin llamar a `docker`):
  - conserva las validaciones actuales del `.env`; además sale 2 si el `.env` define `PLANE_BIND_IP`.
  - `bind=127.0.0.1`; si `bin/claim-admin` sale 0 → `bind=100.88.136.51`. Exporta `PLANE_BIND_IP="$bind"` (pisa
    cualquier valor heredado) y corre, con los mismos argumentos de hoy, `config -q` y luego `up -d`.
  - termina con `publicado en http://100.88.136.51:8290 (administrador confirmado)` o con un mensaje que contenga
    `SIN PUBLICAR` y explique túnel → `/god-mode/` → `bin/claim-admin` → `bin/up`.
- `bin/check`: renderiza dos veces quitando `PLANE_BIND_IP` y `SPACE_REPLICAS` heredados. Sin variable: debe haber
  al menos un puerto y todos con `host_ip == "127.0.0.1"`. Con `PLANE_BIND_IP=100.88.136.51`: todos con esa IP. El
  resto de comprobaciones (mem_limit, 4 GiB, digest) no cambia.

**Tests primero**

`tests/test_compose.py` — (a) tras la línea `PINNED = …` añadir:

```python
LOOPBACK_IP = "127.0.0.1"
CONTROL_VARS = {"PLANE_BIND_IP", "SPACE_REPLICAS"}
```

(b) reemplazar `run_config` y la fixture `cfg` por:

```python
def run_config(
    env_file: Path, *extra: str, overrides: dict[str, str] | None = None
) -> subprocess.CompletedProcess[str]:
    clean = {k: v for k, v in os.environ.items() if k not in REQUIRED_KEYS | CONTROL_VARS}
    clean.update(overrides or {})
    return subprocess.run(
        ["docker", "compose", "-f", str(COMPOSE), "--env-file", str(env_file), "config", *extra],
        capture_output=True, text=True, env=clean, cwd=ROOT, check=False,
    )


def render(tmp_path_factory: pytest.TempPathFactory, overrides: dict[str, str] | None = None) -> dict:
    env_file = write_env(tmp_path_factory.mktemp("env") / "test.env", dummy_env())
    res = run_config(env_file, "--format", "json", overrides=overrides)
    assert res.returncode == 0, res.stderr
    return json.loads(res.stdout)


@pytest.fixture(scope="module")
def cfg(tmp_path_factory: pytest.TempPathFactory) -> dict:
    return render(tmp_path_factory)


@pytest.fixture(scope="module")
def cfg_published(tmp_path_factory: pytest.TempPathFactory) -> dict:
    return render(tmp_path_factory, {"PLANE_BIND_IP": TAILSCALE_IP})
```

(c) reemplazar `test_only_proxy_publishes_on_tailscale` por estos cuatro tests (los demás quedan igual):

```python
def test_default_bind_is_loopback_only(cfg: dict) -> None:
    publishing = {s for s, d in cfg["services"].items() if d.get("ports")}
    assert publishing == {"proxy"}
    ports = cfg["services"]["proxy"]["ports"]
    assert len(ports) == 1
    assert ports[0]["host_ip"] == LOOPBACK_IP
    assert str(ports[0]["published"]) == PUBLISHED_PORT
    assert int(ports[0]["target"]) == 80


def test_bind_ip_variable_publishes_on_tailscale(cfg_published: dict) -> None:
    publishing = {s for s, d in cfg_published["services"].items() if d.get("ports")}
    assert publishing == {"proxy"}
    ports = cfg_published["services"]["proxy"]["ports"]
    assert [(p["host_ip"], str(p["published"]), int(p["target"])) for p in ports] == [
        (TAILSCALE_IP, PUBLISHED_PORT, 80)
    ]


def test_compose_file_never_hardcodes_the_bind() -> None:
    port_lines = [line for line in COMPOSE.read_text().splitlines() if "8290:80" in line]
    assert port_lines == ['    ports: ["${PLANE_BIND_IP:-127.0.0.1}:8290:80"]']


def test_open_signup_disabled_from_first_boot(cfg: dict) -> None:
    for name in ("api", "worker", "beat-worker", "migrator"):
        assert cfg["services"][name]["environment"]["ENABLE_SIGNUP"] == "0", name
```

`tests/bats/scripts.bats` — contenido completo nuevo (los 4 tests de `gen-env` no cambian):

```bash
#!/usr/bin/env bats

setup() {
  ROOT="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  TMP="$(mktemp -d)"
  mkdir -p "$TMP/fakebin"
  cat > "$TMP/fakebin/docker" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_DOCKER_LOG"
printf 'PLANE_BIND_IP=%s SPACE_REPLICAS=%s\n' "${PLANE_BIND_IP:-unset}" "${SPACE_REPLICAS:-unset}" >> "$FAKE_DOCKER_ENV_LOG"
exit "${FAKE_DOCKER_EXIT:-0}"
EOF
  cat > "$TMP/fakebin/curl" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_CURL_LOG"
url="${*: -1}"
case "$url" in
  http://127.0.0.1:8290/api/instances/) mode="${FAKE_CURL_LOOPBACK:-down}" ;;
  http://100.88.136.51:8290/api/instances/) mode="${FAKE_CURL_TAILSCALE:-down}" ;;
  *) echo "URL inesperada: $url" >&2; exit 99 ;;
esac
case "$mode" in
  claimed) printf '{"config": {}, "instance": {"is_setup_done": true}}' ;;
  unclaimed) printf '{"config": {}, "instance": {"is_setup_done": false}}' ;;
  noinstance) printf '{"is_activated": false, "is_setup_done": false}' ;;
  string) printf '{"config": {}, "instance": {"is_setup_done": "true"}}' ;;
  html) printf '<html>502 Bad Gateway</html>' ;;
  *) exit 7 ;;
esac
exit 0
EOF
  chmod +x "$TMP/fakebin/docker" "$TMP/fakebin/curl"
  export FAKE_DOCKER_LOG="$TMP/docker.log"
  export FAKE_DOCKER_ENV_LOG="$TMP/docker-env.log"
  export FAKE_CURL_LOG="$TMP/curl.log"
  KEYS="WEB_URL SECRET_KEY LIVE_SERVER_SECRET_KEY DB_PASSWORD REDIS_PASSWORD MQ_PASSWORD MINIO_USER MINIO_PASSWORD"
}

teardown() {
  rm -rf "$TMP"
}

bind_ips() {
  cut -d' ' -f1 "$FAKE_DOCKER_ENV_LOG" | sort -u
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

@test "up se niega si el .env define PLANE_BIND_IP" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  echo 'PLANE_BIND_IP=0.0.0.0' >> "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 2 ]
  [[ "$output" == *"PLANE_BIND_IP"* ]]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "up rechaza argumentos desconocidos sin llamar a docker" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up" --publicar
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "up sin administrador valida, levanta y publica solo en loopback" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=unclaimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(sed -n 1p "$FAKE_DOCKER_LOG")" = "compose -p plane-graneros -f $ROOT/compose.yaml --env-file $TMP/app.env config -q" ]
  [ "$(sed -n 2p "$FAKE_DOCKER_LOG")" = "compose -p plane-graneros -f $ROOT/compose.yaml --env-file $TMP/app.env up -d" ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 2 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=127.0.0.1" ]
  [[ "$output" == *"SIN PUBLICAR"* ]]
  [[ "$output" == *"/god-mode/"* ]]
  [[ "$output" != *"publicado en"* ]]
}

@test "up con la API sin responder publica solo en loopback" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=127.0.0.1" ]
  [[ "$output" == *"SIN PUBLICAR"* ]]
}

@test "up con administrador confirmado publica en la IP Tailscale" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 2 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=100.88.136.51" ]
  [[ "$output" == *"publicado en http://100.88.136.51:8290"* ]]
  [[ "$output" != *"SIN PUBLICAR"* ]]
}

@test "up mantiene la publicación si el administrador se confirma por la IP Tailscale" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_TAILSCALE=claimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=100.88.136.51" ]
}

@test "up no publica si is_setup_done no es el booleano true" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=string PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=127.0.0.1" ]
}

@test "up ignora un PLANE_BIND_IP heredado del entorno" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_BIND_IP=0.0.0.0 FAKE_CURL_LOOPBACK=unclaimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=127.0.0.1" ]
}

@test "up no levanta si config -q falla" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_DOCKER_EXIT=1 PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -ne 0 ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 1 ]
}

@test "claim-admin confirma el administrador por loopback" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed "$ROOT/bin/claim-admin"
  [ "$status" -eq 0 ]
  [[ "$output" == *"administrador confirmado"* ]]
  [ "$(wc -l < "$FAKE_CURL_LOG")" -eq 1 ]
}

@test "claim-admin sale 1 y explica el túnel cuando no hay administrador" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=unclaimed FAKE_CURL_TAILSCALE=claimed "$ROOT/bin/claim-admin"
  [ "$status" -eq 1 ]
  [[ "$output" == *"/god-mode/"* ]]
  [[ "$output" == *"127.0.0.1:8290"* ]]
  [ "$(wc -l < "$FAKE_CURL_LOG")" -eq 1 ]
}

@test "claim-admin trata una instancia sin registrar como no reclamada" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=noinstance "$ROOT/bin/claim-admin"
  [ "$status" -eq 1 ]
}

@test "claim-admin sale 3 si ninguna dirección responde" {
  run env PATH="$TMP/fakebin:$PATH" "$ROOT/bin/claim-admin"
  [ "$status" -eq 3 ]
  [ "$(wc -l < "$FAKE_CURL_LOG")" -eq 2 ]
  [ "$(sed -n 1p "$FAKE_CURL_LOG" | awk '{print $NF}')" = "http://127.0.0.1:8290/api/instances/" ]
  [ "$(sed -n 2p "$FAKE_CURL_LOG" | awk '{print $NF}')" = "http://100.88.136.51:8290/api/instances/" ]
}

@test "claim-admin sale 3 ante una respuesta que no es JSON de Plane" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=html "$ROOT/bin/claim-admin"
  [ "$status" -eq 3 ]
  [[ "$output" != *"administrador confirmado"* ]]
}

@test "claim-admin no acepta is_setup_done como cadena" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=string "$ROOT/bin/claim-admin"
  [ "$status" -eq 3 ]
}

@test "claim-admin cae a la IP Tailscale si loopback no responde" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_TAILSCALE=claimed "$ROOT/bin/claim-admin"
  [ "$status" -eq 0 ]
  [ "$(wc -l < "$FAKE_CURL_LOG")" -eq 2 ]
}

@test "claim-admin no sigue redirecciones ni usa el proxy del entorno" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed "$ROOT/bin/claim-admin"
  [ "$status" -eq 0 ]
  line="$(sed -n 1p "$FAKE_CURL_LOG")"
  [[ "$line" == *"--noproxy"* ]]
  [[ "$line" == *"--max-time"* ]]
  [[ "$line" != *"--location"* ]]
  run grep -Eq '(^| )-[A-Za-z]*L' <<< "$line"
  [ "$status" -eq 1 ]
}

@test "claim-admin rechaza argumentos y no consulta nada" {
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=claimed "$ROOT/bin/claim-admin" http://otro-host:8290
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_CURL_LOG" ]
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

@test "check rechaza un compose cuyo bind por defecto es 0.0.0.0" {
  sed 's/PLANE_BIND_IP:-127\.0\.0\.1/PLANE_BIND_IP:-0.0.0.0/' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  grep -q 'PLANE_BIND_IP:-0.0.0.0' "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
  [[ "$output" != *"compose OK"* ]]
}

@test "check rechaza un compose con la IP Tailscale fija" {
  sed 's/\${PLANE_BIND_IP:-127\.0\.0\.1}:8290:80/100.88.136.51:8290:80/' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  grep -q '"100.88.136.51:8290:80"' "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
  [[ "$output" == *"127.0.0.1"* ]]
  [[ "$output" != *"compose OK"* ]]
}

@test "check rechaza un compose que ignora PLANE_BIND_IP" {
  sed 's/\${PLANE_BIND_IP:-127\.0\.0\.1}:8290:80/127.0.0.1:8290:80/' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  grep -q '"127.0.0.1:8290:80"' "$TMP/compose.yaml"
  run env PLANE_ENV_FILE="$TMP/nada.env" PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/check"
  [ "$status" -ne 0 ]
  [[ "$output" != *"compose OK"* ]]
}

@test "check no se deja influir por un PLANE_BIND_IP heredado" {
  run env PLANE_BIND_IP=0.0.0.0 PLANE_ENV_FILE="$TMP/nada.env" "$ROOT/bin/check"
  [ "$status" -eq 0 ]
  [[ "$output" == *"compose OK"* ]]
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

Rojo (tests escritos, código sin tocar):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 1 --rojo 'python3 -m pytest -q tests/test_compose.py && bats tests/bats/scripts.bats'`

**Implementación de referencia**

`compose.yaml` — en `x-app-env`, tras `AUTHENTICATION_RATE_LIMIT`:

```yaml
  # Registro abierto cerrado desde el primer arranque: Plane solo lee esta variable al crear la instancia
  # (configure_instance, v1.5.1; por defecto "1"). Los usuarios nuevos entran por invitación.
  ENABLE_SIGNUP: "0"
```

y en `proxy`, en lugar de la línea `ports` actual:

```yaml
    # Falla cerrado: sin PLANE_BIND_IP solo escucha en loopback. bin/up publica en la IP Tailscale
    # únicamente cuando bin/claim-admin confirma que la instancia ya tiene administrador.
    ports: ["${PLANE_BIND_IP:-127.0.0.1}:8290:80"]
```

Actualizar también el comentario de `compose.yaml:2` y el de `.env.example:2` (el bind ya no es fijo).

`bin/claim-admin`:

```bash
#!/usr/bin/env bash
# Confirma que Plane municipal ya tiene administrador (GET /api/instances/ -> instance.is_setup_done).
# Solo consulta dos direcciones fijas; no crea nada ni recibe credenciales.
# Salida: 0 reclamada; 1 sin administrador; 2 uso incorrecto; 3 la API no responde o responde otra cosa.
set -euo pipefail

PORT=8290

if [ "$#" -ne 0 ]; then
  echo "uso: bin/claim-admin (sin argumentos)" >&2
  exit 2
fi

for host in 127.0.0.1 100.88.136.51; do
  body="$(curl --silent --fail --noproxy '*' --max-time 5 "http://$host:$PORT/api/instances/" 2> /dev/null)" || continue
  verdict="$(jq -r '
    if type != "object" then "invalid"
    elif (.instance | type) == "object" and .instance.is_setup_done == true then "claimed"
    elif (.instance | type) == "object" and .instance.is_setup_done == false then "unclaimed"
    elif .is_activated == false and .is_setup_done == false then "unclaimed"
    else "invalid" end' <<< "$body" 2> /dev/null)" || verdict="invalid"
  case "$verdict" in
    claimed)
      echo "administrador confirmado ($host)"
      exit 0
      ;;
    unclaimed)
      {
        echo "la instancia todavía NO tiene administrador."
        echo "Abre un túnel al Xeon (ssh -L $PORT:127.0.0.1:$PORT <xeon>, o el reenvío de puertos del editor)"
        echo "hacia 127.0.0.1:$PORT, crea el administrador en http://localhost:$PORT/god-mode/ y vuelve a ejecutar."
      } >&2
      exit 1
      ;;
  esac
done

echo "la API de Plane no responde en 127.0.0.1:$PORT ni en 100.88.136.51:$PORT (¿migraciones en curso?)" >&2
exit 3
```

`bin/up` (reemplaza desde la línea 18 actual; las validaciones de las líneas 9-16 se conservan y se añade el control
de argumentos al inicio):

```bash
TAILSCALE_IP="100.88.136.51"

if [ "$#" -ne 0 ]; then
  echo "uso: bin/up (sin argumentos)" >&2
  exit 2
fi
# … validaciones existentes del .env …
if grep -Eq '^[[:space:]]*(export[[:space:]]+)?PLANE_BIND_IP=' "$ENV_FILE"; then
  echo "$ENV_FILE no debe definir PLANE_BIND_IP: lo decide bin/up" >&2
  exit 2
fi

bind="127.0.0.1"
if "$ROOT/bin/claim-admin" > /dev/null 2>&1; then
  bind="$TAILSCALE_IP"
fi
export PLANE_BIND_IP="$bind"

docker compose -p plane-graneros -f "$COMPOSE" --env-file "$ENV_FILE" config -q
docker compose -p plane-graneros -f "$COMPOSE" --env-file "$ENV_FILE" up -d

if [ "$bind" = "$TAILSCALE_IP" ]; then
  echo "publicado en http://$TAILSCALE_IP:8290 (administrador confirmado)"
else
  echo "SIN PUBLICAR en la tailnet: Plane escucha solo en 127.0.0.1:8290 hasta que exista el administrador."
  echo "Crea el administrador por túnel (http://localhost:8290/god-mode/), confirma con bin/claim-admin"
  echo "y vuelve a ejecutar bin/up para publicar."
fi
```

`bin/check` (reemplaza las líneas 28-41 actuales; el resto queda igual):

```bash
TAILSCALE_IP="100.88.136.51"

render() { # $1 = PLANE_BIND_IP ("" = sin definir); el resto, argumentos de «config»
  local bind="$1"
  shift
  if [ -n "$bind" ]; then
    env -u SPACE_REPLICAS PLANE_BIND_IP="$bind" \
      docker compose -f "$COMPOSE_FILE_PATH" --env-file "$tmp" config "$@"
  else
    env -u SPACE_REPLICAS -u PLANE_BIND_IP \
      docker compose -f "$COMPOSE_FILE_PATH" --env-file "$tmp" config "$@"
  fi
}

fail() {
  echo "$1" >&2
  exit 1
}

render "" -q || fail "compose inválido"
json="$(render "" --format json)"
published="$(render "$TAILSCALE_IP" --format json)"

jq -e '[.services[] | (.ports // [])[] | .host_ip // ""] | length > 0 and all(. == "127.0.0.1")' \
  <<< "$json" > /dev/null || fail "sin PLANE_BIND_IP todo puerto debe publicarse solo en 127.0.0.1"
jq -e --arg ip "$TAILSCALE_IP" '[.services[] | (.ports // [])[] | .host_ip // ""] | length > 0 and all(. == $ip)' \
  <<< "$published" > /dev/null || fail "con PLANE_BIND_IP el puerto debe publicarse solo en $TAILSCALE_IP"
```

**Verificación**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 1 'bin/check && python3 -m pytest -q tests/test_compose.py tests/test_no_secrets.py && bats tests/bats/scripts.bats && shellcheck bin/*'`

Salida esperada: `compose OK`; `28 passed` (24 + 4); `1..32` sin `not ok`; shellcheck sin salida.

**Criterios:** ninguna ruta de `bin/up` exporta otra cosa que `127.0.0.1` o `100.88.136.51`; `bin/claim-admin` no
acepta destino por argumento ni por variable; ningún test existente se borra salvo el reemplazado en (c). Commit:
`git add -- bin/claim-admin && git commit --only -- compose.yaml .env.example bin/up bin/check bin/claim-admin tests/test_compose.py tests/bats/scripts.bats`
(mensaje en español, con el porqué, sin atribución a IA).

## Tarea 2 — `bin/preflight`: compuertas previas automáticas y no destructivas

**Archivos:** `bin/preflight` (nuevo, 0755), `tests/bats/preflight.bats` (nuevo).

**Contrato:** sin argumentos. Solo consulta (`ss -ltnH`, `docker network ls -q`, `docker network inspect`,
`LC_ALL=C free -m`, `bin/check`); no crea archivos, redes ni contenedores. Evalúa **todas** las compuertas y las
reporta juntas por stderr (`FALLA: …`). Sale **0** e imprime `preflight OK …` solo si todas pasan; sale **1** si
alguna falla **o no se pudo comprobar** (falla cerrado).

1. **Puerto:** ninguna escucha en el puerto 8290 con dirección `127.0.0.1`, `100.88.136.51`, `0.0.0.0`, `*` o `[::]`
   (se ignora el sufijo `%interfaz`). Otras direcciones u otros puertos no bloquean.
2. **Subred:** ninguna red Docker, salvo `plane-graneros_interna`, se **solapa** con `10.213.90.0/27` (solapamiento
   real con `ipaddress`, no comparación de texto).
3. **RAM:** columna `available` de la fila `Mem:` de `LC_ALL=C free -m` ≥ 6144.
4. **Compose e imágenes con digest:** `bin/check` sale 0 (respeta `PLANE_COMPOSE_FILE` y `PLANE_ENV_FILE`).

**Test primero** — `tests/bats/preflight.bats`:

```bash
#!/usr/bin/env bats

setup() {
  ROOT="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  TMP="$(mktemp -d)"
  mkdir -p "$TMP/fakebin"
  REAL_DOCKER="$(command -v docker)"
  export REAL_DOCKER
  cat > "$TMP/fakebin/ss" <<'EOF'
#!/usr/bin/env bash
[ "$*" = "-ltnH" ] || { echo "ss: argumentos inesperados: $*" >&2; exit 64; }
[ "${FAKE_SS_FAIL:-0}" = "1" ] && exit 1
cat "$FAKE_SS_FILE"
EOF
  cat > "$TMP/fakebin/free" <<'EOF'
#!/usr/bin/env bash
[ "$*" = "-m" ] || { echo "free: argumentos inesperados: $*" >&2; exit 64; }
[ "${LC_ALL:-}" = "C" ] || { echo "free: falta LC_ALL=C" >&2; exit 65; }
printf '               total        used        free      shared  buff/cache   available\n'
printf 'Mem:           61844       32261       10769        3796       23267       %s\n' "${FAKE_FREE_AVAILABLE-29583}"
printf 'Swap:          39113       10822       28291\n'
EOF
  cat > "$TMP/fakebin/docker" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_DOCKER_LOG"
case "$1 ${2:-}" in
  "compose "*) exec "$REAL_DOCKER" "$@" ;;
  "network ls")
    [ "${FAKE_DOCKER_NETWORK_FAIL:-0}" = "1" ] && exit 1
    awk '{print "id" NR}' "$FAKE_NET_FILE"
    ;;
  "network inspect")
    [ "${FAKE_DOCKER_NETWORK_FAIL:-0}" = "1" ] && exit 1
    cat "$FAKE_NET_FILE"
    ;;
  *) echo "docker: llamada inesperada: $*" >&2; exit 64 ;;
esac
exit 0
EOF
  chmod +x "$TMP/fakebin/ss" "$TMP/fakebin/free" "$TMP/fakebin/docker"
  export FAKE_DOCKER_LOG="$TMP/docker.log"
  export FAKE_SS_FILE="$TMP/ss.txt"
  export FAKE_NET_FILE="$TMP/nets.txt"
  export PLANE_ENV_FILE="$TMP/nada.env"
  cat > "$FAKE_SS_FILE" <<'EOF'
LISTEN 0      4096   100.88.136.51:8090       0.0.0.0:*
LISTEN 0      128          0.0.0.0:22         0.0.0.0:*
LISTEN 0      4096      10.99.37.1:53         0.0.0.0:*
LISTEN 0      4096       127.0.0.1:3000       0.0.0.0:*
EOF
  cp "$FAKE_SS_FILE" "$TMP/ss.base"
  cat > "$FAKE_NET_FILE" <<'EOF'
bridge 172.17.0.0/16 
host 
none 
inventario-graneros_inventario-graneros_network 10.213.21.0/24 
municipio_servicios 10.250.120.0/24 
doble fd00:213::/64 10.213.77.0/28 
EOF
  export PATH="$TMP/fakebin:$PATH"
}

teardown() {
  rm -rf "$TMP"
}

ss_add() {
  printf 'LISTEN 0      4096   %s       0.0.0.0:*\n' "$1" >> "$FAKE_SS_FILE"
}

net_add() {
  printf '%s %s \n' "$1" "$2" >> "$FAKE_NET_FILE"
}

@test "con todo libre sale 0 y lo dice" {
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
  [[ "$output" == *"preflight OK"* ]]
  [[ "$output" != *"FALLA"* ]]
}

@test "falla si el puerto está ocupado en la IP Tailscale" {
  ss_add '100.88.136.51:8290'
  run "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" == *"8290"* ]]
  [[ "$output" != *"preflight OK"* ]]
}

@test "falla si el puerto está ocupado en loopback" {
  ss_add '127.0.0.1:8290'
  run "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
}

@test "falla si el puerto está ocupado en un comodín o con sufijo de interfaz" {
  for addr in '0.0.0.0:8290' '*:8290' '[::]:8290' '100.88.136.51%tailscale0:8290'; do
    cp "$TMP/ss.base" "$FAKE_SS_FILE"
    ss_add "$addr"
    run "$ROOT/bin/preflight"
    [ "$status" -eq 1 ]
  done
}

@test "otra dirección u otro puerto parecido no bloquean" {
  ss_add '10.99.37.1:8290'
  ss_add '127.0.0.1:18290'
  ss_add '100.88.136.51:82900'
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
}

@test "falla si la subred exacta ya existe y nombra la red" {
  net_add otra_red 10.213.90.0/27
  run "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" == *"otra_red"* ]]
}

@test "falla si una red más grande contiene la subred" {
  net_add red_grande 10.213.0.0/16
  run "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" == *"red_grande"* ]]
}

@test "falla si una red más chica cae dentro de la subred" {
  net_add red_chica 10.213.90.16/28
  run "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
}

@test "la red propia del proyecto no cuenta como choque" {
  net_add plane-graneros_interna 10.213.90.0/27
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
}

@test "una subred vecina no bloquea" {
  net_add vecina 10.213.90.32/27
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
}

@test "sin redes Docker pasa" {
  : > "$FAKE_NET_FILE"
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
}

@test "falla con menos de 6 GiB disponibles" {
  run env FAKE_FREE_AVAILABLE=6143 "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" == *"6143"* ]]
}

@test "pasa con 6 GiB justos" {
  run env FAKE_FREE_AVAILABLE=6144 "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
}

@test "falla cerrado si la salida de free no se puede leer" {
  run env FAKE_FREE_AVAILABLE=abc "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  run env FAKE_FREE_AVAILABLE= "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
}

@test "falla cerrado si Docker no responde al listar redes" {
  run env FAKE_DOCKER_NETWORK_FAIL=1 "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" != *"preflight OK"* ]]
}

@test "falla cerrado si ss falla" {
  run env FAKE_SS_FAIL=1 "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
}

@test "falla si una imagen del compose no tiene digest" {
  sed 's#makeplane/plane-proxy:v1.5.1@sha256:[0-9a-f]*#makeplane/plane-proxy:v1.5.1#' "$ROOT/compose.yaml" > "$TMP/compose.yaml"
  run env PLANE_COMPOSE_FILE="$TMP/compose.yaml" "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [[ "$output" == *"digest"* ]]
}

@test "reporta todas las compuertas en falla, no solo la primera" {
  ss_add '100.88.136.51:8290'
  net_add red_grande 10.213.0.0/16
  run env FAKE_FREE_AVAILABLE=100 "$ROOT/bin/preflight"
  [ "$status" -eq 1 ]
  [ "$(grep -c 'FALLA' <<< "$output")" -ge 3 ]
}

@test "solo consulta: ninguna llamada a docker fuera de lectura" {
  run "$ROOT/bin/preflight" some-argument
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
  run "$ROOT/bin/preflight"
  [ "$status" -eq 0 ]
  [ -s "$FAKE_DOCKER_LOG" ]
  run grep -Ev '^(network ls -q$|network inspect |compose .* config )' "$FAKE_DOCKER_LOG"
  [ "$status" -eq 1 ]
  [ ! -e "$TMP/nada.env" ]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 2 --rojo 'bats tests/bats/preflight.bats'`

**Implementación de referencia** — `bin/preflight`:

```bash
#!/usr/bin/env bash
# Compuertas previas al primer arranque de Plane municipal. Solo consulta; no crea ni modifica nada.
# Salida: 0 todo en orden; 1 alguna compuerta falla o no se pudo comprobar (falla cerrado); 2 uso incorrecto.
set -uo pipefail

ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
PORT=8290
SUBNET="10.213.90.0/27"
OWN_NETWORK="plane-graneros_interna"
MIN_AVAILABLE_MIB=6144
fails=0

if [ "$#" -ne 0 ]; then
  echo "uso: bin/preflight (sin argumentos)" >&2
  exit 2
fi

fallo() {
  echo "FALLA: $1" >&2
  fails=$((fails + 1))
}

# 1. Puerto libre en loopback, en la IP Tailscale y en comodines.
if listeners="$(ss -ltnH 2> /dev/null)"; then
  busy="$(awk -v port="$PORT" '{
      n = split($4, parts, ":")
      if (parts[n] != port) next
      addr = substr($4, 1, length($4) - length(port) - 1)
      sub(/%.*/, "", addr)
      if (addr == "127.0.0.1" || addr == "100.88.136.51" || addr == "0.0.0.0" || addr == "*" || addr == "[::]") print $4
    }' <<< "$listeners")"
  if [ -n "$busy" ]; then
    fallo "el puerto $PORT ya está en uso: $(tr '\n' ' ' <<< "$busy")"
  fi
else
  fallo "no se pudo consultar los puertos con ss"
fi

# 2. Subred libre: solapamiento real, no comparación de texto.
if ids="$(docker network ls -q 2> /dev/null)"; then
  nets=""
  inspect_ok=1
  if [ -n "$ids" ]; then
    read -r -a id_list <<< "$(tr '\n' ' ' <<< "$ids")"
    nets="$(docker network inspect -f '{{.Name}} {{range .IPAM.Config}}{{.Subnet}} {{end}}' "${id_list[@]}" 2> /dev/null)" \
      || inspect_ok=0
  fi
  if [ "$inspect_ok" -ne 1 ]; then
    fallo "no se pudo inspeccionar las redes de Docker"
  elif ! clash="$(python3 -I -c '
import ipaddress
import sys

target = ipaddress.ip_network(sys.argv[1])
clashes = []
for line in sys.stdin:
    parts = line.split()
    if not parts or parts[0] == sys.argv[2]:
        continue
    for raw in parts[1:]:
        try:
            net = ipaddress.ip_network(raw, strict=False)
        except ValueError:
            continue
        if net.version == target.version and net.overlaps(target):
            clashes.append(parts[0] + " " + raw)
print("; ".join(clashes))
sys.exit(1 if clashes else 0)
' "$SUBNET" "$OWN_NETWORK" <<< "$nets")"; then
    fallo "la subred $SUBNET se solapa con otra red de Docker: $clash"
  fi
else
  fallo "no se pudo listar las redes de Docker"
fi

# 3. Memoria disponible.
avail="$(LC_ALL=C free -m 2> /dev/null | awk '$1 == "Mem:" {print $7}')"
if ! [[ "$avail" =~ ^[0-9]+$ ]]; then
  fallo "no se pudo leer la memoria disponible"
elif ((10#$avail < MIN_AVAILABLE_MIB)); then
  fallo "memoria disponible ${avail} MiB, se exigen ${MIN_AVAILABLE_MIB} MiB"
fi

# 4. Compose válido, bind seguro e imágenes fijadas por digest.
if ! check_out="$("$ROOT/bin/check" 2>&1)"; then
  fallo "bin/check: $check_out"
fi

if ((fails > 0)); then
  echo "preflight: $fails compuerta(s) en falla; no arrancar" >&2
  exit 1
fi
echo "preflight OK (puerto $PORT libre, subred $SUBNET libre, ${avail} MiB disponibles, compose OK)"
```

(`bin/check` ya emite «una imagen no está fijada por digest», que es lo que busca el test de digest.)

**Verificación**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 2 'bats tests/bats/preflight.bats && shellcheck bin/*'`

Salida esperada: `1..19` sin `not ok`; shellcheck sin salida.

**Criterios:** el script no usa `set -e` (acumula fallas) pero ninguna compuerta sin comprobar cuenta como pasada;
no escribe en disco. **No ejecutar `bin/preflight` real como parte de la tarea más allá de los tests** (es inocuo,
pero la decisión de desplegar es de César). Commit:
`git add -- bin/preflight tests/bats/preflight.bats && git commit --only -- bin/preflight tests/bats/preflight.bats`.

## Tarea 3 — `space` apagado por defecto (`SPACE_REPLICAS`), `bin/up --con-space`

**Archivos:** `compose.yaml`, `bin/up`, `tests/test_compose.py`, `tests/bats/scripts.bats`.

**Contratos**

- `compose.yaml`, servicio `space`: añade `deploy: {replicas: ${SPACE_REPLICAS:-0}}` (en bloque, con comentario que
  cite que es la vista pública `/spaces`). Conserva `mem_limit`/`memswap_limit`/`cpus` (el presupuesto no cambia).
- `compose.yaml`, servicio `proxy`: `depends_on: [web, admin, live, api, plane-minio]` (sin `space`).
- `bin/up [--con-space]`: único argumento admitido; cualquier otro → sale 2. Exporta `SPACE_REPLICAS=1` con la
  bandera y `SPACE_REPLICAS=0` sin ella (pisa el valor heredado). Sale 2 si el `.env` define `SPACE_REPLICAS`.
  No se tocan `live` ni ningún `mem_limit` (ver Diagnóstico 3).

**Tests primero**

`tests/test_compose.py` — añadir al final:

```python
def test_space_is_off_by_default(cfg: dict) -> None:
    assert cfg["services"]["space"]["deploy"]["replicas"] == 0


def test_space_can_be_enabled(tmp_path_factory: pytest.TempPathFactory) -> None:
    enabled = render(tmp_path_factory, {"SPACE_REPLICAS": "1"})
    assert enabled["services"]["space"]["deploy"]["replicas"] == 1


def test_only_space_is_scaled_to_zero(cfg: dict) -> None:
    zero = {n for n, s in cfg["services"].items() if s.get("deploy", {}).get("replicas", 1) == 0}
    assert zero == {"space"}


def test_nothing_depends_on_space(cfg: dict) -> None:
    for name, svc in cfg["services"].items():
        assert "space" not in svc.get("depends_on", {}), name
```

`tests/bats/scripts.bats` — añadir tras `bind_ips()`:

```bash
space_replicas() {
  cut -d' ' -f2 "$FAKE_DOCKER_ENV_LOG" | sort -u
}
```

y, tras el test «up no levanta si config -q falla», estos cuatro:

```bash
@test "up deja space apagado por defecto aunque el entorno diga otra cosa" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" SPACE_REPLICAS=5 PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 0 ]
  [ "$(space_replicas)" = "SPACE_REPLICAS=0" ]
}

@test "up --con-space enciende space sin cambiar los comandos de compose" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up" --con-space
  [ "$status" -eq 0 ]
  [ "$(space_replicas)" = "SPACE_REPLICAS=1" ]
  [ "$(sed -n 2p "$FAKE_DOCKER_LOG")" = "compose -p plane-graneros -f $ROOT/compose.yaml --env-file $TMP/app.env up -d" ]
  [ "$(wc -l < "$FAKE_DOCKER_LOG")" -eq 2 ]
}

@test "up --con-space no altera la decisión de publicación" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" FAKE_CURL_LOOPBACK=unclaimed PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up" --con-space
  [ "$status" -eq 0 ]
  [ "$(bind_ips)" = "PLANE_BIND_IP=127.0.0.1" ]
}

@test "up se niega si el .env define SPACE_REPLICAS" {
  "$ROOT/bin/gen-env" "$TMP/app.env"
  echo 'SPACE_REPLICAS=3' >> "$TMP/app.env"
  run env PATH="$TMP/fakebin:$PATH" PLANE_ENV_FILE="$TMP/app.env" "$ROOT/bin/up"
  [ "$status" -eq 2 ]
  [[ "$output" == *"SPACE_REPLICAS"* ]]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 3 --rojo 'python3 -m pytest -q tests/test_compose.py && bats tests/bats/scripts.bats'`

**Implementación de referencia**

`compose.yaml`, en `space`, entre `depends_on` y `mem_limit`:

```yaml
    # Vista pública de proyectos publicados (/spaces): sin audiencia en una instancia que solo vive en la tailnet.
    # Apagado por defecto para no sostener un proceso Node; bin/up --con-space lo enciende (variable oficial de Plane).
    deploy:
      replicas: ${SPACE_REPLICAS:-0}
```

`bin/up`: el control de argumentos de la Tarea 1 pasa a ser

```bash
space_replicas=0
for arg in "$@"; do
  case "$arg" in
    --con-space) space_replicas=1 ;;
    *)
      echo "uso: bin/up [--con-space]" >&2
      exit 2
      ;;
  esac
done
```

el `grep` del `.env` pasa a `(PLANE_BIND_IP|SPACE_REPLICAS)=` (mensaje que nombre la variable encontrada o ambas) y
el `export` a `export PLANE_BIND_IP="$bind" SPACE_REPLICAS="$space_replicas"`.

**Verificación**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 3 'bin/check && python3 -m pytest -q tests/test_compose.py && bats tests/bats/scripts.bats && shellcheck bin/*'`

Salida esperada: `compose OK`; `28 passed`; `1..36` sin `not ok`; shellcheck sin salida.

**Criterios:** `test_services_exact`, `test_total_memory_within_4gib` y el resto siguen en verde sin tocarlos
(`space` sigue declarado). Commit: `git commit --only -- compose.yaml bin/up tests/test_compose.py tests/bats/scripts.bats`.

## Tarea 4 — `bin/restore-test`: prueba de restauración automatizada

**Archivos:** `bin/restore-test` (nuevo, 0755), `tests/bats/restore.bats` (nuevo).

**Contrato:** `bin/restore-test [archivo.dump]`.

- Sin argumento toma el `plane-graneros-*.dump` de nombre mayor en `${PLANE_BACKUP_DIR:-$HOME/respaldos-muni/plane-graneros}`.
  Más de un argumento, o `PLANE_RESTORE_WAIT_SECONDS` fuera de `1..600` → sale 2.
- Sale **2** sin llamar a Docker si no hay respaldo, o si el directorio o el archivo pertenecen a otra entidad (misma
  regla que `bin/backup-db:10-14`: `hefesto` o `/personal/`, sin distinguir mayúsculas). Sale **1** sin llamar a
  Docker si el archivo está vacío o no empieza por `PGDMP`.
- Lanza **un** contenedor desechable `plane-graneros-restore-test-<pid>` con la imagen `postgres:…@sha256:…` leída de
  `compose.yaml` (exactamente una coincidencia; si no, sale 2), con `-d --rm --network none --memory 512m
  --memory-swap 512m --cpus 1 --pids-limit 200 --security-opt no-new-privileges:true --tmpfs /var/lib/postgresql/data
  -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=restore`; la imagen es el último argumento. Sin puertos, sin
  volúmenes, sin contraseñas (sin red, `trust` no expone nada).
- Espera con `docker exec <nombre> pg_isready -q -h 127.0.0.1 -U postgres -d restore` (por TCP: ver Diagnóstico 4),
  un intento por segundo hasta `PLANE_RESTORE_WAIT_SECONDS` (por defecto 60).
- Restaura con `docker exec -i <nombre> pg_restore --exit-on-error --no-owner --no-privileges -U postgres -d restore`
  leyendo el dump por stdin; luego `SELECT count(*) FROM django_migrations` y `SELECT count(*) FROM issues` con `psql -tAc`.
- Éxito (sale 0) solo si `pg_restore` sale 0, ambos conteos son enteros y hay ≥ 1 migración; imprime
  `restauración OK <archivo> migraciones=<n> issues=<n>`. Cualquier otra cosa → sale 1.
- **Siempre** elimina el contenedor (`trap … EXIT` con `docker rm -f <nombre>`), también al fallar. No toca la
  instancia viva, ni el `.env`, ni los respaldos.

**Test primero** — `tests/bats/restore.bats`:

```bash
#!/usr/bin/env bats

setup() {
  ROOT="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  TMP="$(mktemp -d)"
  mkdir -p "$TMP/fakebin"
  cat > "$TMP/fakebin/docker" <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> "$FAKE_DOCKER_LOG"
case "$1" in
  run)
    [ "${FAKE_RUN_FAIL:-0}" = "1" ] && exit 125
    echo "0123456789ab"
    ;;
  exec)
    case "$*" in
      *pg_isready*) [ "${FAKE_READY:-1}" = "1" ] || exit 2 ;;
      *pg_restore*)
        cat > "$FAKE_RESTORED"
        [ "${FAKE_RESTORE_FAIL:-0}" = "1" ] && exit 1
        ;;
      *django_migrations*) echo "${FAKE_MIGRATIONS-120}" ;;
      *"FROM issues"*) echo "${FAKE_ISSUES-7}" ;;
      *) echo "docker exec inesperado: $*" >&2; exit 64 ;;
    esac
    ;;
  rm) : ;;
  *) echo "docker inesperado: $*" >&2; exit 64 ;;
esac
exit 0
EOF
  cat > "$TMP/fakebin/sleep" <<'EOF'
#!/usr/bin/env bash
printf 'sleep %s\n' "$*" >> "$FAKE_SLEEP_LOG"
EOF
  chmod +x "$TMP/fakebin/docker" "$TMP/fakebin/sleep"
  export FAKE_DOCKER_LOG="$TMP/docker.log"
  export FAKE_SLEEP_LOG="$TMP/sleep.log"
  export FAKE_RESTORED="$TMP/restored.bin"
  export PATH="$TMP/fakebin:$PATH"
  export PLANE_BACKUP_DIR="$TMP/respaldos-muni/plane-graneros"
  mkdir -p "$PLANE_BACKUP_DIR"
  OLD="$PLANE_BACKUP_DIR/plane-graneros-20261125-033000.dump"
  NEW="$PLANE_BACKUP_DIR/plane-graneros-20261126-033000.dump"
  printf 'PGDMP-cuerpo-antiguo' > "$OLD"
  printf 'PGDMP-cuerpo-reciente' > "$NEW"
}

teardown() {
  rm -rf "$TMP"
}

container() {
  grep -o 'plane-graneros-restore-test-[0-9]*' "$FAKE_DOCKER_LOG" | head -n 1
}

@test "restaura el respaldo más reciente y reporta los conteos" {
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 0 ]
  cmp "$FAKE_RESTORED" "$NEW"
  [[ "$output" == *"restauración OK"* ]]
  [[ "$output" == *"$NEW"* ]]
  [[ "$output" == *"migraciones=120"* ]]
  [[ "$output" == *"issues=7"* ]]
}

@test "el contenedor desechable no tiene red, puertos, volúmenes ni contraseñas" {
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 0 ]
  [ "$(grep -c '^run ' "$FAKE_DOCKER_LOG")" -eq 1 ]
  line="$(grep '^run ' "$FAKE_DOCKER_LOG")"
  [[ "$line" == *"--rm"* ]]
  [[ "$line" == *"--network none"* ]]
  [[ "$line" == *"--memory 512m"* ]]
  [[ "$line" == *"--memory-swap 512m"* ]]
  [[ "$line" == *"--tmpfs /var/lib/postgresql/data"* ]]
  [[ "$line" == *"--security-opt no-new-privileges:true"* ]]
  [[ "$line" != *" -p "* ]]
  [[ "$line" != *"--publish"* ]]
  [[ "$line" != *" -v "* ]]
  [[ "$line" != *"--volume"* ]]
  [[ "$line" != *"PASSWORD"* ]]
  image="$(grep -o 'postgres:[^ ]*@sha256:[0-9a-f]\{64\}' "$ROOT/compose.yaml")"
  [ -n "$image" ]
  [[ "$line" == *" $image" ]]
}

@test "restaura con pg_restore estricto leyendo por stdin y sondea por TCP" {
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 0 ]
  name="$(container)"
  grep -qx "exec $name pg_isready -q -h 127.0.0.1 -U postgres -d restore" "$FAKE_DOCKER_LOG"
  grep -qx "exec -i $name pg_restore --exit-on-error --no-owner --no-privileges -U postgres -d restore" "$FAKE_DOCKER_LOG"
  [ ! -e "$FAKE_SLEEP_LOG" ]
}

@test "elimina el contenedor al terminar bien" {
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 0 ]
  name="$(container)"
  [ -n "$name" ]
  grep -qx "rm -f $name" "$FAKE_DOCKER_LOG"
}

@test "si pg_restore falla sale distinto de 0 y elimina el contenedor" {
  run env FAKE_RESTORE_FAIL=1 "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
  [[ "$output" != *"restauración OK"* ]]
  grep -qx "rm -f $(container)" "$FAKE_DOCKER_LOG"
}

@test "un respaldo restaurado sin migraciones es un fallo" {
  run env FAKE_MIGRATIONS=0 "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
  [[ "$output" != *"restauración OK"* ]]
}

@test "un conteo no numérico es un fallo" {
  run env FAKE_ISSUES= "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
  run env FAKE_MIGRATIONS=ERROR "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
}

@test "sin respaldos sale 2 y no llama a docker" {
  rm -f "$OLD" "$NEW"
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
  run env PLANE_BACKUP_DIR="$TMP/no-existe" "$ROOT/bin/restore-test"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "rechaza un archivo que no es un dump y no llama a docker" {
  printf 'no es un dump' > "$PLANE_BACKUP_DIR/plane-graneros-20261127-033000.dump"
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 1 ]
  : > "$PLANE_BACKUP_DIR/plane-graneros-20261127-033000.dump"
  run "$ROOT/bin/restore-test"
  [ "$status" -eq 1 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "se niega a leer respaldos de otra entidad" {
  run env PLANE_BACKUP_DIR="$TMP/personal/plane" "$ROOT/bin/restore-test"
  [ "$status" -eq 2 ]
  mkdir -p "$TMP/Hefesto-respaldos"
  cp "$NEW" "$TMP/Hefesto-respaldos/plane-graneros-20261126-033000.dump"
  run "$ROOT/bin/restore-test" "$TMP/Hefesto-respaldos/plane-graneros-20261126-033000.dump"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}

@test "si PostgreSQL nunca queda listo falla, no restaura y elimina el contenedor" {
  run env FAKE_READY=0 PLANE_RESTORE_WAIT_SECONDS=3 "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
  [ "$(grep -c 'pg_isready' "$FAKE_DOCKER_LOG")" -eq 3 ]
  [ "$(wc -l < "$FAKE_SLEEP_LOG")" -eq 3 ]
  run grep -c 'pg_restore' "$FAKE_DOCKER_LOG"
  [ "$output" = "0" ]
  grep -qx "rm -f $(container)" "$FAKE_DOCKER_LOG"
}

@test "acepta una ruta explícita" {
  run "$ROOT/bin/restore-test" "$OLD"
  [ "$status" -eq 0 ]
  cmp "$FAKE_RESTORED" "$OLD"
}

@test "si docker run falla sale distinto de 0 sin restaurar" {
  run env FAKE_RUN_FAIL=1 "$ROOT/bin/restore-test"
  [ "$status" -ne 0 ]
  [ ! -e "$FAKE_RESTORED" ]
}

@test "rechaza una espera inválida y argumentos de más" {
  run env PLANE_RESTORE_WAIT_SECONDS=abc "$ROOT/bin/restore-test"
  [ "$status" -eq 2 ]
  run env PLANE_RESTORE_WAIT_SECONDS=0 "$ROOT/bin/restore-test"
  [ "$status" -eq 2 ]
  run "$ROOT/bin/restore-test" "$OLD" "$NEW"
  [ "$status" -eq 2 ]
  [ ! -s "$FAKE_DOCKER_LOG" ]
}
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 4 --rojo 'bats tests/bats/restore.bats'`

**Implementación de referencia** — `bin/restore-test`:

```bash
#!/usr/bin/env bash
# Prueba de restauración: carga un pg_dump de Plane municipal en un PostgreSQL desechable (misma imagen que
# plane-db, sin red, datos en tmpfs, tope 512 MiB) y comprueba que trae datos. No toca la instancia viva.
set -euo pipefail

ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
DIR="${PLANE_BACKUP_DIR:-$HOME/respaldos-muni/plane-graneros}"
WAIT="${PLANE_RESTORE_WAIT_SECONDS:-60}"

foreign() { # 0 si la ruta parece de otra entidad
  local lower="${1,,}"
  [[ "$lower" == *hefesto* || "$lower" == */personal/* ]]
}

if [ "$#" -gt 1 ]; then
  echo "uso: bin/restore-test [archivo.dump]" >&2
  exit 2
fi
if ! [[ "$WAIT" =~ ^[0-9]+$ ]] || ((10#$WAIT < 1 || 10#$WAIT > 600)); then
  echo "PLANE_RESTORE_WAIT_SECONDS debe ser un entero entre 1 y 600" >&2
  exit 2
fi

dump="${1:-}"
if [ -z "$dump" ]; then
  if foreign "$DIR"; then
    echo "directorio de otra entidad: $DIR" >&2
    exit 2
  fi
  dump="$(find "$DIR" -maxdepth 1 -type f -name 'plane-graneros-*.dump' 2> /dev/null | sort | tail -n 1 || true)"
fi
if [ -n "$dump" ] && foreign "$dump"; then
  echo "respaldo de otra entidad: $dump" >&2
  exit 2
fi
if [ -z "$dump" ] || [ ! -f "$dump" ]; then
  echo "no hay respaldo que probar en $DIR" >&2
  exit 2
fi
if [ ! -s "$dump" ] || [ "$(head -c 5 "$dump")" != "PGDMP" ]; then
  echo "no es un dump válido de PostgreSQL: $dump" >&2
  exit 1
fi

image="$(sed -n 's/^[[:space:]]*image:[[:space:]]*\(postgres:[^[:space:]@]*@sha256:[0-9a-f]\{64\}\)[[:space:]]*$/\1/p' "$ROOT/compose.yaml")"
if [ -z "$image" ] || [ "$(wc -l <<< "$image")" -ne 1 ]; then
  echo "no se pudo determinar la imagen de PostgreSQL en compose.yaml" >&2
  exit 2
fi

name="plane-graneros-restore-test-$$"
cleanup() {
  docker rm -f "$name" > /dev/null 2>&1 || true
}
trap cleanup EXIT

docker run -d --rm --name "$name" --network none --memory 512m --memory-swap 512m --cpus 1 --pids-limit 200 \
  --security-opt no-new-privileges:true --tmpfs /var/lib/postgresql/data \
  -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=restore "$image" > /dev/null

ready=0
for _ in $(seq 1 "$((10#$WAIT))"); do
  if docker exec "$name" pg_isready -q -h 127.0.0.1 -U postgres -d restore > /dev/null 2>&1; then
    ready=1
    break
  fi
  sleep 1
done
if [ "$ready" -ne 1 ]; then
  echo "el PostgreSQL desechable no quedó listo en ${WAIT}s" >&2
  exit 1
fi

if ! docker exec -i "$name" pg_restore --exit-on-error --no-owner --no-privileges -U postgres -d restore < "$dump"; then
  echo "pg_restore falló con $dump" >&2
  exit 1
fi

count() {
  docker exec "$name" psql -U postgres -d restore -tAc "SELECT count(*) FROM $1"
}
migrations="$(count django_migrations)" || migrations=""
issues="$(count issues)" || issues=""
if ! [[ "$migrations" =~ ^[0-9]+$ && "$issues" =~ ^[0-9]+$ ]]; then
  echo "no se pudo contar filas tras restaurar $dump" >&2
  exit 1
fi
if ((10#$migrations < 1)); then
  echo "el respaldo restaurado no trae migraciones: está vacío" >&2
  exit 1
fi

echo "restauración OK $dump migraciones=$migrations issues=$issues"
```

Nota para el test «se niega a leer respaldos de otra entidad»: el primer caso usa un directorio que **no existe**
(`$TMP/personal/plane`); debe salir 2 por la regla de entidad, antes de buscar archivos.

**Verificación**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 4 'bats tests/bats/restore.bats && python3 -m pytest -q tests/test_no_secrets.py && shellcheck bin/*'`

Salida esperada: `1..14` sin `not ok`; `4 passed`; shellcheck sin salida.

**Criterios:** ningún `docker` fuera de `run`, `exec`, `rm -f` sobre el contenedor propio; el script no acepta
nombre de contenedor ni imagen por variable; **no ejecutarlo contra el Docker real**. Commit:
`git add -- bin/restore-test tests/bats/restore.bats && git commit --only -- bin/restore-test tests/bats/restore.bats`.

## Tarea 5 — Runbook de despliegue versionado

**Archivos:** `docs/DESPLIEGUE.md` (nuevo), `README.md`, `tests/test_runbook.py` (nuevo).

**Contrato:** el runbook reemplaza los pasos de la Tarea 5 del plan original con el orden nuevo y nombra cada script
de `bin/`. `README.md` enlaza a `docs/DESPLIEGUE.md`. El documento no instruye abrir `/god-mode/` por la IP Tailscale
antes de reclamar (no contiene la cadena `http://100.88.136.51:8290/god-mode/`).

**Test primero** — `tests/test_runbook.py`:

```python
"""El runbook de despliegue nombra todos los scripts, en el orden que cierra la ventana de toma."""
from __future__ import annotations

import re
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
RUNBOOK = ROOT / "docs" / "DESPLIEGUE.md"
SCRIPT_REF = re.compile(r"(?<![/\w])bin/([a-z][a-z0-9-]*)")
ORDER = ("preflight", "gen-env", "check", "up", "claim-admin", "backup-db", "restore-test")


def scripts() -> set[str]:
    return {p.name for p in (ROOT / "bin").iterdir() if p.is_file()}


def test_every_script_is_documented() -> None:
    text = RUNBOOK.read_text()
    assert scripts() == set(SCRIPT_REF.findall(text))


def test_scripts_are_executable() -> None:
    for name in scripts():
        assert (ROOT / "bin" / name).stat().st_mode & 0o111, name


def test_steps_appear_in_safe_order() -> None:
    text = RUNBOOK.read_text()
    first = [text.index(f"`bin/{name}`") for name in ORDER]
    assert first == sorted(first)


def test_admin_is_claimed_before_publishing() -> None:
    text = RUNBOOK.read_text()
    assert "http://localhost:8290/god-mode/" in text
    assert "http://100.88.136.51:8290/god-mode/" not in text
    assert text.index("http://localhost:8290/god-mode/") < text.index("publicado en http://100.88.136.51:8290")


def test_readme_links_the_runbook() -> None:
    assert "docs/DESPLIEGUE.md" in (ROOT / "README.md").read_text()
```

Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 5 --rojo 'python3 -m pytest -q tests/test_runbook.py'`

**Verificación**

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras 5 'python3 -m pytest -q tests/test_runbook.py tests/test_no_secrets.py'`

Salida esperada: `9 passed` (5 + 4).

**Criterios:** el runbook no contiene secretos, tokens ni la IP de ningún otro servicio. Commit:
`git add -- docs/DESPLIEGUE.md tests/test_runbook.py && git commit --only -- docs/DESPLIEGUE.md README.md tests/test_runbook.py`.

(El contenido del runbook va al final de esta tarea; sus títulos `## …` son del documento, no del plan.)

**Contenido** — `docs/DESPLIEGUE.md` (transcribir; se puede pulir la redacción sin cambiar el orden de la primera
mención de cada script ni las URL):

````markdown
# Despliegue de Plane municipal (plane-graneros)

Plane Community Edition v1.5.1 de la Municipalidad de Graneros, en el Xeon, accesible solo por Tailscale. Instancia
municipal: nada de Hefesto ni de otra entidad entra aquí. El encendido lo decide César. Todos los comandos se
ejecutan desde la raíz del repo.

## 1. Compuertas

`bin/preflight` debe terminar en `preflight OK`. Comprueba puerto 8290 libre, subred `10.213.90.0/27` sin
solapamiento, al menos 6144 MiB disponibles y el compose con imágenes fijadas por digest. Si sale 1, no seguir.

## 2. Secretos

`bin/gen-env` crea `.env` (0600) sin imprimir valores. `bin/check` debe decir `compose OK`.

## 3. Arranque sin publicar

```bash
docker compose -p plane-graneros -f compose.yaml --env-file .env pull
```

Luego `bin/up`. La primera vez termina en `SIN PUBLICAR`: Plane escucha solo en `127.0.0.1:8290`, nadie en la
tailnet lo ve. Esperar a que `migrator` quede en `Exited (0)` y el resto arriba
(`docker compose -p plane-graneros ps -a`). `space` no arranca: está apagado por defecto.

Medir: `docker stats --no-stream $(docker compose -p plane-graneros ps -q)`. Ningún servicio sobre el 85 % de su
tope y ninguno con `OOMKilled`. Si alguno lo pasa: detener, ajustar el tope en el repo (cambio con revisión), nunca a
mano.

## 4. Reclamar la instancia

Mientras no exista el administrador, quien llegue primero a `/god-mode/` se queda con la instancia. Por eso se hace
antes de publicar, por túnel:

```bash
ssh -L 8290:127.0.0.1:8290 <xeon>
```

(o el reenvío de puertos del editor). Abrir `http://localhost:8290/god-mode/` y crear el administrador. Al enviar el
formulario el navegador redirige a la URL de la tailnet, que todavía no responde: es lo esperado, el administrador ya
quedó creado.

`bin/claim-admin` lo confirma: sale 0 con `administrador confirmado`; 1 si todavía no hay administrador; 3 si la API
no responde (migraciones en curso: esperar y repetir).

## 5. Publicar en la tailnet

Ejecutar de nuevo el script de arranque. Ahora termina en `publicado en http://100.88.136.51:8290`. Comprobar:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://100.88.136.51:8290/    # 200
curl -m 5 http://192.168.1.3:8290/                                      # debe fallar: no está en la LAN
```

En god-mode (ya por la URL de la tailnet): confirmar que el registro abierto está desactivado (el compose arranca
con `ENABLE_SIGNUP=0`), desactivar la telemetría y dejar el correo sin configurar.

## 6. Workspace, token y datos iniciales

Crear en la interfaz el workspace `graneros`. Crear un token de API de un usuario con acceso solo a ese workspace y
guardarlo en `~/.config/plane-graneros/api.key` (0600; nunca por argumento ni por chat). Ejecutar
`python3 seed/plane_seed.py` dos veces: la primera crea; la segunda no debe mostrar líneas `+ `.

## 7. Adjuntos

Subir un archivo de hasta 5 MB a una tarjeta desechable, descargarlo y comparar `sha256sum`.

## 8. Respaldo y prueba de restauración

```bash
mkdir -p ~/.config/systemd/user
cp deploy/systemd/plane-graneros-backup.* ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now plane-graneros-backup.timer
```

`bin/backup-db` a mano debe decir `respaldo OK`. `bin/restore-test` carga ese respaldo en un PostgreSQL desechable
(sin red, en memoria, se elimina solo) y debe decir `restauración OK` con `migraciones` mayor que 0. Repetirlo
después de cada actualización de Plane y cuando se dude de un respaldo.

## 9. Poda del Xeon

Añadir `plane-graneros-*` a la lista de contenedores conservados del podador para que la poda horaria no lo detenga.

## Operación

- **Volver a levantar:** el script de arranque es idempotente. Publica en la tailnet solo si la API confirma que hay
  administrador; si la API no responde en ese momento, deja la instancia en loopback (falla cerrado) y basta
  repetirlo cuando responda.
- **Vista pública (`/spaces`):** apagada para no sostener un proceso sin uso. Se enciende arrancando con
  `--con-space` y se apaga arrancando sin la bandera.
- **Volúmenes borrados** (`down -v`): la instancia vuelve a estar sin administrador y el arranque la deja sin
  publicar; repetir desde el paso 4.
- **Nunca** definir `PLANE_BIND_IP` ni `SPACE_REPLICAS` en `.env`: el arranque lo rechaza.
````

`README.md`: añadir una sección «Despliegue» con una línea que enlace `docs/DESPLIEGUE.md`.

Reglas que el test impone al redactar: la primera mención entre comillas invertidas de cada script sigue el orden
`preflight`, `gen-env`, `check`, `up`, `claim-admin`, `backup-db`, `restore-test`; no se nombra ningún `bin/<algo>`
que no exista.

## Verificación final

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plane-graneros-mejoras final 'bin/check && python3 -m pytest -q tests && bats tests/bats && shellcheck bin/* && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida esperada: `compose OK`; pytest `58 passed` (28 compose + 4 no_secrets + 21 seed + 5 runbook); bats `1..80`
sin `not ok` (11 backup + 19 preflight + 14 restore + 36 scripts); shellcheck sin salida; ambos escáneres con
salida 0 (salida 1 = hallazgo alto: se corrige, no se silencia).

Tras construir, comprobar con `git status --short` y `git diff develop --stat` que solo cambiaron los archivos de
las tareas y que no se tocó nada de `~/.claude/skills/` ni se creó `.env`.

## Riesgos (para quien despliegue)

1. **Alta del admin por túnel sin probar en vivo.** El análisis de CSRF/redirección es de lectura de código
   (Diagnóstico 1). Si el formulario de `/god-mode/` no funcionara por `localhost:8290`, la instancia queda **sin
   publicar** (falla cerrado) y se resuelve en una ronda nueva; nunca publicando sin administrador.
2. **`bin/up` con la API caída despublica.** Reejecutarlo mientras `api` reinicia devuelve el proxy a loopback hasta
   repetirlo. Es deliberado (falla cerrado) y está en el runbook.
3. **Loopback no es aislamiento total:** durante la ventana, procesos locales del Xeon alcanzan `127.0.0.1:8290`.
   Es una superficie mucho menor que la tailnet, no nula.
4. **`ENABLE_SIGNUP=0` solo vale en el primer arranque** (se copia a la base al crear la instancia). Con volúmenes
   ya creados habría que cambiarlo en god-mode.
5. **`space` con réplicas 0** no se probó con `up` real (solo `config`). Si `docker compose up -d` se quejara, el
   remedio es `--con-space` y revisar.
6. **`bin/restore-test` y el tope de 512 MiB:** el `tmpfs` de datos cuenta dentro del tope. Con una base grande la
   prueba fallará de forma ruidosa (no silenciosa); ahí se sube el tope en el repo.
7. **RAM:** no se bajó ningún `mem_limit` porque no hay mediciones; el ahorro real de apagar `space` se conocerá en
   el paso 3 del runbook.

## Fuera de alcance

- Desplegar: `bin/up`, `pull`, `bin/preflight` o `bin/restore-test` contra el sistema real, timers, `tailscale`. Lo
  hace César o el arquitecto cuando él lo indique.
- Bajar `mem_limit` o apagar `live`: sin mediciones ni respaldo documental (Diagnóstico 3). Automatizar la lectura
  de `docker stats`.
- Crear el administrador por script (implicaría manejar su contraseña) y cualquier marcador de estado en disco.
- Timer periódico para `bin/restore-test` y alerta por antigüedad del último respaldo.
- Observaciones menores de la revisión 2 del plan original (`seed/plane_seed.py`: respuesta no JSON y paginación sin
  fin; `bin/gen-env`: `mv -n`).
- HTTPS / `tailscale serve`, respaldo del volumen `uploads`, copia fuera del Xeon, remoto en GitHub, CI.
- Cualquier otro repo, incluida la referencia de Hefesto y `seguridad-graneros`.

PLAN_LISTO
