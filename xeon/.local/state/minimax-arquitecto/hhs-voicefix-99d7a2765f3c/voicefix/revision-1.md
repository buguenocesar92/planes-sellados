Revisión completada contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-voicefix-99d7a2765f3c/voicefix/plan.md), [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/hhs-voicefix-99d7a2765f3c/voicefix/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-voicefix-99d7a2765f3c/voicefix/log.txt) y [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-voicefix/.superpowers/minimax/voicefix/verificacion.txt).

### Resumen de verificación

- **Tarea 1 (caché sin candado y cupo por cámara y titular):**
  - `SynthCache.lookup` implementado en [cache.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/cache.py#L49-L62) y reutilizado desde `get_or_synthesize`.
  - `VoiceService._synthesize` consulta `self._cache.lookup` fuera de `_synth_lock` y solo toma el candado en cache miss ([service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/service.py#L100-L107)).
  - `speak` usa la clave `f"{camera}:{holder}"` en `self._limiter.allow(...)` manteniendo el orden de validaciones ([service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/service.py#L151-L153)).
  - Tests en [test_service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_service.py#L302-L329) prueban el comportamiento real con `SlowEngine(2.0)` y cupos independientes.

- **Tarea 2 (reintentos de corte en barge-in):**
  - `STOP_ATTEMPTS = 3` y `STOP_RETRY_PAUSE_S = 0.02` definidos como `Final`; `_stop_sink` reintenta hasta 3 veces, loguea `warning` en fallos intermedios y `error("no se pudo cortar")` al agotar intentos sin propagar `PlaybackError`, y se usa tanto en `speak` como en `on_floor` ([service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/service.py#L22-L23), [service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/service.py#L162), [service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/service.py#L189-L216)).
  - Tests en [test_service.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_service.py#L332-L352) verifican 2 y 3 intentos respectivamente.

- **Tarea 3 (vencimiento de audio de texto libre):**
  - `Settings.voice_free_ttl_s` con `default=900.0, ge=10, le=86400` ([config.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/config.py#L40)) y documentado en [services/voice/.env.example](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/.env.example#L24-L25). [deploy/.env.example](file:///home/cesar/Dev/worktrees/hhs-voicefix/deploy/.env.example) no lista variables `VOICE_*`, por lo que correctamente no se modificó.
  - `SynthCache` acepta `free_ttl_s` y `clock` por keyword, `sweep_free()` borra `free/*.wav` y `free/*.tmp` vencidos, `lookup` elimina y devuelve `None` si venció en `free`, `get_or_synthesize` barre al escribir en `free` y `_evict_free` tolera `OSError` concurrentes ([cache.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/cache.py#L28-L127)).
  - `run_free_sweeper` y `build_app` en [main.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/main.py#L26-L101) ejecutan el barrido al arrancar y cada 60 s vía `asyncio.to_thread`, registrando solo `type(exc).__name__` ante fallos y cancelando la tarea al cerrar.
  - Tests en [test_cache.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_cache.py#L80-L175), [test_config.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_config.py#L91-L101) y [test_main.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_main.py#L153-L197) cubren TTL, no-vencimiento de frases, límites de configuración, arranque y no filtración de rutas en logs.

- **Tarea 4 (invalidación por cambio de checkpoint XTTS):**
  - `model_fingerprint(models_dir)` calcula `sha256` sobre `name\0st_size\0st_mtime_ns` en el orden de `REQUIRED_MODEL_FILES` sin leer el archivo del modelo; `XttsEngine` incorpora `self._model_fp = model_fingerprint(models_dir)[:16]` en `engine_id` y en la clave de `store.load_or_compute` ([xtts.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/xtts.py#L16-L75)).
  - Tests en [test_xtts.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/tests/test_xtts.py#L118-L185) verifican el cambio de `engine_id`, recálculo y limpieza de latentes antiguos en [voiceprint.py](file:///home/cesar/Dev/worktrees/hhs-voicefix/services/voice/src/sentinel_voice/voiceprint.py#L53-L67), y sensibilidad a cada uno de los tres archivos requeridos.

- **Alcance, seguridad y verificaciones:**
  - Sin cambios fuera de alcance; commits atómicos por tarea en [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-voicefix-99d7a2765f3c/voicefix/log.txt).
  - Sin hallazgos de inyección, IDOR, SSRF ni secretos expuestos.
  - [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-voicefix/.superpowers/minimax/voicefix/verificacion.txt) reporta verde final con `204 passed`, `ruff check`, `ruff format --check`, `mypy src` sin errores, `0 ALTO / 0 MEDIO` en `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`.

VEREDICTO: APROBADO
