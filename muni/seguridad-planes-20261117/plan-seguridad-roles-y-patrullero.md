# Plan: Seguridad — cambiar roles cierra la sesión, patrullero es un rol excluyente y el patrullero tiene su pantalla en la web

Slug: `roles-y-patrullero`. Base: `b655c70c` (HEAD de `feature/claude-mfa-tres-metodos-20261116`). Se construye en una rama nueva que parte de ese commit.

## Diagnóstico

Tres reportes del dueño en producción (`/admin`, 2026-11-17). Los tres salen del mismo sitio: qué pasa con una cuenta cuando sus roles cambian, y a dónde va un patrullero que entra por la web.

### A. «Me quité el privilegio de administrador y no se me cerró la sesión»

- `app/Filament/Resources/UserResource/Pages/EditUser.php:9-19`: la página no tiene ningún gancho. Guardar un cambio de roles no toca la sesión de nadie.
- Un administrador SÍ puede editar su propia cuenta en Usuarios: `app/Policies/UserPolicy.php:52-54` lo prohíbe, pero a un administrador nunca se le consulta la policy (`Gate::before`, ver `app/Policies/UserPolicy.php:13-17`). Por eso el dueño pudo quitarse el rol.
- Spatie tiene los eventos apagados (`config/permission.php:33`, `events_enabled => false`): no hay evento de «rol cambiado» del que colgarse. El punto de enganche es la página de Filament.
- Orden real de `EditRecord::save()` (`vendor/filament/filament/src/Resources/Pages/EditRecord.php:178-190` y `vendor/filament/schemas/src/Concerns/HasState.php:634-638`): validar → `beforeSave` → **se sincroniza la relación `roles`** → `handleRecordUpdate` → `afterSave`. Los roles de antes se leen en `beforeSave` y se comparan en `afterSave`.
- El mecanismo de corte ya existe y es del paquete `laravel-muni-mfa` 1.25.2:
  - la marca es `users.sesiones_validas_desde` (`Muni\Mfa\Support\RescateDeCuenta::COLUMNA_DE_CORTE`, `vendor/muni-graneros/laravel-muni-mfa/src/Support/RescateDeCuenta.php:45`), un entero en microsegundos que se calcula con `CerrarSesionesRevocadas::microsegundos()` (`vendor/muni-graneros/laravel-muni-mfa/src/Http/Middleware/CerrarSesionesRevocadas.php:194-197`);
  - `CerrarSesionesRevocadas::cerrarSiFueRevocada()` (`…/CerrarSesionesRevocadas.php:76-102`) cierra, en la siguiente petición, toda sesión cuyo ingreso no sea posterior al corte (`:145-154`), también la sesión actual. Va en el grupo `web`, antes de autenticar, y en el panel (`bootstrap/app.php:238-252`).
  - El paquete **no** trae un método «sellar sin más»: `RescateDeCuenta::cortar()` (`…/RescateDeCuenta.php:58-95`) además rota la contraseña, y eso acá no corresponde (la persona no perdió su credencial). El precedente del propio sistema para sellar sin rotar es `app/Console/Commands/CuentasDemo.php:123-127`: `forceFill([... => CerrarSesionesRevocadas::microsegundos(now())])`. Se usa lo mismo, con la constante del paquete.
- Los WebSockets no son sesiones: los corta `App\Support\CorteDeConexionesEnVivo::cortar()` (`app/Support/CorteDeConexionesEnVivo.php:42-59`), hoy enganchado sólo al comando de rescate (`app/Providers/AppServiceProvider.php:995-1013`).
- Tokens de terreno (Sanctum): `User::booted()` los borra sólo al rotar la contraseña (`app/Models/User.php:45-61`). `UserResource::revocarAccesoDeTerreno()` (`app/Filament/Resources/UserResource.php:363-421`) los revoca con `terreno:revocar-tokens` y, si se pide, quita el rol con `removeRole()` (`:405-407`) sin sellar el corte. Decisión: **quitar el rol patrullero revoca sus tokens de terreno** (con el mismo comando; la API ya los rechaza sin el rol, pero un token vivo de una cuenta que dejó de ser patrullera no tiene por qué existir).

### B. «No debería poder poner administrador y patrullero a un mismo usuario»

- `app/Models/User.php:120-137`: `homePath()` mira primero el rol patrullero (`:122-124`) y devuelve `/`, aunque la cuenta pueda entrar al panel. Vale para CUALQUIER otro rol, no sólo administrador: con operador, supervisor o jefatura la línea 122 corta igual antes de mirar `access_panel_admin`. La regla es entonces: patrullero es excluyente con todos.
- El bucle: `/` es la portada pública (`routes/sitio.php:38-40`), que ofrece «Acceso funcionarios» → `/login` (`resources/views/components/sitio/cabecera.blade.php:47`). Con sesión abierta, `guest` rebota a `/dashboard`, que exige segundo factor y vuelve a `homePath()` (`routes/web.php:258`), o sea a `/`. La persona nunca llega al panel.
- El selector de roles (`app/Filament/Resources/UserResource.php:128-144`) sólo tiene la regla del rol de administración (`:143`, `reglaDelRolDeAdministracion()` en `:175-201`). Nada impide marcar patrullero con otro rol.
- Otros caminos que reparten roles en `app/` (revisados uno por uno; ninguno deja a una persona combinar roles):
  - `app/Console/Commands/ProvisionEnvironment.php:101` — `syncRoles([ADMINISTRADOR])`: reemplaza todos.
  - `app/Console/Commands/CuentasDemo.php:129` — `syncRoles([])`: los quita.
  - `app/Console/Commands/PruebaDeCargaReverb.php:403` y `app/Support/Demo/DatosDeDemo.php:77` — `assignRole()` de UN rol fijo a cuentas que crea el propio código (`firstOrCreate`).
  - `database/seeders/RolesSeeder.php:328` (`syncRoles([$rol])`) y `database/seeders/DemoContextoSeeder.php:254` (`assignRole($rol)` a cuentas de demo): un rol por cuenta.
  - No se cambian. Queda un test candado que falla si aparece en `app/` otro archivo que reparta roles.
- En producción hoy no hay cuentas con patrullero y otro rol (verificado por el dueño): no hay migración de datos. Aun así `homePath()` deja de depender de que el dato no exista (defensa: si la cuenta entra al panel, gana el panel).

### C. «Si eres patrullero debería mostrar una pantalla de que debe ingresar a la aplicación»

- Flujo real: `/login` (`routes/web.php:54-105`) y `/admin/login` terminan en `DestinoTrasIngresar::para()` (`app/Support/DestinoTrasIngresar.php:65-77`), que para el patrullero devuelve siempre `homePath()` (`:71-73`), hoy `/`: la portada pública, que no sabe quién es y le ofrece volver a ingresar. Como `/` es pública, al patrullero ni siquiera se le pide el segundo factor.
- El patrullero no tiene superficie web (`routes/web.php:302-310`). La app de terreno es un **APK** (Capacitor, `capacitor.config.json:3`, nombre «Terreno Graneros»), no una PWA: `/terreno`, `/offline` y su manifiesto se retiraron en la Fase 3. Ningún `start_url` depende de `/` (los tres manifiestos que quedan son de la sala, la denuncia y el vecino). La app entra por `POST /api/terreno/token` con Bearer: no usa `/login` ni `homePath()`.
- Cómo se distribuye el APK (lo que existe de verdad):
  - el catálogo externo de los teléfonos municipales (`dispositivos-graneros`, mencionado en `routes/api.php:80-91`);
  - el propio servidor: `GET /api/terreno/version` publica un enlace firmado y temporal a `GET /api/terreno/descarga/{version_code}` (`routes/api.php:93-95`, `app/Http/Controllers/Api/VersionTerrenoController.php:78-80` y `:95-114`), **sólo en la fase 1**; en la fase 2 (`despacho.terreno_descarga_solo_inscritos`, `config/despacho.php:191-200`) la descarga pública responde 403 (`app/Http/Controllers/Api/DescargaApkTerrenoController.php:55-59`) y sólo queda `GET /api/terreno/apk/{version_code}` con Bearer (`routes/api.php:102-104`), que una sesión web no puede usar;
  - no hay página de instalación, ni de «pedir acceso», ni enlace profundo que abra la app (`android/app/src/main/AndroidManifest.xml` no declara esquema ni host).
- No existe un canal para pedir la app: ni formulario ni correo de soporte en la configuración (`config/sitio.php:63` es el correo de la entidad y nace vacío; `config/privacidad.php:45` es el de derechos ARCOP). Se agrega `despacho.terreno_correo_solicitud` y la pantalla arma un `mailto:`; el sistema no envía nada. La dirección por omisión (`seguridadpublica@municipalidadgraneros.cl`) es una propuesta: el dueño la confirma o define `TERRENO_CORREO_SOLICITUD` antes de desplegar (queda dicho en el `CHANGELOG.md`).
- Dónde vive la pantalla: en el layout de las pantallas de acceso (`resources/views/auth/layout.blade.php`), que es de donde viene la persona (ingreso y segundo factor), es Blade sin JavaScript y ya trae medidos el foco, el contraste y el botón secundario de 44 px (`:71-72`). La landing (`x-sitio.layout`) no usa componentes de `laravel-muni-ui` (sólo su escudo) y su cabecera ofrece «Denunciar» y «Acceso funcionarios», que a un patrullero con sesión abierta lo confunden.
- Claro y oscuro: ni el acceso ni la landing tienen dos temas. El acceso es de tema oscuro fijo y la landing de tema claro fijo (`resources/css/sitio.css:23-26` y `:67`, `color-scheme: light`, a propósito: sin JavaScript no hay conmutador sin parpadeo). La pantalla hereda el tema fijo del acceso: se ve igual, con el mismo contraste medido, con el sistema en claro o en oscuro. Un segundo tema para las pantallas de acceso queda fuera de alcance.
- Tests que hoy afirman que el patrullero aterriza en `/` y hay que actualizar: `tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php:25-30` y `:45-50`; `tests/Feature/Consola/AterrizajePorRolTest.php:69-77`, `:133-139` y `:238-245`; `tests/Feature/Consola/InterruptorDeLaConsolaTest.php:48`; `tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php:55`, `:68` y `:80`. Ningún e2e de Playwright depende del aterrizaje web del patrullero.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el mismo `composer.lock` de `b655c70c`).
- Cada verificación se registra con `bash "$S/verificar.sh" roles-y-patrullero <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. Se ensayaron contra este mismo código en una copia del worktree: con los fragmentos de abajo pasan los tres archivos nuevos, los cuatro archivos de test actualizados, la suite vecina y PHPStan nivel 8. Si uno falla, el defecto está en la implementación, no en el test: no se edita el test para que pase.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado (sin eso `--only` no los conoce).
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/roles-y-patrullero/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son una regla de validación más en un selector que ya tiene otra, dos ganchos de Filament que llaman a una clase de servicio pequeña, y una página Blade con su controlador; no hay tres casos concretos ni un acoplamiento probado que un patrón resuelva. Un Observer sobre los roles sería lo «elegante», pero los eventos de Spatie están apagados a propósito y encenderlos cambia el comportamiento de todo el sistema por un solo punto de enganche.

## Tarea 1: patrullero es excluyente con cualquier otro rol (regla de servidor en el selector)

**Archivos:**

- Nuevo: `tests/Feature/PatrulleroEsRolExcluyenteTest.php`
- Modificar: `app/Support/Roles.php`
- Modificar: `app/Filament/Resources/UserResource.php` (sólo el selector de roles y una regla nueva; nada de la acción de revocar)

**Contrato:**

- `Roles::combinacionPermitida(array $nombres): bool` — falso sólo si entre los nombres está `patrullero` junto a cualquier otro rol distinto.
- `Roles::MENSAJE_PATRULLERO_EXCLUYENTE` (el error del formulario) y `Roles::AYUDA_PATRULLERO_EXCLUYENTE` (el `helperText` del selector).
- `Select::make('roles')` suma una segunda `->rule(...)`, al lado de `reglaDelRolDeAdministracion`, y el `->helperText(...)`. Vale para crear y para editar (es el mismo formulario).
- Las dos reglas que ya existen (sólo un administrador otorga o retira administrador; no se deja al sistema sin administrador) no se tocan.

**Paso 1 — el test, completo (crear `tests/Feature/PatrulleroEsRolExcluyenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource\Pages\CreateUser;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * «Patrullero» es excluyente con cualquier otro rol.
 *
 * El patrullero trabaja sólo desde la app de terreno y `User::homePath()` lo
 * manda a su propia pantalla. Una cuenta con patrullero Y otro rol quedaba
 * atrapada: el aterrizaje la trataba como patrullero aunque pudiera entrar al
 * panel, y el ingreso le volvía a pedir las credenciales en bucle (reporte de
 * producción, 2026-11-17).
 *
 * Se prueba el camino del SERVIDOR (el guardado real del formulario): el
 * selector no es una barrera, un POST armado a mano manda los ids que quiera.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    // Un segundo administrador: así ninguna de estas pruebas tropieza con la
    // regla del último administrador, que no es lo que se mide acá.
    User::factory()->create()->assignRole(Roles::ADMINISTRADOR);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();
});

