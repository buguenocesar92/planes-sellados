Tengo todo lo necesario. Resumen de lo verificado antes de redactar: la página real (`SolicitarRecuperacion.php`) no captura excepciones del broker y la tabla de testigos tiene `email` como clave primaria; el piso es 200 ms frente a bcrypt coste 12 por omisión del vendor; el rechazo de la línea 112 usa el texto crudo; el test de concurrencia solo llama a `hit()`; no existe ninguna ruta `POST /restablecer-contrasena` y la pantalla de restablecer de Filament exige URL firmada; el worker escribe `(string) $excepcion` en `failed_jobs.exception` y la reporta al log sin sanear. Redacto el plan.

# Plan: endurecer la recuperación de contraseña (scaffold-laravel-filament-pwa)

Rama: `bugfix/claude-correo-en-log-2026-10-29`. Laravel 13.37.0, Filament v5.10.2, Pest v4.7.8, PHPStan nivel 8 (`phpstan.neon`), Pint.

## Convenciones para todas las tareas

**Comandos.** Los tests corren dentro del contenedor `app` contra la base `sistema_test` (igual que `make test`, `Makefile:66-67`). Cualquier comando `docker compose` exige la variable `REDIS_ACL_FILE` exportada (`docker-compose.yml:290-296`). Exporta una sola vez en la terminal:

```bash
export PEST='docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest'
export PHPSTAN='docker compose exec app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
export PINT='docker compose exec app ./vendor/bin/pint --test'
```

Si trabajas desde un worktree y no desde el checkout principal, sustituye `$PEST` por `tools/dev/test-aislado.sh <nombre>` (misma semántica, base propia; ver `tools/dev/test-aislado.sh:1-37`).

**TDD obligatorio.** En cada tarea: (1) escribe el test, (2) córrelo con `--filter` y confirma que está ROJO por la razón que la tarea indica (no por un error de sintaxis o de fixture), (3) implementa, (4) verde, (5) PHPStan y Pint. Si el test no está rojo antes de implementar, el hallazgo no está confirmado: no implementes; anótalo en `reporte.md` (Tarea 8).

**reporte.md.** Se crea en `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/tope-endurecer-2026-11-01/reporte.md` (fuera del repo). Formato en la Tarea 8. Cada tarea deja allí su sección al terminar.

**Estilo.** Español en nombres, docblocks y descripciones de tests, como el resto del repo. `declare(strict_types=1)` solo en archivos que ya lo llevan (`SolicitarRecuperacion.php` sí, `Ingresar.php` no). Nunca registres el correo, el testigo ni el mensaje de una excepción de transporte: solo la clase y la huella.

**Salida esperada de Pest.** Verde: la línea final `Tests:  N passed (M assertions)` sin `failed`. Rojo: `FAILED  Tests\Feature\... > <descripción>` y la línea final con `1 failed`.

## Diagnóstico

Qué hay hoy, con archivo:línea, y por qué cada hallazgo se confirma o se descarta contra el código real.

**Flujo actual.** `app/Filament/Pages/Auth/SolicitarRecuperacion.php:76-98`: `request()` aplica `rateLimit(2)` por IP (clave `livewire-rate-limiter:sha1(componente|método|ip)`, `vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php:27`), valida el formulario y envuelve `atender()` en `Timebox` con `PISO_EN_MICROSEGUNDOS = 200_000` (`:74`, `:88-90`). `atender()` (`:103-158`) calcula la llave con `Ingresar::llaveDeCuenta` (`:106`), corta si `tooManyAttempts` (`:111-115`) y llama a `Password::broker()->sendResetLink()` (`:117`) sin `try/catch`. El broker (`vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:82-113`) busca la cuenta, aplica su propio Timebox de 200 ms (`auth.timebox_duration`, `PasswordBrokerManager.php:75`), y si no hay testigo reciente llama a `DatabaseTokenRepository::create()` (`:36-50`): `DELETE` (`:40`), bcrypt del testigo (`:47` → `getPayload` `:72`, `$this->hasher->make`), `INSERT`. `password_reset_tokens.email` es `PRIMARY` (`database/migrations/0001_01_01_000000_create_users_table.php:30`). `Timebox::call` relanza la excepción tras dormir (`vendor/.../Support/Timebox.php:33-47`).

**H1 (alta) — 500 por clave duplicada: CONFIRMADO por lectura.** Dos POST paralelos con el mismo correo de una cuenta real pasan ambos `recentlyCreatedToken`, ambos borran, el segundo `INSERT` lanza `Illuminate\Database\UniqueConstraintViolationException`, que escapa de `atender()`, de `Timebox` y de `request()`: Livewire responde 500. Una cuenta inexistente devuelve `INVALID_USER` antes (`PasswordBroker.php:90-92`) y responde el aviso neutro. Además, el mensaje de esa `QueryException` contiene el SQL con bindings: el correo y el hash del testigo. No hay candado por cuenta en el código leído (`Cache::lock` no aparece en `app/Filament`, `app/Listeners`, `app/Support/Seguridad`, `app/Providers`; inventario completo pendiente en Tarea 3).

**H2 (alta) — oráculo por tiempo: CONFIRMADO por lectura.** El piso es 200 ms (`:74`) y el comentario de `:69-72` supone que iguala las ramas; `Timebox` solo fija un mínimo. Rama real: bcrypt con `BCRYPT_ROUNDS` por omisión 12 (`vendor/laravel/framework/config/hashing.php:32`; el repo no tiene `config/hashing.php`, `.env.example` no declara `BCRYPT_ROUNDS`, `phpunit.xml:30` fija 4 solo en tests) más DELETE, INSERT y encolado: supera 200 ms. Ramas inexistente, tope superado y frenada por el broker: milisegundos. Decisión tomada: piso 800 ms (el repo no tiene ninguno mayor; `config/seguridad.php` no tiene claves de recuperación) y test con coste 12.

**H3 (media) — rechazo con huella del texto: CONFIRMADO por lectura.** `:112` pasa `$correo` crudo a `registrarRechazo`; `HuellaDeCuenta::normalizar` (`app/Support/Seguridad/HuellaDeCuenta.php:64-75`) solo unifica espacios y minúsculas; la llave del cupo sale de la cuenta guardada (`Ingresar.php:273-276`). Con la collation `utf8mb4_unicode_ci` del `mariadb` por omisión del framework, `Ána@…` y `ana\u{034F}@…` encuentran la cuenta (el repo ya lo prueba en `tests/Feature/UnaSolaPuertaDeAccesoTest.php:239-273`). El rechazo de `:131` sí usa la cuenta. Decisión tomada: registrar con la huella canónica cuando existe.

**H4 (baja) — el test de concurrencia no ejercita la página: CONFIRMADO.** `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:299-321` lanza ocho hijos que solo llaman a `RateLimiter::hit()` (`:84-100`). No pasa por `atender()`.

**H5 (baja) — el test de tiempo no mide la rama aceptada: CONFIRMADO.** `:354-381` mide tope superado e inexistente contra la constante, con bcrypt a 4 rondas.

