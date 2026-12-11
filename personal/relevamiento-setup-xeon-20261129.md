# Relevamiento del setup personal del Xeon — 2026-11-29

Solo lectura (sin ediciones, commits, push ni reinicios). Evidencia tomada el 29-nov ~11:50 (-03).
Repos: `buguenocesar92/{vigilancia-ia, ai-quota-monitor, xeon-monitor, xeon-rc-orchestrator}`.

## Hallazgo transversal (causa de casi todo lo roto)

El 26-nov el sistema pasó a Ubuntu 26.04: `dpkg.log` registra `install python3.14` a las 12:56 y
`remove python3.12` a las 13:15. Todo entorno virtual creado contra 3.12 quedó sin `site-packages`.
Después hubo varios reinicios el 28-nov (arranque vigente: 28-nov 10:22) que dejaron un candado huérfano.
Nada de esto generó aviso: los cuatro proyectos avisan de despliegues, no de «estoy caído».

## 1. xeon-rc-orchestrator — CAÍDO

- **Hoy:** el bot de Telegram no funciona. `xeon-rc-orchestrator.service` en `activating (auto-restart)`, contador de
  reinicios 17.428; `xeon-rc-orchestrator-cuenta.service` en `failed`. Error en ambos:
  `ModuleNotFoundError: No module named 'xeon_rc'`. `~/bin/rc-fleet --help` falla igual. No existe el socket tmux `rc-fleet`.
- **Causa verificada:** `.venv/bin/python` resuelve a `/usr/bin/python3.14`, pero el venv solo tiene `lib/python3.12/`;
  `sys.path` del intérprete no incluye ningún `site-packages`. Caído desde el 26-nov ~13:15 (3 días).
- **Por qué no se arregló solo:** el CD (`xeon-rc-orchestrator-cd.timer`) responde «al día» cada 2 min: solo corre
  `install.sh` cuando hay commit nuevo, no comprueba que el bot esté vivo.
- **Git/CI:** `main` 0dda87c = origin, sin PR abiertos, último CI de main en verde (23-nov). Worktree
  `/tmp/ai-worktrees/xeon-rc-claude-traspaso-cuenta` ya no existe (prunable); su rama está integrada.
  `pyproject.toml` dice `version = "0.1.0"` con tag `v0.2.0` publicado.
- **Planes:** 15 slugs `rc-*`, todos integrados en main. Las revisiones están archivadas en
  `~/Dev/reports/personal/xeon-rc-orchestrator-artefactos/`: 6 APROBADO (cicd, cicd2, cicd3, confianza-fix, residuos,
  trust), `rc-tmux` quedó en CAMBIOS (revision-1) y 8 sin revisión archivada (app, base, codex-final, deploy,
  guard-test, hardening, pulido, scanner). Sin seguimiento: `.superpowers/minimax/rc-base/revision-1.md`.
- **Falta, por importancia:** (1) reconstruir el venv con 3.14 (`uv sync` / `./install.sh`) y fijar la versión de Python
  para que una actualización del sistema no lo rompa; (2) que el CD o un vigilante detecte bot inactivo y avise;
  (3) `StartLimit` en la unidad (17 mil reinicios en silencio); (4) probar un traspaso real de cuenta (nunca probado);
  (5) cerrar formalmente `rc-tmux`; (6) alinear versión de `pyproject`.
- **De César:** copiar `dist/termux/*.sh` a `~/.shortcuts/` del teléfono; decidir `remoteControlAtStartup` y si se manda
  `/remote-control` a la sesión `dev` (pendiente desde el 23-nov); probar el bot contra Telegram una vez levantado.

## 2. vigilancia-ia — arriba, pero sin evidencia de que esté detectando

- **Hoy (verificado):** contenedores `mediamtx` y `detector` arriba 26 h (detector `healthy`). `127.0.0.1:8090/` 200,
  `/healthz` 200 `{"ok":true}`, WebRTC `:8889/linkon/` 200, HLS `:8888/linkon/index.m3u8` 302. MediaMTX publica
  `linkon` (H264+Opus) desde el 28-nov 09:31. Timer de CD responde «al día» (e196a44). CI de main verde (22-nov).
- **Lo preocupante:** `data/events.jsonl` no tiene ningún evento posterior al 22-nov 16:46 y `recordings/` solo contiene
  `2026-11-22/`. La retención de 7 días ya borró 299 eventos hoy: mañana el historial queda vacío. O el detector está
  desarmado o no detecta. No pude verlo: `/api/status` exige el token del panel (401).
- **Caída sin aviso:** el log del detector tiene 5.198 «visión: stream interrumpido» (924 el 26, 2.880 el 27, 1.402 el
  28): la cámara estuvo sin stream ~44 h (26-nov ~13:18 a 28-nov 09:31) y nadie se enteró. `/healthz` devolvió OK todo
  ese tiempo porque no mira el stream.
