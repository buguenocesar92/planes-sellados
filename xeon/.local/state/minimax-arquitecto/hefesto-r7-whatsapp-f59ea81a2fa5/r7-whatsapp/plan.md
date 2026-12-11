# Plan r7-whatsapp: WhatsApp transaccional (backend)

Spec: `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md` (commit 2b6167d). Léela entera antes
de empezar: manda sobre este plan en todo lo que este plan no fije.
Base: `origin/develop` a62d497. Entidad Hefesto. Solo backend: dominio, driver, cola, webhook, consentimiento,
retención. Ninguna vista, ningún recurso Filament.

Reglas del constructor:
- TDD por tarea: primero el archivo de test **tal cual está en este plan** (no lo cambies: es el contrato), luego
  `verificar.sh <slug> N --rojo '<cmd>'`, luego el código, luego `verificar.sh <slug> N '<cmd>'`, luego commit
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>` en español, sin atribución a IA.
- Todo lo pesado por `~/bin/carga-segura r7-<algo> -- <cmd>`. Nada de push, PR ni merge. No leer `.env`.
- `declare(strict_types=1);` en todo archivo PHP nuevo de `app/`, `config/` y `database/`. PHPStan nivel 8 y
  `vendor/bin/pint --test` en verde sobre lo que toques.
- Los tests de aceptación **ya están commiteados** en `tests/Feature/WhatsApp/` (idénticos a los de este plan). No
  los edites. Como `WhatsAppNotifierTest.php` declara una clase que implementa `SendsWhatsApp`, correr la carpeta
  entera antes de la Tarea 4 aborta todo: por eso cada verificación nombra sus archivos.
- Nunca un número de teléfono, un parámetro de plantilla, el token o el app secret en un log, en el mensaje de una
  excepción ni en el payload de un job.

## Diagnóstico

- No existe canal WhatsApp ni proveedor: `app/Notifications/SystemNotification.php:12-21` solo arma correo/base;
  `grep -ri whatsapp app/ config/ routes/` no devuelve nada en a62d497.
- Patrón de outbox a imitar (no reutilizar): `app/Models/HeadlessRebuildOutbox.php:11-27` (estados como constantes,
  `forceFill`), `app/Services/HeadlessApi/ProcessRebuildOutbox.php:13-37` (job `ShouldQueue` que recibe **solo el
  id**). Firma de webhook con `hash_equals`: `app/Services/HeadlessApi/CmsWebhookSignature.php:58-67`.
- La frontera `headless.webhook` (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:31-34`, alias en
  `bootstrap/app.php:146`) exige VPN o Cloudflare Access: Meta no puede pasarla. La ruta de R7 va sin ella; la firma
  es la autenticación.
- Candado: toda ruta `api/` lleva `mfa` (`tests/Feature/ApiExigeSegundoFactorTest.php:55-64`); el middleware deja
  pasar sin sesión (`app/Http/Middleware/TwoFactorAuthentication.php:18-24`). La ruta CMS ya lo hace así
  (`routes/api.php:34-38`).
- `.env.example` es contrato en los dos sentidos (`tests/Feature/EnvExampleCompletoTest.php`): toda clave que
  `config/whatsapp.php` lea se **documenta** (puede ir comentada, como `.env.example:166-174`).
- Cifrado: `Hefesto\Shared\Casts\EncryptedSeguro` (`composer.json:20`; probado en
  `tests/Feature/EncryptedSeguroTest.php`). Ningún modelo lo usa aún.
- Proveedores: `bootstrap/providers.php:7-11`. Agenda: `routes/console.php:82-85` (patrón `->when(fn …)`) y su test
  `tests/Feature/HeadlessRebuildOutboxComandoTest.php:197-217`.
- Tests: Pest 4, `tests/Feature/**` extiende `Tests\TestCase` (`tests/Pest.php:16-17`), MariaDB `sistema_test`,
  `QUEUE_CONNECTION=sync` (`phpunit.xml:31,41`).
- En el Xeon no hay MariaDB en 127.0.0.1:3306 (los tests con `RefreshDatabase` dan `SQLSTATE[HY000] [2002]`).
  Todo Pest corre con `bash .superpowers/minimax/r7-whatsapp/pest.sh <archivos>` (commiteado con el plan): levanta
  una MariaDB 11 propia del carril en 127.0.0.1:33717 y corre Pest en la imagen `hefesto-scaffold-app:release-20261122`
  con un `.env` vacío montado encima (no lee el `.env` del worktree). Mismo patrón que el carril r9.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** para el envío (`WhatsAppGateway` con
  `MetaCloudGateway` y `FakeWhatsAppGateway`, elegido por `WHATSAPP_DRIVER`).
- Regla de conveniencia (`claude-arquitecto.sh patron strategy`, literal): «Conveniente cuando un switch/match
  evalúa tipos o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no
  conviene: un if basta.» Se cumple: el `match (config('whatsapp.driver'))` de `WhatsAppServiceProvider` tiene tres
  ramas (`meta`, `fake`, desconocido → error) y la tercera variante real es el cambio de BSP que la orden de César pide
  de forma explícita («interfaz intercambiable para poder cambiar de BSP»): es requisito, no anticipación. Sin la
  interfaz, `WhatsAppNotifier`, el job y el canal tendrían un `if` por proveedor en cada envío.
- Enlace oficial: https://refactoring.guru/es/design-patterns/strategy
- Nada más: el outbox es una tabla con estados, no un patrón nuevo; no se agregan fábricas, observers ni eventos.

## Tarea 1: configuración, número de teléfono y catálogo cerrado de plantillas

Archivos nuevos: `config/whatsapp.php`, `app/WhatsApp/PhoneNumber.php`, `app/WhatsApp/TemplateCategory.php`,
`app/WhatsApp/TemplateDefinition.php`, `app/WhatsApp/TemplateMessage.php`, `app/WhatsApp/TemplateCatalog.php`,
`app/WhatsApp/Exceptions/UnknownTemplate.php`. Se modifica `.env.example` (bloque comentado nuevo, al final).
Tests: `tests/Feature/WhatsApp/PhoneNumberTest.php`, `tests/Feature/WhatsApp/TemplateCatalogTest.php`.

`config/whatsapp.php` exacto:

```php
<?php

declare(strict_types=1);

/*
 * WhatsApp transaccional (R7). Apagado por defecto: cada negocio lo enciende con
 * SU cuenta de Meta y SU número. Ver docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md.
 * El host de la API no es configurable (SSRF): vive como constante en MetaCloudGateway.
 */
return [
    'enabled' => (bool) env('WHATSAPP_ENABLED', false),
    'driver' => (string) env('WHATSAPP_DRIVER', 'meta'),
    'graph_version' => (string) env('WHATSAPP_GRAPH_VERSION', 'v27.0'),
    'phone_number_id' => env('WHATSAPP_PHONE_NUMBER_ID'),
    'access_token' => env('WHATSAPP_ACCESS_TOKEN'),
    'app_secret' => env('WHATSAPP_APP_SECRET'),
    'verify_token' => env('WHATSAPP_VERIFY_TOKEN'),
    'business_name' => env('WHATSAPP_BUSINESS_NAME'),
    'default_country_code' => (string) env('WHATSAPP_DEFAULT_COUNTRY_CODE', '56'),
    'queue' => (string) env('WHATSAPP_QUEUE', 'notifications'),
    'timeout' => (int) env('WHATSAPP_TIMEOUT', 10),
    'retention_days' => (int) env('WHATSAPP_RETENTION_DAYS', 180),
    'stop_keywords' => ['BAJA', 'STOP', 'NO', 'CANCELAR'],
    'templates' => [
        'order_update' => [
            'name' => 'order_update',
            'language' => 'es',
            'category' => 'utility',
            'parameters' => ['customer_name', 'order_number', 'order_status'],
        ],
        'appointment_confirmation' => [
            'name' => 'appointment_confirmation',
            'language' => 'es',
            'category' => 'utility',
            'parameters' => ['customer_name', 'service_name', 'appointment_at'],
        ],
        'appointment_reminder' => [
            'name' => 'appointment_reminder',
            'language' => 'es',
            'category' => 'utility',
            'parameters' => ['customer_name', 'service_name', 'appointment_at'],
        ],
        'payment_reminder' => [
            'name' => 'payment_reminder',
            'language' => 'es',
            'category' => 'utility',
            'parameters' => ['customer_name', 'amount', 'due_date', 'payment_link'],
        ],
        'shipment_update' => [
            'name' => 'shipment_update',
            'language' => 'es',
            'category' => 'utility',
            'parameters' => ['customer_name', 'order_number', 'shipment_status', 'tracking_url'],
        ],
    ],
];
```

`.env.example`: agregar al final un bloque comentado que nombre **todas** las claves `WHATSAPP_*` de arriba
(`# WHATSAPP_ENABLED=false`, `# WHATSAPP_DRIVER=meta`, …, `# WHATSAPP_RETENTION_DAYS=180`), con una línea que diga
que el token y el app secret son de la cuenta Meta del negocio y nunca se versionan. Sin valores reales.

Contratos (namespace `App\WhatsApp`):

- `enum TemplateCategory: string { case Utility = 'utility'; case Marketing = 'marketing'; case Authentication = 'authentication'; }`
- `final class PhoneNumber` (constructor privado):
  - `public static function fromInput(string $raw): self` — quita espacios, `(`, `)`, `-` y `.`; si queda
    `^\+\d+$` lo usa; si son 9 dígitos que empiezan en `9` antepone `+` y `config('whatsapp.default_country_code')`;
    si son solo dígitos antepone `+`; luego exige `^\+[1-9]\d{7,14}$`. Si no, lanza
    `\InvalidArgumentException('Número de teléfono inválido.')` (el mensaje **nunca** incluye el número).
  - `public function e164(): string` (`+56912345678`), `public function digits(): string` (`56912345678`),
    `public function hash(): string` = `hash_hmac('sha256', $this->e164(), (string) config('app.key'))`.
