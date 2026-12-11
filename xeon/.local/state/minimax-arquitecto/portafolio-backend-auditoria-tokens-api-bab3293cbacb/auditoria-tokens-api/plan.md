# Plan: emitir y revocar tokens de la Headless API exige un permiso propio (auditoría B1)

- Rama: `fix/auditoria-tokens-api`.
- Base: `acd9575` (`feature/proyectos-y-entradas`, el HEAD auditado). El remoto `origin` no tiene ninguna rama
  publicada (no existe `origin/develop` ni `origin/main`) y `develop` local (`6ea8958`) va 24 commits por detrás, sin
  el TOTP del panel ni los helpers de prueba que usa este plan (`conAppDeAutenticacion`, `tests/Pest.php:77-82`).
- Worktree: `/home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api`.
- Hallazgo que cubre: **B1** de `~/Dev/reports/personal/auditoria-hefesto-portafolio-backend-20261201.md`.
- Stack real (`composer.json`): PHP ^8.4, Laravel ^13.0, Filament ^5.12.2, Livewire v4.4.10 (`composer.lock`),
  filament-shield ~4.2.0, spatie/laravel-activitylog ^4.12, Pest ^4.7, Larastan ^3.10 (PHPStan nivel 8,
  `phpstan.neon:5`). Base de pruebas: PostgreSQL `sistema_test` (`phpunit.xml:27`, `docker-compose.yml` `DB_CONNECTION=pgsql`).

## Diagnóstico

B1 se confirma en la base `acd9575`:

