# vigilancia-ia — vig-endurecer

**Fecha:** 2026-11-22 · **Rama:** `fix/endurecer` (worktree `/tmp/ai-worktrees/vig-endurecer`) · **Base:** `5139d12`
**Alcance:** solo `detector/`. Origen: auditoría de seguridad y de fallos silenciosos del 21-nov sobre `feat/completar`
y auditoría WCAG 1.4.11 del panel.

## Qué se cambió

1. **El audio no se descarta por antigüedad.** El descarte por `STALE_EVENT_SECONDS` (15 s) aplica solo a `PERSON`:
   una persona se vuelve a encolar mientras siga en cámara, pero el ruido ya terminó y el `AUDIO_ALERT` se perdía
   para siempre si quedaba detrás de un evento lento. El aviso de cola se conserva para `PERSON`.
2. **Sesión: cookie malformada da 401 y la revocación sobrevive al reinicio.**
   - `_session_nonce` valida el formato (`\d{1,12}\.[A-Za-z0-9_-]{16,64}\.[0-9a-f]{64}`, ASCII) y compara bytes:
     una cookie con caracteres no ASCII daba 500 en vez de 401.
   - Las revocaciones se guardan en `data/revoked_sessions.json` (`{nonce: expira}`) con escritura atómica
     (`mkstemp` + `fsync` + `os.replace`) bajo `revoked_lock`. Un archivo ausente, ilegible o con forma inválida
     no impide arrancar: se avisa solo con el tipo de error.
3. **`TAILSCALE_BIND_IP` validada, poda que avisa y TV colgada registrada.**
   - La IP de Tailscale entra a la cabecera CSP: ahora se exige una dirección IP válida (`ipaddress.ip_address`),
     con un mensaje que no incluye el valor.
   - `prune_events` cuenta aparte las líneas ilegibles (avisa con el número, nunca con el contenido) y el archivo
     reescrito conserva los permisos del original.
   - Si la TV no responde dentro de los 60 s, queda registrado en el log.
4. **Contraste de bordes (WCAG 1.4.11).** `--borde` pasa de `#b7bfc9`/`#3c444e` (1.5–1.9:1, no cumplía) a
   `#7c8a9d`/`#667485` (3.10:1 claro, 3.90:1 oscuro). Ningún otro color cambia.

## Endurecimiento posterior (hook de seguridad, commit `20828a4`)

El hook de seguridad marcó que un registro de revocaciones ilegible dejaba el conjunto vacío (falla abierto): las
sesiones ya revocadas volvían a valer al reiniciar. Correcciones:

- El registro se guarda ahora con un respaldo (`revoked_sessions.json.bak`, misma escritura atómica). Si el archivo
  principal falta o está dañado se usa el respaldo; si tampoco hay, se avisa y se sigue como antes (el plan exige
  que un archivo corrupto no impida arrancar).
- El logout que no puede guardar el registro avisa en **error** (antes, aviso). Se sigue respondiendo 204 y borrando
  la cookie a propósito: la revocación queda vigente en memoria y el navegador elimina la cookie, así que responder
  con error dejaría la sesión guardada en el equipo. El aviso deja claro que al reiniciar la cookie volvería a valer.
- El archivo se crea con permisos `0600` (solo su dueño), comprobado por test.

Tests nuevos: `test_revocacion_corrupta_usa_el_respaldo`, `test_logout_sin_poder_guardar_sigue_revogando` y la
afirmación de permisos en `test_revocacion_sobrevive_reinicio`.

## Evidencia

- Suite completa: **129 tests en verde** (119 al inicio; 10 nuevos).
- Fases rojas registradas antes de cada implementación (`verificacion.txt`, con el código de salida real).
- `ruff check .`: sin observaciones. `docker build`: exitoso.
- `red-team-fuzzer`: 0 alto/medio. `universal-pattern-detector --with-semgrep`: 0 alto/medio (17 bajos, todos
  preexistentes: `main.py` es un archivo grande y `create_app` ya superaba el umbral antes de este cambio).
- Comprobación en vivo del panel (Chromium, claro y oscuro): borde `#7c8a9d` sobre `#eef1f5` = 3.10:1 y `#667485`
  sobre `#101317` = 3.90:1.
- Revisión de arquitecto: **APROBADO** (revision-1.md y revision-2.md).

## Desviación del plan (menor, resuelta)

El test `test_cookie_no_ascii_da_401` no podía enviar la cookie no ASCII por la cookie jar de httpx (el cliente la
rechaza al codificar en ASCII: `UnicodeEncodeError` antes de salir). Se mantuvo la aserción intacta (401 para las
cuatro cookies malformadas) y la cookie se manda cruda en la cabecera, que es como llega en producción: el servidor
recibe el mismo byte y el fallo original (`TypeError` de `compare_digest` → 500) se reprodujo antes de arreglarlo.

## Fuera de alcance (no tocado)

`WEB_HOST=0.0.0.0` en el contenedor, URL RTSP visible en `ps`, `tvbox.py:61`, `.env` real, formato y duración de
la cookie. Push y merge no forman parte del objetivo: la rama queda local y commiteada.
