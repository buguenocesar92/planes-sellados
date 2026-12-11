## Diagnóstico

**Puertas de solicitud en ESTE repo: una sola.** La recuperación vive únicamente en el panel Filament: `app/Providers/Filament/AdminPanelProvider.php:69` llama `->passwordReset()` sin argumentos, así que la página de solicitud es la de fábrica `Filament\Auth\Pages\PasswordReset\RequestPasswordReset` (vendor). No existe `password.email` ni ninguna ruta propia: `routes/web.php:50-56` solo declara `/logout`, `routes/sitio.php` y `routes/api.php` no tocan auth, y `tests/Feature/UnaSolaPuertaDeAccesoTest.php:291-297` vigila que `password.request/email/reset/update` NO existan. La vía Laravel (`User::sendPasswordResetNotification`, `app/Models/User.php:55-58`) solo corre si alguien llama al broker sin callback, cosa que ninguna ruta hace. Por tanto el requisito "las dos puertas suman al mismo contador" no aplica; se deja el contador en una función estática reutilizable por si un sistema derivado abre otra puerta.

**Qué frena hoy (vendor `filament/filament/src/Auth/Pages/PasswordReset/RequestPasswordReset.php:56-104`):**
- `request()` llama `$this->rateLimit(2)` (línea 59): 2 solicitudes por 60 s **por IP** (`vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php:27`: llave `sha1(componente|método|request()->ip())`). Desde N IPs son 2N solicitudes/minuto contra la misma cuenta.
- El broker (`vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:94-96`) devuelve `RESET_THROTTLED` si hay un token creado hace menos de `auth.passwords.users.throttle` = 60 s (`vendor/laravel/framework/config/auth.php:98`; el repo no versiona `config/auth.php`). No hay tope diario ni por hora: 60 correos/hora por cuenta.
- **Fuga de información hoy:** si `$status !== RESET_LINK_SENT` (línea 95) sale `getFailureNotification($status)` como toast `danger` con `__($status)`: para `INVALID_USER` el título es «No encontramos ningún usuario con ese correo electrónico.» (`lang/es/passwords.php:8`) y para `RESET_THROTTLED` «Por favor espere antes de reintentar.» (`lang/es/passwords.php:6`). Revela qué cuentas existen y cuándo están frenadas. La respuesta aceptada es `getSentNotification` (líneas 133-139): título `__('passwords.sent')` (`lang/es/passwords.php:5`), cuerpo `filament-panels::...notifications.sent.body` (`vendor/filament/filament/resources/lang/es/auth/pages/password-reset/request-password-reset.php:36`), estado `success`, y además `$this->form->fill()` (línea 103) solo en el caso aceptado.
- El callback de envío (líneas 70-92) construye `ResetPasswordNotification` por el contenedor, que `AppServiceProvider.php:87-94` reemplaza por `App\Notifications\Auth\RestablecerContrasenaNotification`, y omite el envío si `!canAccessPanel()`.

**Llave canónica existente:** `App\Filament\Pages\Auth\Ingresar::llaveDeCuenta(mixed $correo): string` (`app/Filament/Pages/Auth/Ingresar.php:256-278`) busca la cuenta con el proveedor del guard, calcula `HuellaDeCuenta::paraLimitador()` sobre el correo GUARDADO (o sobre el texto si no hay cuenta), y devuelve `'acceso-panel:cuenta:'.$huella` o la llave fija `'acceso-panel:cuenta:sin-correo'`. El prefijo está incrustado: hace falta parametrizarlo para reutilizarla con `recuperacion:`. (El spec `/tmp/.../spec-llave-canonica.md` quedó fuera del alcance de lectura de esta sesión; se usa la función tal como está en el repo.) `Ingresar::rateLimit()` vacío (`Ingresar.php:152-155`) solo afecta a `Ingresar`, no a la página nueva.

**Firma real para subclasear:** `vendor/filament/filament/src/Panel/Concerns/HasAuth.php:223`:
`public function passwordReset(string | Closure | array | null $requestAction = RequestPasswordReset::class, string | Closure | array | null $resetAction = ResetPassword::class): static`.