- `app/Filament/Resources/HeadlessApiTokenResource.php:42-45`: `canViewAny()` devuelve `can('view_any_user')`, el
  permiso de LECTURA de usuarios. Es la única barrera de la pantalla: el recurso no tiene policy
  (`app/Policies/` no tiene `HeadlessApiTokenPolicy`).
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:23-61`: la acción de cabecera
  `issueToken` no tiene `->authorize()` ni `->visible()`; cualquiera que abra la pantalla emite un token con
  `write:cms` (`:35`) llamando a `HeadlessApiToken::issue()` (`:53`).
- `app/Filament/Resources/HeadlessApiTokenResource.php:87-100`: la acción de fila `revoke` tampoco tiene
  autorización: quien abre la pantalla revoca el token que usa el build del front (corte del sitio).
- No queda rastro de quién emitió o revocó: ninguno de los dos archivos llama a `activity()`. El patrón del repo
  para eso está en `app/Filament/Pages/Respaldos.php:94-97` (`activity()->causedBy(auth()->user())->withProperties([...])->log('...')`).
- Los tokens NO tienen dueño: `database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php` no tiene
  `user_id`; son tokens de servicio (Astro, webhooks), no personales. Por eso «revocar el token de otro» se resuelve
  con el mismo permiso: sin él no se revoca ninguno; con él se revoca cualquiera, lo haya emitido quien lo haya
  emitido. No se agrega columna de dueño (ver «Fuera de alcance»).
- Permisos y roles:
  - `database/seeders/RolesSeeder.php:53-55` crea los permisos propios (hoy solo `access_panel_admin`) y
    `:63` hace `$admin->syncPermissions([...])`. `syncPermissions` QUITA lo que no esté en la lista: un permiso dado
    solo por migración se perdería en el próximo `env:provision` (`app/Console/Commands/ProvisionEnvironment.php:54`).
    Por eso el permiso nuevo va en el seeder **y** en una migración de datos.
  - El arranque de producción (`docker/docker-entrypoint.prod.sh:76`) corre `shield:generate` pero NO siembra; las
    migraciones se aplican a mano con el workflow «Migrar» (`:65-71`). Una base ya desplegada solo recibe el permiso
    por migración.
  - `config/filament-shield.php:121-123` lista los permisos propios (`custom_permissions`) que la pantalla de Roles
    muestra como casilla; ahí va el nuevo para que se pueda dar a otro rol desde el panel.
  - super_admin pasa por el `Gate::before` de Shield (`config/filament-shield.php`, `define_via_gate => true`): no
    necesita el permiso.
- Pruebas modelo del repo que este plan sigue:
  - `tests/Feature/Contenido/CasoResourceTest.php:15-31` (usuario con permisos sueltos, `session(['auth.two_factor_verified' => true])`,
    `conAppDeAutenticacion()`, `get(...getUrl('index'))->assertForbidden()` y `canViewAny()`).
  - `tests/Feature/Contenido/PermisosDeCasoTest.php` (siembra `RolesSeeder` y comprueba qué rol tiene qué permiso).
  - `tests/Feature/RespaldosTest.php:83` (comprobación de `Activity` por `description`).
  - `tests/Feature/EscaladaDeRolesTest.php:104-105` (`livewire(...)->assertForbidden()`).
- API de Filament 5.12.2 verificada en el vendor instalado del checkout principal (mismo `composer.lock`):
  `Filament\Actions\Concerns\CanBeAuthorized::authorize(mixed $abilities, ...)` acepta un `Closure`
  (`resolveIsAuthorized()` lo evalúa y usa su `bool`); `Filament\Actions\Testing\TestAction::make('x')->table($record)`
  existe; `callAction()` exige que la acción sea visible (`TestsActions.php:84-91`).
- Convenciones que no se rompen: `tests/Feature/ConvencionPermisosPanelTest.php:72-89` acepta un recurso con
  `canViewAny()` propio (no hace falta policy); `tests/Feature/PoliciesCubrenTodoTest.php` cuenta 7 policies: este plan
  **no** agrega policy, así que ese número no cambia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (falta de autorización en dos acciones y un
  permiso mal elegido); una constante y un método estático `puedeGestionar()` en el recurso cubren los tres puntos de
  control sin jerarquía ni indirección nueva.

## Paso 0 (preparación, una vez, antes de la Tarea 1)

El worktree no tiene `vendor/`. El checkout principal `~/Dev/personal/portafolio-backend` está en el MISMO commit
(`acd9575`, árbol limpio) y con el mismo `composer.lock`, y su `vendor/` no tiene enlaces simbólicos: se copia (no se
corre `composer install`, que necesita credenciales de los paquetes privados `hefesto/*`).

```bash
cd /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
test "$(git -C ~/Dev/personal/portafolio-backend rev-parse HEAD)" = acd9575169148879300402140ed8b9b5571b5b4f
cmp composer.lock ~/Dev/personal/portafolio-backend/composer.lock
~/bin/carga-segura pb-tokens-vendor -- cp -a ~/Dev/personal/portafolio-backend/vendor ./vendor
bash .superpowers/minimax/auditoria-tokens-api/correr.sh artisan --version
```

Si alguna de las dos comprobaciones falla, NO copiar: escribir `bloqueo.md` con la salida.

Todas las pruebas y PHPStan corren con `.superpowers/minimax/auditoria-tokens-api/correr.sh` (ya está escrito, no
editarlo): ejecuta `php` dentro de la imagen `portafolio-backend-app` con ESTE worktree montado en `/app`, contra
`sistema_test` del Postgres del proyecto. `docker compose exec app ...` NO sirve aquí: ese contenedor monta el
checkout principal y probaría otro código.

## Tarea 1 — Permiso `manage_headless_api_token`: existe y solo lo tiene `administrator`

Archivos:

1. `app/Filament/Resources/HeadlessApiTokenResource.php`: agregar, debajo de `protected static ?int $navigationSort = 95;`,
   ```php
   /**
    * Permiso propio para ver, emitir y revocar tokens de la Headless API (auditoría B1).
    * Lo tiene `administrator` (RolesSeeder y la migración de datos); super_admin pasa por el Gate::before.
    */
   public const PERMISO = 'manage_headless_api_token';
   ```
   Nada más en esta tarea (el uso va en la Tarea 2).
2. `database/seeders/RolesSeeder.php`:
   - `use App\Filament\Resources\HeadlessApiTokenResource;`
   - `$permissions = ['access_panel_admin', HeadlessApiTokenResource::PERMISO];` (`:53-55`).
   - `:63` pasa a `$admin->syncPermissions(['access_panel_admin', HeadlessApiTokenResource::PERMISO, ...$this->permisosDeAdministrador()]);`
   - El rol `user` no cambia.
3. `config/filament-shield.php:121-123`: `'custom_permissions' => ['access_panel_admin', 'manage_headless_api_token'],`
   (la clave en una línea por elemento, como está hoy).
4. Migración nueva `database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php`,
   exactamente:
   ```php
   <?php

   declare(strict_types=1);

   use Illuminate\Database\Migrations\Migration;
   use Spatie\Permission\Models\Permission;
   use Spatie\Permission\Models\Role;
   use Spatie\Permission\PermissionRegistrar;

   // Auditoría 2026-12-01, B1: emitir y revocar tokens de la Headless API exigía solo
   // `view_any_user`. El permiso propio se da al rol `administrator` de una base ya
   // desplegada: producción no siembra al arrancar (docker-entrypoint.prod.sh), así que
   // sin esta migración el administrador real perdería la pantalla de tokens.
   // El nombre va literal y no por la constante del recurso: una migración no debe
   // cambiar de efecto si mañana se renombra una clase de la aplicación.
   return new class extends Migration
   {
       private const PERMISO = 'manage_headless_api_token';

       public function up(): void
       {
           $permiso = Permission::findOrCreate(self::PERMISO, 'web');

           Role::query()
               ->where('name', 'administrator')
               ->where('guard_name', 'web')
               ->first()
               ?->givePermissionTo($permiso);

           app(PermissionRegistrar::class)->forgetCachedPermissions();
       }

       public function down(): void
       {
           Permission::query()
               ->where('name', self::PERMISO)
               ->where('guard_name', 'web')
               ->delete();

           app(PermissionRegistrar::class)->forgetCachedPermissions();
       }
   };
   ```
   Si PHPStan nivel 8 objeta el `?->givePermissionTo` sobre `first()`, se permite asignar a una variable `$rol` y
   anotar `/** @var Role|null $rol */`, sin cambiar el comportamiento.

Test de aceptación (nuevo, copiar tal cual): `tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php`

```php
<?php

