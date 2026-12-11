# Plan r9-depurado — un aviso tardío no vuelve a bajar la etiqueta de un envío depurado (Ley 21.719)

Repo `hefesto-scaffold` (Hefesto) · worktree `~/ai-worktrees/hefesto-r9-multicourier` · rama
`feature/r9-multicourier-spec` (sobre 22e429c, carril r9-multicourier aprobado). Spec:
`docs/superpowers/specs/2026-11-29-r9-multicourier-design.md` §6 (retención: 90 días, se borran datos y etiqueta).

Reglas: mismas del plan `r9-multicourier`. Pest SIEMPRE con
`~/bin/carga-segura <nombre> -- bash .superpowers/minimax/r9-multicourier/pest.sh <rutas>` (MariaDB propia del carril).
Registrar cada verificación con `bash $S/verificar.sh r9-depurado <N|final> '<comando>'`. Commit con
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en español, sin atribución a IA.
Nunca push/PR/merge; no leer `.env`. El test se copia **literal**; no se edita para que pase.

## Diagnóstico

- `app/Shipping/ShipmentStatusUpdater.php:53-59`: `apply()` decide descargar la etiqueta con
  `labelUrl !== null && labelUrl !== label_source_url && label_path === null`. Tras
  `shipping:purge-personal-data`, `label_source_url` y `label_path` quedan en null y `pii_purged_at` no es null, así
  que un aviso tardío del courier (o cualquier `SyncShipmentStatus`) vuelve a guardar la URL y despacha
  `DownloadShipmentLabel` (`ShipmentStatusUpdater.php:76-78`): el PDF con nombre y dirección del destinatario vuelve
  al disco después del plazo de conservación. Viola la conservación limitada (Ley 21.719) que la spec §6 promete.
- `app/Shipping/Jobs/DownloadShipmentLabel.php:58`: la guardia del job tampoco mira `pii_purged_at`; si una fila
  depurada trae `label_source_url` (por este bug o por una escritura manual), descarga igual.
- `apply()` no escribe campos de destinatario (`recipient_*`, `address_*`): no hay repoblado hoy, pero el test lo
  fija para que no aparezca.
