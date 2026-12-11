Terminé la investigación: tengo el flujo real de la página, los vendors que importan (broker, repositorio de testigos, Timebox, RateLimiter, candados, worker, canal de correo), la configuración efectiva (el repo no versiona hashing/cache/queue/auth: rigen los de fábrica) y los tests existentes que condicionan el diseño. Esta sesión no tiene grep ni shell, así que el inventario se hizo leyendo archivos; donde el implementador necesite confirmar un uso, el plan le da el `rg` exacto. Ahora redacto el plan.

# Plan: endurecer la recuperación de contraseña (ferias-api-graneros)

Repo: `/home/cesar/Dev/muni/ferias-api-graneros`, rama `bugfix/minimax-strix-2026-10-27`. Todos los comandos se corren desde la raíz del repo, con el stack levantado (`make up`). Si trabajas en un worktree, reemplaza `docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest` por `tools/dev/test-aislado.sh <nombre>` con los mismos argumentos.

Convenciones que debes respetar en todo el plan:
- Código, comentarios, nombres de tests y mensajes en español, como el resto del repo (ver `app/Filament/Pages/Auth/SolicitarRecuperacion.php`).
- Cada tarea es TDD: primero escribes el test, lo corres y **tiene que salir rojo** con la salida indicada; recién después tocas el código. Anotas el rojo (nombre del test + línea de la salida) en `reporte.md` (Tarea 6).
- No fijes en ningún test ni documento un conteo exacto de tests o de archivos.
- Pest carga todos los archivos de tests en el mismo proceso: cada función global de un archivo de test debe tener un nombre que no exista en otro. Nombres ya ocupados que NO puedes reutilizar: `solicitarRecuperacionDesde`, `pedirEnlaceDesde`, `logDePrueba`, `construirFallaSqlNoCapturada`, `construirEventoSentryConLaFalla`, `intentarEnElPanel`, `intentarEnElPanelDesde`, `intentarAcceder`, `urisDeAcceso`, `snapshotDelFormularioDeAcceso`, `avisosEncolados`, `avisoEncolado`, `payloadEncolado`, `datosDelEnlace`, `inscribir`, `inscribirYConfirmar`, `avisarElPuesto`, `datosDeLaPersona`, `trabajoDescifrado`, `destinatariosDeLosCorreos`. Por eso los ayudantes nuevos van en una clase de `tests/Support/`.
- `git status` muestra `app/Providers/AppServiceProvider.php` modificado y `.worktrees/` sin versionar antes de empezar. No toques ninguno de los dos ni los incluyas en tus greps (`rg … --glob '!.worktrees'`).

## Diagnóstico

### Qué hay hoy

Flujo de `SolicitarRecuperacion::request()` (`app/Filament/Pages/Auth/SolicitarRecuperacion.php`):

1. `:74-80` freno por origen de Livewire (`rateLimit(2, 60, 'request')`, trait `DanHarrin\LivewireRateLimiting\WithRateLimiting`, que por dentro llama a `RateLimiter::tooManyAttempts` y `RateLimiter::hit` con una llave por IP, `vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php:27,38,67`). Responde en rojo, fuera del Timebox, a propósito.
2. `:83` validación del formulario.
3. `:86-88` `(new Timebox)->call(fn => $this->atender(...), self::TIMEBOX_MICROSEGUNDOS)` con `TIMEBOX_MICROSEGUNDOS = 200_000` (`:64`). `Illuminate\Support\Timebox::call` (`vendor/laravel/framework/src/Illuminate/Support/Timebox.php:27-50`) solo rellena por debajo: si el trabajo supera el piso no duerme nada, y si el callback lanza, duerme y **relanza**.
4. `:91-92` el mismo aviso verde para todos.

Dentro de `atender()` (`:99-169`):
- `:111-127` busca la cuenta y el acceso al panel; cuenta inexistente o sin panel: `return`.
- `:130` `recentlyCreatedToken()` (freno de 60 s del broker, `vendor/laravel/framework/config/auth.php:98`).
- `:137` `RateLimiter::hit(PREFIJO.$huella, 3600) > tope()` → registro de actividad `:138-140` y `return`. El `hit` es el ÚNICO cobro del cupo y ocurre antes de crear el testigo.
- `:145` `$broker->createToken($usuario)` → `DatabaseTokenRepository::create` (`vendor/laravel/framework/src/Illuminate/Auth/Passwords/DatabaseTokenRepository.php:36-50`): `delete` + `hasher->make($token)` (**bcrypt**, `:72`) + `insert`. `password_reset_tokens.email` es clave primaria (`database/migrations/0001_01_01_000000_create_users_table.php:30`).
- `:150-151` notificación resuelta por el binding de Filament (`app/Providers/AppServiceProvider.php:109-118`) → `App\Notifications\Auth\RestablecerContrasenaNotification`.
- `:153-166` el ÚNICO `try/catch`: cubre solo `$usuario->notify()`. Registra `recuperacion.envio_fallido` con `cuenta_hash` + clase.
- `:168` evento.

Configuración efectiva (el repo NO versiona `config/hashing.php`, `cache.php`, `queue.php` ni `auth.php`; rigen los de fábrica en `vendor/laravel/framework/config/`):
- bcrypt: `rounds = env('BCRYPT_ROUNDS', 12)` (`vendor/laravel/framework/config/hashing.php:32`); la batería lo baja a 4 (`phpunit.xml:25`). Producción corre a 12.
- Caché: `env('CACHE_STORE', 'database')`; la batería usa `array` (`phpunit.xml:26`); el entorno de ejemplo usa `redis` (`.env.example:120`). Los tres almacenes (`array`, `database` con `cache_locks` de `database/migrations/0001_01_01_000001_create_cache_table.php:20-24`, `redis`) soportan `Cache::lock()`.
- Cola: `sync` en la batería (`phpunit.xml:33`), `redis` en producción (`.env.example:121`); worker con `--tries=3` (`docker/supervisord.conf:14`). Trabajos fallidos: `database-uuids` sobre `failed_jobs` (`vendor/laravel/framework/config/queue.php:130-134`, tabla en `database/migrations/0001_01_01_000002_create_jobs_table.php:37-45`).
- `zend.exception_ignore_args = On` SOLO en la imagen Docker (`docker/php-seguridad.ini:38`); en CI (`.github/workflows/ci.yml:82-88`, setup-php) no aplica. Ningún test puede depender de ese ini.
- La notificación ya es `ShouldQueueAfterCommit` + `ShouldBeEncrypted` (`app/Notifications/Auth/RestablecerContrasenaNotification.php:30`); `ShouldQueueAfterCommit` extiende `ShouldQueue` y `SendQueuedNotifications` marca `afterCommit = true` y `shouldBeEncrypted = true` (`vendor/laravel/framework/src/Illuminate/Notifications/SendQueuedNotifications.php:114-120`). Candado: `tests/Feature/SecretosFueraDeLaColaTest.php:42-52`.
- El canal es `['mail']` heredado de `app/Notifications/SystemNotification.php:21-24`. El worker, ante una excepción del transporte, la **reporta entera** (`vendor/laravel/framework/src/Illuminate/Queue/Worker.php:581-584`) y, agotados los intentos, la escribe en `failed_jobs.exception` (`:681-693,713`). El mensaje de Symfony (`TransportException`) trae la respuesta del servidor SMTP, que suele incluir la dirección rechazada.

### Hallazgos, uno por uno, contra el código

**Hallazgo 1 (oráculo por tiempo) — CONFIRMADO.** Piso de 200 ms (`:64`) frente a un bcrypt de 12 rondas dentro del piso (`:145` → `DatabaseTokenRepository.php:72`). Una cuenta real sin freno vigente tarda el bcrypt más las consultas (medido por la auditoría: 291 ms solo el hash); una inexistente, 200 ms exactos. El test `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:283-304` corre con 4 rondas y solo comprueba que hubo un Sleep ≤ piso: con 4 rondas el hash cuesta ~1 ms y el test no puede ver el problema. Decisión ya tomada: piso común a 800 ms (el repo no tiene un piso mayor), emisión sigue síncrona, test con 12 rondas.