**Seguridad de añadir una página en `app/Filament/Pages/Auth/`:** `discoverPages` (`AdminPanelProvider.php:157`) registra solo subclases de `Filament\Pages\Page` (`vendor/filament/filament/src/Panel/Concerns/HasComponents.php:11`); `RequestPasswordReset extends SimplePage extends BasePage` (`vendor/.../Pages/SimplePage.php:5`), igual que `Login`. Por eso `Ingresar` ya vive ahí sin romper `ArquitecturaDelPanelTest` ni `ConvencionPermisosPanelTest`.

**Infraestructura de pruebas relevante:**
- `phpunit.xml:28-39`: `CACHE_STORE=array`, `SESSION_DRIVER=array`, `SEGURIDAD_LIMITAR_INTENTOS=false`. El tope nuevo NO leerá `seguridad.limitar_intentos` (así los tests no dependen de un limitador apagado y el freno de Filament por IP tampoco lo lee).
- Patrón para simular IPs distintas con Livewire: `tests/Feature/LimiteDeIntentosDelPanelTest.php:73-88` (tomar `->instance()` y llamar al método en proceso tras `request()->server->set('REMOTE_ADDR', …)`).
- Las notificaciones de Filament van al `NotificationMailbox` (scoped, `vendor/filament/notifications/src/NotificationsServiceProvider.php:34`); `Notification::send()` hace `push()` y se leen con `flush()` + `pull()` (`vendor/filament/notifications/src/NotificationMailbox.php:22-104`), que es lo que usa `Notification::assertNotified` (`vendor/filament/notifications/src/Notification.php:253-259`).
- El broker y el `RateLimiter` usan `Carbon::now()`, así que `travel()` sirve para saltar el minuto del broker y la hora del tope.
- `tests/Feature/CorreoRestablecerContrasenaTest.php:6,63` prueba la página de vendor directamente; debe pasar a la subclase para seguir probando lo que el panel sirve.

**Tope del repo que no se toca:** `rateLimit(2)` por IP (se mantiene). Validación del campo (`->email()->required()`, vendor líneas 151-156): un correo no utilizable sigue dando error de formulario, como hoy.

---

## Tarea 1: `Ingresar::llaveDeCuenta` admite un prefijo propio

**Archivos a modificar**
- `app/Filament/Pages/Auth/Ingresar.php`
- `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`

**Qué cambiar en `Ingresar.php`**

Firma nueva (línea 256), con el prefijo actual como valor por omisión para que ningún llamador ni test existente cambie:

```php
public static function llaveDeCuenta(mixed $correo, string $prefijo = 'acceso-panel:cuenta:'): string
```

Cuerpo: reemplazar las TRES apariciones literales de `'acceso-panel:cuenta:'` dentro del método (líneas 259, 274 y 276) por `$prefijo`:

```php
        if (! is_string($correo) || ! mb_check_encoding($correo, 'UTF-8')) {
            return $prefijo.'sin-correo';
        }

        try {
            $huella = HuellaDeCuenta::paraLimitador($correo);

            /** @phpstan-ignore method.notFound (el mismo proveedor que usa «Login::authenticate()») */
            $usuario = Filament::auth()->getProvider()->retrieveByCredentials(['email' => $correo]);

            if ($usuario instanceof Model) {
                $huella = HuellaDeCuenta::paraLimitador((string) $usuario->getAttribute('email'));
            }

            return $prefijo.$huella;
        } catch (InvalidArgumentException) {
            return $prefijo.'sin-correo';
        }
```

Añadir al docblock del método (después de "Es la ÚNICA función que arma esta llave…", línea 249-250) este párrafo:

```
     * El prefijo es un parámetro para que otro limitador que dependa del correo
     * (la recuperación de contraseña usa «recuperacion:») comparta la MISMA
     * huella canónica sin repetir la búsqueda de la cuenta, y sin compartir el
     * contador: dos prefijos son dos cupos.
```

**Test (añadir al final de `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`, completo):**

```php
it('el prefijo es un parámetro: otro limitador obtiene la misma huella con su propio prefijo', function () {
    User::factory()->create(['email' => 'ana@ejemplo.invalid']);

    $huella = HuellaDeCuenta::paraLimitador('ana@ejemplo.invalid');

    expect(Ingresar::llaveDeCuenta('ANA@ejemplo.invalid', 'recuperacion:'))->toBe('recuperacion:'.$huella)
        ->and(Ingresar::llaveDeCuenta('ANA@ejemplo.invalid'))->toBe('acceso-panel:cuenta:'.$huella)
        ->and(Ingresar::llaveDeCuenta('nadie@ejemplo.invalid', 'recuperacion:'))
        ->toBe('recuperacion:'.HuellaDeCuenta::paraLimitador('nadie@ejemplo.invalid'));
});

it('sin un correo de texto la llave fija lleva el prefijo que se pidió', function (mixed $correo) {
    config(['app.key' => '']);

    expect(Ingresar::llaveDeCuenta($correo, 'recuperacion:'))->toBe('recuperacion:sin-correo');
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'solo espacios' => ['   '],
    'arreglo' => [['no', 'es', 'texto']],
    'UTF-8 inválido' => ["\xFF\xFEana@ejemplo.cl"],
]);
```

