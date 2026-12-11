Revisé las tres tareas contra el plan y no lo apruebo: la Tarea 3 deja pasar hosts externos. Las Tareas 1 y 2 cumplen el plan y sus tests prueban de verdad el comportamiento pedido.

**Tarea 1 (aviso obligatorio): bien.**
- `_announce` está en `session.py:174-188` y no tolera fallos. Cualquier `VoiceError` sube a `_run`: si es el 409, la sesión termina con `floor_lost`; si es otro, con `"error"`. En ambos casos termina antes de `_capture.start()`.
- Los dos tests son los que pide el plan. El test existente del 409 no cambió.
- `verificacion.txt` muestra el rojo esperado y luego el verde (183 tests pasan).

**Tarea 2 (estado pendiente al reconectar): bien.**
- Solo se guarda el último mensaje de `TOPIC_STATUS`; las transcripciones se siguen descartando.
- Al reconectar, el pendiente se publica en `mqtt.py:58`, después de suscribirse. Si sale bien, se borra (`pop`).
- El test sí prueba el caso: solo pasa si el estado guardado antes de conectar se republica, y comprueba que la transcripción no salió.

**Verificaciones:** MiniMax usó `mypy --strict src` en vez del `mypy` del plan. Lo justificó: `mypy` sin destino se cae, y el plan permite usar el comando del CI. El fuzzer no encontró nada; el detector de patrones solo dio 2 avisos BAJO sobre código anterior a este cambio.

## CAMBIOS

1. **`services/agent/src/sentinel_agent/config.py:36`**: la validación que impide un LLM externo se puede saltar. La condición `"." not in host` acepta como «servicio de la red» cualquier host sin punto, y eso incluye:
   - **IPv6 pública:** con `http://[2001:4860:4860::8888]:8000` el host queda en `2001:4860:4860::8888`, que no tiene punto, así que se acepta sin llegar a `ip_address`.
   - **IPv4 en decimal o hexadecimal:** `http://134744072:8000` o `http://0x08080808`. `getaddrinfo` (que usa httpx) los traduce a 8.8.8.8.

   Así las transcripciones pueden salir del equipo, que es justo lo que la tarea debía impedir.

   **Corrección exacta:** reordenar `_host_interno` así:
   - Primero intentar `ipaddress.ip_address(host)`. Si es una IP válida, devolver `address.is_private or address.is_loopback`.
   - Solo si no es una IP, aceptar `host.endswith(".internal")` o un nombre de servicio de una sola etiqueta que empiece con letra: `re.fullmatch(r"[a-z][a-z0-9-]*", host.lower())`. Eso deja fuera las formas numéricas o hexadecimales como `134744072` y `0x08080808`.
   - Todo lo demás se rechaza.

   **Tests a agregar** en `tests/test_config.py`, en el parametrize de `test_llm_externo_se_rechaza`:
   - `"http://[2001:4860:4860::8888]:8000"`
   - `"http://134744072:8000"`
   - `"http://0x08080808:8000"`

   En `test_llm_interno_se_acepta` agregar `"http://[::1]:11434"`.

   Después hay que volver a correr el rojo y el verde de la Tarea 3 con `verificar.sh`.

VEREDICTO: CAMBIOS
