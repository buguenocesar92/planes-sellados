## Diagnóstico

- El repo usa PHP 8.4, Laravel 13, Filament 5.10, Pest 4.7 y PHPUnit 12 (`composer.json:14-47`).
- `sesion` no está instalado. La rama actual es `bugfix/claude-correo-en-log-2026-10-29`, `HEAD 7dd4d2a`.
- Existe una modificación ajena en `.env.example`; no debe leerse, restaurarse, incluirse ni tocarse.
- La notificación ya cumple cola cifrada y `afterCommit` (`app/Notifications/Auth/RestablecerContrasenaNotification.php:28-39`).
- El bind de Filament ya conserva `string $token` (`app/Providers/AppServiceProvider.php:87-94`).
- El registro de rechazo ya guarda huella, IP, dispositivo y fecha (`app/Listeners/RegistrarAcceso.php:63-90`, `105-116`).
- La pantalla ya usa `Timebox`, `tooManyAttempts()` solo como corte, `RateLimiter::hit()` como decisión, devolución de cupo y respuesta neutra (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:62-172`).
- La prueba de cola ya contiene `Mail::fake()` y `Mail::assertNothingSent()` (`tests/Feature/CorreoDeRecuperacionVaPorColaTest.php:17-42`).
- Las pruebas de registro ya comprueban `dispositivo` y `cuando` (`tests/Feature/RegistroDeAccesosTest.php:111-152`).
- La prueba pendiente sigue simulando artificialmente el retorno de `hit()` (`tests/Feature/TopeDeRecuperacionPorCuentaTest.php:251-270`); no prueba procesos concurrentes ni un store compartido.
- `CHANGELOG.md` fue modificado por los commits `a0c5084` y `f4da1c5`; no debe formar parte del paquete de esta tarea.
- La salida final existente solo tiene `66 passed` (`verificacion.txt:5504-5505`), sin los marcadores explícitos `0 failed` y `risky 0`.

## Cambios al plan

- `.env.example` se conserva literalmente. Entregar un `git status` totalmente limpio es incompatible con la instrucción de no tocar cambios ajenos. La comprobación final debe aceptar que aparezca únicamente esa modificación previa.
- `CHANGELOG.md` queda fuera del alcance y se excluirá mediante una lista blanca de rutas al generar `diff.patch`; no basta con comprobar `git diff HEAD`.
- La prueba artificial de atomicidad se reemplaza por ocho procesos reales usando `Concurrency::driver('process')` y Redis compartido. No se añade dependencia porque Laravel 13 ya incluye el driver de procesos y el proyecto ya instala `symfony/process`.
- El verificador agregará explícitamente `0 failed` y `risky 0`, y `verificacion.txt` se regenerará desde cero para que no mezcle ejecuciones históricas rojas con la ejecución final verde.

## Tarea 1: Mantener el correo cifrado, encolado y posterior al commit

Archivos exactos:

- `app/Notifications/Auth/RestablecerContrasenaNotification.php`: no modificar.
- `app/Providers/AppServiceProvider.php`: no modificar.
- `tests/Feature/SecretosFueraDeLaColaTest.php`: conservar.
- `tests/Feature/CorreoRestablecerContrasenaTest.php`: conservar.
- `tests/Feature/CorreosDeCuentaTest.php`: conservar.
- `tests/Feature/CorreoDeRecuperacionVaPorColaTest.php`: conservar exactamente la protección contra envío síncrono.

El contrato obligatorio continúa siendo:

```php
class RestablecerContrasenaNotification extends SystemNotification implements ShouldBeEncrypted, ShouldQueue
{
    public string $url = '';

    public function __construct(private readonly string $token)
    {
        $this->afterCommit();
    }
}
```

No cambiar:

- el constructor;
- `toMail()`;
- el bind de `AppServiceProvider`;
- `User`;
- `SolicitarRecuperacion`.

Test completo:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Notifications\SendQueuedNotifications;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Queue;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('el correo de recuperación se encola cifrado y tras el commit, no se manda en la petición', function () {
    Queue::fake();
    Mail::fake();

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $usuario = User::factory()->create([
        'email' => 'funcionaria@ejemplo.invalid',
    ]);
    $usuario->assignRole($rol);

    Livewire::test(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'funcionaria@ejemplo.invalid'])
        ->call('request')
        ->assertHasNoFormErrors();

    Queue::assertPushed(SendQueuedNotifications::class, function (SendQueuedNotifications $trabajo): bool {
        return $trabajo->notification instanceof RestablecerContrasenaNotification
            && $trabajo->shouldBeEncrypted === true
            && $trabajo->afterCommit === true;
    });

    Queue::assertPushed(SendQueuedNotifications::class, 1);
    Mail::assertNothingSent();
});
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php
```

Salida esperada:

```text
Tests: 12 passed
0 failed
risky 0
```

Criterios de aceptación:

- La notificación implementa `ShouldQueue` y `ShouldBeEncrypted`.
- El constructor llama a `afterCommit()`.
- El trabajo es `SendQueuedNotifications`.
- `Mail::assertNothingSent()` pasa.
- El enlace sigue firmado y usa la notificación municipal.
- No se modifica ningún archivo de aplicación de esta tarea.

## Tarea 2: Conservar el registro de rechazos y probar todos sus campos

Archivos exactos:

- `app/Listeners/RegistrarAcceso.php`: no modificar.
- `tests/Feature/RegistroDeAccesosTest.php`: conservar las aserciones completas.

El contrato debe continuar exactamente así:

```php
public function alRechazarRecuperacion(mixed $correo): void
{
    activity()
        ->withProperties($this->contexto() + $this->huellaDeCuenta($correo))
        ->log('recuperación rechazada por tope');
}

/**
 * @return array{cuenta_hash?: string}
 */
private function huellaDeCuenta(mixed $correo): array
{
    if (! is_string($correo)) {
        return [];
    }

    try {
        return ['cuenta_hash' => HuellaDeCuenta::paraRegistro($correo)];
    } catch (InvalidArgumentException) {
        return [];
    }
}
```

Test completo para correo textual:

```php
it('deja constancia de una recuperación rechazada por tope con la huella y sin el correo', function () {
    $this->travelTo('2026-10-31 10:00:00');
    request()->headers->set('User-Agent', 'Mozilla/5.0 (X11; Linux x86_64)');
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    app(RegistrarAcceso::class)->alRechazarRecuperacion('  Quien@Ejemplo.cl ');

    $registro = Activity::query()
        ->where('description', 'recuperación rechazada por tope')
        ->first();

    expect($registro)->not->toBeNull('no se registró el rechazo')
        ->and($registro->properties['cuenta_hash'])
        ->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($registro->properties['ip_hash'])->not->toBeEmpty()
        ->and($registro->properties['dispositivo'])->toBe('computador')
        ->and($registro->properties['cuando'])->toBe('2026-10-31 10:00:00')
        ->and(mb_strtolower($registro->properties->toJson()))
        ->not->toContain('quien@')
        ->and($registro->properties->toJson())
        ->not->toContain('"cuenta"');
});
```

Test completo para entradas no textuales:

```php
it('una recuperación rechazada sin correo de texto se registra sin huella de cuenta', function (mixed $correo) {
    $this->travelTo('2026-10-31 10:00:00');
    request()->headers->set('User-Agent', 'Mozilla/5.0 (X11; Linux x86_64)');

    app(RegistrarAcceso::class)->alRechazarRecuperacion($correo);

    $registro = Activity::query()
        ->where('description', 'recuperación rechazada por tope')
        ->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->has('cuenta_hash'))->toBeFalse()
        ->and($registro->properties['ip_hash'])->not->toBeEmpty()
        ->and($registro->properties['dispositivo'])->toBe('computador')
        ->and($registro->properties['cuando'])->toBe('2026-10-31 10:00:00');
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'solo espacios' => ['   '],
    'arreglo' => [['no', 'es', 'texto']],
]);
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/RegistroDeAccesosTest.php
```

Salida esperada:

```text
Tests\Feature\RegistroDeAccesosTest PASS
Tests: 17 passed
0 failed
risky 0
```

Criterios de aceptación:

- Se registran `ip_hash`, `dispositivo` y `cuando`.
- Un correo textual produce `cuenta_hash`.
- `null`, vacío, espacios y arreglos no producen `cuenta_hash`.
- Nunca aparecen el correo crudo ni la propiedad `cuenta`.
- Las pruebas de ingresos y salidas permanecen verdes.

## Tarea 3: Sustituir la simulación por una prueba concurrente real del tope

Archivos exactos:

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`: no modificar.
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`: reemplazar únicamente la prueba artificial de `:251-270` y sus imports.

El flujo de producción debe conservarse:

```php
public function request(): void
{
    try {
        $this->rateLimit(2);
    } catch (TooManyRequestsException $excepcion) {
        $this->getRateLimitedNotification($excepcion)?->send();

        return;
    }

    $data = $this->form->getState();

    app(Timebox::class)->call(function () use ($data): void {
        $this->atender($data);
    }, self::PISO_EN_MICROSEGUNDOS);

    $this->getSentNotification(Password::RESET_LINK_SENT)?->send();
    $this->form->fill();
}
```

Dentro de `atender()` deben permanecer:

```php
if (RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
    $this->registrarRechazo($correo);

    return;
}
```

y la decisión real:

```php
if (RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS) > self::SOLICITUDES_POR_HORA) {
    $this->registrarRechazo($correoDeLaCuenta);

    return;
}
```

No modificar los valores `3`, `3600`, `2`, `recuperacion:` ni `200_000`.

Añadir el import:

```php
use Illuminate\Support\Facades\Concurrency;
```

Eliminar el import usado solo por la simulación:

```php
use Illuminate\Cache\RateLimiter as LimitadorDeCache;
```

Reemplazar completamente la prueba artificial por esta prueba contra ocho procesos y Redis compartido:

```php
it('decide por el incremento atómico real y autoriza como máximo tres envíos concurrentes', function () {
    config([
        'cache.default' => 'redis',
        'cache.limiter' => 'redis',
    ]);

    app('cache')->setDefaultDriver('redis');

    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    RateLimiter::clear($llave);

    $tareas = [];

    foreach (range(1, 8) as $indice) {
        $tareas[$indice] = function () use ($llave): int {
            config([
                'cache.default' => 'redis',
                'cache.limiter' => 'redis',
            ]);

            app('cache')->setDefaultDriver('redis');

            return RateLimiter::hit($llave, SolicitarRecuperacion::VENTANA_EN_SEGUNDOS);
        };
    }

    $golpes = Concurrency::driver('process')->run($tareas);

    $enviosAutorizados = collect($golpes)
        ->filter(fn (int $golpe): bool => $golpe <= SolicitarRecuperacion::SOLICITUDES_POR_HORA);

    expect($golpes)->toHaveCount(8)
        ->and($enviosAutorizados)->toHaveCount(3)
        ->and(max($golpes))->toBe(8)
        ->and(RateLimiter::attempts($llave))->toBe(8);
});
```

La prueba debe ejecutarse dentro del verificador, que crea el Redis desechable. No se permite reemplazar Redis por `array`, `Cache::fake()`, un mock de `RateLimiter` ni un retorno alterado manualmente.

La prueba anterior que ejecuta solicitudes Livewire secuenciales debe conservarse, porque es la que confirma que tres notificaciones reales salen y la cuarta se rechaza.

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```

Salida esperada:

```text
Tests\Feature\TopeDeRecuperacionPorCuentaTest PASS
Tests: 15 passed
0 failed
risky 0
```

Criterios de aceptación:

- Se ejecutan ocho procesos PHP concurrentes.
- Todos usan el mismo Redis y la misma llave de cuenta.
- Los retornos de `hit()` son valores reales, no simulados.
- Exactamente tres procesos quedan autorizados por el contrato `hit() <= 3`.
- Nunca se autorizan más de tres envíos concurrentes.
- Se conservan las pruebas de tres correos secuenciales, devolución de cupo, cuenta inexistente, respuesta neutra, `Timebox` y registro de rechazo.
- No se modifica el código de producción.

## Tarea 4: Regenerar la verificación y excluir artefactos ajenos

Archivos exactos:

- Actualizar fuera del repositorio:
  `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh`
- Regenerar fuera del repositorio:
  `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificacion.txt`
- Generar `diff.patch` únicamente con lista blanca.
- No modificar `CHANGELOG.md`.
- No leer ni tocar `.env.example`.

El verificador debe conservar:

```bash
set -euo pipefail

pid=$$
red="tope-${pid}"
db="mariadb-tope-${pid}"
redis="redis-tope-${pid}"
base="tope_${pid}_test"
```

Debe:

1. Crear una red, una MariaDB y un Redis desechables con nombres basados en el PID.
2. Generar valores efímeros en variables internas; nunca imprimirlos.
3. Ejecutar PHP, Pint, PHPStan y Pest dentro de la imagen Docker del stack con el checkout montado en `/app`.
4. Crear `/tmp/phpunit.xml` dentro del contenedor.
5. Ejecutar Pest contra los siete archivos del alcance.
6. Destruir los tres recursos mediante `trap ... EXIT`.
7. Comprobar explícitamente que no queda ningún contenedor ni red de esta ejecución.

Añadir al script una función de comprobación equivalente a esta:

```bash
pest_con_marcadores() {
    local salida
    salida="$(mktemp)"

    if ! correr "$cuerpo_pest" "$@" 2>&1 | tee "$salida"; then
        rm -f "$salida"
        return 1
    fi

    grep -Eq 'Tests:[[:space:]]+[0-9]+ passed' "$salida"
    ! grep -Eq 'Tests:.*[1-9][0-9]* failed' "$salida"
    ! grep -Eiq 'risky[[:space:]]+[1-9][0-9]*' "$salida"

    echo '0 failed'
    echo 'risky 0'

    rm -f "$salida"
}
```

Usar `pest_con_marcadores` tanto en el modo completo como en el modo `pest archivo...`.

Antes de la ejecución final, truncar los dos registros de verificación:

```bash
: > "$salida_repo"
: > "$salida_estado"
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh
```

Salida esperada:

```text
Tests: 66 passed (... assertions)
0 failed
risky 0
OK: no queda el contenedor desechable de esta corrida
OK: no queda el Redis desechable de esta corrida
OK: no queda la red propia
```

Para producir el parche, usar una lista blanca; nunca un diff amplio:

```bash
BASE=$(git merge-base HEAD origin/develop)

git diff --binary "$BASE"..HEAD -- \
  app/Filament/Pages/Auth/SolicitarRecuperacion.php \
  app/Listeners/RegistrarAcceso.php \
  app/Notifications/Auth/RestablecerContrasenaNotification.php \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php \
  tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
  > /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/diff.patch

! rg -n '(^|/)CHANGELOG\.md($|:)' \
  /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/diff.patch
```

Comprobación final del worktree, sin inspeccionar el contenido del archivo de entorno:

```bash
git status --short --untracked-files=all
git diff --name-only --cached -- \
  app/Filament/Pages/Auth/SolicitarRecuperacion.php \
  app/Listeners/RegistrarAcceso.php \
  app/Notifications/Auth/RestablecerContrasenaNotification.php \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php \
  tests/Feature/LlaveDeCuentaDelLimitadorTest.php
```

Resultado aceptable:

```text
 M .env.example
```

No se ejecutan `git restore`, `git checkout`, `git clean`, `git stash`, `rm` ni equivalentes sobre `.env.example`. No se hace commit, push, merge ni PR.

Criterios de aceptación:

- La verificación final contiene una sola ejecución verde.
- Aparecen literalmente `0 failed` y `risky 0`.
- La batería de alcance pasa.
- No queda ningún recurso Docker creado por el verificador.
- `diff.patch` no contiene `CHANGELOG.md`.
- No se incluye `.env.example`.
- No se imprimen valores de credenciales, llaves, tokens ni variables sensibles.

## Fuera de alcance

- `.env.example`, `.env`, archivos SOPS, credenciales, llaves, certificados y cualquier valor secreto.
- `CHANGELOG.md`.
- `User::sendPasswordResetNotification()`.
- `Ingresar::llaveDeCuenta()`.
- `HuellaDeCuenta`.
- `ActivityResource`, widgets y migraciones de `activity_log`.
- La vista y el flujo de restablecimiento de Filament.
- `docker-compose.yml`, `docker-compose.prod.yml`, `Dockerfile`, workers y despliegue.
- `phpunit.xml`, `phpstan.neon`, hooks y CI.
- Cambiar los límites `3`, `3600`, `2` o `200_000`.
- Añadir dependencias.
- Commits, push, merge o apertura de PR.

PLAN_LISTO
## Diagnóstico

- El repo usa PHP 8.4, Laravel 13, Filament 5.10, Pest 4.7 y PHPUnit 12 (`composer.json:14-47`).
- `sesion` no está instalado. La rama actual es `bugfix/claude-correo-en-log-2026-10-29`, `HEAD 7dd4d2a`.
- Existe una modificación ajena en `.env.example`; no debe leerse, restaurarse, incluirse ni tocarse.
- La notificación ya cumple cola cifrada y `afterCommit` (`app/Notifications/Auth/RestablecerContrasenaNotification.php:28-39`).
- El bind de Filament ya conserva `string $token` (`app/Providers/AppServiceProvider.php:87-94`).
- El registro de rechazo ya guarda huella, IP, dispositivo y fecha (`app/Listeners/RegistrarAcceso.php:63-90`, `105-116`).
- La pantalla ya usa `Timebox`, `tooManyAttempts()` solo como corte, `RateLimiter::hit()` como decisión, devolución de cupo y respuesta neutra (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:62-172`).
- La prueba de cola ya contiene `Mail::fake()` y `Mail::assertNothingSent()` (`tests/Feature/CorreoDeRecuperacionVaPorColaTest.php:17-42`).
- Las pruebas de registro ya comprueban `dispositivo` y `cuando` (`tests/Feature/RegistroDeAccesosTest.php:111-152`).
- La prueba pendiente sigue simulando artificialmente el retorno de `hit()` (`tests/Feature/TopeDeRecuperacionPorCuentaTest.php:251-270`); no prueba procesos concurrentes ni un store compartido.
- `CHANGELOG.md` fue modificado por los commits `a0c5084` y `f4da1c5`; no debe formar parte del paquete de esta tarea.
- La salida final existente solo tiene `66 passed` (`verificacion.txt:5504-5505`), sin los marcadores explícitos `0 failed` y `risky 0`.

