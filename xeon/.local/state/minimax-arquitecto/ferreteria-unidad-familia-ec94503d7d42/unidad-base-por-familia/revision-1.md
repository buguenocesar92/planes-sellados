Revisé el diff de las tres tareas contra el plan y no encontré nada que corregir. No ejecuté nada: me basé en el diff, el código del repo y `verificacion.txt`.

**Tarea 1 (migración nueva):**
- `api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php` coincide con el contenido exacto del plan. `up()` borra el índice con `DROP INDEX IF EXISTS` y `down()` lo vuelve a crear. La migración 000002 no se tocó.
- `MatrizDeVariantesTest.php`:
  - El import `use Illuminate\Support\Facades\DB;` está en orden alfabético (línea 11).
  - `test_una_ferreteria_tiene_una_base_por_familia` está antes de `gerente()`. Crea dos bases en la misma ferretería y consulta `pg_indexes`, así que prueba la restricción de verdad.
  - El error de la prueba de la bolsa está corregido: ahora usa `conUnidades($producto, $bolsa, $base, '1')`, con el comentario del plan.

**Tarea 2 (la derivada apunta a una base de su ferretería):**
- La regla de `unidad_base_id` en `StoreUnidadMedidaRequest.php:53-59` exige que la base exista, sea de la misma ferretería (`tenant_id`) y tenga `es_base = true`. `Rule` ya estaba importado y `usuario()` existe. Esto también cierra una vía para referenciar una unidad de otra ferretería (IDOR): antes la regla solo pedía que el id existiera.
- El mensaje cambió y las dos pruebas HTTP están igual que en el plan.
- En `test_una_unidad_base_no_declara_otra_base`, la base del contexto sí pasa la regla de existencia. El callback `after` llega a agregar el mensaje «es la base de su familia».

**Tarea 3 (textos):**
- Los 3 bloques «DECISION DE NEGOCIO PENDIENTE» se reemplazaron.
- También se actualizaron el docblock de `familiaDe`, el mensaje de la línea 91, el comentario de la factory y el párrafo de `docs/02`.

**Verificaciones:**
- `verificacion.txt` trae cada comando idéntico al del plan, cada bloque con su inicio y su fin.
- Las verificaciones rojas fallan donde debían: en la tarea 1 falta el archivo nuevo; en las tareas 2 y 3, `php -l` pasa y fallan los `grep`. Las verdes terminan con exit 0, y el diff las respalda.
- `red-team-fuzzer` y `universal-pattern-detector`: 0 hallazgos.
- `reporte.md` deja escrito que las migraciones y PHPUnit no se corrieron en local. Quedan para el CI del PR, que es donde se comprueba de verdad que las 3 pruebas pasan a verde.

**Alcance:** solo se tocaron las rutas del plan más el reporte y la evidencia. No hay columna `familia` nueva, ni cambios de frontend, ni secretos.

VEREDICTO: APROBADO
