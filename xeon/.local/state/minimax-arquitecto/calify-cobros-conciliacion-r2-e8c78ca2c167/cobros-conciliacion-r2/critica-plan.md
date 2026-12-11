Sigo esperando dos búsquedas en segundo plano: las APIs de Filament y Laravel en `vendor` y las aserciones de «cerradas» que ya hay en la suite. Cuando terminen te entrego la crítica completa.

Ya llegaron las APIs de `vendor`: confirman la mayor parte del plan. Falta la búsqueda de aserciones «cerradas» y filtros en la suite existente.

# Crítica del plan `cobros-conciliacion-r2`

Encontré una objeción que hay que corregir antes de sellar, en la Tarea 4.

Revisé contra el código real `ReconcileBillingOrders.php`, `Billing.php`, `User.php`, `BillingOrderResource.php`, `ViewBillingOrder.php`, `BillingOrderPolicy.php`, `RolesSeeder.php`, `config/filament-shield.php`, `WebpayPlusGateway.php`, `FakeGateway.php` y los helpers de `tests/Pest.php`. También revisé los tests de permisos y el código de Filament y Laravel en `vendor`. Las rutas, las líneas citadas, los helpers y las APIs del plan existen. El resto del plan aguantó la revisión; el detalle está al final.

## Objeciones

1. **Tarea 4: el plan da una razón falsa sobre cómo se comporta Filament, y el test de la carrera no prueba la rama que dice cubrir.**
   - **Lo que dice el plan** (`plan.md:826`): si otro operador ya registró la devolución, «Filament reevalúa la visibilidad y no ejecuta la acción». Por eso la notificación de advertencia queda «sin prueba de interfaz».
   - **Lo que hace el código:** `callMountedAction` no comprueba la visibilidad. Solo sale en silencio si la acción está deshabilitada o no autorizada (`vendor/filament/actions/src/Concerns/InteractsWithActions.php:459-496`). En el test «si otro operador ya la registró con el modal abierto…» (`plan.md:902-918`), el actor conserva el permiso. Entonces la acción sí se ejecuta: `registerManualRefund` no cambia nada y se envía la notificación de advertencia «La orden ya no está pendiente de devolución».
   - **Por qué importa:** el test solo afirma `assertNotNotified('Devolución registrada')` y que no hay traza. También pasaría si la acción no hiciera nada, o si la rama de advertencia no existiera. Además, el constructor escribiría en el código un comentario falso sobre Filament.
   - **Corrección exacta:**
     - (a) En `plan.md:826`, reemplazar la frase «El `warning` es una defensa ante la carrera … a nivel de servicio la cubre «registrar dos veces la misma devolución…»» por: «El `warning` cubre la carrera entre la hidratación y el `lockForUpdate()`: Filament no vuelve a comprobar la visibilidad al ejecutar una acción montada (`InteractsWithActions.php:459-496` solo mira si está deshabilitada o no autorizada). Si otro operador ya la registró, la acción corre, `registerManualRefund` no cambia nada y se avisa con el `warning`. La cubre «si otro operador ya la registró con el modal abierto…».»
     - (b) En ese test (`plan.md:913-914`), la cadena queda así: `$c->callMountedAction()->assertNotified('La orden ya no está pendiente de devolución')->assertNotNotified('Devolución registrada');`.
     - (c) En el «Rojo» de la Tarea 4 no cambia nada: el test ya falla antes porque la acción no existe.

## Lo que comprobé y no tiene objeción

**Tarea 1 (`deleteQuietly`):**
- `Model::deleteQuietly()` del framework no declara tipo de retorno y devuelve el resultado de `delete()`, que en una cuenta no guardada es `null` (`Model.php:1849`). Por eso el rojo de «devuelve false» es real.
- El evento `TransactionCommitted` se dispara después de bajar el nivel de transacción y también en cada savepoint (`ManagesTransactions.php:57/72`). La traza esperada, `['update','delete','commit_base']`, con ambas consultas a `base+2`, es correcta y sin el envoltorio de `deleteQuietly` falla.
- `closeOpenOrdersOfDeletedAccount` abre su propia transacción (`Billing.php:82`).

**Tarea 2 (cupo de huérfanas):**
- Los rojos de los cinco casos son reales: hoy las órdenes con dueño van primero (`:97`) y las de una pasarela deshabilitada ocupan cupo (`:105`).
- Las aserciones existentes que solo cuentan «Órdenes revisadas» (`:601`, `:609`, `:641`) no cambian con dos consultas.

**Tarea 3 (huérfanas fuera de la ventana):**
- El reloj está congelado (`travelTo` en `BillingReconcileCommandTest.php:26`), así que `updated_at?->equalTo(now())` es fiable.
- La FK `user_id` es `nullOnDelete`, que es lo que necesita el test del aprobado tardío vía `confirm`.
- `GatewayVerdict::rejected()` sin argumento usa `'rejected'`, que no es un motivo dudoso.
- La pasarela de prueba responde `pending` por defecto.

**Tarea 4 (panel y devolución):**
- El patrón de `mountAction` seguido de `assertActionNotMounted` y la revocación del permiso con la acción ya montada calcan `HeadlessTokensPermisoPropioTest.php:61-83`.
- `->authorize(Closure)` se evalúa también al ejecutar (`CanBeAuthorized.php:34`).
- Existen `cacheSchema($name, null)`, `getComponentByStatePath('status')` y el tercer parámetro de las aserciones de tabla.

**Permisos:**
- `NingunPermisoHuerfanoTest` solo revisa permisos de páginas y widgets, así que un permiso propio sin rol no lo rompe.
- `PoliciesCubrenTodoTest` acepta `registerRefund`.
- `BillingPoliciesTest` no se ve afectado.

**Tarea 5:**
- El dataset de `WebpayPlusGatewayTest.php:173-174` y el camino de commit 422 seguido de la consulta de estado (`:178-194`) son los que el plan dice.

CRITICA: OBJECIONES
