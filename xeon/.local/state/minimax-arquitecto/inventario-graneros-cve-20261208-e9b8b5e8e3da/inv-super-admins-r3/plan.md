# inv-super-admins-r3: super administradores declarados y cuentas desactivables

## Diagnóstico
César (vía CEREBRO, 4-dic) pide que en inventario SIEMPRE existan cuatro super administradores declarados y que el
administrador inicial creado con `env:provision` (correo personal) quede DESACTIVADO, no borrado, por la auditoría.
- Hoy no hay concepto de cuenta desactivada: `app/Models/User.php:76` `canAccessPanel()` devuelve `true` a todo
  `super_admin`, y ninguna migración de `users` tiene un campo de estado (`git grep desactivad` vacío).
- El ingreso al panel pasa por `app/Filament/Pages/Auth/Ingresar.php:85` (`authenticate()`) y `:164`
  (`isUserAllowedToAccessPanel()`). La API (`routes/api.php:113`) usa la sesión web (`web` + `auth`), no tokens.
- La lista de cuentas son datos personales: NO van en el código. Van en `.env` (`INVENTARIO_SUPER_ADMINS`), que se
  materializa desde `secretos-graneros/inventario/produccion.enc.env`. Las contraseñas iniciales las genera el
  arquitecto en el VPS y se las pasa al comando por stdin; nunca por argv, logs ni salida.

## Datos de cliente: no (los tests usan correos `@example.test`)

## Patrones de diseño (Refactoring Guru)
**No**: un comando idempotente, una columna y una compuerta de acceso; no hay variantes que justifiquen un patrón.

## Reglas del constructor (Codex, zona sensible: autenticación)
- Worktree `/home/cesar/ai-worktrees/inv-super-admins`, rama `feature/dev-2a-super-admins` (desde develop).
- Prohibido: Docker, `CARGA_MAX*`, `composer install/update`, `npm`, push, `claude-arquitecto.sh`, leer `.env`, editar
  `verificacion.txt`, el plan o tests de otras tareas. No tocar `.github/`, `desplegar.yml` ni `config/muni-mfa.php`.
- Tests con `/home/cesar/ai-worktrees/.herramientas/inv-superadmins-pest.sh <args>` (MariaDB del host, base de test
  propia), siempre vía `~/bin/carga-segura inv-superadmins -- …`.
- Commits por tarea en español con el porqué, sin atribución a IA:
  `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m '…' -- <rutas>` (git add de los archivos nuevos antes).

## Tarea 1: cuentas desactivadas
Archivos: migración nueva `database/migrations/2026_12_04_000100_add_desactivada_en_to_users_table.php`
(`timestamp('desactivada_en')->nullable()->index()`, con `down()`), `app/Models/User.php`, `Ingresar.php`, y un
middleware nuevo `app/Http/Middleware/CierraCuentaDesactivada.php` registrado en los grupos `web` y `api` (y en el
panel si el panel no usa `web`).
Contrato:
- `User::estaDesactivada(): bool` (`desactivada_en !== null`); `desactivada_en` en `casts()` como `datetime`; NO en
  `$fillable` (solo lo escribe el comando con `forceFill`).
- `canAccessPanel()` devuelve `false` si la cuenta está desactivada, ANTES del atajo de `super_admin`.
- `Ingresar::authenticate()`: con credenciales correctas de una cuenta desactivada, el ingreso falla con el MISMO error
  genérico que una contraseña mala (no revela que la cuenta existe) y cuenta como intento fallido.
- Middleware: si hay usuario autenticado y está desactivado → `Auth::logout()` (o el guard que corresponda),
  invalidar sesión, y responder 401 JSON en peticiones que esperan JSON o redirigir al login del panel en el resto.
