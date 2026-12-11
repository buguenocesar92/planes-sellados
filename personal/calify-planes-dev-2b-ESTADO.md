# ESTADO — planes Calify (dev-2b), 2026-12-06 18:20

Copilot 2 queda sin cuota hasta el 1-ene. Por regla de dev-8e, los planes sin `critica-otra-casa.md` con OK sobre la versión vigente esperan a Codex (10-dic). Ninguno está sellado ni anotado en `planes-para-minimax.md`.

| slug | worktree | ronda | estado |
|---|---|---|---|
| sentry-sin-cuerpos | ~/ai-worktrees/calify-sentry | 7 (5 Opus + 2 Copilot 2) | Copilot r2 con 3 [FONDO]: `getId()` es `'0'` (string) y no `0`; la ruta de `url` no se sanea (RUT en el path); nombres y teléfonos en excepciones. Crítica enviada a dev-8e para que decida. Sin aplicar. |
| pr10-copilot-cambios | ~/ai-worktrees/calify-fit-pr10-cambios | 7 | Copilot r2 con objeciones (`critica-otra-casa.md`), sin aplicar. Espera a Codex. |
| hc-actividad-diaria | ~/ai-worktrees/calify-hc-api | 5 | Copilot r2 con objeciones, sin aplicar. Espera a Codex. |
| foto-ia-api | ~/ai-worktrees/calify-foto-ia-api | 3 (Opus) | Objetado (`critica-plan.md`), sin aplicar. Ronda 4 o posterior = otra casa, así que espera a Codex. |
| hc-android | ~/ai-worktrees/calify-fit-hc-android | 0 | Plan escrito (`.superpowers/minimax/hc-android/plan.md`, sensible, depende de pr10-copilot-cambios), sin criticar. Espera a Codex. |
| foto-ia-pwa | calify-fit | — | Sin escribir. Depende de foto-ia-api. |

Al retomar: leer cada `critica-otra-casa.md` o `critica-plan.md`, aplicar las objeciones, pedir la crítica a Codex y sellar con el mecanismo vigente.

Las críticas se pidieron solo a Copilot 2 y Opus por el arnés. agy nunca se llamó por el arnés.

## 18:50 — actualización
- sentry-sin-cuerpos: prioridad 1 (dev-8e). Las 3 objeciones [FONDO] de Copilot r2 ya están aplicadas (sha del plan cf512d25). La crítica de agy directo está encolada con flock para las 19:06; agy está en 429 hasta las ~19:05. Si da OK, se sella con crítica externa; si no, las objeciones van a dev-8e.
- separar-llaves-backoffice (NUEVO, sensible, aprobado por César vía dev-8e): plan escrito en ~/ai-worktrees/calify-fit-api-llaves/.superpowers/minimax/separar-llaves-backoffice/plan.md. Rama bugfix/claude-separar-llaves-backoffice, base origin/develop 6ea5f7e. Su crítica de agy está encolada detrás de la de Sentry. El plan de infra de dev-71 depende de este; los nombres ya se acordaron con dev-71.
- separar-llaves-backoffice: la Tarea 4 (montajes `_FILE` del compose) es nuestra y depende de aislar-backoffice-de-api. dev-71 redacta `calify-llaves-backoffice` en infra-contabo (fases 1 y 2 de backoffice/app_key). El retiro de PREVIOUS_KEYS a los 7 días es un carril aparte: el compose lo cambiamos nosotros y el mapeo, dev-71.

