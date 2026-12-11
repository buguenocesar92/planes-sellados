## Tarea 5: quitar el rol patrullero revoca siempre sus tokens, y los roles cambian junto con el sello del corte o no cambian

Cierra B-1, B-2 y el hueco de test de la auditoría (Diagnóstico, sección D).

**Archivos:**

- Nuevo: `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`
- Reemplazar (archivo completo): `app/Support/CorteDeAccesoPorCambioDeRoles.php`
- Modificar: `app/Filament/Resources/UserResource/Pages/EditUser.php`
- Modificar: `app/Filament/Resources/UserResource.php`
- Modificar (documentación): `CHANGELOG.md`

**Contrato:**

- `CorteDeAccesoPorCambioDeRoles::alCambiarRoles(User $cuenta, array $antes, array $despues, ?string $motivo = null): array` devuelve `array{cambiaron: bool, tokens_revocados: int, revocacion_con_error: bool}` (antes devolvía `bool`). Sin cambio de roles no hace nada y devuelve `cambiaron = false`.
- Con cambio, dentro de UNA transacción propia (`DB::transaction`, anidable): sella el corte, revoca los tokens de terreno si la cuenta perdió el rol patrullero y deja la traza `activity('seguridad')` «Sesiones cerradas por cambio de roles», que gana la propiedad `revocacion_con_error`. Las conexiones en vivo (Reverb) se cortan con `DB::afterCommit()`: después de confirmar, nunca antes.
- La revocación falla si el comando devuelve un código distinto de 0 o si queda algún token de terreno. Un fallo NO revierte el cambio de roles: se registra con `Log::error` (id de la cuenta, código y tokens restantes; nunca un correo), queda en la traza y se devuelve en `revocacion_con_error`.
- `cortar()` deja de ser público: el único camino para sellar es `alCambiarRoles()`.
- `EditUser` declara `protected ?bool $hasDatabaseTransactions = true;`. Es la API de Filament 5.11.3 para envolver el guardado: la propiedad vive en `vendor/filament/filament/src/Pages/Concerns/CanUseDatabaseTransactions.php:12` (la lee `hasDatabaseTransactions()`, `:15-18`), el trait lo usa `EditRecord` (`vendor/filament/filament/src/Resources/Pages/EditRecord.php:48`) y `EditRecord::save()` abre la transacción en `:176`, sincroniza las relaciones dentro de `getState()` (`:180`), llama a `afterSave` en `:190`, revierte ante cualquier excepción en `:200` y confirma en `:205`. El panel no la activa globalmente (`AdminPanelProvider` no llama a `->databaseTransactions()`): se activa sólo en esta página.
- `EditUser::afterSave()` avisa con una notificación de error persistente si `revocacion_con_error` es verdadero.
- `UserResource::revocarAccesoDeTerreno()`: con «quitar rol» marcado, quita el rol y llama a `alCambiarRoles()` dentro de una transacción, con el motivo que escribió quien actúa; los tokens se revocan SIEMPRE, esté o no marcada la otra casilla, y el comando corre una sola vez. Sin «quitar rol», la casilla de tokens sigue como estaba. La traza `activity('terreno')` y las notificaciones de la acción no cambian.
- Ningún test existente cambia. Deben seguir en verde `tests/Feature/CambioDeRolesCierraLaSesionTest.php` y `tests/Feature/RevocarDesdeElPanelTest.php` (en especial «si el comando falla…», que exige UNA sola llamada al comando con las dos casillas marcadas).