- `final readonly class TemplateDefinition { public function __construct(public string $key, public string $name, public string $language, public TemplateCategory $category, /** @var list<string> */ public array $parameters) {} }`
- `final readonly class TemplateMessage { /** @param array<string, string> $parameters */ public function __construct(public string $templateKey, public array $parameters) {} }`
- `final class Exceptions\UnknownTemplate extends \InvalidArgumentException`.
- `final class TemplateCatalog`:
  - `public function __construct(array $templates)` (`@param array<string, array<string, mixed>>`): por cada
    entrada valida clave `^[a-z0-9_]{1,64}$`, `name` `^[a-z0-9_]{1,512}$`, `language` `^[a-z]{2,3}(_[A-Z]{2})?$`,
    `parameters` lista no vacía de nombres `^[a-z0-9_]{1,64}$` sin repetidos, y `category` que sea
    `TemplateCategory::Utility`. Cualquier otra cosa: `\InvalidArgumentException`; si la categoría no es utility el
    mensaje contiene `utility`.
  - `public static function fromConfig(): self` (lee `config('whatsapp.templates')`).
  - `public function get(string $key): TemplateDefinition` (lanza `UnknownTemplate`).
  - `/** @return list<string> */ public function keys(): array`.
  - `public function validate(TemplateMessage $message): TemplateDefinition`: las claves de `parameters` deben ser
    **exactamente** las de la definición (ni de más ni de menos); cada valor `string` no vacío tras `trim`, ≤ 1.024
    caracteres (`mb_strlen`), sin `\n`, `\r` ni `\t`. Si no, `\InvalidArgumentException` cuyo mensaje nombra el
    parámetro pero **no** su valor.

Test `tests/Feature/WhatsApp/PhoneNumberTest.php`:

```php
<?php

declare(strict_types=1);

use App\WhatsApp\PhoneNumber;

beforeEach(function (): void {
    config()->set('whatsapp.default_country_code', '56');
});

it('normaliza las formas habituales de escribir un móvil chileno a E.164', function (string $entrada): void {
    $numero = PhoneNumber::fromInput($entrada);

    expect($numero->e164())->toBe('+56912345678')
        ->and($numero->digits())->toBe('56912345678');
})->with([
    'con espacios' => '+56 9 1234 5678',
    'nueve dígitos' => '912345678',
    'con código sin más' => '56912345678',
    'con paréntesis y guiones' => '(+56) 9-1234-5678',
    'con puntos' => '+56.9.1234.5678',
]);

it('acepta un número internacional que ya viene en E.164', function (): void {
    expect(PhoneNumber::fromInput('+16505551234')->e164())->toBe('+16505551234');
});

it('rechaza lo que no es un número sin repetir lo que recibió', function (string $entrada): void {
    try {
        PhoneNumber::fromInput($entrada);
        $this->fail('Debió rechazar el número.');
    } catch (InvalidArgumentException $e) {
        $digitos = preg_replace('/\D/', '', $entrada) ?? '';
        if (strlen($digitos) >= 4) {
            expect($e->getMessage())->not->toContain($digitos);
        }
        expect($e->getMessage())->toBe('Número de teléfono inválido.');
    }
})->with([
    'vacío' => '',
    'letras' => 'abc',
    'empieza en cero' => '+0123456789',
    'muy corto' => '12345',
    'muy largo' => '+5691234567890123',
    'con letras dentro' => '+56 9 1234 abcd',
]);

it('el seudónimo es estable, no contiene el número y depende de la clave de la aplicación', function (): void {
    $uno = PhoneNumber::fromInput('+56 9 1234 5678')->hash();
    $otro = PhoneNumber::fromInput('912345678')->hash();

    expect($uno)->toBe($otro)
        ->and($uno)->toMatch('/^[a-f0-9]{64}$/')
        ->and($uno)->not->toContain('912345678');

    config()->set('app.key', 'base64:'.base64_encode(str_repeat('x', 32)));

    expect(PhoneNumber::fromInput('912345678')->hash())->not->toBe($uno);
});
```

Test `tests/Feature/WhatsApp/TemplateCatalogTest.php`:

```php
<?php

declare(strict_types=1);

use App\WhatsApp\Exceptions\UnknownTemplate;
use App\WhatsApp\TemplateCatalog;
use App\WhatsApp\TemplateCategory;
use App\WhatsApp\TemplateMessage;

function plantillaValida(array $cambios = []): array
{
    return array_merge([
        'name' => 'order_update',
        'language' => 'es',
        'category' => 'utility',
        'parameters' => ['customer_name', 'order_number'],
    ], $cambios);
}

it('la configuración de fábrica trae las cinco plantillas y todas son utility', function (): void {
    $catalogo = TemplateCatalog::fromConfig();

    expect($catalogo->keys())->toEqualCanonicalizing([
        'order_update',
        'appointment_confirmation',
        'appointment_reminder',
        'payment_reminder',
        'shipment_update',
    ]);

    foreach ($catalogo->keys() as $clave) {
        expect($catalogo->get($clave)->category)->toBe(TemplateCategory::Utility);
    }
});

it('entrega la definición con nombre, idioma y parámetros en orden', function (): void {
    $definicion = (new TemplateCatalog(['order_update' => plantillaValida()]))->get('order_update');

    expect($definicion->key)->toBe('order_update')
        ->and($definicion->name)->toBe('order_update')
        ->and($definicion->language)->toBe('es')
        ->and($definicion->parameters)->toBe(['customer_name', 'order_number']);
});

it('una plantilla desconocida no se entrega', function (): void {
    (new TemplateCatalog(['order_update' => plantillaValida()]))->get('promo_navidad');
})->throws(UnknownTemplate::class);

it('el marketing no entra al catálogo: el módulo no carga', function (string $categoria): void {
    expect(fn () => new TemplateCatalog(['promo' => plantillaValida(['category' => $categoria])]))
        ->toThrow(InvalidArgumentException::class, 'utility');
})->with(['marketing', 'authentication', 'cualquier_cosa']);

it('rechaza definiciones mal formadas', function (string $clave, array $definicion): void {
    expect(fn () => new TemplateCatalog([$clave => $definicion]))->toThrow(InvalidArgumentException::class);
})->with([
    'clave con espacios' => ['order update', plantillaValida()],
    'nombre con barra' => ['order_update', plantillaValida(['name' => 'order/../x'])],
    'idioma raro' => ['order_update', plantillaValida(['language' => 'español'])],
    'sin parámetros' => ['order_update', plantillaValida(['parameters' => []])],
    'parámetro repetido' => ['order_update', plantillaValida(['parameters' => ['a', 'a']])],
    'parámetro con mayúsculas' => ['order_update', plantillaValida(['parameters' => ['Nombre']])],
]);

it('valida que el mensaje traiga exactamente los parámetros declarados', function (): void {
    $catalogo = new TemplateCatalog(['order_update' => plantillaValida()]);

    $definicion = $catalogo->validate(new TemplateMessage('order_update', [
        'customer_name' => 'Ana',
        'order_number' => 'A-100',
    ]));

    expect($definicion->name)->toBe('order_update');
});

it('rechaza parámetros que faltan, sobran o vienen mal', function (array $parametros): void {
    $catalogo = new TemplateCatalog(['order_update' => plantillaValida()]);

    expect(fn () => $catalogo->validate(new TemplateMessage('order_update', $parametros)))
        ->toThrow(InvalidArgumentException::class);
})->with([
    'falta uno' => [['customer_name' => 'Ana']],
    'sobra uno' => [['customer_name' => 'Ana', 'order_number' => 'A-1', 'extra' => 'x']],
    'vacío' => [['customer_name' => '   ', 'order_number' => 'A-1']],
    'salto de línea' => [['customer_name' => "Ana\nPérez", 'order_number' => 'A-1']],
    'tabulación' => [['customer_name' => "Ana\tPérez", 'order_number' => 'A-1']],
    'demasiado largo' => [['customer_name' => str_repeat('a', 1025), 'order_number' => 'A-1']],
]);

it('el error de un parámetro nombra el parámetro pero no muestra su valor', function (): void {
    $catalogo = new TemplateCatalog(['order_update' => plantillaValida()]);

    try {
        $catalogo->validate(new TemplateMessage('order_update', [
            'customer_name' => "Dato\nPrivado",
            'order_number' => 'A-1',
        ]));
        $this->fail('Debió rechazar el parámetro.');
    } catch (InvalidArgumentException $e) {
        expect($e->getMessage())->toContain('customer_name')
            ->and($e->getMessage())->not->toContain('Privado');
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 1 --rojo '~/bin/carga-segura r7-t1 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php'` → falla por clases inexistentes.
- Verde: `bash $S/verificar.sh r7-whatsapp 1 '~/bin/carga-segura r7-t1 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/EnvExampleCompletoTest.php'` → todo `passed`, 0 fallidos.

Criterios: los dos tests y `EnvExampleCompletoTest` en verde; ninguna clave `WHATSAPP_*` prometida sin comentar.

## Tarea 2: registro de consentimiento (solo se agrega)

Archivos nuevos: `database/migrations/2026_11_29_000001_create_whatsapp_consents_table.php`,
`app/Models/WhatsAppConsent.php`, `app/WhatsApp/ConsentSource.php`, `app/WhatsApp/ConsentRegistry.php`.
Test: `tests/Feature/WhatsApp/ConsentRegistryTest.php`.

