Los dos ítems de la revisión 1 están corregidos. Esta ronda no deja cambios pendientes.

1. **Hora del último envío de alerta (ítem 1 de la ronda 1): corregido.**
   - `app/main.py:78` crea la variable `_last_alert_sent_epoch`. Se llena con `time.time()` en `app/main.py:302` cuando se dispara una alerta, y `app/main.py:307` la publica en `alerts.last_sent_ts`.
   - `AlertState` sigue con `time.monotonic` para el cooldown y guarda ese instante aparte, en `last_sent_monotonic` (`app/alerts.py:52`, 67 y 72).
   - El test nuevo `tests/test_main.py:64-87` pide dos cosas: que el valor sea mayor que 1 000 000 000 y que caiga entre las dos lecturas de `time.time()` tomadas antes y después. El simulador del test devuelve 1000.0 como hora monotónica, así que el test detecta la regresión.
   - En `verificacion.txt:897-925` este test aparece primero en rojo (`1000.0 > 1000000000`) y después en verde.

2. **Estado en texto en cada núcleo (ítem 2 de la ronda 1): corregido.**
   - `app/templates/dashboard.html:351` añade a cada celda de la grilla de núcleos un `<span class="estado-nucleo">` con `ESTADOS[nivelDe(c.level)]`. Se inserta con `textContent` por medio de `nodo()`, no con `innerHTML`.
   - El test `tests/test_main.py:90-97` comprueba que el texto salga del nivel del propio núcleo. Aparece en rojo y luego en verde.
   - Según la salida del navegador (`verificacion.txt:1134-1139`), las celdas muestran «CRÍTICA» y «OK», y el último envío aparece como una hora real («08:11:44»), no como una fecha de 1970.

3. **Verificaciones del plan.** Las contrasté con el diff y cuadran:
   - Suite completa: 20 passed. El plan esperaba 18; los 2 de más son los tests de esta corrección.
   - El grep de recursos externos y de `innerHTML` sale limpio.
   - La IP de Tailscale se detecta, `compose-ok`, los tres servicios en `running` y el puerto escucha solo en `100.88.136.51:8095`.
   - Desde loopback responde `000`, sin la cabecera responde `403`, `metrics-ok` pasa y los logs tienen 0 coincidencias de token o traceback.
   - `red-team-fuzzer`: 0 hallazgos altos y 0 medios. `universal-pattern-detector`: solo 4 bajos de estilo.

No hay cambios fuera de alcance ni secretos en el código. El directorio `.superpowers/minimax/monitor-aislamiento/`, sin seguimiento en git, no es parte de este plan ni de su diff.

VEREDICTO: APROBADO
