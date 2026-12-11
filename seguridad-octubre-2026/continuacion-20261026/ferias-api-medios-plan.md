# Plan arquitectónico: cerrar tres MEDIUM de ferias-api-graneros

Autor de esta especificación: arquitecto Codex. Estado: preparado para revisión y sellado por el coordinador; **no sellado, no ejecutado, no aprobado**. Fecha: 2026-10-26.

## Diagnóstico

Informe observado: `reports/seguridad-octubre-2026/strix/ferias-api-pasada2-hallazgos.md`, run `ferias-api-graneros_b59f`, completed, tres MEDIUM: CWE-269, CWE-532 y CWE-640. El repositorio es `/home/cesar/Dev/muni/ferias-api-graneros`; `origin/develop` local inspeccionado apunta a `239ff938c79160349e492dfa5acb078aa4243a4c`. Fetch verificado por el coordinador el 26-oct: develop conserva ese SHA. Worktree exclusivo preparado: `/home/cesar/Dev/muni/.worktrees/continuacion-20261026-ferias-medios`, rama `bugfix/codex-strix-medios-20261026`; slug sellado previsto `ferias-tres-medios-20261026`. Los archivos de aplicación citados son idénticos entre ese `origin/develop` y el checkout compartido inspeccionado.

1. **Escalada mediante cuentas y roles.** `app/Policies/UserPolicy.php:23-25,34-48` acepta `create_user`/`update_user`; para edición solo protege la propia cuenta y el nombre literal `super_admin`. Una cuenta delegada puede cambiar las credenciales de una cuenta con otro rol más privilegiado. `app/Filament/Resources/UserResource.php:102-127` y `app/Support/GuardaDeRolAdministrador.php:40-58` solo impiden asignar el superadministrador; queda abierto otro rol con permisos que el actor no tiene. El pivote ya intercepta asignaciones reales (`app/Models/Pivots/AsignacionDeRol.php:24-39`), por lo que no hace falta inventar otra capa de persistencia.
2. **Identificador en claro.** `app/Listeners/RegistrarAcceso.php:39-47` escribe `Failed.credentials.email` literalmente, aunque sea una cuenta inexistente o una contraseña puesta por error en ese campo. El test actual `tests/Feature/RegistroDeAccesosTest.php:27-35` exige ese comportamiento y debe cambiar de contrato de forma explícita, conservando la prueba del registro del evento.
3. **Host del enlace de recuperación.** `app/Notifications/Auth/RestablecerContrasenaNotification.php:37-39` confía primero en `$notification->url`, rellenada por Filament, y después genera desde el request. `app/Providers/AppServiceProvider.php:109-115` enlaza la notificación local; `:365-367` solo fuerza HTTPS. No hay TrustHosts en `bootstrap/app.php:50-166`. La configuración existente ya excluye X-Forwarded-Host/Port (`app/Support/Seguridad/ProxiesDeConfianza.php:52-55`), pero no impide Host directo manipulado.