**Verificación** (con la MariaDB desechable de la Tarea 4 ya levantada; ver allí las variables de entorno exactas):

```
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php
```
Rojo primero: `ArgumentCountError`/`TypeError` en los dos tests nuevos ("Too few arguments" no aplica; el error esperado es que `llaveDeCuenta()` ignora el segundo argumento y devuelve `acceso-panel:cuenta:…` ≠ `recuperacion:…`). Verde después: `Tests: 20 passed` (los 14 datasets + casos existentes; el número exacto que imprima Pest debe ser todo "passed", 0 failed).

**Criterios de aceptación**
- `Ingresar::llaveDeCuenta('x@y.z')` devuelve exactamente lo mismo que antes del cambio (los tests previos del archivo siguen verdes sin tocarlos).
- `Ingresar::llaveDeCuenta($c, 'recuperacion:')` devuelve `recuperacion:<hex64>` o `recuperacion:sin-correo`.
- Ninguna otra clase cambia en esta tarea.

---

## Tarea 2: página `SolicitarRecuperacion` con tope de 3 por hora por cuenta y respuesta neutra

**Archivos a crear**
- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

**Archivos a modificar**
- `app/Providers/Filament/AdminPanelProvider.php`
- `tests/Feature/CorreoRestablecerContrasenaTest.php`

**Contrato de la página**
- Hereda de `Filament\Auth\Pages\PasswordReset\RequestPasswordReset`.
- Constantes públicas: `PREFIJO = 'recuperacion:'`, `SOLICITUDES_POR_HORA = 3`, `VENTANA_EN_SEGUNDOS = 3600`. No se leen de `config/seguridad.php` ni de `.env` (`EnvExampleCompletoTest` exigiría nombrar variables nuevas; fuera de alcance).
- `public static function llaveDeCuenta(mixed $correo): string` → `Ingresar::llaveDeCuenta($correo, self::PREFIJO)`.
- `public function request(): void` reescribe el método del vendor con estas reglas, en este orden:
  1. `$this->rateLimit(2)` igual que el vendor (freno por IP intacto, con su notificación `danger` de «Demasiadas solicitudes»).
  2. `$data = $this->form->getState()` (validación del campo como hoy).
  3. `$llave = static::llaveDeCuenta($data['email'] ?? null)`.
  4. Si `! RateLimiter::tooManyAttempts($llave, 3)`: llamar al broker con el callback del vendor, pero **contando con `RateLimiter::hit($llave, 3600)` solo cuando se va a enviar de verdad** (después del filtro `canAccessPanel`, antes de `notify`). Así una solicitud frenada por el broker (RESET_THROTTLED) o una cuenta inexistente no gastan cupo: el contador cuenta correos enviados.
  5. **Siempre**, sea cual sea el estado del broker o si se saltó el paso 4: `$this->getSentNotification(Password::RESET_LINK_SENT)?->send()` y `$this->form->fill()`. Nunca se llama a `getFailureNotification`.

**Implementación completa de `app/Filament/Pages/Auth/SolicitarRecuperacion.php`** (es más corta que describirla; copiar tal cual):

