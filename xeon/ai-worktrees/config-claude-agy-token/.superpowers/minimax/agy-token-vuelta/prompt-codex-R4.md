Eres el constructor del plan sellado `.superpowers/minimax/agy-token-vuelta/plan.md`. Corrección de seguridad R4, pedida por la revisión automática de seguridad sobre 8ee85dd: el `id_token` del token nuevo se decodifica sin verificar firma, así que un proceso dentro de la copia puede fabricar un token de OTRA cuenta Google con los mismos claims y las mismas claves no rotatorias, y el host lo copiaría a ~/.gemini (sustitución de credencial: César pasaría a mandar su código a la cuenta de otro).

Regla nueva: el token nuevo solo vuelve si **Google, consultado desde el host**, confirma que pertenece a la misma identidad que el original. Comparaciones estructurales de R3 se mantienen (son condición necesaria, no suficiente).

En `skills/minimax-con-arquitecto-claude/scripts/criticos.sh` (Python de CRITICO_PY_DEVOLVER, paso 8, después de las comprobaciones de R3 y antes del rename):

1. **Identidad de referencia (original, ya en el host, de confianza):** `sub` y `email` del payload del `id_token` del ORIGINAL (decodificar sin firma está bien: el archivo original es del host). Si el original no tiene `id_token` JWT decodificable con `sub` → sale 12 (`token-rechazado`). No hay ruta de "sin id_token, se omite la comprobación".
2. **Identidad del nuevo, verificada por Google:** POST a `https://oauth2.googleapis.com/tokeninfo` con cuerpo form-urlencoded `access_token=<access_token nuevo>` (nunca en la URL ni en argv; `urllib.request` dentro del Python, timeout 10 s, sin seguir redirecciones a otro host, solo HTTPS a ese host fijo). Respuesta 200 con JSON cuyo `sub` sea igual al `sub` de referencia, y `email` igual cuando ambos lo traen; si no → 12. Error de red, timeout, no-200 o JSON inválido → 12. Nunca imprimir tokens ni la respuesta.
3. **Costura de test (solo test):** la variable `ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST`, si está definida, es la ruta a un archivo JSON que se usa en vez de la llamada de red. Debe ser un archivo regular cuyo dueño sea el usuario actual y modo sin escritura para grupo/otros; si no → 12. Agregarla al `unset` de `tests/aislar.bash` junto a `ARQ_GEMINI_TOKEN_RECUPERAR`, y que el bash la pase como argumento explícito al Python (igual que RECUPERAR), no por entorno heredado al proceso de agy (verificar que el `env -i` de `_entorno_agy` no la deja pasar; agregar aserción en un test).
4. `ARQ_GEMINI_TOKEN_RECUPERAR=1` también exige el paso 2 (la recuperación no salta la verificación de identidad).

Tests en `tests/critico-gemini-copia.bats` (agregar; ajustar los existentes que esperaban `token-devuelto` para que creen un `id_token` en el original y una respuesta de tokeninfo coincidente con la costura):
- gt37: original con id_token sub=1; nuevo con access_token distinto; respuesta tokeninfo `{"sub":"2"}` → rechazado, original intacto.
- gt38: igual con respuesta `{"sub":"1"}` → devuelto.
- gt39: original sin `id_token` → rechazado aunque todo lo demás coincida.
- gt40: costura apuntando a archivo con modo 666 → rechazado.
- gt41: costura no definida y red no disponible (el test fuerza host inalcanzable sin red: basta con que bats corre sin red en el sandbox; si hay red, `skip`) → rechazado.
- gt42: `ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST` no llega al entorno de agy (mock de agy que vuelca `env`).

Solo tocas `criticos.sh`, `tests/critico-gemini-copia.bats` y `tests/aislar.bash`. Corre `bats tests/critico-gemini-copia.bats tests/criticos.bats` y `shellcheck -x scripts/criticos.sh` (rutas bajo skills/minimax-con-arquitecto-claude/) hasta verde. Sin commit, sin verificar.sh, sin credenciales reales. Imprime git status --short y el resumen de bats.