Se revisaron las APIs instaladas, no documentación de otra versión: `vendor/filament/forms/src/Components/Concerns/CanDisableOptions.php:17-61` inyecta `value`/`label`, y `Select.php:1758-1805` rechaza opciones deshabilitadas durante validación de servidor; `vendor/filament/filament/src/Pages/Concerns/CanUseDatabaseTransactions.php:12-41` permite `protected ?bool $hasDatabaseTransactions`; CreateRecord guarda relaciones dentro de su transacción y revierte Throwable. `vendor/spatie/laravel-permission/src/Traits/HasPermissions.php:341-350` ofrece `getAllPermissions()` con permisos directos y heredados, y `checkPermissionTo()` respeta guard y comodines configurados. Filament genera el reset con **`URL::signedRoute()` sin expiración de URL**, y el broker caduca el token (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:465-476`); no sustituir ese contrato por una URL sin firma. `UrlGenerator::setRequest()` (`vendor/laravel/framework/src/Illuminate/Routing/UrlGenerator.php:849-862`) reinicia el generador de rutas/cache, detalle necesario al clonarlo.

**Decisión de arquitectura:** tres correcciones locales. No introducir patrón de diseño, jerarquía de nombres de roles, rangos en BD, framework RBAC nuevo, middleware global ni TrustHosts. Para la tarea 1 basta la regla verificable de contención de permisos de Spatie, con una excepción explícita para el superadministrador configurado. Para la tarea 3 generar la URL canónica en una copia local del generador preserva la firma y evita mutar estado global en Octane.

## Coordinación, aislamiento y capacidad

Aplicar la skill `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/SKILL.md`: el coordinador revisa y sella esta especificación antes de implementar; MiniMax construye y un arquitecto externo revisa. Policies/auth son zona sensible; una aprobación provisional no habilita publicación.

El usuario pidió máximo de **subagentes MiniMax reales**. Un único coordinador registra IDs reales y logs y reparte, cuando el pool tenga capacidad, estos archivos disjuntos:

| Subagente | Propiedad exclusiva |
|---|---|
| Autorización | Archivos y tests de Tarea 1 |
| Privacidad | `app/Listeners/RegistrarAcceso.php`, `tests/Feature/RegistroDeAccesosTest.php` |
| Recuperación | `app/Notifications/Auth/RestablecerContrasenaNotification.php`, `tests/Feature/OrigenDelRestablecimientoTest.php` |

Hay tres workers activos confirmados al preparar este plan: **no lanzar workers extra ahora ni duplicar colas**. Encolar este frente y usar el máximo de slots disponibles cuando realmente se ejecute, sin cambiar los límites del pool. Cada agente usa su rama/worktree exclusivo. El coordinador integra commits locales en una rama de entrega, evita dos pruebas `RefreshDatabase` simultáneas contra el mismo esquema y ejecuta la validación integrada una sola vez después de reunir cambios. Si hace falta otro archivo, reasignar su propiedad antes de editar; no permitir carreras. Ningún subagente cambia criterios o se autoaprueba.

Antes de editar: leer `muni/AGENTS.md` y `AGENTS.md` del repositorio, ejecutar `sesion estado .` si está disponible, `git status`, `git branch --show-current` y `git worktree list`. El coordinador verificó la sesión usando `/home/cesar/Dev/scripts/sesion estado`. Usar el worktree y rama ya preparados indicados en el diagnóstico, sin crear otro worktree de entrega ni cambiar o limpiar el checkout compartido. Solo los subagentes que realmente necesiten escribir preparan sus worktrees exclusivos desde el commit base sellado y devuelven commits al coordinador. Verificar que `<worktree>/.git` es un archivo y que `git rev-parse --show-toplevel` devuelve exactamente ese worktree. El frente Redis `.worktrees/redis-upload-progress` y su PR son independientes; no copiar su diff ni editar sus planes.

## Tarea 1 — Cerrar escalada por credenciales y asignación de roles

**Archivos exactos a modificar:**

- `app/Policies/UserPolicy.php` (solo la autorización de `update`, import de la guarda y docblock correspondiente).
- `app/Support/GuardaDeRolAdministrador.php` (ampliar asignación y añadir dos predicados pequeños).
- `app/Filament/Resources/UserResource.php` (opciones de roles usando el mismo predicado).
- `app/Filament/Resources/UserResource/Pages/CreateUser.php` y `EditUser.php` (activar transacción local).
- Crear `tests/Feature/DelegacionAcotadaDeUsuariosTest.php` con el contenido completo siguiente.

**Contrato:** un delegado necesita el permiso de la operación y solo puede editar una cuenta cuyos permisos efectivos estén contenidos en los suyos; nunca su cuenta ni un superadministrador configurado. Un delegado solo puede asignar un rol del guard de su usuario cuyos permisos estén contenidos en los suyos; nunca el superadministrador, aunque ese rol tenga cero permisos explícitos. No comparar etiquetas/rangos. `getAllPermissions()` incluye los permisos directos de la cuenta objetivo. Usar `checkPermissionTo(nombre, guard)` sobre cada permiso, no comparar únicamente IDs ni nombres de rol. Preservar el bypass ya existente para consola/seeder sin usuario autenticado y la protección que impide quitar el último superadministrador. No crear un bypass nuevo en HTTP.

Fragmentos críticos a implementar en la guarda existente (añadir imports de `Spatie\Permission\Guard` y `Spatie\Permission\Models\Permission`):

```php
public static function puedeEditarCuenta(User $actor, User $cuenta): bool
{
    if ($actor->hasRole(static::rolQueLoPuedeTodo())) {
        return true;
    }

    if ($actor->is($cuenta) || $cuenta->hasRole(static::rolQueLoPuedeTodo())) {
        return false;
    }

    return $cuenta->getAllPermissions()->every(
        fn (Permission $permiso): bool => $actor->checkPermissionTo($permiso->name, $permiso->guard_name),
    );
}

public static function puedeAsignarRol(User $actor, Role $rol): bool
{
    if ($rol->guard_name !== Guard::getDefaultName($actor)) {
        return false;
    }

    if ($actor->hasRole(static::rolQueLoPuedeTodo())) {
        return true;
    }

    if ($rol->name === static::rolQueLoPuedeTodo()) {
        return false;
    }

    return $rol->permissions->every(
        fn (Permission $permiso): bool => $actor->checkPermissionTo($permiso->name, $permiso->guard_name),
    );
}
```

`antesDeAsignar(int $usuarioId, int $rolId): void` debe resolver primero `auth()->user()`; si no es User conserva el retorno de consola. Con usuario, resolver `Role::find($rolId)` y denegar con `ValidationException::withMessages(['roles' => 'Ese rol solo lo puede asignar quien ya lo tiene o cuenta con todos sus permisos. Pídeselo a un administrador.'])` cuando no exista o el predicado sea falso. Mantener el inicio de mensaje `solo lo puede asignar quien ya lo tiene` para conservar el contrato visible comprobado por `EscaladaDeRolesTest`. La guarda se invoca ya desde el pivote; no cambiar ese evento ni crear un segundo callback.

En `UserPolicy::update` conservar el primer `can('update_user')`. Para `$user === null` conservar true, pues los tests/Filament consultan también sobre User::class. Con objetivo real, exigir `$authUser instanceof User` y delegar en `puedeEditarCuenta()`. Un actor sin permiso sigue recibiendo false aunque el objetivo no tenga roles; no reemplazar la policy por un filtro visual. El Gate de Shield conserva su superadministrador configurado.

En Select de `roles` sustituir el callback que solo compara label por este contrato: `disableOptionWhen(function (mixed $value): bool { $actor = static::quienEdita(); $rol = Role::find($value); return ! $actor instanceof User || ! $rol instanceof Role || ! GuardaDeRolAdministrador::puedeAsignarRol($actor, $rol); })`. La inyección `value` existe en el vendor. Mantener `relationship`, `multiple`, `required`, auditoría y mensajes. No resolver todos los permisos dentro de una nueva consulta por cada permiso; cargar relación `permissions` al resolver cada rol y evitar consultas repetidas innecesarias si el profiler las muestra.

Añadir **solo en ambas páginas User** `protected ?bool $hasDatabaseTransactions = true;`. Es el punto que Filament usa realmente, envuelve creación + relaciones y edición + relaciones. Así una denegación del pivote posterior a la validación tampoco deja credenciales o cuenta parcialmente guardadas. No habilitar transacciones globales ni tocar el panel.

**Test de aceptación completo — escribir primero:**

```php
<?php

use App\Filament\Resources\UserResource\Pages\CreateUser;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Models\User;
use App\Support\VerificadorDeFiltraciones;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Gate;
use Illuminate\Validation\ValidationException;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    config(['mfa.enabled' => false, 'seguridad.filtraciones.modo' => VerificadorDeFiltraciones::APAGADO]);

    $permisos = ['view_any_user', 'view_user', 'create_user', 'update_user', 'access_panel_admin'];
    foreach ([...$permisos, 'ferias_prueba_aprobar_pagos'] as $nombre) {
        Permission::findOrCreate($nombre, 'web');
    }

    $this->rolDelegado = Role::findOrCreate('ferias_prueba_delegado', 'web');
    $this->rolDelegado->givePermissionTo($permisos);
    $this->rolAlto = Role::findOrCreate('ferias_prueba_jefatura', 'web');
    $this->rolAlto->givePermissionTo('ferias_prueba_aprobar_pagos');
    $this->rolBajo = Role::findOrCreate('ferias_prueba_basico', 'web');
    Role::findOrCreate((string) config('filament-shield.super_admin.name', 'super_admin'), 'web');

    $this->delegado = User::factory()->create();
    $this->delegado->assignRole($this->rolDelegado);
    $this->jefatura = User::factory()->create();
    $this->jefatura->assignRole($this->rolAlto);
    $this->normal = User::factory()->create();
    $this->normal->assignRole($this->rolBajo);
    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole((string) config('filament-shield.super_admin.name', 'super_admin'));
});

