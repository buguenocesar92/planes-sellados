1. **`app/WhatsApp/Jobs/SendWhatsAppMessage.php:62-69, 99-103, 148-159`** — Si `gateway->send()` u otra operación lanza una excepción, la fila queda en `sending`. El reintento solo reclama filas `queued`, así que termina como éxito sin volver a procesarla; `failed()` tampoco la recupera y queda atascada. Permite que los reintentos vuelvan a reclamar la fila y que, al agotarse, `failed()` la marque como `failed`. Añade una prueba con una excepción del gateway que compruebe el reintento y el estado terminal.

2. **`app/Models/WhatsAppConsent.php:58, 75-78`** — `active_phone_hash` es asignable y el hook solo lo corrige cuando viene `null`. Un `create()` con otra marca permite dos consentimientos activos para el mismo número, eludiendo la unicidad añadida. Excluye la marca de asignación masiva y asígnala siempre desde `phone_hash` para consentimientos vigentes; prueba que un valor proporcionado no permita duplicados.

VEREDICTO: CAMBIOS
