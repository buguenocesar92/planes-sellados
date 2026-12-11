# secrtsp — informe de construcción

Rama `feature/secrtsp` sobre `develop` (6daedd1). Dos tareas del plan, un commit por tarea,
más dos commits de cierre (un arreglo preexistente del humo y la evidencia del carril).
Los comandos y sus códigos de salida reales están en `verificacion.txt`.

## Ronda de corrección (revision-1: CAMBIOS)

La revisión pidió un cambio: el test de aceptación `test_el_agente_exige_credenciales_rtsp`
(`services/agent/tests/test_config.py`) omitía también `go2rtc_rtsp_username`, así que el
`ValidationError` salía por el campo faltante equivocado y el test seguiría en verde aunque
la clave tuviera valor por defecto o fuera opcional.

- El test ahora pasa el usuario y deja fuera solo la clave, y comprueba que el error es de
  ese campo: `{str(error["loc"][0]) ...} == {"go2rtc_rtsp_password"}`.
- Se agregó el caso simétrico (`test_el_agente_exige_el_usuario_rtsp`): con la clave puesta
  y sin usuario, el error es solo de `go2rtc_rtsp_username`.
- Rojo de evidencia: con `go2rtc_rtsp_password` con valor por defecto (la regresión que
  nombra la revisión), el test corregido falla con «DID NOT RAISE ValidationError» y el
  viejo seguía en verde. `config.py` quedó idéntico al commiteado tras la prueba.
- Commit: `be77e51` «Exige la clave del RTSP en el test del agente».
- Verde: `services/agent` con 208 pruebas (una más), `ruff check`, `ruff format --check` y
  `mypy src` limpios; humo completo en verde (`SMOKE OK`); `red-team-fuzzer .` sin hallazgos
  y `universal-pattern-detector --with-semgrep .` con 0 alto, 0 medio y los mismos 2 bajos
  preexistentes de `Session.__init__`.

## Tarea 1 — el RTSP de go2rtc exige credenciales

El RTSP entregaba el video y el audio de todas las cámaras a cualquier contenedor de la red
plana `sentinel`, y con el módulo RTSP también permitía publicar un stream con el mismo
nombre (sustituyendo el de una cámara).

- `config/go2rtc.yaml.example`: `rtsp.username` y `rtsp.password` desde el entorno, con el
  porqué en el comentario (lectura y publicación de streams).
- `config/frigate.yml.example`: las dos rutas pasan a
  `rtsp://{FRIGATE_GO2RTC_RTSP_USERNAME}:{FRIGATE_GO2RTC_RTSP_PASSWORD}@go2rtc:8554/<camara>`.
- `deploy/docker-compose.yml`: solo `go2rtc`, `frigate` y `agent` reciben las credenciales;
  `core`, `bot` y `voice` no. Las tres sacan el valor de las mismas dos variables de
  `deploy/.env` (frigate con el prefijo `FRIGATE_` que es el único que Frigate sustituye).
- `deploy/smoke.sh`: genera usuario y clave al azar (alfanuméricos, porque van dentro de una
  URL y Frigate no los codifica) y comprueba dentro de la red que el RTSP rechaza la
  conexión sin credenciales y entrega un fotograma con ellas.

**Verificado contra la fuente, no de memoria.** En go2rtc v1.9.15 (`internal/rtsp/rtsp.go`)
las claves `username`/`password` existen bajo `rtsp:` y el chequeo es
`conf.Mod.Username != "" && !conn.RemoteAddr().(*net.TCPAddr).IP.IsLoopback()`: solo las
conexiones desde loopback quedan exentas, y el fallo responde 401 con
`Www-Authenticate: Basic realm="go2rtc"` (`pkg/rtsp/server.go`). En Frigate 0.18
(`frigate/config/camera/ffmpeg.py`) el campo `path` es `EnvString`, que sustituye
`{FRIGATE_*}` dentro de la cadena (`frigate/config/env.py`).

