1. **`app/WhatsApp/ConsentRegistry.php:69-75, 114-129`** — En PostgreSQL, `lockForUpdate()` no bloquea una fila inexistente: dos altas simultáneas pueden crear consentimientos activos duplicados. Después, `revokeByHash()` revoca solo uno, así que una baja puede dejar otro vigente. Serializa las altas por `phone_hash` incluso cuando no hay fila —o impón unicidad de consentimiento activo—, revoca todos los activos y añade una prueba concurrente en PostgreSQL.

2. **`app/Models/WhatsAppMessage.php:125-130`** — `failed` no está en `RANGOS`, por lo que recibe rango `0`; un webhook retrasado de `sent`, `delivered` o `read` puede reemplazar un fallo y dejar `failed_at` incoherente. Trata `failed` como terminal (o resuelve estados usando sus timestamps) y prueba fallo seguido de un estado exitoso atrasado.

3. **`app/WhatsApp/TemplateCatalog.php:85-97`** — No verifica que cada valor sea `string` antes de llamar `trim()`, `mb_strlen()` y `preg_match()`. Un valor inválido como `null` o un arreglo produce `TypeError`, no la `InvalidArgumentException` prevista. Valida `is_string($valor)` primero, lanza la excepción prevista sin incluir el valor y agrega casos de prueba para tipos inválidos.

VEREDICTO: CAMBIOS
