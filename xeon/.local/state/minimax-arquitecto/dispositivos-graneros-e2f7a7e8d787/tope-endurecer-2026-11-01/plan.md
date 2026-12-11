## Diagnóstico

- El repo está en Laravel `^13.0` y Filament `^5.10` según `composer.json:14-46`.
- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas. La rama actual es `bugfix/claude-correo-en-log-2026-10-29`. Existen cambios ajenos sin stage en `.env.example` y `.githooks/strix-guard.sha256`; no deben tocarse.
- No existe `config/auth.php`. Laravel usa el valor por defecto de `200000` µs:
  - `vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:84-112`
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:212-215`
- El broker ejecuta `hasher->make($token)` dentro del Timebox:
  - `vendor/laravel/framework/src/Illuminate/Auth/Passwords/DatabaseTokenRepository.php:36-72`
  - El `RateLimiter::hit()` actual está fuera del Timebox, en `SolicitarRecuperacion.php:132-134`.
- `phpunit.xml:20-35` fija `BCRYPT_ROUNDS=4`; por tanto, el test de `TopePorCuentaEnRecuperacionTest.php:323-351` no mide el coste de producción.
- El Timebox no recorta trabajo que excede el límite: `vendor/laravel/framework/src/Illuminate/Support/Timebox.php:27-49`. Los hallazgos 1 y 2 son verdaderos.
- La llave del cupo sí resuelve la cuenta canónica mediante el proveedor de usuarios:
  - `app/Filament/Pages/Auth/Ingresar.php:243-279`.
- El rechazo por tope vuelve a usar el texto recibido:
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:197-205`.
  - `app/Listeners/RegistrarAcceso.php:95-107` calcula la huella del argumento recibido. El hallazgo 3 es verdadero.
- La notificación ya implementa `ShouldQueueAfterCommit` y `ShouldBeEncrypted`:
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:26`.
  - `tests/Feature/CorreoRestablecerContrasenaTest.php:81-97`.
- No existe `failed()` ni una excepción de transporte saneada. `SendQueuedNotifications` invoca `failed()` solo si existe:
  - `vendor/laravel/framework/src/Illuminate/Notifications/SendQueuedNotifications.php:153-162`.
- El worker conserva la excepción original en `failed_jobs.exception`:
  - `vendor/laravel/framework/src/Illuminate/Queue/Failed/DatabaseFailedJobProvider.php:55-63`.
  - El worker tiene tres intentos en `docker/supervisord.conf:12-22`.
  El hallazgo 4 es verdadero.
- La captura actual de `SolicitarRecuperacion.php:170-180` solo cubre el `notify()` síncrono y `registrarFalloDeEnvio()` conserva un campo `detalle` enmascarado en `:223-239`; no neutraliza excepciones de token, candado o auditoría.
- Inventario de candados: el único uso legítimo de producción es `Cache::lock(...)->block(...)` en `app/Filament/Pages/Auth/SolicitarRecuperacion.php:120-135`; el test que lo ocupa está en `tests/Feature/TopePorCuentaEnRecuperacionTest.php:252-268`. No se requiere crear otro candado.
- La ruta antigua `POST /restablecer-contrasena` no aplica: `tests/Feature/UnaSolaPuertaDeAccesoTest.php:255-283` exige que devuelva `404`; el flujo vigente es el reset de Filament. No se añadirá un mensaje para esa ruta inexistente.
- No existe un archivo versionado `reporte.md`, crítica o revisión previa aplicable.

## Patrones de diseño (Refactoring Guru)

**No**. La solución requiere configuración, reutilización de la resolución canónica y saneamiento de excepciones; introducir un patrón GoF añadiría indirección sin una variación estructural que lo justifique.

## Tarea 1: Elevar y probar el Timebox común con bcrypt de producción

Archivos:

- Crear `config/auth.php`.
- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Crear `config/auth.php` copiando la configuración efectiva de `vendor/laravel/framework/config/auth.php` y conservar todas sus claves actuales. Añadir al nivel raíz:

```php
'timebox_duration' => 800_000,
```

No crear una configuración parcial que elimine `defaults`, `guards`, `providers`, `passwords` o `password_timeout`.

2. Cambiar `duracionDelTimebox()` para que use la clave común con fallback seguro:

```php
return (int) config('auth.timebox_duration', 800_000);
```

3. Mover el `RateLimiter::hit()` dentro del callback del broker, inmediatamente después de que `notify()` haya terminado correctamente. El método `enviarElCorreo()` debe recibir la llave:

```php
private function enviarElCorreo(array $data, string $llave): string
```

El `request()` no debe ejecutar otro `RateLimiter::hit()` después de que el broker retorne.

4. Documentar la ventana fija:

```php
/**
 * Ventana fija de 3600 segundos. En el borde pueden observarse cinco o seis
 * correos entre dos ventanas consecutivas; no convertir esta política en una
 * ventana deslizante.
 */