**Decisión documentada (localhost):** el smoke prueba el rechazo **por nombre de red**, no
por 127.0.0.1, porque go2rtc exime a loopback. Por eso el `ffmpeg` sin credenciales corre
desde el contenedor `voice` contra `rtsp://go2rtc:8554/entrada`, y el que sí lleva
credenciales corre desde `agent`. El `ffmpeg` de la cámara simulada (dentro de go2rtc) sí
puede ir a `127.0.0.1` y usa las credenciales igual, por si el módulo exec publicara fuera
de loopback.

**El `exec` de go2rtc publica en loopback:** el módulo `exec` publica la fuente simulada en
`rtsp://127.0.0.1:8554/<stream>` (`internal/exec/exec.go`), así que la cámara simulada del
humo sigue entrando sin credenciales. Si publicara por la red, el propio go2rtc necesitaría
sus propias credenciales para publicar.

## Tarea 2 — el agente lee el RTSP con credenciales

- `Settings`: `go2rtc_rtsp_username` (`^[a-z0-9_]{3,32}$`) y `go2rtc_rtsp_password`
  (`SecretStr`, 24 a 64 caracteres alfanuméricos), los dos obligatorios.
  El patrón va en un `field_validator` de antes de la validación: pydantic 2.14 no aplica
  `pattern` sobre un `SecretStr` (falla al construir el esquema), pero sí `min_length` /
  `max_length`.
- `build_ffmpeg_argv(ffmpeg_bin, camera, username, password)` arma la URL con
  `urllib.parse.quote`; `FfmpegCapture` recibe las credenciales en el constructor y
  `Session` se las pasa con `get_secret_value()`.
- Ni los logs ni el `repr` de la captura ni el de los `Settings` muestran la clave.

## Cierre

- `deploy`: 173 pruebas en verde. `services/agent`: 207 en verde, con `ruff check`,
  `ruff format --check` y `mypy src` limpios.
- Humo completo en verde (`SMOKE OK`), con la prueba nueva del RTSP: sin credenciales
  `method OPTIONS failed: 401 Unauthorized`; con credenciales, un fotograma.
- `red-team-fuzzer .`: 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .`:
  0 alto, 0 medio, 2 bajo (acoplamiento y lista larga de parámetros de `Session.__init__`,
  preexistentes: este carril no le pasó argumentos ni dependencias).

## Pendientes (fuera de alcance, anotados)

- **`docs/contracts/contratos.md`**: la sección «Autenticación entre servicios» no menciona
  las credenciales del RTSP de go2rtc. Ese archivo lo edita el arquitecto en `main`, nunca
  desde un carril: queda anotado acá, no se tocó.
- **`deploy/.env.example`**: `TELEGRAM_ALLOWED_CHAT_IDS=0` sigue siendo inválido para el bot
  (desde `ccbafbd` solo se aceptan chats privados, ids positivos). Es el contrato del bot y
  su ejemplo quedó desalineado; el test `test_env_example_solo_trae_valores_inertes` lo fija
  en `0`. Solo se corrigió el valor inerte del humo, que era lo que bloqueaba la prueba.
- **`GO2RTC_RTSP_PASSWORD=changeme`** en `deploy/.env.example` es un valor inerte que no
  cumple el patrón del agente (24 a 64 alfanuméricos): con los valores de ejemplo el agente
  no arranca, que es el comportamiento correcto de cierre por defecto (igual que
  `MQTT_PASSWORD=changeme`).

## Notas para la revisión

- **Exposición aceptada:** la clave del RTSP queda en el `argv` del proceso hijo de ffmpeg
  (dentro del contenedor del agente, visible en su `ps`). Es lo que pide el plan y lo que
  hacen el resto de clientes RTSP; queda escrito en el docstring de `build_ffmpeg_argv`.
  Alternativas (proxy local con credenciales, PyAV con opciones de autenticación) salen del
  alcance de este carril.
- `services/agent/.env.example` se tocó en la Tarea 1 (y no en la 2): el compose ya le
  entrega `GO2RTC_RTSP_*` y el test `test_ninguna_clave_del_compose_sobra` exige que el
  `.env.example` del servicio las catalogue.
- Los ejemplos de `config/` usan `{FRIGATE_*}` (sustitución de Frigate) y `${VAR}`
  (sustitución de go2rtc). El test de credenciales los distingue: solo se prohíbe una
  credencial literal, no un marcador.
