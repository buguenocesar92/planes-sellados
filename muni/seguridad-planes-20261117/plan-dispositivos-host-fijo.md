# Plan: el origen de las URL sale de APP_URL, no de las cabeceras del visitante (dispositivos-graneros)

Repo: `/home/cesar/Dev/muni/dispositivos-graneros` · base: `origin/develop` (`f5c8bd0`, 2026-11-16) · slug: `host-fijo`
Framework en el lock de `origin/develop`: laravel/framework v13.42.0, filament v5.10.1, livewire v4.4.8, octane v2.19.1.

## Diagnóstico

1. `app/Providers/AppServiceProvider.php:231` — `TrustProxies::at(config('proxies.confiables'));` sin acotar
   cabeceras. `Illuminate\Http\Middleware\TrustProxies` (`vendor/laravel/framework/src/Illuminate/Http/Middleware/TrustProxies.php:22-27`)
   confía por omisión en `X-Forwarded-For | Host | Port | Proto | Prefix | AWS_ELB`. La única forma de acotarlo es
   `TrustProxies::withHeaders(int)` (misma clase, línea 187) o el parámetro `headers:` de
   `Middleware::trustProxies()` (`Foundation/Configuration/Middleware.php:698`), que llama a lo mismo.
2. `config/proxies.php:34-37` — por omisión confía en `127.0.0.1` y todos los rangos privados: el Caddy del VPS
   (loopback → puerto 8090) siempre es «de confianza», así que cualquier `X-Forwarded-*` que Caddy deje pasar
   llega a Laravel como verdad.
3. `app/Providers/AppServiceProvider.php:283-286` — solo `URL::forceScheme('https')` en producción. No hay
   `URL::forceRootUrl()` ni `trustHosts()` en ninguna parte (`bootstrap/app.php` incluido): el origen de toda URL
   absoluta es `Request::root()` (`Routing/UrlGenerator.php:644-657`, `formatRoot()` usa `forcedRoot ?: request->root()`).
