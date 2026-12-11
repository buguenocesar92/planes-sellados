| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | `app/Console/Commands/PurgeShippingPersonalData.php` | 68–75 | Si falla el borrado de la etiqueta, se ignora el resultado y se marca el envío depurado; el archivo con datos personales puede quedar sin referencia para reintentar su eliminación. | 9/10 |
| 2 | 🟡 MEDIUM | `app/Shipping/Jobs/DownloadShipmentLabel.php` | 87–96 | El límite de tamaño se aplica después de descargar y leer el cuerpo completo, por lo que una respuesta enorme aún puede consumir red y almacenamiento temporal. | 9/10 |
| 3 | ⚪ LOW | `routes/api.php` | 63–65 | La ruta del webhook incluye `mfa`, en contra del contrato sellado, que exige omitirlo; el test que comprueba que no requiere segundo factor no detecta que el middleware siga declarado. | 10/10 |

1. `app/Console/Commands/PurgeShippingPersonalData.php:68-75` — Comprueba que el archivo exista y que `delete()` haya tenido éxito antes de borrar `label_path` y marcar `pii_purged_at`; si falla, conserva la referencia y reporta el error para reintentar.

2. `app/Shipping/Jobs/DownloadShipmentLabel.php:87-96` — Descarga la respuesta en streaming con un límite de bytes aplicado durante la lectura; interrumpe y descarta al excederlo. Añade una prueba que confirme que la descarga se detiene al superar el máximo, no solo que se omite guardar el cuerpo.

3. `routes/api.php:63-65` — Quita `mfa` del middleware de esta ruta y conserva `throttle:courier-webhooks`; añade una comprobación que asegure que la ruta no registra ese middleware.

Los dos puntos de la revisión anterior quedaron corregidos: ambos tests existen y `ShippingSurfacesTest` y `ShippingPurgedLabelTest` aparecen aprobados en la verificación final.

VEREDICTO: CAMBIOS
