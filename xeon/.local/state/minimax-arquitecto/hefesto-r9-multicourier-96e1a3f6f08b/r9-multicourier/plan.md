# Plan r9-multicourier — Shipit / Envíame tras una interfaz intercambiable

Repo: `hefesto-scaffold` (entidad Hefesto) · Worktree `~/ai-worktrees/hefesto-r9-multicourier` · Rama
`feature/r9-multicourier-spec` (desde `origin/develop` a62d497) · Spec:
`docs/superpowers/specs/2026-11-29-r9-multicourier-design.md` (léela antes de empezar: decisiones, doc real [V]/[NV]).

Objetivo: backend del módulo de envíos — cotizar, emitir, bajar etiqueta PDF y seguir el envío vía Shipit (principal)
o Envíame (alternativo), con webhook autenticado por cuenta y evento de dominio sin PII para R7. **Solo backend.**

Reglas para el constructor:
- Código, clases y columnas en inglés; mensajes al usuario y comentarios en español. `declare(strict_types=1)`.
- Los tests de aceptación de abajo se copian **literales** a las rutas indicadas. No se editan para que pasen: si un
  test parece contradecir la spec, se deja `bloqueo.md` con el motivo.
- Pest SIEMPRE con `bash .superpowers/minimax/r9-multicourier/pest.sh <rutas>` (MariaDB propia del carril, imagen del
  scaffold) y por `~/bin/carga-segura`. Nada pesado si `free -g` da < 8 GB disponibles o la carga pasa de 30.
- Cada verificación se registra con `bash $S/verificar.sh r9-multicourier <N|final> '<comando>'`.
- Ninguna llamada HTTP real: todos los tests usan `Http::fake` + `Http::preventStrayRequests()`.
- Commit por tarea: `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español, sin atribución a IA. Nunca push, PR ni merge. No leer `.env`.
- Nada de pantallas (Filament/Livewire/Inertia): están fuera de alcance.

## Diagnóstico

- No existe módulo de envíos ni pedidos en el núcleo: `git grep -i -E 'shipment|courier|envio'` no da código en
  `app/`. Tampoco hay modelo de tenant (`git grep -i tenant -- app config` vacío): el tenant de R9 es la cuenta de
  courier (`courier_accounts`) y el pedido lo aporta el sistema que integra vía `App\Shipping\Contracts\Shippable`.
- Patrón de webhook entrante a imitar: `app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:21-58` (verifica,
  valida, no guarda body arbitrario, 202 nuevo / 200 duplicado) y su ruta con throttle en `routes/api.php:34-38`.
  El webhook de courier **no** lleva `headless.webhook` (`bootstrap/app.php:146` → `EnsureVpnOrTunnelAccess`, que
  bloquea Internet) ni `mfa`: lo llama el courier desde Internet.
- Patrón de job con reintentos: `app/Services/HeadlessApi/ProcessRebuildOutbox.php:13-36`.
- Cifrado de PII: `Hefesto\Shared\Casts\EncryptedSeguro` (`vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:36-70`;
  descifra o devuelve crudo). Para credenciales se usa el cast nativo `encrypted:array` (falla cerrado).
- Disco privado: `config/filesystems.php:37-42` (`local` → `storage/app/private`).
- Providers: `bootstrap/providers.php:7-11`. Rutas API con prefijo `api`: `bootstrap/app.php:28-33`.
  Scheduler: `routes/console.php:20-29`.
- `.env.example` es contrato: `tests/Feature/EnvExampleCompletoTest.php` exige documentar toda clave que `env()` lea
  en `config/`.
- `Model::preventLazyLoading` fuera de producción (`app/Providers/AppServiceProvider.php:290`): cargar relaciones con
  `with()` cuando se itere.
- Tests: Pest solo extiende `Tests\TestCase` en `tests/Feature` y `tests/Generador` (`tests/Pest.php:16-18`), por eso
  todo va en `tests/Feature/Shipping/`. Autoload `Tests\\` → `tests/` (`composer.json:54-58`).
- Versiones: Laravel 13.42, PHP 8.4, Pest 4.7.8, Larastan 3.10 nivel 8 (`phpstan.neon:5`), Pint 1.30.
- `registro:tratamiento` no está en develop (solo en `feature/registro-21719`): la declaración `#[Tratamiento]` queda
  en el docblock de `Shipment` (spec §7), no como atributo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy**. Hay dos implementaciones reales desde el día uno
  (Shipit y Envíame) de las mismas cinco operaciones (cotizar, crear, consultar, buscar por referencia, leer el id del
  webhook), más el `FakeCourierDriver` de tests, y el resto del código (servicio, jobs, webhook) no debe saber cuál
  corre: el driver se elige en runtime por `courier_accounts.driver`.
- Regla de conveniencia: usar Strategy cuando se quieren usar distintas variantes de un algoritmo dentro de un objeto
  y poder cambiar de una a otra en tiempo de ejecución, y para aislar la lógica de negocio de los detalles de
  implementación de cada variante.
- Enlace oficial: https://refactoring.guru/design-patterns/strategy
- No se agrega Adapter, Factory Method ni Observer propio: el driver ya adapta cada API, `CourierRegistry` es un mapa
  de configuración y el evento usa el dispatcher de Laravel.

## Tarea 1 — Contrato, DTOs, estados, errores, guardia de etiquetas y registro de drivers

Archivos nuevos:
- `config/shipping.php`
- `app/Shipping/ShipmentStatus.php`, `app/Shipping/LabelUrlGuard.php`, `app/Shipping/CourierRegistry.php`
- `app/Shipping/Contracts/CourierDriver.php`, `app/Shipping/Contracts/Shippable.php`
- `app/Shipping/Data/{Parcel,Destination,Recipient,QuoteRequest,Rate,ShipmentRequest,CourierShipment}.php`
- `app/Shipping/Exceptions/{CourierRequestFailed,UnknownCourierDriver}.php`
- `tests/Support/Shipping/FakeCourierDriver.php` (literal, abajo)
- `tests/Feature/Shipping/ShippingFoundationTest.php` (literal, abajo)
- Editar `.env.example`: bloque documentado con `SHIPPING_QUEUE=default`, `SHIPPING_SHIPIT_LABEL_HOSTS=shipit.cl`,
  `SHIPPING_ENVIAME_ENVIRONMENT=production`, `SHIPPING_ENVIAME_LABEL_HOSTS=storage.googleapis.com,enviame.io`
  (con comentario: los hosts de la API son fijos en el código; esto lo decide el operador, nunca el cliente).

Contratos exactos:

```php
// config/shipping.php (en esta tarea 'drivers' => [], las tareas 3 y 4 agregan shipit y enviame)
return [
    'drivers' => [],
    'timeout' => 10,
    'queue' => env('SHIPPING_QUEUE', 'default'),
    'webhook_per_minute' => 120,
    'webhook_max_bytes' => 65536,
    'shipit' => [
        'label_hosts' => array_values(array_filter(array_map('trim', explode(',', (string) env('SHIPPING_SHIPIT_LABEL_HOSTS', 'shipit.cl'))))),
    ],
    'enviame' => [
        'environment' => env('SHIPPING_ENVIAME_ENVIRONMENT', 'production'),
        'label_hosts' => array_values(array_filter(array_map('trim', explode(',', (string) env('SHIPPING_ENVIAME_LABEL_HOSTS', 'storage.googleapis.com,enviame.io'))))),
    ],
    'labels' => ['disk' => 'local', 'directory' => 'shipping/labels', 'max_bytes' => 5 * 1024 * 1024],
    'retention' => ['personal_data_days' => 90, 'webhook_receipts_days' => 30],
];

enum ShipmentStatus: string
{
    case Pending = 'pending'; case ReadyToShip = 'ready_to_ship'; case InTransit = 'in_transit';
    case AwaitingPickup = 'awaiting_pickup'; case OutForDelivery = 'out_for_delivery'; case Delivered = 'delivered';
    case Failed = 'failed'; case Returned = 'returned'; case Cancelled = 'cancelled'; case Unknown = 'unknown';
    public function isFinal(): bool; // Delivered, Returned, Cancelled
}

interface CourierDriver
{
    public function key(): string;
    /** @param array<string, mixed> $credentials @return list<Rate> */
    public function quote(array $credentials, QuoteRequest $request): array;
    /** @param array<string, mixed> $credentials */
    public function createShipment(array $credentials, ShipmentRequest $request): CourierShipment;
    /** @param array<string, mixed> $credentials */
    public function fetchShipment(array $credentials, string $externalId): CourierShipment;
    /** @param array<string, mixed> $credentials */
    public function findByReference(array $credentials, string $reference): ?CourierShipment;
    /** @param array<string, mixed> $payload */
    public function webhookExternalId(array $payload): ?string;
    /** @return list<string> sufijos de host desde los que se acepta bajar etiquetas */
    public function labelHosts(): array;
}

interface Shippable
{
    public function shippingReference(): string;      // [A-Za-z0-9-]{1,15} (límite de Shipit)
    public function shippingRecipient(): Recipient;
    public function shippingParcel(): Parcel;
    public function shippingItemsCount(): int;
    public function shippingDeclaredValueClp(): int;
    public function shippingDescription(): string;
}

// DTOs: final readonly class, constructor promovido, en App\Shipping\Data
Parcel(float $lengthCm, float $widthCm, float $heightCm, float $weightKg)  // InvalidArgumentException si alguno <= 0; longestSideCm(): float
Destination(string $communeName, string $communeCode)                    // communeCode = código INE (5 dígitos)
Recipient(string $name, string $phone, ?string $email, string $street, string $number, ?string $complement, Destination $destination)
QuoteRequest(Destination $destination, Parcel $parcel, bool $toBranch = false)
Rate(string $courier, string $service, int $priceClp, ?int $days, ?string $serviceCode = null)
ShipmentRequest(string $reference, Recipient $recipient, Parcel $parcel, int $itemsCount, int $declaredValueClp, string $description, ?string $courier = null, ?string $serviceCode = null)
CourierShipment(string $externalId, ShipmentStatus $status, ?string $courierStatus, ?string $trackingNumber, ?string $trackingUrl, ?string $labelUrl, ?string $courier)

final class CourierRequestFailed extends RuntimeException
{
    // constructor privado; propiedades públicas readonly: bool $retryable, ?int $status, ?string $reason
    public static function fromStatus(string $driver, int $status): self; // "{$driver}: HTTP {$status}", retryable si 429 o >= 500, reason "http_{$status}"
    public static function connection(string $driver): self;              // "{$driver}: connection failed", retryable
    public static function rejected(string $driver, string $reason): self; // "{$driver}: {$reason}", no retryable
}
// El mensaje NUNCA incluye body, headers, credenciales ni datos del destinatario.

final class UnknownCourierDriver extends InvalidArgumentException {}

final class LabelUrlGuard
{
    /** @param list<string> $hostSuffixes */
    public static function allows(string $url, array $hostSuffixes): bool;
    // true solo si: parse_url válido, scheme === 'https', sin user/pass, port null o 443, host (minúsculas)
    // igual a un sufijo o terminado en ".{$sufijo}". Lista vacía => false.
}

final class CourierRegistry
{
    public function driver(string $key): CourierDriver; // solo claves de config('shipping.drivers'), comparación exacta;
                                                        // resuelve con app($class) y exige instanceof CourierDriver;
                                                        // si no, UnknownCourierDriver
    /** @return list<string> */
    public function keys(): array;
}
```

Test (copiar literal a `tests/Support/Shipping/FakeCourierDriver.php`):

```php
<?php

declare(strict_types=1);

namespace Tests\Support\Shipping;

use App\Shipping\Contracts\CourierDriver;
use App\Shipping\Data\CourierShipment;
use App\Shipping\Data\QuoteRequest;
use App\Shipping\Data\Rate;
use App\Shipping\Data\ShipmentRequest;
use App\Shipping\Exceptions\CourierRequestFailed;
use App\Shipping\ShipmentStatus;

/**
 * Driver de pruebas: no habla HTTP. Los tests lo registran con
 * `config()->set('shipping.drivers.fake', FakeCourierDriver::class)` y
 * `app()->instance(FakeCourierDriver::class, $fake)`.
 */
final class FakeCourierDriver implements CourierDriver
{
    /** @var list<Rate> */
    public array $rates = [];

    public ?QuoteRequest $lastQuote = null;

    public ?CourierShipment $created = null;

    public ?CourierShipment $fetched = null;

    public ?CourierShipment $byReference = null;

    public ?CourierRequestFailed $failCreateWith = null;

    public int $createCalls = 0;

    public int $fetchCalls = 0;

    public int $findCalls = 0;

    /** @var list<ShipmentRequest> */
    public array $createRequests = [];

    /** @var list<string> */
    public array $hosts = ['labels.courier.test'];

    public function key(): string
    {
        return 'fake';
    }

    public function quote(array $credentials, QuoteRequest $request): array
    {
        $this->lastQuote = $request;

        return $this->rates;
    }

    public function createShipment(array $credentials, ShipmentRequest $request): CourierShipment
    {
        $this->createCalls++;
        $this->createRequests[] = $request;

        if ($this->failCreateWith !== null) {
            throw $this->failCreateWith;
        }

        return $this->created ?? new CourierShipment(
            externalId: 'EXT-1',
            status: ShipmentStatus::ReadyToShip,
            courierStatus: 'in_preparation',
            trackingNumber: null,
            trackingUrl: null,
            labelUrl: null,
            courier: 'chilexpress',
        );
    }

    public function fetchShipment(array $credentials, string $externalId): CourierShipment
    {
        $this->fetchCalls++;

        return $this->fetched ?? throw CourierRequestFailed::rejected('fake', 'not_configured');
    }

    public function findByReference(array $credentials, string $reference): ?CourierShipment
    {
        $this->findCalls++;

        return $this->byReference;
    }

    public function webhookExternalId(array $payload): ?string
    {
        $id = $payload['id'] ?? null;

        return is_int($id) || (is_string($id) && $id !== '') ? (string) $id : null;
    }

    public function labelHosts(): array
    {
        return $this->hosts;
    }
}
```

