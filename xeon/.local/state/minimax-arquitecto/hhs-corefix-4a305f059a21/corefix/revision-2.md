No encontré nada que corregir. La revisión anterior no dejó ítems pendientes, así que no hay nada [REPETIDO]. Revisé el diff completo desde `e743250` contra el plan y contrasté `verificacion.txt` con el código y los tests.

**Tarea 1: las alertas se borran a los 7 días**
- `config.py:61` define `alert_retention_s` con default 604800, mínimo 3600 y máximo 7776000, como pide el plan.
- `store.py:28` agrega el índice `alerts_created_ts`. `store.py:164-166` borra con un `DELETE` parametrizado y devuelve cuántas filas borró.
- `core.py:181-193` purga en el primer `tick` y después como mucho cada 300 s, guardando el último instante en memoria. El log solo lleva la cantidad.
- El test de los 5 minutos prueba de verdad el intervalo: a los 299 s la alerta sigue y a los 300 s se borra. Otro test comprueba que el `alert_id` no sale en el log.
- Se actualizaron `.env.example` y `contratos.md`.

**Tarea 2: un botón de una alerta vieja no hace nada**
- `actions.py:78-80` revisa la antigüedad antes de tocar piso, bus, voz o relés, para `bot`, `phrase`, `takeover` y `relay`. `dismiss` sale antes, en `:74`.
- La hora sale de `Core.clock`, el mismo reloj que usa `Core.ahora()` (`core.py:96`, `:118`).
- `api.py` devuelve 410 antes de `registrar`, así que la acción rechazada no se audita, y hay un test que lo comprueba.
- El bot trataba el 404 de esa ruta por separado, así que tocarlo estaba permitido por el plan. El 410 se maneja en `bot.py:179` y tiene su test.
- Los tests revisan el borde exacto (1800 s todavía funciona, 1801 s no) y la ausencia de efectos: nada en `CONTROL`, `FLOOR` ni `UPDATE`, y `upstream.requests` vacío.

**Tarea 3: el estado se guarda antes de avisar**
- `_marcar` (`actions.py:180`) guarda primero. Un `BusUnavailable` del `update` queda como el warning pedido y la acción responde 200.
- `_takeover` (`:147-153`) entrega el enlace aunque falle el `update`, y sigue soltando el piso si falla el guardado. Lo cubre el test nuevo con `sqlite3.OperationalError` en `test_correccion.py`.
- `_bot` y `_arrancar_agente` no cambiaron.
- Los tests que fijaban el orden viejo estaban en `test_correccion.py`, no en `test_actions.py`. Se invirtieron sin debilitarlos: ahora exigen 200, `dismissed`/`handled`, el `live_url` y que el único piso publicado sea `["owner"]`.
- El test espía de `bus.publish` prueba el orden real: cuando sale el `update`, el estado ya está guardado.

**Verificaciones (`verificacion.txt`)**
- Las tres tareas tienen su rojo con fallos que coinciden con lo que faltaba implementar.
- La primera pasada verde de la tarea 3 falló por ruff I001 (orden de imports). El diff actual tiene el import en su lugar y la re-ejecución salió con código 0.
- La verificación final cubre todos los comandos del plan, con código 0: core con 544 tests, ruff y mypy; bot con 248 tests; `red-team-fuzzer` sin hallazgos y `universal-pattern-detector` con 0 altos y 0 medios (solo 12 bajos de tamaño y acoplamiento).

**Seguridad y alcance**
- Las consultas SQL van parametrizadas.
- No hay inyección, IDOR ni SSRF nuevos, y no hay secretos en el código.
- La guarda de antigüedad la calcula el servidor con su propio reloj.
- No se tocaron `floor.py`, voice, agent, web ni deploy.

VEREDICTO: APROBADO