Migración (portable MariaDB/Postgres, sin SQL crudo): tabla `whatsapp_consents` con `id()`, `text('phone')`,
`char('phone_hash', 64)->index()`, `string('purpose', 32)`, `string('legal_basis', 32)`, `string('source', 32)`,
`text('opt_in_text')`, `char('opt_in_text_hash', 64)`, `timestamp('granted_at')`, `char('ip_hash', 64)->nullable()`,
`timestamp('revoked_at')->nullable()->index()`, `string('revocation_source', 32)->nullable()`,
`nullableMorphs('subject')`, `timestamps()`. `down()` la borra.

Contratos:
- `enum App\WhatsApp\ConsentSource: string`: `WebForm = 'web_form'`, `Checkout = 'checkout'`,
  `PointOfSale = 'point_of_sale'`, `InPerson = 'in_person'`, `Operator = 'operator'`,
  `WhatsAppInbound = 'whatsapp_inbound'`.
- `App\Models\WhatsAppConsent` (tabla `whatsapp_consents`): `$fillable` con todas las columnas salvo `id` y
  timestamps; casts `phone => EncryptedSeguro::class`, `source => ConsentSource::class`,
  `revocation_source => ConsentSource::class`, `granted_at`/`revoked_at => 'datetime'`;
  `public function subject(): MorphTo`; `public function isActive(): bool` (`revoked_at === null`). Docblock
  `@property` de cada columna (PHPStan nivel 8).
- `final class App\WhatsApp\ConsentRegistry`:
  - `public const PURPOSE = 'transactional'; public const LEGAL_BASIS = 'consentimiento';`
  - `grant(PhoneNumber $phone, ConsentSource $source, string $optInText, ?string $ip = null, ?Model $subject = null): WhatsAppConsent`
    — `config('whatsapp.business_name')` vacío ⇒ `\LogicException`; texto vacío, > 5.000 caracteres o que no
    contenga el nombre del negocio (`mb_stripos`) ⇒ `\InvalidArgumentException`. Dentro de `DB::transaction` con
    `lockForUpdate()` sobre los vigentes del hash: si ya hay uno vigente lo devuelve sin crear otro. `ip_hash` =
    `hash_hmac('sha256', $ip, (string) config('app.key'))` o `null`. `opt_in_text_hash` = `hash('sha256', $optInText)`.
  - `revoke(PhoneNumber $phone, ConsentSource $source): bool` = `revokeByHash($phone->hash(), $source)`.
  - `revokeByHash(string $phoneHash, ConsentSource $source): bool` — pone `revoked_at = now()` y
    `revocation_source` en el vigente; `true` si había uno, `false` si no.
  - `activeFor(PhoneNumber $phone): ?WhatsAppConsent` y `activeForHash(string $phoneHash): ?WhatsAppConsent`
    (último vigente de `PURPOSE`).

Test `tests/Feature/WhatsApp/ConsentRegistryTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Persona;
use App\Models\WhatsAppConsent;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\PhoneNumber;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

const TEXTO_OPT_IN = 'Acepto recibir por WhatsApp avisos de mis pedidos y citas de Panadería Ejemplo.';

beforeEach(function (): void {
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');
    $this->registro = app(ConsentRegistry::class);
    $this->numero = PhoneNumber::fromInput('+56 9 1234 5678');
});

it('registra el consentimiento con fecha, origen, texto aceptado y base de licitud', function (): void {
    Carbon::setTestNow('2026-11-29 10:00:00');

    $consentimiento = $this->registro->grant($this->numero, ConsentSource::Checkout, TEXTO_OPT_IN, '203.0.113.7');

    expect($consentimiento->isActive())->toBeTrue()
        ->and($consentimiento->phone)->toBe('+56912345678')
        ->and($consentimiento->phone_hash)->toBe($this->numero->hash())
        ->and($consentimiento->purpose)->toBe('transactional')
        ->and($consentimiento->legal_basis)->toBe('consentimiento')
        ->and($consentimiento->source)->toBe(ConsentSource::Checkout)
        ->and($consentimiento->opt_in_text)->toBe(TEXTO_OPT_IN)
        ->and($consentimiento->opt_in_text_hash)->toBe(hash('sha256', TEXTO_OPT_IN))
        ->and($consentimiento->granted_at->toDateTimeString())->toBe('2026-11-29 10:00:00')
        ->and($consentimiento->ip_hash)->toMatch('/^[a-f0-9]{64}$/')
        ->and($consentimiento->ip_hash)->not->toContain('203.0.113.7');
});

it('el número queda cifrado en la base y la IP no se guarda en claro', function (): void {
    $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN, '203.0.113.7');

    $fila = DB::table('whatsapp_consents')->first();

    expect((string) $fila->phone)->not->toContain('912345678')
        ->and(json_encode($fila))->not->toContain('203.0.113.7');
});

it('el texto del opt-in tiene que nombrar al negocio', function (): void {
    $this->registro->grant($this->numero, ConsentSource::WebForm, 'Acepto recibir avisos por WhatsApp.');
})->throws(InvalidArgumentException::class);

it('sin el nombre del negocio configurado no se puede pedir consentimiento', function (): void {
    config()->set('whatsapp.business_name', null);

    $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN);
})->throws(LogicException::class);

it('aceptar dos veces no duplica el registro vigente', function (): void {
    $uno = $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN);
    $otro = $this->registro->grant(PhoneNumber::fromInput('912345678'), ConsentSource::Checkout, TEXTO_OPT_IN);

    expect($otro->id)->toBe($uno->id)
        ->and(WhatsAppConsent::query()->count())->toBe(1);
});

it('la baja cierra el vigente, guarda por dónde llegó y no se repite', function (): void {
    Carbon::setTestNow('2026-11-29 10:00:00');
    $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN);

    Carbon::setTestNow('2026-12-01 08:30:00');
    expect($this->registro->revoke($this->numero, ConsentSource::Operator))->toBeTrue()
        ->and($this->registro->activeFor($this->numero))->toBeNull()
        ->and($this->registro->revoke($this->numero, ConsentSource::Operator))->toBeFalse();

    $fila = WhatsAppConsent::query()->sole();
    expect($fila->revoked_at->toDateTimeString())->toBe('2026-12-01 08:30:00')
        ->and($fila->revocation_source)->toBe(ConsentSource::Operator);
});

it('volver a aceptar crea una fila nueva y conserva la historia', function (): void {
    $primero = $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN);
    $this->registro->revoke($this->numero, ConsentSource::WebForm);

    $segundo = $this->registro->grant($this->numero, ConsentSource::InPerson, TEXTO_OPT_IN);

    expect($segundo->id)->not->toBe($primero->id)
        ->and(WhatsAppConsent::query()->count())->toBe(2)
        ->and($primero->fresh()->revoked_at)->not->toBeNull()
        ->and($this->registro->activeFor($this->numero)?->id)->toBe($segundo->id);
});

it('se puede revocar con el seudónimo, sin conocer el número', function (): void {
    $this->registro->grant($this->numero, ConsentSource::WebForm, TEXTO_OPT_IN);

    expect($this->registro->revokeByHash($this->numero->hash(), ConsentSource::WhatsAppInbound))->toBeTrue()
        ->and($this->registro->activeForHash($this->numero->hash()))->toBeNull()
        ->and(WhatsAppConsent::query()->sole()->revocation_source)->toBe(ConsentSource::WhatsAppInbound);
});

it('liga el consentimiento al titular cuando se conoce', function (): void {
    $persona = Persona::factory()->create();

    $consentimiento = $this->registro->grant($this->numero, ConsentSource::Operator, TEXTO_OPT_IN, null, $persona);

    expect($consentimiento->subject_type)->toBe($persona->getMorphClass())
        ->and((int) $consentimiento->subject_id)->toBe((int) $persona->getKey())
        ->and($consentimiento->ip_hash)->toBeNull();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 2 --rojo '~/bin/carga-segura r7-t2 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/ConsentRegistryTest.php'`.
- Verde: `bash $S/verificar.sh r7-whatsapp 2 '~/bin/carga-segura r7-t2 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/MigracionesPortablesTest.php'` → 0 fallidos.

Criterios: tests en verde; la migración corre y se revierte en los motores de `MigracionesPortablesTest`.

## Tarea 3: driver intercambiable (Strategy) y Cloud API de Meta

Archivos nuevos: `app/WhatsApp/Contracts/WhatsAppGateway.php`, `app/WhatsApp/SendResult.php`,
`app/WhatsApp/Gateways/MetaCloudGateway.php`, `app/WhatsApp/Gateways/FakeWhatsAppGateway.php`,
`app/WhatsApp/Exceptions/WhatsAppMisconfigured.php`, `app/Providers/WhatsAppServiceProvider.php`. Se modifica
`bootstrap/providers.php` (agregar `WhatsAppServiceProvider::class` al final). Test:
`tests/Feature/WhatsApp/MetaCloudGatewayTest.php`.

Contratos:
- `interface WhatsAppGateway { /** @param array<string, string> $parameters */ public function send(PhoneNumber $to, TemplateDefinition $template, array $parameters): SendResult; }`
- `final readonly class SendResult` con `public bool $accepted, public ?string $messageId, public ?int $errorCode,
  public bool $retryable` y `public static function accepted(string $messageId): self`,
  `public static function failed(int $errorCode, bool $retryable): self`.
- `final class Exceptions\WhatsAppMisconfigured extends \RuntimeException` (mensajes fijos, sin valores de config).
- `MetaCloudGateway`:
  - `public const BASE_URL = 'https://graph.facebook.com';` y
    `public const RETRYABLE_CODES = [130429, 131000, 131056];`. El host **no** sale de config.
  - En `send()` (no en el constructor) lee y valida config: `graph_version` `^v\d{1,3}\.\d$`, `phone_number_id`
    `^\d{5,20}$`, `access_token` no vacío; si algo falla, `WhatsAppMisconfigured` **antes** de llamar a la red.
  - `Http::withToken($token)->acceptJson()->asJson()->timeout(config('whatsapp.timeout'))->withoutRedirecting()
    ->post(self::BASE_URL.'/'.$version.'/'.$phoneNumberId.'/messages', $body)`. Cuerpo exacto:

```php
[
    'messaging_product' => 'whatsapp',
    'recipient_type' => 'individual',
    'to' => $to->digits(),
    'type' => 'template',
    'template' => [
        'name' => $template->name,
        'language' => ['code' => $template->language],
        'components' => [[
            'type' => 'body',
            'parameters' => array_map(
                fn (string $name): array => ['type' => 'text', 'parameter_name' => $name, 'text' => $parameters[$name]],
                $template->parameters,
            ),
        ]],
    ],
]
```

  - 2xx con `messages.0.id` string no vacío ≤ 255 ⇒ `SendResult::accepted($id)`. 2xx sin id ⇒
    `failed(0, false)` (no se reintenta: podría haberse enviado). No 2xx ⇒ `code = (int) data_get($json,
    'error.code', 0)`; reintentable si HTTP ≥ 500, HTTP 429 o el código está en `RETRYABLE_CODES`.
    `ConnectionException` ⇒ `failed(0, true)`. **Nunca** registra ni devuelve el cuerpo de la respuesta.
- `FakeWhatsAppGateway`: guarda en memoria cada envío como `['to' => e164, 'template' => key, 'parameters' => array]`;
  `/** @return list<array{to: string, template: string, parameters: array<string, string>}> */ public function sent(): array`;
  `public function failNextWith(int $code, bool $retryable): void` (afecta solo al siguiente envío); los aceptados
  devuelven `wamid.fake-<n>`, donde n es el número de envíos **aceptados** hasta ese momento (el primero es 1; un
  fallo simulado no consume número ni entra a `sent()`).
- `WhatsAppServiceProvider::register()`: `singleton(FakeWhatsAppGateway::class)`;
  `singleton(TemplateCatalog::class, fn () => TemplateCatalog::fromConfig())`;
  `bind(WhatsAppGateway::class, fn ($app) => match (config('whatsapp.driver')) { 'meta' => $app->make(MetaCloudGateway::class), 'fake' => $app->make(FakeWhatsAppGateway::class), default => throw new WhatsAppMisconfigured('Driver de WhatsApp desconocido.') })`.

Test `tests/Feature/WhatsApp/MetaCloudGatewayTest.php`:

```php
<?php

declare(strict_types=1);

use App\WhatsApp\Contracts\WhatsAppGateway;
use App\WhatsApp\Exceptions\WhatsAppMisconfigured;
use App\WhatsApp\Gateways\FakeWhatsAppGateway;
use App\WhatsApp\Gateways\MetaCloudGateway;
use App\WhatsApp\PhoneNumber;
use App\WhatsApp\TemplateCatalog;
use App\WhatsApp\TemplateDefinition;
use Illuminate\Http\Client\Request;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Http;

const TOKEN_DE_PRUEBA = 'EAAtoken-de-prueba-que-no-debe-filtrarse';

beforeEach(function (): void {
    config()->set('whatsapp.driver', 'meta');
    config()->set('whatsapp.graph_version', 'v27.0');
    config()->set('whatsapp.phone_number_id', '106540352242922');
    config()->set('whatsapp.access_token', TOKEN_DE_PRUEBA);
    config()->set('whatsapp.timeout', 10);
    config()->set('whatsapp.default_country_code', '56');

    $this->numero = PhoneNumber::fromInput('+56 9 1234 5678');
    $this->plantilla = app(TemplateCatalog::class)->get('order_update');
    $this->parametros = ['customer_name' => 'Ana', 'order_number' => 'A-100', 'order_status' => 'confirmado'];
    $this->registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e): void {
        $this->registros[] = $e->message.' '.json_encode($e->context);
    });
});

it('envía la plantilla al host fijo de Meta con el token y el cuerpo exacto', function (): void {
    Http::fake(['graph.facebook.com/*' => Http::response([
        'messaging_product' => 'whatsapp',
        'contacts' => [['input' => '56912345678', 'wa_id' => '56912345678']],
        'messages' => [['id' => 'wamid.ABC123']],
    ], 200)]);

    $resultado = app(MetaCloudGateway::class)->send($this->numero, $this->plantilla, $this->parametros);

    expect($resultado->accepted)->toBeTrue()
        ->and($resultado->messageId)->toBe('wamid.ABC123')
        ->and($resultado->errorCode)->toBeNull();

    Http::assertSent(function (Request $request): bool {
        return $request->method() === 'POST'
            && $request->url() === 'https://graph.facebook.com/v27.0/106540352242922/messages'
            && $request->hasHeader('Authorization', 'Bearer '.TOKEN_DE_PRUEBA)
            && $request->data() === [
                'messaging_product' => 'whatsapp',
                'recipient_type' => 'individual',
                'to' => '56912345678',
                'type' => 'template',
                'template' => [
                    'name' => 'order_update',
                    'language' => ['code' => 'es'],
                    'components' => [[
                        'type' => 'body',
                        'parameters' => [
                            ['type' => 'text', 'parameter_name' => 'customer_name', 'text' => 'Ana'],
                            ['type' => 'text', 'parameter_name' => 'order_number', 'text' => 'A-100'],
                            ['type' => 'text', 'parameter_name' => 'order_status', 'text' => 'confirmado'],
                        ],
                    ]],
                ],
            ];
    });
    Http::assertSentCount(1);
});

it('traduce los errores de Meta a código y si conviene reintentar', function (int $http, array $cuerpo, int $codigo, bool $reintentable): void {
    Http::fake(['graph.facebook.com/*' => Http::response($cuerpo, $http)]);

    $resultado = app(MetaCloudGateway::class)->send($this->numero, $this->plantilla, $this->parametros);

    expect($resultado->accepted)->toBeFalse()
        ->and($resultado->messageId)->toBeNull()
        ->and($resultado->errorCode)->toBe($codigo)
        ->and($resultado->retryable)->toBe($reintentable);
})->with([
    'plantilla inexistente' => [400, ['error' => ['code' => 132001, 'message' => 'x']], 132001, false],
    'parámetros' => [400, ['error' => ['code' => 132000]], 132000, false],
    'token vencido' => [401, ['error' => ['code' => 190]], 190, false],
    'no entregable' => [400, ['error' => ['code' => 131026]], 131026, false],
    'tope de envío' => [429, ['error' => ['code' => 130429]], 130429, true],
    'mismo destinatario' => [400, ['error' => ['code' => 131056]], 131056, true],
    'desconocido' => [400, ['error' => ['code' => 131000]], 131000, true],
    'caída de Meta' => [503, [], 0, true],
]);

it('una caída de red se reintenta', function (): void {
    Http::fake(['graph.facebook.com/*' => Http::failedConnection()]);

    $resultado = app(MetaCloudGateway::class)->send($this->numero, $this->plantilla, $this->parametros);

    expect($resultado->accepted)->toBeFalse()
        ->and($resultado->errorCode)->toBe(0)
        ->and($resultado->retryable)->toBeTrue();
});

it('una respuesta 200 sin id no se reintenta, para no mandar dos veces', function (): void {
    Http::fake(['graph.facebook.com/*' => Http::response(['messaging_product' => 'whatsapp'], 200)]);

    $resultado = app(MetaCloudGateway::class)->send($this->numero, $this->plantilla, $this->parametros);

    expect($resultado->accepted)->toBeFalse()
        ->and($resultado->retryable)->toBeFalse();
});

it('con la configuración manipulada no sale a la red', function (string $clave, ?string $valor): void {
    Http::fake();
    config()->set('whatsapp.'.$clave, $valor);

    try {
        app(MetaCloudGateway::class)->send($this->numero, $this->plantilla, $this->parametros);
        $this->fail('Debió rechazar la configuración.');
    } catch (WhatsAppMisconfigured $e) {
        expect($e->getMessage())->not->toContain(TOKEN_DE_PRUEBA)
            ->and($e->getMessage())->not->toContain('evil');
    }

    Http::assertNothingSent();
})->with([
    'versión con ruta' => ['graph_version', 'v27.0/../../evil'],
    'versión con host' => ['graph_version', '@evil.example/v1'],
    'id con ruta' => ['phone_number_id', '123/../../evil'],
    'id con letras' => ['phone_number_id', 'evil'],
    'sin token' => ['access_token', ''],
    'token nulo' => ['access_token', null],
]);

it('nunca escribe el token, el número ni los parámetros en el log', function (): void {
    Http::fake(['graph.facebook.com/*' => Http::sequence()
        ->push(['messages' => [['id' => 'wamid.OK']]], 200)
        ->push(['error' => ['code' => 131026, 'message' => 'Message undeliverable to 56912345678']], 400)
        ->push([], 500)]);

    $gateway = app(MetaCloudGateway::class);
    $gateway->send($this->numero, $this->plantilla, $this->parametros);
    $gateway->send($this->numero, $this->plantilla, $this->parametros);
    $gateway->send($this->numero, $this->plantilla, $this->parametros);

    $todo = implode("\n", $this->registros);
    expect($todo)->not->toContain(TOKEN_DE_PRUEBA)
        ->and($todo)->not->toContain('912345678')
        ->and($todo)->not->toContain('A-100');
});

it('el driver se elige por configuración', function (): void {
    config()->set('whatsapp.driver', 'meta');
    expect(app(WhatsAppGateway::class))->toBeInstanceOf(MetaCloudGateway::class);

    config()->set('whatsapp.driver', 'fake');
    expect(app(WhatsAppGateway::class))->toBeInstanceOf(FakeWhatsAppGateway::class)
        ->and(app(WhatsAppGateway::class))->toBe(app(WhatsAppGateway::class));

    config()->set('whatsapp.driver', 'otro');
    expect(fn () => app(WhatsAppGateway::class))->toThrow(WhatsAppMisconfigured::class);
});

it('el driver falso registra lo enviado y puede simular un fallo', function (): void {
    $falso = new FakeWhatsAppGateway;
    $plantilla = new TemplateDefinition('order_update', 'order_update', 'es', $this->plantilla->category, ['customer_name']);

    $falso->failNextWith(130429, true);
    $fallo = $falso->send($this->numero, $plantilla, ['customer_name' => 'Ana']);
    $ok = $falso->send($this->numero, $plantilla, ['customer_name' => 'Ana']);

    expect($fallo->accepted)->toBeFalse()
        ->and($fallo->errorCode)->toBe(130429)
        ->and($fallo->retryable)->toBeTrue()
        ->and($ok->accepted)->toBeTrue()
        ->and($ok->messageId)->toBe('wamid.fake-1')
        ->and($falso->sent())->toBe([
            ['to' => '+56912345678', 'template' => 'order_update', 'parameters' => ['customer_name' => 'Ana']],
        ]);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 3 --rojo '~/bin/carga-segura r7-t3 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/MetaCloudGatewayTest.php'`.
