# Plan — tokens-headless-permiso-propio (seguridad: escalada de privilegios en tokens Headless API)

## Diagnóstico

- `app/Filament/Resources/HeadlessApiTokenResource.php:42-45`: `canViewAny()` devuelve `can('view_any_user')`. Es el permiso de **ver usuarios**, no el de administrar credenciales de la API.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:23-61`: la acción `issueToken` no tiene `->authorize()` ni `->visible()` propio. Quien entra a la lista emite tokens con `write:cms`. Las habilidades las elige el cliente (`CheckboxList`, `:31-38`) y el servidor las acepta tal cual (`:45-47` solo filtra `is_string`); `HeadlessApiToken::issue` (`app/Models/HeadlessApiToken.php:70-94`) tampoco las valida. Un payload Livewire manipulado puede pedir `'*'` u otra habilidad inexistente.
- `HeadlessApiTokenResource.php:55-61`: el formulario del recurso ofrece además `'*'` (acceso total).
- `HeadlessApiTokenResource.php:87-100`: la acción `revoke` tampoco tiene autorización propia.
- **Vector:** un rol delegado con `view_any_user` (p. ej. un operador de RR. HH. que solo debe ver cuentas) emite un token `write:cms` y escribe en el CMS desde fuera del panel. El rol `administrator` del seeder (`database/seeders/RolesSeeder.php:63`) hoy no recibe `view_any_user`, pero cualquier rol personalizado que lo tenga sí, y el scaffold se clona a cada sistema.
- **Super admin:** pasa por el `Gate::before` de Shield (`config/filament-shield.php:32-44`, `define_via_gate=true`), así que sigue pudiendo hacer todo sin sembrar nada.
- Hoy ningún test cubre emitir o revocar desde el panel (hallazgo D3 del carril `mejora-phpstan-baseline`).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es una comprobación de permiso en tres puntos más una lista cerrada de habilidades; un `match` o un `in_array` lo resuelven sin jerarquías nuevas.

## Global

- Permiso nuevo y único: **`manage_headless_api_token`**. Lo exigen `canViewAny`, `issueToken` y `revoke`. No se asigna a `administrator` en el seeder: por omisión solo lo tiene `super_admin`, vía `Gate::before`. El dueño del sistema puede dárselo a quien quiera.
- Lista cerrada de habilidades en el modelo: `HeadlessApiToken::HABILIDADES = ['read:ssg', 'write:cms']`. Se quita `'*'` del formulario: el acceso total no se emite desde el panel.
- `HeadlessApiToken::issue()` lanza `\InvalidArgumentException('Habilidad no permitida: <x>')` ante cualquier habilidad fuera de la lista o ante una lista vacía. Es la defensa en el servidor, independiente de la interfaz.
- Tests con el prefijo `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`, todo pesado por `~/bin/carga-segura`, sin tocar `CARGA_MAX*`. PHPStan nivel 8 completo al cerrar cada tarea.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1 — Permiso propio para ver, emitir y revocar tokens

Archivos:
- `app/Filament/Resources/HeadlessApiTokenResource.php`: `canViewAny()` → `can('manage_headless_api_token')`; la acción `revoke` → `->authorize(fn (): bool => auth()->user()?->can('manage_headless_api_token') ?? false)`; quitar `'*'` de las opciones del formulario.
- `ListHeadlessApiTokens.php`: `issueToken` → el mismo `->authorize(...)`.
- `database/seeders/RolesSeeder.php`: agregar `'manage_headless_api_token'` a `$permissions` (`:53-55`) para que el permiso exista, **sin** sumarlo a `$admin->syncPermissions`.

Test de aceptación — `tests/Feature/HeadlessTokensPermisoPropioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    foreach (['access_panel_admin', 'view_any_user', 'manage_headless_api_token'] as $p) {
        Permission::firstOrCreate(['name' => $p, 'guard_name' => 'web']);
    }
});

function cuentaCon(string ...$permisos): User
{
    $u = User::factory()->create();
    $u->givePermissionTo(['access_panel_admin', ...$permisos]);

    return $u;
}

it('quien solo puede ver usuarios no entra a la lista de tokens', function () {
    $this->actingAs(cuentaCon('view_any_user'));
    livewire(ListHeadlessApiTokens::class)->assertForbidden();
});

