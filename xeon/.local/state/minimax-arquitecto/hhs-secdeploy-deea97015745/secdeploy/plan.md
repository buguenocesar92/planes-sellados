# Plan secdeploy: la API de go2rtc pide credenciales, las imágenes base van por digest

## Diagnóstico

Auditoría de seguridad post-release 0.1.0 (develop `f04581c`):

- `config/go2rtc.yaml.example:12-15`: la sección `api:` no tiene credenciales y permite `/api/streams`; con los
  módulos `exec`/`ffmpeg` (`:10`) cualquier contenedor de la red plana `sentinel` (`deploy/docker-compose.yml`)
  puede `POST http://go2rtc:1984/api/streams?dst=<camara>&src=ffmpeg:...` y hacer sonar audio arbitrario por el
  parlante de la puerta, saltándose el árbitro del piso de core. Solo core (`services/core/src/sentinel_core/core.py:100-108`,
  señalización WebRTC) y voice (`services/voice/src/sentinel_voice/player.py:22-27`, «stream to camera») usan la API.
  Frigate y el agente usan RTSP 8554, no la API.
- `services/*/Dockerfile`: `FROM python:3.12.x-slim…` y `ghcr.io/astral-sh/uv:0.13.5` fijados por tag, no por
  digest (el compose sí fija las imágenes de terceros por digest). Un tag re-publicado entra sin pasar por CI.
- `deploy/docker-compose.yml:140-148`: el comentario de `PWA_TRUSTED_PEER_IPS` no advierte que, con la confianza
  activa, **cualquier proceso del host** que llegue a `127.0.0.1:8443` es visto con el par del gateway y puede
  mandar la cabecera `Tailscale-User-Login`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: configuración y dos clientes HTTP con autenticación básica.

## Tarea 1: credenciales para la API de go2rtc

Antes de escribir: confirmar en el README de go2rtc **v1.9.15** (`https://github.com/AlexxIT/go2rtc/blob/v1.9.15/README.md`,
sección «Module: API») el nombre exacto de las claves de autenticación de `api:` (se espera `username` y
`password`) y si las peticiones desde localhost quedan exentas (afecta al healthcheck del contenedor go2rtc).
No inventar claves: si no existen en 1.9.15, escribir `bloqueo.md` y parar esta tarea.

Archivos:
- `config/go2rtc.yaml.example`: en `api:` agregar `username: ${GO2RTC_API_USERNAME}` y `password: ${GO2RTC_API_PASSWORD}`.
- `services/core/src/sentinel_core/config.py`: `go2rtc_api_username: str` (patrón `^[a-z0-9_]{3,32}$`) y
  `go2rtc_api_password: SecretStr` (mínimo 24 caracteres, igual que los demás secretos del servicio), ambos
  obligatorios. `services/core/src/sentinel_core/core.py:_abrir_cliente_go2rtc` pasa
  `auth=httpx.BasicAuth(username, password.get_secret_value())`.
- `services/voice/src/sentinel_voice/config.py` y `player.py:make_go2rtc_client`: lo mismo
  (`make_go2rtc_client(base_url, auth, transport=None)`; actualizar su único llamador en `main.py:50`).
- `services/core/.env.example`, `services/voice/.env.example`: las dos variables con valores inertes.
- `deploy/docker-compose.yml`: `go2rtc`, `core` y `voice` reciben
  `GO2RTC_API_USERNAME: ${GO2RTC_API_USERNAME:?definir GO2RTC_API_USERNAME en deploy/.env}` y
  `GO2RTC_API_PASSWORD: ${GO2RTC_API_PASSWORD:?definir GO2RTC_API_PASSWORD en deploy/.env}`; `bot`, `agent` y
  `frigate` **no** las reciben. El `.env.example` de deploy (o el generador de `.env` que use `deploy/smoke.sh`)
  las incluye; el smoke genera valores aleatorios como hace con los demás secretos.
- Si el healthcheck de go2rtc usa la API y localhost **no** está exento, ajustarlo para que use las credenciales
  desde el entorno del propio contenedor sin ponerlas en `argv` (p. ej. `wget --user` no sirve: usar un archivo
  o un endpoint que no requiera auth); documentar la elección en el commit.

Tests (agregar; aserciones obligatorias):

