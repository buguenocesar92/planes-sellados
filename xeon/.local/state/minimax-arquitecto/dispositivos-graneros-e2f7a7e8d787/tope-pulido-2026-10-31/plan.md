# Plan: pulido del tope de recuperación de contraseña (slug `tope-pulido-2026-10-31`)

Nota previa: no existe `bloqueo.md` del slug `tope-recuperacion-2026-10-30` ni en el repo (`.superpowers/minimax/tope-recuperacion-2026-10-30/`) ni en el directorio de estado. Esa ronda terminó con `revision-2.md` → **APROBADO**, con una sola observación no bloqueante (el comentario de `VIDA_DEL_CANDADO` dice que bajo el candado solo hay dos operaciones de caché y no es cierto). Esa observación es solo texto y se corrige en la Tarea 3 sin código nuevo. El candado de caché ya hecho **se conserva**: sigue cumpliendo la atomicidad exigida (ver Diagnóstico).

## Diagnóstico

**Una sola puerta de solicitud.** `app/Providers/Filament/AdminPanelProvider.php:70` monta `->passwordReset(requestAction: SolicitarRecuperacion::class)`; `tests/Feature/UnaSolaPuertaDeAccesoTest.php` vigila que no reaparezca ninguna ruta propia de recuperación. «Contador compartido entre puertas» se cumple de forma trivial; `SolicitarRecuperacion::llaveDeCuenta()` (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:148-151`) ya es pública y estática para que una segunda puerta la reutilice.

**Corrección 1 — cobro del cupo.** `SolicitarRecuperacion.php:93-102`: dentro del candado se hace `tooManyAttempts` → `hit` (línea 99) → `enviarElCorreo` (línea 101). El `hit` ocurre **antes** de saber qué devolvió el broker. El broker (`vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:88-96`) devuelve `INVALID_USER` para una cuenta inexistente y `RESET_THROTTLED` si hay un testigo de hace menos de 60 s (`DatabaseTokenRepository.php:110-134`, `throttle` 60 del `config/auth.php` del framework); además el callback de `enviarElCorreo` (líneas 128-130) retorna sin mandar nada cuando la cuenta no puede entrar al panel. En los tres casos hoy se gasta cupo sin correo: tres pulsaciones en un minuto dejan a la persona una hora sin recuperación con un solo correo recibido. El freno por origen (`rateLimit(2)`, línea 77) **sí** va antes del cobro en este repo; esa parte de la auditoría no aplica aquí, pero se deja un test que lo cobra.

**Corrección 2 — atomicidad.** `SolicitarRecuperacion.php:93-102` ya serializa contar y gastar bajo `Cache::lock(...)->block(3, …)` (candado `tope:recuperacion:<huella>`, vida 10 s). Es una operación serializada, válida según el requisito («u otra operación atómica … sin serializar»). Se conserva y se cambia **el orden interno**: primero el broker, `hit` solo si devolvió `RESET_LINK_SENT`. Con el candado no hacen falta devoluciones de cupo (`decrement`) ni comparar sobre el retorno de `hit`, que obligaría a cobrar antes de saber si el correo salió.

**Corrección 3 — envío.** `app/Notifications/Auth/RestablecerContrasenaNotification.php:17` no implementa `ShouldQueue`; `tests/Feature/SecretosFueraDeLaColaTest.php:32-35` lo **prohíbe explícitamente** (el testigo quedaría legible en Redis y en `failed_jobs`). El mismo archivo (líneas 24-30) admite el código MFA en cola porque va `ShouldBeEncrypted`: ese es el camino, cola **cifrada**. `$user->notify()` en `SolicitarRecuperacion.php:137` no está protegido: una excepción del canal (SMTP caído en `sync`, Redis caído al encolar) sale del `Timebox` del broker (que relanza, `Timebox.php:45-47`) y da 500, pero solo a las cuentas que existen: oráculo de existencia. Worker de cola en producción **confirmado**: `docker-compose.yml:73-94` (servicio `worker`, `command: supervisord …`, healthcheck `pgrep -f 'queue:work'`), `docker/supervisord.conf:12-14` (`queue:work redis --tries=3`), `Dockerfile:222` (copia el conf), `docker-compose.prod.yml:95-134` (worker con `QUEUE_CONNECTION=redis`). Igual se captura la excepción al encolar/enviar: el fallo se registra sin correo en claro y la respuesta es neutra. Soporte de framework confirmado: `SendQueuedNotifications.php:105-111` toma `afterCommit` de `ShouldQueueAfterCommit` y `shouldBeEncrypted` de `ShouldBeEncrypted`; `Queue.php:196-198` cifra el payload.

**Corrección 4 — tiempo.** La rama «tope alcanzado» retorna en `SolicitarRecuperacion.php:95-97` sin pasar por el broker: responde en microsegundos, mientras una cuenta inexistente o una aceptada tardan ≥ `auth.timebox_duration` (200 000 µs; `PasswordBrokerManager.php:75`, `PasswordBroker.php:84`). Reloj = oráculo de «cuenta existe y está limitada». La rama inexistente ya pasa por el Timebox del broker; falta la del tope.

**Corrección 5 — log.** No queda constancia del rechazo por tope. `app/Listeners/RegistrarAcceso.php:49-70` ya tiene el patrón correcto (`cuenta_hash` por `HuellaDeCuenta::paraRegistro`, `ip_hash`, sin correo ni IP) para `ingreso fallido`; se añade un método hermano.

**Tests existentes que cambian de contrato.** `tests/Feature/TopePorCuentaEnRecuperacionTest.php:154-163` exige `attempts === 2` tras una solicitud aceptada y una frenada por el broker: con el cobro correcto pasa a ser 1 y el test se reescribe. `tests/Feature/CorreoRestablecerContrasenaTest.php:54` se titula «…y en el acto»: con cola el título miente; se renombra (sigue pasando: `Notification::fake()` registra también las encoladas).

**Infraestructura de pruebas confirmada.** `phpunit.xml:26,33`: `CACHE_STORE=array`, `QUEUE_CONNECTION=sync`. `Sleep::fake(false)` se restablece en cada `tearDown` (`InteractsWithTestCaseLifecycle.php:215`) y `Mockery::close()` verifica expectativas (línea 154). `Timebox::usleep` → `Sleep::usleep` (`Timebox.php:82-85`), registrable con `Sleep::fake()` + `Sleep::assertSlept()` (`Sleep.php:405-414`). La fachada `Notification` resuelve `ChannelManager::class` (`Facades/Notification.php:94-97`), que es el alias de `Dispatcher` que usa `User::notify()` (`RoutesNotifications.php:16-19`, `NotificationServiceProvider.php:34-38`): un `Notification::shouldReceive('send')->andThrow()` simula el canal caído sin depender del driver.

**Reglas de trabajo.** Commits Conventional en español (`CLAUDE.md` §5), sin atribución a IA (`.githooks/commit-msg:16` la rechaza). `git commit --only -m "<mensaje>" -- <rutas>`: el árbol tiene `.githooks/strix-guard.sha256` modificado y **no debe entrar**. Todos los archivos a tocar ya están versionados: no hace falta `git add`. Ojo (reporte anterior, desviación 3): el hook `PostToolUse` corre Pint y borra `use` sin uso; añade cada `use` **en la misma edición** que el código que lo usa y revisa el bloque de imports antes de cada commit.

## Tarea 0: script de verificación (una sola vez, fuera del repo)

**Crear** `/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/tope-pulido-2026-10-31/verificar.sh` con este contenido exacto y `chmod +x`:

```bash
#!/usr/bin/env bash
# Uso:  verificar.sh pest <archivos de test…>   solo Pest (para el rojo de TDD)
#       verificar.sh todo                        Pint + PHPStan + Pest de lo tocado
set -euo pipefail
REPO=/home/cesar/Dev/muni/dispositivos-graneros
ESTADO=/home/cesar/.local/state/minimax-arquitecto/dispositivos-graneros-e2f7a7e8d787/tope-pulido-2026-10-31
CUADERNO="$REPO/.superpowers/minimax/tope-pulido-2026-10-31"
MODO="${1:-todo}"; shift || true
cd "$REPO"
mkdir -p "$ESTADO" "$CUADERNO"

APP="app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Notifications/Auth/RestablecerContrasenaNotification.php app/Listeners/RegistrarAcceso.php"
TESTS="tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php"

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

# MariaDB desechable: nombre con PID, puerto único, parada al salir. Nunca una base real.
NOMBRE_BD="mariadb-tope-pulido-$$"
PUERTO=$(( 20000 + $$ % 20000 ))
CLAVE_BD="$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n')"   # nunca se imprime
trap 'docker stop "$NOMBRE_BD" >/dev/null 2>&1 || true' EXIT
docker run -d --rm --name "$NOMBRE_BD" -p "127.0.0.1:${PUERTO}:3306" \
    -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
    -e MARIADB_PASSWORD="$CLAVE_BD" -e MARIADB_ROOT_PASSWORD="$CLAVE_BD" \
    mariadb:11 >/dev/null
for _ in $(seq 1 120); do
    if docker exec "$NOMBRE_BD" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; then break; fi
    sleep 1
done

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
} 2>&1 | tee -a "$ESTADO/verificacion.txt" "$CUADERNO/verificacion.txt"
```

Si Pint falla en `todo`, corre `ejecutar ./vendor/bin/pint <archivos>` (sin `--test`, corrige) y repite `todo`.

**Verificación:** `verificar.sh pest tests/Feature/HuellaDeCuentaTest.php`.
**Salida esperada:** termina con `Tests: N passed` y **ningún** `failed`; `docker ps --filter name=mariadb-tope-pulido-` no muestra nada al terminar; existen los dos `verificacion.txt`.

**Aceptación:** lo anterior, y ningún secreto impreso en `verificacion.txt` (la clave de la base solo vive en variables).

## Tarea 1: el correo de recuperación va por cola, cifrado y tras confirmar la transacción

**Archivos:** modificar `app/Notifications/Auth/RestablecerContrasenaNotification.php`, `tests/Feature/SecretosFueraDeLaColaTest.php`, `tests/Feature/CorreoRestablecerContrasenaTest.php`.

### Tests primero

**`tests/Feature/SecretosFueraDeLaColaTest.php`**

Reemplazar las líneas 3-7 (imports) por:

```php
use App\Notifications\Auth\BienvenidaUsuarioNotification;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;
use Muni\Mfa\Notifications\CodigoDeAcceso;
```

Reemplazar las líneas 17-22 del docblock por:

```php
 * El código del segundo factor (laravel-muni-mfa) y el testigo de
 * restablecimiento van en cola —la pantalla no puede depender de que el SMTP
 * conteste—, pero los dos CIFRADOS con la APP_KEY: ni Redis ni «failed_jobs»
 * los guardan legibles. El de restablecimiento además espera a que la
 * transacción confirme (ShouldQueueAfterCommit): nunca sale un enlace de una
 * fila que después se deshizo.
 *
 * Si alguien quita «ShouldBeEncrypted» para «simplificar», este test se pone
 * rojo y explica por qué no.