it('quien solo puede ver usuarios no emite un token de escritura', function () {
    $this->actingAs(cuentaCon('view_any_user'));
    try {
        livewire(ListHeadlessApiTokens::class)
            ->callAction('issueToken', data: ['name' => 'x', 'abilities' => ['write:cms']]);
    } catch (\Throwable) {
        // 403 al montar o acción no autorizada: cualquiera de las dos sirve, lo que importa es la base.
    }
    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('con manage_headless_api_token emite un token de lectura', function () {
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    livewire(ListHeadlessApiTokens::class)
        ->callAction('issueToken', data: ['name' => 'astro', 'abilities' => ['read:ssg']])
        ->assertHasNoActionErrors();
    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
});

it('sin manage_headless_api_token no se revoca un token', function () {
    $token = HeadlessApiToken::issue('astro')['token'];
    $this->actingAs(cuentaCon('view_any_user'));
    try {
        livewire(ListHeadlessApiTokens::class)->callTableAction('revoke', $token);
    } catch (\Throwable) {
    }
    expect($token->fresh()->revoked_at)->toBeNull();
});

it('con manage_headless_api_token se revoca', function () {
    $token = HeadlessApiToken::issue('astro')['token'];
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    livewire(ListHeadlessApiTokens::class)->callTableAction('revoke', $token);
    expect($token->fresh()->revoked_at)->not->toBeNull();
});

it('el seeder crea el permiso y no se lo da al administrador', function () {
    $this->seed(RolesSeeder::class);
    expect(Permission::where('name', 'manage_headless_api_token')->exists())->toBeTrue()
        ->and(\Spatie\Permission\Models\Role::findByName('administrator')->hasPermissionTo('manage_headless_api_token'))->toBeFalse();
});
```

Si la versión instalada de Filament no tiene `assertForbidden` sobre el componente montado, el constructor usa la ruta del recurso (`$this->get(ListHeadlessApiTokens::getUrl())->assertForbidden()`) y lo anota en `reporte.md`. No se debilita ninguna aserción sobre la base.

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tokens-headless-permiso-propio 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura thp-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/HeadlessTokensPermisoPropioTest.php'`, antes de implementar.
- El mismo comando sin `--rojo`, después.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tokens-headless-permiso-propio 1 '~/bin/carga-segura thp-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`.

Commit: `fix(seguridad): los tokens Headless API exigen un permiso propio, no el de ver usuarios`.

## Tarea 2 — Lista cerrada de habilidades en el servidor

Archivos: `app/Models/HeadlessApiToken.php` (constante `HABILIDADES` y validación en `issue`), y `ListHeadlessApiTokens.php` (las opciones del `CheckboxList` salen de la constante).

Test de aceptación — `tests/Feature/HeadlessTokensHabilidadesCerradasTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('emite con habilidades de la lista', function () {
    $t = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
    expect($t->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('rechaza el comodín total', function () {
    HeadlessApiToken::issue('x', ['*']);
})->throws(\InvalidArgumentException::class, 'Habilidad no permitida: *');

it('rechaza una habilidad inventada', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
})->throws(\InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('rechaza la lista vacía', function () {
    HeadlessApiToken::issue('x', []);
})->throws(\InvalidArgumentException::class);

it('no deja fila si rechaza', function () {
    try {
        HeadlessApiToken::issue('x', ['*']);
    } catch (\InvalidArgumentException) {
    }
    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
});
```

Antes de cerrar, el constructor busca otros llamadores de `issue(` con `'*'` (`grep -rn "issue(" app database tests`). Si un test existente emite `'*'`, lo cambia a la lista explícita y lo explica en `reporte.md`; si es código de producción, se detiene y escribe `bloqueo.md`.

Verificación: `verificar.sh tokens-headless-permiso-propio 2 --rojo '…pest tests/Feature/HeadlessTokensHabilidadesCerradasTest.php'`, después sin `--rojo`, y luego PHPStan completo como en la Tarea 1. Para cerrar, la suite Headless completa: `verificar.sh tokens-headless-permiso-propio 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura thp-headless -- php -d memory_limit=1G vendor/bin/pest tests/Feature --filter=Headless'`.

Commit: `fix(seguridad): los tokens Headless API solo admiten habilidades de una lista cerrada`.

## Tarea 3 — Auditoría de emisión y revocación (rescatada de B1 de dev-88; nunca el secreto)

Archivos: `ListHeadlessApiTokens.php` (después de `issue`) y `HeadlessApiTokenResource.php` (después de `revoke()`).
- Emisión: `activity('headless')->causedBy(auth()->user())->performedOn($issued['token'])->event('token_emitido')->withProperties(['nombre' => $name, 'habilidades' => $abilities, 'prefijo' => $issued['token']->token_prefix])->log('token_emitido')`.
- Revocación: lo mismo, con `event('token_revocado')` y `withProperties(['nombre' => $record->name, 'prefijo' => $record->token_prefix])`.
- Nunca `plainTextToken`, `token_hash` ni el prefijo seguido de `_`.
- Si `spatie/laravel-activitylog` no estuviera instalado (`composer.json`), el constructor se detiene y escribe `bloqueo.md`; no lo instala.

Test de aceptación — `tests/Feature/HeadlessTokensAuditoriaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use App\Models\User;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    foreach (['access_panel_admin', 'manage_headless_api_token'] as $p) {
        Permission::firstOrCreate(['name' => $p, 'guard_name' => 'web']);
    }
    $this->u = User::factory()->create();
    $this->u->givePermissionTo(['access_panel_admin', 'manage_headless_api_token']);
    $this->actingAs($this->u);
});

it('emitir deja auditoría con el prefijo y sin el secreto', function () {
    livewire(ListHeadlessApiTokens::class)
        ->callAction('issueToken', data: ['name' => 'astro', 'abilities' => ['read:ssg']]);
    $t = HeadlessApiToken::query()->sole();
    $a = Activity::query()->where('event', 'token_emitido')->sole();
    expect($a->causer_id)->toBe($this->u->id)
        ->and($a->properties['prefijo'])->toBe($t->token_prefix);
    $json = json_encode($a->properties->all());
    expect($json)->not->toContain($t->token_hash)->and($json)->not->toContain($t->token_prefix.'_');
});

it('revocar deja auditoría con el prefijo', function () {
    $t = HeadlessApiToken::issue('astro')['token'];
    livewire(ListHeadlessApiTokens::class)->callTableAction('revoke', $t);
    $a = Activity::query()->where('event', 'token_revocado')->sole();
    expect($a->properties['prefijo'])->toBe($t->token_prefix)->and($a->subject_id)->toBe($t->id);
});
```

Verificación: `verificar.sh tokens-headless-permiso-propio 3 --rojo '…pest tests/Feature/HeadlessTokensAuditoriaTest.php'`, después sin `--rojo`, y luego PHPStan completo. Commit: `feat(seguridad): auditoría de emisión y revocación de tokens Headless con prefijo, nunca el secreto`.

## Verificación final

- `verificar.sh tokens-headless-permiso-propio final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura thp-final -- php -d memory_limit=2G vendor/bin/pest tests/Feature'`
- PHPStan completo (`final`).
- Agregar una entrada al `CHANGELOG.md` en «Seguridad»: el permiso `manage_headless_api_token` es nuevo y los sistemas ya desplegados deben dárselo a quien hoy emite tokens. Si no lo hacen, solo `super_admin` podrá hacerlo, y el cambio falla cerrado.

## Fuera de alcance

- Expiración obligatoria de tokens, rotación y vista de auditoría de su uso.
- Tocar `EnsureVpnOrTunnelAccess` o la frontera VPN/túnel.
- Dar `manage_headless_api_token` a `administrator`. Si César lo quiere así, va en otro cambio.
- El `last_used_at` por cada lectura (carril `mejora-rendimiento-nucleo`).
- Prohibido: `@phpstan-ignore`, ampliar el baseline, bajar el nivel, subir `CARGA_MAX*`, tocar `.superpowers/` fuera de `reporte.md`/`bloqueo.md`.

PLAN_LISTO

## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast --interval 300 -R buguenocesar92/hefesto-scaffold'`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.