it('no permite tomar credenciales de otra cuenta con permisos superiores', function () {
    $antes = $this->jefatura->only(['email', 'password']);
    $this->actingAs($this->delegado);

    expect(Gate::forUser($this->delegado)->allows('update', $this->jefatura))->toBeFalse();
    Livewire::test(EditUser::class, ['record' => $this->jefatura->getKey()])->assertForbidden();

    expect($this->jefatura->fresh()->only(['email', 'password']))->toBe($antes);
});

it('incluye permisos directos y varios roles de la cuenta objetivo', function () {
    $this->normal->givePermissionTo('ferias_prueba_aprobar_pagos');
    $this->jefatura->assignRole($this->rolBajo);

    expect(Gate::forUser($this->delegado)->allows('update', $this->normal->fresh()))->toBeFalse()
        ->and(Gate::forUser($this->delegado)->allows('update', $this->jefatura->fresh()))->toBeFalse();
});

it('no crea una cuenta con un rol no superadmin que contiene permisos superiores', function () {
    $this->actingAs($this->delegado);

    Livewire::test(CreateUser::class)
        ->fillForm([
            'name' => 'Persona de prueba',
            'email' => 'cuenta-elevada@ejemplo.test',
            'password' => 'PruebaLarga42Segura',
            'roles' => [$this->rolAlto->getKey()],
        ])
        ->call('create')
        ->assertHasFormErrors(['roles.0']);

    expect(User::where('email', 'cuenta-elevada@ejemplo.test')->exists())->toBeFalse();
});

it('rechaza en servidor roles manipulados sin cambiar correo ni contraseña', function () {
    $antes = $this->normal->only(['email', 'password']);
    $this->actingAs($this->delegado);

    Livewire::test(EditUser::class, ['record' => $this->normal->getKey()])
        ->fillForm([
            'email' => 'reemplazo@ejemplo.test',
            'password' => 'PruebaNueva42Segura',
            'roles' => [$this->rolAlto->getKey()],
        ])
        ->call('save')
        ->assertHasFormErrors(['roles.0']);

    expect($this->normal->fresh()->only(['email', 'password']))->toBe($antes)
        ->and($this->normal->fresh()->hasRole($this->rolBajo))->toBeTrue()
        ->and($this->normal->fresh()->hasRole($this->rolAlto))->toBeFalse();
});

it('el mismo candado protege assignRole y la escritura directa de la relación', function () {
    $this->actingAs($this->delegado);

    expect(fn () => $this->normal->assignRole($this->rolAlto))->toThrow(ValidationException::class);
    expect(fn () => $this->normal->roles()->sync([
        $this->rolBajo->getKey(), $this->rolAlto->getKey(),
    ]))->toThrow(ValidationException::class);

    expect($this->normal->fresh()->hasRole($this->rolAlto))->toBeFalse()
        ->and($this->normal->fresh()->hasRole($this->rolBajo))->toBeTrue();
});

