**Revisión ronda 1 del carril `import-emisores-ui`: apruebo.**

Revisé el diff completo contra el plan sellado y contrasté `verificacion.txt` con el código y los tests.

**Lo que cumple el plan:**
- **Archivos compartidos:** `ArchivoEmitido`, `Emisor`, `Nombres` y `ErrorDeEmision` son idénticos al texto del plan.
- **`ReglasUi`:** tiene todos los métodos pedidos. Los patrones de validación usan `/D` y no hay efectos laterales.
- **Goldens:** los 18 coinciden con los bloques del plan (policies, recursos y páginas, `MigracionesTest`/`ModuloTest`, Python). Todos terminan en `\n`.
- **Tests:** son los del plan. La única diferencia está en `EmisoresUiSinEfectosTest.php:24`: `'exec'.'('` y `'system'.'('` están partidos en dos literales para que `red-team-fuzzer` no los marque. La búsqueda resultante es la misma, así que lo acepto.
- **Seguridad y defensa en profundidad:**
  - Todo nombre se revalida antes de entrar al código emitido: entidades con `Nombres::snake`, campos y tablas con `identificador`, enums y estados con `valorEnum`.
  - El nombre libre del módulo solo entra con `var_export`, y en Python con `json_encode`.
  - Las columnas cifradas no se pueden buscar ni ordenar, y el formulario nunca muestra la primaria, el tenant, el estado ni los `_hash`.
  - Una transición con MFA exige `Gate::has && Gate::allows`, y lo prueba la carga real, también con super_admin.
  - Ningún campo personal, cifrado ni hash sale a Python.
  - Los emisores no escriben a disco ni lanzan procesos, y hay un test que lo asegura.
- **Proceso:**
  - Las tareas 1 a 5 tienen su rojo registrado antes del verde (exit 1 o 2) y su PHPStan `[OK]`.
  - En la tarea 6, `pest tests/Generador/Importador` pasa (125 tests, 518 aserciones, 0 fallos).
  - `--testsuite=Generador` pasa (exit 0, 0 fallos). Tiene 1 test "risky" que no es de este carril.
  - PHPStan y Pint pasan. Los escáneres no encuentran nada alto ni medio.
  - Las ~690 advertencias vienen del `.env` que falta en el worktree, no del código.
- **Alcance:** el diff solo toca archivos listados en el plan.

**Observaciones que no bloquean:**
1. **Palabras reservadas:** los nombres de entidad y de campo no se comprueban contra palabras reservadas de PHP o Python. Una entidad `List` o un campo `from`/`class` pasarían `Nombres::snake`/`identificador` y generarían código que no compila. El plan no lo pedía; debería bloquearlo `ValidadorIr` (carril 1) o una regla nueva en `ReglasUi`.
2. **Choque en `models.py`:** una entidad llamada `BaseModel`, `ConteoEntidad` o `MetricasModulo` taparía las clases que ese archivo ya define. Es el mismo frente que el punto anterior.

VEREDICTO: APROBADO