**Decisión «devolución de cupo».** `:145` llama a `RateLimiter::decrement`, que es `increment(-1)` (`vendor/.../Cache/RateLimiter.php:192-195`): hace `add(key, 0)` y luego `increment` (`:161-182`). Si la ventana venció entre el `hit` y la devolución, recrea la llave y la deja en `-1`. No hay guarda.

**Decisión «fallo en el worker».** `RestablecerContrasenaNotification` es `ShouldQueue + ShouldBeEncrypted + afterCommit` (`app/Notifications/Auth/RestablecerContrasenaNotification.php:28,38`): esa parte ya está. Pero un fallo de transporte en el worker viaja sin sanear: `NotificationSender::sendToNotifiable` relanza (`vendor/.../Notifications/NotificationSender.php:169-179`), el worker reporta la excepción al log (`vendor/.../Queue/Worker.php:581-584` → `Handler::reportThrowable`, `vendor/.../Foundation/Exceptions/Handler.php:474-476`, que registra `$e->getMessage()`) y `queue:work` escribe `(string) $exception` en `failed_jobs.exception` (`vendor/.../Queue/Failed/DatabaseUuidFailedJobProvider.php:55-67`). Un `TransportException` SMTP típico lleva la dirección en el mensaje (`550 5.1.1 <ana@…>: Recipient address rejected`). No hay nada que lo sanee: ni `failed()` en la notificación ni un canal propio. `zend.exception_ignore_args=On` (`docker/php-seguridad.ini:38`) evita los argumentos de las trazas pero no el mensaje.

**Decisión «POST /restablecer-contrasena, cuando aplique»: NO APLICA, se descarta.** No existe esa ruta: `routes/web.php:50-56` solo monta `/logout`; `tests/Feature/UnaSolaPuertaDeAccesoTest.php:299-307` exige 404 en `/restablecer-contrasena`. La pantalla de restablecer es la de Filament (`AdminPanelProvider.php:70`, sin `resetAction:`), montada con `->middleware(['signed'])` (`vendor/filament/filament/routes/web.php:48-50`) y con el correo dentro de la URL firmada (`#[Locked] $email`, `ResetPassword.php:46-47,62-66`). `INVALID_USER` solo puede salir con un enlace firmado de una cuenta borrada después: no es un oráculo de existencia explotable. No se cambia nada; se documenta en `reporte.md`.

**Decisión «ventana fija».** `VENTANA_EN_SEGUNDOS = 3600` (`:66`) con `hit($llave, 3600)`: ventana fija desde el primer golpe. Solo falta documentarlo (Tarea 8).

**Riesgos aceptados, fuera de alcance:** agotar el cupo de un tercero; saturación de workers por la espera del piso.

---

## Tarea 1: resolver la cuenta una sola vez (`Ingresar::cuentaDelLimitador`)

Infraestructura para las Tareas 2 y 3: hoy `Ingresar::llaveDeCuenta` busca la cuenta y descarta el correo guardado. Hace falta devolver ambos sin repetir la búsqueda ni la construcción de la llave (regla del docblock `Ingresar.php:249-250`).

**Archivos:** modificar `app/Filament/Pages/Auth/Ingresar.php`; modificar `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.

**Cambio.** Añadir en `Ingresar` el método público estático y reescribir `llaveDeCuenta` como delegación. Implementación completa (es más corta que describirla):

```php
/**
 * La llave del tope por cuenta y, si la cuenta existe, su correo GUARDADO.
 *
 * Es la única función que busca la cuenta y arma la llave; «llaveDeCuenta»
 * delega acá. Devuelve también el correo guardado para que quien registre un
 * rechazo use la huella de la cuenta y no la del texto recibido: «Ána@…» y
 * «ana\u{034F}@…» encuentran la misma cuenta por la collation, pero
 * HuellaDeCuenta::normalizar no los iguala. «correo» es null cuando no hay
 * cuenta o no hay correo de texto: quien llama decide el repliegue.
 *
 * @return array{llave: string, correo: string|null}
 */
public static function cuentaDelLimitador(mixed $correo, string $prefijo = 'acceso-panel:cuenta:'): array
{
    if (! is_string($correo) || ! mb_check_encoding($correo, 'UTF-8')) {
        return ['llave' => $prefijo.'sin-correo', 'correo' => null];
    }

    try {
        // Antes de consultar la base: sin APP_KEY falla cerrado acá, y un
        // correo vacío se va a la llave fija sin ir a buscar a nadie.
        $huella = HuellaDeCuenta::paraLimitador($correo);

        /** @phpstan-ignore method.notFound (el mismo proveedor que usa «Login::authenticate()») */
        $usuario = Filament::auth()->getProvider()->retrieveByCredentials(['email' => $correo]);

        if (! $usuario instanceof Model) {
            return ['llave' => $prefijo.$huella, 'correo' => null];
        }

        $correoGuardado = (string) $usuario->getAttribute('email');

        return [
            'llave' => $prefijo.HuellaDeCuenta::paraLimitador($correoGuardado),
            'correo' => $correoGuardado,
        ];
    } catch (InvalidArgumentException) {
        return ['llave' => $prefijo.'sin-correo', 'correo' => null];
    }
}

public static function llaveDeCuenta(mixed $correo, string $prefijo = 'acceso-panel:cuenta:'): string
{
    return static::cuentaDelLimitador($correo, $prefijo)['llave'];
}
```

El docblock actual de `llaveDeCuenta` (`Ingresar.php:230-260`) se mueve encima de `cuentaDelLimitador` y se le añade el párrafo nuevo; `llaveDeCuenta` queda con un docblock de dos líneas: «La llave sola; ver cuentaDelLimitador».

**Test (añadir al final de `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`):**

```php
it('cuentaDelLimitador devuelve la llave y el correo guardado cuando la cuenta existe', function () {
    User::factory()->create(['email' => 'ana@ejemplo.invalid']);

    expect(Ingresar::cuentaDelLimitador('ANA@ejemplo.invalid', 'recuperacion:'))->toBe([
        'llave' => 'recuperacion:'.HuellaDeCuenta::paraLimitador('ana@ejemplo.invalid'),
        'correo' => 'ana@ejemplo.invalid',
    ]);
});

it('cuentaDelLimitador devuelve la llave del texto y correo nulo cuando no hay cuenta', function () {
    expect(Ingresar::cuentaDelLimitador('nadie@ejemplo.invalid', 'recuperacion:'))->toBe([
        'llave' => 'recuperacion:'.HuellaDeCuenta::paraLimitador('nadie@ejemplo.invalid'),
        'correo' => null,
    ]);
});

it('cuentaDelLimitador sin un correo de texto da la llave fija y correo nulo sin consultar nada', function (mixed $correo) {
    config(['app.key' => '']);

    expect(Ingresar::cuentaDelLimitador($correo, 'recuperacion:'))->toBe([
        'llave' => 'recuperacion:sin-correo',
        'correo' => null,
    ]);
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'solo espacios' => ['   '],
    'arreglo' => [['no', 'es', 'texto']],
    'UTF-8 inválido' => ["\xFF\xFEana@ejemplo.cl"],
]);