**Hallazgo 2 (oráculo por 500 con carrera) — CONFIRMADO.** El `try` de `:153` no cubre `:130-151`. Cualquier excepción de `recentlyCreatedToken`, `hit`, `activity()->log`, `createToken` (clave duplicada/deadlock entre dos solicitudes paralelas que pasaron el freno por origen desde una misma IP, 2 por minuto) o `getResetPasswordUrl` cruza el Timebox (que la relanza, `Timebox.php:45-47`) y sale como 500 **solo para cuentas existentes**. `tests/Feature/RecuperacionConCorreoCaidoTest.php:86-88` solo simula el fallo en `NotificationSending`, dentro del `notify()` ya cubierto.

**Hallazgo 3 (cupo cobrado sin correo; hit no atómico con el freno) — CONFIRMADO.** `:137` cobra antes de `:145`/`:154`; ni el `catch` de `:155` ni un fallo de `createToken` lo devuelven. `:130` y `:137` no están serializados: dos solicitudes paralelas pasan `recentlyCreatedToken()` (todavía no hay testigo) y gastan dos cupos. `RateLimiter::decrement` (`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:192-195` → `increment(-1)`, `:161-182`) hace `add(llave, 0)` + `increment(-1)`: sobre una llave vencida la **recrea en -1 con timer nuevo**. La devolución tiene que estar guardada contra eso.

**Hallazgo 4 (el test no prueba lo que dice) — CONFIRMADO.** `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:306-312` busca strings en la fuente. Este plan NO agrega ningún candado nuevo por fragmento de código; reemplaza ese por un doble del `RateLimiter` que registra qué se consulta con la llave de la cuenta. La prueba multiproceso contra Redis NO se implementa (ver "descartado" abajo).

**Decisión "POST /restablecer-contrasena, cuando aplique" — NO APLICA, se descarta en reporte.md.** La ruta propia se retiró (`routes/web.php:15-21`); `tests/Feature/UnaSolaPuertaDeAccesoTest.php:263-271` vigila que `/restablecer-contrasena` responda 404. La única pantalla de canje es la de Filament, montada con middleware `signed` (`vendor/filament/filament/routes/web.php:48-50`) y con `email` y `token` `#[Locked]` (`vendor/filament/filament/src/Auth/Pages/PasswordReset/ResetPassword.php:46-54`): nadie llega con un correo arbitrario sin un enlace firmado que el sistema solo emite para cuentas que existen. Sin cambio.

**Decisión "rechazo con la huella canónica" — YA CUMPLIDA.** `:134` firma el correo GUARDADO de la cuenta encontrada; lo prueba `TopeDeRecuperacionPorCuentaTest.php:109-136,264-281`. Sin cambio.

**Decisión "ShouldQueue + afterCommit + ShouldBeEncrypted" — YA CUMPLIDA** (ver arriba). Lo que falta es la segunda mitad: que un fallo de transporte **en el worker** no deje el correo en logs ni en `failed_jobs.exception`. Hoy sí lo deja (Tarea 5).

### Orden de las tareas

1. Piso del Timebox a 800 ms + test con bcrypt de 12 rondas.
2. Candado por cuenta + fallo neutral (try/catch desde el freno del broker hasta el evento).
3. Devolución del cupo, segura.
4. Reemplazo del test por strings por un doble del RateLimiter.
5. Fallo de transporte en el worker sin fuga.
6. Documentación de la ventana fija, verificación completa y `reporte.md`.

---

## Tarea 1: Piso común de 800 ms, probado con el coste bcrypt de producción

### Archivos
- Modificar: `app/Filament/Pages/Auth/SolicitarRecuperacion.php`
- Modificar: `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

### Test (escribir primero)

Agrega al final de `tests/Feature/TopeDeRecuperacionPorCuentaTest.php` este `it`, y en la cabecera de imports agrega `use Illuminate\Support\Facades\Hash;` (ordenado alfabéticamente entre `Facades\DB` y `Facades\Notification`; Pint lo exige):

```php
it('con el coste bcrypt de producción, 12 rondas, la rama que envía termina antes del piso del Timebox', function () {
    // phpunit.xml baja BCRYPT_ROUNDS a 4 para toda la batería; con eso el hash
    // del testigo cuesta ~1 ms y el oráculo por tiempo es invisible. Acá se
    // usa el coste REAL de producción (config/hashing.php de fábrica: 12) en
    // el mismo hasher que el broker le pasa al repositorio de testigos.
    Hash::setRounds(12);

    solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    // Sanidad: el testigo guardado se hasheó de verdad con 12 rondas.
    $fila = DB::table('password_reset_tokens')->where('email', 'ana@ejemplo.invalid')->sole();
    expect(password_get_info((string) $fila->token)['options']['cost'] ?? null)->toBe(12);

    // La decisión: el piso común está en 800 ms o más.
    expect(SolicitarRecuperacion::TIMEBOX_MICROSEGUNDOS)->toBeGreaterThanOrEqual(800_000);

    // Sleep está falso: el Timebox «durmió» exactamente lo que le faltaba al
    // trabajo real (consultas + bcrypt 12 + encolar) para llegar al piso. Que
    // haya dormido algo es la prueba de que el trabajo quedó por debajo.
    Sleep::assertSlept(
        fn (CarbonInterval $duracion): bool => $duracion->totalMicroseconds > 0
            && $duracion->totalMicroseconds < SolicitarRecuperacion::TIMEBOX_MICROSEGUNDOS,
        1,
    );
});
```

Comando para ver el rojo:

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter='12 rondas'
```

Salida esperada (rojo): `FAILED … con el coste bcrypt de producción` con `Failed asserting that 200000 is equal to 800000 or is greater than 800000`. Si en tu máquina además el `assertSlept` falla, mejor: significa que el hash superó los 200 ms (0 sleeps).

### Cambio en el código

En `SolicitarRecuperacion.php` reemplaza la constante y su docblock (`:58-64`) por:

```php
    /**
     * Cuánto dura, como mínimo, atender una solicitud. El Timebox solo iguala
     * tiempos por DEBAJO: si el camino que envía tardara más que esto, la
     * cuenta real respondería más tarde que la inexistente y el tiempo sería
     * un oráculo de existencia. Ese camino incluye el bcrypt del testigo
     * (DatabaseTokenRepository::getPayload, 12 rondas en producción, unos
     * 250-300 ms), más las consultas y encolar el correo: 800 ms lo cubre con
     * holgura. El test «con el coste bcrypt de producción» de
     * TopeDeRecuperacionPorCuentaTest lo comprueba con las rondas reales, no
     * con las 4 de phpunit.xml. Todas las ramas pasan por este piso.
     */
    public const TIMEBOX_MICROSEGUNDOS = 800_000;
```

### Verificación

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/RecuperacionConCorreoCaidoTest.php tests/Feature/CorreoRestablecerContrasenaTest.php
```
Esperado: todos en verde, línea final `Tests:  … passed` sin `failed`.

Mide además el coste real del hash en este host y anótalo en `reporte.md` (Tarea 6):

```
docker compose exec app php -r '$t = hrtime(true); password_hash(bin2hex(random_bytes(32)), PASSWORD_BCRYPT, ["cost" => 12]); printf("bcrypt cost 12: %.0f ms\n", (hrtime(true) - $t) / 1e6);'
```
Esperado: una sola línea `bcrypt cost 12: NNN ms` con NNN muy por debajo de 800.

### Criterios de aceptación
- `TIMEBOX_MICROSEGUNDOS === 800_000`.
- El test nuevo pasa; el test existente `la cuenta inexistente y el tope esperan lo mismo…` (`:283-304`) sigue pasando sin cambios.
- `phpunit.xml` no se toca (la batería sigue a 4 rondas; solo este test sube las rondas en tiempo de ejecución con `Hash::setRounds`).

---

## Tarea 2: Candado por cuenta y fallo neutral de punta a punta

### Archivos
- Crear: `tests/Support/SolicitudDeRecuperacion.php`
- Crear: `tests/Feature/RecuperacionConFalloNeutralTest.php`
- Modificar: `app/Filament/Pages/Auth/SolicitarRecuperacion.php`

### Ayudante compartido (crear primero)

`tests/Support/SolicitudDeRecuperacion.php`:

```php
<?php

