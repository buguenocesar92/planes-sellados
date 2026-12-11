# ai-quota-monitor — aqm-infra

Rama `feature/aqm-infra` (worktree `/tmp/ai-worktrees/aqm-infra`). Plan sellado
en `.superpowers/minimax/aqm-infra/plan.md`; implementación, pruebas y evidencia
en la misma carpeta.

## Qué se hizo

- **Arranque ligado a Tailscale**: `app/entrypoint.sh` valida la IP (rechaza
  vacía, inválida y comodines), espera a que exista en el host y recién ahí
  levanta uvicorn; si la IP no aparece, sale con error para que Docker lo
  reintente. El compose pasó a `network_mode: host` (sin `ports:`), que es la
  causa de la caída del 20-nov: Docker arrancaba antes que `tailscale0` y el
  bind fallaba en silencio.
- **Página sin recursos externos**: Tailwind compilado y commiteado, Chart.js
  4.4.1 local (mismo SRI que ya usaba la plantilla), JavaScript en archivo
  estático y CSP estricta (`script-src 'self'`, sin `unsafe-inline`) en todas
  las respuestas, incluidos los 401 y los 500.
- **Interfaz v2**: insignia textual del origen del dato por tarjeta, línea
  semanal de Codex y botón «Probar alerta de Telegram» que anuncia el
  resultado en la región `aria-live`.

## Verificación

- Suite de aceptación y de corrección en verde (80 y 24 tests).
- Verificación visual con Playwright a 390 px y 1440 px (más una vista con
  datos simulados): 0 errores de consola y 0 violaciones de CSP; el botón de
  alerta se pulsa y se comprueban el POST y los dos anuncios exactos.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos
  altos o medios (quedan heurísticos BAJO sobre `app.js` y `create_app`, que el
  plan deja explícitamente fuera de reordenar).
- El compose se levantó de verdad: el contenedor queda `healthy` con el
  healthcheck nuevo.

## Revisión

Codex (ronda 1) pidió tres cambios —cabeceras en el 500, healthcheck con IPv6
y prueba del botón de alerta—; corregidos y verificados. Codex (ronda 2) y
Gemini (confirmación cruzada) aprobaron.

## Pendiente (arquitecto)

- Fusionar la rama y desplegar en el Xeon: el repositorio no tiene remoto
  configurado y el despliegue estaba explícitamente fuera del alcance de este
  carril.
- `detail.source`, `detail.weekly_percent`, `detail.weekly_resets_at` y
  `POST /api/test-alert` los publica el carril `aqm-datos`; hasta que entre,
  la insignia y la línea semanal no se ven con datos reales.
- `README.md` sigue describiendo el puerto interno 8000: ahora el proceso
  escucha en `AQM_PORT` (8098) sobre la IP de Tailscale. Ese archivo es del
  carril `aqm-datos`.