public const VENTANA_EN_SEGUNDOS = 3600;
```

TDD, primero agregar el test y ejecutarlo contra el código actual:

```php
it('mantiene el trabajo bcrypt de producción por debajo del piso común', function () {
    config()->set('hashing.bcrypt.rounds', 12);

    $duracion = SolicitarRecuperacion::duracionDelTimebox();

    $inicio = hrtime(true);
    solicitarRecuperacionDesde('10.0.0.41', 'ana@ejemplo.invalid');
    $trabajo = intdiv(hrtime(true) - $inicio, 1_000);

    expect($duracion)
        ->toBeGreaterThanOrEqual(800_000)
        ->and($trabajo)->toBeLessThan($duracion);
});
```

Actualizar el test existente para que use el coste real antes de corregir la configuración:

```php
it('el tope alcanzado y la cuenta inexistente tardan lo mismo que una solicitud aceptada', function () {
    config()->set('hashing.bcrypt.rounds', 12);

    agotarElCupoDe('ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $duracion = SolicitarRecuperacion::duracionDelTimebox();
    $comoElBroker = fn (CarbonInterval $dormido): bool => $dormido->totalMicroseconds >= $duracion / 2
        && $dormido->totalMicroseconds <= $duracion;

    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.11', 'beto@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.12', 'ana@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Sleep::fake();
    solicitarRecuperacionDesde('10.0.0.13', 'nadie@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);
    Notification::assertSentToTimes($this->otraCuenta, RestablecerContrasenaNotification::class, 1);
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='Timebox|tardan lo mismo'
```

Salida esperada antes de corregir: `FAIL`, porque el coste bcrypt de 12 rondas supera el Timebox actual de `200000` µs.  
Salida esperada después: `PASS`, sin fallos.

Criterios de aceptación:

- `config('auth.timebox_duration')` vale `800000`.
- Broker, rama limitada y cuenta inexistente leen la misma clave.
- La rama aceptada incluye `RateLimiter::hit()` dentro del trabajo cronometrado por el broker.
- El test no cambia el `BCRYPT_ROUNDS=4` global de PHPUnit.
- No se implementa una ventana deslizante.
- No se añade ninguna devolución que pueda decrementar o recrear una llave vencida.

## Tarea 2: Registrar la huella de la cuenta canónica en variantes Unicode

Archivos:

- Modificar `app/Filament/Pages/Auth/Ingresar.php`.
- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Extraer en `Ingresar` un helper público:

```php
public static function correoCanonico(mixed $correo): ?string
```

Debe:

- Devolver `null` para valores no string, vacíos, UTF-8 inválido o solo espacios.
- Consultar el mismo proveedor que usa actualmente `llaveDeCuenta()`.
- Devolver el correo almacenado si existe la cuenta.
- Devolver el texto recibido solamente cuando es válido pero no existe una cuenta.
- No construir SQL manual; conservar `retrieveByCredentials(['email' => $correo])`.

2. Hacer que `llaveDeCuenta()` reutilice este helper, sin cambiar sus prefijos ni su comportamiento para cuentas inexistentes.

3. En `rechazarPorTope()`, resolver primero el correo canónico y pasar ese valor a `RegistrarAcceso::alToparRecuperacion()`.

Test rojo previo a la corrección:

```php
it('registra el tope con la huella canónica para variantes Unicode y no abre otro cupo', function () {
    agotarElCupoDe('ana@ejemplo.invalid');

    foreach (['ána@ejemplo.invalid', "ana\u{034F}@ejemplo.invalid"] as $variante) {
        expect(User::query()->where('email', $variante)->exists())
            ->toBeTrue('la collation de producción debe reconocer la variante como la misma cuenta');

        $this->travel(61)->seconds();
        solicitarRecuperacionDesde('10.0.0.41', $variante);

        $registro = Activity::query()
            ->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)
            ->latest('id')
            ->firstOrFail();

        expect($registro->properties['cuenta_hash'])
            ->toBe(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'))
            ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta($variante)))
            ->toBe(SolicitarRecuperacion::SOLICITUDES_POR_HORA);
    }
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='variantes Unicode'
```

Salida esperada antes de corregir: `FAIL`, porque `rechazarPorTope()` registra la huella del texto recibido.  
Salida esperada después: `PASS`, con el mismo `cuenta_hash` y sin una llave nueva.

Criterios de aceptación:

- Las variantes reconocidas por `utf8mb4_unicode_ci` no crean cupos adicionales.
- El registro usa `HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')`.
- Nunca se escribe el correo ni la variante Unicode en `activity_log`.
- La cuenta inexistente conserva la huella del texto válido recibido.
- No se cambia `HuellaDeCuenta::normalizar()` para hacer plegado Unicode global.

## Tarea 3: Neutralizar excepciones de broker, cola, candado y auditoría

Archivos:

- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Encerrar desde el cálculo de la llave hasta el bloque del candado en `try/catch (Throwable)`.

2. Sustituir `registrarFalloDeEnvio()` por un registro neutral que solo incluya:

```php
[
    'excepcion' => $excepcion::class,
    'cuenta_hash' => $huella, // solo si puede calcularse
]
```

Eliminar completamente el campo `detalle`, incluso si se le aplica una regex como:

```regex
\S+@\S+
```

No registrar `getMessage()`, trazas, correo, token ni datos del transporte.

3. El registrador debe:

- Resolver la cuenta canónica antes de calcular la huella.
- Capturar cualquier error al calcular la huella.
- Capturar cualquier error del propio `Log::warning()` para que el fallo de registro no produzca un `500`.
- No decrementar ni limpiar el contador en ninguna rama de error.

4. Convertir el `catch (LockTimeoutException)` en una captura neutral que registre clase y huella, manteniendo la respuesta exitosa y sin enviar correo.

5. Mantener el candado existente, su llave, su TTL y su tiempo de espera. El inventario previo obligatorio es:

```bash
rg -n --glob '!vendor/**' --glob '!storage/**' --glob '!.env' --glob '!.env.*' \
'Cache::lock|->block\(' app tests
```

Salida esperada: únicamente el candado de recuperación en producción y su uso controlado en el test existente.

Tests rojos previos a la corrección:

```php
use Illuminate\Support\Facades\Password;
use Mockery;

it('neutraliza una excepción del broker y registra solo clase y huella', function () {
    Log::spy();

    $broker = Mockery::mock();
    $broker->shouldReceive('sendResetLink')
        ->once()
        ->andThrow(new RuntimeException('fallo interno con ana@ejemplo.invalid'));

    Password::shouldReceive('broker')
        ->once()
        ->andReturn($broker);

    $respuesta = solicitarRecuperacionDesde('10.0.0.51', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success')
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(0);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(function (string $mensaje, array $contexto): bool {
            return ($contexto['excepcion'] ?? null) === RuntimeException::class
                && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
                && ! array_key_exists('detalle', $contexto)
                && ! str_contains(json_encode($contexto, JSON_THROW_ON_ERROR), 'ana@ejemplo.invalid');
        });
});

it('neutraliza un fallo del candado sin crear ni reducir cupo', function () {
    Log::spy();

    Cache::shouldReceive('lock')
        ->once()
        ->andThrow(new RuntimeException('candado indisponible'));

    $respuesta = solicitarRecuperacionDesde('10.0.0.52', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success')
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(0);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto): bool =>
            ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! array_key_exists('detalle', $contexto)
        );
});

it('neutraliza un fallo del registro de actividad', function () {
    agotarElCupoDe('ana@ejemplo.invalid');
    Log::spy();

    $registrador = Mockery::mock(RegistrarAcceso::class);
    $registrador->shouldReceive('alToparRecuperacion')
        ->once()
        ->andThrow(new RuntimeException('registro indisponible'));

    app()->instance(RegistrarAcceso::class, $registrador);

    $respuesta = solicitarRecuperacionDesde('10.0.0.53', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success');

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto): bool =>
            ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! array_key_exists('detalle', $contexto)
        );
});
```

También actualizar el test existente de fallo de envío en `TopePorCuentaEnRecuperacionTest.php:382-403` para exigir que el contexto no tenga `detalle`.

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='neutraliza|fallo del registro|correo no se puede'
```

Salida esperada antes de corregir: `FAIL`, por excepciones no capturadas o por el campo `detalle`.  
Salida esperada después: `PASS`, sin `500`, sin cupo creado y con contexto limitado a clase y huella.

Criterios de aceptación:

- Ninguna excepción de broker, cola, candado o auditoría alcanza la respuesta HTTP.
- Un rechazo por candado sigue respondiendo como una solicitud aceptada.
- El contador solo aumenta después de un `notify()` exitoso.
- No existe decremento, `clear()` ni recreación de una llave vencida en las ramas de error.
- Los registros no contienen mensajes de excepciones, correos, tokens ni trazas.

## Tarea 4: Sanear fallos de transporte en el worker y `failed_jobs`

Archivos:

- Crear `app/Exceptions/Recuperacion/TransporteDeCorreoFallido.php`.
- Crear `app/Notifications/Channels/CorreoDeRecuperacion.php`.
- Modificar `app/Notifications/Auth/RestablecerContrasenaNotification.php`.
- Modificar `tests/Feature/CorreoRestablecerContrasenaTest.php`.

Qué cambiar:

1. Crear una excepción propia cuyo mensaje contenga únicamente la clase de la excepción original y `cuenta_hash`. No conservar la excepción original como `$previous`, porque `Throwable::__toString()` podría volver a incluir el mensaje SMTP.

Fragmento crítico:

```php
final class TransporteDeCorreoFallido extends RuntimeException
{
    public static function desde(?string $clase, ?string $cuentaHash): self
    {
        return new self(sprintf(
            'Fallo de transporte de recuperación; excepcion=%s; cuenta_hash=%s',
            $clase ?? 'desconocida',
            $cuentaHash ?? 'no-disponible',
        ));
    }
}
```

2. Crear un canal que extienda `Illuminate\Notifications\Channels\MailChannel`, capture `Symfony\Component\Mailer\Exception\TransportExceptionInterface` y relance exclusivamente la excepción saneada.

3. En `RestablecerContrasenaNotification`, sobrescribir `via()` para devolver el canal por clase:

```php
public function via(object $notifiable): array
{
    return [CorreoDeRecuperacion::class];
}
```

Conservar `ShouldQueueAfterCommit`, `ShouldBeEncrypted`, `Queueable`, el token y la URL firmada.

4. No añadir `failed()` como única solución: el worker guarda `failed_jobs.exception` antes de que el callback `failed()` sea suficiente para reemplazar la excepción original.

Test TDD completo:

```php
use App\Exceptions\Recuperacion\TransporteDeCorreoFallido;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Contracts\Mail\Factory as MailFactory;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Symfony\Component\Mailer\Exception\TransportException;

it('no deja el correo ni el mensaje SMTP en failed_jobs', function () {
    config()->set('queue.default', 'database');

    $usuario = User::factory()->create([
        'email' => 'ana@ejemplo.invalid',
    ]);

    $mailer = Mockery::mock(MailFactory::class);
    $mailer->shouldReceive('mailer')->andReturnSelf();
    $mailer->shouldReceive('send')
        ->once()
        ->andThrow(new TransportException('550 <ana@ejemplo.invalid> rechazado'));

    app()->instance(MailFactory::class, $mailer);

    $escrito = [];
    Log::listen(function ($evento) use (&$escrito): void {
        $escrito[] = $evento->message.' '.json_encode($evento->context);
    });

    Notification::send(
        $usuario,
        new RestablecerContrasenaNotification('token-de-prueba'),
    );

    $this->artisan('queue:work database --once --tries=1')
        ->assertExitCode(0);

    $fallo = (string) DB::table('failed_jobs')->latest('id')->value('exception');

    expect($fallo)
        ->toContain(TransporteDeCorreoFallido::class)
        ->toContain(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'))
        ->not->toContain('ana@ejemplo.invalid')
        ->not->toContain('550');

    expect(implode("\n", $escrito))
        ->not->toContain('ana@ejemplo.invalid');
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php --filter='failed_jobs|transporte'
```

Salida esperada antes de corregir: `FAIL`, porque el worker persiste la excepción de transporte original.  
Salida esperada después: `PASS`, con `failed_jobs.exception` saneado y sin correo en logs.

Criterios de aceptación:

- La notificación sigue siendo encolada, cifrada y enviada después del commit.
- La excepción almacenada contiene solo clase y huella.
- No se conserva la excepción SMTP original como excepción previa.
- El mensaje SMTP y la dirección no aparecen en `failed_jobs.exception` ni en logs.
- El test existente de `Queue::assertPushed()` continúa verificando `shouldBeEncrypted` y `afterCommit`.

Verificación global de las rutas y archivos tocados:

```bash
php -d memory_limit=1G ./vendor/bin/pest \
tests/Feature/TopePorCuentaEnRecuperacionTest.php \
tests/Feature/CorreoRestablecerContrasenaTest.php \
tests/Feature/RegistroDeAccesosTest.php \
tests/Feature/SecretosFueraDeLaColaTest.php \
tests/Feature/UnaSolaPuertaDeAccesoTest.php
```

Salida esperada: `PASS`, sin errores ni fallos.

Verificación de formato y análisis estático:

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress
```

Salida esperada: formato correcto y análisis PHPStan nivel 8 sin errores.

## Fuera de alcance

- No modificar `.env`, `.env.example`, archivos SOPS, certificados, claves, credenciales ni configuraciones de secretos.
- No modificar `.githooks/strix-guard.sha256` ni otros cambios ajenos.
- No crear ni reactivar `POST /restablecer-contrasena`; la ruta antigua debe seguir devolviendo `404`.
- No implementar ventana deslizante; la ventana fija de `3600` segundos queda documentada.
- No mover la emisión a un job distinto del mecanismo de notificaciones ya existente.
- No cambiar la cuota de terceros ni intentar resolver la saturación de workers.
- No alterar el límite por IP de Filament salvo lo necesario para probar las rutas indicadas.
- No cambiar migraciones, tablas, collation ni el esquema de usuarios.
- No ejecutar `git checkout`, `git switch`, `stash`, `reset`, commits, push, publicación ni apertura de PR.

PLAN_LISTO
## Diagnóstico

- El repo está en Laravel `^13.0` y Filament `^5.10` según `composer.json:14-46`.
- `sesion` no está instalado. Se ejecutaron las comprobaciones Git requeridas. La rama actual es `bugfix/claude-correo-en-log-2026-10-29`. Existen cambios ajenos sin stage en `.env.example` y `.githooks/strix-guard.sha256`; no deben tocarse.
- No existe `config/auth.php`. Laravel usa el valor por defecto de `200000` µs:
  - `vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:84-112`
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:212-215`
- El broker ejecuta `hasher->make($token)` dentro del Timebox:
  - `vendor/laravel/framework/src/Illuminate/Auth/Passwords/DatabaseTokenRepository.php:36-72`
  - El `RateLimiter::hit()` actual está fuera del Timebox, en `SolicitarRecuperacion.php:132-134`.
- `phpunit.xml:20-35` fija `BCRYPT_ROUNDS=4`; por tanto, el test de `TopePorCuentaEnRecuperacionTest.php:323-351` no mide el coste de producción.
- El Timebox no recorta trabajo que excede el límite: `vendor/laravel/framework/src/Illuminate/Support/Timebox.php:27-49`. Los hallazgos 1 y 2 son verdaderos.
- La llave del cupo sí resuelve la cuenta canónica mediante el proveedor de usuarios:
  - `app/Filament/Pages/Auth/Ingresar.php:243-279`.
- El rechazo por tope vuelve a usar el texto recibido:
  - `app/Filament/Pages/Auth/SolicitarRecuperacion.php:197-205`.
  - `app/Listeners/RegistrarAcceso.php:95-107` calcula la huella del argumento recibido. El hallazgo 3 es verdadero.
- La notificación ya implementa `ShouldQueueAfterCommit` y `ShouldBeEncrypted`:
  - `app/Notifications/Auth/RestablecerContrasenaNotification.php:26`.
  - `tests/Feature/CorreoRestablecerContrasenaTest.php:81-97`.
- No existe `failed()` ni una excepción de transporte saneada. `SendQueuedNotifications` invoca `failed()` solo si existe:
  - `vendor/laravel/framework/src/Illuminate/Notifications/SendQueuedNotifications.php:153-162`.
- El worker conserva la excepción original en `failed_jobs.exception`:
  - `vendor/laravel/framework/src/Illuminate/Queue/Failed/DatabaseFailedJobProvider.php:55-63`.
  - El worker tiene tres intentos en `docker/supervisord.conf:12-22`.
  El hallazgo 4 es verdadero.
- La captura actual de `SolicitarRecuperacion.php:170-180` solo cubre el `notify()` síncrono y `registrarFalloDeEnvio()` conserva un campo `detalle` enmascarado en `:223-239`; no neutraliza excepciones de token, candado o auditoría.
- Inventario de candados: el único uso legítimo de producción es `Cache::lock(...)->block(...)` en `app/Filament/Pages/Auth/SolicitarRecuperacion.php:120-135`; el test que lo ocupa está en `tests/Feature/TopePorCuentaEnRecuperacionTest.php:252-268`. No se requiere crear otro candado.
- La ruta antigua `POST /restablecer-contrasena` no aplica: `tests/Feature/UnaSolaPuertaDeAccesoTest.php:255-283` exige que devuelva `404`; el flujo vigente es el reset de Filament. No se añadirá un mensaje para esa ruta inexistente.
- No existe un archivo versionado `reporte.md`, crítica o revisión previa aplicable.

## Patrones de diseño (Refactoring Guru)

**No**. La solución requiere configuración, reutilización de la resolución canónica y saneamiento de excepciones; introducir un patrón GoF añadiría indirección sin una variación estructural que lo justifique.

## Tarea 1: Elevar y probar el Timebox común con bcrypt de producción

Archivos:

- Crear `config/auth.php`.
- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Crear `config/auth.php` copiando la configuración efectiva de `vendor/laravel/framework/config/auth.php` y conservar todas sus claves actuales. Añadir al nivel raíz:

```php
'timebox_duration' => 800_000,
```

No crear una configuración parcial que elimine `defaults`, `guards`, `providers`, `passwords` o `password_timeout`.

2. Cambiar `duracionDelTimebox()` para que use la clave común con fallback seguro:

```php
return (int) config('auth.timebox_duration', 800_000);
```

3. Mover el `RateLimiter::hit()` dentro del callback del broker, inmediatamente después de que `notify()` haya terminado correctamente. El método `enviarElCorreo()` debe recibir la llave:

```php
private function enviarElCorreo(array $data, string $llave): string
```

El `request()` no debe ejecutar otro `RateLimiter::hit()` después de que el broker retorne.

4. Documentar la ventana fija:

```php
/**
 * Ventana fija de 3600 segundos. En el borde pueden observarse cinco o seis
 * correos entre dos ventanas consecutivas; no convertir esta política en una
 * ventana deslizante.
 */
public const VENTANA_EN_SEGUNDOS = 3600;
```

TDD, primero agregar el test y ejecutarlo contra el código actual:

```php
it('mantiene el trabajo bcrypt de producción por debajo del piso común', function () {
    config()->set('hashing.bcrypt.rounds', 12);

    $duracion = SolicitarRecuperacion::duracionDelTimebox();

    $inicio = hrtime(true);
    solicitarRecuperacionDesde('10.0.0.41', 'ana@ejemplo.invalid');
    $trabajo = intdiv(hrtime(true) - $inicio, 1_000);

    expect($duracion)
        ->toBeGreaterThanOrEqual(800_000)
        ->and($trabajo)->toBeLessThan($duracion);
});
```

Actualizar el test existente para que use el coste real antes de corregir la configuración:

```php
it('el tope alcanzado y la cuenta inexistente tardan lo mismo que una solicitud aceptada', function () {
    config()->set('hashing.bcrypt.rounds', 12);

    agotarElCupoDe('ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $duracion = SolicitarRecuperacion::duracionDelTimebox();
    $comoElBroker = fn (CarbonInterval $dormido): bool => $dormido->totalMicroseconds >= $duracion / 2
        && $dormido->totalMicroseconds <= $duracion;

    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.11', 'beto@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Sleep::fake();
    $this->travel(61)->seconds();
    solicitarRecuperacionDesde('10.0.0.12', 'ana@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Sleep::fake();
    solicitarRecuperacionDesde('10.0.0.13', 'nadie@ejemplo.invalid');
    Sleep::assertSlept($comoElBroker, 1);

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);
    Notification::assertSentToTimes($this->otraCuenta, RestablecerContrasenaNotification::class, 1);
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='Timebox|tardan lo mismo'
```

Salida esperada antes de corregir: `FAIL`, porque el coste bcrypt de 12 rondas supera el Timebox actual de `200000` µs.  
Salida esperada después: `PASS`, sin fallos.

Criterios de aceptación:

- `config('auth.timebox_duration')` vale `800000`.
- Broker, rama limitada y cuenta inexistente leen la misma clave.
- La rama aceptada incluye `RateLimiter::hit()` dentro del trabajo cronometrado por el broker.
- El test no cambia el `BCRYPT_ROUNDS=4` global de PHPUnit.
- No se implementa una ventana deslizante.
- No se añade ninguna devolución que pueda decrementar o recrear una llave vencida.

## Tarea 2: Registrar la huella de la cuenta canónica en variantes Unicode

Archivos:

- Modificar `app/Filament/Pages/Auth/Ingresar.php`.
- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Extraer en `Ingresar` un helper público:

```php
public static function correoCanonico(mixed $correo): ?string
```

Debe:

- Devolver `null` para valores no string, vacíos, UTF-8 inválido o solo espacios.
- Consultar el mismo proveedor que usa actualmente `llaveDeCuenta()`.
- Devolver el correo almacenado si existe la cuenta.
- Devolver el texto recibido solamente cuando es válido pero no existe una cuenta.
- No construir SQL manual; conservar `retrieveByCredentials(['email' => $correo])`.

2. Hacer que `llaveDeCuenta()` reutilice este helper, sin cambiar sus prefijos ni su comportamiento para cuentas inexistentes.

3. En `rechazarPorTope()`, resolver primero el correo canónico y pasar ese valor a `RegistrarAcceso::alToparRecuperacion()`.

Test rojo previo a la corrección:

```php
it('registra el tope con la huella canónica para variantes Unicode y no abre otro cupo', function () {
    agotarElCupoDe('ana@ejemplo.invalid');

    foreach (['ána@ejemplo.invalid', "ana\u{034F}@ejemplo.invalid"] as $variante) {
        expect(User::query()->where('email', $variante)->exists())
            ->toBeTrue('la collation de producción debe reconocer la variante como la misma cuenta');

        $this->travel(61)->seconds();
        solicitarRecuperacionDesde('10.0.0.41', $variante);

        $registro = Activity::query()
            ->where('description', RegistrarAcceso::RECUPERACION_RECHAZADA_POR_TOPE)
            ->latest('id')
            ->firstOrFail();

        expect($registro->properties['cuenta_hash'])
            ->toBe(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'))
            ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta($variante)))
            ->toBe(SolicitarRecuperacion::SOLICITUDES_POR_HORA);
    }
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='variantes Unicode'
```

Salida esperada antes de corregir: `FAIL`, porque `rechazarPorTope()` registra la huella del texto recibido.  
Salida esperada después: `PASS`, con el mismo `cuenta_hash` y sin una llave nueva.

Criterios de aceptación:

- Las variantes reconocidas por `utf8mb4_unicode_ci` no crean cupos adicionales.
- El registro usa `HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')`.
- Nunca se escribe el correo ni la variante Unicode en `activity_log`.
- La cuenta inexistente conserva la huella del texto válido recibido.
- No se cambia `HuellaDeCuenta::normalizar()` para hacer plegado Unicode global.

## Tarea 3: Neutralizar excepciones de broker, cola, candado y auditoría

Archivos:

- Modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`.
- Modificar `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

Qué cambiar:

1. Encerrar desde el cálculo de la llave hasta el bloque del candado en `try/catch (Throwable)`.

2. Sustituir `registrarFalloDeEnvio()` por un registro neutral que solo incluya:

```php
[
    'excepcion' => $excepcion::class,
    'cuenta_hash' => $huella, // solo si puede calcularse
]
```

Eliminar completamente el campo `detalle`, incluso si se le aplica una regex como:

```regex
\S+@\S+
```

No registrar `getMessage()`, trazas, correo, token ni datos del transporte.

3. El registrador debe:

- Resolver la cuenta canónica antes de calcular la huella.
- Capturar cualquier error al calcular la huella.
- Capturar cualquier error del propio `Log::warning()` para que el fallo de registro no produzca un `500`.
- No decrementar ni limpiar el contador en ninguna rama de error.

4. Convertir el `catch (LockTimeoutException)` en una captura neutral que registre clase y huella, manteniendo la respuesta exitosa y sin enviar correo.

5. Mantener el candado existente, su llave, su TTL y su tiempo de espera. El inventario previo obligatorio es:

```bash
rg -n --glob '!vendor/**' --glob '!storage/**' --glob '!.env' --glob '!.env.*' \
'Cache::lock|->block\(' app tests
```

Salida esperada: únicamente el candado de recuperación en producción y su uso controlado en el test existente.

Tests rojos previos a la corrección:

```php
use Illuminate\Support\Facades\Password;
use Mockery;

it('neutraliza una excepción del broker y registra solo clase y huella', function () {
    Log::spy();

    $broker = Mockery::mock();
    $broker->shouldReceive('sendResetLink')
        ->once()
        ->andThrow(new RuntimeException('fallo interno con ana@ejemplo.invalid'));

    Password::shouldReceive('broker')
        ->once()
        ->andReturn($broker);

    $respuesta = solicitarRecuperacionDesde('10.0.0.51', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success')
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(0);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(function (string $mensaje, array $contexto): bool {
            return ($contexto['excepcion'] ?? null) === RuntimeException::class
                && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
                && ! array_key_exists('detalle', $contexto)
                && ! str_contains(json_encode($contexto, JSON_THROW_ON_ERROR), 'ana@ejemplo.invalid');
        });
});

it('neutraliza un fallo del candado sin crear ni reducir cupo', function () {
    Log::spy();

    Cache::shouldReceive('lock')
        ->once()
        ->andThrow(new RuntimeException('candado indisponible'));

    $respuesta = solicitarRecuperacionDesde('10.0.0.52', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success')
        ->and(RateLimiter::attempts(llaveDe('ana@ejemplo.invalid')))->toBe(0);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto): bool =>
            ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! array_key_exists('detalle', $contexto)
        );
});

it('neutraliza un fallo del registro de actividad', function () {
    agotarElCupoDe('ana@ejemplo.invalid');
    Log::spy();

    $registrador = Mockery::mock(RegistrarAcceso::class);
    $registrador->shouldReceive('alToparRecuperacion')
        ->once()
        ->andThrow(new RuntimeException('registro indisponible'));

    app()->instance(RegistrarAcceso::class, $registrador);

    $respuesta = solicitarRecuperacionDesde('10.0.0.53', 'ana@ejemplo.invalid');

    expect($respuesta['pantalla']['status'])->toBe('success');

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto): bool =>
            ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! array_key_exists('detalle', $contexto)
        );
});
```

También actualizar el test existente de fallo de envío en `TopePorCuentaEnRecuperacionTest.php:382-403` para exigir que el contexto no tenga `detalle`.

Verificación:

```bash
./vendor/bin/pest tests/Feature/TopePorCuentaEnRecuperacionTest.php --filter='neutraliza|fallo del registro|correo no se puede'
```

Salida esperada antes de corregir: `FAIL`, por excepciones no capturadas o por el campo `detalle`.  
Salida esperada después: `PASS`, sin `500`, sin cupo creado y con contexto limitado a clase y huella.

Criterios de aceptación:

- Ninguna excepción de broker, cola, candado o auditoría alcanza la respuesta HTTP.
- Un rechazo por candado sigue respondiendo como una solicitud aceptada.
- El contador solo aumenta después de un `notify()` exitoso.
- No existe decremento, `clear()` ni recreación de una llave vencida en las ramas de error.
- Los registros no contienen mensajes de excepciones, correos, tokens ni trazas.

## Tarea 4: Sanear fallos de transporte en el worker y `failed_jobs`

Archivos:

- Crear `app/Exceptions/Recuperacion/TransporteDeCorreoFallido.php`.
- Crear `app/Notifications/Channels/CorreoDeRecuperacion.php`.
- Modificar `app/Notifications/Auth/RestablecerContrasenaNotification.php`.
- Modificar `tests/Feature/CorreoRestablecerContrasenaTest.php`.

Qué cambiar:

1. Crear una excepción propia cuyo mensaje contenga únicamente la clase de la excepción original y `cuenta_hash`. No conservar la excepción original como `$previous`, porque `Throwable::__toString()` podría volver a incluir el mensaje SMTP.

Fragmento crítico:

```php
final class TransporteDeCorreoFallido extends RuntimeException
{
    public static function desde(?string $clase, ?string $cuentaHash): self
    {
        return new self(sprintf(
            'Fallo de transporte de recuperación; excepcion=%s; cuenta_hash=%s',
            $clase ?? 'desconocida',
            $cuentaHash ?? 'no-disponible',
        ));
    }
}
```

2. Crear un canal que extienda `Illuminate\Notifications\Channels\MailChannel`, capture `Symfony\Component\Mailer\Exception\TransportExceptionInterface` y relance exclusivamente la excepción saneada.

3. En `RestablecerContrasenaNotification`, sobrescribir `via()` para devolver el canal por clase:

```php
public function via(object $notifiable): array
{
    return [CorreoDeRecuperacion::class];
}
```

Conservar `ShouldQueueAfterCommit`, `ShouldBeEncrypted`, `Queueable`, el token y la URL firmada.

4. No añadir `failed()` como única solución: el worker guarda `failed_jobs.exception` antes de que el callback `failed()` sea suficiente para reemplazar la excepción original.

Test TDD completo:

```php
use App\Exceptions\Recuperacion\TransporteDeCorreoFallido;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Contracts\Mail\Factory as MailFactory;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Symfony\Component\Mailer\Exception\TransportException;

it('no deja el correo ni el mensaje SMTP en failed_jobs', function () {
    config()->set('queue.default', 'database');

    $usuario = User::factory()->create([
        'email' => 'ana@ejemplo.invalid',
    ]);

    $mailer = Mockery::mock(MailFactory::class);
    $mailer->shouldReceive('mailer')->andReturnSelf();
    $mailer->shouldReceive('send')
        ->once()
        ->andThrow(new TransportException('550 <ana@ejemplo.invalid> rechazado'));

    app()->instance(MailFactory::class, $mailer);

    $escrito = [];
    Log::listen(function ($evento) use (&$escrito): void {
        $escrito[] = $evento->message.' '.json_encode($evento->context);
    });

    Notification::send(
        $usuario,
        new RestablecerContrasenaNotification('token-de-prueba'),
    );

    $this->artisan('queue:work database --once --tries=1')
        ->assertExitCode(0);

    $fallo = (string) DB::table('failed_jobs')->latest('id')->value('exception');

    expect($fallo)
        ->toContain(TransporteDeCorreoFallido::class)
        ->toContain(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'))
        ->not->toContain('ana@ejemplo.invalid')
        ->not->toContain('550');

    expect(implode("\n", $escrito))
        ->not->toContain('ana@ejemplo.invalid');
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php --filter='failed_jobs|transporte'
```

Salida esperada antes de corregir: `FAIL`, porque el worker persiste la excepción de transporte original.  
Salida esperada después: `PASS`, con `failed_jobs.exception` saneado y sin correo en logs.

Criterios de aceptación:

- La notificación sigue siendo encolada, cifrada y enviada después del commit.
- La excepción almacenada contiene solo clase y huella.
- No se conserva la excepción SMTP original como excepción previa.
- El mensaje SMTP y la dirección no aparecen en `failed_jobs.exception` ni en logs.
- El test existente de `Queue::assertPushed()` continúa verificando `shouldBeEncrypted` y `afterCommit`.

Verificación global de las rutas y archivos tocados:

```bash
php -d memory_limit=1G ./vendor/bin/pest \
tests/Feature/TopePorCuentaEnRecuperacionTest.php \
tests/Feature/CorreoRestablecerContrasenaTest.php \
tests/Feature/RegistroDeAccesosTest.php \
tests/Feature/SecretosFueraDeLaColaTest.php \
tests/Feature/UnaSolaPuertaDeAccesoTest.php
```

Salida esperada: `PASS`, sin errores ni fallos.

Verificación de formato y análisis estático:

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress
```

Salida esperada: formato correcto y análisis PHPStan nivel 8 sin errores.

## Fuera de alcance

- No modificar `.env`, `.env.example`, archivos SOPS, certificados, claves, credenciales ni configuraciones de secretos.
- No modificar `.githooks/strix-guard.sha256` ni otros cambios ajenos.
- No crear ni reactivar `POST /restablecer-contrasena`; la ruta antigua debe seguir devolviendo `404`.
- No implementar ventana deslizante; la ventana fija de `3600` segundos queda documentada.
- No mover la emisión a un job distinto del mecanismo de notificaciones ya existente.
- No cambiar la cuota de terceros ni intentar resolver la saturación de workers.
- No alterar el límite por IP de Filament salvo lo necesario para probar las rutas indicadas.
- No cambiar migraciones, tablas, collation ni el esquema de usuarios.
- No ejecutar `git checkout`, `git switch`, `stash`, `reset`, commits, push, publicación ni apertura de PR.

PLAN_LISTO
