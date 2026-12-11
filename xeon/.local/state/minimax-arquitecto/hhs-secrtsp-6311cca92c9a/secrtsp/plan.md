# Plan secrtsp: el RTSP de go2rtc pide credenciales

## Diagnóstico

Pendiente anotado en la auditoría de seguridad post-release (develop `6daedd1`):

- `config/go2rtc.yaml.example:25-26`: la sección `rtsp:` escucha en `:8554` sin credenciales. Cualquier contenedor
  de la red plana `sentinel` (`deploy/docker-compose.yml`) puede leer el video y el audio de todas las cámaras
  (`rtsp://go2rtc:8554/entrada`), y con el módulo RTSP también **publicar** un stream con el mismo nombre.
- Consumidores reales del RTSP de go2rtc:
  - Frigate: `config/frigate.yml.example:85` y `:102` (`path: rtsp://go2rtc:8554/<camara>`).
  - agent: `services/agent/src/sentinel_agent/capture.py:16` (`GO2RTC_RTSP_BASE`) y `:19-40`
    (`build_ffmpeg_argv`, URL en el `-i` de ffmpeg).
  - smoke: `deploy/smoke.sh:170-171` (ffmpeg dentro del contenedor go2rtc contra `rtsp://127.0.0.1:8554/entrada`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: configuración y una URL con credenciales.

## Tarea 1: go2rtc exige credenciales en RTSP y Frigate las usa

Antes de escribir: confirmar en el README de go2rtc **v1.9.15** (`https://github.com/AlexxIT/go2rtc/blob/v1.9.15/README.md`,
sección «Module: RTSP») el nombre exacto de las claves de autenticación de `rtsp:` (se espera `username` y
`password`) y si las conexiones desde localhost quedan exentas. Confirmar en la documentación de Frigate **0.18**
(`https://docs.frigate.video/configuration/reference` y «Environment variable substitution») que las rutas
`cameras.*.ffmpeg.inputs[].path` aceptan `{FRIGATE_*}` del entorno. No inventar claves: si alguna de las dos cosas
no existe en esas versiones, escribir `bloqueo.md` con la cita y parar esta tarea.

Archivos:
- `config/go2rtc.yaml.example`: en `rtsp:` agregar `username: ${GO2RTC_RTSP_USERNAME}` y
  `password: ${GO2RTC_RTSP_PASSWORD}`, con un comentario de por qué (lectura y publicación de streams).
- `config/frigate.yml.example`: las dos rutas pasan a
  `rtsp://{FRIGATE_GO2RTC_RTSP_USERNAME}:{FRIGATE_GO2RTC_RTSP_PASSWORD}@go2rtc:8554/<camara>`.
- `deploy/docker-compose.yml`:
  - `go2rtc` recibe `GO2RTC_RTSP_USERNAME: ${GO2RTC_RTSP_USERNAME:?definir GO2RTC_RTSP_USERNAME en deploy/.env}` y
    `GO2RTC_RTSP_PASSWORD: ${GO2RTC_RTSP_PASSWORD:?definir GO2RTC_RTSP_PASSWORD en deploy/.env}`.
  - `frigate` recibe `FRIGATE_GO2RTC_RTSP_USERNAME` y `FRIGATE_GO2RTC_RTSP_PASSWORD` con los mismos valores.
  - `agent` recibe `GO2RTC_RTSP_USERNAME` y `GO2RTC_RTSP_PASSWORD` (Tarea 2 los consume).
  - Ningún otro servicio los recibe.
- El `.env.example` de deploy (o el generador de `.env` de `deploy/smoke.sh`) incluye las dos variables; el smoke
  genera valores aleatorios **alfanuméricos** (usuario `^[a-z0-9_]{3,32}$`, clave `^[A-Za-z0-9]{24,64}$`: van
  dentro de una URL y Frigate no las codifica).
- `deploy/smoke.sh`: el ffmpeg de la línea 170 usa las credenciales leídas del entorno del propio contenedor
  (`sh -c` con `$GO2RTC_RTSP_USERNAME`, nunca expandidas en el host ni en `argv` del `docker exec`). Agregar un paso
  «go2rtc exige credenciales en RTSP»: el mismo ffmpeg **sin** credenciales contra un host que no sea localhost
  dentro de la red (p. ej. desde el contenedor `agent` o `voice` si tienen ffmpeg; si ninguno lo tiene, desde
  go2rtc contra `rtsp://go2rtc:8554/entrada`) debe fallar, y con credenciales debe entregar un fotograma. Si
  localhost está exento según el README, documentarlo en un comentario y probar el rechazo por el nombre de red.

Tests (agregar; aserciones obligatorias):

```python
# deploy/tests/test_go2rtc_frigate.py
def test_rtsp_de_go2rtc_con_credenciales_del_entorno(go2rtc: dict[str, Any]) -> None:
    rtsp = go2rtc["rtsp"]
    assert rtsp["username"] == "${GO2RTC_RTSP_USERNAME}"
    assert rtsp["password"] == "${GO2RTC_RTSP_PASSWORD}"


def test_frigate_lee_go2rtc_con_credenciales(frigate: dict[str, Any]) -> None:
    rutas = [i["path"] for c in frigate["cameras"].values() for i in c["ffmpeg"]["inputs"]]
    assert rutas
    for ruta in rutas:
        assert ruta.startswith(
            "rtsp://{FRIGATE_GO2RTC_RTSP_USERNAME}:{FRIGATE_GO2RTC_RTSP_PASSWORD}@go2rtc:8554/"
        ), ruta

# deploy/tests/test_compose.py
def test_solo_go2rtc_frigate_y_agent_reciben_credenciales_rtsp() -> None:
    servicios = compose()["services"]
    for nombre, svc in servicios.items():
        env = svc.get("environment") or {}
        tiene = any(k in env for k in ("GO2RTC_RTSP_PASSWORD", "FRIGATE_GO2RTC_RTSP_PASSWORD"))
        assert tiene == (nombre in {"go2rtc", "frigate", "agent"}), nombre
```

(`go2rtc` y `frigate` son los fixtures de módulo que ya existen al inicio de ese archivo.)

Verificación:
- Rojo: `bash $S/verificar.sh secrtsp 1 --rojo 'cd deploy && uv run --extra dev pytest -q tests/test_go2rtc_frigate.py tests/test_compose.py'`
- Verde: `bash $S/verificar.sh secrtsp 1 'cd deploy && uv run --extra dev pytest -q'`

## Tarea 2: el agente lee el RTSP con credenciales

Archivos: `services/agent/src/sentinel_agent/config.py`, `services/agent/src/sentinel_agent/capture.py`, su único
constructor de `FfmpegCapture` (`services/agent/src/sentinel_agent/session.py:70`), `services/agent/.env.example`, tests de `services/agent/tests/`
(el de config y el de captura que ya existan).

Contrato:
- `Settings`: `go2rtc_rtsp_username: str` (patrón `^[a-z0-9_]{3,32}$`) y `go2rtc_rtsp_password: SecretStr`
  (patrón `^[A-Za-z0-9]{24,64}$`), ambos obligatorios.
- `build_ffmpeg_argv(ffmpeg_bin, camera, username, password)` arma
  `rtsp://{quote(username, safe='')}:{quote(password, safe='')}@go2rtc:8554/{camera}` (`urllib.parse.quote`).
  `password` llega como `str` ya extraído (`get_secret_value()` en el llamador). `FfmpegCapture` recibe las
  credenciales en su constructor.
- `tests/support.py:20` (`make_settings`) agrega valores válidos por defecto para las dos credenciales, así
  los tests existentes no cambian.
- Ningún log ni `repr`/`str` de `FfmpegCapture` ni de `Settings` contiene la clave (la URL vive solo en `argv`
  del proceso hijo dentro del contenedor del agente; dejarlo dicho en el docstring de `build_ffmpeg_argv`).

Tests:

```python
def test_argv_de_ffmpeg_lleva_credenciales_codificadas() -> None:
    argv = build_ffmpeg_argv("ffmpeg", "entrada", "agente", "A" * 24)
    assert f"rtsp://agente:{'A' * 24}@go2rtc:8554/entrada" in argv


def test_argv_rechaza_camara_invalida_aun_con_credenciales() -> None:
    with pytest.raises(ValueError):
        build_ffmpeg_argv("ffmpeg", "../x", "agente", "A" * 24)


def test_el_agente_exige_credenciales_rtsp(tmp_path: Path) -> None:
    # Settings(...) con los mismos valores que make_settings pero sin go2rtc_rtsp_password
    with pytest.raises(ValidationError):
        ...


@pytest.mark.parametrize("clave", ["corta", "con:dospuntos" + "a" * 24, "con@arroba" + "a" * 24])
def test_clave_rtsp_invalida_se_rechaza(clave: str, tmp_path: Path) -> None:
    with pytest.raises(ValidationError):
        ...  # make_settings con go2rtc_rtsp_password=clave


def test_repr_de_la_captura_no_muestra_la_clave() -> None:
    clave = "Z" * 30
    captura = FfmpegCapture("ffmpeg", "entrada", "agente", clave)
    assert clave not in repr(captura) and clave not in str(captura)
```

Verificación:
- Rojo: `bash $S/verificar.sh secrtsp 2 --rojo 'cd services/agent && uv run --extra dev pytest -q'`
- Verde: `bash $S/verificar.sh secrtsp 2 'cd services/agent && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`

## Verificación final

- `bash $S/verificar.sh secrtsp final 'cd deploy && uv run --extra dev pytest -q && bash smoke.sh'` (necesita Docker
  en el host y debe terminar en `SMOKE OK`).
- `bash $S/verificar.sh secrtsp final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secrtsp final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Puerto 5000 de Frigate (API interna sin auth por diseño de Frigate) y separar la red `sentinel`.
- API de go2rtc (ya con credenciales en 0.1.1), core, bot, voice, web.
- Auditoría de quién actuó (carril secactor).

PLAN_LISTO
