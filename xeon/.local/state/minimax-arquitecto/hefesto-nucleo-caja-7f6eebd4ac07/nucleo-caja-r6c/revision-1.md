Revisé el plan contra el diff, el log y `verificacion.txt` de `nucleo-caja-r6c`. No encontré nada que corregir; el veredicto es APROBADO.

**Cumplimiento del plan**
- **Tarea 1.** `destinoPersistido` (`presets/modulos/caja/src/Caja.php:890-911`) primero exige `PerteneceATenant` y no consulta si falta. Una clave nula o una fila que no se encuentra producen el mismo mensaje, así que no revela si el destino existe en otro tenant. La revalidación está en el lugar que pide el plan en cada método:
  - `cobrar` (`:216`) y `reembolsar` (`:323`) revalidan fuera de la transacción y vuelven a leer con bloqueo dentro (`:221`, `:329`). Después, `admiteCobro`, `saldoPendiente`, `pagadoNeto`, `sesionDelCobro`, `destino_tipo`, `destino_id` y la auditoría usan `$destino`; `$s->destino` aparece una sola vez en cada método.
  - `importarCobro` revalida en `:515`, antes de la operación idempotente.
  - `anularCobro` usa `cobroPersistido(..., true)` como primera línea de su bloque transaccional (`:397`).
  - `esperado` e `ingresosDeSesion` empiezan con `sesionPersistida`, escrito exactamente como pide el plan.
- **Tarea 2.** `LoteDeImportacion::booted` lanza el error en `deleting` y no usa `SoftDeletes`. El borrado masivo sigue fuera de alcance, como dice el plan.
- **Tarea 3.** `CuentaCorrienteFalsa` cuenta las llamadas antes de descartar duplicados, y solo se tocaron los dos casos indicados de `CreditoClienteTest.php`.
- **Tarea 4.** `MetodosRevalidanModelosTest.php` es idéntico al del plan, incluido el recorrido por `app/` y `packages/`.
- Los tests de `DestinoYLoteTest.php` son literales del plan y suman 14 casos.
- Hay 4 commits con los mensajes exactos del plan. El diff toca solo los 6 archivos permitidos; no hay cambios fuera de alcance.

**Evidencia de `verificacion.txt` (contrastada con el diff)**
- **Paso 0:** salió con 0.
- **Rojos:**
  - Tarea 1: 12 fallos, cada uno por su motivo: `ReembolsoSuperaLoPagado`, `No query results`, `99999`/`999999`, y `CobroNoAdmitido`/`MedioNoPermitido` que no se lanzan. No aparece `CajaDesconocida`.
  - Tarea 2: 1 fallo porque `delete()` no lanzó.
  - Tarea 3: 2 fallos con «2 is identical to 1».
  - Tarea 4: lista `esperado($sesion)` e `ingresosDeSesion($sesion)`.
- **Verdes:** salen con 0. La suite de caja termina con 91 tests y 271 aserciones (el mínimo era más de 217). Los warnings vienen de que falta `.env` en el worktree (`file_get_contents(.env)`); no son fallos, saltos ni incompletos.
- **PHPStan, pint y comprobación final:** PHPStan y pint salen con 0. `red-team-fuzzer` da 0 hallazgos altos; el único medio está en un test ajeno a este cambio. El árbol quedó limpio.
- El valor de APP_KEY no queda en la evidencia; no hay Docker ni secretos en el diff.

**Seguridad.** El IDOR de escritura en importar, reembolsar y anular queda cerrado, igual que la lectura de sesiones de otro tenant. La guarda en tiempo de ejecución cubre también los verticales de proyectos generados. Los casos con un `clone` falsificado prueban que los métodos usan la fila guardada en la base y no la instancia recibida.

Detalle menor, no bloqueante: el docblock de `cobrar` (`Caja.php:204-208`) sigue diciendo que el reintento devuelve el resultado guardado sin volver a validar. Ahora el reintento revalida el destino antes y falla cerrado si ya no existe.

VEREDICTO: APROBADO
