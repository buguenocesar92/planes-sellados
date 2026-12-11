# Plan e2epwa: la vista en vivo de la PWA probada en un Chromium real

## Diagnóstico

- La PWA (`web/js/app-live.js`, `web/js/mic.js`, `web/live.html`) solo se probó con un DOM simulado
  (`web/tests/app-live.test.js`, `web/tests/mic.test.js`) y el doble `web/tests/dev-server.mjs`, cuyo endpoint de
  WebRTC responde 502 (`dev-server.mjs:332-345`). Nunca se probaron en un navegador real «Mantener para hablar»,
  «Devolver al Bot» ni «Colgar» (informe `~/Dev/reports/personal/hefesto-home-sentinel-construccion-inicial.md`,
  «No probado»). Tampoco se ejercita la CSP real de core (`dev-server.mjs` tiene otra).
- Core se puede levantar en proceso sin MQTT: `services/core/src/sentinel_core/app.py:69-76`
  (`create_app(settings, bus=..., clock=..., http_transport=...)`); con un bus inyectado el lifespan no abre MQTT.
  `go2rtc_url` sale de settings (`config.py:46`) y solo acepta hosts fijos (validador `:74`); para la prueba se
  apunta a un go2rtc falso en `127.0.0.1` (si el validador no lo permite, la prueba inyecta `http_transport` hacia
  el doble en vez de relajar el validador: **no se relaja ninguna validación de producción**).
- Las cookies de sesión son `Secure` (`pwa.py:200-224`). Chromium trata `http://127.0.0.1` y `localhost` como
  contexto seguro; confirmarlo en la primera prueba. Si no las acepta, servir core por TLS con un certificado
  autofirmado generado en la prueba y `ignoreHTTPSErrors`, nunca quitando `secure=True`.
- En la máquina hay Chromium de Playwright en `~/.cache/ms-playwright` y Node 22 (`web/package.json` exige `>=22
  <23`). `@playwright/test` 1.65.1 existe en npm; aiortc 1.16.0 existe en PyPI.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un arnés de prueba con dobles.

## Tarea 1: arnés E2E con core real y go2rtc falso

Archivos nuevos (directorio propio, para que `web/` siga sin dependencias): `e2e/package.json` (`@playwright/test`
fijado exacto en `1.65.1`, `engines.node` igual que `web/`), `e2e/package-lock.json`, `e2e/playwright.config.mjs`,
`e2e/harness/pyproject.toml` (paquete local con `aiortc==1.16.0` y dependencia de path a `services/core`, con
`uv`), `e2e/harness/serve.py`, `e2e/README.md`, `.gitignore` (`e2e/node_modules`, `e2e/test-results`,
`e2e/playwright-report`).

Contrato de `serve.py` (lo arranca `playwright.config.mjs` como `webServer`, con `uv run --directory e2e/harness`):
- Levanta un **go2rtc falso** en `127.0.0.1:<puerto libre>` que implementa solo lo que core usa para la vista en
  vivo (leer el proxy en `services/core/src/sentinel_core/` — buscar `webrtc` — y replicar ruta, método, cuerpo
  y respuesta exactos de go2rtc v1.9.15). Con aiortc responde la oferta con un video sintético (`VideoStreamTrack`
  de prueba) y un audio de silencio, y **cuenta los bytes de audio que recibe** del navegador.
- Levanta core con `create_app` en `127.0.0.1` (puertos de la API interna y de la PWA libres), un bus en memoria
  (copiar la idea de `FakeBus` de `services/core/tests/conftest.py`, sin importar tests), configuración de casa
  mínima con la cámara `entrada` en un `tmp` propio, y `web/` real como directorio estático. Secretos de prueba
  generados al arrancar (`secrets.token_hex`), nunca escritos en el repo.
- Expone en `127.0.0.1` un endpoint **solo de prueba** del arnés (no de core) para: pedir un enlace
  (`POST /api/live-links` a core con el Bearer interno y `X-Sentinel-Actor: telegram:42`), leer el piso de core y
  leer el contador de audio del go2rtc falso.
- Escribe en stdout una línea `E2E_READY <json con las URLs>` al estar listo.

Verificación:
- `bash $S/verificar.sh e2epwa 1 'cd e2e/harness && uv run python -c "import serve"'`

## Tarea 2: pruebas de la vista en vivo en Chromium

Archivos: `e2e/tests/live.spec.mjs`, `e2e/playwright.config.mjs`.

Configuración: solo el proyecto `chromium`, `headless`, `launchOptions.args` con
`--use-fake-device-for-media-stream` y `--use-fake-ui-for-media-stream`, permiso `microphone` concedido. Un
`addInitScript` envuelve `RTCPeerConnection` para guardar la instancia y poder leer `getStats()`.

Pruebas (aserciones obligatorias):
1. **Abre la cámara con el enlace de Telegram:** navegar a la URL del enlace → redirige a `/live/entrada`, la cookie
   de sesión queda puesta, el `<video>` llega a `readyState >= 2` en menos de 10 s y no hay errores de CSP en la
   consola (`page.on('console')` y `securitypolicyviolation`).
2. **Mantener para hablar:** mantener presionado el botón de hablar (mouse down sostenido) → el piso de core queda en
   `holder=owner` para `entrada` y el contador de audio del go2rtc falso sube; al soltar, deja de subir
   (`bytesSent` de la pista de audio estable durante 1 s) y el piso sigue siendo `owner`.
3. **Devolver al Bot:** clic en «Devolver al Bot» → el piso pasa a `holder=bot` y el bus en memoria registra un
   `sentinel/agent/control` con `action=start`.
4. **Colgar:** clic en «Colgar» → el piso queda `idle`, la `RTCPeerConnection` queda `closed` y el estado visible
   dice «Desconectado».
5. **Teclado:** la vista se recorre con Tab hasta el botón de hablar y Espacio sostenido transmite igual que el mouse
   (mismas aserciones de la prueba 2).

Verificación:
- Rojo: `bash $S/verificar.sh e2epwa 2 --rojo 'cd e2e && npm ci && npx playwright test'` (antes de escribir la vista
  de las pruebas, el archivo de pruebas existe y falla)
- Verde: `bash $S/verificar.sh e2epwa 2 'cd e2e && npm ci && npx playwright test --reporter=line'`

Si una prueba destapa un defecto real de `web/js/*.js` o de core, **no se corrige en este carril**: la prueba queda
marcada `test.fail()` con un comentario que describe el defecto, y se anota en `e2e/README.md` («Defectos
encontrados»). El arquitecto abre otro carril para corregirlo.

## Verificación final

- `bash $S/verificar.sh e2epwa final 'cd e2e && npm ci && npx playwright test --reporter=line'`
- `bash $S/verificar.sh e2epwa final 'cd web && npm test'` (sin cambios en web/: debe seguir verde)
- `bash $S/verificar.sh e2epwa final 'cd services/core && uv run --extra dev pytest -q'`
- `bash $S/verificar.sh e2epwa final 'red-team-fuzzer .'`
- `bash $S/verificar.sh e2epwa final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Agregar el E2E al CI del Xeon (`.github/workflows/ci.yml`): se decide después de verlo estable en local.
- Cambiar `web/js/*`, `web/*.html`, core o sus validaciones.
- go2rtc real, cámaras reales, Firefox y WebKit.

PLAN_LISTO