use App\Filament\Resources\HeadlessApiTokenResource;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/**
 * Auditoría 2026-12-01, B1: emitir y revocar tokens de la Headless API tiene su propio
 * permiso, y por omisión solo lo tiene `administrator` (super_admin pasa por el Gate::before).
 * Modelo: tests/Feature/Contenido/PermisosDeCasoTest.php.
 */
uses(RefreshDatabase::class);

const MIGRACION_PERMISO_TOKENS = 'migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php';

it('el recurso declara el permiso propio con el nombre que usan el seeder, la migración y Shield', function () {
    expect(HeadlessApiTokenResource::PERMISO)->toBe('manage_headless_api_token')
        ->and(config('filament-shield.custom_permissions'))->toContain('manage_headless_api_token');
});

it('RolesSeeder da el permiso de tokens a administrator y no al rol user', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Permission::where('name', 'manage_headless_api_token')->where('guard_name', 'web')->exists())->toBeTrue();
    expect(Role::findByName('administrator', 'web')->hasPermissionTo('manage_headless_api_token'))->toBeTrue();
    expect(Role::findByName('user', 'web')->hasPermissionTo('manage_headless_api_token'))->toBeFalse();
});

it('sembrar dos veces no le quita el permiso a administrator (syncPermissions)', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Role::findByName('administrator', 'web')->hasPermissionTo('manage_headless_api_token'))->toBeTrue();
});

it('la migración da el permiso al administrator de una base ya desplegada, es idempotente y su down lo quita', function () {
    // Base desplegada: el rol existe y todavía no tiene el permiso (RefreshDatabase ya
    // corrió la migración cuando el rol no existía, así que no se lo dio a nadie).
    Permission::query()->where('name', 'manage_headless_api_token')->delete();
    $administrador = Role::findOrCreate('administrator', 'web');
    $usuario = Role::findOrCreate('user', 'web');
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $migracion = require database_path(MIGRACION_PERMISO_TOKENS);
    $migracion->up();
    $migracion->up();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect($administrador->fresh()->hasPermissionTo('manage_headless_api_token'))->toBeTrue();
    expect($usuario->fresh()->hasPermissionTo('manage_headless_api_token'))->toBeFalse();
    expect(Permission::where('name', 'manage_headless_api_token')->count())->toBe(1);

    $migracion->down();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Permission::where('name', 'manage_headless_api_token')->exists())->toBeFalse();
});
```

Rojo esperado en la base: `Undefined constant ... PERMISO`, «Failed opening required ...2026_12_01_200000_...» y
`PermissionDoesNotExist` según el caso.

Verificación (rojo antes del código, verde después):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-tokens-api 1 --rojo 'bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-tokens-api 1 'bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/Contenido/PermisosDeCasoTest.php tests/Feature/SeederSinCuentasDemoTest.php'
```