- El estado, `courier_status` y `tracking_number` no son datos personales del destinatario: se siguen actualizando.
- Rojo confirmado por el arquitecto (29-nov): los 5 tests fallan — URL guardada (`:51`), job despachado,
  `StrayRequestException` por la descarga (tests 3 y 4) y etiqueta guardada por el job (`:98`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una guardia de dos condiciones en dos puntos existentes; un
  arreglo de causa no es un patrón.

## Tarea 1 — Sin etiqueta tras la depuración

Archivos:
- `app/Shipping/ShipmentStatusUpdater.php`: en `apply()`, la condición de descarga exige además
  `$shipment->pii_purged_at === null`. Comentario en español citando la Ley 21.719 (conservación limitada).
- `app/Shipping/Jobs/DownloadShipmentLabel.php:58`: la guardia temprana también termina si
  `$shipment->pii_purged_at !== null` (defensa en profundidad), sin pedir nada por HTTP.
- Test nuevo (copiar literal) `tests/Feature/Shipping/ShippingPurgedLabelTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Shipping\Shipment;
use App\Shipping\Data\CourierShipment;
use App\Shipping\Events\ShipmentStatusChanged;
use App\Shipping\Jobs\DownloadShipmentLabel;
use App\Shipping\Jobs\SyncShipmentStatus;
use App\Shipping\ShipmentStatus;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Storage;
use Tests\Support\Shipping\FakeCourierDriver;
use Tests\Support\Shipping\ShippingFixtures;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    Http::preventStrayRequests();
    Storage::fake('local');
    config()->set('shipping.drivers.fake', FakeCourierDriver::class);
    $this->fake = new FakeCourierDriver;
    app()->instance(FakeCourierDriver::class, $this->fake);
    $this->account = ShippingFixtures::account('fake', ['token' => 'x']);
    $this->purged = ShippingFixtures::shipment($this->account, [
        'external_id' => 'EXT-1',
        'status' => ShipmentStatus::Delivered,
        'status_changed_at' => now()->subDays(91),
        'recipient_name' => null,
        'recipient_phone' => null,
        'recipient_email' => null,
        'address_street' => null,
        'address_number' => null,
        'address_complement' => null,
        'label_path' => null,
        'label_source_url' => null,
        'pii_purged_at' => now()->subDay(),
    ]);
});

it('un aviso tardío de un envío depurado no vuelve a bajar la etiqueta', function (): void {
    Http::fake(['https://labels.courier.test/l/1.pdf' => Http::response('%PDF-1.4 etiqueta con dirección', 200)]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Delivered, 'Entregado', 'TRK-1', null, 'https://labels.courier.test/l/1.pdf', 'chilexpress');

    app()->call([new SyncShipmentStatus($this->purged->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($this->purged->id);

    expect($fresh->label_source_url)->toBeNull()
        ->and($fresh->label_path)->toBeNull()
        ->and($fresh->pii_purged_at)->not->toBeNull()
        ->and(Storage::disk('local')->allFiles())->toBe([]);
    Http::assertNothingSent();
});

it('un aviso tardío no despacha la descarga de etiqueta', function (): void {
    Queue::fake([DownloadShipmentLabel::class]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Delivered, 'Entregado', null, null, 'https://labels.courier.test/l/1.pdf', null);

    app()->call([new SyncShipmentStatus($this->purged->id), 'handle']);

    Queue::assertNotPushed(DownloadShipmentLabel::class);
});

it('un aviso tardío no repuebla los datos del destinatario', function (): void {
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Returned, 'Devuelto', 'TRK-1', null, 'https://labels.courier.test/l/1.pdf', 'chilexpress');

    app()->call([new SyncShipmentStatus($this->purged->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($this->purged->id);

    foreach (['recipient_name', 'recipient_phone', 'recipient_email', 'address_street', 'address_number', 'address_complement'] as $column) {
        expect($fresh->{$column})->toBeNull();
    }
});

it('el estado sin datos personales sí se actualiza y avisa', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Returned, 'Devuelto', 'TRK-1', null, 'https://labels.courier.test/l/1.pdf', 'chilexpress');

    app()->call([new SyncShipmentStatus($this->purged->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($this->purged->id);

    expect($fresh->status)->toBe(ShipmentStatus::Returned)
        ->and($fresh->courier_status)->toBe('Devuelto')
        ->and($fresh->tracking_number)->toBe('TRK-1');
    Event::assertDispatched(ShipmentStatusChanged::class, fn (ShipmentStatusChanged $e): bool => $e->previous === ShipmentStatus::Delivered
        && $e->current === ShipmentStatus::Returned);
});

it('el job de etiqueta tampoco descarga para un envío depurado aunque traiga URL', function (): void {
    Http::fake(['https://labels.courier.test/l/1.pdf' => Http::response('%PDF-1.4 etiqueta', 200)]);
    $this->purged->forceFill(['label_source_url' => 'https://labels.courier.test/l/1.pdf'])->save();

    app()->call([new DownloadShipmentLabel($this->purged->id), 'handle']);

    expect(Shipment::query()->findOrFail($this->purged->id)->label_path)->toBeNull()
        ->and(Storage::disk('local')->allFiles())->toBe([]);
    Http::assertNothingSent();
});
```

Verificación:
- Rojo (antes del arreglo): `~/bin/carga-segura r9d-t1 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingPurgedLabelTest.php`
  → `Tests: 5 failed`.
- Verde: `~/bin/carga-segura r9d-t1 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping`
  → 0 failed (incluye `ShippingServiceTest` «baja la etiqueta PDF al disco privado», que debe seguir verde).

Criterios: un envío con `pii_purged_at` nunca vuelve a tener `label_source_url`/`label_path` ni archivo en disco; el
estado sí se actualiza y emite `ShipmentStatusChanged`.

## Verificación final

`verificar.sh r9-depurado final`:
1. `~/bin/carga-segura r9d-final -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping tests/Feature/ApiExigeSegundoFactorTest.php` → 0 failed.
2. `~/bin/carga-segura r9d-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
3. `./vendor/bin/pint --test app/Shipping tests/Feature/Shipping` → sin cambios.
4. `~/bin/carga-segura seg-r9d-fuzzer -- red-team-fuzzer .` y `~/bin/carga-segura seg-r9d-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

## Fuera de alcance

- Cualquier otro cambio del módulo de envíos, pantallas, push/PR/merge.
- Borrar etiquetas que el courier siga sirviendo en su propio almacenamiento (es del courier).

PLAN_LISTO
