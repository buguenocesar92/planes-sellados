**Revisión ronda 1 — seg-filament-512-limite**

La implementación cumple el plan salvo una aserción débil en el test l1; no pude ejecutar nada, así que contrasté `verificacion.txt` con el diff y el código.

Lo que está bien:
- **Middleware** (`app/Http/Middleware/SnapshotDeLivewireBienFormado.php:36-44`): lo bien formado sale por `$next` sin tocar el limitador, la llave usa `RedDeOrigen::de()`, y `hit()` decide 429 o 404 con `$intentos > $maximo`. El docblock recoge las tres decisiones.
- **l2 y l3**: prueban el /64 compartido, el /64 ajeno con cupo propio y el conteo exacto N → 404, N+1 → 429.
- **Checksum inválido**: usa un snapshot real de `Ingresar`, cambia solo el `checksum`, fija 419 y comprueba que el limitador de Livewire sube a 1 y el nuestro queda en 0. La llave coincide con `Checksum::rateLimitKey()` del vendor.
- **Centinela**: si el proveedor recibiera `'no-es-texto'`, `['no-es-texto']` autenticaría y el test fallaría; el control con el string sí entra.
- **Verificaciones**: el rojo de la Tarea 1 falla exactamente en l1 y l2; los verdes de las tareas 1, 2 y final usan los comandos del plan y salen con 0. PHPStan sale sin errores, `red-team-fuzzer` con 0 hallazgos y el diff de vendor/composer vacío. Los 14 MEDIO de `universal-pattern-detector` son de `public/js/filament/**`, ajenos al diff.
- **Alcance**: tres archivos, dos commits con los mensajes del plan, sin secretos ni cambios fuera de alcance.

Cambios pedidos:

1. `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:127` — el test l1 no prueba que la actualización válida «pasa», que es lo que exige el plan. Solo afirma `not->toBe(429)->not->toBe(404)`, así que un 500 o un 419 también lo dejan en verde. Tampoco comprueba que la petición válida no tocó el limitador. Corrección exacta:
   - Reemplazar la línea 127 por el estado exacto: `$valida->assertOk();`. Si el estado real medido no es 200, usar el helper `enviarActualizacionLivewireDesde()` de `GateMfaLivewireTest.php`, como sugiere el plan, hasta obtener una actualización que pase de verdad; no fijar un código de error.
   - Añadir después: `expect(RateLimiter::attempts(llaveDelLimiteMalformado('127.0.0.1')))->toBe(3);` (los tres malformados previos, sin sumar la válida).
   - Repetir las cinco verificaciones `final` del plan, idénticas, sobre el estado final, con los escáneres al final.

VEREDICTO: CAMBIOS
