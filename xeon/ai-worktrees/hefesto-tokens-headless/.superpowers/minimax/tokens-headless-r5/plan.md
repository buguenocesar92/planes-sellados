# Plan — tokens-headless-r5 (seguridad: escalada de privilegios en tokens Headless API)

Reemplaza a `tokens-headless-permiso-propio` (sellado sin crítica real —DeepSeek dio error tres veces—, sin
`HeadlessApiTokenPolicy` y con verificación local por SQLite, que no puede migrar este repo). Ese slug queda
como historia; no se construye.


**r3 (2-dic 03:55):** mismo plan que `tokens-headless-r2`, criticado y sellado igual. Se rehace porque en `tokens-headless-r2/verificacion.txt`
quedó un `VERIFICAR inicio` de la Tarea 1 sin su `fin`: el constructor relanzó el `php -l` cuando la cola de
carga-segura lo dejó colgado. La regla manda rehacer con slug nuevo y sin relanzar. Los tests de la Tarea 1 ya están
commiteados (a5c0e2b6) con el contenido literal de este plan; la única diferencia es cosmética:
`use Spatie\Permission\PermissionRegistrar;` en vez del nombre completo. Esta base es la del commit anterior a
esos tests, así que la revisión los incluye. La Tarea 1 solo necesita su verificación en este slug.

**r5 (2-dic 06:10):** el mismo plan que `tokens-headless-r4`, que ya tiene APROBADO de Opus en `revision-1.md`. Se re-sella porque el confirmador (revisor-rama Opus) dio NO LISTO por un solo motivo: el PR #190 chocaba en `CHANGELOG.md` con el develop nuevo («Módulo soporte, ola 1»). Lo resolvió el merge `ffba0725`, sin rebase y conservando las dos secciones. Ese mismo confirmador validó el arreglo de autorización y no encontró regresiones. **Base del sello: `c4830398`**, la nueva punta de develop mezclada. `git diff c4830398..HEAD` muestra solo los tests y el arreglo (9 archivos). Los commits del arreglo y el rojo siguen siendo los de la sección «Estado al re-sellar» de abajo; solo cambian la base y el merge.

**r4 (2-dic 05:25):** es el mismo plan que `tokens-headless-r3`. El único cambio es el comando de PHPStan de la Tarea 2, que ya no incluye `database/seeders/RolesSeeder.php`. Ese defecto era del plan. El coordinador ordenó rehacer el slug.

## Estado al re-sellar

