Revisión de la ronda 3 (incremental desde `5cc069e022028498639c7fc7880cf7299ad45ac0`) sobre [diff-incremental.patch](file:///home/cesar/.local/state/minimax-arquitecto/hhs-bot-9a4b657fe0a1/bot/diff-incremental.patch) y los ítems de [revision-2.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-bot-9a4b657fe0a1/bot/revision-2.md):

1. **Aviso de clip fallido solo al chat afectado** ([alerts.py](file:///home/cesar/Dev/worktrees/hhs-bot/services/bot/src/sentinel_bot/alerts.py#L198-L227)):
   - Corregido: `_avisar` acepta `chats: list[int] | None = None` y en el `except TelegramError` de `send_video` se llama `await self._avisar("No se pudo enviar el clip de la alerta.", [chat_id])`, registrando solo el aviso sin payloads ni secretos.
   - Cubierto en [test_regresiones.py](file:///home/cesar/Dev/worktrees/hhs-bot/services/bot/tests/test_regresiones.py#L87-L132) (`test_el_aviso_del_clip_fallido_va_solo_al_chat_que_fallo` y `test_si_el_clip_falla_en_los_dos_chats_cada_uno_recibe_un_aviso`).

2. **Cuerpo JSON válido no-objeto como `UpstreamError`** ([clients.py](file:///home/cesar/Dev/worktrees/hhs-bot/services/bot/src/sentinel_bot/clients.py#L102-L110)):
   - Corregido: `_ServiceClient._request` valida `if not isinstance(data, dict): raise UpstreamError(self.service, response.status_code)` inmediatamente después de `json.loads`. Con ello `live_link`, `alert_action` y `handle_callback` responden con un único `query.answer(..., show_alert=True)`.
   - Cubierto en [test_regresiones.py](file:///home/cesar/Dev/worktrees/hhs-bot/services/bot/tests/test_regresiones.py#L137-L170) (`test_un_live_links_que_no_es_objeto_es_error_del_upstream`, `test_una_accion_de_alerta_que_no_es_objeto_es_error_del_upstream` y `test_un_cuerpo_que_no_es_objeto_no_deja_la_pulsacion_sin_responder`).

3. **Alcance y verificaciones**:
   - El commit `31cfd730f0660b2a141fcd04c502a26b0b677d60` en [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/hhs-bot-9a4b657fe0a1/bot/log.txt) solo modifica `services/bot/src/sentinel_bot/alerts.py`, `services/bot/src/sentinel_bot/clients.py` y añade `services/bot/tests/test_regresiones.py`, sin editar los tests del [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-bot-9a4b657fe0a1/bot/plan.md) ni incluir atribución a IA.
   - En [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-bot/.superpowers/minimax/bot/verificacion.txt#L728-L985) constan el rojo inicial de los 5 tests nuevos, el verde final con `207 passed`, `ruff check .`, `ruff format --check .` (24 archivos), `mypy` limpio en 13 archivos fuente, construcción y ejecución Docker como uid `10001` con `--read-only`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` sin hallazgos, y `git status` limpio fuera de `services/bot`.

VEREDICTO: APROBADO
