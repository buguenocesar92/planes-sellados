# Diagnóstico: Hefesto-spa/hefesto-home-sentinel (solo lectura)

Fecha: 2026-12-06. Fuente: GitHub (`gh api`, cuenta buguenocesar92). Snapshot de `main` = commit `ffa4c039dff17e2518b1eb5c96c465f4cbc190c6` (empuje 2026-12-06 15:33 UTC). No se editó nada, no se hizo commit ni push, no se corrieron builds ni docker, no se leyó `.env`.

## 1. Qué es el producto

Fuente: `README.md` y `docs/superpowers/specs/2026-11-22-home-sentinel-design.md`.

Seguridad local-first de la casa de César (entidad Hefesto/personal). Corre en el Xeon `xeon-x99`, se controla desde un bot de Telegram «🏠 Mi Casa» y desde una PWA que solo se alcanza por Tailscale. Hace cuatro cosas: detecta intrusos con Frigate, alerta con botones de acción, habla por el parlante de la cámara con una voz clonada de César (XTTS-v2 en modo TTS), y un agente conversacional atiende a visitantes con takeover en vivo de César (barge-in).

No objetivos declarados: reconocimiento facial, multiusuario, publicación a internet, app nativa. Restricción legal declarada: XTTS-v2 y F5-TTS son no comerciales (sirven para la casa, no para un producto vendible).

Arquitectura declarada: servicios Python pequeños (core, bot, voice, agent) + go2rtc + Frigate + Mosquitto, unidos por MQTT y HTTP interno. El spec descarta explícitamente el monolito Laravel + Filament (enfoque 1: «el núcleo es audio en tiempo real, VAD, STT y TTS, cuyas librerías solo existen en Python»). El spec indica que la decisión fue del arquitecto, no de César.

## 2. Stack por servicio (manifiestos del `main` en GitHub)

Todos los servicios Python fijan `requires-python >=3.12,<3.13`, build con hatchling, tests con pytest, lint con ruff y tipos con mypy. Versiones bloqueadas: `services/<x>/uv.lock`. Imagen base de los Dockerfile: `python:3.12.16-slim` con digest.

| Servicio | Manifiesto | Dependencias clave (rango del manifiesto) | Versión resuelta (uv.lock) |
|---|---|---|---|
| core | `services/core/pyproject.toml` | fastapi >=0.165,<0.166; uvicorn >=0.54; aiomqtt >=2.5.1; httpx >=0.28.1; pydantic >=2.14; pydantic-settings >=2.16; pyyaml >=6.0.4 | fastapi 0.165.0, uvicorn 0.54.0, pydantic 2.14.4, aiomqtt 2.5.1 |
| bot | `services/bot/pyproject.toml` | python-telegram-bot >=22.8,<23; httpx; aiomqtt >=2.5.1; pydantic; pydantic-settings; tzdata | python-telegram-bot 22.8 |
| voice | `services/voice/pyproject.toml` | fastapi >=0.165; uvicorn; pydantic; httpx; aiomqtt; pyyaml. Extra `xtts`: coqui-tts[codec] >=0.28,<0.29, torch >=2.15, torchaudio >=2.11, torchcodec >=0.17, six | fastapi 0.165.0, coqui-tts 0.28.0 |
| agent | `services/agent/pyproject.toml` | fastapi >=0.165; uvicorn; pydantic; httpx; aiomqtt; pyyaml; numpy >=2.0. Extra `ml`: faster-whisper >=1.2,<2, silero-vad >=6.2,<7, torch >=2.15 | fastapi 0.165.0, numpy 2.5.5, torch 2.15.0 |
| deploy (tests de contrato) | `deploy/pyproject.toml` | sin dependencias de runtime; dev: pytest, pyyaml, jsonschema | `deploy/uv.lock` presente |
| web (PWA) | `web/package.json` | sin dependencias; `"type":"module"`; Node `>=22 <23`; script `node --test` | sin lockfile npm |

Notas de stack:
- Web: JavaScript vanilla (HTML, CSS, JS, service worker `sw.js`, manifest). Sin framework. Se valida con `node --test`, y hay tests de accesibilidad en `web/tests/a11y-*.test.js`.
- Imágenes de terceros fijadas por digest en `deploy/docker-compose.yml`: `eclipse-mosquitto:2.0.23`, `alexxit/go2rtc:1.9.15`, `ghcr.io/blakeblackshear/frigate:0.18.3`.
- Imagen base por Dockerfile: core `python:3.12.16-slim`; bot `python:3.12.15-slim`; voice y agent `python:3.12.16-slim-bookworm`. Las tres variantes están fijadas por digest. Hay drift de versión base entre servicios (bot queda en 3.12.15).
- `uv` fijado en `0.13.5` por digest en los Dockerfile y en CI.
- `.superpowers/` (55 archivos) contiene planes, logs y revisiones del arquitecto/MiniMax, versionados dentro del repo. No es código del producto, pero sí contenido del repo.