```

Reemplazar el test de las líneas 32-35 por:

```php
it('el testigo de restablecimiento va en cola, pero cifrado y tras confirmar la transacción', function () {
    expect(is_subclass_of(RestablecerContrasenaNotification::class, ShouldQueueAfterCommit::class))
        ->toBeTrue('La pantalla de recuperación dependería de que el SMTP conteste')
        ->and(is_subclass_of(RestablecerContrasenaNotification::class, ShouldBeEncrypted::class))
        ->toBeTrue('El testigo de restablecimiento quedaría legible en Redis y en failed_jobs');
});
```

**`tests/Feature/CorreoRestablecerContrasenaTest.php`**

Añadir a los imports (orden alfabético, Pint lo exige):

```php
use Illuminate\Notifications\SendQueuedNotifications;
use Illuminate\Support\Facades\Queue;
```

Renombrar el test de la línea 54 a `'pedir el enlace desde el panel manda el correo institucional y firmado'` (sin cambiar el cuerpo). Añadir al final del archivo:

```php
it('el correo de recuperación sale por la cola, cifrado y tras confirmar la transacción', function () {
    Queue::fake();

    $usuario = User::factory()->create(['email' => 'funcionaria@graneros.test']);
    $usuario->assignRole((string) config('filament-shield.super_admin.name', 'super_admin'));

    Livewire::test(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'funcionaria@graneros.test'])
        ->call('request')
        ->assertHasNoFormErrors();

    Queue::assertPushed(SendQueuedNotifications::class, function (SendQueuedNotifications $trabajo) use ($usuario): bool {
        return $trabajo->notification instanceof RestablecerContrasenaNotification
            && $trabajo->shouldBeEncrypted === true
            && $trabajo->afterCommit === true
            && $trabajo->notifiables->contains(fn ($destinatario): bool => $destinatario->is($usuario));
    });
});
```

**Rojo:** `verificar.sh pest tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php` → `Tests: 2 failed, 5 passed`. Fallan el nuevo de `SecretosFueraDeLaColaTest` (`is_subclass_of … false`) y el nuevo de `CorreoRestablecerContrasenaTest` (`The expected [Illuminate\Notifications\SendQueuedNotifications] job was not pushed`: hoy el correo sale sin cola).

### Implementación

`app/Notifications/Auth/RestablecerContrasenaNotification.php`: imports (alfabéticos) y declaración:

```php
use App\Models\User;
use App\Notifications\SystemNotification;
use Filament\Facades\Filament;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;
use Illuminate\Notifications\Messages\MailMessage;
```

```php
class RestablecerContrasenaNotification extends SystemNotification implements ShouldBeEncrypted, ShouldQueueAfterCommit
```

Añadir al docblock de la clase (después de la línea 15, antes del cierre):

```php
 *
 * Va en cola para que la pantalla «¿Olvidaste tu contraseña?» responda igual
 * conteste o no el SMTP (si la respuesta dependiera del envío, un correo que
 * falla delataría que la cuenta existe). Y va CIFRADA: el testigo no puede
 * quedar legible en Redis mientras espera ni en «failed_jobs» si el envío
 * falla. «AfterCommit»: nunca sale un enlace de una transacción deshecha. La
 * cola la atiende el servicio «worker» (docker-compose*.yml, supervisord).
