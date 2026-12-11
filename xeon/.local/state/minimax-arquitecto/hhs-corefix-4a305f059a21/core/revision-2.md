Revisión contra el plan sellado ([plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/plan.md)) y los contratos ([contratos.md](file:///home/cesar/Dev/worktrees/hhs-core/docs/contracts/contratos.md)):

- **Alcance y archivos**: Todos los cambios en el código viven dentro de [services/core/](file:///home/cesar/Dev/worktrees/hhs-core/services/core/pyproject.toml) (más los archivos de seguimiento en `.superpowers/minimax/core/`), sin tocar `docs/`, `web/`, `deploy/`, `config/` ni el `.gitignore` raíz ([archivos.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/archivos.txt), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/log.txt)). Los archivos de configuración, empaquetado y los 12 archivos de tests coinciden exactamente con el plan.
- **Verificación**: [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-core/.superpowers/minimax/core/verificacion.txt) registra `351 passed`, `uv lock --check`, `ruff check .`, `ruff format --check .`, `mypy` limpio en 21 fuentes, `docker build` + UID `10001`, `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector --with-semgrep` (0 ALTO, 0 MEDIO, 8 BAJO) ejecutados después del último commit de código (`a33c5bc4`).

Se encontraron los siguientes incumplimientos respecto al plan:

1. [actions.py:138-142](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/actions.py#L138-L142): En `AccionesAlerta._marcar`, `self._store.actualizar_estado(alert_id, estado)` se ejecuta antes de `await self._bus.publish(TEMA_UPDATE, ...)`. Si el bus falla (`BusUnavailable`, HTTP 503), la acción falla pero el `status` de la alerta ya quedó mutado en SQLite, incumpliendo la decisión 6 del plan ([plan.md:99-100](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/plan.md#L99-L100): *"Una acción que falla no cambia el estado ni publica el update"*).
   - **Corrección esperada**: Publicar `TEMA_UPDATE` antes de persistir el nuevo estado en SQLite dentro de `_marcar`:
     ```python
     await self._bus.publish(
         TEMA_UPDATE,
         {"alert_id": alert_id, "status": estado, "clip_ready": clip},
     )
     self._store.actualizar_estado(alert_id, estado)
     ```

2. [app.py:36](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/app.py#L36): En `lifespan`, la condición `if isinstance(nucleo.bus, MqttBus):` ignora `nucleo.bus_propio` (asignado en [app.py:110](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/app.py#L110) y [core.py:53](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/core.py#L53)). Si se inyecta un `MqttBus` externo en `create_app(..., bus=...)`, `lifespan` lanzaría igualmente `bus.run()`, incumpliendo [plan.md:323-324](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/plan.md#L323-L324) (*"solo si el bus lo creó `create_app`, una tarea con `MqttBus.run()`"*).
   - **Corrección esperada**: Cambiar la condición de [app.py:36](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/app.py#L36) a:
     ```python
     if nucleo.bus_propio and isinstance(nucleo.bus, MqttBus):
     ```

3. [middleware.py:49-52](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/middleware.py#L49-L52): Cuando `Content-Length` es no numérico o supera `MAX_BODY_BYTES`, `MiddlewareSeguro.__call__` responde `413` mediante `await self._responder_413(send)` y retorna sin llamar a `self._registrar(...)`, omitiendo el registro en `sentinel_core.http` exigido por [plan.md:344-345](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/plan.md#L344-L345) (*"una línea `INFO` por petición en el logger `sentinel_core.http` con método, ruta sin query, estado y milisegundos"*).
   - **Corrección esperada**: Iniciar `inicio = time.perf_counter()` antes de comprobar `Content-Length` y llamar a `self._registrar(scope, 413, inicio)` tras `await self._responder_413(send)` antes del `return`.

4. [pwa.py:128-131](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/pwa.py#L128-L131): En `GET /live/{camera}?t=...`, cuando `len(token) > 512`, `GestorLinks.canjear` ([links.py:63](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/links.py#L63)) devuelve `False` y `_canjear` responde `403`, en lugar del `422` especificado en [plan.md:2391](file:///home/cesar/.local/state/minimax-arquitecto/hhs-core-68f0473d0d65/core/plan.md#L2391) (*"Con `t` (máx. 512 caracteres; más → 422)"*).
   - **Corrección esperada**: En `_canjear` ([pwa.py:128-131](file:///home/cesar/Dev/worktrees/hhs-core/services/core/src/sentinel_core/pwa.py#L128-L131)), validar `if len(token) > MAX_TOKEN: raise HTTPException(status_code=422, detail="token demasiado largo")` (importando `MAX_TOKEN` desde `sentinel_core.links`) antes de llamar a `nucleo.links.canjear(...)`.

VEREDICTO: CAMBIOS