declare(strict_types=1);

namespace Tests\Support;

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use Filament\Facades\Filament;
use Filament\Notifications\NotificationMailbox;
use Illuminate\Auth\Passwords\PasswordBroker;
use Illuminate\Auth\Passwords\TokenRepositoryInterface;
use Illuminate\Contracts\Auth\CanResetPassword;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Password;
use RuntimeException;
use SensitiveParameter;
use Throwable;

use function Pest\Livewire\livewire;

/**
 * Una solicitud de recuperación desde una dirección de origen concreta, para
 * las pruebas que no viven en TopeDeRecuperacionPorCuentaTest (cuyo ayudante
 * «solicitarRecuperacionDesde» es una función global de ESE archivo y no
 * existe cuando se corre otro archivo suelto). Mismo patrón: se toma la
 * instancia ya montada y se llama a «request()» en el mismo proceso donde sí
 * vale cambiar la dirección.
 */
final class SolicitudDeRecuperacion
{
    /**
     * @return array{avisos: list<array<string, mixed>>, correo: mixed}
     */
    public static function desde(string $ip, string $correo): array
    {
        $componente = livewire(SolicitarRecuperacion::class)
            ->fillForm(['email' => $correo])
            ->instance();

        request()->server->set('REMOTE_ADDR', $ip);

        $componente->request();

        $buzon = app(NotificationMailbox::class);
        $buzon->flush();

        $avisos = array_values(array_map(
            fn (array $aviso): array => collect($aviso)->except(['id'])->all(),
            $buzon->pull(),
        ));

        return ['avisos' => $avisos, 'correo' => $componente->data['email'] ?? null];
    }

    /**
     * Deja el broker del panel con un repositorio de testigos cuyo «create()»
     * revienta con la excepción dada; el resto delega en el repositorio real.
     * Hay que llamarlo ANTES de la solicitud que debe fallar.
     */
    public static function conTestigoQueFallaAlCrear(Throwable $falla): void
    {
        $real = Password::broker(Filament::getAuthPasswordBroker());

        if (! $real instanceof PasswordBroker) {
            throw new RuntimeException('El panel no usa el broker de contraseñas de Laravel.');
        }

        $repositorio = new class($real->getRepository(), $falla) implements TokenRepositoryInterface
        {
            public function __construct(private TokenRepositoryInterface $real, private Throwable $falla) {}

            public function create(CanResetPassword $user)
            {
                throw $this->falla;
            }

            public function exists(CanResetPassword $user, #[SensitiveParameter] $token)
            {
                return $this->real->exists($user, $token);
            }

            public function recentlyCreatedToken(CanResetPassword $user)
            {
                return $this->real->recentlyCreatedToken($user);
            }

            public function delete(CanResetPassword $user)
            {
                $this->real->delete($user);
            }

            public function deleteExpired()
            {
                $this->real->deleteExpired();
            }
        };

        $broker = new PasswordBroker($repositorio, Auth::createUserProvider('users'), app('events'));

        Password::shouldReceive('broker')->andReturn($broker);
    }
}
```

### Test (escribir primero)

`tests/Feature/RecuperacionConFalloNeutralTest.php`:

```php
<?php

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Cache\ArrayStore;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Sleep;
use Spatie\Permission\Models\Role;
use Tests\Support\SolicitudDeRecuperacion;

/**
 * Nada de lo que pase al atender una cuenta que EXISTE puede salir distinto
 * de lo que pasa con una que no existe: ni un 500, ni un tiempo distinto, ni
 * un registro con el correo. El testigo, la cola, el candado y el registro
 * de actividad pueden fallar; la respuesta es siempre la misma.
 *
 * Y dos solicitudes paralelas contra la misma cuenta no pueden competir por
 * «password_reset_tokens» (email es clave primaria: la segunda inserción
 * revienta) ni gastar dos cupos: se serializan con un candado por cuenta, y
 * la que no lo obtiene sale en silencio.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('seguridad.limitar_intentos', true);
    config()->set('seguridad.recuperaciones_por_cuenta', 3);
    config()->set('seguridad.ventana_de_recuperacion_en_minutos', 60);

    Notification::fake();
    Sleep::fake();

    $this->travelTo(Carbon::create(2026, 10, 30, 10, 0, 0));

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);
});

it('la llave del candado sale de la huella canónica y no lleva el correo en claro', function () {
    $llave = SolicitarRecuperacion::llaveDelCandado('ANA@ejemplo.invalid');

    expect($llave)->toBe('recuperacion:candado:'.HuellaDeCuenta::de('ana@ejemplo.invalid'))
        ->and($llave)->toMatch('/^recuperacion:candado:[0-9a-f]{64}$/')
        ->and(SolicitudDeRecuperacion::class)->toBeString();

    SolicitudDeRecuperacion::desde('10.0.0.1', 'ana@ejemplo.invalid');

    $almacen = Cache::getStore();
    expect($almacen)->toBeInstanceOf(ArrayStore::class);

    // Los candados del almacén en memoria viven aparte de «all()»: se miran ahí.
    $candados = array_keys($almacen->locks);
    expect($candados)->toContain($llave);

    foreach ($candados as $registrado) {
        expect(str_contains(mb_strtolower($registrado), 'ejemplo.invalid'))
            ->toBeFalse("el candado «{$registrado}» lleva el correo en claro");
    }
});

it('mientras otra solicitud de la misma cuenta tiene el candado, esta responde igual, no manda correo y no gasta cupo', function () {
    $aceptada = SolicitudDeRecuperacion::desde('10.0.0.1', 'ana@ejemplo.invalid');
    $this->travel(2)->minutes();

    $candado = Cache::lock((string) SolicitarRecuperacion::llaveDelCandado('ana@ejemplo.invalid'), 10);
    expect($candado->get())->toBeTrue();

    try {
        $enParalelo = SolicitudDeRecuperacion::desde('10.0.0.2', 'ana@ejemplo.invalid');
    } finally {
        $candado->release();
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(1)
        ->and($enParalelo['avisos'])->toBe($aceptada['avisos'])
        ->and($enParalelo['correo'])->toBe($aceptada['correo']);

    // Y una solicitud normal suelta el candado al terminar.
    $this->travel(2)->minutes();
    SolicitudDeRecuperacion::desde('10.0.0.3', 'ana@ejemplo.invalid');

    expect(Cache::lock((string) SolicitarRecuperacion::llaveDelCandado('ana@ejemplo.invalid'), 10)->get())->toBeTrue();
});

it('si crear el testigo revienta con un error de base de datos, la respuesta es la de siempre y el registro lleva solo la clase y la huella', function () {
    Log::spy();

    $sana = SolicitudDeRecuperacion::desde('10.0.0.1', 'ana@ejemplo.invalid');
    $this->travel(2)->minutes();

    // La carrera del hallazgo: la segunda inserción choca con la clave primaria.
    $mensajeDelDriver = "SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry 'ana@ejemplo.invalid' for key 'PRIMARY'";
    SolicitudDeRecuperacion::conTestigoQueFallaAlCrear(new QueryException(
        'mariadb',
        'insert into `password_reset_tokens` (`email`, `token`, `created_at`) values (?, ?, ?)',
        ['ana@ejemplo.invalid', '$2y$12$hash-de-prueba', '2026-10-30 10:02:00'],
        new PDOException($mensajeDelDriver),
    ));

    $caida = SolicitudDeRecuperacion::desde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($caida['avisos'])->toBe($sana['avisos'])
        ->and($caida['correo'])->toBe($sana['correo']);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(function (string $mensaje, array $contexto): bool {
            $json = (string) json_encode($contexto);

            return $mensaje === SolicitarRecuperacion::REGISTRO_DE_FALLO
                && ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::de('ana@ejemplo.invalid')
                && ($contexto['excepcion'] ?? null) === QueryException::class
                && ! str_contains($json, 'ejemplo.invalid')
                && ! str_contains($json, 'Duplicate entry')
                && ! str_contains($json, 'insert into');
        });

    // El candado no quedó tomado por el fallo.
    expect(Cache::lock((string) SolicitarRecuperacion::llaveDelCandado('ana@ejemplo.invalid'), 10)->get())->toBeTrue();
});

it('si la caché no puede dar el candado, la respuesta es la de siempre y no se cobra cupo', function () {
    Log::spy();

    $sana = SolicitudDeRecuperacion::desde('10.0.0.1', 'ana@ejemplo.invalid');
    $this->travel(2)->minutes();

    // Un almacén cuyo candado revienta, como un Redis caído.
    Cache::extend('sin_candado', fn (): Repository => Cache::repository(new class extends ArrayStore
    {
        public function lock($name, $seconds = 0, $owner = null)
        {
            throw new RuntimeException('redis caído');
        }
    }));
    config()->set('cache.stores.sin_candado', ['driver' => 'sin_candado']);
    config()->set('cache.default', 'sin_candado');

    $caida = SolicitudDeRecuperacion::desde('10.0.0.2', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    expect($caida['avisos'])->toBe($sana['avisos'])
        ->and($caida['correo'])->toBe($sana['correo'])
        // El candado va ANTES del «hit»: sin candado no hay cobro.
        ->and(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(1);

    Log::shouldHaveReceived('warning')
        ->once()
        ->withArgs(fn (string $mensaje, array $contexto): bool => $mensaje === SolicitarRecuperacion::REGISTRO_DE_FALLO
            && ($contexto['excepcion'] ?? null) === RuntimeException::class
            && ! str_contains((string) json_encode($contexto), 'ejemplo.invalid'));
});
```

Comando para ver el rojo:

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionConFalloNeutralTest.php
```
Esperado (rojo): los cuatro fallan. Los dos primeros y el cuarto con `Call to undefined method App\Filament\Pages\Auth\SolicitarRecuperacion::llaveDelCandado()` o con `Expected [App\Notifications\Auth\RestablecerContrasenaNotification] to be sent 1 times, but was sent 2 times`; el tercero con la `QueryException` sin capturar (`Duplicate entry 'ana@ejemplo.invalid'`), que es exactamente el 500 del hallazgo.

### Cambio en el código

En `app/Filament/Pages/Auth/SolicitarRecuperacion.php`:

1. Imports: agrega `use Illuminate\Support\Facades\Cache;` (orden alfabético, antes de `Facades\Log`).

2. Constantes: después de `PREFIJO` (`:56`) agrega:

```php
    /** Prefijo del candado por cuenta; la huella es la misma que la del cupo. */
    public const PREFIJO_DEL_CANDADO = 'recuperacion:candado:';