- Verde: `bash $S/verificar.sh r7-whatsapp 3 '~/bin/carga-segura r7-t3 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php'` → 0 fallidos.

Criterios: el host es una constante; ningún valor de config entra a la URL sin pasar su regex; el fallo simulado
solo afecta al envío siguiente y un envío fallido no cuenta en `sent()`.

## Tarea 4: outbox de mensajes, envío en cola y canal de notificación (para R9)

Archivos nuevos: `database/migrations/2026_11_29_000002_create_whatsapp_messages_table.php`,
`app/Models/WhatsAppMessage.php`, `app/WhatsApp/WhatsAppNotifier.php`,
`app/WhatsApp/Jobs/SendWhatsAppMessage.php`, `app/WhatsApp/WhatsAppChannel.php`,
`app/WhatsApp/Contracts/SendsWhatsApp.php`, `app/WhatsApp/Exceptions/WhatsAppDisabled.php`. Test:
`tests/Feature/WhatsApp/WhatsAppNotifierTest.php`.

Migración `whatsapp_messages`: `id()`, `string('idempotency_key', 191)->unique()`, `string('template_key', 64)`,
`text('phone')->nullable()`, `char('phone_hash', 64)->index()`, `text('parameters')->nullable()`,
`foreignId('consent_id')->nullable()->constrained('whatsapp_consents')->nullOnDelete()`,
`string('status', 24)->index()`, `string('provider_message_id', 255)->nullable()->unique()`,
`unsignedSmallInteger('attempts')->default(0)`, `unsignedInteger('last_error_code')->nullable()`,
`timestamp('accepted_at')`, `sent_at`, `delivered_at`, `read_at`, `failed_at` (todas `->nullable()`),
`timestamps()`, índice `created_at`.

Contratos:
- `App\Models\WhatsAppMessage`: constantes `STATUS_QUEUED = 'queued'`, `STATUS_SENDING = 'sending'`,
  `STATUS_BLOCKED_NO_CONSENT = 'blocked_no_consent'`, `STATUS_CANCELLED_REVOKED = 'cancelled_revoked'`,
  `STATUS_ACCEPTED = 'accepted'`, `STATUS_SENT = 'sent'`, `STATUS_DELIVERED = 'delivered'`, `STATUS_READ = 'read'`,
  `STATUS_FAILED = 'failed'`; `$fillable` con todas las columnas salvo `id` y timestamps (los tests crean filas
  con `create()`); docblock `@property` por columna; casts `phone => EncryptedSeguro::class`, `parameters => 'encrypted:array'`, fechas
  `datetime`, `attempts`/`last_error_code` enteros. Método
  `applyProviderStatus(string $status, CarbonInterface $at, ?int $errorCode = null): bool` (lo usa la Tarea 5):
  rango `accepted=1, sent=2, delivered=3, read=4`; `sent`/`delivered`/`read` solo se aplican si su rango es mayor
  que el actual (y graban `<estado>_at`); `failed` solo si el actual es `queued`, `sending`, `accepted` o `sent`
  (graba `failed_at` y `last_error_code`); cualquier otro valor (`played`, desconocidos) no cambia nada. Devuelve
  si cambió.
- `interface SendsWhatsApp { public function toWhatsApp(object $notifiable): TemplateMessage; public function whatsAppIdempotencyKey(object $notifiable): string; }`
- `final class Exceptions\WhatsAppDisabled extends \LogicException`.
- `final class WhatsAppNotifier` (inyecta `TemplateCatalog`, `ConsentRegistry`):
  `send(PhoneNumber $to, TemplateMessage $message, string $idempotencyKey): WhatsAppMessage`
  1. módulo apagado ⇒ `WhatsAppDisabled`;
  2. clave fuera de `^[A-Za-z0-9:._-]{1,191}$` ⇒ `\InvalidArgumentException`;
  3. `catalog->validate($message)` (lanza antes de tocar la base);
  4. si existe fila con esa clave, la devuelve sin despachar nada;
  5. sin consentimiento vigente ⇒ crea fila `blocked_no_consent` con `phone = null`, `parameters = null`,
     `phone_hash`, `template_key`, y la devuelve;
  6. con consentimiento ⇒ crea fila `queued` con número, parámetros y `consent_id`, despacha
     `SendWhatsAppMessage::dispatch($fila->id)->afterCommit()` y devuelve `$fila->refresh()`.
  Carrera de la clave única: si el `create` choca con `UniqueConstraintViolationException`, devuelve la existente.
- `final class Jobs\SendWhatsAppMessage implements ShouldQueue` (`Dispatchable`, `InteractsWithQueue`,
  `Queueable`): `public int $tries = 5;` `public function __construct(public readonly int $messageId)` que hace
  `onQueue(config('whatsapp.queue'))`; `public function backoff(): array { return [30, 120, 600, 1800]; }`.
  `handle(WhatsAppGateway $gateway, TemplateCatalog $catalog, ConsentRegistry $consents)`:
  1. reclamo atómico: `WhatsAppMessage::whereKey($id)->where('status', 'queued')->update(['status' => 'sending',
     'attempts' => DB::raw('attempts + 1'), 'updated_at' => now()])`; si no actualizó 1 fila, `return` (otro worker
     o ya enviado);
  2. sin consentimiento vigente para `phone_hash` ⇒ `cancelled_revoked`, `phone = null`, `parameters = null`, fin;
  3. `$gateway->send(PhoneNumber::fromInput($fila->phone), $catalog->get($fila->template_key), $fila->parameters)`;
  4. aceptado ⇒ `accepted`, `provider_message_id`, `accepted_at`; reintentable y `attempts < $this->tries` ⇒
     `queued`, `last_error_code`, `$this->release($this->backoff()[min($attempts - 1, 3)])`; si no ⇒ `failed`,
     `failed_at`, `last_error_code`;
  5. log solo `Log::info('whatsapp.send', ['message_id' => $id, 'template' => …, 'status' => …, 'error_code' => …])`.
  `failed(Throwable $e)`: si la fila sigue `sending`, la deja `failed` con `failed_at` (sin guardar el mensaje de
  la excepción).
- `final class WhatsAppChannel` (inyecta `WhatsAppNotifier`):
  `send(object $notifiable, Notification $notification): ?WhatsAppMessage` — `null` si el módulo está apagado, si
  la notificación no implementa `SendsWhatsApp` o si `routeNotificationFor('whatsapp', $notification)` no es un
  string no vacío (si `$notifiable` no tiene ese método, también `null`); si no, `notifier->send(...)`.

