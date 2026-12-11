
## Bloqueo histórico de la tarea 1 de r4

- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=72564fce03527dee6b957c4f714802a6b385488b | HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a
