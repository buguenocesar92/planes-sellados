# agy-token-vuelta-r2: en pausa (4-dic)

Falta un dato que solo César puede dar: el formato real del token de agy (`~/.gemini/antigravity-cli/antigravity-oauth-token`, hoy ausente).

Hallazgos:
- `~/.gemini/oauth_creds.json` (Gemini CLI) tiene las claves `access_token, expiry_date, id_token, refresh_token, scope, token_type`: sin `client_id`. Con R5, cualquier `refresh_token` rotado se rechazaría siempre.
- La crítica de r2 (14 objeciones) además encontró, en el código ya construido (5d8bcb7):
  - `build_opener(_NoRedirect())` sin `ProxyHandler({})`: con `HTTPS_PROXY` en el entorno, access_token, refresh_token y client_secret pasarían por ese proxy.
  - El modo `ARQ_GEMINI_TOKEN_RECUPERAR=1` es incompatible con R4 (no hay original con el que comparar).
  - Tests gt1/gt5/… con originales sin `id_token` no pueden pasar a `token-devuelto` con R4 tal como está redactado el plan.

Alternativa a evaluar con el dato real (mucho más simple, sin devolver nada):
- antes de copiar, si el access_token del original vence en menos de N minutos, se salta Gemini (la cadena sigue) y no se copia; la copia nunca necesita renovar, así que no rota el refresh_token del original. Depende de que agy no renueve al arrancar si el token aún es válido: se comprueba con el token real.

Para seguir: César inicia sesión en agy; luego listar solo los nombres de las claves del token y probar si agy renueva al arrancar con un token vigente.