Test `tests/Feature/WhatsApp/WhatsAppNotifierTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppMessage;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\Contracts\SendsWhatsApp;
use App\WhatsApp\Exceptions\WhatsAppDisabled;
use App\WhatsApp\Gateways\FakeWhatsAppGateway;
use App\WhatsApp\Jobs\SendWhatsAppMessage;
use App\WhatsApp\PhoneNumber;
use App\WhatsApp\TemplateMessage;
use App\WhatsApp\WhatsAppChannel;
use App\WhatsApp\WhatsAppNotifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Notifications\Notification;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification as Notificaciones;
use Illuminate\Support\Facades\Queue;

uses(RefreshDatabase::class);

final class PedidoConfirmadoPorWhatsApp extends Notification implements SendsWhatsApp
{
    /** @return list<string> */
    public function via(object $notifiable): array
    {
        return [WhatsAppChannel::class];
    }

    public function toWhatsApp(object $notifiable): TemplateMessage
    {
        return new TemplateMessage('order_update', [
            'customer_name' => 'Ana',
            'order_number' => 'A-77',
            'order_status' => 'confirmado',
        ]);
    }

    public function whatsAppIdempotencyKey(object $notifiable): string
    {
        return 'order:77:confirmed';
    }
}

function mensajePedido(): TemplateMessage
{
    return new TemplateMessage('order_update', [
        'customer_name' => 'Ana',
        'order_number' => 'A-100',
        'order_status' => 'confirmado',
    ]);
}

beforeEach(function (): void {
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.driver', 'fake');
    config()->set('whatsapp.queue', 'notifications');
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');

    $this->numero = PhoneNumber::fromInput('+56 9 1234 5678');
    $this->falso = app(FakeWhatsAppGateway::class);
    $this->avisos = app(WhatsAppNotifier::class);
    $this->consentir = fn () => app(ConsentRegistry::class)->grant(
        $this->numero,
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de mis pedidos de Panadería Ejemplo.',
    );
    $this->registros = [];
    Event::listen(MessageLogged::class, function (MessageLogged $e): void {
        $this->registros[] = $e->message.' '.json_encode($e->context);
    });
});

it('con consentimiento encola, envía por el driver y guarda el id de Meta', function (): void {
    ($this->consentir)();

    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_ACCEPTED)
        ->and($mensaje->provider_message_id)->toBe('wamid.fake-1')
        ->and($mensaje->attempts)->toBe(1)
        ->and($mensaje->accepted_at)->not->toBeNull()
        ->and($mensaje->consent_id)->not->toBeNull()
        ->and($this->falso->sent())->toBe([[
            'to' => '+56912345678',
            'template' => 'order_update',
            'parameters' => ['customer_name' => 'Ana', 'order_number' => 'A-100', 'order_status' => 'confirmado'],
        ]]);
});

it('el número y los parámetros quedan cifrados en la base', function (): void {
    ($this->consentir)();
    $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    $fila = DB::table('whatsapp_messages')->first();

    expect((string) $fila->phone)->not->toContain('912345678')
        ->and((string) $fila->parameters)->not->toContain('A-100');
});

it('la misma clave no envía dos veces', function (): void {
    ($this->consentir)();

    $uno = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');
    $otro = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    expect($otro->id)->toBe($uno->id)
        ->and(WhatsAppMessage::query()->count())->toBe(1)
        ->and($this->falso->sent())->toHaveCount(1);
});

it('sin consentimiento no encola nada y deja traza sin datos personales', function (): void {
    Queue::fake();

    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_BLOCKED_NO_CONSENT)
        ->and($mensaje->phone)->toBeNull()
        ->and($mensaje->parameters)->toBeNull()
        ->and($mensaje->phone_hash)->toBe($this->numero->hash());
    Queue::assertNothingPushed();
});

it('el job viaja a su cola con el id y sin el número ni los parámetros', function (): void {
    Queue::fake();
    ($this->consentir)();

    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    Queue::assertPushedOn('notifications', SendWhatsAppMessage::class, function (SendWhatsAppMessage $job) use ($mensaje): bool {
        $serializado = serialize($job);

        return $job->messageId === $mensaje->id
            && ! str_contains($serializado, '912345678')
            && ! str_contains($serializado, 'A-100');
    });
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_QUEUED);
});

it('si la persona se dio de baja antes del envío, no se envía', function (): void {
    Queue::fake();
    ($this->consentir)();
    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    app(ConsentRegistry::class)->revoke($this->numero, ConsentSource::Operator);
    app()->call([new SendWhatsAppMessage($mensaje->id), 'handle']);

    $mensaje->refresh();
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_CANCELLED_REVOKED)
        ->and($mensaje->phone)->toBeNull()
        ->and($mensaje->parameters)->toBeNull()
        ->and($this->falso->sent())->toBe([]);
});

it('un error reintentable deja el mensaje en cola con su código', function (): void {
    ($this->consentir)();
    $this->falso->failNextWith(130429, true);

    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_QUEUED)
        ->and($mensaje->last_error_code)->toBe(130429)
        ->and($mensaje->attempts)->toBe(1);
});

it('un error definitivo marca el mensaje fallido', function (): void {
    ($this->consentir)();
    $this->falso->failNextWith(132001, false);

    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_FAILED)
        ->and($mensaje->last_error_code)->toBe(132001)
        ->and($mensaje->failed_at)->not->toBeNull();
});

it('agotados los intentos, un error reintentable también termina en fallido', function (): void {
    Queue::fake();
    ($this->consentir)();
    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');
    WhatsAppMessage::query()->whereKey($mensaje->id)->update(['attempts' => 4]);
    $this->falso->failNextWith(130429, true);

    app()->call([new SendWhatsAppMessage($mensaje->id), 'handle']);

    $mensaje->refresh();
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_FAILED)
        ->and($mensaje->attempts)->toBe(5);
});

it('dos ejecuciones del mismo job envían una sola vez', function (): void {
    Queue::fake();
    ($this->consentir)();
    $mensaje = $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');

    app()->call([new SendWhatsAppMessage($mensaje->id), 'handle']);
    app()->call([new SendWhatsAppMessage($mensaje->id), 'handle']);

    expect($this->falso->sent())->toHaveCount(1)
        ->and($mensaje->fresh()->status)->toBe(WhatsAppMessage::STATUS_ACCEPTED);
});

it('rechaza claves de idempotencia y parámetros inválidos sin crear filas', function (): void {
    ($this->consentir)();

    expect(fn () => $this->avisos->send($this->numero, mensajePedido(), 'con espacios'))
        ->toThrow(InvalidArgumentException::class)
        ->and(fn () => $this->avisos->send($this->numero, new TemplateMessage('order_update', ['customer_name' => 'Ana']), 'order:1'))
        ->toThrow(InvalidArgumentException::class)
        ->and(WhatsAppMessage::query()->count())->toBe(0);
});

it('apagado, el notificador se niega y no crea filas', function (): void {
    config()->set('whatsapp.enabled', false);

    expect(fn () => $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed'))
        ->toThrow(WhatsAppDisabled::class)
        ->and(WhatsAppMessage::query()->count())->toBe(0);
});

it('cualquier notificación de Laravel puede salir por el canal (lo usa R9)', function (): void {
    ($this->consentir)();

    Notificaciones::route('whatsapp', '+56 9 1234 5678')->notify(new PedidoConfirmadoPorWhatsApp);

    $mensaje = WhatsAppMessage::query()->sole();
    expect($mensaje->idempotency_key)->toBe('order:77:confirmed')
        ->and($mensaje->status)->toBe(WhatsAppMessage::STATUS_ACCEPTED)
        ->and($this->falso->sent())->toHaveCount(1);
});

it('el canal no hace nada si el módulo está apagado o no hay número', function (): void {
    ($this->consentir)();

    config()->set('whatsapp.enabled', false);
    Notificaciones::route('whatsapp', '+56 9 1234 5678')->notify(new PedidoConfirmadoPorWhatsApp);

    config()->set('whatsapp.enabled', true);
    Notificaciones::route('mail', 'ana@example.test')->notify(new PedidoConfirmadoPorWhatsApp);

    expect(WhatsAppMessage::query()->count())->toBe(0)
        ->and($this->falso->sent())->toBe([]);
});

it('ningún paso del envío escribe el número ni los parámetros en el log', function (): void {
    ($this->consentir)();
    $this->avisos->send($this->numero, mensajePedido(), 'order:100:confirmed');
    $this->falso->failNextWith(131026, false);
    $this->avisos->send($this->numero, mensajePedido(), 'order:101:confirmed');

    $todo = implode("\n", $this->registros);
    expect($todo)->not->toContain('912345678')
        ->and($todo)->not->toContain('A-100')
        ->and($todo)->not->toContain('Ana');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 4 --rojo '~/bin/carga-segura r7-t4 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/WhatsAppNotifierTest.php'`.
- Verde: `bash $S/verificar.sh r7-whatsapp 4 '~/bin/carga-segura r7-t4 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/WhatsAppNotifierTest.php tests/Feature/MigracionesPortablesTest.php'` → 0 fallidos.

Criterios: el consentimiento se mira al encolar y al enviar; el job lleva solo el id; dos ejecuciones no envían
dos veces; ningún log con datos.

## Tarea 5: webhook firmado de Meta (estados y baja por WhatsApp)

Archivos nuevos: `app/WhatsApp/WebhookSignature.php`, `app/Http/Controllers/Api/V1/WhatsAppWebhookController.php`,
`app/WhatsApp/Jobs/ProcessWhatsAppWebhook.php`. Se modifica `routes/api.php` (dos rutas nuevas, después de la del
CMS). Test: `tests/Feature/WhatsApp/WhatsAppWebhookTest.php`.

Rutas exactas:

```php
// Webhook de Meta (R7). Sin «headless.webhook»: Meta llega desde Internet,
// sin VPN ni Cloudflare Access. La autenticación es la firma X-Hub-Signature-256.
Route::get('/v1/webhooks/whatsapp', [WhatsAppWebhookController::class, 'verify'])
    ->middleware(['throttle:300,1', 'mfa'])
    ->name('whatsapp.webhook.verify');
Route::post('/v1/webhooks/whatsapp', [WhatsAppWebhookController::class, 'receive'])
    ->middleware(['throttle:300,1', 'mfa'])
    ->name('whatsapp.webhook.receive');
```

Contratos:
- `final class WebhookSignature { public function isValid(string $rawBody, ?string $header, ?string $secret): bool }`:
  `false` si el secreto es vacío/nulo o el header no calza `^sha256=([a-f0-9]{64})$`; si no,
  `hash_equals(hash_hmac('sha256', $rawBody, $secret), $match)`.
- `WhatsAppWebhookController::verify(Request)`: 404 si apagado. Lee `hub_mode`, `hub_verify_token`,
  `hub_challenge` (con respaldo `$request->query->get('hub.mode')`, etc., del `ParameterBag`, nunca con notación de
  puntos de Laravel). Verify token configurado vacío, modo ≠ `subscribe` o token distinto (`hash_equals`) ⇒ 403.
  Challenge fuera de `^[A-Za-z0-9_-]{1,128}$` ⇒ 400. Si todo calza: `response($challenge, 200,
  ['Content-Type' => 'text/plain'])`.