**Paso 1 — el test, completo (crear `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Laravel\Sanctum\PersonalAccessToken;
use Livewire\Livewire;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\RescateDeCuenta;
use Pusher\Pusher;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * Auditoría de la rama de roles (2026-11-17), hallazgos B-1 y B-2 y el hueco
 * de test que señaló.
 *
 * B-1: «Revocar acceso de terreno» con sólo «quitar el rol» marcado dejaba los
 * tokens de la app en la base. Sin el rol no servían, pero revivían si a la
 * cuenta se le devolvía el rol dentro de la vigencia del token. Ahora quitar
 * el rol patrullero revoca SIEMPRE sus tokens, por la edición de usuarios y
 * por esa acción: las dos pasan por `CorteDeAccesoPorCambioDeRoles`.
 *
 * B-2: el cambio de roles se confirmaba antes de sellar el corte de sesiones;
 * si el sello fallaba quedaban roles cambiados sin corte. Ahora van en una
 * transacción (la de Filament en `EditUser`, una propia en la acción) y las
 * conexiones en vivo se cortan después de confirmar. Un fallo al revocar los
 * tokens ya no pasa en silencio: se registra, queda en la traza y se avisa.
 *
 * El Bearer se presenta de verdad a `/api/patrullero/turno`: ningún test lo
 * hacía tras un cambio de roles.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    config()->set('broadcasting.default', 'null');

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->patrullero = User::factory()->create(['email' => 'rosa.patrullera@seguridad.test']);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();

    // Guardar la edición de una cuenta, como lo hace el formulario de Usuarios.
    $this->guardarRoles = function (User $quien, User $cuenta, array $roles, ?string $nombre = null) {
        return Livewire::actingAs($quien)
            ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
            ->fillForm([
                'name' => $nombre ?? $cuenta->name,
                'email' => $cuenta->email,
                'roles' => array_map($this->idDeRol, $roles),
            ])
            ->call('save')
            ->assertHasNoFormErrors();
    };

    // La acción «Revocar acceso de terreno», como la manda el diálogo.
    $this->revocarEnElPanel = function (User $cuenta, array $acciones) {
        return Livewire::actingAs($this->supervisor)
            ->test(ListUsers::class)
            ->callTableAction('revocarTerreno', $cuenta, ['motivo' => 'baja del funcionario', 'acciones' => $acciones])
            ->assertHasNoTableActionErrors();
    };

    /*
     * Una petición de la app con su Bearer. En producción cada petición
     * resuelve el guard de cero; en Pest el contenedor sobrevive y el guard se
     * queda con el usuario que ya cargó (o con la sesión de quien actuó en el
     * panel): sin `forgetGuards()` se mediría la caché del proceso (mismo
     * motivo que en QuitarElRolCierraLaAppDeTerrenoTest).
     */
    $this->conElBearer = function (string $credencial) {
        app('auth')->forgetGuards();

        return $this->getJson('/api/patrullero/turno', ['Authorization' => "Bearer {$credencial}"]);
    };

    // Hace fallar la escritura del sello del corte, y sólo esa escritura.
    $this->queElSelloFalle = function (): void {
        User::saving(function (User $usuario): void {
            if ($usuario->isDirty(RescateDeCuenta::COLUMNA_DE_CORTE)) {
                throw new RuntimeException('No se pudo sellar el corte (fallo simulado).');
            }
        });
    };
});

function trazaDelCambioDeRoles(): Activity
{
    return Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->sole();
}

/*
 * B-1 — la acción «Revocar acceso de terreno».
 */
it('con sólo «quitar el rol» marcado se revocan sus tokens: devolverle el rol no revive el Bearer viejo', function () {
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->conElBearer)($credencial)->assertOk();

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol'])
        ->assertNotified('Acceso de terreno revocado');

    expect($this->patrullero->fresh()->hasRole(Roles::PATRULLERO))->toBeFalse()
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and(PersonalAccessToken::findToken($credencial))->toBeNull();

    // Se le devuelve el rol dentro de la vigencia que tenía el token.
    $this->patrullero->fresh()->assignRole(Roles::PATRULLERO);

    ($this->conElBearer)($credencial)->assertUnauthorized();
});

it('con sólo «quitar el rol» no toca los tokens de otro patrullero ni los que no son de terreno', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);
    $integracion = $this->patrullero->createToken('integracion', ['*']);

    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);
    $ajeno = $otro->createToken('app-terreno', ['terreno']);

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    expect(PersonalAccessToken::query()->pluck('id')->all())
        ->toEqualCanonicalizing([$integracion->accessToken->id, $ajeno->accessToken->id]);
});

it('la acción deja las dos trazas: la de terreno y la del cambio de roles, con el corte sellado', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    $deRoles = trazaDelCambioDeRoles();
    $deTerreno = Activity::query()->where('log_name', 'terreno')->sole();

    expect($deRoles->log_name)->toBe('seguridad')
        ->and($deRoles->causer_id)->toBe($this->supervisor->id)
        ->and($deRoles->subject_id)->toBe($this->patrullero->id)
        ->and($deRoles->properties['roles_antes'])->toBe([Roles::PATRULLERO])
        ->and($deRoles->properties['roles_despues'])->toBe([])
        ->and($deRoles->properties['tokens_de_terreno_revocados'])->toBe(1)
        ->and($deRoles->properties['revocacion_con_error'])->toBeFalse()
        ->and((string) json_encode($deRoles->properties))->not->toContain('@')
        ->and($deTerreno->properties->get('tokens_revocados'))->toBe(1)
        ->and($deTerreno->properties->get('rol_quitado'))->toBeTrue()
        ->and($deTerreno->properties->get('revocacion_con_error'))->toBeFalse()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->patrullero->fresh()))->toBeInt();
});

it('a un híbrido heredado (patrullero y operador) también se le revocan los tokens al quitarle el rol', function () {
    $this->patrullero->assignRole(Roles::OPERADOR);
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and(PersonalAccessToken::findToken($credencial))->toBeNull()
        ->and(trazaDelCambioDeRoles()->properties['roles_despues'])->toBe([Roles::OPERADOR]);
});

/*
 * El hueco de test — la edición de usuarios, con el Bearer presentado a la API.
 */
it('tras quitar el rol por la edición de usuarios el Bearer viejo recibe 401, también si se le devuelve el rol', function () {
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->conElBearer)($credencial)->assertOk();

    ($this->guardarRoles)($this->admin, $this->patrullero, [Roles::OPERADOR])
        ->assertNotNotified('No se pudieron cerrar sus sesiones de la app de terreno');

    ($this->conElBearer)($credencial)->assertUnauthorized();

    ($this->guardarRoles)($this->admin, $this->patrullero->fresh(), [Roles::PATRULLERO]);

    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO]);

    ($this->conElBearer)($credencial)->assertUnauthorized();
});

/*
 * B-2 — roles y sello cambian juntos o no cambian.
 */
it('la edición de usuarios guarda dentro de una transacción', function () {
    $pagina = Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $this->patrullero->getRouteKey()])
        ->instance();

    expect($pagina->hasDatabaseTransactions())->toBeTrue();
});

it('si el sello del corte falla al guardar, ni los roles ni el resto de la edición cambian', function () {
    $cuenta = User::factory()->create(['name' => 'Nombre de antes']);
    $cuenta->assignRole(Roles::OPERADOR);

    ($this->queElSelloFalle)();

    expect(fn () => ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA], 'Nombre de ahora'))
        ->toThrow(RuntimeException::class, 'No se pudo sellar el corte (fallo simulado).');

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and($cuenta->fresh()->name)->toBe('Nombre de antes')
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta->fresh()))->toBeNull()
        ->and(Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->exists())->toBeFalse();
});

it('si el sello falla en «Revocar acceso de terreno», el rol no se quita y los tokens no se tocan', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    ($this->queElSelloFalle)();
    $this->actingAs($this->supervisor);

    expect(fn () => UserResource::revocarAccesoDeTerreno($this->patrullero, [
        'motivo' => 'baja del funcionario',
        'revocar_tokens' => false,
        'quitar_rol' => true,
    ]))->toThrow(RuntimeException::class, 'No se pudo sellar el corte (fallo simulado).');

    expect($this->patrullero->fresh()->hasRole(Roles::PATRULLERO))->toBeTrue()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and(Activity::query()->where('log_name', 'terreno')->count())->toBe(0)
        ->and(Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->exists())->toBeFalse();
});

it('las conexiones en vivo se cortan después de confirmar el cambio, con los roles nuevos ya guardados', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);
    $visto = [];

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')
        ->once()
        ->with((string) $cuenta->id)
        ->andReturnUsing(function () use ($cuenta, &$visto): object {
            // Nivel 1 = sólo la transacción que envuelve al test: la del
            // guardado ya se confirmó.
            $visto = [
                'nivel' => DB::transactionLevel(),
                'roles' => $cuenta->fresh()->getRoleNames()->all(),
            ];

            return (object) [];
        });
    Broadcast::extend('reverb-doble-del-corte', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-del-corte', ['driver' => 'reverb-doble-del-corte']);
    config()->set('broadcasting.default', 'reverb-doble-del-corte');
    Broadcast::forgetDrivers();

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);

    expect($visto)->toBe(['nivel' => 1, 'roles' => [Roles::JEFATURA]]);
});

it('si la revocación de tokens falla al guardar, el administrador recibe un aviso de error y queda en la traza y en el registro', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    Log::spy();
    Artisan::shouldReceive('call')->once()->andReturn(1);
    Artisan::shouldReceive('output')->andReturn("No se revocó nada: «{$this->patrullero->email}»");

    ($this->guardarRoles)($this->admin, $this->patrullero, [Roles::OPERADOR])
        ->assertNotified('No se pudieron cerrar sus sesiones de la app de terreno');

    $traza = trazaDelCambioDeRoles();

    // El fallo no revierte el cambio de roles: el rol se quitó y el corte quedó sellado.
    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->patrullero->fresh()))->toBeInt()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and($traza->properties['revocacion_con_error'])->toBeTrue()
        ->and($traza->properties['tokens_de_terreno_revocados'])->toBe(0)
        ->and((string) json_encode($traza->properties))->not->toContain('@');

    $cuentaId = $this->patrullero->id;
    Log::shouldHaveReceived('error')->withArgs(function (string $mensaje, array $contexto = []) use ($cuentaId): bool {
        return $mensaje === 'Cambio de roles: no se pudieron revocar los tokens de terreno de la cuenta'
            && ($contexto['cuenta_id'] ?? null) === $cuentaId
            && ($contexto['codigo'] ?? null) === 1
            && ($contexto['tokens_restantes'] ?? null) === 1
            && ! str_contains((string) json_encode($contexto), '@');
    })->once();
});
```

**Paso 2 — rojo (antes de tocar el servicio, la página y el recurso):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php'
```

Esperado: fallan los casos de B-1 (los tokens siguen en la base y el Bearer viejo responde 200), «guarda dentro de una transacción», los dos del sello (los roles cambian igual) y el de la revocación fallida (no hay aviso ni `revocacion_con_error`). Ya pasan el del hueco de test (el Bearer por la edición de usuarios) y el de las conexiones en vivo: quedan como candado. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — reemplazar `app/Support/CorteDeAccesoPorCambioDeRoles.php` entero por:**

```php
<?php

declare(strict_types=1);

namespace App\Support;

use App\Models\User;
use App\Support\Terreno\HabilidadDeToken;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Laravel\Sanctum\PersonalAccessToken;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\RescateDeCuenta;

/**
 * Lo que le pasa al acceso de una cuenta cuando le cambian los roles.
 *
 * Una sesión abierta no se entera de que su cuenta perdió (o ganó) un rol: el
 * navegador sigue con las pantallas que ya cargó y la sala sigue recibiendo por
 * su WebSocket. Por eso un cambio de roles:
 *
 * - sella el corte de la cuenta (`users.sesiones_validas_desde`, en
 *   microsegundos): es el MISMO mecanismo del rescate del segundo factor, y lo
 *   aplica `CerrarSesionesRevocadas` de laravel-muni-mfa en la siguiente
 *   petición de cada sesión, con cualquier driver de sesión. A diferencia del
 *   rescate (`RescateDeCuenta::cortar()`), acá NO se rota la contraseña: la
 *   persona no perdió su credencial, sólo cambió lo que puede hacer con ella;
 * - si perdió el rol patrullero, revoca SIEMPRE sus tokens de la app de terreno
 *   con el comando de siempre (`terreno:revocar-tokens`), no con una copia de
 *   su lógica. El corte de sesiones no alcanza a un token: sin esto, un token
 *   sin revocar revive si a la cuenta se le devuelve el rol;
 * - le pide a Reverb cerrar sus WebSockets (`CorteDeConexionesEnVivo`), después
 *   de confirmar la transacción.
 *
 * Es el ÚNICO camino para sellar el corte por roles: lo usan la edición de
 * usuarios (`EditUser`) y la acción «Revocar acceso de terreno»
 * (`UserResource::revocarAccesoDeTerreno()`).
 *
 * El sello, la revocación y la traza van en una transacción propia, que se
 * anida en la de quien llama: `EditUser` guarda los roles en la transacción de
 * Filament y la acción abre la suya, así que los roles y el sello cambian
 * juntos o no cambian.
 *
 * La traza va a `activity('seguridad')` con los NOMBRES de los roles, cuántos
 * tokens se revocaron y si la revocación falló: nunca un correo, un token ni el
 * nombre de un dispositivo (Ley 21.719).
 */
final class CorteDeAccesoPorCambioDeRoles
{
    public const DESCRIPCION_DE_LA_TRAZA = 'Sesiones cerradas por cambio de roles';

    /** Lo que ve quien guardó cuando los tokens de terreno no se pudieron revocar. */
    public const AVISO_DE_REVOCACION_FALLIDA = 'No se pudieron cerrar sus sesiones de la app de terreno';

    public const DETALLE_DE_REVOCACION_FALLIDA = 'El cambio de roles se guardó y sus sesiones web quedaron cerradas, pero puede que alguna sesión de la app de terreno siga abierta. Sin el rol Patrullero esas sesiones no sirven: no le devuelvas el rol hasta revocarlas (terreno:revocar-tokens). Revisa el log del sistema.';

    /** Sin correos ni datos de personas: viaja al log del comando. */
    private const MOTIVO_POR_OMISION = 'rol patrullero retirado en la gestion de usuarios';

    private const REGISTRO_DE_REVOCACION_FALLIDA = 'Cambio de roles: no se pudieron revocar los tokens de terreno de la cuenta';

    public function __construct(private readonly CorteDeConexionesEnVivo $conexionesEnVivo) {}

    /**
     * Compara los roles de antes y de después; si cambiaron, corta el acceso.
     *
     * Un fallo al revocar los tokens NO revierte el cambio de roles (la cuenta
     * ya no debe tener ese rol): se registra, queda en la traza y se devuelve
     * en `revocacion_con_error` para que quien llama lo avise.
     *
     * @param  array<int, string>  $antes  nombres de rol antes de guardar
     * @param  array<int, string>  $despues  nombres de rol después de guardar
     * @param  string|null  $motivo  para el log del comando de revocación; sin correos
     * @return array{cambiaron: bool, tokens_revocados: int, revocacion_con_error: bool}
     */
    public function alCambiarRoles(User $cuenta, array $antes, array $despues, ?string $motivo = null): array
    {
        $antes = array_values(array_unique($antes));
        $despues = array_values(array_unique($despues));
        sort($antes);
        sort($despues);

        if ($antes === $despues) {
            return ['cambiaron' => false, 'tokens_revocados' => 0, 'revocacion_con_error' => false];
        }

        $perdioPatrullero = in_array(Roles::PATRULLERO, $antes, true) && ! in_array(Roles::PATRULLERO, $despues, true);

        return DB::transaction(function () use ($cuenta, $antes, $despues, $perdioPatrullero, $motivo): array {
            $this->sellar($cuenta);

            $revocacion = $perdioPatrullero
                ? $this->revocarTokensDeTerreno($cuenta, $motivo ?? self::MOTIVO_POR_OMISION)
                : ['revocados' => 0, 'con_error' => false];

            activity('seguridad')
                ->causedBy(auth()->user())
                ->performedOn($cuenta)
                ->withProperties([
                    'roles_antes' => $antes,
                    'roles_despues' => $despues,
                    'tokens_de_terreno_revocados' => $revocacion['revocados'],
                    'revocacion_con_error' => $revocacion['con_error'],
                ])
                ->log(self::DESCRIPCION_DE_LA_TRAZA);

            return [
                'cambiaron' => true,
                'tokens_revocados' => $revocacion['revocados'],
                'revocacion_con_error' => $revocacion['con_error'],
            ];
        });
    }

    /**
     * Sella el corte de sesiones de la cuenta y deja pedido el cierre de sus
     * WebSockets para DESPUÉS de confirmar la transacción: un socket cortado
     * antes se reconectaría con la sesión todavía válida, y si la transacción
     * se revierte no hay nada que cortar. Sin transacción abierta,
     * `DB::afterCommit()` lo ejecuta en el acto.
     *
     * `forceFill`: la columna no es asignable en masa a propósito. El instante
     * sale de `CerrarSesionesRevocadas::microsegundos()`, que es quien después
     * lo compara.
     */
    private function sellar(User $cuenta): void
    {
        $cuenta->forceFill([
            RescateDeCuenta::COLUMNA_DE_CORTE => CerrarSesionesRevocadas::microsegundos(now()),
        ])->save();

        DB::afterCommit(function () use ($cuenta): void {
            $this->conexionesEnVivo->cortar($cuenta);
        });
    }

    /**
     * @return array{revocados: int, con_error: bool}
     */
    private function revocarTokensDeTerreno(User $cuenta, string $motivo): array
    {
        $vigentes = $this->tokensDeTerreno($cuenta);

        // Sin tokens el comando FALLA a propósito (un alcance acotado que no
        // empareja nada falla). Acá no es un error: no tenía la app abierta.
        if ($vigentes === 0) {
            return ['revocados' => 0, 'con_error' => false];
        }

        $codigo = Artisan::call('terreno:revocar-tokens', [
            '--patrullero' => $cuenta->email,
            '--motivo' => $motivo,
            '--por' => 'panel-usuario-'.(auth()->id() ?? 'sin-sesion'),
            '--forzar' => true,
        ]);

        $restantes = $this->tokensDeTerreno($cuenta);
        $conError = $codigo !== 0 || $restantes > 0;

        if ($conError) {
            // Sin la salida del comando ni el correo: esa salida puede traer el
            // correo del patrullero. Con el id alcanza para encontrar la cuenta.
            Log::error(self::REGISTRO_DE_REVOCACION_FALLIDA, [
                'cuenta_id' => $cuenta->id,
                'codigo' => $codigo,
                'tokens_restantes' => $restantes,
            ]);
        }

        return ['revocados' => $vigentes - $restantes, 'con_error' => $conError];
    }

    private function tokensDeTerreno(User $cuenta): int
    {
        return $cuenta->tokens()->get()
            ->filter(static fn (PersonalAccessToken $token): bool => HabilidadDeToken::esDeTerreno($token))
            ->count();
    }
}
```

**Paso 4 — `app/Filament/Resources/UserResource/Pages/EditUser.php`.** Tres cambios; nada más del archivo se toca.

4.1 — Un `use` nuevo, después de `use Filament\Actions\DeleteAction;`:

```php
use Filament\Notifications\Notification;
```

4.2 — La transacción. Insertar justo DESPUÉS de la línea `    private ?array $rolesAntesDeGuardar = null;`:

```php

    /**
     * Guardar va en UNA transacción (API de Filament:
     * `CanUseDatabaseTransactions`, que `EditRecord::save()` abre antes de
     * validar y confirma después de `afterSave()`): los roles se sincronizan
     * dentro de ella y el sello del corte se escribe en `afterSave()`, así que
     * cambian juntos o no cambian. Si algo lanza, Filament revierte todo. El
     * panel no activa las transacciones globalmente: se activan sólo acá.
     */
    protected ?bool $hasDatabaseTransactions = true;
```

4.3 — Reemplazar el método `afterSave()` completo, con su docblock (desde la línea `    /**` que precede a `     * Si los roles cambiaron, se cierran las sesiones de la cuenta editada` hasta la llave que cierra el método), por:

```php
    /**
     * Si los roles cambiaron, se cierran las sesiones de la cuenta editada
     * (`CorteDeAccesoPorCambioDeRoles`), dentro de la transacción del guardado:
     * si el sello falla, los roles tampoco cambian. Si la cuenta es la de quien
     * guarda, la respuesta lo manda al ingreso: su sesión ya quedó antes del
     * corte y `CerrarSesionesRevocadas` la cierra en esa misma petición
     * siguiente.
     *
     * Si al quitar el rol patrullero no se pudieron revocar sus tokens de
     * terreno, el cambio se guarda igual y se avisa con un error que no se
     * cierra solo: no pasa en silencio.
     */
    protected function afterSave(): void
    {
        $cuenta = $this->getRecord();

        if (! $cuenta instanceof User || $this->rolesAntesDeGuardar === null) {
            return;
        }

        $corte = app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
            $cuenta,
            $this->rolesAntesDeGuardar,
            $cuenta->roles()->pluck('name')->all(),
        );

        if ($corte['revocacion_con_error']) {
            Notification::make()
                ->title(CorteDeAccesoPorCambioDeRoles::AVISO_DE_REVOCACION_FALLIDA)
                ->body(CorteDeAccesoPorCambioDeRoles::DETALLE_DE_REVOCACION_FALLIDA)
                ->danger()
                ->persistent()
                ->send();
        }

        if ($corte['cambiaron'] && $cuenta->is(auth()->user())) {
            $this->redirect(route('ingresar'));
        }
    }