    /**
     * Cuánto vive el candado si quien lo tomó muere a medias. Cubre de sobra
     * el bcrypt del testigo y las consultas; un proceso caído lo suelta solo.
     */
    public const CANDADO_SEGUNDOS = 10;

    /**
     * Lo que queda en el registro cuando algo falla atendiendo una cuenta que
     * existe. Mismo texto que usaba el catch del envío: RecuperacionConCorreoCaidoTest
     * lo busca literal.
     */
    public const REGISTRO_DE_FALLO = 'recuperacion.envio_fallido';
```

3. Reemplaza `atender()` ENTERO (`:95-169`) por estos dos métodos:

```php
    /**
     * Decide si sale un correo, y lo manda. No devuelve nada a propósito: la
     * respuesta no depende de lo que pasó acá. Y NADA de lo que pase de la
     * cuenta encontrada en adelante sube como excepción: un 500 solo para las
     * cuentas que existen era un oráculo de existencia. Se registra la clase
     * de la excepción y la huella, nunca el mensaje (un error de base de datos
     * trae el correo dentro).
     */
    private function atender(mixed $correo): void
    {
        if (! is_string($correo)) {
            return;
        }

        $broker = Password::broker(Filament::getAuthPasswordBroker());

        if (! $broker instanceof PasswordBroker) {
            throw new LogicException('La recuperación del panel necesita el broker de contraseñas de Laravel.');
        }

        $usuario = $broker->getUser(['email' => $correo]);

        // Cuenta inexistente: nada que contar ni que enviar.
        if ($usuario === null) {
            return;
        }

        if (! $usuario instanceof User) {
            throw new LogicException('La recuperación del panel espera cuentas App\Models\User.');
        }

        // Sin acceso al panel no puede usar el enlace: tampoco gasta cupo.
        $panel = Filament::getCurrentOrDefaultPanel();

        if ($panel === null || ! $usuario->canAccessPanel($panel)) {
            return;
        }

        $huella = HuellaDeCuenta::de((string) $usuario->getEmailForPasswordReset());

        try {
            // Un candado por cuenta alrededor de todo lo que escribe. Dos
            // solicitudes paralelas contra la misma cuenta pasaban las dos el
            // freno de 60 s del broker (todavía no había testigo), gastaban dos
            // cupos y chocaban en «password_reset_tokens» (email es clave
            // primaria): la segunda inserción reventaba con un 500 que solo
            // veían las cuentas que existen. La que no obtiene el candado sale
            // en silencio: la otra ya está mandando el correo.
            Cache::lock(self::PREFIJO_DEL_CANDADO.$huella, self::CANDADO_SEGUNDOS)
                ->get(function () use ($broker, $usuario, $huella): void {
                    $this->emitir($broker, $usuario, $huella);
                });
        } catch (Throwable $excepcion) {
            Log::warning(self::REGISTRO_DE_FALLO, [
                'cuenta_hash' => $huella,
                'excepcion' => $excepcion::class,
            ]);
        }
    }

