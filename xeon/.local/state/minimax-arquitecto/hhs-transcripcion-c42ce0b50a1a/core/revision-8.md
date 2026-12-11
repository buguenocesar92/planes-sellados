**Revisión ronda 8 (confirmación): `core`, diff completo desde `87b36c2`**

**Qué revisé**
- Leí los 21 módulos de `services/core/src/sentinel_core/` contra los contratos de las Tareas 1 a 6 y las decisiones cerradas 1 a 15 del plan.
- El diff no toca nada fuera de `services/core/` ni de `.superpowers/minimax/core/`. Lo comprobé en `diff.patch`: de `.superpowers` salta directo a `services/core/.dockerignore`. `archivos.txt` lista también `README.md`, `docs/` y el `.gitignore` de la raíz, pero esos archivos no aparecen en el parche.
- `Dockerfile`, `.dockerignore`, `.env.example`, `.gitignore` y `pyproject.toml` coinciden con el plan.
- Lo que no pude verificar: que los 12 archivos de test del plan sigan idénticos byte a byte. En esta sesión no hay shell, y el subagente al que se lo encargué tampoco tenía Bash, así que no lo hizo. Por eso descansa en lo que dice MiniMax y en la revisión 7.
- `verificacion.txt` cuadra con el diff:
  - Primero el rojo de los dos tests nuevos (`rojo=1 exit=1`, con la traza real).
  - Después la verificación final en verde: `uv lock --check`, `362 passed`, ruff, format y `mypy` limpio en 21 fuentes.
  - Luego `red-team-fuzzer .` (0 ALTO, 0 MEDIO), `universal-pattern-detector --with-semgrep .` (solo 1 BAJO, el `__init__` de 8 parámetros que el plan fija) y la imagen Docker corriendo con uid 10001.
  - Los 362 tests son los 351 del plan más los 11 de `test_correccion.py`, agregados en las rondas de corrección. No lo cuento como incumplimiento.
- Seguridad, sin hallazgos:
  - **SSRF:** go2rtc y voice tienen destino fijo y el `src` es un id de cámara ya validado.
  - **Inyección SQL:** todas las consultas usan `?`.
  - **Comparaciones en tiempo constante:** Bearer, CSRF y firmas.
  - **Secretos:** no aparecen en logs (el log de cada petición guarda la ruta sin query) ni en el código.
  - **IDOR:** las acciones sobre alertas exigen Bearer y usan la cámara de la alerta guardada.
- Los ítems de la revisión 7 siguen corregidos: el tema de aiomqtt se convierte con `str()` y el middleware de seguridad queda por fuera de toda la pila.

**CAMBIOS**

1. **`services/core/src/sentinel_core/static.py:39-44`: un byte NUL en la ruta da 500 en vez de 404.**
   - El problema: con identidad válida, `GET /a%00b` llega a `servir_ruta` con un segmento que contiene `\x00`. En Python 3.12, `Path.resolve()` no captura ese caso y lanza `ValueError: embedded null byte`, así que la respuesta es un 500 con traza en el log.
   - Lo que pide el plan (Tarea 5): todo destino que no sea un archivo regular dentro de `web_dir` se rechaza con 404.
   - Corrección exacta: en la línea 40, rechazar también los segmentos con NUL, `if any(not s or s.startswith(".") or "\x00" in s for s in segmentos): raise HTTPException(404, ...)`. Además, envolver `raiz.joinpath(*segmentos).resolve()` en `try/except (OSError, ValueError)` que responda 404.
   - Test nuevo en `tests/test_correccion.py`: `client.get("/a%00b", headers=OWNER)`; esperar `status_code == 404` y la cabecera `content-security-policy` presente. Registrar primero el rojo con `verificar.sh --rojo`.

2. **`services/core/src/sentinel_core/actions.py:109-115`: si `takeover` falla, el piso queda tomado.**
   - El problema: `_takeover` toma el piso como `owner` por 300 s antes de `_marcar`. Si MQTT está caído, `_marcar` lanza `BusUnavailable` y la respuesta es 503, pero el piso sigue siendo `owner` hasta que vence. El dueño no recibe el `live_url` y el bot recibe 409 durante esos 5 minutos.
   - Lo que pide el plan: el criterio de aceptación de la Tarea 4 dice «deja el piso coherente cuando un paso intermedio falla». `_bot` (línea 99) y `hablar` (línea 81) ya devuelven el piso en ese caso.
   - Corrección exacta: guardar `piso = await self._floor.tomar("owner", camera, ...)` y luego `try: return await self._marcar(alerta, "handled", extra={"live_url": enlace})` con `except BusUnavailable: await self._soltar("owner", int(piso["generation"])); raise`. Importar `BusUnavailable` desde `sentinel_core.bus`.
   - Test nuevo en `tests/test_correccion.py`, usando el fixture `alerta`: `bus.failing.add(UPDATE)`; acción `takeover`; esperar 503, `[m["holder"] for m in bus.on("sentinel/audio/floor")] == ["owner", "idle"]`, `bus.on(UPDATE) == []` y la fila de la alerta en `status == "open"`. Rojo primero.

3. **Evidencia:** después de los ítems 1 y 2, volver a correr con `verificar.sh core final` los tres comandos de la verificación final del plan más el `docker build`, y dejar la salida en `verificacion.txt`. Commit con `git commit --only -- services/core .superpowers/minimax/core`.

VEREDICTO: CAMBIOS