Test `tests/Feature/CuentaDesactivadaTest.php` (escríbelo primero, en rojo):
```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Models\User;
use App\Support\Roles;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\LazilyRefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Livewire\Livewire;

uses(LazilyRefreshDatabase::class);

beforeEach(function () {
    $this->seed(\Database\Seeders\RolesSeeder::class);
});

function superAdminDesactivado(): User
{
    $u = User::factory()->create(['email' => 'apagada@example.test', 'password' => Hash::make('Clave-de-prueba-123')]);
    $u->assignRole(Roles::SUPER_ADMIN);
    $u->forceFill(['desactivada_en' => now()])->save();

    return $u->fresh();
}

it('una cuenta desactivada no entra al panel aunque sea super_admin', function () {
    $u = superAdminDesactivado();
    expect($u->estaDesactivada())->toBeTrue()
        ->and($u->canAccessPanel(Filament::getPanel('admin')))->toBeFalse();
});

it('desactivada_en no se asigna en masa', function () {
    expect((new User)->isFillable('desactivada_en'))->toBeFalse();
});

it('con la contraseña correcta, el ingreso de una cuenta desactivada falla como una clave mala', function () {
    superAdminDesactivado();
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    Livewire::test(Ingresar::class)
        ->fillForm(['email' => 'apagada@example.test', 'password' => 'Clave-de-prueba-123']) // gitleaks:allow (clave ficticia de test)
        ->call('authenticate')
        ->assertHasFormErrors(['email']);
    expect(auth()->check())->toBeFalse();
});

it('una sesión abierta de una cuenta desactivada se cierra en la siguiente petición', function () {
    $u = superAdminDesactivado();
    $this->actingAs($u)->get('/admin')->assertRedirect();
    expect(auth()->check())->toBeFalse();
});

it('la API (sesión web) rechaza a una cuenta desactivada y la desloguea', function () {
    $u = superAdminDesactivado();
    $this->actingAs($u)->getJson('/api/v1/bootstrap')->assertUnauthorized();
    expect(auth()->check())->toBeFalse();
});
```
Si el seeder de roles o la ruta `/api/v1/bootstrap` se llaman distinto en el repo, usa los reales (mira
`tests/Feature/Inventario/Api/BootstrapTest.php` y `tests/Feature/AccesoPanelesTest.php`) sin cambiar la intención de
cada caso, y anótalo en el commit. Ninguna aserción se relaja.

Verificación: `bash $S/verificar.sh inv-super-admins-r3 1 --rojo '~/bin/carga-segura inv-superadmins -- /home/cesar/ai-worktrees/.herramientas/inv-superadmins-pest.sh tests/Feature/CuentaDesactivadaTest.php'`
y luego el mismo comando sin `--rojo` (verde), más
`bash $S/verificar.sh inv-super-admins-r3 1 '~/bin/carga-segura inv-superadmins -- /home/cesar/ai-worktrees/.herramientas/inv-superadmins-pest.sh tests/Feature/AccesoPanelesTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/CerrarSesionesRevocadasTest.php'`.

## Tarea 2: comando `inventario:super-admins`
Archivos: `config/inventario.php` (clave `super_admins` leída de `env('INVENTARIO_SUPER_ADMINS', '')`), comando nuevo
`app/Console/Commands/ProvisionarSuperAdmins.php`, `.env.example` (la variable, vacía, con un comentario del formato).
Contrato:
- Formato de `INVENTARIO_SUPER_ADMINS`: entradas separadas por `;`, cada una `Nombre <correo>`. El parser recorta
  espacios, normaliza el correo a minúsculas y rechaza (código 1, sin tocar nada) entradas mal formadas o correos
  repetidos, nombrando la posición de la entrada, no su contenido.