```

Nada más cambia: `$url` pública y `$token` privada readonly se serializan y deserializan sin problema; el payload entero viaja cifrado.

**Verde:** el mismo comando → `Tests: 7 passed`.

**Commit:**
```
git commit --only -m "security(auth): el correo de recuperación sale por la cola, cifrado y tras confirmar la transacción" -- app/Notifications/Auth/RestablecerContrasenaNotification.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php
```

**Aceptación:** los 7 tests verdes; `grep -n "ShouldQueue;" app/Notifications/Auth/RestablecerContrasenaNotification.php` no devuelve nada (solo `ShouldQueueAfterCommit`); `git status --short` muestra únicamente `.githooks/strix-guard.sha256` modificado.

## Tarea 2: el registro de accesos anota el rechazo por tope de la recuperación

**Archivos:** modificar `app/Listeners/RegistrarAcceso.php`, `tests/Feature/RegistroDeAccesosTest.php`.

### Tests primero

En `tests/Feature/RegistroDeAccesosTest.php` añadir el import `use App\Listeners\RegistrarAcceso;` (primero, alfabético) y, al final del archivo:

```php
it('deja constancia del rechazo por tope de la recuperación con la huella y sin el correo ni la IP', function () {
    // Se aceptó a sabiendas que un tercero pueda agotarle el cupo de
    // recuperación a otra cuenta: la contrapartida es poder verlo después.
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    app(RegistrarAcceso::class)->alToparRecuperacion('  Quien@Ejemplo.cl ');

    $registro = Activity::query()->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)->first();

    expect($registro)->not->toBeNull('no quedó registrado el rechazo por tope')
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($registro->properties->has('ip_hash'))->toBeTrue()
        ->and(mb_strtolower($registro->properties->toJson()))->not->toContain('ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('127.0.0.1');
});

it('el rechazo por tope con un correo de solo espacios se registra sin clave de cuenta', function () {
    app(RegistrarAcceso::class)->alToparRecuperacion("\u{00A0}");

    $registro = Activity::query()->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->has('cuenta_hash'))->toBeFalse()
        ->and($registro->properties->has('ip_hash'))->toBeTrue();
});
```

**Rojo:** `verificar.sh pest tests/Feature/RegistroDeAccesosTest.php` → `Tests: 2 failed, 11 passed`, con `Error: Undefined constant App\Listeners\RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE` (o `Call to undefined method …::alToparRecuperacion()`).

### Implementación

En `app/Listeners/RegistrarAcceso.php`, dentro de la clase, antes del constructor:

```php
    /** La descripción con la que queda en «activity_log» un rechazo por tope. */
    public const RECUPERACION_RECHAZADA_POR_TOPE = 'recuperación rechazada por tope';
