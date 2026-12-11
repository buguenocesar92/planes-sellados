Revisión de la implementación de MiniMax contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-alertfix-74ee39820322/alertfix/plan.md) (Ronda 1 de 4), contrastada con [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/hhs-alertfix-74ee39820322/alertfix/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-alertfix-74ee39820322/alertfix/log.txt) y [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-alertfix/.superpowers/minimax/alertfix/verificacion.txt).

### Cumplimiento del plan

- **Tarea 1 (bot)**:
  - [alerts.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/bot/src/sentinel_bot/alerts.py#L43-L44): define `REENTREGA_ESPERAS_S: Final = (5.0, 15.0, 30.0, 60.0, 120.0)`.
  - [alerts.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/bot/src/sentinel_bot/alerts.py#L131-L165): ante fallo de entrega a todos los chats, conserva la alerta en `_alerts`, marca `tracked.done` tras el primer intento y lanza `_reentregar(tracked)` manteniendo referencia fuerte en `self._reentregas` con `add_done_callback(self._reentregas.discard)`. Reintenta usando `self._sleep`, detiene al primer chat entregado, y si agota los plazos registra `"alerta %s sin entregar tras reintentos"` en nivel `ERROR` y la elimina de `_alerts`. Un `new` repetido no duplica la tarea porque `alert.alert_id in self._alerts` retorna de inmediato.
  - [__main__.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/bot/src/sentinel_bot/__main__.py#L34-L60): `AlertNotifier` no tiene método de cierre (`aclose` o similar), por lo que no se agregó según lo indicado en el plan.
  - [test_alerts.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/bot/tests/test_alerts.py#L576-L639): reemplaza `test_alerta_sin_entregar_se_reintenta_en_la_reentrega` (explicado en el mensaje de commit `b09dd37`) por los tres tests pedidos con `wait_for_tasks`, probando reentrega tras fallo inicial, agotamiento de plazos/olvido/log y no duplicación ante `NEW` repetido.

- **Tarea 2 (core)**:
  - [store.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/src/sentinel_core/store.py#L25): agrega `published INTEGER NOT NULL DEFAULT 1` al esquema, migra bases existentes en `_migrar()` vía `PRAGMA table_info(alerts)` + `ALTER TABLE`, inserta alertas nuevas con `SIN_PUBLICAR = 0` e implementa `marcar_publicada`, `alertas_sin_publicar` y `abandonar_sin_publicar`.
  - [config.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/src/sentinel_core/config.py#L59) y [.env.example](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/.env.example#L46): agregan `alert_republish_window_s: int = Field(default=300, ge=10, le=3600)` y su documentación de entorno.
  - [alerts.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/src/sentinel_core/alerts.py#L121-L162): `_publicar` devuelve `bool`, `_evaluar` marca como publicada la alerta solo si salió por MQTT, y `republicar_pendientes` verifica `self._bus.connected`, abandona fuera de ventana registrando solo la cantidad en `logger.error`, y republica en orden las pendientes con el payload reconstruido en `_cuerpo_de_fila` evitando envíos concurrentes con `self._publicando`.
  - [core.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/src/sentinel_core/core.py#L171-L178) y [app.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/src/sentinel_core/app.py#L97-L98): llaman `republicar_pendientes` en `Core.tick()` y en `bus_real.on_connect`.
  - [contratos.md](file:///home/cesar/Dev/worktrees/hhs-alertfix/docs/contracts/contratos.md#L146-L147): documenta el reintento hasta `ALERT_REPUBLISH_WINDOW_S` (300).
  - [test_alertfix.py](file:///home/cesar/Dev/worktrees/hhs-alertfix/services/core/tests/test_alertfix.py#L69-L228): cubre los tres tests requeridos y escenarios adicionales (tick, desconexión, ventana límite y migración idempotente).

### Seguridad, alcance y verificación

- **Seguridad**: consultas SQL parametrizadas con `?` en `Store`, sin secretos nuevos ni exposición de datos de alertas en el log de abandono.
- **Alcance**: sin cambios en `voice`, `agent`, `web`, `deploy` ni en los temas de `corefix`/`has_snapshot`.
- **Verificación**: en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-alertfix/.superpowers/minimax/alertfix/verificacion.txt) constan los fallos rojos previos esperados y el pase verde posterior en ambos servicios (`247 passed` + `ruff` + `mypy` en bot; `528 passed` + `ruff` + `mypy` en core), además de `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector` (0 ALTO, 0 MEDIO, 6 BAJO preexistentes).

VEREDICTO: APROBADO
