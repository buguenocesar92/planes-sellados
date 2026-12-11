Revisión completada contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-agentfix-9b19b0d35d9f/agentfix/plan.md), [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/hhs-agentfix-9b19b0d35d9f/agentfix/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-agentfix-9b19b0d35d9f/agentfix/log.txt) y [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-agentfix/.superpowers/minimax/agentfix/verificacion.txt).

### Cumplimiento del plan

1. **Tarea 1 (fallo de captura o VAD):**
   - [session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/session.py#L109-L126) y [session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/session.py#L150-L159): `_pump` captura `Exception` (sin capturar `BaseException`), registra `captura_error camara=%s tipo=%s` solo con `type(error).__name__`, marca `_pump_failed = True` y encola `None`; `_run` asigna `reason = "error"` cuando `_pump_failed` es verdadero y suprime `(asyncio.CancelledError, Exception)` al esperar `pump` en `finally`, ejecutando siempre `aclose()`, `_publish_ended()` y `_on_end()`.
   - [test_session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/tests/test_session.py#L35-L62) y [test_session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/tests/test_session.py#L282-L303): `_Harness` acepta `vad=` opcional sin romper tests previos y `test_vad_que_falla_cierra_la_sesion_al_tiro` valida el cierre inmediato con `BoomVad`, muerte del subproceso `ffmpeg`, publicación de `ended` con `reason="error"` y ausencia del mensaje de excepción en logs.

2. **Tarea 2 (`ended` pendiente por cámara):**
   - [mqtt.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/mqtt.py#L30-L37) y [mqtt.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/mqtt.py#L99-L118): `_clave_pendiente` usa `camera` cuando el JSON es un diccionario con `camera: str` y cae a `TOPIC_STATUS` en caso contrario; `_pender` y `publish` operan sobre esa clave solo para `TOPIC_STATUS`, `_publicar_pendientes` republica todos los pendientes en `TOPIC_STATUS` y las transcripciones siguen sin reintentarse.
   - [test_mqtt.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/tests/test_mqtt.py#L166-L213): cubre dos cámaras sin conexión, republicación de ambas al reconectar (sin transcripciones), limpieza selectiva por cámara al publicar un estado y fallback a `TOPIC_STATUS` con payloads inválidos o sin `camera: str`.

3. **Tarea 3 (cámara muda):**
   - [config.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/config.py#L64-L65) y [.env.example](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/.env.example#L15-L16): añade `agent_capture_read_timeout_s: float = Field(default=5.0, gt=0, le=60)` y `AGENT_CAPTURE_READ_TIMEOUT_S=5`.
   - [capture.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/capture.py#L62-L106) y [session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/src/sentinel_agent/session.py#L70-L76): `FfmpegCapture` recibe `read_timeout_s` por keyword (5.0 s por defecto) desde `Session`, envuelve `stdout.readexactly` en `asyncio.timeout`, registra `captura_muda camara=%s` y termina el iterador al vencer sin modificar el `argv` de `ffmpeg`.
   - [test_config.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/tests/test_config.py#L212-L217) y [test_session.py](file:///home/cesar/Dev/worktrees/hhs-agentfix/services/agent/tests/test_session.py#L306-L327): prueban valor por defecto, límites (`0` y `61`), cierre con motivo `capture_ended`, terminación de `ffmpeg`, publicación de `ended` y log esperado.

4. **Alcance, commits y verificaciones:**
   - Todos los cambios se limitan a `services/agent`, con un commit por tarea en español y sin atribución a IA en [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-agentfix-9b19b0d35d9f/agentfix/log.txt).
   - No se introducen secretos, vectores de inyección, SSRF ni regresiones de seguridad.
   - Las ejecuciones rojo/verde por tarea y la suite final en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-agentfix/.superpowers/minimax/agentfix/verificacion.txt) coinciden con los comandos del plan (218 tests pasando, `ruff check`, `ruff format --check`, `mypy src`, `red-team-fuzzer` con 0 hallazgos ALTO/MEDIO y `universal-pattern-detector` con 0 ALTO/MEDIO).

VEREDICTO: APROBADO
