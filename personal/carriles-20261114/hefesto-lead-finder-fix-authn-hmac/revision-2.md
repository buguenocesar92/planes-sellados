No encontré ítems de CAMBIOS: el diff cumple el plan sellado al pie de la letra y la revisión anterior no dejó pendientes.

**Tarea 1** (`backend/app/core/crypto.py:102,112-135`, `tests/test_login_bucket_keys.py`)
- `login_bucket_key` y `bucket_id` coinciden con el contrato del plan:
  - Con `SECRETS_KEY` se usa `derived_key(settings, "login-attempts")`.
  - Sin ella, se usa una subclave de `SUPPRESSION_HMAC_KEY` con su propia etiqueta.
  - Sin ninguna de las dos, se lanza `CryptoUnavailable` y el mensaje no incluye valores.
- La viñeta del docstring está agregada y `hashlib.sha256` solo aparece como argumento de `hmac.new`.
- El archivo de tests es idéntico al del plan: vectores y aserciones sin cambios.

**Tarea 2**
- `backend/app/api/authn.py`:
  - Se quitaron `import hashlib` y `_h`.
  - `_login_keys` y `login_counter_patterns(email, settings)` usan el HMAC.
  - En el login, `CryptoUnavailable` se captura en `authn.py:224-228`. Responde 503 antes de `_count_attempt` (`:241`), así que falla cerrado sin contar nada.
  - El evento de log no lleva correo, IP ni clave.
- `backend/app/cli.py:920`: ahora pasa `get_settings()`. `CryptoUnavailable` no se captura y el test fija la salida con código 1.
- `tests/test_no_plain_email_sha256.py`: salieron de `ALLOWED` la entrada y sus dos comentarios, y el docstring quedó ajustado. No hay otros cambios.
- `tests/test_auth_fixes_r3.py:73`: el reemplazo es exacto, y `crypto` y `get_settings` ya estaban importados (`:11-12`).
- `docs/security.md`: la frase está agregada en la sección indicada.
- `tests/test_login_bucket_integration.py`: es idéntico al del plan.

**Verificación (`verificacion.txt`), contrastada con el diff**
- **Rojo de las dos tareas:** falla por los motivos que anticipa el plan. En la tarea 1 es el `AttributeError`; en la tarea 2 son las claves con SHA-256 plano, el login que da 200 y `user-unlock` que sale con 0.
- **Verde de la tarea 2:** 105 puntos, el mismo número que el plan.
- **Suite final:** 1890 marcas, que son las 1873 aprobadas y 17 omitidas que espera el plan. Salió con código 0.
- **ruff:** limpio.
- **`red-team-fuzzer` y `universal-pattern-detector`:** 0 hallazgos altos y código de salida 0. Los avisos medios y bajos están en archivos que este cambio no toca.

**Seguridad**
- Ninguna clave de Redis contiene ya el correo, la IP ni su SHA-256 plano, y los tests lo comprueban sobre fakeredis.
- No hay secretos en el código ni en los tests: las claves de los tests son de prueba e inertes.
- No aplican inyección, IDOR ni SSRF.
- No hay cambios fuera de alcance: `ratelimit.py`, `conftest.py` y el frontend quedan intactos.

**Commits**
- Hay dos, uno por tarea, en español y sin atribución a ninguna IA.

VEREDICTO: APROBADO
