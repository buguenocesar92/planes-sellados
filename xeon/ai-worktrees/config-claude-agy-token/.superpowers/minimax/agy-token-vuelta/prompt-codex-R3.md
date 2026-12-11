Eres el constructor del plan sellado `.superpowers/minimax/agy-token-vuelta/plan.md`. Corrección de seguridad adicional, pedida por la revisión automática de seguridad sobre el commit anterior: hoy un token de OTRA identidad con las mismas claves de primer nivel vuelve a ~/.gemini (sustitución de credencial).

En el script Python de `skills/minimax-con-arquitecto-claude/scripts/criticos.sh` (CRITICO_PY_DEVOLVER), en el paso 8, cuando `dst` existe y es un dict JSON:
- Además de las mismas claves, todos los valores de primer nivel deben ser IGUALES entre `nuevo` y `d`, salvo las claves que rotan: `access_token`, `refresh_token`, `expiry`, `expires_in`, `expiry_date`, `expires_at`, `id_token`. Si alguna otra clave difiere → sale 12.
- Si ambos tienen `id_token` string con forma JWT (tres partes separadas por punto), decodificar SIN verificar firma el payload (base64url, con padding) de cada uno y exigir que `sub`, `email` y `aud` sean iguales cuando están presentes en el del original; si no se puede decodificar alguno de los dos → sale 12. Nunca imprimir valores.
- Las claves que rotan deben conservar el tipo del original (str con str, número con número); si no → 12.
Tests nuevos en `tests/critico-gemini-copia.bats`:
- gt33: original `{"access_token":"a","refresh_token":"r","client_id":"c1"}`, la copia cambia `client_id` a `c2` (y el access_token) → original intacto y `token-rechazado`.
- gt34: mismo original, la copia cambia solo `access_token` y `refresh_token` → se devuelve (`token-devuelto`).
- gt35: original y copia con `id_token` JWT (construido en el test con base64url de `{"sub":"1","email":"a@x"}` y `{"sub":"2","email":"a@x"}`) → rechazado (`token-rechazado`); con el mismo sub y email → devuelto.
- gt36: `access_token` pasa de string a número → rechazado.
Solo tocas `criticos.sh` y `tests/critico-gemini-copia.bats` (solo agregar). Corre bats de critico-gemini-copia.bats y criticos.bats, y shellcheck de criticos.sh, hasta verde. Sin commit, sin verificar.sh, sin red ni credenciales reales. Imprime git status --short y resumen bats.