```

**Paso 5 — `app/Filament/Resources/UserResource.php`.** Dos cambios, los dos en lo que rodea a `revocarAccesoDeTerreno()`; la acción (`accionRevocarTerreno()`), sus textos y sus notificaciones no se tocan.

5.1 — Un `use` nuevo, después de `use Illuminate\Support\Facades\Artisan;`:

```php
use Illuminate\Support\Facades\DB;
```

5.2 — Dentro de `revocarAccesoDeTerreno()`, reemplazar el tramo que va desde la línea `        if ($revocarTokens) {` hasta la llave que cierra `if ($quitarRol) { … }` (inclusive; es todo lo que hay entre `        $error = false;` y `        activity('terreno')`) por:

```php
        if ($quitarRol) {
            // Quitar el rol es un cambio de roles y pasa por el MISMO servicio
            // que la edición de usuarios: sella el corte, cierra sus WebSockets
            // y revoca SIEMPRE sus tokens de terreno, esté o no marcada la otra
            // casilla. Un token sin revocar no sirve sin el rol, pero revive si
            // se le devuelve dentro de su vigencia. El rol y el sello van en una
            // transacción: si el sello falla, el rol no se quita.
            $antes = $record->roles()->pluck('name')->all();

            $corte = DB::transaction(function () use ($record, $antes, $motivo): array {
                $record->removeRole(Roles::PATRULLERO);

                return app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
                    $record,
                    $antes,
                    $record->roles()->pluck('name')->all(),
                    $motivo,
                );
            });

            $tokensRevocados = $corte['tokens_revocados'];
            $error = $corte['revocacion_con_error'];
        } elseif ($revocarTokens) {
            $vigentes = self::tokensDeTerrenoDe($record);

            // Sin tokens el comando FALLA a propósito («un alcance acotado que
            // no empareja nada falla»). Acá no es un error del operador: el
            // patrullero no tenía la app abierta.
            if ($vigentes > 0) {
                $codigo = Artisan::call('terreno:revocar-tokens', [
                    '--patrullero' => $record->email,
                    '--motivo' => $motivo,
                    '--por' => 'panel-usuario-'.auth()->id(),
                    '--forzar' => true,
                ]);

                $tokensRevocados = $vigentes - self::tokensDeTerrenoDe($record);

                $error = $codigo !== 0;
            }
        }