## 3. Tamaño del código propio (líneas, snapshot de `main`)

Conteo sobre el tarball de `main` descargado de GitHub (no sobre la copia local). Incluye solo archivos versionados; excluye `uv.lock`.

| Directorio | Código | Líneas | Nota |
|---|---|---|---|
| `services/core` | Python | 2 882 src + 4 944 tests | nodo central, 22 módulos en `src/` |
| `services/bot` | Python | 1 955 src + 2 713 tests | Telegram |
| `services/voice` | Python | 1 265 src + 2 156 tests (+49 sh) | TTS |
| `services/agent` | Python | 1 409 src + 2 429 tests | audio, VAD, STT |
| `web/` | JS/HTML/CSS | 6 085 (incluye tests) | PWA sin framework |
| `deploy/` | Python tests + sh + YAML/TOML | 2 079 py + 346 sh + 500 cfg | compose y contratos |
| `scripts/` | sh + bats | 1 282 | CD y tests bats |
| `config/` | YAML ejemplo | 175 | |
| `docs/` | Markdown | 335 | spec y contratos |

Total de `services/`: 156 archivos (132 `.py`, de ellos 65 son tests). Tests de los servicios ≈ 12 240 líneas frente a ≈ 9 500 de código fuente: el repo está mucho más testeado que lo que se nota a simple vista.

## 4. CI

- Workflows: un solo archivo, `.github/workflows/ci.yml` (nombre `CI`). Disparadores: `workflow_dispatch`, `push` a `main` y `develop`, y `pull_request` a cualquier rama. Concurrencia con `cancel-in-progress`.
- Jobs: `servicios` (matriz core, bot, voice, agent: ruff check, ruff format, mypy --strict, pytest), `deploy` (ruff, mypy, pytest de contrato del compose), `web` (`node --test`), `scripts` (shellcheck y bats), `gate` y `ci-listo` (agregadores; el ruleset de la org exige solo `CI listo`).
- Runner: `ubuntu-24.04` hospedado por GitHub. El Xeon ya no corre CI (apagado 4-dic, según el comentario del workflow).
- Acciones fijadas por SHA de 40 caracteres: sí, las 7 referencias `uses:` (líneas 49, 52, 77, 80, 109, 112, 126). `actions/checkout@3d3c42e5…` (v7.0.1), `astral-sh/setup-uv@1db35dd8…` (v10.4.0), `actions/setup-node@949feb24…` (v7.1.0). Los checkout llevan `persist-credentials: false`.
- Permisos: `permissions: contents: read` a nivel de workflow (líneas 11-12). El job `ci-listo` declara `permissions: {}` (línea 166). Ningún job tiene escritura.
- Condición `github.repository`: no existe en `ci.yml` (0 coincidencias). El CI no restringe ejecución por repo. La guarda de repo está en el CD del host: `scripts/cd_deploy.sh:40` fija `HHS_REPO` por defecto a `buguenocesar92/hefesto-home-sentinel` (el nombre anterior de la org, aunque GitHub redirige a `Hefesto-spa/hefesto-home-sentinel`), y `:247` compara el `origin` del checkout contra esa URL.
- Últimos 3 runs del workflow CI en GitHub (verificados con `gh api actions/workflows/ci.yml/runs`):
  - #26, `push` a `main`, `success`, 2026-12-06 15:33:42Z, commit `ffa4c039`.
  - #25, `pull_request` desde `develop`, `success`, 2026-12-06 09:31:44Z, commit `72cd255e`.
  - #24, `push` a `develop`, `success`, 2026-12-06 08:45:37Z, commit `72cd255e`.
- Nota de cierre: el CD solo despliega si hay un run `push` verde para ese SHA en la rama (`scripts/cd_deploy.sh`, función `estado_ci`).

## 5. Despliegue