- `WhatsAppWebhookController::receive(Request)`: 404 si apagado; 413 si `strlen($request->getContent()) > 1048576`;
  401 si la firma no valida contra `config('whatsapp.app_secret')`; 400 si el cuerpo no es un objeto JSON;
  200 `{"ok":true}` sin hacer nada si `object ≠ whatsapp_business_account`. Si no, recorre `entry[].changes[]` con
  `field === 'messages'` y `value.metadata.phone_number_id === (string) config('whatsapp.phone_number_id')`:
  - `value.statuses[]`: toma `id` (string ≤ 255), `status` (string), `timestamp` (dígitos) y
    `errors.0.code` (int o null) ⇒ `['id' => …, 'status' => …, 'timestamp' => (int) …, 'error_code' => …]`;
  - `value.messages[]` con `type === 'text'`: si `mb_strtoupper(trim(text.body))` está en
    `config('whatsapp.stop_keywords')`, agrega `PhoneNumber::fromInput('+'.$from)->hash()` (si el número es inválido,
    lo ignora). Nada más del mensaje se lee ni se guarda.
  Despacha `ProcessWhatsAppWebhook::dispatch($statuses, $stopHashes)` solo si alguna lista no está vacía, y responde
  200 `{"ok":true}`.
- `final class Jobs\ProcessWhatsAppWebhook implements ShouldQueue`: constructor
  `public function __construct(public readonly array $statuses, public readonly array $stopPhoneHashes)` (con
  `@param` tipado), `onQueue(config('whatsapp.queue'))`. `handle(ConsentRegistry $consents)`: por cada estado busca
  `WhatsAppMessage` por `provider_message_id` y llama `applyProviderStatus($status, Carbon::createFromTimestamp($ts),
  $errorCode)`; por cada hash, `revokeByHash($hash, ConsentSource::WhatsAppInbound)`.

Test `tests/Feature/WhatsApp/WhatsAppWebhookTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppMessage;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\Jobs\ProcessWhatsAppWebhook;
use App\WhatsApp\PhoneNumber;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Route;
use Illuminate\Testing\TestResponse;

uses(RefreshDatabase::class);

const SECRETO_APP = 'app-secret-de-prueba';

function cuerpoMeta(array $value, string $phoneNumberId = '106540352242922'): string
{
    return json_encode([
        'object' => 'whatsapp_business_account',
        'entry' => [[
            'id' => '102290129340398',
            'changes' => [[
                'field' => 'messages',
                'value' => array_merge([
                    'messaging_product' => 'whatsapp',
                    'metadata' => ['display_phone_number' => '15550783881', 'phone_number_id' => $phoneNumberId],
                ], $value),
            ]],
        ]],
    ], JSON_THROW_ON_ERROR);
}

function estadoMeta(string $wamid, string $estado, int $momento, ?int $codigo = null): array
{
    $fila = ['id' => $wamid, 'status' => $estado, 'timestamp' => (string) $momento, 'recipient_id' => '56912345678'];

    if ($codigo !== null) {
        $fila['errors'] = [['code' => $codigo, 'title' => 'x', 'message' => 'x']];
    }

    return $fila;
}

function postWebhook(string $cuerpo, ?string $firma = 'calcular'): TestResponse
{
    $servidor = ['CONTENT_TYPE' => 'application/json'];

    if ($firma === 'calcular') {
        $firma = 'sha256='.hash_hmac('sha256', $cuerpo, SECRETO_APP);
    }

    if ($firma !== null) {
        $servidor['HTTP_X_HUB_SIGNATURE_256'] = $firma;
    }

    return test()->call('POST', '/api/v1/webhooks/whatsapp', [], [], [], $servidor, $cuerpo);
}

function mensajeAceptado(string $wamid): WhatsAppMessage
{
    return WhatsAppMessage::query()->create([
        'idempotency_key' => 'order:'.$wamid,
        'template_key' => 'order_update',
        'phone' => '+56912345678',
        'phone_hash' => PhoneNumber::fromInput('+56912345678')->hash(),
        'parameters' => ['customer_name' => 'Ana'],
        'status' => WhatsAppMessage::STATUS_ACCEPTED,
        'provider_message_id' => $wamid,
        'attempts' => 1,
        'accepted_at' => now(),
    ]);
}

beforeEach(function (): void {
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.driver', 'fake');
    config()->set('whatsapp.app_secret', SECRETO_APP);
    config()->set('whatsapp.verify_token', 'verify-123');
    config()->set('whatsapp.phone_number_id', '106540352242922');
    config()->set('whatsapp.business_name', 'Panadería Ejemplo');
    config()->set('whatsapp.default_country_code', '56');
});

it('responde el desafío de verificación de Meta', function (): void {
    $this->get('/api/v1/webhooks/whatsapp?hub.mode=subscribe&hub.verify_token=verify-123&hub.challenge=1158201444')
        ->assertOk()
        ->assertHeader('Content-Type', 'text/plain; charset=UTF-8')
        ->assertSeeText('1158201444');
});

it('niega la verificación con token, modo o desafío incorrectos', function (string $consulta, int $codigo): void {
    $this->get('/api/v1/webhooks/whatsapp?'.$consulta)->assertStatus($codigo);
})->with([
    'token ajeno' => ['hub.mode=subscribe&hub.verify_token=otro&hub.challenge=1', 403],
    'sin token' => ['hub.mode=subscribe&hub.challenge=1', 403],
    'modo raro' => ['hub.mode=unsubscribe&hub.verify_token=verify-123&hub.challenge=1', 403],
    'desafío con html' => ['hub.mode=subscribe&hub.verify_token=verify-123&hub.challenge=%3Cscript%3E', 400],
]);

it('sin verify token configurado no verifica a nadie', function (): void {
    config()->set('whatsapp.verify_token', '');

    $this->get('/api/v1/webhooks/whatsapp?hub.mode=subscribe&hub.verify_token=&hub.challenge=1')->assertForbidden();
});

it('apagado, el webhook no existe', function (): void {
    config()->set('whatsapp.enabled', false);

    $this->get('/api/v1/webhooks/whatsapp?hub.mode=subscribe&hub.verify_token=verify-123&hub.challenge=1')->assertNotFound();
    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'delivered', 1750263773)]]))->assertNotFound();
});

it('sin firma válida no procesa nada', function (?string $firma): void {
    Queue::fake();
    $mensaje = mensajeAceptado('wamid.A');

    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'delivered', 1750263773)]]), $firma)
        ->assertUnauthorized();

    expect($mensaje->fresh()->status)->toBe(WhatsAppMessage::STATUS_ACCEPTED);
    Queue::assertNothingPushed();
})->with([
    'sin cabecera' => [null],
    'firma de otro secreto' => ['sha256='.hash_hmac('sha256', 'x', 'otro')],
    'formato raro' => ['md5=abc'],
]);

it('sin app secret configurado rechaza aunque la firma calce con vacío', function (): void {
    config()->set('whatsapp.app_secret', '');
    $cuerpo = cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'delivered', 1750263773)]]);

    postWebhook($cuerpo, 'sha256='.hash_hmac('sha256', $cuerpo, ''))->assertUnauthorized();
});

it('aplica los estados en orden y nunca retrocede', function (): void {
    $mensaje = mensajeAceptado('wamid.A');

    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'delivered', 1750263773)]]))
        ->assertOk()->assertJson(['ok' => true]);
    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'sent', 1750263700)]]))->assertOk();

    $mensaje->refresh();
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_DELIVERED)
        ->and($mensaje->delivered_at?->timestamp)->toBe(1750263773)
        ->and($mensaje->sent_at)->toBeNull();

    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'read', 1750263800)]]))->assertOk();
    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.A', 'failed', 1750263900, 131026)]]))->assertOk();

    $mensaje->refresh();
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_READ)
        ->and($mensaje->failed_at)->toBeNull();
});

it('registra el fallo de entrega con su código', function (): void {
    $mensaje = mensajeAceptado('wamid.B');

    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.B', 'failed', 1750263773, 131026)]]))->assertOk();

    $mensaje->refresh();
    expect($mensaje->status)->toBe(WhatsAppMessage::STATUS_FAILED)
        ->and($mensaje->last_error_code)->toBe(131026)
        ->and($mensaje->failed_at?->timestamp)->toBe(1750263773);
});

it('el mismo webhook dos veces deja el mismo resultado', function (): void {
    $mensaje = mensajeAceptado('wamid.C');
    $cuerpo = cuerpoMeta(['statuses' => [estadoMeta('wamid.C', 'delivered', 1750263773)]]);

    postWebhook($cuerpo)->assertOk();
    postWebhook($cuerpo)->assertOk();

    expect($mensaje->fresh()->status)->toBe(WhatsAppMessage::STATUS_DELIVERED);
});

it('ignora los eventos de otro número del negocio', function (): void {
    $mensaje = mensajeAceptado('wamid.D');

    postWebhook(cuerpoMeta(['statuses' => [estadoMeta('wamid.D', 'delivered', 1750263773)]], '999999999999'))
        ->assertOk();

    expect($mensaje->fresh()->status)->toBe(WhatsAppMessage::STATUS_ACCEPTED);
});

it('una palabra de baja por WhatsApp revoca el consentimiento', function (string $texto, bool $revoca): void {
    $numero = PhoneNumber::fromInput('+56912345678');
    app(ConsentRegistry::class)->grant(
        $numero,
        ConsentSource::Checkout,
        'Acepto recibir por WhatsApp avisos de Panadería Ejemplo.',
    );

    postWebhook(cuerpoMeta([
        'contacts' => [['profile' => ['name' => 'Ana Pérez'], 'wa_id' => '56912345678']],
        'messages' => [[
            'from' => '56912345678',
            'id' => 'wamid.IN1',
            'timestamp' => '1749416383',
            'type' => 'text',
            'text' => ['body' => $texto],
        ]],
    ]))->assertOk();

    $vigente = app(ConsentRegistry::class)->activeFor($numero);
    expect($vigente === null)->toBe($revoca);
})->with([
    'baja con espacios' => [' baja ', true],
    'stop' => ['STOP', true],
    'saludo' => ['hola, ¿a qué hora abren?', false],
]);

it('a la cola solo viajan estados y seudónimos, nunca el número ni el nombre', function (): void {
    Queue::fake();
    $hash = PhoneNumber::fromInput('+56912345678')->hash();

    postWebhook(cuerpoMeta([
        'contacts' => [['profile' => ['name' => 'Ana Pérez'], 'wa_id' => '56912345678']],
        'messages' => [[
            'from' => '56912345678',
            'id' => 'wamid.IN2',
            'timestamp' => '1749416383',
            'type' => 'text',
            'text' => ['body' => 'BAJA'],
        ]],
        'statuses' => [estadoMeta('wamid.E', 'delivered', 1750263773)],
    ]))->assertOk();

    Queue::assertPushed(ProcessWhatsAppWebhook::class, function (ProcessWhatsAppWebhook $job) use ($hash): bool {
        $serializado = serialize($job);

        return $job->stopPhoneHashes === [$hash]
            && $job->statuses === [['id' => 'wamid.E', 'status' => 'delivered', 'timestamp' => 1750263773, 'error_code' => null]]
            && ! str_contains($serializado, '56912345678')
            && ! str_contains($serializado, 'Ana');
    });
});

it('rechaza un cuerpo de más de 1 MB antes de mirar la firma', function (): void {
    postWebhook(str_repeat('a', 1048577), null)->assertStatus(413);
});

it('un objeto que no es de WhatsApp se acepta sin efecto', function (): void {
    Queue::fake();
    $cuerpo = json_encode(['object' => 'page', 'entry' => []], JSON_THROW_ON_ERROR);

    postWebhook($cuerpo)->assertOk();

    Queue::assertNothingPushed();
});

it('la ruta es pública con firma: throttle y mfa, sin la frontera de VPN', function (string $nombre): void {
    $middleware = Route::getRoutes()->getByName($nombre)?->gatherMiddleware() ?? [];

    expect($middleware)->toContain('throttle:300,1')
        ->and($middleware)->toContain('mfa')
        ->and($middleware)->not->toContain('headless.webhook:webhook');
})->with(['whatsapp.webhook.verify', 'whatsapp.webhook.receive']);
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 5 --rojo '~/bin/carga-segura r7-t5 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/WhatsAppWebhookTest.php'`.
- Verde: `bash $S/verificar.sh r7-whatsapp 5 '~/bin/carga-segura r7-t5 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/WhatsAppNotifierTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/HeadlessRebuildWebhookTest.php'` → 0 fallidos.

