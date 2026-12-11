**Revisión ronda 1 — shared-1272-piso (1.27.2)**

Revisé el diff contra el plan sellado y contrasté `verificacion.txt` con el código.

**Tarea 1: piso en `created_at`.** Cumple.
- `Bitacora::alDiaConPiso` (`src/Privacidad/Bitacora.php:82-93`) tiene el cuerpo literal que pide el plan y el docblock con el porqué y la nota de privacidad.
- `truncarMarcasFinas` ahora trabaja fila por fila y por `id`, con `Schema::hasColumn` para `created_at`. Solo escribe cuando el valor cambia, y el docblock cambió como pide el plan.
- En `AplicarRetencion.php:313-325` y en `Supresiones.php:298-310`, `created_at` se lee siempre de la base con `newQueryWithoutScopes()->toBase()->value()`. Si la columna o el valor es `null`, no hay piso.
- El comando calcula el objetivo con `alDiaConPiso` y solo cuenta las columnas que cambian, así que sigue siendo idempotente.
- Las expectativas `'00:00:00'` existentes no se tocaron. `sinMarcasFinasEnLoAgrupado` acepta ahora la tercera condición.
- Los tests de `alDiaConPiso` cubren los 5 casos y comprueban que los argumentos no cambian.
- Los tests del mismo día (supresión y retención) están dentro de su `describe` y afirman por `id` y con `fresh()`.
- En el rojo, el test de piso esperaba 5 marcas y el de medianoche 3; en el verde ambos esperan 4. Comprobé que 4 es lo correcto: el comando cuenta filas, el `beforeEach` siembra 3 y cada test suma 1. El rojo era genuino de todos modos, porque los valores también fallaban (00:00:00 en vez de 09:40:10).

**Tarea 2: zona horaria de la frontera.** Cumple.
- `Carbon::instance(...)->setTimezone(now()->getTimezone())->startOfSecond()` (`Bitacora.php:331`) clona el valor y no muta `$desde`. Tiene el comentario del porqué.
- El test sigue el guion del plan. Su rojo es el correcto: la referencia no quedaba nula.

**Tarea 3: más marcas finas.** Cumple, y el orden rojo → verde se ve en `verificacion.txt`: primero `revocado_en` en rojo, después el techo en rojo, después (a) y (b) en rojo. En (a) el consentimiento se truncaba porque el comando todavía usaba `MARCAS_FINAS`, lo que confirma que el test prueba lo que debe.
- `MARCAS_FINAS` tiene las 5 columnas.
- `truncarMarcasFinas` agrega `where($columna, '<=', now())`.
- El comando usa una constante propia, `MARCAS_REPARABLES`, con su docblock, y salta en PHP las marcas futuras con `continue`.
- `sinMarcasFinasEnLoAgrupado` usa una lista explícita, y hay un test aparte con `toEqualCanonicalizing`.
- El consentimiento del test tiene los mismos campos que `ConsentimientoTest.php:68`.

**CHANGELOG.** Hay una sección `[Sin publicar]` nueva para la 1.27.2 con las 4 subsecciones pedidas, y la `[1.27.1] - 2026-12-04` queda cerrada. Se quitó la línea «Se publicará como 1.27.1» de esa sección, lo que es coherente con publicarla.

**Verificación final según `verificacion.txt`:**
- `pest`: 744 pasados, 7 saltados, 1 *risky*, código de salida 0.
- `phpstan`: sin errores.
- `pint`: pasa.
- `red-team-fuzzer`: 0 hallazgos.
- `universal-pattern-detector`: 0 altos y 0 medios; solo olores de tamaño de clase y de método, de categoría BAJO.

La corrida de MariaDB le corresponde al arquitecto, según el plan.

**Seguridad.** No hay inyección: los nombres de columna salen de constantes, no del usuario. Tampoco hay IDOR, SSRF ni secretos. El piso solo copia el `created_at` que ya está en la misma fila, así que no agrega ningún instante nuevo. No encontré cambios fuera de alcance.

**Observaciones que no bloquean** (no las exige el plan):
- `tests/Privacidad/VentanaDeAnonimizacionTest.php:566`: `$marca->equalTo($creado)` con `$creado === null` compara contra `now()` (así lo resuelve Carbon). Hoy no afecta porque todas las tablas tienen `created_at`. Lo más robusto sería `($creado !== null && $marca->equalTo($creado))`.
- `src/Privacidad/Console/RepararAnonimizacionesCommand.php:204`: el docblock de `marcasFinas` todavía dice «que no esté a las 00:00:00». Quedó desactualizado con el piso.
- Las verificaciones en verde de cada tarea se corrieron todas al final, no antes de cada commit. Igual existen, y salieron con código 0.

VEREDICTO: APROBADO