- Artefacto: `deploy/docker-compose.yml`, proyecto compose `sentinel`. Se construye en el host con `build:` a partir de `services/{core,bot,voice,agent}/Dockerfile`. No hay imágenes publicadas en un registro para los servicios propios. Solo mosquitto, go2rtc y frigate usan imagen de terceros, fijada por digest.
- Dockerfile de los servicios: usuario no root `10001`, `read_only`, `cap_drop: [ALL]`, `no-new-privileges`, límites de memoria y CPU. La suma de `mem_limit` es 11 648 MiB (tope 12 GiB).
- Exposición: solo `127.0.0.1:8443` (PWA de core, destino de `tailscale serve`) y el WebRTC de go2rtc (8555 tcp/udp) en `${TAILSCALE_IP}`. Lo demás queda en redes internas (`interna`, `video`, `camaras`, `modelos`, `sentinel`).
- Dónde se despliega: en el host Xeon `xeon-x99` (según el spec), en casa de César. No encontré en el repo ningún despliegue a Contabo ni a nube. El CD corre con `scripts/cd_deploy.sh` desde un timer `systemd --user` instalado por `scripts/install_cd.sh`. El checkout vive en `~/.local/share/hefesto-home-sentinel/checkout`.
- Flujo del CD: toma el último commit verde de `main`, respalda la SQLite de core (`/data/backups`, 7 respaldos), levanta la versión nueva y, si falla, vuelve a la anterior y reintenta una vez pasada una hora.
- Punto frágil: el repo se movió a `Hefesto-spa` pero el CD sigue apuntando a `buguenocesar92`. Funciona por redirect, pero la comparación de `origin` en `cd_deploy.sh:247` es por string. Si el checkout se recrea desde la URL nueva, el CD se niega a operar.

## 6. Releases y tags