```

Las líneas `$tokensRevocados = 0;` y `$error = false;` de antes y el bloque `activity('terreno')…` de después quedan como están.

**Paso 6 — documentación.** En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`: reemplazar el punto completo que empieza con `- **Cambiar los roles de una cuenta cierra sus sesiones.**` por:

```markdown
- **Cambiar los roles de una cuenta cierra sus sesiones.** Al guardar un cambio de roles en Usuarios, la cuenta editada queda con su corte de sesiones sellado (el mismo mecanismo del rescate del segundo factor, sin rotar la contraseña), se cierran sus conexiones en vivo y, si perdió el rol Patrullero, se revocan sus sesiones de la app de terreno. Los roles y el corte se guardan juntos: si el corte no se puede sellar, los roles tampoco cambian. Quitar el rol Patrullero revoca siempre esas sesiones, también desde «Revocar acceso de terreno» con sólo «Quitar el rol» marcado: devolverle el rol más tarde no revive un teléfono viejo. Si la revocación falla, el cambio se guarda, se avisa con un error en pantalla y queda en el registro de actividad. Quien se cambia sus propios roles sale al ingreso. Cambiar los PERMISOS de un rol en la pantalla de Roles no cierra sesiones. Candados: `tests/Feature/CambioDeRolesCierraLaSesionTest.php`, `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`.
```