- **A medias:** PR #1 `feature/healthchecks-20261127` (healthcheck de MediaMTX por HLS, +6 líneas en
  `docker-compose.yml`), CI verde, `MERGEABLE/CLEAN`, sin fusionar; worktree en `~/ai-worktrees/hc-vigilancia-ia`.
  Plan `tv-alcance-enfriamiento`: verificación en verde e integrado, pero sin `revision-*.md`.
  7 worktrees en `/tmp/ai-worktrees/vig-*` ya no existen (prunable) y 11 ramas locales integradas sin borrar.
- **Falta, por importancia:** (1) confirmar armado y una detección real de punta a punta; (2) alerta cuando el stream
  cae más de N minutos y `/healthz` que refleje stream y visión; (3) fusionar PR #1; (4) Telegram: el informe del 22-nov
  dejó pendiente confirmar que la alerta de prueba llegó; (5) prueba de reinicio real (hubo reinicios el 28 y el stack
  volvió, pero solo tras ~44 h de stream caído: revisar por qué); (6) `git worktree prune` y borrar ramas integradas.
- **De César:** entrar al panel y decir si está armado; confirmar si llegó la alerta de prueba a
  `@cesat_camara_casa_bot`; aceptar ADB en la TV si lo vuelve a pedir; instalar `camara-vlc.desktop` en la ThinkPad;
  letrero de aviso de grabación de audio (art. 161-A CP) si aún no está.

## 3. xeon-monitor — panel arriba, despliegue continuo muerto

- **Hoy (verificado):** `http://100.88.136.51:8095/` 200 y `/healthz` 200. Contenedores `web` y `smart` arriba 26 h,
  `healthy`. CI de main verde (22-nov).
- **CD trabado:** `xeon-monitor-cd` responde «ocupado» en cada corrida (87 veces en las últimas 3 h). Existe
  `~/.local/state/xeon-monitor-cd/candado/` con fecha 28-nov 08:16:06, el instante en que un `git fetch` falló durante
  un reinicio. `scripts/cd-desplegar.sh:25` usa `mkdir` como candado y solo lo quita con `trap EXIT`: sobrevive a un
  corte. Desde entonces no se despliega nada y no hay aviso. `desplegado` = 8e6502f (22-nov).
- **Producción no coincide con main:** los contenedores corren con healthcheck y límite de memoria (128 MB y 64 MB),
  que solo existen en el PR #1; `docker-compose.yml` de `main` no tiene `healthcheck`. Alguien levantó a mano la
  configuración del PR el 27-nov 15:25.
- **A medias:** PR #1 `feature/healthchecks-20261127` (CI verde, `MERGEABLE/CLEAN`, sin fusionar; worktree
  `~/ai-worktrees/hc-xeon-monitor` con `.superpowers/minimax/healthchecks-20261127/` sin seguimiento).
  Plan `monitor-cicd-pruebas`: tiene `plan.md` y `critica-plan.md` con «CRITICA: OBJECIONES»; nunca se selló ni se
  construyó, sin rama. Cubre justo los caminos de fallo del CD (fetch y `gh` fallando). Sin seguimiento en main: esa
  carpeta y 3 `construccion-*.log`. Los otros 5 planes (`monitor-aislamiento`, `-cicd`, `-robustez`, `-termico`,
  `-vigilancia`) están APROBADO e integrados.
- **Falta, por importancia:** (1) quitar el candado huérfano y cambiarlo por `flock` o `$XDG_RUNTIME_DIR`;
  (2) fusionar PR #1 para que main vuelva a describir lo que corre; (3) construir `monitor-cicd-pruebas` sumando el
  caso «candado huérfano»; (4) prueba real de la alerta térmica por Telegram (pendiente en dos informes);
  (5) commitear o ignorar los logs sin seguimiento.
- **De César:** nada imprescindible; solo confirmar que la alerta de prueba llega al teléfono cuando se envíe.

## 4. ai-quota-monitor — el más sano

- **Hoy (verificado):** `http://100.88.136.51:8098/` 200; contenedor `app` arriba 26 h, `healthy`. CD: «ya está
  desplegada la versión 58fe394». `main` = `develop` = origin; CI de main verde (22-nov).
- **Planes:** 12 slugs, todos integrados en main. 11 APROBADO; `aqm-datos` terminó en CAMBIOS (revision-8) por un único
  punto: los escáneres eran anteriores al último commit. La rama tiene después el commit «Escáneres repetidos sobre el
  código final», pero no hay revision-9 que lo cierre.
