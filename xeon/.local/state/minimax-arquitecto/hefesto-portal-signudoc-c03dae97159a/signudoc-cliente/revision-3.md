Revisión contra el plan sellado completada:

- **Tarea 1 (`config/signudoc.php`, `Firmante`, `DocumentoFirmable`, `SignuDocClient`, `.env.example`, tests):** cumple todos los contratos, validaciones previas a la red (`%PDF-`, `max_pdf_bytes`, 1..25 firmantes, regex de `envelopeId`), exigencia de `https://` fuera de `local`/`testing`, `withoutRedirecting()` y errores `RespuestaInvalida` sin filtrar cuerpo ni llave.
- **Tarea 2 (`SolicitudDeFirma`, `EstadoDeFirma`, `EnviarAFirma`, migraciones, SQL de `docs/migraciones/`, tests):** cumple el esquema sin datos personales de firmantes (Ley 21.719), aislamiento con `AcotadoAlTenant`, idempotencia por `tenant_uuid` + `referencia` sin retroceder estados ya avanzados y manejo de errores.
- **Tarea 3 (`VerificadorDeWebhook`, `SignuDocWebhookController`, `GuardarPdfFirmado`, ruta y limitador, tests):** verificación HMAC-SHA256 en tiempo constante con soporte de rotación (`webhook_secret_anterior`), ventana anti-replay de 300 s, tope de 64 KiB (413), deduplicación transaccional por `webhook_id`, filtrado de `auditChain` a hashes/secuencia/tipo/hora, ruta sin sesión ni CSRF con `throttle:signudoc-webhook` (120/min) y verificación de SHA-256 antes de guardar el PDF en el disco privado `uploads`.
- **Tarea 4 y verificación final (`docs/firma-signudoc.md`, `CHANGELOG.md`, PHPStan, Pint, Pest):** documentación completa sin secretos, PHPStan y Pint limpios, todos los tests de `Firma` y candados de arquitectura en verde sin regresiones sobre la línea base.

VEREDICTO: APROBADO