**Paso 7 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 'test -z "$(grep -rnF -e "->cortar(" app/Filament)"'
```

Esperado: los cuatro con `exit=0` (10 declaraciones en el archivo nuevo). El último comprueba que el panel ya no sella por fuera de `alCambiarRoles()`.

**Paso 8 — commit:**

```bash
git add -- tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php
git commit --only -- tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource/Pages/EditUser.php app/Filament/Resources/UserResource.php CHANGELOG.md -m "fix(usuarios): quitar el rol patrullero revoca siempre sus tokens y el corte se sella junto con los roles"
```

**Aceptación:**

- «Revocar acceso de terreno» con sólo «quitar el rol» borra los tokens de terreno de esa cuenta; devuelto el rol, el Bearer viejo responde 401 en `/api/patrullero/turno`.
- Lo mismo por la edición de usuarios, con el Bearer presentado a la API.
- Si el sello del corte lanza, los roles (y el resto de la edición) quedan como estaban, por la edición y por la acción.
- Las conexiones en vivo se cortan después de confirmar.
- Si la revocación devuelve un código distinto de 0, hay notificación de error, `revocacion_con_error = true` en la traza y una línea de error en el registro, sin correos.
- Los tests existentes del cambio de roles y de la revocación siguen en verde sin editarse.

## Tarea 6: los datos de demo respetan el rol excluyente, y el comentario del destino tras ingresar dice lo que pasa

Cierra B-3 y B-5 de la auditoría (Diagnóstico, sección D).

**Archivos:**

- Nuevo: `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`
- Modificar: `app/Support/Demo/DatosDeDemo.php`
- Modificar (sólo un comentario): `app/Support/DestinoTrasIngresar.php`
- Modificar (documentación): `CHANGELOG.md`

**Contrato:**

- `DatosDeDemo::usuario()`: si la cuenta ya existe y sumarle `$rol` daría una combinación que `Roles::combinacionPermitida()` rechaza, lanza `App\Support\Demo\DemoAtascada` y no toca sus roles. El mensaje nombra los roles y no lleva el correo. Una cuenta nueva, una que ya tiene ese rol y una combinación permitida (operador + supervisor) siguen como hoy.
- `DemoAtascada` ya la atrapa `DemostracionController` (`app/Http/Controllers/Consola/DemostracionController.php:116`) y la muestra a quien presenta.
- `ProvisionEnvironment` y `RolesSeeder` no se tocan: usan `syncRoles()` con un solo rol y no pueden producir la combinación (Diagnóstico, D).
- En `DestinoTrasIngresar` cambia sólo el comentario; ni una línea de código.

**Paso 1 — el test, completo (crear `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Demo\DatosDeDemo;
use App\Support\Demo\DemoAtascada;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * Auditoría de la rama de roles (2026-11-17), hallazgo B-3.
 *
 * El rol patrullero no se combina con ningún otro (`Roles::combinacionPermitida()`,
 * PatrulleroEsRolExcluyenteTest). El formulario de usuarios ya lo impide, pero
 * `DatosDeDemo::usuario()` le sumaba el rol pedido a una cuenta que ya existía
 * sin mirar los que tenía: una cuenta de demo que alguien dejó como operador
 * terminaba de operador Y patrullero. Ahora falla con un mensaje claro en vez
 * de combinar.
 */