- **Base del sello: e7644b23.** Es la punta de develop que se mezcló en la rama (el merge de #184). `git diff e7644b23..HEAD` muestra solo los tests, el arreglo y los planes en `.superpowers`.
- **Lo que ya está construido** en la rama `fix/tokens-headless-permiso-propio` (PR #190):
  - Tarea 1: `a5c0e2b6`.
  - Merge de develop: `73321289`.
  - Tarea 2: `202cbb78`.
  - Tarea 3: `48c9d35e`.
  - Tarea 4: `afaf7459`.
  - Los tres commits del arreglo son cherry-pick de `b80a5667`, `62a236a9` y `d2737d33`, de la rama local `-arreglo`.
  - Al constructor no le queda nada por escribir: este slug solo rehace la evidencia y la revisión.
- **Rojo de la Tarea 1** (los tests sin el arreglo):
  - En `.superpowers/minimax/tokens-headless-r3/verificacion.txt` está el último bloque, `fin tarea=1 rojo=1 exit=1`, con el CI del PR sobre `73321289`.
  - En el CI, el job «Pint + Pest» dio 12 failed y 1482 passed. Solo fallan los tests nuevos. El detalle está en `.superpowers/minimax/tokens-headless-r3/rojo-ci.txt`.
- **`RolesSeeder.php:128` y `:139`** (`argument.type` y `return.type` en `permisosDeAdministrador()`):
  - Son errores previos: `git blame` los atribuye a `ab4bacfa`, del 5-oct.
  - Están fuera de los `paths` de `phpstan.neon` (`app`, `tools`, `presets`, `generador`). El PHPStan completo del CI no analiza `database/`.
  - Quedan fuera del alcance de este PR.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico (origin/develop a62d497a)

- `app/Filament/Resources/HeadlessApiTokenResource.php:42-45`: `canViewAny()` devuelve `can('view_any_user')`,
  el permiso de **ver usuarios**, no el de administrar credenciales de máquina.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:23-61`: la acción de cabecera
  `issueToken` no tiene `->authorize()`. Sus habilidades (`:31-38`) no ofrecen `'*'` y Filament valida `in`
  sobre `abilities.*` (`vendor/filament/forms/src/Components/CheckboxList.php:521`): un payload con `'*'` ya
  falla hoy. El test del comodín es solo de regresión, no prueba la escalada.
- `HeadlessApiTokenResource.php:47-69`: `form()` ofrece `'*'`, pero es código muerto (el recurso solo tiene la
  página `index` y `issueToken` trae su propio schema). Se borra.
- `HeadlessApiTokenResource.php:87-100`: la acción de fila `revoke` no tiene `->authorize()`.
- `app/Policies/`: no existe `HeadlessApiTokenPolicy`. Sin policy, todo lo que Filament decide por Gate sobre
  este modelo queda abierto en cuanto alguien quite el `canViewAny()` a mano.
- **Vector:** un rol con `view_any_user` (p. ej. alguien de RR. HH. que solo consulta cuentas) entra a la
  pantalla, emite un token `write:cms` (escribe en el CMS desde fuera del panel, saltándose las policies) o
  revoca el token del build de Astro (denegación de servicio del sitio público). Nada queda en la auditoría.
- **Super admin:** pasa por el `Gate::before` de Shield (`config/filament-shield.php`, `define_via_gate=true`).
- `tests/Feature/PoliciesCubrenTodoTest.php:106` fija en 4 la cantidad de policies locales; con la nueva son 5.
- `spatie/laravel-activitylog` ya está en `composer.json:28`.
- `app/Console/Commands/ManageHeadlessTokenCommand.php` emite por CLI con `--scopes` libres (la doc admite `'*'`).
  La CLI exige shell en el servidor: queda fuera de alcance y `HeadlessApiToken::issue()` NO cambia.
- En el worktree hay un `tests/Feature/HeadlessTokensPermisoPropioTest.php` sin seguimiento, del slug anterior.
  La Tarea 1 lo sobrescribe con el contenido literal de este plan.

## Crítica (Copilot, zona sensible)

- Ronda 1 (`copilot-worker`, cuenta buguenocesar92): OBJECIONES. Corregido: (2) sin `catch (\Throwable)`; las
  denegaciones de las acciones se prueban con `Gate::before` negando solo `create`/`update` y
  `assertActionHidden`/`assertTableActionHidden` más la base sin cambios; (3) comentario 74→80; (4) redacción de
  la Tarea 1. Rechazadas con razón en «Fuera de alcance»: (1) rutas `/api/v1/*` (no cambian; `read:ssg` sin
  escritura ya probado) y (5) CLI (exige shell en el servidor).
- Ronda 2: OBJECIONES. Corregido: (1) tests que montan con permiso, lo retiran y llaman `callMountedAction()`
  (Filament revalida en `InteractsWithActions::callMountedAction:390`: `isDisabled()` → `isHidden()` →
  `isAuthorizedOrNotHiddenWhenUnauthorized()`); (2) el comodín exige
  `assertHasActionErrors()` y se quita el filtro redundante del handler; (3) criterio explícito del rojo del CI.
- Ronda 3: Copilot sin cuota (`copilot-worker` rc=3, «gh copilot rc=1»); crítica de un Opus de solo lectura
  (sin datos de clientes): OBJECIONES. Corregido: (1) el test del seeder borra el permiso antes de sembrar;
  (2) diagnóstico del comodín corregido y `form()` muerto se borra; (3) el criterio del rojo admite 403 en
  auditoría; (4) permiso en `custom_permissions` y recurso en `resources.exclude` de Shield (opción (a); César
  puede preferir no exponerlo en Roles); (5) cita a `:390`.
- Ronda 4 (mismo Opus de solo lectura): CRITICA: SIN_OBJECIONES.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Una policy de Laravel con un único permiso y dos `->authorize()` que la consultan.

## Global

- Permiso nuevo y único: **`manage_headless_api_token`** (mismo nombre que portafolio-backend 82e4c1b).
- `App\Policies\HeadlessApiTokenPolicy` con `viewAny`, `create` y `update`; los tres devuelven
  `$authUser->can('manage_headless_api_token')`. Se descubre sola (modelo en `App\Models`); no se registra a mano.
- No se asigna a `administrator` en el seeder: por omisión solo `super_admin` (vía `Gate::before`).
- Ningún `view_any_user` queda en el recurso ni en la página.
- Verificación local SOLO liviana (regla de César 2-dic: sin carga en el Xeon): `php -l` y PHPStan acotado a los
  archivos tocados, siempre por `~/bin/carga-segura`. Los tests Feature (MariaDB) los corre el CI del PR.
- Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA. Sin push ni PR (los hace el carril).
- Prohibido: docker, suite completa, PHPStan sobre todo el repo, `@phpstan-ignore`, tocar el baseline,
  `composer.*`, `phpstan.neon`, `.github/`, subir `CARGA_MAX*`, editar `verificacion.txt` o `.superpowers/`
  fuera de `reporte.md`/`bloqueo.md`.

## Tarea 1 — Tests que reproducen la escalada (solo tests, sin tocar `app/` ni `database/`)

Crear los dos archivos de test y modificar `tests/Feature/PoliciesCubrenTodoTest.php` como se indica. Commit: `test(seguridad): reproduce la escalada de view_any_user sobre los tokens Headless API`.

**Al terminar la Tarea 1 el constructor TERMINA la ronda** (escribe en `reporte.md` «Tarea 1 lista, espero el
rojo del CI») y no empieza la Tarea 2. El carril empuja la rama, abre el PR y registra el rojo del CI con
`verificar.sh tokens-headless-r5 1 --rojo '<scratchpad>/evidencia-pr.sh hefesto-scaffold <PR>'`. Ese rojo vale
solo si los jobs fallidos fallan por los tests nuevos (escalada, policy inexistente, auditoría ausente, conteo 5
de policies; los dos tests de auditoría pueden fallar por 403 al montar, porque su usuario no tiene
`view_any_user`, y eso también vale) y el resto del CI no tiene fallos ajenos; el carril lo comprueba en el log del job y lo deja en
`.superpowers/minimax/tokens-headless-r5/rojo-ci.txt`. Si hay un fallo ajeno, se investiga antes de la Tarea 2.
En la ronda siguiente el constructor sigue desde la Tarea 2.

### `tests/Feature/HeadlessTokensPermisoPropioTest.php`

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use App\Models\User;
use App\Policies\HeadlessApiTokenPolicy;
use Database\Seeders\RolesSeeder;
use Filament\Actions\Testing\TestAction;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Gate;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * Escalada B1: la pantalla de tokens Headless API colgaba de `view_any_user`, así que quien
 * solo podía LEER usuarios emitía tokens `write:cms` y revocaba el del build de Astro.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    config()->set('headless.vpn_only_admin', false);
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    foreach (['access_panel_admin', 'view_any_user', 'manage_headless_api_token'] as $p) {
        Permission::findOrCreate($p, 'web');
    }
    Role::findOrCreate('super_admin', 'web');
});

function cuentaCon(string ...$permisos): User
{
    $u = User::factory()->create();
    $u->givePermissionTo(['access_panel_admin', ...$permisos]);

    return $u->refresh();
}

it('el modelo de tokens tiene su propia policy', function () {
    expect(Gate::getPolicyFor(HeadlessApiToken::class))->toBeInstanceOf(HeadlessApiTokenPolicy::class);
});

it('quien solo puede ver usuarios no entra a la lista de tokens', function () {
    $this->actingAs(cuentaCon('view_any_user'));
    livewire(ListHeadlessApiTokens::class)->assertForbidden();
});

it('quien solo puede ver usuarios no puede emitir ni revocar según la policy', function () {
    $u = cuentaCon('view_any_user');
    $token = HeadlessApiToken::issue('astro')['token'];
    expect(Gate::forUser($u)->denies('viewAny', HeadlessApiToken::class))->toBeTrue()
        ->and(Gate::forUser($u)->denies('create', HeadlessApiToken::class))->toBeTrue()
        ->and(Gate::forUser($u)->denies('update', $token))->toBeTrue();
});

it('la acción de emitir consulta la policy: sin create queda oculta y no emite', function () {
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    Gate::before(fn ($user, string $ability) => $ability === 'create' ? false : null);

    livewire(ListHeadlessApiTokens::class)
        ->assertSuccessful()
        ->assertActionHidden('issueToken')
        // Llamada cruda (payload manipulado): callAction() exige que sea visible.
        ->mountAction('issueToken')
        ->assertActionNotMounted('issueToken');
    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('emitir vuelve a consultar la policy al ejecutar, aunque la acción ya esté montada', function () {
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    $c = livewire(ListHeadlessApiTokens::class)
        ->mountAction('issueToken')
        ->fillForm(['name' => 'x', 'abilities' => ['write:cms']]);
    // Estado montado mientras se tenía permiso; se retira antes de ejecutar (payload reenviado).
    Gate::before(fn ($user, string $ability) => $ability === 'create' ? false : null);
    $c->callMountedAction();
    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la acción de revocar consulta la policy: sin update queda oculta y no revoca', function () {
    $token = HeadlessApiToken::issue('astro')['token'];
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    Gate::before(fn ($user, string $ability) => $ability === 'update' ? false : null);

    livewire(ListHeadlessApiTokens::class)
        ->assertSuccessful()
        ->assertTableActionHidden('revoke', $token)
        ->mountAction(TestAction::make('revoke')->table($token))
        ->assertActionNotMounted(TestAction::make('revoke')->table($token));
    expect($token->fresh()->revoked_at)->toBeNull();
});

it('revocar vuelve a consultar la policy al ejecutar, aunque la acción ya esté montada', function () {
    $token = HeadlessApiToken::issue('astro')['token'];
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    $c = livewire(ListHeadlessApiTokens::class)
        ->mountAction(TestAction::make('revoke')->table($token));
    Gate::before(fn ($user, string $ability) => $ability === 'update' ? false : null);
    $c->callMountedAction();
    expect($token->fresh()->revoked_at)->toBeNull();
});

it('con manage_headless_api_token entra, emite un token de lectura y revoca', function () {
    $token = HeadlessApiToken::issue('viejo')['token'];
    $this->actingAs(cuentaCon('manage_headless_api_token'));

    livewire(ListHeadlessApiTokens::class)
        ->assertSuccessful()
        ->callAction('issueToken', data: ['name' => 'astro', 'abilities' => ['read:ssg']])
        ->assertHasNoActionErrors();
    expect(HeadlessApiToken::query()->where('name', 'astro')->sole()->abilities)->toBe(['read:ssg']);

    livewire(ListHeadlessApiTokens::class)->callTableAction('revoke', $token);
    expect($token->fresh()->revoked_at)->not->toBeNull();
});

it('el panel no emite el comodín total aunque el payload lo pida', function () {
    $this->actingAs(cuentaCon('manage_headless_api_token'));
    // Filament valida `in` contra las opciones del CheckboxList: '*' ya no es opción.
    livewire(ListHeadlessApiTokens::class)
        ->assertSuccessful()
        ->callAction('issueToken', data: ['name' => 'x', 'abilities' => ['*']])
        ->assertHasActionErrors();
    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('el seeder crea el permiso y no se lo da al administrador', function () {
    // El beforeEach lo creó: se borra para que solo el seeder pueda dejarlo en verde.
    Permission::where('name', 'manage_headless_api_token')->delete();
    app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions();
    $this->seed(RolesSeeder::class);
    expect(Permission::where('name', 'manage_headless_api_token')->exists())->toBeTrue()
        ->and(Role::findByName('administrator')->hasPermissionTo('manage_headless_api_token'))->toBeFalse();
});
```

### `tests/Feature/HeadlessTokensAuditoriaTest.php`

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
    config()->set('headless.vpn_only_admin', false);
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    foreach (['access_panel_admin', 'manage_headless_api_token'] as $p) {
        Permission::findOrCreate($p, 'web');
    }
    $this->u = User::factory()->create();
    $this->u->givePermissionTo(['access_panel_admin', 'manage_headless_api_token']);
    $this->actingAs($this->u->refresh());
});

it('emitir deja auditoría con el prefijo y sin el secreto', function () {
    livewire(ListHeadlessApiTokens::class)
        ->callAction('issueToken', data: ['name' => 'astro', 'abilities' => ['read:ssg']]);
    $t = HeadlessApiToken::query()->sole();
    $a = Activity::query()->where('event', 'token_emitido')->sole();
    expect($a->causer_id)->toBe($this->u->id)
        ->and($a->subject_id)->toBe($t->id)
        ->and($a->properties['prefijo'])->toBe($t->token_prefix);
    $json = (string) json_encode($a->properties->all());
    expect($json)->not->toContain($t->token_hash)->and($json)->not->toContain($t->token_prefix.'_');
});

it('revocar deja auditoría con el prefijo', function () {
    $t = HeadlessApiToken::issue('astro')['token'];
    livewire(ListHeadlessApiTokens::class)->callTableAction('revoke', $t);
    $a = Activity::query()->where('event', 'token_revocado')->sole();
    expect($a->causer_id)->toBe($this->u->id)
        ->and($a->subject_id)->toBe($t->id)
        ->and($a->properties['prefijo'])->toBe($t->token_prefix);
});
```

### Cambio en `tests/Feature/PoliciesCubrenTodoTest.php`

Solo dos cambios: `toHaveCount(4, …)` → `toHaveCount(5, …)` y, en el comentario del final, la frase
«hoy quedan 74 con las cuatro policies locales que siguen» → «hoy quedan 80 con las cinco policies locales que
siguen» (3 métodos nuevos × 2 casos). El umbral `toBeGreaterThan(60, …)` no cambia. Nada más en ese archivo.

Verificación de la Tarea 1 (constructor, liviana):
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tokens-headless-r5 1 '~/bin/carga-segura thr3-t1 -- sh -c "php -l tests/Feature/HeadlessTokensPermisoPropioTest.php && php -l tests/Feature/HeadlessTokensAuditoriaTest.php && php -l tests/Feature/PoliciesCubrenTodoTest.php"'`
El rojo de fondo lo registra el carril con el CI del PR (ver arriba).

## Tarea 2 — Policy propia y permiso propio en el recurso y sus dos acciones

Archivos:
- **Nuevo** `app/Policies/HeadlessApiTokenPolicy.php` (estilo de `app/Policies/SolicitudPolicy.php`:
  `declare(strict_types=1)`, `HandlesAuthorization`, `Illuminate\Foundation\Auth\User as AuthUser`):
  - `viewAny(AuthUser $authUser): bool`, `create(AuthUser $authUser): bool` y
    `update(AuthUser $authUser, HeadlessApiToken $token): bool`, los tres `return $authUser->can('manage_headless_api_token');`
    con el literal entre comillas simples (así lo lee `PoliciesCubrenTodoTest::permisosDeclaradosEn`).
  - Sin otros métodos públicos. Docblock: por qué existe (credencial de máquina) y el aviso de que
    `shield:generate` sin `--option=permissions` reescribiría el archivo (`policies.generate/merge` en true).
- `HeadlessApiTokenResource.php`:
  - `canViewAny()` → `return auth()->user()?->can('viewAny', HeadlessApiToken::class) ?? false;` (falla cerrado
    aunque desaparezca la policy).
  - En `revoke`: `->authorize(fn (HeadlessApiToken $record): bool => auth()->user()?->can('update', $record) ?? false)`.
  - Borrar el método `form()` entero (código muerto que ofrecía `'*'`) y los `use` que queden sin uso
    (`CheckboxList`, `TagsInput`, `TextInput`, `Schema` si ya no se usan).
- `ListHeadlessApiTokens.php`:
  - `issueToken` → `->authorize(fn (): bool => auth()->user()?->can('create', HeadlessApiToken::class) ?? false)`.
  - Las opciones del `CheckboxList` no cambian. Sin filtro extra en `->action()`: Filament ya valida `in`.
  - Sin `view_any_user` en ningún lado.
- `config/filament-shield.php`: agregar `'manage_headless_api_token'` a `custom_permissions` (así aparece en
  la pantalla de Roles y lo reparte quien tenga `update_role`) y `\App\Filament\Resources\HeadlessApiTokenResource::class`
  a `resources.exclude` (así Shield no genera `view_any_headless_api_token`/`create_…` que no hacen nada, y un
  `shield:generate` sin `--option=permissions` no reescribe la policy). Usar `use` arriba si el archivo ya
  importa así las otras clases excluidas.
- `database/seeders/RolesSeeder.php`: agregar `'manage_headless_api_token'` al arreglo `$permissions` (`:53-55`),
  **sin** sumarlo a `$admin->syncPermissions`, con un comentario de una línea del porqué (credencial de máquina;
  lo da el dueño del sistema a mano).

Verificación (constructor):
- `verificar.sh tokens-headless-r5 2 '~/bin/carga-segura thr3-t2-l -- sh -c "php -l config/filament-shield.php && php -l app/Policies/HeadlessApiTokenPolicy.php && php -l app/Filament/Resources/HeadlessApiTokenResource.php && php -l app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php && php -l database/seeders/RolesSeeder.php"'`
- `verificar.sh tokens-headless-r5 2 '~/bin/carga-segura thr3-t2-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Policies/HeadlessApiTokenPolicy.php app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php'`

Commit: `fix(seguridad): los tokens Headless API exigen manage_headless_api_token vía su propia policy, no view_any_user`.

## Tarea 3 — Auditoría de emisión y revocación (nunca el secreto)

- `ListHeadlessApiTokens.php`, justo después de `issue`:
  `activity('headless')->causedBy(auth()->user())->performedOn($issued['token'])->event('token_emitido')->withProperties(['nombre' => $name, 'habilidades' => $abilities, 'prefijo' => $issued['token']->token_prefix])->log('token_emitido');`
- `HeadlessApiTokenResource.php`, justo después de `$record->revoke()`:
  lo mismo con `performedOn($record)`, `event('token_revocado')` y `withProperties(['nombre' => $record->name, 'prefijo' => $record->token_prefix])`.
- Nunca `plainTextToken`, `token_hash` ni el prefijo seguido de `_`.

Verificación: los mismos dos comandos de la Tarea 2 con `3` en vez de `2` y nombres `thr3-t3-l` / `thr3-t3-stan`
(solo los dos archivos de Filament).

Commit: `feat(seguridad): auditoría de emisión y revocación de tokens Headless con el prefijo, nunca el secreto`.

## Tarea 4 — CHANGELOG

`CHANGELOG.md`, sección «Seguridad» de la versión sin publicar (crear «## [Unreleased]» / «### Seguridad» si no
existe, siguiendo el formato del archivo): el permiso `manage_headless_api_token` es nuevo y exigido para ver,
emitir y revocar tokens Headless API; `view_any_user` ya no basta; los sistemas desplegados deben dárselo a quien
hoy emite tokens (si no, solo `super_admin` podrá: falla cerrado); se puede asignar desde la pantalla de Roles de Shield (es un permiso personalizado).

Verificación: `verificar.sh tokens-headless-r5 4 'grep -q manage_headless_api_token CHANGELOG.md'`.
Commit: `docs(changelog): permiso manage_headless_api_token para los tokens Headless API`.

## Verificación final (la registra el carril)

Push de la rama, PR a `develop` de `buguenocesar92/hefesto-scaffold` y
`GH_TOKEN=… bash $S/verificar.sh tokens-headless-r5 final '<scratchpad>/evidencia-pr.sh hefesto-scaffold <PR>'`
(todo pass/skipping y `headRefOid` = HEAD). Si el CI falla, el carril deja el log en
`.superpowers/minimax/tokens-headless-r5/ci-fallo.txt` y el constructor lo lee primero en la ronda siguiente.

Escáneres del diff (los registra el carril, tarea `final`): `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, los dos con exit 0.

## Fuera de alcance

- La CLI `hefesto:api-token` y `HeadlessApiToken::issue()` (siguen aceptando `'*'`): invocar artisan exige
  shell en el servidor, que ya equivale a control total del sistema (lee `.env` y la base); no es una frontera
  de privilegios del panel.
- Que `read:ssg` no escriba ya lo cubre `tests/Feature/HeadlessApiAutoEndpointsTest.php:183` (token `lector-ssg`);
  las rutas `/api/v1/*` no cambian.
- Expiración obligatoria, rotación, vista de uso de tokens; `EnsureVpnOrTunnelAccess`.
- Dar el permiso a `administrator` (si César lo quiere, otro cambio).
- calify-fit-api y hefesto-cotizador (carriles propios).

PLAN_LISTO
