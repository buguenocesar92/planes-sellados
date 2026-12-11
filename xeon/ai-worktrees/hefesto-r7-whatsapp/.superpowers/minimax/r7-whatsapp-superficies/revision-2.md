Estoy cerrando la revisión de la ronda 2. Ya contrasté el diff incremental con `verificacion.txt` y falta decir el veredicto.

## Ítem de la ronda anterior

1. **`RevokeConsent.php` (revocar una fila ya revocada): corregido.**
   - **Código:** el atajo `if (! $consent->isActive()) { return ConsentView::fromModel($consent); }` quedó después de `Gate::forUser($actor)->authorize('revoke', $consent)` y antes de `revokeByHash`. Es la corrección pedida, en el lugar pedido. Una fila ya revocada devuelve su vista sin tocar el consentimiento vigente posterior.
   - **Test:** `tests/Feature/WhatsApp/RevokeConsentYaRevocadaTest.php` sigue el recorrido pedido (opt-in, revocar, nuevo opt-in, revocar la primera otra vez). Afirma lo exigido:
     - el mismo `id` y el mismo `revokedAt`;
     - `active` falso en la vista devuelta;
     - la segunda fila sigue vigente;
     - queda exactamente un consentimiento vigente.
   - **Verificación:**
     - Rojo registrado en `verificacion.txt:978-1002`: falla en el `isActive()` de la segunda fila (`Failed asserting that false is true`).
     - Verde en la línea 1003.
     - Tanda final repetida: 190 passed, PHPStan `[OK] No errors` y Pint passed (`verificacion.txt:1284-1296`).
     - El rojo falla donde se esperaba, así que el test detecta el defecto.

## Alcance
El diff incremental toca solo `RevokeConsent.php` y el test nuevo. No cambió ningún test existente, ruta, dependencia ni secreto.

## Observaciones heredadas (sin cambios, no bloquean)
- `RevokeConsent` hace el `findOrFail` antes de la autorización, como manda el plan. Los controladores de U7 deberían responder igual a «no existe» y a «sin permiso».
- `MessageView` usa `''` como respaldo si `created_at` es nulo. No ocurre con filas reales.

VEREDICTO: APROBADO