```python
# services/core/tests/ (archivo de tests de config o del cliente go2rtc existente)
async def test_core_manda_basic_auth_a_go2rtc(...) -> None:
    # respx o el transporte falso existente captura la petición de señalización WebRTC a go2rtc
    ...
    assert peticion.headers["authorization"].startswith("Basic ")

def test_core_exige_credenciales_de_go2rtc(monkeypatch) -> None:
    monkeypatch.delenv("GO2RTC_API_PASSWORD", raising=False)
    with pytest.raises(ValidationError):
        Settings()

# services/voice/tests/: mismo par de tests para el POST /api/streams del reproductor.

# deploy/tests/test_go2rtc_frigate.py
def test_api_de_go2rtc_con_credenciales_del_entorno() -> None:
    api = yaml.safe_load(EJEMPLO_GO2RTC.read_text())["api"]
    assert api["username"] == "${GO2RTC_API_USERNAME}"
    assert api["password"] == "${GO2RTC_API_PASSWORD}"

# deploy/tests/test_compose.py
def test_solo_core_voice_y_go2rtc_reciben_las_credenciales_de_go2rtc() -> None:
    servicios = compose()["services"]
    for nombre, svc in servicios.items():
        tiene = "GO2RTC_API_PASSWORD" in (svc.get("environment") or {})
        assert tiene == (nombre in {"go2rtc", "core", "voice"}), nombre
```

`deploy/smoke.sh`: agregar un paso «go2rtc exige credenciales»: desde el contenedor `voice` (que tiene Python),
`GET http://go2rtc:1984/api/streams` sin auth → 401, y con las credenciales leídas de su propio entorno → 200,
con `python -c` y `urllib` (las credenciales nunca en `argv`). Si alguno falla, `falla "..."`.

Verificación:
- Rojo: `bash $S/verificar.sh secdeploy 1 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_go2rtc_frigate.py tests/test_compose.py'`
- Verde: `bash $S/verificar.sh secdeploy 1 'for s in core voice; do (cd services/$s && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy) || exit 1; done && cd deploy && uv run --extra dev pytest -q && bash smoke.sh'`

(usar para cada directorio el mismo comando que corre `.github/workflows/ci.yml`; `smoke.sh` necesita Docker en el
host y debe terminar en `SMOKE OK`).

## Tarea 2: imágenes base por digest

Archivos: `services/{core,bot,voice,agent}/Dockerfile`, `deploy/tests/test_compose.py` (o un test nuevo en `deploy/tests/`).

Cambio: cada `FROM <imagen>:<tag>` pasa a `FROM <imagen>:<tag>@sha256:<digest>` con el digest real del índice
multi-arquitectura, obtenido con `docker buildx imagetools inspect <imagen>:<tag>` (campo `Digest` del índice).
El tag se conserva por legibilidad. No cambiar versiones.

Test:

```python
def test_todo_from_de_los_dockerfile_va_por_digest() -> None:
    raiz = Path(__file__).resolve().parents[2]
    for dockerfile in sorted(raiz.glob("services/*/Dockerfile")):
        for linea in dockerfile.read_text().splitlines():
            if linea.strip().upper().startswith("FROM "):
                imagen = linea.split()[1]
                assert re.search(r"@sha256:[0-9a-f]{64}$", imagen), f"{dockerfile}: {linea}"
```

Verificación:
- Rojo: `bash $S/verificar.sh secdeploy 2 --rojo 'cd deploy && uv run --extra dev pytest -q -k digest'`
- Verde: `bash $S/verificar.sh secdeploy 2 'cd deploy && uv run --extra dev pytest -q && for s in core bot voice agent; do docker build -q -t hhs-$s:digest services/$s >/dev/null || exit 1; done'`

## Tarea 3: advertencia de la confianza en la cabecera

Archivos: `deploy/docker-compose.yml` (comentario de `PWA_TRUSTED_PEER_IPS`), `services/core/.env.example`
(comentario de `PWA_TRUST_TAILSCALE_HEADER`).

Texto a agregar (en ambos, como comentario): «Con la confianza activa, todo proceso del host que llegue a
127.0.0.1:8443 se ve con el par del gateway y puede mandar la cabecera: activarla solo en un host de un único
usuario sin otros servicios locales.»

Verificación: `bash $S/verificar.sh secdeploy 3 'cd deploy && uv run --extra dev pytest -q && grep -q "un único usuario" docker-compose.yml && grep -q "un único usuario" ../services/core/.env.example'`

## Verificación final

- `bash $S/verificar.sh secdeploy final 'cd deploy && uv run --extra dev pytest -q && bash smoke.sh'`
- `bash $S/verificar.sh secdeploy final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secdeploy final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Autenticación del RTSP 8554 de go2rtc y del puerto 5000 de Frigate (quedan anotados como pendientes).
- Separar la red `sentinel` en varias redes.
- Log de acceso y sesión MQTT de core (carril seccore); bot (secbot); agent (secagent).

PLAN_LISTO
