# Reporte del constructor

## Tarea 1: búsqueda previa de `account_deleted`

Comando ejecutado antes del rojo:

```text
grep -rn "account_deleted" app resources routes database
```

Salida:

```text
app/Console/Commands/ReconcileBillingOrders.php:75:                                    ->where('failure_reason', 'account_deleted');
app/Console/Commands/ReconcileBillingOrders.php:83:                                        $motivo->where('failure_reason', 'account_deleted')
app/Http/Controllers/Api/V1/AccountController.php:190:                    'failure_reason' => 'account_deleted',
app/Http/Controllers/Api/V1/AccountController.php:228:            activity('privacidad')->byAnonymous()->log('calify.account_deleted');
app/Support/Calify/Billing/Billing.php:150:            if ($fallida->failure_reason === 'account_deleted') {
app/Support/Calify/Billing/Billing.php:277:            if ($locked->user_id === null || $locked->failure_reason === 'account_deleted') {
app/Support/Calify/Billing/Billing.php:297:     * borrado de la cuenta (`failure_reason = 'account_deleted'`): son las
app/Support/Calify/Billing/Billing.php:335:                    || $this->motivoDelMarcador($locked->failure_reason) !== 'account_deleted') {
app/Support/Calify/Billing/Billing.php:339:                $locked->forceFill(['failure_reason' => 'account_deleted']);
app/Support/Calify/Billing/Billing.php:375:                        ? 'account_deleted'
app/Support/Calify/Billing/Billing.php:384:                    || $locked->failure_reason !== 'account_deleted') {
app/Support/Calify/Billing/Billing.php:415:                    ? 'account_deleted'
app/Support/Calify/Billing/Billing.php:519:            'account_deleted' => 'd',
app/Support/Calify/Billing/Billing.php:566:            'd' => 'account_deleted',
app/Support/Calify/Billing/Billing.php:595:                    $locked = $this->transition($locked, OrderStatus::Failed, ['failure_reason' => 'account_deleted']);
app/Support/Calify/Billing/Billing.php:622:                    return $this->transition($locked, OrderStatus::Failed, ['failure_reason' => 'account_deleted']);
app/Support/Calify/Billing/Billing.php:688:                'failure_reason' => 'account_deleted',
app/Support/Calify/Billing/BillingRejected.php:62:        return new self('La cuenta ya no existe: el pago no se pudo abrir.', 'account_deleted', 409);
```

El único consumidor fuera de `Billing.php`, `ReconcileBillingOrders.php` y `AccountController.php` es `BillingRejected.php:62`, donde `account_deleted` es el código de error HTTP 409 de la API y no un estado de orden.
