# Plan: Seguridad — «Desvincular funcionario»: una sola acción inhabilita la cuenta de quien deja la municipalidad, le cierra todas las puertas y se puede revertir con «Reincorporar»

Slug: `desvincular-funcionario`. **Base: punta de la rama de ajustes, marcador `<<BASE>>`** (el último commit del plan `ajustes-pantalla-patrullero`, que a su vez se construye sobre la rama de roles). Antes de sellar se reemplaza `<<BASE>>` por ese hash en todo el archivo. Se construye encima de esa rama, DESPUÉS de que el plan de ajustes esté aprobado.

Todos los fragmentos están escritos contra el estado que deja el plan de ajustes (su plan sellado: `.superpowers/minimax/ajustes-pantalla-patrullero/plan.md`), en especial su Tarea 5: `App\Support\CorteDeAccesoPorCambioDeRoles::alCambiarRoles(User $cuenta, array $antes, array $despues, ?string $motivo = null): array{cambiaron: bool, tokens_revocados: int, revocacion_con_error: bool}` (sella `users.sesiones_validas_desde`, revoca los tokens de terreno si se pierde el rol patrullero, deja la traza `activity('seguridad')` y corta los sockets con `DB::afterCommit()`), `cortar()` ya NO es público, y `EditUser` guarda dentro de una transacción. Se dan anclas de texto exactas, no números de línea. Los `archivo:línea` del diagnóstico se leyeron en el worktree de esa rama con las Tareas 1 a 3 de ajustes ya commiteadas (`04fb0cf0`); las Tareas 4 a 6 pueden mover algunas líneas de `UserResource.php` y `EditUser.php`, por eso ahí mandan las anclas.

## Diagnóstico

Decisión del dueño (2026-11-17): una acción única «Desvincular funcionario» para cuando una persona deja la municipalidad. Hoy hay que hacerlo a mano en cuatro pasos (quitar roles, revocar terreno, cambiar la contraseña, y aun así la cuenta sigue pudiendo pedir un enlace de recuperación).

### A. La cuenta no tiene ningún estado utilizable

- `app/Models/User.php:18-21`: `Authenticatable` con `HasApiTokens, HasFactory, HasRoles, Notifiable`. No usa `SoftDeletes`, no hay columna `activo`/`estado`/`deleted_at` (`database/migrations/0001_01_01_000000_create_users_table.php` y las que tocan `users`: sólo `sesiones_validas_desde`, `2026_10_08_120000_…`).
- Borrar la cuenta rompería el historial: `turno_ocupantes.user_id` es FK NOT NULL (`app/Models/Turno.php:447-451`), y la auditoría, los incidentes y los procedimientos resuelven el nombre por `users.id` (`app/Http/Controllers/Consola/EventosController.php:185-189`).
- Decisión: **columna nueva mínima `users.desvinculado_en` (timestamp nullable; null = cuenta vigente)**. Quién y por qué quedan en la traza (`activity_log`), no en columnas. No es asignable en masa. Sin global scope en `User`: el historial sigue resolviendo el nombre con las consultas de siempre; lo que se filtra es la AUTENTICACIÓN.
- Producción despliega sin migrar (`README.md:74-79`): la migración trae su SQL en `docs/migraciones/` y se aplica ANTES de desplegar el código, igual que `docs/migraciones/2026-10-08-sesiones-validas-desde.sql.txt` (columna que también se lee en cada petición autenticada).

### B. Las puertas de autenticación (todas las del repositorio y del paquete de MFA)

No existe `config/auth.php`: valen los valores del framework (guard `web`, proveedor `users` con driver `eloquent` y modelo `App\Models\User`).

| # | Puerta | Dónde | Cómo busca la cuenta |
|---|---|---|---|
| 1 | Ingreso web `POST /login` | `routes/web.php:55-105` (`Auth::attempt($cred)` en `:66`) | proveedor de usuarios (`retrieveByCredentials`) |
| 2 | Ingreso del panel `/admin/login` | `app/Providers/Filament/AdminPanelProvider.php:182` (`->login(Ingresar::class)`), `app/Filament/Pages/Auth/Ingresar.php:83-134` (`parent::authenticate()` → `Filament::auth()->attempt()`) y `:372-390` (`retrieveByCredentials` para la llave del limitador) | proveedor de usuarios |
| 3 | Entrada al panel con sesión ya abierta | `app/Models/User.php:95-102` (`canAccessPanel()`), `AdminPanelProvider.php:462-463` (`Authenticate`) | guard `web` → proveedor (`retrieveById`) |
| 4 | Pedir el enlace de recuperación `POST /olvide-contrasena` | `routes/web.php:112-154` (`Password::sendResetLink()` en `:151`, dentro de `TopeDeRecuperacion::solicitar()`) | broker → proveedor (`retrieveByCredentials`) |
| 5 | Restablecer con el testigo `POST /restablecer-contrasena` | `routes/web.php:160-190` (`Password::reset()` en `:175`) | broker → proveedor |
| 6 | Segundo factor y passkey | `vendor/muni-graneros/laravel-muni-mfa/routes/web.php:18-57`: TODAS las rutas van con el middleware de `config/muni-mfa.php:236-241` (`web`, `auth`, …). La passkey es SÓLO segundo factor (`PasskeyMfaController`, tras `auth`): el paquete no tiene ingreso sin contraseña | guard `web` → proveedor |
| 7 | Emisión del token de terreno `POST /api/terreno/token` | `routes/api.php:61-62`, `app/Http/Controllers/Api/TokenTerrenoController.php:77-90` | **consulta directa** `User::query()->where('email', …)` en `:78`: NO pasa por el proveedor |
| 8 | Bearer de Sanctum ya emitido (API de terreno, `routes/api.php:103`, `:118`, `:219`) | `vendor/laravel/sanctum/src/Guard.php:40-61`: `findToken()` y `$accessToken->tokenable` | **relación directa**: NO pasa por el proveedor |
| 9 | Sesión web ya abierta (cookie) en `web`, panel, consola y `/broadcasting/auth` (`bootstrap/app.php` `withBroadcasting`: `auth:sanctum,web`) | `SessionGuard::user()` | proveedor (`retrieveById`) |

No hay más: `grep` de `Auth::login|loginUsingId|onceUsingId|setUser(|->login(` en `app/`, `routes/` y los tres paquetes `muni-graneros/*` sólo devuelve el `->login(Ingresar::class)` del panel. `SesionesDeDemoController.php:65` emite tokens sólo para cuentas de demostración (fuera de alcance).

- **Punto único.** `Illuminate\Auth\EloquentUserProvider` arma TODA consulta con `newModelQuery()` (`vendor/laravel/framework/src/Illuminate/Auth/EloquentUserProvider.php:188-197`), que aplica el filtro puesto con `withQuery()` (`:273-278`). Y `CreatesUserProviders::createUserProvider()` mira primero los creadores registrados con `Auth::provider()` (`vendor/laravel/framework/src/Illuminate/Auth/CreatesUserProviders.php:30-34`), antes del `eloquent` de fábrica (`:38`). Registrar un creador para el driver `eloquent` que devuelve el mismo proveedor con `whereNull('desvinculado_en')` cierra de una vez las puertas 1 a 6 y 9, sin crear `config/auth.php` y sin tocar ninguna ruta: para la autenticación, una cuenta desvinculada NO EXISTE (misma respuesta de siempre en el ingreso y en la recuperación: no revela nada).
- Las dos puertas que no pasan por el proveedor se cierran al lado, en la misma clase: la 8 con `Sanctum::authenticateAccessTokensUsing()` (`vendor/laravel/sanctum/src/Sanctum.php:123-126`; `Guard::isValidAccessToken()` lo consulta en `Guard.php:134-136`), y la 7 con el scope `vigentes()` en la consulta del controlador.
- Cinturón: `User::canAccessPanel()` devuelve `false` para una cuenta desvinculada (por si un modelo llegara al guard por otro camino).
- Además, al desvincular: se sella el corte de sesiones (`CerrarSesionesRevocadas`), se rota la contraseña (lo que también cierra sesiones por `AuthenticateSession`, `bootstrap/app.php` `authenticateSessions()`), se borran TODOS los tokens de Sanctum y el testigo de recuperación pendiente.

### C. Roles, tokens y sockets: ya hay un servicio

- `app/Support/CorteDeAccesoPorCambioDeRoles.php` (estado tras la Tarea 5 de ajustes): `alCambiarRoles()` es el único camino para sellar por cambio de roles. Si los roles NO cambian (cuenta sin roles) no sella nada: la desvinculación sella por su cuenta en ese caso, con `CorteDeConexionesEnVivo::cortar()` (`app/Support/CorteDeConexionesEnVivo.php:42`) tras el commit.
- `app/Models/User.php:44-63`: rotar la contraseña borra TODOS los tokens (`updated` + `wasChanged('password')`) y deja la traza «Tokens revocados al rotar la contraseña». La desvinculación los borra antes, para contarlos en su propia traza.
- `.env.example:136`: `SESSION_DRIVER=database`. Con ese driver las sesiones web de la cuenta se pueden contar y borrar (`sessions.user_id`); con otro driver no se pueden recorrer y vale sólo el sello.

### D. Turnos

- `app/Models/TurnoOcupante.php:14-34`: `turno_abierto` es un espejo mantenido por triggers; hay un índice único por persona con turno abierto. `app/Models/Turno.php:427-470` (`abrir()`), `:509-525` (`cerrar()`), `:584-590` (`cerrarPorVencimiento()`). No existe «cambiar la dotación»: la dotación se fija al abrir.
- Decisión mínima segura: **no se toca el turno**. Si la persona figura en un turno abierto, la acción lo avisa con el código del móvil (`Turno::vehiculoActual()`, `app/Models/Turno.php:696-699`) y exige una casilla de confirmación; el turno queda para que la central lo cierre. Sin el rol patrullero y sin tokens, la persona ya no opera ese turno (`SoloPatrulleroConTurno`).

### E. Permisos y la invariante del último administrador

- El administrador NO recibe permisos sembrados: los tiene todos por el `Gate::before` de Shield (`database/seeders/RolesSeeder.php:52`, `:259`). «Sembrado sólo al administrador» se traduce así: el permiso `desvincular_user` EXISTE, no se da a ningún rol, y la siembra lo revoca de los demás roles (`revocarLoQueLasDecisionesProhiben()`, `RolesSeeder.php:261-294`). Además la acción exige el ROL administrador, no sólo el permiso (mismo criterio que `app/Filament/Pages/InterruptoresDelSistema.php:61-63`): tildarlo a mano en otro rol no abre la puerta.
- Candados que obligan a declararlo en tres sitios: `tests/Feature/PermisosPersonalizadosDeclaradosTest.php:24-48` (`App\Support\Permisos::todos()` ↔ `config/filament-shield.php:133-171`) y `tests/Feature/ShieldConservaLaNomenclaturaV3Test.php:48-271` (lista ENTERA de claves: hay que agregar la nueva ahí, a propósito).
- `app/Policies/UserPolicy.php:124-133`: `esElUltimoAdministrador()` cuenta a todo quien tenga el rol. Debe contar sólo cuentas vigentes.
- Nadie se desvincula a sí mismo y quien actúa es un administrador vigente, así que por la interfaz el objetivo nunca es «el último administrador»; la comprobación queda igual en el servicio, como defensa en profundidad.

### F. Selectores que ofrecen personas

`grep` de `Select::make(`, `SelectFilter::make(`, `->relationship(` y `User::` en `app/`:

- **Único selector de personas del panel:** `app/Filament/Resources/Turnos/Schemas/TurnoForm.php:205-217` (`Select::make('user_id')`, la dotación), alimentado por `patrullerosSinTurno()` en `:260-272` (`User::query()->role(Roles::PATRULLERO)…`). Se le agrega `vigentes()`.
- El resto NO ofrece personas o ya filtra por rol (una cuenta desvinculada queda sin roles): `app/Services/Despacho/ColaDeDespacho.php:416-424`, `app/Listeners/AvisarDelIncidente.php:72`, `app/Console/Commands/EscalarSiNadieAtendio.php:276`, `AvisarSenalPerdida.php:147`, `AvisarPatrullaDetenida.php:203`, `app/Http/Controllers/Api/PatrulleroController.php:342`. No se tocan.
- `TurnoForm.php:238` y `EventosController.php:185` RESUELVEN nombres del historial: deben seguir viendo a los desvinculados. No se tocan.
- `app/Filament/Resources/UserResource.php:129-148` (`Select::make('roles')`): ofrece roles, no personas; gana una regla nueva: una cuenta desvinculada no recibe roles.

### G. El panel de Usuarios

