## Revisión 2: `shared-ventana-desvinculacion`

**Lo que pedía la revisión 1:** ya está. `verificacion.txt` trae `universal-pattern-detector --with-semgrep --base dfeb487 .` con `exit=0` y `0 ALTO, 0 MEDIO, 10 BAJO`.

**Contraste del diff con el plan:**
- **Tarea 1:** `desvincular()` recibe `?CarbonInterface $desde` y calcula la frontera con `($desde ?? now())->copy()->startOfSecond()`. Las marcas `updated_at` y `resuelta_en` que sean `>= frontera` se truncan al día. La verificación revisa `Schema::hasColumn` y solo toca las filas que reciben el ref. El rojo de los tests es el que pedía el plan (`Unknown named parameter $desde`) y después quedan en verde.
- **Tarea 2:** `$instante` es la primera sentencia de la transacción en `AplicarRetencion` y en `Supresiones`. La persona se trunca con `toBase()` y se pasa `desde: $instante`. Los rojos fallan por la causa correcta (la evidencia con ref, la hora `12:00:04`). Los tests comprueban la invariante en las 5 tablas, la persona truncada y la solicitud acogida con su ref y las marcas a las 00:00:00.
- **Tarea 3:** el comando cuenta 1, 1, 3 y 2, no imprime referencias, no modifica nada al simular (lo compara con un volcado de las tablas) y es idempotente. Usa `desproteger`/`proteger` con `finally`, la constancia va sin titular y queda registrado en el ServiceProvider. No hay inyección: los nombres de tabla salen de una constante y los valores van por bindings.
- **Tarea 4:** el CHANGELOG cierra 1.27.0, abre 1.27.1 con «Seguridad», «Después de actualizar» y el riesgo residual. Los comentarios y el docblock están actualizados.
- **Tarea 5:** el candado sigue el mismo patrón que `CifrarTextoLibreCommand` y se toma antes de contar. La simulación no lo toma. Hay tests para la falla a mitad de camino (rollback y vuelta del guardia), el candado tomado y su liberación.
- **Verificación final:** Pest (733), PHPStan sin errores, Pint, red-team-fuzzer (0 ALTO) y `composer test:mariadb` (731 passed, 9 skipped), todos con `exit=0`. Revisé solo los encabezados y resúmenes de cada bloque, no la salida completa. No hay cambios fuera de alcance: el cambio en `plan.md` es el commit del arquitecto que agrega la Tarea 5.

**Problemas:**

1. **El test 1 de la Tarea 1 empieza a fallar desde el 2026-12-07.** Está en `tests/Privacidad/VentanaDeAnonimizacionTest.php:46` y `:50`, en el test «desvincular con desde: lo escrito desde ese instante no recibe la referencia…».
   - **Causa:** fija el reloj en `2026-12-04 10:00:00.900` y `10:00:01.200`, pero el `beforeEach` siembra la historia en el reloj real menos 3 días (`now()->subDays(3)`).
   - **Consecuencia:** desde el 2026-12-07 a las 10:00, la historia queda con `created_at` posterior a la frontera, no recibe ref, y `whereNotNull('titular_ref')->count()` da 0 en vez de 2. El CI se rompe sin que haya cambiado nada en el código. El código viene literal del plan, pero el test tiene que funcionar en cualquier fecha.
   - **Corrección exacta:** reemplazar las dos fechas fijas por instantes relativos al reloj real:
     ```php
     $base = now()->startOfSecond();
     $this->travelTo($base->copy()->addMilliseconds(900));
     $desde = now();
     app(RegistroDeEvidencia::class)->registrar('retencion.aplicada', ['finalidad' => 'atencion'], $this->titular);

     $this->travelTo($base->copy()->addSecond()->addMilliseconds(200));
     app(Bitacora::class)->desvincular($this->titular, desde: $desde);
     ```
     Las aserciones no cambian. Después hay que volver a correr el test con `verificar.sh … 1 './vendor/bin/pest tests/Privacidad/VentanaDeAnonimizacionTest.php tests/Privacidad/BitacoraDesvincularTest.php'`.

VEREDICTO: CAMBIOS