it('el delegado sigue administrando cuentas y roles acotados sin editarse a sí mismo', function () {
    $this->actingAs($this->delegado);

    expect(Gate::forUser($this->delegado)->allows('update', $this->delegado))->toBeFalse()
        ->and(Gate::forUser($this->delegado)->allows('update', $this->normal))->toBeTrue();

    Livewire::test(EditUser::class, ['record' => $this->normal->getKey()])
        ->fillForm(['name' => 'Nombre corregido', 'roles' => [$this->rolBajo->getKey()]])
        ->call('save')->assertHasNoFormErrors();

    Livewire::test(CreateUser::class)
        ->fillForm([
            'name' => 'Nueva cuenta básica', 'email' => 'cuenta-basica@ejemplo.test',
            'password' => 'PruebaBasica42Segura', 'roles' => [$this->rolBajo->getKey()],
        ])
        ->call('create')->assertHasNoFormErrors();

    expect($this->normal->fresh()->name)->toBe('Nombre corregido')
        ->and(User::where('email', 'cuenta-basica@ejemplo.test')->first()?->hasRole($this->rolBajo))->toBeTrue();
});

it('respeta el nombre configurado de superadministrador sin delegar ese rol', function () {
    config(['filament-shield.super_admin.name' => 'ferias_prueba_autoridad']);
    $rol = Role::findOrCreate('ferias_prueba_autoridad', 'web');
    $autoridad = User::factory()->create();
    $autoridad->assignRole($rol);
    $this->actingAs($this->delegado);

    expect(Gate::forUser($this->delegado)->allows('update', $autoridad))->toBeFalse();
    expect(fn () => $this->normal->assignRole($rol))->toThrow(ValidationException::class);

    $this->actingAs($autoridad);
    expect(Gate::forUser($autoridad)->allows('update', $this->jefatura))->toBeTrue();
    $this->normal->assignRole($rol);
    expect($this->normal->fresh()->hasRole($rol))->toBeTrue();
});

it('conserva consola y el control de quien ya administra todo', function () {
    $this->normal->assignRole($this->rolAlto);
    expect($this->normal->fresh()->hasRole($this->rolAlto))->toBeTrue();

    $this->actingAs($this->supervisor);
    expect(Gate::forUser($this->supervisor)->allows('update', $this->jefatura))->toBeTrue();
    $this->delegado->assignRole($this->rolAlto);
    expect($this->delegado->fresh()->hasRole($this->rolAlto))->toBeTrue();
});
```

**Aceptación y verificación:** el test de toma de cuenta y los dos de asignación privilegiada deben fallar en base sin cambios y pasar después. Conservar íntegros los contratos ya probados de `EscaladaDePrivilegiosTest`, `EscaladaDeRolesTest`, `CandadoDeRolAdministradorTest`, `UserResourceEliminacionTest`, `PoliciesDelPanelTest`. No reescribirlos para tolerar escalada. El test del nombre configurado puede revelar otro uso literal existente: limitar la corrección a estos caminos de update/asignación, no rediseñar User ni el SSO. Comando focalizado indicado en Tarea 4; salida esperada cero fallos. Commit local `fix(auth): acota la gestión delegada de cuentas y roles`.

## Tarea 2 — Seudonimizar el identificador de acceso fallido

**Archivos exactos:** `app/Listeners/RegistrarAcceso.php` y `tests/Feature/RegistroDeAccesosTest.php`.

**Contrato y fragmento crítico:** conservar siempre el evento `ingreso fallido`, `ip_hash`, `dispositivo` y `cuando`. Cambiar la propiedad `cuenta` por `cuenta_hash`. Solo para una cadena de correo válida de hasta 254 bytes: `trim`, minúsculas con `Str::lower`, y `hash_hmac('sha256', "acceso-fallido\0".$normalizado, (string) config('app.key'))`. Si el valor no es cadena, es inválido, excede el límite o falta app.key, usar null; jamás registrar su valor ni un array de credenciales, ni SHA256 sin clave. No se consulta la existencia de la cuenta. La clave es leída dentro del listener y no se imprime. Añadir un método privado `huellaDeCuenta(mixed $valor): ?string` y el import de Str; `alFallar` solo persiste el resultado. No modificar la auditoría de login/logout, ni los datos históricos.

**Reemplazo completo del test existente — escribir primero; conserva todas sus garantías anteriores y cambia explícitamente la expectativa insegura del correo:**

```php
<?php

use App\Models\User;
use Illuminate\Auth\Events\Failed;
use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

function ultimoFalloFerias(): Activity
{
    return Activity::query()->where('description', 'ingreso fallido')->latest('id')->firstOrFail();
}

it('deja constancia de un ingreso con su causante', function () {
    $usuario = User::factory()->create();
    event(new Login('web', $usuario, false));

    $registro = Activity::where('description', 'ingreso')->firstOrFail();
    expect($registro->causer_id)->toEqual($usuario->getKey());
});

it('registra el fallo con huella de cuenta y sin identificador literal', function () {
    $email = 'persona-inexistente@ejemplo.test';
    event(new Failed('web', null, ['email' => $email, 'password' => 'OtraClave42']));

    $registro = ultimoFalloFerias();
    expect($registro->properties->get('cuenta_hash'))->toBe(
        hash_hmac('sha256', "acceso-fallido\0".$email, (string) config('app.key')),
    )->and($registro->properties->has('cuenta'))->toBeFalse()
        ->and($registro->properties->toJson())->not->toContain($email)
        ->and($registro->properties->toJson())->not->toContain('OtraClave42');
});

