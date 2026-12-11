Revisé el diff completo contra el plan sellado, incluidos los tests nuevos y `verificacion.txt`, y el cambio cumple el plan. No ejecuté nada: tomo la salida de `verificacion.txt` como dato de MiniMax y la contrasté con el diff y los tests.

**Tarea 1 (core):**
- **Módulo nuevo `auditoria.py`:** tiene la expresión regular del plan. Sin cabecera, el actor es `api`; con un valor inválido responde 422. `registrar` escribe el mensaje con el formato exacto del plan y pasa la acción, el actor y el objetivo por `_ruta_para_log`, que escapa los controles y separadores de línea y recorta a 512 caracteres.
- **Rutas `/api/*`:** las seis que cambian algo validan el actor y solo registran cuando la operación terminó bien. `GET /api/state` no registra.
- **Identidad y PWA:** `exigir_identidad` deja el actor como `pwa:<login>` (en minúsculas) o `pwa:enlace`. Las siete rutas que cambian algo en `pwa.py` lo registran.
- **Contrato:** `docs/contracts/contratos.md` documenta la cabecera, su formato y que la confianza está en el Bearer interno, no en la cabecera.
- **Tests:** están los cinco del plan, más tres que no pedía: un 401 sin Bearer en el que la cabecera ni se lee, el relé desde la PWA y la sesión por enlace. El de actor inválido también comprueba que el modo no cambió.

**Tarea 2 (bot):**
- **Cliente de core:** los seis métodos que cambian algo exigen `actor` por nombre y validan el id antes de cualquier validación y de salir a la red. `state()` no manda actor.
- **Llamadores:** `bot.py` y `speech.py` pasan el id del usuario de Telegram que actuó. Sin usuario, un botón responde «Opción no válida» y `/decir` no hace nada.
- **Logs:** el diff no agrega ningún log con el id del usuario.
- **Callers:** según una búsqueda que delegué y no verifiqué línea por línea, no quedan otros fuera de `bot.py` y `speech.py`, y mypy pasa.
- **Tests:** están los del plan, más los de alerta, `/decir`, botón sin usuario y `state` sin actor.

**Verificación:**
- **Rojo de cada tarea:** falló como debía (salida 1).
- **Primer verde de la tarea 2:** falló por una línea de más de 100 caracteres en `test_clients.py`. En el diff ya está corregida y la corrida siguiente salió en 0.
- **Verde final:** core con 496 tests y bot con 245, ambos con ruff y mypy limpios.
- **Escáneres de seguridad:** `red-team-fuzzer` no encontró nada. `universal-pattern-detector` dio cinco avisos bajos de tamaño y complejidad de `bot.py`, ya existentes, y ninguno alto.

**Seguridad:** no veo inyección en los logs, porque todo se escapa y el actor se valida con una expresión anclada. Tampoco hay IDOR ni SSRF nuevos, ni secretos en el código.

**Alcance:** lo único fuera de la lista de archivos del plan es `speech.py`, y era necesario porque `owner_say` tenía que pasar el actor a `acquire_floor`.

VEREDICTO: APROBADO