Test (copiar literal a `tests/Feature/Shipping/ShippingFoundationTest.php`):

```php
<?php

declare(strict_types=1);

use App\Shipping\Contracts\CourierDriver;
use App\Shipping\CourierRegistry;
use App\Shipping\Data\Parcel;
use App\Shipping\Exceptions\CourierRequestFailed;
use App\Shipping\Exceptions\UnknownCourierDriver;
use App\Shipping\LabelUrlGuard;
use App\Shipping\ShipmentStatus;
use Tests\Support\Shipping\FakeCourierDriver;

it('normaliza los estados con valores estables', function (): void {
    expect(array_map(fn (ShipmentStatus $s): string => $s->value, ShipmentStatus::cases()))->toBe([
        'pending', 'ready_to_ship', 'in_transit', 'awaiting_pickup', 'out_for_delivery',
        'delivered', 'failed', 'returned', 'cancelled', 'unknown',
    ]);
});

it('marca como finales solo entregado, devuelto y cancelado', function (ShipmentStatus $status, bool $final): void {
    expect($status->isFinal())->toBe($final);
})->with([
    [ShipmentStatus::Pending, false],
    [ShipmentStatus::ReadyToShip, false],
    [ShipmentStatus::InTransit, false],
    [ShipmentStatus::AwaitingPickup, false],
    [ShipmentStatus::OutForDelivery, false],
    [ShipmentStatus::Delivered, true],
    [ShipmentStatus::Failed, false],
    [ShipmentStatus::Returned, true],
    [ShipmentStatus::Cancelled, true],
    [ShipmentStatus::Unknown, false],
]);

it('rechaza un paquete con medidas o peso no positivos', function (float $l, float $w, float $h, float $kg): void {
    new Parcel($l, $w, $h, $kg);
})->with([
    [0, 10, 10, 1],
    [10, -1, 10, 1],
    [10, 10, 0, 1],
    [10, 10, 10, 0],
])->throws(InvalidArgumentException::class);

it('acepta un paquete válido y conserva sus medidas', function (): void {
    $parcel = new Parcel(20, 15, 10, 1.5);

    expect($parcel->lengthCm)->toBe(20.0)
        ->and($parcel->widthCm)->toBe(15.0)
        ->and($parcel->heightCm)->toBe(10.0)
        ->and($parcel->weightKg)->toBe(1.5)
        ->and($parcel->longestSideCm())->toBe(20.0);
});

it('solo permite bajar etiquetas por https desde hosts de la lista', function (string $url, bool $allowed): void {
    expect(LabelUrlGuard::allows($url, ['shipit.cl', 'storage.googleapis.com']))->toBe($allowed);
})->with([
    'host exacto' => ['https://shipit.cl/labels/1.pdf', true],
    'subdominio' => ['https://cdn.shipit.cl/labels/1.pdf', true],
    'mayúsculas' => ['https://CDN.Shipit.CL/labels/1.pdf', true],
    'otro host permitido' => ['https://storage.googleapis.com/b/1-label.pdf', true],
    'sufijo sin punto' => ['https://evilshipit.cl/1.pdf', false],
    'host que contiene el permitido' => ['https://shipit.cl.evil.test/1.pdf', false],
    'http plano' => ['http://shipit.cl/1.pdf', false],
    'credenciales en la url' => ['https://user:pw@shipit.cl/1.pdf', false],
    'puerto distinto' => ['https://shipit.cl:8443/1.pdf', false],
    'metadatos de la nube' => ['https://169.254.169.254/latest/meta-data', false],
    'esquema file' => ['file:///etc/passwd', false],
    'no es url' => ['no es una url', false],
    'vacía' => ['', false],
]);

it('con lista vacía no permite ningún host', function (): void {
    expect(LabelUrlGuard::allows('https://shipit.cl/1.pdf', []))->toBeFalse();
});

it('clasifica los errores del courier en reintentables o no, sin datos del request', function (): void {
    $forbidden = CourierRequestFailed::fromStatus('shipit', 403);
    $unavailable = CourierRequestFailed::fromStatus('shipit', 503);
    $throttled = CourierRequestFailed::fromStatus('enviame', 429);
    $connection = CourierRequestFailed::connection('shipit');
    $rejected = CourierRequestFailed::rejected('enviame', 'invalid_reference');

    expect($forbidden->retryable)->toBeFalse()
        ->and($forbidden->status)->toBe(403)
        ->and($forbidden->getMessage())->toBe('shipit: HTTP 403')
        ->and($unavailable->retryable)->toBeTrue()
        ->and($throttled->retryable)->toBeTrue()
        ->and($connection->retryable)->toBeTrue()
        ->and($connection->getMessage())->toBe('shipit: connection failed')
        ->and($rejected->retryable)->toBeFalse()
        ->and($rejected->reason)->toBe('invalid_reference')
        ->and($rejected->getMessage())->toBe('enviame: invalid_reference');
});

it('resuelve un driver registrado por el operador desde el contenedor', function (): void {
    config()->set('shipping.drivers', ['fake' => FakeCourierDriver::class]);
    $fake = new FakeCourierDriver;
    app()->instance(FakeCourierDriver::class, $fake);

    $registry = app(CourierRegistry::class);

    expect($registry->driver('fake'))->toBe($fake)
        ->and($registry->driver('fake'))->toBeInstanceOf(CourierDriver::class)
        ->and($registry->keys())->toBe(['fake']);
});

it('rechaza un driver que no está en la lista del operador', function (string $key): void {
    config()->set('shipping.drivers', ['fake' => FakeCourierDriver::class]);

    app(CourierRegistry::class)->driver($key);
})->with(['otro', 'https://evil.test', '', 'FAKE'])->throws(UnknownCourierDriver::class);

it('rechaza una clase configurada que no implementa el contrato', function (): void {
    config()->set('shipping.drivers', ['raro' => stdClass::class]);

    app(CourierRegistry::class)->driver('raro');
})->throws(UnknownCourierDriver::class);
```

Verificación:
- Rojo antes de implementar: `bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingFoundationTest.php`
  → falla al cargar: `Pest\Exceptions\DatasetMissing` en «marca como finales…» porque `App\Shipping\ShipmentStatus` no existe (confirmado por el arquitecto el 29-nov; los datasets usan el enum).
- Verde: `~/bin/carga-segura r9-t1 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingFoundationTest.php tests/Feature/EnvExampleCompletoTest.php`
  → `Tests: ... passed`, 0 failed.

Criterios: todos los tests verdes; `EnvExampleCompletoTest` verde con las claves nuevas.

## Tarea 2 — Migraciones y modelos (cuenta, envío, recibo de webhook)

Archivos nuevos:
- `database/migrations/2026_11_29_000001_create_courier_accounts_table.php`
- `database/migrations/2026_11_29_000002_create_shipments_table.php`
- `database/migrations/2026_11_29_000003_create_courier_webhook_receipts_table.php`
- `app/Shipping/ShippingChannel.php` (`enum ShippingChannel: string { case Store = 'store'; case Pos = 'pos'; }`)
- `app/Models/Shipping/CourierAccount.php`, `app/Models/Shipping/Shipment.php`, `app/Models/Shipping/CourierWebhookReceipt.php`
- `tests/Support/Shipping/ShippingFixtures.php`, `tests/Support/Shipping/TestOrder.php` (literales, abajo)
- `tests/Feature/Shipping/ShippingModelsTest.php` (literal, abajo)

Esquema exacto (Schema builder estándar, portable MariaDB/Postgres):

```php
// courier_accounts
$table->id();
$table->ulid('ulid')->unique();
$table->string('driver', 30);
$table->string('label', 120);
$table->text('credentials');                       // cast encrypted:array
$table->char('webhook_token_hash', 64)->nullable();
$table->boolean('enabled')->default(true);
$table->timestamps();

// shipments
$table->id();
$table->ulid('ulid')->unique();
$table->foreignId('courier_account_id')->constrained('courier_accounts')->restrictOnDelete();
$table->morphs('shippable');
$table->string('channel', 10);
$table->string('reference', 15);
$table->string('external_id', 64)->nullable();
$table->string('courier', 60)->nullable();
$table->string('service', 120)->nullable();
$table->string('service_code', 60)->nullable();
$table->unsignedInteger('price_clp')->nullable();
$table->string('status', 30);
$table->string('courier_status', 191)->nullable();
$table->string('tracking_number', 80)->nullable();
$table->text('tracking_url')->nullable();
$table->text('label_source_url')->nullable();
$table->string('label_path', 191)->nullable();
$table->unsignedTinyInteger('creation_attempts')->default(0);
foreach (['recipient_name', 'recipient_phone', 'recipient_email', 'address_street', 'address_number', 'address_complement'] as $c) {
    $table->text($c)->nullable();                  // EncryptedSeguro; null tras la depuración
}
$table->string('commune_name', 80);
$table->string('commune_code', 10);
$table->decimal('length_cm', 8, 2); $table->decimal('width_cm', 8, 2); $table->decimal('height_cm', 8, 2);
$table->decimal('weight_kg', 8, 3);
$table->unsignedSmallInteger('items_count');
$table->unsignedInteger('declared_value_clp');
$table->string('description', 191);
$table->timestamp('status_changed_at')->nullable();
$table->timestamp('last_synced_at')->nullable();
$table->timestamp('pii_purged_at')->nullable();
$table->timestamps();
$table->unique(['courier_account_id', 'reference']);
$table->unique(['courier_account_id', 'external_id']);
$table->index(['status', 'status_changed_at']);

// courier_webhook_receipts (SIN columna de payload: nunca se guarda el body)
$table->id();
$table->foreignId('courier_account_id')->constrained('courier_accounts')->cascadeOnDelete();
$table->char('dedupe_key', 64)->unique();
$table->string('external_id', 64)->nullable();
$table->timestamp('created_at')->nullable();
```

Modelos:
- `CourierAccount`: `use HasUlids;` con `uniqueIds(): ['ulid']` (la PK sigue siendo `id` autoincremental);
  `$fillable = ['driver','label','credentials','enabled']`; `$hidden = ['credentials','webhook_token_hash']`;
  casts `credentials => 'encrypted:array'`, `enabled => 'boolean'`. Métodos:
  `shipments(): HasMany`; `courierDriver(): CourierDriver` (vía `CourierRegistry`);
  `issueWebhookToken(): string` (`Str::random(48)`, guarda `hash('sha256', $token)` con `forceFill()->save()`, devuelve
  el token en claro); `webhookTokenMatches(string $token): bool` (false si hash null o token vacío; `hash_equals`).
- `Shipment`: `use HasUlids;` con `uniqueIds(): ['ulid']`; `$fillable` = todas las columnas de negocio de la tabla
  menos `id`, `ulid`, `courier_account_id`, `shippable_*` y timestamps; casts: `status => ShipmentStatus::class`,
  `channel => ShippingChannel::class`, los seis campos de destinatario/dirección `=> EncryptedSeguro::class`,
  `price_clp|creation_attempts|items_count|declared_value_clp => 'integer'`, dimensiones `decimal:2`, peso `decimal:3`,
  `status_changed_at|last_synced_at|pii_purged_at => 'datetime'`. Relaciones `courierAccount(): BelongsTo`,
  `shippable(): MorphTo`. `recipient(): Recipient` (LogicException si `pii_purged_at` no es null) y
  `parcel(): Parcel` (castea a float). Docblock de clase con la declaración `#[Tratamiento(...)]` de la spec §7
  marcada «activar cuando feature/registro-21719 llegue a develop».
- `CourierWebhookReceipt`: `const UPDATED_AT = null;`, `$fillable = ['courier_account_id','dedupe_key','external_id']`.

Fixtures (copiar literal a `tests/Support/Shipping/ShippingFixtures.php`):