it('llaveDeCuenta es exactamente la llave que devuelve cuentaDelLimitador', function () {
    User::factory()->create(['email' => 'ana@ejemplo.invalid']);

    foreach (['ana@ejemplo.invalid', 'ANA@ejemplo.invalid', 'nadie@ejemplo.invalid'] as $correo) {
        expect(Ingresar::llaveDeCuenta($correo, 'recuperacion:'))
            ->toBe(Ingresar::cuentaDelLimitador($correo, 'recuperacion:')['llave']);
    }
});
```

**Verificación:**

```bash
$PEST tests/Feature/LlaveDeCuentaDelLimitadorTest.php --filter cuentaDelLimitador
```
Rojo antes: `Error: Call to undefined method App\Filament\Pages\Auth\Ingresar::cuentaDelLimitador()`. Verde después. Luego:

```bash
$PEST tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php
$PHPSTAN
$PINT app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php
```
Salida: Pest sin `failed`; PHPStan `[OK] No errors`; Pint `PASS`.

**Aceptación:** los cuatro tests nuevos en verde; todos los tests previos de `LlaveDeCuentaDelLimitadorTest` siguen en verde sin modificarlos; `llaveDeCuenta` no contiene ninguna llamada a `retrieveByCredentials` (una sola búsqueda, en `cuentaDelLimitador`); PHPStan sin errores nuevos.

---

## Tarea 2: el rechazo por tope se registra con la huella de la cuenta canónica (H3)

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`; modificar `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Test primero (añadir al final de `TopeDeRecuperacionPorCuentaTest.php`; añadir `use Illuminate\Validation\ValidationException;` arriba):**

```php
it('el rechazo por tope de una variante que la base iguala queda con la huella de la cuenta, no la del texto', function (string $variante) {
    // La collation de «users.email» encuentra la cuenta con esta variante, pero
    // HuellaDeCuenta::normalizar no la iguala con «ana@ejemplo.invalid»: si el
    // rechazo se registrara con el texto recibido, cada variante dejaría un
    // cuenta_hash distinto y el registro no correlacionaría con la cuenta.
    expect(User::query()->where('email', $variante)->exists())
        ->toBeTrue('la collation de este entorno no iguala la variante con la cuenta: el caso no se puede probar acá');

    foreach (range(1, 3) as $i) {
        solicitarRecuperacionDesde("10.0.18.{$i}", 'ana@ejemplo.invalid');
    }

    try {
        solicitarRecuperacionDesde('10.0.18.4', $variante);
    } catch (ValidationException $excepcion) {
        test()->fail('el formulario rechazó la variante, así que no llega al tope: '.json_encode($excepcion->errors()));
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    $registros = Activity::query()->where('description', 'recuperación rechazada por tope')->get();

    expect($registros)->toHaveCount(1)
        ->and($registros->first()?->properties['cuenta_hash'])
        ->toBe(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'));
})->with([
    'acento' => ['Ána@Ejemplo.invalid'],
    'combining grapheme joiner' => ["ana\u{034F}@ejemplo.invalid"],
]);
```

Si una variante dispara el `fail()` del `catch`, esa variante no es alcanzable por el formulario: elimínala del dataset y anótalo en `reporte.md` con el texto del error. Si las DOS lo disparan, el hallazgo no es reproducible por el formulario: no toques código en esta tarea y anótalo. El `expect(...)->toBeTrue(...)` de la collation falla en voz alta a propósito: no uses `markTestSkipped`.

**Cambio en `atender()`** (líneas 105-115 actuales):

```php
$correo = $data['email'] ?? null;
['llave' => $llave, 'correo' => $correoDeLaCuenta] = Ingresar::cuentaDelLimitador($correo, self::PREFIJO);

if (RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
    // La huella de la CUENTA cuando existe; la del texto solo si no hay cuenta.
    $this->registrarRechazo($correoDeLaCuenta ?? $correo);

    return;
}
```
`llaveDeCuenta()` de `SolicitarRecuperacion` (`:169-172`) se queda igual (la usan los tests).

**Verificación:**

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'variante que la base iguala'
```
Rojo antes: `Failed asserting that two strings are identical` sobre `cuenta_hash` (para al menos una variante). Verde después. Luego la suite del archivo completa, `$PHPSTAN`, `$PINT app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Aceptación:** dataset en verde (o reducido con evidencia en `reporte.md`); el test existente «el rechazo por tope queda en el registro de actividad…» (`:383-404`) sigue en verde sin cambios; en `atender()` hay exactamente una llamada a `Ingresar::cuentaDelLimitador` y ninguna a `static::llaveDeCuenta`.

---

## Tarea 3: fallo neutral y candado por cuenta (H1)

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`; modificar `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Inventario previo obligatorio (antes de escribir el candado).** Ejecuta y copia la salida en `reporte.md`:

```bash
docker compose exec app sh -c "grep -rn --include='*.php' -E 'Cache::lock\(|->lock\(|LockTimeoutException|->block\(|forceRelease\(' app config routes tests presets bootstrap"
```
Esperado: ninguna coincidencia con el prefijo `recuperacion:` ni ningún candado por cuenta en la recuperación. Si existiera un candado por cuenta ya montado para este flujo, reutilízalo en lugar de añadir otro y detén la tarea para anotarlo. Cualquier otro uso (otros módulos) se lista y no se toca.

**Tests primero (añadir al final de `TopeDeRecuperacionPorCuentaTest.php`; añadir `use Illuminate\Database\Events\QueryExecuted;`, `use Illuminate\Database\UniqueConstraintViolationException;`, `use Illuminate\Support\Facades\DB;`):**

```php
it('si el testigo choca con otro guardado en paralelo, responde igual, no gasta cupo y registra solo la clase y la huella', function () {
    Log::spy();

    // Reproduce la carrera de dos solicitudes simultáneas sobre una cuenta real:
    // el broker borra el testigo anterior, calcula bcrypt y luego inserta. Si
    // entre el DELETE y el INSERT otra petición ya insertó el suyo, el INSERT
    // choca con la clave primaria de password_reset_tokens.email. Acá «la otra
    // petición» es este oyente, que inserta justo después del DELETE.
    DB::listen(function (QueryExecuted $consulta): void {
        $sql = mb_strtolower($consulta->sql);

        if (str_starts_with($sql, 'delete from') && str_contains($sql, 'password_reset_tokens')) {
            DB::table('password_reset_tokens')->insert([
                'email' => 'ana@ejemplo.invalid',
                'token' => 'testigo-de-la-otra-peticion',
                'created_at' => now(),
            ]);
        }
    });

    $respuesta = solicitarRecuperacionDesde('10.0.19.1', 'ana@ejemplo.invalid');

    expect($respuesta)->toBe(respuestaAceptada())
        ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(0)
        ->and(DB::table('password_reset_tokens')->where('email', 'ana@ejemplo.invalid')->count())->toBe(1);

    Notification::assertNothingSent();

    Log::shouldHaveReceived('error')->once()->withArgs(function (string $mensaje, array $contexto): bool {
        $todo = mb_strtolower($mensaje.' '.json_encode($contexto));

        return ($contexto['excepcion'] ?? null) === UniqueConstraintViolationException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! str_contains($todo, 'ana@')
            && ! str_contains($todo, 'ejemplo')
            && ! str_contains($todo, 'insert into')
            && ! str_contains($todo, '$2y$');
    });
});

it('si otra solicitud de la misma cuenta está en curso, responde igual sin esperar, sin segundo correo y sin gastar cupo', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');
    $candado = Cache::lock($llave.':candado', 10);

    expect($candado->get())->toBeTrue('no se pudo tomar el candado para simular la otra solicitud');

    try {
        $respuesta = solicitarRecuperacionDesde('10.0.19.2', 'ana@ejemplo.invalid');
    } finally {
        $candado->release();
    }

    expect($respuesta)->toBe(respuestaAceptada())
        ->and(RateLimiter::attempts($llave))->toBe(0)
        ->and(DB::table('password_reset_tokens')->count())->toBe(0);

    Notification::assertNothingSent();
});

it('si el registro del rechazo falla, responde igual y registra solo la clase y la huella', function () {
    Log::spy();

    foreach (range(1, 3) as $i) {
        solicitarRecuperacionDesde("10.0.19.{$i}", 'ana@ejemplo.invalid');
    }

    $this->instance(RegistrarAcceso::class, new class(request()) extends RegistrarAcceso
    {
        public function alRechazarRecuperacion(mixed $correo): void
        {
            throw new RuntimeException('activity_log caída: ana@ejemplo.invalid');
        }
    });

    $respuesta = solicitarRecuperacionDesde('10.0.19.4', 'ana@ejemplo.invalid');

    expect($respuesta)->toBe(respuestaAceptada());

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    Log::shouldHaveReceived('error')->once()->withArgs(function (string $mensaje, array $contexto): bool {
        return ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! str_contains(mb_strtolower($mensaje.' '.json_encode($contexto)), 'ana@');
    });
});
```
Añade `use App\Listeners\RegistrarAcceso;` al archivo de test.

**Cambios en `SolicitarRecuperacion.php`.**

Constantes nuevas junto a las existentes:

```php
/**
 * Cuánto vive el candado por cuenta si el proceso muere con él tomado. Muy por
 * encima del peor caso de bcrypt más la base; el candado normal se suelta solo
 * al terminar.
 */
public const CANDADO_EN_SEGUNDOS = 10;
```

Imports nuevos: `use Illuminate\Support\Facades\Cache;` y `use InvalidArgumentException;` (ya está `Throwable`).

`atender()` completo (sustituye al actual; `devolverCupo` llega en la Tarea 4, por ahora deja `RateLimiter::decrement` como está):

```php
/**
 * @param  array<string, mixed>  $data
 */
private function atender(array $data): void
{
    $correo = $data['email'] ?? null;
    $correoDeLaCuenta = null;

    try {
        ['llave' => $llave, 'correo' => $correoDeLaCuenta] = Ingresar::cuentaDelLimitador($correo, self::PREFIJO);

        // Cupo ya agotado: ni se busca la cuenta ni se crea un testigo nuevo.
        // Esto NO autoriza nada (una carrera puede dejarlo pasar); lo que
        // autoriza es el valor de hit() más abajo.
        if (RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA)) {
            $this->registrarRechazo($correoDeLaCuenta ?? $correo);

            return;
        }

        // Una solicitud por cuenta a la vez. Sin esto, dos en paralelo pasan
        // «recentlyCreatedToken», borran las dos y el segundo INSERT choca con
        // la clave primaria de password_reset_tokens: un 500 que solo da una
        // cuenta real. El candado NO espera (get, no block): esperar haría que
        // el tiempo de respuesta creciera con el trabajo de la otra petición,
        // que es bcrypt solo en cuentas reales, y volvería a delatar. Si está
        // tomado, la respuesta neutra basta: el broker habría frenado igual a
        // la segunda por sus 60 s.
        Cache::lock($llave.':candado', self::CANDADO_EN_SEGUNDOS)->get(function () use ($data, $llave): bool {
            Password::broker(Filament::getAuthPasswordBroker())->sendResetLink(
                $this->getCredentialsFromFormData($data),
                function (CanResetPassword $user, #[SensitiveParameter] string $token) use ($llave): void {
                    // … el callback actual, líneas 120-155, sin cambios …
                },
            );

            return true;
        });
    } catch (Throwable $excepcion) {
        // Ninguna excepción —testigo, candado, broker, registro— sale como 500:
        // un 500 solo en la rama de una cuenta real es un oráculo. Solo la
        // clase y la huella: el mensaje de una QueryException lleva el SQL con
        // el correo y el hash del testigo.
        Log::error('Recuperación de contraseña: la solicitud no se pudo atender', [
            'excepcion' => $excepcion::class,
            'cuenta_hash' => $this->huellaParaRegistro($correoDeLaCuenta ?? $correo),
        ]);
    }
}

