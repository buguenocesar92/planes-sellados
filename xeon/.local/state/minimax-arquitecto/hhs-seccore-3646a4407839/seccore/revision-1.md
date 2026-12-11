Revisé el plan, el diff completo, `log.txt` y `verificacion.txt`, más el `bus.py` actual. No encontré nada que haya que corregir.

**Tarea 1: el log ya no se puede falsificar con la ruta** (`services/core/src/sentinel_core/middleware.py:43-73,137`)
- `_ruta_para_log` escapa todo carácter de categoría Unicode `C` con `\xNN`/`\uNNNN` y corta a 512 caracteres agregando `…`, así que el resultado mide como máximo 513. El escape nunca se parte al cortar. La línea de log conserva su formato.
- MiniMax se apartó en un punto, y está justificado. El plan nombra U+2028 dentro de los caracteres a escapar y su test lo exige, pero U+2028 es categoría `Zl`, no `C`. Por eso MiniMax agregó U+2028 y U+2029 aparte (`middleware.py:19`). Coincide con lo que el plan pide y lo dejó documentado en `reporte.md`.
- Los tests (`tests/test_correccion.py:253-276`) son los del plan, con todas sus aserciones. El que comprueba `"\\x0a" in m` confirma que la ruta llega decodificada al middleware, o sea que el test reproduce el ataque de verdad.
- Rojo: exit 2 por `ImportError` (el rojo solo prueba que la función no existía; MiniMax dice que además revirtió el fix y vio fallar el test, cosa que no está en `verificacion.txt`). Verde: exit 0 con 474 tests, ruff, format y mypy.

**Tarea 2: sesión MQTT persistente** (`services/core/src/sentinel_core/bus.py:158`)
- Ahora se pasa `clean_session=False` y se mantiene `identifier="sentinel-core"`.
- El cambio es coherente con el resto del archivo: las suscripciones usan `QOS = 1` (`bus.py:116`), así que el broker sí guarda los mensajes mientras core reconecta. No se fija MQTT v5, que con `clean_session` daría error.
- El test (`tests/test_bus.py:199-223`) es el del plan, con el bus real construido desde `settings`. Rojo: exit 1 con `KeyError: 'clean_session'`. Verde: exit 0 con 475 tests.

**Verificación final:** los tres comandos del plan están en `verificacion.txt` con exit 0, y su salida concuerda con el diff.
- `pytest`, `ruff check` y `mypy` pasan con 475 tests.
- `red-team-fuzzer`: 0 hallazgos ALTO y 0 MEDIO.
- `universal-pattern-detector`: un solo hallazgo BAJO, en `MqttBus.__init__`. Ya estaba antes de esta rama y no está dentro de lo que pide el plan.

**Seguridad y alcance:**
- No veo inyección, IDOR ni SSRF.
- No hay secretos en el código: el test lee las credenciales MQTT del fixture `settings` y no trae valores escritos a mano.
- No se tocó nada fuera de `services/core` aparte de los artefactos en `.superpowers/minimax/seccore/`. Tampoco cambió el formato del log.

VEREDICTO: APROBADO
