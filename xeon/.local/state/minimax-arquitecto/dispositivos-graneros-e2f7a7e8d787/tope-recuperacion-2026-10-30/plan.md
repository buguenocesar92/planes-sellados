Tengo todo lo necesario. Redacto el plan.

# Plan: tope por cuenta en la solicitud de recuperación de contraseña

Nota previa: el archivo `/tmp/claude-1000/.../spec-llave-canonica.md` está fuera de los directorios permitidos y no pude leerlo. La llave canónica se toma del código real del repo: `Ingresar::llaveDeCuenta()` sobre `HuellaDeCuenta::paraLimitador()` (ver Diagnóstico).

## Diagnóstico

**Puertas de solicitud en ESTE repo: exactamente una.**

- `app/Providers/Filament/AdminPanelProvider.php:69` monta `->passwordReset()` sin argumentos: la página de solicitud es la de fábrica, `Filament\Auth\Pages\PasswordReset\RequestPasswordReset`, en la ruta `GET /admin/password-reset/request` (nombre `filament.admin.auth.password-reset.request`; `vendor/filament/filament/routes/web.php:42-52`, sin `throttle` propio).
- `routes/web.php:51-71` solo define `salir` e `instalar.*`. No existe `password.email` ni ningún controlador propio de recuperación; `tests/Feature/UnaSolaPuertaDeAccesoTest.php:255-271` ya vigila que no reaparezcan. No hay `config/auth.php` en el repo: rige el del framework (`vendor/laravel/framework/config/auth.php:93-100`: `expire => 60`, `throttle => 60`).
- Los paquetes `muni-graneros/*` no montan ninguna ruta ni página de recuperación (solo `/verificar-mfa`).
- Consecuencia: el requisito «contador compartido entre puertas» se cumple de forma trivial; se deja el contador en un método estático público de la nueva página para que una segunda puerta, si algún día existe, lo reutilice.

**Qué frena hoy y por qué es insuficiente.**

- `vendor/filament/filament/src/Auth/Pages/PasswordReset/RequestPasswordReset.php:58-64`: `$this->rateLimit(2)` → `vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php:27`: llave `sha1(componente|método|request()->ip())`, 2 por minuto **por IP**. Cambiando de IP se evade.
- `vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:94-96` + `DatabaseTokenRepository.php:125-134`: un testigo por cuenta cada 60 s (`RESET_THROTTLED`). Es un freno de 60 s, no un tope diario: 60 correos por hora a una misma casilla desde IPs distintas.
- `RequestPasswordReset.php:95-101`: si el estado del broker no es `RESET_LINK_SENT`, muestra `getFailureNotification($status)` en rojo con `__($status)`: `passwords.user` («No encontramos ningún usuario…», `lang/es/passwords.php:8`) y `passwords.throttled` («Por favor espere antes de reintentar.», línea 6). Hoy la pantalla **sí** revela si la cuenta existe y si está limitada. Además, en el camino de éxito hace `$this->form->fill()` (línea 103) y en el de fallo no: el estado del formulario también delata el caso.

**Qué hay para reutilizar.**