    /**
     * Con el candado tomado: freno del broker → «hit» → testigo → envío.
     */
    private function emitir(PasswordBroker $broker, User $usuario, string $huella): void
    {
        // Freno de 60 s del broker (RESET_THROTTLED): no sale correo, no se cuenta.
        if ($broker->getRepository()->recentlyCreatedToken($usuario)) {
            return;
        }

        $llave = self::PREFIJO.$huella;

        // «hit» atómico y comparación sobre lo que devuelve, ANTES del testigo.
        if ($this->limitarPorCuenta() && RateLimiter::hit($llave, $this->ventanaEnSegundos()) > $this->tope()) {
            activity()
                ->withProperties(['cuenta_hash' => $huella])
                ->log(self::DESCRIPCION_DEL_TOPE);

            return;
        }

        $token = $broker->createToken($usuario);

        // Lo mismo que hace la página de fábrica: la notificación sale del
        // contenedor (AppServiceProvider la reemplaza por la institucional) y
        // el panel le pone la URL firmada.
        $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
        $notificacion->url = Filament::getResetPasswordUrl($token, $usuario);

        $usuario->notify($notificacion);

        event(new PasswordResetLinkSent($usuario));
    }
```

4. Después de `llaveDeCuenta()` (`:188-193`) agrega:

```php
    /**
     * La llave del candado por cuenta: prefijo propio + la misma huella
     * canónica que el cupo. Null cuando no hay correo que firmar.
     */
    public static function llaveDelCandado(mixed $correo): ?string
    {
        $huella = Ingresar::huellaDeCuenta($correo);

        return $huella === null ? null : self::PREFIJO_DEL_CANDADO.$huella;
    }
```

Antes de dar por cerrado el literal `'recuperacion.envio_fallido'`, confirma sus usos y que el valor de la constante es idéntico:

```
rg -n "recuperacion\.envio_fallido" app tests --glob '!.worktrees'
```
Esperado: la constante en `SolicitarRecuperacion.php` y el literal en `tests/Feature/RecuperacionConCorreoCaidoTest.php:102`. Nada más.

### Verificación

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionConFalloNeutralTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/RecuperacionConCorreoCaidoTest.php tests/Feature/CorreoRestablecerContrasenaTest.php
docker compose exec app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```
Esperado: Pest todo en verde; PHPStan termina con `[OK] No errors`.

### Criterios de aceptación
- `atender()` no contiene ningún `return` ni llamada que escriba (freno del broker, hit, activity, createToken, notify, event) fuera del `Cache::lock(...)->get(...)`, y ese `get` está dentro de un único `try/catch (Throwable)` que solo registra `REGISTRO_DE_FALLO` con `cuenta_hash` y `excepcion` (clase).
- `recentlyCreatedToken()` y `RateLimiter::hit()` ocurren dentro del candado.
- Las dos `LogicException` (broker/tipo de cuenta) quedan fuera del `try`, como hoy: son errores de programación, no dependen de la cuenta.
- Los tests existentes de recuperación siguen verdes sin modificarlos.

---

## Tarea 3: El cupo vuelve cuando no salió correo, y nunca queda negativo

### Archivos
- Crear: `tests/Feature/RecuperacionDevuelveElCupoTest.php`
- Modificar: `app/Filament/Pages/Auth/SolicitarRecuperacion.php`

### Test (escribir primero)

```php
<?php

use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Sleep;
use Illuminate\Support\Testing\Fakes\NotificationFake;
use Spatie\Permission\Models\Role;
use Tests\Support\SolicitudDeRecuperacion;

/**
 * El cupo se gasta SOLO con cada correo que sale. El «hit» va antes de crear
 * el testigo (crearlo borra el anterior), así que cuando crear el testigo o
 * encolar el correo falla, el cupo ya está cobrado y hay que devolverlo: si
 * no, tres fallos de la cola dejaban la cuenta una hora sin recuperación con
 * cero correos recibidos.
 *
 * Devolver no puede exceder el tope (no salió correo) y tiene que ser seguro:
 * «RateLimiter::decrement» sobre una llave vencida la recrea en -1 con una
 * ventana nueva; la devolución propia mira el contador antes de bajar.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('seguridad.limitar_intentos', true);
    config()->set('seguridad.recuperaciones_por_cuenta', 3);
    config()->set('seguridad.ventana_de_recuperacion_en_minutos', 60);

    Notification::fake();
    Sleep::fake();

    $this->travelTo(Carbon::create(2026, 10, 30, 10, 0, 0));

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);
});

it('si crear el testigo falla, el cupo no queda cobrado', function () {
    SolicitudDeRecuperacion::conTestigoQueFallaAlCrear(new RuntimeException('disco lleno'));

    SolicitudDeRecuperacion::desde('10.0.0.1', 'ana@ejemplo.invalid');

    Notification::assertNothingSent();
    expect(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))
        ->toBe(0, 'el fallo al crear el testigo dejó el cupo cobrado sin correo');
});

it('tres fallos al encolar no dejan la cuenta sin recuperación: el cupo vuelve y el cuarto intento envía', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    // La cola no está: encolar revienta (mismo doble que AvisoAsignacionAtomicoTest).
    Notification::swap(new class extends NotificationFake
    {
        public function send($notifiables, $notification)
        {
            throw new RuntimeException('la cola de correo no está');
        }
    });

    foreach ([1, 2, 3] as $i) {
        if ($i > 1) {
            $this->travel(2)->minutes();
        }

        SolicitudDeRecuperacion::desde("10.0.0.{$i}", 'ana@ejemplo.invalid');
    }

    expect(RateLimiter::attempts($llave))->toBe(0, 'los fallos de la cola gastaron cupo sin mandar nada');

    // La cola vuelve.
    Notification::fake();
    $this->travel(2)->minutes();

    SolicitudDeRecuperacion::desde('10.0.0.4', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);
    expect(RateLimiter::attempts($llave))->toBe(1);
});

it('un rechazo por tope no devuelve nada: el cupo solo vuelve cuando falló el testigo o el encolado', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    foreach ([1, 2, 3, 4] as $i) {
        if ($i > 1) {
            $this->travel(2)->minutes();
        }

        SolicitudDeRecuperacion::desde("10.0.0.{$i}", 'ana@ejemplo.invalid');
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);
    // Tres correos más el «hit» de la cuarta, rechazada: el contador queda en 4.
    expect(RateLimiter::attempts($llave))->toBe(4);
});

it('devolver el cupo nunca deja el contador negativo ni recrea una llave vencida', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    // Sin llave: no se crea nada.
    SolicitarRecuperacion::devolverCupo($llave, 3600);
    expect(Cache::has($llave))->toBeFalse()
        ->and(RateLimiter::attempts($llave))->toBe(0);

    // Con un cobro: vuelve a cero y la ventana no se mueve.
    RateLimiter::hit($llave, 3600);
    $vence = RateLimiter::availableIn($llave);
    SolicitarRecuperacion::devolverCupo($llave, 3600);
    expect(RateLimiter::attempts($llave))->toBe(0)
        ->and(RateLimiter::availableIn($llave))->toBe($vence);

    // Una segunda devolución sobre cero no baja de cero.
    SolicitarRecuperacion::devolverCupo($llave, 3600);
    expect(RateLimiter::attempts($llave))->toBe(0);

    // Vencida la ventana, devolver no la resucita.
    RateLimiter::hit($llave, 3600);
    $this->travel(61)->minutes();
    SolicitarRecuperacion::devolverCupo($llave, 3600);
    expect(Cache::has($llave))->toBeFalse()
        ->and(Cache::has($llave.':timer'))->toBeFalse()
        ->and(RateLimiter::attempts($llave))->toBe(0);
});
```

Comando para ver el rojo:

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionDevuelveElCupoTest.php
```
Esperado (rojo): el primero `Failed asserting that 1 is identical to 0`; el segundo con `0`/`1` esperados contra `3`/`sent 0 times`; el cuarto `Call to undefined method …::devolverCupo()`. El tercero ya pasa: es el testigo de que la devolución no se cuela en el rechazo por tope.

### Cambio en el código

En `emitir()` (Tarea 2) reemplaza desde `$llave = self::PREFIJO.$huella;` hasta `$usuario->notify($notificacion);` inclusive por:

```php
        $llave = self::PREFIJO.$huella;
        $cobrado = false;

        if ($this->limitarPorCuenta()) {
            // «hit» atómico y comparación sobre lo que devuelve, ANTES del testigo.
            if (RateLimiter::hit($llave, $this->ventanaEnSegundos()) > $this->tope()) {
                activity()
                    ->withProperties(['cuenta_hash' => $huella])
                    ->log(self::DESCRIPCION_DEL_TOPE);

                return;
            }

            $cobrado = true;
        }