Criterios: sin firma no hay efecto; los estados no retroceden; la cola no recibe datos personales; el candado de
`mfa` sigue verde.

## Tarea 6: retención (purga de número y parámetros) y agenda

Archivos nuevos: `app/Console/Commands/PurgeWhatsAppMessagesCommand.php` (firma `whatsapp:purgar {--dias=}`).
Se modifica `routes/console.php` (agenda diaria, al final, mismo estilo que `routes/console.php:82-85`). Test:
`tests/Feature/WhatsApp/PurgeWhatsAppMessagesTest.php`.

Contrato: `--dias` (entero ≥ 1) o `config('whatsapp.retention_days')` (mínimo 1). Pone `phone = null` y
`parameters = null` (un solo `update` por lotes, sin cargar modelos) en las filas con `created_at < now() - días`,
`status` distinto de `queued` y `sending`, y `phone` o `parameters` no nulos. Imprime
`Mensajes de WhatsApp purgados: <n>` y sale 0. `--dias` inválido (`0`, `abc`) ⇒ mensaje de error y sale 1. No
toca `whatsapp_consents`. Agenda:

```php
// Retención de WhatsApp (R7): borra número y parámetros de los mensajes ya
// cerrados; la fila queda para trazabilidad. El consentimiento no se purga.
Schedule::command('whatsapp:purgar')
    ->dailyAt('03:40')
    ->withoutOverlapping()
    ->when(fn (): bool => (bool) config('whatsapp.enabled', false));
```

Test `tests/Feature/WhatsApp/PurgeWhatsAppMessagesTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppMessage;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;

uses(RefreshDatabase::class);

function mensajeDeHace(int $dias, string $estado, string $clave): WhatsAppMessage
{
    $mensaje = WhatsAppMessage::query()->create([
        'idempotency_key' => $clave,
        'template_key' => 'order_update',
        'phone' => '+56912345678',
        'phone_hash' => str_repeat('a', 64),
        'parameters' => ['customer_name' => 'Ana'],
        'status' => $estado,
        'attempts' => 1,
    ]);
    $mensaje->forceFill(['created_at' => now()->subDays($dias)])->save();

    return $mensaje;
}

beforeEach(function (): void {
    Carbon::setTestNow('2026-11-29 12:00:00');
    config()->set('whatsapp.retention_days', 180);
});

it('borra número y parámetros de los mensajes cerrados más viejos que la retención', function (): void {
    $viejo = mensajeDeHace(200, WhatsAppMessage::STATUS_DELIVERED, 'k1');
    $fallido = mensajeDeHace(181, WhatsAppMessage::STATUS_FAILED, 'k2');
    $reciente = mensajeDeHace(10, WhatsAppMessage::STATUS_DELIVERED, 'k3');
    $enCola = mensajeDeHace(200, WhatsAppMessage::STATUS_QUEUED, 'k4');
    $enviando = mensajeDeHace(200, WhatsAppMessage::STATUS_SENDING, 'k5');

    $this->artisan('whatsapp:purgar')
        ->expectsOutput('Mensajes de WhatsApp purgados: 2')
        ->assertExitCode(0);

    expect($viejo->fresh()->phone)->toBeNull()
        ->and($viejo->fresh()->parameters)->toBeNull()
        ->and($viejo->fresh()->status)->toBe(WhatsAppMessage::STATUS_DELIVERED)
        ->and($fallido->fresh()->phone)->toBeNull()
        ->and($reciente->fresh()->phone)->toBe('+56912345678')
        ->and($enCola->fresh()->phone)->toBe('+56912345678')
        ->and($enviando->fresh()->parameters)->toBe(['customer_name' => 'Ana']);
});

it('acepta otro plazo por opción y rechaza uno inválido', function (): void {
    $mensaje = mensajeDeHace(40, WhatsAppMessage::STATUS_READ, 'k1');

    $this->artisan('whatsapp:purgar', ['--dias' => '30'])
        ->expectsOutput('Mensajes de WhatsApp purgados: 1')
        ->assertExitCode(0);
    expect($mensaje->fresh()->phone)->toBeNull();

    $this->artisan('whatsapp:purgar', ['--dias' => '0'])->assertExitCode(1);
    $this->artisan('whatsapp:purgar', ['--dias' => 'abc'])->assertExitCode(1);
});

it('purgar dos veces no cuenta dos veces', function (): void {
    mensajeDeHace(200, WhatsAppMessage::STATUS_DELIVERED, 'k1');

    $this->artisan('whatsapp:purgar')->expectsOutput('Mensajes de WhatsApp purgados: 1');
    $this->artisan('whatsapp:purgar')->expectsOutput('Mensajes de WhatsApp purgados: 0');
});

it('la purga se agenda a diario y solo con el módulo encendido', function (): void {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($evento): bool => str_contains((string) $evento->command, 'whatsapp:purgar'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('40 3 * * *')
        ->and($evento->withoutOverlapping)->toBeTrue();

    config()->set('whatsapp.enabled', true);
    expect($evento->filtersPass(app()))->toBeTrue();

    config()->set('whatsapp.enabled', false);
    expect($evento->filtersPass(app()))->toBeFalse();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh r7-whatsapp 6 --rojo '~/bin/carga-segura r7-t6 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PurgeWhatsAppMessagesTest.php'`.
- Verde: `bash $S/verificar.sh r7-whatsapp 6 '~/bin/carga-segura r7-t6 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp'` → 0 fallidos.

## Verificación final

En este orden, cada uno con `bash $S/verificar.sh r7-whatsapp final '<cmd>'`:

1. `~/bin/carga-segura r7-final -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp tests/Feature/EnvExampleCompletoTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/MigracionesPortablesTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessRebuildOutboxComandoTest.php tests/Feature/EncryptedSeguroTest.php tests/Generador`
   → 0 fallidos (los de `tests/Generador` confirman que `app/WhatsApp` viaja al proyecto generado sin romper nada).
2. `~/bin/carga-segura r7-phpstan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `vendor/bin/pint --test app config database routes tests/Feature/WhatsApp` → sin archivos a corregir.
4. `~/bin/carga-segura r7-fuzz -- red-team-fuzzer .` y `~/bin/carga-segura r7-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

## Fuera de alcance

- **Pantallas** (tarea separada, **parada con César, kit hefesto-laravel-ui**): casilla de opt-in con el texto legal
  en checkout/agenda/POS, vista de consentimientos y de mensajes en Filament (con policy y `HasPageShield`), botón de
  baja manual.
- Anotar `#[Tratamiento]` en `WhatsAppConsent` y `WhatsAppMessage` (texto en la spec §7): cuando
  `feature/registro-21719` esté en develop.
- Marketing, autenticación, mensajes de servicio, bandeja de conversación, chatbot (Studio §10).
- Crear o sincronizar plantillas con Meta, Embedded Signup / Tech Provider, BSUID como destinatario, mTLS.
- Purga del consentimiento tras la baja (pregunta abierta a César: plazo de 5 años por defecto).
- Drivers de BSP (360dialog, Twilio…): la interfaz queda lista; se escriben cuando César elija uno.
- Integración con Calify, pedidos o R9: consumen `WhatsAppChannel` desde sus propios carriles. R9 ya fijó su
  contrato: despacha `App\Shipping\Events\ShipmentStatusChanged` (sin PII, con `shipmentUlid`, `current`,
  `trackingUrl`…); el listener que lo traduce a `shipment_update` va cuando R9 y R7 estén ambos en develop.
- Push, PR, merge y despliegue.

PLAN_LISTO