- Tags: ninguno (`gh api repos/Hefesto-spa/hefesto-home-sentinel/tags` devuelve lista vacía).
- GitHub releases: ninguna (lista vacía).
- Ramas (12): `main`, `develop`, `feature/agentfix`, `feature/alertfix`, `feature/corefix`, `feature/deployfix`, `feature/transcripcion`, `feature/voicefix`, `feature/webmic`, `release/0.1.0`, `release/0.1.1`, y `ci/sin-xeon` (esta última no figuraba en tu pedido).
- Comparación con `main` (`gh api compare/main...<rama>`): `ahead_by=0` en las 11 ramas, y `behind_by` = 1 (develop), 2 (ci/sin-xeon), 16 a 31 (feature/*), 54 (release/0.1.1), 78 (release/0.1.0). No hay trabajo sin integrar. Todas las ramas están contenidas en `main`.
- Los `release/0.1.0` y `release/0.1.1` son ramas viejas ya integradas. Sin tag ni release publicada, la versión `0.1.x` no corresponde a nada desplegable por separado. Todos los `pyproject.toml` declaran `version = "0.1.0"`.

## 7. Audio, voz y cámaras de personas; legal

Sí maneja audio, voz y cámaras que captan personas. Es el núcleo del producto, no un efecto colateral.

- Cámaras: go2rtc se conecta por RTSP a las cámaras (`config/go2rtc.yaml`, variables `CAM_*_RTSP_URL`). Frigate detecta eventos y guarda snapshots y clips. Retención: eventos 7 días, snapshots 14 (`config/frigate.yml.example:56`). No hay grabación continua.
- Audio de la calle: `services/agent/src/sentinel_agent/capture.py` extrae PCM 16 kHz desde el RTSP con ffmpeg (`SAMPLE_RATE` línea 17). El agente aplica VAD y STT (Whisper). Las transcripciones no se guardan en disco, salvo que vayan a Telegram (spec:90).
- Voz clonada de César: el servicio voice usa XTTS-v2 con muestras de `secrets/voice_samples/` (spec:92, montadas solo lectura). Habla con la voz de César hacia los visitantes. `voiceprint.py` calcula un hash de las muestras para la caché, no es reconocimiento de voz.
- Aviso previo a visitantes: `services/agent/src/sentinel_agent/session.py:186-196` anuncia «asistente automático» antes de abrir la captura y no tolera fallo. Es el punto de licitud que el propio código declara.
- Reconocimiento facial: no hay código. El spec lo excluye como no objetivo (spec:18). Grep sobre `services/` sin coincidencias.
- Terceros: snapshots y transcripciones pasan por servidores de Telegram (spec:70). El spec lo acepta como transferencia a tercero y dice que se minimiza.

Menciones a la Ley 21.719 y datos personales (archivo:línea; grep sobre el snapshot de `main`, excluyendo `.superpowers/`):
- `README.md:5`: aviso legal de señalética de videovigilancia y grabación de audio.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:88`: base de datos de terceros captados en la puerta, retención, transcripciones no guardadas en disco, aviso del agente.
- `docs/superpowers/specs/2026-11-22-home-sentinel-design.md:70`: transferencia a Telegram aceptada como tercero, con minimización.
- `docs/contracts/contratos.md:206`: el broker nunca guarda mensajes en `mosquitto.db` (minimización).
- `config/mosquitto/mosquitto.conf:12`: `queue_qos0_messages false` (Ley 21.719).
- `config/frigate.yml.example:56`: retención de eventos y snapshots.
- `services/core/src/sentinel_core/config.py:60` y `services/core/.env.example:47`: retención de alertas 7 días.
- `services/core/src/sentinel_core/auditoria.py:4`: trazabilidad (quién cambió qué).
- `services/core/tests/test_auditoria.py:1` y `services/core/tests/test_secenlace.py:1`: trazabilidad del enlace y la auditoría.
- `services/voice/src/sentinel_voice/cache.py:103`: los audios no se guardan sin plazo.
- `services/agent/src/sentinel_agent/session.py:191`: el aviso es la base de licitud del tratamiento de voz.
- Ninguna mención a «datos personales» en el código. Lo legal se trata solo con la etiqueta «Ley 21.719», sin anexo de base de licitud ni de derechos ARCO.

Brecha: no encontré en el repo un documento de tratamiento de datos (finalidad, base de licitud, plazos y derechos de los titulares). Los controles están en código y en el spec. No revisé el texto de la ley: la conclusión es sobre lo que el repo contiene, no un dictamen legal.

## 8. Recomendación para la «transformación total a Hefesto»

**Decisión: no regenerar `hefesto-home-sentinel` con el scaffold Laravel. Se mantiene como servicios Python, bajo la excepción de `python-servicio` (núcleo de audio, visión y ML).**

Por qué no aplica la regla de César (apps no Laravel se regeneran con el scaffold Laravel):
1. La regla se pensó para apps con CRUD y paneles. Aquí no hay CRUD que justifique Laravel. El producto es un pipeline de audio y video en tiempo real: ffmpeg sobre RTSP, VAD, Whisper, XTTS (torch) y control de barge-in con generaciones en MQTT.
2. Las librerías críticas (faster-whisper, silero-vad, coqui-tts, torch) solo existen en Python. Un monolito PHP tendría que delegar el audio igual a un proceso Python, con más piezas y sin ganancia.
3. Es un servicio de hardware embebido: cámaras, parlantes vía go2rtc y reproducción en el `audio_sink`, con Frigate y OpenVINO en CPU. Regenerarlo en Laravel rompe la topología de redes y permisos ya fijada en los contratos (`docs/contracts/contratos.md`).
4. El spec ya lo decidió con esta lógica (enfoque 3 descartó el monolito Laravel). Regenerar lo contradice sin aportar nada.

Qué sí corresponde a la transformación Hefesto (acotado, sin regenerar):
- Corregir la guarda del CD: apuntar `HHS_REPO` y `HHS_ORIGEN` a `Hefesto-spa/hefesto-home-sentinel` (`scripts/cd_deploy.sh:40-41`), con su test bats, antes de cualquier cambio de nombre o de org.
- Igualar la base de los Dockerfile: `bot` usa `python:3.12.15-slim`, los demás 3.12.16. Dejar un solo digest.
- Sacar `.superpowers/` (55 archivos de planes y logs del arquitecto) de la rama principal o al menos ignorarlo en el repo público de la org.
- Ramas: las 11 ramas están contenidas en `main`. Se pueden borrar tras confirmación de César. No lo hice (solo lectura).
- Versiones: decidir si `0.1.0` se publica con tag y release. Hoy no hay ninguno.
- Legal: escribir un documento de tratamiento (finalidad, base de licitud, plazos y derechos ARCO). Confirmar la transferencia a Telegram con César y con su aviso de señalética.
- Identidad visual (marca, paleta): aplicar solo a la PWA `web/` si César lo pide. Eso va por la entidad `hefesto`, sin mezclar datos ni credenciales.

## 9. Lo que no pude verificar

- No corrí tests ni builds (por instrucción). Lo de «suites verdes» se basa en el último run de CI, no en ejecución local.
- No conté cobertura de tests ni de lint por servicio más allá de los archivos listados.
- No revisé los 55 archivos de `.superpowers/` por contenido.
- No sé si el run #26 (main) ya se desplegó en el Xeon. Eso queda en el host y no se ve desde GitHub.