```php
<?php

declare(strict_types=1);

namespace App\Filament\Pages\Auth;

use App\Models\User;
use DanHarrin\LivewireRateLimiting\Exceptions\TooManyRequestsException;
use Filament\Auth\Notifications\ResetPassword as ResetPasswordNotification;
use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;
use Filament\Facades\Filament;
use Illuminate\Auth\Events\PasswordResetLinkSent;
use Illuminate\Contracts\Auth\CanResetPassword;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\RateLimiter;
use SensitiveParameter;

/**
 * La pantalla «¿Olvidaste tu contraseña?» del panel, con un tope POR CUENTA.
 *
 * La de fábrica frena solo por dirección de origen (dos por minuto) y el
 * broker de Laravel solo separa 60 s entre dos envíos: desde muchas
 * direcciones se podía pedir el correo de una misma casilla decenas de veces
 * por hora (bombardeo de correos). Acá salen como máximo tres correos por
 * hora por cuenta, contados por la huella del correo canónico de la cuenta
 * («Ingresar::llaveDeCuenta» con prefijo propio): ni el correo ni su SHA-1
 * quedan en la caché.
 *
 * La respuesta es SIEMPRE la de una solicitud aceptada —mismo aviso, mismo
 * estado, formulario vaciado— aunque el tope esté superado, la cuenta no
 * exista o el broker la haya frenado: la de fábrica decía «No encontramos
 * ningún usuario…» y «Por favor espere…», que delatan qué cuentas existen y
 * cuándo están frenadas. El freno por origen de Filament se mantiene tal cual.
 *
 * El cupo se gasta solo cuando se envía un correo de verdad: una solicitud que
 * el broker frena por sus 60 s, o contra una cuenta inexistente o sin acceso
 * al panel, no cuenta. No depende de «seguridad.limitar_intentos»: igual que
 * el freno por origen, rige también en local y en la batería de pruebas.
 */
class SolicitarRecuperacion extends RequestPasswordReset
{
    public const PREFIJO = 'recuperacion:';

    public const SOLICITUDES_POR_HORA = 3;

    public const VENTANA_EN_SEGUNDOS = 3600;

    public function request(): void
    {
        try {
            $this->rateLimit(2);
        } catch (TooManyRequestsException $excepcion) {
            $this->getRateLimitedNotification($excepcion)?->send();

            return;
        }

        $data = $this->form->getState();
        $llave = static::llaveDeCuenta($data['email'] ?? null);

        if (! RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
            Password::broker(Filament::getAuthPasswordBroker())->sendResetLink(
                $this->getCredentialsFromFormData($data),
                function (CanResetPassword $user, #[SensitiveParameter] string $token) use ($llave): void {
                    $panel = Filament::getCurrentOrDefaultPanel();

                    if (! $user instanceof User || $panel === null || ! $user->canAccessPanel($panel)) {
                        return;
                    }

                    // Se cuenta ANTES de enviar: si el envío falla, el cupo
                    // igual se gasta (falla cerrado).
                    RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS);

                    $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
                    $notificacion->url = Filament::getResetPasswordUrl($token, $user);

                    $user->notify($notificacion);

                    event(new PasswordResetLinkSent($user));
                },
            );
        }

        // La misma respuesta en todos los caminos: aceptada, tope superado,
        // cuenta inexistente o frenada por el broker.
        $this->getSentNotification(Password::RESET_LINK_SENT)?->send();

        $this->form->fill();
    }

    /**
     * La llave del cupo por cuenta: la huella canónica que arma «Ingresar»,
     * con prefijo propio para no compartir contador con el ingreso.
     */
    public static function llaveDeCuenta(mixed $correo): string
    {
        return Ingresar::llaveDeCuenta($correo, self::PREFIJO);
    }
}
```

**Cambio en `app/Providers/Filament/AdminPanelProvider.php`**
- Añadir `use App\Filament\Pages\Auth\SolicitarRecuperacion;` junto al `use App\Filament\Pages\Auth\Ingresar;` (línea 6).
- Línea 69: `->passwordReset()` → `->passwordReset(requestAction: SolicitarRecuperacion::class)`.
- Reemplazar el comentario de las líneas 59-65 ("Se usa la pantalla de Filament sin subclasear…") por:

```php
            // La pantalla de SOLICITUD es propia (SolicitarRecuperacion): tope de
            // tres correos por hora por cuenta y respuesta idéntica en todos los
            // casos, para no delatar qué cuentas existen. La de RESTABLECER sigue
            // siendo la de Filament: solo valida `Password::defaults()`, que
            // AppServiceProvider configura. Si un sistema añade una regla del
            // municipio va en una subclase de ResetPassword pasada como
            // `resetAction:`, como en web-graneros.
```

**Cambio en `tests/Feature/CorreoRestablecerContrasenaTest.php`**
- Línea 6: `use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;` → `use App\Filament\Pages\Auth\SolicitarRecuperacion;`.
- Línea 63: `Livewire::test(RequestPasswordReset::class)` → `Livewire::test(SolicitarRecuperacion::class)`.
- Nada más cambia en ese archivo.