## 7-dic 00:35 — cierre
- sentry-sin-cuerpos: SELLADO (agy r2 OK, versión sellada fd0b503c). Su fila está en planes-para-minimax.md (orden 1).
- separar-llaves-backoffice: SELLADO (agy r3 OK sobre 4487e3f7). Su fila está en planes-para-minimax.md (orden 3; la Tarea 4 depende de aislar-backoffice-de-api).
- Los demás planes (pr10, hc-actividad-diaria, foto-ia-api, hc-android, foto-ia-pwa) esperan a Codex el 10-dic. Inactivo.
pr10 listo para agy2: plan 0bf37df7, prompt /tmp/claude-1000/-home-cesar-Dev/02af8415-493d-42f0-bb00-063e90f472c5/scratchpad/prompt-agy2-pr10.md
9-dic 11:35 agy2 carbon-high 429 (cuota de cuenta, ~98h); hydrogen detenido por orden de dev-8e. pr10 0bf37df7 espera Codex 10-dic 09:37. hc-actividad-diaria: 2 [FONDO] Copilot r2 sin aplicar.
9-dic 12:56 agy2 claude-opus-5-5 pr10: 429 límite 5h terceros (repone ~14:50). Paro. hc b3c22e96 (2 FONDO aplicadas) y foto 6feb6ff4 (9 aplicadas) listos; script /home/cesar/../../tmp/claude-1000/-home-cesar-Dev/02af8415-493d-42f0-bb00-063e90f472c5/scratchpad/opus-hc-foto.sh
9-dic 15:30 agy2 carbon-high pr10: 429. Paro. hc/foto no lanzados.
9-dic: ventana 19:50 solo module-add (dev-da). pr10 0bf37df7, hc b3c22e96 y foto 6feb6ff4 van a Codex 10-dic 09:37.
9-dic ~18:30: plan nuevo account-deleted-410 (calify-fit-api, wt /home/cesar/ai-worktrees/calify-api-410, rama feature/claude-account-deleted-410) escrito, en cola copilot2. Es dependencia de pr10: al sellar, fila de pr10 con 'depende de: account-deleted-410'. pr10 1fd96f7e en cola. Sensibles: revisor de construcción NO Codex (Gemini o Claude).
9-dic ~19:00: foto-ia r5 Copilot 5 FONDO corregidos (9f4edbf3: presupuesto en tabla, tope global antes del gateway, declaraciones canónicas, sin persistencia BD/caché, proteinG). pr10 r6 3 FONDO+1 forma corregidos (f83e50d8: signIn confirma GET /me antes y después del login). a410 r1 5 FONDO corregidos (d7a54623). Las tres en cola copilot2.
9-dic ~19:10: a410 r4 → ruta pública /account/deletion-status (gateway TTL 900s). PENDIENTE: pr10 debe usar /account/deletion-status en la comprobación previa al login (cambiar tras su ronda 9).

## 2026-12-09 19:16 — copilot2 sin veredicto (paro)
- foto-ia-api r7 (d5e6032d), pr10 r11 (eb4d611b) y account-deleted-410 r7 (6c293b75): rc=1, salida vacía, sin veredicto. Paro y aviso a dev-8e.
- Sellado: solo hc-actividad-diaria. Pendientes: las tres re-críticas sobre esas versiones.
- dev-8e (19:2x): copilot2 y copilot3 son la misma cuenta y fallan igual. foto-ia-api r7, pr10 r11 y account-deleted-410 r7 van mañana (10-dic) a Codex como crítica de otra casa; la construcción la confirma Gemini o Claude (Copilot ya criticó). Las 2 decisiones de alcance (otros dispositivos en pr10; edad de la cuenta en foto-ia-api) las lleva dev-8e a César. dev-2b inactivo hasta entonces.
- Decisiones de César (vía dev-8e, 9-dic noche) incorporadas:
  - account-deleted-410 Tarea 2: índice account_session_fingerprints (middleware RegistrarHuellaDeSesion), lápida a TODAS las sesiones activas al borrar, ventana max(30 d, session.lifetime), purga, fuera de respaldos. Test B/A/410.
  - pr10 Tarea 5: comprobarBorradoDesdeOtroDispositivo en onSessionExpired y al abrir sin sesión; test AppProvider B sincroniza → 410 → limpia. Texto obligatorio nuevo.
  - foto-ia-api Tarea 4: registro exige adult (422 sin él), users.adult_declared_at; condición de despliegue: la PWA debe mandar adult primero (plan PWA pendiente).
  - calify-puntos-abogado.md: A17 (edad por declaración).
  - $S → ruta literal en los tres planes.
- Límite: dispositivo con cookie de sesión vencida (SESSION_LIFETIME) no puede enterarse; alternativa llave de dispositivo = otro plan.