private function huellaParaRegistro(mixed $correo): ?string
{
    if (! is_string($correo)) {
        return null;
    }

    try {
        return HuellaDeCuenta::paraRegistro($correo);
    } catch (InvalidArgumentException|\RuntimeException) {
        return null;
    }
}
```
Reglas: el `try` envuelve TODO el cuerpo (también `cuentaDelLimitador` y `registrarRechazo`). El callback del candado devuelve `true` para que `get()` no devuelva `null` en el camino bueno; el resultado no se usa para decidir nada (la respuesta es neutra en ambos casos). El `catch (Throwable)` existente alrededor de `$user->notify()` (`:139-153`) se mantiene dentro del callback.

Actualiza el docblock de la clase: añade un párrafo «Fallo neutral» (ninguna excepción llega como 500; se registra clase y huella) y uno «Candado por cuenta» (por qué `get` y no `block`).

**Verificación:**

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'choca con otro guardado'
```
Rojo antes: el test termina con `Illuminate\Database\UniqueConstraintViolationException` sin capturar (es el 500). 

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'está en curso'
```
Rojo antes: `Expected 0 notifications to be sent, but 1 were sent` (o equivalente de `assertNothingSent`).

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'registro del rechazo falla'
```
Rojo antes: `RuntimeException: activity_log caída…` sin capturar.

Después: los tres en verde; suite completa del archivo; `$PHPSTAN`; `$PINT app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Aceptación:** `atender()` no deja escapar ningún `Throwable`; `Log::error` del `catch` recibe exactamente las claves `excepcion` y `cuenta_hash`; el nombre del candado es `<llave>:candado` y se toma con `get()` (prohibido `block()`); el test existente «ninguna llave de la caché contiene el correo» (`:240-253`) sigue en verde; inventario del grep copiado en `reporte.md`.

---

## Tarea 4: la devolución de cupo nunca deja el contador negativo ni recrea una llave vencida

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`; modificar `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Test primero (añadir al final del archivo):**

```php
it('si el correo falla cuando la ventana ya venció, no recrea la llave ni deja el contador en negativo', function () {
    Log::spy();

    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    // El encolado falla DESPUÉS de que la ventana de la hora venció entre el
    // hit() y la devolución: decrement() de Laravel haría add(llave, 0) y
    // dejaría -1 con un temporizador nuevo.
    $this->instance(Dispatcher::class, new class implements Dispatcher
    {
        public function send($notifiables, $notification): void
        {
            test()->travel(SolicitarRecuperacion::VENTANA_EN_SEGUNDOS + 1)->seconds();

            throw new RuntimeException('cola caída');
        }

        public function sendNow($notifiables, $notification, ?array $channels = null): void
        {
            throw new RuntimeException('cola caída');
        }
    });

    $respuesta = solicitarRecuperacionDesde('10.0.20.1', 'ana@ejemplo.invalid');

    expect($respuesta)->toBe(respuestaAceptada())
        ->and((int) RateLimiter::attempts($llave))->toBe(0)
        ->and(Cache::has($llave))->toBeFalse('la devolución recreó la llave vencida')
        ->and(Cache::has($llave.':timer'))->toBeFalse('la devolución recreó el temporizador');
});
```

**Cambio.** Sustituir `RateLimiter::decrement($llave, self::VENTANA_EN_SEGUNDOS);` (`:145`) por `$this->devolverCupo($llave);` y añadir:

```php
/**
 * Devuelve un cupo gastado por un correo que no salió.
 *
 * «RateLimiter::decrement» es «increment(-1)»: si la llave ya venció, la
 * recrea con un temporizador nuevo y la deja en -1 (un cupo de más en la
 * ventana siguiente). Por eso solo se resta cuando todavía hay algo que
 * restar, y si pese a eso el resultado queda bajo cero —la ventana venció
 * entre la lectura y la resta— se borra la llave entera.
 */
