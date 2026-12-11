## Revisión de `seg-tel-f1f3-r3` (ronda 1)

**Qué cumple:** las seis tareas se ven en el diff y en el log de commits.

- **Tarea 1:** la migración es aditiva, con el índice único y el `down()` pedido.
- **Tarea 2:** se eliminó toda la caché del alta. `RegistroEnCurso` se borró junto con su `catch` y sus tests. Los tests cubren i1, i2, i3 (por los dos caminos), i4, i5 e i7.
- **Tarea 3:** el test r5 tiene un rojo registrado que muestra `[200, 200]` frente a lo esperado `[200, 401]`, y luego el verde.
- **Tareas 4, 5 y 6:** p4 fija la expresión cron completa `5 1 * * *`, la línea del CHANGELOG está y `APP_URL` quedó fijo en `phpunit.xml`.

**Desvíos aceptados:**
- **i2 con `DB::beforeStartingTransaction`** en vez de `Incidente::creating`. El motivo es correcto: dentro de la transacción, el rollback del savepoint borraría al «ganador».
- **i6 omitido**, porque `clave_de_envio` es obligatoria en el Data. Está anotado en `reporte.md`.

**Verificación:** según `verificacion.txt`, la Pest final repetida dio 1351 pasados y salida 0. PHPStan, `red-team-fuzzer` y `universal-pattern-detector` salieron en 0, sin hallazgos ALTO ni MEDIO. No quedan bloques sin cerrar. El rojo final anterior quedó superado por la Tarea 6.

## CAMBIOS

1. **`app/Services/Despacho/RegistroDeIncidenteEnSala.php:61` — el filtro del `catch` no distingue índices.**
   - **Qué está mal:** con MariaDB, el mensaje de `UniqueConstraintViolationException` incluye el SQL completo (`… (Connection: mariadb, SQL: insert into incidentes (folio, …, clave_de_envio_hash, …))`). Por eso `str_contains($mensaje, 'clave_de_envio_hash')` es verdadero en **cualquier** choque único del INSERT del alta.
   - **Por qué el test no lo detecta:** i7 pasa solo porque arma una excepción con SQL `insert into incidentes`, sin lista de columnas, algo que nunca ocurre en producción.
   - **Mismo defecto en el modelo, ya existente:** `app/Models/Incidente.php:309` (`str_contains(…, 'folio')`). Ahora cada choque de la clave de envío dispara además dos reintentos de folio inútiles.
   - **Corrección:**
     - Comparar contra el nombre del índice, que no aparece en el SQL: `str_contains($error->getMessage(), 'incidentes_clave_de_envio_hash_unique')`. Alternativa: leer `$error->errorInfo[2]`, que no trae el SQL.
     - Lo mismo en `Incidente::save()`, con `'incidentes_folio_unique'`.
     - Reescribir i7 para que la excepción simulada lleve el SQL real con la columna `clave_de_envio_hash` en la lista del INSERT y la clave del folio (`for key 'incidentes_folio_unique'`). Ese test debe fallar con el código actual.
     - Agregar un test que mida que un choque de `clave_de_envio_hash` no reintenta el folio: un solo `insert into incidentes` del alta, contado con `DB::listen`.

2. **`app/Services/Despacho/RegistroDeIncidenteEnSala.php:83` — la búsqueda previa ignora la papelera.**
   - **Qué está mal:** `Incidente` usa `SoftDeletes`, así que `Incidente::query()->where('clave_de_envio_hash', …)` no ve un incidente borrado. El índice único, en cambio, sí lo cuenta.
   - **Cómo falla:** el operador reenvía el borrador (que dura 2 h) después de que el administrador mandó ese incidente a la papelera. El INSERT choca, la relectura del `catch` devuelve `null` y se relanza `UniqueConstraintViolationException`, lo que da un 500.
   - **Corrección:**
     - Usar `Incidente::withTrashed()` en `previoDeLaClave`.
     - Si el previo está borrado (`trashed()`), lanzar `ClaveDeEnvioReutilizada`, que da un 409 y hace que el modal rote la clave. No devolver el incidente borrado.
     - Agregar un test en `tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php`: registrar, hacer `delete()` y registrar de nuevo con la misma clave y el mismo cuerpo. Debe lanzar `ClaveDeEnvioReutilizada` y dejar `Incidente::withTrashed()->count() === 1`.
     - Agregar también el caso HTTP en `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php`, que debe responder 409.

3. **`CHANGELOG.md:10` (entrada «Telefonía del 1511 (segunda casa, F1-F3)», sección «Sin publicar») — el CHANGELOG se contradice.**
   - **Qué está mal:** sigue diciendo «La clave de envío del alta en sala vale 150 minutos (más que el borrador de 2 h) y se reserva con un marcador «en curso» antes de crear el incidente». Ese mecanismo ya no existe, y la línea nueva de la línea 9 dice lo contrario en la misma sección sin publicar.
   - **Corrección:** borrar esa oración de la entrada F1-F3 y dejar el resto intacto.

VEREDICTO: CAMBIOS
