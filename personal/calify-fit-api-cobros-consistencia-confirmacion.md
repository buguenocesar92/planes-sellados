# calify-fit-api #45 (cobros-consistencia): confirmación de otra casa, 4-dic-2026

- Revisión aprobada: `~/.local/state/minimax-arquitecto/calify-fit-api-cobros-consistencia-060050ada08b/cobros-consistencia/revision-7.md`, Gemini, APROBADO sobre 5a88da7. Las rondas 1–6 las revisó Codex (CAMBIOS).
- Confirmación: Claude (Opus, subagente de solo lectura) sobre `b671729...5a88da7`, más el merge de develop `e30cc4e`. **VEREDICTO: APROBADO.** Codex no tenía cuota hasta las 5:48 y Copilot no respondía.
- El merge `e30cc4e` no cambia ninguno de los 18 archivos del carril (`git diff 5a88da7 e30cc4e`: cero cambios).

## Comprobado sin hallazgos

- `commit()` y `status()` están separados; `reconcileOwnerless` usa solo `status()`.
- Ninguna llamada a la pasarela ocurre con un candado tomado. El orden de candados es siempre usuario → orden, así que no hay ciclo.
- Ningún resultado se aplica dos veces ni se pierde: solo modifica la orden quien tiene la marca vigente.
- La marca vence a los 5 minutos; el peor caso de una llamada es de unos 70 s.
- Existe la respuesta `409 account_deleted`.
- La devolución manual se registra sin datos personales.
- Las órdenes `paid`, `failed` y `refunded` quedan intactas al borrar la cuenta.
- No hay IDOR en el retorno.
- Los tests no son tautológicos.

## Hallazgos no bloqueantes (para un carril siguiente)

1. **Media.** `ReconcileBillingOrders.php:76-88` y `Billing.php:685-691` vuelven a consultar cada 10 minutos, durante los 7 días de la ventana, las órdenes sin dueño ya cerradas: `failed/account_deleted` sigue entrando en la consulta.
   - El lote es de 50 y va ordenado por `id`. Con 50 o más de esas órdenes, las órdenes con dueño más nuevas no entran al lote y pueden vencer sin conciliar.
   - Ese caso es justo un aprobado de Transbank que queda sin conciliar. Hoy no pasa solo porque el retorno del navegador o el webhook lo cubren.
   - Corrección: separar «pendiente de consultar» (`pending/expired` + `account_deleted`) de «consultada y cerrada» (`failed/account_deleted`, fuera de la cola). Agregar un test con dos corridas.
2. **Media, preexistente, fuera de alcance.** Borrar un usuario desde el panel Filament (`UserResource.php:157-169`, `EditUser.php:28`) no cierra sus órdenes pendientes.
   - La orden queda `pending` sin dueño y sin `account_deleted`, así que nunca se concilia.
   - Corrección: llevar el cierre a un único punto (un servicio de dominio o un `deleting` de `User`).
3. **Baja.** `BillingOrderResource` (llegó con develop):
   - muestra `paid` + `refund_pending` como «Pagada», sin un filtro para esas órdenes;
   - muestra `gateway_ref`, que es el token de Transbank.

## No verificado

- Pest, Docker y PHPStan no se corrieron; cuenta el CI de `e30cc4e`.
- La evidencia de la ronda 6 (`verificacion.txt` en `/tmp/ai-worktrees`) ya no existe.
- Falta confirmar en la documentación de Transbank qué devuelve `GET status` para una transacción autorizada y no confirmada. El riesgo es solo una devolución manual innecesaria, no pérdida de dinero.

## Merge de develop tras #46 y #34 (cabeza 7cbfc30)

Conflicto solo en `tools/dev/test-aislado.sh`, resuelto con la versión de develop (la de #34, del scaffold #127), por decisión del coordinador; el arreglo duplicado del arnés de #45 sale del carril. `git diff origin/develop...HEAD --stat`:

```
 app/Console/Commands/ReconcileBillingOrders.php    |  68 ++-
 app/Http/Controllers/Api/V1/AccountController.php  |  21 +
 app/Models/BillingOrder.php                        |  19 +
 app/Support/Calify/Billing/Billing.php             | 582 +++++++++++++++++++--
 app/Support/Calify/Billing/BillingRejected.php     |   6 +
 app/Support/Calify/Billing/PaymentGateway.php      |  23 +-
 .../Calify/Billing/Webpay/WebpayPlusGateway.php    |  36 +-
 app/Support/Calify/Billing/Webpay/WebpayReturn.php |  32 +-
 .../Calify/AccountDeletionConcurrencyTest.php      | 160 ++++++
 tests/Feature/Calify/AccountPrivacyTest.php        |  66 +++
 .../Billing/BillingCreateOrderEndpointTest.php     |  63 +++
 .../Calify/Billing/BillingGatewayContractTest.php  |  19 +-
 .../Calify/Billing/BillingNetworkLockTest.php      | 297 +++++++++++
 .../Calify/Billing/BillingReconcileCommandTest.php | 407 ++++++++++++++
 .../Feature/Calify/Billing/BillingServiceTest.php  | 268 +++++++++-
 tests/Feature/Calify/Billing/WebpayReturnTest.php  |  90 +++-
 tests/Support/Billing/FakeGateway.php              |  86 ++-
 17 files changed, 2178 insertions(+), 65 deletions(-)
```

Son los mismos 17 archivos del diff revisado (`b671729..5a88da7`) sin `tools/dev`, y `git diff 5a88da7 7cbfc30` sobre ellos está vacío: el contenido de cobros es el revisado.
