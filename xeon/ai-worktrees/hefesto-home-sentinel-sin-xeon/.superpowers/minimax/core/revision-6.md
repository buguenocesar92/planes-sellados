## Revisión ronda 6: carril `core` (`services/core`) contra el plan sellado

Encontré un defecto nuevo y grave que ninguna revisión anterior detectó: en producción el núcleo nunca recibiría los eventos de Frigate, así que nunca crearía alertas. Lo confirmé contra el código de aiomqtt 2.5.1 que resolvió `uv`, en la caché local. Ningún subagente tuvo shell, así que no corrí comandos. La identidad byte a byte de los tests con el plan la tomo de la revisión 5: desde entonces solo cambió `test_correccion.py`.

**Lo que se mantiene en orden:**
- **Alcance:** según `log.txt` y el estado de git, los cambios están solo en `services/core/` y `.superpowers/minimax/core/`. No hay atribución a IA en los commits.
- **Verificación:** `verificacion.txt` registra 360 tests en verde (los 351 del plan más 9 de corrección). También registra ruff, mypy, los dos escáneres sin hallazgos altos ni medios, y la imagen Docker corriendo con el usuario 10001.
- **Seguridad:**
  - El SQL siempre usa parámetros.
  - El proxy WebRTC tiene destino fijo, sin SSRF.
  - El sitio estático no sale de su directorio.
  - Firmas con HMAC separadas por propósito y comparadas en tiempo constante.
  - El token del enlace no aparece en los logs.
  - No hay secretos en el código ni en `.env.example`.
- **Revisión 5:** sus correcciones (`state: null` → 422 y `Content-Length` no decimal → 413) siguen en el código.

## CAMBIOS

1. **`services/core/src/sentinel_core/bus.py:122` (y `_entregar`, `bus.py:133-134`): con aiomqtt real no se entrega ningún mensaje.**
   - **Qué está mal:** en aiomqtt 2.5.1, `Message.__init__` convierte siempre el tema con `self.topic = Topic(topic)`. `Topic` es un `@dataclasses.dataclass(frozen=True)` (`aiomqtt/topic.py:58`), no un `str`. Entonces `self._manejadores.get(topic)` busca un `Topic("frigate/events")` en un diccionario con claves `str`: el hash y la igualdad no coinciden, devuelve `None` y el mensaje se descarta sin error.
   - **Consecuencia:** en producción `frigate/events` nunca llega a `MotorAlertas.manejar` y no se crea ninguna alerta. No se incumple solo un criterio: el núcleo pierde su función central.
   - **Por qué los tests no lo detectan:** el doble de `test_bus.py` usa `SimpleNamespace(topic="frigate/events")` con un `str`.
   - **Corrección esperada:**
     - En `run()`, cambiar a `await self._entregar(str(mensaje.topic), mensaje.payload)`. `str(Topic)` devuelve `.value`, y con un `str` no cambia nada.
     - Tipar `_entregar(self, topic: str, ...)`.
   - **Test nuevo:** va en `tests/test_correccion.py`, sin tocar los tests del plan.
     - Crear un `ClienteFalso` de `test_bus.py` cuyos mensajes traigan `SimpleNamespace(topic=aiomqtt.Topic("frigate/events"), payload=b'{"type":"new"}')`.
     - Comprobar que el manejador suscrito a `"frigate/events"` recibe exactamente `[b'{"type":"new"}']`.
     - Registrar el rojo antes del arreglo con `verificar.sh core final --rojo`.

2. **`services/core/src/sentinel_core/app.py:74`: el middleware de seguridad no es el más externo, como exige el plan.**
   - **Qué está mal:** `app.add_middleware(MiddlewareSeguro)` lo deja dentro de `ServerErrorMiddleware` de Starlette. Toda excepción no capturada produce un 500 de `ServerErrorMiddleware` sin `Content-Security-Policy`, `nosniff`, `X-Frame-Options` ni `Cache-Control: no-store`.
   - **Qué pide el plan:** «el más externo de la app» y las cabeceras «en toda respuesta». El propio `test_correccion.py:120` reconoce que existe ese «500 sin cabeceras».
   - **Gravedad:** baja (el cuerpo es un texto fijo), pero es un incumplimiento literal.
   - **Corrección esperada:**
     - Quitar `add_middleware`.
     - En `create_app`, envolver la pila completa:
       ```python
       construir = app.build_middleware_stack
       app.build_middleware_stack = lambda: MiddlewareSeguro(construir())  # type: ignore[method-assign]
       ```
       También sirve un equivalente tipado.
   - **Test nuevo en `test_correccion.py`:**
     - Registrar en una app de prueba una ruta GET que levante `RuntimeError`.
     - Pedirla con `httpx.ASGITransport(app=app, raise_app_exceptions=False)`.
     - Comprobar `status_code == 500`, la cabecera `content-security-policy` igual a la CSP del plan, `x-content-type-options == "nosniff"` y `cache-control == "no-store"`.

3. **Evidencia:** después de corregir, volver a correr la verificación final del plan con `verificar.sh core final`.
   - Pytest, ruff, `ruff format --check`, mypy, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
   - Esperado: `362 passed` y salida 0 en todos.

VEREDICTO: CAMBIOS