- `app/Filament/Resources/UserResource.php`: acción de fila `revocarTerreno` (`accionRevocarTerreno()`), con `->authorize()` y `->visible()` sobre el mismo predicado y la lógica en un método que repite los candados con `abort_unless()`; motivo con `->maxLength(200)->notRegex('/@/')` y `ObligatorioSinBurbujaNativa::ATRIBUTOS`. La acción nueva sigue ese patrón.
- API de Filament 5.11.3 comprobada en `vendor/filament`: `Action::schema(array|Closure)` (`actions/src/Concerns/HasSchema.php:26`), inyección de `record`, `data` y `livewire` (`actions/src/Action.php:571-576`), el registro de una acción de cabecera sale de la página (`actions/src/Concerns/InteractsWithRecord.php:138`), `Checkbox::accepted()` (`forms/src/Components/Concerns/CanBeAccepted.php:9`), `SelectFilter` con `->query()` propio (`tables/src/Filters/SelectFilter.php:191-193`, `tables/src/Filters/Concerns/InteractsWithTableQuery.php:34-35`), `TextColumn::state()` (`support/src/Concerns/HasCellState.php:77`).

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests de PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo.
- Cada verificación se registra con `bash "$S/verificar.sh" desvincular-funcionario <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. Si uno falla, el defecto está en la implementación: no se edita el test para que pase. Nunca `->skip()` ni `->todo()`. Lo único permitido sobre un test es el formato que deje `./vendor/bin/pint`.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si un ancla de texto de este plan no aparece en el archivo (el plan de ajustes quedó distinto de su versión sellada), o algo resulta imposible, se escribe `.superpowers/minimax/desvincular-funcionario/bloqueo.md` con el detalle literal y se detiene esa tarea. No se improvisa otra ancla.
- Si `DocumentacionAlDiaTest` falla por el número de pruebas del `README.md` («el número quedó viejo»), se actualiza ese número al total que informa el propio mensaje, se suma `README.md` al commit de esa tarea y se vuelve a correr.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es una columna nullable, un filtro en el proveedor de usuarios que el framework ya trae (`withQuery()`), una clase de servicio con dos métodos que reúne pasos que ya existen (`CorteDeAccesoPorCambioDeRoles`, borrar tokens, rotar la contraseña) y dos acciones de Filament calcadas de `revocarTerreno`; no hay tres casos concretos ni un acoplamiento probado. Un «estado de cuenta» con máquina de estados o una cadena de responsabilidad de «puertas» sería anticipación: hoy hay dos estados (vigente, desvinculada) y un solo punto que filtra.

## Tarea 1: la columna `desvinculado_en` y el punto único que deja fuera de toda autenticación a una cuenta desvinculada

**Archivos:**

- Nuevo: `tests/Feature/CuentaDesvinculadaNoEntraTest.php`
- Nuevo: `database/migrations/2026_11_18_090000_agregar_desvinculado_en_a_users.php`
- Nuevo: `docs/migraciones/2026-11-18-desvinculado-en.sql.txt`
- Nuevo: `app/Support/Acceso/SoloCuentasVigentes.php`
- Modificar: `app/Models/User.php`
- Modificar: `app/Providers/AppServiceProvider.php`
- Modificar: `app/Http/Controllers/Api/TokenTerrenoController.php`

**Contrato:**

- `users.desvinculado_en`: `timestamp` nullable; null = vigente. Cast `datetime`. NO es `fillable`.
- `User::scopeVigentes()`, `User::scopeDesvinculados()`, `User::estaDesvinculado(): bool`.
- `App\Support\Acceso\SoloCuentasVigentes::registrar()`: registra el creador del driver `eloquent` (sólo filtra cuando el modelo es `User` o hijo) y el control de tokens de Sanctum. Se llama al principio de `AppServiceProvider::boot()`.
- `User::canAccessPanel()` devuelve `false` para una cuenta desvinculada, antes de mirar roles.
- `TokenTerrenoController` busca sólo entre cuentas vigentes; la respuesta es EL MISMO 422 de una contraseña mala.
- Ninguna ruta, vista ni mensaje cambia. Ninguna respuesta nueva delata que la cuenta existe.

**Paso 1 — el test, completo (crear `tests/Feature/CuentaDesvinculadaNoEntraTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Models\User;
use App\Support\Roles;
use App\Support\Seguridad\TopeDeRecuperacion;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\Queue;
use Laravel\Sanctum\PersonalAccessToken;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Una cuenta desvinculada (`users.desvinculado_en` con fecha) no entra por
 * ninguna puerta, y ninguna puerta dice que la cuenta existe.
 *
 * Acá la marca se pone A MANO y la cuenta CONSERVA su rol y su contraseña: es
 * el peor caso. Así cada test prueba que la puerta la cierra la marca, no el
 * hecho de que la desvinculación además quite roles, tokens y contraseña (eso
 * lo cobra DesvincularFuncionarioTest).
 *
 * El punto único es `App\Support\Acceso\SoloCuentasVigentes`: para el proveedor
 * de usuarios una cuenta desvinculada no existe (ingreso web, ingreso del
 * panel, recuperación, sesiones abiertas, segundo factor) y un Bearer de
 * Sanctum cuyo dueño está desvinculado no vale. `TokenTerrenoController` busca
 * la cuenta por su lado y filtra con el mismo criterio.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->cuentaCon = function (string $rol, bool $desvinculada): User {
        $cuenta = User::factory()->create(['password' => Hash::make('Password123!')]);
        $cuenta->assignRole($rol);

        if ($desvinculada) {
            $cuenta->forceFill(['desvinculado_en' => now()])->save();
        }

        return $cuenta;
    };
});

it('la marca es una fecha, no es asignable en masa y separa vigentes de desvinculadas', function () {
    $vigente = ($this->cuentaCon)(Roles::OPERADOR, false);
    $desvinculada = ($this->cuentaCon)(Roles::OPERADOR, true);

    expect((new User)->isFillable('desvinculado_en'))->toBeFalse()
        ->and($vigente->fresh()->estaDesvinculado())->toBeFalse()
        ->and($desvinculada->fresh()->estaDesvinculado())->toBeTrue()
        ->and($desvinculada->fresh()->desvinculado_en)->toBeInstanceOf(DateTimeInterface::class)
        ->and(User::query()->vigentes()->pluck('id')->all())->toContain($vigente->id)->not->toContain($desvinculada->id)
        ->and(User::query()->desvinculados()->pluck('id')->all())->toBe([$desvinculada->id]);
});

it('la cuenta no se borra: su nombre sigue resolviéndose para el historial', function () {
    $desvinculada = ($this->cuentaCon)(Roles::OPERADOR, true);

    expect(User::query()->whereKey($desvinculada->id)->value('name'))->toBe($desvinculada->name)
        ->and(User::query()->find($desvinculada->id)?->is($desvinculada))->toBeTrue();
});

it('para el proveedor de usuarios una cuenta desvinculada no existe', function () {
    $vigente = ($this->cuentaCon)(Roles::OPERADOR, false);
    $desvinculada = ($this->cuentaCon)(Roles::OPERADOR, true);

    $proveedor = Auth::guard('web')->getProvider();

    expect($proveedor->retrieveById($desvinculada->id))->toBeNull()
        ->and($proveedor->retrieveByCredentials(['email' => $desvinculada->email]))->toBeNull()
        ->and($proveedor->retrieveById($vigente->id)?->getAuthIdentifier())->toBe($vigente->id)
        ->and($proveedor->retrieveByCredentials(['email' => $vigente->email])?->getAuthIdentifier())->toBe($vigente->id)
        ->and(Auth::createUserProvider('users')?->retrieveById($desvinculada->id))->toBeNull();
});

it('el ingreso web rechaza a la cuenta desvinculada con el mismo mensaje de una contraseña mala', function () {
    $desvinculada = ($this->cuentaCon)(Roles::OPERADOR, true);

    $this->from('/login')
        ->post('/login', ['email' => $desvinculada->email, 'password' => 'Password123!'])
        ->assertRedirect('/login')
        ->assertSessionHasErrors(['email' => 'Credenciales inválidas.']);

    $this->assertGuest('web');
});

it('una contraseña mala de una cuenta vigente recibe exactamente esa misma respuesta', function () {
    $vigente = ($this->cuentaCon)(Roles::OPERADOR, false);

    $this->from('/login')
        ->post('/login', ['email' => $vigente->email, 'password' => 'la-que-no-es'])
        ->assertRedirect('/login')
        ->assertSessionHasErrors(['email' => 'Credenciales inválidas.']);

    $this->assertGuest('web');
});

it('una cuenta vigente sí entra por el ingreso web (control)', function () {
    $vigente = ($this->cuentaCon)(Roles::OPERADOR, false);

    $this->post('/login', ['email' => $vigente->email, 'password' => 'Password123!'])
        ->assertRedirect();

    $this->assertAuthenticatedAs($vigente, 'web');
});

it('el ingreso del panel no deja entrar a una cuenta desvinculada, aunque conserve el rol administrador', function () {
    $desvinculada = ($this->cuentaCon)(Roles::ADMINISTRADOR, true);

    Livewire::test(Ingresar::class)
        ->fillForm(['email' => $desvinculada->email, 'password' => 'Password123!'])
        ->call('authenticate')
        ->assertNoRedirect();

    $this->assertGuest('web');
});

it('el panel no admite a una cuenta desvinculada aunque el modelo llegue al guard', function () {
    $panel = Filament::getPanel('admin');

    expect(($this->cuentaCon)(Roles::ADMINISTRADOR, true)->fresh()->canAccessPanel($panel))->toBeFalse()
        ->and(($this->cuentaCon)(Roles::ADMINISTRADOR, false)->fresh()->canAccessPanel($panel))->toBeTrue();
});

it('una sesión que ya estaba abierta deja de valer en cuanto la cuenta queda desvinculada', function () {
    $cuenta = ($this->cuentaCon)(Roles::ADMINISTRADOR, false);
    $llaveDeSesion = Auth::guard('web')->getName();

    // La sesión abierta, como la deja un ingreso: el id de la cuenta bajo la
    // llave del guard. El guard se olvida para que vuelva a cargar al usuario
    // desde la sesión, como en cada petición de producción.
    session()->put($llaveDeSesion, $cuenta->id);
    app('auth')->forgetGuards();

    expect(Auth::guard('web')->check())->toBeTrue();

    $cuenta->forceFill(['desvinculado_en' => now()])->save();
    app('auth')->forgetGuards();

    expect(Auth::guard('web')->check())->toBeFalse();
});

it('con la sesión de antes, la siguiente petición al panel la manda al ingreso', function () {
    $desvinculada = ($this->cuentaCon)(Roles::ADMINISTRADOR, true);
    app('auth')->forgetGuards();

    $this->withSession([Auth::guard('web')->getName() => $desvinculada->id])
        ->get('/admin')
        ->assertRedirect();

    $this->assertGuest('web');
});

it('pedir la recuperación de una cuenta desvinculada responde lo de siempre y no envía nada', function () {
    Queue::fake();
    $desvinculada = ($this->cuentaCon)(Roles::OPERADOR, true);

    $this->from('/olvide-contrasena')
        ->post('/olvide-contrasena', ['email' => $desvinculada->email])
        ->assertRedirect('/olvide-contrasena')
        ->assertSessionHas('status', TopeDeRecuperacion::AVISO_NEUTRO)
        ->assertSessionHasNoErrors();

    Queue::assertNothingPushed();

    expect(DB::table('password_reset_tokens')->where('email', $desvinculada->email)->exists())->toBeFalse();
});

it('un testigo de recuperación emitido antes ya no restablece la contraseña', function () {
    $cuenta = ($this->cuentaCon)(Roles::OPERADOR, false);
    $testigo = Password::createToken($cuenta);
    $cuenta->forceFill(['desvinculado_en' => now()])->save();

    $this->from('/restablecer-contrasena/'.$testigo)
        ->post('/restablecer-contrasena', [
            'token' => $testigo,
            'email' => $cuenta->email,
            'password' => 'Otra-Clave-De-Prueba-2026!',
            'password_confirmation' => 'Otra-Clave-De-Prueba-2026!',
        ])
        ->assertSessionHasErrors(['email' => __('passwords.token')]);

    expect(Hash::check('Password123!', (string) $cuenta->fresh()?->password))->toBeTrue();
});

it('la app de terreno no le emite un token, con el mismo 422 de una contraseña mala', function () {
    $desvinculada = ($this->cuentaCon)(Roles::PATRULLERO, true);

    $this->postJson('/api/terreno/token', [
        'email' => $desvinculada->email,
        'password' => 'Password123!',
        'dispositivo' => 'app-terreno',
    ])
        ->assertStatus(422)
        ->assertJsonValidationErrors(['email' => 'Las credenciales no coinciden.']);

    expect(PersonalAccessToken::query()->count())->toBe(0);
});

it('un patrullero vigente sí recibe su token (control)', function () {
    $vigente = ($this->cuentaCon)(Roles::PATRULLERO, false);

    $this->postJson('/api/terreno/token', [
        'email' => $vigente->email,
        'password' => 'Password123!',
        'dispositivo' => 'app-terreno',
    ])->assertOk();
});

it('un Bearer emitido antes recibe 401 aunque el token siga en la base y la cuenta conserve el rol', function () {
    $cuenta = ($this->cuentaCon)(Roles::PATRULLERO, false);
    $credencial = $cuenta->createToken('app-terreno', ['terreno'])->plainTextToken;

    app('auth')->forgetGuards();
    $this->getJson('/api/patrullero/turno', ['Authorization' => "Bearer {$credencial}"])->assertOk();

    $cuenta->forceFill(['desvinculado_en' => now()])->save();

    app('auth')->forgetGuards();
    $this->getJson('/api/patrullero/turno', ['Authorization' => "Bearer {$credencial}"])->assertUnauthorized();

    expect(PersonalAccessToken::findToken($credencial))->not->toBeNull();
});
```

**Paso 2 — rojo (antes de crear la migración y tocar el código):**

```bash
bash "$S/verificar.sh" desvincular-funcionario 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuentaDesvinculadaNoEntraTest.php'
```

Esperado: falla (la columna `desvinculado_en` no existe y `vigentes()` tampoco). `verificar.sh` registra el rojo y sale 0.

**Paso 3 — la migración (crear `database/migrations/2026_11_18_090000_agregar_desvinculado_en_a_users.php`):**

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Desvinculación de funcionarios (decisión del dueño, 2026-11-17).
 *
 * `users.desvinculado_en` guarda el instante en que la cuenta quedó
 * inhabilitada porque la persona dejó la municipalidad. null = cuenta vigente
 * (todas las de hoy). La cuenta NO se borra: su nombre sigue resolviéndose en
 * la auditoría, los incidentes, los turnos y los procedimientos. Quién la
 * desvinculó y por qué quedan en `activity_log`, no en columnas.
 *
 * La lee el proveedor de usuarios en CADA autenticación
 * (`App\Support\Acceso\SoloCuentasVigentes`): en producción la columna tiene
 * que existir ANTES de desplegar este código. Aplicar a mano, revisando el
 * SQL; ver `docs/migraciones/2026-11-18-desvinculado-en.sql.txt`.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $tabla): void {
            $tabla->timestamp('desvinculado_en')->nullable();
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $tabla): void {
            $tabla->dropColumn('desvinculado_en');
        });
    }
};
```

**Paso 4 — el SQL revisable (crear `docs/migraciones/2026-11-18-desvinculado-en.sql.txt`, texto exacto):**

