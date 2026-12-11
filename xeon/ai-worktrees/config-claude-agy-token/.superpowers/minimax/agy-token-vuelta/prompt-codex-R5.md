Eres el constructor del plan sellado `.superpowers/minimax/agy-token-vuelta/plan.md`. Corrección de seguridad R5 sobre 63fcb30, pedida por la revisión automática de seguridad: R4 verifica con Google solo el `access_token`, pero el `refresh_token` nuevo puede ser de OTRA cuenta (un proceso en la copia junta el access_token legítimo de César con un refresh_token ajeno; en la siguiente renovación agy queda en la cuenta del atacante).

En el Python de `skills/minimax-con-arquitecto-claude/scripts/criticos.sh` (CRITICO_PY_DEVOLVER), paso 8, después de las comprobaciones de R3 y R4:

1. Si `refresh_token` del nuevo es IGUAL al del destino: se mantiene R4 (tokeninfo del access_token) y se escribe el nuevo.
2. Si `refresh_token` DIFIERE: el host hace él mismo la renovación con el refresh_token nuevo, y NO confía en el access_token que trajo la copia:
   - `client_id` debe existir como string no vacío en el ORIGINAL y ser igual en el nuevo (R3 ya exige igualdad); si el original no tiene `client_id` → 12. `client_secret` se toma del original si existe (nunca del nuevo; R3 ya exige que sea igual).
   - POST form-urlencoded a `https://oauth2.googleapis.com/token` con `grant_type=refresh_token`, `refresh_token`, `client_id` y `client_secret` si hay. Host fijo, HTTPS, sin redirecciones (un handler que rechace todo 3xx), timeout 10 s. Respuesta 200 JSON con `access_token` string; si no → 12.
   - tokeninfo (como en R4) sobre ESE access_token: `sub` igual al de referencia, `email` igual si ambos lo traen, y `aud` o `azp` igual al `client_id`; si no → 12.
   - Lo que se escribe en ~/.gemini es el nuevo con `access_token` y la expiración (`expiry`/`expires_in`/`expiry_date`/`expires_at`, la clave que ya use el archivo, calculada desde `expires_in` de la respuesta) reemplazados por los de la renovación del host, y `refresh_token` = el de la respuesta si trae uno, si no el nuevo.
   - Nunca imprimir tokens, secretos ni respuestas.
3. **Costuras de test solo bajo bats:** `ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST` (ya existe) y la nueva `ARQ_GEMINI_TOKEN_RESPUESTA_TEST` (respuesta del endpoint /token) solo se aceptan si `BATS_TEST_TMPDIR` está definida (el bash la pasa como argumento explícito) y la ruta resuelta (`os.path.realpath`) está dentro de ella, además de las condiciones actuales (archivo regular, del usuario, sin escritura de grupo/otros). Si la costura está definida pero no cumple → 12 (nunca cae a la red). Agregar la nueva al `unset` de `tests/aislar.bash` y comprobar que no llega al entorno de agy.
4. **gt41 determinista:** hoy hace `skip` cuando hay red, y un skip no cuenta como verde. Reescribirlo para correr la función de devolución dentro de `bwrap --unshare-net --ro-bind / / --bind "$BATS_TEST_TMPDIR" "$BATS_TEST_TMPDIR" --dev /dev --proc /proc` (sin red garantizada) sin costuras → rechazado. Solo `skip` si bwrap no es usable (`bwrap --ro-bind / / true` falla).

Tests nuevos (agregar):
- gt43: refresh_token cambia; costura /token responde access_token `A2`; tokeninfo `{"sub":"1","aud":"<client_id>"}` → devuelto, y el archivo final tiene `access_token` `A2` y el refresh_token esperado.
- gt44: refresh_token cambia; tokeninfo de la renovación `{"sub":"2","aud":"<client_id>"}` → rechazado, original intacto.
- gt45: refresh_token cambia; tokeninfo con `aud` distinto del client_id → rechazado.
- gt46: refresh_token cambia y el original no tiene `client_id` → rechazado.
- gt47: costura apuntando fuera de `BATS_TEST_TMPDIR` (por ejemplo un archivo en un `mktemp -d` bajo /var/tmp) → rechazado.
- gt48: costura /token responde no-200 simulado (`{"error":"invalid_grant"}` con la convención que elijas para el código) → rechazado.
Ajustar los tests existentes que devolvían con refresh_token cambiado para que den la costura /token.

Solo tocas `criticos.sh`, `tests/critico-gemini-copia.bats` y `tests/aislar.bash`. Corre `bats` de `critico-gemini-copia.bats` y `criticos.bats` y `shellcheck -x` de `criticos.sh` (bajo skills/minimax-con-arquitecto-claude/) hasta verde sin skips (salvo bwrap no usable). Sin commit, sin verificar.sh, sin credenciales reales. Imprime git status --short y el resumen de bats.