**Test nuevo `tests/Feature/TopeDeRecuperacionPorCuentaTest.php` (completo):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Filament\Facades\Filament;
use Filament\Notifications\NotificationMailbox;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * Cuántos correos de recuperación puede provocar una misma cuenta.
 *
 * La pantalla de fábrica frena por dirección de origen (dos por minuto) y el
 * broker de Laravel separa 60 s entre envíos: desde muchas direcciones se
 * podía bombardear una casilla. Acá se cuenta por CUENTA —por la huella del
 * correo canónico, sin el correo en la caché— y la respuesta es siempre la de
 * una solicitud aceptada, exista la cuenta o no, esté frenada o no.
 *
 * El reloj va congelado y se avanza a mano: el broker rechaza en silencio una
 * segunda solicitud dentro de 60 s, y el tope de esta prueba es por hora.
 * No se apaga ningún limitador: el tope no depende de «seguridad.limitar_intentos».
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Notification::fake();

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);

    $this->travelTo(Carbon::parse('2026-10-30 10:00:00'));
});

/**
 * Una solicitud de recuperación desde una dirección de origen concreta.
 *
 * Igual que en LimiteDeIntentosDelPanelTest: cada acción de Livewire en la
 * prueba viaja con su propio REMOTE_ADDR, así que se toma la instancia ya
 * montada —con el formulario lleno— y se llama a «request()» en proceso, donde
 * sí vale la dirección simulada. Por omisión avanza 61 s antes de pedir, para
 * que el minuto del broker de Laravel no decida por nosotros.
 *
 * Devuelve lo que el panel respondió: título, cuerpo y estado de cada aviso
 * que dejó en el buzón de notificaciones de Filament.
 *
 * @return list<array{title: ?string, body: ?string, status: ?string}>
 */
function solicitarRecuperacionDesde(string $ip, string $correo, int $segundosDespues = 61): array
{
    if ($segundosDespues > 0) {
        test()->travel($segundosDespues)->seconds();
    }

    $componente = livewire(SolicitarRecuperacion::class)
        ->fillForm(['email' => $correo])
        ->instance();

    request()->server->set('REMOTE_ADDR', $ip);

    $componente->request();

    $buzon = app(NotificationMailbox::class);
    $buzon->flush();

    return array_values(array_map(
        fn (array $aviso): array => [
            'title' => $aviso['title'] ?? null,
            'body' => $aviso['body'] ?? null,
            'status' => $aviso['status'] ?? null,
        ],
        $buzon->pull(),
    ));
}

/**
 * La respuesta de una solicitud aceptada: un solo aviso, el de «enviado».
 *
 * @return list<array{title: string, body: string, status: string}>
 */
function respuestaAceptada(): array
{
    return [[
        'title' => __('passwords.sent'),
        'body' => __('filament-panels::auth/pages/password-reset/request-password-reset.notifications.sent.body'),
        'status' => 'success',
    ]];
}

it('el panel sirve la pantalla propia de solicitud', function () {
    expect(Filament::getPanel('admin')->getRequestPasswordResetRouteAction())->toBe(SolicitarRecuperacion::class);

    $this->get(route('filament.admin.auth.password-reset.request'))->assertOk();
});