```text
-- Migración: 2026_11_18_090000_agregar_desvinculado_en_a_users
-- Propósito: «Desvincular funcionario». `users.desvinculado_en` es el instante en que la cuenta
-- quedó inhabilitada porque la persona dejó la municipalidad; null significa «cuenta vigente».
-- La cuenta no se borra (su nombre sigue resolviéndose en auditoría, incidentes, turnos y
-- procedimientos). Quién y por qué quedan en `activity_log` (canal `seguridad`), no acá.
--
-- Sin relleno: la columna es nullable y null significa «vigente». No toca datos.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM users WHERE desvinculado_en IS NOT NULL;
--
-- RIESGO: ALTER sobre `users`, tabla pequeña. ADD COLUMN nullable al final admite
-- ALGORITHM=INSTANT en MariaDB >= 10.3 (InnoDB). Probar primero en una copia; si el motor no lo
-- acepta, el ALTER falla en vez de copiar la tabla en silencio.
-- Orden: ANTES de desplegar el código nuevo. El proveedor de usuarios filtra por esta columna en
-- CADA autenticación (ingreso, sesión abierta, recuperación de contraseña): con el código nuevo
-- y SIN la columna, nadie puede autenticarse (error de SQL). Con el código viejo la columna
-- extra es inofensiva.
--
-- Rollback (sólo con el código viejo desplegado; reactiva de hecho toda cuenta desvinculada,
-- que igual queda sin roles y con contraseña aleatoria):
--   alter table `users` drop column `desvinculado_en`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13 (`timestamp()->nullable()`), SIN
-- ejecutarlo contra una base. Antes de aplicar, contrastar con `php artisan migrate --pretend`
-- en una base desechable; no se aplica solo.

alter table `users` add `desvinculado_en` timestamp null, algorithm=instant;

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente y el deploy la repite y falla («Duplicate column»).
INSERT INTO migrations (migration, batch) SELECT '2026_11_18_090000_agregar_desvinculado_en_a_users', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

**Paso 5 — el punto único (crear `app/Support/Acceso/SoloCuentasVigentes.php`):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Acceso;

use App\Models\User;
use Illuminate\Auth\EloquentUserProvider;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Support\Facades\Auth;
use Laravel\Sanctum\PersonalAccessToken;
use Laravel\Sanctum\Sanctum;

/**
 * El punto único que deja fuera de la autenticación a una cuenta desvinculada
 * (`users.desvinculado_en` con fecha).
 *
 * Para autenticar, una cuenta desvinculada NO EXISTE. No hay un «tu cuenta está
 * inhabilitada»: cada puerta responde lo mismo que a un correo sin cuenta, así
 * que ninguna revela quién trabajó en la municipalidad.
 *
 * 1. El proveedor de usuarios. Todo lo que autentica con sesión pasa por él: el
 *    ingreso web (`Auth::attempt()`), el ingreso del panel, cada petición de
 *    una sesión abierta (`retrieveById`), el segundo factor y la passkey (van
 *    tras `auth`) y la recuperación de contraseña (el broker busca la cuenta
 *    con este mismo proveedor). Se registra un creador para el driver
 *    `eloquent` -`createUserProvider()` mira primero los creadores
 *    registrados- que devuelve el proveedor de fábrica con un filtro
 *    (`withQuery()`): no hace falta un `config/auth.php` ni tocar ninguna ruta.
 *
 * 2. Los tokens de Sanctum. Un Bearer NO pasa por el proveedor: Sanctum llega al
 *    dueño por la relación `tokenable`. Desvincular borra todos los tokens;
 *    esto cubre al que apareciera después por otro camino.
 *
 * La tercera consulta que no pasa por el proveedor es la de
 * `TokenTerrenoController`, que filtra con `User::vigentes()`.
 *
 * El historial NO se filtra: `User` no lleva un global scope, y auditoría,
 * incidentes, turnos y procedimientos siguen resolviendo el nombre.
 */
final class SoloCuentasVigentes
{
    public static function registrar(): void
    {
        Auth::provider('eloquent', static function (Application $app, array $config): EloquentUserProvider {
            $modelo = is_string($config['model'] ?? null) ? $config['model'] : User::class;

            $proveedor = new EloquentUserProvider($app->make('hash'), $modelo);

            // Sólo el modelo de cuentas tiene la columna: otro modelo que algún
            // día use el driver `eloquent` queda como de fábrica.
            if (is_a($modelo, User::class, true)) {
                $proveedor->withQuery(static function (Builder $consulta): void {
                    $consulta->whereNull($consulta->qualifyColumn('desvinculado_en'));
                });
            }

            return $proveedor;
        });

        Sanctum::authenticateAccessTokensUsing(static function (PersonalAccessToken $token, bool $valido): bool {
            $titular = $token->tokenable;

            return $valido && ! ($titular instanceof User && $titular->estaDesvinculado());
        });
    }
}
```

Si PHPStan pide el tipo de los valores de `array $config`, se agrega sobre el closure el docblock `/** @param array<string, mixed> $config */` (pasándolo a una variable `$creador` si hace falta para colgar el docblock). No se cambia el comportamiento.

**Paso 6 — `app/Models/User.php`.** Cuatro cambios; nada más del archivo se toca.

6.1 — Un `use` nuevo, después de `use Filament\Panel;`:

```php
use Illuminate\Database\Eloquent\Builder;
```

6.2 — En `canAccessPanel()`, insertar al principio del método (justo después de la línea `    public function canAccessPanel(Panel $panel): bool` y su `    {`):

```php
        // Cinturón: el proveedor de usuarios ya no carga una cuenta
        // desvinculada (`SoloCuentasVigentes`); si un modelo llegara al guard
        // por otro camino, el panel tampoco lo admite, tenga el rol que tenga.
        if ($this->estaDesvinculado()) {
            return false;
        }

```

6.3 — Insertar justo ANTES de la línea `    /**` que abre el docblock de `public const INICIO_DEL_PATRULLERO` (el que empieza con `     * La pantalla web del patrullero`):

```php
    /**
     * Cuentas que pueden autenticarse: las que no fueron desvinculadas.
     *
     * Es un scope y NO un global scope a propósito: el historial (auditoría,
     * incidentes, turnos, procedimientos) tiene que seguir resolviendo el
     * nombre de quien ya no trabaja acá. Lo usan las consultas que OFRECEN
     * personas o las AUTENTICAN.
     *
     * @param  Builder<self>  $consulta
     */
    public function scopeVigentes(Builder $consulta): void
    {
        $consulta->whereNull($consulta->qualifyColumn('desvinculado_en'));
    }

    /** @param  Builder<self>  $consulta */
    public function scopeDesvinculados(Builder $consulta): void
    {
        $consulta->whereNotNull($consulta->qualifyColumn('desvinculado_en'));
    }

    /**
     * ¿La cuenta está desvinculada («Desvincular funcionario»)? No entra por
     * ninguna puerta (`App\Support\Acceso\SoloCuentasVigentes`) hasta que un
     * administrador la reincorpore.
     */
    public function estaDesvinculado(): bool
    {
        return $this->getAttribute('desvinculado_en') !== null;
    }

```

6.4 — En `casts()`, insertar después de la línea `            'two_factor_expires_at' => 'datetime',`:

```php
            // Cuándo quedó desvinculada la cuenta; null = vigente. La escribe
            // sólo `DesvinculacionDeFuncionario`; no es fillable.
            'desvinculado_en' => 'datetime',
```

**Paso 7 — `app/Providers/AppServiceProvider.php`.** Dos cambios.

7.1 — Un `use` nuevo, en su lugar alfabético entre los `use App\…`:

```php
use App\Support\Acceso\SoloCuentasVigentes;
```

7.2 — En `boot()`, insertar justo ANTES de la línea `        // Pista 13 de la auditoría: los correos se arman con Markdown y`:

```php
        // Una cuenta desvinculada no existe para la autenticación: proveedor
        // de usuarios y tokens de Sanctum. Primero de todo, antes de que nada
        // resuelva un guard.
        SoloCuentasVigentes::registrar();

```

**Paso 8 — `app/Http/Controllers/Api/TokenTerrenoController.php`.** Reemplazar la línea

```php
            $usuario = User::query()->where('email', $datos['email'])->first();
```

por:

```php
            // `vigentes()`: esta consulta no pasa por el proveedor de usuarios.
            // Una cuenta desvinculada falla igual que un correo sin cuenta.
            $usuario = User::query()->vigentes()->where('email', $datos['email'])->first();
```

**Paso 9 — verde:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuentaDesvinculadaNoEntraTest.php'
bash "$S/verificar.sh" desvincular-funcionario 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TokenAppTerrenoTest.php tests/Feature/LlaveCanonicaDeCuentaTest.php tests/Feature/RestablecerContrasenaNeutroTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/CorreoDeRecuperacionEnColaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php tests/Feature/BroadcastingAuthConTokenComodinTest.php'
bash "$S/verificar.sh" desvincular-funcionario 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Acceso/SoloCuentasVigentes.php app/Models/User.php app/Http/Controllers/Api/TokenTerrenoController.php app/Providers/AppServiceProvider.php'
bash "$S/verificar.sh" desvincular-funcionario 1 './vendor/bin/pint --test app/Support/Acceso/SoloCuentasVigentes.php app/Models/User.php app/Http/Controllers/Api/TokenTerrenoController.php app/Providers/AppServiceProvider.php database/migrations/2026_11_18_090000_agregar_desvinculado_en_a_users.php tests/Feature/CuentaDesvinculadaNoEntraTest.php'
```

Esperado: los cuatro con `exit=0` (15 declaraciones en el archivo nuevo).

**Paso 10 — commit:**

```bash
git add -- tests/Feature/CuentaDesvinculadaNoEntraTest.php database/migrations/2026_11_18_090000_agregar_desvinculado_en_a_users.php docs/migraciones/2026-11-18-desvinculado-en.sql.txt app/Support/Acceso/SoloCuentasVigentes.php
git commit --only -- tests/Feature/CuentaDesvinculadaNoEntraTest.php database/migrations/2026_11_18_090000_agregar_desvinculado_en_a_users.php docs/migraciones/2026-11-18-desvinculado-en.sql.txt app/Support/Acceso/SoloCuentasVigentes.php app/Models/User.php app/Providers/AppServiceProvider.php app/Http/Controllers/Api/TokenTerrenoController.php -m "feat(acceso): una cuenta desvinculada no existe para ninguna puerta de autenticación"
```

**Aceptación:**

- Con la marca puesta y el rol y la contraseña intactos: `/login` y `/admin/login` no autentican, la recuperación responde el aviso neutro sin encolar correo, el testigo previo no restablece, `/api/terreno/token` responde el 422 de siempre, un Bearer previo recibe 401 y una sesión abierta queda como invitada.
- El nombre de la cuenta se sigue pudiendo leer.
- Los tests existentes de ingreso, recuperación y tokens siguen en verde sin editarse.

## Tarea 2: el permiso `desvincular_user`, el último administrador vigente y la dotación de turnos sin cuentas desvinculadas

**Archivos:**

- Nuevo: `tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php`
- Modificar: `app/Support/Permisos.php`
- Modificar: `config/filament-shield.php`
- Modificar: `database/seeders/RolesSeeder.php`
- Modificar: `app/Policies/UserPolicy.php`
- Modificar: `app/Filament/Resources/Turnos/Schemas/TurnoForm.php`
- Modificar (candado existente, a propósito): `tests/Feature/ShieldConservaLaNomenclaturaV3Test.php`

**Contrato:**

- `Permisos::DESVINCULAR_USUARIO = 'desvincular_user'`, en `Permisos::todos()` y en `filament-shield.custom_permissions`.
- `RolesSeeder` crea el permiso, NO lo da a ningún rol y lo revoca de operador, supervisor, jefatura y patrullero al re-sembrar. El administrador lo tiene por `Gate::before`.
- `UserPolicy::esElUltimoAdministrador()` cuenta sólo administradores vigentes.
- La dotación de un turno nuevo (`TurnoForm::patrullerosSinTurno()`) no ofrece cuentas desvinculadas, aunque conserven el rol patrullero.

**Paso 1 — el test, completo (crear `tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\Turnos\Schemas\TurnoForm;
use App\Models\User;
use App\Policies\UserPolicy;
use App\Support\Permisos;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * «Desvincular funcionario» es sólo del administrador. El administrador no
 * recibe permisos sembrados (los tiene todos por el `Gate::before` de Shield),
 * así que «sólo el administrador» significa: el permiso existe, ningún rol lo
 * tiene, y re-sembrar lo quita de quien lo hubiera recibido a mano.
 *
 * Y las dos invariantes que dependen de «cuenta vigente»: el último
 * administrador se cuenta entre los vigentes, y la dotación de un turno no
 * ofrece cuentas desvinculadas.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
});

it('el permiso está declarado en el código y en la configuración de Shield', function () {
    expect(Permisos::DESVINCULAR_USUARIO)->toBe('desvincular_user')
        ->and(Permisos::todos())->toContain('desvincular_user')
        ->and(config('filament-shield.custom_permissions'))->toContain('desvincular_user');
});

it('la siembra crea el permiso y no se lo da a ningún rol', function () {
    expect(Permission::query()->where('name', 'desvincular_user')->where('guard_name', 'web')->exists())->toBeTrue();

    foreach (Roles::todos() as $nombre) {
        expect(Role::where('name', $nombre)->sole()->hasPermissionTo('desvincular_user'))
            ->toBeFalse("{$nombre} no debería tener desvincular_user sembrado");
    }
});

it('el administrador lo tiene por el Gate::before y ningún otro rol lo tiene', function () {
    expect(usuarioConRol(Roles::ADMINISTRADOR)->can(Permisos::DESVINCULAR_USUARIO))->toBeTrue();

    foreach ([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::PATRULLERO] as $rol) {
        expect(usuarioConRol($rol)->can(Permisos::DESVINCULAR_USUARIO))->toBeFalse("{$rol} no debería poder desvincular");
    }
});

it('re-sembrar le quita el permiso a un rol que lo recibió a mano', function () {
    Role::where('name', Roles::SUPERVISOR)->sole()->givePermissionTo(Permisos::DESVINCULAR_USUARIO);

    $this->seed(RolesSeeder::class);

    expect(Role::where('name', Roles::SUPERVISOR)->sole()->hasPermissionTo(Permisos::DESVINCULAR_USUARIO))->toBeFalse();
});