```

Después de `alSalir()` y antes de `contexto()`:

```php
    /**
     * La recuperación de contraseña rechazó una solicitud porque la cuenta ya
     * agotó su cupo de la hora (ver SolicitarRecuperacion). Se anota porque se
     * aceptó a sabiendas que un tercero pueda agotarle el cupo a otra persona:
     * la contrapartida es poder verlo después. Como en «alFallar», la huella de
     * la cuenta y de la dirección; nunca el correo ni la IP.
     */
    public function alToparRecuperacion(string $correo): void
    {
        $propiedades = $this->contexto();

        try {
            $propiedades['cuenta_hash'] = HuellaDeCuenta::paraRegistro($correo);
        } catch (\InvalidArgumentException) {
            // Correo vacío tras normalizar: nada que correlacionar.
        }

        activity()
            ->withProperties($propiedades)
            ->log(self::RECUPERACION_RECHAZADA_POR_TOPE);
    }
```

Añadir una frase al docblock de la clase, tras la línea 19: ` * También anota cuándo la recuperación de contraseña rechazó una solicitud por tope (alToparRecuperacion).`

**Verde:** mismo comando → `Tests: 13 passed`.

**Commit:**
```
git commit --only -m "security(auditoria): el registro de accesos anota el rechazo por tope de la recuperación con la huella de la cuenta" -- app/Listeners/RegistrarAcceso.php tests/Feature/RegistroDeAccesosTest.php
```

**Aceptación:** 13 verdes; en el nuevo método no aparece la palabra `email` ni `$correo` fuera de la llamada a `HuellaDeCuenta::paraRegistro`.

## Tarea 3: el cupo se gasta solo cuando el correo sale; tope con Timebox y registro; fallo de envío neutro

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`, `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

### Test primero: contenido COMPLETO de `tests/Feature/TopePorCuentaEnRecuperacionTest.php`

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Listeners\RegistrarAcceso;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Carbon\CarbonInterval;
use Filament\Facades\Filament;
use Illuminate\Cache\ArrayStore;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Sleep;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;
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
 * cuenta existe ni si está limitada. Ni por el texto ni por el reloj.
 *
 * El cupo se gasta SOLO cuando el correo sale de verdad: lo que el broker
 * frena, lo que no tiene cuenta, lo que no puede entrar al panel y lo que no
 * se pudo encolar no se cobra. Antes, tres pulsaciones seguidas dejaban a la
 * persona una hora sin recuperación con un solo correo recibido.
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

    $this->otraCuenta = User::factory()->create(['email' => 'beto@ejemplo.invalid']);
    $this->otraCuenta->assignRole($rol);
});

afterEach(function () {
    foreach (['ana@ejemplo.invalid', 'beto@ejemplo.invalid', 'nadie@ejemplo.invalid'] as $correo) {
        RateLimiter::clear(SolicitarRecuperacion::llaveDeCuenta($correo));
    }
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

function llaveDe(string $correo): string
{
    return SolicitarRecuperacion::llaveDeCuenta($correo);
}

/**
 * Tres correos de verdad a la misma cuenta, cada uno desde otra dirección y
 * con el minuto del broker ya pasado: deja el cupo de la hora agotado.
 */
function agotarElCupoDe(string $correo): void
{
    foreach (range(1, SolicitarRecuperacion::SOLICITUDES_POR_HORA) as $i) {
        test()->travel(61)->seconds();
        solicitarRecuperacionDesde("10.0.0.{$i}", $correo);
    }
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

it('una cuenta que no existe no recibe nada, no gasta cupo y la pantalla responde exactamente igual', function () {
    $sinCuenta = solicitarRecuperacionDesde('10.0.0.1', 'nadie@ejemplo.invalid');

    Notification::assertNothingSent();

    expect(RateLimiter::attempts(llaveDe('nadie@ejemplo.invalid')))->toBe(0);

    $conCuenta = solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($sinCuenta['pantalla'])->toBe($conCuenta['pantalla'])
        ->and($sinCuenta['formulario'])->toBe($conCuenta['formulario']);
});

it('el freno de un minuto del broker tampoco se delata: misma pantalla, sin segundo correo y sin gastar cupo', function () {
    $primera = solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');
    $segunda = solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($segunda['pantalla'])->toBe($primera['pantalla'])
        ->and($segunda['pantalla']['title'])->not->toBe(__('passwords.throttled'))
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(1);
});

it('tres solicitudes en menos de un minuto mandan un solo correo y gastan un solo lugar del cupo', function () {
    // El broker no emite dos testigos en un minuto: la segunda y la tercera no
    // mandan nada, y lo que no se manda no se cobra.
    solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');
    solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');
    solicitarRecuperacionDesde('10.0.0.3', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(1);

    // Y a la persona le quedan sus dos correos de la hora.
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.4', 'ana@ejemplo.invalid');
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.5', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    expect(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(3);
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

it('el freno por dirección de origen sigue vivo, va antes que el tope por cuenta y no gasta cupo de nadie', function () {
    solicitarRecuperacionDesde('10.0.0.7', 'ana@ejemplo.invalid');
    solicitarRecuperacionDesde('10.0.0.7', 'nadie@ejemplo.invalid');
    $tercera = solicitarRecuperacionDesde('10.0.0.7', 'beto@ejemplo.invalid');

    // Filament corta la tercera del mismo origen en un minuto (rateLimit(2)),
    // antes de la validación y del tope: Beto no recibe correo y su cupo queda
    // entero. La cuenta inexistente tampoco gastó nada.
    expect($tercera['pantalla']['status'])->toBe('danger')
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(1)
        ->and(RateLimiter::attempts(llaveDe('nadie@ejemplo.invalid')))->toBe(0)
        ->and(RateLimiter::attempts(llaveDe('beto@ejemplo.invalid')))->toBe(0);

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);
    Notification::assertNotSentTo($this->otraCuenta, RestablecerContrasenaNotification::class);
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

/**
 * Dos peticiones a la vez NO pueden pasar las dos.
 *
 * Contar el cupo y gastarlo tienen que ser una sola operación. Acá se
 * simula la otra petición: alguien tiene el candado de esta cuenta tomado.
 * La que llega después no puede contar, no puede mandar correo y responde lo
 * mismo que siempre —nadie tiene que enterarse de que hubo una carrera.
 */
it('una petición que no alcanza el candado no manda correo y responde igual', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    // Otra petición en vuelo tiene el candado de esta cuenta tomado.
    $candado = Cache::lock(SolicitarRecuperacion::candadoDeCuenta($llave), 30);

    expect($candado->get())->toBeTrue('el candado de la otra petición se tomó');

    $respuesta = solicitarRecuperacionDesde('10.0.0.21', 'ana@ejemplo.invalid');

    Notification::assertNothingSent();

    expect($respuesta['pantalla']['status'])->toBe('success')
        ->and(RateLimiter::attempts($llave))->toBe(0);

    $candado->release();
});

/**
 * Un correo que no es utilizable no gasta nada.
 *
 * El formulario sigue pidiendo un correo de verdad: es la única validación
 * que hay. Lo que se comprueba acá es que una petición que no pasa esa
 * validación no toca el cupo de la cuenta ni manda nada, y que después una
 * solicitud de verdad todavía tiene su lugar entero.
 */
it('un correo que no pasa la validación no gasta el cupo ni manda correo', function () {
    // El freno por origen de Filament cuenta dos por minuto y desde el
    // 127.0.0.1 de la batería: se deja pasar para poder medir el tope por
    // cuenta y no el de origen.
    $this->travel(61)->seconds();

    Livewire::test(SolicitarRecuperacion::class)
        ->call('request')
        ->assertHasFormErrors(['email']);

    Notification::assertNothingSent();

    expect(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta(null)))->toBe(0);

    $this->travel(61)->seconds();

    Livewire::test(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'no-es-un-correo'])
        ->call('request')
        ->assertHasFormErrors(['email']);

    Notification::assertNothingSent();

    expect(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('no-es-un-correo')))->toBe(0);

    // Y una solicitud de verdad sigue con su cupo entero.
    $this->travel(61)->seconds();

    $respuesta = solicitarRecuperacionDesde('10.0.0.22', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($respuesta['pantalla']['status'])->toBe('success');
});

/**
 * El reloj tampoco delata nada.
 *
 * El broker de Laravel envuelve su trabajo en un Timebox de duración fija
 * («auth.timebox_duration»): una cuenta inexistente tarda lo mismo que una
 * aceptada. La rama del tope alcanzado no llega al broker, así que la pantalla
 * tiene que poner el mismo Timebox; sin él, responder «al instante» diría «la
 * cuenta existe y está limitada». Con Sleep::fake() no se duerme de verdad: se
 * registra cuánto se habría dormido en cada rama.
 */
it('el tope alcanzado y la cuenta inexistente tardan lo mismo que una solicitud aceptada', function () {
    agotarElCupoDe('ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $duracion = SolicitarRecuperacion::duracionDelTimebox();
    $comoElBroker = fn (CarbonInterval $dormido): bool => $dormido->totalMicroseconds >= $duracion / 2
        && $dormido->totalMicroseconds <= $duracion;

    // Referencia: una solicitud aceptada pasa por el Timebox del broker.
    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.11', 'beto@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    // Tope alcanzado: no llega al broker, así que el Timebox lo pone la pantalla.
    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.12', 'ana@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    // Cuenta inexistente: el broker la frena dentro de su propio Timebox.
    Sleep::fake();
    solicitarRecuperacionDesde('10.0.0.13', 'nadie@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);
    Notification::assertSentToTimes($this->otraCuenta, RestablecerContrasenaNotification::class, 1);
});

/**
 * Que un tercero pueda agotarle el cupo a otra cuenta se aceptó como
 * compromiso del requisito. La contrapartida es poder verlo: cada rechazo por
 * tope queda en el registro de actividad con la huella de la cuenta —la misma
 * de «ingreso fallido»—, nunca con el correo.
 */
it('el rechazo por tope queda en el registro de actividad con la huella de la cuenta y sin el correo', function () {
    agotarElCupoDe('ana@ejemplo.invalid');

    expect(Activity::query()->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)->count())->toBe(0);

    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.4', 'Ana@Ejemplo.invalid');

    $registro = Activity::query()->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)->first();

    expect($registro)->not->toBeNull('el rechazo por tope no quedó registrado')
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'))
        ->and($registro->properties->has('ip_hash'))->toBeTrue()
        ->and(mb_strtolower($registro->properties->toJson()))->not->toContain('ejemplo.invalid');
});

/**
 * Si el correo no se puede encolar ni enviar, la pantalla no puede decirlo:
 * un 500 solo para las cuentas que existen es un oráculo de existencia. Se
 * responde lo de siempre, no se gasta cupo —la persona no recibió nada— y en
 * el registro queda el fallo con la huella, sin el correo, aunque el servidor
 * de correo lo haya devuelto en su mensaje.
 */
it('si el correo no se puede encolar ni enviar, la pantalla responde igual, no se gasta cupo y el registro no lleva el correo', function () {
    Log::spy();
    Notification::shouldReceive('send')
        ->once()
        ->andThrow(new RuntimeException('550 <ana@ejemplo.invalid> rechazado por el servidor'));

    $conFallo = solicitarRecuperacionDesde('10.0.0.31', 'ana@ejemplo.invalid');

    expect($conFallo['pantalla']['status'])->toBe('success')
        ->and($conFallo['pantalla']['title'])->toBe(__('passwords.sent'))
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(0);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(function (string $mensaje, array $contexto): bool {
            $escrito = mb_strtolower($mensaje.' '.json_encode($contexto, JSON_UNESCAPED_UNICODE));

            return ! str_contains($escrito, 'ejemplo.invalid')
                && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
                && ($contexto['excepcion'] ?? null) === RuntimeException::class;
        });
});
```