- `php artisan inventario:super-admins [--claves-desde=RUTA] [--desactivar-otros]`:
  1. Lista vacía → código 1 y nada cambia.
  2. Si `--claves-desde` viene, lee líneas `correo=clave` (se permite `/dev/stdin`). Las claves nunca se imprimen ni
     se registran. Clave menor a 12 caracteres → código 1, nada cambia.
  3. Valida TODO antes de escribir: si una cuenta declarada NO existe y no tiene clave en el archivo → código 1,
     nada cambia, y el mensaje nombra la posición.
  4. En una transacción: crea las que faltan (nombre, correo, `Hash::make(clave)`, correo verificado); a las que
     existen NO les cambia la contraseña ni el nombre; a todas les asegura el rol `super_admin` y `desactivada_en = null`.
  5. Con `--desactivar-otros`: toda cuenta con rol `super_admin` que no esté en la lista queda con
     `desactivada_en = now()` (si ya lo estaba, se respeta la fecha), conserva sus roles. (No hay tokens: la API usa la sesión web; el middleware la cierra.) Nunca borra usuarios.
  6. Imprime solo conteos: `creadas=N aseguradas=N desactivadas=N`. Nunca correos, nombres ni claves.
  7. Idempotente: correrlo dos veces seguidas con lo mismo da `creadas=0` la segunda vez y no cambia nada.
- Cada operación deja registro en la bitácora existente (activitylog) sin la clave.
Test `tests/Feature/ProvisionarSuperAdminsTest.php` (primero, en rojo):
```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Illuminate\Foundation\Testing\LazilyRefreshDatabase;
use Illuminate\Support\Facades\Hash;

uses(LazilyRefreshDatabase::class);

beforeEach(function () {
    $this->seed(\Database\Seeders\RolesSeeder::class);
    config(['inventario.super_admins' => 'Ana Uno <ana@example.test>; Beto Dos <BETO@example.test>']);
    $this->claves = tempnam(sys_get_temp_dir(), 'claves');
    file_put_contents($this->claves, "ana@example.test=Clave-ana-123456\nbeto@example.test=Clave-beto-123456\n");
});

afterEach(fn () => @unlink($this->claves));

it('crea las cuentas declaradas como super_admin con su clave inicial y sin imprimirla', function () {
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])
        ->expectsOutputToContain('creadas=2')
        ->doesntExpectOutputToContain('Clave-ana-123456')
        ->doesntExpectOutputToContain('ana@example.test')
        ->assertSuccessful();
    $ana = User::where('email', 'ana@example.test')->firstOrFail();
    expect($ana->hasRole(Roles::SUPER_ADMIN))->toBeTrue()
        ->and(Hash::check('Clave-ana-123456', $ana->password))->toBeTrue()
        ->and(User::where('email', 'beto@example.test')->exists())->toBeTrue();
});

it('es idempotente y no cambia la contraseña de una cuenta que ya existe', function () {
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertSuccessful();
    $antes = User::where('email', 'ana@example.test')->value('password');
    $cuantos = User::count();
    file_put_contents($this->claves, "ana@example.test=Otra-clave-987654\nbeto@example.test=Otra-clave-987654\n");
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])
        ->expectsOutputToContain('creadas=0')->assertSuccessful();
    expect(User::where('email', 'ana@example.test')->value('password'))->toBe($antes)
        ->and(User::count())->toBe($cuantos);
});

it('a una cuenta existente sin rol le asegura super_admin y la reactiva', function () {
    $u = User::factory()->create(['email' => 'ana@example.test']);
    $u->forceFill(['desactivada_en' => now()])->save();
    file_put_contents($this->claves, "beto@example.test=Clave-beto-123456\n");
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertSuccessful();
    $u->refresh();
    expect($u->hasRole(Roles::SUPER_ADMIN))->toBeTrue()->and($u->estaDesactivada())->toBeFalse();
});

it('falla sin tocar nada si una cuenta nueva no tiene clave', function () {
    $cuantos = User::count();
    file_put_contents($this->claves, "ana@example.test=Clave-ana-123456\n");
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertFailed();
    expect(User::count())->toBe($cuantos)->and(User::where('email', 'ana@example.test')->exists())->toBeFalse();
});

it('rechaza claves cortas, listas vacías y correos repetidos', function () {
    $cuantos = User::count();
    file_put_contents($this->claves, "ana@example.test=corta\nbeto@example.test=Clave-beto-123456\n");
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertFailed();
    config(['inventario.super_admins' => '']);
    $this->artisan('inventario:super-admins')->assertFailed();
    config(['inventario.super_admins' => 'A <ana@example.test>; B <ANA@example.test>']);
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertFailed();
    expect(User::count())->toBe($cuantos);
});

it('con --desactivar-otros desactiva a los super_admin no declarados sin borrarlos', function () {
    $otro = User::factory()->create(['email' => 'otro@example.test']);
    $otro->assignRole(Roles::SUPER_ADMIN);
    $noDeclarados = User::role(Roles::SUPER_ADMIN)->count();
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves, '--desactivar-otros' => true])
        ->expectsOutputToContain("desactivadas={$noDeclarados}")->assertSuccessful();
    $otro->refresh();
    expect($otro->estaDesactivada())->toBeTrue()
        ->and(User::role(Roles::SUPER_ADMIN)->whereNull('desactivada_en')->pluck('email')->sort()->values()->all())
        ->toBe(['ana@example.test', 'beto@example.test'])
        ->and($otro->hasRole(Roles::SUPER_ADMIN))->toBeTrue()
        ->and(User::where('email', 'ana@example.test')->first()->estaDesactivada())->toBeFalse();
});

it('sin --desactivar-otros no toca a otros super_admin', function () {
    $otro = User::factory()->create(['email' => 'otro@example.test']);
    $otro->assignRole(Roles::SUPER_ADMIN);
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertSuccessful();
    expect($otro->refresh()->estaDesactivada())->toBeFalse();
});
```
Verificación: `bash $S/verificar.sh inv-super-admins-r3 2 --rojo '<mismo helper> tests/Feature/ProvisionarSuperAdminsTest.php'`
y luego verde con el mismo comando.