it('el último administrador se cuenta entre las cuentas vigentes', function () {
    $vigente = usuarioConRol(Roles::ADMINISTRADOR);
    $otro = usuarioConRol(Roles::ADMINISTRADOR);

    expect(UserPolicy::esElUltimoAdministrador($vigente))->toBeFalse();

    // El otro conserva el rol pero quedó desvinculado: ya no cuenta.
    $otro->forceFill(['desvinculado_en' => now()])->save();

    expect(UserPolicy::esElUltimoAdministrador($vigente))->toBeTrue();
});

it('la dotación de un turno no ofrece una cuenta desvinculada aunque conserve el rol patrullero', function () {
    $vigente = usuarioConRol(Roles::PATRULLERO);
    $desvinculada = usuarioConRol(Roles::PATRULLERO);
    $desvinculada->forceFill(['desvinculado_en' => now()])->save();

    $ofrecidos = (new ReflectionMethod(TurnoForm::class, 'patrullerosSinTurno'))->invoke(null);

    expect(array_keys($ofrecidos))->toContain($vigente->id)->not->toContain($desvinculada->id);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php'
```

Esperado: falla (la constante `Permisos::DESVINCULAR_USUARIO` no existe; el último administrador y la dotación todavía cuentan a los desvinculados).

**Paso 3 — `app/Support/Permisos.php`.**

3.1 — Insertar justo ANTES de la línea `    /** @return list<string> */` que precede a `public static function todos(): array`:

```php
    /**
     * Desvincular a un funcionario que deja la municipalidad, y reincorporarlo:
     * inhabilita la cuenta, le quita roles y tokens y le cierra las sesiones
     * (`App\Support\Acceso\DesvinculacionDeFuncionario`). SÓLO administrador:
     * `RolesSeeder` no lo da a ningún rol y lo revoca de los demás, y la acción
     * exige además el ROL administrador -como «Interruptores del sistema»-,
     * así que tildarlo en otro rol en la pantalla de Roles no abre la puerta.
     */
    public const DESVINCULAR_USUARIO = 'desvincular_user';

```

3.2 — En `todos()`, insertar después de la línea `            self::REPRODUCIR_INCIDENTE_CERRADO,`:

```php
            self::DESVINCULAR_USUARIO,
```

**Paso 4 — `config/filament-shield.php`.** En `custom_permissions`, insertar después de la línea `        'reproducir_incidente_cerrado',`:

```php
        // Desvincular y reincorporar funcionarios desde «Usuarios»: sólo el
        // administrador (ningún rol lo recibe en RolesSeeder y la acción exige
        // además el rol). Acá, en App\Support\Permisos y en RolesSeeder.
        'desvincular_user',
```

**Paso 5 — `database/seeders/RolesSeeder.php`.** Tres cambios.

5.1 — En `run()`, insertar después de la línea `        Permission::firstOrCreate(['name' => 'access_panel_admin', 'guard_name' => 'web']);`:

```php

        // Desvincular y reincorporar funcionarios es sólo del administrador,
        // que lo tiene por el `Gate::before` de Shield: el permiso se crea
        // para que exista como casilla, pero no se le da a ningún rol (y
        // `revocarLoQueLasDecisionesProhiben()` lo quita de los demás).
        Permission::firstOrCreate(['name' => Permisos::DESVINCULAR_USUARIO, 'guard_name' => 'web']);
```

5.2 — En `revocarLoQueLasDecisionesProhiben()`, insertar después de la línea `        $despachar = [Permisos::DESPACHAR_INCIDENTE];`:

```php
        // Desvincular funcionarios es sólo del administrador (decisión del
        // dueño, 2026-11-17).
        $desvincular = [Permisos::DESVINCULAR_USUARIO];
```

5.3 — Reemplazar las cuatro líneas del arreglo `$prohibidos`:

```php
            Roles::OPERADOR => [...$borrado, ...$bitacora, ...$widgetArcop],
            Roles::SUPERVISOR => [...$borrado, ...$bitacora],
            Roles::JEFATURA => [...$borrado, ...$despachar],
            Roles::PATRULLERO => [...$borrado, ...$bitacora, ...$widgetArcop],
```

por:

```php
            Roles::OPERADOR => [...$borrado, ...$bitacora, ...$widgetArcop, ...$desvincular],
            Roles::SUPERVISOR => [...$borrado, ...$bitacora, ...$desvincular],
            Roles::JEFATURA => [...$borrado, ...$despachar, ...$desvincular],
            Roles::PATRULLERO => [...$borrado, ...$bitacora, ...$widgetArcop, ...$desvincular],
```

**Paso 6 — `app/Policies/UserPolicy.php`.** En `esElUltimoAdministrador()`, reemplazar:

```php
        return User::role(Roles::ADMINISTRADOR)
            ->whereKeyNot($usuario->getKey())
            ->doesntExist();
```

por:

```php
        // Sólo cuentan los administradores VIGENTES: uno desvinculado no puede
        // entrar, así que no administra nada aunque conservara el rol.
        return User::role(Roles::ADMINISTRADOR)
            ->vigentes()
            ->whereKeyNot($usuario->getKey())
            ->doesntExist();
```

**Paso 7 — `app/Filament/Resources/Turnos/Schemas/TurnoForm.php`.** En `patrullerosSinTurno()`, reemplazar:

```php
        return User::query()
            ->role(Roles::PATRULLERO)
```

por:

```php
        // `vigentes()`: una cuenta desvinculada no se ofrece para un turno,
        // aunque el rol le hubiera quedado por otro camino.
        return User::query()
            ->vigentes()
            ->role(Roles::PATRULLERO)
```

**Paso 8 — el candado de la lista de claves, `tests/Feature/ShieldConservaLaNomenclaturaV3Test.php`.** Es el único test existente que este plan edita, y sólo así: en `permisosV3DelPanelAdmin()`, insertar después de la línea `        'despachar_incidente',`:

```php
        'desvincular_user',
```

y en el docblock de esa función cambiar `Las 219 claves que genera Shield con el código al 2026-10-16` por `Las 220 claves que genera Shield con el código al 2026-11-18`.

**Paso 9 — verde:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php'
bash "$S/verificar.sh" desvincular-funcionario 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PermisosPersonalizadosDeclaradosTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/EscaladaDePrivilegiosUsuariosTest.php tests/Feature/AperturaDeTurnoDesdeElPanelTest.php tests/Feature/SelectoresCortosSonNativosTest.php tests/Feature/GateBeforeUnicoTest.php'
bash "$S/verificar.sh" desvincular-funcionario 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Permisos.php app/Policies/UserPolicy.php app/Filament/Resources/Turnos/Schemas/TurnoForm.php database/seeders/RolesSeeder.php'
bash "$S/verificar.sh" desvincular-funcionario 2 './vendor/bin/pint --test app/Support/Permisos.php config/filament-shield.php database/seeders/RolesSeeder.php app/Policies/UserPolicy.php app/Filament/Resources/Turnos/Schemas/TurnoForm.php tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php'
```

Esperado: los cuatro con `exit=0` (6 declaraciones en el archivo nuevo).

**Paso 10 — commit:**

```bash
git add -- tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php
git commit --only -- tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php app/Support/Permisos.php config/filament-shield.php database/seeders/RolesSeeder.php app/Policies/UserPolicy.php app/Filament/Resources/Turnos/Schemas/TurnoForm.php -m "feat(usuarios): permiso para desvincular, último administrador entre vigentes y dotación sin cuentas desvinculadas"
```

**Aceptación:**

- `desvincular_user` existe tras sembrar; ningún rol lo tiene; el administrador pasa `can()`; re-sembrar lo quita del supervisor.
- Un administrador desvinculado no cuenta para «último administrador».
- La dotación de turnos no ofrece desvinculados.
- Los candados de Shield siguen en verde (con la clave nueva en la lista).

## Tarea 3: el servicio `DesvinculacionDeFuncionario`: desvincular todo o nada, y reincorporar sin devolver nada

**Archivos:**

- Nuevo: `tests/Feature/DesvincularFuncionarioTest.php`
- Nuevo: `app/Support/Acceso/DesvinculacionDeFuncionario.php`

**Contrato:**

- `DesvinculacionDeFuncionario::puede(?User $quien): bool`: rol administrador Y permiso `desvincular_user`.
- `DesvinculacionDeFuncionario::motivoValido(string $motivo): bool`: no vacío, ≤ 200 caracteres, sin `@` (las mismas reglas de `revocarTerreno`).
- `DesvinculacionDeFuncionario::turnoAbiertoDe(User $cuenta): ?string`: el código del móvil del turno abierto donde figura (o `#<id del turno>` si no tiene móvil), o null.
- `desvincular(User $cuenta, User $quien, string $motivo, bool $confirmaElTurnoAbierto = false): array{roles_quitados: int, permisos_directos_quitados: int, tokens_revocados: int, sesiones_web_cerradas: int|null, movil_del_turno_abierto: string|null}`. Rechazos con `abort()` (como `revocarAccesoDeTerreno()`): 403 si quien actúa no puede o es la propia cuenta; 422 por motivo inválido, por último administrador vigente o por turno abierto sin confirmar; 409 si ya estaba desvinculada.
- Dentro de UNA transacción, con la fila bloqueada: quita todos los roles y permisos directos; llama a `CorteDeAccesoPorCambioDeRoles::alCambiarRoles($cuenta, $rolesDeAntes, [], $motivo)` (sello, tokens de terreno, traza del cambio de roles, sockets tras el commit); si la cuenta no tenía roles, sella y deja pedido el corte de sockets ella misma; borra TODOS los tokens de Sanctum; borra las sesiones web si el driver es `database` (si no, `sesiones_web_cerradas` es null y vale el sello); borra el testigo de recuperación pendiente; rota la contraseña a un valor aleatorio y el `remember_token`; pone `desvinculado_en`; deja la traza `activity('seguridad')` «Funcionario desvinculado» con quién (`causedBy`), a quién (`performedOn`), el motivo y los conteos. Sin correos ni nombres en las propiedades.
- El turno abierto NO se toca.
- `reincorporar(User $cuenta, User $quien, string $motivo): array{roles_retirados: int, tokens_revocados: int}`: 403 si no puede, 422 por motivo, 409 si la cuenta no está desvinculada. Quita cualquier rol, permiso directo o token que se hubiera colado, pone `desvinculado_en = null` y deja la traza «Funcionario reincorporado». NO devuelve roles ni tokens ni contraseña.

**Paso 1 — el test, completo (crear `tests/Feature/DesvincularFuncionarioTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoTurno;
use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Acceso\DesvinculacionDeFuncionario;
use App\Support\Permisos;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Laravel\Sanctum\PersonalAccessToken;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Pusher\Pusher;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;
use Symfony\Component\HttpKernel\Exception\HttpException;

uses(RefreshDatabase::class);

/*
 * «Desvincular funcionario» (decisión del dueño, 2026-11-17): una sola acción
 * para cuando una persona deja la municipalidad. La cuenta queda inhabilitada
 * sin borrarse, sin roles, sin permisos directos, sin tokens, con el corte de
 * sesiones sellado y con otra contraseña. «Reincorporar» sólo quita la
 * inhabilitación: no devuelve nada.
 *
 * Acá se ejercita el servicio real (es `final`: no se reemplaza por un doble).
 * Que la marca cierra cada puerta lo cobra CuentaDesvinculadaNoEntraTest; el
 * panel, DesvincularDesdeElPanelTest.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('broadcasting.default', 'null');

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->funcionario = User::factory()->create([
        'name' => 'Rosa Funcionaria',
        'email' => 'rosa.funcionaria@seguridad.test',
        'password' => Hash::make('Password123!'),
    ]);
    $this->funcionario->assignRole(Roles::PATRULLERO);

    // Quien actúa tiene la sesión: `CorteDeAccesoPorCambioDeRoles` firma su
    // traza con `auth()->user()`.
    $this->actingAs($this->admin);

    $this->servicio = app(DesvinculacionDeFuncionario::class);

    $this->trazaDe = fn (string $descripcion): Activity => Activity::query()->where('description', $descripcion)->sole();

    $this->enTurnoAbierto = function (User $patrullero): array {
        $operador = User::factory()->create();
        $operador->assignRole(Roles::OPERADOR);
        $vehiculo = Vehiculo::factory()->create();

        return [Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $operador), $vehiculo];
    };
});

it('desvincular deja la cuenta inhabilitada, sin roles, sin permisos directos, sin tokens y con otra contraseña', function () {
    $this->funcionario->givePermissionTo(Permisos::VER_CAPAS_DEL_MAPA);
    $this->funcionario->createToken('app-terreno', ['terreno']);
    $this->funcionario->createToken('integracion', ['*']);
    $hashDeAntes = $this->funcionario->password;

    $resultado = $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    $cuenta = $this->funcionario->fresh();

    expect($cuenta)->not->toBeNull()
        ->and($cuenta->estaDesvinculado())->toBeTrue()
        ->and($cuenta->name)->toBe('Rosa Funcionaria')
        ->and($cuenta->roles()->count())->toBe(0)
        ->and($cuenta->permissions()->count())->toBe(0)
        ->and($cuenta->tokens()->count())->toBe(0)
        ->and($cuenta->password)->not->toBe($hashDeAntes)
        ->and(Hash::check('Password123!', $cuenta->password))->toBeFalse()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta))->toBeInt()
        ->and($resultado)->toBe([
            'roles_quitados' => 1,
            'permisos_directos_quitados' => 1,
            'tokens_revocados' => 2,
            'sesiones_web_cerradas' => null,
            'movil_del_turno_abierto' => null,
        ]);
});

it('no toca los roles, los tokens ni la contraseña de nadie más', function () {
    $otro = User::factory()->create(['password' => Hash::make('Password123!')]);
    $otro->assignRole(Roles::PATRULLERO);
    $ajeno = $otro->createToken('app-terreno', ['terreno']);

    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect($otro->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO])
        ->and($otro->fresh()->estaDesvinculado())->toBeFalse()
        ->and(Hash::check('Password123!', $otro->fresh()->password))->toBeTrue()
        ->and(PersonalAccessToken::query()->pluck('id')->all())->toBe([$ajeno->accessToken->id]);
});

it('la traza dice quién, a quién, el motivo y los conteos, sin correos ni nombres', function () {
    $this->funcionario->createToken('app-terreno', ['terreno']);

    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    $traza = ($this->trazaDe)(DesvinculacionDeFuncionario::TRAZA_DE_DESVINCULACION);
    $propiedades = (string) json_encode($traza->properties);

    expect($traza->log_name)->toBe('seguridad')
        ->and($traza->causer_id)->toBe($this->admin->id)
        ->and($traza->subject_id)->toBe($this->funcionario->id)
        ->and($traza->created_at)->not->toBeNull()
        ->and($traza->properties['motivo'])->toBe('término de contrato')
        ->and($traza->properties['roles_quitados'])->toBe(1)
        ->and($traza->properties['permisos_directos_quitados'])->toBe(0)
        ->and($traza->properties['tokens_revocados'])->toBe(1)
        ->and($traza->properties['corte_sellado'])->toBeTrue()
        ->and($traza->properties['movil_del_turno_abierto'])->toBeNull()
        ->and($propiedades)->not->toContain('@')
        ->and($propiedades)->not->toContain('Rosa')
        ->and($propiedades)->not->toContain($this->admin->name);

    // El cambio de roles deja además su propia traza, la de siempre.
    $deRoles = ($this->trazaDe)('Sesiones cerradas por cambio de roles');

    expect($deRoles->properties['roles_antes'])->toBe([Roles::PATRULLERO])
        ->and($deRoles->properties['roles_despues'])->toBe([])
        ->and((string) json_encode($deRoles->properties))->not->toContain('@');
});

it('una cuenta sin roles también queda con el corte sellado', function () {
    $sinRoles = User::factory()->create();

    $resultado = $this->servicio->desvincular($sinRoles, $this->admin, 'cuenta creada por error');

    expect($sinRoles->fresh()->estaDesvinculado())->toBeTrue()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($sinRoles->fresh()))->toBeInt()
        ->and($resultado['roles_quitados'])->toBe(0);
});

it('las conexiones en vivo se cortan una sola vez y después de confirmar, con la cuenta ya desvinculada', function () {
    $visto = [];

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')
        ->once()
        ->with((string) $this->funcionario->id)
        ->andReturnUsing(function () use (&$visto): object {
            // Nivel 1 = sólo la transacción que envuelve al test: la de la
            // desvinculación ya se confirmó.
            $visto = [
                'nivel' => DB::transactionLevel(),
                'desvinculada' => $this->funcionario->fresh()->estaDesvinculado(),
            ];

            return (object) [];
        });
    Broadcast::extend('reverb-doble-de-la-desvinculacion', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-de-la-desvinculacion', ['driver' => 'reverb-doble-de-la-desvinculacion']);
    config()->set('broadcasting.default', 'reverb-doble-de-la-desvinculacion');
    Broadcast::forgetDrivers();

    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect($visto)->toBe(['nivel' => 1, 'desvinculada' => true]);
});

it('el Bearer que tenía recibe 401 y su sesión abierta queda fuera', function () {
    $credencial = $this->funcionario->createToken('app-terreno', ['terreno'])->plainTextToken;

    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect(PersonalAccessToken::findToken($credencial))->toBeNull();

    app('auth')->forgetGuards();
    $this->getJson('/api/patrullero/turno', ['Authorization' => "Bearer {$credencial}"])->assertUnauthorized();

    // La sesión web que tenía abierta: su id bajo la llave del guard.
    app('auth')->forgetGuards();
    session()->put(Auth::guard('web')->getName(), $this->funcionario->id);
    app('auth')->forgetGuards();

    expect(Auth::guard('web')->check())->toBeFalse();
});

it('con el driver de sesiones en la base, borra y cuenta sus sesiones web', function () {
    DB::table('sessions')->insert([
        ['id' => 'sesion-de-la-funcionaria', 'user_id' => $this->funcionario->id, 'ip_address' => null, 'user_agent' => null, 'payload' => '', 'last_activity' => time()],
        ['id' => 'sesion-del-administrador', 'user_id' => $this->admin->id, 'ip_address' => null, 'user_agent' => null, 'payload' => '', 'last_activity' => time()],
    ]);
    config()->set('session.driver', 'database');

    $resultado = $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    config()->set('session.driver', 'array');

    expect($resultado['sesiones_web_cerradas'])->toBe(1)
        ->and(DB::table('sessions')->pluck('id')->all())->toBe(['sesion-del-administrador']);
});

it('borra el enlace de recuperación que tuviera pendiente', function () {
    Password::createToken($this->funcionario);

    expect(DB::table('password_reset_tokens')->where('email', $this->funcionario->email)->exists())->toBeTrue();

    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect(DB::table('password_reset_tokens')->where('email', $this->funcionario->email)->exists())->toBeFalse();
});

it('nadie se desvincula a sí mismo', function () {
    expect(fn () => $this->servicio->desvincular($this->admin, $this->admin, 'me voy'))
        ->toThrow(HttpException::class);

    expect($this->admin->fresh()->estaDesvinculado())->toBeFalse()
        ->and($this->admin->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('quien no es administrador recibe 403 aunque llegue hasta la lógica, también con el permiso tildado en su rol', function () {
    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);
    $this->funcionario->createToken('app-terreno', ['terreno']);

    $intento = fn () => $this->servicio->desvincular($this->funcionario, $supervisor->fresh(), 'término de contrato');

    expect($intento)->toThrow(HttpException::class);

    Role::where('name', Roles::SUPERVISOR)->sole()->givePermissionTo(Permisos::DESVINCULAR_USUARIO);

    expect(DesvinculacionDeFuncionario::puede($supervisor->fresh()))->toBeFalse()
        ->and($intento)->toThrow(HttpException::class);

    try {
        $intento();
    } catch (HttpException $rechazo) {
        expect($rechazo->getStatusCode())->toBe(403);
    }

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse()
        ->and($this->funcionario->fresh()->hasRole(Roles::PATRULLERO))->toBeTrue()
        ->and($this->funcionario->tokens()->count())->toBe(1)
        ->and(Activity::query()->where('description', DesvinculacionDeFuncionario::TRAZA_DE_DESVINCULACION)->exists())->toBeFalse();
});

it('no deja al sistema sin un administrador vigente', function () {
    // Por la interfaz no se llega acá (quien actúa es un administrador vigente
    // y no es el objetivo). Defensa en profundidad: quien actúa conserva el rol
    // pero ya no está vigente, y el objetivo es el único administrador vigente.
    $unico = User::factory()->create();
    $unico->assignRole(Roles::ADMINISTRADOR);
    $this->admin->forceFill(['desvinculado_en' => now()])->save();

    expect(fn () => $this->servicio->desvincular($unico, $this->admin->fresh(), 'término de contrato'))
        ->toThrow(HttpException::class, 'último administrador');

    expect($unico->fresh()->estaDesvinculado())->toBeFalse()
        ->and($unico->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('un administrador que no es el último sí se puede desvincular', function () {
    $otroAdmin = User::factory()->create();
    $otroAdmin->assignRole(Roles::ADMINISTRADOR);

    $this->servicio->desvincular($otroAdmin, $this->admin, 'término de contrato');

    expect($otroAdmin->fresh()->estaDesvinculado())->toBeTrue()
        ->and($otroAdmin->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeFalse();
});

it('si figura en un turno abierto exige la confirmación, y con ella desvincula sin cerrar el turno', function () {
    [$turno, $vehiculo] = ($this->enTurnoAbierto)($this->funcionario);

    expect(DesvinculacionDeFuncionario::turnoAbiertoDe($this->funcionario))->toBe($vehiculo->codigo);

    expect(fn () => $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato'))
        ->toThrow(HttpException::class, $vehiculo->codigo);

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse()
        ->and($this->funcionario->fresh()->hasRole(Roles::PATRULLERO))->toBeTrue();

    $resultado = $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato', true);

    expect($resultado['movil_del_turno_abierto'])->toBe($vehiculo->codigo)
        ->and($this->funcionario->fresh()->estaDesvinculado())->toBeTrue()
        ->and($turno->fresh()->estado)->toBe(EstadoTurno::Abierto)
        ->and($turno->ocupantes()->count())->toBe(1)
        // El historial del turno sigue resolviendo su nombre.
        ->and($turno->ocupantes()->with('user')->sole()->user?->name)->toBe('Rosa Funcionaria')
        ->and(($this->trazaDe)(DesvinculacionDeFuncionario::TRAZA_DE_DESVINCULACION)->properties['movil_del_turno_abierto'])->toBe($vehiculo->codigo);
});

it('sin turno abierto no hay nada que confirmar', function () {
    expect(DesvinculacionDeFuncionario::turnoAbiertoDe($this->funcionario))->toBeNull();
});

it('el motivo es obligatorio, de hasta 200 caracteres y sin correos, también sin pasar por el formulario', function (string $motivo) {
    expect(fn () => $this->servicio->desvincular($this->funcionario, $this->admin, $motivo))
        ->toThrow(HttpException::class);

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse();
})->with([
    'vacío' => [''],
    'sólo espacios' => ['   '],
    'con un correo' => ['lo pidió jefe@muni.cl'],
    'más de 200 caracteres' => [str_repeat('a', 201)],
]);

it('desvincular dos veces la misma cuenta se rechaza y no duplica la traza', function () {
    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect(fn () => $this->servicio->desvincular($this->funcionario->fresh(), $this->admin, 'otra vez'))
        ->toThrow(HttpException::class);

    expect(Activity::query()->where('description', DesvinculacionDeFuncionario::TRAZA_DE_DESVINCULACION)->count())->toBe(1);
});

it('si algo falla a mitad de camino, nada cambia', function () {
    $this->funcionario->createToken('app-terreno', ['terreno']);

    // Falla la última escritura: la que pone la marca.
    User::saving(function (User $usuario): void {
        if ($usuario->isDirty('desvinculado_en')) {
            throw new RuntimeException('No se pudo marcar la cuenta (fallo simulado).');
        }
    });

    expect(fn () => $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato'))
        ->toThrow(RuntimeException::class, 'No se pudo marcar la cuenta (fallo simulado).');

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse()
        ->and($this->funcionario->fresh()->hasRole(Roles::PATRULLERO))->toBeTrue()
        ->and($this->funcionario->tokens()->count())->toBe(1)
        ->and(Hash::check('Password123!', $this->funcionario->fresh()->password))->toBeTrue()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->funcionario->fresh()))->toBeNull()
        ->and(Activity::query()->where('log_name', 'seguridad')->count())->toBe(0);
});

/*
 * Reincorporar.
 */
it('reincorporar quita la inhabilitación sin devolver roles, tokens ni la contraseña', function () {
    $this->funcionario->createToken('app-terreno', ['terreno']);
    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    $resultado = $this->servicio->reincorporar($this->funcionario->fresh(), $this->admin, 'vuelve con un contrato nuevo');

    $cuenta = $this->funcionario->fresh();

    expect($cuenta->estaDesvinculado())->toBeFalse()
        ->and($cuenta->roles()->count())->toBe(0)
        ->and($cuenta->permissions()->count())->toBe(0)
        ->and($cuenta->tokens()->count())->toBe(0)
        ->and(Hash::check('Password123!', $cuenta->password))->toBeFalse()
        ->and($resultado)->toBe(['roles_retirados' => 0, 'tokens_revocados' => 0])
        // Vuelve a existir para la autenticación (y restablece su contraseña).
        ->and(Auth::guard('web')->getProvider()->retrieveById($cuenta->id)?->getAuthIdentifier())->toBe($cuenta->id);

    $traza = ($this->trazaDe)(DesvinculacionDeFuncionario::TRAZA_DE_REINCORPORACION);

    expect($traza->log_name)->toBe('seguridad')
        ->and($traza->causer_id)->toBe($this->admin->id)
        ->and($traza->subject_id)->toBe($cuenta->id)
        ->and($traza->properties['motivo'])->toBe('vuelve con un contrato nuevo')
        ->and((string) json_encode($traza->properties))->not->toContain('@');
});

it('reincorporar retira un rol o un token que se hubiera colado mientras estaba desvinculada', function () {
    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');
    $this->funcionario->fresh()->assignRole(Roles::OPERADOR);
    $this->funcionario->fresh()->createToken('integracion', ['*']);

    $resultado = $this->servicio->reincorporar($this->funcionario->fresh(), $this->admin, 'vuelve con un contrato nuevo');

    expect($resultado)->toBe(['roles_retirados' => 1, 'tokens_revocados' => 1])
        ->and($this->funcionario->fresh()->roles()->count())->toBe(0)
        ->and($this->funcionario->fresh()->tokens()->count())->toBe(0);
});

it('sólo un administrador reincorpora, con motivo, y sólo a una cuenta desvinculada', function () {
    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);
    $this->servicio->desvincular($this->funcionario, $this->admin, 'término de contrato');

    expect(fn () => $this->servicio->reincorporar($this->funcionario->fresh(), $supervisor, 'vuelve'))
        ->toThrow(HttpException::class)
        ->and(fn () => $this->servicio->reincorporar($this->funcionario->fresh(), $this->admin, ''))
        ->toThrow(HttpException::class)
        ->and(fn () => $this->servicio->reincorporar($this->funcionario->fresh(), $this->admin, 'lo pidió jefe@muni.cl'))
        ->toThrow(HttpException::class);

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeTrue();

    $vigente = User::factory()->create();

    expect(fn () => $this->servicio->reincorporar($vigente, $this->admin, 'no estaba desvinculada'))
        ->toThrow(HttpException::class);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DesvincularFuncionarioTest.php'
```

Esperado: falla (la clase `App\Support\Acceso\DesvinculacionDeFuncionario` no existe).

**Paso 3 — el servicio (crear `app/Support/Acceso/DesvinculacionDeFuncionario.php`):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Acceso;

use App\Models\TurnoOcupante;
use App\Models\User;
use App\Policies\UserPolicy;
use App\Support\CorteDeAccesoPorCambioDeRoles;
use App\Support\CorteDeConexionesEnVivo;
use App\Support\Permisos;
use App\Support\Roles;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Str;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\RescateDeCuenta;

/**
 * «Desvincular funcionario»: lo que se hace con una cuenta cuando la persona
 * deja la municipalidad, en una sola acción y todo o nada.
 *
 * La cuenta NO se borra: queda inhabilitada (`users.desvinculado_en`). Su
 * nombre sigue resolviéndose en la auditoría, los incidentes, los turnos y los
 * procedimientos, y sus datos personales no se tocan: la supresión va por el
 * flujo ARCOP (Ley 21.719), que es otro acto, con otra base y otro registro.
 *
 * Qué cierra, dentro de una transacción:
 *
 * - sus roles y sus permisos directos, pasando por
 *   `CorteDeAccesoPorCambioDeRoles` (sello del corte de sesiones, tokens de
 *   terreno, traza del cambio de roles y, tras el commit, sus WebSockets);
 * - TODOS sus tokens de Sanctum, no sólo los de terreno;
 * - sus sesiones web guardadas en la base, cuando el driver lo permite (con
 *   otro driver no se pueden recorrer por usuario y vale el sello);
 * - el enlace de recuperación que tuviera pendiente;
 * - su contraseña, que se rota a un valor aleatorio que nadie conoce: un hash
 *   viejo filtrado no sirve si la persona se reincorpora.
 *
 * Y la marca: desde ahí, para la autenticación la cuenta no existe
 * (`SoloCuentasVigentes`).
 *
 * El turno abierto donde figure NO se cierra: lo cierra la central. Sin rol y
 * sin tokens la persona ya no lo opera; cerrar un turno ajeno desde acá
 * saltaría el odómetro, los incidentes en curso y el traspaso.
 *
 * «Reincorporar» sólo quita la marca. No devuelve roles (se asignan a mano en
 * Usuarios) ni tokens ni contraseña (la persona la restablece desde el
 * ingreso).
 *
 * Vector que cubre: que quien no debe (cualquier rol que no sea administrador,
 * un POST armado a mano) inhabilite cuentas, que alguien se inhabilite a sí
 * mismo o deje al sistema sin administrador, y que la traza lleve datos
 * personales. Por eso los candados van acá y no sólo en el botón.
 *
 * Las trazas van a `activity('seguridad')` con quién (`causedBy`), a quién
 * (`performedOn`), el motivo y conteos: nunca un correo, un nombre ni un token.
 */
final class DesvinculacionDeFuncionario
{
    public const TRAZA_DE_DESVINCULACION = 'Funcionario desvinculado';

    public const TRAZA_DE_REINCORPORACION = 'Funcionario reincorporado';

    /** El mismo tope de `terreno:revocar-tokens --motivo`: el motivo viaja a su log. */
    public const TOPE_DEL_MOTIVO = 200;

    public const MOTIVO_INVALIDO = 'El motivo es obligatorio, de hasta 200 caracteres y sin correos.';

    public function __construct(
        private readonly CorteDeAccesoPorCambioDeRoles $corte,
        private readonly CorteDeConexionesEnVivo $conexionesEnVivo,
    ) {}

    /**
     * Sólo el administrador. Se exige el ROL además del permiso: el
     * administrador pasa cualquier permiso por el `Gate::before` de Shield, y
     * un permiso tildado a mano en otro rol no debe alcanzar para esto.
     */
    public static function puede(?User $quien): bool
    {
        return $quien !== null
            && $quien->hasRole(Roles::ADMINISTRADOR)
            && $quien->can(Permisos::DESVINCULAR_USUARIO);
    }

    /** No vacío, hasta 200 caracteres y sin correos: va a la bitácora y al log. */
    public static function motivoValido(string $motivo): bool
    {
        return $motivo !== ''
            && mb_strlen($motivo) <= self::TOPE_DEL_MOTIVO
            && ! str_contains($motivo, '@');
    }

    /**
     * El móvil del turno ABIERTO donde figura la cuenta, o null si no está en
     * ninguno. Si el turno no tiene móvil vigente, su número (`#12`).
     */
    public static function turnoAbiertoDe(User $cuenta): ?string
    {
        $ocupante = TurnoOcupante::query()
            ->with('turno')
            ->where('user_id', $cuenta->getKey())
            ->where('turno_abierto', true)
            ->first();

        if ($ocupante === null) {
            return null;
        }

        $codigo = $ocupante->turno?->vehiculoActual()?->codigo;

        return is_string($codigo) && $codigo !== '' ? $codigo : '#'.$ocupante->turno_id;
    }

    /**
     * @return array{roles_quitados: int, permisos_directos_quitados: int, tokens_revocados: int, sesiones_web_cerradas: int|null, movil_del_turno_abierto: string|null}
     */
    public function desvincular(User $cuenta, User $quien, string $motivo, bool $confirmaElTurnoAbierto = false): array
    {
        abort_unless(self::puede($quien), 403);
        // Como la edición de la cuenta propia en `UserPolicy`: quien actúa no
        // es también el objeto de la acción.
        abort_if($cuenta->is($quien), 403, 'No puedes desvincular tu propia cuenta.');

        $motivo = trim($motivo);

        abort_unless(self::motivoValido($motivo), 422, self::MOTIVO_INVALIDO);

        return DB::transaction(function () use ($cuenta, $quien, $motivo, $confirmaElTurnoAbierto): array {
            // La fila bloqueada: dos administradores a la vez no desvinculan
            // dos veces ni dejan dos trazas.
            $bloqueada = User::query()->whereKey($cuenta->getKey())->lockForUpdate()->firstOrFail();

            abort_if($bloqueada->estaDesvinculado(), 409, 'La cuenta ya está desvinculada.');
            abort_if(
                UserPolicy::esElUltimoAdministrador($bloqueada),
                422,
                'No se puede desvincular al último administrador: el sistema quedaría sin nadie que lo administre.',
            );

            $movil = self::turnoAbiertoDe($bloqueada);

            abort_if(
                $movil !== null && ! $confirmaElTurnoAbierto,
                422,
                "Está en el turno abierto del móvil {$movil}: confirma que la central se hará cargo de ese turno.",
            );

            $rolesDeAntes = $bloqueada->roles()->pluck('name')->all();
            $permisosDirectos = $bloqueada->permissions()->count();
            $tokensDeAntes = $bloqueada->tokens()->count();

            $bloqueada->syncRoles([]);
            $bloqueada->syncPermissions([]);

            // El MISMO camino de un cambio de roles: sella el corte, revoca los
            // tokens de terreno con el comando de siempre, deja su traza y
            // corta los WebSockets después de confirmar.
            $corte = $this->corte->alCambiarRoles($bloqueada, $rolesDeAntes, [], $motivo);

            if (! $corte['cambiaron']) {
                // Sin roles que quitar ese servicio no hace nada: el sello y el
                // corte de sockets se piden acá.
                $this->sellarElCorte($bloqueada);
            }

            // Todos los tokens, no sólo los de terreno.
            $bloqueada->tokens()->delete();

            $sesionesCerradas = self::cerrarSesionesWeb($bloqueada);

            Password::broker()->deleteToken($bloqueada);

            // Contraseña aleatoria que nadie conoce (el cast `hashed` la
            // guarda hasheada) y la marca. El gancho `updated` del modelo
            // revocaría los tokens al rotar la contraseña: ya no queda ninguno.
            $bloqueada->forceFill([
                'password' => Str::random(40),
                'remember_token' => Str::random(60),
                'desvinculado_en' => now(),
            ])->save();

            $resultado = [
                'roles_quitados' => count($rolesDeAntes),
                'permisos_directos_quitados' => $permisosDirectos,
                'tokens_revocados' => $tokensDeAntes - $bloqueada->tokens()->count(),
                'sesiones_web_cerradas' => $sesionesCerradas,
                'movil_del_turno_abierto' => $movil,
            ];

            activity('seguridad')
                ->causedBy($quien)
                ->performedOn($bloqueada)
                ->withProperties([
                    'motivo' => $motivo,
                    ...$resultado,
                    'corte_sellado' => true,
                ])
                ->log(self::TRAZA_DE_DESVINCULACION);

            return $resultado;
        });
    }

    /**
     * @return array{roles_retirados: int, tokens_revocados: int}
     */
    public function reincorporar(User $cuenta, User $quien, string $motivo): array
    {
        abort_unless(self::puede($quien), 403);

        $motivo = trim($motivo);

        abort_unless(self::motivoValido($motivo), 422, self::MOTIVO_INVALIDO);

        return DB::transaction(function () use ($cuenta, $quien, $motivo): array {
            $bloqueada = User::query()->whereKey($cuenta->getKey())->lockForUpdate()->firstOrFail();

            abort_unless($bloqueada->estaDesvinculado(), 409, 'La cuenta no está desvinculada.');

            // Reincorporar NO devuelve nada. Si mientras estuvo desvinculada se
            // le coló un rol, un permiso o un token por otro camino, se retira:
            // la cuenta vuelve vacía y los roles se asignan a mano, a la vista.
            $rolesColados = $bloqueada->roles()->count();
            $tokensColados = $bloqueada->tokens()->count();

            $bloqueada->syncRoles([]);
            $bloqueada->syncPermissions([]);
            $bloqueada->tokens()->delete();

            $bloqueada->forceFill(['desvinculado_en' => null])->save();

            $resultado = ['roles_retirados' => $rolesColados, 'tokens_revocados' => $tokensColados];

            activity('seguridad')
                ->causedBy($quien)
                ->performedOn($bloqueada)
                ->withProperties(['motivo' => $motivo, ...$resultado])
                ->log(self::TRAZA_DE_REINCORPORACION);

            return $resultado;
        });
    }

    /**
     * El sello del corte de sesiones para una cuenta que no tenía roles (con
     * roles lo pone `CorteDeAccesoPorCambioDeRoles`). Mismo dato y mismo orden:
     * el instante sale de `CerrarSesionesRevocadas::microsegundos()`, que es
     * quien después lo compara, y los WebSockets se cortan tras el commit.
     */
    private function sellarElCorte(User $cuenta): void
    {
        $cuenta->forceFill([
            RescateDeCuenta::COLUMNA_DE_CORTE => CerrarSesionesRevocadas::microsegundos(now()),
        ])->save();

        DB::afterCommit(function () use ($cuenta): void {
            $this->conexionesEnVivo->cortar($cuenta);
        });
    }

    /**
     * Borra las sesiones web de la cuenta cuando viven en la base
     * (`SESSION_DRIVER=database`) y dice cuántas eran. Con otro driver no se
     * pueden recorrer por usuario: devuelve null y las cierra el sello del
     * corte en su siguiente petición.
     */
    private static function cerrarSesionesWeb(User $cuenta): ?int
    {
        if (config('session.driver') !== 'database') {
            return null;
        }

        $conexion = config('session.connection');
        $tabla = config('session.table');

        return DB::connection(is_string($conexion) && $conexion !== '' ? $conexion : null)
            ->table(is_string($tabla) && $tabla !== '' ? $tabla : 'sessions')
            ->where('user_id', $cuenta->getKey())
            ->delete();
    }
}
```

**Paso 4 — verde:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DesvincularFuncionarioTest.php'
bash "$S/verificar.sh" desvincular-funcionario 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuentaDesvinculadaNoEntraTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/Auditoria/HRotarContrasenaRevocaTokensDeTerrenoTest.php'
bash "$S/verificar.sh" desvincular-funcionario 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Acceso/DesvinculacionDeFuncionario.php'
bash "$S/verificar.sh" desvincular-funcionario 3 './vendor/bin/pint --test app/Support/Acceso/DesvinculacionDeFuncionario.php tests/Feature/DesvincularFuncionarioTest.php'
bash "$S/verificar.sh" desvincular-funcionario 3 'test -z "$(git diff --name-only <<BASE>> -- app/Support/CorteDeAccesoPorCambioDeRoles.php app/Support/CorteDeConexionesEnVivo.php)"'
```

Esperado: los cinco con `exit=0` (el test nuevo tiene 20 declaraciones; la del motivo corre 4 veces, una por caso). El último comprueba que el servicio de corte por roles se REUSA sin modificarlo.

**Paso 5 — commit:**

```bash
git add -- tests/Feature/DesvincularFuncionarioTest.php app/Support/Acceso/DesvinculacionDeFuncionario.php
git commit --only -- tests/Feature/DesvincularFuncionarioTest.php app/Support/Acceso/DesvinculacionDeFuncionario.php -m "feat(usuarios): desvincular a un funcionario cierra todo su acceso y reincorporarlo no devuelve nada"
```

**Aceptación:**

- Tras desvincular: marca puesta, 0 roles, 0 permisos directos, 0 tokens, contraseña distinta, corte sellado, testigo de recuperación borrado, Bearer previo 401, sesión previa fuera.
- Rechazos: uno mismo (403), no administrador aunque tenga el permiso tildado (403), último administrador vigente (422), turno abierto sin confirmar (422, con el móvil en el mensaje), motivo inválido (422), ya desvinculada (409).
- Con turno abierto y confirmación: se desvincula y el turno sigue abierto con su dotación.
- Un fallo a mitad de camino no deja nada cambiado.
- Reincorporar: marca fuera, sin roles, sin tokens, contraseña sin restaurar, traza propia.
- Las trazas no contienen `@` ni nombres.
- `CorteDeAccesoPorCambioDeRoles` y `CorteDeConexionesEnVivo` no se modifican.

## Tarea 4: «Desvincular funcionario» y «Reincorporar» en Usuarios (fila y ficha), con el estado a la vista y un filtro

**Archivos:**

- Nuevo: `tests/Feature/DesvincularDesdeElPanelTest.php`
- Modificar: `app/Filament/Resources/UserResource.php`
- Modificar: `app/Filament/Resources/UserResource/Pages/EditUser.php`
- Modificar (documentación): `CHANGELOG.md`

**Contrato:**

- Acciones `desvincular` y `reincorporar`, públicas y estáticas en `UserResource` (`accionDesvincular()`, `accionReincorporar()`), usadas en la fila de la tabla y en la cabecera de `EditUser`. `->authorize()` y `->visible()` sobre el mismo predicado; la lógica real y sus candados viven en `DesvinculacionDeFuncionario` (ocultar el botón no es la barrera).
  - `desvincular`: visible sólo para un administrador, sobre una cuenta vigente que no sea la propia.
  - `reincorporar`: visible sólo para un administrador, sobre una cuenta desvinculada.
- El diálogo de desvincular explica en lenguaje llano qué pasa, pide un motivo (obligatorio, ≤ 200, sin correos, con `ObligatorioSinBurbujaNativa::ATRIBUTOS`) y, si la persona figura en un turno abierto, muestra una casilla «Entiendo que sigue en el turno abierto del móvil X» que hay que marcar (`accepted`).
- Tras desvincular o reincorporar desde la ficha, la página vuelve a la lista (el formulario quedó con roles viejos).
- La lista muestra la columna «Estado» con una insignia con TEXTO e icono («Vigente» / «Desvinculado»), no sólo color, y un filtro «Estado» (Vigentes / Desvinculados).
- Una cuenta desvinculada no recibe roles por la edición: el selector de roles lo rechaza en el servidor («reincorpórala primero»).
- Textos visibles (exactos): notificaciones «Funcionario desvinculado» y «Funcionario reincorporado».
- Accesibilidad (WCAG 2.2 AA, `blade-livewire-design`): el estado no depende del color (texto + icono); los diálogos son los modales de Filament (atrapan el foco y cierran con `Esc`); cada campo lleva etiqueta y su error en texto; la casilla de confirmación tiene etiqueta propia y texto de ayuda; nada se mueve fuera de las transiciones de Filament, que respetan `prefers-reduced-motion`.

**Paso 1 — el test, completo (crear `tests/Feature/DesvincularDesdeElPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoTurno;
use App\Enums\RolOcupante;
use App\Filament\Resources\UserResource;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Acceso\DesvinculacionDeFuncionario;
use App\Support\Permisos;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * «Desvincular funcionario» y «Reincorporar» desde Usuarios: en la fila y en
 * la ficha de edición, sólo para el administrador. La lógica y sus candados
 * los cobra DesvincularFuncionarioTest; acá, lo que ve y lo que puede quien
 * usa el panel.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    config()->set('broadcasting.default', 'null');

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->funcionario = User::factory()->create([
        'name' => 'Rosa Funcionaria',
        'email' => 'rosa.funcionaria@seguridad.test',
        'password' => Hash::make('Password123!'),
    ]);
    $this->funcionario->assignRole(Roles::PATRULLERO);

    $this->yaDesvinculada = User::factory()->create(['name' => 'Pedro Egresado']);
    $this->yaDesvinculada->forceFill(['desvinculado_en' => now()->subMonth()])->save();

    $this->lista = fn (User $quien) => Livewire::actingAs($quien)->test(ListUsers::class);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();
});

it('el administrador ve «Desvincular» sobre una cuenta vigente ajena y «Reincorporar» sobre una desvinculada', function () {
    ($this->lista)($this->admin)
        ->assertTableActionVisible('desvincular', $this->funcionario)
        ->assertTableActionHidden('reincorporar', $this->funcionario)
        ->assertTableActionHidden('desvincular', $this->yaDesvinculada)
        ->assertTableActionVisible('reincorporar', $this->yaDesvinculada)
        // Nadie se desvincula a sí mismo.
        ->assertTableActionHidden('desvincular', $this->admin);
});

it('quien no es administrador no ve ninguna de las dos, tampoco con el permiso tildado en su rol', function () {
    ($this->lista)($this->supervisor)
        ->assertTableActionHidden('desvincular', $this->funcionario)
        ->assertTableActionHidden('reincorporar', $this->funcionario);

    Role::where('name', Roles::SUPERVISOR)->sole()->givePermissionTo(Permisos::DESVINCULAR_USUARIO);

    ($this->lista)($this->supervisor->fresh())
        ->assertTableActionHidden('desvincular', $this->funcionario);

    $accion = UserResource::accionDesvincular();
    $accion->record($this->funcionario);

    $this->actingAs($this->supervisor->fresh());

    expect($accion->isAuthorized())->toBeFalse();
});

it('la acción se autoriza en el servidor con authorize()', function () {
    $this->actingAs($this->admin);

    $desvincular = UserResource::accionDesvincular();
    $desvincular->record($this->funcionario);
    $reincorporar = UserResource::accionReincorporar();
    $reincorporar->record($this->yaDesvinculada);

    expect($desvincular->isAuthorized())->toBeTrue()
        ->and($reincorporar->isAuthorized())->toBeTrue();

    $desvincular->record($this->admin);
    $reincorporar->record($this->funcionario);

    expect($desvincular->isAuthorized())->toBeFalse()
        ->and($reincorporar->isAuthorized())->toBeFalse();
});

it('desvincula desde la fila: la cuenta queda inhabilitada, sin roles y sin tokens', function () {
    $this->funcionario->createToken('app-terreno', ['terreno']);

    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => 'término de contrato'])
        ->assertHasNoTableActionErrors()
        ->assertNotified('Funcionario desvinculado');

    $cuenta = $this->funcionario->fresh();

    expect($cuenta->estaDesvinculado())->toBeTrue()
        ->and($cuenta->name)->toBe('Rosa Funcionaria')
        ->and($cuenta->roles()->count())->toBe(0)
        ->and($cuenta->tokens()->count())->toBe(0)
        ->and(Hash::check('Password123!', $cuenta->password))->toBeFalse();
});

it('la traza que deja el panel no lleva correos ni nombres', function () {
    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => 'término de contrato']);

    $trazas = Activity::query()->where('log_name', 'seguridad')->where('subject_id', $this->funcionario->id)->get();

    expect($trazas->pluck('description')->all())->toContain(DesvinculacionDeFuncionario::TRAZA_DE_DESVINCULACION);

    foreach ($trazas as $traza) {
        $propiedades = (string) json_encode($traza->properties);

        expect($propiedades)->not->toContain('@')
            ->and($propiedades)->not->toContain('Rosa')
            ->and($traza->causer_id)->toBe($this->admin->id);
    }
});

it('el motivo es obligatorio, de hasta 200 caracteres y no admite correos', function () {
    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => ''])
        ->assertHasTableActionErrors(['motivo' => 'required']);

    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => 'lo pidió jefe@muni.cl'])
        ->assertHasTableActionErrors(['motivo']);

    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => str_repeat('a', 201)])
        ->assertHasTableActionErrors(['motivo']);

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse();
});

it('si figura en un turno abierto el diálogo lo avisa y exige la casilla; el turno no se cierra', function () {
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);
    $vehiculo = Vehiculo::factory()->create();
    $turno = Turno::abrir([[$this->funcionario, RolOcupante::Conductor]], $vehiculo, $operador);

    ($this->lista)($this->admin)
        ->mountTableAction('desvincular', $this->funcionario)
        ->assertSee("turno abierto del móvil {$vehiculo->codigo}");

    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => 'término de contrato'])
        ->assertHasTableActionErrors(['confirmar_turno_abierto']);

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeFalse();

    ($this->lista)($this->admin)
        ->callTableAction('desvincular', $this->funcionario, ['motivo' => 'término de contrato', 'confirmar_turno_abierto' => true])
        ->assertHasNoTableActionErrors()
        ->assertNotified('Funcionario desvinculado');

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeTrue()
        ->and($turno->fresh()->estado)->toBe(EstadoTurno::Abierto)
        ->and($turno->ocupantes()->count())->toBe(1);
});

it('la lista dice el estado con texto y lo filtra', function () {
    ($this->lista)($this->admin)
        ->assertTableColumnStateSet('estado', 'Desvinculado', $this->yaDesvinculada)
        ->assertTableColumnStateSet('estado', 'Vigente', $this->funcionario)
        ->filterTable('estado', 'desvinculados')
        ->assertCanSeeTableRecords([$this->yaDesvinculada])
        ->assertCanNotSeeTableRecords([$this->funcionario, $this->admin]);

    ($this->lista)($this->admin)
        ->filterTable('estado', 'vigentes')
        ->assertCanSeeTableRecords([$this->funcionario, $this->admin])
        ->assertCanNotSeeTableRecords([$this->yaDesvinculada]);
});

it('desvincula desde la ficha de edición y vuelve a la lista', function () {
    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $this->funcionario->getRouteKey()])
        ->assertActionVisible('desvincular')
        ->assertActionHidden('reincorporar')
        ->callAction('desvincular', ['motivo' => 'término de contrato'])
        ->assertHasNoActionErrors()
        ->assertNotified('Funcionario desvinculado')
        ->assertRedirect(UserResource::getUrl('index'));

    expect($this->funcionario->fresh()->estaDesvinculado())->toBeTrue();
});

it('a una cuenta desvinculada no se le asignan roles desde la edición', function () {
    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $this->yaDesvinculada->getRouteKey()])
        ->fillForm([
            'name' => $this->yaDesvinculada->name,
            'email' => $this->yaDesvinculada->email,
            'roles' => [($this->idDeRol)(Roles::OPERADOR)],
        ])
        ->call('save')
        ->assertHasFormErrors(['roles']);

    expect($this->yaDesvinculada->fresh()->roles()->count())->toBe(0);
});

it('reincorpora desde la fila: la cuenta vuelve vigente y sin roles', function () {
    ($this->lista)($this->admin)
        ->callTableAction('reincorporar', $this->yaDesvinculada, ['motivo' => 'vuelve con un contrato nuevo'])
        ->assertHasNoTableActionErrors()
        ->assertNotified('Funcionario reincorporado');

    expect($this->yaDesvinculada->fresh()->estaDesvinculado())->toBeFalse()
        ->and($this->yaDesvinculada->fresh()->roles()->count())->toBe(0)
        ->and(Activity::query()->where('description', DesvinculacionDeFuncionario::TRAZA_DE_REINCORPORACION)->sole()->causer_id)->toBe($this->admin->id);
});

it('reincorporar también pide el motivo', function () {
    ($this->lista)($this->admin)
        ->callTableAction('reincorporar', $this->yaDesvinculada, ['motivo' => ''])
        ->assertHasTableActionErrors(['motivo' => 'required']);

    expect($this->yaDesvinculada->fresh()->estaDesvinculado())->toBeTrue();
});

it('una vez reincorporada, el administrador le asigna roles a mano', function () {
    ($this->lista)($this->admin)
        ->callTableAction('reincorporar', $this->yaDesvinculada, ['motivo' => 'vuelve con un contrato nuevo']);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $this->yaDesvinculada->getRouteKey()])
        ->fillForm([
            'name' => $this->yaDesvinculada->name,
            'email' => $this->yaDesvinculada->email,
            'roles' => [($this->idDeRol)(Roles::OPERADOR)],
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($this->yaDesvinculada->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DesvincularDesdeElPanelTest.php'
```

Esperado: falla (las acciones `desvincular` y `reincorporar`, la columna y el filtro `estado` no existen).

**Paso 3 — `app/Filament/Resources/UserResource.php`.** Siete cambios; la acción `revocarTerreno`, `revocarAccesoDeTerreno()` y el resto del archivo no se tocan.

3.1 — Cuatro `use` nuevos, cada uno en su lugar alfabético:

```php
use App\Support\Acceso\DesvinculacionDeFuncionario;
use Filament\Forms\Components\Checkbox;
use Filament\Tables\Filters\SelectFilter;
use Livewire\Component;
```

3.2 — En `form()`, en el selector de roles, insertar después de la línea `                ->rule(static fn (): Closure => self::reglaDelPatrulleroExcluyente())`:

```php
                // Y la tercera: una cuenta desvinculada no recibe roles.
                ->rule(static fn (?User $record): Closure => self::reglaDeLaCuentaDesvinculada($record))
```

3.3 — Insertar justo ANTES de la línea `    private static function autenticadoEsAdministrador(): bool`:

```php
    /**
     * Candado de servidor: a una cuenta desvinculada no se le asignan roles.
     *
     * Con roles seguiría sin poder entrar (`SoloCuentasVigentes`), pero al
     * reincorporarla volvería con ellos sin que nadie lo decidiera ese día.
     * Primero se reincorpora, después se le asignan los roles a la vista.
     *
     * @param  ?User  $record  la cuenta que se edita; `null` al crear
     */
    private static function reglaDeLaCuentaDesvinculada(?User $record): Closure
    {
        return static function (string $atributo, mixed $valor, Closure $fallar) use ($record): void {
            if (($record?->estaDesvinculado() ?? false) && (array) $valor !== []) {
                $fallar('Esta cuenta está desvinculada: reincorpórala antes de asignarle roles.');
            }
        };
    }

```

3.4 — En `table()`, insertar después de la columna de roles (después de la línea `                    ->formatStateUsing(fn (string $state): string => self::etiquetaDeRol($state)),`):

```php
                // El estado se dice con texto e icono, no sólo con color.
                TextColumn::make('estado')->label('Estado')
                    ->state(fn (User $record): string => $record->estaDesvinculado() ? 'Desvinculado' : 'Vigente')
                    ->badge()
                    ->color(fn (string $state): string => $state === 'Desvinculado' ? 'danger' : 'success')
                    ->icon(fn (string $state): string => $state === 'Desvinculado' ? 'heroicon-m-no-symbol' : 'heroicon-m-check-circle'),
```

3.5 — En `table()`, reemplazar la línea:

```php
            ->recordActions([EditAction::make(), self::accionRevocarTerreno()])
```

por:

```php
            ->filters([
                SelectFilter::make('estado')
                    ->label('Estado')
                    ->options([
                        'vigentes' => 'Vigentes',
                        'desvinculados' => 'Desvinculados',
                    ])
                    // Sin columna `estado`: el filtro traduce la opción a la
                    // marca `desvinculado_en`.
                    ->query(fn (Builder $query, array $data): Builder => match ($data['value'] ?? null) {
                        'vigentes' => $query->whereNull('desvinculado_en'),
                        'desvinculados' => $query->whereNotNull('desvinculado_en'),
                        default => $query,
                    }),
            ])
            ->recordActions([
                EditAction::make(),
                self::accionRevocarTerreno(),
                self::accionDesvincular(),
                self::accionReincorporar(),
            ])
```

3.6 — Insertar justo ANTES de la línea `    private static function puedeRevocarTerrenoA(User $record): bool`:

```php
    /**
     * «Desvincular funcionario»: para cuando la persona deja la municipalidad.
     *
     * Visible sólo para un administrador y sólo sobre una cuenta vigente que
     * no sea la suya. La lógica y sus candados viven en
     * `DesvinculacionDeFuncionario`, que los repite en el servidor: ocultar el
     * botón no es la barrera. Pública: la usan la fila de la lista y la
     * cabecera de la ficha de edición.
     */
    public static function accionDesvincular(): Action
    {
        return Action::make('desvincular')
            ->label('Desvincular funcionario')
            ->icon('heroicon-o-user-minus')
            ->color('danger')
            // Dice a quién: el diálogo tapa la fila y no debe quedar duda.
            ->modalHeading(fn (User $record): string => "Desvincular a {$record->name}")
            ->modalDescription('Úsalo cuando la persona deja la municipalidad. Su cuenta queda inhabilitada: no podrá entrar al panel, a la sala ni a la app de terreno, se cierran las sesiones que tenga abiertas y pierde todos sus roles. No se borra nada: su nombre sigue apareciendo en los incidentes, turnos y registros en los que participó. Se puede revertir con «Reincorporar», pero los roles habrá que asignarlos de nuevo y la persona tendrá que crear una contraseña nueva.')
            ->modalSubmitActionLabel('Desvincular')
            ->schema(fn (User $record): array => [
                self::campoDelMotivo(),
                ...self::confirmacionDelTurnoAbierto($record),
            ])
            ->action(function (User $record, array $data, Component $livewire): void {
                $quien = auth()->user();

                abort_unless($quien instanceof User, 403);

                $resultado = app(DesvinculacionDeFuncionario::class)->desvincular(
                    $record,
                    $quien,
                    is_string($data['motivo'] ?? null) ? $data['motivo'] : '',
                    (bool) ($data['confirmar_turno_abierto'] ?? false),
                );

                Notification::make()
                    ->title('Funcionario desvinculado')
                    ->body(self::resumenDeLaDesvinculacion($resultado))
                    ->success()
                    ->send();

                // En la ficha el formulario quedó con los roles de antes: se
                // vuelve a la lista en vez de dejarlo a un «Guardar» de
                // reescribirlos.
                if ($livewire instanceof EditUser) {
                    $livewire->redirect(self::getUrl('index'));
                }
            })
            ->authorize(fn (User $record): bool => self::puedeDesvincularA($record))
            ->visible(fn (User $record): bool => self::puedeDesvincularA($record));
    }

    /**
     * «Reincorporar»: quita la inhabilitación y nada más. No devuelve roles ni
     * contraseña. Sólo administrador, sólo sobre una cuenta desvinculada.
     */
    public static function accionReincorporar(): Action
    {
        return Action::make('reincorporar')
            ->label('Reincorporar')
            ->icon('heroicon-o-user-plus')
            ->color('gray')
            ->modalHeading(fn (User $record): string => "Reincorporar a {$record->name}")
            ->modalDescription('Vuelve a habilitar la cuenta. No recupera sus roles ni su contraseña: después asígnale los roles en «Editar», y la persona debe crear una contraseña nueva con «¿Olvidaste tu contraseña?» en la pantalla de ingreso.')
            ->modalSubmitActionLabel('Reincorporar')
            ->schema([self::campoDelMotivo()])
            ->action(function (User $record, array $data, Component $livewire): void {
                $quien = auth()->user();

                abort_unless($quien instanceof User, 403);

                app(DesvinculacionDeFuncionario::class)->reincorporar(
                    $record,
                    $quien,
                    is_string($data['motivo'] ?? null) ? $data['motivo'] : '',
                );

                Notification::make()
                    ->title('Funcionario reincorporado')
                    ->body('La cuenta volvió a estar habilitada, sin roles. Asígnale los roles en «Editar»; la persona debe crear una contraseña nueva desde la pantalla de ingreso.')
                    ->success()
                    ->send();

                if ($livewire instanceof EditUser) {
                    $livewire->redirect(self::getUrl('index'));
                }
            })
            ->authorize(fn (User $record): bool => self::puedeReincorporarA($record))
            ->visible(fn (User $record): bool => self::puedeReincorporarA($record));
    }

    private static function puedeDesvincularA(User $record): bool
    {
        $quien = auth()->user();

        return $quien instanceof User
            && DesvinculacionDeFuncionario::puede($quien)
            && ! $record->is($quien)
            && ! $record->estaDesvinculado();
    }

    private static function puedeReincorporarA(User $record): bool
    {
        $quien = auth()->user();

        return $quien instanceof User
            && DesvinculacionDeFuncionario::puede($quien)
            && $record->estaDesvinculado();
    }

    /** El motivo de desvincular o reincorporar: las mismas reglas que «Revocar acceso de terreno». */
    private static function campoDelMotivo(): Textarea
    {
        return Textarea::make('motivo')
            ->label('Motivo')
            ->required()
            ->extraInputAttributes(ObligatorioSinBurbujaNativa::ATRIBUTOS, merge: true)
            ->maxLength(DesvinculacionDeFuncionario::TOPE_DEL_MOTIVO)
            ->notRegex('/@/')
            ->validationMessages(['not_regex' => 'El motivo no puede llevar un correo: describe el hecho («término de contrato»), no a quién.'])
            ->rows(2)
            ->helperText('Obligatorio. Queda en el registro de actividad. Sin correos ni datos de personas.');
    }

    /**
     * Si la persona figura en un turno abierto, la casilla que hay que marcar.
     * El turno NO se cierra desde acá: lo cierra la central.
     *
     * @return list<Checkbox>
     */
    private static function confirmacionDelTurnoAbierto(User $record): array
    {
        $movil = DesvinculacionDeFuncionario::turnoAbiertoDe($record);

        if ($movil === null) {
            return [];
        }

        return [
            Checkbox::make('confirmar_turno_abierto')
                ->label("Entiendo que sigue en el turno abierto del móvil {$movil}")
                ->helperText('El turno no se cierra solo. Avisa a la central para que lo cierre o abra otro con la dotación correcta: hasta entonces el móvil sigue figurando con esta persona, que ya no podrá usar la app.')
                ->accepted()
                ->validationMessages(['accepted' => 'Marca la casilla para confirmar que la central se hará cargo del turno abierto.']),
        ];
    }

    /**
     * @param  array{roles_quitados: int, permisos_directos_quitados: int, tokens_revocados: int, sesiones_web_cerradas: int|null, movil_del_turno_abierto: string|null}  $resultado
     */
    private static function resumenDeLaDesvinculacion(array $resultado): string
    {
        $resumen = 'La cuenta quedó inhabilitada y sin roles; sus sesiones quedaron cerradas.';

        if ($resultado['movil_del_turno_abierto'] !== null) {
            $resumen .= " Sigue figurando en el turno abierto del móvil {$resultado['movil_del_turno_abierto']}: avisa a la central para que lo cierre.";
        }

        return $resumen;
    }

```

3.7 — Nada más. `canAccess()` y `getEloquentQuery()` quedan como están: quien entra sólo con `revocar_acceso_terreno` sigue viendo únicamente patrulleros (una cuenta desvinculada no tiene roles, así que no la ve).

**Paso 4 — `app/Filament/Resources/UserResource/Pages/EditUser.php`.** Reemplazar el cuerpo de `getHeaderActions()`:

```php
        return [
            DeleteAction::make(),
        ];
```

por:

```php
        return [
            // Las mismas acciones de la fila; cada una se muestra sólo cuando
            // corresponde (cuenta vigente / cuenta desvinculada) y sólo al
            // administrador.
            UserResource::accionDesvincular(),
            UserResource::accionReincorporar(),
            DeleteAction::make(),
        ];
```

**Paso 5 — documentación.** En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Agregado`: insertar como PRIMER punto (después de la línea `### Agregado` y su línea en blanco):

```markdown
- **«Desvincular funcionario» en Usuarios**, para cuando una persona deja la municipalidad: una sola acción, sólo del administrador (permiso `desvincular_user`, que ningún otro rol recibe), con motivo obligatorio. La cuenta queda inhabilitada sin borrarse —su nombre sigue en incidentes, turnos, procedimientos y auditoría—, pierde todos sus roles y permisos, se le cierran las sesiones web, las conexiones en vivo y todas las sesiones de aplicaciones, y su contraseña se reemplaza por una aleatoria. Una cuenta desvinculada no entra por ninguna puerta (ingreso, panel, recuperación de contraseña, app de terreno) y ninguna puerta revela que existe. Si figura en un turno abierto, la acción lo avisa y pide confirmarlo: el turno no se cierra solo, lo cierra la central. Nadie se desvincula a sí mismo ni deja al sistema sin administrador. «Reincorporar» quita la inhabilitación sin devolver roles ni contraseña. La lista muestra el estado y permite filtrarlo. No borra datos personales: la supresión sigue yendo por ARCOP. **Al desplegar:** aplicar `docs/migraciones/2026-11-18-desvinculado-en.sql.txt` ANTES de desplegar el código (sin la columna nadie puede autenticarse) y volver a sembrar los roles para crear el permiso. Candados: `tests/Feature/CuentaDesvinculadaNoEntraTest.php`, `tests/Feature/DesvincularFuncionarioTest.php`, `tests/Feature/DesvincularDesdeElPanelTest.php`, `tests/Feature/PermisoDeDesvincularYCuentasVigentesTest.php`.

```

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" desvincular-funcionario 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DesvincularDesdeElPanelTest.php'
bash "$S/verificar.sh" desvincular-funcionario 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/EscaladaDePrivilegiosUsuariosTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/ModalesSinBurbujaNativaTest.php tests/Feature/FormulariosDelPanelSinBurbujaNativaTest.php tests/Feature/Panel/UsuariosSinJergaTest.php tests/Feature/SelectoresCortosSonNativosTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" desvincular-funcionario 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php'
bash "$S/verificar.sh" desvincular-funcionario 4 './vendor/bin/pint --test app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php tests/Feature/DesvincularDesdeElPanelTest.php'
```

Esperado: los cuatro con `exit=0` (13 declaraciones en el archivo nuevo).

**Paso 7 — commit:**

```bash
git add -- tests/Feature/DesvincularDesdeElPanelTest.php
git commit --only -- tests/Feature/DesvincularDesdeElPanelTest.php app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php CHANGELOG.md -m "feat(panel): desvincular y reincorporar funcionarios desde Usuarios, con el estado a la vista"
```

Si el Paso 6 obligó a actualizar el número de pruebas del `README.md`, sumar `README.md` a las rutas del commit.

**Aceptación:**

- El administrador desvincula desde la fila y desde la ficha; reincorpora desde las dos.
- Ningún otro rol ve las acciones, ni con el permiso tildado.
- Motivo obligatorio, ≤ 200, sin correos; turno abierto exige la casilla y no se cierra.
- Columna «Estado» con texto; filtro por estado.
- Una cuenta desvinculada no recibe roles por la edición; reincorporada, sí.
- Los candados existentes de Usuarios siguen en verde sin editarse.

## Verificación final

Con las cuatro tareas commiteadas, desde la raíz del worktree, en este orden y uno por uno:

```bash
bash "$S/verificar.sh" desvincular-funcionario final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" desvincular-funcionario final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" desvincular-funcionario final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" desvincular-funcionario final './vendor/bin/pint --test'
bash "$S/verificar.sh" desvincular-funcionario final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" desvincular-funcionario final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" desvincular-funcionario final 'test -z "$(git status --porcelain)"'
```

Esperado: los siete con `exit=0`. Un hallazgo alto de los escáneres (salida 1) se corrige y se vuelve a correr; del detector de patrones sólo justifica un cambio un hallazgo con `conveniencia.conveniente == true`. Si la suite completa descubre un candado que este plan no previó (por ejemplo, uno que enumera las acciones del panel o el mapa funcional de `docs/manual/`), se corrige lo que el candado pide dentro del alcance de la tarea que lo provocó, con su propio commit `test:` o `docs:`; si pide algo fuera de alcance, va a `bloqueo.md`.

## Lo que nunca se afloja

- Una cuenta desvinculada no se autentica por NINGUNA puerta, y ninguna respuesta (mensaje, estado o correo enviado) distingue «desvinculada» de «no existe».
- La cuenta no se borra ni se le quita un dato personal: el historial sigue resolviendo su nombre. `User` no gana un global scope.
- Sólo un administrador vigente desvincula o reincorpora: se exige el ROL además del permiso, en el servidor, aunque el botón esté oculto.
- Nadie se desvincula a sí mismo; el sistema nunca queda sin un administrador vigente.
- Desvincular es todo o nada (una transacción); los WebSockets se cortan después del commit.
- Los roles se quitan pasando por `CorteDeAccesoPorCambioDeRoles::alCambiarRoles()`, que no se modifica; no se copia su lógica salvo el sello para la cuenta sin roles.
- Reincorporar no devuelve roles, tokens ni contraseña.
- El turno abierto no se cierra ni se le cambia la dotación desde esta acción.
- Las trazas no llevan correos, nombres ni tokens; el motivo no admite `@`.
- Los tests de este plan no se editan para que pasen; nada de `skip` ni `todo`. El único test existente que se toca es la lista de claves de `ShieldConservaLaNomenclaturaV3Test`, y sólo para sumar `desvincular_user`.
- Nada bajo `vendor/`, ni `.env`, ni el arnés de revisión. Commits sin atribución a ninguna IA.

## Fuera de alcance

- **Borrar o anonimizar datos personales de la cuenta** (nombre, correo, dirección): la supresión va por el flujo ARCOP existente (Ley 21.719). Desvincular no borra nada.
- Cerrar el turno abierto o cambiarle la dotación automáticamente; un `Turno::cambiarDotacion()`. Lo resuelve la central con las acciones de turnos que ya existen.
- Rechazar en `Turno::abrir()` a una cuenta desvinculada mandada por un POST armado a mano (el selector ya no la ofrece y esa cuenta no puede autenticarse para operar el turno).
- Dar de baja sus métodos de segundo factor (TOTP, passkeys, códigos de recuperación): se conservan; si se reincorpora, siguen siendo los suyos y existe el rescate del segundo factor.
- Desvinculación masiva, por comando de consola, programada por fecha de término o integrada con Recursos Humanos.
- Avisar por correo a la persona o a su jefatura.
- Las cuentas de demostración (`DatosDeDemo`, `SesionesDeDemoController`) y `ProvisionEnvironment`.
- Cambiar `getEloquentQuery()` de Usuarios, la acción «Revocar acceso de terreno» o `CorteDeAccesoPorCambioDeRoles`.
- Mostrar el estado «desvinculado» en la sala (`/consola`), en la auditoría o en otros listados que resuelven nombres del historial.
- Publicar, hacer push, abrir PR o aplicar la migración en producción.

PLAN_LISTO