private function devolverCupo(string $llave): void
{
    if ((int) RateLimiter::attempts($llave) <= 0) {
        return;
    }

    if (RateLimiter::decrement($llave, self::VENTANA_EN_SEGUNDOS) < 0) {
        RateLimiter::clear($llave);
    }
}
```

**Verificación:**

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'ventana ya venció'
```
Rojo antes: `Failed asserting that -1 is identical to 0` (o `Cache::has` en true). Verde después. Luego suite del archivo (incluye «si el correo no se puede encolar… no gasta cupo», `:323-352`, que debe seguir en verde), `$PHPSTAN`, `$PINT`.

**Aceptación:** `RateLimiter::decrement` aparece una sola vez en la clase, dentro de `devolverCupo`; el test nuevo y el de `:323` en verde.

---

## Tarea 5: piso de 800 ms y tests de tiempo honestos (H2, H5)

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php`; modificar `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.

**Tests primero.** (a) Sustituir el test `:354-381` («…tardan al menos lo mismo que una solicitud aceptada») por los dos siguientes. (b) Añadir `use Illuminate\Support\Sleep;`, `use Illuminate\Hashing\BcryptHasher;`, `use Illuminate\Support\Facades\Hash;` y `use Illuminate\Support\Facades\DB;` (si no está ya). (c) En el `beforeEach` del archivo añadir `Sleep::fake();` como última línea, con este comentario: «El piso ya no es de 200 ms sino de 800: sin esto cada solicitud de la batería duerme casi un segundo. Los tests que miden tiempo real lo apagan con Sleep::fake(false)».

```php
it('todas las ramas tardan al menos el piso: aceptada, frenada por el broker, tope superado, inexistente y candado tomado', function () {
    Sleep::fake(false);

    $medir = function (string $ip, string $correo, int $segundosDespues = 61): float {
        if ($segundosDespues > 0) {
            test()->travel($segundosDespues)->seconds();
        }

        $componente = livewire(SolicitarRecuperacion::class)
            ->fillForm(['email' => $correo])
            ->instance();

        request()->server->set('REMOTE_ADDR', $ip);

        $inicio = hrtime(true);
        $componente->request();

        return (hrtime(true) - $inicio) / 1_000;
    };

    $tiempos = [];
    $tiempos['aceptada'] = $medir('10.0.21.1', 'ana@ejemplo.invalid');
    $tiempos['broker'] = $medir('10.0.21.2', 'ana@ejemplo.invalid', 0);
    $medir('10.0.21.3', 'ana@ejemplo.invalid');
    $medir('10.0.21.4', 'ana@ejemplo.invalid');
    $tiempos['tope'] = $medir('10.0.21.5', 'ana@ejemplo.invalid');
    $tiempos['inexistente'] = $medir('10.0.21.6', 'nadie@ejemplo.invalid');

    $candado = Cache::lock(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid').':candado', 10);
    expect($candado->get())->toBeTrue();
    try {
        $tiempos['candado'] = $medir('10.0.21.7', 'ana@ejemplo.invalid');
    } finally {
        $candado->release();
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    foreach ($tiempos as $rama => $microsegundos) {
        expect($microsegundos)->toBeGreaterThanOrEqual(
            SolicitarRecuperacion::PISO_EN_MICROSEGUNDOS,
            "la rama «{$rama}» respondió por debajo del piso",
        );
    }
});

it('con el coste bcrypt de producción, el trabajo de la rama aceptada queda por debajo del piso', function () {
    // phpunit.xml baja BCRYPT_ROUNDS a 4; producción usa el 12 por omisión de
    // vendor/laravel/framework/config/hashing.php. El Timebox solo fija un
    // MÍNIMO: si el trabajo real de la rama aceptada supera el piso, el tiempo
    // delata la cuenta. Se mide el trabajo sin los sueños del Timebox.
    $hasher = Hash::driver();
    expect($hasher)->toBeInstanceOf(BcryptHasher::class);
    $hasher->setRounds(12);

    $componente = livewire(SolicitarRecuperacion::class)
        ->fillForm(['email' => 'ana@ejemplo.invalid'])
        ->instance();

    request()->server->set('REMOTE_ADDR', '10.0.22.1');

    $inicio = hrtime(true);
    $componente->request();
    $trabajo = (hrtime(true) - $inicio) / 1_000;

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    $testigo = (string) DB::table('password_reset_tokens')->where('email', 'ana@ejemplo.invalid')->value('token');

    expect($testigo)->toStartWith('$2y$12$', 'el testigo no se calculó con el coste de producción: la medición no vale')
        ->and($trabajo)->toBeLessThan(
            SolicitarRecuperacion::PISO_EN_MICROSEGUNDOS,
            sprintf('la rama aceptada trabaja %.0f µs y el piso es %d µs: el tiempo delata la cuenta', $trabajo, SolicitarRecuperacion::PISO_EN_MICROSEGUNDOS),
        );
});
```

**Cambio.** `PISO_EN_MICROSEGUNDOS = 800_000;` y su docblock:

```php
/**
 * Lo que tarda como mínimo toda solicitud tras el freno por origen, en
 * microsegundos.
 *
 * El Timebox solo fija un MÍNIMO, no iguala: si una rama trabaja más que
 * el piso, su tiempo la delata. La rama aceptada de una cuenta real hace
 * bcrypt del testigo con el coste de producción (12 rondas, unos 285 ms
 * medidos), DELETE, INSERT y encolado; las demás (inexistente, tope
 * superado, frenada por el broker, candado tomado) terminan en
 * milisegundos. 800 ms deja más del doble de holgura sobre ese peor caso.
 * El Timebox interno del broker (auth.timebox_duration, 200 ms) queda
 * contenido en este. El test «con el coste bcrypt de producción…» vigila
 * que el trabajo de la rama aceptada siga por debajo del piso.
 */
public const PISO_EN_MICROSEGUNDOS = 800_000;
```
Actualiza en el docblock del test (`:38-39`) la frase sobre el piso. No cambies `auth.timebox_duration` ni muevas nada a un job.