```php
<?php

declare(strict_types=1);

namespace Tests\Support\Shipping;

use App\Models\Shipping\CourierAccount;
use App\Models\Shipping\Shipment;
use App\Shipping\Data\Destination;
use App\Shipping\Data\Parcel;
use App\Shipping\Data\Recipient;
use App\Shipping\ShipmentStatus;
use App\Shipping\ShippingChannel;
use Illuminate\Support\Str;

final class ShippingFixtures
{
    /** @param array<string, string>|null $credentials */
    public static function account(string $driver = 'shipit', ?array $credentials = null, bool $enabled = true): CourierAccount
    {
        return CourierAccount::create([
            'driver' => $driver,
            'label' => 'Cuenta '.$driver,
            'credentials' => $credentials ?? self::credentials($driver),
            'enabled' => $enabled,
        ]);
    }

    /** @return array<string, string> */
    public static function credentials(string $driver): array
    {
        return match ($driver) {
            'enviame' => [
                'api_key' => 'env-key-123',
                'seller_id' => '4321',
                'warehouse_code' => 'BOD-1',
                'origin_commune_code' => '13101',
            ],
            default => ['email' => 'bodega@negocio.test', 'token' => 'shipit-token-123'],
        };
    }

    public static function destination(): Destination
    {
        return new Destination('Rancagua', '06101');
    }

    public static function parcel(): Parcel
    {
        return new Parcel(20, 15, 10, 1.5);
    }

    public static function recipient(): Recipient
    {
        return new Recipient(
            name: 'Rosa Tapia',
            phone: '+56911112222',
            email: 'rosa@cliente.test',
            street: 'Av. Siempre Viva',
            number: '742',
            complement: 'depto 5',
            destination: self::destination(),
        );
    }

    public static function order(int $id = 1001): TestOrder
    {
        return TestOrder::withId($id);
    }

    /** @param array<string, mixed> $attributes */
    public static function shipment(CourierAccount $account, array $attributes = [], ?TestOrder $order = null): Shipment
    {
        $shipment = new Shipment(array_merge([
            'channel' => ShippingChannel::Store,
            'reference' => 'PED-'.Str::upper(Str::random(6)),
            'status' => ShipmentStatus::Pending,
            'recipient_name' => 'Rosa Tapia',
            'recipient_phone' => '+56911112222',
            'recipient_email' => 'rosa@cliente.test',
            'address_street' => 'Av. Siempre Viva',
            'address_number' => '742',
            'address_complement' => 'depto 5',
            'commune_name' => 'Rancagua',
            'commune_code' => '06101',
            'length_cm' => 20,
            'width_cm' => 15,
            'height_cm' => 10,
            'weight_kg' => 1.5,
            'items_count' => 2,
            'declared_value_clp' => 15990,
            'description' => 'Pedido de prueba',
        ], $attributes));
        $shipment->courierAccount()->associate($account);
        $shipment->shippable()->associate($order ?? self::order());
        $shipment->save();

        return $shipment;
    }
}
```

Fixture (copiar literal a `tests/Support/Shipping/TestOrder.php`):

```php
<?php

declare(strict_types=1);

namespace Tests\Support\Shipping;

use App\Shipping\Contracts\Shippable;
use App\Shipping\Data\Parcel;
use App\Shipping\Data\Recipient;
use Illuminate\Database\Eloquent\Model;

/**
 * Pedido de tienda o venta de POS ficticio. No tiene tabla: el morph solo
 * necesita clase e id, y crear una tabla dentro de RefreshDatabase haría un
 * commit implícito en MariaDB.
 */
final class TestOrder extends Model implements Shippable
{
    protected $table = 'shipping_test_orders';

    public string $reference = '';

    public static function withId(int $id, ?string $reference = null): self
    {
        $order = new self;
        $order->forceFill(['id' => $id]);
        $order->exists = true;
        $order->reference = $reference ?? 'PED-'.$id;

        return $order;
    }

    public function shippingReference(): string
    {
        return $this->reference;
    }

    public function shippingRecipient(): Recipient
    {
        return ShippingFixtures::recipient();
    }

    public function shippingParcel(): Parcel
    {
        return ShippingFixtures::parcel();
    }

    public function shippingItemsCount(): int
    {
        return 2;
    }

    public function shippingDeclaredValueClp(): int
    {
        return 15990;
    }

    public function shippingDescription(): string
    {
        return 'Pedido de prueba';
    }
}
```

Test (copiar literal a `tests/Feature/Shipping/ShippingModelsTest.php`):

```php
<?php

declare(strict_types=1);

use App\Models\Shipping\CourierAccount;
use App\Models\Shipping\Shipment;
use App\Shipping\ShipmentStatus;
use App\Shipping\ShippingChannel;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Support\Shipping\ShippingFixtures;
use Tests\Support\Shipping\TestOrder;

uses(RefreshDatabase::class);

it('guarda las credenciales cifradas y nunca las expone al serializar', function (): void {
    $account = ShippingFixtures::account('shipit', ['email' => 'bodega@negocio.test', 'token' => 'tok-secreto-123']);

    $raw = (string) DB::table('courier_accounts')->where('id', $account->id)->value('credentials');
    $fresh = CourierAccount::query()->findOrFail($account->id);

    expect($raw)->not->toContain('tok-secreto-123')
        ->and($raw)->not->toContain('bodega@negocio.test')
        ->and($fresh->credentials)->toBe(['email' => 'bodega@negocio.test', 'token' => 'tok-secreto-123'])
        ->and($fresh->toArray())->not->toHaveKey('credentials')
        ->and($fresh->toArray())->not->toHaveKey('webhook_token_hash')
        ->and($fresh->toJson())->not->toContain('tok-secreto-123');
});

it('da a cada cuenta un ulid público', function (): void {
    $account = ShippingFixtures::account();

    expect(Str::isUlid((string) $account->ulid))->toBeTrue()
        ->and($account->id)->toBeInt();
});

it('emite un token de webhook que solo se guarda como hash', function (): void {
    $account = ShippingFixtures::account();

    $token = $account->issueWebhookToken();
    $fresh = CourierAccount::query()->findOrFail($account->id);

    expect(strlen($token))->toBeGreaterThanOrEqual(40)
        ->and($fresh->webhook_token_hash)->toBe(hash('sha256', $token))
        ->and($fresh->webhookTokenMatches($token))->toBeTrue()
        ->and($fresh->webhookTokenMatches($token.'x'))->toBeFalse()
        ->and($fresh->webhookTokenMatches(''))->toBeFalse();
});

it('una cuenta sin token emitido no acepta ningún token', function (): void {
    $account = ShippingFixtures::account();

    expect($account->webhook_token_hash)->toBeNull()
        ->and($account->webhookTokenMatches('cualquiera'))->toBeFalse();
});

it('rotar el token invalida el anterior', function (): void {
    $account = ShippingFixtures::account();
    $first = $account->issueWebhookToken();
    $second = $account->issueWebhookToken();

    expect($first)->not->toBe($second)
        ->and($account->webhookTokenMatches($first))->toBeFalse()
        ->and($account->webhookTokenMatches($second))->toBeTrue();
});

it('cifra en la base los datos del destinatario y deja la comuna en claro', function (): void {
    $shipment = ShippingFixtures::shipment(ShippingFixtures::account());

    $row = (array) DB::table('shipments')->where('id', $shipment->id)->first();
    $fresh = Shipment::query()->findOrFail($shipment->id);

    foreach (['recipient_name', 'recipient_phone', 'recipient_email', 'address_street', 'address_number', 'address_complement'] as $column) {
        expect((string) $row[$column])->not->toBe('')
            ->and((string) $row[$column])->not->toContain('Rosa')
            ->and((string) $row[$column])->not->toContain('911112222')
            ->and((string) $row[$column])->not->toContain('rosa@cliente.test')
            ->and((string) $row[$column])->not->toContain('Siempre Viva');
    }

    expect($row['commune_name'])->toBe('Rancagua')
        ->and($row['commune_code'])->toBe('06101')
        ->and($fresh->recipient_phone)->toBe('+56911112222')
        ->and($fresh->address_street)->toBe('Av. Siempre Viva');
});

it('arma el destinatario y el paquete como DTOs', function (): void {
    $shipment = ShippingFixtures::shipment(ShippingFixtures::account());

    $recipient = $shipment->recipient();
    $parcel = $shipment->parcel();

    expect($recipient->name)->toBe('Rosa Tapia')
        ->and($recipient->phone)->toBe('+56911112222')
        ->and($recipient->email)->toBe('rosa@cliente.test')
        ->and($recipient->street)->toBe('Av. Siempre Viva')
        ->and($recipient->number)->toBe('742')
        ->and($recipient->complement)->toBe('depto 5')
        ->and($recipient->destination->communeName)->toBe('Rancagua')
        ->and($recipient->destination->communeCode)->toBe('06101')
        ->and($parcel->lengthCm)->toBe(20.0)
        ->and($parcel->weightKg)->toBe(1.5);
});

it('no arma destinatario de un envío con datos depurados', function (): void {
    $shipment = ShippingFixtures::shipment(ShippingFixtures::account(), ['pii_purged_at' => now()]);

    $shipment->recipient();
})->throws(LogicException::class);

it('castea estado y canal a sus enums', function (): void {
    $shipment = ShippingFixtures::shipment(ShippingFixtures::account(), ['channel' => ShippingChannel::Pos]);
    $row = (array) DB::table('shipments')->where('id', $shipment->id)->first();
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($row['status'])->toBe('pending')
        ->and($row['channel'])->toBe('pos')
        ->and($fresh->status)->toBe(ShipmentStatus::Pending)
        ->and($fresh->channel)->toBe(ShippingChannel::Pos)
        ->and(Str::isUlid((string) $fresh->ulid))->toBeTrue();
});

it('la referencia es única por cuenta y se puede repetir entre cuentas', function (): void {
    $a = ShippingFixtures::account();
    $b = ShippingFixtures::account();

    ShippingFixtures::shipment($a, ['reference' => 'PED-1']);
    ShippingFixtures::shipment($b, ['reference' => 'PED-1']);

    expect(fn () => ShippingFixtures::shipment($a, ['reference' => 'PED-1']))->toThrow(QueryException::class);
});

it('el id externo es único por cuenta', function (): void {
    $a = ShippingFixtures::account();

    ShippingFixtures::shipment($a, ['external_id' => '616433']);
    ShippingFixtures::shipment($a, ['external_id' => null]);
    ShippingFixtures::shipment($a, ['external_id' => null]);

    expect(fn () => ShippingFixtures::shipment($a, ['external_id' => '616433']))->toThrow(QueryException::class);
});

it('el envío queda ligado a su cuenta y a su pedido de origen', function (): void {
    $account = ShippingFixtures::account();
    $order = ShippingFixtures::order(2002);

    $shipment = ShippingFixtures::shipment($account, [], $order);
    $fresh = Shipment::query()->with('courierAccount')->findOrFail($shipment->id);

    expect($fresh->shippable_type)->toBe(TestOrder::class)
        ->and((int) $fresh->shippable_id)->toBe(2002)
        ->and($fresh->courierAccount->is($account))->toBeTrue()
        ->and($account->shipments()->count())->toBe(1);
});
```

Verificación: `~/bin/carga-segura r9-t2 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingModelsTest.php tests/Feature/Shipping/ShippingFoundationTest.php`
→ 0 failed.

Criterios: migraciones aplican en MariaDB del carril; PII y credenciales ilegibles en la tabla; unicidades por cuenta.

## Tarea 3 — Driver Shipit

Archivos: `app/Shipping/Drivers/ShipitDriver.php`; editar `config/shipping.php` → `'drivers' => ['shipit' => ShipitDriver::class]`;
test `tests/Feature/Shipping/ShipitDriverTest.php` (literal).

