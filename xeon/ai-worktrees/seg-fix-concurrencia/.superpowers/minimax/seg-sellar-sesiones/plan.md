# seg-sellar-sesiones — al encender «Método fuerte para administradores» se sellan las sesiones de los administradores

Rama `feature/sellar-sesiones-interruptor` desde `origin/develop` @ `ed21d6f8`. Worktree
`/home/cesar/ai-worktrees/seg-sellar-sesiones`. Repo municipal (seguridad-graneros), Laravel 13, Filament 5, Pest 4.
**Zona sensible** (autenticación, sesiones, segundo factor). Sin push, sin PR, sin `gh` (lo hace el arquitecto).

REGLAS DEL CARRIL (obligatorias):

- Pest SOLO con el comando de verificación de cada tarea (stack efímero propio de `seg-test.sh`, bajo `flock` y
  `carga-segura`). Nunca la suite completa. Nunca `pkill`. No leer ni crear `.env`.
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA ni
  `Co-Authored-By`.
- No tocar `phpunit.xml`, `composer.json`, `composer.lock`, `CambiadorDeInterruptores`, `FeatureCommand`, el evento
  `InterruptorCambiado`, `ExigirMetodoFuerte`, `User.php` ni nada de `vendor/`. No tocar el arnés de revisión
  (`~/.claude/skills/**`, `verificar.sh`, `seg-test.sh`).
- **Prerrequisito (el worktree nace sin `vendor/`):** instalar desde el lock, sin cambiarlo. Sugerido, desde la raíz del
  worktree y sin imprimir el token:
  `COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" ~/bin/carga-segura seg-sesiones-composer -- composer install --no-interaction --no-progress`
  Tiene que quedar `muni-graneros/laravel-muni-mfa` **v1.26.3** (la del lock). `vendor/` no se commitea. Si el PHP del
  host no cumple la plataforma, correr el mismo `composer install` dentro de la imagen `seguridad-graneros-app` (como
  hace `seg-test.sh`), no con `--ignore-platform-reqs`. El aviso de phpdotenv «Failed to open stream» que imprime Pest
  es del entorno (no hay archivo de entorno) y no es un fallo.

## Diagnóstico