## Verificación final
`bash $S/verificar.sh inv-super-admins-r3 final '~/bin/carga-segura inv-superadmins -- bash -c "cd /home/cesar/ai-worktrees/inv-super-admins && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'`
y los escáneres `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. La suite completa corre en el CI
del PR en GitHub.

## Operación (la hace el arquitecto tras el despliegue; fuera del constructor)
`INVENTARIO_SUPER_ADMINS` en `secretos-graneros/inventario/produccion.enc.env` por PR; claves generadas en el VPS,
cifradas con sops en `inventario/admin-inicial.enc.env` (una clave por cuenta), pasadas al comando por stdin con
`--claves-desde=/dev/stdin --desactivar-otros`.

## Fuera de alcance
- UI para desactivar cuentas desde el panel. Correr el comando en `desplegar.yml`. MFA (cada cuenta lo configura al
  entrar, ya lo exige el sistema). La landing (otro carril).

## Crítica
Corrección r3 (4-dic): la ronda 2 dio 5 rojos; 4 eran del plan. `RolesSeeder` siembra usuarios demo
(`database/seeders/RolesSeeder.php:103-152`, entre ellos `admin@example.com` con `super_admin`), así que los conteos
absolutos (`User::count()` = 0/2, `desactivadas=1`) eran falsos. r3 los vuelve relativos al estado sembrado y exige que,
tras `--desactivar-otros`, los únicos super_admin activos sean los declarados. El quinto rojo es del código:
`GET /admin` con una sesión desactivada da 403 (Filament autoriza antes que el middleware), y el plan exige que el
middleware actúe antes y redirija al login; se mantiene.
Corrección r2 (4-dic): el constructor (Codex, ronda 1) encontró que Sanctum NO está instalado: `routes/api.php:113`
autentica con `web` + `auth` (sesión), no con tokens. Los dos casos del plan original que usaban `createToken()` /
`tokens()` eran un error del arquitecto. r2 los reemplaza por la sesión (un `getJson` autenticado de una cuenta
desactivada da 401 y la desloguea) y quita la revocación de tokens del contrato. El resto del plan no cambia; el
trabajo de la ronda 1 queda en el worktree y se corrige sobre él.
ARQ_CRITICA_PLAN=0: gemini/agy suspendidos por rotación de token (aviso de dev-9e, 4-dic) y Codex construye este
carril (quien construye no critica). Revisa Opus como último recurso permitido en zona sensible.

PLAN_LISTO
