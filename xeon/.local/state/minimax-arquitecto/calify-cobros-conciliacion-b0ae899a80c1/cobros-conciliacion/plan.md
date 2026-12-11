# Plan: cobros-conciliacion (calify-fit-api, Hefesto, zona sensible: cobros)

Carril siguiente a #45 (`cobros-consistencia`, fusionado en develop como `a3cb897`). Cierra los hallazgos no bloqueantes
de la confirmación de Opus (`~/Dev/reports/personal/calify-fit-api-cobros-consistencia-confirmacion.md`). **Webpay no se
activa en producción hasta cerrar las Tareas 1 y 2** (decisión del coordinador, anotada para César).

Rama `bugfix/claude-cobros-conciliacion`, worktree `~/ai-worktrees/calify-cobros-conciliacion`, base `a3cb897`.
Constructor: Codex (zona sensible); sonnet de relevo si Codex no tiene cuota, declarado en `reporte.md`.

## Docker permitido

Solo dos cosas, siempre envueltas en `~/bin/carga-segura`, de a una:

- `tools/dev/test-aislado.sh`, que corre Pest en un `docker run --rm` con base propia `sistema_def_cobros_conciliacion_test`, siempre con `TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres`. En MariaDB se saltan las pruebas de candados (`AccountDeletionConcurrencyTest.php:50`, `BillingNetworkLockTest.php:52,112,218`).
- `docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local …` para PHPStan y Pint. El PHP del host es 8.4 y el proyecto pide 8.5.

`calify-pgtest-postgres` y `calify-pgtest-redis` ya están corriendo (los arrancó el arquitecto; la línea base de las pruebas de candados da 5 en verde, sin saltos). Prohibido: `docker compose up/down/restart`, `docker stop/rm`, tocar
contenedores ajenos (hay contenedores municipales en el equipo), subir `CARGA_MAX_TRABAJOS` o anidar `carga-segura`.

## Cómo se registra la evidencia

Cada comando de «Rojo», «Verificación» y «Verificación final» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- los rojos: `bash $S/verificar.sh cobros-conciliacion <N> --rojo '<comando>'`;
- las verificaciones de cada tarea: `bash $S/verificar.sh cobros-conciliacion <N> '<comando>'`;
- la verificación final: `bash $S/verificar.sh cobros-conciliacion final '<comando>'`.

Cada línea de un bloque de verificación es una llamada aparte a `verificar.sh` con el mismo `<N>`, en el orden escrito. Nunca se unen con `&&` ni con `;`.

Ningún comando del plan lleva comillas simples por dentro, así que todos se pueden envolver en `'…'` sin cambios. Si el constructor encuentra uno que las lleve, es un error del plan: lo escribe en `bloqueo.md` en vez de reescribirlo.

`verificacion.txt` es de solo anexar.

**Antes de cada commit** se formatean los archivos tocados, todavía sin commitear:

```
~/bin/carga-segura cc-pint -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion --pint
```

## Diagnóstico

1. **Órdenes sin dueño ya cerradas vuelven a la cola para siempre.**
   - `app/Console/Commands/ReconcileBillingOrders.php:76-88` elige las huérfanas `failed` con `failure_reason = 'account_deleted'`.
   - `AccountController.php:183-192` deja así la orden al borrar la cuenta, o sea «pendiente de consultar».
   - Después de consultar, `Billing::settleOwnerless()` (`app/Support/Calify/Billing/Billing.php:685-691`) la cierra con un veredicto no aprobado y le deja **el mismo** estado y motivo, `failed/account_deleted`.
   - Resultado: cada 10 minutos, durante los 7 días de la ventana, se vuelve a preguntar a Transbank. El lote es de 50 (`BATCH`) y va por `id` ascendente, así que 50 huérfanas cerradas tapan a las órdenes con dueño más nuevas, que pueden vencer sin conciliar.
2. **El borrado desde el panel no cierra las órdenes.**
   - El cierre de las órdenes `pending`/`expired` solo existe en `AccountController.php:179-190`.
   - El panel borra con `$record->delete()`:
     - `app/Filament/Resources/UserResource.php:162` (acción de fila, dentro de `DB::transaction`);
     - `UserResource.php:187` (acción masiva, dentro de `DB::transaction`);
     - `UserResource/Pages/EditUser.php:28`, con el `DeleteAction` de fábrica.
   - Ninguno cierra las órdenes. El FK `nullOnDelete` deja la orden `pending` sin dueño y sin `account_deleted`: la conciliación no la elige y `confirm()` la ignora. Un cobro que Transbank sí confirmó queda sin registro ni alerta.
3. **El panel de órdenes muestra como «paid» un cobro que hay que devolver.**
   - `app/Filament/Resources/BillingOrderResource.php:124-133` (tabla) y `:182-184` (detalle) muestran `paid` para `paid` + `refund_pending`.
   - El motivo va en una columna que se puede ocultar (`:137`) y no hay filtro para esas órdenes.
   - `gateway_ref` **ya está enmascarado** en develop (`referenciaEnmascarada`, `:225-232`, sin copiar): esa parte del hallazgo 3 no requiere cambios.

## Patrones de diseño (Refactoring Guru)

No se introduce ningún patrón nuevo.