        try {
            $token = $broker->createToken($usuario);

            // Lo mismo que hace la página de fábrica: la notificación sale del
            // contenedor (AppServiceProvider la reemplaza por la institucional)
            // y el panel le pone la URL firmada.
            $notificacion = app(ResetPasswordNotification::class, ['token' => $token]);
            $notificacion->url = Filament::getResetPasswordUrl($token, $usuario);

            $usuario->notify($notificacion);
        } catch (Throwable $excepcion) {
            // No salió correo: el cupo vuelve. Solo acá, nunca en el rechazo
            // por tope ni en el freno del broker, que no cobran. Devolver lo
            // que no se mandó no permite exceder el tope.
            if ($cobrado) {
                self::devolverCupo($llave, $this->ventanaEnSegundos());
            }

            throw $excepcion;
        }
```

Y después de `llaveDelCandado()` agrega:

```php
    /**
     * Devuelve un cupo cobrado por un correo que no salió. «RateLimiter::
     * decrement» a secas hace «add(llave, 0)» + «increment(-1)»: sobre una
     * llave vencida la recrea en -1 con una ventana nueva, y un contador
     * negativo regala correos. Se baja solo si hay algo que bajar; el timer
     * de la ventana no se toca.
     */
    public static function devolverCupo(string $llave, int $ventanaEnSegundos): void
    {
        if ((int) RateLimiter::attempts($llave) <= 0) {
            return;
        }

        RateLimiter::decrement($llave, $ventanaEnSegundos);
    }
```

### Verificación

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionDevuelveElCupoTest.php tests/Feature/RecuperacionConFalloNeutralTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/RecuperacionConCorreoCaidoTest.php
docker compose exec app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```
Esperado: verde; `[OK] No errors`.

### Criterios de aceptación
- `devolverCupo` se llama solo desde el `catch` que envuelve `createToken` + `notify`, y solo si `$cobrado`.
- El rechazo por tope y el freno del broker no llaman a `devolverCupo` (el tercer test lo fija).
- `devolverCupo` nunca llama a `decrement` con el contador en 0 o ausente.

---

## Tarea 4: El tope se decide sobre el retorno de `hit()`, probado con un doble, no con strings

### Archivos
- Modificar: `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

Antes de tocar nada, inventario (regla del plan): confirma dónde se usa el limitador para no romper nada y para que el doble delegue en el real todo lo que no sea la llave vigilada:

```
rg -n "RateLimiter::" app tests --glob '!.worktrees'
```
Esperado, como mínimo: `app/Filament/Pages/Auth/Ingresar.php` (`clear`, `tooManyAttempts`, `availableIn`, `hit`), `app/Filament/Pages/Auth/SolicitarRecuperacion.php` (`hit`, `attempts`, `decrement`), y los tests. Apunta la lista en `reporte.md`. El trait de Livewire (`vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php`) también usa la fachada con su llave por IP: por eso el doble delega en el padre para cualquier llave distinta de la vigilada.

### Cambio

1. **Elimina** el test `it('el tope se decide sobre lo que devuelve hit(), dentro de un Timebox, y nunca con comprobar-y-contar', …)` (`:306-312`) completo.

2. Agrega los imports `use Illuminate\Cache\RateLimiter as LimitadorReal;` y `use Illuminate\Contracts\Cache\Repository;` (orden alfabético con el resto).

3. En el lugar del test borrado escribe el ayudante y los dos tests:

```php
/**
 * Un RateLimiter real que VIGILA una llave: anota qué se le pregunta por ella
 * y responde al «hit» lo que se le diga, sin tocar el contador. Para cualquier
 * otra llave (la del freno por origen de Livewire) se comporta como el real.
 */
function limitadorQueVigila(string $llave, int $respuestaDelHit): LimitadorReal
{
    $doble = new class(Cache::store(), $llave, $respuestaDelHit) extends LimitadorReal
    {
        /** @var list<string> */
        public array $consultas = [];

        public function __construct(Repository $cache, private string $vigilada, private int $respuestaDelHit)
        {
            parent::__construct($cache);
        }

        public function hit($key, $decaySeconds = 60)
        {
            if ($key === $this->vigilada) {
                $this->consultas[] = 'hit';

                return $this->respuestaDelHit;
            }

            return parent::hit($key, $decaySeconds);
        }

        public function tooManyAttempts($key, $maxAttempts)
        {
            if ($key === $this->vigilada) {
                $this->consultas[] = 'tooManyAttempts';
            }

            return parent::tooManyAttempts($key, $maxAttempts);
        }

        public function attempts($key)
        {
            if ($key === $this->vigilada) {
                $this->consultas[] = 'attempts';
            }

            return parent::attempts($key);
        }

        public function remaining($key, $maxAttempts)
        {
            if ($key === $this->vigilada) {
                $this->consultas[] = 'remaining';
            }

            return parent::remaining($key, $maxAttempts);
        }
    };

    RateLimiter::swap($doble);

    return $doble;
}

it('el tope se decide sobre lo que devuelve hit(): si hit() dice 4, no sale correo aunque el contador real esté en cero', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');
    $limitador = limitadorQueVigila($llave, respuestaDelHit: 4);

    solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');

    Notification::assertNothingSent();
    Activity::query()->where('description', SolicitarRecuperacion::DESCRIPCION_DEL_TOPE)->sole();

    // Ni «tooManyAttempts», ni «attempts», ni «remaining» con la llave de la
    // cuenta: comprobar y después contar deja pasar la ráfaga en paralelo.
    expect($limitador->consultas)->toBe(['hit']);
});

it('si hit() dice 3, sale el correo aunque el contador real diga 99: nunca se comprueba y se cuenta aparte', function () {
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');
    Cache::put($llave, 99, 3600);

    $limitador = limitadorQueVigila($llave, respuestaDelHit: 3);

    solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);
    expect($limitador->consultas)->toBe(['hit']);
});
```

### Verificación (incluida la prueba de que el test muerde)

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```
Esperado: verde.

Después, mutación manual obligatoria: en `emitir()` cambia temporalmente la condición por el patrón comprobar-y-contar:

```php
RateLimiter::hit($llave, $this->ventanaEnSegundos());
if ((int) RateLimiter::attempts($llave) > $this->tope()) {
```
Corre el mismo comando. Esperado (rojo): el primer test nuevo falla con `Expected no notifications to be sent` o con `consultas` igual a `['hit', 'attempts']`. **Revierte la mutación** y vuelve a correr: verde. Anota ambas salidas en `reporte.md`.

### Criterios de aceptación
- No queda ningún `file_get_contents(app_path(...))` en `TopeDeRecuperacionPorCuentaTest.php`.
- Los dos tests nuevos pasan con el código real y el primero falla con la mutación.

---

## Tarea 5: Un fallo de transporte en el worker no deja el correo en el log ni en `failed_jobs.exception`

Mecanismo: la notificación de recuperación deja de ir por el canal `mail` a secas y pasa por un canal propio que envuelve al `MailChannel`; si el transporte revienta, registra solo la clase de la excepción y la huella, y relanza una excepción **nueva, sin `previous` y sin el mensaje del transporte**. Así la cola sigue reintentando (`--tries=3` del worker) y lo que queda en `failed_jobs.exception` y en el `report()` del worker es la excepción saneada.

### Archivos
- Crear: `app/Exceptions/EnvioDeCorreoFallido.php`
- Crear: `app/Notifications/Canales/CorreoSinFuga.php`
- Modificar: `app/Notifications/Auth/RestablecerContrasenaNotification.php`
- Crear: `tests/Feature/RecuperacionEnElWorkerSinFugaTest.php`

### Test (escribir primero)