it('no cambia la política según exista o no la cuenta', function () {
    $usuario = User::factory()->create(['email' => 'persona-conocida@ejemplo.test']);
    event(new Failed('web', $usuario, ['email' => $usuario->email, 'password' => 'ClaveErronea42']));

    expect(ultimoFalloFerias()->properties->toJson())->not->toContain($usuario->email)
        ->and(ultimoFalloFerias()->properties->get('cuenta_hash'))->toMatch('/^[a-f0-9]{64}$/');
});

it('la huella permite correlación normalizada y separa cuentas y claves', function () {
    event(new Failed('web', null, ['email' => '  Persona@Ejemplo.TEST  ']));
    $primera = ultimoFalloFerias()->properties->get('cuenta_hash');
    event(new Failed('web', null, ['email' => 'persona@ejemplo.test']));
    expect(ultimoFalloFerias()->properties->get('cuenta_hash'))->toBe($primera);

    event(new Failed('web', null, ['email' => 'otra@ejemplo.test']));
    expect(ultimoFalloFerias()->properties->get('cuenta_hash'))->not->toBe($primera);

    config(['app.key' => 'base64:'.base64_encode(str_repeat('x', 32))]);
    event(new Failed('web', null, ['email' => 'persona@ejemplo.test']));
    expect(ultimoFalloFerias()->properties->get('cuenta_hash'))->not->toBe($primera);
});

it('no persiste una contraseña escrita por error en el campo email', function () {
    event(new Failed('web', null, ['email' => 'ClaveMalPuesta42', 'password' => 'OtraClaveDistinta42']));
    $registro = ultimoFalloFerias();

    expect($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->toJson())->not->toContain('ClaveMalPuesta42')
        ->and($registro->properties->toJson())->not->toContain('OtraClaveDistinta42');
});

it('maneja credenciales ausentes y tipos inesperados sin perder el evento', function () {
    $casos = [[], ['email' => null], ['email' => ['dato' => 'NoCopiar42']], ['email' => 42], ['email' => str_repeat('a', 255).'@ejemplo.test']];
    foreach ($casos as $credenciales) {
        $antes = Activity::where('description', 'ingreso fallido')->count();
        event(new Failed('web', null, $credenciales));
        expect(Activity::where('description', 'ingreso fallido')->count())->toBe($antes + 1)
            ->and(ultimoFalloFerias()->properties->get('cuenta_hash'))->toBeNull()
            ->and(ultimoFalloFerias()->properties->toJson())->not->toContain('NoCopiar42');
    }
});

it('sin clave de aplicación no genera una huella sin secreto', function () {
    config(['app.key' => '']);
    event(new Failed('web', null, ['email' => 'persona@ejemplo.test']));
    expect(ultimoFalloFerias()->properties->get('cuenta_hash'))->toBeNull();
});

it('deja constancia de una salida con su causante', function () {
    $usuario = User::factory()->create();
    event(new Logout('web', $usuario));
    expect(Activity::where('description', 'salida')->firstOrFail()->causer_id)->toEqual($usuario->getKey());
});

it('no guarda la dirección de origen en claro y conserva contexto mínimo', function () {
    $usuario = User::factory()->create();
    event(new Login('web', $usuario, false));
    $registro = Activity::where('description', 'ingreso')->firstOrFail();

    expect($registro->properties->toJson())->not->toContain('127.0.0.1')
        ->and($registro->properties->has('ip_hash'))->toBeTrue()
        ->and($registro->properties->has('dispositivo'))->toBeTrue()
        ->and($registro->properties->has('cuando'))->toBeTrue();
});
```

**Aceptación y verificación:** ejecutar el archivo completo en rojo y después en verde; no sustituir el registro por ausencia de actividad para pasar la privacidad. No introducir logs auxiliares que impriman credenciales. Salida esperada cero fallos. Commit local `fix(privacidad): resume el identificador de accesos fallidos`.

## Tarea 3 — Generar el enlace firmado desde APP_URL en ambos flujos

**Archivos exactos:** `app/Notifications/Auth/RestablecerContrasenaNotification.php`; crear `tests/Feature/OrigenDelRestablecimientoTest.php`. No tocar AppServiceProvider, bootstrap, proxies, panel, notificación base ni vendor.

**Contrato:** `public string $url` se mantiene porque Filament la rellena, pero su valor no se usa como autoridad para el correo. Construir **siempre** el enlace con la ruta del panel actual, token y correo del usuario, desde `config('app.url')`. Esto cubre la notificación que rellena Filament y `User::sendPasswordResetNotification()` por igual. Conservar la firma HMAC Laravel, la plantilla institucional y los minutos del broker. Filament actual no pone expiración en la URL; el token sí vence. No cambiar el host de una URL después de firmarla ni modificar el singleton global de URL durante una petición.

Añadir imports `Illuminate\Http\Request`, `Illuminate\Routing\UrlGenerator` y `LogicException`. En `toMail`, obtener `$url = $this->urlCanonica($notifiable)` y conservar el resto. Fragmento completo del método privado:

```php
private function urlCanonica(User $usuario): string
{
    $raiz = rtrim((string) config('app.url'), '/');
    $partes = parse_url($raiz);

    if (! is_array($partes)
        || ! isset($partes['scheme'], $partes['host'])
        || ! in_array($partes['scheme'], ['http', 'https'], true)
        || $partes['host'] === ''
        || isset($partes['user']) || isset($partes['pass'])
        || isset($partes['query']) || isset($partes['fragment'])) {
        throw new LogicException('APP_URL debe ser una raíz http o https válida para recuperar contraseñas.');
    }

    $panel = Filament::getCurrentOrDefaultPanel();
    if ($panel === null) {
        throw new LogicException('No hay panel para generar el enlace de recuperación.');
    }

    $generador = clone app(UrlGenerator::class);
    // setRequest reinicia también routeGenerator: un clon superficial solo
    // con forceRootUrl podría conservar el RouteUrlGenerator del original.
    $generador->setRequest(Request::create($raiz));
    $generador->forceRootUrl($raiz);
    $generador->forceScheme($partes['scheme']);

    return $generador->signedRoute(
        $panel->generateRouteName('auth.password-reset.reset'),
        ['email' => $usuario->getEmailForPasswordReset(), 'token' => $this->token],
    );
}
```

El clon conserva el resolver de clave/colección de rutas del framework y el `setRequest()` rompe la referencia cacheada de RouteUrlGenerator. No llamar `URL::swap`, modificar estado global, añadir claves propias, ni construir manualmente query/firma. Los dominios de panel configurados actualmente no fijan un dominio distinto; si el fetch revela un cambio en ese contrato, detener ese subfrente y replantear con evidencia, no reescribir silenciosamente URLs de un panel de otro dominio.

**Test de aceptación completo — escribir primero:**

```php
<?php

