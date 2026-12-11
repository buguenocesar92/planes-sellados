# Reporte del constructor — desviaciones del plan

## Tarea 3
- `tests/.../CierreYEstadoDeEquipoTest.php`: se agrega `Arranque::registrarAutoload();` antes de `beforeEach`. Pest evalúa el dataset `->with([...])` al recolectar (antes de `beforeEach`), el autoload del módulo aún no existía y `ClassLoader::addPsr4` no limpia su caché de clases ausentes: el test literal daba `DatasetMissing`. 
- `tests/.../Arranque.php`: `registrarAutoload()` calcula la raíz con `dirname(__DIR__, 4)` en vez de `base_path()`, porque a esa hora no hay aplicación.

## Tarea 5
- `LectorYValidadorDeRespaldoTest.php`, fila `id duplicado`: el plan esperaba solo `['customers[1].id:duplicado']`, pero al reemplazar el id `c2` por `c1` desaparece el cliente `c2` que referencia `assets[2]`; la regla del plan («un id inválido o duplicado no entra al conjunto de ids… lo que lo referencia informa `:referencia`») exige también `assets[2].customerId:referencia`. Se corrigió la expectativa de esa fila.
- `EstadoIncidente` (enum que el plan lista en la Tarea 6) se creó en la Tarea 5, porque el validador lo necesita para `incidents[i].status:valor`.

## Tarea 6
- `PlanDeImportacionTest.php`: se agrega `Arranque::registrarAutoload();` antes de `beforeEach` (mismo motivo que en la Tarea 3: `->throws(RespaldoInvalido::class, ...)` se resuelve al recolectar y deja la clase marcada como ausente en el `ClassLoader`).
- `PlanDeImportacion::desde` convierte cualquier `\InvalidArgumentException` al construir (por ejemplo una severidad que el validador no revisa) en `RespaldoInvalido('estado:invalido')`, sin valores del archivo.