## Cambios al plan

- `.env.example` se conserva literalmente. Entregar un `git status` totalmente limpio es incompatible con la instrucción de no tocar cambios ajenos. La comprobación final debe aceptar que aparezca únicamente esa modificación previa.
- `CHANGELOG.md` queda fuera del alcance y se excluirá mediante una lista blanca de rutas al generar `diff.patch`; no basta con comprobar `git diff HEAD`.
- La prueba artificial de atomicidad se reemplaza por ocho procesos reales usando `Concurrency::driver('process')` y Redis compartido. No se añade dependencia porque Laravel 13 ya incluye el driver de procesos y el proyecto ya instala `symfony/process`.
- El verificador agregará explícitamente `0 failed` y `risky 0`, y `verificacion.txt` se regenerará desde cero para que no mezcle ejecuciones históricas rojas con la ejecución final verde.

## Tarea 1: Mantener el correo cifrado, encolado y posterior al commit

Archivos exactos:

- `app/Notifications/Auth/RestablecerContrasenaNotification.php`: no modificar.
- `app/Providers/AppServiceProvider.php`: no modificar.
- `tests/Feature/SecretosFueraDeLaColaTest.php`: conservar.
- `tests/Feature/CorreoRestablecerContrasenaTest.php`: conservar.
- `tests/Feature/CorreosDeCuentaTest.php`: conservar.
- `tests/Feature/CorreoDeRecuperacionVaPorColaTest.php`: conservar exactamente la protección contra envío síncrono.

