# Informe de cierre — carril `web` de hefesto-home-sentinel (PWA «🏠 Mi Casa»)

Entidad: **Hefesto / personal** · Repo: `hefesto-home-sentinel` · Rama: `feature/web`
Worktree: `/home/cesar/Dev/worktrees/hhs-web` · Base: `87b36c2` · Slug: `web`

## Qué se entregó

PWA estática sin framework ni dependencias: panel «Mi Casa» (modo, piso de audio, cámaras, relés, frases)
y vista en vivo `/live/<cámara>` con WebRTC, micrófono bajo el piso de audio y «mantener para hablar».
Cero `node_modules`, cero `package-lock.json`, solo `node:test`.

| Tarea | Qué | Commit |
|---|---|---|
| 1 | `web/js/state.js`: normaliza estado, ids y piso; rutas seguras | `90912ec` |
| 2 | `web/js/api.js`: cliente `/pwa/*` con CSRF y validación previa a la red | `1f7b16e` |
| 3 | `web/js/sdp.js`, `ptt.js`, `mic.js`: SDP, mantener-para-hablar, controlador del micrófono | `5714e6d` |
| 4 | `web/sw.js`: service worker versionado que cachea solo el shell | `3d98525` |
| 5 | Shell accesible: `index.html`, `live.html`, `css/app.css`, manifest, íconos, pegamento DOM | `24fd9ba` |
| 6 | `web/tests/dev-server.mjs`: doble de `sentinel-core` para revisión visual y contrato | `8e35800` |
| R1 | Correcciones de la revisión del arquitecto + test del pegamento | `c27f1fa` |

## Invariante central

`track.enabled === (talking && hasFloor && !closed)`: la pista del micrófono solo transmite con el piso
`owner` **y** con la persona pidiendo hablar. Está escrito en `web/js/mic.js:4`.

## Verificación (todo en `verificacion.txt` con código de salida real)

- Suite completa: **107 tests en verde** (100 del plan sellado + 7 del pegamento), 0 fallos, 0 cancelados.
- Los 8 archivos de test del plan conservan su `sha256`: **no se editó ningún test sellado**.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, 4 BAJO
  (los que el plan declara aceptados: `createApi`, `mic.js`, `bindHoldToTalk` y el Parameter Object de `connect`).
- Sin cambios fuera de `web/`; sin `node_modules` ni `package-lock.json`.

## Revisión del arquitecto

Ronda 1 (Gemini): **CAMBIOS** — cuatro defectos en `app-live.js` (pistas que se pisaban en `video.srcObject`,
`aria-pressed` colgado al volver a «mantener para hablar», `RTCPeerConnection` sin cerrar al fallar la conexión
y sondeo activo con cámara inválida).
Ronda 2 (Gemini): **APROBADO** (veredicto final: sin zonas sensibles tocadas).

En la corrección apareció un quinto defecto que ni el plan ni la primera ronda detectaron:
`ui.js` pasaba el id tal cual a `document.getElementById`, pero los 30 callers pasan `'#id'`; en el navegador
eso devolvía `null` siempre y las dos páginas quedaban sin pintar. Ahora `$` acepta el id con o sin almohadilla.
Lo reprodujo `web/tests/app-live.test.js` (DOM mínimo, rojo antes del arreglo y verde después).

## Fuera de alcance (no se tocó)

`docs/`, `services/`, `deploy/`, `config/`, el contrato, el servidor real, `git push`, PR, merge y despliegue.

## Pendiente para el orquestador

- Revisión visual en navegador (`cd web && PORT=8791 node tests/dev-server.mjs`): capturas escritorio y móvil,
  claro y oscuro, recorrido por teclado, consola sin errores de CSP. El 502 de WebRTC del doble es esperado.
- El carril `core` debe servir `web/` en la raíz y poner la cookie `sentinel_csrf` legible por JS.
