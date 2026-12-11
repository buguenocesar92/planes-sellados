No encontré objeciones que obliguen a cambiar el plan. Lo contrasté con el código real y cada afirmación que podía verificar se cumple.

**Lo que comprobé:**
- **Tarea 1:**
  - `settleOwnerless` (`Billing.php:685-691`) hoy deja `failed/account_deleted`. La consulta de `ReconcileBillingOrders.php:46-97` exige `failure_reason = 'account_deleted'` exacto y ordena por `id` (`:95`).
  - La columna `failure_reason` mide 40 (`create_billing_tables.php:50`), así que `account_deleted_checked` cabe.
  - Los motivos que siguen en la cola existen en `WebpayPlusGateway.php:167,173,188`.
  - Simulé las seis pruebas nuevas con `FakeGateway`, que registra `calls` antes de ejecutar el callback (`tests/Support/Billing/FakeGateway.php:119-138`), y con el reloj congelado del `beforeEach`. Fallan antes del cambio y pasan después, como dice el plan. Las dos pruebas de prioridad también fallan con una implementación que ordene solo por `updated_at`.
- **Tarea 2:**
  - Lista de pruebas del primer rojo: correcta.
  - Rojo intermedio: correcto. Fallan las 4 pruebas nombradas del archivo nuevo, la ajustada de `BillingReconcileCommandTest.php:460` y 5 de `BillingServiceTest`. La de `:449` y cuatro casos del dataset fallan porque `aborted` pasa a `account_deleted` y deja de ser rescatable (`Billing.php:667-671`). «Sigue pendiente» y `:377` pasan, porque la marca `v:a:` no la toca la consulta.
  - El orden de los candados es correcto. El `deleting` de `HasRoles` (`vendor/.../HasRoles.php:27-41`) se registra antes que `booted()`, así que el candado de administrador corta antes del cierre de órdenes, y la transacción revierte igual.
  - La consulta agrupada no se escapa del `user_id = ?`, y la prueba masiva lo fija con las órdenes del delegado.
  - No hay doble liquidación en la rama `v:d:`: `reconcileOwnerless` descarta la orden sin su marca (`Billing.php:332-337`).
  - El evento en el modelo es justo lo que pide `.ai/rules/policies.md`.
  - No hay otros borrados de cuenta en `app/Console/Commands` (`CleanData` y `CleanOperationalData` no tocan `users`).
- **Herramientas y APIs:**
  - `callTableAction` existe en Filament 5 (`vendor/filament/tables/src/Testing/TestsActions.php:62`).
  - `--fail-on-skipped` existe (`Builder.php:127`).
  - `test-aislado.sh` toma primero el nombre y después `--pint` (`:52-53`, `:148`).
  - `usuarioOrdenes` existe (`BillingOrderResourceTest.php:24`).
  - La ruta `view` existe (`BillingOrderResource.php:205`).
  - `CHANGELOG.md` tiene sección «Sin publicar» (`:6`).
- **Tarea 3:**
  - El estado se formatea hoy con `valorDeEstado` (`BillingOrderResource.php:124-133,182-184`). El filtro es literal y no hay riesgo de inyección.
  - No agrega endpoints, así que no abre IDOR ni SSRF.

**Riesgos menores que no cambian el plan:**
- La prueba «corre entero dentro de una transacción» comprueba que el `DELETE` corre dentro de una transacción, no que el candado del usuario siga tomado hasta el `DELETE`.
- Con «primero las órdenes con dueño», una caída larga de Transbank con 50 o más órdenes con dueño en la cola deja sin turno a las huérfanas. Es parecido al riesgo de las pasarelas deshabilitadas, que ya está en «Fuera de alcance».
- Sin grep no pude revisar todo `tests/` en busca de nombres de prueba repetidos ni de otros consumidores de `account_deleted` en pruebas. Si aparece uno, la regla de detenerse y escribirlo en `bloqueo.md` lo cubre.

CRITICA: SIN_OBJECIONES