use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\VerificadorDeFiltraciones;
use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;
use Filament\Auth\Pages\PasswordReset\ResetPassword;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\URL;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

function enlaceDeRecuperacionFerias(RestablecerContrasenaNotification $notificacion, User $usuario): string
{
    return (string) ($notificacion->toMail($usuario)->viewData['url'] ?? '');
}

beforeEach(function () {
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    config([
        'app.url' => 'https://ferias.ejemplo.test:8443',
        'mfa.enabled' => false,
        'seguridad.filtraciones.modo' => VerificadorDeFiltraciones::APAGADO,
    ]);
    Role::findOrCreate((string) config('filament-shield.super_admin.name', 'super_admin'), 'web');
    $this->usuario = User::factory()->create(['email' => 'recuperacion@ejemplo.test']);
    $this->usuario->assignRole((string) config('filament-shield.super_admin.name', 'super_admin'));
});

it('no confía en Host ni en una url precargada y conserva la firma válida', function () {
    URL::setRequest(Request::create('http://host-ajeno.ejemplo.test/'));
    URL::forceRootUrl(null);
    URL::forceScheme(null);
    // Inicializar el RouteUrlGenerator antes del clon detecta la referencia compartida.
    route('filament.admin.auth.password-reset.request');
    $notificacion = new RestablecerContrasenaNotification('testigo-de-prueba');
    $notificacion->url = 'https://host-ajeno.ejemplo.test/robar-testigo';

    $url = enlaceDeRecuperacionFerias($notificacion, $this->usuario);
    parse_str((string) parse_url($url, PHP_URL_QUERY), $query);

    expect(parse_url($url, PHP_URL_SCHEME))->toBe('https')
        ->and(parse_url($url, PHP_URL_HOST))->toBe('ferias.ejemplo.test')
        ->and(parse_url($url, PHP_URL_PORT))->toBe(8443)
        ->and(parse_url($url, PHP_URL_PATH))->toBe('/admin/password-reset/reset')
        ->and($query['token'] ?? null)->toBe('testigo-de-prueba')
        ->and($query['email'] ?? null)->toBe($this->usuario->email)
        ->and(URL::hasValidSignature(Request::create($url)))->toBeTrue()
        ->and(URL::to('/sonda'))->toStartWith('http://host-ajeno.ejemplo.test/');
});

it('el flujo real de Filament envía un enlace canónico aunque reciba Host ajeno', function () {
    Notification::fake();
    Livewire::withHeaders(['Host' => 'host-ajeno.ejemplo.test', 'X-Forwarded-Host' => 'otro-host.ejemplo.test'])
        ->test(RequestPasswordReset::class)
        ->fillForm(['email' => $this->usuario->email])
        ->call('request')->assertHasNoFormErrors();

    Notification::assertSentTo($this->usuario, RestablecerContrasenaNotification::class, function ($n) {
        $url = enlaceDeRecuperacionFerias($n, $this->usuario);
        return $n->url !== ''
            && parse_url($url, PHP_URL_HOST) === 'ferias.ejemplo.test'
            && parse_url($url, PHP_URL_PORT) === 8443
            && URL::hasValidSignature(Request::create($url));
    });
});

it('el camino directo del modelo usa la misma raíz canónica', function () {
    Notification::fake();
    URL::setRequest(Request::create('http://host-ajeno.ejemplo.test/'));
    URL::forceRootUrl(null);
    URL::forceScheme(null);
    $this->usuario->sendPasswordResetNotification('testigo-directo');

    Notification::assertSentTo($this->usuario, RestablecerContrasenaNotification::class, function ($n) {
        $url = enlaceDeRecuperacionFerias($n, $this->usuario);
        return parse_url($url, PHP_URL_HOST) === 'ferias.ejemplo.test'
            && URL::hasValidSignature(Request::create($url));
    });
});

