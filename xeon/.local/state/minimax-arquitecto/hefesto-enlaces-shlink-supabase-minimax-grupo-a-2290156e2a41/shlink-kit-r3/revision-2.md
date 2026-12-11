La implementación coincide con el plan sellado `shlink-kit-r3`. No encontré nada que corregir.

**Correspondencia con el plan:** se tocaron solo los cuatro archivos autorizados, en un único commit `09de712` con el mensaje literal del plan. No hay archivos sin rastrear.

- **`tests/stubs/docker`:** el stub tiene la cabecera con las cuatro variables nuevas, los atajos de `STUB_PS_FAIL` y `STUB_APP_RESTARTING` en `ps)`, la marca `stub-start` en `start)` y la sonda `SELECT 1` dentro de `psql)`. Las consultas que no contienen `SELECT 1` siguen yendo a `*)`, así que `restore.py` no cambia de comportamiento. Todo es textual al plan.
- **`tests/backup_restore.bats`:** los 8 tests son idénticos al Paso 2.
- **`scripts/backup.py`:**
  - Consulta el estado de `app` con `running` y `restarting` y, si la consulta falla, sale con 1.
  - La sonda va por `dbtools`, con la misma forma que `restore.py`, y exige que la salida sea exactamente `1`.
  - Si la base no responde, sale con 1 antes de crear el directorio y antes del `try/finally`.
  - `estaba_corriendo` se define antes del `try`, y el `finally` solo enciende `app` si estaba encendida.
- **`docs/operacion.md:6`:** la oración quedó reemplazada al pie de la letra.

**Tests y evidencia:** `verificacion.txt` es coherente con el diff.
- **Rojo:** salió con exit=1, con 6 `not ok` y 2 `ok`, como espera el Paso 3. Cada fallo cae por la aserción esperada: status en los tests 1, 2, 3, 5 y 6, y el mensaje en el 4.
- **Verde:** pasan los 26 tests (`1..26`) y el `ast.parse` de `backup.py`.
- **Verificación final:** 45 tests de las tres suites, todos `ok`.
- **Escáneres:** `red-team-fuzzer` no da hallazgos. `universal-pattern-detector` da 2 avisos BAJO sobre el largo de `main`; son estilo y el plan descarta usar patrones aquí.

Los tests prueban el comportamiento de verdad:
- La negativa ocurre sin detener `app` (no existe `docker-stub-state`) y sin llamar a `start`.
- La sonda va por `dbtools` (se comprueba con `stub-sonda-args`).
- El diagnóstico de `psql` llega al operador.
- `start` se llama, o no, según el estado previo de `app`.

**Seguridad:** la sonda no recibe nada que venga del usuario, porque la consulta y los argumentos son fijos y se pasan como lista a `dc` (sin shell), así que no hay inyección. No aparecen secretos en el código. El stderr de `psql` se recorta a 500 caracteres y solo va al operador, como acepta la nota del plan.

**Fuera de alcance:** no hay cambios en `restore.py`, `kit.json`, `deploy/` ni el stash.

VEREDICTO: APROBADO