it('cuatro solicitudes con variantes del correo desde direcciones distintas mandan exactamente tres correos y la cuarta responde igual', function () {
    $variantes = ['ana@ejemplo.invalid', 'Ana@Ejemplo.invalid', 'ANA@EJEMPLO.INVALID', 'ana@EJEMPLO.invalid'];

    $respuestas = [];

    foreach ($variantes as $i => $variante) {
        $respuestas[] = solicitarRecuperacionDesde("10.0.0.{$i}", $variante);
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    foreach ($respuestas as $i => $respuesta) {
        expect($respuesta)->toBe(respuestaAceptada(), "la solicitud {$i} no respondió como una aceptada");
    }

    expect($respuestas[3])->toBe($respuestas[0]);
});

it('la respuesta neutra no es ninguno de los mensajes que delatan estado', function () {
    $respuesta = solicitarRecuperacionDesde('10.0.9.1', 'ana@ejemplo.invalid');

    expect($respuesta)->toHaveCount(1)
        ->and($respuesta[0]['status'])->toBe('success')
        ->and($respuesta[0]['title'])->not->toBe(__('passwords.user'))
        ->and($respuesta[0]['title'])->not->toBe(__('passwords.throttled'));
});

it('una cuenta inexistente no recibe nada y responde exactamente igual que una real', function () {
    $real = solicitarRecuperacionDesde('10.0.1.1', 'ana@ejemplo.invalid');
    $inexistente = solicitarRecuperacionDesde('10.0.1.2', 'nadie@ejemplo.invalid');

    Notification::assertCount(1);

    expect($inexistente)->toBe($real)
        ->and($real)->toBe(respuestaAceptada());
});

it('dentro del minuto del broker no se envía, no se delata el estado y no se gasta cupo', function () {
    $primera = solicitarRecuperacionDesde('10.0.2.1', 'ana@ejemplo.invalid');
    // Mismo segundo: el broker devuelve RESET_THROTTLED por dentro.
    $segunda = solicitarRecuperacionDesde('10.0.2.2', 'ana@ejemplo.invalid', 0);

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($segunda)->toBe($primera)
        ->and($primera)->toBe(respuestaAceptada())
        ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(1);
});

it('tras vencer la hora vuelve a enviar', function () {
    foreach (range(1, 4) as $i) {
        solicitarRecuperacionDesde("10.0.3.{$i}", 'ana@ejemplo.invalid');
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $this->travel(1)->hours();

    $respuesta = solicitarRecuperacionDesde('10.0.3.5', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 4);

    expect($respuesta)->toBe(respuestaAceptada());
});

it('el freno por dirección de origen se mantiene', function () {
    solicitarRecuperacionDesde('10.0.5.1', 'ana@ejemplo.invalid');
    solicitarRecuperacionDesde('10.0.5.1', 'nadie@ejemplo.invalid', 0);
    $tercera = solicitarRecuperacionDesde('10.0.5.1', 'otra@ejemplo.invalid', 0);

    expect($tercera)->toHaveCount(1)
        ->and($tercera[0]['status'])->toBe('danger')
        ->and($tercera[0]['title'])->toBe(__('filament-panels::auth/pages/password-reset/request-password-reset.notifications.throttled.title', ['seconds' => 60, 'minutes' => 1]));

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);
});

it('ninguna llave de la caché contiene el correo', function () {
    solicitarRecuperacionDesde('10.0.4.1', 'ana@ejemplo.invalid');

    $llaves = array_keys(Cache::getStore()->all());

    expect($llaves)->not->toBeEmpty()
        ->and($llaves)->toContain(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'));

    foreach ($llaves as $llave) {
        expect(mb_strtolower($llave))->not->toContain('ana@')
            ->and(mb_strtolower($llave))->not->toContain('ejemplo')
            ->and($llave)->not->toContain(sha1('ana@ejemplo.invalid'));
    }
});

it('la llave lleva el prefijo propio y sale de la huella canónica de la cuenta', function () {
    expect(SolicitarRecuperacion::llaveDeCuenta('Ana@Ejemplo.invalid'))
        ->toBe('recuperacion:'.HuellaDeCuenta::paraLimitador('ana@ejemplo.invalid'))
        ->and(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'))
        ->toBe(Ingresar::llaveDeCuenta('ana@ejemplo.invalid', 'recuperacion:'))
        ->and(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'))
        ->not->toBe(Ingresar::llaveDeCuenta('ana@ejemplo.invalid'))
        ->and(SolicitarRecuperacion::llaveDeCuenta(null))->toBe('recuperacion:sin-correo');
});
```

Notas para quien implementa:
- `test()->travel(...)` y `$this->travel(...)` vienen de `Illuminate\Foundation\Testing\Concerns\InteractsWithTime`, disponibles en `Tests\TestCase`.
- `Notification::assertSentToTimes` y `Notification::assertCount` son métodos de `NotificationFake` de Laravel; `Cache::getStore()->all()` es público en `Illuminate\Cache\ArrayStore` (`vendor/laravel/framework/src/Illuminate/Cache/ArrayStore.php:61`).
- El test de «freno por origen» espera 60 s en el título porque el segundo y tercer intento van en el mismo segundo que el primer `hit` del limitador de Filament.
- No tocar `phpunit.xml` ni `config/seguridad.php` para que estos tests pasen.

**Verificación**

Rojo primero (antes de crear la clase y de tocar el provider):
```
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```
Salida esperada: todos los tests en `FAILED`/`ERROR` con `Class "App\Filament\Pages\Auth\SolicitarRecuperacion" not found`.

Verde después:
```
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php
```
Salida esperada: `Tests: N passed` con `0 failed` (los tests de variantes con caracteres ignorables de `UnaSolaPuertaDeAccesoTest`/`LlaveDeCuentaDelLimitadorTest` pueden salir `skipped`; eso es aceptable).

**Criterios de aceptación**
- `Filament::getPanel('admin')->getRequestPasswordResetRouteAction() === SolicitarRecuperacion::class`.
- Cuatro solicitudes a la misma cuenta en una hora, desde IPs distintas y con variantes de mayúsculas, producen exactamente 3 `RestablecerContrasenaNotification`.
- La cuarta, una cuenta inexistente y una solicitud dentro del minuto del broker devuelven el MISMO arreglo `[title, body, status]` que una aceptada; nunca se emite `passwords.user` ni `passwords.throttled`.
- Pasada una hora (con `travel`) vuelve a enviar.
- El tercer intento desde la misma IP en el mismo minuto sigue recibiendo el aviso `danger` de Filament y no envía.
- Ninguna llave del almacén de caché contiene `ana@`, `ejemplo` ni `sha1('ana@ejemplo.invalid')`; existe la llave `recuperacion:<hex64>`.
- `getFailureNotification` no se invoca desde `SolicitarRecuperacion::request()`.

---

## Tarea 3: nota en el CHANGELOG

**Archivo a modificar:** `CHANGELOG.md`

Insertar como PRIMER ítem de `### Seguridad` bajo `## Sin publicar` (antes de la línea 19, "**El correo del ingreso fallido…**"), con el mismo ancho de línea que los ítems vecinos:

```
- **Tope por cuenta en la solicitud de recuperación de contraseña** (`App\Filament\Pages\Auth\SolicitarRecuperacion`,
  registrada en `AdminPanelProvider` con `->passwordReset(requestAction: …)`). El panel frenaba solo por dirección de
  origen (dos por minuto) y el broker de Laravel solo separaba 60 s entre envíos: desde muchas direcciones se podía
  bombardear la casilla de una misma cuenta. Ahora salen como máximo tres correos por hora por cuenta, contados por la
  huella del correo canónico (`Ingresar::llaveDeCuenta`, que ahora admite un prefijo propio: `recuperacion:`), sin el
  correo ni su SHA-1 en la caché; el cupo se gasta solo cuando se envía un correo de verdad. Superado el tope, con una
  cuenta inexistente o dentro del minuto del broker, la respuesta es exactamente la misma que la de una solicitud
  aceptada: la pantalla de fábrica decía «No encontramos ningún usuario con ese correo electrónico» (delataba qué
  cuentas existen) y «Por favor espere antes de reintentar» (delataba el freno). El freno por dirección se mantiene y
  el tope no depende de `SEGURIDAD_LIMITAR_INTENTOS`.
```

**Verificación:** `git diff --stat CHANGELOG.md` muestra solo líneas añadidas (ninguna eliminada).

**Criterio de aceptación:** el ítem aparece bajo `## Sin publicar` → `### Seguridad`, en primer lugar, y no se modifica ningún ítem existente.

---

## Tarea 4: verificación completa, Pint, PHPStan y commits

**Precondiciones:** `vendor/` instalado en el checkout; `php` 8.4+ con `pdo_mysql` en el host (si no hay `php` en el host, anteponer a cada comando `docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/app -w /app <imagen>` con `imagen="$(docker inspect scaffold-laravel-filament-pwa-app-frankenphp --format '{{.Config.Image}}')"`, y pasar las variables con `-e`); NO debe existir `bootstrap/cache/config.php` (si existe, `php artisan config:clear`).

**Script exacto** (ejecutar desde la raíz del repo; `verificacion.txt` va al directorio de estado, fuera del repo, para no ensuciar `git status`):

```bash
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
VERIF=/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-recuperacion-2026-10-30/verificacion.txt
NOMBRE="mariadb-tope-recuperacion-$$"
PUERTO=$((20000 + $$ % 20000))
CLAVE_DB="$(openssl rand -hex 16)"   # nunca se imprime ni se escribe en verificacion.txt
trap 'docker stop "$NOMBRE" >/dev/null 2>&1 || true' EXIT

docker run -d --rm --name "$NOMBRE" -p "127.0.0.1:${PUERTO}:3306" \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
  -e MARIADB_PASSWORD="$CLAVE_DB" -e MARIADB_ROOT_PASSWORD="$CLAVE_DB" \
  mariadb:11 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci >/dev/null

# Espera por TCP y luego por el healthcheck de la imagen (hasta 90 s)
for i in $(seq 1 90); do (exec 3<>"/dev/tcp/127.0.0.1/${PUERTO}") 2>/dev/null && break; sleep 1; done
for i in $(seq 1 90); do docker exec "$NOMBRE" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break; sleep 1; done

export APP_ENV=testing APP_KEY="base64:$(head -c 32 /dev/urandom | base64)" \
  DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT="$PUERTO" DB_DATABASE=sistema_test \
  DB_USERNAME=sistema DB_PASSWORD="$CLAVE_DB" \
  CACHE_STORE=array SESSION_DRIVER=array QUEUE_CONNECTION=sync MAIL_MAILER=array \
  REVERB_APP_ID=verificacion REVERB_APP_KEY=verificacion REVERB_APP_SECRET="$(openssl rand -hex 16)"

{ echo "== Pint $(date -Is) =="; ./vendor/bin/pint --test \
    app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Filament/Pages/Auth/Ingresar.php \
    app/Providers/Filament/AdminPanelProvider.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
    tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/CorreoRestablecerContrasenaTest.php; } 2>&1 | tee -a "$VERIF"

{ echo "== PHPStan $(date -Is) =="; ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress \
    app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Filament/Pages/Auth/Ingresar.php \
    app/Providers/Filament/AdminPanelProvider.php; } 2>&1 | tee -a "$VERIF"

{ echo "== Pest $(date -Is) =="; php -d memory_limit=1G ./vendor/bin/pest \
    tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
    tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php \
    tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php \
    tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/HuellaDeCuentaTest.php; } 2>&1 | tee -a "$VERIF"
```

**Salidas esperadas (en `verificacion.txt`):**
- Pint: `PASS ... 6 files`. Si marca `FAIL`, correr el mismo comando sin `--test` (formatea) y repetir con `--test`.
- PHPStan: `[OK] No errors`.
- Pest: `Tests: N passed (…)` con `0 failed`, `0 errors` (puede haber `skipped` en los datasets de collation).

**Commits** (en español, Conventional Commits como exige `CLAUDE.md` §5, sin ninguna línea `Co-Authored-By` ni mención a IA; `.githooks/commit-msg` rechaza atribución):

```bash
git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
  -m "security: la llave del limitador por cuenta admite un prefijo propio"

git commit --only -- app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Providers/Filament/AdminPanelProvider.php \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php \
  -m "security: tope de tres correos por hora y por cuenta en la recuperación de contraseña"

git commit --only -- CHANGELOG.md \
  -m "docs: el CHANGELOG anota el tope por cuenta de la recuperación de contraseña"
```

**Criterios de aceptación**
- Los tres bloques (Pint, PHPStan, Pest) aparecen en `verificacion.txt` con el resultado esperado.
- El contenedor `mariadb-tope-recuperacion-<PID>` no sigue corriendo al terminar (`docker ps --filter name=mariadb-tope-recuperacion` vacío).
- `git status` limpio tras los tres commits; `git log --oneline -3` muestra exactamente esos tres mensajes; ningún commit contiene `verificacion.txt`.

---

## Fuera de alcance

- La pantalla de confirmación (`ResetPassword`, `resetAction:`, ruta `…password-reset.reset`) y `password.update`.
- Migraciones, `database/`, `docs/migraciones/`.
- `.githooks/`, symlinks versionados, `.github/workflows/`.
- `config/seguridad.php`, `.env.example`, `phpunit.xml`, `lang/es/passwords.php`: no se añaden variables ni se cambian mensajes.
- El freno por IP `rateLimit(2)` de Filament y `Ingresar::rateLimit()`/`authenticate()`: no se tocan.
- `App\Models\User::sendPasswordResetNotification`, `RestablecerContrasenaNotification`, el `bind` de `AppServiceProvider.php:87-94`.
- `HuellaDeCuenta` (normalización y HMAC quedan iguales; los vectores de `HuellaDeCuentaTest` no cambian).
- `presets/`, `generador/`, `tools/`, `e2e/`.
- Publicar: push, PR, merge.

PLAN_LISTO