El contrato obligatorio continúa siendo:

```php
class RestablecerContrasenaNotification extends SystemNotification implements ShouldBeEncrypted, ShouldQueue
{
    public string $url = '';

    public function __construct(private readonly string $token)
    {
        $this->afterCommit();
    }
}
```

No cambiar:

- el constructor;
- `toMail()`;
- el bind de `AppServiceProvider`;
- `User`;
- `SolicitarRecuperacion`.

Test completo:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Notifications\SendQueuedNotifications;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Queue;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('el correo de recuperación se encola cifrado y tras el commit, no se manda en la petición', function () {
    Queue::fake();
    Mail::fake();

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $usuario = User::factory()->create([
        'email' => 'funcionaria@ejemplo.invalid',
    ]);
    $usuario->assignRole($rol);

    Livewire::test(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'funcionaria@ejemplo.invalid'])
        ->call('request')
        ->assertHasNoFormErrors();

    Queue::assertPushed(SendQueuedNotifications::class, function (SendQueuedNotifications $trabajo): bool {
        return $trabajo->notification instanceof RestablecerContrasenaNotification
            && $trabajo->shouldBeEncrypted === true
            && $trabajo->afterCommit === true;
    });

    Queue::assertPushed(SendQueuedNotifications::class, 1);
    Mail::assertNothingSent();
});
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php
```

Salida esperada:

```text
Tests: 12 passed
0 failed
risky 0
```

Criterios de aceptación:

- La notificación implementa `ShouldQueue` y `ShouldBeEncrypted`.
- El constructor llama a `afterCommit()`.
- El trabajo es `SendQueuedNotifications`.
- `Mail::assertNothingSent()` pasa.
- El enlace sigue firmado y usa la notificación municipal.
- No se modifica ningún archivo de aplicación de esta tarea.

## Tarea 2: Conservar el registro de rechazos y probar todos sus campos

Archivos exactos:

- `app/Listeners/RegistrarAcceso.php`: no modificar.
- `tests/Feature/RegistroDeAccesosTest.php`: conservar las aserciones completas.

El contrato debe continuar exactamente así:

```php
public function alRechazarRecuperacion(mixed $correo): void
{
    activity()
        ->withProperties($this->contexto() + $this->huellaDeCuenta($correo))
        ->log('recuperación rechazada por tope');
}

