La implementación es correcta y la seguridad está bien, pero los tests no cubren todo lo que pide el plan. Pido dos ajustes chicos, solo en los tests.

**Qué revisé**
- **Rechazo en la bitácora:** el detector, la excepción `RunEnLaBitacora` (extiende `DomainException`, guarda el nombre del evento y tiene el mensaje exacto del plan) y la guarda en `BitacoraEnBaseDeDatos::registrar()` coinciden con el plan. La guarda está antes de `EntradaBitacora::create`.
- **Seguridad:** el mensaje nunca incluye el RUN y la expresión regular no tiene riesgo de bloqueo por backtracking (ReDoS). No hay secretos, cambios fuera de alcance ni Docker.
- **Motivo del maestro:** `paraEvidencia()` lo enmascara, así que también cubre los otros llamadores (supresión y retención).
- **CHANGELOG:** la versión 1.27.2 quedó cerrada con su encabezado. Está abierta la 1.27.3 con las entradas «Cambiado», «Corregido» y «Al actualizar» que pide el plan.
- **`verificacion.txt` (escrito por MiniMax):**
  - Tarea 1 en rojo, salida 2: falla porque no existía la clase y porque la bitácora aceptaba el RUN. Después, en verde.
  - Tarea 2 en rojo, salida 2: falla con `RunEnLaBitacora` desde `Rectificaciones.php:119`. Es el motivo correcto.
  - Final: Pest con 749 pasados y 7 omitidos (los de MariaDB), PHPStan sin errores, Pint pasa y los dos escáneres no encuentran nada. Todo con salida 0, y concuerda con el diff.
- **Desvío de la tarea 2, que acepto:** el plan pedía probar con `rectificacion.fallida`. El test usa `noCorrespondia` y `rectificacion.aplicada`, y es lo correcto. `ResultadoDePropagacion::rechazada()` no lleva motivo (`ResultadoDePropagacion.php:61-64`), y `rectificacion.fallida` no registra la propagación (`Rectificaciones.php:152-157`). El único camino real por el que el motivo del maestro llega a la bitácora es `rectificacion.aplicada` (`Rectificaciones.php:119-123`), y es el que el test cubre. MiniMax reescribió el test existente en vez de crear uno nuevo, y conserva la comprobación del motivo completo.
- **Queda pendiente para el arquitecto:** correr `COMPOSER_PROCESS_TIMEOUT=0 composer test:mariadb`, como dice el plan.

**CAMBIOS**

1. `tests/Privacidad/DetectorDeRunTest.php:5-9`: falta un caso pedido por el plan. La tarea 1, punto 4, pide probar en el test unitario los mismos casos de arriba, incluido el de «sin falsos positivos», y aquí solo hay positivos. La lógica de que una clave con `null` o `''` no cuenta, y de que la clave se compara en minúsculas, no tiene ningún test unitario. Agregar un test `it('no confunde datos legítimos con un RUN', ...)` que compruebe:
   - `DetectorDeRun::contiene(['ocurrido' => '2026-12-04 10:00:00', 'monto' => '1.234.567', 'codigo' => 'abc-1', 'documento' => 'Cédula presentada en el mesón', 'tipo_documento' => 'cedula_identidad', 'persona_id' => 7, 'run' => null])` da `toBeFalse()`;
   - `DetectorDeRun::contiene(['rut' => ''])` da `toBeFalse()`;
   - `DetectorDeRun::contiene(['RUT' => 'x'])` da `toBeTrue()`.

2. `tests/Privacidad/BitacoraTest.php:35-37` y `:47-49`: el plan pide que el mensaje no contenga `12.345.678-5` **ni** `12345678`, pero cada `catch` revisa solo uno de los dos valores. Hay que revisar ambos en los dos casos. En el primer `catch`, agregar `->not->toContain('12345678')` después de `->not->toContain('12.345.678-5')`. En el segundo, agregar `->not->toContain('12.345.678-5')` junto a `->not->toContain('12345678')`. Al terminar, volver a correr `verificar.sh shared-1273-rechazo-run 1 'vendor/bin/pest tests/Privacidad/BitacoraTest.php tests/Privacidad/DetectorDeRunTest.php'`.

VEREDICTO: CAMBIOS
