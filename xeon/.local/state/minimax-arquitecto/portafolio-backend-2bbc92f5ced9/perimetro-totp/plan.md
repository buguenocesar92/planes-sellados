# Plan: segundo factor con app de autenticación (TOTP) y perímetro del proyecto

Spec: `portafolio@feature/backend-redes-spec:docs/superpowers/specs/2026-11-29-backend-contenido-y-redes-design.md`,
sección 6.3. Rama: `feature/perimetro-totp` (base `develop`). **No se construye en paralelo con otro carril sobre
este mismo checkout.**

## Diagnóstico

- El segundo factor del scaffold es un código por correo: middleware `app/Http/Middleware/TwoFactorAuthentication.php`
  (:18 deja pasar si `mfa.enabled` está apagado; :42 redirige a `mfa.verify` si la sesión no trae
  `auth.two_factor_verified`), pantalla `app/Livewire/VerificarMfa.php` (escribe la marca en :63 y :249). El Xeon no
  tiene SMTP confirmado, así que ese código no llega.
- El alias `'mfa'` protege mucho más que el panel: `AdminPanelProvider.php:250`, `routes/api.php:25,37,45,68`,
  middleware persistente de Livewire (`AppServiceProvider.php:242`), subida temporal (:264) y vista previa (:266).
  Unas treinta pruebas dependen de esa marca de sesión. **No se retira ni se apaga**: `ArranqueDeProduccion.php:79-88`
  impide arrancar en producción con `MFA_ENABLED` apagado.