/**
 * @return array{cuenta_hash?: string}
 */
private function huellaDeCuenta(mixed $correo): array
{
    if (! is_string($correo)) {
        return [];
    }

    try {
        return ['cuenta_hash' => HuellaDeCuenta::paraRegistro($correo)];
    } catch (InvalidArgumentException) {
        return [];
    }
}
```

Test completo para correo textual:

```php
it('deja constancia de una recuperación rechazada por tope con la huella y sin el correo', function () {
    $this->travelTo('2026-10-31 10:00:00');
    request()->headers->set('User-Agent', 'Mozilla/5.0 (X11; Linux x86_64)');
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    app(RegistrarAcceso::class)->alRechazarRecuperacion('  Quien@Ejemplo.cl ');

    $registro = Activity::query()
        ->where('description', 'recuperación rechazada por tope')
        ->first();

    expect($registro)->not->toBeNull('no se registró el rechazo')
        ->and($registro->properties['cuenta_hash'])
        ->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($registro->properties['ip_hash'])->not->toBeEmpty()
        ->and($registro->properties['dispositivo'])->toBe('computador')
        ->and($registro->properties['cuando'])->toBe('2026-10-31 10:00:00')
        ->and(mb_strtolower($registro->properties->toJson()))
        ->not->toContain('quien@')
        ->and($registro->properties->toJson())
        ->not->toContain('"cuenta"');
});
```

Test completo para entradas no textuales:

```php
it('una recuperación rechazada sin correo de texto se registra sin huella de cuenta', function (mixed $correo) {
    $this->travelTo('2026-10-31 10:00:00');
    request()->headers->set('User-Agent', 'Mozilla/5.0 (X11; Linux x86_64)');

    app(RegistrarAcceso::class)->alRechazarRecuperacion($correo);

    $registro = Activity::query()
        ->where('description', 'recuperación rechazada por tope')
        ->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->has('cuenta_hash'))->toBeFalse()
        ->and($registro->properties['ip_hash'])->not->toBeEmpty()
        ->and($registro->properties['dispositivo'])->toBe('computador')
        ->and($registro->properties['cuando'])->toBe('2026-10-31 10:00:00');
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'solo espacios' => ['   '],
    'arreglo' => [['no', 'es', 'texto']],
]);
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/RegistroDeAccesosTest.php
```

Salida esperada:

```text
Tests\Feature\RegistroDeAccesosTest PASS
Tests: 17 passed
0 failed
risky 0
```

Criterios de aceptación:

- Se registran `ip_hash`, `dispositivo` y `cuando`.
- Un correo textual produce `cuenta_hash`.
- `null`, vacío, espacios y arreglos no producen `cuenta_hash`.
- Nunca aparecen el correo crudo ni la propiedad `cuenta`.
- Las pruebas de ingresos y salidas permanecen verdes.

## Tarea 3: Sustituir la simulación por una prueba concurrente real del tope

Archivos exactos:

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php`: no modificar.
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`: reemplazar únicamente la prueba artificial de `:251-270` y sus imports.

El flujo de producción debe conservarse:

```php
public function request(): void
{
    try {
        $this->rateLimit(2);
    } catch (TooManyRequestsException $excepcion) {
        $this->getRateLimitedNotification($excepcion)?->send();

        return;
    }

    $data = $this->form->getState();

    app(Timebox::class)->call(function () use ($data): void {
        $this->atender($data);
    }, self::PISO_EN_MICROSEGUNDOS);

    $this->getSentNotification(Password::RESET_LINK_SENT)?->send();
    $this->form->fill();
}
```

Dentro de `atender()` deben permanecer:

```php
if (RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
    $this->registrarRechazo($correo);

    return;
}
```

y la decisión real:

```php
if (RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS) > self::SOLICITUDES_POR_HORA) {
    $this->registrarRechazo($correoDeLaCuenta);

    return;
}
```

No modificar los valores `3`, `3600`, `2`, `recuperacion:` ni `200_000`.

Añadir el import:

```php
use Illuminate\Support\Facades\Concurrency;
```

Eliminar el import usado solo por la simulación:

```php
use Illuminate\Cache\RateLimiter as LimitadorDeCache;
```

Reemplazar completamente la prueba artificial por esta prueba contra ocho procesos y Redis compartido:

```php
it('decide por el incremento atómico real y autoriza como máximo tres envíos concurrentes', function () {
    config([
        'cache.default' => 'redis',
        'cache.limiter' => 'redis',
    ]);

    app('cache')->setDefaultDriver('redis');

    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    RateLimiter::clear($llave);

    $tareas = [];

    foreach (range(1, 8) as $indice) {
        $tareas[$indice] = function () use ($llave): int {
            config([
                'cache.default' => 'redis',
                'cache.limiter' => 'redis',
            ]);

            app('cache')->setDefaultDriver('redis');

            return RateLimiter::hit($llave, SolicitarRecuperacion::VENTANA_EN_SEGUNDOS);
        };
    }

    $golpes = Concurrency::driver('process')->run($tareas);

    $enviosAutorizados = collect($golpes)
        ->filter(fn (int $golpe): bool => $golpe <= SolicitarRecuperacion::SOLICITUDES_POR_HORA);

    expect($golpes)->toHaveCount(8)
        ->and($enviosAutorizados)->toHaveCount(3)
        ->and(max($golpes))->toBe(8)
        ->and(RateLimiter::attempts($llave))->toBe(8);
});
```

La prueba debe ejecutarse dentro del verificador, que crea el Redis desechable. No se permite reemplazar Redis por `array`, `Cache::fake()`, un mock de `RateLimiter` ni un retorno alterado manualmente.

La prueba anterior que ejecuta solicitudes Livewire secuenciales debe conservarse, porque es la que confirma que tres notificaciones reales salen y la cuarta se rechaza.

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh pest \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```

