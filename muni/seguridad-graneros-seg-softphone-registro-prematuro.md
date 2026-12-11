# seguridad-graneros — seg-softphone-registro-prematuro (2026-12-01)

- **Rama:** feature/telefonia-1511-lab-asterisk (worktree seg-asterisk), commits 5c1f0a31 y 5f3b0634, sin push.
- **Causa:** `softphone/app.js` llamaba `ua.register()` justo después de `ua.start()`; el registro fallaba sin
  respuesta SIP y el manejador detenía el UA, cerrando el WebSocket antes de establecerse.
- **Arreglo:** se quitó la llamada (JsSIP registra solo con `register: true`); README apunta a `index.html`.
- **Verificación:** bats infra/asterisk/tests 81/81; escáneres 0 alto. Revisó Codex (provisional, zona sensible) y confirmó Claude (APROBADO).
- **Despliegue:** copia en caliente de `app.js` al contenedor asterisk-1511 (sin reinicio; respaldo en /tmp/app.js.antes-20261201 dentro del contenedor). La imagen no se reconstruyó.
- **Pendiente:** validar en el navegador; reconstruir la imagen tras la demo; push de la rama.