```php
<?php

use App\Exceptions\EnvioDeCorreoFallido;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Notifications\Canales\CorreoSinFuga;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Mail;
use Illuminate\Support\Facades\Schema;
use Symfony\Component\Mailer\Exception\TransportException;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;
use Symfony\Component\Mailer\Transport\TransportInterface;
use Symfony\Component\Mime\Address;

/**
 * El correo de recuperación viaja por la cola cifrado (SecretosFueraDeLaColaTest),
 * pero cuando el TRANSPORTE falla en el worker, Laravel reporta la excepción
 * entera al log y, agotados los intentos, la escribe en «failed_jobs.exception».
 * El mensaje de un SMTP real trae la dirección rechazada («550 5.1.1 <…>»):
 * el correo de la persona quedaba en dos sitios más, uno de ellos para siempre.
 *
 * Mismo montaje de cola que SecretosFueraDeLaColaTest; el worker corre de
 * verdad («queue:work --once») contra un transporte que revienta como un SMTP.
 */
uses(RefreshDatabase::class);

it('si el transporte falla en el worker, ni el registro ni failed_jobs llevan el correo ni el mensaje del transporte', function () {
    $archivo = (string) tempnam(sys_get_temp_dir(), 'registro_recuperacion_');
    config()->set('logging.default', 'prueba_recuperacion');
    config()->set('logging.channels.prueba_recuperacion', ['driver' => 'single', 'path' => $archivo, 'level' => 'debug']);

    config()->set('queue.default', 'database');
    config()->set('queue.connections.database', [
        'driver' => 'database',
        'connection' => 'cola_de_prueba',
        'table' => 'jobs',
        'queue' => 'default',
        'retry_after' => 90,
        'after_commit' => false,
    ]);
    config()->set('database.connections.cola_de_prueba', [
        'driver' => 'sqlite',
        'database' => ':memory:',
        'prefix' => '',
        'foreign_key_constraints' => false,
    ]);

    Schema::connection('cola_de_prueba')->create('jobs', function (Blueprint $tabla): void {
        $tabla->id();
        $tabla->string('queue')->index();
        $tabla->longText('payload');
        $tabla->unsignedTinyInteger('attempts');
        $tabla->unsignedInteger('reserved_at')->nullable();
        $tabla->unsignedInteger('available_at');
        $tabla->unsignedInteger('created_at');
    });

    // Un transporte que revienta como un SMTP real: la respuesta del servidor
    // trae la dirección rechazada.
    Mail::extend('caido', fn (): TransportInterface => new class extends AbstractTransport
    {
        protected function doSend(SentMessage $message): void
        {
            $direcciones = array_map(
                fn (Address $direccion): string => $direccion->getAddress(),
                $message->getEnvelope()->getRecipients(),
            );

            throw new TransportException('Expected response code "250" but got code "550", with message "550 5.1.1 <'.implode(', ', $direcciones).'>: Recipient address rejected".');
        }

        public function __toString(): string
        {
            return 'caido://';
        }
    });
    config()->set('mail.mailers.caido', ['transport' => 'caido']);
    config()->set('mail.default', 'caido');

    $usuario = User::factory()->create(['email' => 'ana@ejemplo.invalid']);

    $notificacion = new RestablecerContrasenaNotification('testigo-de-prueba');
    $notificacion->url = 'https://ferias.example.test/admin/password-reset/reset?token=testigo-de-prueba';

    $usuario->notify($notificacion);

    expect(DB::connection('cola_de_prueba')->table('jobs')->count())->toBe(1);

    try {
        Artisan::call('queue:work', ['--once' => true, '--tries' => 1]);

        $fallidos = DB::table('failed_jobs')->get();
        expect($fallidos)->toHaveCount(1);

        $excepcion = (string) $fallidos->first()->exception;
        $registro = (string) file_get_contents($archivo);

        foreach (['ana@ejemplo.invalid', 'ejemplo.invalid', 'Recipient address rejected'] as $prohibido) {
            expect($excepcion)->not->toContain($prohibido);
            expect($registro)->not->toContain($prohibido);
        }

        expect($excepcion)->toContain(EnvioDeCorreoFallido::class)
            ->and($registro)->toContain(CorreoSinFuga::REGISTRO)
            ->and($registro)->toContain(HuellaDeCuenta::de('ana@ejemplo.invalid'))
            ->and($registro)->toContain(TransportException::class);
    } finally {
        @unlink($archivo);
    }
});
```

Comando para ver el rojo:

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionEnElWorkerSinFugaTest.php
```
Esperado (rojo): error de clase inexistente (`EnvioDeCorreoFallido`/`CorreoSinFuga`). Si para ver el fallo real comentas temporalmente las dos líneas que las nombran, el rojo es `Failed asserting that '…TransportException: Expected response code "250" … <ana@ejemplo.invalid>…' does not contain "ana@ejemplo.invalid"`. Eso es la fuga.

### Cambios en el código

`app/Exceptions/EnvioDeCorreoFallido.php`:

```php
<?php

namespace App\Exceptions;

use RuntimeException;

/**
 * Lo que la cola ve cuando el transporte de correo falla: la CLASE de la
 * excepción original y nada más. Sin «previous» a propósito, y sin su
 * mensaje: la respuesta de un SMTP trae la dirección rechazada, y la cola
 * escribe la excepción entera en el log y en «failed_jobs.exception».
 */
final class EnvioDeCorreoFallido extends RuntimeException
{
    public function __construct(public readonly string $transporte)
    {
        parent::__construct("El transporte de correo falló ({$transporte}); el detalle queda fuera del registro a propósito.");
    }
}
```

`app/Notifications/Canales/CorreoSinFuga.php`:

```php
<?php

namespace App\Notifications\Canales;

use App\Exceptions\EnvioDeCorreoFallido;
use App\Models\User;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Mail\SentMessage;
use Illuminate\Notifications\Channels\MailChannel;
use Illuminate\Notifications\Notification;
use Illuminate\Support\Facades\Log;
use Throwable;

/**
 * El canal «mail» de Laravel, pero sin dejar el correo de la persona en el
 * registro ni en «failed_jobs» cuando el transporte falla en el worker.
 *
 * Laravel reporta la excepción del transporte entera y, agotados los
 * intentos, la guarda en «failed_jobs.exception». El mensaje de Symfony trae
 * la respuesta del servidor SMTP («550 5.1.1 <dirección>: …»). Acá se anota
 * solo la clase y la huella de la cuenta, y hacia la cola sube una excepción
 * nueva sin «previous»: el worker reintenta igual (--tries) y lo que queda
 * escrito no identifica a nadie. Lo vigila RecuperacionEnElWorkerSinFugaTest.
 */
final class CorreoSinFuga
{
    public const REGISTRO = 'correo.envio_fallido';

    public function __construct(private readonly MailChannel $correo) {}

    public function send(object $notifiable, Notification $notification): ?SentMessage
    {
        try {
            return $this->correo->send($notifiable, $notification);
        } catch (Throwable $excepcion) {
            Log::warning(self::REGISTRO, [
                'notificacion' => $notification::class,
                'cuenta_hash' => $notifiable instanceof User
                    ? HuellaDeCuenta::de((string) $notifiable->getEmailForPasswordReset())
                    : null,
                'excepcion' => $excepcion::class,
            ]);

            throw new EnvioDeCorreoFallido($excepcion::class);
        }
    }
}
```

`app/Notifications/Auth/RestablecerContrasenaNotification.php`: agrega `use App\Notifications\Canales\CorreoSinFuga;` y, después de `__construct`, el método:

```php
    /**
     * Por el canal propio y no por «mail» a secas: si el transporte falla en
     * el worker, el registro y «failed_jobs» no se quedan con el correo de la
     * persona (ver CorreoSinFuga).
     *
     * @return array<int, string>
     */
    public function via(object $notifiable): array
    {
        return [CorreoSinFuga::class];
    }
```

Agrega al docblock de la clase, al final, el párrafo: `Y sale por el canal CorreoSinFuga: un fallo de transporte en el worker deja en el registro y en failed_jobs solo la clase de la excepción y la huella de la cuenta, nunca el correo.`

Notas para que no improvises:
- `ChannelManager::createDriver` resuelve un canal por nombre de clase con el contenedor (`vendor/laravel/framework/src/Illuminate/Notifications/ChannelManager.php:124-135`): no hay que registrar nada.
- `NotificationFake` no filtra por canal: `Notification::assertSentTo(...)` en los tests existentes sigue valiendo.
- En la batería la cola es `sync`: la excepción saneada llega al `catch` de la página (Tarea 2), que registra `EnvioDeCorreoFallido` como clase y devuelve el cupo (Tarea 3). Correcto y esperado.

### Verificación

```
docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RecuperacionEnElWorkerSinFugaTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/CorreosDeCuentaTest.php tests/Feature/RecuperacionConCorreoCaidoTest.php tests/Feature/Ferias/ColaCifradaTest.php
docker compose exec app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```
Esperado: verde; `[OK] No errors`.

### Criterios de aceptación
- `failed_jobs.exception` contiene `App\Exceptions\EnvioDeCorreoFallido` y no contiene `ejemplo.invalid` ni `Recipient address rejected`.
- El log contiene `correo.envio_fallido` con `cuenta_hash` y `excepcion` = clase de Symfony, y no contiene el correo.
- `EnvioDeCorreoFallido` se construye sin `previous` (grep: `rg -n "previous" app/Exceptions/EnvioDeCorreoFallido.php app/Notifications/Canales/CorreoSinFuga.php` no devuelve ninguna línea de código, solo el comentario).
- `SecretosFueraDeLaColaTest` sigue verde sin cambios (sigue siendo `ShouldQueueAfterCommit` + `ShouldBeEncrypted`).

---

## Tarea 6: Documentar la ventana fija, verificación completa y `reporte.md`

### Archivos
- Modificar: `app/Filament/Pages/Auth/SolicitarRecuperacion.php` (solo docblocks)
- Modificar: `config/seguridad.php` (solo comentario)
- Crear: `/home/cesar/.local/state/minimax-arquitecto/ferias-api-graneros-301534a5bd92/tope-endurecer-2026-11-01/reporte.md` (fuera del repo; NO se versiona)

### Docblocks

1. En `SolicitarRecuperacion.php`, reemplaza `private function tope(): int` y su línea anterior por:

```php
    /**
     * Tres por hora, en una VENTANA FIJA de 3600 s que arranca con el primer
     * correo de la cuenta («RateLimiter::hit» crea «llave:timer» una vez y no
     * lo mueve; ventanaEnSegundos()). Es una decisión aceptada, no un
     * descuido: en el borde entre dos ventanas seguidas una cuenta puede
     * recibir hasta 5 o 6 correos en pocos minutos (los últimos de una
     * ventana y los primeros de la siguiente, espaciados solo por los 60 s
     * del broker). No se implementa ventana deslizante: lo que cuesta en
     * caché y en código no paga tres correos de diferencia.
     */
    private function tope(): int
