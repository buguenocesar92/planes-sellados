**Revisión ronda 1 — r9-multicourier-superficies**

Sin ítems de CAMBIOS. Contrasté el plan contra el código real de los 17 archivos de los 5 commits y contra `verificacion.txt`.

**Cumplimiento por tarea**
- **Tarea 1 (vistas):** `ShipmentView` trae las 16 claves en el orden del plan y no expone id interno, `external_id`, teléfono, correo, dirección, `label_path` ni `label_source_url`. `trackingUrl` solo pasa con `https://` y `FILTER_VALIDATE_URL`; `hasLabel` y `recipientName` respetan el depurado. `CourierAccountView`, `LabelFile` (sin `toArray()`) y `Rate::toArray()` están conformes, y el constructor de `Rate` no cambió.
- **Tarea 2 (policies y permisos):** las dos policies usan los siete permisos literales con el patrón `AuthUser` + `HandlesAuthorization`. `RolesSeeder` los crea y se los da solo a `administrator`. Las policies resuelven por convención: los tests «con permiso» pasan, lo que no ocurriría si la policy no se encontrara.
- **Tarea 3 (acciones):** las seis acciones autorizan con `Gate::forUser($actor)->authorize()` antes de llamar al courier o escribir. La búsqueda por ULID pasa por `Str::isUlid` y lanza `ModelNotFoundException`. `RequestShipment::handle` tiene exactamente los parámetros `actor, accountUlid, order, channel, courier, service`; el precio sale de la re-cotización del servidor, y una elección incompleta o no cotizada lanza `InvalidArgumentException` sin emitir. `ListShipments` acota `perPage` a 1..100 y ordena por `created_at` e `id` descendentes.
- **Tarea 4 (webhook):** `ReceiveCourierWebhook` es el traslado literal de la lógica anterior del controlador (comparado contra el diff). El controlador conserva tamaño, cuenta, token y JSON, devuelve las mismas respuestas y ya no menciona `CourierWebhookReceipt`, `SyncShipmentStatus` ni `Shipment::`.

**Verificaciones (`verificacion.txt`)**
- Están todas las marcas del plan, con rojo previo por tarea y `exit=0` en los verdes.
- La suite final da 254 passed; PHPStan `[OK] No errors`; Pint `passed`.
- `red-team-fuzzer` da 0 ALTO; el único MEDIO es `DownloadShipmentLabel.php:87`, que no pertenece a este cambio.
- `universal-pattern-detector` da 0 ALTO y 0 MEDIO; los 14 BAJO son sugerencias de patrón que el plan ya descartó.
- La salida es coherente con el código: los tests que figuran en verde corresponden a lo que hay en el árbol.

**Tests y alcance**
- Ningún commit toca `tests/`; los tests de aceptación están intactos.
- No hay rutas, controladores nuevos, dependencias ni nada fuera de alcance. El único extra es renombrar el método privado `cuenta()` a `account()` en el controlador, inocuo.
- No hay secretos ni datos del destinatario en logs, mensajes de excepción ni vistas.

**Observaciones no bloqueantes**
- `app/Shipping/Data/CourierAccountView.php:9-14`: al docblock le falta la nota de que no extiende `Spatie\LaravelData\Data` (el plan la pide «en las vistas»; solo está en `ShipmentView`). Es una línea de comentario; conviene agregarla en el próximo toque.
- En las acciones, la cuenta o el envío se buscan antes de autorizar, así que un actor sin permiso distingue «no existe» (404) de «existe» (403). Es inherente a autorizar sobre la fila y los ULID no son adivinables; tenerlo presente cuando las superficies traduzcan estas excepciones a HTTP.
- Las policies tipan `Illuminate\Foundation\Auth\User`. Cuando llegue el guard de cliente (U7), un actor que no extienda esa clase dará `TypeError` en vez de denegar. Hoy está fuera de alcance, pero hay que resolverlo en ese carril.
- El CHANGELOG lleva una subsección de tres viñetas en lugar de «una línea»; el contenido es el pedido.

VEREDICTO: APROBADO