**Rojo:** `verificar.sh pest tests/Feature/TopePorCuentaEnRecuperacionTest.php` → `Tests: 7 failed, 7 passed`. Fallan: «cuenta que no existe…» (`attempts` 1 ≠ 0), «freno de un minuto del broker…» (2 ≠ 1), «tres solicitudes en menos de un minuto…» (1 esperado, 3 real), «freno por dirección de origen…» (`nadie` 1 ≠ 0), «tardan lo mismo…» (`Call to undefined method …::duracionDelTimebox()`), «rechazo por tope queda en el registro…» (`$registro` nulo), «si el correo no se puede encolar…» (`RuntimeException` sin capturar). Los otros 7 siguen verdes.

### Implementación: contenido COMPLETO de `app/Filament/Pages/Auth/SolicitarRecuperacion.php`

```php
<?php

declare(strict_types=1);

namespace App\Filament\Pages\Auth;

use App\Listeners\RegistrarAcceso;
use App\Models\User;
use App\Support\Seguridad\HuellaDeCuenta;
use DanHarrin\LivewireRateLimiting\Exceptions\TooManyRequestsException;
use Filament\Auth\Notifications\ResetPassword as ResetPasswordNotification;
use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;
use Filament\Facades\Filament;
use Filament\Models\Contracts\FilamentUser;
use Illuminate\Auth\Events\PasswordResetLinkSent;
use Illuminate\Contracts\Auth\CanResetPassword;
use Illuminate\Contracts\Cache\LockTimeoutException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Timebox;
use SensitiveParameter;
use Throwable;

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
 * después la validación del formulario; después el tope por cuenta; después el
 * broker; y el cupo se gasta al FINAL, solo si el correo salió de verdad. Lo
 * que corta el origen o la validación, lo que frena el broker (testigo de hace
 * menos de un minuto), lo que no tiene cuenta, lo que no puede entrar al panel
 * y lo que no se pudo encolar NO gasta cupo: cobrar antes de enviar dejaba a
 * una persona una hora sin recuperación tras tres pulsaciones seguidas y un
 * solo correo recibido.
 *
 * La respuesta es SIEMPRE la de una solicitud aceptada. Con el tope alcanzado,
 * con una cuenta que no existe, con un testigo reciente (RESET_THROTTLED) o con
 * un fallo al encolar el correo, la pantalla muestra el mismo aviso y vacía el
 * formulario igual: distinguir los casos diría si la cuenta existe o si está
 * limitada. El de fábrica sí los distinguía («passwords.user»,
 * «passwords.throttled»). Y el reloj tampoco distingue: el broker envuelve su
 * trabajo en un Timebox («auth.timebox_duration»), y la rama del tope, que no
 * llega al broker, pone el suyo de la misma duración.
 *
 * La llave de la caché es la huella canónica de la cuenta —la misma del
 * ingreso, ver Ingresar::llaveDeCuenta y HuellaDeCuenta— con el prefijo
 * «recuperacion:»: ningún correo en claro en la caché, y «Ana@…» y «ana@…»
 * gastan el mismo cupo. El tope NO depende de «seguridad.limitar_intentos»:
 * rige también en local y en la batería, igual que el freno de origen de
 * Filament.
 *
 * Contar el cupo, pedir el envío y gastar el lugar ocurren bajo un candado,
 * porque «¿ya llegó al tope?» y «gastá un lugar» tienen que ser una sola
 * operación: separadas, dos peticiones simultáneas de la misma cuenta pueden
 * ver el mismo contador y pasar las dos. El tope se cumpliría en el papel y no
 * en la realidad.
 *
 * Que un tercero pueda agotarle el cupo a otra cuenta se aceptó como
 * compromiso del requisito; a cambio, cada rechazo por tope queda en el
 * registro de actividad con la huella de la cuenta (RegistrarAcceso), para
 * poder verlo.
 */
class SolicitarRecuperacion extends RequestPasswordReset
{
    public const SOLICITUDES_POR_HORA = 3;

    public const VENTANA_EN_SEGUNDOS = 3600;

    public const PREFIJO = 'recuperacion:';

    /**
     * Cuánto vive el candado de la cuenta si el proceso muere con él tomado.
     * Tiene que aguantar contar el cupo, el broker entero (su Timebox de
     * «auth.timebox_duration» y la escritura del testigo), encolar el correo
     * y gastar el lugar.
     */
    public const VIDA_DEL_CANDADO = 10;

    /**
     * Cuánto espera una petición por el candado antes de rendirse. Si se
     * rinde, no manda correo: la respuesta es la misma de siempre.
     */
    public const ESPERA_DEL_CANDADO = 3;

    /**
     * Estados propios del callback del broker. Nunca llegan a la pantalla:
     * solo deciden que NO se gasta cupo. Distintos de los de Password::* para
     * que ningún «__($status)» los traduzca.
     */
    public const SIN_ACCESO_AL_PANEL = 'recuperacion.sin_acceso_al_panel';

    public const FALLO_DE_ENVIO = 'recuperacion.fallo_de_envio';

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

        try {
            // El candado hace que «contar», «enviar» y «gastar» sean una sola
            // operación. Sin él, dos peticiones simultáneas de la misma cuenta
            // pueden ver el mismo contador y pasar las dos.
            Cache::lock(static::candadoDeCuenta($llave), self::VIDA_DEL_CANDADO)
                ->block(self::ESPERA_DEL_CANDADO, function () use ($llave, $data): void {
                    if (RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
                        $this->rechazarPorTope($data);

                        return;
                    }

                    // Solo lo que salió de verdad se cobra: el broker devuelve
                    // RESET_LINK_SENT únicamente cuando el callback encoló el
                    // correo; INVALID_USER, RESET_THROTTLED y los estados
                    // propios de abajo no gastan cupo.
                    if ($this->enviarElCorreo($data) === Password::RESET_LINK_SENT) {
                        RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS);
                    }
                });
        } catch (LockTimeoutException) {
            // Otra petición tiene el candado: el cupo de esta cuenta se está
            // gastando ahora mismo. No se manda correo, pero la respuesta es
            // la de siempre, para no decir nada sobre lo que está pasando.
        }

        $this->getSentNotification(Password::RESET_LINK_SENT)?->send();

        $this->form->fill();
    }

    /**
     * El envío de fábrica: el broker, el callback que arma el correo
     * institucional y el evento. Devuelve el estado del broker, que acá solo
     * sirve para decidir si se gasta cupo: la pantalla responde siempre igual.
     *
     * @param  array<string, mixed>  $data
     */
    private function enviarElCorreo(array $data): string
    {
        return Password::broker(Filament::getAuthPasswordBroker())->sendResetLink(
            $this->getCredentialsFromFormData($data),
            function (CanResetPassword $user, #[SensitiveParameter] string $token): ?string {
                $panel = Filament::getCurrentOrDefaultPanel();

                if ($panel === null || (($user instanceof FilamentUser) && (! $user->canAccessPanel($panel)))) {
                    return self::SIN_ACCESO_AL_PANEL;
                }

                \assert($user instanceof User, 'el proveedor de usuarios del panel entrega App\Models\User');

                $notification = app(ResetPasswordNotification::class, ['token' => $token]);
                $notification->url = Filament::getResetPasswordUrl($token, $user);

                try {
                    // La notificación va en cola (RestablecerContrasenaNotification):
                    // acá solo se encola. Si Redis no está —o, en «sync», el SMTP—,
                    // la pantalla no puede decirlo: un 500 solo para las cuentas
                    // que existen es un oráculo de existencia.
                    $user->notify($notification);
                } catch (Throwable $excepcion) {
                    $this->registrarFalloDeEnvio($user, $excepcion);

                    return self::FALLO_DE_ENVIO;
                }

                event(new PasswordResetLinkSent($user));

                // null → el broker devuelve RESET_LINK_SENT.
                return null;
            },
        );
    }

    /**
     * La rama del tope alcanzado: no se manda nada ni se gasta nada, pero
     * tarda lo mismo que el broker y deja constancia en el registro de
     * actividad —con la huella, nunca con el correo—.
     *
     * @param  array<string, mixed>  $data
     */
    private function rechazarPorTope(array $data): void
    {
        (new Timebox)->call(function () use ($data): void {
            $correo = $data['email'] ?? null;

            if (is_string($correo)) {
                app(RegistrarAcceso::class)->alToparRecuperacion($correo);
            }
        }, static::duracionDelTimebox());
    }

    /**
     * Lo que dura el Timebox del broker (PasswordBrokerManager lee la misma
     * clave): la rama del tope tiene que tardar exactamente eso.
     */
    public static function duracionDelTimebox(): int
    {
        return (int) config('auth.timebox_duration', 200000);
    }

    /**
     * El correo no se pudo encolar ni enviar. Queda en el registro con la huella
     * de la cuenta y la clase de la excepción; el mensaje va con las casillas
     * tapadas, porque un servidor de correo suele devolver la dirección en su
     * respuesta («550 <ana@…> rechazado»).
     */
    private function registrarFalloDeEnvio(User $user, Throwable $excepcion): void
    {
        $contexto = [
            'excepcion' => $excepcion::class,
            'detalle' => preg_replace('/\S+@\S+/u', '[correo]', $excepcion->getMessage()) ?? '[detalle no legible]',
        ];

        try {
            $contexto['cuenta_hash'] = HuellaDeCuenta::paraRegistro($user->getEmailForPasswordReset());
        } catch (\InvalidArgumentException) {
            // Correo vacío tras normalizar: nada que correlacionar.
        }

        Log::warning(
            'Recuperación de contraseña: el correo no se pudo encolar ni enviar. La pantalla respondió como siempre y no se gastó cupo.',
            $contexto,
        );
    }

    /**
     * La llave del tope por cuenta. Pública y estática para que la batería la
     * limpie y para que cualquier otra puerta de solicitud sume al mismo cupo.
     */
    public static function llaveDeCuenta(mixed $correo): string
    {
        return Ingresar::llaveDeCuenta($correo, self::PREFIJO);
    }

    /**
     * El nombre del candado de la cuenta. Va aparte de la llave del contador
     * —que es el nombre de una entrada de la caché— porque el candado es otra
     * cosa: un candado de la caché. Y va con la huella adentro, nunca con el
     * correo en claro.
     */
    public static function candadoDeCuenta(string $llave): string
    {
        return 'tope:'.$llave;
    }
}
```