it('al editar, patrullero no se puede combinar con ningún otro rol', function (string $otro) {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => $cuenta->name,
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::PATRULLERO), ($this->idDeRol)($otro)],
        ])
        ->call('save')
        ->assertHasFormErrors(['roles']);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
})->with([
    'administrador' => [Roles::ADMINISTRADOR],
    'operador' => [Roles::OPERADOR],
    'supervisor' => [Roles::SUPERVISOR],
    'jefatura' => [Roles::JEFATURA],
]);

it('al crear, tampoco nace una cuenta con patrullero y otro rol', function () {
    Livewire::actingAs($this->admin)
        ->test(CreateUser::class)
        ->fillForm([
            'name' => 'Cuenta con dos sombreros',
            'email' => 'dos.sombreros@seguridad.test',
            'password' => 'una-clave-larga-y-secreta',
            'roles' => [($this->idDeRol)(Roles::PATRULLERO), ($this->idDeRol)(Roles::SUPERVISOR)],
        ])
        ->call('create')
        ->assertHasFormErrors(['roles']);

    expect(User::where('email', 'dos.sombreros@seguridad.test')->exists())->toBeFalse();
});

it('el error dice en español qué pasa y cómo se resuelve', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => $cuenta->name,
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::PATRULLERO), ($this->idDeRol)(Roles::OPERADOR)],
        ])
        ->call('save')
        ->assertHasFormErrors(['roles'])
        ->assertSee(Roles::MENSAJE_PATRULLERO_EXCLUYENTE);

    expect(Roles::MENSAJE_PATRULLERO_EXCLUYENTE)
        ->toContain('Patrullero')
        ->toContain('app de terreno');
});

it('patrullero solo sí se puede asignar', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => $cuenta->name,
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::PATRULLERO)],
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO]);
});

it('los demás roles se siguen combinando entre sí', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => $cuenta->name,
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::OPERADOR), ($this->idDeRol)(Roles::SUPERVISOR)],
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($cuenta->fresh()->getRoleNames()->sort()->values()->all())->toBe([Roles::OPERADOR, Roles::SUPERVISOR]);
});

it('el selector avisa de la regla antes de guardar', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->assertSee(Roles::AYUDA_PATRULLERO_EXCLUYENTE);

    expect(Roles::AYUDA_PATRULLERO_EXCLUYENTE)->toContain('Patrullero');
});

it('la regla vive en Roles y la puede usar cualquier otro camino', function (array $nombres, bool $permitida) {
    expect(Roles::combinacionPermitida($nombres))->toBe($permitida);
})->with([
    'sin roles' => [[], true],
    'patrullero solo' => [[Roles::PATRULLERO], true],
    'patrullero repetido' => [[Roles::PATRULLERO, Roles::PATRULLERO], true],
    'operador y supervisor' => [[Roles::OPERADOR, Roles::SUPERVISOR], true],
    'patrullero y administrador' => [[Roles::PATRULLERO, Roles::ADMINISTRADOR], false],
    'patrullero y operador' => [[Roles::OPERADOR, Roles::PATRULLERO], false],
    'patrullero y jefatura' => [[Roles::PATRULLERO, Roles::JEFATURA], false],
]);

/*
 * Candado: los únicos lugares de `app/` que reparten roles por código son los
 * de esta lista, y ninguno deja a una persona combinar roles (asignan UN rol
 * fijo a una cuenta que crea el propio comando, o reemplazan todos con
 * `syncRoles`). Un archivo nuevo que reparta roles cae acá en rojo: quien lo
 * agregue tiene que pasar por `Roles::combinacionPermitida()` o explicar en
 * esta lista por qué no hace falta.
 */
it('candado: ningún archivo nuevo de app/ reparte roles sin pasar por la regla', function () {
    $conocidos = [
        'app/Console/Commands/CuentasDemo.php',
        'app/Console/Commands/ProvisionEnvironment.php',
        'app/Console/Commands/PruebaDeCargaReverb.php',
        'app/Support/Demo/DatosDeDemo.php',
    ];

    $encontrados = [];
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(app_path()));

    foreach ($iterador as $archivo) {
        if (! $archivo instanceof SplFileInfo || ! $archivo->isFile() || $archivo->getExtension() !== 'php') {
            continue;
        }

        $codigo = (string) file_get_contents((string) $archivo->getRealPath());

        if (preg_match('/->\s*(?:assignRole|syncRoles)\s*\(|roles\(\)\s*->\s*(?:sync|attach|syncWithoutDetaching)\s*\(/', $codigo) === 1) {
            $encontrados[] = 'app/'.ltrim(str_replace('\\', '/', substr((string) $archivo->getRealPath(), strlen(app_path()))), '/');
        }
    }

    sort($encontrados);

    expect($encontrados)->toBe($conocidos);
});
```

**Paso 2 — rojo (antes de tocar `app/`):**

```bash
bash "$S/verificar.sh" roles-y-patrullero 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PatrulleroEsRolExcluyenteTest.php'
```

Esperado: falla (`Undefined constant App\Support\Roles::MENSAJE_PATRULLERO_EXCLUYENTE`, `Call to undefined method …combinacionPermitida()` y los guardados que hoy pasan sin error); `verificar.sh` registra el rojo y sale 0.

**Paso 3 — `app/Support/Roles.php`:**

```diff
--- a/app/Support/Roles.php
+++ b/app/Support/Roles.php
@@ -45,6 +45,29 @@
         self::PATRULLERO => 'Patrullero',
     ];
 
+    /** Lo que dice el formulario cuando se intenta combinar patrullero con otro rol. */
+    public const MENSAJE_PATRULLERO_EXCLUYENTE = 'El rol Patrullero no se combina con ningún otro: esa cuenta trabaja solo desde la app de terreno. Deja solo Patrullero o quítalo.';
+
+    /** La ayuda que el selector de roles muestra siempre, antes de guardar. */
+    public const AYUDA_PATRULLERO_EXCLUYENTE = 'El rol Patrullero va solo: no se combina con ningún otro.';
+
+    /**
+     * Si esos roles pueden convivir en una misma cuenta.
+     *
+     * El patrullero trabaja solo desde la app de terreno: con cualquier otro rol
+     * encima, el aterrizaje (`User::homePath()`) no sabe a cuál de las dos
+     * superficies mandarlo. Es la única regla, y la usan el formulario de
+     * usuarios y cualquier otro camino que reparta roles a pedido de una persona.
+     *
+     * @param  array<int, string>  $nombres
+     */
+    public static function combinacionPermitida(array $nombres): bool
+    {
+        $distintos = array_values(array_unique($nombres));
+
+        return ! in_array(self::PATRULLERO, $distintos, true) || count($distintos) === 1;
+    }
+
     /** La etiqueta legible de un rol; uno que no esté en el mapa sale con mayúscula inicial. */
     public static function etiqueta(string $rol): string
     {
```

**Paso 4 — `app/Filament/Resources/UserResource.php`** (el `helperText` va entre la regla nueva y `columnSpanFull()`; el método nuevo, justo antes de `autenticadoEsAdministrador()`):

```diff
--- a/app/Filament/Resources/UserResource.php
+++ b/app/Filament/Resources/UserResource.php
@@ -141,6 +142,9 @@
                 // barrera -un POST armado a mano manda los ids que quiera-, así
                 // que la regla se revalida en el servidor al guardar.
                 ->rule(static fn (?User $record): Closure => self::reglaDelRolDeAdministracion($record))
+                // Y la otra invariante del selector: patrullero va solo.
+                ->rule(static fn (): Closure => self::reglaDelPatrulleroExcluyente())
+                ->helperText(Roles::AYUDA_PATRULLERO_EXCLUYENTE)
                 ->columnSpanFull(),
         ]);
     }
@@ -200,6 +204,28 @@
         };
     }
 
