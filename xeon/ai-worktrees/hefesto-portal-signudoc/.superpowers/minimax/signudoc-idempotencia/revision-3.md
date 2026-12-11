La implementación cumple con el plan sellado:

- [SignuDocClient.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/app/Services/Firma/SignuDocClient.php#L32-L35) define `SignuDocClient::claveDeIdempotencia(DocumentoFirmable $doc): string` con `'hp:'.hash('sha256', strtolower($doc->tenantUuid())."\n".$doc->referenciaDeFirma())` (67 caracteres) y [SignuDocClient.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/app/Services/Firma/SignuDocClient.php#L92) la envía en `Idempotency-Key` conservando `metadata.portal_ref` con la referencia original.
- [SignuDocClientTest.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/tests/Feature/Firma/SignuDocClientTest.php#L251-L278) y [EnviarAFirmaTest.php](file:///home/cesar/ai-worktrees/hefesto-portal-signudoc/tests/Feature/Firma/EnviarAFirmaTest.php#L80-L93) cubren los tres casos exigidos (tenants distintos con misma referencia generan claves distintas, mismo tenant en distinta capitalización y misma referencia generan la misma clave con prefijo `hp:` y largo 67, e idempotencia en `EnviarAFirmaTest`).
- La evidencia en `verificacion.txt` muestra ciclo rojo/verde de Pest (66 tests pasando), PHPStan sin errores y Pint limpio, sin cambios fuera de alcance.

VEREDICTO: APROBADO