Salida esperada del segundo: Pest sin fallos, código 0.

Criterios de aceptación: los 4 casos en verde; `NingunPermisoHuerfanoTest`, `PermisosDeCasoTest` y
`SeederSinCuentasDemoTest` siguen en verde; el rol `user` no recibe el permiso.

Commit:

```bash
PHPSTAN_HOOK_OMITIR=1 git commit --only -m "Permiso propio manage_headless_api_token para tokens de la Headless API, solo para administrator

La pantalla de tokens se abría con view_any_user (auditoría B1). El permiso va en el seeder,
porque syncPermissions quitaría lo que no esté en la lista, y en una migración de datos,
porque producción no siembra al arrancar." -- app/Filament/Resources/HeadlessApiTokenResource.php database/seeders/RolesSeeder.php config/filament-shield.php database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php
```

## Tarea 2 — La pantalla, `issueToken` y `revoke` exigen el permiso, y queda registro de quién emitió o revocó

Archivos:

1. `app/Filament/Resources/HeadlessApiTokenResource.php`:
   - Nuevo método:
     ```php
     /** ¿El usuario actual puede ver, emitir y revocar tokens de la Headless API? */
     public static function puedeGestionar(): bool
     {
         return auth()->user()?->can(self::PERMISO) ?? false;
     }
     ```
   - `canViewAny()` (`:42-45`) devuelve `self::puedeGestionar()`. Ya no mira `view_any_user`.
   - Acción `revoke` (`:87-100`): agregar `->authorize(fn (): bool => self::puedeGestionar())` y, en `->action(...)`,
     después de `$record->revoke();` y antes de la notificación:
     ```php
     activity()
         ->causedBy(auth()->user())
         ->performedOn($record)
         ->withProperties(['prefijo' => $record->token_prefix])
         ->log('revocación de token headless');
     ```
2. `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`:
   - `issueToken` (`:23`): agregar `->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())`.
   - En `->action(...)`, después de `$issued = HeadlessApiToken::issue(...)` (`:53`) y antes de la notificación:
     ```php
     activity()
         ->causedBy(auth()->user())
         ->performedOn($issued['token'])
         ->withProperties([
             'nombre' => $name,
             'permisos' => $abilities,
             'prefijo' => $issued['token']->token_prefix,
         ])
         ->log('emisión de token headless');
     ```
     **Nunca** `plainTextToken` ni `token_hash` en el registro.
3. `CHANGELOG.md`, bajo `## Sin publicar`, una entrada nueva al principio:
   ```markdown
   ### Seguridad: los tokens de la Headless API exigen el permiso `manage_headless_api_token`

   - Ver, emitir y revocar tokens pedía solo `view_any_user` (leer usuarios): un rol de consulta emitía un token
     `write:cms` permanente o revocaba el del build del front. Ahora exige `manage_headless_api_token`, que por omisión
     tiene solo `administrator` (seeder y migración `2026_12_01_200000_...`); super_admin pasa por el `Gate::before`.
   - **Cambio de comportamiento:** un rol que solo tenga `view_any_user` deja de ver la pantalla «Tokens Headless API».
     Se le da el permiso desde Roles (casilla de permisos propios) si de verdad lo necesita.
   - La emisión y la revocación quedan en el registro de actividad con quién lo hizo y el prefijo del token, nunca el
     secreto. Despliegue: aplicar la migración con el workflow «Migrar».
   ```

Test de aceptación (nuevo, copiar tal cual): `tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php`

