**Revisión ronda 2 del carril `bot`: hacen falta cambios**

Revisé el diff completo desde 87b36c2 contra el plan sellado: los 13 módulos de `src/sentinel_bot`, `Dockerfile`, `.dockerignore`, `.env.example` y `pyproject.toml`. De los tests contrasté `fakes.py` línea por línea; los conteos de `verificacion.txt` cuadran con lo esperado por el plan.

**Lo que está bien**
- **Alcance:** el diff solo toca `services/bot/`. Los commits no llevan atribución a IA.
- **Configuración y contratos:** `config.py`, `contracts.py`, `logging_setup.py`, `Dockerfile` y `.dockerignore` coinciden con el plan.
- **Guardia de chat:** va en el grupo -1 y corta con `ApplicationHandlerStop` sin responder nada.
- **Callbacks:** `callback_data` se decodifica de forma canónica (rechaza control y no ASCII) y se re-valida contra `GET /api/state`.
- **Seguridad de red:** los hosts son fijos y los ids pasan `fullmatch` antes de salir a la red. Frigate no recibe el token interno. No se envía `parse_mode`. Los enlaces en vivo viajan solo en el botón URL.
- **Secretos y logs:** el token interno no sale en errores de validación y `httpx`, `httpcore` y `telegram` quedan en WARNING. Los logs no guardan transcripciones ni payloads.
- **Verificaciones:** el rojo de cada tarea falló como esperaba el plan. Los verdes dieron 65, 97, 130, 147, 193 y 202 tests, igual que lo previsto. Pasan `ruff`, `ruff format` y `mypy`; la imagen corre como uid 10001 en `--read-only`; `red-team-fuzzer` y `universal-pattern-detector` sobre los 31 archivos desde 87b36c2 no dan nada alto ni medio. `git status` está limpio fuera del carril.

**Problemas (ninguno estaba en la revisión anterior)**

1. **`services/bot/src/sentinel_bot/alerts.py:188-199`: el aviso de clip fallido va a los chats equivocados.** Si `send_video` falla para un chat, el `except TelegramError` llama a `self._avisar(...)`, que escribe a *todos* los chats autorizados.
   - **Ejemplo:** con los chats 1001 y 1002, si el envío falla solo en 1002, el chat 1001 recibe el clip y además «No se pudo enviar el clip de la alerta.». Si fallan ambos, cada chat recibe el aviso dos veces.
   - **Corrección:** avisar solo al chat que falló. Dentro del `except TelegramError:` registrar solo el tipo y luego:
     `with contextlib.suppress(TelegramError): await self._bot.send_message(chat_id=chat_id, text="No se pudo enviar el clip de la alerta.")`
     También sirve darle a `_avisar` un parámetro `chats: list[int] | None = None`.
   - **Test:** crear un archivo nuevo, `tests/test_regresiones.py`, para no tocar los tests del plan. Una subclase de `FakeTelegram` hace fallar `sendVideo` solo para `chat_id == 1002`. El test comprueba que 1001 recibe el video y ningún `sendMessage` de aviso, y que 1002 recibe exactamente un aviso.

2. **`services/bot/src/sentinel_bot/clients.py:102-106`: un JSON válido que no es objeto revienta el callback.** `_request` anota `data: dict[str, Any]` pero no lo comprueba.
   - **Ejemplo 1:** si core responde con una lista (`[]`) a `POST /api/live-links`, `live_link` lanza `AttributeError` en `data.get("url")`.
   - **Ejemplo 2:** si core responde con una cadena a la acción de una alerta, `"live_url" not in data` pasa a ser una búsqueda dentro del texto, y `data["live_url"]` lanza `TypeError`.
   - **Consecuencia:** como no es `UpstreamError`, `handle_callback` no la captura y la pulsación queda sin `query.answer(...)`. El plan exige `UpstreamError` para un cuerpo que no valida y exactamente un `answer` en cada caso.
   - **Corrección:** justo después de `json.loads`, añadir `if not isinstance(data, dict): raise UpstreamError(self.service, response.status_code)`.
   - **Test:** en el mismo archivo nuevo, comprobar que `live_link("porton")` con respuesta `json=[]` y `alert_action(ALERT_ID, "takeover")` con respuesta `json="live_url"` lanzan `UpstreamError`.

VEREDICTO: CAMBIOS
