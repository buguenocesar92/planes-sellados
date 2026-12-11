Revisado el plan.

**Objeción bloqueante 1**
- **Sección:** Tarea 3 (Bot), `TEXTO_CONFIANZA` y test `test_start_offers_trust_buttons`.
- **Qué está mal:** Tanto la cadena de `TEXTO_CONFIANZA` como el assert del test usan el literal `&lt;b&gt;...&lt;/b&gt;`. Eso es HTML escapado, no etiquetas reales. Si el implementador escribe exactamente lo que dice el plan para que el test pase, el bot mostrará `&lt;b&gt;personal/a&lt;/b&gt;` como texto y no aplicará negrita; si implementa la intención con `<b>`, el test tal como está fallará. Por tanto, el test pasaría con una salida visiblemente rota.
- **Corrección exacta:** `TEXTO_CONFIANZA` debe ser `"🔐 Claude pide confirmar que confías en <b>{label}</b>: sus hooks y servidores MCP se aplican sin preguntar."` con `label` escapado (`html.escape(label)`), y el assert del test debe ser `assert "confías en <b>personal/a</b>" in texto`. Si no se va a usar `parse_mode="HTML"`, quitar `<b>`/`</b>` por completo en lugar de usar `&lt;b&gt;`.

**Sugerencias:**
- Verificar que `_ventana_vigente` actual ya valida el `pid`; si no lo hace, `test_trust_button_stale_pid` exigirá cambios no previstos en Tarea 3.
- Especificar explícitamente dónde se valida el formato de `window_id` (`^@[0-9]+$`) para que `Fleet.trust` pueda propagar `ValueError` y el CLI devuelva `ventana-invalida`.
- Tener en cuenta que entre `pending_trust` y `send-keys` hay una TOCTOU con tmux; la verificación inmediata mitiga el riesgo, pero no lo elimina del todo.

CRITICA: OBJECIONES