Contratos que no cambian: `SOLICITUDES_POR_HORA = 3`, `VENTANA_EN_SEGUNDOS = 3600`, `PREFIJO`, `llaveDeCuenta()`, `candadoDeCuenta()`, el candado y sus tiempos, la respuesta única (`getSentNotification(Password::RESET_LINK_SENT)` + `form->fill()`).

**Verde:** `verificar.sh pest tests/Feature/TopePorCuentaEnRecuperacionTest.php` → `Tests: 14 passed`. Después `verificar.sh todo` → Pint sin archivos en `FAIL` (código 0), PHPStan `[OK] No errors`, Pest `Tests: N passed` con `0 failed` (N = 14 + 3 + 4 + 13 + los totales actuales de `LlaveDeCuentaDelLimitadorTest`, `LimiteDeIntentosDelPanelTest` y `UnaSolaPuertaDeAccesoTest`, que no cambian).

**Commit:**
```
git commit --only -m "security(auth): el cupo de recuperación se gasta solo cuando el correo sale, y el tope tarda y responde igual que una solicitud aceptada" -- app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/TopePorCuentaEnRecuperacionTest.php
```

**Aceptación:** los tres bloques de `verificar.sh todo` en verde en `verificacion.txt`; en `SolicitarRecuperacion.php` la única llamada a `RateLimiter::hit` está dentro del `if (… === Password::RESET_LINK_SENT)`; `tooManyAttempts` y `hit` siguen dentro del mismo `Cache::lock()->block()`; no aparece `Password::RESET_THROTTLED` ni `getFailureNotification` en el archivo; `grep -c "duracionDelTimebox" app/Filament/Pages/Auth/SolicitarRecuperacion.php` ≥ 2.

