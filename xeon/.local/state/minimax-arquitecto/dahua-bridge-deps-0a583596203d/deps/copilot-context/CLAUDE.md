# dahua-bridge

## Entidad
Municipalidad de Graneros — sistema de control de acceso municipal.

## Qué hace
Microservicio Python (cliente, no expone HTTP) que se conecta a los terminales
Dahua de la LAN municipal (vía `pydahua`), extrae eventos de acceso/asistencia
y los envía por HTTPS al backend Laravel `control-acceso-graneros` en el VPS,
sobre el túnel IPsec del FortiGate. Dedupe por `event_hash =
sha1(device_id|rec_no|create_time|card_no)` — misma fórmula que el servidor,
así el reenvío nunca duplica. Checkpoint local en SQLite; solo avanza tras un
`2xx` del backend (entrega at-least-once + servidor idempotente).

## Stack
Python ≥3.10 (uv + `pyproject.toml`, `uv.lock`). Dependencias clave: `pydahua`,
`requests`, `python-dotenv`, `PyYAML`. Sin framework web: es un cliente/loop,
no un servidor.

## Sesiones en paralelo (Claude Code / Gemini Antigravity / terminal manual)

Varias sesiones de Claude Code y Gemini Antigravity trabajan sobre las mismas
copias de trabajo de `~/Dev`, esta incluida. Antes de tocar nada:
`/home/cesar/Dev/scripts/sesion estado .`. Al empezar: `sesion tomar . "qué vas a
hacer"`. Al terminar: `sesion soltar .`. No bloquea — es un aviso — pero si el
marcador es ajeno, mirá `git log --oneline -5` y `git status` antes de cualquier
`reset`/checkout, y commiteá siempre con `git commit --only -- <rutas>` (el índice
es compartido). Detalle y motivo en `~/Dev/CLAUDE.md`.

## Comandos reales
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # o: pip install -e .
cp .env.example .env                     # INGEST_BASE_URL / INGEST_TOKEN
cp config.example.yml config.yml         # equipos (usar tools/equipos.py, no a mano)

python -m dahua_bridge --once            # una pasada
python -m dahua_bridge                   # loop (POLL_INTERVAL)
python -m dahua_bridge --salud           # healthcheck (0 sí, 1 no)
python -m dahua_bridge --sondear         # alcance a equipos, no envía nada
python -m dahua_bridge --rescatar --desde 2024-01-01 --pseudonimizar

pip install -r requirements-dev.txt
pytest                                    # dedup, checkpoint, envío con mocks
ruff check .
```

## Puertos
El bridge no abre ninguno: es un cliente que hace polling + POST saliente.

`go2rtc` (el otro servicio del compose) **sí escucha**, y con `network_mode:
host` no pasa por el bind de Docker: `docker ps` lo muestra sin puertos
publicados y aun así escucha en las interfaces del equipo. No confiar en
`docker ps` acá; mirar `ss -lntp`.

- `1984` API HTTP — **abierta a la red**, protegida por `GO2RTC_USER`/`GO2RTC_PASS`.
  Es lo que consume el panel (`control-acceso-graneros` proxea `/api/stream.mp4`
  y `/api/stream.mjpeg` desde Laravel; el navegador nunca habla con go2rtc).
- `8554` RTSP — **loopback** (`GO2RTC_RTSP_LISTEN`). go2rtc lo levanta aunque no
  haya bloque `rtsp:` y **sin autenticación de fábrica**: estuvo abierto a la LAN
  municipal hasta el 2026-09-11. Solo lo usa el ffmpeg interno del reencode MJPEG.
- `8555` WebRTC TCP/UDP — **loopback** (`GO2RTC_WEBRTC_LISTEN`). Sin consumidor:
  el panel usa MSE/MJPEG, no WebRTC. Si se pasa a WebRTC real hay que abrirlo
  a propósito (TCP **y** UDP).

## Cómo se despliega
Docker es la **única** forma soportada (`cd deploy && docker compose up -d
--build`). Corre como usuario `bridge` (uid 10001, no root), `network_mode:
host` para alcanzar la LAN municipal, con `mem_limit`/`cpus` (VPS compartido
con otros sistemas municipales). `deploy/dahua-bridge.service` (systemd) está
**obsoleto y marcado como no soportado**: no tiene el healthcheck por latido,
el usuario sin privilegios ni los techos de recursos del compose — no usarlo.

## Qué NO hacer
- No commitear `config.yml`, `.env`, `checkpoint.sqlite3` ni `rescate.sqlite3`
  (contienen credenciales de equipos y datos de marcaje de personas).
- No enviar el `raw` del equipo al backend por omisión: trae el RUT en
  `CitizenIDNo` y otros campos que nadie consume — minimización, Ley 21.719.
- No usar `--rescatar` sin `--pseudonimizar` para sacar datos de la red
  municipal: la base queda con nombre, tarjeta y RUT en claro.
- No vaciar `segmentos_permitidos` en `config.yml` sin pensarlo: con
  `use_remote_devices` activo (por omisión), el backend decide a qué IP de la
  LAN se conecta el bridge — sin esa lista, cualquiera con el token convierte
  el bridge en escáner de la red interna.
- No loguear IP/hostnames de equipos ni identificadores de personas (nombre,
  RUT, tarjeta) más allá de lo que el propio código ya trata como sensible.
- No reactivar ni "arreglar a medias" `deploy/dahua-bridge.service`.
- No aplicar migraciones ni tocar `.env` de producción sin avisar a César.
