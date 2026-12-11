## Revisión 3: `shared-ventana-desvinculacion`

**El único problema de la revisión 2 quedó corregido.** El test con fechas fijas ya no está.
- **El cambio:** `tests/Privacidad/VentanaDeAnonimizacionTest.php:57-62` usa ahora `$base = now()->startOfSecond()`, después `travelTo($base + 900 ms)` y `travelTo($base + 1 s + 200 ms)`. Es la corrección exacta que pedí. Las aserciones (`:65-66`) siguen iguales.
- **Por qué ya no se rompe con la fecha:** el `beforeEach` (`:47`) siembra la historia en el reloj real menos 3 días. La frontera ahora se calcula desde ese mismo reloj real, así que la historia siempre queda antes de la frontera, en cualquier fecha.
- **El escenario sigue siendo el mismo:** el reloj cruza el segundo entre `$desde` y `desvincular`, y eso era lo que había que probar.

**Qué muestra `verificacion.txt` después del commit 35b917c:**
- **Bloque 20, Tarea 1:** `pest VentanaDeAnonimizacionTest.php BitacoraDesvincularTest.php` termina con `exit=0`. Es el comando que pedí volver a correr.
- **Bloque 21, Pest completo:** 733 passed, 7 skipped, 1 risky, con `exit=0`.
- **Bloque 22, Pint:** `passed`, con `exit=0`.
- **Bloque 23, `composer test:mariadb`:** 731 passed, 9 skipped, con `exit=0`. También confirma el esquema y los 2 triggers del guardia.

Una sola cosa no se volvió a correr: PHPStan, red-team-fuzzer y universal-pattern-detector no se ejecutaron después de este commit, y sus últimos resultados son de la ronda anterior, todos en verde. No lo pido como cambio, porque el commit solo toca dos líneas de un archivo de test y no cambia tipos ni código de producción.

**Fuera de alcance:** nada. El diff incremental toca solo el test que estaba observado.

VEREDICTO: APROBADO