## Tarea 4: CHANGELOG

**Archivo:** modificar `CHANGELOG.md`, bajo `## Sin publicar` → `### Seguridad`, reemplazar la viñeta de las líneas 81-89 («**Pedir el correo de recuperación…**» hasta «…`TopePorCuentaEnRecuperacionTest.php`.») por:

```markdown
- **Pedir el correo de recuperación de contraseña tiene tope por cuenta**: tres solicitudes
  por hora por cuenta canónica, venga de la dirección que venga, sumado al freno por origen de
  Filament (dos por minuto) y al minuto del broker de Laravel, que no impedían bombardear una
  casilla desde muchas IP. Lo aplica `App\Filament\Pages\Auth\SolicitarRecuperacion`, montada con
  `->passwordReset(requestAction: …)`; la llave de la caché es la misma huella canónica del
  limitador de ingreso con prefijo `recuperacion:` (ningún correo en claro). La pantalla responde
  SIEMPRE como una solicitud aceptada —tope alcanzado, cuenta inexistente o testigo reciente—:
  la de fábrica mostraba «No encontramos ningún usuario…» y revelaba qué cuentas existen.
  Tras la auditoría cruzada con los repos hermanos (2026-10-31): el cupo se gasta SOLO cuando el
  correo sale de verdad —ni el minuto del broker, ni una cuenta inexistente o sin acceso al panel,
  ni un fallo del envío lo gastan; antes tres pulsaciones seguidas dejaban una hora sin recuperación
  con un solo correo recibido—; contar, enviar y gastar siguen bajo el candado por cuenta; el tope
  alcanzado pasa por un `Timebox` de la misma duración que el broker (`auth.timebox_duration`) para
  no delatarse por el reloj; y el rechazo por tope queda en el registro de actividad («recuperación
  rechazada por tope», con `cuenta_hash` e `ip_hash`, nunca el correo), porque se aceptó a sabiendas
  que un tercero pueda agotarle el cupo a otra cuenta y hay que poder verlo. El correo sale por la
  cola (`ShouldQueueAfterCommit`) para que la pantalla no dependa del SMTP, y va cifrado
  (`ShouldBeEncrypted`): ni Redis ni `failed_jobs` guardan el testigo legible. Un fallo al encolar o
  enviar se registra sin el correo en claro y la pantalla responde igual. Lo cobran
  `tests/Feature/TopePorCuentaEnRecuperacionTest.php` y `tests/Feature/SecretosFueraDeLaColaTest.php`.
```