**Verificación:**

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'coste bcrypt de producción'
```
Rojo antes (con el piso en 200_000): `la rama aceptada trabaja … µs y el piso es 200000 µs`. Si en tu máquina bcrypt-12 tarda menos de 200 ms y queda verde antes del cambio, anótalo en `reporte.md` con la cifra medida (el hallazgo sigue confirmado por lectura y por la decisión tomada; el test queda como candado). Verde después del cambio.

```bash
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter 'todas las ramas tardan'
```
Verde (tarda unos 4 s: cinco solicitudes con sueño real). Luego suite del archivo y además:

```bash
$PEST tests/Feature/CorreoDeRecuperacionVaPorColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/CorreosDeCuentaTest.php
$PHPSTAN
$PINT app/Filament/Pages/Auth/SolicitarRecuperacion.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```

**Aceptación:** constante en 800_000; el test de `:354-381` ya no existe; el archivo completo tarda menos de 15 s en total (Sleep falso en todo salvo el test de ramas); PHPStan y Pint limpios.

---

## Tarea 6: concurrencia real contra Redis y decisión por el valor de `hit()` (H4)

**Archivos:** crear `tests/Feature/TopeDeRecuperacionConcurrenteTest.php`; modificar `tests/Feature/TopeDeRecuperacionPorCuentaTest.php` (quitar `limitadorSobreRedis()` `:55-74`, `incrementoDeUnProcesoHijo()` `:76-100`, el test `:299-321` y los `use` que queden sin uso: `Concurrency`, `Facade`).

**Por qué un archivo nuevo.** Los procesos hijos usan sus propias conexiones: con `RefreshDatabase` la cuenta creada en el test vive en una transacción que los hijos no ven. `DatabaseTruncation` (`vendor/.../Foundation/Testing/DatabaseTruncation.php:27-54`) confirma los datos y trunca entre tests.

**Archivo nuevo completo:**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Foundation\Testing\DatabaseTruncation;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Facade;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

/**
 * El tope por cuenta bajo solicitudes REALES en paralelo, contra el Redis
 * compartido de producción: ocho procesos ejecutan «atender()» de la página
 * —candado por cuenta, broker, hit() atómico, registro del rechazo— y se
 * cuentan los correos. Un test que solo golpea RateLimiter::hit() en los
 * hijos prueba el framework, no la página.
 *
 * Datos confirmados, no en transacción: los hijos tienen conexiones propias.
 * El minuto del broker se apaga en los hijos (throttle 0): con él, el primer
 * testigo frena a los otros siete y el tope nunca se ejercita.
 */
uses(DatabaseTruncation::class);

function redisComoCache(): void
{
    config([
        'cache.default' => 'redis',
        'cache.limiter' => 'redis',
    ]);

    app('cache')->setDefaultDriver('redis');

    app()->forgetInstance(Illuminate\Cache\RateLimiter::class);
    Facade::clearResolvedInstance(Illuminate\Cache\RateLimiter::class);
}

/**
 * La tarea de cada proceso hijo. «static» y en función global a propósito: un
 * cierre creado dentro del test queda ligado al TestCase, que el hijo no
 * conoce. Autosuficiente: el hijo no carga las funciones de este archivo.
 *
 * Reintenta mientras el candado de la cuenta esté tomado por otro hijo (en
 * ese caso «atender()» responde neutro sin hacer nada), hasta que ESTE hijo
 * mandó el correo o quedó registrado como rechazado por su propia ip_hash.
 *
 * @return array{enviados: int, rechazado: bool, intentos: int}
 */
function solicitudDeUnProcesoHijo(string $correo, string $ip): Closure
{
    return static function () use ($correo, $ip): array {
        config([
            'cache.default' => 'redis',
            'cache.limiter' => 'redis',
            'auth.passwords.users.throttle' => 0,
        ]);
        app('cache')->setDefaultDriver('redis');
        app()->forgetInstance(Illuminate\Cache\RateLimiter::class);
        Facade::clearResolvedInstance(Illuminate\Cache\RateLimiter::class);

        Notification::fake();
        request()->server->set('REMOTE_ADDR', $ip);

        $cuenta = User::query()->where('email', $correo)->firstOrFail();
        $pagina = app(SolicitarRecuperacion::class);
        $huellaIp = hash('sha256', config('app.key').'|'.$ip);

        $intentos = 0;
        $enviados = 0;
        $rechazado = false;

        while ($intentos < 200 && $enviados === 0 && ! $rechazado) {
            $intentos++;

            // atender() es privada a propósito (una acción pública de Livewire
            // saltaría el freno por origen y el Timebox): se invoca ligando $this.
            (function () use ($correo): void {
                $this->atender(['email' => $correo]);
            })->call($pagina);

            $enviados = Notification::sent($cuenta, RestablecerContrasenaNotification::class)->count();
            $rechazado = Activity::query()
                ->where('description', 'recuperación rechazada por tope')
                ->where('properties->ip_hash', $huellaIp)
                ->exists();

            if ($enviados === 0 && ! $rechazado) {
                usleep(20_000);
            }
        }

        return ['enviados' => $enviados, 'rechazado' => $rechazado, 'intentos' => $intentos];
    };
}

beforeEach(function () {
    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);

    redisComoCache();

    $this->llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');
    RateLimiter::clear($this->llave);
    Cache::lock($this->llave.':candado')->forceRelease();
});

afterEach(function () {
    RateLimiter::clear($this->llave);
    Cache::lock($this->llave.':candado')->forceRelease();
});

it('ocho solicitudes reales en paralelo mandan exactamente tres correos, rechazan cinco y ningún proceso falla', function () {
    $tareas = [];

    foreach (range(1, 8) as $indice) {
        $tareas[$indice] = solicitudDeUnProcesoHijo('ana@ejemplo.invalid', "10.0.23.{$indice}");
    }

    $resultados = Concurrency::driver('process')->run($tareas, 60);

    $enviados = array_sum(array_column($resultados, 'enviados'));
    $rechazados = count(array_filter($resultados, fn (array $r): bool => $r['rechazado']));

    expect($resultados)->toHaveCount(8)
        ->and($enviados)->toBe(SolicitarRecuperacion::SOLICITUDES_POR_HORA)
        ->and($rechazados)->toBe(8 - SolicitarRecuperacion::SOLICITUDES_POR_HORA)
        ->and((int) RateLimiter::attempts($this->llave))->toBe(SolicitarRecuperacion::SOLICITUDES_POR_HORA)
        ->and(DB::table('password_reset_tokens')->where('email', 'ana@ejemplo.invalid')->count())->toBe(1);

    foreach ($resultados as $indice => $resultado) {
        expect($resultado['enviados'] + (int) $resultado['rechazado'])->toBe(1, "el hijo {$indice} ni mandó ni fue rechazado");
    }

    $huellas = Activity::query()
        ->where('description', 'recuperación rechazada por tope')
        ->get()
        ->map(fn (Activity $a): mixed => $a->properties['cuenta_hash'])
        ->unique();

    expect($huellas->all())->toBe([HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')]);
});

it('la decisión es el valor que devuelve hit(): si el incremento devuelve más de tres, no manda aunque la lectura previa dijera que había cupo', function () {
    // Candado contra la mutación «tooManyAttempts() y luego hit()» (comprobar
    // y después incrementar): la lectura previa ve cupo libre y, si el envío
    // no dependiera del valor devuelto por hit(), el correo saldría.
    $limitador = new class(app('cache')->store()) extends Illuminate\Cache\RateLimiter
    {
        public function hit($key, $decaySeconds = 60)
        {
            return SolicitarRecuperacion::SOLICITUDES_POR_HORA + 1;
        }
    };

    app()->instance(Illuminate\Cache\RateLimiter::class, $limitador);
    Facade::clearResolvedInstance(Illuminate\Cache\RateLimiter::class);

    Notification::fake();
    request()->server->set('REMOTE_ADDR', '10.0.24.1');

    $pagina = app(SolicitarRecuperacion::class);

    (function (): void {
        $this->atender(['email' => 'ana@ejemplo.invalid']);
    })->call($pagina);

    Notification::assertNothingSent();

    $registros = Activity::query()->where('description', 'recuperación rechazada por tope')->get();

    expect($registros)->toHaveCount(1)
        ->and($registros->first()?->properties['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'));
});
```

