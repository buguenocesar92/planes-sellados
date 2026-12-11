**Revisión de `i141-fix-importer-py-r5`: aprobado.** Las cinco tareas cumplen el plan y sus criterios de aceptación.

**Código**
- **Tarea 1:** el commit `a1d8e040` no se rehízo y sus verdes se registraron con N=1. La línea base Pest dio exit 1 dos veces por entorno: faltaba `.env` y faltaba el compilador TypeSpec, que dejaba 6 tests saltados. Ambas veces el constructor escribió un bloqueo y paró, como pide el plan (`bloqueo-1-resuelto.md`, `bloqueo-2-resuelto.md`). La tercera corrida dio 558 tests en verde y exit 0, antes de empezar la Tarea 2.
- **Tarea 2:** `nullable` y `x-nullable` junto a un `$ref` y junto a un compositor, más `.suffix.lower()` en el scanner (`openapi.py:239-242`, `:255-257`; `scanner.py:101`). Coincide con el plan al pie de la letra.
- **Tarea 3:** credenciales por nombre (`security_tagger.py:111-129`, `:172-174`, `:221-245`). Solo aplican a campos de texto y nunca a una clave primaria ni a una FK `belongsTo`. El filtro quita el default de todo campo personal o cifrado. Los avisos nombran tabla y campo, nunca el valor. Recibe una copia (`deepcopy`), así que no muta la entrada.
- **Tarea 4:** el tope de 2.000.000 caracteres se calcula con la misma resolución de claves (`_enum_ref`) y antes de construir `_Synth` (`synthesizer.py:166-185`).
- **Tarea 5:** `format: password` llega como `raw_type: "password"`, sin enum ni default en el resumen (`openapi.py:49-59`, `:295`, `:305-306`). La guarda de `synthesizer.py:436` exige que no sea enum, ni primaria, ni FK, ni clave de tenant.

**Una desviación, aceptada**
- En la Tarea 5, el código literal del plan hizo fallar bandit (aviso B105: la palabra `password` escrita como clave de diccionario).
- El constructor lo corrigió con dos constantes, `_CREDENTIAL_FORMAT` en `openapi.py:26` y `_CREDENTIAL_TYPE` en `synthesizer.py:192`, y enmendó el commit mientras seguía siendo HEAD. Lo permite la regla del plan para un verde que falla.
- El comportamiento es el mismo, no añadió `nosec`, `noqa` ni `type: ignore`, y repitió toda la serie de verdes de la tarea con exit 0.

**Tests**
- Los cuatro archivos de test nuevos son idénticos a los del plan.
- La línea cambiada en `test_importer_openapi.py` es solo la de A2; el diff tiene 2 líneas, como exige la verificación.
- Los rojos dieron los conteos esperados: 11, 19, 5 y 5 fallos en las Tareas 2 a 5.
- Los tests prueban el comportamiento, no solo el resultado:
  - los de presupuesto usan `monkeypatch` para fallar si el código copia o normaliza un enum antes de rechazar;
  - los de punta a punta comprueban que `Abc123` no aparece en el resumen de `import-scan`, en el IR ni en los avisos;
  - los de caracterización fijan primaria, FK, `id` con `format: password` y los campos que no son texto.

**Evidencia en `verificacion.txt`**
- En cada tarea, el último bloque de cada comando sale con exit 0.
- Verificación final, todo en 0:
  - ruff, mypy y bandit;
  - pytest completo y la suite Pest del importador, 558 tests en verde;
  - `red-team-fuzzer`: 0 hallazgos altos;
  - `universal-pattern-detector`: solo 16 hallazgos bajos de tamaño y complejidad, que el plan ya descartó;
  - sin trailers de IA en los commits;
  - exactamente 5 commits con sus asuntos, y la unión de rutas esperada.
- La primera corrida de `tests/importer` en la Tarea 1 falló por dos tests sin rastrear que dejó la r1. El constructor los movió a `/tmp` y lo dejó documentado. Las Tareas 2 y 3 después escribieron esos archivos con el contenido sellado.

**Seguridad y alcance**
- No hay inyección, SSRF, IDOR ni secretos en el código.
- Los mensajes de error y los avisos no llevan valores del origen.
- No se tocó nada fuera de las rutas permitidas: ni `api.py`, ni `overlay.py`, ni los esquemas, ni `generador/`.

VEREDICTO: APROBADO
