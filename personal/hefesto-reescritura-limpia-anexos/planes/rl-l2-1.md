# Plan rl-l2-1 — Auditoría y onboarding de `hefesto/laravel-shared` (reescritura limpia)

Objetivo: escribir desde cero, en el paquete `hefesto/laravel-shared` 1.0.0 (namespace `Hefesto\Shared\`), las tres
políticas por permiso y las cuatro páginas base de Filament que usan los sistemas de Hefesto. Este repositorio no
tiene historia previa y así debe seguir: **no busques, descargues ni consultes ninguna otra implementación** de estas
clases (ni de GitHub, ni de Packagist, ni de cachés). Todo lo que necesitas está en este plan. Sí puedes y debes leer
el `vendor/` que instala este repo (Filament 5, spatie/laravel-permission 7, spatie/laravel-activitylog 4) para
confirmar firmas de esas librerías públicas.

Prohibido escribir las palabras «muni», «municipal» o «Graneros» en código, comentarios, nombres o textos.

## Diagnóstico

Este repo ya trae (carril L0) el esqueleto: `composer.json` (Filament `^5.10.1` y `spatie/laravel-permission` `^7.0`
en `require-dev` y `suggest`; `spatie/laravel-activitylog` `^4.12` en `require`), el provider
`Hefesto\Shared\HefestoSharedServiceProvider`, `tests/TestCase.php` (`Hefesto\Shared\Tests\TestCase`, testbench con
SQLite en memoria), `tests/Pest.php`, `phpstan.neon` (nivel 8), `pint.json` y el CI. Comprueba antes de empezar:

```bash
test -f tests/TestCase.php && test -f tests/Pest.php && grep -q 'spatie/laravel-permission' composer.json \
  && grep -q 'filament/filament' composer.json && echo L0-OK
```

Si no imprime `L0-OK`, detente y reporta: este plan no crea el esqueleto.

Lo que esperan los consumidores (cuatro sistemas Laravel de Hefesto, idénticos en esta área):

- `app/Policies/RolePolicy.php:7,25` — `class RolePolicy extends \Hefesto\Shared\Auditoria\RolePolicy {}` sin cuerpo.
  La registra filament-shield por la ruta del archivo para `Spatie\Permission\Models\Role`. La base **no puede ser
  `final`** y debe funcionar heredada sin configurar nada.
- `app/Providers/AppServiceProvider.php` (calify-fit-api `:310`, `:317`) —
  `Gate::policy(Spatie\Activitylog\Models\Activity::class, \Hefesto\Shared\Auditoria\ActivityPolicy::class)` y
  `Gate::policy(App\Models\OnboardingTour::class, \Hefesto\Shared\Onboarding\OnboardingTourPolicy::class)`.
  El modelo `OnboardingTour` es del consumidor: la política del paquete no puede tiparlo.
- `app/Filament/Resources/ActivityResource/Pages/ListActivities.php:6,8` —
  `class ListActivities extends \Hefesto\Shared\Auditoria\Pages\ListActivitiesBase { protected static string $resource = ActivityResource::class; }`
- `app/Filament/Resources/OnboardingTourResource/Pages/{ListOnboardingTours,CreateOnboardingTour,EditOnboardingTour}.php:6,8`
  — lo mismo con `\Hefesto\Shared\Onboarding\Pages\{ListOnboardingToursBase,CreateOnboardingTourBase,EditOnboardingTourBase}`.
- `config/filament-shield.php` de los consumidores fija permisos `snake` con separador `_`:
  `<accion_snake>_<modelo_snake>` (`view_any_role`, `update_onboarding_tour`, `delete_activity`). El rol
  `super_admin` lo resuelve un `Gate::before` de Shield: **las políticas no reconocen ningún rol**.
- `tests/Feature/PoliciesDelPanelTest.php:157-192` de los consumidores: sin permiso `false`; con el permiso exacto
  `true`; el permiso de otro recurso no abre. `PoliciesCubrenTodoTest.php:124` construye las políticas con `new $clase`.
- En Filament, un modelo sin política queda ABIERTO: que la política exista y niegue sin permiso es la propiedad de
  seguridad central.

Decisiones del arquitecto para esta reescritura:

1. Los doce métodos de política (`viewAny, view, create, update, delete, deleteAny, restore, restoreAny, forceDelete,
   forceDeleteAny, replicate, reorder`) se mapean así al prefijo del permiso:

   | Método | Recibe registro | Prefijo |
   |---|---|---|
   | viewAny | no | `view_any_` |
   | view | sí | `view_` |
   | create | no | `create_` |
   | update | sí | `update_` |
   | delete | sí | `delete_` |
   | deleteAny | no | `delete_any_` |
   | restore | sí | `restore_` |
   | restoreAny | no | `restore_any_` |
   | forceDelete | sí | `force_delete_` |
   | forceDeleteAny | no | `force_delete_any_` |
   | replicate | sí | `replicate_` |
   | reorder | no | `reorder_` |

2. `RolePolicy` (sufijo `role`): Shield solo genera `view_any, view, create, update, delete` para roles. Los otros
   siete (`deleteAny, restore, restoreAny, forceDelete, forceDeleteAny, replicate, reorder`) **niegan siempre**,
   aunque el usuario tenga un permiso con ese nombre.
3. `ActivityPolicy` (sufijo `activity`) y `OnboardingTourPolicy` (sufijo `onboarding_tour`): los doce por permiso.
   `update_activity`/`delete_activity` conceden (compatibilidad con los consumidores; el riesgo de trazabilidad se
   informa aparte, no se resuelve acá).
4. `ListActivitiesBase`: sin acciones de cabecera (auditoría de solo lectura). `ListOnboardingToursBase`: una
   `CreateAction`. `CreateOnboardingTourBase`: tras crear redirige a la edición del registro (los pasos se gestionan
   allí). `EditOnboardingTourBase`: una `DeleteAction`. Ninguna base sobrescribe `canAccess`, `authorizeAccess` ni
   `getRelationManagers`.
5. El provider del paquete **no** registra estas políticas ni referencia estas clases: así el paquete arranca sin
   Filament ni spatie/laravel-permission instalados.

## Patrones de diseño (Refactoring Guru)

**Sí: Template Method** (https://refactoring.guru/es/design-patterns/template-method). Regla de conveniencia: se
aplica solo si se cumple una condición de aplicabilidad; aquí se cumple «permitir a los clientes extender solo pasos
particulares del algoritmo»: hay tres casos reales (role, activity, onboarding_tour) que comparten el mismo algoritmo
de doce métodos y solo difieren en un paso, el sufijo del permiso (y RolePolicy sobrescribe siete métodos para negar).
Una clase base abstracta `Hefesto\Shared\Auditoria\PoliticaPorPermiso` con el paso abstracto `sufijo()` evita
triplicar 36 métodos idénticos.

## Tarea 1: Políticas por permiso

Archivos a crear:

- `src/Auditoria/PoliticaPorPermiso.php`
- `src/Auditoria/RolePolicy.php`
- `src/Auditoria/ActivityPolicy.php`
- `src/Onboarding/OnboardingTourPolicy.php`
- `tests/Auditoria/Fixtures/UsuarioDePrueba.php`
- `tests/Auditoria/Fixtures/TourDePrueba.php`
- `tests/Auditoria/PoliticasPorPermisoTest.php`

Contrato de `PoliticaPorPermiso` (abstracta, `declare(strict_types=1)`):

```php
namespace Hefesto\Shared\Auditoria;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Foundation\Auth\User;

abstract class PoliticaPorPermiso
{
    /** Sufijo snake del permiso: «role», «activity», «onboarding_tour». */
    abstract protected function sufijo(): string;

    public function viewAny(User $usuario): bool;              // view_any_<sufijo>
    public function view(User $usuario, Model $registro): bool; // view_<sufijo>
    public function create(User $usuario): bool;
    public function update(User $usuario, Model $registro): bool;
    public function delete(User $usuario, Model $registro): bool;
    public function deleteAny(User $usuario): bool;
    public function restore(User $usuario, Model $registro): bool;
    public function restoreAny(User $usuario): bool;
    public function forceDelete(User $usuario, Model $registro): bool;
    public function forceDeleteAny(User $usuario): bool;
    public function replicate(User $usuario, Model $registro): bool;
    public function reorder(User $usuario): bool;

    /** Única consulta: $usuario->can($prefijo.$this->sufijo()), devuelto como bool. */
    protected function permite(User $usuario, string $prefijo): bool;
}
```

Reglas:
- Cada método público devuelve `$this->permite($usuario, '<prefijo>')` con el prefijo de la tabla del diagnóstico.
  El registro no se mira (decide solo el permiso).
- `permite()` usa `$usuario->can(...)` (el `Gate` de Laravel, que spatie/laravel-permission conecta con sus permisos
  y donde Shield intercepta `super_admin`). No consulta roles, ni nombres de rol, ni cachea nada.
- El usuario **no** es nullable (falla cerrada ante un invitado). Sin constructor, sin estado.
- No importar nada de `Spatie\` ni de `Filament\` en estos cuatro archivos.
- `RolePolicy`: `class RolePolicy extends PoliticaPorPermiso` (no `final`), `sufijo()` = `'role'`, y sobrescribe
  `deleteAny, restore, restoreAny, forceDelete, forceDeleteAny, replicate, reorder` con la misma firma devolviendo
  `false`. Docblock de clase: Shield solo genera permisos de ver, crear, editar y borrar para roles; el resto niega.
- `ActivityPolicy`: `sufijo()` = `'activity'`. `OnboardingTourPolicy` (namespace `Hefesto\Shared\Onboarding`):
  extiende `Hefesto\Shared\Auditoria\PoliticaPorPermiso`, `sufijo()` = `'onboarding_tour'`. Ninguna es `final`.

Fixtures:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Shared\Tests\Auditoria\Fixtures;

use Illuminate\Foundation\Auth\User;
use Spatie\Permission\Traits\HasRoles;

final class UsuarioDePrueba extends User
{
    use HasRoles;

    protected $table = 'users';

    protected $guarded = [];
}
```

```php
<?php

declare(strict_types=1);

namespace Hefesto\Shared\Tests\Auditoria\Fixtures;

use Illuminate\Database\Eloquent\Model;

/** Modelo cualquiera: la política de recorridos no depende del modelo del sistema que la usa. */
final class TourDePrueba extends Model
{
    protected $table = 'onboarding_tours';
}
```

Test completo `tests/Auditoria/PoliticasPorPermisoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Auditoria\ActivityPolicy;
use Hefesto\Shared\Auditoria\RolePolicy;
use Hefesto\Shared\Onboarding\OnboardingTourPolicy;
use Hefesto\Shared\Tests\Auditoria\Fixtures\TourDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\UsuarioDePrueba;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Schema;
use Spatie\Activitylog\ActivitylogServiceProvider;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;
use Spatie\Permission\PermissionServiceProvider;

/** @return array<string, array{0: string, 1: bool}> método => [prefijo, recibe registro] */
function l2_metodos(): array
{
    return [
        'viewAny' => ['view_any_', false],
        'view' => ['view_', true],
        'create' => ['create_', false],
        'update' => ['update_', true],
        'delete' => ['delete_', true],
        'deleteAny' => ['delete_any_', false],
        'restore' => ['restore_', true],
        'restoreAny' => ['restore_any_', false],
        'forceDelete' => ['force_delete_', true],
        'forceDeleteAny' => ['force_delete_any_', false],
        'replicate' => ['replicate_', true],
        'reorder' => ['reorder_', false],
    ];
}

/** Métodos que RolePolicy niega siempre. */
function l2_rol_siempre_niega(): array
{
    return ['deleteAny', 'restore', 'restoreAny', 'forceDelete', 'forceDeleteAny', 'replicate', 'reorder'];
}

function l2_usuario(string ...$permisos): UsuarioDePrueba
{
    $usuario = UsuarioDePrueba::query()->create([
        'name' => 'Persona de prueba',
        'email' => uniqid('persona', true).'@ejemplo.test',
        'password' => 'no-se-usa',
    ]);

    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
        $usuario->givePermissionTo($permiso);
    }

    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $usuario->refresh();
}

function l2_consultar(UsuarioDePrueba $usuario, string $metodo, string $modelo): bool
{
    [, $conRegistro] = l2_metodos()[$metodo];

    return Gate::forUser($usuario)->allows($metodo, $conRegistro ? new $modelo : $modelo);
}

beforeEach(function (): void {
    $this->app->register(PermissionServiceProvider::class);
    $this->app->register(ActivitylogServiceProvider::class);
    config()->set('auth.providers.users.model', UsuarioDePrueba::class);

    if (! Schema::hasTable('users')) {
        Schema::create('users', function (Blueprint $tabla): void {
            $tabla->id();
            $tabla->string('name');
            $tabla->string('email')->unique();
            $tabla->string('password');
            $tabla->rememberToken();
            $tabla->timestamps();
        });
    }

    if (! Schema::hasTable('permissions')) {
        $stub = dirname(__DIR__, 2).'/vendor/spatie/laravel-permission/database/migrations/create_permission_tables.php.stub';
        (require $stub)->up();
    }

    app(PermissionRegistrar::class)->forgetCachedPermissions();

    Gate::policy(Role::class, RolePolicy::class);
    Gate::policy(Activity::class, ActivityPolicy::class);
    Gate::policy(TourDePrueba::class, OnboardingTourPolicy::class);
});

dataset('politicas', [
    'roles' => [RolePolicy::class, Role::class, 'role'],
    'auditoría' => [ActivityPolicy::class, Activity::class, 'activity'],
    'recorridos guiados' => [OnboardingTourPolicy::class, TourDePrueba::class, 'onboarding_tour'],
]);

it('queda registrada y se resuelve para su modelo', function (string $politica, string $modelo): void {
    expect(Gate::getPolicyFor($modelo))->toBeInstanceOf($politica);
})->with('politicas');

it('sin permisos niega los doce métodos con false estricto', function (string $politica, string $modelo): void {
    $usuario = l2_usuario();

    foreach (l2_metodos() as $metodo => [, $conRegistro]) {
        $directo = $conRegistro
            ? (new $politica)->{$metodo}($usuario, new $modelo)
            : (new $politica)->{$metodo}($usuario);

        expect($directo)->toBeFalse("{$politica}::{$metodo} directo")
            ->and(l2_consultar($usuario, $metodo, $modelo))->toBeFalse("{$politica}::{$metodo} por Gate");
    }
})->with('politicas');

it('cada permiso abre solo su método', function (string $politica, string $modelo, string $sufijo): void {
    foreach (l2_metodos() as $metodo => [$prefijo]) {
        $usuario = l2_usuario($prefijo.$sufijo);
        $esperado = ! ($politica === RolePolicy::class && in_array($metodo, l2_rol_siempre_niega(), true));

        expect(l2_consultar($usuario, $metodo, $modelo))->toBe($esperado, "{$metodo} con {$prefijo}{$sufijo}");

        foreach (array_keys(l2_metodos()) as $otro) {
            if ($otro !== $metodo) {
                expect(l2_consultar($usuario, $otro, $modelo))->toBeFalse("{$otro} con {$prefijo}{$sufijo}");
            }
        }
    }
})->with('politicas');

it('devuelve true estricto al llamarla directo con el permiso', function (string $politica, string $modelo, string $sufijo): void {
    $usuario = l2_usuario('view_any_'.$sufijo, 'update_'.$sufijo);

    expect((new $politica)->viewAny($usuario))->toBeTrue()
        ->and((new $politica)->update($usuario, new $modelo))->toBeTrue();
})->with('politicas');

it('el permiso de otro recurso no abre la puerta', function (): void {
    $usuario = l2_usuario('view_any_activity', 'create_activity', 'update_activity');

    expect(l2_consultar($usuario, 'viewAny', Role::class))->toBeFalse()
        ->and(l2_consultar($usuario, 'create', Role::class))->toBeFalse()
        ->and(l2_consultar($usuario, 'update', Role::class))->toBeFalse()
        ->and(l2_consultar($usuario, 'viewAny', TourDePrueba::class))->toBeFalse()
        ->and(l2_consultar(l2_usuario('view_any_onboarding_tour'), 'viewAny', Activity::class))->toBeFalse();
});

it('no reconoce roles por su nombre: un super_admin sin permisos queda fuera', function (string $politica, string $modelo): void {
    $usuario = l2_usuario();
    Role::findOrCreate('super_admin', 'web');
    Role::findOrCreate('administrator', 'web');
    $usuario->assignRole('super_admin', 'administrator');
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $usuario->refresh();

    foreach (array_keys(l2_metodos()) as $metodo) {
        expect(l2_consultar($usuario, $metodo, $modelo))->toBeFalse("{$metodo}");
    }
})->with('politicas');

it('rol con permisos: los concede a través del rol, no por su nombre', function (): void {
    $usuario = l2_usuario();
    Permission::findOrCreate('view_any_onboarding_tour', 'web');
    Role::findOrCreate('editor', 'web')->givePermissionTo('view_any_onboarding_tour');
    $usuario->assignRole('editor');
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(l2_consultar($usuario->refresh(), 'viewAny', TourDePrueba::class))->toBeTrue()
        ->and(l2_consultar($usuario, 'create', TourDePrueba::class))->toBeFalse();
});

it('solo vale el nombre de permiso con guion bajo, no el antiguo con dos puntos', function (): void {
    $usuario = l2_usuario('view_any_onboarding::tour');

    expect(l2_consultar($usuario, 'viewAny', TourDePrueba::class))->toBeFalse();
});

it('RolePolicy niega siempre los siete métodos que Shield no genera para roles', function (): void {
    $permisos = array_map(fn (array $par): string => $par[0].'role', array_values(l2_metodos()));
    $usuario = l2_usuario(...$permisos);

    foreach (l2_metodos() as $metodo => $par) {
        expect(l2_consultar($usuario, $metodo, Role::class))
            ->toBe(! in_array($metodo, l2_rol_siempre_niega(), true), $metodo);
    }
});

it('una subclase vacía de RolePolicy se comporta igual que la base', function (): void {
    $subclase = get_class(new class extends RolePolicy {});
    Gate::policy(Role::class, $subclase);

    expect(l2_consultar(l2_usuario(), 'viewAny', Role::class))->toBeFalse()
        ->and(l2_consultar(l2_usuario('view_any_role'), 'viewAny', Role::class))->toBeTrue()
        ->and(l2_consultar(l2_usuario('view_any_role'), 'delete', Role::class))->toBeFalse();
});

it('authorize sin permiso lanza AuthorizationException', function (): void {
    Gate::forUser(l2_usuario())->authorize('viewAny', Activity::class);
})->throws(AuthorizationException::class);

it('un permiso dado después se nota sin cachés propias de la política', function (): void {
    $usuario = l2_usuario();
    expect(l2_consultar($usuario, 'viewAny', Activity::class))->toBeFalse();

    Permission::findOrCreate('view_any_activity', 'web');
    $usuario->givePermissionTo('view_any_activity');
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(l2_consultar($usuario->refresh(), 'viewAny', Activity::class))->toBeTrue();
});

it('son heredables, sin estado y con los doce métodos públicos tipados al usuario', function (string $politica): void {
    $clase = new ReflectionClass($politica);

    expect($clase->isFinal())->toBeFalse()
        ->and($clase->isAbstract())->toBeFalse()
        ->and($clase->getConstructor()?->getNumberOfRequiredParameters() ?? 0)->toBe(0)
        ->and($clase->getProperties())->toBe([]);

    foreach (l2_metodos() as $metodo => [, $conRegistro]) {
        $reflejo = $clase->getMethod($metodo);
        $primero = $reflejo->getParameters()[0];
        $tipo = $primero->getType();

        expect($reflejo->isPublic())->toBeTrue()
            ->and($reflejo->isStatic())->toBeFalse()
            ->and($reflejo->getNumberOfParameters())->toBe($conRegistro ? 2 : 1)
            ->and((string) $reflejo->getReturnType())->toBe('bool')
            ->and($tipo)->toBeInstanceOf(ReflectionNamedType::class)
            ->and($tipo->allowsNull())->toBeFalse()
            ->and(is_a($tipo->getName(), Authenticatable::class, true))->toBeTrue();
    }
})->with([RolePolicy::class, ActivityPolicy::class, OnboardingTourPolicy::class]);
```

Notas para el constructor:
- Antes de escribir el test, confirma en `vendor/spatie/laravel-permission/database/migrations/` el nombre exacto del
  stub (`create_permission_tables.php.stub`). Si en la versión instalada cambió, ajusta SOLO esa ruta en el test.
- Si `tests/TestCase.php` ya crea la tabla `users`, el `if (! Schema::hasTable(...))` lo respeta.
- Si PHPStan analiza `tests/` y protesta por `new $politica`/`new $modelo` dinámicos, agrega en el test los
  `/** @var class-string<...> $x */` necesarios; no bajes el nivel ni uses baseline.

Verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 1 --rojo 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pest tests/Auditoria/PoliticasPorPermisoTest.php'
# (antes de crear src/: debe fallar porque las clases no existen)
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 1 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Auditoria/PoliticasPorPermisoTest.php'
```

Salida esperada: el rojo sale ≠ 0; el verde sale 0 con todos los tests de `PoliticasPorPermisoTest` pasando.

Criterios de aceptación:
- Los cuatro archivos de `src/` existen con los FQCN exactos; ninguno es `final`; ninguno importa `Spatie\` ni
  `Filament\` (`! grep -l -E 'Spatie\\|Filament\\' src/Auditoria/PoliticaPorPermiso.php src/Auditoria/RolePolicy.php src/Auditoria/ActivityPolicy.php src/Onboarding/OnboardingTourPolicy.php`).
- Ninguna política contiene la cadena `super_admin` ni consulta roles (`! grep -rn -E 'hasRole|super_admin|getRoleNames' src/Auditoria src/Onboarding`).

Commit: `git commit --only -- src/Auditoria src/Onboarding/OnboardingTourPolicy.php tests/Auditoria` con mensaje
«Políticas por permiso de roles, auditoría y recorridos guiados» (sin atribución a IA).

## Tarea 2: Páginas base de Filament

Archivos a crear:

- `src/Auditoria/Pages/ListActivitiesBase.php`
- `src/Onboarding/Pages/ListOnboardingToursBase.php`
- `src/Onboarding/Pages/CreateOnboardingTourBase.php`
- `src/Onboarding/Pages/EditOnboardingTourBase.php`
- `tests/Auditoria/Fixtures/RecursoDeAuditoriaDePrueba.php`
- `tests/Auditoria/Fixtures/RecursoDeToursDePrueba.php`
- `tests/Auditoria/Fixtures/PaginasDePrueba.php` (cuatro subclases concretas en un archivo, o un archivo por clase si
  Pint/PSR-4 lo exige: en ese caso `ListadoDeAuditoriaDePrueba.php`, `ListadoDeToursDePrueba.php`,
  `AltaDeTourDePrueba.php`, `EdicionDeTourDePrueba.php`; usa un archivo por clase).
- `tests/Auditoria/PaginasBaseTest.php`

Primero confirma en el `vendor/` instalado (Filament 5): que `Filament\Resources\Pages\Page` declara
`protected static string $resource;`, que `ListRecords`, `CreateRecord` y `EditRecord` están en
`Filament\Resources\Pages\`, que `getHeaderActions()` es `protected function getHeaderActions(): array`, que
`getRedirectUrl()` en `CreateRecord` es `protected function getRedirectUrl(): string`, que las acciones son
`Filament\Actions\CreateAction` y `Filament\Actions\DeleteAction`, y cómo se declara `$model` en
`Filament\Resources\Resource` (para las fixtures). Si algo difiere, sigue la firma real del vendor y anótalo en el
mensaje del commit.

Contrato:

```php
namespace Hefesto\Shared\Auditoria\Pages;
abstract class ListActivitiesBase extends \Filament\Resources\Pages\ListRecords
{
    // Auditoría de solo lectura: ninguna acción de cabecera.
    protected function getHeaderActions(): array { return []; }
}

namespace Hefesto\Shared\Onboarding\Pages;
abstract class ListOnboardingToursBase extends \Filament\Resources\Pages\ListRecords
{
    protected function getHeaderActions(): array { return [\Filament\Actions\CreateAction::make()]; }
}

abstract class CreateOnboardingTourBase extends \Filament\Resources\Pages\CreateRecord
{
    // Tras crear, a la edición del recorrido: los pasos se gestionan ahí.
    protected function getRedirectUrl(): string
    {
        return static::getResource()::getUrl('edit', ['record' => $this->getRecord()]);
    }
}

abstract class EditOnboardingTourBase extends \Filament\Resources\Pages\EditRecord
{
    protected function getHeaderActions(): array { return [\Filament\Actions\DeleteAction::make()]; }
}
```

Las cuatro son `abstract`, no redeclaran `$resource`, y no sobrescriben `canAccess`, `authorizeAccess`,
`getRelationManagers` ni `mount`. Docblock de clase de una línea en cada una. PHPDoc de retorno
`@return array<\Filament\Actions\Action>` donde aplique.

Fixtures (namespace `Hefesto\Shared\Tests\Auditoria\Fixtures`):
- `RecursoDeAuditoriaDePrueba extends Filament\Resources\Resource` con `$model = Spatie\Activitylog\Models\Activity::class`
  y `getPages()` devolviendo `['index' => ListadoDeAuditoriaDePrueba::route('/')]`.
- `RecursoDeToursDePrueba extends Filament\Resources\Resource` con `$model = TourDePrueba::class` y `getPages()`
  devolviendo `index`, `create` (`/create`) y `edit` (`/{record}/edit`) con las fixtures de abajo.
- `ListadoDeAuditoriaDePrueba extends ListActivitiesBase`, `ListadoDeToursDePrueba extends ListOnboardingToursBase`,
  `AltaDeTourDePrueba extends CreateOnboardingTourBase`, `EdicionDeTourDePrueba extends EditOnboardingTourBase`:
  cada una SOLO con `protected static string $resource = <Recurso>::class;` (igual que los consumidores).

Test completo `tests/Auditoria/PaginasBaseTest.php`:

```php
<?php

declare(strict_types=1);

use Filament\Actions\CreateAction;
use Filament\Actions\DeleteAction;
use Filament\Resources\Pages\CreateRecord;
use Filament\Resources\Pages\EditRecord;
use Filament\Resources\Pages\ListRecords;
use Filament\Resources\Pages\PageRegistration;
use Hefesto\Shared\Auditoria\Pages\ListActivitiesBase;
use Hefesto\Shared\Onboarding\Pages\CreateOnboardingTourBase;
use Hefesto\Shared\Onboarding\Pages\EditOnboardingTourBase;
use Hefesto\Shared\Onboarding\Pages\ListOnboardingToursBase;
use Hefesto\Shared\Tests\Auditoria\Fixtures\AltaDeTourDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\EdicionDeTourDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\ListadoDeAuditoriaDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\ListadoDeToursDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\RecursoDeAuditoriaDePrueba;
use Hefesto\Shared\Tests\Auditoria\Fixtures\RecursoDeToursDePrueba;

/** @return list<mixed> */
function l2_acciones_de_cabecera(string $pagina): array
{
    $instancia = (new ReflectionClass($pagina))->newInstanceWithoutConstructor();
    $metodo = new ReflectionMethod($instancia, 'getHeaderActions');

    return array_values($metodo->invoke($instancia));
}

dataset('bases', [
    'auditoría' => [ListActivitiesBase::class, ListRecords::class, ListadoDeAuditoriaDePrueba::class, RecursoDeAuditoriaDePrueba::class, '/'],
    'listado de recorridos' => [ListOnboardingToursBase::class, ListRecords::class, ListadoDeToursDePrueba::class, RecursoDeToursDePrueba::class, '/'],
    'alta de recorrido' => [CreateOnboardingTourBase::class, CreateRecord::class, AltaDeTourDePrueba::class, RecursoDeToursDePrueba::class, '/create'],
    'edición de recorrido' => [EditOnboardingTourBase::class, EditRecord::class, EdicionDeTourDePrueba::class, RecursoDeToursDePrueba::class, '/{record}/edit'],
]);

it('es abstracta, extiende la página correcta de Filament y no fija el recurso', function (string $base, string $padre): void {
    $clase = new ReflectionClass($base);

    expect($clase->isAbstract())->toBeTrue()
        ->and($clase->isSubclassOf($padre))->toBeTrue()
        ->and($clase->getProperty('resource')->getDeclaringClass()->getName())->not->toBe($base);
})->with('bases');

it('una subclase que solo fija $resource es usable y registrable', function (string $base, string $padre, string $pagina, string $recurso, string $ruta): void {
    expect(is_subclass_of($pagina, $base))->toBeTrue()
        ->and($pagina::getResource())->toBe($recurso)
        ->and($pagina::route($ruta))->toBeInstanceOf(PageRegistration::class);
})->with('bases');

it('no se salta la autorización ni las relaciones del recurso', function (string $base): void {
    foreach (['canAccess', 'authorizeAccess', 'getRelationManagers', 'mount'] as $metodo) {
        if (method_exists($base, $metodo)) {
            expect((new ReflectionMethod($base, $metodo))->getDeclaringClass()->getName())
                ->not->toBe($base, "{$base} no debe sobrescribir {$metodo}");
        }
    }
})->with('bases');

it('la auditoría es de solo lectura: sin acciones de cabecera', function (): void {
    expect(l2_acciones_de_cabecera(ListadoDeAuditoriaDePrueba::class))->toBe([]);
});

it('el listado de recorridos ofrece exactamente una acción de crear', function (): void {
    $acciones = l2_acciones_de_cabecera(ListadoDeToursDePrueba::class);

    expect($acciones)->toHaveCount(1)
        ->and($acciones[0])->toBeInstanceOf(CreateAction::class);
});

it('la edición de un recorrido ofrece exactamente una acción de eliminar', function (): void {
    $acciones = l2_acciones_de_cabecera(EdicionDeTourDePrueba::class);

    expect($acciones)->toHaveCount(1)
        ->and($acciones[0])->toBeInstanceOf(DeleteAction::class);
});

it('el alta de un recorrido redirige a su edición', function (): void {
    $reflejo = new ReflectionMethod(CreateOnboardingTourBase::class, 'getRedirectUrl');

    expect($reflejo->getDeclaringClass()->getName())->toBe(CreateOnboardingTourBase::class)
        ->and((string) $reflejo->getReturnType())->toBe('string');

    $fuente = (string) file_get_contents((string) $reflejo->getFileName());
    expect($fuente)->toContain("getUrl('edit'");
});
```

Si `newInstanceWithoutConstructor()` + `getHeaderActions()` no puede construir la acción fuera de un panel en la
versión instalada (excepción de contenedor), registra en el `beforeEach` de este archivo un panel mínimo de prueba
con `Filament\Facades\Filament::registerPanel(...)`/`Filament::setCurrentPanel(...)` según la API real del vendor;
no cambies las expectativas.

Verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 2 --rojo 'vendor/bin/pest tests/Auditoria/PaginasBaseTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 2 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Auditoria'
```

Salida esperada: rojo ≠ 0 (las bases no existen); verde 0.

Criterios: las cuatro bases existen con los FQCN exactos, son abstractas, y `grep -c 'static string \$resource' src/Auditoria/Pages/*.php src/Onboarding/Pages/*.php` da 0 en las cuatro.

Commit: `git commit --only -- src/Auditoria/Pages src/Onboarding/Pages tests/Auditoria` con mensaje
«Páginas base del panel para auditoría y recorridos guiados».

## Tarea 3: El paquete no exige Filament ni spatie/laravel-permission

Archivo a crear: `tests/Auditoria/DependenciasOpcionalesTest.php`. No cambia código de `src/` salvo que el test
encuentre una referencia indebida (entonces se quita la referencia, no se relaja el test).

Test completo:

```php
<?php

declare(strict_types=1);

function l2_archivos_php(string $directorio): array
{
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($directorio, FilesystemIterator::SKIP_DOTS));
    $archivos = [];

    foreach ($iterador as $archivo) {
        if ($archivo instanceof SplFileInfo && $archivo->getExtension() === 'php') {
            $archivos[] = $archivo->getPathname();
        }
    }

    sort($archivos);

    return $archivos;
}

it('fuera de las páginas base ningún archivo de src referencia Filament', function (): void {
    $raiz = dirname(__DIR__, 2).'/src';

    foreach (l2_archivos_php($raiz) as $archivo) {
        if (str_contains($archivo, '/Pages/')) {
            continue;
        }

        expect((string) file_get_contents($archivo))->not->toContain('Filament\\', $archivo);
    }
});

it('ningún archivo de src referencia spatie/laravel-permission', function (): void {
    foreach (l2_archivos_php(dirname(__DIR__, 2).'/src') as $archivo) {
        expect((string) file_get_contents($archivo))->not->toContain('Spatie\\Permission', $archivo);
    }
});

it('el provider no toca auditoría ni recorridos: arranca sin las dependencias opcionales', function (): void {
    $provider = (string) file_get_contents(dirname(__DIR__, 2).'/src/HefestoSharedServiceProvider.php');

    expect($provider)->not->toContain('Auditoria')
        ->and($provider)->not->toContain('Onboarding')
        ->and($provider)->not->toContain('Gate::policy');
});

it('Filament y spatie/laravel-permission son opcionales en composer.json', function (): void {
    /** @var array{require: array<string, string>, 'require-dev': array<string, string>, suggest: array<string, string>} $composer */
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, flags: JSON_THROW_ON_ERROR);

    foreach (['filament/filament', 'spatie/laravel-permission'] as $paquete) {
        expect($composer['require'])->not->toHaveKey($paquete)
            ->and($composer['require-dev'])->toHaveKey($paquete)
            ->and($composer['suggest'])->toHaveKey($paquete);
    }
});
```

Verificación:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 3 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Auditoria/DependenciasOpcionalesTest.php'
```

(No lleva `--rojo`: es un candado sobre lo ya construido; si sale rojo, el defecto está en src o en composer.json y
se arregla ahí sin tocar el test. Si el fallo está en `composer.json` o en el provider, que son de L0, detente y
reporta en vez de editarlos.)

Commit: `git commit --only -- tests/Auditoria/DependenciasOpcionalesTest.php` con mensaje «Candado: auditoría y
recorridos no vuelven obligatorias a Filament ni a spatie/laravel-permission».

## Verificación final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l2-1 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! git grep -n -i -E "(^|[^[:alpha:]])muni|graneros" -- src tests && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Salida esperada: 0, suite completa verde (incluidos los tests de L0), sin hallazgos ALTO.

## Fuera de alcance

- Todo lo de L0 (`composer.json`, provider, `TestCase`, `Pest.php`, `phpstan.neon`, CI, README, CHANGELOG): no se
  editan. Si algo falta, se reporta.
- Modelos, tablas, migraciones, Resources ni relation managers de onboarding o auditoría: son del sistema que usa el
  paquete. El paquete no los trae.
- Registrar políticas en el provider (`Gate::policy`): lo hace cada sistema.
- Carga ansiosa de `causer`, títulos, pestañas o filtros en `ListActivitiesBase`; acción «Previsualizar» en la edición
  de recorridos; validación de duplicados en el alta.
- Inmutabilidad de la bitácora de auditoría (`update_activity`/`delete_activity`): decisión pendiente de César.
- Privacidad, núcleo (RUT, correo, cifrado, seguridad) y panel ARCOP: otros carriles.
- Push, PR y CI: los hace el arquitecto.

PLAN_LISTO
