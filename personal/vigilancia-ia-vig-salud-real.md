# vigilancia-ia · vig-salud-real (29→30-nov)

Estado: aprobado por el arquitecto, PR #2 abierto, **sin fusionar ni desplegar** (CI del Xeon en cola desde el 29-nov 19:55; carga ~30).

- PR #1 (healthcheck de MediaMTX por HLS): CI verde estricto, fusionado → `0236584`. Error mío: un `git pull` en el checkout principal adelantó HEAD sin desplegar y el CD quedó «al día» ~12 h; desplegado el 30-nov ~02:20 con `scripts/cd.sh 0236584` («0236584 desplegado»): mediamtx y detector `healthy`, `/healthz` 200, detector leyendo el stream (2 sesiones RTSP).
- PR #2 `fix/vig-salud-real` @ `7c28e11`: `/livez` (vida, la usa docker y el CD), `/healthz` 200/503 sin detalle, aviso por Telegram tras `STREAM_ALERT_MINUTES` (5) y al resolverse, trazas de armado y de evento (solo el tipo), `python -m vigilancia.autoprueba`.
- Constructor: MiniMax (ronda 1), Claude haiku headless (ronda 2, MiniMax sin saldo). Crítica del plan: Opus (DeepSeek frenado por falso positivo, Antigravity sin sesión). Revisión: Codex (CAMBIOS: orden del latido de análisis) → Claude Fable (APROBADO).
- Verificación local: `scripts/ci.sh` 206 + 60 passed, ruff, shellcheck, red-team-fuzzer y universal-pattern-detector sin altos/medios.

Falta de eventos desde el 22-nov 16:46: el detector sí lee el stream (MediaMTX registra sus dos sesiones RTSP en cada arranque) y ni PERSON ni AUDIO_ALERT se registraron desde entonces. El motor descarta en silencio si está desarmado y el log no lo decía; no se leyó `data/state.json`. Hipótesis principal: desarmado. Lo confirma la traza «alertas: … al arrancar» cuando se despliegue el PR #2, o César mirando el panel.

Pendiente:
- CI del PR #2, merge, despliegue por el timer del CD y verificación en vivo (`/livez`, `/healthz` 200 con señal y 503 sin ella, journal del CD, `docker compose exec detector python -m vigilancia.autoprueba`).
- De César: decir si está armado (o armarlo), confirmar que llega el aviso de prueba por Telegram cuando se envíe, letrero de grabación de audio.