Salida esperada:

```text
Tests\Feature\TopeDeRecuperacionPorCuentaTest PASS
Tests: 15 passed
0 failed
risky 0
```

Criterios de aceptación:

- Se ejecutan ocho procesos PHP concurrentes.
- Todos usan el mismo Redis y la misma llave de cuenta.
- Los retornos de `hit()` son valores reales, no simulados.
- Exactamente tres procesos quedan autorizados por el contrato `hit() <= 3`.
- Nunca se autorizan más de tres envíos concurrentes.
- Se conservan las pruebas de tres correos secuenciales, devolución de cupo, cuenta inexistente, respuesta neutra, `Timebox` y registro de rechazo.
- No se modifica el código de producción.

## Tarea 4: Regenerar la verificación y excluir artefactos ajenos

Archivos exactos:

- Actualizar fuera del repositorio:
  `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh`
- Regenerar fuera del repositorio:
  `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificacion.txt`
- Generar `diff.patch` únicamente con lista blanca.
- No modificar `CHANGELOG.md`.
- No leer ni tocar `.env.example`.

El verificador debe conservar:

```bash
set -euo pipefail

pid=$$
red="tope-${pid}"
db="mariadb-tope-${pid}"
redis="redis-tope-${pid}"
base="tope_${pid}_test"
```

