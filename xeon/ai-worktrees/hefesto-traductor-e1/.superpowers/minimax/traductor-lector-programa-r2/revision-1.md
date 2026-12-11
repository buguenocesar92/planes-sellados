## Revisión: traductor-lector-programa-r2, ronda 1

Revisé el plan sellado contra el diff desde `53624e00`, `log.txt`, `verificacion.txt` y los dos reportes (r1 y r2). No corrí comandos.

**Lo que pedía el r2**
- Había que hacer un solo cambio: agregar `"programa"` al final de las claves de `receive_order` en `test_lector_ensamblado.py::test_operaciones_del_ir`. Está en el commit `76a351ed`, que toca solo esa línea.
- Había que rehacer la evidencia de las siete tareas en serie. Está completa: cada `inicio` tiene su `fin`, y todos los verdes salen con `exit=0`.
- Los rojos de las Tareas 1 a 4 fallan por la razón correcta: el import no existe, falta `programa` o falta `informe["programas"]`, y en la Tarea 4 sale la excepción sin capturar que corrigió `6a2f8672`. El rojo de la Tarea 5 falla porque el archivo de prueba todavía no existe.

**Tests**
- `test_lector_programa_expresiones.py`, `test_lector_programas.py` (incluidos los añadidos de la Tarea 3), `test_lector_programas_reales.py`, `test_observar_programas.py` y `ProgramasLectorPosTest.php` coinciden con el plan, salvo el corte de líneas que el plan permite.
- Los cambios a tests existentes son solo los autorizados:
  - en `test_lector_ensamblado.py`: las cifras de caja (48/45/2/1, 93.8/97.9 y la clase `programas`), las de turnos (18/12/2/4, 66.7/77.8), las de `cli_json` y `cli_humano`, y la clave `programa` que agrega el r2;
  - en `test_lector_reales.py`: los nueve motivos `programa_*` añadidos a `MOTIVOS`.
- Las precondiciones no cambian. `tests/traductor` completo pasa (602 passed, 25 skipped) y `test_caja_no_cambia_ninguna_precondicion` lo fija. En `expresiones.py`, todo lo nuevo está detrás de `contexto.programa`; `_argumento` es idéntico a la llamada anterior cuando `programa` es falso.
- Medición PHP: el test exige 0 diferencias, al menos 24 programas compilados, la meta exacta por operación y las 7 consultas. Corrió con aserciones (28) y pasó. Los «warnings» de Pest también aparecen en las pruebas de 3c-1; MiniMax los atribuye a que el worktree no tiene `.env` (phpdotenv), y que afecten igual a esas pruebas es coherente con eso. No es un fallo.

**Cierre (Tarea 7)**
- ruff, el formato, mypy, bandit y Pint salen limpios.
- `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
- `universal-pattern-detector`: solo hallazgos BAJO.
- No hay atribución a IA en los commits.
- `dentro-del-alcance` da OK.
- `git status` del repo sale vacío.
- Los cambios sin commitear que aparecen en el `git status` de los orígenes son ajenos y el plan los anticipa.

**Seguridad**
- Ni `programas.py` ni las demás piezas hacen red, procesos, `eval` ni rutas que decida el cliente.
- Los huecos no copian texto del origen, y un test lo verifica.
- Cada programa pasa la validación S8 (`errores_de_programa`) antes de emitirse.
- No hay secretos.

**Un detalle menor, no bloqueante:** `_PRECEDENCIA` en `expresiones.py:2052-2067` (numeración del diff) solo trae `===` y `!==`, no `==` ni `!=`, que la decisión 2 sí incluye. Cuando aparece uno de esos dos operadores, el ternario plegado conserva los paréntesis. El resultado sigue siendo correcto, solo con paréntesis de más.

VEREDICTO: APROBADO
