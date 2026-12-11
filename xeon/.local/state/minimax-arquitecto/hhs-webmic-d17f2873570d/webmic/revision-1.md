Revisión de la implementación contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-webmic-d17f2873570d/webmic/plan.md) (Ronda 1 de 4), contrastando [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/hhs-webmic-d17f2873570d/webmic/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-webmic-d17f2873570d/webmic/log.txt) y [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-webmic/.superpowers/minimax/webmic/verificacion.txt).

### Cumplimiento del plan y corrección

- **Tarea 1 (renovación vs. sondeo)** — [mic.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/mic.js#L72), [mic.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/mic.js#L160-L184), [mic.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/mic.js#L359-L374):
  - `renewing` se mantiene en `true` mientras `api.acquireFloor` de `renew()` está en vuelo y vuelve a `false` en `finally`.
  - `syncFloor(floor)` ignora lecturas `owner` cuando `renewing === true`, pero sigue retirando el piso ante `bot` o `idle`. Al resolverse `renew()`, actualiza `generation` y vuelve a aplicar la regla normal en lecturas posteriores.
  - [mic.test.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/tests/mic.test.js#L426-L510) cubre el caso `owner` en vuelo (incluyendo `release` vacío, pista habilitada y lectura `owner` posterior tras terminar la renovación), además de `bot`, `idle` y restablecimiento tras fallo de red.

- **Tarea 2 (volver a presionar durante la toma)** — [mic.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/mic.js#L268-L273), [mic.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/mic.js#L382-L400):
  - `startTalking()` actualiza `talking = true`, limpia `error` y `notice`, aplica el invariante y notifica antes de retornar `pending` si ya hay una toma en curso, sin duplicar peticiones de micrófono ni de piso.
  - `take()` reintenta solo si la toma anterior fue descartada por epoch (por ejemplo `handBack()`) y la última intención sigue siendo hablar sin error ni cierre.
  - [mic.test.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/tests/mic.test.js#L157-L239) prueba `presionar -> soltar -> volver a presionar` con `acquireFloor` en `deferred`, limpieza de errores/avisos, reintento tras `handBack` a media toma y el caso inverso (`soltar` al final deja la pista apagada), manteniendo verdes los tests existentes.

- **Tarea 3 («Volver a conectar» concurrente)** — [app-live.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/app-live.js#L38-L39), [app-live.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/app-live.js#L149-L245), [app-live.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/js/app-live.js#L349-L360):
  - `conectar()` reutiliza `conectando` si hay un intento en curso y asigna `intento += 1` al iniciar. `reconnect.disabled` pasa a `true` mientras conecta y se restablece al terminar o al abandonar el intento en `pagehide`.
  - `intentarConexion(miIntento)` verifica `vigente()` tanto tras `await connect(...)` como en `catch`: un intento obsoleto cierra únicamente su propia `conexion` y sale sin tocar `pc`, `mic`, errores ni botones; además el listener `connectionstatechange` filtra por `pc === conexion`.
  - El foco recuerda si estaba en `reconnect` antes de deshabilitarlo (`volvia`) y solo lo mueve a `talk` (éxito) o de vuelta a `reconnect` (fallo) si el foco quedó suelto (`focoSuelto()`), sin robarlo si la persona lo movió mientras conectaba.
  - [app-live.test.js](file:///home/cesar/Dev/worktrees/hhs-webmic/web/tests/app-live.test.js#L311-L428) prueba doble clic, estado `disabled` durante la conexión y reintento posterior, recuperación/movimiento de foco y abandono por `pagehide` + `pageshow`.

### Verificación, seguridad y alcance

- **Verificaciones**: [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-webmic/.superpowers/minimax/webmic/verificacion.txt) registra correctamente los `--rojo` de las 3 tareas (`exit=1` sobre los tests nuevos antes de cada cambio) y el verde completo final (`172/172` tests pasando en `cd web && npm test`, `exit=0`), coherente con el conteo real de tests en `diff.patch`.
- **Seguridad y estáticos**: `red-team-fuzzer .` reporta `0 ALTO, 0 MEDIO` y `universal-pattern-detector --with-semgrep .` reporta `0 ALTO, 0 MEDIO` (solo `3 BAJO` por tamaño de archivo/función en `app-live.js` y `mic.js`). Sin inyección, SSRF, IDOR ni secretos en el diff.
- **Alcance y commits**: Solo se modificaron `web/js/mic.js`, `web/tests/mic.test.js`, `web/js/app-live.js` y `web/tests/app-live.test.js`, en 3 commits separados por tarea en español y sin atribución a IA, según [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-webmic-d17f2873570d/webmic/log.txt). No hay cambios en core, `live.html`, CSS ni E2E.

VEREDICTO: APROBADO