+    /**
+     * Candado de servidor: patrullero no se combina con ningún otro rol.
+     *
+     * La regla vive en `Roles::combinacionPermitida()`; acá sólo se traducen
+     * los ids que manda el formulario a nombres de rol. Un id que no existe no
+     * suma nombre: lo rechaza el propio selector al guardar la relación.
+     */
+    private static function reglaDelPatrulleroExcluyente(): Closure
+    {
+        return static function (string $atributo, mixed $valor, Closure $fallar): void {
+            $nombres = Role::query()
+                ->whereKey(array_map(static fn (mixed $id): string => (string) $id, (array) $valor))
+                ->where('guard_name', 'web')
+                ->pluck('name')
+                ->all();
+
+            if (! Roles::combinacionPermitida($nombres)) {
+                $fallar(Roles::MENSAJE_PATRULLERO_EXCLUYENTE);
+            }
+        };
+    }
+
     private static function autenticadoEsAdministrador(): bool
     {
         $usuario = auth()->user();
```

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" roles-y-patrullero 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PatrulleroEsRolExcluyenteTest.php'
bash "$S/verificar.sh" roles-y-patrullero 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EscaladaDePrivilegiosUsuariosTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/Panel'
bash "$S/verificar.sh" roles-y-patrullero 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Roles.php app/Filament/Resources/UserResource.php'
```

Esperado: los tres con `exit=0` (17 casos en el archivo nuevo).

**Paso 6 — commit:**

```bash
git add -- tests/Feature/PatrulleroEsRolExcluyenteTest.php
git commit --only -- tests/Feature/PatrulleroEsRolExcluyenteTest.php app/Support/Roles.php app/Filament/Resources/UserResource.php -m "fix(usuarios): el rol patrullero no se combina con ningún otro"
```

**Aceptación:**

- Guardar (crear o editar) una cuenta con patrullero y cualquier otro rol da error en `roles`, con el mensaje de `Roles::MENSAJE_PATRULLERO_EXCLUYENTE`, y no cambia nada en la base.
- Patrullero solo, y los demás roles combinados entre sí, se siguen guardando.
- El selector muestra la ayuda siempre.
- El candado de `app/` lista exactamente los cuatro archivos conocidos.

## Tarea 2: cambiar los roles de una cuenta cierra sus sesiones, sus WebSockets y, si deja de ser patrullero, sus tokens de terreno

**Archivos:**

- Nuevo: `tests/Feature/CambioDeRolesCierraLaSesionTest.php`
- Nuevo: `app/Support/CorteDeAccesoPorCambioDeRoles.php`
- Modificar: `app/Filament/Resources/UserResource/Pages/EditUser.php`
- Modificar: `app/Filament/Resources/UserResource.php` (un `use` y tres líneas en `revocarAccesoDeTerreno()`)
- Modificar: `app/Models/User.php` (sólo el comentario del cast `sesiones_validas_desde`)

**Contrato:**

- `CorteDeAccesoPorCambioDeRoles::alCambiarRoles(User $cuenta, array $antes, array $despues): bool` — compara los nombres de rol (sin importar el orden). Si son iguales, no hace nada y devuelve `false`. Si cambiaron: sella el corte, corta los WebSockets, revoca los tokens de terreno si `patrullero` estaba antes y ya no está, deja la traza en `activity('seguridad')` y devuelve `true`.
- `CorteDeAccesoPorCambioDeRoles::cortar(User $cuenta): void` — sella `users.sesiones_validas_desde` con `CerrarSesionesRevocadas::microsegundos(now())` (columna: `RescateDeCuenta::COLUMNA_DE_CORTE`) y llama a `CorteDeConexionesEnVivo::cortar()`. **No rota la contraseña** (por eso no se usa `RescateDeCuenta::cortar()`).
- Los tokens se revocan con `terreno:revocar-tokens` (como ya hace `revocarAccesoDeTerreno()`), no con una copia de su lógica. Si no hay tokens, el comando no se llama (falla a propósito cuando no empareja nada).
- La traza lleva sólo nombres de rol y un número: `roles_antes`, `roles_despues`, `tokens_de_terreno_revocados`. Descripción literal: `Sesiones cerradas por cambio de roles`.
- `EditUser`: `beforeSave()` guarda los roles de antes; `afterSave()` llama al servicio y, si hubo cambio y la cuenta editada es la de quien guarda, `$this->redirect(route('ingresar'))`. No hace falta cerrar la sesión a mano: quedó antes del corte y `CerrarSesionesRevocadas` la cierra en esa misma petición siguiente, antes de que `guest` la vea (lo prueba el test «quien se cambia sus propios roles…»).
- `revocarAccesoDeTerreno()`: cuando quita el rol, llama a `cortar()`. Sus tokens siguen dependiendo de su propia casilla, que es lo que esa acción le muestra a quien la usa.
- Crear una cuenta no pasa por acá (no hay sesión que cerrar).

**Paso 1 — el test, completo (crear `tests/Feature/CambioDeRolesCierraLaSesionTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Broadcast;
use Laravel\Sanctum\PersonalAccessToken;
use Livewire\Livewire;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Pusher\Pusher;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * Cambiar los roles de una cuenta cierra sus sesiones.
 *
 * Reporte de producción (2026-11-17): «me quité el privilegio de administrador
 * y no se me cerró la sesión». La sesión abierta seguía viva con los permisos
 * que el navegador ya había cargado. Ahora un cambio de roles desde Usuarios
 * sella el corte de la cuenta (`users.sesiones_validas_desde`, el mismo que
 * usa el rescate del segundo factor y que aplica `CerrarSesionesRevocadas`),
 * le pide a Reverb cerrar sus WebSockets y, si se le quita el rol patrullero,
 * revoca sus tokens de la app de terreno.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    config()->set('broadcasting.default', 'null');

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    // Un segundo administrador, para que quitarse el rol no choque con la
    // regla del último administrador.
    $this->otroAdmin = User::factory()->create();
    $this->otroAdmin->assignRole(Roles::ADMINISTRADOR);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();

    $this->guardarRoles = function (User $quien, User $cuenta, array $roles) {
        return Livewire::actingAs($quien)
            ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
            ->fillForm([
                'name' => $cuenta->name,
                'email' => $cuenta->email,
                'roles' => array_map($this->idDeRol, $roles),
            ])
            ->call('save')
            ->assertHasNoFormErrors();
    };
});

it('cambiar los roles de una cuenta sella su corte de sesiones', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);
    $antes = CerrarSesionesRevocadas::microsegundos(now());

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);

    $corte = CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta->fresh());

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::JEFATURA])
        ->and($corte)->toBeInt()
        ->and($corte)->toBeGreaterThanOrEqual($antes);
});

it('la sesión que la cuenta tenía abierta se cierra en su siguiente petición', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);
    $ingreso = CerrarSesionesRevocadas::microsegundos(now()->subMinutes(5));

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);

    $this->actingAs($cuenta->fresh())
        ->withSession([
            CerrarSesionesRevocadas::CLAVE_INGRESO => $ingreso,
            MarcaDeVerificacion::CLAVE => (string) $cuenta->id,
        ])
        ->get('/admin')
        ->assertRedirect();

    $this->assertGuest('web');
});

it('una sesión que ingresa después del cambio sigue valiendo', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);

    $this->actingAs($cuenta->fresh())
        ->withSession([
            CerrarSesionesRevocadas::CLAVE_INGRESO => CerrarSesionesRevocadas::microsegundos(now()->addSecond()),
            MarcaDeVerificacion::CLAVE => (string) $cuenta->id,
        ])
        ->get('/dashboard')
        ->assertRedirect('/admin');

    $this->assertAuthenticatedAs($cuenta, 'web');
});

it('guardar sin cambiar los roles no cierra nada', function () {
    $cuenta = User::factory()->create(['name' => 'Nombre de antes']);
    $cuenta->assignRole(Roles::OPERADOR);

    Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => 'Nombre de ahora',
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::OPERADOR)],
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($cuenta->fresh()->name)->toBe('Nombre de ahora')
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta->fresh()))->toBeNull()
        ->and(Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->exists())->toBeFalse();
});

it('quien se cambia sus propios roles sale al ingreso y su sesión queda cerrada', function () {
    ($this->guardarRoles)($this->admin, $this->admin, [Roles::OPERADOR])
        ->assertRedirect(route('ingresar'));

    expect($this->admin->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeFalse()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->admin->fresh()))->toBeInt();

    // La respuesta siguiente: el ingreso se pinta como a un invitado, no rebota al panel.
    $this->actingAs($this->admin->fresh())
        ->withSession([CerrarSesionesRevocadas::CLAVE_INGRESO => CerrarSesionesRevocadas::microsegundos(now()->subMinutes(5))])
        ->get(route('ingresar'))
        ->assertOk();

    $this->assertGuest('web');
});

it('cambiar los roles de otra cuenta no saca a quien hizo el cambio', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA])
        ->assertNoRedirect();

    expect(CerrarSesionesRevocadas::corteEnMicrosegundos($this->admin->fresh()))->toBeNull();
});

it('quitar el rol patrullero revoca sus tokens de la app de terreno, y sólo los suyos', function () {
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    $suyo = $patrullero->createToken('telefono-1', ['terreno'])->plainTextToken;
    $patrullero->createToken('telefono-2', ['terreno']);

    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);
    $ajeno = $otro->createToken('telefono-3', ['terreno'])->plainTextToken;

    ($this->guardarRoles)($this->admin, $patrullero, [Roles::OPERADOR]);

    expect($patrullero->tokens()->count())->toBe(0)
        ->and(PersonalAccessToken::findToken($suyo))->toBeNull()
        ->and(PersonalAccessToken::findToken($ajeno))->not->toBeNull()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($patrullero->fresh()))->toBeInt();
});

it('un cambio de roles que no quita patrullero no toca los tokens', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);
    $cuenta->createToken('telefono-1', ['terreno']);

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::SUPERVISOR]);

    expect($cuenta->tokens()->count())->toBe(1);
});

it('le pide a Reverb cerrar los WebSockets de la cuenta', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')->once()->with((string) $cuenta->id)->andReturn((object) []);
    Broadcast::extend('reverb-doble-de-roles', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-de-roles', ['driver' => 'reverb-doble-de-roles']);
    config()->set('broadcasting.default', 'reverb-doble-de-roles');
    Broadcast::forgetDrivers();

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);
});

it('deja la traza con los roles de antes y de después, sin el correo de nadie', function () {
    $cuenta = User::factory()->create(['email' => 'cuenta.editada@seguridad.test']);
    $cuenta->assignRole(Roles::PATRULLERO);
    $cuenta->createToken('telefono-1', ['terreno']);

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::OPERADOR]);

    $traza = Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->sole();

    expect($traza->log_name)->toBe('seguridad')
        ->and($traza->causer_id)->toBe($this->admin->id)
        ->and($traza->subject_id)->toBe($cuenta->id)
        ->and($traza->properties['roles_antes'])->toBe([Roles::PATRULLERO])
        ->and($traza->properties['roles_despues'])->toBe([Roles::OPERADOR])
        ->and($traza->properties['tokens_de_terreno_revocados'])->toBe(1)
        ->and((string) json_encode($traza->properties))->not->toContain('@');
});

it('«Revocar acceso de terreno» con «quitar el rol» también sella el corte de la cuenta', function () {
    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    $this->actingAs($supervisor);

    UserResource::revocarAccesoDeTerreno($patrullero, [
        'motivo' => 'baja del funcionario',
        'revocar_tokens' => false,
        'quitar_rol' => true,
    ]);

    expect($patrullero->fresh()->hasRole(Roles::PATRULLERO))->toBeFalse()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($patrullero->fresh()))->toBeInt();
});

it('«Revocar acceso de terreno» sin quitar el rol no sella nada', function () {
    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    $patrullero->createToken('telefono-1', ['terreno']);

    $this->actingAs($supervisor);

    UserResource::revocarAccesoDeTerreno($patrullero, [
        'motivo' => 'telefono perdido en patrullaje',
        'revocar_tokens' => true,
        'quitar_rol' => false,
    ]);

    expect(CerrarSesionesRevocadas::corteEnMicrosegundos($patrullero->fresh()))->toBeNull();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" roles-y-patrullero 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambioDeRolesCierraLaSesionTest.php'
```

Esperado: fallan los casos que exigen el corte (no hay corte, no hay traza, los tokens siguen, Reverb no recibe la llamada, no hay redirección al ingreso); los que afirman «no cierra nada» ya pasan. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — crear `app/Support/CorteDeAccesoPorCambioDeRoles.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support;

use App\Models\User;
use App\Support\Terreno\HabilidadDeToken;
use Illuminate\Support\Facades\Artisan;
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
 * - le pide a Reverb cerrar sus WebSockets (`CorteDeConexionesEnVivo`);
 * - si perdió el rol patrullero, revoca sus tokens de la app de terreno con el
 *   comando de siempre (`terreno:revocar-tokens`), no con una copia de su lógica.
 *
 * La traza va a `activity('seguridad')` con los NOMBRES de los roles y cuántos
 * tokens se revocaron: nunca un correo, un token ni el nombre de un dispositivo
 * (Ley 21.719).
 */
final class CorteDeAccesoPorCambioDeRoles
{
    public function __construct(private readonly CorteDeConexionesEnVivo $conexionesEnVivo) {}

    /**
     * Compara los roles de antes y de después; si cambiaron, corta el acceso.
     * Devuelve si hubo cambio (y, por lo tanto, corte).
     *
     * @param  array<int, string>  $antes  nombres de rol antes de guardar
     * @param  array<int, string>  $despues  nombres de rol después de guardar
     */
    public function alCambiarRoles(User $cuenta, array $antes, array $despues): bool
    {
        $antes = array_values(array_unique($antes));
        $despues = array_values(array_unique($despues));
        sort($antes);
        sort($despues);

        if ($antes === $despues) {
            return false;
        }

        $this->cortar($cuenta);

        $tokensRevocados = in_array(Roles::PATRULLERO, $antes, true) && ! in_array(Roles::PATRULLERO, $despues, true)
            ? $this->revocarTokensDeTerreno($cuenta)
            : 0;

        activity('seguridad')
            ->causedBy(auth()->user())
            ->performedOn($cuenta)
            ->withProperties([
                'roles_antes' => $antes,
                'roles_despues' => $despues,
                'tokens_de_terreno_revocados' => $tokensRevocados,
            ])
            ->log('Sesiones cerradas por cambio de roles');

        return true;
    }

    /**
     * Sella el corte de sesiones de la cuenta y cierra sus WebSockets.
     *
     * `forceFill`: la columna no es asignable en masa a propósito. El instante
     * sale de `CerrarSesionesRevocadas::microsegundos()`, que es quien después
     * lo compara.
     */
    public function cortar(User $cuenta): void
    {
        $cuenta->forceFill([
            RescateDeCuenta::COLUMNA_DE_CORTE => CerrarSesionesRevocadas::microsegundos(now()),
        ])->save();

        $this->conexionesEnVivo->cortar($cuenta);
    }

    private function revocarTokensDeTerreno(User $cuenta): int
    {
        $vigentes = $this->tokensDeTerreno($cuenta);

        // Sin tokens el comando FALLA a propósito (un alcance acotado que no
        // empareja nada falla). Acá no es un error: no tenía la app abierta.
        if ($vigentes === 0) {
            return 0;
        }

        Artisan::call('terreno:revocar-tokens', [
            '--patrullero' => $cuenta->email,
            '--motivo' => 'rol patrullero retirado en la gestion de usuarios',
            '--por' => 'panel-usuario-'.(auth()->id() ?? 'sin-sesion'),
            '--forzar' => true,
        ]);

        return $vigentes - $this->tokensDeTerreno($cuenta);
    }

    private function tokensDeTerreno(User $cuenta): int
    {
        return $cuenta->tokens()->get()
            ->filter(static fn (PersonalAccessToken $token): bool => HabilidadDeToken::esDeTerreno($token))
            ->count();
    }
}
```

**Paso 4 — `app/Filament/Resources/UserResource/Pages/EditUser.php`, archivo completo:**

```php
<?php

namespace App\Filament\Resources\UserResource\Pages;

use App\Filament\Resources\UserResource;
use App\Models\User;
use App\Support\CorteDeAccesoPorCambioDeRoles;
use Filament\Actions\DeleteAction;
use Filament\Resources\Pages\EditRecord;

class EditUser extends EditRecord
{
    protected static string $resource = UserResource::class;

    /**
     * Los roles que la cuenta tenía justo antes de guardar. Se leen en
     * `beforeSave()` porque Filament sincroniza la relación `roles` DESPUÉS de
     * ese gancho y ANTES de `afterSave()` (`EditRecord::save()`).
     *
     * @var array<int, string>|null
     */
    private ?array $rolesAntesDeGuardar = null;

    protected function getHeaderActions(): array
    {
        return [
            DeleteAction::make(),
        ];
    }

    protected function beforeSave(): void
    {
        $cuenta = $this->getRecord();

        $this->rolesAntesDeGuardar = $cuenta instanceof User
            ? $cuenta->roles()->pluck('name')->all()
            : null;
    }

    /**
     * Si los roles cambiaron, se cierran las sesiones de la cuenta editada
     * (`CorteDeAccesoPorCambioDeRoles`). Si la cuenta es la de quien guarda, la
     * respuesta lo manda al ingreso: su sesión ya quedó antes del corte y
     * `CerrarSesionesRevocadas` la cierra en esa misma petición siguiente.
     */
    protected function afterSave(): void
    {
        $cuenta = $this->getRecord();

        if (! $cuenta instanceof User || $this->rolesAntesDeGuardar === null) {
            return;
        }

        $cambiaron = app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
            $cuenta,
            $this->rolesAntesDeGuardar,
            $cuenta->roles()->pluck('name')->all(),
        );

        if ($cambiaron && $cuenta->is(auth()->user())) {
            $this->redirect(route('ingresar'));
        }
    }
}
```

**Paso 5 — `app/Filament/Resources/UserResource.php`:**

```diff
--- a/app/Filament/Resources/UserResource.php
+++ b/app/Filament/Resources/UserResource.php
@@ -8,6 +8,7 @@
 use App\Filament\Resources\UserResource\Pages\ListUsers;
 use App\Models\User;
 use App\Policies\UserPolicy;
+use App\Support\CorteDeAccesoPorCambioDeRoles;
 use App\Support\GeneradorDeContrasena;
 use App\Support\ObligatorioSinBurbujaNativa;
 use App\Support\Permisos;
@@ -404,6 +430,11 @@
 
         if ($quitarRol) {
             $record->removeRole(Roles::PATRULLERO);
+
+            // Quitar el rol es un cambio de roles: se cierran también sus
+            // sesiones web y sus WebSockets. Los tokens siguen la casilla de
+            // arriba, que es la que esta acción le muestra a quien la usa.
+            app(CorteDeAccesoPorCambioDeRoles::class)->cortar($record);
         }
 
         activity('terreno')
```

**Paso 6 — `app/Models/User.php` (comentario del cast; el código no cambia):**

```diff
--- a/app/Models/User.php
+++ b/app/Models/User.php
@@ -172,8 +182,10 @@
             'two_factor_expires_at' => 'datetime',
             // Corte de sesiones del rescate del segundo factor, en microsegundos
             // desde la época (`CerrarSesionesRevocadas::microsegundos()`): un
-            // entero, sin zona horaria. Lo escribe sólo el rescate del segundo factor
-            // (no es fillable) y lo lee `CerrarSesionesRevocadas`.
+            // entero, sin zona horaria. Lo escriben el rescate del segundo factor,
+            // el cierre de cuentas de demostración y el cambio de roles
+            // (`CorteDeAccesoPorCambioDeRoles`); no es fillable. Lo lee
+            // `CerrarSesionesRevocadas`.
             'sesiones_validas_desde' => 'integer',
         ];
     }
```

**Paso 7 — verde:**

```bash
bash "$S/verificar.sh" roles-y-patrullero 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambioDeRolesCierraLaSesionTest.php'
bash "$S/verificar.sh" roles-y-patrullero 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/EscaladaDePrivilegiosUsuariosTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/Auditoria/HRotarContrasenaRevocaTokensDeTerrenoTest.php tests/Feature/Panel'
bash "$S/verificar.sh" roles-y-patrullero 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php'
```

Esperado: los tres con `exit=0` (12 casos en el archivo nuevo).

**Paso 8 — commit:**

```bash
git add -- tests/Feature/CambioDeRolesCierraLaSesionTest.php app/Support/CorteDeAccesoPorCambioDeRoles.php
git commit --only -- tests/Feature/CambioDeRolesCierraLaSesionTest.php app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource/Pages/EditUser.php app/Filament/Resources/UserResource.php app/Models/User.php -m "fix(usuarios): cambiar los roles de una cuenta cierra sus sesiones"
```

**Aceptación:**

- Tras un cambio de roles, `users.sesiones_validas_desde` de ESA cuenta queda sellado y su sesión anterior se cierra en la siguiente petición (panel y grupo `web`); una sesión que ingresa después sigue valiendo.
- Guardar sin cambiar roles no sella nada ni deja traza.
- Quien se cambia sus propios roles recibe la redirección a `ingresar` y su siguiente petición lo encuentra como invitado.
- Quitar patrullero revoca los tokens de terreno de esa cuenta y de ninguna otra.
- La traza no lleva correos.

## Tarea 3: la pantalla del patrullero en la web (`/app-de-terreno`) y el aterrizaje sin bucle

**Archivos:**

- Nuevo: `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php`
- Nuevo: `app/Http/Controllers/AppDeTerrenoController.php`
- Nuevo: `resources/views/auth/app-de-terreno.blade.php`
- Modificar: `resources/views/auth/layout.blade.php` (sólo reglas CSS nuevas al final del `<style>`)
- Modificar: `app/Models/User.php` (`INICIO_DEL_PATRULLERO` y `homePath()`)
- Modificar: `routes/web.php` (la ruta, un `use` y dos comentarios)
- Modificar: `config/despacho.php` y `.env.example` (`TERRENO_CORREO_SOLICITUD`)
- Modificar (expectativas): `tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php`, `tests/Feature/Consola/AterrizajePorRolTest.php`, `tests/Feature/Consola/InterruptorDeLaConsolaTest.php`, `tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php`
- Modificar (documentación): `CHANGELOG.md`, `CLAUDE.md`

**Contrato:**

- Ruta `GET /app-de-terreno`, nombre `patrullero.app`, DENTRO del grupo `Route::middleware(['auth', 'mfa', 'sin-cache'])` de `routes/web.php` (el de `/dashboard`). Sin sesión → `/login`; sin segundo factor → `mfa.verify`.
- `User::INICIO_DEL_PATRULLERO = '/app-de-terreno'`. `homePath()` mira PRIMERO si la cuenta entra al panel: si no entra y es patrullero → `INICIO_DEL_PATRULLERO`; si no entra y no es patrullero → `/` (como hoy); si entra → la sala o el panel con la regla de siempre. Un patrullero que además entra al panel aterriza en el panel.
- `DestinoTrasIngresar` **no se toca**: el patrullero sigue sin seguir enlaces guardados y va a su `homePath()`.
- `AppDeTerrenoController` muestra la pantalla sólo a la cuenta cuyo `homePath()` es `INICIO_DEL_PATRULLERO`; a cualquier otra la redirige a su `homePath()` (que nunca es esta ruta: no hay bucle).
- La pantalla ofrece, en este orden: cómo abrir la app (texto: no existe enlace profundo); la descarga, SÓLO si hay versión vigente, la descarga pública está abierta y el archivo existe (`ApkDeTerreno::existe()`), con el mismo enlace firmado y temporal de `api.terreno.descarga`; el `mailto:` a `config('despacho.terreno_correo_solicitud')` (si no es un correo válido, un texto en su lugar); y cerrar sesión con un formulario `POST` a `route('salir')` con `@csrf`.
- No se crea ningún endpoint que envíe correos ni un canal nuevo de descarga del APK: con la descarga cerrada a los inscritos, la pantalla no ofrece enlace.
- Datos personales en el HTML: sólo `$usuario->name`. Ni correo, ni rol, ni nada de la persona en el `mailto:`.
- Accesibilidad: un solo `<h1>`; los `<h2>` ordenan las secciones; enlaces-botón y botón de salida de 44 px de alto o más; foco visible (`:focus-visible` con anillo `#f8fafc`); colores sólo de los tokens ya medidos del layout; `prefers-reduced-motion` respetado. Sin JavaScript, sin React, sin Alpine.
- `despacho.terreno_correo_solicitud`: `env('TERRENO_CORREO_SOLICITUD') ?: 'seguridadpublica@municipalidadgraneros.cl'`, documentada en `.env.example` (lo exige `DocumentacionAlDiaTest`).

**Paso 1 — el test, completo (crear `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\ApkDeTerreno;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Route;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * La pantalla del patrullero en la web.
 *
 * Reporte de producción (2026-11-17): un patrullero que iniciaba sesión en la
 * web caía en la portada pública, que no le decía nada y le ofrecía volver a
 * ingresar. Ahora aterriza en `/app-de-terreno`: una página Blade que le dice
 * que su cuenta trabaja desde la app de terreno, le ofrece descargarla si el
 * servidor la publica, un correo para pedirla y el cierre de sesión.
 *
 * La página exige sesión Y segundo factor, y sólo la ve quien aterriza en ella
 * (`User::homePath()`): a los demás los manda a su propio aterrizaje.
 */

/** versionCode de mentira: no choca con ningún APK real de `storage/app/apks`. */
const VERSION_DE_PRUEBA_DE_LA_PANTALLA = '99901';

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('despacho.terreno_version_vigente', 0);
    config()->set('despacho.terreno_descarga_solo_inscritos', false);

    $this->patrullero = User::factory()->create(['name' => 'Rosa Patrullera', 'email' => 'rosa.patrullera@seguridad.test']);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    // Sesión con la contraseña Y el segundo factor superados.
    $this->conSegundoFactor = fn (User $usuario) => $this->actingAs($usuario)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);
});

afterEach(function () {
    File::delete(ApkDeTerreno::ruta(VERSION_DE_PRUEBA_DE_LA_PANTALLA));
});

it('sin sesión, manda al ingreso', function () {
    $this->get('/app-de-terreno')->assertRedirect('/login');
});

it('con la contraseña pero sin el segundo factor, pide el segundo factor', function () {
    $this->actingAs($this->patrullero)
        ->get('/app-de-terreno')
        ->assertRedirect(route('mfa.verify'));
});

it('la ruta lleva sesión, segundo factor y no se guarda en caché', function () {
    $ruta = Route::getRoutes()->getByName('patrullero.app');

    expect($ruta)->not->toBeNull()
        ->and($ruta->uri())->toBe('app-de-terreno')
        ->and($ruta->methods())->toContain('GET')
        ->and($ruta->gatherMiddleware())->toContain('web', 'auth', 'mfa', 'sin-cache')
        ->and(app('router')->getMiddleware()['mfa'])->toBe(ExigirSegundoFactor::class);
});

it('el patrullero con el segundo factor superado ve su pantalla', function () {
    $respuesta = ($this->conSegundoFactor)($this->patrullero)->get('/app-de-terreno');

    $respuesta->assertOk()
        ->assertSee('Tu cuenta trabaja desde la app de terreno')
        ->assertSee('Rosa Patrullera')
        ->assertSee('Terreno Graneros');

    expect(substr_count((string) $respuesta->getContent(), '<h1'))->toBe(1)
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('no muestra más dato personal que el nombre', function () {
    ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->assertDontSee('rosa.patrullera@seguridad.test')
        ->assertDontSee('rosa.patrullera');
});

it('el cierre de sesión es un formulario POST con su testigo CSRF', function () {
    $html = (string) ($this->conSegundoFactor)($this->patrullero)->get('/app-de-terreno')->assertOk()->getContent();

    expect($html)->toMatch('#<form[^>]+method="POST"[^>]+action="'.preg_quote(route('salir'), '#').'"#')
        ->and($html)->toContain('name="_token"')
        ->and($html)->toContain('Cerrar sesión')
        ->and($html)->not->toMatch('#<a[^>]+href="[^"]*/logout#');

    ($this->conSegundoFactor)($this->patrullero)->post(route('salir'))->assertRedirect('/login');
    $this->assertGuest('web');
});

it('ofrece pedir la app por correo, a la dirección de la configuración y sin datos de la persona', function () {
    config()->set('despacho.terreno_correo_solicitud', 'central.de.prueba@seguridad.test');

    $html = (string) ($this->conSegundoFactor)($this->patrullero)->get('/app-de-terreno')->assertOk()->getContent();

    expect($html)->toContain('href="mailto:central.de.prueba@seguridad.test?subject=')
        ->and($html)->toContain('Solicitar la app de terreno')
        ->and($html)->not->toContain('Rosa%20Patrullera')
        ->and($html)->not->toContain('rosa.patrullera');
});

it('la dirección por omisión para pedir la app está en la configuración', function () {
    expect(config('despacho.terreno_correo_solicitud'))->toBe('seguridadpublica@municipalidadgraneros.cl');
});

it('si la dirección configurada no es un correo, no arma un enlace roto', function () {
    config()->set('despacho.terreno_correo_solicitud', 'esto no es un correo');

    ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->assertDontSee('mailto:', escape: false)
        ->assertSee('Pídela a tu jefatura');
});

it('con la descarga pública abierta y el archivo en el servidor, ofrece descargarla con un enlace firmado', function () {
    config()->set('despacho.terreno_version_vigente', (int) VERSION_DE_PRUEBA_DE_LA_PANTALLA);
    config()->set('despacho.terreno_version_nombre', '9.9.1');
    File::ensureDirectoryExists(dirname(ApkDeTerreno::ruta(VERSION_DE_PRUEBA_DE_LA_PANTALLA)));
    File::put(ApkDeTerreno::ruta(VERSION_DE_PRUEBA_DE_LA_PANTALLA), 'apk de prueba');

    $html = (string) ($this->conSegundoFactor)($this->patrullero)->get('/app-de-terreno')->assertOk()->getContent();

    expect($html)->toContain('/api/terreno/descarga/'.VERSION_DE_PRUEBA_DE_LA_PANTALLA)
        ->and($html)->toContain('signature=')
        ->and($html)->toContain('expires=')
        ->and($html)->toContain('Descargar la app para Android')
        ->and($html)->toContain('9.9.1');

    // El enlace que se ofrece sirve de verdad.
    preg_match('#href="([^"]*/api/terreno/descarga/[^"]+)"#', $html, $enlace);
    $this->get(html_entity_decode($enlace[1]))->assertOk();
});

it('con la descarga cerrada a los inscritos, no ofrece ningún enlace de descarga', function () {
    config()->set('despacho.terreno_version_vigente', (int) VERSION_DE_PRUEBA_DE_LA_PANTALLA);
    config()->set('despacho.terreno_descarga_solo_inscritos', true);
    File::ensureDirectoryExists(dirname(ApkDeTerreno::ruta(VERSION_DE_PRUEBA_DE_LA_PANTALLA)));
    File::put(ApkDeTerreno::ruta(VERSION_DE_PRUEBA_DE_LA_PANTALLA), 'apk de prueba');

    ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->assertDontSee('/api/terreno/descarga/', escape: false)
        ->assertSee('teléfonos municipales');
});

it('sin versión publicada o sin el archivo, tampoco ofrece descargarla', function (int $vigente) {
    config()->set('despacho.terreno_version_vigente', $vigente);

    ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->assertDontSee('/api/terreno/descarga/', escape: false);
})->with([
    'sin versión' => [0],
    'versión sin archivo' => [(int) VERSION_DE_PRUEBA_DE_LA_PANTALLA],
]);

it('quien no aterriza en la pantalla es enviado a su propio aterrizaje', function (string $rol, string $destino) {
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    ($this->conSegundoFactor)($usuario)->get('/app-de-terreno')->assertRedirect($destino);
})->with([
    'operador' => [Roles::OPERADOR, '/consola/sala'],
    'supervisor' => [Roles::SUPERVISOR, '/consola/sala'],
    'jefatura' => [Roles::JEFATURA, '/admin'],
    'administrador' => [Roles::ADMINISTRADOR, '/admin'],
]);

it('una cuenta sin ningún rol tampoco ve la pantalla', function () {
    $usuario = User::factory()->create();

    ($this->conSegundoFactor)($usuario)->get('/app-de-terreno')->assertRedirect('/');
});

it('el patrullero aterriza en su pantalla', function () {
    expect(User::INICIO_DEL_PATRULLERO)->toBe('/app-de-terreno')
        ->and($this->patrullero->homePath())->toBe('/app-de-terreno');

    $this->post('/login', ['email' => $this->patrullero->email, 'password' => 'password'])
        ->assertRedirect('/app-de-terreno');

    $this->get('/dashboard')->assertRedirect(route('mfa.verify'));
});

/*
 * Defensa: hoy el formulario ya no deja combinar patrullero con otro rol
 * (PatrulleroEsRolExcluyenteTest), pero el dato puede aparecer por otro camino
 * (una consulta a mano, un sembrador). Si la cuenta puede entrar al panel, gana
 * el panel: nunca más un aterrizaje que la deje dando vueltas.
 */
it('si un patrullero además puede entrar al panel, gana el panel', function (string $otro, string $destino) {
    $this->patrullero->assignRole($otro);
    $cuenta = $this->patrullero->fresh();

    expect($cuenta->homePath())->toBe($destino);

    ($this->conSegundoFactor)($cuenta)->get('/app-de-terreno')->assertRedirect($destino);
    ($this->conSegundoFactor)($cuenta)->get('/dashboard')->assertRedirect($destino);
})->with([
    'administrador' => [Roles::ADMINISTRADOR, '/admin'],
    'operador' => [Roles::OPERADOR, '/consola/sala'],
    'supervisor' => [Roles::SUPERVISOR, '/consola/sala'],
    'jefatura' => [Roles::JEFATURA, '/admin'],
]);

it('la portada sigue siendo pública y no depende de la sesión', function () {
    $this->get('/')->assertOk();
    ($this->conSegundoFactor)($this->patrullero)->get('/')->assertOk();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" roles-y-patrullero 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PantallaDelPatrulleroEnLaWebTest.php'
```

Esperado: falla todo el archivo (la ruta no existe: 404, y `User::INICIO_DEL_PATRULLERO` no está definida). `verificar.sh` sale 0.

**Paso 3 — `app/Models/User.php`:**

```diff
--- a/app/Models/User.php
+++ b/app/Models/User.php
@@ -101,6 +101,12 @@
     }
 
     /**
+     * La pantalla web del patrullero (ruta `patrullero.app`, routes/web.php):
+     * le dice que su cuenta trabaja desde la app de terreno.
+     */
+    public const INICIO_DEL_PATRULLERO = '/app-de-terreno';
+
+    /**
      * Dónde aterriza cada rol al entrar (spec §7). No depende del interruptor
      * `consola-react`: ese sólo decide si Despacho, Mapa y Resumen de Filament
      * siguen abiertos.
@@ -110,23 +116,27 @@
      * en la pantalla de Roles, y un destino que el permiso ya no abre sería un
      * 403 justo después de autenticarse bien.
      *
-     * - Patrullero: la portada; opera desde la app instalada.
-     * - Sin acceso al panel (`access_panel_admin`, la puerta de `/admin` y de
-     *   `/consola`): la portada también, por la misma razón.
+     * Primero se mira si la cuenta entra al panel (`access_panel_admin`, la
+     * puerta de `/admin` y de `/consola`), y recién después el rol patrullero:
+     * si un patrullero además puede entrar al panel, GANA EL PANEL. El
+     * formulario de usuarios ya no deja combinar patrullero con otro rol
+     * (`Roles::combinacionPermitida()`), pero si el dato apareciera por otro
+     * camino, mirar antes el rol patrullero dejaba a un administrador dando
+     * vueltas entre la portada y el ingreso (producción, 2026-11-17).
+     *
+     * - Sin acceso al panel y patrullero: su pantalla (`INICIO_DEL_PATRULLERO`);
+     *   opera desde la app instalada.
+     * - Sin acceso al panel y sin ser patrullero: la portada.
      * - Operador y supervisor: la sala, si además pueden ver incidentes
      *   (`view_any_incidente`, lo que exige `SalaController`). Si no, el panel.
      * - Jefatura y administrador: el panel; su trabajo es administrativo.
      */
     public function homePath(): string
     {
-        if ($this->hasRole(Roles::PATRULLERO)) {
-            return '/';
-        }
-
         $entraAlPanel = $this->hasRole(Roles::ADMINISTRADOR) || $this->can('access_panel_admin');
 
         if (! $entraAlPanel) {
-            return '/';
+            return $this->hasRole(Roles::PATRULLERO) ? self::INICIO_DEL_PATRULLERO : '/';
         }
 
         if ($this->hasAnyRole([Roles::OPERADOR, Roles::SUPERVISOR]) && $this->can('view_any_incidente')) {
```

**Paso 4 — `config/despacho.php` y `.env.example`:**

```diff
--- a/config/despacho.php
+++ b/config/despacho.php
@@ -210,6 +210,16 @@
     'terreno_version_por_minuto' => (int) env('TERRENO_VERSION_POR_MINUTO', 120),
 
     /*
+     * A qué casilla escribe un patrullero que no tiene la app de terreno. Es
+     * el `mailto:` de la pantalla web del patrullero (`/app-de-terreno`,
+     * AppDeTerrenoController): el sistema NO envía ese correo, lo abre el
+     * programa de correo de la persona. `?:` y no un segundo argumento de
+     * env(): con la variable declarada en blanco vale la dirección por omisión.
+     * Si el valor no es un correo, la pantalla no arma el enlace.
+     */
+    'terreno_correo_solicitud' => env('TERRENO_CORREO_SOLICITUD') ?: 'seguridadpublica@municipalidadgraneros.cl',
+
+    /*
     |--------------------------------------------------------------------------
     | Enlace de ubicación del afectado
     |--------------------------------------------------------------------------
```

```diff
--- a/.env.example
+++ b/.env.example
@@ -292,6 +292,11 @@
 # Consultas por minuto y por IP al endpoint de versión. Holgado a propósito:
 # media comuna sale por el mismo CGNAT y la app pregunta cada seis horas.
 # TERRENO_VERSION_POR_MINUTO=120
+#
+# Casilla a la que escribe un patrullero que no tiene la app (enlace «Solicitar la app
+# de terreno» de /app-de-terreno). El sistema no envía ese correo: abre el programa de
+# correo de la persona. Por omisión: seguridadpublica@municipalidadgraneros.cl.
+# TERRENO_CORREO_SOLICITUD=seguridadpublica@municipalidadgraneros.cl
 
 # Caja delimitadora de la comuna. Toda coordenada de fuera se rechaza: descarta
 # bromas y ubicaciones mandadas por error desde otra comuna. Se toca solo si
```

**Paso 5 — crear `app/Http/Controllers/AppDeTerrenoController.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Http\Controllers\Api\VersionTerrenoController;
use App\Models\User;
use App\Support\Terreno\ApkDeTerreno;
use Illuminate\Contracts\View\View;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\URL;

/**
 * La pantalla web del patrullero (`/app-de-terreno`).
 *
 * El patrullero no tiene pantallas de trabajo en la web: opera desde la app de
 * terreno (APK). Antes, al iniciar sesión caía en la portada pública, que no le
 * decía nada y le ofrecía volver a ingresar. Acá se le dice dónde trabaja y se
 * le ofrece lo que EXISTE de verdad:
 *
 * - bajar la app, sólo si el servidor la publica para cualquiera (fase 1 del
 *   APK): el MISMO enlace firmado y temporal que entrega
 *   `GET /api/terreno/version`. Con la descarga cerrada a los inscritos
 *   (fase 2) no hay enlace: esta pantalla no abre un canal de distribución
 *   nuevo, la app llega por el catálogo de los teléfonos municipales;
 * - pedirla por correo: un `mailto:` a `despacho.terreno_correo_solicitud`. El
 *   sistema no envía nada (no hay endpoint que mande correos sin tope);
 * - cerrar la sesión.
 *
 * La ruta ya exige sesión y segundo factor (`auth` + `mfa`, routes/web.php).
 * Acá se decide QUIÉN la ve: sólo la cuenta que aterriza en ella
 * (`User::homePath()`). A las demás se las manda a su propio aterrizaje, que
 * nunca es esta ruta: no hay bucle.
 *
 * Datos personales: sólo el nombre de quien entró. Ni el correo ni el rol
 * viajan al HTML, y el `mailto:` no lleva nada de la persona (Ley 21.719).
 */
final class AppDeTerrenoController extends Controller
{
    public function __invoke(Request $request): View|RedirectResponse
    {
        $usuario = $request->user();

        abort_unless($usuario instanceof User, 403);

        if ($usuario->homePath() !== User::INICIO_DEL_PATRULLERO) {
            return redirect($usuario->homePath());
        }

        return view('auth.app-de-terreno', [
            'nombre' => $usuario->name,
            'descarga' => $this->enlaceDeDescarga(),
            'versionNombre' => (string) config('despacho.terreno_version_nombre', ''),
            'minutosDelEnlace' => $this->minutosDelEnlace(),
            'correoDeSolicitud' => $this->correoDeSolicitud(),
        ]);
    }

    /**
     * El enlace firmado de descarga, o null si hoy no se puede ofrecer: sin
     * versión vigente, con la descarga cerrada a los inscritos, o sin el
     * archivo en el servidor (un enlace a un 404 es peor que no ofrecerlo).
     */
    private function enlaceDeDescarga(): ?string
    {
        $vigente = (int) config('despacho.terreno_version_vigente', 0);

        if ($vigente <= 0
            || (bool) config('despacho.terreno_descarga_solo_inscritos', false)
            || ! ApkDeTerreno::existe((string) $vigente)) {
            return null;
        }

        return URL::temporarySignedRoute(
            'api.terreno.descarga',
            now()->addMinutes($this->minutosDelEnlace()),
            ['version_code' => $vigente],
        );
    }

    private function minutosDelEnlace(): int
    {
        $minutos = (int) config('despacho.terreno_version_minutos_expiracion', VersionTerrenoController::EXPIRACION_POR_DEFECTO_MINUTOS);

        return $minutos > 0 ? $minutos : VersionTerrenoController::EXPIRACION_POR_DEFECTO_MINUTOS;
    }

    /** La casilla para pedir la app, o null si lo configurado no es un correo. */
    private function correoDeSolicitud(): ?string
    {
        $correo = config('despacho.terreno_correo_solicitud');

        return is_string($correo) && filter_var($correo, FILTER_VALIDATE_EMAIL) !== false ? $correo : null;
    }
}
```

**Paso 6 — `routes/web.php`:**

```diff
--- a/routes/web.php
+++ b/routes/web.php
@@ -1,5 +1,6 @@
 <?php
 
+use App\Http\Controllers\AppDeTerrenoController;
 use App\Http\Controllers\AudioPrivadoController;
 use App\Http\Controllers\CallesPublicasController;
 use App\Http\Controllers\ConsultaDeFolioController;
@@ -251,8 +252,8 @@
 //
 Route::middleware(['auth', 'mfa', 'sin-cache'])->group(function () {
     // `/dashboard` era la portada genérica del scaffold y no tenía nada que ver
-    // con el sistema: cada rol entra a su superficie -el panel, o la portada en el
-    // caso del patrullero, que opera desde la app instalada-, así que redirige ahí en vez de mostrar una pantalla intermedia
+    // con el sistema: cada rol entra a su superficie -el panel, la sala, o la
+    // pantalla del patrullero, que opera desde la app instalada-, así que redirige ahí en vez de mostrar una pantalla intermedia
     // que nadie usa. Se conserva la ruta porque el scaffold la deja como destino
     // por defecto en varios puntos.
     Route::get('/dashboard', fn () => redirect(auth()->user()?->homePath() ?? '/'))
@@ -261,6 +262,13 @@
     Route::get('/dashboard/perfil', function () {
         return view('profile');
     })->name('profile');
+
+    // La pantalla del patrullero: su cuenta trabaja desde la app de terreno y
+    // acá se le dice cómo abrirla, bajarla o pedirla. Va en este grupo a
+    // propósito: sesión, segundo factor y sin caché. A quien no aterriza acá
+    // (`User::homePath()`), el controlador lo manda a su propio aterrizaje.
+    Route::get(User::INICIO_DEL_PATRULLERO, AppDeTerrenoController::class)
+        ->name('patrullero.app');
 });
 
 /*
@@ -304,9 +312,11 @@
 | Terreno
 |--------------------------------------------------------------------------
 |
-| El patrullero no tiene superficie web: opera desde la app instalada (APK,
-| resources/app-terreno/), que habla con /api/patrullero/* por Bearer. La PWA
-| (/terreno y /offline) se retiró en la Fase 3; ver CLAUDE.md.
+| El patrullero no tiene superficie de TRABAJO en la web: opera desde la app
+| instalada (APK, resources/app-terreno/), que habla con /api/patrullero/* por
+| Bearer. La PWA (/terreno y /offline) se retiró en la Fase 3; ver CLAUDE.md.
+| Lo único suyo acá es /app-de-terreno (arriba, en el grupo auth + mfa): la
+| pantalla que le dice eso mismo cuando inicia sesión en la web.
 */
 
 /*
```

**Paso 7 — crear `resources/views/auth/app-de-terreno.blade.php`:**

```blade
@extends('auth.layout')

@section('title', 'App de terreno')

@section('content')
    {{-- La pantalla del patrullero en la web (AppDeTerrenoController). Blade
         puro, sin JavaScript: el mismo layout del ingreso y del segundo factor,
         que es de donde viene la persona. Un solo h1; los h2 ordenan las tres
         cosas que puede hacer acá. El único dato personal es el nombre. --}}
    <h1 class="titulo">Tu cuenta trabaja desde la app de terreno</h1>

    <p class="texto">
        Hola, {{ $nombre }}. Las cuentas de patrullero no tienen pantallas en este sitio:
        tu turno, tus incidentes y el botón de pánico están en la app
        «Terreno Graneros» de tu teléfono.
    </p>

    <h2 class="subtitulo">Si ya la tienes instalada</h2>
    <p class="texto">
        Ábrela desde el ícono «Terreno Graneros» de tu teléfono e ingresa con este
        mismo correo y contraseña.
    </p>

    <h2 class="subtitulo">Si no la tienes</h2>
    @if ($descarga !== null)
        <p class="texto">Puedes instalarla ahora en un teléfono Android.</p>
        <a class="btn-enlace" href="{{ $descarga }}" rel="noopener">
            Descargar la app para Android{{ $versionNombre !== '' ? ' (versión '.$versionNombre.')' : '' }}
        </a>
        <p class="texto suave">
            El enlace vale {{ $minutosDelEnlace }} minutos. Si venció, vuelve a cargar esta página.
        </p>
    @else
        <p class="texto">
            La app se instala en los teléfonos municipales desde el catálogo de
            aplicaciones de la Municipalidad. Si tu teléfono no la tiene, pídela.
        </p>
    @endif

    @if ($correoDeSolicitud !== null)
        <a class="btn-enlace borde"
           href="mailto:{{ $correoDeSolicitud }}?subject={{ rawurlencode('Solicitud de la app de terreno') }}">
            Solicitar la app de terreno
        </a>
        <p class="texto suave">
            Se abre tu correo con un mensaje para {{ $correoDeSolicitud }}.
        </p>
    @else
        <p class="texto">Pídela a tu jefatura o a la central de Seguridad Pública.</p>
    @endif

    {{-- Cerrar sesión cambia estado: formulario POST con su testigo CSRF, nunca
         un enlace. --}}
    <form class="cierre" method="POST" action="{{ route('salir') }}">
        @csrf
        <button type="submit" class="btn-secundario">Cerrar sesión</button>
    </form>
@endsection
```

**Paso 8 — `resources/views/auth/layout.blade.php`** (sólo se agregan reglas al final del `<style>`; ninguna regla existente cambia: las miden `EstiloDeVerificarMfaTest`, `PistaDelIngresoTest`, `CinturonInstitucionalTest` y `tests/js/contraste-de-los-accesos.test.js`):

```diff
--- a/resources/views/auth/layout.blade.php
+++ b/resources/views/auth/layout.blade.php
@@ -94,6 +94,25 @@
          Crece el área que responde al toque, no el texto. */
       .links a{display:inline-flex;align-items:center;justify-content:center;min-height:24px;color:var(--brand-color);font-size:12.5px;text-decoration:none;font-weight:600}
       .links a:hover{text-decoration:underline}
+      /* La pantalla del patrullero (`auth.app-de-terreno`). Es de terreno: todo
+         lo que se toca mide 44 px de alto o más (WCAG 2.5.8 pide 24; acá se usa
+         con el pulgar y en la calle). Los colores son los tokens ya medidos de
+         esta hoja: texto #f8fafc y #b4c6ca sobre la tarjeta, y el botón celeste
+         con texto #0f172a (9,7:1). */
+      .titulo{text-align:center;font-size:18px;font-weight:700;line-height:1.3;color:var(--texto);margin:14px 0 12px;text-wrap:balance}
+      .subtitulo{font-size:13px;font-weight:700;color:var(--texto);margin:18px 0 6px}
+      .texto{font-size:14px;line-height:1.5;color:var(--texto);margin-bottom:12px}
+      .texto.suave{font-size:12.5px;color:var(--gris);margin-top:8px}
+      .btn-enlace{display:flex;align-items:center;justify-content:center;width:100%;min-height:44px;padding:12px;
+        border-radius:9px;background:var(--brand-color);color:#0f172a;font-size:14px;font-weight:700;
+        text-align:center;text-decoration:none;transition:background .15s}
+      .btn-enlace:hover{background:var(--brand-hover)}
+      .btn-enlace:focus-visible{outline:2px solid #f8fafc;outline-offset:2px}
+      .btn-enlace.borde{background:transparent;color:var(--texto);border:1.5px solid var(--borde-control)}
+      .btn-enlace.borde:hover{background:transparent;border-color:#f8fafc}
+      .cierre{margin-top:22px;padding-top:16px;border-top:1px solid var(--borde)}
+      .cierre .btn-secundario{margin-top:0;font-size:14px;color:var(--texto)}
+      @media (prefers-reduced-motion:reduce){.btn-enlace{transition:none}}
     </style>
 </head>
 <body>
```

**Paso 9 — actualizar las expectativas de los tests que afirmaban «el patrullero aterriza en `/`».** Son cambios de expectativa por el requisito nuevo, no arreglos para que algo pase. El único que cambia de sentido es el último de `AterrizajePorRolTest`: un patrullero con el permiso del panel ahora aterriza en `/admin` (gana el panel) y sigue sin seguir el enlace guardado.

```diff
--- a/tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php
+++ b/tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php
@@ -19,14 +19,15 @@
 
 /*
  * El patrullero NO entra al panel y desde la Fase 3 tampoco tiene pantalla web:
- * opera desde la app instalada. Tras autenticarse en la web aterriza en la
- * portada pública, no en una ruta que ya no existe (404) ni en /admin (403).
+ * opera desde la app instalada. Tras autenticarse en la web aterriza en su
+ * pantalla (`/app-de-terreno`, PantallaDelPatrulleroEnLaWebTest), no en una
+ * ruta que ya no existe (404), ni en /admin (403), ni en la portada pública.
  */
-it('el patrullero aterriza en la portada al iniciar sesión', function () {
-    expect($this->patrullero->homePath())->toBe('/');
+it('el patrullero aterriza en su pantalla al iniciar sesión', function () {
+    expect($this->patrullero->homePath())->toBe('/app-de-terreno');
 
     $this->post('/login', ['email' => $this->patrullero->email, 'password' => 'password'])
-        ->assertRedirect('/');
+        ->assertRedirect('/app-de-terreno');
 });
 
 it('los demás roles siguen aterrizando en el panel o en la sala', function () {
@@ -46,7 +47,7 @@
     $this->get('/admin/mapa');
 
     $this->post('/login', ['email' => $this->patrullero->email, 'password' => 'password'])
-        ->assertRedirect('/');
+        ->assertRedirect('/app-de-terreno');
 });
 
 it('los demás roles sí conservan su destino previo', function () {
```

```diff
--- a/tests/Feature/Consola/AterrizajePorRolTest.php
+++ b/tests/Feature/Consola/AterrizajePorRolTest.php
@@ -17,7 +17,7 @@
 
 /*
  * Dónde aterriza cada rol al entrar (spec §7), SIEMPRE, con el interruptor
- * `consola-react` apagado o encendido: patrullero en la portada, operador y
+ * `consola-react` apagado o encendido: patrullero en su pantalla, operador y
  * supervisor en la sala, jefatura y administrador en el panel. El interruptor
  * sigue gobernando lo otro -el 403 de Despacho, Mapa y Resumen de Filament-,
  * que vigila InterruptorDeLaConsolaTest.
@@ -66,14 +66,14 @@
     expect(usuarioConRol($rol)->homePath())->toBe($destino);
 })->with('aterrizajes')->with('interruptor');
 
-it('el patrullero aterriza en la portada con el interruptor como esté', function (bool $encendido) {
+it('el patrullero aterriza en su pantalla con el interruptor como esté', function (bool $encendido) {
     $encendido ? Feature::activate('consola-react') : Feature::deactivate('consola-react');
     $patrullero = usuarioConRol(Roles::PATRULLERO);
 
-    expect($patrullero->homePath())->toBe('/');
+    expect($patrullero->homePath())->toBe('/app-de-terreno');
 
     $this->post('/login', ['email' => $patrullero->email, 'password' => 'password'])
-        ->assertRedirect('/');
+        ->assertRedirect('/app-de-terreno');
 })->with('interruptor');
 
 it('por /login, la contraseña y el segundo factor terminan en el destino del rol', function (string $rol, string $destino, bool $encendido) {
@@ -135,7 +135,7 @@
 
     $this->withSession(['url.intended' => url('/consola/sala')])
         ->post('/login', ['email' => $patrullero->email, 'password' => 'password'])
-        ->assertRedirect('/');
+        ->assertRedirect('/app-de-terreno');
 });
 
 it('un supervisor sin permiso para ver incidentes no aterriza en la sala', function () {
@@ -235,11 +235,18 @@
         ->and(session(MarcaDeVerificacion::CLAVE))->toBe((string) $operador->id);
 });
 
-it('el patrullero nunca sigue un enlace del panel, aunque tenga el permiso del panel', function () {
+/*
+ * Un patrullero que ADEMÁS puede entrar al panel es un dato que el formulario
+ * de usuarios ya no deja crear (PatrulleroEsRolExcluyenteTest). Si aparece por
+ * otro camino, gana el panel (`User::homePath()`): mandarlo a la pantalla del
+ * patrullero o a la portada lo dejaba dando vueltas. Sigue sin seguir el enlace
+ * guardado: aterriza en la entrada del panel, no en un enlace profundo.
+ */
+it('un patrullero con el permiso del panel aterriza en el panel y no sigue el enlace guardado', function () {
     $patrullero = usuarioConRol(Roles::PATRULLERO);
     $patrullero->givePermissionTo('access_panel_admin');
 
     $this->withSession(['url.intended' => url('/admin/incidentes')])
         ->post('/login', ['email' => $patrullero->email, 'password' => 'password'])
-        ->assertRedirect('/');
+        ->assertRedirect('/admin');
 });
```

```diff
--- a/tests/Feature/Consola/InterruptorDeLaConsolaTest.php
+++ b/tests/Feature/Consola/InterruptorDeLaConsolaTest.php
@@ -45,7 +45,7 @@
 it('el patrullero nunca cambia de aterrizaje', function () {
     Feature::activate('consola-react');
 
-    expect(usuarioConRol(Roles::PATRULLERO)->homePath())->toBe('/');
+    expect(usuarioConRol(Roles::PATRULLERO)->homePath())->toBe('/app-de-terreno');
 });
 
 it('apagado, el supervisor abre el tablero y el mapa de Filament', function () {
```

```diff
--- a/tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php
+++ b/tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php
@@ -51,8 +51,8 @@
     'jefatura' => [Roles::JEFATURA, '/admin'],
     // El caso que motiva todo esto: el patrullero no tiene
     // `access_panel_admin`, y mandarlo a /admin le daba un 403 en la cara justo
-    // después de autenticarse bien. Desde la Fase 3 aterriza en la portada: opera desde la app instalada.
-    'patrullero' => [Roles::PATRULLERO, '/'],
+    // después de autenticarse bien. Aterriza en su pantalla, que le dice que opera desde la app instalada.
+    'patrullero' => [Roles::PATRULLERO, '/app-de-terreno'],
 ]);
 
 it('el destino sale de homePath() y no de una cadena escrita en la ruta', function () {
@@ -65,7 +65,7 @@
     // Si alguien vuelve a escribir «/admin» a mano en el ingreso, esto no lo
     // ve; lo que sí ve es que el ingreso y homePath() digan lo mismo, que es la
     // duplicación que se retiró.
-    expect($patrullero->homePath())->toBe('/')
+    expect($patrullero->homePath())->toBe('/app-de-terreno')
         ->and($operador->homePath())->toBe('/admin');
 });
 
@@ -77,7 +77,7 @@
         ->post('/login', [
             'email' => $usuario->email,
             'password' => 'Contrasena-De-Prueba-1',
-        ])->assertRedirect('/');
+        ])->assertRedirect('/app-de-terreno');
 });
 
 it('la portada ya no redirige a nadie, ni con sesión abierta', function () {
```

**Paso 10 — documentación: `CHANGELOG.md` y `CLAUDE.md`:**

```diff
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -5,8 +5,16 @@
 
 ## [Sin publicar]
 
+### Agregado
+
+- **El patrullero que inicia sesión en la web ve una pantalla propia (`/app-de-terreno`)** en vez de la portada pública, que no le decía nada y le ofrecía volver a ingresar. La pantalla le dice que su cuenta trabaja desde la app «Terreno Graneros», le ofrece descargarla (sólo mientras la descarga pública del APK esté abierta: con `TERRENO_DESCARGA_SOLO_INSCRITOS` activo no hay enlace y se le indica el catálogo de los teléfonos municipales), un enlace de correo para pedirla y el cierre de sesión. Exige sesión y segundo factor. **Al desplegar:** revisar `TERRENO_CORREO_SOLICITUD` (por omisión `seguridadpublica@municipalidadgraneros.cl`): es la casilla a la que escribe quien no tiene la app; el sistema no envía ese correo. Candado: `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php`.
+
 ### Cambiado
 
+- **Cambiar los roles de una cuenta cierra sus sesiones.** Al guardar un cambio de roles en Usuarios, la cuenta editada queda con su corte de sesiones sellado (el mismo mecanismo del rescate del segundo factor, sin rotar la contraseña), se cierran sus conexiones en vivo y, si perdió el rol Patrullero, se revocan sus sesiones de la app de terreno. Quien se cambia sus propios roles sale al ingreso. Cambiar los PERMISOS de un rol en la pantalla de Roles no cierra sesiones. Candado: `tests/Feature/CambioDeRolesCierraLaSesionTest.php`.
+
+- **El rol Patrullero ya no se combina con ningún otro.** El formulario de Usuarios lo rechaza al guardar (y lo avisa en el selector): una cuenta con Patrullero y otro rol quedaba dando vueltas entre la portada y el ingreso. Si el dato existiera por otro camino, al entrar gana el panel. Candado: `tests/Feature/PatrulleroEsRolExcluyenteTest.php`.
+
 - **El segundo factor es el de `laravel-muni-mfa`.** La pantalla de verificación, el rescate (`panel:codigo-de-rescate`) y el corte de sesiones pasan al paquete compartido: se ve y se comporta igual que en los demás sistemas municipales. Por ahora el método sigue siendo el código por correo; passkey, aplicación autenticadora y códigos de recuperación llegan en la entrega siguiente. **Al desplegar:** las sesiones abiertas piden el código una vez (cambia el formato de la marca de sesión: ahora guarda el id de la cuenta, como texto). `COMPOSER_GH_TOKEN` debe poder leer `muni-graneros/laravel-muni-mfa`, que es **privado**: el token del job no alcanza para bajarlo, así que el secreto tiene que estar vigente y con lectura sobre ese repositorio. La bitácora de la consola deja fuera el canal `mfa` de la auditoría (que ahora es propio, `config/muni-mfa.php`): cada ingreso deja `mfa.verificado` o `mfa.fallido` y un cambio de turno tapaba la operación con decenas de filas; los eventos siguen en `activity_log` para quien audite el acceso. Requiere `laravel-muni-mfa` **1.25.2 o posterior**: con 1.25.1, la app de terreno de una cuenta rescatada (`panel:codigo-de-rescate`) recibía un error 500 al autorizar su canal en vivo, porque el corte de sesiones se aplicaba también a la petición por token; el corte sigue cerrando las sesiones de navegador anteriores al rescate. Los topes del código siguen **fijos** (30 códigos por cuenta al día, 5 fallos por código): no se ajustan desde el `.env`, y `MFA_TOPE_DIARIO` y `MFA_FALLOS_POR_CODIGO` no tienen efecto en este sistema. El código de rescate sigue venciendo a los **5 minutos**. Candados: `tests/Feature/MfaDelPaqueteTest.php`, `tests/Feature/ConfiguracionDelSegundoFactorTest.php`, `tests/Feature/PantallaDelSegundoFactorConLaPoliticaDelPanelTest.php`, `tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php`.
 
 - **La rama conserva la integración de `develop` realizada en `7276d66f`**, con `develop` como segundo padre (`b87d440d`). El endurecimiento de la recuperación de contraseña, originado en `497db9d8`, incluye tope por cuenta con llave canónica HMAC, respuesta neutra, correo en cola y cifrado, y saneamiento del transporte; sus contratos permanecen cubiertos por sus candados de Pest. La suite de pruebas de esta rama se aísla en `sistema_test`, el esquema que fijan `phpunit.xml` y `Makefile`; este cierre no modifica ese contrato.
```

```diff
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -435,7 +435,8 @@
   en camino» (61a7fcd, aef4892, 304579c).
 - Interruptor `consola-react` (nace apagado): gobierna **sólo** el 403 (y la salida del menú) de
   Despacho/Mapa/Resumen en Filament; la sala existe con el interruptor apagado. El aterrizaje por rol
-  **no** depende de él (decisión de César, 2026-09-24): `User::homePath()` manda patrullero → `/`,
+  **no** depende de él (decisión de César, 2026-09-24): `User::homePath()` manda patrullero → `/app-de-terreno`
+  (su pantalla Blade; si además puede entrar al panel, gana el panel),
   operador y supervisor → `/consola/sala` (si tienen `view_any_incidente`; si no, `/admin`), jefatura
   y administrador → `/admin`, y quien no tiene `access_panel_admin` → `/`. Los tres finales de
   ingreso (`POST /login`, `/admin/login` vía `RespuestaDeIngreso` y `VerificarMfa`) pasan por
@@ -620,7 +621,10 @@
 - `resources/app-terreno/` es la ÚNICA superficie del patrullero. `/terreno` y `/offline` (la PWA)
   **ya no existen** (404): tampoco su manifiesto, `TerrenoController`, `resources/js/terreno*.js` ni
   `PoliticaConAlpine`. Se borraron a propósito; no los restaures. Quien inicia sesión en la web
-  aterriza en `/`.
+  aterriza en `/app-de-terreno` (`AppDeTerrenoController`, Blade sin JavaScript, tras `auth` + `mfa`): le dice
+  que opera desde la app y le ofrece bajarla (sólo con la descarga pública abierta), pedirla por correo y salir.
+  Patrullero es EXCLUYENTE con cualquier otro rol (`Roles::combinacionPermitida()`), y cambiar los roles de una
+  cuenta cierra sus sesiones (`CorteDeAccesoPorCambioDeRoles`).
 - **`public/sw.js` es una lápida y SÍ debe existir**: no intercepta nada, borra las cachés y se da de
   baja, para desinstalar el worker viejo de los teléfonos que lo tengan. Se borra en un commit
   posterior (con el mensaje diciéndolo, y quitando su excepción en `CandadosDelEcosistemaTest` y su
```

**Paso 11 — verde:**

```bash
bash "$S/verificar.sh" roles-y-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PantallaDelPatrulleroEnLaWebTest.php'
bash "$S/verificar.sh" roles-y-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Consola/InterruptorDeLaConsolaTest.php tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/LimiteLoginPorIpCompartidaTest.php'
bash "$S/verificar.sh" roles-y-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Feature/ConfiguracionDeProduccionTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/SinCacheParaAutenticadosTest.php tests/Feature/EstiloDeVerificarMfaTest.php tests/Feature/CinturonInstitucionalTest.php tests/Feature/Panel/PistaDelIngresoTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" roles-y-patrullero 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/AppDeTerrenoController.php app/Models/User.php'
bash "$S/verificar.sh" roles-y-patrullero 3 'php -l config/despacho.php'
bash "$S/verificar.sh" roles-y-patrullero 3 'node --test tests/js/contraste-de-los-accesos.test.js'
```

Esperado: los seis con `exit=0` (24 casos en el archivo nuevo). El último mide el contraste del layout de acceso, que esta tarea toca (sólo agrega reglas). Si `DocumentacionAlDiaTest` falla por el número de pruebas del `README.md` («el número quedó viejo»), se actualiza ese número en `README.md` al total que informa el propio mensaje, se suma `README.md` al commit y se vuelve a correr.

**Paso 12 — commit:**

```bash
git add -- tests/Feature/PantallaDelPatrulleroEnLaWebTest.php app/Http/Controllers/AppDeTerrenoController.php resources/views/auth/app-de-terreno.blade.php
git commit --only -- tests/Feature/PantallaDelPatrulleroEnLaWebTest.php app/Http/Controllers/AppDeTerrenoController.php resources/views/auth/app-de-terreno.blade.php resources/views/auth/layout.blade.php app/Models/User.php routes/web.php config/despacho.php .env.example tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Consola/InterruptorDeLaConsolaTest.php tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php CHANGELOG.md CLAUDE.md -m "feat(patrullero): pantalla propia en la web que lo lleva a la app de terreno"
```

**Aceptación:**

- Un patrullero que inicia sesión (por `/login` o por `/admin/login`) va a `/app-de-terreno`, pasa el segundo factor y ve la pantalla con su nombre, un solo `h1`, la descarga sólo cuando corresponde, el `mailto:` de la configuración y el formulario `POST` de salida.
- Sin sesión o sin segundo factor la pantalla no se ve.
- Operador, supervisor, jefatura, administrador y una cuenta sin roles que pidan `/app-de-terreno` son redirigidos a su aterrizaje.
- Un patrullero que además entra al panel aterriza en el panel (`/admin` o `/consola/sala`).
- La portada `/` sigue pública y sin depender de la sesión; la app de terreno (APK) no cambia.

## Verificación final

Después del commit de la Tarea 3, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" roles-y-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" roles-y-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" roles-y-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" roles-y-patrullero final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" roles-y-patrullero final './vendor/bin/pint --test'
bash "$S/verificar.sh" roles-y-patrullero final 'red-team-fuzzer --base b655c70c .'
bash "$S/verificar.sh" roles-y-patrullero final 'universal-pattern-detector --with-semgrep --base b655c70c .'
bash "$S/verificar.sh" roles-y-patrullero final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/)")"'
```

- Las tres primeras son la suite completa de Pest, con la misma partición de `make test` (`Makefile:106-108`: todo menos el grupo `concurrencia`, y ese grupo aparte) y en dos mitades por orden alfabético. Las mitades no son un recorte: `phpunit.xml:21` fija `memory_limit` en 512M y un solo proceso con los más de 4.400 casos lo agota antes de terminar («Allowed memory size of 536870912 bytes exhausted»). Entre las dos cubren `tests/Unit` y todo `tests/Feature`.
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `b655c70c` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se enmienda con un commit `style(...)` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/roles-y-patrullero/reporte.md`: `git log --oneline -4`, y las últimas 30 líneas de `verificacion.txt`.
- UI: este plan no verifica la pantalla en un navegador. Queda para la revisión de rama: capturas de `/app-de-terreno` en teléfono y escritorio, recorrido con teclado y medición de contraste (`revisor-a11y`).

## Lo que nunca se afloja

- **El último administrador.** `reglaDelRolDeAdministracion()` y `UserPolicy::esElUltimoAdministrador()` quedan como están: no se puede quitar el rol al último administrador ni borrar su cuenta. La regla nueva de patrullero se SUMA; no reemplaza ni reordena la existente.
- **Sólo un administrador otorga o retira administrador.** Ni el selector recortado (`rolesAsignables()`) ni la validación de servidor se tocan.
- **La pantalla del patrullero exige sesión y segundo factor.** La ruta vive dentro del grupo `['auth', 'mfa', 'sin-cache']`. No se agrega a `muni-mfa.exentas`, no se saca del grupo, no se sirve desde `routes/sitio.php`.
- **Nada de datos personales en los logs ni de más en la pantalla.** La traza del cambio de roles lleva nombres de rol y un número, nunca correos, tokens ni nombres de dispositivo; `--por` va como `panel-usuario-<id>`. La pantalla muestra sólo el nombre; el `mailto:` no lleva nada de la persona.
- **El corte no rota la contraseña** y usa la columna y el cálculo del paquete (`RescateDeCuenta::COLUMNA_DE_CORTE`, `CerrarSesionesRevocadas::microsegundos()`): no se inventa otra marca ni otro formato.
- **No se abre un canal nuevo de distribución del APK** ni un endpoint que envíe correos: con la descarga cerrada a los inscritos, la pantalla no ofrece enlace.
- **Los tests no se debilitan.** Los tres archivos nuevos se copian tal cual; de los existentes sólo cambian las expectativas listadas en la Tarea 3.

## Fuera de alcance

- Cambiar los PERMISOS de un rol en la pantalla de Roles (Shield, `app/Filament/Resources/Shield/`): no cierra sesiones. Sólo cierra el cambio de los roles de una cuenta desde Usuarios.
- Encender los eventos de Spatie (`permission.events_enabled`) o cubrir con el corte los comandos y sembradores que reparten roles.
- `git push`, PR, merge, despliegue, migraciones y cualquier acción sobre producción. No hay migración de datos: en producción no existen cuentas con patrullero y otro rol.
- La app de terreno en sí (`resources/app-terreno/`, `android/`, el APK), sus endpoints (`/api/terreno/*`, `/api/patrullero/*`) y su política de descarga (fase 1 / fase 2). No se agrega enlace profundo ni descarga con sesión web.
- Un tema claro para las pantallas de acceso o un tema oscuro para la landing.
- El aterrizaje de una cuenta que no es patrullera y no entra al panel (sigue yendo a la portada `/`).
- El texto del aviso de `CorteDeConexionesEnVivo` en el log y cualquier cambio en `laravel-muni-mfa` o bajo `vendor/`.
- `DestinoTrasIngresar`, `RespuestaDeIngreso`, la portada y `routes/sitio.php`.

PLAN_LISTO
