# vigilancia-ia — completar, endurecer y desplegar (21/22-nov-2026)

`main` = 820bbb3 en `~/vigilancia-ia`, desplegado en el Xeon con la unidad `vigilancia-ia.service` (usuario, habilitada).

## Carriles (Claude arquitecto; MiniMax construye, Codex/Claude headless de respaldo; Codex/Antigravity revisan, Claude confirma)

| Carril | Qué cierra | Aprobación |
|---|---|---|
| vig-completar | clip y TV en paralelo, poda de events.jsonl, último evento persistido, sesión revocable, CSP con allowlist, cola sin alertas viejas, timeouts RTSP, error de red en el panel | Codex |
| vig-arranque | compose falla sin `TAILSCALE_BIND_IP`; unidad que espera IP de Tailscale + Docker (ciclo `After=default.target` detectado por Claude y quitado) | Gemini provisional + Claude |
| vig-carpetas | la unidad y el instalador crean `data/` y `recordings/` como el usuario (Docker las dejaba de root: el detector no podía escribir) | Gemini provisional + Claude |
| vig-endurecer | hallazgos de auditoría propia: audio ya no caduca en la cola, cookie malformada = 401, revocación persistente y tolerante a corrupción, IP de Tailscale validada, poda que avisa y conserva permisos, TV colgada registrada, bordes 3:1 | Gemini |

Tests: detector 131 en verde, raíz 31 en verde.

## Verificado en vivo

- `systemctl --user is-active vigilancia-ia.service` = active; detector `healthy`, MediaMTX Up; puertos solo en 100.88.136.51 y 127.0.0.1.
- `/healthz` ok por ambas IPs; `/api/status` sin sesión = 401; cookie con bytes no ASCII = 401.
- Visión (YOLO) y audio (ffmpeg con `-timeout`) corriendo.
- Login del panel: WCAG 2.2 AA sin fallos (axe 0 violaciones; contraste por píxel, foco, teclado, táctil, reflow 320, reduced-motion), escritorio y móvil, claro y oscuro.

## Pendiente

- `.env`: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (sin ellos no hay alerta de prueba por Telegram). MiniMax visión opcional (`MINIMAX_ENABLED=true` envía imágenes fuera de Chile; hoy sin saldo).
- TV Box: aceptar el aviso de depuración ADB en pantalla.
- Panel con sesión y alerta de prueba end-to-end: sin verificar (necesitan el token y Telegram).
- No verificado: reinicio real del Xeon con la unidad nueva.
- Menores: aviso `FileNotFoundError` del registro de revocadas en el primer arranque (ruido); hover del botón primario sin cambio visible; `aria-invalid`/`aria-describedby` en el campo token.
- Riesgo residual: la lectura RTSP/WebRTC de MediaMTX queda abierta a cualquier equipo de la tailnet.
- El informe `vigilancia-ia-vig-endurecer.md` lo escribió MiniMax con una autoaprobación; la aprobación válida es la de este informe.

## CI/CD en el Xeon (22-nov, tarde)

- Repo privado `buguenocesar92/vigilancia-ia` (gitleaks: 46 commits sin secretos), `RUNNER_CI=xeon`, agregado a la
  instancia personal `ci-xeon-despachador-personal` (un solo slot, rota entre repos).
- CI: `.github/workflows/ci.yml` en VMs efímeras del Xeon (suites detector + infraestructura + shellcheck fijado).
- CD: `vigilancia-ia-cd.timer` cada 5 min → `cd-github.sh` → `cd.sh` (ff, build, healthcheck, vuelta atrás). No quema
  un commit si el checkout no está listo; manda el run más reciente.
- Carriles: vig-pulir, vig-cicd, vig-xeonci, vig-cdlisto, vig-shellcheck, vig-tv (rama TV de otra sesión, revisada).
  DeepSeek criticó los planes; Gemini Hydrogen revisó; Claude confirmó.
- Verificado: ce95334 y 5c08f1d pasaron CI en `xeon-ci-6` y el timer los desplegó solos; detector healthy.
- TV: ADB ya conecta, pero la TV no alcanza la IP de Tailscale (100.88.136.51:8889): el detector ya no abre el navegador
  en ese caso. Falta decidir: Tailscale en el TV Box, o publicar WebRTC en la LAN (exposición en la red local).

## Acceso a la cámara (22-nov, noche)

- Control efectivo: política de Tailscale (grants con tags), aplicada por César. Puertos de la cámara del Xeon
  (8090, 8189, 8554, 8888, 8889) solo desde celular, ThinkPad y TV. Verificado: PC Windows 100.70.105.19 → 8554
  bloqueado (22 y ping siguen); TV → 8554/8889/8090 alcanzables.
- La lista `ips` de MediaMTX no filtra (docker-proxy); documentado (e196a44). Decisión de César: no tocar el daemon.
- TV: Tailscale 1.104.7 (VPN siempre encendida, sin expiración de clave) y VLC 3.7.2; las alertas abren la cámara en
  VLC por RTSP (93a9694, incluye el arreglo de `am start`).
- `acl-tailscale.hujson` quedó obsoleta (suponía otra política); renombrada como OBSOLETA.
- Pendiente: TELEGRAM_BOT_TOKEN y TELEGRAM_CHAT_ID en .env; acceso directo en la ThinkPad (offline).

## Pendiente para César (23-nov)

- Comprobado: todo el CI de vigilancia-ia corre en el Xeon. `RUNNER_CI=xeon` y el último run, del 22-nov, usó `xeon-ci-6`. El CD por timer está activo. En producción está e196a44, con el detector `healthy` y MediaMTX arriba.
- Pendiente: confirmar si llegó al chat de @cesat_camara_casa_bot la alerta de prueba. La API de Telegram la aceptó.
- Pendiente: acceso directo en la ThinkPad. El archivo `camara-vlc.desktop` está en `~/Dev/reports/personal/vigilancia-ia-accesos/`. La ThinkPad lleva más de 2 días offline en la tailnet, así que no se pudo instalar.
- Opcional: probar con un reinicio real del Xeon que `vigilancia-ia.service` y `vigilancia-ia-cd.timer` levanten todo solos.
