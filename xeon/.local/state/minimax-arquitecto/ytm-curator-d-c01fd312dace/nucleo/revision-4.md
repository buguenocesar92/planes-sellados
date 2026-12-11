## Revisión ronda 4: nucleo (ytm-curator-d)

**Lo que quedó bien:**
- Todos los ítems de la revisión 3 están corregidos. Esa revisión aprobó sin pedir nada, y los ajustes posteriores también están bien: no se recrea la playlist de contexto que el usuario borró, el sanitizador omite playlists que ya no están en la biblioteca y la prueba de escapado afirma `‹/datos_usuario›`.
- La evidencia de `verificacion.txt` calza con el diff. Cada tarea tiene su rojo antes del verde. La corrida final reporta 73 tests en verde, `mypy --strict` y `ruff` limpios, `docker build` muestra la ayuda con `--run-once`, `compose config` sale con 0, y los dos escáneres no dan hallazgos ALTO ni MEDIO.
- No hay secretos en el código. El SQL va parametrizado y el prompt del LLM va delimitado, escapado y con la regla re-afirmada después del bloque.

**Cambios pedidos:**

1. **`ytm_curator/engines/sanitizer.py:54` y `:86`: el sanitizador ignora la duración al comparar canciones.**
   - **Qué está mal:** `_official_match` arma `reference = Track("", title, artist, None, None, None)`. Con `duration_s=None`, `is_same_song` nunca compara duraciones.
   - **Qué piden el plan y el spec:** el plan (Tarea 5) exige `is_same_song(track, r)` con el track original. El spec §4 dice que el match estricto, "búsqueda y sanitizador", rechaza diferencias de más de 10 s. Entre los criterios de fallo está "agrega covers/versiones equivocadas".
   - **Consecuencia:** hoy un clip de 3:30 se reemplaza por una versión extendida de 6:00 con el mismo título normalizado. El docstring de la línea 6 dice "duración compatible", pero el código no lo cumple.
   - **Corrección:** que `_official_match` reciba el `Track` original (`_official_match(ctx, item.track)`), busque con `f"{track.artist} {track.title}"` y llame `is_same_song(track, candidate)`.
   - **Test que falta:** en `tests/test_engines_radar.py`, una playlist con `vid1` de 210 s (OMV) y un único resultado ATV con el mismo artista y título pero 300 s. Debe afirmar que `vid1` sigue en la playlist, que `out["replaced"] == 0` y que `api.writes == []`. Tiene que fallar con el código actual.

2. **`ytm_curator/engines/radar.py:248-250` y `ytm_curator/engines/burnout.py:34-38`: el modo `DRY_RUN` cambia el estado en SQLite como si el cambio se hubiera publicado.**
   - **Radar:** `add_recommendations` se ejecuta aunque la playlist del radar sea `DRYRUN:radar` y no se publique nada. Pasan dos cosas:
     - Una corrida real en la misma semana descarta esas canciones por `was_recommended`, así que el radar queda vacío o recortado.
     - La semana siguiente, `_apply_feedback` las marca como `negativo` (el usuario nunca pudo darles Like). Así terminan en la lista "ignoró" que recibe el LLM.
   - **Anti-quemado:** `set_resting` deja canciones en descanso 60 días por una corrida simulada.
   - **Por qué importa:** el spec §7 dice que en `DRY_RUN` "el primer arranque solo loguea lo que haría", y el README recomienda justamente ese primer arranque en dry-run. El efecto contamina el feedback.
   - **Corrección:**
     - Si `ctx.settings.dry_run` es verdadero, no llamar `add_recommendations` y loguear `[DRY-RUN] radar: registraría N recomendaciones`.
     - En `run_burnout`, con dry-run no llamar `set_resting` ni `release_expired`. Calcular las listas `rested`/`released` solo para el log y el resumen; la Vault se sincroniza en simulacro como hoy.
     - Clasificaciones, tracks e historial pueden seguir persistiéndose: son lecturas cacheadas y evitan volver a gastar tokens.
   - **Tests que faltan:** con `make_ctx(api, llm, DRY_RUN="true")`:
     - `run_radar` debe dejar `db.was_recommended(video_id=...)` en falso y `api.writes == []`.
     - `run_burnout`, con una canción por sobre el umbral, debe dejar `db.status(id) == "activa"`.

VEREDICTO: CAMBIOS