Debe:

1. Crear una red, una MariaDB y un Redis desechables con nombres basados en el PID.
2. Generar valores efímeros en variables internas; nunca imprimirlos.
3. Ejecutar PHP, Pint, PHPStan y Pest dentro de la imagen Docker del stack con el checkout montado en `/app`.
4. Crear `/tmp/phpunit.xml` dentro del contenedor.
5. Ejecutar Pest contra los siete archivos del alcance.
6. Destruir los tres recursos mediante `trap ... EXIT`.
7. Comprobar explícitamente que no queda ningún contenedor ni red de esta ejecución.

Añadir al script una función de comprobación equivalente a esta:

```bash
pest_con_marcadores() {
    local salida
    salida="$(mktemp)"

    if ! correr "$cuerpo_pest" "$@" 2>&1 | tee "$salida"; then
        rm -f "$salida"
        return 1
    fi

    grep -Eq 'Tests:[[:space:]]+[0-9]+ passed' "$salida"
    ! grep -Eq 'Tests:.*[1-9][0-9]* failed' "$salida"
    ! grep -Eiq 'risky[[:space:]]+[1-9][0-9]*' "$salida"

    echo '0 failed'
    echo 'risky 0'

    rm -f "$salida"
}
```

Usar `pest_con_marcadores` tanto en el modo completo como en el modo `pest archivo...`.

