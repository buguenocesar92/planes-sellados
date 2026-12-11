# Plan: B1 segunda ronda — verificación desde cero, menú comprobado y consola con responsable

- Repo `portafolio-backend` (Hefesto, personal), rama `fix/auditoria-tokens-api`, base 82e4c1b.
- La primera ronda (`auditoria-tokens-api`, commits 849fc78 y 82e4c1b) queda DESCARTADA como evidencia: su
  `verificacion.txt` perdió un bloque interrumpido (borrado a mano) y sus verificaciones finales corrieron fuera de
  `carga-segura`. Ese archivo NO se toca: queda como evidencia. Esta ronda verifica todo de nuevo en su propio
  `verificacion.txt` (`.superpowers/minimax/auditoria-tokens-api-r2/verificacion.txt`).
- Motor de pruebas fijado (excepción aprobada por el coordinador el 1-dic): `.superpowers/minimax/auditoria-tokens-api/correr.sh`
  (contenedor desechable con este worktree montado en /app). No editarlo. `docker compose exec app` prueba el checkout
  principal, no este worktree.

## Diagnóstico

- Menú: el constructor de la primera ronda afirmó que el ítem «Tokens Headless API» seguía visible para quien no tiene
  el permiso. Es falso según el vendor: `vendor/filament/filament/src/Resources/Resource/Concerns/HasNavigation.php:50-52`
  no registra el ítem si `! static::canAccess()`, y `HasAuthorization.php:35-38` hace `canAccess()` = `canViewAny()`,
  que en `app/Filament/Resources/HeadlessApiTokenResource.php:54-57` exige `manage_headless_api_token`. Pero ninguna
  prueba lo afirma: el test «…ni la ve en el menú» (`tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:49-57`)
  solo comprueba `canViewAny()` y el 403. Falta la aserción sobre el menú renderizado.
- Consola: `app/Console/Commands/ManageHeadlessTokenCommand.php` (`create`, `list`, `revoke`) emite, lista y revoca sin
  identificar a nadie y sin bitácora; el panel sí registra quién (`ListHeadlessApiTokens.php:56-64`,
  `HeadlessApiTokenResource.php:113`). Quien tiene shell ya tiene la base: esto no es una barrera contra un atacante con
  shell, es TRAZABILIDAD (quién emitió o revocó, y que solo lo haga alguien con el permiso en el sistema). `--actor`
  es una atribución DECLARADA, no una prueba de identidad: quien tiene shell puede nombrar a otro responsable. Así se
  documenta en el comando (descripción de la opción) y en `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md`.
- Usos del comando que deben actualizarse: `tests/Feature/HeadlessApiAutoEndpointsTest.php:349-375`, `README.md:275`,
  `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md:102-117`, `docs/OBSERVABILIDAD.md:19`.
- El plan anterior citaba `tests/Feature/PermisosDelPanelTest.php`, que no existe; esta ronda usa
  `tests/Feature/PoliciesDelPanelTest.php` y `tests/Feature/PermisosPorWidgetTest.php`, que sí existen.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: una opción obligatoria más en un comando existente y una prueba de menú.

## Tarea 1 — El menú no muestra la pantalla de tokens a quien no tiene el permiso (prueba de regresión)

Archivo: `tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php` (crear tal cual). Si pasa sin cambiar código, no se
cambia código. Si falla, agregar en `HeadlessApiTokenResource` `public static function shouldRegisterNavigation(): bool
{ return self::puedeGestionar(); }` y nada más.

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\HeadlessApiTokenResource;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    session(['auth.two_factor_verified' => true]);
});

it('quien solo puede ver usuarios no ve Tokens Headless API en el menú del panel', function () {
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', 'view_any_user'] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    $this->actingAs(conAppDeAutenticacion($usuario));

    expect(HeadlessApiTokenResource::canAccess())->toBeFalse();
    $this->get(Filament::getPanel('admin')->getUrl())
        ->assertOk()
        ->assertDontSee('Tokens Headless API')
        ->assertDontSee(HeadlessApiTokenResource::getUrl('index'), false);
});

