Revisé el diff contra el plan sellado y lo contrasté con `verificacion.txt` y con el log de commits. No encontré ningún cambio que pedir.

**Cumplimiento del plan**
- **Tarea 1:** `crypto.py` coincide byte a byte con el contrato del plan:
  - `_bucket_key(settings, purpose)` con fallo cerrado.
  - `login_bucket_key` y `ratelimit_bucket_key` delegan en esa función.
  - El docstring del módulo quedó actualizado y `bucket_id` no cambió.
  - No hay `hashlib.sha256(...)` nuevo fuera de `hmac.new`, y el mensaje de error no incluye valores de clave.
- **Tarea 2:** en `ratelimit.py` se quitaron `import hashlib` y `_digest`. Leí la cabecera del archivo: ninguno de los dos aparece en lo que vi ni en el diff.
  - Se agregaron `_ident` y `_unavailable` (503) y un `try/except crypto.CryptoUnavailable` antes de cobrar cualquier cubo.
  - Los cinco cubos con identificador (`pub:`, `api:ip:`, `api:session:`, `api:token:`, `api:anon:`) usan HMAC. `public:unreliable` no cambió.
  - Al candado `ALLOWED` solo se le quitó la línea indicada. `docs/security.md` y `CHANGELOG.md` tienen el texto que pide el plan.
- **Alcance:** el diff toca solo los 7 archivos que lista el plan. `tests/test_ratelimit.py` y `conftest.py` no se modificaron. No hay dependencias nuevas.
- **Seguridad:** la clave sale de los `settings` del servidor. El 503 no devuelve la IP ni ningún valor. El log `ratelimit_bucket_key_missing` no lleva datos. No hay literales hexadecimales en los tests: lo esperado se calcula con un HMAC escrito a mano. Ninguna IP, cookie ni token llega a Redis en claro ni como SHA-256 plano.

**Tests**
Los dos archivos nuevos copian el contrato del plan, sin aserciones debilitadas.

**Verificaciones (contrastadas con lo esperado)**
- **Rojo de la Tarea 1:** 8 fallos por `AttributeError` y 1 test que ya pasaba, como predice el plan.
- **Rojo de la Tarea 2:** `FFFF.F.`, o sea 5 fallos y 2 guardas que pasan. También coincide.
- **Verdes de ambas tareas:** salida 0.
- **Suite completa:** salida 0. Contando los puntos del progreso salen unas 1906 marcas, de las que 17 son `s` (omitidos), lo que da ≈1889 tests pasados, la cifra que el plan predice.
- **Ruff check y format:** sin errores.
- **`red-team-fuzzer`:** 0 hallazgos altos. Los avisos medios están en tests del frontend que ya existían.
- **`universal-pattern-detector`:** 0 hallazgos altos.
- **gitleaks:** «no leaks found» en los dos archivos de tests nuevos.
- **Estado de git:** limpio, con 2 commits, uno por tarea, sin atribución a IA.

VEREDICTO: APROBADO
