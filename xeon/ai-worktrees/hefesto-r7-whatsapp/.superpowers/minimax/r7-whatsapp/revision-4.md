Ronda 4: no encontré cambios pendientes.

**Ítems de la revisión 3:**

1. **El aviso quedaba atascado en `sending`**: corregido.
   - En `app/WhatsApp/Jobs/SendWhatsAppMessage.php:99-122`, si el driver lanza una excepción, la fila vuelve a `queued` y la excepción se propaga para que el worker reintente. No se guarda el mensaje de la excepción en ningún lado.
   - Cuando ya no quedan intentos, `failed()` (`:171-192`) cierra como `failed` tanto las filas en `sending` como las que están en cola.
   - `tests/Feature/WhatsApp/AvisoQueSeCaeTest.php` cubre los tres casos: el aviso vuelve a la cola, se reprocesa con éxito (el driver falso registra un solo envío) y, agotados los intentos, queda `failed` con `failed_at`.

2. **La marca de vigencia se podía elegir a mano**: corregido.
   - `active_phone_hash` ya no es asignable (`app/Models/WhatsAppConsent.php:46-60`).
   - Al crear, el modelo la calcula siempre desde `phone_hash` (`:78-80`).
   - `ConsentimientoVigenteUnicoTest.php:110-123` prueba que, aunque se pase otro valor o `null`, el índice único sigue rechazando el duplicado.
   - La baja cierra todas las filas vigentes del número y borra su marca (`ConsentRegistry.php:132-145`).

**Verificaciones** (comparé `verificacion.txt` con el diff y los tests):
- Hay una corrida en rojo antes del fix (líneas 8492-8566: 3 fallos en los tests nuevos). Después, la carpeta `tests/Feature/WhatsApp` pasa entera.
- Pint `--test` pasa.
- PHPStan da `[OK] No errors`, con salida 0. La corrida anterior que había salido con 1 se repitió en verde.
- La corrida final de Pest da 735 pasadas, 23 saltadas y 1 riesgosa, sin fallos. La riesgosa es un test del generador, ajeno a WhatsApp.
- `red-team-fuzzer`: 0 hallazgos altos y 0 medios.
- `universal-pattern-detector`: solo 4 hallazgos bajos de estilo (métodos largos, un `match`, parámetros largos). No exigen cambios según el plan.

No hay cambios fuera de alcance, ni secretos, inyección, IDOR o SSRF en lo nuevo.

VEREDICTO: APROBADO
