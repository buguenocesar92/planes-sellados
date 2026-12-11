Estoy esperando el resultado de la extracción de marcas de `verificacion.txt` y de la comparación literal de los tests contra el plan; el código fuente del carril ya lo leí completo.

Sigo esperando el recorrido de `verificacion.txt` (cuatro tramos en paralelo, porque en esta sesión no hay búsqueda por regex); el código, los tests y la documentación ya están contrastados contra el plan.

**Revisión ronda 1 — `traductor-estado` (carril 4b)**

Sin ítems de cambio. El código, los tests y la documentación cumplen el plan, y la última corrida de cada comando exigido sale 0.

Limitación de esta revisión: no había shell ni búsqueda por regex. No pude ejecutar `diff` ni `git`, y `diff.patch` no lo abrí. `verificacion.txt` (8210 líneas) se recorrió entero por tramos con subagentes de lectura y solo leí yo las líneas 1-40 y 8120-8210. Los tests los comparé contra el plan leyéndolos, no con `diff`.

**Código contra el plan**
- **`FormaDeEstado` / `ErrorDeForma`**: firma, orden de entidades y campos, `clave`/`sintetica`, `coleccion` vacía en `raiz`, política `nulo` y los seis códigos de error coinciden con las decisiones 2 a 5. Un anulable sin original va a `sinOriginal()`.
- **`Cargador`**: valida todo antes de escribir y escribe en una transacción. Primero las claves del estado, luego los registros. Conversión por tipo, regex de instante con `.000Z`, `json_encode` sin escapar Unicode ni barras, rutas con nombres originales y los siete códigos coinciden con la decisión 6.
- **`Proyector` y `Canon`**: coinciden con las decisiones 7 y 8 (orden por clave, `omitir` frente a `null`/`ambiguo`, decimal sin fracción a entero, colección ausente como vacía).
- **Runtime autocontenido**: el único `use` es `Illuminate\Database\ConnectionInterface`, y no menciona `Generador\` fuera de la línea `namespace`.
- **`EstadoEmitter`**: cinco rutas, solo cambia la línea `namespace`, esquema con `var_export`. `Compilador` no aparece en ningún commit del rango según `log.txt`.
- **`nucleo.py`**: `vistos` se construye en el mismo orden que `campos`, con las clases ordenadas.
- **`EstadoPosTest`**: es medición, no compuerta. Se omite o falla con `TRADUCTOR_EXIGIR_POS=1`, afirma solo las tres cosas del plan y la medición guarda códigos y rutas sin índices, sin valores.
- **Ronda 2**: `test_observar_modulo.py` y `test_observar_cli.py` quedaron como el plan indica.

**Tests**
- `apoyo.php`, `FormaDeEstadoTest.php` y `EstadoTest.php` coinciden con el plan.
- `test_observar_vistos.py` solo difiere en la aserción partida en tres líneas por `ruff format`, que el plan permite y `reporte.md` anota.
- Prueban comportamiento real: ida y vuelta sobre sqlite, rollback comprobado con el canon de antes y después, nombre hostil como dato, `php -l` vía `Process`.

**Seguridad**
- Nombres originales, valores de enum y tablas llegan al código emitido solo dentro de `var_export`.
- Tablas y columnas pasan por el constructor de consultas, sin SQL crudo.
- No hay secretos, ni red, ni `exec`/`eval` en runtime o tests.

**`verificacion.txt` contrastado**

| Comando | Última corrida |
|---|---|
| Rojos de las tareas 1 a 4 | salida 1, 2, 2 y 2 |
| `pytest tests/traductor` (repetido en ronda 2) | 0 — 471 pasan, 15 omitidos |
| `ruff check .` y `ruff format --check .` | 0 (tras un 1 inicial cada uno por la línea larga, repetidos letra por letra) |
| `mypy` | 0 |
| Pest `FormaDeEstadoTest` / `EstadoTest` / directorio `Estado` | 0 — 32 / 135 / 167 aserciones |
| Pest `EstadoPosTest` con `TRADUCTOR_EXIGIR_POS=1` | 0 — 3 aserciones |
| Pest `tests/Generador/Traductor` | 0 — 1766 aserciones |
| Pest `--testsuite=Generador` | 0 en ronda 2 (línea 7711), tras el 1 de `ImportadorNoViajaAProyectosTest` |
| PHPStan | 0 — `[OK] No errors` |
| `pint --test` | 0 |
| `pytest` completo de data-py | 0 — 1351 pasan, 15 omitidos |
| `red-team-fuzzer .` | 0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 — 0 ALTO, 0 MEDIO, 162 BAJO |
| grep de `CARGA_`, atribución, `dentro-del-alcance-ronda2` | 0 |
| `git status --porcelain -- data-py docs generador tests traducciones` | 0, sin salida |

No hay marcas `VERIFICAR-RETIRADO`, ni bloques sin `fin`, ni asignaciones `CARGA_MAX`/`CARGA_MIN`. `log.txt` muestra un commit por tarea, mensajes en español, sin atribución y con archivos dentro del alcance.

**Observaciones que no bloquean**
- La suite `Generador` informa «1 risky» en las dos rondas. No está en `tests/Generador/Traductor` (esa corrida no lo trae), así que es ajeno al carril.
- `Proyector::original()` devuelve el valor del IR tal cual si no está en el mapa. Solo ocurre con una base alterada fuera del cargador; conviene que el carril 4c lo trate como error.
- La medición del POS (63 de 63) es sobre sqlite en memoria, no MariaDB; `README.md` y `reporte.md` ya lo dicen.

VEREDICTO: APROBADO