- `app/Support/Seguridad/HuellaDeCuenta.php:47-52`: `paraLimitador(string $correo)` = HMAC-SHA256 de `'limitador|'.correo normalizado` con `APP_KEY` cruda; lanza `InvalidArgumentException` con correo vacío y `RuntimeException` sin clave.
- `app/Filament/Pages/Auth/Ingresar.php:239-275`: `llaveDeCuenta(mixed $correo): string`. Guarda (no texto / vacío / UTF-8 inválido → llave fija), resuelve la **cuenta canónica** con el proveedor del guard del panel (`Filament::auth()->getProvider()->retrieveByCredentials(['email' => …])`, el mismo proveedor `users` que usa el broker) y devuelve `'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador(...)`. El prefijo está escrito a mano en cuatro `return` (líneas 245, 250, 271, 273): hay que parametrizarlo.
- El correo institucional sale por el bind de `AppServiceProvider.php:83-90` (`Filament\Auth\Notifications\ResetPassword` → `RestablecerContrasenaNotification`), que no cambia.
- Patrón de test con otra IP ya probado en el repo: `tests/Feature/LimiteDeIntentosDelPanelTest.php:73-88` (`->instance()` + `request()->server->set('REMOTE_ADDR', …)` + llamada en proceso). `Livewire::test()->call()` siempre ve `127.0.0.1` (Symfony `Request::create`).
- `Filament\Notifications\Notification::send()` (`vendor/filament/notifications/src/Notification.php:167-175`) hace `session()->push('filament.notifications', $this->toArray())`: en los tests se lee la respuesta en pantalla desde la sesión y se compara entero (menos `id`).
- En pruebas `CACHE_STORE=array` (`phpunit.xml:26`); el `RateLimiter` usa `config('cache.limiter')`, que no existe → store por defecto → el mismo `ArrayStore` que `Cache::getStore()`; `ArrayStore::all()` es público (`vendor/laravel/framework/src/Illuminate/Cache/ArrayStore.php:62`). `travel()` mueve `Carbon::now()`, que es lo que usan tanto el `ArrayStore` (expiración) como `DatabaseTokenRepository` (`created_at` y `isFuture()`), así que el minuto del broker y la hora del tope se pueden «pasar» con `travel`.
- Las páginas bajo `app/Filament/Pages/Auth/` que extienden `SimplePage` (como `Ingresar`) no son `Filament\Pages\Page` y `ArquitecturaDelPanelTest` no las exige con `HasPageShield`; la nueva subclase queda en el mismo caso.
- Firma real confirmada: `vendor/filament/filament/src/Panel/Concerns/HasAuth.php:223`: `passwordReset(string | Closure | array | null $requestAction = RequestPasswordReset::class, string | Closure | array | null $resetAction = ResetPassword::class): static`.
- `FilamentManager::getCurrentOrDefaultPanel(): ?Panel` (`vendor/filament/filament/src/FilamentManager.php:117`): en código propio (PHPStan 8) hay que guardar el `null`. `Filament\Auth\Notifications\ResetPassword` tiene `public string $url` (`vendor/filament/filament/src/Auth/Notifications/ResetPassword.php:13`).

**Decisiones fijadas (no reabrir):**

1. Tope de **3 solicitudes por hora por cuenta**, constantes en la clase (no config ni `.env`: `EnvExampleCompletoTest` y `ConfiguracionPresenteTest` vigilan el `.env.example` y no hace falta tocarlos). **No** se gatea por `seguridad.limitar_intentos` (igual que el `rateLimit(2)` de Filament, que tampoco se apaga en `testing`).
2. Orden de frenos: IP de fábrica → validación del formulario → tope por cuenta → broker. Una petición cortada por IP o por validación **no** gasta el cupo de la cuenta.
3. Respuesta única: en TODOS los caminos tras la validación (aceptada, tope alcanzado, cuenta inexistente, `RESET_THROTTLED`) se muestra `getSentNotification(Password::RESET_LINK_SENT)` y se hace `$this->form->fill()`. Esto corrige de paso la fuga actual de `passwords.user`.
4. Validación del formulario (`required`, `email`) intacta: ese es el «comportamiento neutro de hoy» para un correo no utilizable.
5. Mensajes de commit en Conventional Commits y en español (`CLAUDE.md` §5), sin atribución a IA (`.githooks/commit-msg` la rechaza). `git commit --only -- <rutas>`: el árbol tiene `.githooks/strix-guard.sha256` modificado y NO debe entrar.

## Tarea 0: script de verificación (una sola vez)

**Crear** `/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/tope-recuperacion-2026-10-30/verificar.sh` (fuera del repo; NO se versiona) con este contenido exacto:

```bash
#!/usr/bin/env bash
# Uso:  verificar.sh pest <archivos de test…>   solo Pest (para el rojo de TDD)
#       verificar.sh todo                        Pint + PHPStan + Pest de lo tocado
set -euo pipefail
REPO=/home/cesar/Dev/muni/dispositivos-graneros
ESTADO=/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/tope-recuperacion-2026-10-30
SALIDA="$ESTADO/verificacion.txt"
MODO="${1:-todo}"; shift || true
cd "$REPO"

APP="app/Filament/Pages/Auth/Ingresar.php app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Providers/Filament/AdminPanelProvider.php"
TESTS="tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/ArquitecturaDelPanelTest.php"

# PHP: el del host si es 8.4+; si no, la imagen del stack con la red del host.
if command -v php >/dev/null 2>&1 && php -r 'exit(PHP_VERSION_ID >= 80400 ? 0 : 1);'; then
    ejecutar() { "$@"; }
else
    IMAGEN="$(docker inspect dispositivos-graneros-app-frankenphp --format '{{.Config.Image}}')"
    ejecutar() {
        docker run --rm --network host --user "$(id -u):$(id -g)" --entrypoint "" \
            -v "$REPO:/app" -w /app -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer \
            -e APP_ENV -e APP_KEY -e DB_CONNECTION -e DB_HOST -e DB_PORT -e DB_DATABASE -e DB_USERNAME -e DB_PASSWORD \
            "$IMAGEN" "$@"
    }
fi

[ ! -f bootstrap/cache/config.php ] || ejecutar php artisan config:clear

# MariaDB desechable: nombre con PID, puerto único, espera por TCP, parada al salir.
NOMBRE_BD="mariadb-tope-recuperacion-$$"
PUERTO=$(( 20000 + $$ % 20000 ))
CLAVE_BD="$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 24)"   # nunca se imprime
trap 'docker stop "$NOMBRE_BD" >/dev/null 2>&1 || true' EXIT
docker run -d --rm --name "$NOMBRE_BD" -p "127.0.0.1:${PUERTO}:3306" \
    -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
    -e MARIADB_PASSWORD="$CLAVE_BD" -e MARIADB_ROOT_PASSWORD="$CLAVE_BD" \
    mariadb:11 >/dev/null
for _ in $(seq 1 90); do
    if (exec 3<>"/dev/tcp/127.0.0.1/${PUERTO}") 2>/dev/null; then break; fi
    sleep 1
done
until docker exec "$NOMBRE_BD" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; do sleep 1; done

export APP_ENV=testing APP_KEY="base64:$(head -c 32 /dev/urandom | base64)" \
    DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT="$PUERTO" DB_DATABASE=sistema_test \
    DB_USERNAME=sistema DB_PASSWORD="$CLAVE_BD"

{
    echo "===== $(date -Is) modo=$MODO bd=$NOMBRE_BD puerto=$PUERTO ====="
    if [ "$MODO" = "pest" ]; then
        ejecutar php -d memory_limit=1G ./vendor/bin/pest "$@"
    else
        echo "== Pint =="
        # shellcheck disable=SC2086
        ejecutar ./vendor/bin/pint --test $APP $TESTS
        echo "== PHPStan =="
        # shellcheck disable=SC2086
        ejecutar ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress $APP
        echo "== Pest =="
        # shellcheck disable=SC2086
        ejecutar php -d memory_limit=1G ./vendor/bin/pest $TESTS
    fi
} 2>&1 | tee -a "$SALIDA"
```

`chmod +x` al script. Si Pint falla en `todo`, correr `ejecutar ./vendor/bin/pint <archivos>` (sin `--test`), que corrige, y repetir `todo`.

**Aceptación:** `verificar.sh pest tests/Feature/HuellaDeCuentaTest.php` termina con `Tests: 24 passed` (o el total que tenga ese archivo, sin `failed`), `verificacion.txt` recibe la salida y `docker ps` no muestra ningún `mariadb-tope-recuperacion-*` al terminar.

## Tarea 1: `Ingresar::llaveDeCuenta()` acepta un prefijo propio

**Archivos:** modificar `app/Filament/Pages/Auth/Ingresar.php`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.

**Test primero.** Añadir al FINAL de `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`:

```php
/*
 * La recuperación de contraseña cuenta por la MISMA cuenta canónica que el
 * ingreso, pero en su propio cupo: misma huella, otro prefijo. El prefijo no
 * puede estar escrito a mano cuatro veces dentro del método.
 */
it('acepta un prefijo propio y lo antepone a la misma huella', function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    expect(Ingresar::llaveDeCuenta('Victima@Ejemplo.test', 'recuperacion:'))
        ->toBe('recuperacion:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and(Ingresar::llaveDeCuenta('Victima@Ejemplo.test'))
        ->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'));
});

it('el cupo fijo sin correo también lleva el prefijo pedido', function (mixed $correo) {
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    expect(Ingresar::llaveDeCuenta($correo, 'recuperacion:'))->toBe('recuperacion:sin-correo');
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'UTF-8 inválido' => ["\xC3\x28@ejemplo.cl"],
    'NBSP' => ["\u{00A0}"],
]);
```

**Rojo:** `verificar.sh pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php` → `Tests: 5 failed, 15 passed` (PHP ignora el segundo argumento y devuelve el prefijo `acceso-panel:cuenta:`).

**Cambio en `Ingresar.php`** (solo estas líneas):

- Línea 239: `public static function llaveDeCuenta(mixed $correo): string` → `public static function llaveDeCuenta(mixed $correo, string $prefijo = 'acceso-panel:cuenta:'): string`
- Líneas 245, 250 y 273: `return 'acceso-panel:cuenta:sin-correo';` → `return $prefijo.'sin-correo';`
- Línea 271: `return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);` → `return $prefijo.HuellaDeCuenta::paraLimitador($correo);`
- En el docblock del método (líneas 229-238) añadir al final, antes de `*/`:
  ```
     *
     * El prefijo separa los cupos: el ingreso usa «acceso-panel:cuenta:» y la
     * recuperación de contraseña (SolicitarRecuperacion) «recuperacion:», sobre
     * la MISMA huella canónica. Sin un correo utilizable, «<prefijo>sin-correo».
  ```

**Verde:** `verificar.sh pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php` → `Tests: 26 passed`, sin `failed`.

**Commit:**
```
git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php -m "security(auth): la llave canónica del limitador acepta un prefijo propio"
```

**Aceptación:** los 15 tests previos del archivo siguen verdes sin tocarlos; `Ingresar::llaveDeCuenta('x@y.z')` devuelve exactamente lo mismo que antes; PHPStan sin errores sobre `Ingresar.php`.

## Tarea 2: página `SolicitarRecuperacion` con tope por cuenta, montada en el panel

**Archivos:** crear `app/Filament/Pages/Auth/SolicitarRecuperacion.php`, crear `tests/Feature/TopePorCuentaEnRecuperacionTest.php`; modificar `app/Providers/Filament/AdminPanelProvider.php`, `tests/Feature/CorreoRestablecerContrasenaTest.php`.

**Test primero.** Crear `tests/Feature/TopePorCuentaEnRecuperacionTest.php` COMPLETO:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Filament\Facades\Filament;
use Illuminate\Cache\ArrayStore;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * Cuántas veces se le puede pedir a UNA cuenta el correo de recuperación.
 *
 * La pantalla de fábrica frena por dirección de origen y el broker de Laravel
 * no emite dos testigos en un minuto: ninguno de los dos impide que, desde
 * muchas direcciones, una misma casilla reciba un correo tras otro todo el día.
 * El tope es por cuenta canónica, y la pantalla responde SIEMPRE igual —tope
 * alcanzado, cuenta inexistente o testigo reciente— para no decir ni si la
 * cuenta existe ni si está limitada.
 *
 * Los frenos de un minuto (el de origen de Filament y el del broker) se dejan
 * pasar con «travel» entre solicitudes: lo que se mide acá es solo el tope por
 * hora. Ningún test depende de un limitador apagado por configuración.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Notification::fake();

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);
});