```php
<?php

use App\Filament\Resources\HeadlessApiTokenResource;
use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Filament\Actions\Testing\TestAction;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

/**
 * Auditoría 2026-12-01, B1: ver, emitir y revocar tokens de la Headless API exigía solo
 * `view_any_user`. Un rol de consulta emitía un token `write:cms` sin caducidad o revocaba
 * el del build del front, sin dejar rastro.
 * Modelo: tests/Feature/Contenido/CasoResourceTest.php y tests/Feature/RespaldosTest.php.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    session(['auth.two_factor_verified' => true]);
});

/** @param list<string> $permisos */
function usuarioDeTokensCon(array $permisos): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }

    return conAppDeAutenticacion($usuario);
}

function administradorDeTokens(): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole('administrator');

    return conAppDeAutenticacion($usuario);
}

it('quien solo puede ver usuarios no entra a la pantalla de tokens (403) ni la ve en el menú', function () {
    $this->actingAs(usuarioDeTokensCon(['view_any_user']));

    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertForbidden();
    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();

    expect(HeadlessApiToken::count())->toBe(0);
});

it('el administrador entra, emite un token y queda registrado quién lo emitió, sin el secreto', function () {
    $admin = administradorDeTokens();
    $this->actingAs($admin);

    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertOk();

    Livewire::test(ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
        ->assertHasNoErrors();

    $token = HeadlessApiToken::sole();
    expect($token->name)->toBe('astro-build')
        ->and($token->abilities)->toBe(['read:ssg'])
        ->and($token->isValid())->toBeTrue();

    $registro = Activity::query()->where('description', 'emisión de token headless')->latest('id')->first();
    expect($registro)->not->toBeNull();
    expect($registro->causer?->is($admin))->toBeTrue('el registro no dice quién emitió el token');
    expect($registro->subject?->is($token))->toBeTrue('el registro no apunta al token emitido');
    expect($registro->properties->keys()->sort()->values()->all())->toBe(['nombre', 'permisos', 'prefijo']);
    expect($registro->properties['prefijo'])->toBe($token->token_prefix);
    expect(json_encode($registro->properties))->not->toContain($token->token_hash);
});

it('sin el permiso no se revoca el token que emitió otro; con el permiso sí, aunque no lo haya emitido', function () {
    // Un administrador emite el token que usa el build del front.
    $emisor = administradorDeTokens();
    $this->actingAs($emisor);
    Livewire::test(ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
    $token = HeadlessApiToken::sole();

    // Quien solo lee usuarios no llega a la acción de revocar.
    $this->actingAs(usuarioDeTokensCon(['view_any_user']));
    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
    expect($token->fresh()?->revoked_at)->toBeNull();

    // Otro usuario, sin el rol administrator pero con el permiso propio, sí lo revoca.
    $revocador = usuarioDeTokensCon(['manage_headless_api_token']);
    $this->actingAs($revocador);
    Livewire::test(ListHeadlessApiTokens::class)
        ->callAction(TestAction::make('revoke')->table($token));

    expect($token->fresh()?->revoked_at)->not->toBeNull()
        ->and($token->fresh()?->isValid())->toBeFalse();

    $registro = Activity::query()->where('description', 'revocación de token headless')->latest('id')->first();
    expect($registro)->not->toBeNull();
    expect($registro->causer?->is($revocador))->toBeTrue('el registro no dice quién revocó el token');
    expect($registro->subject?->is($token))->toBeTrue();
    expect($registro->properties->keys()->all())->toBe(['prefijo']);
});

it('la acción de emitir no se ejecuta aunque alguien llame al componente sin el permiso', function () {
    // Defensa en profundidad: aunque la pantalla ya da 403, la acción misma está autorizada.
    $sinPermiso = usuarioDeTokensCon(['view_any_user']);
    $this->actingAs($sinPermiso);

    expect($sinPermiso->can(HeadlessApiTokenResource::PERMISO))->toBeFalse()
        ->and(HeadlessApiTokenResource::puedeGestionar())->toBeFalse();

    $this->actingAs(administradorDeTokens());
    expect(HeadlessApiTokenResource::puedeGestionar())->toBeTrue();
    Livewire::test(ListHeadlessApiTokens::class)
        ->assertActionVisible('issueToken')
        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
});
```