Antes de la ejecución final, truncar los dos registros de verificación:

```bash
: > "$salida_repo"
: > "$salida_estado"
```

Comando exacto:

```bash
bash /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/verificar.sh
```

Salida esperada:

```text
Tests: 66 passed (... assertions)
0 failed
risky 0
OK: no queda el contenedor desechable de esta corrida
OK: no queda el Redis desechable de esta corrida
OK: no queda la red propia
```

Para producir el parche, usar una lista blanca; nunca un diff amplio:

```bash
BASE=$(git merge-base HEAD origin/develop)

git diff --binary "$BASE"..HEAD -- \
  app/Filament/Pages/Auth/SolicitarRecuperacion.php \
  app/Listeners/RegistrarAcceso.php \
  app/Notifications/Auth/RestablecerContrasenaNotification.php \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php \
  tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
  > /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/diff.patch

! rg -n '(^|/)CHANGELOG\.md($|:)' \
  /home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-pulido-2026-10-31/diff.patch
```

Comprobación final del worktree, sin inspeccionar el contenido del archivo de entorno:

```bash
git status --short --untracked-files=all
git diff --name-only --cached -- \
  app/Filament/Pages/Auth/SolicitarRecuperacion.php \
  app/Listeners/RegistrarAcceso.php \
  app/Notifications/Auth/RestablecerContrasenaNotification.php \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  tests/Feature/CorreoDeRecuperacionVaPorColaTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/CorreosDeCuentaTest.php \
  tests/Feature/LlaveDeCuentaDelLimitadorTest.php
```