it('el enlace legítimo abre la pantalla y permite usar un token real', function () {
    $broker = Password::broker(Filament::getAuthPasswordBroker());
    $token = $broker->createToken($this->usuario);
    $url = enlaceDeRecuperacionFerias(new RestablecerContrasenaNotification($token), $this->usuario);

    $this->get($url)->assertOk();

    Livewire::test(ResetPassword::class, ['email' => $this->usuario->email, 'token' => $token])
        ->fillForm(['password' => 'PruebaNueva42Segura', 'passwordConfirmation' => 'PruebaNueva42Segura'])
        ->call('resetPassword')->assertHasNoFormErrors();

    expect(Hash::check('PruebaNueva42Segura', $this->usuario->fresh()->password))->toBeTrue()
        ->and($broker->tokenExists($this->usuario, $token))->toBeFalse();
});

it('conserva la caducidad del token del broker', function () {
    $broker = Password::broker(Filament::getAuthPasswordBroker());
    $token = $broker->createToken($this->usuario);
    expect($broker->tokenExists($this->usuario, $token))->toBeTrue();

    $nombre = Filament::getAuthPasswordBroker() ?? Password::getDefaultDriver();
    $minutos = (int) config('auth.passwords.'.$nombre.'.expire', 60);
    $this->travel($minutos + 1)->minutes();
    expect($broker->tokenExists($this->usuario, $token))->toBeFalse();
});

it('permite la raíz local configurada sin forzar https ni perder el puerto', function () {
    config(['app.url' => 'http://localhost:8061']);
    $url = enlaceDeRecuperacionFerias(new RestablecerContrasenaNotification('testigo-local'), $this->usuario);

    expect($url)->toStartWith('http://localhost:8061/admin/password-reset/reset?')
        ->and(URL::hasValidSignature(Request::create($url)))->toBeTrue();
});

it('rechaza APP_URL inválida en lugar de usar Host como alternativa', function () {
    foreach (['', 'javascript:alert(1)', 'https://usuario:clave@ferias.ejemplo.test', 'https://ferias.ejemplo.test/?origen=otro'] as $raiz) {
        config(['app.url' => $raiz]);
        expect(fn () => enlaceDeRecuperacionFerias(
            new RestablecerContrasenaNotification('testigo'), $this->usuario,
        ))->toThrow(LogicException::class);
    }
});
```

**Aceptación y verificación:** en base deben fallar los casos de Host y URL precargada; después todos verdes. Además ejecutar `CorreoRestablecerContrasenaTest.php` y `SecretosFueraDeLaColaTest.php` sin modificar sus garantías. Ninguna notificación sale a un dominio ajeno; la prueba verifica la firma real y un GET real, no solo la presencia del texto `signature=`. No requiere correo real: Notification::fake. No llamar servicios de filtraciones en tests: APAGADO se fija únicamente en su configuración de pruebas. Commit local `fix(auth): fija el origen de los enlaces de recuperación`.

## Tarea 4 — Validación integrada y evidencia para revisión

**Archivos de evidencia exactos:** `.superpowers/minimax/ferias-tres-medios-20261026/verificacion.txt`, `reporte.md` y, solo si se bloquea una dependencia, `bloqueo.md`. El plan/copia sellados se administran con la skill, no editar sus revisiones. Ningún test usa credenciales reales, correo de producción ni consultas contra Firestore.

Validación realizada al preparar **este documento**, sin implementar: los tres archivos PHP completos de aceptación y los dos fragmentos de métodos se extrajeron fuera del repositorio y pasaron `php -l` (cinco salidas 0). Se confirmó en vendor la existencia de `Livewire::withHeaders`, `Filament::setCurrentPanel`, `PasswordBroker::createToken/tokenExists`, `Select::disableOptionWhen`, `assertHasFormErrors` y `UrlGenerator::setRequest/signedRoute`. Esto comprueba sintaxis/APIs observadas; **Pest, Pint y PHPStan del cambio todavía no se han ejecutado** porque el código aún no está implementado. Sus resultados los debe aportar MiniMax con la ejecución real descrita a continuación.

Antes de ejecutar pruebas resolver el entorno de ese worktree: `make test` **no construye ni monta automáticamente el worktree**. Solo usar un contenedor de prueba cuyo bind mount apunte exactamente a ese worktree y cuyo comando vea los archivos del commit de entrega. No usar `docker compose exec` sobre la app compartida suponiendo que ejecuta el checkout nuevo. El coordinador debe comprobar el montaje o ejecutar con PHP local y dependencias disponibles en un entorno aislado. Si no hay entorno aislado, registrar el bloqueo literal y no fabricar un verde. No arrancar/recrear servicios de producción para obtenerlo.

La guardia `tests/bootstrap.php:11-26` exige ausencia de `bootstrap/cache/config.php` y DB_DATABASE terminada en `_test`, antes de RefreshDatabase. No borrar una config cacheada del checkout compartido. Cada ejecución usa esquema aislado; no correr dos workers contra `sistema_test` simultáneamente. Guardar comando, salida y código de retorno reales; activar `set -o pipefail` al usar tee.

Comandos reales, desde el worktree y **solo una vez demostrado el entorno correcto**:

```bash
set -o pipefail
EVIDENCIA=.superpowers/minimax/ferias-tres-medios-20261026
mkdir -p "$EVIDENCIA"