- **Tarea 1** cambia un literal de estado.
- **Tarea 2** usa el evento `deleting` de Eloquent. Es un observador que ya provee el framework, no hay que construirlo: concentra en un único punto un efecto que hoy depende de qué camino borre la cuenta (https://refactoring.guru/design-patterns/observer, regla: «cuando cambios en un objeto requieren cambiar otros y no se sabe de antemano cuántos ni cuáles»). No se crea ninguna clase observadora aparte.
- **Tarea 3** es presentación.

## Tarea 1: una orden sin dueño se consulta una sola vez

**Cambio de comportamiento:**

- En `Billing::settleOwnerless()`, el veredicto **`GatewayVerdict::REJECTED` cuyo `reason` no esté en la constante privada nueva `Billing::OWNERLESS_RECHECK_REASONS = ['unexpected_status', 'reference_mismatch', 'amount_mismatch']`** (con un docblock que diga por qué) cierra la orden con `status = failed` y `failure_reason = 'account_deleted_checked'` («consultada y cerrada»), en vez de `account_deleted`. Mide 23 caracteres; la columna mide 40.
- Los rechazos de `OWNERLESS_RECHECK_REASONS` se comportan como hoy: quedan `failed` + `account_deleted` y siguen en la cola. En `app/Support/Calify/Billing/Webpay/WebpayPlusGateway.php`:
  - `unexpected_status` (`:188`) es un estado desconocido o transitorio;
  - `reference_mismatch` (`:167`) y `amount_mismatch` (`:173`) vienen de un `AUTHORIZED` con `response_code 0`, es decir, de un cobro hecho.
  - **Riesgo residual (en «Fuera de alcance»):** si una de estas órdenes no cambia en 7 días, sale de la ventana (`ReconcileBillingOrders.php:94`) sin traza de devolución.
- **Prioridad de las órdenes con dueño.** En `ReconcileBillingOrders.php:95`, `->orderBy('id')` pasa a `->orderByRaw('user_id IS NULL')->orderBy('updated_at')->orderBy('id')`, literal. Las órdenes con dueño se atienden primero, y entre las huérfanas va primero la consultada hace más tiempo. Así, las huérfanas que siguen en la cola no pueden tapar a una propia ni a una huérfana más nueva que nunca se consultó: cada consulta guarda la marca `v:d:` y adelanta `updated_at`. Entre las órdenes con dueño también rige `updated_at`: una orden recién consultada (pendiente) cede el turno a las demás. Es intencional.
- El veredicto **`GatewayVerdict::PENDING`** se comporta como hoy (`failed` + `account_deleted`): Transbank todavía puede autorizarla, así que sigue en la cola. `settleOwnerless` también se llama desde `applyVerification` (`Billing.php:435` y `:461`), cuando la cuenta se borra con la verificación en curso; ahí la orden puede ser joven y Webpay devolver `pending` (`WebpayPlusGateway.php:180-185`).
- La consulta de `ReconcileBillingOrders` **no cambia**: ya exige `failure_reason = 'account_deleted'` exacto, así que la orden cerrada sale de la cola sola.
- No cambia el borrado, la marca de verificación (`v:d:…`), `restoreVerificationMarker()` ni la rama aprobada: una caída de la pasarela devuelve `account_deleted` y la orden vuelve a la cola, como hoy.
- Actualizar el docblock de `settleOwnerless`, el comentario de `Billing.php:341-344` («la orden conserva el motivo del borrado») y el de `ReconcileBillingOrders.php:48-50`: un rechazo cierra la orden para siempre y un pendiente la deja en la cola.

**Usos del literal.** `grep -rn "account_deleted" app resources routes database`, fuera de `Billing.php`, `ReconcileBillingOrders.php` y `AccountController.php`, solo encuentra `BillingRejected.php:62`. Ese es el código de error de la API (409), no un estado de la orden, y no cambia. El constructor repite el grep antes del rojo y copia la salida en `reporte.md`. Si aparece otro consumidor, se detiene y lo escribe en `bloqueo.md`.

**Pruebas:** agregar al final de `tests/Feature/Calify/Billing/BillingReconcileCommandTest.php` las seis siguientes, literales, y ajustar las existentes que se listan después.

```php
it('una orden sin dueño ya consultada y cerrada no vuelve a la cola de conciliación', function () {
    $this->fake = pasarelaDePrueba();

    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-de-prueba',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);
    $orden->forceFill([
        'user_id' => null,
        'status' => OrderStatus::Failed,
        'failure_reason' => 'account_deleted',
    ])->save();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected('authorized_without_commit'));

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1; cerradas: 1;')
        ->assertExitCode(0);

    $this->travel(10)->minutes();

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 0;')
        ->assertExitCode(0);

    $cerrada = BillingOrder::query()->findOrFail($orden->id);

    expect($this->fake->calls)->toBe([['type' => 'status', 'order' => $orden->public_id]])
        ->and($cerrada->status)->toBe(OrderStatus::Failed)
        ->and($cerrada->failure_reason)->toBe('account_deleted_checked')
        ->and(BillingSubscription::query()->count())->toBe(0);
});

it('una orden sin dueño cerrada con un rechazo no se vuelve a consultar en la corrida siguiente', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected('authorized_without_commit'));
    $this->fake->willReturnOnCommit(GatewayVerdict::approved(4990, 'CLP'));

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        $huerfana = ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'fake',
            'gateway_ref' => 'token-huerfano-'.$i,
            'created_at' => now()->subMinutes(30),
            'updated_at' => now()->subMinutes(30),
        ]);
        // Con el reloj congelado, save() pisaría updated_at con now(): se fija con el query builder.
        BillingOrder::query()->whereKey($huerfana->id)->update([
            'user_id' => null,
            'status' => OrderStatus::Failed->value,
            'failure_reason' => 'account_deleted',
            'updated_at' => now()->subMinutes(30),
        ]);
    }

    $propia = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-propio',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($propia->id)->status)->toBe(OrderStatus::Paid);

    $this->travel(10)->minutes();

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1; cerradas: 1;')
        ->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($propia->id)->status)->toBe(OrderStatus::Paid)
        ->and(BillingOrder::query()->where('failure_reason', 'account_deleted_checked')->count())
        ->toBe(ReconcileBillingOrders::BATCH);
});

it('una orden sin dueño que la pasarela informa pendiente sigue en la cola de conciliación', function () {
    $this->fake = pasarelaDePrueba();

    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-de-prueba',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);
    $orden->forceFill([
        'user_id' => null,
        'status' => OrderStatus::Failed,
        'failure_reason' => 'account_deleted',
    ])->save();
    $this->fake->willReturnOnStatus(GatewayVerdict::pending());

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted');

    $this->travel(10)->minutes();

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);

    expect($this->fake->calls)->toBe([
        ['type' => 'status', 'order' => $orden->public_id],
        ['type' => 'status', 'order' => $orden->public_id],
    ]);
});

it('una orden sin dueño con un rechazo dudoso de la pasarela sigue en la cola de conciliación', function (string $motivo) {
    $this->fake = pasarelaDePrueba();

    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-de-prueba',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);
    $orden->forceFill([
        'user_id' => null,
        'status' => OrderStatus::Failed,
        'failure_reason' => 'account_deleted',
    ])->save();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected($motivo));

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted');

    $this->travel(10)->minutes();

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);
})->with(['unexpected_status', 'reference_mismatch', 'amount_mismatch']);

it('las órdenes con dueño se concilian antes que las huérfanas que siguen en la cola', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected('reference_mismatch'));
    $this->fake->willReturnOnCommit(GatewayVerdict::approved(4990, 'CLP'));

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        $huerfana = ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'fake',
            'gateway_ref' => 'token-dudoso-'.$i,
            'created_at' => now()->subMinutes(30),
            'updated_at' => now()->subMinutes(30),
        ]);
        // Con el reloj congelado, save() pisaría updated_at con now(): se fija con el query builder.
        BillingOrder::query()->whereKey($huerfana->id)->update([
            'user_id' => null,
            'status' => OrderStatus::Failed->value,
            'failure_reason' => 'account_deleted',
            'updated_at' => now()->subMinutes(30),
        ]);
    }

    $propia = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-propio',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($propia->id)->status)->toBe(OrderStatus::Paid);
});

it('las huérfanas que siguen en la cola no tapan a una huérfana más nueva que nunca se consultó', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected('reference_mismatch'));

    // Con el reloj congelado, save() pisaría updated_at con now(): se fija con el query builder.
    $huerfana = function (string $ref, int $minutos): BillingOrder {
        $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'fake',
            'gateway_ref' => $ref,
            'created_at' => now()->subMinutes($minutos),
        ]);
        BillingOrder::query()->whereKey($orden->id)->update([
            'user_id' => null,
            'status' => OrderStatus::Failed->value,
            'failure_reason' => 'account_deleted',
            'updated_at' => now()->subMinutes($minutos),
        ]);

        return $orden;
    };

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        $huerfana('token-dudoso-'.$i, 30);
    }

    $nueva = $huerfana('token-nuevo', 20);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $this->travel(10)->minutes();
    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $nueva = BillingOrder::query()->findOrFail($nueva->id);
    expect($nueva->status)->toBe(OrderStatus::Paid)
        ->and($nueva->failure_reason)->toBe('refund_pending');
});
```

**Pruebas existentes.** Estas, y solo estas, cambian el motivo esperado de `account_deleted` a `account_deleted_checked`, porque comprueban una orden sin dueño liquidada con un `rejected`:

- `BillingReconcileCommandTest.php:177`, en `it('la conciliación de una orden sin dueño solo consulta el estado: no confirma el cobro', …)`;
- `BillingReconcileCommandTest.php:203`, en `it('concilia una orden pendiente sin dueño que el borrado dejó marcada', …)`;
- `BillingServiceTest.php:417`, la aserción `->and($resultado->failure_reason)->toBe('account_deleted')` del rescate en curso con la cuenta borrada y `rejected('token_expired')`;
- `BillingServiceTest.php:500`, el caso `'rechazado'` del dataset, cuyo tercer valor pasa a `'account_deleted_checked'`.

No cambian `BillingServiceTest.php:501` (`'sigue pendiente'`, se queda en `account_deleted`) ni ninguna otra aserción. Si otra prueba falla, el constructor se detiene y lo escribe en `bloqueo.md`, sin reescribirla.

- No se ajusta ninguna prueba que compruebe `account_deleted` tras el **borrado** o tras una **caída** de la pasarela: esas no cambian.

**Rojo** (antes del código, con las pruebas nuevas ya escritas):

```
~/bin/carga-segura cc1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify/Billing/BillingReconcileCommandTest.php tests/Feature/Calify/Billing/BillingServiceTest.php
```

Orden: primero se escriben las seis pruebas nuevas (la cuarta con un dataset de tres casos) y se ajustan las cuatro aserciones existentes (`BillingReconcileCommandTest.php:177,203`, `BillingServiceTest.php:417,500`); después se corre el rojo, sin `--filter`, y recién entonces el código. Deben fallar:

- «ya consultada y cerrada»;
- «cerrada con un rechazo no se vuelve a consultar»;
- «con dueño se concilian antes que las huérfanas»;

Esas dos pruebas («cerrada con un rechazo no se vuelve a consultar» y «con dueño se concilian antes») preparan las huérfanas en T-30 y la propia en T-20. También fallan con una implementación que ordene solo por `updated_at`, sin `orderByRaw('user_id IS NULL')`.

- «no tapan a una huérfana más nueva que nunca se consultó»;
- las dos pruebas existentes de `BillingReconcileCommandTest` ajustadas;
- en `BillingServiceTest`, exactamente estas dos, con el nombre que imprime Pest:
  - `un rescate en curso con la cuenta borrada y sin aprobación se cierra con el motivo del borrado` (`:404`, aserción en `:417`);
  - `un rescate perdido de una cuenta borrada solo liquida un cobro aprobado por el monto exacto with data set "rechazado"`.

«Informa pendiente» y «rechazo dudoso» pasan antes y después: protegen los casos que no deben cambiar.

Verificación:

```
~/bin/carga-segura cc1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify
```

Commit: `fix(cobros): una orden sin dueño se consulta una sola vez y deja de tapar la conciliación`.

## Tarea 2: todo borrado de cuenta cierra sus órdenes abiertas

**Cambio de comportamiento:**

- Nuevo método **estático** público `Billing::closeOpenOrdersOfDeletedAccount(User $user): void`. Es estático para que borrar una cuenta no tenga que resolver `Billing` ni su dependencia `PaymentGateways` (`Billing.php:58`): el cierre no usa ninguna pasarela, y una configuración de pasarela incompleta no puede impedir que se borre una cuenta.
  - Corre dentro de `DB::transaction`.
  - Bloquea primero la fila del usuario (`User::query()->whereKey($user->getKey())->lockForUpdate()->first()`), con el mismo orden de candados usuario → orden de `createOrder`, `lockOrderForUpdate` y `AccountController`. Si el usuario ya no existe, no hace nada.
  - Pasa a `status = failed`, `failure_reason = 'account_deleted'` y `updated_at = now()`:
    - sus órdenes `pending`/`expired`, con la misma consulta que hoy está en `AccountController.php:183-192`;
    - sus órdenes `failed` con `failure_reason` en `Billing::ABANDON_REASONS` y `gateway_ref` no nulo. Hoy esas siguen siendo rescatables (`Billing.php:670`); sin dueño, la conciliación no las elige y `confirm()` las ignora, así que un cobro aprobado después se perdería sin rastro.
  - Las órdenes `paid` y `refunded`, y las `failed` con cualquier otro motivo, no se tocan.
  - La consulta es **literal**, con todo el filtro dentro de un único `where` agrupado. Un `orWhere` suelto saltaría el `user_id = ?` de la relación y cerraría las órdenes abandonadas de todos los usuarios. Se usa `Illuminate\Database\Eloquent\Builder`.
    ```php
    $user->billingOrders()
        ->where(fn (Builder $q): Builder => $q
            ->whereIn('status', [OrderStatus::Pending->value, OrderStatus::Expired->value])
            ->orWhere(fn (Builder $a): Builder => $a
                ->where('status', OrderStatus::Failed->value)
                ->whereIn('failure_reason', self::ABANDON_REASONS)
                ->whereNotNull('gateway_ref')))
        ->update(['status' => OrderStatus::Failed->value, 'failure_reason' => 'account_deleted', 'updated_at' => now()]);
    ```
- `App\Models\User` agrega `protected static function booted(): void` con `static::deleting(function (User $user): void { Billing::closeOpenOrdersOfDeletedAccount($user); });`, literal: una función flecha devolvería el resultado de un método `void` y PHPStan nivel 8 lo puede rechazar. Así lo cubren el borrado de la API, la acción de fila, la acción masiva y el `DeleteAction` de `EditUser`. Si `User` ya tuviera un `booted()`, se agrega dentro.
- `App\Models\User` sobrescribe `public function delete(): ?bool { return DB::transaction(fn (): ?bool => parent::delete()); }`, con un docblock que explique por qué. `EditUser.php:28` usa el `DeleteAction` de fábrica, sin transacción. Sin este cambio, la transacción de `closeOpenOrdersOfDeletedAccount` haría commit y soltaría el candado del usuario antes del `DELETE`, y en ese hueco un `createOrder` concurrente (`Billing.php:111`) podría dejar una orden `pending` sin dueño y sin `account_deleted`. Con la transacción exterior, el candado queda tomado hasta el `DELETE` en todas las rutas. Si PHPStan exige otra firma de retorno, se sigue la del `Model` instalado.
- **Veredicto tardío sobre una orden que el borrado cerró.**
  - Con el evento, el borrado pasa a `failed/account_deleted` una orden `pending`/`expired` con una verificación en curso, y le pisa la marca `v:…`. También pasa una orden `failed` con un motivo de abandono que `abandon()` dejó después de poner la marca. Un rescate en curso (`failed` con `v:a:…`) **no** se toca: la consulta no lo encuentra y se liquida por `:461` (lo cubre `BillingServiceTest.php:377-402`). El docblock dice exactamente esto.
  - En `applyVerification` (`Billing.php:430`) la condición de liquidar sin dueño pasa a ser:
    ```php
    $locked->user_id === null
        && ($this->esRescatable($locked)
            || ($locked->status === OrderStatus::Failed
                && $locked->failure_reason === 'account_deleted')
            || ($verdict->outcome === GatewayVerdict::APPROVED
                && $locked->status === OrderStatus::Failed
                && $locked->failure_reason === 'account_deleted_checked')
            || ($verdict->outcome === GatewayVerdict::APPROVED
                && $locked->status === OrderStatus::Failed
                && $this->esMarcadorDeVerificacion($locked->failure_reason)
                && $this->motivoDelMarcador($locked->failure_reason) === 'account_deleted'))
    ```
    El último caso es una `reconcileOwnerless` que tomó la orden (marca `v:d:…`, `Billing.php:392-394`) mientras llegaba el aprobado del `commit()`. El aprobado se liquida y no hay doble liquidación: `reconcileOwnerless` descarta una orden que ya no tiene su marca (`:332-337`).
    `account_deleted_checked` también entra: la conciliación puede cerrar la orden con un rechazo (`token_expired`) mientras el `commit()` de un `confirm()` sigue en curso. Si ese `commit` devuelve aprobado, el cobro tiene que liquidarse; con la Tarea 1 ya no hay una segunda consulta que lo recoja. Con un veredicto que no sea aprobado, `account_deleted_checked` **no** entra. Si entrara, `settleOwnerless` con `pending` o con un rechazo dudoso la volvería a `account_deleted` y la devolvería a la cola.
    Así un veredicto real que llega tarde se liquida con `settleOwnerless`, en vez de esperar a la conciliación.
  - Hay que actualizar el comentario de `:431-434`.
- **Commit caído sobre una orden ya consultada y cerrada.** En `restoreVerificationMarker` (`Billing.php:405-408`), antes del `return` que hoy no hace nada cuando el motivo ya no es la marca, va esto:
  ```php
  if ($locked->user_id === null
      && $locked->status === OrderStatus::Failed
      && $locked->failure_reason === 'account_deleted_checked') {
      $locked->forceFill(['failure_reason' => 'account_deleted'])->save();
  }
  ```
  - Se documenta en el docblock.
  - Motivo: la conciliación pudo cerrar la orden con un rechazo mientras un `commit()` seguía en curso. Si ese `commit` se cae con `GatewayFailure`, Transbank pudo haber cobrado. La orden vuelve a la cola para una consulta más, y el único costo es esa consulta de estado.
  - Este cambio va junto con la rama nueva de `:430`, **después** del rojo intermedio.
  - El docblock de `closeOpenOrdersOfDeletedAccount` debe decir que pisa a propósito las marcas de las órdenes `pending`/`expired`: si el worker muere, la orden queda `failed/account_deleted` y la conciliación la recoge; si responde, esta rama la liquida.
- `BillingServiceTest.php:449-472` y los casos «aprobado» del dataset (`:497-499`) **no cambian** y deben seguir en verde.
- **Prueba existente que cambia:** `BillingReconcileCommandTest.php:460-505`, «la cuenta que se borra durante el cobro…». Con la rama nueva, el `confirm()` liquida en el acto el commit aprobado. Se ajusta así, antes del rojo de esta tarea, y no cambia nada más:
  - el nombre pasa a `'la cuenta que se borra durante el cobro deja la orden liquidada para devolución sin esperar a la conciliación'`;
  - la aserción de `:489-491` pasa a `expect($cerrada->status)->toBe(OrderStatus::Paid)->and($cerrada->failure_reason)->toBe('refund_pending')->and($cerrada->user_id)->toBeNull()->and($this->fake->calls)->toBe([['type' => 'commit', 'order' => $orden->public_id]]);`;
  - el comentario de `:493-494` pasa a «El cobro ya quedó liquidado: la conciliación no tiene nada que preguntar.»;
  - la conciliación siguiente espera `'Órdenes revisadas: 0;'`;
  - el bloque final conserva `Paid`, `refund_pending`, ninguna suscripción y exactamente 1 traza `calify.cobro_autorizado_sin_dueno`.
- `AccountController::destroy` (`:179-192`) deja de hacer su propio `update()` de órdenes: lo hace el evento. **Se conserva** el bloqueo del usuario de la línea 171 y todo lo demás de la transacción (bitácora, sesiones, tokens), con un comentario que diga que el cierre lo hace `User::deleting`. Si el import de `OrderStatus` queda sin uso, se elimina.
- No se toca `UserResource.php` ni `EditUser.php`.
- Tampoco se cubren los borrados por query builder (`User::query()->delete()`), que no disparan eventos. Se anota en el docblock de `closeOpenOrdersOfDeletedAccount`.

**Pruebas:** archivo nuevo `tests/Feature/Calify/Billing/BorradoDeCuentaDesdeElPanelTest.php`, literal. Antes de escribirlo, comprobar que `command grep -rn "function ordenesDeCuentaBorradaDesdePanel\|function comprobarCierreAlBorrarDesdePanel" tests/` no encuentra nada: Pest carga todas las funciones globales en un solo proceso.

```php
<?php

use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\BillingOrder;
use App\Models\User;
use App\Support\Calify\Billing\Billing;
use App\Support\Calify\Billing\GatewayFailure;
use App\Support\Calify\Billing\GatewayVerdict;
use App\Support\Calify\Billing\OrderStatus;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-15 10:00:00', config('app.timezone')));
    config()->set('mfa.enabled', false);

    $permisos = ['view_any_user', 'view_user', 'update_user', 'delete_user', 'delete_any_user'];

    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $rol = Role::findOrCreate('encargado_de_personal', 'web');
    $rol->givePermissionTo($permisos);

    Role::findOrCreate((string) config('filament-shield.super_admin.name', 'super_admin'), 'web');
    $this->delegado = User::factory()->create();
    $this->delegado->assignRole($rol);

    $this->fake = pasarelaDePrueba();
    $this->plan = planDeCobro();
});

/**
 * @return array{pendiente: BillingOrder, expirada: BillingOrder, pagada: BillingOrder, abandonada: BillingOrder, vencida: BillingOrder, abandonada_sin_ref: BillingOrder}
 */
function ordenesDeCuentaBorradaDesdePanel(User $cuenta, $plan): array
{
    return [
        'pendiente' => ordenDeCobroDirecta($cuenta, $plan, ['gateway_ref' => 'token-pendiente-'.$cuenta->id]),
        'expirada' => ordenDeCobroDirecta($cuenta, $plan, [
            'gateway_ref' => 'token-expirada-'.$cuenta->id,
            'status' => OrderStatus::Expired,
        ]),
        'pagada' => ordenDeCobroDirecta($cuenta, $plan, [
            'gateway_ref' => 'token-pagada-'.$cuenta->id,
            'status' => OrderStatus::Paid,
            'paid_at' => now(),
        ]),
        'abandonada' => ordenDeCobroDirecta($cuenta, $plan, [
            'gateway_ref' => 'token-abandonada-'.$cuenta->id,
            'status' => OrderStatus::Failed,
            'failure_reason' => 'aborted',
        ]),
        'vencida' => ordenDeCobroDirecta($cuenta, $plan, [
            'gateway_ref' => 'token-vencida-'.$cuenta->id,
            'status' => OrderStatus::Failed,
            'failure_reason' => 'token_expired',
        ]),
        'abandonada_sin_ref' => ordenDeCobroDirecta($cuenta, $plan, [
            'status' => OrderStatus::Failed,
            'failure_reason' => 'aborted',
        ]),
    ];
}

function comprobarCierreAlBorrarDesdePanel(array $ordenes): void
{
    foreach (['pendiente', 'expirada', 'abandonada'] as $clave) {
        $orden = BillingOrder::query()->findOrFail($ordenes[$clave]->id);

        expect($orden->user_id)->toBeNull()
            ->and($orden->status)->toBe(OrderStatus::Failed)
            ->and($orden->failure_reason)->toBe('account_deleted');
    }

    $pagada = BillingOrder::query()->findOrFail($ordenes['pagada']->id);

    expect($pagada->status)->toBe(OrderStatus::Paid)
        ->and($pagada->failure_reason)->toBeNull();

    $vencida = BillingOrder::query()->findOrFail($ordenes['vencida']->id);

    expect($vencida->status)->toBe(OrderStatus::Failed)
        ->and($vencida->failure_reason)->toBe('token_expired');

    $sinReferencia = BillingOrder::query()->findOrFail($ordenes['abandonada_sin_ref']->id);

    expect($sinReferencia->status)->toBe(OrderStatus::Failed)
        ->and($sinReferencia->failure_reason)->toBe('aborted');
}

it('la acción masiva del panel cierra las órdenes abiertas de la cuenta borrada', function () {
    $cuenta = User::factory()->create();
    $ordenes = ordenesDeCuentaBorradaDesdePanel($cuenta, $this->plan);
    $ajenas = ordenesDeCuentaBorradaDesdePanel($this->delegado, $this->plan);

    $this->actingAs($this->delegado);

    livewire(ListUsers::class)->callTableBulkAction('delete', [$cuenta]);

    expect(User::query()->whereKey($cuenta->getKey())->exists())->toBeFalse();
    comprobarCierreAlBorrarDesdePanel($ordenes);

    $pendienteAjena = BillingOrder::query()->findOrFail($ajenas['pendiente']->id);
    $abandonadaAjena = BillingOrder::query()->findOrFail($ajenas['abandonada']->id);

    expect($pendienteAjena->status)->toBe(OrderStatus::Pending)
        ->and($pendienteAjena->failure_reason)->toBeNull()
        ->and($abandonadaAjena->status)->toBe(OrderStatus::Failed)
        ->and($abandonadaAjena->failure_reason)->toBe('aborted')
        ->and($abandonadaAjena->user_id)->toBe($this->delegado->getKey());
});

it('un borrado frenado por el candado de administrador deja las órdenes intactas', function () {
    $unico = User::factory()->create();
    $unico->assignRole((string) config('filament-shield.super_admin.name', 'super_admin'));
    $ordenes = ordenesDeCuentaBorradaDesdePanel($unico, $this->plan);

    $this->actingAs($this->delegado);

    livewire(ListUsers::class)
        ->callTableBulkAction('delete', [$unico])
        ->assertNotified('No se pudo eliminar');

    $pendiente = BillingOrder::query()->findOrFail($ordenes['pendiente']->id);

    expect(User::query()->whereKey($unico->getKey())->exists())->toBeTrue()
        ->and($pendiente->status)->toBe(OrderStatus::Pending)
        ->and($pendiente->failure_reason)->toBeNull();
});

it('la acción de fila del panel cierra las órdenes abiertas de la cuenta borrada', function () {
    $cuenta = User::factory()->create();
    $ordenes = ordenesDeCuentaBorradaDesdePanel($cuenta, $this->plan);

    $this->actingAs($this->delegado);

    livewire(ListUsers::class)->callTableAction('delete', $cuenta);

    expect(User::query()->whereKey($cuenta->getKey())->exists())->toBeFalse();
    comprobarCierreAlBorrarDesdePanel($ordenes);
});

it('borrar desde la pantalla de edición cierra las órdenes abiertas de la cuenta', function () {
    $cuenta = User::factory()->create();
    $ordenes = ordenesDeCuentaBorradaDesdePanel($cuenta, $this->plan);

    $this->actingAs($this->delegado);

    livewire(EditUser::class, ['record' => $cuenta->getRouteKey()])->callAction('delete');

    expect(User::query()->whereKey($cuenta->getKey())->exists())->toBeFalse();
    comprobarCierreAlBorrarDesdePanel($ordenes);
});

it('el borrado de una cuenta corre entero dentro de una transacción', function () {
    $cuenta = User::factory()->create();
    $base = DB::transactionLevel();
    $niveles = [];

    User::deleted(function () use (&$niveles): void {
        $niveles[] = DB::transactionLevel();
    });

    $cuenta->delete();

    expect($niveles)->toBe([$base + 1]);
});

it('un cobro aprobado que llega tarde sobre una orden cerrada por el borrado se liquida para devolución', function () {
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta);

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
    });
    $this->fake->willReturn(GatewayVerdict::approved(4990, 'CLP'));

    $resultado = app(Billing::class)->confirm($orden);

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and($resultado->user_id)->toBeNull()
        ->and($resultado->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(1);
});

it('un cobro aprobado que llega tarde sobre una orden ya consultada y cerrada se liquida para devolución', function () {
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta);

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'account_deleted_checked']);
    });
    $this->fake->willReturn(GatewayVerdict::approved(4990, 'CLP'));

    $resultado = app(Billing::class)->confirm($orden);

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and($resultado->user_id)->toBeNull()
        ->and($resultado->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(1);
});

it('un commit que se cae sobre una orden ya consultada y cerrada la devuelve a la cola de conciliación', function () {
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta);

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'account_deleted_checked']);

        throw new GatewayFailure('caída');
    });

    expect(fn () => app(Billing::class)->confirm($orden))->toThrow(GatewayFailure::class);

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Failed)
        ->and($orden->failure_reason)->toBe('account_deleted');
});

it('un veredicto pendiente que llega tarde sobre una orden ya consultada y cerrada no la devuelve a la cola', function () {
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta);

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'account_deleted_checked']);
    });
    $this->fake->willReturn(GatewayVerdict::pending());

    $resultado = app(Billing::class)->confirm($orden);

    expect($resultado->status)->toBe(OrderStatus::Failed)
        ->and($resultado->failure_reason)->toBe('account_deleted_checked')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(0);
});

it('un cobro aprobado que llega mientras la conciliación consulta la orden sin dueño se liquida para devolución', function () {
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta);

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'v:d:'.Str::ulid()]);
    });
    $this->fake->willReturn(GatewayVerdict::approved(4990, 'CLP'));

    $resultado = app(Billing::class)->confirm($orden);

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and($resultado->user_id)->toBeNull()
        ->and($resultado->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(1);
});

it('la conciliación recoge el cobro aprobado de una cuenta borrada desde el panel', function () {
    $cuenta = User::factory()->create();
    $orden = ordenDeCobroDirecta($cuenta, $this->plan, [
        'gateway_ref' => 'token-en-el-aire',
        'created_at' => now()->subMinutes(20),
        'updated_at' => now()->subMinutes(20),
    ]);

    $this->actingAs($this->delegado);
    livewire(ListUsers::class)->callTableBulkAction('delete', [$cuenta]);

    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1; cerradas: 1;')
        ->assertExitCode(0);

    $pagada = BillingOrder::query()->findOrFail($orden->id);

    expect($pagada->status)->toBe(OrderStatus::Paid)
        ->and($pagada->failure_reason)->toBe('refund_pending')
        ->and($this->fake->calls)->toBe([['type' => 'status', 'order' => $orden->public_id]]);
});
```

- Si la página `EditUser` exige un permiso más para montarse (403 al llamar `livewire(EditUser::class, …)`), se agrega **solo** ese permiso a la lista `$permisos` del `beforeEach` y se anota en `reporte.md`.
- No se cambia ninguna aserción.

**Rojo** (antes del código):

```
~/bin/carga-segura cc2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify/Billing/BorradoDeCuentaDesdeElPanelTest.php
```

Deben fallar:

- las tres del panel (masiva, de fila y de edición);
- «corre entero dentro de una transacción»;
- «ya consultada y cerrada se liquida»;
- «llega mientras la conciliación consulta la orden sin dueño»;
- «un veredicto pendiente que llega tarde sobre una orden ya consultada y cerrada»: sin el evento la orden sigue `pending`;
- «un commit que se cae sobre una orden ya consultada y cerrada»: sin el evento la orden sigue `pending`;
- «la conciliación recoge…».

«Un borrado frenado por el candado de administrador» tiene que **pasar** en este rojo. Si revienta (por ejemplo con `RoleDoesNotExist`), es un error de preparación y no el rojo esperado: el constructor se detiene y lo escribe en `bloqueo.md`.

«Un borrado frenado por el candado de administrador» pasa antes y después: fija que el candado de `HasRoles` frena el borrado antes del cierre de órdenes. La aserción sobre las órdenes ajenas de «la acción masiva…» también pasa antes, y protege la consulta agrupada.

Fuera de las pruebas nombradas en esta tarea, no se cambia ninguna aserción. Si otra prueba falla, el constructor se detiene y lo escribe en `bloqueo.md`.

«Un cobro aprobado que llega tarde sobre una orden cerrada por el borrado» pasa antes del cambio, porque hoy la marca sigue vigente y se liquida por `Billing.php:461`. Protege la rama nueva de `:430`.

Para comprobar que esa prueba sirve, el constructor implementa primero el evento, `closeOpenOrdersOfDeletedAccount` y el `delete()`, sin la rama nueva de `:430`, y registra este rojo intermedio con `verificar.sh … 2 --rojo`:

```
~/bin/carga-segura cc2-rojo-rama -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify/Billing/BorradoDeCuentaDesdeElPanelTest.php tests/Feature/Calify/Billing/BillingReconcileCommandTest.php tests/Feature/Calify/Billing/BillingServiceTest.php
```

Deben fallar:

- «llega tarde sobre una orden cerrada por el borrado»;
- «llega tarde sobre una orden ya consultada y cerrada»;
- «llega mientras la conciliación consulta la orden sin dueño»;
- «un commit que se cae sobre una orden ya consultada y cerrada»: sin el cambio de `restoreVerificationMarker` queda `account_deleted_checked`;
- la prueba ajustada de `BillingReconcileCommandTest.php:460`;
- en `BillingServiceTest`, «un rescate que se perdió con la cuenta ya borrada deja la traza de la devolución manual» (`:449-472`) y cuatro casos del dataset de `:474`: «aprobado por el monto exacto», «aprobado por otro monto», «aprobado por otra moneda» y «rechazado». El abandono pasa a `account_deleted` y deja de ser rescatable. En `BillingServiceTest` fallan cinco pruebas en total; del dataset solo pasa «sigue pendiente».

Después se agrega la rama.

Verificación:

```
~/bin/carga-segura cc2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify tests/Feature/UserResourceEliminacionTest.php tests/Feature/CandadoDeRolAdministradorTest.php
```

Además, como línea aparte del mismo bloque de verificación, las pruebas de candados con `--fail-on-skipped` (PHPUnit lo acepta en `vendor/phpunit/phpunit/src/TextUI/Configuration/Cli/Builder.php:127` y Pest se lo pasa). Si esa línea sale distinto de 0 sin ninguna prueba saltada, por ejemplo por un error de opción, el constructor lo anota en `bloqueo.md` y no quita el flag. Sale distinto de 0 si alguna queda saltada:

```
~/bin/carga-segura cc2-candados -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/Calify/AccountDeletionConcurrencyTest.php tests/Feature/Calify/Billing/BillingNetworkLockTest.php --fail-on-skipped
```

Commit: `fix(cobros): todo borrado de cuenta, también desde el panel, cierra sus órdenes abiertas`.

## Tarea 3: el panel distingue y filtra las devoluciones pendientes

**Cambio de comportamiento** en `app/Filament/Resources/BillingOrderResource.php`:

- **Columna `status` de la tabla y entrada `status` del detalle.** Hay dos casos de devolución manual: el cobro aprobado de una cuenta borrada (`Billing.php:708-712`) y el cobro con monto o moneda distintos (`Billing.php:497` y `:698-702`).
  - Orden `paid` con `failure_reason === 'refund_pending'`: el texto formateado es `Devolución pendiente`.
  - Orden `failed` con `failure_reason === 'amount_mismatch'`: el texto es `Devolución pendiente (monto distinto)`.
  - En los demás casos queda como hoy.
  - El texto se calcula con el registro, `formatStateUsing(fn (mixed $state, BillingOrder $record): string => …)`, con un helper privado `etiquetaDeEstado(BillingOrder $record): string`.
  - El `->color()` de la tabla también pasa a recibir el registro y devuelve `warning` para los dos casos. El color no tiene prueba propia: lo comprueba la revisión en el diff.
- **Filtro nuevo** `Filter::make('devolucion_pendiente')->label('Devolución pendiente')->toggle()`:
  - lleva, literal y con columnas literales:
    ```php
    ->query(fn (Builder $query): Builder => $query->where(
        fn (Builder $q): Builder => $q
            ->where(fn (Builder $p): Builder => $p->where('status', OrderStatus::Paid->value)->where('failure_reason', 'refund_pending'))
            ->orWhere(fn (Builder $m): Builder => $m->where('status', OrderStatus::Failed->value)->where('failure_reason', 'amount_mismatch'))
    ))
    ```
  - va después de `status` y antes de `periodo`.
- Sigue en solo lectura: sin acciones nuevas.

**Prueba:** agregar al final de `tests/Feature/BillingOrderResourceTest.php`, literal:

```php
it('distingue y filtra las órdenes pagadas con devolución pendiente', function (): void {
    $user = usuarioOrdenes(true);
    $plan = planDeCobro();

    $devolucion = ordenDeCobroDirecta($user, $plan, [
        'status' => OrderStatus::Paid,
        'paid_at' => now(),
        'failure_reason' => 'refund_pending',
    ]);

    $pagada = ordenDeCobroDirecta($user, $plan, [
        'status' => OrderStatus::Paid,
        'paid_at' => now(),
    ]);

    $distinto = ordenDeCobroDirecta($user, $plan, [
        'status' => OrderStatus::Failed,
        'failure_reason' => 'amount_mismatch',
    ]);

    $fallida = ordenDeCobroDirecta($user, $plan, [
        'status' => OrderStatus::Failed,
        'failure_reason' => 'token_expired',
    ]);

    $this->actingAs($user);

    livewire(ListBillingOrders::class)
        ->assertTableColumnFormattedStateSet('status', 'Devolución pendiente', $devolucion)
        ->assertTableColumnFormattedStateSet('status', 'Devolución pendiente (monto distinto)', $distinto)
        ->assertTableColumnFormattedStateSet('status', 'paid', $pagada)
        ->assertTableColumnFormattedStateSet('status', 'failed', $fallida)
        ->filterTable('devolucion_pendiente')
        ->assertCanSeeTableRecords([$devolucion, $distinto])
        ->assertCanNotSeeTableRecords([$pagada, $fallida]);

    $this->actingAs($user)
        ->get(BillingOrderResource::getUrl('view', ['record' => $devolucion]))
        ->assertOk()
        ->assertSee('Devolución pendiente')
        ->assertDontSee('monto distinto');

    $this->actingAs($user)
        ->get(BillingOrderResource::getUrl('view', ['record' => $distinto]))
        ->assertOk()
        ->assertSee('Devolución pendiente (monto distinto)');
});
```

**Rojo:**

```
~/bin/carga-segura cc3-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/BillingOrderResourceTest.php
```

El rojo corre el archivo entero, sin `--filter`. Debe fallar la prueba «distingue y filtra las órdenes pagadas con devolución pendiente».

Verificación:

```
~/bin/carga-segura cc3 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion tests/Feature/BillingOrderResourceTest.php tests/Feature/BillingPoliciesTest.php
test "$(git diff a3cb897 -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e account_deleted_checked)" -ge 1
test "$(git diff a3cb897 -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "borrado de cuenta")" -ge 1
test "$(git diff a3cb897 -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "Devolución pendiente")" -ge 1
```

Commit: `feat(cobros): el panel distingue y filtra las órdenes con devolución pendiente`.

## Respuesta a la crítica del plan (Opus, `critica-plan.md`)

1. **Pendiente vs. rechazado:** aceptada. Solo `REJECTED` pasa a `account_deleted_checked`, y hay una prueba literal del caso `pending`.
2. **Segunda prueba existente:** aceptada. Se nombran las líneas 177 y 203 y se corrige el comentario de `Billing.php:341-344`.
3. **Candado en la ruta de `EditUser`:** aceptada. `User::delete()` va en una transacción.
4. **Órdenes de abandono rescatables:** aceptada. Se cierran con `account_deleted` si tienen `gateway_ref`, y lo comprueba la prueba.
5. **Rojo con `--filter`:** aceptada. Los rojos corren el archivo entero.
6. **Color sin prueba:** el color se especifica, pero sin aserción propia; lo comprueba la revisión en el diff. Se evita depender de una API de prueba de colores que no está verificada en Filament 5.
7. **`amount_mismatch`:** aceptada. Entra en la etiqueta y en el filtro, con prueba. Las líneas citadas de `UserResource` quedan corregidas (162 y 187).

**Decimosexta crítica (Opus):** se acepta. El arquitecto corrió `cc-final` sobre `a3cb897`: 2025 passed, 22 skipped, 1 risky, 0 fallos, salida 0. La suite completa está en verde en la base y no hace falta excluir nada.

**Decimoquinta crítica (Opus):** se acepta la objeción. Las huérfanas de las pruebas 2 y 5 se preparan con `update()` y `updated_at` en T-30, así que la clave `user_id IS NULL` queda fijada por una prueba.

Se anota para el aviso a César: antes de activar Webpay, confirmar con una consulta que no hay órdenes `pending` sin dueño dejadas por borrados anteriores.

**Decimocuarta crítica (Opus):** sin ventanas de cobro perdido. Se aceptan las 4 objeciones menores.

1. `assertDontSee('monto distinto')` en el detalle.
2. Se renombra la segunda prueba de la Tarea 1 y se fija que la orden propia se paga en la primera corrida.
3. El CHANGELOG ya no se repite.
4. `deleteQuietly()` queda anotado.

El docblock de `closeOpenOrdersOfDeletedAccount` nombra los borrados por query builder y `deleteQuietly()`.

**Decimotercera crítica (Opus):** se aceptan las 3 objeciones.

1. La orden con dueño `failed/reference_mismatch` queda en «Fuera de alcance» y en el aviso a César.
2. El CHANGELOG se comprueba con tres verificaciones separadas, una por patrón.
3. Se renombra la segunda prueba de la Tarea 1, que no prueba el orden.

**Duodécima crítica (Opus):** se aceptan las 4 objeciones.

1. Un `commit` que se cae sobre una orden `account_deleted_checked` la devuelve a `account_deleted` en `restoreVerificationMarker`. Tiene su prueba, que entra en los dos rojos de la Tarea 2.
2. Son seis pruebas nuevas en la Tarea 1.
3. El orden por `updated_at` entre las órdenes con dueño es intencional y queda escrito.
4. El riesgo de las pasarelas deshabilitadas se suma al aviso a César.

**Undécima crítica (Opus):** se aceptan las 2 objeciones.

1. El `beforeEach` crea el rol de super administrador con `Role::findOrCreate`, y el rojo de la Tarea 2 exige que la prueba del candado pase.
2. `account_deleted_checked` solo se liquida con un aprobado. Hay una prueba nueva, «un veredicto pendiente que llega tarde…», que falla en el rojo inicial, pasa en el intermedio y protege la restricción.

**Décima crítica (Opus):** se aceptan las 5 objeciones.

1. La consulta de cierre es literal y agrupada. La prueba masiva comprueba que no toca las órdenes del delegado.
2. Se agrega a la Tarea 2 la regla de detenerse ante una prueba no prevista.
3. La verificación de la Tarea 1 corre todo `tests/Feature/Calify`.
4. Hay una prueba nueva para el borrado frenado por el candado de administrador.
5. Queda escrita la regla para `--fail-on-skipped`.

**Novena crítica (Opus):** se aceptan las 2 objeciones.

1. Con el reloj congelado, `save()` pisa `updated_at`. Las 51 huérfanas de la prueba nueva ahora se preparan con `update()` del query builder, con su `updated_at` explícito. Las 50 dudosas quedan con T-30 y la nueva con T-20.
   - No se usó la variante de la crítica (solo la nueva con `update()`). Con ella, la nueva queda como la más antigua y se consume en la primera corrida con el rechazo. En la segunda corrida volvería a perder por `id`.
2. Cada línea de un bloque de verificación es una llamada aparte a `verificar.sh`.

**Octava crítica (Opus):** se aceptan las 2 objeciones.

1. Había una ventana de cobro perdido: 50 huérfanas dudosas podían tapar para siempre a una huérfana nueva. La corrección es ordenar por `updated_at` entre las huérfanas, con su prueba («no tapan a una huérfana más nueva que nunca se consultó»), que entra al rojo de la Tarea 1.
2. La prueba de la Tarea 3 ahora también comprueba la etiqueta «(monto distinto)» en el detalle.

`red-team-fuzzer --help` acepta `--base` (comprobado).

**Séptima crítica (Opus):** sin ventanas nuevas de cobro perdido; se aceptan las 6 objeciones.

1. Se borra la viñeta contradictoria. Si falla otra prueba, el constructor se detiene.
2. «Llega mientras la conciliación consulta» entra en la lista del rojo de la Tarea 2.
3. El rojo intermedio lista los cuatro casos del dataset que fallan, cinco fallos en total en `BillingServiceTest`.
4. Ningún comando lleva comillas simples por dentro. El CHANGELOG se comprueba con `-e`, y Pint revisa el árbol entero con `--test`, que en `a3cb897` pasa limpio: 540 archivos, comprobado.
5. Hay una verificación con `--fail-on-skipped` para las pruebas de candados.
6. `booted()` usa un closure `void` literal.

**Sexta crítica (Opus):** las 5 objeciones, aceptadas.

1. La rama de `:430` liquida un aprobado sobre una orden con la marca `v:d:` de la conciliación, con su prueba.
2. El número de pruebas nuevas queda unificado.
3. El CHANGELOG va en la Tarea 3, con verificación.
4. El rojo de la Tarea 1 lista los nombres exactos que imprime Pest.
5. El rojo intermedio de la Tarea 2 incluye `BillingServiceTest` y sus fallos esperados (cinco, según la séptima crítica).

**Quinta crítica (Opus):**

1. Aceptada: la lista de motivos que vuelven a la cola va en la constante `OWNERLESS_RECHECK_REASONS`.
2. Aceptada: se corrigen la ruta y las líneas de Webpay.
3. Aceptadas las dos opciones: (b) la consulta atiende primero las órdenes con dueño, con su prueba, y (a) el riesgo residual queda anotado y se le avisa a César.
4. Aceptada: el grep se hizo (solo aparece `BillingRejected.php:62`, el código de error de la API) y el constructor lo repite.
5. No se acepta. El `CHANGELOG.md` sí registra las releases de calify (`:33-56`, «Primera release de la API de Calify…»), y #45 escribió en él. La sección de CHANGELOG se mantiene.

**Cuarta crítica (Opus):** se aceptan las 9 objeciones; la tercera, solo en el código.

1. Se ajusta `BillingReconcileCommandTest.php:460-505` con los valores literales.
2. `reference_mismatch` y `amount_mismatch` siguen en la cola, con un dataset de los tres motivos.
3. El cierre pasa a ser estático y no resuelve las pasarelas. No se agrega la prueba con Webpay mal configurado: la dependencia sale del camino, y esa prueba dependería de claves de configuración que no verifiqué.
4. La verificación final corre la suite completa.
5. El docblock dice exactamente qué marcas se pisan.
6. El rojo intermedio queda registrado con `verificar.sh`.
7. Los helpers se renombran y se comprueban con grep antes de escribirlos.
8. La llamada a `->query()` queda literal.
9. Se agrega el caso `abandonada_sin_ref`.

**Tercera crítica (Opus):** las 6 objeciones, aceptadas.

1. La rama de `:430` acepta también `account_deleted_checked`, con su prueba.
2. Los rojos de la Tarea 2 dicen qué pruebas tienen que fallar y cuál pasa antes y después; queda registrada una corrida sin la rama nueva.
3. La Tarea 1 dice cuántas pruebas nuevas son.
4. Las aserciones existentes se ajustan antes del rojo, y el rojo incluye `BillingServiceTest`.
5. Se cita `AccountController.php:171` y se quita el import si queda sin uso.
6. `unexpected_status` sigue en la cola, con su prueba.

**Segunda crítica (Opus):** las 9 objeciones, aceptadas.

1. Un veredicto tardío sobre una orden cerrada por el borrado se liquida (`Billing.php:430`), y hay una prueba nueva.
2. Las aserciones que cambian se nombran una por una (`BillingServiceTest.php:417` y `:500`), y la cláusula genérica pasa a ser un bloqueo.
3. Pint se corre antes de cada commit, y la verificación final le pasa la lista de archivos del diff.
4. Postgres en todas las corridas, ninguna prueba de candados puede quedar `skipped`, y se prueba con `transactionLevel` que `delete()` corre dentro de la transacción.
5. PHPStan se corre en la imagen.
6. Un docblock explica que el borrado pisa la marca de la verificación en curso.
7. «Marcar como devuelta» queda en «Fuera de alcance», y se le avisa a César.
8. Todo pasa por `verificar.sh`.
9. Se corrigen las citas (`AccountController.php:183-192`).

## CHANGELOG

En la Tarea 3 se agregan a `CHANGELOG.md`, bajo la sección sin publicar, tres líneas en español, una por tarea. Si esa sección no existe, se crea con el formato del archivo. `CHANGELOG.md` entra en el commit de la Tarea 3 (`git commit --only -- <rutas> CHANGELOG.md`). Las tres comprobaciones ya están en el bloque de verificación de la Tarea 3; no se repiten.

Cada una de las tres líneas nombra su tema con una de esas expresiones literales.

## Fuera de alcance

- `gateway_ref` en el panel: ya está enmascarado y sin botón de copiar (`BillingOrderResource.php:138-140, 195-197, 225-232`).
- Qué devuelve `GET status` de Transbank para una transacción autorizada y no confirmada: es una pregunta de documentación, sin código.
- Borrados por query builder y `deleteQuietly()`, que no disparan eventos.
- Rellenar las órdenes `pending` sin dueño que hayan dejado borrados anteriores desde el panel. Webpay no está activo en producción, así que no debería haber ninguna. Antes de activarlo, el arquitecto se lo pide confirmar a César con una consulta.
- **Orden con dueño `failed/reference_mismatch` (`Billing.php:485`):** Transbank autorizó un cobro cuya referencia no coincide. No se etiqueta ni se filtra en este carril, porque no está claro a qué orden pertenece el dinero. El arquitecto se lo avisa a César junto con los otros riesgos residuales.
- **Riesgo residual que el arquitecto le avisa a César (pasarelas deshabilitadas):** las órdenes con dueño de una pasarela deshabilitada se saltan con `continue` (`ReconcileBillingOrders.php:103-105`), nunca adelantan `updated_at` y ocupan el lote durante 7 días. Con «primero las con dueño», 50 de ellas dejan sin turno a todas las huérfanas. Hoy el bloqueo existe, pero solo para las órdenes con `id` mayor. Solución para otro carril: filtrar la consulta por `whereIn('gateway', <pasarelas habilitadas>)`.
- **Riesgo residual que el arquitecto le avisa a César:** una huérfana con `unexpected_status`, `reference_mismatch` o `amount_mismatch` se sigue consultando hasta salir de la ventana de 7 días sin dejar traza de devolución. Las dos últimas vienen de un cobro hecho. Ya no tapan a las órdenes con dueño, que van primero. Cerrarlas con traza y alerta queda para otro carril.
- Marcar una devolución como hecha (transición a `refunded`): queda para otro carril. Mientras tanto, el filtro «Devolución pendiente» muestra también las ya devueltas. El arquitecto se lo avisa a César, porque es la vista con la que operaciones concilia dinero.
- Activar Webpay en producción.
- Tocar `tools/dev/**`, `.github/**`, `composer.*`, migraciones, `UserResource.php` y `EditUser.php`.
- Push y PR: los hace el arquitecto tras la revisión.

## Verificación final

```
~/bin/carga-segura cc-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion
~/bin/carga-segura cc-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura cc-pintf -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura cc-rtf -- red-team-fuzzer --base a3cb897 .
~/bin/carga-segura cc-upd -- universal-pattern-detector --with-semgrep .
```

Línea base en `a3cb897`: 0 fallos y salida 0 (2025 passed, 22 skipped, 1 risky), comprobado por el arquitecto.


La primera línea corre la suite completa. Si falla algo ajeno al carril, el constructor lo lista por nombre en `reporte.md`, con la línea de error y la prueba de que también falla en `a3cb897`. No lo ignora por su cuenta: decide el arquitecto.

El cierre remoto es el CI del PR (`Pint + Pest`, gitleaks, imagen, Trivy) en verde, con `headRefOid` igual al HEAD.

PLAN_LISTO