beforeEach(fn () => $this->seed(RolesSeeder::class));

it('no le suma patrullero a una cuenta que ya es operador', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    expect(fn () => app(DatosDeDemo::class)->usuario('demo+1@seguridad.test', 'Patrullero de prueba 1', Roles::PATRULLERO))
        ->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('tampoco por el atajo del patrullero de demo', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    expect(fn () => app(DatosDeDemo::class)->patrullero(1))->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('no le suma otro rol a una cuenta que ya es patrullero', function (string $otro) {
    $cuenta = User::factory()->create(['email' => DatosDeDemo::CORREO_CENTRAL]);
    $cuenta->assignRole(Roles::PATRULLERO);

    expect(fn () => app(DatosDeDemo::class)->usuario(DatosDeDemo::CORREO_CENTRAL, 'Central de prueba', $otro))
        ->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO]);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::ADMINISTRADOR]);

it('el mensaje dice qué roles chocan y no lleva el correo de la cuenta', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    try {
        app(DatosDeDemo::class)->patrullero(1);
        $mensaje = null;
    } catch (DemoAtascada $error) {
        $mensaje = $error->getMessage();
    }

    expect($mensaje)->toBe('La cuenta de demo ya existe con el rol operador y no se le puede sumar patrullero: el rol Patrullero no se combina con ningún otro. Limpia los datos de demo o corrige los roles de esa cuenta en Usuarios.')
        ->and($mensaje)->not->toContain('@');
});