**Qué es «M-1» y qué pide el ítem.** Ítem 21 de `/home/cesar/Dev/reports/muni/seguridad-pendientes-20261126.md:31`
(«sellado de sesiones M-1 con listener de `InterruptorCambiado`»), que viene de
`/home/cesar/Dev/reports/muni/traspaso-dev-c9-20261124.md:122` («cuando la #303 de dev-23 entre a develop»: ya entró, el
evento está en develop). M-1 es el hallazgo de severidad media de la auditoría de seguridad del método fuerte,
documentado en `/home/cesar/Dev/reports/muni/plan-seguridad-metodo-fuerte-sesion.md:3-6`: con el interruptor «Método
fuerte para administradores» encendido, una sesión de administrador verificada con el código por CORREO seguía abierta
aunque la cuenta ya tuviera TOTP o passkey. Ese plan cerró el punto 1 (#301, `CHANGELOG.md:733`) y dejó explícitamente
fuera el punto 2 (`plan-seguridad-metodo-fuerte-sesion.md:86-90`): «**Sellar `sesiones_validas_desde` de los admins al
ENCENDER el interruptor** […] Va en un carril aparte, con un listener propio, cuando ese evento esté en develop». Este
plan es ese carril. (Ojo: «M-1» se repite en otros informes con otro significado —`seguridad-graneros-auditoria-mejoras-20261127.md:7`,
`seguridad-graneros-seg-restablecer-2fa.md:13`, `laravel-muni-mfa-mfa-126-endurecimiento.md:7`—; ninguno es este.)

**Qué hay hoy.**

- `app/Events/Interruptores/InterruptorCambiado.php:32-49`: evento de dominio con `clave`, `valorAnterior`,
  `valorNuevo`, `actor` (`null` desde la consola), `origen` (`'panel'|'consola'`) y `registro` (la fila de
  `activity_log` del cambio). Contrato (`:16-27`): se despacha DENTRO de la transacción del cambio, los listeners corren
  en ella y síncronos, **un listener no debe encolarse**, si uno lanza el cambio entero se revierte, y puede sumar
  conteos (nunca datos personales) a `registro`.
- Lo despachan solo dos sitios, los dos del servidor y solo ante un cambio REAL leído con la fila bloqueada:
  `app/Support/Interruptores/CambiadorDeInterruptores.php:128` (panel; antes exige rol administrador `:60`, allowlist
  `:62-66` y motivo `:68-69`) y `app/Console/Commands/FeatureCommand.php:151` (consola, `if ($antes !== $encender)` `:139`).
- Único listener: `app/Listeners/RevocarTerrenoSinSegundoFactor.php:36-63` (patrón a seguir): filtra por clave, actúa
  solo en apagado→encendido (`:46`), usa `DB::afterCommit` para lo que sale del proceso y anota solo un conteo en el
  registro (`:59-62`). Laravel lo descubre solo por su `handle()` (`:26-27`: no registrarlo a mano). Sus tests:
  `tests/Feature/SegundoFactorDeTerreno/RevocacionAlEncenderTest.php`.
- La barrera de M-1 es `app/Http/Middleware/ExigirMetodoFuerte.php:118-129` + `reverificar()` `:140-153`: en la
  PRÓXIMA petición HTTP que pase por `mfa.fuerte`, a la sesión verificada con método débil se le olvida la marca del
  segundo factor y va a `mfa.verify`. Regla en `app/Support/Acceso/MetodoFuerteParaAdministradores.php:38`
  (`INTERRUPTOR`), `:78-81` (`sesionVerificadaConMetodoFuerte`).
- El sello por cuenta ya existe y es el mecanismo de la casa: `users.sesiones_validas_desde` (microsegundos;
  `app/Models/User.php:337`), que aplica `Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas` (laravel-muni-mfa v1.26.3,
  `cerrarSiFueRevocada()`: `logout()` + `invalidate()` de toda sesión cuyo `auth.ingreso_en` no sea estrictamente
  posterior al corte; una sesión sin instante de ingreso cuenta como anterior). Va en la pila del panel
  (`app/Providers/Filament/AdminPanelProvider.php:509`) y en el grupo `web` (`bootstrap/app.php:305`). Lo escriben igual
  `app/Support/CorteDeAccesoPorCambioDeRoles.php:133-138`, `app/Support/Acceso/DesvinculacionDeFuncionario.php:290-295`
  y `app/Support/Acceso/RestablecimientoDeSegundoFactor.php:176-181`.
- Al guardarse el sello, `app/Models/User.php:95-122` (`User::updated`) le pide a Reverb cerrar los WebSockets de la
  cuenta tras el commit (`app/Support/CorteDeConexionesEnVivo.php:119-148`, `alConfirmar()`: «el origen del primer
  pedido es el que queda»; orígenes en `:55-67`).
- **Driver de sesión:** producción usa Redis (`docker-compose.prod.yml:79,124,208`), los tests `array`
  (`phpunit.xml:46`) y `.env.example:141` dice `database`. No hay `config/session.php` propio. Con Redis las sesiones no
  se pueden recorrer por cuenta: por eso se sella la cuenta y no se borran sesiones. No hay `logoutOtherDevices` en `app/`.

**El hueco (lo que el middleware no cierra y el sello sí).** Tras encender el interruptor, la sesión débil de un
administrador:

1. conserva sus **WebSockets ya suscritos** (`sala`, `central`): `reverificar()` solo olvida la marca de sesión; nadie
   le pide a Reverb cortar. Sigue recibiendo incidentes y posiciones en vivo mientras no cierre la pestaña;
2. sigue **autenticada** (contraseña): solo perdió la marca del segundo factor;
3. si no hace ninguna petición HTTP por una ruta con `mfa.fuerte`, **no se entera nunca** del cambio.

**Interruptores de seguridad revisados** (`app/Support/Interruptores/InterruptoresAdministrables.php:24-98`,
`docs/DESPLIEGUE.md:2837-2849`): `segundo-factor-de-terreno` ya revoca (listener existente);
`exigir-telefono-identificado` e `ingreso-con-huella` dicen por decisión de producto «las sesiones ya abiertas no se
cierran» (`:53-54`, `:82`); `cierre-por-inactividad` no cambia quién puede estar dentro. El único que cambia la regla
para sesiones WEB ya abiertas es `metodo-fuerte-para-administradores`: este plan toca solo ese.

### Modelo de amenaza

- **Escenario que cierra.** Alguien con la contraseña y el buzón de un administrador entró por correo ANTES de que se
  exigiera el método fuerte. Al encender, hoy conserva el tiempo real (datos personales de denuncias, posiciones de
  patrullas) y una sesión autenticada hasta su próxima petición. Con el sello: sus sockets se cortan al confirmar el
  cambio y su sesión se cierra entera en la siguiente petición; para volver a entrar necesita el método fuerte que no
  tiene (`PoliticaDeMetodos` ya no le ofrece el correo).
- **Es higiene, no la barrera** (mismo encuadre que `RevocarTerrenoSinSegundoFactor`): la barrera sigue siendo
  `ExigirMetodoFuerte` en cada petición. Residual aceptado: un ingreso por correo que termina en la ventana entre el
  sello y el commit queda posterior al corte; lo frena el middleware en su siguiente petición.
- **No se puede abusar para cerrar sesiones desde una entrada de usuario.** El listener no lee nada de la petición: ni
  ids, ni parámetros, ni sesión. Compara `clave` contra una constante y elige las cuentas con una consulta por rol hecha
  en el servidor. Solo lo alcanzan `CambiadorDeInterruptores::cambiar()` (rol administrador re-exigido, allowlist,
  motivo, auditado) y `php artisan feature` (shell del servidor), y solo en un cambio real apagado→encendido leído con
  la fila bloqueada: repetir «encender» no hace nada. El alcance son las cuentas con rol administrador (un puñado),
  nunca «todos»; no toca credenciales ni métodos, así que no deja a nadie afuera. Un administrador que apague y encienda
  para molestar queda con su nombre y motivo en `activity_log` cada vez, y ya tiene poderes mayores (desvincular,
  restablecer el segundo factor). Encender editando `config/features.php` no dispara nada (ya documentado en
  `docs/DESPLIEGUE.md:2844-2849`).
- **Ley 21.719:** al registro solo va un conteo de cuentas; ni ids, ni correos, ni IP.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? Sí: Observer (https://refactoring.guru/es/design-patterns/observer), ya en uso. Regla de conveniencia: varios interesados reaccionan a un mismo cambio sin que el emisor los conozca. `InterruptorCambiado` es el sujeto y cada carril engancha su
listener sin editar al emisor (`CambiadorDeInterruptores`, `FeatureCommand`). Se agrega un segundo observador; no se
introduce ninguna abstracción nueva (ni Strategy por interruptor ni registro de «selladores»: con dos listeners sería
sobreingeniería).

**`ShouldQueue`: NO aplica, a propósito.** El contrato del evento lo prohíbe
(`app/Events/Interruptores/InterruptorCambiado.php:18-21`) y `RevocarTerrenoSinSegundoFactor` tampoco se encola: el
sello tiene que confirmarse o revertirse junto con el interruptor. En cola, un encendido revertido sellaría igual y un
worker caído dejaría el interruptor encendido sin sellar. Son pocas filas (`UPDATE` por administrador), no hay trabajo
lento que sacar de la petición; lo único que sale del proceso (Reverb) ya va en `afterCommit`.

## Tarea 1 — El listener sella las cuentas de administrador al encender

**Rojo primero.** Crear `tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Events\Terreno\InterruptorCambio;
use App\Models\User;
use App\Support\Acceso\MetodoFuerteParaAdministradores;
use App\Support\CorteDeConexionesEnVivo;
use App\Support\Interruptores\CambiadorDeInterruptores;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Laravel\Pennant\Feature;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Pusher\ApiErrorException;
use Pusher\Pusher;
use Spatie\Activitylog\Models\Activity;
use Symfony\Component\HttpKernel\Exception\HttpException;

uses(RefreshDatabase::class);

/*
 * Punto 2 del hallazgo M-1: al ENCENDER «Método fuerte para administradores»
 * se sella el corte de sesiones (`users.sesiones_validas_desde`) de las cuentas
 * con rol administrador, en la misma transacción del cambio. El middleware
 * `ExigirMetodoFuerte` sigue siendo la barrera; esto cierra lo que él no
 * alcanza: los WebSockets ya suscritos y la sesión que no vuelve a pedir nada.
 */
const MOTIVO_DEL_SELLADO = 'Acuerdo de la Dirección de Seguridad Pública';

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('seguridad.metodo_fuerte_gracia_dias', 14);
    config()->set('broadcasting.default', 'null');
    Notification::fake();

    $this->cuenta = function (string $rol, bool $conAutenticador = false): User {
        $usuario = User::factory()->create();
        $usuario->assignRole($rol);

        if ($conAutenticador) {
            $usuario->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();
        }

        return $usuario;
    };

    $this->cambiar = fn (string $clave, bool $encender, User $quien): bool => (new CambiadorDeInterruptores)
        ->cambiar($clave, $encender, MOTIVO_DEL_SELLADO, $quien);

    $this->encender = fn (User $quien): bool => ($this->cambiar)(MetodoFuerteParaAdministradores::INTERRUPTOR, true, $quien);

    $this->corte = fn (User $usuario): ?int => CerrarSesionesRevocadas::corteEnMicrosegundos($usuario->fresh());

    // Una sesión con el segundo factor pasado: con qué método y cuándo ingresó.
    $this->sesionDe = function (User $usuario, string $metodo, int $ingresoEn): void {
        $this->actingAs($usuario->fresh())->withSession([
            CerrarSesionesRevocadas::CLAVE_INGRESO => $ingresoEn,
            MarcaDeVerificacion::CLAVE => (string) $usuario->id,
            MarcaDeVerificacion::CLAVE_METODO => ['cuenta' => (string) $usuario->id, 'metodo' => $metodo],
        ]);
    };
});

it('encender sella el corte de las cuentas de administrador, y sólo de ellas', function () {
    $conAutenticador = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $sinMetodo = ($this->cuenta)(Roles::ADMINISTRADOR);
    $operador = ($this->cuenta)(Roles::OPERADOR, true);
    $supervisor = ($this->cuenta)(Roles::SUPERVISOR);
    $jefatura = ($this->cuenta)(Roles::JEFATURA, true);
    $patrullero = ($this->cuenta)(Roles::PATRULLERO);
    $antes = CerrarSesionesRevocadas::microsegundos(now());

    expect(($this->encender)($sinMetodo))->toBeTrue();

    expect(($this->corte)($conAutenticador))->toBeInt()->toBeGreaterThanOrEqual($antes)
        ->and(($this->corte)($sinMetodo))->toBeInt()->toBeGreaterThanOrEqual($antes)
        ->and(($this->corte)($operador))->toBeNull()
        ->and(($this->corte)($supervisor))->toBeNull()
        ->and(($this->corte)($jefatura))->toBeNull()
        ->and(($this->corte)($patrullero))->toBeNull();
});

it('la sesión abierta por correo antes del encendido se cierra entera en su siguiente petición', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $ingreso = CerrarSesionesRevocadas::microsegundos(now()->subMinutes(5));

    ($this->encender)(($this->cuenta)(Roles::ADMINISTRADOR));

    ($this->sesionDe)($admin, 'email', $ingreso);
    $this->get('/admin')->assertRedirect();

    // Sin el sello, el middleware sólo olvidaba la marca: la sesión seguía autenticada.
    $this->assertGuest('web');
});

it('el sello es por cuenta: también cae la sesión anterior verificada con método fuerte', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $ingreso = CerrarSesionesRevocadas::microsegundos(now()->subMinutes(5));

    ($this->encender)(($this->cuenta)(Roles::ADMINISTRADOR));

    ($this->sesionDe)($admin, 'totp', $ingreso);
    $this->get('/admin')->assertRedirect();

    $this->assertGuest('web');
});

it('quien enciende también queda sellado: su sesión se cierra en la petición siguiente', function () {
    $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $ingreso = CerrarSesionesRevocadas::microsegundos(now()->subMinutes(5));

    ($this->encender)($quien);

    expect(($this->corte)($quien))->toBeInt();

    ($this->sesionDe)($quien, 'totp', $ingreso);
    $this->get('/admin')->assertRedirect();

    $this->assertGuest('web');
});

it('una sesión que ingresa después del encendido con método fuerte sigue valiendo', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    ($this->encender)(($this->cuenta)(Roles::ADMINISTRADOR));

    ($this->sesionDe)($admin, 'totp', CerrarSesionesRevocadas::microsegundos(now()->addSecond()));
    $this->get('/admin')->assertOk();

    $this->assertAuthenticatedAs($admin->fresh(), 'web');
});

it('el administrador en plazo de gracia vuelve a entrar con correo después del encendido', function () {
    $sinMetodo = ($this->cuenta)(Roles::ADMINISTRADOR);

    ($this->encender)(($this->cuenta)(Roles::ADMINISTRADOR, true));

    ($this->sesionDe)($sinMetodo, 'email', CerrarSesionesRevocadas::microsegundos(now()->addSecond()));
    $this->get('/admin')->assertOk();

    $this->assertAuthenticatedAs($sinMetodo->fresh(), 'web');
});

it('apagar no sella nada', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect(($this->cambiar)(MetodoFuerteParaAdministradores::INTERRUPTOR, false, $admin))->toBeTrue()
        ->and(($this->corte)($admin))->toBeNull();
});

it('pedir encender lo que ya estaba encendido no sella nada', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect(($this->encender)($admin))->toBeFalse()
        ->and(($this->corte)($admin))->toBeNull();
});

it('encender otro interruptor no sella nada', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    ($this->cambiar)('boton-de-emergencia', false, $admin);
    ($this->cambiar)('boton-de-emergencia', true, $admin);

    expect(($this->corte)($admin))->toBeNull();
});

it('quien no es administrador no enciende ni sella a nadie', function (string $rol) {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $otro = ($this->cuenta)($rol, true);

    expect(fn () => ($this->encender)($otro))->toThrow(HttpException::class);

    expect(Feature::active(MetodoFuerteParaAdministradores::INTERRUPTOR))->toBeFalse()
        ->and(($this->corte)($admin))->toBeNull();
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::PATRULLERO]);

it('un motivo inválido no enciende ni sella a nadie', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    expect(fn () => (new CambiadorDeInterruptores)->cambiar(MetodoFuerteParaAdministradores::INTERRUPTOR, true, 'corto', $admin))
        ->toThrow(HttpException::class);

    expect(Feature::active(MetodoFuerteParaAdministradores::INTERRUPTOR))->toBeFalse()
        ->and(($this->corte)($admin))->toBeNull();
});

it('el registro del cambio dice cuántas cuentas se sellaron, y nada más', function () {
    $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->cuenta)(Roles::OPERADOR, true);

    ($this->encender)($quien);

    $registro = Activity::query()->where('log_name', 'interruptores')->latest('id')->sole();

    expect($registro->properties['cuentas_selladas'])->toBe(2)
        ->and(array_keys($registro->properties->toArray()))
        ->toEqualCanonicalizing(['clave', 'valor_anterior', 'valor_nuevo', 'motivo', 'origen', 'cuentas_selladas']);
});

it('encender desde la consola también sella', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    $this->artisan('feature metodo-fuerte-para-administradores encendida')->assertExitCode(0);

    expect(($this->corte)($admin))->toBeInt();

    $registro = Activity::query()->where('log_name', 'interruptores')->latest('id')->sole();

    expect($registro->properties['cuentas_selladas'])->toBe(1);
});

it('si el sellado falla, el encendido entero se revierte', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    User::saving(function (): void {
        throw new RuntimeException('la base no deja guardar la cuenta');
    });

    expect(fn () => ($this->encender)($admin))->toThrow(RuntimeException::class);

    expect(Feature::active(MetodoFuerteParaAdministradores::INTERRUPTOR))->toBeFalse()
        ->and(Activity::query()->where('log_name', 'interruptores')->count())->toBe(0)
        ->and(($this->corte)($admin))->toBeNull();
});

it('corta los sockets de la cuenta sellada con su propio origen, y un Reverb caído no revierte el encendido', function () {
    // El aviso en vivo a los teléfonos no es de este test y saldría contra el doble.
    Event::fake([InterruptorCambio::class]);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')->once()->with((string) $admin->id)
        ->andThrow(new ApiErrorException('Reverb no responde'));
    Broadcast::extend('reverb-doble-sellado', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-sellado', ['driver' => 'reverb-doble-sellado']);
    config()->set('broadcasting.default', 'reverb-doble-sellado');
    Broadcast::forgetDrivers();
    Log::spy();

    expect(($this->encender)($admin))->toBeTrue();

    expect(Feature::active(MetodoFuerteParaAdministradores::INTERRUPTOR))->toBeTrue()
        ->and(($this->corte)($admin))->toBeInt();

    Log::shouldHaveReceived('warning')
        ->withArgs(fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'conexiones en vivo')
            && ($contexto['origen'] ?? null) === CorteDeConexionesEnVivo::ORIGEN_METODO_FUERTE)
        ->once();
});
```

Qué está rojo antes de implementar y por qué (decirlo en `reporte.md` con la salida real): los que esperan un corte
(`toBeInt` recibe `null`), los tres de `assertGuest` (hoy el middleware redirige a `mfa.verify` pero la sesión sigue
autenticada), el del registro (falta `cuentas_selladas`), el de la consola, el de la reversión (no lanza) y el de
Reverb (no existe `ORIGEN_METODO_FUERTE`). **Candados que ya están verdes desde antes y tienen que seguir así:** «una
sesión que ingresa después…», «el administrador en plazo de gracia…», «apagar no sella», «ya estaba encendido», «otro
interruptor», «quien no es administrador» y «motivo inválido».

**Implementación mínima.**

1. `app/Support/CorteDeConexionesEnVivo.php`, junto a los otros orígenes (`:55-67`):
   `public const string ORIGEN_METODO_FUERTE = 'metodo-fuerte-encendido';` con su comentario de una línea («Se encendió
   «Método fuerte para administradores»: se sellan las sesiones de los administradores»). Nada más en esa clase.
2. Nuevo `app/Listeners/SellarSesionesAlExigirMetodoFuerte.php`, `final`, sin estado (Octane), con
   `CorteDeConexionesEnVivo` inyectado por constructor (es `scoped`: `AppServiceProvider.php:177`). `handle(InterruptorCambiado $evento): void`:
   - si `$evento->clave !== MetodoFuerteParaAdministradores::INTERRUPTOR` → `return`;
   - si `! $evento->valorNuevo || $evento->valorAnterior` → `return` (solo apagado→encendido);
   - `$instante = CerrarSesionesRevocadas::microsegundos(now())` una vez;
   - para cada cuenta de `User::role(Roles::ADMINISTRADOR)->get()` (consulta del servidor; nada sale del evento salvo
     la clave y los dos booleanos): PRIMERO `$this->corte->alConfirmar($cuenta, CorteDeConexionesEnVivo::ORIGEN_METODO_FUERTE)`
     (el origen del primer pedido es el que queda; si no, `User::updated` lo rotularía «cambio-de-roles») y DESPUÉS
     `$cuenta->forceFill([RescateDeCuenta::COLUMNA_DE_CORTE => max($instante, (int) CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta))])->save()`
     (el corte nunca retrocede). Contar las cuentas;
   - si `$evento->registro instanceof Spatie\Activitylog\Models\Activity`: sumar `cuentas_selladas` (entero) a sus
     `properties` y guardar, igual que `RevocarTerrenoSinSegundoFactor.php:59-62`. Solo el conteo.
   - **No** atrapar excepciones (si falla, el encendido se revierte: contrato del evento). **No** `ShouldQueue`. **No**
     leer `request()`, `session()` ni `auth()`. **No** llamar `MetodoFuerteParaAdministradores::alcanza()` (lee Pennant,
     que memoriza por proceso). **No** rotar contraseña ni `remember_token` (el `logout()` de `CerrarSesionesRevocadas`
     ya cicla el testigo). **No** registrarlo en `AppServiceProvider`: Laravel lo descubre por su `handle()`.
   - Docblock: qué cierra (punto 2 de M-1: sockets y sesión que no vuelve a pedir nada), que es higiene y la barrera es
     `ExigirMetodoFuerte`, por qué se sella la cuenta y no se borran sesiones (Redis no se recorre por cuenta), por qué
     es síncrono, y que el alcance son todas las cuentas de administrador incluida la de quien enciende.

**Regresión del área (obligatoria en esta tarea).** Si algún test existente se pone rojo porque crea una cuenta de
administrador ANTES de encender con `CambiadorDeInterruptores` y después navega con una sesión sin
`CerrarSesionesRevocadas::CLAVE_INGRESO`, es el comportamiento nuevo: el único ajuste permitido es darle a esa sesión un
ingreso posterior al encendido (o crear la cuenta después), sin tocar sus aserciones, y listarlo en `reporte.md`. Si el
doble de Reverb recibe una llamada que no es `terminateUserConnections`, el único ajuste permitido es en el doble
(aceptar `trigger`), nunca aflojar el `once()` ni el origen.

Verificación (desde la raíz del worktree), ANTES de implementar:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones 1 --rojo '~/bin/carga-segura seg-sesiones-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php'`

Después (todo verde, salida 0):

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones 1 '~/bin/carga-segura seg-sesiones-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/SegundoFactorDeTerreno/RevocacionAlEncenderTest.php tests/Feature/EnVivo/RegistroDelCorteEnVivoTest.php tests/Feature/CorteDeReverbAlRescatarTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php'`

Commit: `feat(mfa): encender el método fuerte sella las sesiones de los administradores (M-1, punto 2)`.

## Tarea 2 — El panel y la documentación lo dicen antes de encender

**Rojo primero.** Crear `tests/Feature/MetodoFuerte/AvisoDelSelladoAlEncenderTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Acceso\MetodoFuerteParaAdministradores;
use App\Support\Interruptores\InterruptoresAdministrables;

/*
 * Encender «Método fuerte para administradores» cierra sesiones, la de quien
 * enciende incluida: el modal lo avisa antes y el runbook lo deja escrito.
 */
it('el modal de encendido avisa que se cierran las sesiones, la propia incluida', function () {
    $interruptor = InterruptoresAdministrables::exigir(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect($interruptor->consecuenciaAlEncender)->toBeString()
        ->toContain('se cierran')
        ->toContain('incluida la tuya')
        // La confirmación de los dos administradores sigue siendo la casilla del modal.
        ->and($interruptor->avisoLegal)->toContain('al menos otro administrador');
});

it('el runbook de despliegue y el registro de cambios nombran el sellado', function () {
    expect((string) file_get_contents(base_path('docs/DESPLIEGUE.md')))->toContain('SellarSesionesAlExigirMetodoFuerte')
        ->and((string) file_get_contents(base_path('CHANGELOG.md')))->toContain('SelladoDeSesionesAlEncenderTest');
});
```

**Implementación.**

1. `app/Support/Interruptores/InterruptoresAdministrables.php`, entrada `metodo-fuerte-para-administradores` (`:56-62`):
   agregar `consecuenciaAlEncender: 'Al encender se cierran en el acto las sesiones web de todas las cuentas de administrador, incluida la tuya: cada una vuelve a ingresar, y quien ya tiene aplicación autenticadora o passkey lo hace con ella. El plazo de gracia de quien todavía no tiene ninguna no cambia.'`
   No cambiar `avisoLegal` (sigue siendo la casilla: `app/Filament/Pages/InterruptoresDelSistema.php:157-164`; la
   descripción del modal pasa a mostrar la consecuencia, `:141`).
2. `docs/DESPLIEGUE.md`:
   - en «Método fuerte para administradores», lista «Qué cambia, encendido» (`:973-982`), un punto nuevo al principio:
     al encender (panel o `php artisan feature`) se sellan las sesiones de TODAS las cuentas de administrador, la de
     quien enciende incluida (`App\Listeners\SellarSesionesAlExigirMetodoFuerte`): se cortan sus conexiones en vivo y
     cada sesión abierta se cierra en su siguiente petición; hay que volver a ingresar. El registro del cambio guarda
     cuántas cuentas (`cuentas_selladas`). Apagar no cierra nada;
   - en «Encender un interruptor de seguridad» (`:2844-2848`), sumar a la frase de lo que se pierde al encender por
     `config/features.php`: «ni sellar las sesiones de los administradores (`SellarSesionesAlExigirMetodoFuerte`)».
3. `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Corregido`, una línea:
   `- **Encender «Método fuerte para administradores» cierra las sesiones de los administradores (M-1, punto 2).** Hasta ahora una sesión abierta con el código por correo perdía el panel en su siguiente petición, pero seguía autenticada y conservaba el tiempo real ya suscrito. Ahora, al encender (panel o consola), se sella el corte de todas las cuentas de administrador —la de quien enciende incluida—, se cortan sus conexiones en vivo y cada una vuelve a ingresar. El registro del cambio dice cuántas cuentas. **Al desplegar:** nada (sin migraciones ni variables). Candado: tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php.`

Verificación, ANTES de implementar:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones 2 --rojo '~/bin/carga-segura seg-sesiones-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte/AvisoDelSelladoAlEncenderTest.php'`

Después:

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones 2 '~/bin/carga-segura seg-sesiones-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte/AvisoDelSelladoAlEncenderTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/Interruptores/GuardasDeEncendidoTest.php tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(mfa): el modal, el runbook y el changelog dicen que encender el método fuerte cierra sesiones`.

## Verificación final

Cada comando con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-sellar-sesiones final '<comando>'`,
todos con salida 0:

- `~/bin/carga-segura seg-sesiones-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-sellar-sesiones tests/Feature/MetodoFuerte tests/Feature/Interruptores tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/SegundoFactorDeTerreno/RevocacionAlEncenderTest.php tests/Feature/EnVivo/RegistroDelCorteEnVivoTest.php tests/Feature/CorteDeReverbAlRescatarTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/DocumentacionAlDiaTest.php`
- `~/bin/carga-segura seg-sesiones-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (solo la configuración del
  proyecto: nivel 8 de `phpstan.neon`, sin `@phpstan-ignore` nuevos ni cambios en la línea base)
- `~/bin/carga-segura seg-sesiones-pint -- ./vendor/bin/pint --test app/Listeners/SellarSesionesAlExigirMetodoFuerte.php app/Support/CorteDeConexionesEnVivo.php app/Support/Interruptores/InterruptoresAdministrables.php tests/Feature/MetodoFuerte/SelladoDeSesionesAlEncenderTest.php tests/Feature/MetodoFuerte/AvisoDelSelladoAlEncenderTest.php`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `git diff --exit-code ed21d6f8 -- phpunit.xml composer.json composer.lock app/Support/Interruptores/CambiadorDeInterruptores.php app/Console/Commands/FeatureCommand.php app/Events/Interruptores/InterruptorCambiado.php app/Http/Middleware/ExigirMetodoFuerte.php app/Models/User.php`

La suite completa la corre el CI del Xeon en la PR. `reporte.md` (autorizado, en la carpeta del plan): salida real del
rojo y del verde de cada tarea, tests existentes ajustados (si hubo) y por qué, y el constructor usado.

## Decisión pendiente

Los documentos piden «sellar `sesiones_validas_desde` de los admins al ENCENDER» pero no dicen dos cosas. El plan
construye el valor conservador (cerrar de más) y deja la alternativa escrita para que César decida; cambiarla después
es acotado (una condición en el listener, el texto del modal y dos tests).

1. **La sesión de quien enciende.** Por omisión **se cierra también** (queda avisado en el modal: «incluida la tuya»):
   sin excepciones no hay camino que revisar, y si el atacante está dentro de la cuenta de quien enciende, también cae.
   Costo: el administrador que encendió vuelve a ingresar en su siguiente clic. Alternativa: conservar SOLO la sesión
   actual de quien enciende si está verificada con método fuerte (re-fechar su `auth.ingreso_en` tras el commit); más
   cómoda, pero mete estado de sesión en un listener que hoy no lee nada de la petición.
2. **Qué cuentas.** Por omisión **todas las de rol administrador**, tengan o no método fuerte (es lo literal del
   hallazgo). A quien está en plazo de gracia no le quita nada: vuelve a entrar con correo. Alternativa: solo las que
   ya tienen aplicación autenticadora o passkey (las únicas a las que la regla nueva les cambia algo).

## Fuera de alcance

- Otros interruptores (`exigir-telefono-identificado`, `ingreso-con-huella`, `geocerca-de-terreno`,
  `cierre-por-inactividad`): su texto de producto dice que las sesiones abiertas no se cierran; no se cambia.
- Sellar al APAGAR. Tokens de la app de terreno de los administradores y llaves de huella (el hallazgo es de sesiones
  web; terreno tiene su propio listener).
- Borrar filas de `sessions` cuando el driver es `database` (producción es Redis; el sello vale con cualquier driver).
- Avisar por correo a los administradores, dispositivos de confianza, rotar contraseñas o `remember_token`.
- Cambiar `ExigirMetodoFuerte`, `PoliticaDeMetodos`, laravel-muni-mfa, `CambiadorDeInterruptores`, `FeatureCommand`,
  el evento, `User::updated`, migraciones o variables de entorno.
- Los otros pendientes del ítem 21 (filtro por sector, `exports`, fecha/hora por defecto, «lo del turno y hoy»).
- Push, PR, merge, despliegue.

## Crítica del plan

- **Zona sensible (sesiones y segundo factor): necesita segunda casa.** Una aprobación de la primera revisión queda
  provisional y la confirma otra casa distinta (en muni no hay Copilot: Antigravity → Codex → Claude; Codex y Copilot no
  se confirman entre sí). Sellar con crítica de plan activada (no `ARQ_CRITICA_PLAN=0`).
- **Lo que no pude ejecutar al planificar:** el worktree no tiene `vendor/`, así que los tests de arriba están escritos
  contra el código leído (develop `ed21d6f8`, laravel-muni-mfa v1.26.3) y NO corridos. Puntos donde el rojo/verde real
  puede diferir y qué hacer: (a) el doble de Reverb con `Event::fake([InterruptorCambio::class])` — si otra emisión en
  vivo toca el doble, ajustar solo el doble; (b) `/admin` devuelve 200 con sesión posterior al corte — mismo supuesto
  que `InscripcionObligadaTest.php:170-175`; (c) `User::saving` como forma de hacer fallar el sellado; (d) el comando
  de `composer install` del prerrequisito (plataforma PHP del host).
- **Regresión esperable:** tests del área que creen administradores antes de encender por `CambiadorDeInterruptores` y
  luego naveguen sin instante de ingreso. Revisé `InscripcionObligadaTest`, `PoliticaDeMetodosTest` y
  `AvisoDeGraciaEnElPanelTest`: crean las cuentas después de encender, así que no deberían romperse; la regla de ajuste
  está en la Tarea 1.
- **Efecto operativo que hay que comunicar:** encender desde el panel le cierra la sesión a quien enciende. Está en el
  modal, en `DESPLIEGUE.md` y en la decisión pendiente 1; si César prefiere la alternativa, es un cambio chico antes de
  publicar.
- **Lo que el sello no hace:** no reemplaza al middleware (ventana entre sello y commit; encendido por
  `config/features.php` sin evento). El revisor no debería aceptar que se debilite `ExigirMetodoFuerte` «porque ya se
  sella».
- **Costo:** un `UPDATE` por administrador dentro de la transacción del cambio y un corte de Reverb por cuenta tras el
  commit (best effort, con cortacircuito existente). Con un puñado de administradores es despreciable.

PLAN_LISTO