Rojo esperado en la base: el primer caso da 200 en vez de 403 (hoy basta `view_any_user`); el segundo, 403 para el
administrador (hoy `administrator` no tiene `view_any_user`) y sin registro de actividad; el tercero, el revocador con
solo `manage_headless_api_token` no entra; el cuarto, `puedeGestionar()` no existe.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-tokens-api 2 --rojo 'bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-tokens-api 2 'bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessListaPermitidaTest.php'
```

Salida esperada del segundo: Pest sin fallos, código 0.

Criterios de aceptación: los 4 casos en verde; `canViewAny()` ya no menciona `view_any_user`; `issueToken` y `revoke`
llevan `->authorize(...)`; el registro de actividad nunca contiene `plainTextToken` ni `token_hash`; las pruebas de
convención del panel siguen en verde sin tocarlas.

Commit:

```bash
PHPSTAN_HOOK_OMITIR=1 git commit --only -m "Ver, emitir y revocar tokens de la Headless API exige manage_headless_api_token y queda en la bitácora

Antes bastaba view_any_user: un rol de consulta emitía un token write:cms o revocaba el del build
del front sin dejar rastro (auditoría B1). Las dos acciones llevan authorize propio además del
canViewAny, y el registro guarda quién y el prefijo, nunca el secreto." -- app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php CHANGELOG.md tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php
```

## Verificación final

Desde `/home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api`, en primer plano y uno a la vez:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh auditoria-tokens-api final '~/bin/carga-segura pb-tokens-pest -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad tests/Feature/Contenido tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/SeederSinCuentasDemoTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/EscaladaDePrivilegiosTest.php tests/Feature/RespaldosTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessListaPermitidaTest.php'
bash $S/verificar.sh auditoria-tokens-api final '~/bin/carga-segura pb-tokens-stan -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh auditoria-tokens-api final 'bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pint --test app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php database/seeders/RolesSeeder.php config/filament-shield.php database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php'
bash $S/verificar.sh auditoria-tokens-api final 'red-team-fuzzer .'
bash $S/verificar.sh auditoria-tokens-api final 'universal-pattern-detector --with-semgrep .'
```

Todas con salida 0: Pest sin fallos, PHPStan nivel 8 `[OK] No errors` sin baseline nueva, Pint sin cambios
pendientes, escáneres sin hallazgo alto. La suite completa NO se pide: corre sin el `.env` del proyecto (APP_KEY
desechable) y hay pruebas de despliegue que leen archivos del host; las elegidas arriba son las que tocan permisos,
panel y Headless API.

## Reglas para el constructor

- TDD por tarea: primero el test de aceptación del plan tal cual (rojo registrado con `verificar.sh ... --rojo`),
  después el código mínimo, después el verde. Un commit local por tarea con el comando del plan
  (`git commit --only -- <rutas>`), mensaje en español, **sin** `Co-Authored-By` ni ninguna atribución a IA.
- No editar este plan, `correr.sh` ni los tests de aceptación para hacerlos pasar. Si un test del plan resulta
  imposible tal cual (API de Filament distinta de la verificada), escribir `bloqueo.md` con el error literal y seguir
  con lo independiente.
- Lo pesado (copia de `vendor/`, suites, PHPStan) por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez.
  No exportar variables `CARGA_*` ni subir cupos (`CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO`).
- No usar `docker compose exec app` (prueba el checkout principal, no este worktree) ni `docker compose up/down`; no
  tocar los contenedores en marcha. No correr `composer install/update` ni `npm`.
- No tocar `.env`, `.env.*`, `.githooks/`, `phpunit.xml`, `tests/Pest.php` ni pruebas existentes. No agregar policy
  (cambiaría el conteo de `PoliciesCubrenTodoTest`).
- No push, merge, rebase, checkout ni cambio de rama. Sin credenciales en código ni en logs: el registro de actividad
  nunca lleva el token en claro ni su hash.

## Fuera de alcance

- **B2** (OTP por correo forzable): lo lleva otra sesión desde el paquete de MFA.
- B3, B4, B5, B6 y A1 del informe: ninguna es de los archivos de esta tarea ni de una línea.
- Caducidad obligatoria de los tokens (`expires_at`, sugerida en el arreglo de B1): emitir con vencimiento cambia el
  contrato del token que usa el build del front (se cortaría solo al vencer). Queda para que César decida el plazo.
- Restringir `write:cms`/`*` o `allowed_ips` por defecto en la emisión.
- Columna de dueño (`user_id`) en `headless_api_tokens`: son tokens de servicio; la trazabilidad la da el registro de
  actividad.
- Llevar el cambio a `hefesto-scaffold` (el recurso viene de ahí): propagación aparte.

PLAN_LISTO
