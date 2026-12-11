# hefesto-home-sentinel — construcción inicial (2026-11-22/23)

Repo privado `buguenocesar92/hefesto-home-sentinel`, checkout `~/Dev/personal/hefesto-home-sentinel`.
Release 0.1.0 en `main` (`babb574`, PR #1); `develop` en `f04581c` (merge de main devuelto).

## Hecho
- Diseño y contratos v1/v2: `docs/superpowers/specs/2026-11-22-home-sentinel-design.md`, `docs/contracts/contratos.md`.
- 14 carriles (infra, core, bot, voice, agent, web; icore, iedge, iweb, ideploy; cicd, cicd2, a11y, ci3): MiniMax
  construyó, Antigravity revisó, Claude confirmó en zona sensible. Codex sin cuota hasta 27-nov; DeepSeek solo criticó web.
- Suites (corridas por el arquitecto): core 472, bot 224, voice 178, agent 182, deploy 170, web 159, bats 35+1,
  actionlint ok. Smoke del stack (`deploy/smoke.sh`): SMOKE OK con rc real 0.
- CI en el Xeon (instancia personal, `[self-hosted, xeon-ci]`, sin ubuntu-latest): verde en develop
  (run 45082383440) y en la PR del release (run 45096145311), 9/9 jobs. ci3 agregó shellcheck al job deploy.
- Defectos reales que detectó la confirmación de Claude: aiomqtt `Topic` no era `str` (core no recibía eventos),
  middleware no externo, NUL en ruta → 500, piso tomado tras takeover fallido. Seguridad: cabecera Tailscale
  falsificable desde la red interna → `PWA_TRUST_TAILSCALE_HEADER=false` + `PWA_TRUSTED_PEER_IPS`.
- WCAG: auditoría en Chromium encontró 4 fallos (4.1.3 ×3, 2.4.3); corregidos en carril a11y.

## Corrección
- Antes dije que el timer de CD estaba «instalado sin activar». No es así: `scripts/cd_deploy.sh` y
  `scripts/systemd/hefesto-home-sentinel-cd.{service,timer}` están solo versionados en el repo; no hay unidades en
  `~/.config/systemd/user` ni checkout en `~/.local/share/hefesto-home-sentinel`. Nada despliega hoy.

## Pendiente
- De César: modelo de cámaras, RTSP, bot de Telegram nuevo y chat_id, TAILSCALE_IP/PWA_HOST, muestras de voz,
  aprobación legal (XTTS licencia no comercial, letrero Ley 21.719), instalar y activar el CD.
- No probado: síntesis XTTS real, latencia en CPU, cámara real, WebRTC con go2rtc real, lector de pantalla,
  Colgar/Devolver al bot en navegador real (solo DOM simulado).

## Auditoría de seguridad post-release (23-nov, 4 auditores en paralelo)
Sin hallazgos altos. Carriles de corrección lanzados (MiniMax construye, Antigravity/Copilot revisan, Claude confirma):
- `secbot`: sesión MQTT persistente (alertas perdidas al reconectar), reintento acotado ante fallos transitorios de
  Telegram sin perder la alerta, solo chats privados (ids > 0).
- `secagent`: si el aviso «Asistente automático» no suena, no se abre la cámara ni se transcribe (Ley 21.719);
  el `ended` se republica al reconectar; el LLM opcional solo a hosts internos.
- `seccore`: el log de acceso escapa caracteres de control (falsificación de líneas); sesión MQTT persistente.
- `secdeploy`: API de go2rtc con credenciales (cualquier contenedor podía hacer sonar audio en la puerta), imágenes
  base por digest, advertencia sobre `PWA_TRUST_TAILSCALE_HEADER`.
Anotado sin corregir: RTSP 8554 de go2rtc y Frigate :5000 sin auth dentro de la red `sentinel`; core no registra
qué usuario de Telegram actuó; verificar la IP del par en Docker rootless antes de activar la cabecera Tailscale.

## Release 0.1.1 (23-nov)
- Correcciones de seguridad integradas en develop (`6c48344`); CI del Xeon verde 9/9 (run 45116993311).
- PR #2 `release/0.1.1` → main abierta. Su CI (run 45151557857) quedó trabado por infraestructura del Xeon, no
  por el código: el paso «bats y shellcheck» (`apt-get update/install`) del job `scripts` agotó sus 10 min dos
  veces. **Corrección:** atribuí esto a la falta de `/var/lib/ci-xeon/cache.qcow2` y a `mantenimiento.lock`, y
  estaba mal: la caché real es `/var/lib/ci-xeon-cache/cache-deps.img` (regenerada 04:11) y el lock es un flock
  libre. Los slots personales 4-6 arrancan sin caché («sin disco») mientras los muni 1-3 la montan; el apt va por
  internet y en el tercer intento tardó <1 min. Causa del cuelgue no determinada (los logs de los intentos
  cancelados no se conservan). Antes,
  los slots personales 4/5 arrancaban la VM y el runner salía sin tomar el job. Relanzado una vez (intento 2).
- Cerrado: `scripts` pasó al relanzar solo los fallidos (aún sin caché); run 45151557857 verde 8/8 con gate.
  PR #2 mergeada a main (`bcd7487`); main devuelto a develop (`6daedd1`). CD sigue sin instalar.
- Despliegue: `GO2RTC_API_USERNAME` y `GO2RTC_API_PASSWORD` (≥24 caracteres) ahora son obligatorias en `deploy/.env`.

## Pendientes de la auditoría cerrados (23-nov tarde)
- `secrtsp` (develop `47c524f`): el RTSP de go2rtc exige usuario y clave; Frigate y agent los usan. Smoke real
  SMOKE OK con rechazo sin credenciales desde otro contenedor. Nuevas variables obligatorias en `deploy/.env`:
  `GO2RTC_RTSP_USERNAME` (`^[a-z0-9_]{3,32}$`) y `GO2RTC_RTSP_PASSWORD` (alfanumérica, 24-64).
- `secactor` (develop `f1bcde4`): el bot manda `X-Sentinel-Actor: telegram:<id>` en cada cambio; core escribe una
  línea `sentinel_core.auditoria` por cambio exitoso (Telegram, API o PWA con login de Tailscale / `pwa:enlace`).
  Suites: core 496, bot 245, agent 208. La revisión 1 la disparó el propio constructor y la 2 solo ratificó;
  revisé yo el diff de core y bot antes de integrar.
- Sigue sin corregir: puerto 5000 de Frigate (API interna sin auth por diseño de Frigate), red `sentinel` plana,
  la sesión por enlace `?t=` no queda atada al usuario de Telegram que la pidió.
- Merge a main: César fijó (23-nov) que solo se hace con su autorización en el chat. develop queda listo para 0.1.2.
- CI de develop `f1bcde4` (run 45221767107) en cola: el despachador personal del Xeon quedó detenido hasta el 24-nov
  por decisión de César (slots 4-6 prestados a la muni). Lo reactiva dev-b4; no tocarlo. Verde local ya verificado.

## secenlace y secred (23-nov, 17:30)

- secenlace (`1b065cd` en develop): el enlace `?t=` y la cookie de sesión llevan firmado quién los pidió (`api` o `telegram:<id>`); la auditoría de la PWA escribe `pwa:enlace:<actor>`. Revisó Gemini (aprobado) y confirmé el diff; core 520 tests, bot 245, ruff y mypy limpios. Las sesiones viejas (sin actor) dejan de valer: el dueño vuelve a pedir un enlace.
- secred (`feffa42` en develop): cinco redes (sentinel, camaras, modelos, interna, video). Mosquitto y frigate sin salida a internet; go2rtc no alcanza al broker ni al bot. Revisó Gemini, confirmó Claude; deploy 42 tests y smoke real `SMOKE OK` con la prueba de redes separadas. PWA_TRUSTED_PEER_IPS no cambia.
- CI del Xeon de ambos en cola hasta que vuelva el despachador personal (24-nov). Constructor: Fable headless (MiniMax sin saldo).