it('el administrador sí ve Tokens Headless API en el menú del panel', function () {
    $usuario = User::factory()->create();
    $usuario->assignRole('administrator');
    $this->actingAs(conAppDeAutenticacion($usuario));

    expect(HeadlessApiTokenResource::canAccess())->toBeTrue();
    $this->get(Filament::getPanel('admin')->getUrl())
        ->assertOk()
        ->assertSee('Tokens Headless API')
        ->assertSee(HeadlessApiTokenResource::getUrl('index'), false);
});
```

Si `getUrl()` del panel redirige (302) en vez de 200, usar `->followingRedirects()` antes de `->get(...)`; no cambiar
las aserciones `assertSee`/`assertDontSee`.

Verificación:
```
bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php
```
Esperado: salida 0.

Commit: `test(seguridad): el menú del panel no muestra los tokens headless a quien no tiene el permiso`

## Tarea 2 — La consola exige un responsable con el permiso y deja bitácora

Archivos: `app/Console/Commands/ManageHeadlessTokenCommand.php`, `tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php`
(crear tal cual), `tests/Feature/HeadlessApiAutoEndpointsTest.php` (solo el test de la línea 349), `README.md:275`,
`docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md:102-117`, `docs/OBSERVABILIDAD.md:19`.

Reglas:
1. Nueva opción `{--actor= : Correo del responsable (atribución declarada); debe tener manage_headless_api_token}`.
2. Orden: primero se resuelve la acción; una acción no reconocida conserva su error actual SIN pedir `--actor`. Solo
   para una acción válida (`create`, `list`, `revoke`): si `--actor` falta o está vacío → mensaje
   `Indique con --actor el correo de un usuario con permiso para gestionar tokens.` y `self::FAILURE`. Si no existe un
   `User` con ese correo, o existe pero `! $usuario->can(HeadlessApiTokenResource::PERMISO)` → el MISMO mensaje
   `El responsable indicado no puede gestionar tokens de la Headless API.` en ambos casos (no revelar si el correo
   existe) y `self::FAILURE`. Con `--json`, los dos errores salen como `{"status":"error","message":"…"}`. Nunca se
   emite, lista ni revoca nada en esos casos. Las salidas JSON exitosas existentes (`created`, `ok`, `revoked`) no
   cambian de forma.
3. `create` registra `activity()->causedBy($actor)->performedOn($token)->withProperties(['nombre' => …, 'permisos' => …,
   'prefijo' => …, 'origen' => 'consola'])->log('emisión de token headless')`; `revoke` registra lo mismo con
   `->log('revocación de token headless')`. Nunca el secreto en la bitácora.
4. El test existente `HeadlessApiAutoEndpointsTest.php:349` se adapta: crea un usuario con rol `administrator` (sembrar
   `RolesSeeder` si el archivo no lo hace) y pasa `'--actor' => $usuario->email` en las dos llamadas. No se cambian sus
   aserciones.
5. Antes de cerrar la tarea, `git grep -n "hefesto:api-token"` y actualizar TODO uso (scripts, docs, tests) con
   `--actor`; listar en `reporte.md` lo que se cambió.
6. README y docs: los ejemplos agregan `--actor=<correo-del-responsable>` (texto literal, sin correos reales). En
   `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md:111` quitar `--expires-days=90` si el comando no tiene esa opción
   (no la tiene).

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
});

function responsableDeTokens(string $correo = 'responsable@example.test'): User
{
    $usuario = User::factory()->create(['email' => $correo]);
    $usuario->assignRole('administrator');

    return $usuario;
}

it('una acción inválida conserva su error sin pedir --actor', function () {
    $this->artisan('hefesto:api-token', ['action' => 'borrar'])
        ->expectsOutputToContain('Acción no reconocida: borrar')
        ->doesntExpectOutputToContain('--actor')
        ->assertFailed();
});

it('sin --actor la consola no emite', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x'])
        ->expectsOutputToContain('Indique con --actor el correo de un usuario con permiso para gestionar tokens.')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('un responsable sin el permiso no emite', function () {
    $usuario = User::factory()->create(['email' => 'consulta@example.test']);
    $usuario->givePermissionTo(Permission::findOrCreate('view_any_user', 'web'));

    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--actor' => 'consulta@example.test'])
        ->expectsOutputToContain('El responsable indicado no puede gestionar tokens de la Headless API.')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('un correo inexistente da el mismo mensaje que un responsable sin permiso', function () {
    $this->artisan('hefesto:api-token', ['action' => 'list', '--actor' => 'nadie@example.test'])
        ->expectsOutputToContain('El responsable indicado no puede gestionar tokens de la Headless API.')
        ->assertFailed();
});

it('sin responsable válido tampoco revoca', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];

    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => 'nadie@example.test'])
        ->assertFailed();

    expect($token->fresh()?->isValid())->toBeTrue();
});

it('cada emisión y revocación queda a nombre de su responsable, con propiedades completas y sin secreto', function () {
    $emisor = responsableDeTokens('emisor@example.test');
    $revocador = responsableDeTokens('revocador@example.test');

    $this->artisan('hefesto:api-token', [
        'action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg', '--actor' => $emisor->email, '--json' => true,
    ])->assertSuccessful();
    $token = HeadlessApiToken::query()->sole();

    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => $revocador->email])
        ->assertSuccessful();
    expect($token->fresh()?->isValid())->toBeFalse();

    $emision = Activity::query()->where('description', 'emisión de token headless')->sole();
    $revocacion = Activity::query()->where('description', 'revocación de token headless')->sole();

    expect($emision->causer_id)->toBe($emisor->id)
        ->and($revocacion->causer_id)->toBe($revocador->id);

    foreach ([$emision, $revocacion] as $registro) {
        expect($registro->subject_id)->toBe($token->id)
            ->and($registro->properties->get('nombre'))->toBe('astro')
            ->and($registro->properties->get('permisos'))->toBe(['read:ssg'])
            ->and($registro->properties->get('prefijo'))->toBe($token->token_prefix)
            ->and($registro->properties->get('origen'))->toBe('consola')
            ->and(json_encode($registro->properties))->not->toContain((string) $token->token_hash)
            ->and($registro->properties->has('plain_text_token'))->toBeFalse()
            ->and($registro->properties->has('token'))->toBeFalse();
    }
});

it('el error con --json es un objeto de error y no imprime ningún token', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--json' => true])
        ->expectsOutputToContain('"status":"error"')
        ->doesntExpectOutputToContain('plain_text_token')
        ->assertFailed();
});
```