- **A medias:** PR #1 de ImgBot (optimiza 3 PNG de evidencia en `.superpowers/`), abierto desde el 22-nov: cerrar o
  fusionar. 3 worktrees `/tmp/ai-worktrees/aqm-*` ya no existen (prunable) y 11 ramas integradas sin borrar.
  El candado del CD es también un `mkdir` en `~/.local/state` (anotado como decisión pendiente en el informe de
  `aqm-cicd`): mismo fallo latente que tumbó el CD de xeon-monitor. El `repr` de `Config` expone secretos
  (`token`, claves de API, token de Telegram y de GitHub): tarea 3 de `aqm-cicd` no hecha. README: instalar pip con
  `--require-hashes` y bats en la imagen de la VM.
- **No verificado:** qué tarjetas muestran dato real y cuáles estimado hoy (requiere el token del panel).
- **Falta, por importancia:** (1) candado a `flock`; (2) `repr` de `Config` sin secretos; (3) cerrar PR de ImgBot;
  (4) limpieza de ramas y worktrees; (5) hashes de pip.
- **De César:** instalar el sincronizador en la ThinkPad (`install_sync.sh --codex-limits --claude-limits`); sin eso
  Claude y Codex son estimaciones. `GITHUB_TOKEN`/`GITHUB_USER` para Copilot real; saldos iniciales de MiniMax y
  Anthropic; recargar DeepSeek (estaba en −0,40 USD el 22-nov).

## Unidades de usuario en fallo (fuera de estos proyectos)

| Unidad | Estado | Causa |
|---|---|---|
| `cswap-auto.service` | failed | `ModuleNotFoundError: claude_swap`: misma causa (Python 3.12 removido). Sin rotación automática de cuentas desde el 26-nov. |
| `ci-xeon-podador.service` | failed (cada hora) | `ExecStart` apunta a `/tmp/ai-worktrees/ci-xeon-antigravity-podador-1793958900/podador.py`, borrado por el reinicio. |
| `strix-guard.service` | failed (29-nov 03:50) | 0 OK, 3 fallidos: `licencias-graneros` sin artefactos; `rrhh-graneros` y `seguridad-graneros` frenados por el preflight de secretos (frentes municipales: no tocar desde sesiones personales). |
| `ci-xeon-notificador.service` | activating (normal, oneshot) | Corre bien, pero cada corrida registra `curl: (22) ... error: 400` contra Telegram (97 en 2 h): algún aviso se está perdiendo. |

## Carriles a construir, en orden

| # | Carril | Repo | Objetivo | Tamaño |
|---|---|---|---|---|
| 1 | `rc-venv-python` | xeon-rc-orchestrator | Reconstruir el venv con 3.14, fijar la versión de Python con uv y test que falle si el intérprete no importa `xeon_rc` | chico |
| 2 | `monitor-cd-candado` | xeon-monitor | Quitar el candado huérfano, pasar a `flock`, sumar los tests de `monitor-cicd-pruebas` (ya planificado) y fusionar PR #1 | chico |
| 3 | `vig-salud-real` | vigilancia-ia | `/healthz` y alerta que reflejen stream caído y visión detenida; verificar armado y una detección de punta a punta; fusionar PR #1 | mediano |
| 4 | `rc-cd-vigila-bot` | xeon-rc-orchestrator | El CD comprueba que el bot esté activo aunque no haya commit nuevo, avisa y reinstala; `StartLimit` en la unidad | chico |
| 5 | `aqm-cd-candado` | ai-quota-monitor | Candado con `flock` y `repr` de `Config` sin secretos | chico |
| 6 | `xeon-python-reparar` | ~/Dev/scripts (personal) | Reinstalar `cswap` sobre 3.14 y mover el podador a una ruta estable fuera de `/tmp` | chico |
| 7 | `monitor-vigila-servicios` | xeon-monitor | Tarjeta y alerta de unidades `failed` o en bucle de reinicio y de CD sin correr (habría avisado de todo lo anterior) | mediano |
| 8 | `ci-notificador-400` | ~/Dev/scripts/ci-xeon | Diagnosticar el 400 de Telegram en cada corrida del notificador | chico |
| 9 | `rc-traspaso-prueba` | xeon-rc-orchestrator | Prueba real de traspaso de cuenta, cerrar `rc-tmux`, alinear versión | chico |
| 10 | `limpieza-ramas` | los cuatro | `git worktree prune`, borrar ramas integradas, cerrar PR de ImgBot, commitear o ignorar logs sueltos | chico |

## Límites de este relevamiento

- No se leyeron `.env` ni secretos. Un hook del entorno bloqueó además la lectura de `data/state.json`,
  `data/home/` y `.venv/pyvenv.cfg`; la causa del venv se confirmó por otra vía (`readlink`, `sys.path`, `dpkg.log`).
- Sin token de panel: no se verificó armado del detector ni contenido real de las tarjetas de cuotas.
- No se probó Telegram, la TV/VLC por ADB ni el acceso desde el celular o la ThinkPad.
- El journal de usuario empieza el 26-nov 19:04: lo anterior se dedujo de `dpkg.log` y de los logs de Docker.
