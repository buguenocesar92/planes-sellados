Reviso el diff de la ronda 4 contra el plan sellado y contra la salida de `verificacion.txt`. Ya terminé de revisarlo.

**Resultado: no hay cambios pendientes.** No queda ningún ítem abierto de la revisión 3, que ya estaba aprobada.

**Tarea 1** (`app/Http/Middleware/SnapshotDeLivewireBienFormado.php`):
- **Orden:** primero se comprueba la forma de todo y después los checksums (`:66-72`). Una petición malformada no calcula ningún HMAC y responde 404; la forma gana sobre el checksum. La comparación se corta en el primer checksum que no coincide (`:183-201`).
- **Comparación:** usa `hash_equals(Checksum::generate($copia), $recibido)` sobre una copia sin la clave `checksum`. Nunca llama a `Checksum::verify()`, que es la que alimenta el limitador nativo. `generate()` en `vendor` 4.4.10 quita `memo.children` igual que Livewire.
- **Cobro:** un solo `RateLimiter::hit()` por petición, con la misma llave y ventana que ya tenía lo malformado. Responde 419, o 429 al pasar el cupo. Una petición válida no consulta ni toca ningún contador.
- **Decodificación:** cada snapshot se decodifica una sola vez y lo usan la guardia de forma y la del checksum. Los diferidos `__lazyLoad` también se cubren. No hay estado en propiedades, así que no hay riesgo con Octane.
- **Docblock:** incluye el riesgo aceptado de la Decisión 7, el caso sin cabecera `X-Livewire` y la nota de que no se registra el snapshot ni el checksum.

**Tests:**
- `ChecksumDeLivewirePorNatTest.php` coincide exactamente con el texto de 1a.
- La prueba de 1b quedó reemplazada tal como pide el plan.
- Los tests prueban el comportamiento de verdad: el limitador nativo está encendido, se comprueba que la llave nativa queda en 0, que la llave propia cobra por red con IPv6 por /64, que cada petición cobra una sola vez y que el cupo se comparte con lo malformado.

**Tarea 2:** `config/seguridad.php` solo cambia el comentario, sin tocar claves ni valores. La sección nueva en `docs/seguridad/limites-de-intentos.md` cubre todo lo que el plan pide. La entrada de `CHANGELOG.md` está bajo «Seguridad», en la sección sin publicar.

**Verificaciones**, contrastadas con el diff:
- El rojo de la Tarea 1 con la ruta `_planes` (línea 308) falla por la razón esperada: la petición válida recibe 429 de Livewire. Los cuatro candados de regresión ya pasaban en rojo, como el plan permite.
- Salen con código 0 el verde de la Tarea 1 (`_planes`), la Tarea 2, la suite final, PHPStan (sin errores), Pint (4 archivos) y los dos escáneres (0 ALTO, 0 MEDIO).
- Los bloques que usan la ruta vieja `_plans` son residuos ya aceptados en la revisión anterior. Su par con el texto exacto del plan está en verde.

**Alcance y seguridad:** no se tocó `vendor/`, `composer.*`, `bootstrap/app.php`, `RedDeOrigen`, `LimiteDeIntentos` ni ninguna otra prueba. No hay inyección, IDOR, SSRF ni secretos en el diff.

VEREDICTO: APROBADO