it('una cuenta nueva recibe su rol, y pedirlo de nuevo no cambia nada', function () {
    $datos = app(DatosDeDemo::class);

    $primero = $datos->patrullero(1);
    $segundo = $datos->patrullero(1);

    expect($segundo->id)->toBe($primero->id)
        ->and($segundo->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO])
        ->and($datos->central()->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('los roles que sí conviven se siguen sumando', function () {
    $cuenta = User::factory()->create(['email' => DatosDeDemo::CORREO_CENTRAL]);
    $cuenta->assignRole(Roles::SUPERVISOR);

    app(DatosDeDemo::class)->central();

    expect($cuenta->fresh()->getRoleNames()->sort()->values()->all())->toBe([Roles::OPERADOR, Roles::SUPERVISOR]);
});
```

**Paso 2 — rojo (antes de tocar `DatosDeDemo`):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php'
```

Esperado: fallan los cuatro primeros (no se lanza nada y la cuenta queda con los dos roles); los dos últimos ya pasan. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — `app/Support/Demo/DatosDeDemo.php`.** Dentro de `usuario()`, reemplazar:

```php
        if (! $usuario->hasRole($rol)) {
            $usuario->assignRole($rol);
        }
```

por:

```php
        if (! $usuario->hasRole($rol)) {
            $actuales = $usuario->getRoleNames()->all();

            // El rol patrullero no se combina con ningún otro
            // (`Roles::combinacionPermitida()`). Si la cuenta ya existe con
            // otro rol, se falla en vez de combinar: una cuenta con las dos
            // cosas no sabe a qué superficie aterrizar.
            if (! Roles::combinacionPermitida([...$actuales, $rol])) {
                throw new DemoAtascada(sprintf(
                    'La cuenta de demo ya existe con el rol %s y no se le puede sumar %s: el rol Patrullero no se combina con ningún otro. Limpia los datos de demo o corrige los roles de esa cuenta en Usuarios.',
                    implode(', ', $actuales),
                    $rol,
                ));
            }

            $usuario->assignRole($rol);
        }
```

`DemoAtascada` está en el mismo espacio de nombres (`App\Support\Demo`): no hace falta ningún `use`.

**Paso 4 — `app/Support/DestinoTrasIngresar.php`.** Dentro de `para()`, reemplazar el comentario:

```php
        // El patrullero nunca aterriza en el panel ni en la consola, tampoco
        // por un enlace profundo: opera desde la app instalada (regla de César).
```

por:

```php
        // Una cuenta con el rol patrullero no sigue ningún enlace guardado: va
        // siempre a `homePath()`. Para el patrullero corriente eso es su
        // pantalla (`/app-de-terreno`): opera desde la app instalada (regla de
        // César). Para un híbrido heredado (patrullero más un rol que entra al
        // panel) `homePath()` devuelve el panel o la sala: ahí gana el panel,
        // pero tampoco llega por un enlace profundo.
```

El `if ($usuario->hasRole(Roles::PATRULLERO))` de abajo no cambia.

**Paso 5 — documentación.** En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`: reemplazar el punto completo que empieza con `- **El rol Patrullero ya no se combina con ningún otro.**` por:

```markdown
- **El rol Patrullero ya no se combina con ningún otro.** El formulario de Usuarios lo rechaza al guardar (y lo avisa en el selector): una cuenta con Patrullero y otro rol quedaba dando vueltas entre la portada y el ingreso. Los datos de demostración respetan la misma regla: si una cuenta de demo ya existe con otro rol, la demo se detiene con un mensaje en vez de combinarlos. Si el dato existiera por otro camino, al entrar gana el panel. Candados: `tests/Feature/PatrulleroEsRolExcluyenteTest.php`, `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`.
```

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Demo/DatosDeDemo.php app/Support/DestinoTrasIngresar.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 'test -z "$(grep -nF "nunca aterriza en el panel" app/Support/DestinoTrasIngresar.php)"'
```

Esperado: los cuatro con `exit=0` (6 declaraciones en el archivo nuevo).

**Paso 7 — commit:**

```bash
git add -- tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php
git commit --only -- tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php app/Support/Demo/DatosDeDemo.php app/Support/DestinoTrasIngresar.php CHANGELOG.md -m "fix(demo): los datos de demo no combinan el rol patrullero con otro"
```

**Aceptación:**

- `DatosDeDemo` sobre un correo que ya es operador y pide patrullero lanza `DemoAtascada` y la cuenta queda sólo como operador; lo mismo al revés.
- El mensaje nombra los roles y no lleva el correo.
- Los guiones y tests de demo existentes siguen en verde.
- El comentario de `DestinoTrasIngresar::para()` ya no dice que el patrullero «nunca aterriza en el panel».

