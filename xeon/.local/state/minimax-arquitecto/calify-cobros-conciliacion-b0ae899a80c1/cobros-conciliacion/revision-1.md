Sigo esperando el resumen de verificacion.txt antes de emitir el veredicto.

## Revisión de cobros-conciliacion, ronda 1

Revisé el diff contra el plan y contrasté verificacion.txt con los tests. El archivo pesa 780 KB y lo resumió un subagente; de las corridas largas solo se leyeron los marcadores, los resúmenes y algunas líneas sueltas. Cada bloque tiene su cierre y en los rojos el número de pruebas marcadas coincide con el de fallos.

**El código y la evidencia cumplen el plan:**

- **Tarea 1:**
  - La constante `OWNERLESS_RECHECK_REASONS` tiene su docblock.
  - `settleOwnerless` usa `account_deleted_checked` solo para un `REJECTED` cuyo motivo no esté en la lista.
  - `orderByRaw('user_id IS NULL')->orderBy('updated_at')->orderBy('id')` está tal cual pide el plan.
  - Las seis pruebas nuevas y las cuatro aserciones ajustadas coinciden con el plan.
  - El rojo da 8 fallos, exactamente los esperados.
  - El grep previo está en `reporte.md`. Además de `BillingRejected.php:62` muestra `Billing.php:150` y `:277`; las revisé y no afectan: la orden nunca tiene dueño cuando lleva `account_deleted_checked`.
- **Tarea 2:**
  - `closeOpenOrdersOfDeletedAccount` es estático, bloquea al usuario y agrupa toda la consulta en un solo `where`.
  - `booted()` usa un closure `void`; `delete()` va envuelto en `DB::transaction`.
  - La condición nueva de `applyVerification` y la rama de `restoreVerificationMarker` siguen el plan al pie de la letra.
  - `AccountController` conserva el bloqueo del usuario y ya no importa `OrderStatus`.
  - El archivo de pruebas nuevo es literal.
  - Los rojos dan 9 fallos y luego, en el intermedio, 10, ambos como se esperaba.
  - `--fail-on-skipped` corrió con 5 aprobadas y ninguna saltada.
- **Tarea 3:** la etiqueta, el color `warning` en los dos casos y el filtro literal están bien. La prueba es literal y el rojo dio el fallo esperado.
- **Verificación final:** 2045 aprobadas, 22 saltadas, 1 riesgosa y 0 fallos. Son la línea base (2025) más las 20 pruebas nuevas.
  - PHPStan: sin errores.
  - Pint `--test`: pasa.
  - `red-team-fuzzer`: 0 hallazgos altos.
  - `universal-pattern-detector`: 0 altos y 12 bajos de estilo.
  - CHANGELOG: la comprobación de «borrado de cuenta» salió primero con 1 y, al repetirla, con 0. Las otras dos salieron con 0 y el diff contiene las tres líneas.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos. El filtro usa valores ligados y el cierre de órdenes no puede alcanzar órdenes de otros usuarios; lo prueba el caso «ajenas» de la acción masiva.
- **Alcance:** no se tocaron `UserResource.php`, `EditUser.php`, `tools/dev/**`, migraciones ni `composer.*`.

**Cambios:** faltan dos comentarios que el plan pide actualizar.

1. **`app/Console/Commands/ReconcileBillingOrders.php:48-50`**
   - **Qué falta:** el plan (Tarea 1) pide actualizar este comentario y no se tocó. Se cambió el docblock de la clase (`:26-28`). El comentario sigue diciendo que la conciliación pregunta a la pasarela «una última vez y las deja pagadas para la devolución», y ya no es cierto: un pendiente o un rechazo dudoso dejan la orden en la cola.
   - **Corrección:** reescribirlo con este sentido: «Con dueño, la confirmación de siempre. Sin dueño, solo las que dejó el borrado de la cuenta (`account_deleted`): un rechazo las cierra para siempre (`account_deleted_checked`), un pendiente o un rechazo dudoso las deja en la cola y un aprobado las deja pagadas para la devolución.»
2. **`app/Support/Calify/Billing/Billing.php:492-495`** (en el plan, `:431-434`)
   - **Qué falta:** el plan (Tarea 2) pide actualizar este comentario. Solo cambió «la pisó» por «lo pisó». Sigue describiendo únicamente el rescate perdido y no explica las tres ramas nuevas de la condición.
   - **Corrección:** reescribirlo para que nombre los cuatro casos que se liquidan sin dueño:
     - un rescate perdido;
     - una orden que el borrado cerró con `account_deleted`;
     - una orden `account_deleted_checked`, solo con un veredicto aprobado (con otro veredicto no entra, para no devolverla a la cola);
     - un aprobado que llega mientras la conciliación tiene la marca `v:d:`, que no se liquida dos veces porque `reconcileOwnerless` descarta la orden que perdió su marca.

    Solo cambian comentarios, así que no hace falta otro rojo. Antes de commitear hay que pasar Pint y repetir la verificación de las tareas 1 y 2 y la final.

VEREDICTO: CAMBIOS

Ya no queda nada que esperar: el resumen de verificacion.txt llegó y la revisión de la ronda 1 está cerrada; también detuve el aviso programado.

La evidencia coincide con el diff y con el plan. La suite completa da 2045 pruebas aprobadas y ninguna fallida, y PHPStan y Pint pasan limpios. El único cambio pendiente es actualizar dos comentarios que el plan pide reescribir y que siguen describiendo el comportamiento anterior:

1. **`app/Console/Commands/ReconcileBillingOrders.php:48-50`:** sigue diciendo que la conciliación pregunta «una última vez» y deja las órdenes pagadas. Ya no es así: un pendiente o un rechazo dudoso dejan la orden en la cola, y un rechazo la cierra con `account_deleted_checked`.
2. **`app/Support/Calify/Billing/Billing.php:492-495`:** solo habla del rescate perdido. Tiene que nombrar los otros tres casos que ahora se liquidan sin dueño:
   - la orden que el borrado cerró con `account_deleted`;
   - la orden `account_deleted_checked`, solo si el veredicto es aprobado;
   - el aprobado que llega mientras la conciliación tiene la marca `v:d:`.

VEREDICTO: CAMBIOS