afterEach(function () {
    RateLimiter::clear(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'));
    RateLimiter::clear(SolicitarRecuperacion::llaveDeCuenta('nadie@ejemplo.invalid'));
});

/**
 * Una solicitud desde una dirección de origen concreta.
 *
 * Igual que en LimiteDeIntentosDelPanelTest: «->call()» viaja por el cliente
 * HTTP propio de Livewire, siempre con 127.0.0.1, así que se toma la instancia
 * ya montada y se llama a «request()» en proceso. La respuesta en pantalla es
 * lo que Filament dejó en la sesión («filament.notifications»), sin el «id»
 * aleatorio, más el estado del formulario tras la solicitud.
 *
 * @return array{pantalla: array<string, mixed>, formulario: array<string, mixed>|null}
 */
function solicitarRecuperacionDesde(string $ip, string $correo): array
{
    $componente = livewire(SolicitarRecuperacion::class)
        ->fillForm(['email' => $correo])
        ->instance();

    request()->server->set('REMOTE_ADDR', $ip);

    $componente->request();

    /** @var list<array<string, mixed>> $avisos */
    $avisos = session()->pull('filament.notifications', []);

    expect($avisos)->toHaveCount(1, 'cada solicitud deja exactamente un aviso en pantalla');

    return [
        'pantalla' => collect($avisos[0])->except('id')->all(),
        'formulario' => $componente->data,
    ];
}

it('el panel monta la pantalla propia de solicitud, no la de fábrica', function () {
    expect(Filament::getPanel('admin')->getRequestPasswordResetRouteAction())
        ->toBe(SolicitarRecuperacion::class);

    $this->get(route('filament.admin.auth.password-reset.request'))->assertOk();
});

it('la llave del tope lleva su propio prefijo, la huella canónica y nunca el correo', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ANA@ejemplo.invalid');

    expect($llave)->toBe('recuperacion:'.HuellaDeCuenta::paraLimitador('ana@ejemplo.invalid'))
        ->and($llave)->toBe(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'))
        ->and($llave)->not->toBe(Ingresar::llaveDeCuenta('ana@ejemplo.invalid'))
        ->and(mb_strtolower($llave))->not->toContain('ana@ejemplo.invalid')
        ->and(SolicitarRecuperacion::llaveDeCuenta(null))->toBe('recuperacion:sin-correo');
});

it('cuatro solicitudes con variantes del correo desde cuatro direcciones mandan tres correos y la cuarta responde igual', function () {
    $variantes = ['ana@ejemplo.invalid', 'ANA@ejemplo.invalid', 'Ana@Ejemplo.invalid', 'ANA@EJEMPLO.INVALID'];
    $respuestas = [];

    foreach ($variantes as $i => $variante) {
        $this->travel(61)->seconds();
        $respuestas[] = solicitarRecuperacionDesde('10.0.0.'.($i + 1), $variante);
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    expect($respuestas[0]['pantalla']['status'])->toBe('success')
        ->and($respuestas[3]['pantalla'])->toBe($respuestas[0]['pantalla'])
        ->and($respuestas[3]['formulario'])->toBe($respuestas[0]['formulario']);
});

it('una cuenta que no existe no recibe nada y la pantalla responde exactamente igual', function () {
    $sinCuenta = solicitarRecuperacionDesde('10.0.0.1', 'nadie@ejemplo.invalid');

    Notification::assertNothingSent();

    $conCuenta = solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($sinCuenta['pantalla'])->toBe($conCuenta['pantalla'])
        ->and($sinCuenta['formulario'])->toBe($conCuenta['formulario']);
});

it('el freno de un minuto del broker tampoco se delata: misma pantalla y sin segundo correo', function () {
    $primera = solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');
    $segunda = solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($segunda['pantalla'])->toBe($primera['pantalla'])
        ->and($segunda['pantalla']['title'])->not->toBe(__('passwords.throttled'));
});

it('pasada la hora la cuenta vuelve a recibir el correo', function () {
    foreach (range(1, 4) as $i) {
        $this->travel(61)->seconds();
        solicitarRecuperacionDesde("10.0.0.{$i}", 'ana@ejemplo.invalid');
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $this->travel(61)->minutes();
    solicitarRecuperacionDesde('10.0.0.5', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 4);
});

it('el freno por dirección de origen sigue vivo y va antes que el tope por cuenta', function () {
    solicitarRecuperacionDesde('10.0.0.7', 'ana@ejemplo.invalid');
    solicitarRecuperacionDesde('10.0.0.7', 'ana@ejemplo.invalid');
    $tercera = solicitarRecuperacionDesde('10.0.0.7', 'ana@ejemplo.invalid');

    // Filament corta la tercera del mismo origen en un minuto (rateLimit(2)), y
    // esa petición cortada no gasta el cupo de la cuenta.
    expect($tercera['pantalla']['status'])->toBe('danger')
        ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(2);
});

it('ninguna llave de la caché contiene el correo', function () {
    solicitarRecuperacionDesde('10.0.0.1', 'Ana@Ejemplo.invalid');

    $store = Cache::getStore();

    expect($store)->toBeInstanceOf(ArrayStore::class);

    /** @var ArrayStore $store */
    $llaves = array_keys($store->all());

    expect($llaves)->toContain(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'));

    foreach ($llaves as $llave) {
        expect(mb_strtolower($llave))->not->toContain('ejemplo.invalid');
    }
});
```

Y en `tests/Feature/CorreoRestablecerContrasenaTest.php`:
- Línea 6: `use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;` → eliminar, y añadir `use App\Filament\Pages\Auth\SolicitarRecuperacion;` como SEGUNDA línea del bloque de imports (orden alfabético: después de `use App\Models\User;` NO; Pint ordena así: `App\Filament\Pages\Auth\SolicitarRecuperacion`, `App\Models\User`, `App\Notifications\Auth\RestablecerContrasenaNotification`, `Filament\Auth\Notifications\ResetPassword as NotificacionDeFilament`, …). Es decir, el bloque queda:
  ```php
  use App\Filament\Pages\Auth\SolicitarRecuperacion;
  use App\Models\User;
  use App\Notifications\Auth\RestablecerContrasenaNotification;
  use Filament\Auth\Notifications\ResetPassword as NotificacionDeFilament;
  use Illuminate\Foundation\Testing\RefreshDatabase;
  use Illuminate\Support\Facades\Notification;
  use Livewire\Livewire;
  use Spatie\Permission\Models\Role;
  ```
- Línea 63: `Livewire::test(RequestPasswordReset::class)` → `Livewire::test(SolicitarRecuperacion::class)`.

**Rojo:** `verificar.sh pest tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php` → los 8 tests nuevos y el tercero de `CorreoRestablecerContrasenaTest` fallan con `Class "App\Filament\Pages\Auth\SolicitarRecuperacion" not found` (`Tests: 9 failed, 2 passed`).

**Crear `app/Filament/Pages/Auth/SolicitarRecuperacion.php`** COMPLETO (es más corto que describirlo; es el `request()` de fábrica con los dos cambios):

```php
<?php

declare(strict_types=1);

namespace App\Filament\Pages\Auth;

use App\Models\User;
use DanHarrin\LivewireRateLimiting\Exceptions\TooManyRequestsException;
use Filament\Auth\Notifications\ResetPassword as ResetPasswordNotification;
use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;
use Filament\Facades\Filament;
use Filament\Models\Contracts\FilamentUser;
use Illuminate\Auth\Events\PasswordResetLinkSent;
use Illuminate\Contracts\Auth\CanResetPassword;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\RateLimiter;
use SensitiveParameter;

/**
 * La pantalla «¿Olvidaste tu contraseña?» del panel, con un tope por CUENTA.
 *
 * La de fábrica frena por dirección de origen (dos por minuto) y el broker de
 * Laravel no emite dos testigos en un minuto para la misma cuenta. Ninguno de
 * los dos impide que, desde muchas direcciones, se le pida a una misma casilla
 * un correo tras otro durante todo el día (bombardeo de correos). Acá se suma
 * un tercer freno: tres solicitudes por hora por cuenta, venga de donde venga.
 *
 * El orden es deliberado: primero el freno de origen de fábrica, intacto;
 * después la validación del formulario; después el tope por cuenta; y recién
 * entonces el broker. Una petición cortada por origen o por validación no
 * gasta el cupo de la cuenta.
 *
 * La respuesta es SIEMPRE la de una solicitud aceptada. Con el tope alcanzado,
 * con una cuenta que no existe o con un testigo de hace menos de un minuto
 * (RESET_THROTTLED), la pantalla muestra el mismo aviso y vacía el formulario
 * igual: distinguir los casos diría si la cuenta existe o si está limitada. El
 * de fábrica sí los distinguía («passwords.user», «passwords.throttled»).
 *
 * La llave de la caché es la huella canónica de la cuenta —la misma del
 * ingreso, ver Ingresar::llaveDeCuenta y HuellaDeCuenta— con el prefijo
 * «recuperacion:»: ningún correo en claro en la caché, y «Ana@…» y «ana@…»
 * gastan el mismo cupo. El tope NO depende de «seguridad.limitar_intentos»:
 * rige también en local y en la batería, igual que el freno de origen de
 * Filament.
 */
class SolicitarRecuperacion extends RequestPasswordReset
{
    public const SOLICITUDES_POR_HORA = 3;

    public const VENTANA_EN_SEGUNDOS = 3600;

    public const PREFIJO = 'recuperacion:';

    public function request(): void
    {
        try {
            $this->rateLimit(2);
        } catch (TooManyRequestsException $exception) {
            $this->getRateLimitedNotification($exception)?->send();

            return;
        }

        $data = $this->form->getState();

        $llave = static::llaveDeCuenta($data['email'] ?? null);

        if (! RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
            RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS);

            // El mismo envío que hace el padre, con el broker y el callback de
            // fábrica. El estado que devuelve se ignora a propósito.
            Password::broker(Filament::getAuthPasswordBroker())->sendResetLink(
                $this->getCredentialsFromFormData($data),
                function (CanResetPassword $user, #[SensitiveParameter] string $token): void {
                    $panel = Filament::getCurrentOrDefaultPanel();

                    if ($panel === null || (($user instanceof FilamentUser) && (! $user->canAccessPanel($panel)))) {
                        return;
                    }

                    \assert($user instanceof User, 'el proveedor de usuarios del panel entrega App\Models\User');

                    $notification = app(ResetPasswordNotification::class, ['token' => $token]);
                    $notification->url = Filament::getResetPasswordUrl($token, $user);

                    $user->notify($notification);

                    event(new PasswordResetLinkSent($user));
                },
            );
        }

        $this->getSentNotification(Password::RESET_LINK_SENT)?->send();

        $this->form->fill();
    }

    /**
     * La llave del tope por cuenta. Pública y estática para que la batería la
     * limpie y para que cualquier otra puerta de solicitud sume al mismo cupo.
     */
    public static function llaveDeCuenta(mixed $correo): string
    {
        return Ingresar::llaveDeCuenta($correo, self::PREFIJO);
    }
}
```

**Modificar `app/Providers/Filament/AdminPanelProvider.php`:**
- Imports: añadir `use App\Filament\Pages\Auth\SolicitarRecuperacion;` justo después de `use App\Filament\Pages\Auth\Ingresar;` (línea 6).
- Línea 69: `->passwordReset()` → `->passwordReset(requestAction: SolicitarRecuperacion::class)`.
- Reemplazar el comentario de las líneas 59-65 (desde `// Se usa la pantalla de Filament sin subclasear…` hasta `// en web-graneros.`) por:
  ```
              // La pantalla de SOLICITUD es propia (SolicitarRecuperacion): suma
              // un tope de tres solicitudes por hora por cuenta canónica al freno
              // por origen de fábrica, y responde igual exista o no la cuenta. La
              // de RESTABLECER sigue siendo la de Filament: solo valida
              // `Password::defaults()`, que AppServiceProvider configura. Una regla
              // extra del municipio iría en una subclase de ResetPassword pasada
              // como `resetAction:`, como en web-graneros.
  ```
  Las líneas 53-58 y 67-68 del comentario se conservan tal cual.

**Verde:** `verificar.sh todo` →
- Pint: termina en `PASS` (ningún `FAIL`).
- PHPStan: ` [OK] No errors`.
- Pest: `Tests: 54 passed` (8 + 17 + 3 + 6 + 14 + 6), sin `failed`. Si el recuento difiere en ±1 por algún dataset, lo que manda es `0 failed`.

**Commit:**
```
git commit --only -- app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Providers/Filament/AdminPanelProvider.php tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php -m "security(auth): tope de tres solicitudes por hora y por cuenta en la recuperación de contraseña"
```

**Aceptación verificable:**
- `GET /admin/password-reset/request` responde 200 y `getRequestPasswordResetRouteAction()` del panel `admin` es `SolicitarRecuperacion::class`.
- 4 solicitudes con variantes del correo desde 4 IPs → exactamente 3 `RestablecerContrasenaNotification`; la 4.ª deja en sesión el mismo aviso (menos `id`) y el mismo estado de formulario que la 1.ª.
- Cuenta inexistente → `assertNothingSent()` y aviso + formulario idénticos a una aceptada.
- Segunda solicitud dentro del minuto del broker → sin segundo correo y aviso idéntico; nunca el texto de `passwords.throttled`.
- Tras `travel(61)->minutes()` vuelve a enviar.
- Tercera solicitud desde la misma IP en un minuto → aviso `danger` de Filament y `RateLimiter::attempts(llave) === 2`.
- Ninguna llave del `ArrayStore` contiene `ejemplo.invalid`; sí contiene `recuperacion:<hmac>`.
- `lang/es/passwords.php`, `AppServiceProvider`, `RestablecerContrasenaNotification` y `User` quedan sin cambios.

## Tarea 3: nota en el CHANGELOG

**Archivo:** modificar `CHANGELOG.md`.

Insertar, bajo `### Seguridad` (línea 79), como PRIMER bullet (antes de la línea 81 `- **El correo del ingreso fallido ya no se guarda en claro**…`), seguido de una línea en blanco:

```
- **Pedir el correo de recuperación de contraseña tiene tope por cuenta**: tres solicitudes
  por hora por cuenta canónica, venga de la dirección que venga, sumado al freno por origen de
  Filament (dos por minuto) y al minuto del broker de Laravel, que no impedían bombardear una
  casilla desde muchas IP. Lo aplica `App\Filament\Pages\Auth\SolicitarRecuperacion`, montada con
  `->passwordReset(requestAction: …)`; la llave de la caché es la misma huella canónica del
  limitador de ingreso con prefijo `recuperacion:` (ningún correo en claro). La pantalla responde
  SIEMPRE como una solicitud aceptada —tope alcanzado, cuenta inexistente o testigo reciente—:
  la de fábrica mostraba «No encontramos ningún usuario…» y revelaba qué cuentas existen.
  Lo cobra `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.
```

**Test:** no aplica (documentación). **Verificación:** `git diff --stat CHANGELOG.md` muestra solo inserciones en ese archivo; `grep -n 'tope por cuenta' CHANGELOG.md` devuelve una línea bajo `### Seguridad`.

**Commit:**
```
git commit --only -- CHANGELOG.md -m "docs(changelog): anota el tope por cuenta en la recuperación de contraseña"
```

**Aceptación:** `git status --porcelain` muestra únicamente ` M .githooks/strix-guard.sha256` (que ya estaba sucio y no se toca) y `git log --oneline -3` lista los tres commits de las tareas 1-3, sin `Co-authored-by` ni mención a IA en ningún mensaje (`git log -3 --format=%B | grep -ci 'claude\|anthropic\|co-authored'` → `0`).

## Fuera de alcance

- La pantalla de confirmación (`ResetPassword` de Filament, ruta `…password-reset.reset`, `password.update`): no se subclasea ni se toca.
- Migraciones, `config/*`, `.env.example`, `lang/*`, `routes/*`, `AppServiceProvider`, `RestablecerContrasenaNotification`, `User`, `HuellaDeCuenta`.
- `.githooks/` (incluido el `strix-guard.sha256` que ya aparece modificado: no se stagea ni se revierte), symlinks versionados, `vendor/`.
- `seguridad.limitar_intentos` y los limitadores del ingreso (`Ingresar::authenticate`, `puedeSeguirIntentando`): solo cambia la firma de `llaveDeCuenta` con valor por defecto idéntico.
- Publicar: ningún `git push`, PR ni merge. Nada de `git add -A`, `stash`, `checkout` ni `reset`.
- Añadir una segunda puerta de solicitud o un `throttle` de ruta: no existe `password.email` en este repo y `UnaSolaPuertaDeAccesoTest` exige que siga sin existir.

PLAN_LISTO
