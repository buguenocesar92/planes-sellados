Revisé el diff completo desde `feffa42` contra el plan y no encontré nada que bloquee. Las tres tareas cumplen su contrato, los tests de aceptación obligatorios están (con aserciones de más) y `verificacion.txt` coincide con el diff. La revisión anterior no dejó ítems pendientes.

**Tarea 1 (si la captura o el VAD fallan, la sesión termina al tiro)**
- `session.py:150-159`: `_pump` atrapa `Exception` y no `BaseException`. Registra en el log solo el tipo de error, marca `_pump_failed` y ofrece `None` a la cola, así la conversación termina.
- `session.py:110`: con la bomba caída, el motivo es `"error"`.
- `session.py:124`: el `finally` ignora `CancelledError` y `Exception`, así que el cierre de ffmpeg, el aviso `ended` y `on_end` corren siempre.
- `test_session.py:326-347`: inyecta `BoomVad` por el `vad=` de `_Harness`, que no rompe los tests que ya existían. Prueba que el motivo es `error`, que ffmpeg queda muerto, que el último estado es `ended` con motivo `error`, y que el mensaje `onnx` no llega al log.
- Rojo real: antes del arreglo, la excepción `RuntimeError` se relanzaba y nunca llegaba un `ended`.

**Tarea 2 (un `ended` pendiente por cámara)**
- `mqtt.py:30-37`: la clave del pendiente es la cámara del payload. Si el payload no es JSON, no es un diccionario o no trae `camera` como texto, la clave vuelve a ser el tema, como hoy.
- `mqtt.py:100-101`: un envío exitoso borra solo la clave de esa cámara, y solo para el tema de estado.
- `mqtt.py:117-118`: al reconectar, todo lo pendiente se republica en el tema de estado. Las transcripciones siguen sin reintentarse.
- `session.py:136-141`: el payload real de `ended` sí trae `camera`, así que la clave por cámara funciona en producción.
- Los tests cubren el plan, el borrado selectivo y el caso de payload inválido. Los tres fallaron en rojo.

**Tarea 3 (una cámara muda termina la sesión)**
- `config.py:65` agrega la variable con `Field(default=5.0, gt=0, le=60)`, y `.env.example:15-16` la documenta.
- `FfmpegCapture` recibe `read_timeout_s` como argumento por nombre. Cada lectura va dentro de `asyncio.timeout` y, si vence, registra `captura_muda` y termina como fin de stream. El argv de ffmpeg no cambió.
- `session.py:75` pasa el plazo al construir la captura.
- Rojo real: antes del arreglo, la sesión solo terminó en el teardown del test, con motivo `stopped`.

**Verificaciones, alcance y seguridad**
- La salida que registró MiniMax muestra todos los comandos del plan con el resultado esperado: rojo y verde por tarea, y en el final 218 tests pasando, `ruff check`, `ruff format --check`, `mypy src` limpios, y `red-team-fuzzer` y `universal-pattern-detector` con 0 hallazgos ALTO o MEDIO. No los corrí yo.
  - Los dos hallazgos BAJO del detector (acoplamiento alto y lista larga de parámetros en `Session`) son de diseño y el plan los dejó fuera.
- No hay cambios fuera de alcance: todo queda dentro de `services/agent`, con tres commits en español y sin atribución a IA.
- No hay secretos nuevos: el valor de `GO2RTC_RTSP_PASSWORD` en `.env.example` es un marcador que ya estaba. Tampoco hay inyección ni SSRF, y los logs llevan solo el tipo de error.

Dejo una observación que no bloquea y ya existía antes: si llega un estado nuevo de una cámara mientras se republica el anterior, el borrado tras el envío exitoso puede descartar el nuevo. Pasaba igual con la clave por tema y está fuera de alcance.

VEREDICTO: APROBADO
