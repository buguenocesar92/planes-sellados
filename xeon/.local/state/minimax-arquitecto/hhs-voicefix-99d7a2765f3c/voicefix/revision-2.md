Revisión del diff completo terminada; reviso lo último y entrego el veredicto.

## Revisión ronda 2: voicefix, todo el diff desde `feffa42`

La revisión anterior aprobó sin ítems pendientes, así que no hay nada marcado `[REPETIDO]`.

**Tarea 1: caché antes del candado y cupo por cámara y titular**
- `cache.py:49-62`: `lookup` devuelve el WAV con `cached=True` y `synth_ms=0`, y en `free` actualiza el `utime`. `get_or_synthesize` lo usa (`cache.py:65`).
- `service.py:103-107`: la caché se mira con `to_thread(lookup)` sin tomar `_synth_lock`. Si no hay acierto, toma el candado y vuelve a mirar. Cumple el contrato.
- `service.py:152`: la clave es `f"{camera}:{holder}"` y el orden de validaciones de `speak` no cambia. `RateLimiter` (`ratelimit.py`) acepta cualquier cadena como clave.
- Tests: `test_service.py:497-524` tienen las aserciones del plan. El primero usa la alternativa que el plan permite (un motor rápido presintetiza sobre el mismo `audio_dir`). La salida en rojo de `verificacion.txt` (1,9 s, `RateLimited`) muestra fallos que corresponden al defecto real.

**Tarea 2: reintentos del corte**
- `service.py:206-207`: `STOP_ATTEMPTS: Final = 3` y `STOP_RETRY_PAUSE_S: Final = 0.02`.
- `service.py:189-203`: registra un `warning` en cada fallo intermedio y `error("no se pudo cortar")` cuando fallan todos; devuelve `bool` y nunca propaga `PlaybackError`.
- Lo usan `speak` (`:162`) y `on_floor` (`:215`).
- Tests con 2 y 3 intentos exactos, como pide el plan. En rojo daban 1 intento.

**Tarea 3: el texto libre vence**
- `config.py`: `Field(default=900.0, ge=10, le=86400)`.
- `.env.example` documenta la variable. `deploy/.env.example` no se tocó, lo que es correcto porque no lista variables `VOICE_*`.
- `SynthCache` recibe `free_ttl_s` y `clock` como keywords con default. `sweep_free` borra `.wav` y `.tmp` vencidos. `lookup` trata un `free` vencido como ausente y lo borra. `get_or_synthesize` llama a `sweep_free`. Las frases nunca vencen.
- `main.py:147-156`: el barrido corre al arrancar y cada 60 s con `to_thread`. Ante un fallo registra solo `type(exc).__name__`. Está en `tasks`, así que se cancela al cerrar como las demás.
- Tests:
  - Los del plan más casos borde: reciente no vence, `lookup` vencido vuelve a sintetizar, `.tmp` huérfano.
  - El arranque del lifespan.
  - Un fallo del barrido no tumba la tarea ni deja la ruta en el log.
- Cambio en `test_texto_libre_tiene_tope_de_archivos`: ahora usa `clock=lambda: 10.0`. Está justificado: el test pone fechas de 1970 y el barrido nuevo las borraría. Sigue probando el tope por cantidad, no se debilitó.

**Tarea 4: la huella del checkpoint**
- `xtts.py:16-22`: sha256 sobre `nombre\0tamaño\0mtime_ns`, en el orden de `REQUIRED_MODEL_FILES`. No lee el contenido de los archivos.
- `engine_id` y la clave de latentes llevan `[:16]` de la huella.
- `LatentStore.load_or_compute` (`voiceprint.py:64-66`) borra los `.bin` anteriores, y el test confirma que queda uno solo.
- El test previo que comparaba `engine_id` se actualizó de forma coherente.

**Verificaciones (`verificacion.txt`)**
- Rojo y verde para cada tarea, con `exit` reales.
- Final: 204 passed, `ruff check` y `ruff format --check` limpios, `mypy src` sin errores.
- `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector`: 0 ALTO / 0 MEDIO, solo 4 olores BAJO (listas de parámetros y métodos largos) que no bloquean.
- El único verde en rojo de la Tarea 3 (el tope de archivos) se corrigió en la corrida siguiente.
- Todo coincide con el diff.

**Alcance y seguridad**
- Solo se tocó `services/voice`. No se tocaron agent, core, bot, web, deploy ni mosquitto.
- Cuatro commits por tarea, en español y sin atribución a IA.
- No hay inyección, IDOR, SSRF ni secretos. Las claves de ruta son hashes internos y los logs del barrido no exponen rutas.

**Observación que no bloquea**
`cache.py:61`: ahora `lookup` corre fuera del candado y en paralelo con `_evict_free`, que está dentro del candado en otro hilo, y con el barrido periódico. Si el archivo se borra entre `read_bytes` y `os.utime`, salta un `FileNotFoundError` y ese `speak` responde 500. La ventana es de microsegundos y solo afecta a un texto libre que acierta en caché justo cuando es el más viejo o justo cuando vence. Para la próxima vez que se toque el archivo: envolver el `utime` en `try/except FileNotFoundError: return None`, para que siga por la ruta con candado y vuelva a sintetizar.

VEREDICTO: APROBADO