Resultado aceptable:

```text
 M .env.example
```

No se ejecutan `git restore`, `git checkout`, `git clean`, `git stash`, `rm` ni equivalentes sobre `.env.example`. No se hace commit, push, merge ni PR.

Criterios de aceptación:

- La verificación final contiene una sola ejecución verde.
- Aparecen literalmente `0 failed` y `risky 0`.
- La batería de alcance pasa.
- No queda ningún recurso Docker creado por el verificador.
- `diff.patch` no contiene `CHANGELOG.md`.
- No se incluye `.env.example`.
- No se imprimen valores de credenciales, llaves, tokens ni variables sensibles.

## Fuera de alcance

- `.env.example`, `.env`, archivos SOPS, credenciales, llaves, certificados y cualquier valor secreto.
- `CHANGELOG.md`.
- `User::sendPasswordResetNotification()`.
- `Ingresar::llaveDeCuenta()`.
- `HuellaDeCuenta`.
- `ActivityResource`, widgets y migraciones de `activity_log`.
- La vista y el flujo de restablecimiento de Filament.
- `docker-compose.yml`, `docker-compose.prod.yml`, `Dockerfile`, workers y despliegue.
- `phpunit.xml`, `phpstan.neon`, hooks y CI.
- Cambiar los límites `3`, `3600`, `2` o `200_000`.
- Añadir dependencias.
- Commits, push, merge o apertura de PR.

PLAN_LISTO