# Variante PHP local: el entorno de prueba ya tiene conectividad a SU DB aislada.
# El prefijo DB_DATABASE también satisface la guardia antes de que PHPUnit lea XML.
DB_DATABASE=sistema_test php -d memory_limit=1G ./vendor/bin/pest \
  tests/Feature/DelegacionAcotadaDeUsuariosTest.php \
  tests/Feature/EscaladaDePrivilegiosTest.php \
  tests/Feature/EscaladaDeRolesTest.php \
  tests/Feature/CandadoDeRolAdministradorTest.php \
  tests/Feature/UserResourceEliminacionTest.php \
  tests/Feature/PoliciesDelPanelTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/OrigenDelRestablecimientoTest.php \
  tests/Feature/CorreoRestablecerContrasenaTest.php \
  tests/Feature/SecretosFueraDeLaColaTest.php \
  2>&1 | tee -a "$EVIDENCIA/verificacion.txt"

./vendor/bin/pint --test \
  app/Policies/UserPolicy.php \
  app/Support/GuardaDeRolAdministrador.php \
  app/Filament/Resources/UserResource.php \
  app/Filament/Resources/UserResource/Pages/CreateUser.php \
  app/Filament/Resources/UserResource/Pages/EditUser.php \
  app/Listeners/RegistrarAcceso.php \
  app/Notifications/Auth/RestablecerContrasenaNotification.php \
  tests/Feature/DelegacionAcotadaDeUsuariosTest.php \
  tests/Feature/RegistroDeAccesosTest.php \
  tests/Feature/OrigenDelRestablecimientoTest.php \
  2>&1 | tee -a "$EVIDENCIA/verificacion.txt"

./vendor/bin/phpstan analyse --memory-limit=1G 2>&1 | tee -a "$EVIDENCIA/verificacion.txt"
```

Si el entorno demostrado es el contenedor aislado del worktree, ejecutar los comandos equivalentes dentro de ese contenedor sin copiar secretos. El Makefile ofrece realmente `make DC_EXEC_FLAGS=-T test`, que corre la suite completa con `-e DB_DATABASE=sistema_test`; `make pint-test` no toma ese flag y usa `docker compose exec app ./vendor/bin/pint --test`. No inventar `make stan`, target ausente en este repo. Para filtrado Pest en contenedor, usar explícitamente `docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest <lista-de-arriba>` cuando el compose del worktree identifique su contenedor propio. Después de los focalizados, correr la suite completa con `make DC_EXEC_FLAGS=-T test` en ese entorno o el equivalente local `DB_DATABASE=sistema_test php -d memory_limit=1G ./vendor/bin/pest`. No correr ambas variantes por rutina.

Resultado esperado: cero fallos focalizados, Pint y PHPStan con salida 0, suite completa verde. Si una validación más amplia revela un fallo previo, comprobarlo sobre el commit base en un entorno aislado equivalente, conservar evidencia completa (no un tail sin detalle) y dejarlo identificado; no declarar suite completa verde. Si un test nuevo falla por una API/contrato que el fetch cambió, documentar y volver al arquitecto antes de variar sus criterios.

Ejecutar también los dos escáneres locales exigidos por la skill sobre el diff antes de revisión, sin usar overrides ni cambiar el escáner/pin:

```bash
red-team-fuzzer . 2>&1 | tee -a "$EVIDENCIA/verificacion.txt"
universal-pattern-detector --with-semgrep . 2>&1 | tee -a "$EVIDENCIA/verificacion.txt"
git diff --check
git status --short
```

Un hallazgo alto o código 1 se resuelve antes de pedir revisión. Si un comando no existe o necesita acceso no disponible, conservar el error exacto como pendiente, no omitirlo ni simularlo. El resumen consigna commit base/HEAD, IDs de subagentes que realmente trabajaron, códigos de salida, rojo/verde observado, límites y archivos cambiados. El coordinador revisa todo el diff por PII, alcance y propiedad de archivos, y después solicita revisión externa mediante la skill. Esta especificación no concede APROBADO; no alterar tests, plan o revisión para conseguirlo.

## Fuera de alcance

- Push, PR, merge, release, despliegue y cambios de SOPS/credenciales/variables de GitHub. La entrega es local y revisable; una autorización de publicación previa se ejecuta por el coordinador después de aprobación definitiva y checks correspondientes.
- El PR de Redis/upload_progress y cualquier otro worker en curso.
- Reescritura de todo el RBAC, nuevos niveles de roles, políticas generales de borrado masivo y rediseño de SSO. El hallazgo de toma de cuenta se cierra en create/update/asignación; las garantías de borrado existentes se mantienen y se ejecutan sus tests de regresión.
- Actualizaciones de dependencias, migraciones, limpieza del historial de activity_log, rotación de app.key, redacción retroactiva de PII y nuevos campos de BD.
- TrustHosts global, confianza adicional en proxies, estado global de URLs, nuevos servicios o patrones de diseño.
- Modificar hooks, allowlists, pins de Strix, límites del pool o eludir el rechazo automático previo de otra tarea.

PLAN_LISTO