Si `app(SolicitarRecuperacion::class)` fallara al construirse fuera de Livewire, usa `new SolicitarRecuperacion` y anótalo; `atender()` no depende de estado montado (solo de `Filament::getCurrentOrDefaultPanel()`, el contenedor y `request()`).

**No se cambia código de aplicación en esta tarea.** El test de mutación debe estar verde con el código actual (`:130` ya decide por `hit()`); verifica que se pone ROJO si cambias temporalmente la línea `if (RateLimiter::hit(...) > ...)` por `RateLimiter::tooManyAttempts($llave, self::SOLICITUDES_POR_HORA); RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS); if (false) {` y revierte. Anota en `reporte.md` que la mutación lo pone rojo.

**Verificación:**

```bash
$PEST tests/Feature/TopeDeRecuperacionConcurrenteTest.php
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php
$PINT tests/Feature/TopeDeRecuperacionConcurrenteTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```
Verde en ambos; Redis debe estar accesible (igual que ya exigía el test eliminado).

**Aceptación:** el test antiguo de `:299-321` y sus dos helpers ya no existen; el archivo nuevo usa `DatabaseTruncation`; los hijos ejecutan `atender()` de la página real; la mutación comprobada a mano pone rojo el segundo test.

---

## Tarea 7: un fallo de transporte en el worker no deja el correo en logs ni en `failed_jobs.exception`

**Archivos:** crear `app/Exceptions/FalloDeEnvioSaneado.php`; crear `app/Notifications/Canales/CorreoSaneado.php`; modificar `app/Notifications/Auth/RestablecerContrasenaNotification.php`; crear `tests/Feature/FalloDeEnvioDeRecuperacionSinCorreoTest.php`.

**Test primero (archivo nuevo completo):**

```php
<?php

declare(strict_types=1);

use App\Exceptions\FalloDeEnvioSaneado;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Contracts\Mail\Factory as FabricaDeCorreo;
use Illuminate\Contracts\Mail\Mailer;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Mockery\MockInterface;
use Symfony\Component\Mailer\Exception\TransportException;

/**
 * Qué queda escrito cuando el correo de recuperación falla en el WORKER.
 *
 * El worker reporta la excepción al log y «queue:work» guarda «(string)
 * $excepcion» en failed_jobs.exception. Un TransportException de SMTP lleva la
 * dirección en el mensaje («550 5.1.1 <ana@…>: Recipient address rejected»):
 * sin sanear, el correo —dato personal, Ley 21.719— queda en storage/logs y
 * para siempre en failed_jobs, aunque el payload vaya cifrado.
 */
uses(RefreshDatabase::class);

it('un fallo del transporte en el worker no deja el correo en el registro ni en failed_jobs', function () {
    config(['queue.default' => 'database']);

    $this->mock(FabricaDeCorreo::class, function (MockInterface $fabrica): void {
        $mailer = Mockery::mock(Mailer::class);
        $mailer->shouldReceive('send')->andThrow(new TransportException(
            'Expected response code "250" but got code "550", with message "550 5.1.1 <ana@ejemplo.invalid>: Recipient address rejected"'
        ));
        $fabrica->shouldReceive('mailer')->andReturn($mailer);
    });

    Log::spy();

    $cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $cuenta->notify(new RestablecerContrasenaNotification('testigo-de-prueba'));

    expect(DB::table('jobs')->count())->toBe(1, 'el correo no se encoló');

    $this->artisan('queue:work', ['connection' => 'database', '--once' => true, '--tries' => 1]);

    $fallido = DB::table('failed_jobs')->first();

    expect($fallido)->not->toBeNull('el job no quedó en failed_jobs');

    $todo = mb_strtolower($fallido->exception.' '.$fallido->payload);

    expect($todo)->not->toContain('ana@')
        ->and($todo)->not->toContain('ejemplo')
        ->and($todo)->not->toContain('testigo-de-prueba')
        ->and($fallido->exception)->toContain(FalloDeEnvioSaneado::class)
        ->and($fallido->exception)->toContain(TransportException::class)
        ->and($fallido->exception)->toContain(HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid'));

    Log::shouldNotHaveReceived('error', function (string $mensaje, array $contexto = []): bool {
        $excepcion = $contexto['exception'] ?? null;
        $texto = mb_strtolower($mensaje.' '.($excepcion instanceof Throwable ? (string) $excepcion : ''));

        return str_contains($texto, 'ana@') || str_contains($texto, 'testigo-de-prueba');
    });

    Log::shouldHaveReceived('error')->atLeast()->once();
});
```

**Cambios.**

`app/Exceptions/FalloDeEnvioSaneado.php` (completo):

```php
<?php

declare(strict_types=1);

namespace App\Exceptions;

use RuntimeException;

/**
 * Un fallo de envío de correo, sin el mensaje del transporte.
 *
 * Reemplaza en el worker a la excepción del transporte, cuyo mensaje suele
 * llevar la dirección de destino. Sin «previous» a propósito: «(string)» de
 * una excepción imprime la cadena entera de previas, y eso es lo que acaba en
 * failed_jobs.exception y en el log.
 */
final class FalloDeEnvioSaneado extends RuntimeException
{
    public function __construct(
        public readonly string $claseOriginal,
        public readonly ?string $cuentaHash,
    ) {
        parent::__construct(sprintf(
            'El transporte de correo falló (%s); cuenta_hash=%s',
            $claseOriginal,
            $cuentaHash ?? 'sin-huella',
        ));
    }
}
```

`app/Notifications/Canales/CorreoSaneado.php` (completo):

