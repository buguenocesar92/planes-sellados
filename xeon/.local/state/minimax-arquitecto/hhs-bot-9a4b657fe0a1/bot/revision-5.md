**Revisión del carril `bot`, ronda 5: aprobado.** Revisé todo el diff desde `87b36c2`, no solo el último commit.

**Los dos ítems de la revisión anterior quedaron corregidos:**
- **Aviso de clip fallido** (`services/bot/src/sentinel_bot/alerts.py:198-202`): ahora el aviso llega solo al chat donde falló `send_video`. Lo prueban `test_el_aviso_del_clip_fallido_va_solo_al_chat_que_fallo` y `test_si_el_clip_falla_en_los_dos_chats_cada_uno_recibe_un_aviso`. El primero usa `FallaVideoEnChat`, que hace fallar un solo chat. Antes de la corrección fallaban de verdad: daban `[1001, 1002]` y `[1001, 1002, 1001, 1002]`, como se ve en `verificacion.txt:757` y `:788`.
- **Respuesta JSON que no es un objeto** (`services/bot/src/sentinel_bot/clients.py:108-109`): ahora es `UpstreamError`, y la pulsación recibe su única respuesta con `show_alert`. Antes de la corrección, los tres tests de regresión fallaban con `AttributeError` o `TypeError` y la pulsación quedaba sin respuesta.

**El resto cumple el plan:**
- **Alcance:** 7 commits en español, sin atribución a IA, y solo bajo `services/bot/`. `archivos.txt` también lista `.gitignore`, `README.md` y `docs/`, pero el diff no los toca. La verificación de `git status` fuera de `services/bot` sale 0.
- **Tests:** el último commit solo agrega `test_regresiones.py`. No modificó los tests del plan ni `fakes.py`, que el plan declara definitivo.
- **Autorización:** la guardia corre en el grupo -1 y corta con `ApplicationHandlerStop`. Cada pulsación se vuelve a validar contra `GET /api/state`, incluido el tipo de relé.
- **Validación de `callback_data`:** se decodifica de forma estricta, máximo 64 bytes, solo ASCII y con el `alert_id` en base64url canónico.
- **SSRF:** las URL salen de hosts fijos y los ids pasan por `fullmatch` antes de cualquier petición. El cliente no usa proxies del entorno (`trust_env=False`) ni sigue redirecciones. Los enlaces en vivo se aceptan solo con el prefijo `https://{pwa_host}/live/`, y a Frigate no se le manda el token interno.
- **Secretos:** van en `SecretStr` con `hide_input_in_errors`, sin leer ningún `.env`, y los logs registran solo el tipo de error, el topic y el tamaño. `.env.example` trae solo valores inertes.
- **Minimización y transcripciones:** ningún texto va con `parse_mode`. En modo «En Casa» el clip no sale de la casa, y las transcripciones no se guardan en disco.
- **Piso de audio:** se suelta siempre en el `finally`, y si el `acquire` falla no se llama a voice.
- **Runtime:** la concurrencia está acotada, MQTT reconecta solo y el latido de salud solo se refresca con el broker conectado y el polling de Telegram activo. El Dockerfile fija versiones, corre como uid 10001 y no expone puertos.

**Verificación final según `verificacion.txt`:** 207 tests pasan. Son los 202 que pide el plan más los 5 de regresión; la diferencia está justificada. `ruff`, `ruff format` y `mypy` salen limpios. La imagen Docker se construye, corre como 10001 en modo `--read-only` y sin privilegios. `red-team-fuzzer` y `universal-pattern-detector` dan 0 hallazgos altos y 0 medios, también en la pasada completa desde `87b36c2`. Los 6 hallazgos «BAJO» son olores de tamaño en `bot.py` y `contracts.py`, no defectos.

**Detalle menor que no bloquea:** al descartar una alerta, `alerts.py:208` quita el teclado con `InlineKeyboardMarkup([])` y el plan decía `reply_markup=None`. El efecto es el mismo y los tests del plan pasan.

VEREDICTO: APROBADO