```

2. En el docblock de la clase (`:21-52`), reemplaza el párrafo que empieza con `Toda solicitud —aceptada, frenada por cuenta…` por:

```
 * Toda solicitud —aceptada, frenada por cuenta, sin cuenta, espaciada por el
 * broker, sin candado o con el testigo, la cola o el registro caídos— responde
 * EXACTAMENTE igual: el mismo aviso verde, el formulario limpio y el mismo
 * tiempo, porque todo lo que depende de la cuenta corre dentro de un Timebox
 * y dentro de un único try/catch que solo anota la clase de la excepción y la
 * huella. El freno por origen responde en rojo, como en la página de fábrica,
 * y no delata nada: se decide antes de mirar la cuenta.
 *
 * Todo lo que escribe va dentro de un candado por cuenta (Cache::lock sobre
 * la huella): dos solicitudes paralelas ya no chocan en password_reset_tokens
 * ni gastan dos cupos. Y si el testigo o el encolado fallan, el cupo cobrado
 * vuelve (devolverCupo), porque no salió correo.
```

3. En `config/seguridad.php`, dentro del bloque de comentario de «Cuántas veces se puede pedir el enlace de recuperación de contraseña» (`:144-169`), agrega antes de `| Sigue a «limitar_intentos»` el párrafo:

```
    | La ventana es FIJA: arranca con el primer correo y dura los minutos de
    | abajo, sin deslizarse. En el borde entre dos ventanas una cuenta puede
    | recibir 5 o 6 correos en pocos minutos; se acepta a cambio de no llevar
    | una lista de marcas de tiempo por cuenta en la caché.
```

Comprobación del texto:

```
rg -n "VENTANA FIJA|ventana es FIJA" app/Filament/Pages/Auth/SolicitarRecuperacion.php config/seguridad.php
```
Esperado: una línea en cada archivo.

### Verificación completa (obligatoria antes de dar por terminado)

```
docker compose exec app ./vendor/bin/pint --test
docker compose exec app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
make test
```
Esperado, en este orden: Pint `PASS` (sin archivos listados como `FAIL`); PHPStan `[OK] No errors`; Pest termina con `Tests:  … passed` y ninguna línea `FAILED`. Si Pint marca archivos, corre `docker compose exec app ./vendor/bin/pint` sobre ellos y repite.

### `reporte.md`

Escríbelo con exactamente estas secciones (Markdown, en español, sin conteos exactos de tests ni archivos):

1. `## Hallazgos confirmados`: por cada hallazgo 1-4, una entrada con: archivo:línea del código original que lo confirma; nombre del test rojo; el comando corrido; dos o tres líneas literales de la salida roja; el commit o cambio que lo cierra. Para el hallazgo 4, incluye además las dos salidas de la mutación manual (rojo con la mutación, verde revertida).
2. `## Medición`: la línea `bcrypt cost 12: NNN ms` del comando de la Tarea 1 y el valor de `TIMEBOX_MICROSEGUNDOS`.
3. `## Descartado, con evidencia`:
   - "POST /restablecer-contrasena: mensaje único INVALID_USER/INVALID_TOKEN" — no aplica: `routes/web.php:15-21` (ruta retirada), `tests/Feature/UnaSolaPuertaDeAccesoTest.php:263-271` (404 vigilado), `vendor/filament/filament/routes/web.php:48-50` (ruta de canje con `signed`), `vendor/filament/filament/src/Auth/Pages/PasswordReset/ResetPassword.php:46-54` (`email`/`token` `#[Locked]`). Sin cambio.
   - "Rechazo con la huella canónica" — ya cumplido en `SolicitarRecuperacion.php` (línea de `HuellaDeCuenta::de((string) $usuario->getEmailForPasswordReset())`) y probado por `TopeDeRecuperacionPorCuentaTest` (variantes del correo y registro de actividad). Sin cambio.
   - "ShouldQueue + afterCommit + ShouldBeEncrypted" — ya cumplido (`RestablecerContrasenaNotification.php:30`, `SecretosFueraDeLaColaTest.php:42-52`); solo se agregó la mitad del worker (Tarea 5).
   - "Prueba de concurrencia real multiproceso contra Redis (hallazgo 4)" — no implementada: la batería usa `ArrayStore` en un proceso (`phpunit.xml:26`), `RefreshDatabase` envuelve cada test en una transacción que no comparten procesos hijos, y Redis solo existe en CI y en el stack Docker. Se cubre con el doble del `RateLimiter` (Tarea 4), que es lo que la decisión fijó como mínimo.
4. `## Inventario de usos de RateLimiter`: la salida del `rg -n "RateLimiter::" app tests --glob '!.worktrees'` de la Tarea 4.
5. `## Riesgos aceptados (fuera de alcance)`: agotar el cupo de un tercero con tres correos reales; saturación de workers de Octane/FrankenPHP por la espera de 800 ms; ventana fija con 5 o 6 correos en el borde.
6. `## Pendiente`: cualquier cosa que no hayas podido dejar verde, con la salida literal. Si no hay nada, escribe `Nada.`

### Criterios de aceptación
- Las tres verificaciones completas en verde.
- `reporte.md` existe en la ruta indicada con las seis secciones y no está dentro del repo (`git status` no lo muestra).
- `git status` muestra solo los archivos de este plan además de `app/Providers/AppServiceProvider.php` (modificado antes de empezar) y `.worktrees/`.

---

## Fuera de alcance

- Archivos de entorno (`.env`, `.env.example`), `phpunit.xml`, `docker-compose*.yml`, `docker/*`, workflows de CI: no se tocan. En particular NO cambies `BCRYPT_ROUNDS` de la batería ni `CACHE_STORE`/`QUEUE_CONNECTION`.
- `app/Providers/AppServiceProvider.php`: tiene un cambio sin commit ajeno a esta tarea. No lo revises, no lo revertas, no lo incluyas en commits de este plan.
- `.worktrees/`: directorio sin versionar con copias de otros archivos; no lo leas ni lo toques; exclúyelo de todo grep.
- No mover `createToken`/`notify` a un job propio, no cambiar el freno por origen de Livewire (2 por minuto), no implementar ventana deslizante, no tocar la pantalla de canje de Filament ni `Ingresar.php`, no cambiar `HuellaDeCuenta` ni su normalización.
- No crear la prueba multiproceso contra Redis.
- No publicar, no hacer `git push`, no abrir PR. Los commits locales, si los haces, siguen Conventional Commits en español como los últimos del historial (`fix(ferias): …`, `test(ferias): …`), uno por tarea, primero el test y después el código.

PLAN_LISTO
