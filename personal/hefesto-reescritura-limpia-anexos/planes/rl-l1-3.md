# Plan `rl-l1-3`: correo por Microsoft Graph y su diagnóstico (núcleo de hefesto/laravel-shared 1.0)

Repositorio: reescritura limpia de `hefesto/laravel-shared` (namespace `Hefesto\Shared\`, PSR-4 en `src/`, tests en
`tests/`). Plan AUTOCONTENIDO: no busques ni consultes otro código fuera de este repo, ni en disco ni en la red (salvo
`composer` contra Packagist). Prohibidas en código, comentarios y textos las palabras «muni», «municipal» y «Graneros».

## Diagnóstico

**Reglas de L0 que valen aquí:** todo archivo de `src/` empieza con `<?php` + línea en blanco + `declare(strict_types=1);`. En `src/` y `config/` NO uses los helpers globales `config()`, `app()`, `now()`, `request()`: usa `Illuminate\Support\Facades\Config::get(...)`, `Illuminate\Support\Facades\App::environment(...)`, `Crypt`, `Mail`, `Carbon\CarbonImmutable` (en los tests sí puedes usarlos). El proveedor de L0 tiene los métodos privados vacíos `registrarNucleo()` (lo llama `register()`) y `arrancarNucleo()` (lo llama `boot()`): lo de este carril va SOLO dentro de esos dos métodos. `tests/Pest.php` ya aplica `TestCase` + `RefreshDatabase` a todo `tests/` y `phpunit.xml` ya fija `APP_KEY`: los tests no llevan `uses(...)`.


L0 dejó el esqueleto (proveedor `src/HefestoSharedServiceProvider.php` con `register()`/`boot()`, Testbench, PHPStan 8,
Pint). Los sistemas de Hefesto esperan del paquete:

- La configuración del mailer `graph` fusionada en `mail.mailers.graph`: `config/mail.php:61-64` de calify-fit-api,
  hefesto-scaffold, hefesto-cotizador y cas-graneros dice «el bloque 'graph' lo aporta hefesto-laravel-shared». Hoy
  ninguna app usa `MAIL_MAILER=graph`, pero si alguna lo activa sin transporte registrado, Laravel lanza
  «Unsupported mail transport [graph]».
- `Correo\ConfiguracionDeCorreo`: `app/Filament/Pages/SaludDelSistema.php:9,76,84,92,346,356-357` de las cuatro apps
  llama `modoActual()` (compara con `'graph'`), `diasHastaElVencimiento()` (`null`/negativo/≤30/otro → atención, mal,
  atención, bien; la fecha viene de `MICROSOFT_GRAPH_SECRET_VENCE` en `AAAA-MM-DD`), `modoDeEnvio((string) config('mail.default'), $usuarioSmtp)`
  y `problemas($modo, (string) config('mail.from.address'))`, mostrando `$problemas[0]` y «Revisar con: php artisan correo:probar».
- El comando `correo:probar`: lo citan los mensajes de las cuatro apps y `hefesto-laravel-mfa:src/Console/CodigoDeRescate.php:87`,
  pero ningún consumidor lo define; lo aporta este paquete.

## Patrones de diseño (Refactoring Guru)

**No.** El transporte usa el punto de extensión que ya ofrece Laravel (`MailManager::extend`) y la clase base de
Symfony Mailer (`AbstractTransport`); `ConfiguracionDeCorreo` son consultas estáticas. Un patrón propio solo agregaría
indirección.

## Tarea 1: configuración `mail.mailers.graph` y `ConfiguracionDeCorreo`

Archivos: crear `config/correo-graph.php`, `src/Correo/ModoDeEnvio.php`, `src/Correo/ConfiguracionDeCorreo.php`,
`tests/Nucleo/ConfiguracionDeCorreoTest.php`; modificar `src/HefestoSharedServiceProvider.php`.

`config/correo-graph.php` (exacto):

```php
<?php

declare(strict_types=1);

return [
    'transport' => 'graph',
    'tenant_id' => env('MICROSOFT_GRAPH_TENANT_ID'),
    'client_id' => env('MICROSOFT_GRAPH_CLIENT_ID'),
    'client_secret' => env('MICROSOFT_GRAPH_CLIENT_SECRET'),
    'secret_vence' => env('MICROSOFT_GRAPH_SECRET_VENCE'),
];
```

Proveedor, dentro de `registrarNucleo()` (no uses `mergeConfigFrom`: solo fusiona el primer nivel y la app pisaría todo `mail.mailers`):

```php
if (! $this->app->make('config')->has('mail.mailers.graph')) {
    $this->app->make('config')->set('mail.mailers.graph', require __DIR__.'/../config/correo-graph.php');
}
```

`src/Correo/ModoDeEnvio.php`:

```php
namespace Hefesto\Shared\Correo;

final readonly class ModoDeEnvio
{
    public const string GRAPH = 'graph';
    public const string SMTP_AUTENTICADO = 'smtp_autenticado';
    public const string SMTP_ANONIMO = 'smtp_anonimo';
    public const string OTRO = 'otro';

    public function __construct(public string $tipo, public ?string $dominio = null) {}
}
```

`src/Correo/ConfiguracionDeCorreo.php` (`final`, métodos `public static`):
- `modoActual(): string` → `self::transporteDe((string) Config::get('mail.default'))`.
- `private static function transporteDe(string $mailer): string` → `Config::get("mail.mailers.$mailer.transport")` si es
  string no vacío; si no, `$mailer`.
- `diasHastaElVencimiento(): ?int` → `$v = Config::get('mail.mailers.graph.secret_vence')`; `null` si no es string o no
  calza con `/^\d{4}-\d{2}-\d{2}$/`; crea la fecha con `Carbon\CarbonImmutable::createFromFormat('!Y-m-d', $v, (string) Config::get('app.timezone', 'UTC'))`
  dentro de `try/catch (\Throwable)` (→ `null`); si la fecha es `false`/`null` o `->format('Y-m-d') !== $v` (fechas
  imposibles como `2026-13-40`) → `null`. Devuelve
  `(int) CarbonImmutable::now((string) Config::get('app.timezone', 'UTC'))->startOfDay()->diffInDays($fecha, false)`.
- `modoDeEnvio(string $canal, ?string $usuarioSmtp): ModoDeEnvio` → transporte de `$canal`; `'graph'` →
  `new ModoDeEnvio(ModoDeEnvio::GRAPH)`; `'smtp'` con `$usuarioSmtp` no vacío → `SMTP_AUTENTICADO` con `dominio` = lo que
  va después del último `@` de `$usuarioSmtp` en minúsculas (o `null` si no tiene `@`); `'smtp'` sin usuario →
  `SMTP_ANONIMO`; cualquier otro → `OTRO`.
- `problemas(ModoDeEnvio $modo, string $remitente): list<string>`, mensajes en este orden y con este texto exacto:
  1. Si `filter_var($remitente, FILTER_VALIDATE_EMAIL) === false`:
     `'El remitente del correo (MAIL_FROM_ADDRESS) está vacío o no es una dirección válida.'`
  2. Si `$modo->dominio !== null` y el remitente es válido y su dominio (en minúsculas) no es `$modo->dominio`:
     `"El remitente es de otro dominio: el servidor de correo solo acepta remitentes de {$modo->dominio}."`
  3. Si `$modo->tipo === ModoDeEnvio::GRAPH` y falta alguno (vacío o no string) de `mail.mailers.graph.tenant_id`,
     `client_id`, `client_secret`: `'Falta configurar Microsoft Graph: '.implode(', ', $faltantes).'.'`, donde
     `$faltantes` son los NOMBRES de variable (`MICROSOFT_GRAPH_TENANT_ID`, `MICROSOFT_GRAPH_CLIENT_ID`,
     `MICROSOFT_GRAPH_CLIENT_SECRET`) en ese orden. Nunca incluyas valores.

Test completo `tests/Nucleo/ConfiguracionDeCorreoTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Shared\Correo\ConfiguracionDeCorreo;
use Hefesto\Shared\Correo\ModoDeEnvio;
use Hefesto\Shared\HefestoSharedServiceProvider;

afterEach(fn () => CarbonImmutable::setTestNow());

it('aporta el mailer graph a la configuración de correo', function (): void {
    expect(config('mail.mailers.graph'))->toBeArray()
        ->and(config('mail.mailers.graph.transport'))->toBe('graph');
});

it('no pisa un mailer graph que la app ya definió', function (): void {
    config(['mail.mailers.graph' => ['transport' => 'graph', 'tenant_id' => 'propio']]);

    (new HefestoSharedServiceProvider(app()))->register();

    expect(config('mail.mailers.graph.tenant_id'))->toBe('propio');
});

it('informa el transporte del mailer por defecto', function (): void {
    config(['mail.default' => 'smtp']);
    expect(ConfiguracionDeCorreo::modoActual())->toBe('smtp');

    config(['mail.default' => 'graph']);
    expect(ConfiguracionDeCorreo::modoActual())->toBe('graph');

    config(['mail.default' => 'saliente', 'mail.mailers.saliente' => ['transport' => 'graph']]);
    expect(ConfiguracionDeCorreo::modoActual())->toBe('graph');
});

it('cuenta los días hasta que vence el secreto', function (string $vence, int $dias): void {
    config(['app.timezone' => 'America/Santiago', 'mail.mailers.graph.secret_vence' => $vence]);
    CarbonImmutable::setTestNow(CarbonImmutable::parse('2026-11-23 10:00:00', 'America/Santiago'));

    expect(ConfiguracionDeCorreo::diasHastaElVencimiento())->toBe($dias);
})->with([
    ['2027-01-07', 45],
    ['2026-11-23', 0],
    ['2026-11-20', -3],
]);

it('no inventa un vencimiento que no se entiende', function (mixed $vence): void {
    config(['mail.mailers.graph.secret_vence' => $vence]);

    expect(ConfiguracionDeCorreo::diasHastaElVencimiento())->toBeNull();
})->with([[null], [''], ['mañana'], ['2026-13-40'], ['2026-02-30'], ['23-11-2026'], ['2026-11-23 10:00']]);

it('clasifica cómo sale el correo', function (): void {
    config(['mail.mailers.smtp' => ['transport' => 'smtp'], 'mail.mailers.ses' => ['transport' => 'ses']]);

    expect(ConfiguracionDeCorreo::modoDeEnvio('graph', null))->toEqual(new ModoDeEnvio(ModoDeEnvio::GRAPH))
        ->and(ConfiguracionDeCorreo::modoDeEnvio('smtp', 'Usuario@Dominio.CL'))
        ->toEqual(new ModoDeEnvio(ModoDeEnvio::SMTP_AUTENTICADO, 'dominio.cl'))
        ->and(ConfiguracionDeCorreo::modoDeEnvio('smtp', null))->toEqual(new ModoDeEnvio(ModoDeEnvio::SMTP_ANONIMO))
        ->and(ConfiguracionDeCorreo::modoDeEnvio('smtp', ''))->toEqual(new ModoDeEnvio(ModoDeEnvio::SMTP_ANONIMO))
        ->and(ConfiguracionDeCorreo::modoDeEnvio('ses', null))->toEqual(new ModoDeEnvio(ModoDeEnvio::OTRO));
});

it('no objeta un remitente del mismo dominio que el relay', function (): void {
    config(['mail.mailers.smtp' => ['transport' => 'smtp']]);
    $modo = ConfiguracionDeCorreo::modoDeEnvio('smtp', 'usuario@dominio.cl');

    expect(ConfiguracionDeCorreo::problemas($modo, 'no-reply@dominio.cl'))->toBe([]);
});

it('objeta el remitente vacío o inválido', function (string $remitente): void {
    $problemas = ConfiguracionDeCorreo::problemas(new ModoDeEnvio(ModoDeEnvio::SMTP_ANONIMO), $remitente);

    expect($problemas)->toHaveCount(1)->and($problemas[0])->toContain('MAIL_FROM_ADDRESS');
})->with(['', 'no-es-correo']);

it('objeta un remitente de otro dominio', function (): void {
    $problemas = ConfiguracionDeCorreo::problemas(
        new ModoDeEnvio(ModoDeEnvio::SMTP_AUTENTICADO, 'dominio.cl'),
        'no-reply@otro.cl',
    );

    expect($problemas)->toHaveCount(1)->and($problemas[0])->toContain('dominio.cl');
});

it('pide las credenciales de Graph sin revelar las que existen', function (): void {
    config([
        'mail.mailers.graph.tenant_id' => 'inquilino-123',
        'mail.mailers.graph.client_id' => null,
        'mail.mailers.graph.client_secret' => '',
    ]);

    $problemas = ConfiguracionDeCorreo::problemas(new ModoDeEnvio(ModoDeEnvio::GRAPH), 'no-reply@dominio.cl');

    expect($problemas)->toBe(['Falta configurar Microsoft Graph: MICROSOFT_GRAPH_CLIENT_ID, MICROSOFT_GRAPH_CLIENT_SECRET.'])
        ->and(implode(' ', $problemas))->not->toContain('inquilino-123');
});
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 1 --rojo 'vendor/bin/pest tests/Nucleo/ConfiguracionDeCorreoTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 1 'vendor/bin/pest tests/Nucleo/ConfiguracionDeCorreoTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- config/correo-graph.php src/Correo/ModoDeEnvio.php src/Correo/ConfiguracionDeCorreo.php src/HefestoSharedServiceProvider.php tests/Nucleo/ConfiguracionDeCorreoTest.php -m "Aportar el mailer graph y el diagnóstico de la configuración de correo"`.

## Tarea 2: transporte `graph`

Archivos: modificar `composer.json` (agregar a `require` `"guzzlehttp/guzzle": "^7.8"`, en orden alfabético); crear
`src/Correo/TransporteGraph.php`, `tests/Nucleo/TransporteGraphTest.php`; modificar `src/HefestoSharedServiceProvider.php`.
Tras editar `composer.json`: `COMPOSER_HOME=$PWD/.composer-home composer update -q --no-progress` (si `composer.lock`
está versionado, súmalo al commit; si no, no lo agregues).

`src/Correo/TransporteGraph.php`:

```php
namespace Hefesto\Shared\Correo;

use Illuminate\Http\Client\Factory;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;

final class TransporteGraph extends AbstractTransport
{
    public function __construct(
        private readonly Factory $http,
        private readonly string $tenantId,
        private readonly string $clientId,
        private readonly string $clientSecret,
    ) { parent::__construct(); }

    /** @param array<string, mixed> $config */
    public static function desdeConfig(array $config, Factory $http): self;

    protected function doSend(SentMessage $message): void;

    public function __toString(): string { return 'graph'; }
}
```

Reglas:
- `desdeConfig`: toma `tenant_id`, `client_id`, `client_secret` (string; si alguno falta o es vacío lanza
  `Symfony\Component\Mailer\Exception\TransportException('Falta configurar Microsoft Graph (MICROSOFT_GRAPH_TENANT_ID, MICROSOFT_GRAPH_CLIENT_ID, MICROSOFT_GRAPH_CLIENT_SECRET).')`).
- Antes de cualquier petición, el tenant debe calzar con `/^[A-Za-z0-9.-]{1,100}$/`; si no →
  `TransportException('El tenant de Microsoft Graph no es válido.')`. Los hosts son FIJOS
  (`login.microsoftonline.com`, `graph.microsoft.com`); nada de la configuración ni del mensaje decide el host.
- `doSend`: `$email = Symfony\Component\Mime\MessageConverter::toEmail($message->getOriginalMessage())`.
  1. Token: `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token` con `asForm()`, campos
     `grant_type=client_credentials`, `client_id`, `client_secret`, `scope=https://graph.microsoft.com/.default`,
     `timeout(15)`. Si falla o no trae `access_token` string →
     `TransportException('Microsoft Graph rechazó las credenciales (HTTP '.$status.').')`.
  2. Remitente = primera dirección de `$email->getFrom()` (si no hay, `$message->getEnvelope()->getSender()`).
     `POST https://graph.microsoft.com/v1.0/users/'.rawurlencode($remitente).'/sendMail` con `withToken($token)`,
     `timeout(30)` y JSON:
     `['message' => ['subject' => (string) $email->getSubject(), 'body' => ['contentType' => $html !== null ? 'HTML' : 'Text', 'content' => $html ?? (string) $email->getTextBody()], 'toRecipients' => ..., 'ccRecipients' => ..., 'bccRecipients' => ..., 'replyTo' => ..., 'attachments' => ...], 'saveToSentItems' => false]`.
     Cada destinatario: `['emailAddress' => ['address' => $a->getAddress()] + ($a->getName() !== '' ? ['name' => $a->getName()] : [])]`.
     Adjuntos (`$email->getAttachments()`, tipo `Symfony\Component\Mime\Part\DataPart`): `['@odata.type' => '#microsoft.graph.fileAttachment', 'name' => $p instanceof DataPart ? ($p->getFilename() ?? 'adjunto') : 'adjunto', 'contentType' => $p->getMediaType().'/'.$p->getMediaSubtype(), 'contentBytes' => base64_encode($p->getBody())]`.
     Omite las claves `ccRecipients`, `bccRecipients`, `replyTo` y `attachments` cuando están vacías.
     Si la respuesta no es 2xx → `TransportException('Microsoft Graph no aceptó el correo (HTTP '.$status.').')`.
  3. Los mensajes de excepción NUNCA incluyen el secreto, el token ni el cuerpo de la respuesta.

Proveedor, dentro de `arrancarNucleo()` (después de la línea de credenciales si existe):

```php
$this->callAfterResolving('mail.manager', function (\Illuminate\Mail\MailManager $correo): void {
    $correo->extend('graph', fn (array $config): TransporteGraph => TransporteGraph::desdeConfig(
        $config,
        $this->app->make(\Illuminate\Http\Client\Factory::class),
    ));
});
```

Test completo `tests/Nucleo/TransporteGraphTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Mail;
use Symfony\Component\Mailer\Exception\TransportException;

beforeEach(function (): void {
    config([
        'mail.mailers.graph.tenant_id' => 'contoso.onmicrosoft.com',
        'mail.mailers.graph.client_id' => 'cliente-1',
        'mail.mailers.graph.client_secret' => 'secreto-super-123',
    ]);
});

function enviarPorGraph(): void
{
    Mail::mailer('graph')->raw('Hola desde Hefesto', function ($m): void {
        $m->to('ana@dominio.cl', 'Ana')->from('no-reply@dominio.cl')->subject('Prueba');
    });
}

it('pide un token y envía el correo a Graph', function (): void {
    Http::fake([
        'login.microsoftonline.com/*' => Http::response(['access_token' => 'tok-abc', 'token_type' => 'Bearer', 'expires_in' => 3600]),
        'graph.microsoft.com/*' => Http::response(null, 202),
    ]);

    enviarPorGraph();

    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://login.microsoftonline.com/contoso.onmicrosoft.com/oauth2/v2.0/token'
        && $r['grant_type'] === 'client_credentials'
        && $r['client_id'] === 'cliente-1'
        && $r['scope'] === 'https://graph.microsoft.com/.default');

    Http::assertSent(fn (Request $r): bool => $r->url() === 'https://graph.microsoft.com/v1.0/users/no-reply%40dominio.cl/sendMail'
        && $r->hasHeader('Authorization', 'Bearer tok-abc')
        && $r['message']['subject'] === 'Prueba'
        && $r['message']['body']['contentType'] === 'Text'
        && $r['message']['body']['content'] === 'Hola desde Hefesto'
        && $r['message']['toRecipients'][0]['emailAddress']['address'] === 'ana@dominio.cl'
        && $r['message']['toRecipients'][0]['emailAddress']['name'] === 'Ana'
        && $r['saveToSentItems'] === false
        && ! array_key_exists('ccRecipients', $r['message']));
});

it('falla sin revelar el secreto cuando Graph rechaza las credenciales', function (): void {
    Http::fake(['login.microsoftonline.com/*' => Http::response(['error' => 'invalid_client secreto-super-123'], 401)]);

    try {
        enviarPorGraph();
        $this->fail('Debió fallar.');
    } catch (TransportException $e) {
        expect($e->getMessage())->toContain('HTTP 401')->not->toContain('secreto-super-123');
    }
});

it('falla cuando Graph no acepta el correo', function (): void {
    Http::fake([
        'login.microsoftonline.com/*' => Http::response(['access_token' => 'tok-abc']),
        'graph.microsoft.com/*' => Http::response(['error' => ['code' => 'ErrorAccessDenied']], 403),
    ]);

    expect(fn () => enviarPorGraph())->toThrow(TransportException::class, 'HTTP 403');
});

it('rechaza un tenant que intenta salirse de la ruta, sin hacer peticiones', function (): void {
    Http::fake();
    config(['mail.mailers.graph.tenant_id' => '../evil.example/x']);

    expect(fn () => enviarPorGraph())->toThrow(TransportException::class, 'tenant');
    Http::assertNothingSent();
});

it('exige las credenciales completas', function (): void {
    Http::fake();
    config(['mail.mailers.graph.client_secret' => '']);

    expect(fn () => enviarPorGraph())->toThrow(TransportException::class, 'MICROSOFT_GRAPH_CLIENT_SECRET');
    Http::assertNothingSent();
});
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 2 --rojo 'vendor/bin/pest tests/Nucleo/TransporteGraphTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 2 'vendor/bin/pest tests/Nucleo/TransporteGraphTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- composer.json src/Correo/TransporteGraph.php src/HefestoSharedServiceProvider.php tests/Nucleo/TransporteGraphTest.php -m "Registrar el transporte de correo por Microsoft Graph"`.

## Tarea 3: comando `correo:probar`

Archivos: crear `src/Correo/Console/ProbarCorreo.php`, `tests/Nucleo/ProbarCorreoTest.php`; modificar
`src/HefestoSharedServiceProvider.php`.

Comando `Illuminate\Console\Command`, firma
`protected $signature = 'correo:probar {destinatario : Dirección que recibe el correo de prueba}';`,
`$description = 'Envía un correo de prueba con el mailer por defecto y explica por qué falla.'`. `handle(): int`:
1. Si `destinatario` no pasa `FILTER_VALIDATE_EMAIL` → `$this->error('El destinatario no es una dirección de correo válida.')`; `return 2`.
2. `$canal = (string) Config::get('mail.default')`; `$usuario = Config::get('mail.mailers.smtp.username')` (string o `null`);
   cada texto de `ConfiguracionDeCorreo::problemas(ConfiguracionDeCorreo::modoDeEnvio($canal, is_string($usuario) ? $usuario : null), (string) Config::get('mail.from.address'))`
   se muestra con `$this->warn(...)` (no aborta).
3. `Mail::raw('Correo de prueba de '.Config::get('app.name').'. Si lo recibes, el envío funciona.', fn ($m) => $m->to($destinatario)->subject('Correo de prueba'))`
   dentro de `try`. Éxito → `$this->info("Correo de prueba enviado a {$destinatario} con el mailer {$canal}.")`; `return 0`.
4. `catch (\Throwable $e)` → `$this->error('No se pudo enviar el correo de prueba: '.(new \ReflectionClass($e))->getShortName().': '.\Illuminate\Support\Str::limit($e->getMessage(), 300))`; `return 1`.

Proveedor, dentro de `arrancarNucleo()`: `if ($this->app->runningInConsole()) { $this->commands([\Hefesto\Shared\Correo\Console\ProbarCorreo::class]); }`


Test completo `tests/Nucleo/ProbarCorreoTest.php`:

```php
<?php

declare(strict_types=1);

beforeEach(fn () => config(['mail.from.address' => 'no-reply@dominio.cl', 'mail.from.name' => 'Hefesto']));

it('envía un correo de prueba con el mailer por defecto', function (): void {
    config(['mail.default' => 'array', 'mail.mailers.array' => ['transport' => 'array']]);

    $this->artisan('correo:probar', ['destinatario' => 'ana@dominio.cl'])
        ->expectsOutputToContain('Correo de prueba enviado a ana@dominio.cl')
        ->assertExitCode(0);

    expect(app('mail.manager')->mailer('array')->getSymfonyTransport()->messages())->toHaveCount(1);
});

it('rechaza un destinatario inválido', function (): void {
    $this->artisan('correo:probar', ['destinatario' => 'no-es-correo'])->assertExitCode(2);
});

it('explica el fallo sin revelar secretos', function (): void {
    config([
        'mail.default' => 'graph',
        'mail.mailers.graph.tenant_id' => null,
        'mail.mailers.graph.client_id' => null,
        'mail.mailers.graph.client_secret' => null,
    ]);

    $this->artisan('correo:probar', ['destinatario' => 'ana@dominio.cl'])
        ->expectsOutputToContain('No se pudo enviar el correo de prueba')
        ->assertExitCode(1);
});
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 3 --rojo 'vendor/bin/pest tests/Nucleo/ProbarCorreoTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 3 'vendor/bin/pest tests/Nucleo/ProbarCorreoTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- src/Correo/Console/ProbarCorreo.php src/HefestoSharedServiceProvider.php tests/Nucleo/ProbarCorreoTest.php -m "Agregar el comando correo:probar"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-3 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|municipal|graneros" src tests config && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Salida 0, sin hallazgos ALTO.

## Fuera de alcance

- RUT, coordenadas y cifrado (`rl-l1-1`); credenciales, segundo factor, errores y traits (`rl-l1-2`); auditoría,
  onboarding y privacidad (otros carriles).
- Caché del token de Graph, reintentos y colas: no se piden.
- Cambios al proveedor distintos de los indicados en cada tarea.
- Peticiones reales a Microsoft: los tests usan `Http::fake()` y nunca salen a la red.
- Buscar implementaciones de referencia en internet, otros repos o `vendor/`. Push, PR y etiquetas.

PLAN_LISTO
