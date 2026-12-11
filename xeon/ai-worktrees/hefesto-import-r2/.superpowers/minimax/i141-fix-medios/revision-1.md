No encontré problemas que bloqueen: las tres tareas implementan lo que pide el plan, y la única diferencia con los tests de aceptación la autorizó el arquitecto por escrito.

**Tarea 1: fórmulas del IR (Python y PHP)**
- `ir_validation.py` (`_Grammar`, `ARITY`, `MAX_DEPTH`) y `ValidadorIr.php` (`gramaticaExpr`, `gramaticaTermino`, `gramaticaFactor`, `gramaticaEsperar`, `gramaticaOperador`, `ARIDAD`, `ANIDAMIENTO_MAXIMO`) coinciden con B1 y B2. Las dos versiones calculan igual la posición de cada token: Python con `m.start(kind)` y PHP con `$posicion - strlen($texto)`.
- Las 6 fixtures, `esperados.json` y los tests de Python, del overlay y de Pest son los del plan.
- **Única desviación:** en `tests/Generador/Importador/ValidadorIrTest.php`, del test «el validador y CompiladorDeRegla aceptan las mismas fórmulas», falta el caso `str_repeat('-(', 17)…`.
  - Ese caso anida 34 niveles. El validador lo rechaza por el tope de 32, pero `CompiladorDeRegla` no tiene tope, así que el test no podía pasar.
  - En la evidencia se ve primero el verde fallido (exit=1) y luego la repetición con exit=0.
  - Lo respalda `decisiones-t1.md`: el arquitecto reconoce el error del plan y autoriza quitar solo ese caso, enmendando el commit.
  - El rechazo por anidamiento sigue cubierto en las dos suites: 33 «-», 33 paréntesis y `-(` × 164. No lo cuento como cambio.

**Tarea 2: `.sql` con un dato malformado**
- `_SCAN`, `_FIRST_WORD`, `_blank_data_statements` y el reintento en `parse` son literales del plan.
- Un literal de datos sin cerrar da `ParseFailure` con la línea de esa sentencia, sin recuperar ningún DDL posterior: no se fabrican tablas desde datos.
- Si tras vaciar los datos el archivo sigue sin tokenizar, sale el error con la línea original.
- Ningún aviso ni mensaje de error lleva texto del dato; el test con `CENTINELA` lo comprueba.

**Tarea 3: nombres reservados**
- `Guardia::entidad` compara sin distinguir mayúsculas contra `RESERVADAS_PHP`.
- `Guardia::nombrePython` usa una lista exacta, con mayúsculas, idéntica a `keyword.kwlist`.
- Se llama solo en los dos puntos de `FastApiModuleEmitter.php` que indica B3, así que los módulos que solo emiten PHP no cambian.
- `GuardiaReservadasTest.php` es idéntico al plan. Sus tests que necesitan `uv` se ejecutaron: corren con `--fail-on-skipped` y la suite salió con exit=0.

**Alcance y seguridad**
- Hay exactamente 3 commits sobre `540ee348`, con los asuntos del plan, y tocan las 17 rutas permitidas, ni una más. Lo confirman `log.txt`, el diff y las dos comprobaciones finales.
- No se tocaron `CompiladorDeRegla.php`, `overlay.py`, `ModeloEloquentEmitter.php` ni `MigracionPortableEmitter.php`.
- No hay `ignore`, `noqa` ni `nosec`, ni secretos en el código.
- Sin riesgos de inyección: el validador sigue siendo una gramática cerrada que no evalúa nada, y la recursión queda acotada a 32 niveles.

**Evidencia en `verificacion.txt`**
- Todos los bloques están cerrados.
- Hay 4 rojos, todos con exit distinto de 0; el de la Tarea 3 salió con exit=2, que vale igual.
- Todos los verdes de tarea y finales terminan con exit=0.
- `red-team-fuzzer` informó 0 hallazgos altos.
- `universal-pattern-detector` solo dejó sugerencias de diseño (Extract Class); el plan ya decidió que no corresponde aplicar un patrón.
- El pytest final saltó 3 casos. La salida no dice cuáles, y el plan no exige `--fail-on-skipped` en pytest.

VEREDICTO: APROBADO