Contrato (doc: https://developers.shipit.cl/v1.0/reference/, ver spec):
- `public const BASE_URL = 'https://api.shipit.cl';` Ningún valor de `$credentials` ni del request cambia el host.
  Cliente: `Http::baseUrl(self::BASE_URL)->withHeaders(['X-Shipit-Email' => …, 'X-Shipit-Access-Token' => …,
  'Accept' => 'application/vnd.shipit.v2'])->asJson()->timeout((int) config('shipping.timeout', 10))
  ->withOptions(['allow_redirects' => false])`. **No** usar `acceptJson()` (pisa la versión del `Accept`).
- Credenciales: `email` y `token` strings no vacíos; si no, `CourierRequestFailed::rejected('shipit', 'invalid_credentials')`
  sin llamar.
- Comunas: `GET /v/communes` cacheado `Cache::remember('shipping:shipit:communes', 86400, …)` como mapa
  `nombreNormalizado => id`, con `Str::upper(Str::ascii(trim($name)))`. Sin coincidencia →
  `rejected('shipit', 'commune_not_found')`.
- `quote`: `POST /v/prices` con `Accept: application/vnd.shipit.v3`, body
  `{package:{length,width,height,weight,destiny: 'Domicilio'|'Sucursal', to_commune_id:int}}`. Mapea `prices[]` a
  `Rate(courier: courier.name, service: name, priceClp: (int) round(price), days: int|null)`; omite ítems sin
  `courier.name` o sin `price`, y los que traen `available_to_shipping === false`.
- `createShipment`: valida `reference` con `/^[A-Za-z0-9-]{1,15}$/` (si no, `rejected('shipit','invalid_reference')`
  sin llamar). `POST /v/packages` (body plano, no envuelto): `reference, full_name, email, cellphone, items_count,
  shipping_type: 'Normal', destiny: 'Domicilio', approx_size: self::approxSize($parcel->longestSideCm()),
  length, width, height, weight, address_attributes{street, number, complement, commune_id, commune}` y
  `courier_for_client` solo si viene `courier`. (Se mandan `commune_id` y `commune` porque la doc es ambigua [NV].)
- `public static function approxSize(float $longestSideCm): string`: ≤10 `'Pequeño (10x10x10cm)'`, ≤30
  `'Mediano (30x30x30cm)'`, ≤50 `'Grande (50x50x50cm)'`, si no `'Muy Grande (>60x60x60cm)'`.
- `fetchShipment`: `externalId` solo dígitos (si no, `rejected('shipit','invalid_external_id')` sin llamar);
  `GET /v/packages/{id}`.
- `findByReference`: valida referencia; `GET /v/packages/reference/{reference}`; 404 → null; toma `packages[0]`; si
  no trae `id` numérico → null (la doc no lo garantiza).
- Respuesta → `CourierShipment`: `externalId` = `(string) id`; `status` por el mapa
  `created→Pending, in_preparation→ReadyToShip, at_shipit→ReadyToShip, in_route→InTransit, by_retired→AwaitingPickup,
  delivered→Delivered, failed→Failed, returned→Returned`, otro → Unknown; `courierStatus` = `courier_status` o, si
  viene null, el `status` crudo; `trackingNumber` = `tracking_number`; `trackingUrl` = `courier_url`;
  `labelUrl` = `ticket_shipit_pdf_url`; `courier` = `courier_for_client`. Lectura defensiva (`data_get`, tipos).
- Errores: respuesta no exitosa → `CourierRequestFailed::fromStatus('shipit', $status)`; `ConnectionException` →
  `CourierRequestFailed::connection('shipit')`.
- `webhookExternalId`: `id` o `package.id`, int o string de solo dígitos; si no, null.
- `labelHosts()`: `config('shipping.shipit.label_hosts')` como `list<string>`. `key()`: `'shipit'`.

Test (copiar literal a `tests/Feature/Shipping/ShipitDriverTest.php`):

```php
<?php

declare(strict_types=1);

use App\Shipping\CourierRegistry;
use App\Shipping\Data\QuoteRequest;
use App\Shipping\Data\ShipmentRequest;
use App\Shipping\Drivers\ShipitDriver;
use App\Shipping\Exceptions\CourierRequestFailed;
use App\Shipping\ShipmentStatus;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Tests\Support\Shipping\ShippingFixtures;

beforeEach(function (): void {
    Http::preventStrayRequests();
    Cache::flush();
    $this->creds = ['email' => 'bodega@negocio.test', 'token' => 'shipit-token-123'];
    $this->communes = Http::response([
        ['id' => 308, 'name' => 'RANCAGUA', 'region_id' => 6],
        ['id' => 1, 'name' => 'SANTIAGO', 'region_id' => 13],
    ]);
    $this->shipmentRequest = new ShipmentRequest(
        reference: 'PED-1001',
        recipient: ShippingFixtures::recipient(),
        parcel: ShippingFixtures::parcel(),
        itemsCount: 2,
        declaredValueClp: 15990,
        description: 'Pedido de prueba',
        courier: 'chilexpress',
    );
});

it('cotiza contra el host fijo de Shipit con sus encabezados y la versión v3', function (): void {
    Http::fake([
        'https://api.shipit.cl/v/communes' => $this->communes,
        'https://api.shipit.cl/v/prices' => Http::response([
            'prices' => [
                ['courier' => ['name' => 'chilexpress'], 'name' => 'DIA HABIL SIGUIENTE', 'price' => 3914, 'days' => 1, 'available_to_shipping' => true],
                ['courier' => ['name' => 'starken'], 'name' => 'NORMAL', 'price' => 3500.4, 'days' => 2],
                ['courier' => ['name' => 'muvsmart'], 'name' => 'NO DISPONIBLE', 'price' => 2000, 'days' => 1, 'available_to_shipping' => false],
            ],
            'lower_price' => ['price' => 3500],
        ], 201),
    ]);

    $rates = app(ShipitDriver::class)->quote($this->creds, new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()));

    expect($rates)->toHaveCount(2)
        ->and($rates[0]->courier)->toBe('chilexpress')
        ->and($rates[0]->service)->toBe('DIA HABIL SIGUIENTE')
        ->and($rates[0]->priceClp)->toBe(3914)
        ->and($rates[0]->days)->toBe(1)
        ->and($rates[1]->courier)->toBe('starken')
        ->and($rates[1]->priceClp)->toBe(3500);

    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://api.shipit.cl/v/prices'
        && $r->method() === 'POST'
        && $r->header('X-Shipit-Email') === ['bodega@negocio.test']
        && $r->header('X-Shipit-Access-Token') === ['shipit-token-123']
        && $r->header('Accept') === ['application/vnd.shipit.v3']
        && $r['package']['to_commune_id'] === 308
        && $r['package']['destiny'] === 'Domicilio'
        && (float) $r['package']['weight'] === 1.5
        && (float) $r['package']['length'] === 20.0);
});

it('cotiza retiro en sucursal cuando se pide', function (): void {
    Http::fake([
        'https://api.shipit.cl/v/communes' => $this->communes,
        'https://api.shipit.cl/v/prices' => Http::response(['prices' => []], 201),
    ]);

    $rates = app(ShipitDriver::class)->quote($this->creds, new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel(), toBranch: true));

    expect($rates)->toBe([]);
    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://api.shipit.cl/v/prices' && $r['package']['destiny'] === 'Sucursal');
});

it('ignora cualquier host que venga en las credenciales', function (): void {
    Http::fake([
        'https://api.shipit.cl/v/communes' => $this->communes,
        'https://api.shipit.cl/v/prices' => Http::response(['prices' => []], 201),
    ]);

    app(ShipitDriver::class)->quote(
        $this->creds + ['base_url' => 'http://169.254.169.254', 'host' => 'evil.test'],
        new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()),
    );

    $urls = Http::recorded()->map(fn (array $pair): string => $pair[0]->url())->all();
    expect($urls)->not->toBeEmpty();
    foreach ($urls as $url) {
        expect($url)->toStartWith('https://api.shipit.cl/');
    }
});

it('guarda en caché la lista de comunas', function (): void {
    Http::fake([
        'https://api.shipit.cl/v/communes' => $this->communes,
        'https://api.shipit.cl/v/prices' => Http::response(['prices' => []], 201),
    ]);
    $driver = app(ShipitDriver::class);
    $request = new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel());

    $driver->quote($this->creds, $request);
    $driver->quote($this->creds, $request);

    $communeCalls = Http::recorded()->filter(fn (array $pair): bool => $pair[0]->url() === 'https://api.shipit.cl/v/communes')->count();
    expect($communeCalls)->toBe(1);
});

it('una comuna desconocida se rechaza sin cotizar', function (): void {
    Http::fake(['https://api.shipit.cl/v/communes' => Http::response([['id' => 1, 'name' => 'SANTIAGO']])]);

    try {
        app(ShipitDriver::class)->quote($this->creds, new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()));
        $this->fail('debía rechazar');
    } catch (CourierRequestFailed $e) {
        expect($e->retryable)->toBeFalse()->and($e->reason)->toBe('commune_not_found');
    }

    Http::assertNotSent(fn (Request $r): bool => str_contains($r->url(), '/v/prices'));
});

it('crea el envío con los campos que pide Shipit y la versión v2', function (): void {
    Http::fake([
        'https://api.shipit.cl/v/communes' => $this->communes,
        'https://api.shipit.cl/v/packages' => Http::response([
            'id' => 616433,
            'reference' => 'PED-1001',
            'status' => 'in_preparation',
            'tracking_number' => null,
            'courier_status' => null,
            'courier_for_client' => 'chilexpress',
            'ticket_shipit_pdf_url' => null,
        ]),
    ]);

    $created = app(ShipitDriver::class)->createShipment($this->creds, $this->shipmentRequest);

    expect($created->externalId)->toBe('616433')
        ->and($created->status)->toBe(ShipmentStatus::ReadyToShip)
        ->and($created->courierStatus)->toBe('in_preparation')
        ->and($created->trackingNumber)->toBeNull()
        ->and($created->labelUrl)->toBeNull()
        ->and($created->courier)->toBe('chilexpress');

    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://api.shipit.cl/v/packages'
        && $r->method() === 'POST'
        && $r->header('Accept') === ['application/vnd.shipit.v2']
        && $r['reference'] === 'PED-1001'
        && $r['full_name'] === 'Rosa Tapia'
        && $r['cellphone'] === '+56911112222'
        && $r['email'] === 'rosa@cliente.test'
        && $r['items_count'] === 2
        && $r['shipping_type'] === 'Normal'
        && $r['destiny'] === 'Domicilio'
        && $r['approx_size'] === 'Mediano (30x30x30cm)'
        && $r['courier_for_client'] === 'chilexpress'
        && $r['address_attributes']['street'] === 'Av. Siempre Viva'
        && $r['address_attributes']['number'] === '742'
        && $r['address_attributes']['complement'] === 'depto 5'
        && $r['address_attributes']['commune_id'] === 308);
});

it('elige el tamaño aproximado según el lado mayor', function (float $side, string $size): void {
    expect(ShipitDriver::approxSize($side))->toBe($size);
})->with([
    [10, 'Pequeño (10x10x10cm)'],
    [10.5, 'Mediano (30x30x30cm)'],
    [30, 'Mediano (30x30x30cm)'],
    [50, 'Grande (50x50x50cm)'],
    [50.1, 'Muy Grande (>60x60x60cm)'],
]);

it('rechaza sin llamar a Shipit una referencia inválida', function (string $reference): void {
    Http::fake();
    $request = new ShipmentRequest(
        reference: $reference,
        recipient: ShippingFixtures::recipient(),
        parcel: ShippingFixtures::parcel(),
        itemsCount: 1,
        declaredValueClp: 1000,
        description: 'x',
    );

    try {
        app(ShipitDriver::class)->createShipment($this->creds, $request);
        $this->fail('debía rechazar');
    } catch (CourierRequestFailed $e) {
        expect($e->retryable)->toBeFalse()->and($e->reason)->toBe('invalid_reference');
    }

    Http::assertNothingSent();
})->with(['PED-1234567890AB', '', 'PED 1', 'PED/1']);

it('rechaza sin llamar a Shipit credenciales incompletas', function (): void {
    Http::fake();

    expect(fn () => app(ShipitDriver::class)->quote(['email' => 'x@y.test'], new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel())))
        ->toThrow(CourierRequestFailed::class, 'shipit: invalid_credentials');
    Http::assertNothingSent();
});

it('normaliza los estados de Shipit al consultar un envío', function (string $shipit, ShipmentStatus $expected): void {
    Http::fake(['https://api.shipit.cl/v/packages/616433' => Http::response([
        'id' => 616433,
        'status' => $shipit,
        'tracking_number' => '99887766',
        'courier_status' => 'En reparto',
        'courier_url' => 'https://www.chilexpress.cl/seguimiento/99887766',
        'courier_for_client' => 'chilexpress',
        'ticket_shipit_pdf_url' => 'https://shipit.cl/labels/616433.pdf',
    ])]);

    $snapshot = app(ShipitDriver::class)->fetchShipment($this->creds, '616433');

    expect($snapshot->status)->toBe($expected)
        ->and($snapshot->externalId)->toBe('616433')
        ->and($snapshot->trackingNumber)->toBe('99887766')
        ->and($snapshot->courierStatus)->toBe('En reparto')
        ->and($snapshot->trackingUrl)->toBe('https://www.chilexpress.cl/seguimiento/99887766')
        ->and($snapshot->labelUrl)->toBe('https://shipit.cl/labels/616433.pdf');
})->with([
    ['created', ShipmentStatus::Pending],
    ['in_preparation', ShipmentStatus::ReadyToShip],
    ['at_shipit', ShipmentStatus::ReadyToShip],
    ['in_route', ShipmentStatus::InTransit],
    ['by_retired', ShipmentStatus::AwaitingPickup],
    ['delivered', ShipmentStatus::Delivered],
    ['failed', ShipmentStatus::Failed],
    ['returned', ShipmentStatus::Returned],
    ['algo_nuevo', ShipmentStatus::Unknown],
]);

it('usa el estado crudo de Shipit cuando no trae courier_status', function (): void {
    Http::fake(['https://api.shipit.cl/v/packages/5' => Http::response(['id' => 5, 'status' => 'in_route'])]);

    $snapshot = app(ShipitDriver::class)->fetchShipment($this->creds, '5');

    expect($snapshot->courierStatus)->toBe('in_route')
        ->and($snapshot->trackingNumber)->toBeNull()
        ->and($snapshot->labelUrl)->toBeNull();
});

it('rechaza un id externo que no es numérico sin llamar a Shipit', function (): void {
    Http::fake();

    expect(fn () => app(ShipitDriver::class)->fetchShipment($this->creds, '../../admin'))
        ->toThrow(CourierRequestFailed::class, 'shipit: invalid_external_id');
    Http::assertNothingSent();
});

it('clasifica los errores HTTP y de conexión de Shipit', function (string $kind, bool $retryable): void {
    Http::fake(['https://api.shipit.cl/v/packages/5' => match ($kind) {
        'auth' => Http::response(['message' => 'forbidden'], 403),
        'validation' => Http::response(['message' => 'bad'], 422),
        'down' => Http::response([], 503),
        'throttled' => Http::response([], 429),
        default => Http::failedConnection(),
    }]);

    try {
        app(ShipitDriver::class)->fetchShipment($this->creds, '5');
        $this->fail('debía fallar');
    } catch (CourierRequestFailed $e) {
        expect($e->retryable)->toBe($retryable)
            ->and($e->getMessage())->not->toContain('shipit-token-123')
            ->and($e->getMessage())->not->toContain('bodega@negocio.test');
    }
})->with([
    ['auth', false],
    ['validation', false],
    ['down', true],
    ['throttled', true],
    ['connection', true],
]);

it('busca un envío por referencia y tolera que no venga el id', function (array $body, ?string $expected): void {
    Http::fake(['https://api.shipit.cl/v/packages/reference/PED-1001' => Http::response($body)]);

    $found = app(ShipitDriver::class)->findByReference($this->creds, 'PED-1001');

    expect($found?->externalId)->toBe($expected);
})->with([
    'con id' => [['packages' => [['id' => 616433, 'reference' => 'PED-1001', 'status' => 'in_preparation']]], '616433'],
    'sin id' => [['packages' => [['reference' => 'PED-1001']]], null],
    'vacío' => [['packages' => []], null],
]);

it('una referencia que Shipit no conoce es null y no un error', function (): void {
    Http::fake(['https://api.shipit.cl/v/packages/reference/PED-1001' => Http::response([], 404)]);

    expect(app(ShipitDriver::class)->findByReference($this->creds, 'PED-1001'))->toBeNull();
});

it('lee el id del envío desde el webhook de Shipit', function (array $payload, ?string $expected): void {
    expect(app(ShipitDriver::class)->webhookExternalId($payload))->toBe($expected);
})->with([
    'plano' => [['id' => 616433, 'status' => 'in_route'], '616433'],
    'string' => [['id' => '616433'], '616433'],
    'anidado' => [['package' => ['id' => 5]], '5'],
    'sin id' => [[], null],
    'no numérico' => [['id' => '1; drop table'], null],
]);

it('toma los hosts de etiqueta de la configuración del operador', function (): void {
    config()->set('shipping.shipit.label_hosts', ['shipit.cl', 'labels.example.test']);

    expect(app(ShipitDriver::class)->labelHosts())->toBe(['shipit.cl', 'labels.example.test'])
        ->and(app(ShipitDriver::class)->key())->toBe('shipit')
        ->and(app(CourierRegistry::class)->driver('shipit'))->toBeInstanceOf(ShipitDriver::class);
});
```

Verificación: `~/bin/carga-segura r9-t3 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShipitDriverTest.php`
→ 0 failed.

## Tarea 4 — Driver Envíame

Archivos: `app/Shipping/Drivers/EnviameDriver.php`; `config/shipping.php` → `'drivers' => ['shipit' => ShipitDriver::class, 'enviame' => EnviameDriver::class]`
(en ese orden); test `tests/Feature/Shipping/EnviameDriverTest.php` (literal).

Contrato (OpenAPI v2 https://docs.enviame.io/redocusaurus/plugin-redoc-1.yaml, ver spec):
- `public const PRODUCTION_URL = 'https://api.enviame.io/api';` `public const STAGING_URL = 'https://stage.api.enviame.io/api';`
  Host = `STAGING_URL` solo si `config('shipping.enviame.environment') === 'staging'`; cualquier otro valor →
  `PRODUCTION_URL`. Mismas opciones de cliente que Shipit (timeout, sin redirecciones), `Accept: application/json`.
- Credenciales: `api_key` (string no vacío) y `seller_id` (`/^\d+$/`) siempre; `origin_commune_code` (`/^\d+$/`) para
  cotizar; `warehouse_code` (no vacío) para crear; `rates_api_key` opcional. Faltantes o inválidas →
  `rejected('enviame','invalid_credentials')` sin llamar.
- `quote`: `GET /v1/prices` con header `x-api-key` (= `rates_api_key` ?? `api_key`) y query `from_place_code`
  (origin_commune_code), `to_place_code` (destination communeCode), `weight`, `length`, `width`, `height`. Cada
  `data[].services[]` → `Rate(courier: data[].carrier, service: name, priceClp: (int) round(price),
  days: transit_days numérico ? (int) : null, serviceCode: code)`.
- `createShipment`: valida referencia como Shipit. `POST /s2/v2/companies/{seller_id}/deliveries` con header
  `api-key`. Body: `shipping_order{imported_id, n_packages: 1, content_description, order_price: declaredValueClp,
  weight, type: 'delivery'}`, `shipping_origin{warehouse_code}`, `shipping_destination{customer{name, phone, email},
  delivery_address{place: communeName, full_address: trim("$street $number"), information: complement ?? ''}}`,
  `dimensions{length, width, height}` y `carrier{carrier_code, carrier_service}` solo si viene `courier` (el
  `carrier_service` solo si viene `serviceCode`).
- `fetchShipment`: id solo dígitos (si no, `rejected('enviame','invalid_external_id')`);
  `GET /s2/v2/deliveries/{id}/tracking` con `api-key`.
- `findByReference`: valida referencia; `GET /s2/v2/deliveries/{reference}/tracking?all_matches=true`; 404 → null;
  `data` puede ser lista (toma el primero) u objeto; sin `identifier` → null.
- Respuesta → `CourierShipment` desde `data` (o la raíz si no hay `data`): `externalId` = `identifier`; `status` por
  `status.id`: `1→Pending; 5,26→ReadyToShip; 6,7,8→InTransit; 9→OutForDelivery; 10,11→Delivered; 12,49→Cancelled;
  14→Returned; 17,19,41→Failed`; otro → Unknown (se mapea por id, no por `code`, que se repite); `courierStatus` =
  `status.name`; `trackingNumber`; `trackingUrl` = `tracking_url`; `labelUrl` = `label.PDF`; `courier` = `carrier`.
- Errores como Shipit con driver `'enviame'`. `webhookExternalId`: `identifier` numérico. `labelHosts()` desde config.
  `key()`: `'enviame'`.

Test (copiar literal a `tests/Feature/Shipping/EnviameDriverTest.php`):

```php
<?php

declare(strict_types=1);

use App\Shipping\CourierRegistry;
use App\Shipping\Data\QuoteRequest;
use App\Shipping\Data\ShipmentRequest;
use App\Shipping\Drivers\EnviameDriver;
use App\Shipping\Drivers\ShipitDriver;
use App\Shipping\Exceptions\CourierRequestFailed;
use App\Shipping\ShipmentStatus;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Support\Shipping\ShippingFixtures;

beforeEach(function (): void {
    Http::preventStrayRequests();
    config()->set('shipping.enviame.environment', 'production');
    $this->creds = ShippingFixtures::credentials('enviame');
    $this->shipmentRequest = new ShipmentRequest(
        reference: 'PED-1001',
        recipient: ShippingFixtures::recipient(),
        parcel: ShippingFixtures::parcel(),
        itemsCount: 2,
        declaredValueClp: 15990,
        description: 'Pedido de prueba',
        courier: 'BLX',
        serviceCode: 'EX',
    );
});

it('cotiza con x-api-key y los códigos de comuna de origen y destino', function (): void {
    Http::fake(['https://api.enviame.io/api/v1/prices*' => Http::response([
        'status' => 'success',
        'data' => [
            ['carrier' => 'BLX', 'name' => 'Blue Express', 'services' => [
                ['name' => 'Express', 'code' => 'EX', 'price' => 4200, 'transit_days' => 1],
                ['name' => 'Estándar', 'code' => 'ST', 'price' => 3100.6, 'transit_days' => '3'],
            ]],
            ['carrier' => 'CHX', 'name' => 'Chilexpress', 'services' => [
                ['name' => 'Día hábil siguiente', 'code' => 'DHS', 'price' => 4500],
            ]],
        ],
    ])]);

    $rates = app(EnviameDriver::class)->quote($this->creds, new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()));

    expect($rates)->toHaveCount(3)
        ->and($rates[0]->courier)->toBe('BLX')
        ->and($rates[0]->service)->toBe('Express')
        ->and($rates[0]->serviceCode)->toBe('EX')
        ->and($rates[0]->priceClp)->toBe(4200)
        ->and($rates[0]->days)->toBe(1)
        ->and($rates[1]->priceClp)->toBe(3101)
        ->and($rates[1]->days)->toBe(3)
        ->and($rates[2]->courier)->toBe('CHX')
        ->and($rates[2]->days)->toBeNull();

    Http::assertSent(function (Request $r): bool {
        parse_str((string) parse_url($r->url(), PHP_URL_QUERY), $query);

        return str_starts_with($r->url(), 'https://api.enviame.io/api/v1/prices?')
            && $r->method() === 'GET'
            && $r->header('x-api-key') === ['env-key-123']
            && $query['from_place_code'] === '13101'
            && $query['to_place_code'] === '06101'
            && (float) $query['weight'] === 1.5
            && (float) $query['length'] === 20.0;
    });
});

it('usa la clave de tarifas propia si la cuenta la trae', function (): void {
    Http::fake(['https://api.enviame.io/api/v1/prices*' => Http::response(['status' => 'success', 'data' => []])]);

    app(EnviameDriver::class)->quote($this->creds + ['rates_api_key' => 'rates-key-9'], new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()));

    Http::assertSent(fn (Request $r): bool => $r->header('x-api-key') === ['rates-key-9']);
});

it('solo cambia a staging por configuración del operador y nunca a otro host', function (string $environment, string $prefix): void {
    config()->set('shipping.enviame.environment', $environment);
    Http::fake(['*' => Http::response(['status' => 'success', 'data' => []])]);

    app(EnviameDriver::class)->quote(
        $this->creds + ['base_url' => 'http://169.254.169.254'],
        new QuoteRequest(ShippingFixtures::destination(), ShippingFixtures::parcel()),
    );

    Http::assertSent(fn (Request $r): bool => str_starts_with($r->url(), $prefix));
})->with([
    ['staging', 'https://stage.api.enviame.io/api/v1/prices?'],
    ['production', 'https://api.enviame.io/api/v1/prices?'],
    ['http://evil.test', 'https://api.enviame.io/api/v1/prices?'],
    ['', 'https://api.enviame.io/api/v1/prices?'],
]);

it('crea la entrega con api-key y el seller en la ruta', function (): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/companies/4321/deliveries' => Http::response([
        'status' => 'success',
        'data' => [
            'identifier' => 778899,
            'imported_id' => 'PED-1001',
            'tracking_number' => 'BX123',
            'status' => ['id' => 1, 'code' => 'PENDING', 'name' => 'Creado'],
            'label' => ['PDF' => 'https://storage.googleapis.com/enviame/778899-label.pdf'],
            'carrier' => 'BLX',
        ],
    ])]);

    $created = app(EnviameDriver::class)->createShipment($this->creds, $this->shipmentRequest);

    expect($created->externalId)->toBe('778899')
        ->and($created->status)->toBe(ShipmentStatus::Pending)
        ->and($created->courierStatus)->toBe('Creado')
        ->and($created->trackingNumber)->toBe('BX123')
        ->and($created->labelUrl)->toBe('https://storage.googleapis.com/enviame/778899-label.pdf')
        ->and($created->courier)->toBe('BLX');

    Http::assertSent(fn (Request $r): bool => $r->method() === 'POST'
        && $r->header('api-key') === ['env-key-123']
        && $r['shipping_order']['imported_id'] === 'PED-1001'
        && $r['shipping_order']['n_packages'] === 1
        && $r['shipping_order']['content_description'] === 'Pedido de prueba'
        && $r['shipping_order']['order_price'] === 15990
        && (float) $r['shipping_order']['weight'] === 1.5
        && $r['shipping_order']['type'] === 'delivery'
        && $r['shipping_origin']['warehouse_code'] === 'BOD-1'
        && $r['shipping_destination']['customer']['name'] === 'Rosa Tapia'
        && $r['shipping_destination']['customer']['phone'] === '+56911112222'
        && $r['shipping_destination']['customer']['email'] === 'rosa@cliente.test'
        && $r['shipping_destination']['delivery_address']['place'] === 'Rancagua'
        && $r['shipping_destination']['delivery_address']['full_address'] === 'Av. Siempre Viva 742'
        && $r['shipping_destination']['delivery_address']['information'] === 'depto 5'
        && (float) $r['dimensions']['length'] === 20.0
        && $r['carrier']['carrier_code'] === 'BLX'
        && $r['carrier']['carrier_service'] === 'EX');
});

it('no manda carrier cuando no se eligió courier', function (): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/companies/4321/deliveries' => Http::response([
        'status' => 'success',
        'data' => ['identifier' => 1, 'status' => ['id' => 1, 'name' => 'Creado']],
    ])]);
    $request = new ShipmentRequest(
        reference: 'PED-1001',
        recipient: ShippingFixtures::recipient(),
        parcel: ShippingFixtures::parcel(),
        itemsCount: 1,
        declaredValueClp: 1000,
        description: 'x',
    );

    app(EnviameDriver::class)->createShipment($this->creds, $request);

    Http::assertSent(fn (Request $r): bool => ! array_key_exists('carrier', $r->data()));
});

it('rechaza sin llamar a Envíame un seller_id que no es numérico', function (string $seller): void {
    Http::fake();

    try {
        app(EnviameDriver::class)->createShipment(['seller_id' => $seller] + $this->creds, $this->shipmentRequest);
        $this->fail('debía rechazar');
    } catch (CourierRequestFailed $e) {
        expect($e->retryable)->toBeFalse()->and($e->reason)->toBe('invalid_credentials');
    }

    Http::assertNothingSent();
})->with(['../../x', '12/34', '', 'abc']);

it('normaliza los estados de Envíame por status_id al consultar el tracking', function (int $statusId, ShipmentStatus $expected): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/deliveries/778899/tracking' => Http::response([
        'status' => 'success',
        'data' => [
            'identifier' => 778899,
            'tracking_number' => 'BX123',
            'status' => ['id' => $statusId, 'name' => 'Estado '.$statusId],
            'label' => ['PDF' => 'https://storage.googleapis.com/enviame/778899-label.pdf'],
            'carrier' => 'BLX',
            'tracking_url' => 'https://tracking.enviame.io/BX123',
        ],
    ])]);

    $snapshot = app(EnviameDriver::class)->fetchShipment($this->creds, '778899');

    expect($snapshot->status)->toBe($expected)
        ->and($snapshot->courierStatus)->toBe('Estado '.$statusId)
        ->and($snapshot->trackingNumber)->toBe('BX123')
        ->and($snapshot->trackingUrl)->toBe('https://tracking.enviame.io/BX123')
        ->and($snapshot->labelUrl)->toBe('https://storage.googleapis.com/enviame/778899-label.pdf');
})->with([
    [1, ShipmentStatus::Pending],
    [5, ShipmentStatus::ReadyToShip],
    [26, ShipmentStatus::ReadyToShip],
    [6, ShipmentStatus::InTransit],
    [7, ShipmentStatus::InTransit],
    [8, ShipmentStatus::InTransit],
    [9, ShipmentStatus::OutForDelivery],
    [10, ShipmentStatus::Delivered],
    [11, ShipmentStatus::Delivered],
    [12, ShipmentStatus::Cancelled],
    [49, ShipmentStatus::Cancelled],
    [14, ShipmentStatus::Returned],
    [17, ShipmentStatus::Failed],
    [19, ShipmentStatus::Failed],
    [41, ShipmentStatus::Failed],
    [999, ShipmentStatus::Unknown],
]);

it('rechaza un id externo que no es numérico sin llamar a Envíame', function (): void {
    Http::fake();

    expect(fn () => app(EnviameDriver::class)->fetchShipment($this->creds, '1/../../x'))
        ->toThrow(CourierRequestFailed::class, 'enviame: invalid_external_id');
    Http::assertNothingSent();
});

it('busca por referencia con all_matches y tolera lista u objeto', function (array $data, ?string $expected): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/deliveries/PED-1001/tracking*' => Http::response(['status' => 'success', 'data' => $data])]);

    $found = app(EnviameDriver::class)->findByReference($this->creds, 'PED-1001');

    expect($found?->externalId)->toBe($expected);
    Http::assertSent(fn (Request $r): bool => str_contains($r->url(), 'all_matches=true'));
})->with([
    'lista' => [[['identifier' => 778899, 'status' => ['id' => 1]]], '778899'],
    'objeto' => [['identifier' => 778899, 'status' => ['id' => 1]], '778899'],
    'vacío' => [[], null],
]);

it('una referencia que Envíame no conoce es null', function (): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/deliveries/PED-1001/tracking*' => Http::response(['status' => 'error'], 404)]);

    expect(app(EnviameDriver::class)->findByReference($this->creds, 'PED-1001'))->toBeNull();
});

it('clasifica los errores de Envíame', function (int $status, bool $retryable): void {
    Http::fake(['https://api.enviame.io/api/s2/v2/deliveries/5/tracking' => Http::response(['message' => 'api-key Unauthorized.'], $status)]);

    try {
        app(EnviameDriver::class)->fetchShipment($this->creds, '5');
        $this->fail('debía fallar');
    } catch (CourierRequestFailed $e) {
        expect($e->retryable)->toBe($retryable)->and($e->getMessage())->not->toContain('env-key-123');
    }
})->with([[401, false], [422, false], [500, true], [429, true]]);

it('lee el identifier desde el webhook de Envíame', function (array $payload, ?string $expected): void {
    expect(app(EnviameDriver::class)->webhookExternalId($payload))->toBe($expected);
})->with([
    [['identifier' => 778899, 'status_id' => 7], '778899'],
    [['identifier' => '778899'], '778899'],
    [['id' => 778899], null],
    [['identifier' => 'x; y'], null],
]);

it('registra por defecto los dos drivers del operador', function (): void {
    $registry = app(CourierRegistry::class);

    expect($registry->keys())->toBe(['shipit', 'enviame'])
        ->and($registry->driver('enviame'))->toBeInstanceOf(EnviameDriver::class)
        ->and($registry->driver('shipit'))->toBeInstanceOf(ShipitDriver::class)
        ->and(app(EnviameDriver::class)->key())->toBe('enviame')
        ->and(app(EnviameDriver::class)->labelHosts())->toBe(['storage.googleapis.com', 'enviame.io']);
});
```

Verificación: `~/bin/carga-segura r9-t4 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/EnviameDriverTest.php tests/Feature/Shipping/ShipitDriverTest.php`
→ 0 failed.

## Tarea 5 — Servicio, jobs en cola, etiqueta privada y evento para R7

Archivos:
- `app/Shipping/ShippingService.php`, `app/Shipping/ShipmentStatusUpdater.php`
- `app/Shipping/Jobs/{CreateCourierShipment,SyncShipmentStatus,DownloadShipmentLabel}.php`
- `app/Shipping/Events/ShipmentStatusChanged.php`
- test `tests/Feature/Shipping/ShippingServiceTest.php` (literal)

Contratos:

```php
final class ShippingService
{
    public function __construct(private readonly CourierRegistry $registry) {}
    /** @return list<Rate> */
    public function quote(CourierAccount $account, Shippable $order, bool $toBranch = false): array;
    public function requestShipment(CourierAccount $account, Model&Shippable $order, ShippingChannel $channel, ?Rate $rate = null): Shipment;
}
```
- `quote`: `rejected($account->driver, 'account_disabled')` si la cuenta está deshabilitada; arma `QuoteRequest`
  con el destino y el paquete del pedido.
- `requestShipment`: cuenta deshabilitada → `CourierRequestFailed::rejected($account->driver, 'account_disabled')`
  sin crear nada; referencia que no cumple `/^[A-Za-z0-9-]{1,15}$/` → `InvalidArgumentException`. Si ya existe un
  envío de esa cuenta con esa referencia, lo devuelve sin crear otro ni despachar (idempotente). Si no: crea el
  `Shipment` en `Pending` con la foto del destinatario, el paquete, `items_count`, `declared_value_clp`,
  `description`, `channel`, y `courier/service/service_code/price_clp` desde la `Rate`, asociado a la cuenta y al
  pedido (morph); luego `CreateCourierShipment::dispatch($shipment->id)->afterCommit()`.

```php
final class ShipmentStatusUpdater
{
    /** Aplica la foto del courier. Devuelve true si cambió el estado normalizado. */
    public function apply(Shipment $shipment, CourierShipment $snapshot): bool;
    public function markFailed(Shipment $shipment, string $courierStatus): void;
}
```
- `apply`: guarda `external_id` (si estaba null), `courier_status` (truncado a 191), `tracking_number`, `tracking_url`,
  `courier` (si viene), `last_synced_at = now()`. Si `snapshot->status === Unknown` **no** toca `status`. Si el estado
  cambió: `status`, `status_changed_at = now()` y `ShipmentStatusChanged::dispatch(...)` con el estado anterior. Si
  trae `labelUrl` distinto del guardado y `label_path` es null: guarda `label_source_url` y despacha
  `DownloadShipmentLabel`.
- `markFailed`: `status = Failed`, `courier_status`, `status_changed_at`; evento si cambió.

Jobs (todos `implements ShouldQueue`, `use Dispatchable, InteractsWithQueue, Queueable, SerializesModels`,
constructor `public function __construct(public readonly int $shipmentId)` + `onQueue(config('shipping.queue'))`,
`handle(...)` con dependencias inyectadas por método):
- `CreateCourierShipment`: `public int $tries = 3; public function backoff(): array { return [30, 120, 600]; }`.
  `handle(CourierRegistry $registry, ShipmentStatusUpdater $updater)`: carga el envío con su cuenta; si ya tiene
  `external_id`, termina. Lee `creation_attempts` antes de incrementarlo (`increment`): si era > 0, primero
  `findByReference` y, si encuentra, `apply` y termina. Si no, `createShipment` con `ShipmentRequest` desde el
  envío (`recipient()`, `parcel()`, `courier`, `service_code`) y `apply`. `CourierRequestFailed` no reintentable →
  `markFailed($shipment, $e->getMessage())` sin relanzar; reintentable → se relanza. `failed(Throwable $e)` →
  `markFailed($shipment, 'creation_failed')`.
- `SyncShipmentStatus`: `$tries = 5`, `backoff(): [60, 300, 900, 3600]`, `middleware(): [(new WithoutOverlapping('shipment:'.$this->shipmentId))->releaseAfter(30)->expireAfter(120)]`.
  `handle`: sin `external_id` no hace nada; `fetchShipment` + `apply`. No reintentable → `Log::warning` con el ulid y
  el mensaje (nunca PII) y termina; reintentable → relanza.
- `DownloadShipmentLabel`: `$tries = 5`, `backoff(): [60, 300, 900, 3600]`. Si ya hay `label_path` o no hay
  `label_source_url`, termina. Si `LabelUrlGuard::allows($url, $driver->labelHosts())` es false → `Log::warning` y
  termina **sin pedir nada**. `Http::withOptions(['allow_redirects' => false])->timeout(15)->get($url)`: respuesta no
  200 → `RuntimeException` (reintenta); body > `config('shipping.labels.max_bytes')` o que no empieza con `%PDF-` →
  `Log::warning` y termina sin guardar. Guarda en `Storage::disk(config('shipping.labels.disk'))` en
  `"{directory}/{ulid}.pdf"` y setea `label_path`.

```php
final class ShipmentStatusChanged implements ShouldDispatchAfterCommit
{
    use Dispatchable;
    public function __construct(
        public readonly string $shipmentUlid,
        public readonly ShipmentStatus $previous,
        public readonly ShipmentStatus $current,
        public readonly ?string $trackingNumber,
        public readonly ?string $trackingUrl,
        public readonly ?string $courier,
        public readonly CarbonImmutable $occurredAt,
    ) {}
}
```
Contrato para R7 (docblock del evento): sin PII; quien necesite el teléfono carga
`Shipment::where('ulid', $e->shipmentUlid)` y lee `recipient_phone` (puede ser null tras la depuración).

Test (copiar literal a `tests/Feature/Shipping/ShippingServiceTest.php`):

```php
<?php

declare(strict_types=1);

use App\Models\Shipping\Shipment;
use App\Shipping\Data\CourierShipment;
use App\Shipping\Data\Rate;
use App\Shipping\Events\ShipmentStatusChanged;
use App\Shipping\Exceptions\CourierRequestFailed;
use App\Shipping\Jobs\CreateCourierShipment;
use App\Shipping\Jobs\DownloadShipmentLabel;
use App\Shipping\Jobs\SyncShipmentStatus;
use App\Shipping\ShipmentStatus;
use App\Shipping\ShippingChannel;
use App\Shipping\ShippingService;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;
use Tests\Support\Shipping\FakeCourierDriver;
use Tests\Support\Shipping\ShippingFixtures;
use Tests\Support\Shipping\TestOrder;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    Http::preventStrayRequests();
    Storage::fake('local');
    config()->set('shipping.drivers.fake', FakeCourierDriver::class);
    $this->fake = new FakeCourierDriver;
    app()->instance(FakeCourierDriver::class, $this->fake);
    $this->account = ShippingFixtures::account('fake', ['token' => 'x']);
});

it('cotiza con los datos del pedido', function (): void {
    $this->fake->rates = [new Rate('chilexpress', 'DIA HABIL SIGUIENTE', 3914, 1)];

    $rates = app(ShippingService::class)->quote($this->account, ShippingFixtures::order());

    expect($rates)->toHaveCount(1)
        ->and($rates[0]->priceClp)->toBe(3914)
        ->and($this->fake->lastQuote?->destination->communeCode)->toBe('06101')
        ->and($this->fake->lastQuote?->parcel->weightKg)->toBe(1.5)
        ->and($this->fake->lastQuote?->toBranch)->toBeFalse();
});

it('emite el envío: lo guarda pendiente con la foto del destinatario y lo crea en el courier', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $rate = new Rate('chilexpress', 'DIA HABIL SIGUIENTE', 3914, 1, 'DHS');

    $shipment = app(ShippingService::class)->requestShipment($this->account, ShippingFixtures::order(), ShippingChannel::Pos, $rate);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->reference)->toBe('PED-1001')
        ->and($fresh->channel)->toBe(ShippingChannel::Pos)
        ->and($fresh->courier)->toBe('chilexpress')
        ->and($fresh->service)->toBe('DIA HABIL SIGUIENTE')
        ->and($fresh->service_code)->toBe('DHS')
        ->and($fresh->price_clp)->toBe(3914)
        ->and($fresh->recipient_phone)->toBe('+56911112222')
        ->and($fresh->external_id)->toBe('EXT-1')
        ->and($fresh->status)->toBe(ShipmentStatus::ReadyToShip)
        ->and($fresh->creation_attempts)->toBe(1)
        ->and($this->fake->createCalls)->toBe(1)
        ->and($this->fake->createRequests[0]->reference)->toBe('PED-1001')
        ->and($this->fake->createRequests[0]->courier)->toBe('chilexpress')
        ->and($this->fake->createRequests[0]->serviceCode)->toBe('DHS')
        ->and($this->fake->createRequests[0]->itemsCount)->toBe(2);

    Event::assertDispatchedTimes(ShipmentStatusChanged::class, 1);
    Event::assertDispatched(ShipmentStatusChanged::class, fn (ShipmentStatusChanged $e): bool => $e->shipmentUlid === $fresh->ulid
        && $e->previous === ShipmentStatus::Pending
        && $e->current === ShipmentStatus::ReadyToShip
        && $e->courier === 'chilexpress');
});

it('pedir dos veces el mismo pedido no duplica el envío', function (): void {
    $service = app(ShippingService::class);

    $first = $service->requestShipment($this->account, ShippingFixtures::order(), ShippingChannel::Store);
    $second = $service->requestShipment($this->account, ShippingFixtures::order(), ShippingChannel::Store);

    expect($second->id)->toBe($first->id)
        ->and(Shipment::query()->count())->toBe(1)
        ->and($this->fake->createCalls)->toBe(1);
});

it('no emite con una cuenta deshabilitada', function (): void {
    $this->account->update(['enabled' => false]);

    expect(fn () => app(ShippingService::class)->requestShipment($this->account, ShippingFixtures::order(), ShippingChannel::Store))
        ->toThrow(CourierRequestFailed::class, 'fake: account_disabled');
    expect(Shipment::query()->count())->toBe(0);
});

it('no emite con una referencia que el courier no acepta', function (): void {
    app(ShippingService::class)->requestShipment(
        $this->account,
        TestOrder::withId(5, 'PEDIDO-DEMASIADO-LARGO'),
        ShippingChannel::Store,
    );
})->throws(InvalidArgumentException::class);

it('los jobs van a la cola con reintentos acotados', function (): void {
    $create = new CreateCourierShipment(1);
    $sync = new SyncShipmentStatus(1);
    $label = new DownloadShipmentLabel(1);

    expect($create)->toBeInstanceOf(ShouldQueue::class)
        ->and($sync)->toBeInstanceOf(ShouldQueue::class)
        ->and($label)->toBeInstanceOf(ShouldQueue::class)
        ->and($create->tries)->toBe(3)
        ->and($create->backoff())->toBe([30, 120, 600])
        ->and($sync->tries)->toBe(5)
        ->and($label->tries)->toBe(5)
        ->and($sync->middleware())->not->toBeEmpty();
});

it('al reintentar la creación busca primero por referencia y adopta lo que ya existe', function (): void {
    $shipment = ShippingFixtures::shipment($this->account, ['reference' => 'PED-77', 'creation_attempts' => 1]);
    $this->fake->byReference = new CourierShipment('EXT-9', ShipmentStatus::ReadyToShip, 'in_preparation', null, null, null, 'starken');

    app()->call([new CreateCourierShipment($shipment->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->external_id)->toBe('EXT-9')
        ->and($fresh->courier)->toBe('starken')
        ->and($this->fake->findCalls)->toBe(1)
        ->and($this->fake->createCalls)->toBe(0);
});

it('el primer intento de creación no busca por referencia', function (): void {
    $shipment = ShippingFixtures::shipment($this->account);

    app()->call([new CreateCourierShipment($shipment->id), 'handle']);

    expect($this->fake->findCalls)->toBe(0)->and($this->fake->createCalls)->toBe(1);
});

it('un envío que ya tiene id externo no se vuelve a crear', function (): void {
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-5']);

    app()->call([new CreateCourierShipment($shipment->id), 'handle']);

    expect($this->fake->createCalls)->toBe(0)->and($this->fake->findCalls)->toBe(0);
});

it('un rechazo del courier marca el envío fallido sin reintentar', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $this->fake->failCreateWith = CourierRequestFailed::rejected('fake', 'invalid_address');
    $shipment = ShippingFixtures::shipment($this->account);

    app()->call([new CreateCourierShipment($shipment->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->status)->toBe(ShipmentStatus::Failed)
        ->and($fresh->courier_status)->toBe('fake: invalid_address')
        ->and($fresh->external_id)->toBeNull();
    Event::assertDispatched(ShipmentStatusChanged::class, fn (ShipmentStatusChanged $e): bool => $e->current === ShipmentStatus::Failed);
});

it('un error transitorio se relanza para que la cola reintente', function (): void {
    $this->fake->failCreateWith = CourierRequestFailed::fromStatus('fake', 503);
    $shipment = ShippingFixtures::shipment($this->account);

    expect(fn () => app()->call([new CreateCourierShipment($shipment->id), 'handle']))
        ->toThrow(CourierRequestFailed::class);

    $fresh = Shipment::query()->findOrFail($shipment->id);
    expect($fresh->status)->toBe(ShipmentStatus::Pending)
        ->and($fresh->creation_attempts)->toBe(1);
});

it('agotados los intentos el envío queda fallido', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $shipment = ShippingFixtures::shipment($this->account);

    (new CreateCourierShipment($shipment->id))->failed(new RuntimeException('agotado'));

    expect(Shipment::query()->findOrFail($shipment->id)->status)->toBe(ShipmentStatus::Failed);
    Event::assertDispatchedTimes(ShipmentStatusChanged::class, 1);
});

it('la sincronización toma el estado de la API y avisa solo cuando cambia', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'status' => ShipmentStatus::InTransit]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Delivered, 'Entregado', 'TRK-1', 'https://track.courier.test/TRK-1', null, 'chilexpress');

    app()->call([new SyncShipmentStatus($shipment->id), 'handle']);
    app()->call([new SyncShipmentStatus($shipment->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->status)->toBe(ShipmentStatus::Delivered)
        ->and($fresh->tracking_number)->toBe('TRK-1')
        ->and($fresh->tracking_url)->toBe('https://track.courier.test/TRK-1')
        ->and($fresh->courier_status)->toBe('Entregado')
        ->and($fresh->status_changed_at)->not->toBeNull()
        ->and($fresh->last_synced_at)->not->toBeNull()
        ->and($this->fake->fetchCalls)->toBe(2);
    Event::assertDispatchedTimes(ShipmentStatusChanged::class, 1);
    Event::assertDispatched(ShipmentStatusChanged::class, fn (ShipmentStatusChanged $e): bool => $e->previous === ShipmentStatus::InTransit
        && $e->current === ShipmentStatus::Delivered
        && $e->trackingNumber === 'TRK-1'
        && $e->trackingUrl === 'https://track.courier.test/TRK-1');
});

it('un estado desconocido no pisa el estado conocido', function (): void {
    Event::fake([ShipmentStatusChanged::class]);
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'status' => ShipmentStatus::InTransit]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::Unknown, 'estado_raro', null, null, null, null);

    app()->call([new SyncShipmentStatus($shipment->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->status)->toBe(ShipmentStatus::InTransit)
        ->and($fresh->courier_status)->toBe('estado_raro');
    Event::assertNotDispatched(ShipmentStatusChanged::class);
});

it('no sincroniza un envío que todavía no existe en el courier', function (): void {
    $shipment = ShippingFixtures::shipment($this->account);

    app()->call([new SyncShipmentStatus($shipment->id), 'handle']);

    expect($this->fake->fetchCalls)->toBe(0);
});

it('baja la etiqueta PDF al disco privado', function (): void {
    Http::fake(['https://labels.courier.test/l/1.pdf' => Http::response('%PDF-1.4 etiqueta', 200, ['Content-Type' => 'application/pdf'])]);
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'status' => ShipmentStatus::ReadyToShip]);
    $this->fake->fetched = new CourierShipment('EXT-1', ShipmentStatus::ReadyToShip, 'in_preparation', 'TRK-1', null, 'https://labels.courier.test/l/1.pdf', 'chilexpress');

    app()->call([new SyncShipmentStatus($shipment->id), 'handle']);
    $fresh = Shipment::query()->findOrFail($shipment->id);

    expect($fresh->label_path)->toBe('shipping/labels/'.$fresh->ulid.'.pdf')
        ->and($fresh->label_source_url)->toBe('https://labels.courier.test/l/1.pdf');
    Storage::disk('local')->assertExists('shipping/labels/'.$fresh->ulid.'.pdf');
    expect(Storage::disk('local')->get('shipping/labels/'.$fresh->ulid.'.pdf'))->toBe('%PDF-1.4 etiqueta');
});

it('no baja etiquetas desde hosts fuera de la lista del driver', function (string $url): void {
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'label_source_url' => $url]);

    app()->call([new DownloadShipmentLabel($shipment->id), 'handle']);

    expect(Shipment::query()->findOrFail($shipment->id)->label_path)->toBeNull();
    Http::assertNothingSent();
})->with([
    'https://169.254.169.254/latest/meta-data',
    'http://labels.courier.test/l/1.pdf',
    'https://labels.courier.test.evil.test/l/1.pdf',
]);

it('descarta una etiqueta que no es PDF o que pasa el tamaño máximo', function (string $body, int $maxBytes): void {
    config()->set('shipping.labels.max_bytes', $maxBytes);
    Http::fake(['https://labels.courier.test/l/1.pdf' => Http::response($body, 200)]);
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'label_source_url' => 'https://labels.courier.test/l/1.pdf']);

    app()->call([new DownloadShipmentLabel($shipment->id), 'handle']);

    expect(Shipment::query()->findOrFail($shipment->id)->label_path)->toBeNull();
    expect(Storage::disk('local')->allFiles('shipping/labels'))->toBe([]);
})->with([
    'html' => ['<html>login</html>', 5_000_000],
    'grande' => ['%PDF-1.4 '.str_repeat('x', 100), 50],
]);

it('no sigue redirecciones al bajar la etiqueta', function (): void {
    Http::fake([
        'https://labels.courier.test/l/1.pdf' => Http::response('', 302, ['Location' => 'http://169.254.169.254/latest']),
    ]);
    $shipment = ShippingFixtures::shipment($this->account, ['external_id' => 'EXT-1', 'label_source_url' => 'https://labels.courier.test/l/1.pdf']);

    try {
        app()->call([new DownloadShipmentLabel($shipment->id), 'handle']);
    } catch (RuntimeException) {
        // un 3xx puede reintentarse; lo que importa es que no se siguió
    }

    expect(Shipment::query()->findOrFail($shipment->id)->label_path)->toBeNull();
    Http::assertSentCount(1);
});

it('el evento de cambio de estado no lleva datos personales y se despacha tras el commit', function (): void {
    $shipment = ShippingFixtures::shipment($this->account);
    $event = new ShipmentStatusChanged(
        shipmentUlid: (string) $shipment->ulid,
        previous: ShipmentStatus::Pending,
        current: ShipmentStatus::InTransit,
        trackingNumber: 'TRK-1',
        trackingUrl: null,
        courier: 'chilexpress',
        occurredAt: now()->toImmutable(),
    );

    $properties = array_map(fn (ReflectionProperty $p): string => $p->getName(), (new ReflectionClass($event))->getProperties(ReflectionProperty::IS_PUBLIC));
    sort($properties);
    $serialized = serialize($event);

    expect($event)->toBeInstanceOf(ShouldDispatchAfterCommit::class)
        ->and($properties)->toBe(['courier', 'current', 'occurredAt', 'previous', 'shipmentUlid', 'trackingNumber', 'trackingUrl'])
        ->and($serialized)->not->toContain('Rosa')
        ->and($serialized)->not->toContain('911112222')
        ->and($serialized)->not->toContain('Siempre Viva');
});
```

Verificación: `~/bin/carga-segura r9-t5 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingServiceTest.php`
→ 0 failed.

## Tarea 6 — Webhook del courier y token por cuenta

Archivos:
- `app/Http/Controllers/Api/V1/CourierWebhookController.php`
- `app/Providers/ShippingServiceProvider.php` (registrado en `bootstrap/providers.php`)
- `app/Console/Commands/ShippingWebhookToken.php`
- editar `routes/api.php`
- test `tests/Feature/Shipping/CourierWebhookTest.php` (literal)

Contrato:
- Ruta: `Route::match(['post', 'put'], '/v1/webhooks/couriers/{accountUlid}', CourierWebhookController::class)
  ->middleware('throttle:courier-webhooks')->name('shipping.webhooks.courier');` con comentario: Shipit manda POST al
  crear y PUT al actualizar; **sin** `headless.webhook`, `auth` ni `mfa` porque llega desde Internet; la autenticidad
  la da el token por cuenta y la integridad, la re-consulta a la API.
- `ShippingServiceProvider::boot()`: `RateLimiter::for('courier-webhooks', fn (Request $r) =>
  Limit::perMinute((int) config('shipping.webhook_per_minute', 120))->by('courier-webhook|'.(string) $r->route('accountUlid').'|'.$r->ip()));`
- Controlador `__invoke(Request $request, string $accountUlid): JsonResponse`, en este orden:
  1. `strlen($request->getContent()) > config('shipping.webhook_max_bytes')` → 413 `{"error":"payload_too_large"}`.
  2. `Str::isUlid($accountUlid)` y cuenta existente y `enabled` (buscar por `ulid`, sin route model binding); si no →
     404 `{"error":"not_found"}` (mismo cuerpo para los tres casos).
  3. `$account->webhookTokenMatches((string) $request->bearerToken())` → si no, 401 `{"error":"unauthorized"}`.
  4. `json_decode($request->getContent(), true)` debe ser array; si no → 400 `{"error":"invalid_payload"}`.
  5. `$externalId = $account->courierDriver()->webhookExternalId($payload)`; buscar el envío **de esa cuenta** con ese
     `external_id`. Si no hay id o no hay envío → 202 `{"status":"accepted"}` sin efecto.
  6. `CourierWebhookReceipt::query()->insertOrIgnore([...dedupe_key = hash('sha256', $account->id.'|'.$body),
     external_id, created_at])`; 0 filas → 200 `{"status":"duplicate"}`.
  7. `SyncShipmentStatus::dispatch($shipment->id)` → 202 `{"status":"accepted"}`.
  Nunca loguear el body ni el token.
- Comando `shipping:webhook-token {account : ULID de la cuenta de courier}`: si no existe → `error` y exit 1. Si
  existe: `issueWebhookToken()` y muestra **una vez** la URL (`route('shipping.webhooks.courier', $ulid)`) y el token,
  con la indicación de configurarlo como `Authorization: Bearer` (Shipit: `authorization.kind = Bearer`; Envíame:
  header personalizado). Exit 0.

Test (copiar literal a `tests/Feature/Shipping/CourierWebhookTest.php`):

```php
<?php

declare(strict_types=1);

use App\Models\Shipping\CourierAccount;
use App\Shipping\Jobs\SyncShipmentStatus;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Schema;
use Tests\Support\Shipping\ShippingFixtures;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    Queue::fake([SyncShipmentStatus::class]);
    RateLimiter::clear('courier-webhooks');
    $this->account = ShippingFixtures::account('shipit');
    $this->token = $this->account->issueWebhookToken();
    $this->shipment = ShippingFixtures::shipment($this->account, ['external_id' => '616433']);
    $this->url = '/api/v1/webhooks/couriers/'.$this->account->ulid;
});

it('acepta un aviso con el token de la cuenta y encola la re-consulta del envío', function (): void {
    $this->postJson($this->url, ['id' => 616433, 'status' => 'in_route'], ['Authorization' => 'Bearer '.$this->token])
        ->assertStatus(202)
        ->assertExactJson(['status' => 'accepted']);

    Queue::assertPushed(SyncShipmentStatus::class, fn (SyncShipmentStatus $job): bool => $job->shipmentId === $this->shipment->id);
    expect(DB::table('courier_webhook_receipts')->count())->toBe(1);
});

it('un aviso repetido es idempotente', function (): void {
    $headers = ['Authorization' => 'Bearer '.$this->token];

    $this->postJson($this->url, ['id' => 616433, 'status' => 'in_route'], $headers)->assertStatus(202);
    $this->postJson($this->url, ['id' => 616433, 'status' => 'in_route'], $headers)
        ->assertStatus(200)
        ->assertExactJson(['status' => 'duplicate']);
    $this->putJson($this->url, ['id' => 616433, 'status' => 'delivered'], $headers)->assertStatus(202);

    Queue::assertPushed(SyncShipmentStatus::class, 2);
});

it('rechaza sin token, con token errado o con el token de otra cuenta', function (?string $kind): void {
    $other = ShippingFixtures::account('shipit');
    $otherToken = $other->issueWebhookToken();
    $headers = match ($kind) {
        'wrong' => ['Authorization' => 'Bearer '.$this->token.'x'],
        'other' => ['Authorization' => 'Bearer '.$otherToken],
        'basic' => ['Authorization' => 'Basic '.base64_encode('u:'.$this->token)],
        default => [],
    };

    $this->postJson($this->url, ['id' => 616433], $headers)
        ->assertStatus(401)
        ->assertExactJson(['error' => 'unauthorized']);

    Queue::assertNothingPushed();
    expect(DB::table('courier_webhook_receipts')->count())->toBe(0);
})->with([null, 'wrong', 'other', 'basic']);

it('responde igual a una cuenta inexistente, deshabilitada o con ulid inválido', function (string $kind): void {
    $disabled = ShippingFixtures::account('shipit', enabled: false);
    $disabledToken = $disabled->issueWebhookToken();
    [$url, $token] = match ($kind) {
        'missing' => ['/api/v1/webhooks/couriers/01JZZZZZZZZZZZZZZZZZZZZZZZ', $this->token],
        'disabled' => ['/api/v1/webhooks/couriers/'.$disabled->ulid, $disabledToken],
        default => ['/api/v1/webhooks/couriers/not-a-ulid', $this->token],
    };

    $this->postJson($url, ['id' => 616433], ['Authorization' => 'Bearer '.$token])
        ->assertStatus(404)
        ->assertExactJson(['error' => 'not_found']);

    Queue::assertNothingPushed();
})->with(['missing', 'disabled', 'invalid']);

it('un aviso de un envío ajeno o desconocido se acepta sin efecto', function (): void {
    $other = ShippingFixtures::account('shipit');
    ShippingFixtures::shipment($other, ['external_id' => '999']);

    $this->postJson($this->url, ['id' => 999], ['Authorization' => 'Bearer '.$this->token])
        ->assertStatus(202)
        ->assertExactJson(['status' => 'accepted']);
    $this->postJson($this->url, ['status' => 'in_route'], ['Authorization' => 'Bearer '.$this->token])
        ->assertStatus(202);

    Queue::assertNothingPushed();
});

it('rechaza un cuerpo demasiado grande o que no es JSON', function (): void {
    $big = json_encode(['id' => 616433, 'relleno' => str_repeat('a', 70_000)], JSON_THROW_ON_ERROR);

    $this->call('POST', $this->url, [], [], [], [
        'HTTP_AUTHORIZATION' => 'Bearer '.$this->token,
        'CONTENT_TYPE' => 'application/json',
    ], $big)->assertStatus(413);

    $this->call('POST', $this->url, [], [], [], [
        'HTTP_AUTHORIZATION' => 'Bearer '.$this->token,
        'CONTENT_TYPE' => 'application/json',
    ], '{no es json')->assertStatus(400);

    Queue::assertNothingPushed();
});

it('limita los avisos por cuenta e IP', function (): void {
    config()->set('shipping.webhook_per_minute', 2);
    $headers = ['Authorization' => 'Bearer '.$this->token];

    $this->postJson($this->url, ['id' => 616433, 'n' => 1], $headers)->assertStatus(202);
    $this->postJson($this->url, ['id' => 616433, 'n' => 2], $headers)->assertStatus(202);
    $this->postJson($this->url, ['id' => 616433, 'n' => 3], $headers)->assertStatus(429);
});

it('no necesita sesión ni segundo factor: lo llama el courier desde Internet', function (): void {
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
        ->postJson($this->url, ['id' => 616433], ['Authorization' => 'Bearer '.$this->token])
        ->assertStatus(202);
});

it('lee el identifier de Envíame en una cuenta Envíame', function (): void {
    $account = ShippingFixtures::account('enviame');
    $token = $account->issueWebhookToken();
    $shipment = ShippingFixtures::shipment($account, ['external_id' => '778899']);

    $this->postJson('/api/v1/webhooks/couriers/'.$account->ulid, ['identifier' => 778899, 'status_id' => 7], ['Authorization' => 'Bearer '.$token])
        ->assertStatus(202);

    Queue::assertPushed(SyncShipmentStatus::class, fn (SyncShipmentStatus $job): bool => $job->shipmentId === $shipment->id);
});

it('el recibo de idempotencia no guarda el cuerpo del aviso', function (): void {
    expect(Schema::getColumnListing('courier_webhook_receipts'))
        ->toEqualCanonicalizing(['id', 'courier_account_id', 'dedupe_key', 'external_id', 'created_at']);
});

it('emite y rota el token por consola mostrándolo una sola vez', function (): void {
    $this->artisan('shipping:webhook-token', ['account' => $this->account->ulid])
        ->expectsOutputToContain('/api/v1/webhooks/couriers/'.$this->account->ulid)
        ->assertExitCode(0);

    $fresh = CourierAccount::query()->findOrFail($this->account->id);
    expect($fresh->webhookTokenMatches($this->token))->toBeFalse()
        ->and($fresh->webhook_token_hash)->not->toBeNull();
});

it('la consola falla con una cuenta que no existe', function (): void {
    $this->artisan('shipping:webhook-token', ['account' => '01JZZZZZZZZZZZZZZZZZZZZZZZ'])
        ->assertExitCode(1);
});
```

Verificación: `~/bin/carga-segura r9-t6 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/CourierWebhookTest.php tests/Feature/HeadlessRebuildWebhookTest.php`
→ 0 failed.

## Tarea 7 — Depuración de datos personales (Ley 21.719) y programación

Archivos: `app/Console/Commands/PurgeShippingPersonalData.php`; editar `routes/console.php`; test
`tests/Feature/Shipping/ShippingPurgeTest.php` (literal).

Contrato:
- `shipping:purge-personal-data`: envíos con `status` en `delivered, returned, cancelled, failed`,
  `status_changed_at <= now()->subDays(config('shipping.retention.personal_data_days'))` y `pii_purged_at` null →
  pone en null los seis campos de destinatario/dirección, `label_source_url` y `label_path` (borrando antes el
  archivo del disco de etiquetas si existe) y `pii_purged_at = now()`. Procesa con `chunkById(200)`. Borra
  `courier_webhook_receipts` con `created_at` anterior a `webhook_receipts_days`. Imprime
  `"{n} envíos depurados, {m} recibos de webhook borrados."` y sale 0.
- `routes/console.php`: `Schedule::command('shipping:purge-personal-data')->dailyAt('03:15')->withoutOverlapping();`
  con comentario que cite la Ley 21.719 (conservación limitada).

Test (copiar literal a `tests/Feature/Shipping/ShippingPurgeTest.php`):

```php
<?php

declare(strict_types=1);

use App\Models\Shipping\Shipment;
use App\Shipping\ShipmentStatus;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Tests\Support\Shipping\ShippingFixtures;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    Storage::fake('local');
    $this->account = ShippingFixtures::account();
});

it('depura los datos personales y la etiqueta de envíos terminados hace más del plazo', function (ShipmentStatus $status): void {
    Storage::disk('local')->put('shipping/labels/x.pdf', '%PDF-1.4');
    $old = ShippingFixtures::shipment($this->account, [
        'status' => $status,
        'status_changed_at' => now()->subDays(91),
        'label_path' => 'shipping/labels/x.pdf',
        'label_source_url' => 'https://shipit.cl/labels/x.pdf',
    ]);

    $this->artisan('shipping:purge-personal-data')->assertExitCode(0);
    $fresh = Shipment::query()->findOrFail($old->id);

    expect($fresh->recipient_name)->toBeNull()
        ->and($fresh->recipient_phone)->toBeNull()
        ->and($fresh->recipient_email)->toBeNull()
        ->and($fresh->address_street)->toBeNull()
        ->and($fresh->address_number)->toBeNull()
        ->and($fresh->address_complement)->toBeNull()
        ->and($fresh->label_path)->toBeNull()
        ->and($fresh->label_source_url)->toBeNull()
        ->and($fresh->pii_purged_at)->not->toBeNull()
        ->and($fresh->commune_name)->toBe('Rancagua')
        ->and($fresh->reference)->toBe($old->reference);
    Storage::disk('local')->assertMissing('shipping/labels/x.pdf');
})->with([
    [ShipmentStatus::Delivered],
    [ShipmentStatus::Returned],
    [ShipmentStatus::Cancelled],
    [ShipmentStatus::Failed],
]);

it('conserva los envíos recientes y los que siguen en curso', function (): void {
    $recent = ShippingFixtures::shipment($this->account, ['status' => ShipmentStatus::Delivered, 'status_changed_at' => now()->subDays(10)]);
    $moving = ShippingFixtures::shipment($this->account, ['status' => ShipmentStatus::InTransit, 'status_changed_at' => now()->subDays(200)]);
    $never = ShippingFixtures::shipment($this->account, ['status' => ShipmentStatus::Delivered, 'status_changed_at' => null]);

    $this->artisan('shipping:purge-personal-data')->assertExitCode(0);

    foreach ([$recent, $moving, $never] as $shipment) {
        $fresh = Shipment::query()->findOrFail($shipment->id);
        expect($fresh->recipient_phone)->toBe('+56911112222')
            ->and($fresh->pii_purged_at)->toBeNull();
    }
});

it('respeta el plazo configurado', function (): void {
    config()->set('shipping.retention.personal_data_days', 5);
    $shipment = ShippingFixtures::shipment($this->account, ['status' => ShipmentStatus::Delivered, 'status_changed_at' => now()->subDays(6)]);

    $this->artisan('shipping:purge-personal-data')->assertExitCode(0);

    expect(Shipment::query()->findOrFail($shipment->id)->pii_purged_at)->not->toBeNull();
});

it('es idempotente y lo informa', function (): void {
    ShippingFixtures::shipment($this->account, ['status' => ShipmentStatus::Delivered, 'status_changed_at' => now()->subDays(91)]);

    $this->artisan('shipping:purge-personal-data')
        ->expectsOutputToContain('1 envíos depurados')
        ->assertExitCode(0);
    $this->artisan('shipping:purge-personal-data')
        ->expectsOutputToContain('0 envíos depurados')
        ->assertExitCode(0);
});

it('borra los recibos de webhook viejos y conserva los recientes', function (): void {
    DB::table('courier_webhook_receipts')->insert([
        ['courier_account_id' => $this->account->id, 'dedupe_key' => str_repeat('a', 64), 'external_id' => '1', 'created_at' => now()->subDays(31)],
        ['courier_account_id' => $this->account->id, 'dedupe_key' => str_repeat('b', 64), 'external_id' => '2', 'created_at' => now()->subDays(1)],
    ]);

    $this->artisan('shipping:purge-personal-data')->assertExitCode(0);

    expect(DB::table('courier_webhook_receipts')->pluck('dedupe_key')->all())->toBe([str_repeat('b', 64)]);
});

it('queda programado a diario', function (): void {
    $events = collect(app(Schedule::class)->events())
        ->filter(fn ($event): bool => str_contains((string) $event->command, 'shipping:purge-personal-data'));

    expect($events)->toHaveCount(1)
        ->and($events->first()->expression)->toBe('15 3 * * *');
});
```

Verificación: `~/bin/carga-segura r9-t7 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingPurgeTest.php`
→ 0 failed.

## Verificación final

Registrar cada una con `verificar.sh r9-multicourier final`:
1. `~/bin/carga-segura r9-final -- bash .superpowers/minimax/r9-multicourier/pest.sh` → suite completa, 0 failed.
2. `~/bin/carga-segura r9-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
3. `./vendor/bin/pint --test app config database routes tests/Feature/Shipping tests/Support/Shipping` → sin cambios.
4. `~/bin/carga-segura seg-r9-fuzzer -- red-team-fuzzer .` y
   `~/bin/carga-segura seg-r9-upd -- universal-pattern-detector --with-semgrep .` → salida 0 (un hallazgo alto se
   corrige).

## Fuera de alcance

- Pantallas: panel de cuentas de courier, botón «cotizar/emitir» en tienda y POS, vista de tracking y descarga de la
  etiqueta. **Parada con César**, diseño con el kit `hefesto-laravel-ui`.
- Firma `sign_body` de Shipit (header y formato no documentados) y cualquier firma de Envíame (no existe).
- Envío masivo (`mass_create`), multipaquete, retiro en sucursal como destino de creación, devoluciones, seguro,
  impresión de manifiestos (`/labels` de Envíame).
- Cobro del envío al cliente final (R1/checkout) y el mensaje por WhatsApp (R7; solo se publica el evento).
- Atributo `#[Tratamiento]` real (depende de `feature/registro-21719`).
- Integración directa con Chilexpress, Starken o Blue Express.
- Cualquier push, PR, merge o despliegue.

PLAN_LISTO