4. `app/Filament/Pages/Auth/SolicitarRecuperacion.php:178` — `$notification->url = Filament::getResetPasswordUrl($token, $user);`
   se ejecuta DENTRO de la petición (la notificación va en cola, pero la URL ya viaja armada). Es
   `URL::signedRoute(...)` (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:465-475`): con
   `X-Forwarded-Host` aceptado, el correo llevaba el testigo de restablecimiento al host del atacante.
5. `app/Http/Controllers/Catalogo/InstalarController.php:70` y `app/Http/Controllers/Catalogo/UltimaVersionController.php:48`
   — `URL::temporarySignedRoute('catalogo.descarga', …)`; se valida con el middleware `signed`
   (`routes/catalogo.php:31-34`). `UrlGenerator::hasCorrectSignature()` (`Routing/UrlGenerator.php:460-495`) firma
   sobre `getSchemeAndHttpHost() + getBaseUrl() + getPathInfo()` de la petición: depende del esquema (por eso
   `X-Forwarded-Proto` tiene que seguir valiendo) y del host real con que llega la descarga (tiene que ser el de `APP_URL`).
6. Estado en producción (medido 2026-11-17, una petición GET anónima): `X-Forwarded-Host` ya no se refleja
   (mitigación de Caddy), pero `X-Forwarded-Port` y `X-Forwarded-Prefix` del visitante SÍ:
   `GET /admin` con `X-Forwarded-Port: 8443` y `X-Forwarded-Prefix: /prefijo-prueba` respondió
   `302 Location: https://dispositivos.municipalidadgraneros.cl:8443/prefijo-prueba/admin/login`. El visitante
   sigue alterando las URL (enlaces de recuperación y descargas firmadas rotos a voluntad).
7. `README-despliegue.md:313-336` — el bloque de Caddy documentado solo trae `header_up X-Forwarded-For {client_ip}`;
   `tests/Feature/RutasPublicasTest.php:62-93` valida ese bloque por texto (exige `header_up X-Forwarded-For {client_ip}`
   y `delete c`; prohíbe `remote_ip`, `respond 404`, `@publico`, `header_down`, `Set-Cookie`) y no sabe nada del host.
8. Referencia ya resuelta en un sistema hermano: `ferias-api-graneros` `origin/main`
   `app/Support/Seguridad/ProxiesDeConfianza.php:55` (`TrustProxies::withHeaders(FOR | PROTO)`) y
   `app/Providers/AppServiceProvider.php:472` (`URL::forceRootUrl(config('app.url'))`); en producción su dominio
   no refleja ninguna de las tres cabeceras.

Límites de los tests, verificados en el vendor instalado (no cambiar el enfoque sin leerlos):
- `Livewire::test()` hace sus peticiones con el middleware DESACTIVADO y pisa las cabeceras
  (`vendor/livewire/livewire/src/Features/SupportTesting/SubsequentRender.php:35-37`): `Livewire::withHeaders()` no
  hace llegar un `X-Forwarded-Host` a `TrustProxies`. Por eso el test del correo monta el componente, instala a mano
  la petición hostil pasándola por el `TrustProxies` real y llama a `request()` en proceso (mismo recurso que
  `tests/Feature/TopePorCuentaEnRecuperacionTest.php:77-85`). Hay que REEMPLAZAR la petición con
  `app()->instance('request', …)` y no mutar la existente: `UrlGenerator` guarda `cachedRoot` y solo lo suelta en
  `setRequest()` (`Routing/UrlGenerator.php:849-854`).
- `$this->get('/ruta')` arma la URL con `url()`, cuyo origen en tests es el de `config('app.url')` (petición de
  consola). Por eso los tests no pisan `app.url` salvo en los casos de producción, y comparan contra
  `origenPublicoEsperado()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es fijar de dónde sale el host de las URL; no hay estructura de código que diseñar.

## Tarea 1

Rama de trabajo desde `origin/develop` (worktree según `xeon-gitflow`). No correr `composer`. Orden TDD: escribir los
tests, verlos en rojo, aplicar el cambio, verlos en verde, commit.

### 1.a Tests primero

**Archivo nuevo `tests/Feature/OrigenDeLasUrlTest.php`** (completo):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\Aplicacion;
use App\Models\User;
use App\Models\VersionDeAplicacion;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\OrigenDeLasUrl;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Middleware\TrustProxies;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

/*
 * De dónde sale el origen (esquema, host, puerto y prefijo) de las URL absolutas.
 *
 * Confirmado en producción el 2026-11-17: el dominio pasa por Cloudflare → Caddy
 * → la aplicación, y Laravel confiaba en TODAS las cabeceras «X-Forwarded-*» que
 * le entregara el proxy. Con «X-Forwarded-Host» del visitante se armaban las
 * redirecciones y el enlace firmado del correo de recuperación: el testigo de
 * restablecimiento salía hacia el host que eligiera un atacante. Caddy ya
 * sobreescribe esa cabecera; esto es la defensa en la aplicación, que además
 * cierra «X-Forwarded-Port» y «X-Forwarded-Prefix», que Caddy deja pasar.
 *
 * Del proxy solo se aceptan la IP del visitante («X-Forwarded-For», de la que
 * dependen los límites de intentos) y el esquema («X-Forwarded-Proto», del que
 * dependen las cookies seguras y las URL firmadas).
 */
uses(RefreshDatabase::class);

const PROXY_DE_PRUEBA_DEL_ORIGEN = '10.0.0.5';

beforeEach(function () {
    // La lista real sale de TRUSTED_PROXIES; acá se fija para que el caso no
    // dependa del .env de quien corre la suite. Las CABECERAS aceptadas son las
    // que dejó el arranque (AppServiceProvider): eso es lo que se prueba.
    TrustProxies::at([PROXY_DE_PRUEBA_DEL_ORIGEN]);
});

/** El origen público con que responde la app detrás del proxy: el de APP_URL, por https. */
function origenPublicoEsperado(): string
{
    $partes = (array) parse_url((string) config('app.url'));

    return 'https://'.($partes['host'] ?? '').(isset($partes['port']) ? ':'.$partes['port'] : '');
}

/**
 * Lo que manda un visitante hostil y Caddy deja llegar, más lo que el proxy sí
 * escribe de verdad (el esquema).
 *
 * @return array<string, string>
 */
function cabecerasDelVisitanteHostil(): array
{
    return [
        'X-Forwarded-Proto' => 'https',
        'X-Forwarded-Host' => 'evil.test',
        'X-Forwarded-Port' => '8443',
        'X-Forwarded-Prefix' => '/prefijo-prueba',
    ];
}

/**
 * Deja como petición en curso una que llegó desde el proxy de confianza con las
 * cabeceras hostiles, pasada por el TrustProxies REAL.
 *
 * Livewire::test() no sirve para esto: hace sus peticiones sin middleware y con
 * sus propias cabeceras. Se reemplaza la petición (no se muta la que hay) porque
 * el generador de URL recuerda el origen hasta que le cambian la petición.
 */
function instalarPeticionHostilDesdeElProxy(): void
{
    $servidor = ['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN];

    foreach (cabecerasDelVisitanteHostil() as $nombre => $valor) {
        $servidor['HTTP_'.strtoupper(str_replace('-', '_', $nombre))] = $valor;
    }

    $peticion = Request::create(
        rtrim((string) config('app.url'), '/').'/livewire/update',
        'POST',
        server: $servidor,
    );
    $peticion->setLaravelSession(app('session.store'));

    app(TrustProxies::class)->handle($peticion, static fn () => null);
    app()->instance('request', $peticion);
}

it('desde el proxy de confianza, un X-Forwarded-Host no decide a dónde redirige el panel', function () {
    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN])
        ->withHeaders(['X-Forwarded-Proto' => 'https', 'X-Forwarded-Host' => 'evil.test'])
        ->get('/admin');

    $destino = (string) $respuesta->headers->get('Location');

    expect($respuesta->getStatusCode())->toBe(302)
        ->and($destino)->toBe(origenPublicoEsperado().'/admin/login')
        ->and($destino)->not->toContain('evil.test');
});

it('X-Forwarded-Port y X-Forwarded-Prefix del visitante no alteran las URL', function () {
    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN])
        ->withHeaders(cabecerasDelVisitanteHostil())
        ->get('/admin');

    $destino = (string) $respuesta->headers->get('Location');

    expect($destino)->toBe(origenPublicoEsperado().'/admin/login')
        ->and($destino)->not->toContain('8443')
        ->and($destino)->not->toContain('prefijo-prueba');
});

it('el enlace del correo de recuperación sale de APP_URL aunque la petición traiga X-Forwarded-Host', function () {
    // El flujo real: la pantalla del panel arma la URL firmada DENTRO de la
    // petición (SolicitarRecuperacion) y la notificación la lleva puesta.
    Notification::fake();

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $usuario = User::factory()->create(['email' => 'funcionaria@graneros.test']);
    $usuario->assignRole($rol);

    $componente = Livewire::test(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'funcionaria@graneros.test'])
        ->instance();

    instalarPeticionHostilDesdeElProxy();

    $componente->request();

    Notification::assertSentTo(
        $usuario,
        RestablecerContrasenaNotification::class,
        function (RestablecerContrasenaNotification $notificacion): bool {
            expect($notificacion->url)
                ->toStartWith(origenPublicoEsperado().'/admin/password-reset/reset?')
                ->toContain('signature=')
                ->not->toContain('evil.test')
                ->not->toContain('8443')
                ->not->toContain('prefijo-prueba');

            return true;
        },
    );
});

it('X-Forwarded-For y X-Forwarded-Proto del proxy siguen valiendo: IP del visitante y https', function () {
    // De la IP dependen los límites de intentos; del esquema, las cookies
    // seguras y las URL firmadas.
    Route::get('/__origen-de-la-peticion', fn (Request $peticion): string => $peticion->ip().'|'.$peticion->getScheme());

    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN])
        ->withHeaders(['X-Forwarded-For' => '203.0.113.7'] + cabecerasDelVisitanteHostil())
        ->get('/__origen-de-la-peticion');

    expect($respuesta->getContent())->toBe('203.0.113.7|https');
});

it('quien no es el proxy de confianza no declara ni IP ni esquema', function () {
    Route::get('/__origen-de-la-peticion', fn (Request $peticion): string => $peticion->ip().'|'.$peticion->getScheme());

    $respuesta = $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.20'])
        ->withHeaders(['X-Forwarded-For' => '203.0.113.7'] + cabecerasDelVisitanteHostil())
        ->get('/__origen-de-la-peticion');

    expect($respuesta->getContent())->toBe('198.51.100.20|'.parse_url((string) config('app.url'), PHP_URL_SCHEME));
});

it('una descarga firmada generada y validada bajo https, detrás del proxy, sigue siendo válida', function () {
    Storage::fake('almacen');

    $aplicacion = Aplicacion::factory()->create(['paquete' => 'cl.graneros.seguridad.terreno']);
    $version = VersionDeAplicacion::factory()->estable()->create([
        'aplicacion_id' => $aplicacion->id, 'version_code' => 10100, 'version_name' => '1.1.0', 'ruta' => 'apk/t/10100.apk',
    ]);
    Storage::disk('almacen')->put('apk/t/10100.apk', 'binario-estable');

    // Se firma dentro de una petición que llega por el proxy, igual que en
    // InstalarController y UltimaVersionController.
    Route::get('/__firmar-descarga', fn (): string => URL::temporarySignedRoute(
        'catalogo.descarga',
        now()->addMinutes(10),
        ['version' => $version->id],
    ));

    $firmada = (string) $this->withServerVariables(['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN])
        ->withHeaders(cabecerasDelVisitanteHostil())
        ->get('/__firmar-descarga')
        ->getContent();

    expect($firmada)
        ->toStartWith(origenPublicoEsperado().'/catalogo/v1/descargas/'.$version->id.'?')
        ->toContain('signature=');

    // Así le llega a la aplicación: http desde el proxy, con el esquema real en
    // la cabecera. Las cabeceras hostiles no invalidan la firma.
    $comoLlegaALaApp = (string) preg_replace('#^https://#', 'http://', $firmada);

    $descarga = $this->withServerVariables(['REMOTE_ADDR' => PROXY_DE_PRUEBA_DEL_ORIGEN])
        ->withHeaders(cabecerasDelVisitanteHostil())
        ->get($comoLlegaALaApp)
        ->assertOk();

    expect($descarga->streamedContent())->toBe('binario-estable');

    // Y la firma sigue atada al esquema: la misma URL por http, sin el proxy
    // que declare https, no entrega nada.
    $this->flushHeaders()
        ->withServerVariables(['REMOTE_ADDR' => '198.51.100.20'])
        ->get($comoLlegaALaApp)
        ->assertForbidden();
});

it('en producción las URL salen de APP_URL aunque el Host de la petición sea otro', function () {
    $this->app->detectEnvironment(fn (): string => 'production');
    config()->set('app.url', 'https://dispositivos.ejemplo.test/');

    OrigenDeLasUrl::fijar();

    Route::get('/__redirige', fn () => redirect('/destino'));

    $respuesta = $this->get('http://otro-host.test/__redirige');

    expect($respuesta->headers->get('Location'))->toBe('https://dispositivos.ejemplo.test/destino');
});

it('en producción no arranca si APP_URL no es un origen https', function (string $valor) {
    $this->app->detectEnvironment(fn (): string => 'production');
    config()->set('app.url', $valor);

    expect(fn () => OrigenDeLasUrl::fijar())->toThrow(RuntimeException::class, 'APP_URL');
})->with([
    'vacía' => [''],
    'sin esquema' => ['dispositivos.ejemplo.test'],
    'por http' => ['http://dispositivos.ejemplo.test'],
    'con ruta' => ['https://dispositivos.ejemplo.test/sub'],
    'con consulta' => ['https://dispositivos.ejemplo.test?x=1'],
]);

it('fuera de producción no se fuerza el origen: local y los demás tests siguen igual', function () {
    config()->set('app.url', 'https://dispositivos.ejemplo.test');

    OrigenDeLasUrl::fijar();

    Route::get('/__redirige', fn () => redirect('/destino'));

    $respuesta = $this->get('http://otro-host.test/__redirige');

    expect($respuesta->headers->get('Location'))->toBe('http://otro-host.test/destino');
});

it('fijar el origen está enganchado al arranque, justo después de declarar los proxies', function () {
    $proveedor = (string) file_get_contents(app_path('Providers/AppServiceProvider.php'));

    expect($proveedor)->toMatch(
        '/TrustProxies::at\(config\(\'proxies\.confiables\'\)\);\s+(\/\/[^\n]*\s+)*OrigenDeLasUrl::fijar\(\);/'
    );
});
```

**`tests/Feature/RutasPublicasTest.php`** — reemplazar el segundo `it(...)` (líneas 62-93) por:

```php
it('el bloque de Caddy del despliegue publica todo el sitio, con la IP real del visitante, el host propio y sin parchar la cookie', function () {
    $readme = (string) file_get_contents(base_path('README-despliegue.md'));

    preg_match('/```caddy\n\s*dispositivos\.municipalidadgraneros\.cl \{.*?\n\s*```/s', $readme, $coincidencia);
    expect($coincidencia)->not->toBeEmpty('falta el bloque de Caddy de dispositivos en el runbook');

    $bloque = $coincidencia[0];

    // Desde 2026-11-16 el panel es público: el bloque no filtra por red. Si
    // alguien vuelve a poner un matcher de VPN acá, quien inscribe teléfonos
    // sin VPN se queda fuera y este test lo avisa.
    expect($bloque)
        ->not->toContain('remote_ip')
        ->not->toContain('respond 404')
        ->not->toContain('@publico');

    // Lo que sostiene la seguridad del panel en el borde: la IP real del
    // visitante tras Cloudflare (límite de intentos del login) y el código de
    // inscripción fuera del log de acceso.
    expect($bloque)
        ->toContain('header_up X-Forwarded-For {client_ip}')
        ->toContain('delete c');

    // El host, el puerto y el prefijo no los declara el visitante (2026-11-17):
    // como Cloudflare es proxy de confianza para Caddy, Caddy conservaba el
    // «X-Forwarded-Host» que mandara cualquiera y Laravel armaba con él el
    // enlace del correo de recuperación. La aplicación ya no lee esas cabeceras
    // (OrigenDeLasUrlTest), pero el borde tampoco las deja pasar.
    expect($bloque)
        ->toContain('header_up X-Forwarded-Host {host}')
        ->toContain('header_up -X-Forwarded-Port')
        ->toContain('header_up -X-Forwarded-Prefix');

    // La cookie de sesión con «Secure» la pone la APLICACIÓN
    // (SESSION_SECURE_COOKIE=true en el .env de producción), no Caddy. La línea
    // `header_down Set-Cookie … Secure` fue un parche mientras el secreto estaba
    // mal y se quitó del VPS el 2026-11-16: reponerla tapa un .env mal
    // configurado en vez de mostrarlo.
    expect($bloque)
        ->not->toContain('header_down')
        ->not->toContain('Set-Cookie');
});
```

Rojo esperado (anotar la causa real en el informe): en `OrigenDeLasUrlTest`, «desde el proxy…» redirige a
`https://evil.test/admin/login`; «Port y Prefix» da `…:8443/prefijo-prueba/admin/login`; el del correo trae
`https://evil.test:8443/prefijo-prueba/…`; el de la descarga no empieza por el origen esperado; los que nombran
`OrigenDeLasUrl` fallan por clase inexistente. «X-Forwarded-For y Proto siguen valiendo» y «quien no es el proxy…»
pasan ya en rojo: son la regresión que el cambio no puede romper. En `RutasPublicasTest`, falla el caso del bloque de Caddy.

### 1.b Cambio literal

**Archivo nuevo `app/Support/Seguridad/OrigenDeLasUrl.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

use Illuminate\Http\Middleware\TrustProxies;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\URL;
use RuntimeException;

/**
 * De dónde sale el origen (esquema, host, puerto y prefijo) de las URL que arma
 * la aplicación.
 *
 * Confirmado en producción el 2026-11-17: el dominio pasa por Cloudflare → Caddy
 * → la aplicación, Caddy conservaba el «X-Forwarded-Host» del visitante y
 * Laravel —que confiaba en todas las cabeceras «X-Forwarded-*» del proxy— armaba
 * con él redirecciones y el enlace firmado del correo de recuperación: el
 * testigo de restablecimiento salía hacia el host que eligiera un atacante.
 * Caddy ya sobreescribe esa cabecera; esto es la defensa en la aplicación, para
 * no depender solo del servidor.
 *
 * - Del proxy solo se aceptan la IP del visitante («X-Forwarded-For»: límites de
 *   intentos, registro de accesos) y el esquema («X-Forwarded-Proto»: cookies
 *   seguras, URL firmadas). Host, puerto y prefijo no los declara nadie.
 * - En producción el origen es el que el municipio publicó (APP_URL), no el
 *   «Host» de la petición. APP_URL tiene que ser exactamente el origen público:
 *   las URL firmadas (descarga de APK, restablecer contraseña, subidas de
 *   Livewire) se validan contra el host con que llega la petición.
 *
 * Fuera de producción no se fuerza nada: en local y en los tests las URL siguen
 * al host de la petición.
 */
final class OrigenDeLasUrl
{
    /** Lo único que se le cree al proxy de confianza. */
    public const int CABECERAS_DEL_PROXY = Request::HEADER_X_FORWARDED_FOR | Request::HEADER_X_FORWARDED_PROTO;

    public static function fijar(): void
    {
        TrustProxies::withHeaders(self::CABECERAS_DEL_PROXY);

        if (! app()->environment('production')) {
            return;
        }

        $origen = rtrim((string) config('app.url'), '/');

        if (preg_match('#^https://[^/\s?\#]+$#', $origen) !== 1) {
            throw new RuntimeException(
                'APP_URL tiene que ser el origen público del sistema, por https y sin ruta '
                .'(por ejemplo https://dispositivos.municipalidadgraneros.cl): de ahí salen las URL de los correos y de las descargas.',
            );
        }

        URL::forceRootUrl($origen);

        // Detrás del Caddy todo es TLS: sin esto, una petición sin
        // «X-Forwarded-Proto» generaría enlaces http (contenido mixto).
        URL::forceScheme('https');
    }
}
```

**`app/Providers/AppServiceProvider.php`:**

- Agregar `use App\Support\Seguridad\OrigenDeLasUrl;` en orden alfabético (después de
  `use App\Services\PersonaResolver\LocalPersonaResolver;`, antes de `use App\Support\Sitio\Sitemap;`).
- Línea 231, dejar la línea existente tal cual y agregar inmediatamente debajo:

```php
        TrustProxies::at(config('proxies.confiables'));

        // Del proxy solo se aceptan la IP y el esquema, y en producción el origen
        // de las URL es APP_URL: ni «X-Forwarded-Host/Port/Prefix» ni el «Host»
        // de la petición deciden a dónde apunta un enlace (OrigenDeLasUrl).
        OrigenDeLasUrl::fijar();
```

- Líneas 283-286: borrar el bloque (comentario + `if ($this->app->environment('production')) { URL::forceScheme('https'); }`);
  lo hace `OrigenDeLasUrl::fijar()`. Si `URL` queda sin otro uso en el archivo, quitar su `use` (Pint/PHPStan lo dirán).
  No tocar nada más del proveedor.

**`README-despliegue.md`** — en el bloque de Caddy (líneas 317-319), dejar:

```caddy
       reverse_proxy 127.0.0.1:8090 {
           header_up X-Forwarded-For {client_ip}
           header_up X-Forwarded-Host {host}
           header_up -X-Forwarded-Port
           header_up -X-Forwarded-Prefix
       }
```

y, en la lista «Cada línea del bloque sostiene algo de eso» (después del ítem de `X-Forwarded-For`, línea 354), agregar:

```markdown
   - `header_up X-Forwarded-Host {host}`: el host no lo declara el visitante. Como Cloudflare es
     proxy de confianza para Caddy, Caddy conservaba el `X-Forwarded-Host` que mandara cualquiera,
     y Laravel armaba con él redirecciones y el enlace firmado del correo de recuperación de
     contraseña (el testigo salía hacia el host del atacante). Confirmado y corregido en el VPS el
     2026-11-17, en todos los sitios.
   - `header_up -X-Forwarded-Port` y `header_up -X-Forwarded-Prefix`: Caddy no las escribe, así
     que pasaban tal cual las mandara el visitante y alteraban el puerto y la ruta de las URL
     (medido el 2026-11-17: `Location: …:8443/prefijo-prueba/admin/login`). **Pendiente de aplicar
     en el VPS** junto con el próximo cambio de Caddy; mientras tanto lo cierra la aplicación.

   La aplicación no depende de estas líneas: del proxy solo acepta `X-Forwarded-For` y
   `X-Forwarded-Proto`, y en producción arma toda URL desde `APP_URL`
   (`App\Support\Seguridad\OrigenDeLasUrl`, `OrigenDeLasUrlTest`). Por eso `APP_URL` tiene que ser
   exactamente `https://dispositivos.municipalidadgraneros.cl`: con otro valor la aplicación no
   arranca (si no es un origen https) o las URL firmadas —descarga de APK, restablecer
   contraseña— responden 403 (si es otro host).
```

**`.ai/rules/proxies-y-limites-por-ip.md`** — agregar al final una sección:

```markdown
## Del proxy solo la IP y el esquema; el origen sale de APP_URL

`App\Support\Seguridad\OrigenDeLasUrl::fijar()` va inmediatamente después de `TrustProxies::at(...)`.
Acota las cabeceras de confianza a `X-Forwarded-For | X-Forwarded-Proto` y, en producción, fija el
origen de las URL con `URL::forceRootUrl(config('app.url'))`. Sin eso, `X-Forwarded-Host`, `-Port` y
`-Prefix` —que escribe el visitante si el proxy no los pisa— deciden a dónde apuntan redirecciones,
enlaces de correo y URL firmadas (incidente 2026-11-17). No ampliar la máscara ni quitar la llamada:
lo vigila `tests/Feature/OrigenDeLasUrlTest.php`.
```

### 1.c Verificación

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Con los tests escritos y sin el cambio:

```bash
bash "$S/verificar.sh" host-fijo 1 --rojo 'tools/dev/test-aislado.sh host-fijo tests/Feature/OrigenDeLasUrlTest.php'
bash "$S/verificar.sh" host-fijo 1 --rojo 'tools/dev/test-aislado.sh host-fijo tests/Feature/RutasPublicasTest.php'
```

Con el cambio aplicado:

```bash
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo tests/Feature/OrigenDeLasUrlTest.php'
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo tests/Feature/RutasPublicasTest.php'
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo tests/Feature/Catalogo'
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo tests/Feature/Sitio'
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo --filter "CorreoRestablecerContrasena|CorreosDeCuenta|TopePorCuentaEnRecuperacion|HigieneDeDespliegue|CandadosDelEcosistema|CookieSeguraEnProduccion|LimiteDeIntentosDelPanel|VidaDeSesion|UnaSolaPuertaDeAcceso"'
bash "$S/verificar.sh" host-fijo 1 'tools/dev/test-aislado.sh host-fijo --pint'
```

`final`:

```bash
bash "$S/verificar.sh" host-fijo final 'tools/dev/test-aislado.sh host-fijo'
bash "$S/verificar.sh" host-fijo final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" host-fijo final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" host-fijo final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

### Criterios de aceptación

1. `tests/Feature/OrigenDeLasUrlTest.php` existe con los casos de arriba, sin debilitar ninguna aserción, y pasa; el
   rojo previo quedó registrado en `verificacion.txt` con la causa esperada (redirección a `evil.test`, no un error de sintaxis).
2. Desde un proxy de confianza, `X-Forwarded-Host`, `X-Forwarded-Port` y `X-Forwarded-Prefix` no cambian ninguna URL
   generada; `X-Forwarded-For` y `X-Forwarded-Proto` siguen dando la IP del visitante y `https`.
3. El enlace del correo de recuperación, generado por el flujo real de `SolicitarRecuperacion`, empieza por el origen
   de `APP_URL`.
4. Una URL firmada de `catalogo.descarga` generada y validada bajo https detrás del proxy responde 200; por http sin
   proxy, 403.
5. En producción `URL::forceRootUrl()` queda fijado a `APP_URL` y un `APP_URL` que no sea un origen https impide
   arrancar con un mensaje que nombra `APP_URL`; fuera de producción no se fuerza nada.
6. `README-despliegue.md` trae las tres líneas nuevas de `header_up` con su explicación y `RutasPublicasTest` las exige.
7. La suite completa, Pint, PHPStan nivel 8 y los dos escáneres terminan en 0. Ningún test existente se modifica
   salvo `tests/Feature/RutasPublicasTest.php`.
8. No se corre `composer` ni se toca `composer.json`/`composer.lock`, `config/proxies.php`, `bootstrap/app.php`,
   workflows ni la skill del arquitecto.
9. Un commit local, en español, Conventional Commits, sin atribución a ninguna IA ni `Co-Authored-By`, con
   `git commit --only -- <rutas>`:
   `fix(seguridad): el origen de las URL sale de APP_URL y del proxy solo se aceptan IP y esquema`
   (cuerpo: el porqué —enlace de recuperación envenenable por `X-Forwarded-Host`, `Port`/`Prefix` aún reflejados en
   producción— y que el README y `RutasPublicasTest` documentan las líneas de Caddy).

## Fuera de alcance

- Aplicar `header_up -X-Forwarded-Port` / `-X-Forwarded-Prefix` en el Caddy del VPS (lo ejecuta César; el plan solo lo documenta).
- Verificar o cambiar `APP_URL` en `secretos-graneros` (prerrequisito del merge a `main`: tiene que ser exactamente
  `https://dispositivos.municipalidadgraneros.cl`; con otro valor el contenedor nuevo no arranca o las URL firmadas dan 403).
- `$middleware->trustHosts()`: rechazaría con 400 el healthcheck del contenedor y las pruebas por `127.0.0.1:8090`
  del runbook; con las cabeceras acotadas y el origen fijado no agrega nada acá.
- Acotar `TRUSTED_PROXIES` (hoy rangos privados por omisión) y portar `ProxiesDeConfianza` de ferias-api/scaffold.
- Los demás sistemas municipales y el paquete `laravel-muni-shared` (plan aparte).
- Push, PR, merge y despliegue.

PLAN_LISTO