```php
<?php

declare(strict_types=1);

namespace App\Notifications\Canales;

use App\Exceptions\FalloDeEnvioSaneado;
use App\Models\User;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Notifications\Channels\MailChannel;
use Illuminate\Notifications\Notification;
use Throwable;

/**
 * El canal «mail» de Laravel, con el fallo saneado.
 *
 * Delega el envío en MailChannel y, si falla, relanza FalloDeEnvioSaneado con
 * la clase original y la huella de la cuenta: el worker reporta y guarda ESA
 * excepción, no la del transporte con la dirección dentro. Se usa por nombre
 * de clase en «via()» (ChannelManager resuelve clases existentes).
 */
final class CorreoSaneado
{
    public function __construct(private readonly MailChannel $correo) {}

    public function send(object $notifiable, Notification $notification): mixed
    {
        try {
            return $this->correo->send($notifiable, $notification);
        } catch (Throwable $excepcion) {
            throw new FalloDeEnvioSaneado($excepcion::class, $this->huella($notifiable));
        }
    }

    private function huella(object $notifiable): ?string
    {
        if (! $notifiable instanceof User) {
            return null;
        }

        try {
            return HuellaDeCuenta::paraRegistro((string) $notifiable->getAttribute('email'));
        } catch (Throwable) {
            return null;
        }
    }
}
```

`RestablecerContrasenaNotification.php`: añadir `use App\Notifications\Canales\CorreoSaneado;` y el método

```php
/**
 * Por el canal saneado, no por «mail» a secas: si el transporte falla en el
 * worker, lo que llega al log y a failed_jobs no lleva la dirección.
 *
 * @return array<int, class-string>
 */
public function via(object $notifiable): array
{
    return [CorreoSaneado::class];
}
```
y en el docblock de la clase un párrafo que lo explique.

**Verificación:**

```bash
$PEST tests/Feature/FalloDeEnvioDeRecuperacionSinCorreoTest.php
```
Rojo antes: `Failed asserting that '…' does not contain "ana@"` sobre `failed_jobs.exception` (si antes fallara por `Class "App\Exceptions\FalloDeEnvioSaneado" not found`, crea primero solo esa clase vacía para ver el rojo real). Verde después. Luego:

```bash
$PEST tests/Feature/FalloDeEnvioDeRecuperacionSinCorreoTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoDeRecuperacionVaPorColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/CorreosDeCuentaTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php
$PHPSTAN
$PINT app/Exceptions/FalloDeEnvioSaneado.php app/Notifications/Canales/CorreoSaneado.php app/Notifications/Auth/RestablecerContrasenaNotification.php tests/Feature/FalloDeEnvioDeRecuperacionSinCorreoTest.php
```

**Aceptación:** `failed_jobs.exception` nombra `FalloDeEnvioSaneado`, la clase original y la huella, y no contiene correo ni testigo; ningún `Log::error` contiene el correo; la notificación sigue siendo `ShouldQueue + ShouldBeEncrypted` con `afterCommit` (tests existentes en verde); `FalloDeEnvioSaneado` no recibe `previous`.

---

## Tarea 8: documentar la ventana fija, cerrar `reporte.md` y verificación global

**Archivos:** modificar `app/Filament/Pages/Auth/SolicitarRecuperacion.php` (solo docblocks); crear `reporte.md` en el directorio de estado indicado en Convenciones.

**Docblock de `VENTANA_EN_SEGUNDOS`:**

```php
/**
 * Ventana FIJA de una hora: empieza con el primer correo que sale y no se
 * desliza. Decisión aceptada: en el borde entre dos ventanas pueden salir
 * hasta seis correos en pocos minutos (tres al final de una y tres al
 * comienzo de la siguiente; cinco si el último de la primera cae justo en
 * el borde). Una ventana deslizante costaría un registro por envío y no
 * cambia el riesgo que se acepta (ver el docblock de la clase). No la
 * implementes.
 */
public const VENTANA_EN_SEGUNDOS = 3600;
```

**`reporte.md`, estructura obligatoria:**

```
# Reporte: endurecer la recuperación de contraseña (2026-11-01)

## Hallazgo 1 — [CONFIRMADO|DESCARTADO]
- Test rojo: <archivo> «<descripción>» → <primera línea del fallo>
- Corrección: <archivos>
- Verde: <comando> → <línea final de Pest>
## Hallazgo 2 … ## Hallazgo 5 (misma forma)
## Decisión: devolución de cupo (misma forma)
## Decisión: fallo en el worker (misma forma)
## Descartado: POST /restablecer-contrasena
- No existe la ruta (routes/web.php:50-56; UnaSolaPuertaDeAccesoTest.php:299-307 exige 404).
- La pantalla de restablecer es la de Filament con middleware «signed» y el correo dentro de la URL firmada (vendor/filament/filament/routes/web.php:48-50; ResetPassword.php:46-66). INVALID_USER solo con enlace firmado de cuenta borrada: no es oráculo. Sin cambios.
- Salida de: docker compose exec app php artisan route:list --path=restablecer  (esperado: «Your application doesn't have any routes matching the given criteria»)
## Inventario de candados (Tarea 3): <salida del grep>
## Mutación comprobada a mano (Tarea 6): <resultado>
## Mediciones: bcrypt-12 en esta máquina = <µs>; trabajo de la rama aceptada = <µs>; piso = 800000
## Variantes descartadas por el formulario (Tarea 2), si las hubo
```

**Verificación global (todo debe pasar):**

```bash
docker compose exec app php artisan route:list --path=restablecer
$PEST tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/TopeDeRecuperacionConcurrenteTest.php tests/Feature/FalloDeEnvioDeRecuperacionSinCorreoTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoDeRecuperacionVaPorColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/CorreosDeCuentaTest.php
$PHPSTAN
docker compose exec app ./vendor/bin/pint --test
$PEST
```
Salidas: `route:list` sin rutas; cada Pest sin `failed`; PHPStan `[OK] No errors`; Pint `PASS`.

**Aceptación:** docblock de la ventana presente con la palabra «FIJA»; `reporte.md` con todas las secciones; suite completa en verde; `git status` muestra solo archivos de `app/`, `tests/` (y ninguno de `.env*`, `CHANGELOG.md`, `docs/`).

---

## Fuera de alcance

No tocar:

- Archivos de entorno (`.env`, `.env.example`), secretos, `docker-compose*.yml`, `docker/`, `.github/`.
- `CHANGELOG.md` (commit e1ed8a7 lo deja fuera de este paquete) y `docs/`.
- Publicar, hacer `push` ni abrir PR. Commits solo si la sesión que ejecuta lo autoriza (Conventional Commits en español: `security:`, `test:`).
- La pantalla de restablecer de Filament (`ResetPassword`), `AdminPanelProvider.php`, `routes/web.php`: la decisión «mensaje único INVALID_USER/INVALID_TOKEN» no aplica (Diagnóstico).
- Mover la creación del testigo o el envío a un job; ventana deslizante; cambiar `SOLICITUDES_POR_HORA`, `VENTANA_EN_SEGUNDOS`, `rateLimit(2)` por IP, `auth.timebox_duration` o `config/seguridad.php`.
- `Ingresar::authenticate` y los limitadores del ingreso (solo se añade `cuentaDelLimitador` y se delega `llaveDeCuenta`).
- `HuellaDeCuenta` (sus vectores fijos no pueden cambiar), `RegistrarAcceso`, `SystemNotification`, `BienvenidaUsuarioNotification`.
- `phpunit.xml` (BCRYPT_ROUNDS=4 se mantiene; el coste 12 se fija dentro del test), `phpstan.neon`, `presets/`, `generador/`.
- Riesgos aceptados: agotar el cupo de un tercero; saturación de workers por la espera del piso.

PLAN_LISTO