- Filament 5.10 trae TOTP con códigos de recuperación:
  `Panel::multiFactorAuthentication($providers, $setUpRequiredAction, bool|Closure $isRequired = false)`
  (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:666`), proveedor
  `Filament\Auth\MultiFactor\App\AppAuthentication` (`recoverable()` :341, `getCurrentCode()` :139), contratos
  `HasAppAuthentication` y `HasAppAuthenticationRecovery`, y traits `InteractsWithAppAuthentication` /
  `InteractsWithAppAuthenticationRecovery` (columnas `app_authentication_secret` con cast `encrypted` y
  `app_authentication_recovery_codes` con cast `encrypted:array`). El panel hoy no lo usa.
- El desafío nativo ocurre dentro de `Filament\Auth\Pages\Login::authenticate()` antes de crear la sesión
  (`vendor/filament/filament/src/Auth/Pages/Login.php:118-183`); devuelve `null` mientras falta el código.
  `app/Filament/Pages/Auth/Ingresar.php:75` lo extiende y ya tolera ese `null`.
- Con `isRequired`, cada página del panel lleva `EnsureMultiFactorAuthenticationIsEnabled`, que manda a
  `/admin/multi-factor-authentication/set-up` a quien no tenga un proveedor activo. Esa ruta vive dentro de
  `authMiddleware`, o sea detrás de `'mfa'`.
- Perímetro: `docker-compose.yml:27` publica `"${BIND_HOST:-127.0.0.1}:8011:8000"` y `.env.example` no documenta
  `BIND_HOST`; `HEFESTO_HEADLESS_API_ENABLED` nace en `true` (`config/headless.php:21`, comentado en
  `.env.example:156`); la portada pública (`routes/sitio.php`: `/`, `/robots.txt`, `/sitemap.xml`) no tiene
  interruptor.

## Diseño

Las dos capas conviven y la segunda **satisface** a la primera:

1. El panel exige TOTP nativo de Filament (`isRequired: true`, `AppAuthentication::make()->recoverable()`).
2. Cuando un ingreso termina con el desafío nativo superado (TOTP o código de recuperación), `Ingresar` marca la
   sesión con `auth.two_factor_verified = true`. Desde ahí todo lo que protege `'mfa'` queda abierto sin correo.
3. Quien todavía no configuró TOTP no tiene desafío nativo: cae en la pantalla del código por correo. La salida es la
   que el scaffold ya trae para cuando el correo no sale: `php artisan panel:codigo-de-rescate <correo>` en el Xeon.
   Tras entrar, Filament lo obliga a configurar TOTP antes de ver cualquier página. Es un paso único por cuenta.
4. La marca solo se pone si el usuario **tiene** el proveedor activo en ese ingreso: una cuenta sin TOTP nunca la
   recibe por esta vía.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: se usa el proveedor nativo de Filament (que ya es su propio Strategy de segundo
factor, https://refactoring.guru/es/design-patterns/strategy) y se añade una sola línea de enlace en la página de
ingreso. Crear una abstracción propia encima duplicaría la del framework sin una segunda variante.

## Tarea 1 — TOTP nativo obligatorio en el panel

**Archivos:** migración `add_app_authentication_to_users_table`, `app/Models/User.php`,
`app/Providers/Filament/AdminPanelProvider.php`, `tests/Feature/Seguridad/TotpDelPanelTest.php`.

- Migración: `users.app_authentication_secret` (text, nullable) y `users.app_authentication_recovery_codes` (text,
  nullable). Sin SQL crudo.
- `User` implementa `HasAppAuthentication` y `HasAppAuthenticationRecovery` con los traits de Filament. Ninguna de
  las dos columnas es `fillable`; ambas quedan ocultas en la serialización y fuera del registro de actividad.
- Panel: `->multiFactorAuthentication([AppAuthentication::make()->recoverable()], isRequired: true)`.

Tests de aceptación (`tests/Feature/Seguridad/TotpDelPanelTest.php`, tal cual):

```php
<?php

use App\Models\User;
use Filament\Auth\MultiFactor\App\AppAuthentication;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthenticationRecovery;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Permission;

uses(RefreshDatabase::class);

function usuarioDelPanel(): User
{
    $usuario = User::factory()->create();
    $usuario->givePermissionTo(Permission::findOrCreate('access_panel_admin', 'web'));

    return $usuario;
}

it('el panel exige segundo factor con app de autenticación y códigos de recuperación', function () {
    $panel = Filament::getPanel('admin');
    $proveedores = $panel->getMultiFactorAuthenticationProviders();

    expect($panel->isMultiFactorAuthenticationRequired())->toBeTrue()
        ->and($proveedores)->toHaveCount(1);

    $proveedor = array_values($proveedores)[0];
    expect($proveedor)->toBeInstanceOf(AppAuthentication::class)
        ->and($proveedor->isRecoverable())->toBeTrue();
});

it('el usuario guarda el secreto cifrado y nunca lo serializa', function () {
    $usuario = usuarioDelPanel();
    expect($usuario)->toBeInstanceOf(HasAppAuthentication::class)
        ->toBeInstanceOf(HasAppAuthenticationRecovery::class);

    $usuario->saveAppAuthenticationSecret('JBSWY3DPEHPK3PXP');
    $usuario->saveAppAuthenticationRecoveryCodes(['hash-uno']);

    $fila = DB::table('users')->where('id', $usuario->id)->first();
    expect($fila->app_authentication_secret)->not->toContain('JBSWY3DPEHPK3PXP')
        ->and($fila->app_authentication_recovery_codes)->not->toContain('hash-uno')
        ->and($usuario->fresh()->getAppAuthenticationSecret())->toBe('JBSWY3DPEHPK3PXP')
        ->and(json_encode($usuario->fresh()))->not->toContain('JBSWY3DPEHPK3PXP')
        ->and(array_keys($usuario->fresh()->toArray()))
        ->not->toContain('app_authentication_secret')
        ->not->toContain('app_authentication_recovery_codes');
});

it('el secreto no se puede asignar en masa', function () {
    $usuario = usuarioDelPanel();
    $usuario->fill(['app_authentication_secret' => 'ATACANTE', 'app_authentication_recovery_codes' => ['x']]);

    expect($usuario->getAppAuthenticationSecret())->toBeNull()
        ->and($usuario->getAppAuthenticationRecoveryCodes())->toBeNull();
});

it('sin app configurada, una sesión verificada es enviada a configurarla', function () {
    $this->actingAs(usuarioDelPanel())->withSession(['auth.two_factor_verified' => true]);

    $this->get('/admin')->assertRedirect(Filament::getPanel('admin')->getSetUpRequiredMultiFactorAuthenticationUrl());
});

it('con app configurada y sesión verificada, entra al panel', function () {
    $usuario = usuarioDelPanel();
    $usuario->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    $this->actingAs($usuario)->withSession(['auth.two_factor_verified' => true]);

    $this->get('/admin')->assertSuccessful();
});
```

Verificación (rojo antes, verde después):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/TotpDelPanelTest.php`
→ 5 tests pasan.

Las pruebas existentes que entran al panel con `actingAs` + la marca de sesión ahora serían redirigidas a
configurar TOTP. Corrección permitida y acotada: en esas pruebas, dar al usuario un secreto de app (un helper
compartido en `tests/Pest.php`, por ejemplo `conAppDeAutenticacion(User $u): User`). **No** se cambian sus
aserciones, no se borra ninguna prueba y no se desactiva `isRequired` en el entorno de pruebas. Listar en el
reporte cada archivo tocado por este motivo.

## Tarea 2 — El desafío superado satisface el `'mfa'` del scaffold

**Archivos:** `app/Filament/Pages/Auth/Ingresar.php`, `tests/Feature/Seguridad/IngresoConTotpTest.php`.

- En `Ingresar::authenticate()`: cuando `parent::authenticate()` devuelve una respuesta (no `null`) **y** el usuario
  autenticado tiene activo un proveedor de segundo factor del panel (`$proveedor->isEnabled($usuario)`), se hace
  `session()->put('auth.two_factor_verified', true)` **después** del `session()->regenerate()` de Filament.
- Si el usuario no tiene proveedor activo, no se toca la sesión (sigue el camino del código por correo o de rescate).
- No se cambian los limitadores de `Ingresar`: un código TOTP errado sigue contando como intento fallido.

Comportamientos a probar en `tests/Feature/Seguridad/IngresoConTotpTest.php`, con `Livewire::test(Ingresar::class)`
(la ruta de estado de los campos `code` y `recoveryCode` del desafío se toma de
`AppAuthentication::getChallengeFormComponents()` y de `multiFactorChallengeForm` en vendor, no se adivina), todos
con `RefreshDatabase`, `config(['mfa.enabled' => true])` y un usuario con `access_panel_admin`:

1. **Con TOTP, la contraseña sola no abre sesión:** tras enviar correo y contraseña correctos, `auth()->check()` es
   falso y la sesión no tiene `auth.two_factor_verified`.
2. **Con TOTP y código correcto** (`AppAuthentication::make()->getCurrentCode($usuario)`): queda autenticado y
   `session('auth.two_factor_verified')` es `true`; un `GET /admin` posterior responde con éxito (no redirige a
   `mfa.verify` ni a la configuración).
3. **Con TOTP y código incorrecto** (`000000`, o el código correcto con un dígito cambiado): hay error de formulario,
   `auth()->check()` es falso y la sesión no tiene la marca.
4. **Con un código de recuperación válido** (guardado con `AppAuthentication::make()->saveRecoveryCodes(...)` a
   partir de `generateRecoveryCodes()`): entra y queda la marca; **el mismo código no sirve una segunda vez**.
5. **Sin TOTP configurado:** el ingreso con contraseña autentica, pero la sesión **no** recibe la marca y
   `GET /admin` redirige a `route('mfa.verify')`.
6. **El rescate sigue funcionando para la primera vez:** usuario sin TOTP autenticado; se ejecuta
   `panel:codigo-de-rescate` y, con la sesión marcada como verificada, `GET /admin` redirige a la URL de
   configuración obligatoria (no a un 500 ni a un bucle con `mfa.verify`).

Cada comportamiento es un `it()` propio con el nombre en español. Si la API de pruebas de Livewire no permite
enviar el segundo paso tal como está descrito, se documenta en el reporte la forma equivalente usada, sin relajar
ninguna de las aserciones.

Verificación:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad`
→ 11 tests pasan (5 + 6), con el rojo de los 6 registrado antes del cambio en `Ingresar`.

## Tarea 3 — Perímetro del proyecto

**Archivos:** `config/sitio.php`, `routes/sitio.php` (o el punto donde se registra el grupo `sitio` en
`bootstrap/app.php:37,96`), `.env.example`, `phpunit.xml`, `.github/workflows/ci.yml` (solo la variable de entorno
del job `tests`), `tests/Feature/Seguridad/PerimetroDelProyectoTest.php`.

- `config/sitio.php`: clave `publico` = `(bool) env('SITIO_PUBLICO', true)`. Con `false`, las tres rutas del sitio
  (`/`, `/robots.txt`, `/sitemap.xml`) responden 404. Las pruebas existentes del sitio siguen corriendo con el
  valor por omisión (`true`); `phpunit.xml` y el job `tests` de CI fijan `SITIO_PUBLICO=true` para que el `.env`
  del proyecto no las apague.
- `.env.example` (valores de **este** proyecto, sin secretos): `SITIO_PUBLICO=false`,
  `HEFESTO_HEADLESS_API_ENABLED=false` (descomentada), `HEFESTO_ADMIN_VPN_ONLY=true`,
  `HEFESTO_API_REQUIRE_TUNNEL_OR_VPN=true`, y `BIND_HOST=127.0.0.1` documentada con un comentario: en el Xeon se
  pone la IP de Tailscale del host, nunca `0.0.0.0`.
- No se cambia el valor por omisión de `config/headless.php` (lo comparten las pruebas del scaffold).

Tests de aceptación (`tests/Feature/Seguridad/PerimetroDelProyectoTest.php`, tal cual):

```php
<?php

function entornoDeEjemplo(): array
{
    $valores = [];
    foreach (file(base_path('.env.example'), FILE_IGNORE_NEW_LINES) as $linea) {
        if (preg_match('/^([A-Z0-9_]+)=(.*)$/', $linea, $m)) {
            $valores[$m[1]] = trim($m[2], '"');
        }
    }

    return $valores;
}

it('la portada pública se apaga con un interruptor', function (string $ruta) {
    config(['sitio.publico' => false]);

    $this->get($ruta)->assertNotFound();
})->with(['/', '/robots.txt', '/sitemap.xml']);

it('con el interruptor encendido la portada responde', function () {
    config(['sitio.publico' => true]);

    $this->get('/')->assertSuccessful();
});

it('el proyecto nace cerrado: sin sitio público, sin API de lectura y solo por VPN', function () {
    $env = entornoDeEjemplo();

    expect($env['SITIO_PUBLICO'] ?? null)->toBe('false')
        ->and($env['HEFESTO_HEADLESS_API_ENABLED'] ?? null)->toBe('false')
        ->and($env['HEFESTO_ADMIN_VPN_ONLY'] ?? null)->toBe('true')
        ->and($env['HEFESTO_API_REQUIRE_TUNNEL_OR_VPN'] ?? null)->toBe('true')
        ->and($env['BIND_HOST'] ?? null)->toBe('127.0.0.1');
});

it('el puerto de la app nunca se publica en todas las interfaces por omisión', function () {
    $compose = file_get_contents(base_path('docker-compose.yml'));

    expect($compose)->toContain('${BIND_HOST:-127.0.0.1}:')
        ->and($compose)->not->toContain('0.0.0.0:');
});
```

Si el interruptor se evalúa al registrar las rutas (y por eso `config()` dentro del test llega tarde), se
implementa como middleware del grupo `sitio` para que se evalúe por petición; las aserciones no cambian.

Verificación:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/PerimetroDelProyectoTest.php`
→ 6 tests pasan.

## Tarea final — Verificación completa

Registrar cada una con `verificar.sh perimetro-totp final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde, sin pruebas borradas ni omitidas nuevas.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgos altos.
5. `git diff develop --stat -- tests | tail -1` y la lista de pruebas existentes tocadas, copiada al reporte.

## Reglas para el constructor

- Un commit por tarea, en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -m "…" -- <rutas>`
  (el análisis estático se registra aparte en la tarea final). Sin push ni PR.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- Lo pesado por `~/bin/carga-segura`, sin ninguna variable `CARGA_*`.
- No borrar pruebas ni cambiar aserciones existentes; la única edición permitida en pruebas existentes es la de la
  Tarea 1 (dar un secreto de app al usuario). No tocar la skill ni este plan.
- No apagar `mfa.enabled`, no quitar el alias `'mfa'` de ninguna ruta y no hacer opcional el TOTP por entorno.
- No levantar, recrear ni borrar contenedores o volúmenes.
- Lo que no se pueda cumplir va a `.superpowers/minimax/perimetro-totp/reporte.md` con evidencia, sin inventar.

## Fuera de alcance

- Certificado de Tailscale (`tailscale cert`), HTTPS y el valor real de `BIND_HOST` en el Xeon: es despliegue.
- Retirar el segundo factor por correo del scaffold o sus pruebas.
- Tokens `mcp` e `ingesta`, respaldos, R2 y `publicar-sitio.yml`.
- Llaves de acceso (WebAuthn).

PLAN_LISTO