**Verificación:** `git diff --stat` muestra solo `CHANGELOG.md`; no hay test que lo cubra.

**Commit:**
```
git commit --only -m "docs(changelog): el cupo de recuperación se cobra al enviar, el correo va por cola cifrada y el tope queda registrado" -- CHANGELOG.md
```

**Aceptación:** `git log --oneline -4` muestra los cuatro commits de este plan en orden; `git status --short` muestra solo ` M .githooks/strix-guard.sha256`; ningún commit contiene `Co-Authored-By` ni `noreply@anthropic.com`; no hubo `push`.

## Fuera de alcance

- **No tocar:** `app/Filament/Pages/Auth/Ingresar.php`, `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Models/User.php`, `app/Providers/AppServiceProvider.php`, `app/Providers/Filament/AdminPanelProvider.php`, `app/Notifications/SystemNotification.php`, `app/Notifications/Auth/BienvenidaUsuarioNotification.php`, `lang/es/passwords.php`, `config/*`, `.env.example`, `routes/*`, `docker-compose*.yml`, `docker/supervisord.conf`, `Dockerfile`, `.githooks/*` (incluido el `strix-guard.sha256` sucio: no se commitea ni se revierte), `vendor/*`, `e2e/*`, `phpunit.xml`, `phpstan.neon`.
- **No cambiar** el número 3 ni la ventana de 3600 s, ni el prefijo `recuperacion:`, ni el candado (nombre, vida 10 s, espera 3 s).
- **No agregar** una devolución de cupo (`RateLimiter::decrement`) ni mover el `hit` fuera del candado.
- **No tocar** el enlace mágico ni ninguna otra puerta de correo (bienvenida, MFA) ni la pantalla de restablecer (`resetAction`).
- **No implementar** `ShouldQueue` a secas ni quitar `ShouldBeEncrypted`: la cola solo se admite cifrada.
- **No publicar:** sin `push`, sin PR, sin merge, sin `stash`, `checkout` ni `reset`. Sin bases de datos reales: solo la MariaDB desechable del script.

PLAN_LISTO