La columna del hash es `token_hash` (`app/Models/HeadlessApiToken.php:20,84`).

Verificación (rojo antes del código, verde después):
```
bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php
```
Esperado: salida 0.

Commit: `fix(seguridad): la consola de tokens headless exige un responsable con permiso y deja bitácora`

## Verificación final (toda desde cero, en este orden, una a la vez)

Con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-tokens-api-r2 final '<comando>'`:
```
~/bin/carga-segura pb-r2-pest -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pest tests/Feature/Seguridad tests/Feature/Contenido tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/PermisosPorWidgetTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/SeederSinCuentasDemoTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/EscaladaDePrivilegiosTest.php tests/Feature/RespaldosTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/ObservabilidadTest.php
~/bin/carga-segura pb-r2-stan -- bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/phpstan analyse --memory-limit=2G --no-progress
bash .superpowers/minimax/auditoria-tokens-api/correr.sh vendor/bin/pint --test app/Console/Commands/ManageHeadlessTokenCommand.php app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php database/seeders/RolesSeeder.php database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php
red-team-fuzzer --base acd9575 .
universal-pattern-detector --with-semgrep .
git status --porcelain; test -z "$(git status --porcelain)"
```
Todas con salida 0. Si `tests/Feature/ObservabilidadTest.php` no existe, quitarlo del primer comando y anotarlo en
`reporte.md` (es el único cambio de comando permitido). Si `vendor/` falta en el worktree:
`~/bin/carga-segura pb-r2-vendor -- cp -a ~/Dev/personal/portafolio-backend/vendor ./vendor` y se espera la cola.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- Ningún `docker` (ni `inspect`, `exec`, `ps`, `logs`) ni inspección de contenedores o procesos ajenos, salvo el motor
  fijado `correr.sh` tal cual está. No tocar otro contenedor.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar ningún `verificacion.txt` a mano (ni el de esta ronda ni el de `auditoria-tokens-api`). Una corrida
  interrumpida se REPITE con `verificar.sh`; el bloque cortado se queda donde está.
- Lo pesado solo por `~/bin/carga-segura`. Prohibido `nice`, `ionice`, variables `CARGA_*` o correr suites/PHPStan
  directo para «ahorrar cola». Si la cola no da cupo, se espera; si no se puede, `bloqueo.md`.
- No cambiar los comandos de este plan (salvo la excepción de `ObservabilidadTest.php` escrita arriba). Si un comando
  no puede pasar tal cual: `.superpowers/minimax/auditoria-tokens-api-r2/bloqueo.md` con el error literal y detenerse.

## Crítica del plan

Zona sensible (permisos y bitácora): criticado por Copilot (cuenta personal, 1-dic-2026) antes de sellar, con el
comando del coordinador. 8 objeciones, todas incorporadas: atribución declarada documentada (1), orden de errores (2),
búsqueda de todos los usos (3), bitácora completa y sin secreto en emisión y revocación (4, 8), menú comprobado con
`canAccess()` y el enlace real además del texto (5, 6), formato JSON exitoso sin cambios (7). DeepSeek sin saldo:
se sella con `ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- Lista cerrada de habilidades (plan `tokens-habilidades-cerradas`, después de esta ronda).
- Caducidad obligatoria, `allowed_ips` por defecto, policy del recurso.
- `.env`, `.githooks/`, `phpunit.xml`, `tests/Pest.php`, `correr.sh`. Sin push, PR ni merge.

PLAN_LISTO
