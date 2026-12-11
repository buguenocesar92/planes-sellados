# Plan: hefesto-portal como proveedor OpenID Connect para fundadores (Passport 13 con capa OIDC propia)

- **Repo:** `hefesto-portal` (Hefesto, personal).
- **Worktree:** `~/ai-worktrees/hefesto-portal-ingreso`, rama `feature/hefesto-ingreso-sso`, desde `origin/develop` @ a65ab18.
- **Orden:** se construye DESPUÉS de `hefesto-portada-ingreso` (sus commits deben estar en esta rama), porque usa su layout de cuenta.
- **Layout de todas las vistas nuevas** (`consentimiento`, `continuar`, `solicitud-invalida`, `confirmar-cierre`, `herramientas`): `<x-cuenta.layout titulo="…">` de `resources/views/components/cuenta/layout.blade.php`; `continuar`, `solicitud-invalida` y `confirmar-cierre` con `:panel="false"`. Sin `<script>` ni `style=""` en línea (la CSP del portal no los admite); el `<meta http-equiv="refresh">` no es script. Antes de la Tarea 3: `grep -q 'franja-marca' resources/views/components/cuenta/layout.blade.php && grep -q 'panel' resources/views/components/cuenta/layout.blade.php`; si falla, el constructor escribe en `bloqueo.md` «falta el layout de hefesto-portada-ingreso» y se detiene.
- **Spec:** `~/ai-worktrees/hefesto-express/docs/superpowers/specs/2026-12-10-hefesto-sso-fundadores-design.md` §3-§5.
- **Diseño:** artifact «Hefesto · Ingreso y SSO». Los tableros `Consentimiento`, `Selector` y `SolicitudInvalida` traen los textos; aquí van copiados.
- **Decisiones tomadas para construir** (recomendaciones de la spec; si César decide otra cosa, se re-planifica):
  - D1: capa OIDC propia sobre Passport.
  - D3: el consentimiento se pide la primera vez y se recuerda en una tabla propia hasta que se revoca.
  - D4: ninguna cuenta con acceso al panel usa el SSO, ni por `/ingresar` ni con una sesión abierta en `/admin`. El fundador que es admin usa una cuenta aparte.
  - D5: página intermedia tras aprobar (no se toca `form-action`).
  - D2 (host de Next-IA): el `redirect_uri` lo recibe el comando `hefesto:sso-cliente` por argumento y queda en la base; nunca en el código.
- **ZONA SENSIBLE** (auth, SSO, tokens, migraciones, rutas, cabeceras, MFA).

## Datos de cliente: no

## Docker permitido

Solo para `tools/dev/test-aislado.sh` (CLAUDE.md del repo, línea 321). Ningún otro uso.

## Diagnóstico

1. **No hay servidor OAuth ni OIDC.**
   - `composer.lock` no trae `laravel/passport`, `league/oauth2-server` ni JWT. Laravel v13.46.0 (`composer.lock:3238`).
   - `App\Models\User` no usa `HasApiTokens` ni implementa `OAuthenticatable` (`app/Models/User.php:25-34`).
   - No hay `config/auth.php` (rigen los valores de fábrica, sin guard `api`).
2. **Sesión.**
   - En producción la cookie es `__Host-` y va sin `Domain` (`app/Support/Seguridad/CookieDeSesionDeHostExacto.php:30-46`), `same_site=lax` (`config/session.php:213`). Dominios distintos: la única vía es OIDC por redirecciones.
   - `AcotarVidaDeSesion.php:37` corta a las 12 h y, al cortar, `:110-112` manda todo lo que no es `app/*` al login del panel, que da 404 fuera de WireGuard.
3. **Invitados.** `bootstrap/app.php:255-257` (`redirectGuestsTo`) manda a todo invitado que no esté en `app/*` a `filament.admin.auth.login`.
4. **Ingreso de clientes.**
   - `IngresoController.php:66-69`: `login`, `regenerate` y `redirect()->intended(route('app.mi-sistema'))`. `intended()` **consume** `url.intended`.
   - `AutenticadorDeClientes.php:128` rechaza a quien tenga `canAccessPanel('admin')`, pero solo en `/ingresar`: una sesión abierta desde `/admin` comparte el guard `web`.
5. **MFA.**
   - Marca de sesión: `auth.two_factor_verified` + `auth.two_factor_user` (`VerificarMfa.php:218-222`); el middleware `mfa` la exige atada al usuario (`TwoFactorAuthentication.php:45-47`).
   - Sin marca, `TwoFactorAuthentication.php:54` hace `redirect()->route('mfa.verify')`, que no guarda el destino.
   - `VerificarMfa::verificar()` (`:163`) valida la propiedad `$code` (`:30`) y al final (`:240-242`) hace `redirect(homePath())`, ignorando `url.intended`.
   - El código lo genera `SegundoFactorPorCorreo::generarYEnviarCodigo` (`app/Services/Cuenta/SegundoFactorPorCorreo.php:206-218`) en `users.two_factor_code` y `two_factor_expires_at`, y lo notifica con `MfaCodeNotification`.
   - En producción el MFA está encendido (`config/mfa.php:16`); `phpunit.xml` no fija `MFA_ENABLED`.
6. **Roles.** `super_admin`, `administrator` y `user` (`RolesSeeder.php:44-55`); no hay `fundador`. Los roles pasan por el pivote `App\Models\Pivots\AsignacionDeRol` (`User.php:134-151`), que dispara `saved` y `deleted`. `homePath()` en `User.php:80-87`. `User::anonimizar()` en `:109-132`.
7. **Cabeceras.**
   - `CabecerasDeEndurecimiento.php:36-37` fija SIEMPRE `X-Frame-Options: SAMEORIGIN` y `Referrer-Policy: strict-origin-when-cross-origin`, envolviendo a los middleware de ruta: pisa cualquier valor de una ruta.
   - CSP `form-action 'self'` (`app/Support/Csp/PoliticaBase.php:42`).
   - `bootstrap/app.php:138-144` prohíbe caché pública con cookie de sesión; el grupo `api.publica` (`:162-167`) muestra el orden correcto: `SinCacheCompartidaConCookies`, `CabecerasDeEndurecimiento`, throttle y `cache.headers` al final.
8. **Recuperación de clave.** `RecuperacionDeClaveController.php:158` ya dispara `PasswordReset`.
9. **Alcance en producción.** `SoloPorVpn` (`app/Http/Middleware/SoloPorVpn.php:44-66`, `config/portal.php:21`) responde 404 fuera de WireGuard cuando `PORTAL_SOLO_VPN` está encendido, y `SoloHostDelPortal` (`SoloHostDelPortal.php:44-58`) solo admite el host de `APP_URL`. Hoy ni Next-IA ni un navegador público llegarían a `/oauth/*` ni a `/ingresar`. Es una decisión de despliegue de César (ver «Fuera de alcance»).
10. **Tests.** `tests/Pest.php:60-61,173-174`: una función o constante global declarada dos veces rompe la suite; los helpers van en `tests/Pest.php` con nombre único. `sesionConSegundoFactor()` existe en `tests/Pest.php:153`.
11. **Passport 13.x** (context7 `/laravel/passport`): `Passport::$revokeRefreshTokenAfterUse` vale `true`; `tokensExpireIn()`/`refreshTokensExpireIn()` traen 1 año por defecto; `ClientRepository::createAuthorizationCodeGrantClient(string $name, array $redirectUris, bool $confidential = true, ?Authenticatable $user = null, bool $enableDeviceFlow = false)`; `Passport::loadKeysFrom(string $path)`; `Passport::authorizationView(Closure|string $view)`; `Passport::ignoreRoutes()`. No emite `id_token` ni descubrimiento. Los clientes usan UUID.
12. **Limitador.** `App\Support\Seguridad\LlaveDeConexion` es la llave por IP del ingreso (por /64 en IPv6).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Passport ya trae sus puntos de extensión (ResponseType de league/oauth2-server, repositorios del bridge y vistas configurables). El único envoltorio (el de `AuthCodeRepository`) es un enganche puntual del contenedor, no una jerarquía; no hay tres variantes de un mismo comportamiento.

## Convenciones de verificación

- **Línea base (antes de tocar nada en la Tarea 1):** `tools/dev/test-aislado.sh sso-oidc-base 2>&1 | tee /tmp/sso-base.log`; se guarda en `.superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt` el número de `skipped` (0 si no hay) y en `.superpowers/minimax/hefesto-sso-oidc/linea-base.txt` la lista de tests saltados. Hay tests que dependen del Postgres del registro (`tests/Feature/Registry/PgRegistryReaderTest.php:10-12`), que `test-aislado.sh` no levanta. Si la línea base tiene `failed`, el constructor escribe la lista en `bloqueo.md` y se detiene: no se construye sobre una suite roja ajena.
- **PHP:** `tools/dev/test-aislado.sh sso-oidc <rutas>`. Con la suite completa, el criterio es: sin `failed` ni `warnings`, con `passed`, y con `skipped` ≤ la línea base. Con un subconjunto, cada comando termina en `2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?|skipped)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log`.
- **Stack:** `test-aislado.sh` necesita `<prefijo>-app-frankenphp` y `<prefijo>-app-mariadb` corriendo (`tools/dev/test-aislado.sh:84-94`). Si no corren, el constructor NO levanta contenedores: puede fijar `TEST_AISLADO_IMAGEN` a una imagen local existente; si no, anota `PENDIENTE: stack sin levantar` en `bloqueo.md` e informa. Eso es pendiente, nunca verde.
- **Rojo PHP:** un `--rojo` solo vale si el rojo viene de tests que fallan, no de un stack caído: `tools/dev/test-aislado.sh sso-oidc <tests> 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log`.
- **`vendor` y Composer:** `composer install`/`composer require` corren en el host, en el worktree. Si fallan por versión de PHP o por extensiones, el constructor escribe `bloqueo.md` y se detiene. Nunca `--ignore-platform-reqs`. Con el lock modificado, `test-aislado.sh` usa el `vendor` del worktree.
- **Helpers de test:** todos en `tests/Pest.php`, con prefijo `sso` (ningún `function` ni `const` en los archivos de test). Se agregan en la Tarea 1:

```php
// tests/Pest.php: helpers del SSO (prefijo sso*, nunca repetidos)
function ssoLlaves(): string
{
    static $dir = null;
    if ($dir === null) {
        $dir = sys_get_temp_dir().'/sso-llaves-'.getmypid();
        if (! is_file($dir.'/oauth-private.key')) {
            @mkdir($dir, 0700, true);
            config()->set('sso.llaves', $dir);
            \Laravel\Passport\Passport::loadKeysFrom($dir);
            \Illuminate\Support\Facades\Artisan::call('passport:keys', ['--force' => true, '--length' => 2048]);
        }
    }
    config()->set('sso.llaves', $dir);
    \Laravel\Passport\Passport::loadKeysFrom($dir);

    return $dir;
}

function ssoVerifier(): string
{
    return str_repeat('v', 64);
}

function ssoChallenge(): string
{
    return rtrim(strtr(base64_encode(hash('sha256', ssoVerifier(), true)), '+/', '-_'), '=');
}

/** @return array<string, string> */
function ssoParametros(string $clientId, string $callback, array $extra = []): array
{
    return array_merge([
        'client_id' => $clientId, 'redirect_uri' => $callback, 'response_type' => 'code',
        'scope' => 'openid email profile hefesto.rol', 'state' => 'estado-123', 'nonce' => 'nonce-456',
        'code_challenge' => ssoChallenge(), 'code_challenge_method' => 'S256',
    ], $extra);
}

/** @return array<string, mixed> */
function ssoClaims(string $jwt): array
{
    return (new \Lcobucci\JWT\Token\Parser(new \Lcobucci\JWT\Encoding\JoseEncoder()))->parse($jwt)->claims()->all();
}
```

- **Octane** (`.ai/rules/octane.md`): `AuthorizationServer`, sus repositorios y `ResponseType` viven por worker. `RepositorioDeCodigosConContexto`, `RespuestaConIdToken` y `EmisorDeIdToken` leen `session()`, `request()` y `auth()` en el momento de la llamada; NUNCA los reciben por el constructor ni los guardan en propiedades.
- **Formato:** `vendor/bin/pint --format agent` sobre los PHP cambiados respecto de `origin/develop`, seguido de `git diff --exit-code -- '*.php'` (la regla del repo prohíbe `pint --test`).
- **PHPStan nivel 8 y suites en GitHub:** los corre el coordinador con `ci-github.sh` al publicar; no van en la verificación local.
- Al final, `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió.

## Tarea 1: Passport 13, vidas cortas, llaves fuera del repo, rutas propias con limitadores y usuario OAuth

**Archivos:**
- `composer.json` y `composer.lock`: `laravel/passport` ^13 y `lcobucci/jwt` como dependencia directa (la versión que ya resuelve league/oauth2-server; `composer require lcobucci/jwt:<esa versión>`).
- Las migraciones que publique Passport, en `database/migrations/`.
- `config/sso.php` (nuevo) y `config/auth.php` (nuevo: copia literal de `vendor/laravel/framework/config/auth.php` más SOLO `guards.api` con driver `passport` y provider `users`).
- `app/Providers/SsoServiceProvider.php` (nuevo, en `bootstrap/providers.php`).
- `routes/sso.php` (nuevo), cargado en el `then` de `bootstrap/app.php` con `Route::group([], base_path('routes/sso.php'))`, sin grupo heredado.
- Controladores mínimos en `app/Http/Controllers/Sso/` para cada ruta propia (responden 501 hasta su tarea) y alias de middleware `sin-cache` (si no existe ya), `exigir-pkce` y `solo-fundadores-sso` como paso directo hasta su tarea.
- `app/Models/User.php`: `use Laravel\Passport\HasApiTokens` e `implements Laravel\Passport\Contracts\OAuthenticatable`.
- `.gitignore`: `/storage/oauth/`. `.env.example`: solo nombres de variables.
- `tests/Pest.php` (helpers) y `tests/Feature/Sso/ConfiguracionDePassportTest.php`.

**Contrato:**

`config/sso.php`:

```php
return [
    'emisor' => env('SSO_EMISOR', env('APP_URL')),
    'llaves' => env('SSO_LLAVES_DIR', storage_path('oauth')),
    'solo_fundadores' => (bool) env('SSO_SOLO_FUNDADORES', true),
    'vida_codigo_segundos' => 60,
    'vida_access_minutos' => 10,
    'vida_refresh_horas' => 12,
    'vida_id_token_minutos' => 5,
];
```

`SsoServiceProvider`:
- `register()`: `Passport::ignoreRoutes()`.
- `boot()`:
  - si el host de `config('sso.emisor')` ≠ host de `config('app.url')`, lanza `RuntimeException('SSO_EMISOR debe ser el host del portal')`;
  - `Passport::loadKeysFrom(config('sso.llaves'))`, `tokensExpireIn(now()->addMinutes(10))`, `refreshTokensExpireIn(now()->addHours(12))`;
  - vida del código a 60 s con el método que exponga Passport 13 (buscarlo en `vendor/laravel/passport/src/Passport.php`); si no existe, se vuelve a registrar `League\OAuth2\Server\Grant\AuthCodeGrant` en el `AuthorizationServer` con `new DateInterval('PT60S')` desde este provider. Lo prueba la Tarea 3;
  - limitadores:
    - `RateLimiter::for('oauth-token', fn (Request $r) => Limit::perMinute(10)->by(($r->input('client_id') ?? $r->getUser() ?? '-').'|'.LlaveDeConexion::de($r->ip())))`. Si `LlaveDeConexion` expone otro método, se usa el que use el ingreso.
    - `RateLimiter::for('oauth-token-ip', fn (Request $r) => Limit::perMinute(30)->by(LlaveDeConexion::de($r->ip())))`.
- No se habilitan el grant password ni el implícito.

`routes/sso.php` (nombres obligatorios):

| Ruta | Nombre | Controlador | Middleware |
|---|---|---|---|
| `GET /oauth/authorize` | `passport.authorizations.authorize` | `Sso\AutorizacionController@mostrar` | `web, auth, auth.session, sesion.acotada, mfa, sin-cache, exigir-pkce, solo-fundadores-sso` |
| `POST /oauth/authorize` | `passport.authorizations.approve` | `Sso\AprobacionIntermediaController@aprobar` | `web, auth, auth.session, sesion.acotada, mfa, sin-cache, solo-fundadores-sso` |
| `DELETE /oauth/authorize` | `passport.authorizations.deny` | `Sso\AprobacionIntermediaController@negar` | ídem POST |
| `POST /oauth/token` | `passport.token` | `Laravel\Passport\Http\Controllers\AccessTokenController@issueToken` | `throttle:oauth-token, throttle:oauth-token-ip, sso-grants` (sin `web`). `sso-grants` (`app/Http/Middleware/SoloGrantsDelSso.php`) responde 400 `{"error":"unsupported_grant_type"}` a todo `grant_type` que no sea `authorization_code` o `refresh_token` |
| `GET /.well-known/openid-configuration` | `sso.descubrimiento` | `Sso\DescubrimientoController` | `SinCacheCompartidaConCookies, CabecerasDeEndurecimiento, throttle:60,1, cache.headers:public;max_age=3600;etag` (en ese orden, sin `web`) |
| `GET /oauth/jwks` | `sso.jwks` | `Sso\JwksController` | ídem descubrimiento |
| `GET /oauth/userinfo` | `sso.userinfo` | `Sso\UserinfoController` (403 si el token no trae el scope `openid`) | `SinCacheCompartidaConCookies, CabecerasDeEndurecimiento, throttle:60,1, auth:api, sin-cache` |
| `GET /oauth/logout` | `sso.logout` | `Sso\CierreDeSesionController@mostrar` | `web, sin-cache` |
| `POST /oauth/logout` | `sso.logout.confirmar` | `Sso\CierreDeSesionController@cerrar` | `web, throttle:10,1` |
| `GET /herramientas` | `sso.herramientas` | `Sso\HerramientasController` | `web, auth, auth.session, sesion.acotada, mfa, sin-cache, solo-fundadores-sso` |

**Test** (primero), `tests/Feature/Sso/ConfiguracionDePassportTest.php`:

```php
<?php

use App\Models\User;
use Carbon\CarbonInterval;
use Illuminate\Support\Facades\File;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\Passport;

uses(\Illuminate\Foundation\Testing\RefreshDatabase::class);

beforeEach(fn () => ssoLlaves());

it('los tokens viven poco', function () {
    expect(CarbonInterval::instance(Passport::tokensExpireIn())->totalSeconds)->toBeGreaterThan(590)->toBeLessThanOrEqual(600)
        ->and(CarbonInterval::instance(Passport::refreshTokensExpireIn())->totalSeconds)->toBeGreaterThan(43140)->toBeLessThanOrEqual(43200);
});

it('rota los refresh tokens en cada uso', function () {
    expect(Passport::$revokeRefreshTokenAfterUse)->toBeTrue();
});

it('el servidor no acepta el grant de contraseña', function () {
    $this->postJson('/oauth/token', ['grant_type' => 'password', 'client_id' => 'x', 'username' => 'a@b.cl', 'password' => 'x'])
        ->assertStatus(400)->assertJsonPath('error', 'unsupported_grant_type');
});

it('el servidor no acepta client_credentials', function () {
    $cliente = app(\Laravel\Passport\ClientRepository::class)->createAuthorizationCodeGrantClient('Next-IA', ['https://app.next-ia.cl/cb'], true);
    $r = $this->postJson('/oauth/token', ['grant_type' => 'client_credentials', 'client_id' => $cliente->getKey(), 'client_secret' => $cliente->plainSecret]);

    expect($r->status())->toBeIn([400, 401])
        ->and($r->json('access_token'))->toBeNull();
});

it('la carpeta de llaves está fuera de git', function () {
    expect(File::get(base_path('.gitignore')))->toContain('/storage/oauth/');
});

it('el usuario es autenticable por OAuth y existe el guard api', function () {
    expect(new User())->toBeInstanceOf(OAuthenticatable::class)
        ->and(config('auth.guards.api.driver'))->toBe('passport');
});

it('las rutas de Passport las declara el portal con su middleware y nombre', function () {
    $rutas = app('router')->getRoutes();
    $authorize = $rutas->match(request()->create('/oauth/authorize', 'GET'));
    expect($authorize->gatherMiddleware())->toContain('mfa')->toContain('auth.session')->toContain('exigir-pkce');
    expect($rutas->match(request()->create('/oauth/authorize', 'POST'))->gatherMiddleware())->toContain('solo-fundadores-sso');
    expect($rutas->match(request()->create('/oauth/token', 'POST'))->gatherMiddleware())->not->toContain('web')->toContain('throttle:oauth-token-ip');
    expect($rutas->match(request()->create('/herramientas', 'GET'))->gatherMiddleware())->toContain('sin-cache');
    expect($rutas->getByName('sso.herramientas'))->not->toBeNull()
        ->and($rutas->getByName('sso.jwks'))->not->toBeNull();
});

it('el emisor debe ser el host del portal', function () {
    config()->set('app.url', 'https://portal.ejemplo.cl');
    config()->set('sso.emisor', 'https://otro.ejemplo.cl');
    (new \App\Providers\SsoServiceProvider(app()))->boot();
})->throws(RuntimeException::class);
```

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 1 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/ConfiguracionDePassportTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde (suite completa, porque Passport y `routes/sso.php` tocan todo el arranque): `bash $S/verificar.sh hefesto-sso-oidc 1 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`
- `bash $S/verificar.sh hefesto-sso-oidc 1 'composer show laravel/passport | grep -E "^versions.*13\."'`

## Tarea 2: rol fundador, `sso_sub` estable y registro de clientes por artisan

**Archivos:**
- Migración `database/migrations/2026_12_11_000000_add_sso_sub_to_users_table.php`.
- Migración `…_create_sso_clientes_table.php`: `$table->foreignUuid('client_id')->unique()->constrained('oauth_clients')->cascadeOnDelete()`, `post_logout_redirect_uri` y `backchannel_logout_uri` (nulas) y timestamps.
- `database/seeders/RolesSeeder.php`: rol `fundador` y permiso `sso.acceder`, **asignado al rol `fundador`**, con `firstOrCreate`.
- `app/Models/User.php`: `sso_sub` y `esFundador()`.
- `app/Console/Commands/RegistrarClienteSso.php`.
- `tests/Feature/Sso/FundadorYClientesTest.php`.

**Contrato:**
- `users.sso_sub`: `char(26)` y único. La migración lo crea nulo, rellena los existentes con `Str::ulid()` y lo deja `unique` y no nulo. `User::creating` lo genera; nunca cambia. Si algún test o seeder del repo inserta usuarios sin pasar por el modelo (`DB::table('users')->insert`, `createQuietly`, `withoutEvents`), se corrige ese test o seeder para dar `sso_sub`.
- `User::esFundador(): bool` = `$this->checkPermissionTo('sso.acceder', 'web')`: guard explícito (bajo `auth:api` Spatie buscaría en el guard `api`) y `false`, sin excepción, si el permiso no está sembrado (lo llama `homePath()` en cada ingreso).
- Comando `php artisan hefesto:sso-cliente {nombre} {redirect} {--logout=} {--backchannel=}`:
  - cada URI: `https` (o `http://127.0.0.1:*` solo con `app()->isLocal()`), sin `#`, sin `*`, sin usuario ni contraseña;
  - crea el cliente con `createAuthorizationCodeGrantClient($nombre, [$redirect], true)` y guarda el resto en `sso_clientes`;
  - imprime el `client_id` y el secreto UNA vez, con «Guárdalo ahora: no se vuelve a mostrar».

**Test** (primero), `tests/Feature/Sso/FundadorYClientesTest.php`:

```php
<?php

use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Laravel\Passport\Client;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

it('siembra el rol fundador con su permiso, sin duplicar', function () {
    $this->seed(RolesSeeder::class);
    $this->seed(RolesSeeder::class);

    expect(Role::where('name', 'fundador')->count())->toBe(1)
        ->and(Role::findByName('fundador')->hasPermissionTo('sso.acceder'))->toBeTrue();
});

it('cada usuario tiene un sso_sub ULID único y estable', function () {
    $a = User::factory()->create();
    $b = User::factory()->create();

    expect($a->sso_sub)->toMatch('/^[0-9A-HJKMNP-TV-Z]{26}$/')
        ->and($a->sso_sub)->not->toBe($b->sso_sub);

    $antes = $a->sso_sub;
    $a->update(['name' => 'Otro nombre']);
    expect($a->fresh()->sso_sub)->toBe($antes);
});

it('sin sembrar el permiso, esFundador es false y homePath no lanza', function () {
    $u = User::factory()->create();
    expect($u->esFundador())->toBeFalse()
        ->and($u->homePath())->toBeString();
});

it('esFundador sigue al rol', function () {
    $this->seed(RolesSeeder::class);
    $u = User::factory()->create();
    expect($u->esFundador())->toBeFalse();
    $u->assignRole('fundador');
    expect($u->fresh()->esFundador())->toBeTrue();
});

it('registra un cliente con sus URIs exactas', function () {
    $this->artisan('hefesto:sso-cliente', [
        'nombre' => 'Next-IA',
        'redirect' => 'https://app.next-ia.cl/auth/hefesto/callback',
        '--logout' => 'https://app.next-ia.cl/',
        '--backchannel' => 'https://app.next-ia.cl/auth/hefesto/backchannel',
    ])->expectsOutputToContain('Guárdalo ahora')->assertSuccessful();

    $cliente = Client::query()->where('name', 'Next-IA')->sole();
    $fila = DB::table('sso_clientes')->where('client_id', $cliente->getKey())->sole();

    expect($cliente->redirect_uris)->toBe(['https://app.next-ia.cl/auth/hefesto/callback'])
        ->and($fila->post_logout_redirect_uri)->toBe('https://app.next-ia.cl/')
        ->and($fila->backchannel_logout_uri)->toBe('https://app.next-ia.cl/auth/hefesto/backchannel');
});

it('rechaza URIs inseguras, con comodín, fragmento o credenciales', function (string $uri) {
    $this->artisan('hefesto:sso-cliente', ['nombre' => 'X', 'redirect' => $uri])->assertFailed();
    expect(Client::query()->where('name', 'X')->exists())->toBeFalse();
})->with([
    'http://app.next-ia.cl/callback',
    'https://*.next-ia.cl/callback',
    'https://app.next-ia.cl/callback#x',
    'https://u:p@app.next-ia.cl/callback',
    'javascript:alert(1)',
]);
```

Si en Passport 13 el atributo no es `redirect_uris` (por ejemplo `redirect` como texto), se adapta SOLO esa lectura, con el mismo valor esperado.

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 2 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/FundadorYClientesTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde, suite completa: `bash $S/verificar.sh hefesto-sso-oidc 2 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`

## Tarea 3: capa OIDC y flujo completo (id_token, descubrimiento, JWKS, userinfo, consentimiento recordado, MFA que vuelve)

**Archivos:**
- Migraciones:
  - `…_create_sso_codigos_table.php`: `auth_code_id` (string, PK), `nonce` (nullable), `auth_time` (timestamp), `amr` (json), `created_at`. El modelo `App\Models\SsoCodigo` es `Prunable` (borra filas de más de 10 minutos) y se agenda `model:prune` para él en `routes/console.php`.
  - `…_create_sso_sesiones_table.php`: `access_token_id` (string, PK), `user_id`, `client_id`, `auth_time`, `amr` (json), `created_at`. Modelo `App\Models\SsoSesion`, `Prunable` (más de 12 h). En `routes/console.php` se agenda también `passport:purge` diario.
  - `…_create_sso_consentimientos_table.php`: `user_id`, `client_id` (uuid), `scopes` (json), timestamps, `unique(user_id, client_id)`.
- `app/Sso/EmisorDeIdToken.php`: RS256 con la llave privada de Passport, vía `lcobucci/jwt` (llega con league/oauth2-server). `kid` = SHA-256 en base64url de la llave pública. Firma pública: `emitir(User $u, string $clientId, array $scopes, ?string $nonce, int $authTime, array $amr): string`.
- `app/Sso/RespuestaConIdToken.php`: extiende el `BearerTokenResponse` de league y agrega `id_token` cuando el scope trae `openid`.
  - **Enganche:** el que exponga Passport 13 para el `ResponseType` del `AuthorizationServer` (confirmarlo en `vendor/laravel/passport/src/PassportServiceProvider.php`, `makeAuthorizationServer`). Si no hay uno limpio, se religa `League\OAuth2\Server\AuthorizationServer` en el provider con el mismo constructor y el `ResponseType` propio. Si nada es posible, `bloqueo.md`.
- `app/Sso/RepositorioDeCodigosConContexto.php`: decorador de `Laravel\Passport\Bridge\AuthCodeRepository`, registrado en el contenedor.
  - `persistNewAuthCode($code)` llama al original y escribe la fila de `sso_codigos` con el nonce de ESA solicitud: en POST, `session()->pull('sso.nonce.'.request()->input('auth_token'))` (Passport ya sacó `authToken` de la sesión antes de emitir); en GET (aprobación automática), `request()->query('nonce')`;
  - `revokeAuthCode($id)` llama al original y anota `request()->attributes->set('sso.auth_code_id', $id)`.
- `app/Sso/RepositorioDeAccessTokensConContexto.php`: decorador de `Laravel\Passport\Bridge\AccessTokenRepository`; `revokeAccessToken($id)` llama al original y anota `request()->attributes->set('sso.access_token_anterior', $id)`.
- `app/Sso/GrantDeRefrescoDelSso.php`: extiende `League\OAuth2\Server\Grant\RefreshTokenGrant`; `validateOldRefreshToken` llama al padre y, si el usuario ya no es fundador o ahora `canAccessPanel(admin)`, lanza `OAuthServerException::accessDenied()` ANTES de emitir nada. Se registra con `enableGrantType` en lugar del de Passport, con las mismas vidas.
- `app/Models/Passport/Client.php`: extiende `Laravel\Passport\Client`, registrado con `Passport::useClientModel(...)`; `skipsAuthorization(Authenticatable $user, array $scopes): bool` devuelve `true` si existe `sso_consentimientos` de ese usuario y cliente cuyos `scopes` contienen todos los pedidos. Es el enganche oficial de la aprobación automática (D3).
- La fila de `sso_codigos` lleva `session('auth.momento')` y `amr` (`["pwd","otp"]` si la sesión tiene la marca MFA de ese usuario; `["pwd"]` si no). Cubre la aprobación por POST y la automática.
- `RespuestaConIdToken`:
  - **canje del código:** el `auth_code_id` sale de `request()->attributes->get('sso.auth_code_id')`. Lee `sso_codigos`, copia `auth_time` y `amr` a `sso_sesiones` con el `access_token_id` nuevo, borra la fila del código y emite el `id_token` con `nonce`.
  - **refresh:** (la negación por rol ya ocurrió en `GrantDeRefrescoDelSso`). Busca `sso_sesiones` por `request()->attributes->get('sso.access_token_anterior')`, copia la fila al access token nuevo y emite el `id_token` **sin `nonce`**, con el `auth_time` original.
- Controladores `app/Http/Controllers/Sso/{AutorizacionController,AprobacionIntermediaController,DescubrimientoController,JwksController,UserinfoController}.php`:
  - `AutorizacionController@mostrar`: delega en `Laravel\Passport\Http\Controllers\AuthorizationController`. Si la respuesta es la vista de consentimiento, guarda `session(['sso.nonce.'.session('authToken') => $request->query('nonce')])` (una clave por solicitud: dos pestañas no se pisan). Si es una redirección a otro origen (aprobación automática por `skipsAuthorization`), la convierte en `sso.continuar`.
  - `AprobacionIntermediaController@aprobar`: invoca `Laravel\Passport\Http\Controllers\ApproveAuthorizationController`, toma el `Location` de la respuesta, comprueba que lo que va antes del primer `?` sea IGUAL (`===`) a uno de los `redirect_uris` del cliente (si no, 400 `sso.solicitud-invalida`), escribe o actualiza `sso_consentimientos` y responde 200 con `sso.continuar`. `negar` hace lo mismo con `DenyAuthorizationController`, sin escribir consentimiento.
- Vistas `resources/views/sso/{consentimiento,continuar}.blade.php`; la de consentimiento se registra con `Passport::authorizationView('sso.consentimiento')`.
- `bootstrap/app.php:255-257`: `redirectGuestsTo` SIEMPRE devuelve una ruta: `route('ingresar')` cuando `$request->is('app', 'app/*', 'oauth/*', 'herramientas')` o cuando es `verificar-mfa` con un `url.intended` de este host cuyo camino empieza por `/oauth/` o es `/herramientas`; si no, la del panel. Además, en `withExceptions`: `$exceptions->render(fn (AuthenticationException $e, Request $r) => $r->is('oauth/userinfo', 'oauth/token') ? response()->json(['error' => 'invalid_token'], 401, ['WWW-Authenticate' => 'Bearer']) : null)` (no hay ruta `login`; devolver `null` en `redirectGuestsTo` daría 500).
- `app/Http/Middleware/TwoFactorAuthentication.php:54`: si la petición es GET y no espera JSON, `redirect()->guest(route('mfa.verify'))` (guarda `url.intended`); si no, igual que hoy.
- `app/Http/Middleware/AcotarVidaDeSesion.php:110-112`: la condición pasa a `$request->is('app', 'app/*', 'oauth/*', 'herramientas')` o `verificar-mfa` con `url.intended` del SSO (misma regla que `redirectGuestsTo`) y usa `redirect()->guest(route('ingresar'))->with('estado', $aviso)`.
- `app/Livewire/VerificarMfa.php:65-66` (`mount` sin usuario): misma regla; con `url.intended` del SSO va a `route('ingresar')`.
- `app/Livewire/VerificarMfa.php:240-242`: `$destino = session()->pull('url.intended')`; se usa solo si su esquema y su host coinciden con los de `config('app.url')`; si no, `$usuario->homePath()`. `$this->redirect($destino)`.
- `app/Http/Controllers/Cuenta/IngresoController.php:66-69`: guarda `session(['auth.momento' => now()->timestamp])` tras `regenerate()` y redirige con `redirect()->intended($intento->usuario->homePath())`.
- `app/Http/Middleware/CabecerasDeEndurecimiento.php:36-37`: respeta un valor previo SOLO si es más estricto (`X-Frame-Options: DENY`; `Referrer-Policy: no-referrer` o `same-origin`); cualquier otro valor previo se reemplaza por `SAMEORIGIN` y `strict-origin-when-cross-origin`. Casos nuevos en `tests/Feature/CabecerasDeEndurecimientoTest.php`: una ruta de prueba que pone `DENY`/`no-referrer` los conserva; una que pone `ALLOWALL`/`unsafe-url` termina en `SAMEORIGIN`/`strict-origin-when-cross-origin`.
- `tests/Feature/Sso/FlujoOidcTest.php`.

**Contrato:**
- **Scopes** (`Passport::tokensCan`): `openid`, `email`, `profile`, `hefesto.rol`.
- **Claims del `id_token`:** `iss=config('sso.emisor')`, `sub=users.sso_sub`, `aud=<client_id>`, `iat`, `exp=iat+300`, `auth_time`, `nonce` (solo en el canje del código), `amr`; `email` y `email_verified` con scope `email`; `name` con `profile`; `hefesto_roles` (solo `['fundador']` cuando corresponde) con `hefesto.rol`. Nada más: ni `id`, ni RUT, ni teléfono. Cabecera con `kid`.
- **Descubrimiento:** URL armadas con `config('sso.emisor')`, nunca con `route()`. Campos: `issuer`, `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, `jwks_uri`, `end_session_endpoint`, `response_types_supported=["code"]`, `grant_types_supported=["authorization_code","refresh_token"]`, `code_challenge_methods_supported=["S256"]`, `id_token_signing_alg_values_supported=["RS256"]`, `subject_types_supported=["public"]`, `scopes_supported`, `token_endpoint_auth_methods_supported=["client_secret_basic","client_secret_post"]`. Sin `backchannel_logout_supported` (llega en la Tarea 5).
- **JWKS:** solo la pública: `kty`, `use=sig`, `alg=RS256`, `kid`, `n`, `e`.
- **Userinfo:** con `auth:api`, los mismos claims según los scopes del token.
- **Consentimiento:** título «Next-IA quiere usar tu cuenta de Hefesto» con `$client->name` escapado; «Si lo permites, Next-IA podrá:» y según los scopes «Ver tu nombre y tu correo.», «Saber que eres fundador de Hefesto.», «Mantener tu sesión abierta mientras la uses, hasta 12 horas.»; «Next-IA nunca recibe tu contraseña ni tus códigos de verificación.»; «Te llevaremos a» y el host del `redirect_uri` en monoespaciada; botones «Permitir y continuar a {nombre}» (`<form method="POST">` con `@csrf`, `state`, `client_id` y `auth_token`) y «No permitir» (otro `<form method="POST">` con `@csrf`, `@method('DELETE')` y los mismos tres campos); sin logo del cliente.
- **Página intermedia (D5):** 200 con `sso.continuar`: `<meta http-equiv="refresh" content="0;url=…">` y el enlace «Continuar a {nombre}» a la URL de destino (con `code` y `state`, o `error=access_denied` y `state`), escapada con `e()`. Cabeceras `Cache-Control: no-store` y `Referrer-Policy: no-referrer`.

**Test** (primero), `tests/Feature/Sso/FlujoOidcTest.php`:

```php
<?php

use App\Livewire\VerificarMfa;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Laravel\Passport\ClientRepository;
use Lcobucci\JWT\Encoding\JoseEncoder;
use Lcobucci\JWT\Signer\Key\InMemory;
use Lcobucci\JWT\Signer\Rsa\Sha256;
use Lcobucci\JWT\Token\Parser;
use Lcobucci\JWT\Validation\Constraint\SignedWith;
use Lcobucci\JWT\Validation\Validator;
use Livewire\Livewire;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', true);
    config()->set('seguridad.ingreso_duracion_minima_us', 0);
    $this->llaves = ssoLlaves();
    $this->seed(RolesSeeder::class);
    $this->callback = 'https://app.next-ia.cl/auth/hefesto/callback';
    $this->cliente = app(ClientRepository::class)->createAuthorizationCodeGrantClient('Next-IA', [$this->callback], true);
    $this->fundador = User::factory()->create(['email' => 'f@ejemplo.cl', 'name' => 'Fundadora', 'password' => 'una-clave-larga-2026']);
    $this->fundador->assignRole('fundador');
    $this->url = '/oauth/authorize?'.http_build_query(ssoParametros($this->cliente->getKey(), $this->callback));
    $this->conSesion = fn () => $this->actingAs($this->fundador)
        ->withSession(['auth.two_factor_verified' => true, 'auth.two_factor_user' => $this->fundador->getKey(), 'auth.momento' => now()->timestamp]);
    $this->aprobarYCanjear = function () {
        ($this->conSesion)()->get($this->url)->assertOk();
        $r = $this->post('/oauth/authorize', ['state' => 'estado-123', 'client_id' => $this->cliente->getKey(), 'auth_token' => session('authToken')]);
        $r->assertOk();
        preg_match('/code=([^&"]+)&amp;state=estado-123/', $r->getContent(), $m);
        $codigo = urldecode(html_entity_decode($m[1]));

        return [$r, $this->postJson('/oauth/token', [
            'grant_type' => 'authorization_code', 'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
            'redirect_uri' => $this->callback, 'code' => $codigo, 'code_verifier' => ssoVerifier(),
        ]), $codigo];
    };
});

it('publica descubrimiento y JWKS sin cookie y con URLs del emisor', function () {
    $emisor = rtrim((string) config('app.url'), '/');
    config()->set('sso.emisor', $emisor);
    $r = $this->getJson('/.well-known/openid-configuration')->assertOk();

    expect($r->headers->get('Set-Cookie'))->toBeNull()
        ->and($r->headers->get('Cache-Control'))->toContain('public')
        ->and($r->json('issuer'))->toBe($emisor)
        ->and($r->json('authorization_endpoint'))->toStartWith($emisor.'/')
        ->and($r->json('jwks_uri'))->toBe($emisor.'/oauth/jwks')
        ->and($r->json('token_endpoint'))->toBe($emisor.'/oauth/token')
        ->and($r->json('userinfo_endpoint'))->toBe($emisor.'/oauth/userinfo')
        ->and($r->json('end_session_endpoint'))->toBe($emisor.'/oauth/logout')
        ->and($r->json('grant_types_supported'))->toBe(['authorization_code', 'refresh_token'])
        ->and($r->json('code_challenge_methods_supported'))->toBe(['S256']);

    $jwks = $this->getJson('/oauth/jwks')->assertOk();
    expect($jwks->headers->get('Set-Cookie'))->toBeNull()
        ->and($jwks->json('keys'))->toHaveCount(1)
        ->and($jwks->json('keys.0'))->toHaveKeys(['kty', 'kid', 'n', 'e'])->not->toHaveKey('d');
});

it('sin sesión manda al ingreso de clientes, no al del panel', function () {
    $this->get($this->url)->assertRedirect(route('ingresar'));
});

it('recorrido completo: ingreso, segundo factor y vuelta al authorize', function () {
    Notification::fake();
    $this->get($this->url)->assertRedirect(route('ingresar'));
    $esperado = \Illuminate\Http\Request::create($this->url)->fullUrl();
    $this->post(route('ingresar.intentar'), ['email' => 'f@ejemplo.cl', 'password' => 'una-clave-larga-2026'])
        ->assertRedirect($esperado);
    $this->get($this->url)->assertRedirect(route('mfa.verify'));

    $componente = Livewire::actingAs($this->fundador)->test(VerificarMfa::class);
    $codigo = (string) $this->fundador->fresh()->two_factor_code;

    $componente->set('code', $codigo)->call('verificar')->assertRedirect($esperado);
});

it('un invitado en /verificar-mfa que venía del SSO vuelve al ingreso de clientes', function () {
    $this->withSession(['url.intended' => \Illuminate\Http\Request::create($this->url)->fullUrl()])
        ->get(route('mfa.verify'))->assertRedirect(route('ingresar'));
});

it('el segundo factor no redirige a otro host aunque url.intended lo pida', function () {
    Notification::fake();
    $host = parse_url((string) config('app.url'), PHP_URL_HOST);
    session(['url.intended' => 'https://'.$host.'.evil.com/x']);

    $componente = Livewire::actingAs($this->fundador)->test(VerificarMfa::class);
    $componente->set('code', (string) $this->fundador->fresh()->two_factor_code)->call('verificar')
        ->assertRedirect($this->fundador->homePath());
});

it('una sesión vencida en /oauth vuelve al ingreso de clientes', function () {
    ($this->conSesion)()->withSession(['sesion.iniciada_en' => now()->subHours(13)->timestamp])
        ->get($this->url)->assertRedirect(route('ingresar'));
});

it('muestra el consentimiento con el host de destino y sin logo', function () {
    $html = ($this->conSesion)()->get($this->url)->assertOk()->getContent();

    expect($html)->toContain('Next-IA quiere usar tu cuenta de Hefesto')->toContain('app.next-ia.cl')
        ->toContain('Next-IA nunca recibe tu contraseña ni tus códigos de verificación.')
        ->not->toMatch('/<img[^>]+next-ia/i');
});

it('aprobar responde 200 con página intermedia sin caché ni referer, y el código sirve una vez', function () {
    [$r, $tokens, $codigo] = ($this->aprobarYCanjear)();

    expect($r->headers->get('Location'))->toBeNull()
        ->and($r->headers->get('Cache-Control'))->toContain('no-store')
        ->and($r->headers->get('Referrer-Policy'))->toBe('no-referrer');
    $tokens->assertOk();
    expect($tokens->json())->toHaveKeys(['access_token', 'refresh_token', 'id_token']);

    $c = ssoClaims($tokens->json('id_token'));
    expect($c['iss'])->toBe(config('sso.emisor'))
        ->and((array) $c['aud'])->toBe([(string) $this->cliente->getKey()])
        ->and($c['sub'])->toBe($this->fundador->sso_sub)
        ->and($c['nonce'])->toBe('nonce-456')
        ->and($c['hefesto_roles'])->toBe(['fundador'])
        ->and($c['amr'])->toBe(['pwd', 'otp'])
        ->and($c['exp']->getTimestamp() - $c['iat']->getTimestamp())->toBeLessThanOrEqual(300)
        ->and($c)->not->toHaveKey('id');

    $this->postJson('/oauth/token', [
        'grant_type' => 'authorization_code', 'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
        'redirect_uri' => $this->callback, 'code' => $codigo, 'code_verifier' => ssoVerifier(),
    ])->assertStatus(400);
});

it('la firma del id_token verifica con la llave pública y su kid es el del JWKS', function () {
    [, $tokens] = ($this->aprobarYCanjear)();
    $token = (new Parser(new JoseEncoder()))->parse($tokens->json('id_token'));

    expect((new Validator())->validate($token, new SignedWith(new Sha256(), InMemory::file($this->llaves.'/oauth-public.key'))))->toBeTrue()
        ->and($token->headers()->get('kid'))->toBe($this->getJson('/oauth/jwks')->json('keys.0.kid'));
});

it('el refresh rota y su id_token no trae nonce pero conserva auth_time', function () {
    [, $tokens] = ($this->aprobarYCanjear)();
    $original = ssoClaims($tokens->json('id_token'));
    $refresco = $this->postJson('/oauth/token', [
        'grant_type' => 'refresh_token', 'refresh_token' => $tokens->json('refresh_token'),
        'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
    ])->assertOk();

    $nuevo = ssoClaims($refresco->json('id_token'));
    expect($nuevo)->not->toHaveKey('nonce')
        ->and($nuevo['auth_time'])->toBe($original['auth_time']);
    $this->postJson('/oauth/token', [
        'grant_type' => 'refresh_token', 'refresh_token' => $tokens->json('refresh_token'),
        'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
    ])->assertStatus(400);
});

it('el código vence a los 60 segundos', function () {
    ($this->conSesion)()->get($this->url)->assertOk();
    $r = $this->post('/oauth/authorize', ['state' => 'estado-123', 'client_id' => $this->cliente->getKey(), 'auth_token' => session('authToken')]);
    preg_match('/code=([^&"]+)&amp;state=estado-123/', $r->getContent(), $m);
    $this->travel(61)->seconds();

    $this->postJson('/oauth/token', [
        'grant_type' => 'authorization_code', 'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
        'redirect_uri' => $this->callback, 'code' => urldecode(html_entity_decode($m[1])), 'code_verifier' => ssoVerifier(),
    ])->assertStatus(400);
});

it('un code_verifier equivocado no canjea el código', function () {
    ($this->conSesion)()->get($this->url)->assertOk();
    $r = $this->post('/oauth/authorize', ['state' => 'estado-123', 'client_id' => $this->cliente->getKey(), 'auth_token' => session('authToken')]);
    preg_match('/code=([^&"]+)&amp;state=estado-123/', $r->getContent(), $m);

    $this->postJson('/oauth/token', [
        'grant_type' => 'authorization_code', 'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
        'redirect_uri' => $this->callback, 'code' => urldecode(html_entity_decode($m[1])), 'code_verifier' => str_repeat('x', 64),
    ])->assertStatus(400);
});

it('con solo openid no viajan correo, nombre ni roles', function () {
    $this->url = '/oauth/authorize?'.http_build_query(ssoParametros($this->cliente->getKey(), $this->callback, ['scope' => 'openid']));
    [, $tokens] = ($this->aprobarYCanjear)();

    expect(ssoClaims($tokens->json('id_token')))->not->toHaveKeys(['email', 'name', 'hefesto_roles']);
    $this->getJson('/oauth/userinfo', ['Authorization' => 'Bearer '.$tokens->json('access_token')])->assertOk()
        ->assertJsonMissingPath('email')->assertJsonMissingPath('name')->assertJsonMissingPath('hefesto_roles');
});

it('el refresh se niega si ya no es fundador o si ahora tiene acceso al panel', function (string $cambio) {
    [, $tokens] = ($this->aprobarYCanjear)();
    // Sin nadie autenticado: el candado de GuardaDeRolAdministrador (app/Support/GuardaDeRolAdministrador.php:46-58)
    // rechaza dar super_admin si quien actúa no lo es.
    \Illuminate\Support\Facades\Auth::logout();
    app('auth')->forgetGuards();
    $cambio === 'sin rol' ? $this->fundador->removeRole('fundador') : $this->fundador->assignRole('super_admin');

    $this->postJson('/oauth/token', [
        'grant_type' => 'refresh_token', 'refresh_token' => $tokens->json('refresh_token'),
        'client_id' => $this->cliente->getKey(), 'client_secret' => $this->cliente->plainSecret,
    ])->assertStatus(400);
    expect(\Illuminate\Support\Facades\DB::table('oauth_access_tokens')->where('user_id', $this->fundador->id)->where('revoked', false)->count())->toBe(0);
})->with(['sin rol', 'con panel']);

it('el consentimiento se recuerda aunque los tokens hayan vencido', function () {
    ($this->aprobarYCanjear)();
    $this->travel(20)->minutes();

    $r = ($this->conSesion)()->get($this->url);
    $r->assertOk()->assertDontSee('Next-IA quiere usar tu cuenta de Hefesto');
    expect($r->getContent())->toMatch('/code=[^&"]+&amp;state=estado-123/');
});

it('userinfo respeta los scopes y rechaza tokens ausentes o revocados', function () {
    [, $tokens] = ($this->aprobarYCanjear)();
    $acceso = $tokens->json('access_token');

    $info = $this->getJson('/oauth/userinfo', ['Authorization' => 'Bearer '.$acceso])->assertOk()
        ->assertJsonPath('sub', $this->fundador->sso_sub)->assertJsonPath('email', 'f@ejemplo.cl')
        ->assertJsonPath('hefesto_roles', ['fundador'])
        ->assertJsonMissingPath('id');
    expect($info->headers->get('Cache-Control'))->toContain('no-store');

    app('auth')->forgetGuards();
    $this->getJson('/oauth/userinfo')->assertStatus(401);
    app('auth')->forgetGuards();
    $this->get('/oauth/userinfo')->assertStatus(401);

    $this->fundador->tokens()->update(['revoked' => true]);
    app('auth')->forgetGuards();
    $this->getJson('/oauth/userinfo', ['Authorization' => 'Bearer '.$acceso])->assertStatus(401);
});
```

Ajustes permitidos: si la marca de la sesión acotada no es `sesion.iniciada_en`, se usa la clave real de `AcotarVidaDeSesion.php`; si `lcobucci` devuelve `aud` como string, se compara con el string. Las aserciones no cambian.

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 3 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/FlujoOidcTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde: `bash $S/verificar.sh hefesto-sso-oidc 3 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`

## Tarea 4: defensas del endpoint de autorización y del token

**Archivos:**
- `app/Http/Middleware/ExigirPkce.php` y `app/Http/Middleware/SoloFundadoresSso.php` (lógica real de los alias).
- Vista `resources/views/sso/solicitud-invalida.blade.php`.
- `AutorizacionController`, `AprobacionIntermediaController` y `HerramientasController` ponen `X-Frame-Options: DENY` (`CabecerasDeEndurecimiento` ya respeta cabeceras puestas desde la Tarea 3).
- `tests/Feature/Sso/DefensasDelSsoTest.php`.

**Contrato:**
- **Solicitudes inválidas** (en `ExigirPkce`, antes de `SoloFundadoresSso`): 400 con `sso.solicitud-invalida`, **nunca** con `Location`, cuando el `client_id` no existe; el `redirect_uri` no coincide **exactamente** con uno de los del cliente; falta `code_challenge` o `code_challenge_method !== 'S256'`; falta `nonce` con scope `openid`; `nonce` o `state` de más de 255 caracteres. Textos: «No pudimos completar el ingreso», «El enlace que te trajo aquí no es válido o ya venció. Vuelve a la herramienta que estabas usando y entra otra vez desde su botón de ingreso.» y «Si vuelve a pasar, escríbenos y menciona esta referencia:» más un id opaco de 12 caracteres que va al log con el motivo, sin el `redirect_uri` recibido.
- **`SoloFundadoresSso`**, en `/oauth/authorize` (GET, POST, DELETE) y `/herramientas`. Rechaza si:
  - el usuario no es fundador (con `solo_fundadores=true`);
  - `$user->canAccessPanel(Filament::getPanel('admin'))` (D4, aunque la sesión venga de `/admin`);
  - la sesión no tiene `auth.momento` (no entró por `/ingresar`).

  En `GET /oauth/authorize` el rechazo es 302 al `redirect_uri` ya validado con `error=access_denied&state=…`. En `POST`/`DELETE /oauth/authorize` (un formulario no puede redirigir a otro origen por `form-action 'self'`) el rechazo es 200 con `sso.continuar` hacia `error=access_denied&state=…`, tomando `redirect_uri` y `state` de `session('authRequest')`; sin esa sesión, 400 `sso.solicitud-invalida`. En `/herramientas`, 403.
- **Límites de `/oauth/token`** (registrados en la Tarea 1): 10/min por cliente+IP y 30/min por IP.
- `login_hint` se ignora.

**Test** (primero), `tests/Feature/Sso/DefensasDelSsoTest.php`:

```php
<?php

use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;
use Laravel\Passport\ClientRepository;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', true);
    ssoLlaves();
    $this->seed(RolesSeeder::class);
    $this->callback = 'https://app.next-ia.cl/auth/hefesto/callback';
    $this->cliente = app(ClientRepository::class)->createAuthorizationCodeGrantClient('Next-IA', [$this->callback], true);
    $this->usuario = User::factory()->create();
    $this->sesion = fn () => ['auth.two_factor_verified' => true, 'auth.two_factor_user' => $this->usuario->getKey(), 'auth.momento' => now()->timestamp];
    $this->params = ssoParametros($this->cliente->getKey(), $this->callback, ['scope' => 'openid email', 'state' => 's', 'nonce' => 'n']);
});

it('nunca redirige a un redirect_uri no registrado, sea o no fundador', function (bool $fundador, array $cambio) {
    if ($fundador) {
        $this->usuario->assignRole('fundador');
    }
    $r = $this->actingAs($this->usuario)->withSession(($this->sesion)())
        ->get('/oauth/authorize?'.http_build_query(array_merge($this->params, $cambio)));

    $r->assertStatus(400)->assertSee('No pudimos completar el ingreso');
    expect($r->headers->get('Location'))->toBeNull()
        ->and($r->getContent())->not->toContain('evil.example');
})->with([true, false])->with([
    'host ajeno' => [['redirect_uri' => 'https://evil.example/cb']],
    'subruta' => [['redirect_uri' => 'https://app.next-ia.cl/auth/hefesto/callback/../x']],
    'prefijo' => [['redirect_uri' => 'https://app.next-ia.cl/auth/hefesto/callbackx']],
    'cliente inexistente' => [['client_id' => '00000000-0000-0000-0000-000000000000', 'redirect_uri' => 'https://evil.example/cb']],
]);

it('exige PKCE S256 y nonce', function (array $cambio) {
    $this->usuario->assignRole('fundador');
    $r = $this->actingAs($this->usuario)->withSession(($this->sesion)())
        ->get('/oauth/authorize?'.http_build_query(array_filter(array_merge($this->params, $cambio), fn ($v) => $v !== null)));

    $r->assertStatus(400)->assertSee('No pudimos completar el ingreso');
    expect($r->headers->get('Location'))->toBeNull();
})->with([
    'sin challenge' => [['code_challenge' => null, 'code_challenge_method' => null]],
    'plain' => [['code_challenge_method' => 'plain']],
    'sin nonce' => [['nonce' => null]],
    'nonce larguísimo' => [['nonce' => str_repeat('n', 256)]],
    'state larguísimo' => [['state' => str_repeat('s', 256)]],
]);

it('sin la marca del segundo factor no autoriza', function () {
    $this->usuario->assignRole('fundador');
    $this->actingAs($this->usuario)->withSession(['auth.momento' => now()->timestamp])
        ->get('/oauth/authorize?'.http_build_query($this->params))
        ->assertRedirect(route('mfa.verify'));
});

it('un no fundador recibe access_denied solo en el redirect registrado', function () {
    $r = $this->actingAs($this->usuario)->withSession(($this->sesion)())->get('/oauth/authorize?'.http_build_query($this->params));

    expect($r->headers->get('Location'))->toStartWith($this->callback.'?')
        ->toContain('error=access_denied')->toContain('state=s');
});

it('un fundador con acceso al panel no usa el SSO aunque traiga sesión (D4)', function () {
    $this->usuario->assignRole(['fundador', 'super_admin']);
    $r = $this->actingAs($this->usuario)->withSession(($this->sesion)())
        ->get('/oauth/authorize?'.http_build_query($this->params));

    expect($r->headers->get('Location'))->toContain('error=access_denied');
});

it('un fundador cuya sesión no entró por /ingresar recibe access_denied', function () {
    $this->usuario->assignRole('fundador');
    $r = $this->actingAs($this->usuario)
        ->withSession(['auth.two_factor_verified' => true, 'auth.two_factor_user' => $this->usuario->getKey()])
        ->get('/oauth/authorize?'.http_build_query($this->params));

    expect($r->headers->get('Location'))->toContain('error=access_denied');
});

it('aprobar con el rol ya quitado no emite código', function () {
    $this->usuario->assignRole('fundador');
    $this->actingAs($this->usuario)->withSession(($this->sesion)())->get('/oauth/authorize?'.http_build_query($this->params))->assertOk();
    $this->usuario->removeRole('fundador');

    $r = $this->post('/oauth/authorize', ['state' => 's', 'client_id' => $this->cliente->getKey(), 'auth_token' => session('authToken')]);
    $r->assertOk();
    expect($r->headers->get('Location'))->toBeNull()
        ->and($r->getContent())->toContain('error=access_denied')->toContain('state=s')->not->toMatch('/code=/')
        ->and(\Illuminate\Support\Facades\DB::table('oauth_auth_codes')->count())->toBe(0);
});

it('limita el endpoint de token por cliente y por IP, con los topes exactos', function () {
    $pedir = fn (string $ip, string $cliente) => $this->withServerVariables(['REMOTE_ADDR' => $ip])
        ->postJson('/oauth/token', ['grant_type' => 'authorization_code', 'client_id' => $cliente, 'code' => 'x']);

    foreach (range(1, 9) as $i) {
        $pedir('203.0.113.5', $this->cliente->getKey());
    }
    expect($pedir('203.0.113.5', $this->cliente->getKey())->status())->not->toBe(429);
    expect($pedir('203.0.113.5', $this->cliente->getKey())->status())->toBe(429);

    foreach (range(1, 29) as $i) {
        $pedir('203.0.113.9', (string) Str::uuid());
    }
    expect($pedir('203.0.113.9', (string) Str::uuid())->status())->not->toBe(429);
    expect($pedir('203.0.113.9', (string) Str::uuid())->status())->toBe(429);
});

it('la autorización no se puede enmarcar y el resto del sitio sigue en SAMEORIGIN', function () {
    $this->usuario->assignRole('fundador');
    $this->actingAs($this->usuario)->withSession(($this->sesion)())->get('/oauth/authorize?'.http_build_query($this->params))
        ->assertHeader('X-Frame-Options', 'DENY');
    $this->get(route('ingresar'))->assertHeader('X-Frame-Options', 'SAMEORIGIN');
});
```

Si `withServerVariables` no cambia la IP que ve `LlaveDeConexion` (proxies de confianza), se usa el mecanismo que use `tests/Feature/Auth` para fijar la IP; las aserciones no cambian.

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 4 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/DefensasDelSsoTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde: `bash $S/verificar.sh hefesto-sso-oidc 4 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`

## Tarea 5: cierre de sesión único y revocación

**Archivos:**
- `app/Http/Controllers/Sso/CierreDeSesionController.php` y vista `resources/views/sso/confirmar-cierre.blade.php`.
- `app/Jobs/AvisarCierreDeSesionSso.php` (ShouldQueue) y `app/Sso/EmisorDeLogoutToken.php`.
- `app/Sso/RevocadorSso.php`: `revocarTodo(User $u): void`, en este orden: (1) si `request()->attributes` ya tiene la marca `sso.revocado.<id>`, no hace nada (idempotente por petición: un reset de clave dispara `PasswordReset` y también `updated`); (2) calcula los destinatarios del back-channel ANTES de borrar nada; (3) revoca access y refresh tokens y los códigos pendientes (`oauth_auth_codes.revoked = true`), borra `sso_codigos`, `sso_consentimientos` y `sso_sesiones` del usuario; (4) despacha el back-channel a los destinatarios calculados en (2): SOLO los clientes que tengan `backchannel_logout_uri` **y** (tokens de ese usuario **o** fila suya en `sso_consentimientos`). A un cliente sin relación con el usuario no se le envía su `sub` (minimización, Ley 21.719).
- `App\Models\Pivots\AsignacionDeRol`: en `created`, si el usuario ahora `canAccessPanel(admin)`, `revocarTodo` (D4).
- `app/Listeners/RevocarTokensSso.php`: escucha SOLO `Illuminate\Auth\Events\PasswordReset` y llama a `revocarTodo`. **No** escucha `Logout`: la revocación por cierre la hace el controlador de forma explícita.
- `App\Models\User`: en `updated`, si `wasChanged('password')`, `revocarTodo`; en `anonimizar()` (`:109-132`), `revocarTodo` antes de borrar datos.
- `App\Models\Pivots\AsignacionDeRol`: en `deleted`, si el rol quitado es `fundador`, `revocarTodo`.
- Descubrimiento: agregar `backchannel_logout_supported=true`.
- `tests/Feature/Sso/CierreDeSesionSsoTest.php`.
- **No se toca** `RecuperacionDeClaveController.php` (ya dispara `PasswordReset`, :158).

**Contrato:**
- **`GET /oauth/logout?id_token_hint&post_logout_redirect_uri&state`** actúa sin confirmación solo si TODO se cumple: firma del hint válida (vencido aceptado), `Auth::user()?->sso_sub === sub(hint)` e `iat(hint) >= now() - 12 h`. Entonces:
  1. `revocarTodo(usuario)`;
  2. `Auth::logout()`, `invalidate()`, `regenerateToken()`;
  3. redirige solo si `post_logout_redirect_uri` es exactamente el registrado en `sso_clientes` para el `aud` del hint, agregando `state=<state>` (codificado) solo si vino `state`, con `?` o con `&` si el URI registrado ya trae query; si no, muestra «Cerraste sesión en Hefesto.».

  En cualquier otro caso (sin hint, firma inválida, otro usuario, hint viejo, sin sesión): **no cierra** y muestra `sso.confirmar-cierre` con un formulario POST con CSRF a `/oauth/logout` («¿Cerrar tu sesión en Hefesto?»).
- **`POST /oauth/logout`** (CSRF de `web`): con sesión, `revocarTodo`, cierra la sesión y muestra «Cerraste sesión en Hefesto.»; sin sesión, solo muestra esa vista.
- **El job:** `Http::timeout(5)->withoutRedirecting()->asForm()->post($uriDelRegistro, ['logout_token' => $jwt])`; solo `https://`; destino SOLO desde `sso_clientes`. `logout_token`: `iss`, `aud`, `iat`, `jti` único, `sub`, `events={"http://schemas.openid.net/event/backchannel-logout":{}}`; sin `nonce`.

**Test** (primero), `tests/Feature/Sso/CierreDeSesionSsoTest.php`:

```php
<?php

use App\Jobs\AvisarCierreDeSesionSso;
use App\Models\User;
use App\Sso\EmisorDeIdToken;
use App\Sso\EmisorDeLogoutToken;
use Database\Seeders\RolesSeeder;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Queue;
use Laravel\Passport\ClientRepository;
use Laravel\Passport\Passport;

uses(RefreshDatabase::class);

beforeEach(function () {
    ssoLlaves();
    $this->seed(RolesSeeder::class);
    $this->cliente = app(ClientRepository::class)->createAuthorizationCodeGrantClient('Next-IA', ['https://app.next-ia.cl/auth/hefesto/callback'], true);
    DB::table('sso_clientes')->insert([
        'client_id' => $this->cliente->getKey(), 'post_logout_redirect_uri' => 'https://app.next-ia.cl/',
        'backchannel_logout_uri' => 'https://app.next-ia.cl/auth/hefesto/backchannel', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $this->usuario = User::factory()->create();
    $this->usuario->assignRole('fundador');
    $this->token = fn (string $id, ?User $u = null) => Passport::token()->forceFill([
        'id' => $id, 'user_id' => ($u ?? $this->usuario)->id, 'client_id' => $this->cliente->getKey(),
        'scopes' => [], 'revoked' => false, 'expires_at' => now()->addMinutes(5),
    ])->save();
    $this->hintDe = fn (User $u) => app(EmisorDeIdToken::class)->emitir($u, (string) $this->cliente->getKey(), ['openid'], null, now()->timestamp, ['pwd']);
});

it('con id_token_hint válido del mismo usuario cierra, revoca, avisa y redirige solo al URI registrado', function () {
    Queue::fake();
    ($this->token)('t1');

    $this->actingAs($this->usuario)
        ->get('/oauth/logout?'.http_build_query(['id_token_hint' => ($this->hintDe)($this->usuario), 'post_logout_redirect_uri' => 'https://app.next-ia.cl/', 'state' => 'vuelta-1']))
        ->assertRedirect('https://app.next-ia.cl/?state=vuelta-1');
    $this->assertGuest();
    Queue::assertPushed(AvisarCierreDeSesionSso::class);
    expect(Passport::token()->find('t1')->revoked)->toBeTrue();
});

it('con un post_logout_redirect_uri ajeno cierra y revoca, pero no redirige', function () {
    Queue::fake();
    ($this->token)('t1');

    $this->actingAs($this->usuario)
        ->get('/oauth/logout?'.http_build_query(['id_token_hint' => ($this->hintDe)($this->usuario), 'post_logout_redirect_uri' => 'https://evil.example/']))
        ->assertOk()->assertSee('Cerraste sesión en Hefesto.');
    $this->assertGuest();
    expect(Passport::token()->find('t1')->revoked)->toBeTrue();
});

it('sin hint, con firma alterada o con el hint de otra persona, no cierra y pide confirmación', function (string $caso) {
    $otro = User::factory()->create();
    $hint = match ($caso) {
        'sin hint' => null,
        'firma alterada' => substr(($this->hintDe)($this->usuario), 0, -4).'AAAA',
        'otra persona' => ($this->hintDe)($otro),
    };
    ($this->token)('t9');

    $this->actingAs($this->usuario)->get('/oauth/logout'.($hint === null ? '' : '?id_token_hint='.$hint))
        ->assertOk()->assertSee('¿Cerrar tu sesión en Hefesto?')->assertSee('name="_token"', false);
    $this->assertAuthenticatedAs($this->usuario);
    expect(Passport::token()->find('t9')->revoked)->toBeFalse();
})->with(['sin hint', 'firma alterada', 'otra persona']);

it('el job no sigue redirecciones y manda un logout_token completo sin nonce', function () {
    Http::preventStrayRequests();
    Http::fake(['https://app.next-ia.cl/*' => Http::response('', 302, ['Location' => 'http://169.254.169.254/'])]);

    (new AvisarCierreDeSesionSso((string) $this->cliente->getKey(), $this->usuario->sso_sub))->handle(app(EmisorDeLogoutToken::class));

    Http::assertSentCount(1);
    Http::assertSent(function ($request) {
        parse_str($request->body(), $cuerpo);
        $c = ssoClaims($cuerpo['logout_token']);

        return $request->url() === 'https://app.next-ia.cl/auth/hefesto/backchannel'
            && $c['iss'] === config('sso.emisor') && in_array((string) $this->cliente->getKey(), (array) $c['aud'], true)
            && $c['sub'] === $this->usuario->sso_sub && ! empty($c['jti'])
            && ! array_key_exists('nonce', $c)
            && array_key_exists('http://schemas.openid.net/event/backchannel-logout', (array) $c['events']);
    });
    Http::assertNotSent(fn ($r) => str_contains($r->url(), '169.254'));
});

it('revocan los tokens: restablecer la clave, cambiarla, quitar el rol y anonimizar', function (string $via) {
    Queue::fake();
    ($this->token)('tr');
    $this->ajeno = app(ClientRepository::class)->createAuthorizationCodeGrantClient('Otro', ['https://otro.ejemplo.cl/cb'], true);
    DB::table('sso_clientes')->insert([
        'client_id' => $this->ajeno->getKey(), 'backchannel_logout_uri' => 'https://otro.ejemplo.cl/bc', 'created_at' => now(), 'updated_at' => now(),
    ]);
    DB::table('oauth_auth_codes')->insert([
        'id' => 'cod-1', 'user_id' => $this->usuario->id, 'client_id' => $this->cliente->getKey(),
        'scopes' => '[]', 'revoked' => false, 'expires_at' => now()->addMinute(),
    ]);

    match ($via) {
        'reset' => event(new PasswordReset($this->usuario)),
        'cambio' => $this->usuario->update(['password' => 'otra-clave-larga-2026']),
        'rol' => $this->usuario->removeRole('fundador'),
        'anonimizar' => $this->usuario->anonimizar(),
    };

    expect(Passport::token()->find('tr')->revoked)->toBeTrue()
        ->and(DB::table('oauth_auth_codes')->where('id', 'cod-1')->value('revoked'))->toBeTruthy();
    Queue::assertPushed(AvisarCierreDeSesionSso::class, fn ($job) => $job->clientId === (string) $this->cliente->getKey());
    Queue::assertNotPushed(AvisarCierreDeSesionSso::class, fn ($job) => $job->clientId === (string) $this->ajeno->getKey());
})->with(['reset', 'cambio', 'rol', 'anonimizar']);

it('avisa al cliente que solo tiene consentimiento, y una sola vez por petición', function () {
    Queue::fake();
    DB::table('sso_consentimientos')->insert([
        'user_id' => $this->usuario->id, 'client_id' => $this->cliente->getKey(), 'scopes' => '["openid"]', 'created_at' => now(), 'updated_at' => now(),
    ]);
    event(new PasswordReset($this->usuario));
    $this->usuario->update(['password' => 'otra-clave-larga-2026']);

    Queue::assertPushed(AvisarCierreDeSesionSso::class, 1);
});

it('dar acceso al panel a un fundador revoca sus tokens (D4)', function () {
    Queue::fake();
    ($this->token)('tp');
    \Illuminate\Support\Facades\Auth::logout();
    app('auth')->forgetGuards();
    $this->usuario->assignRole('super_admin');

    expect(Passport::token()->find('tp')->revoked)->toBeTrue();
});
```

Ajustes permitidos: si la migración de Passport 13 exige otras columnas en `oauth_access_tokens` u `oauth_auth_codes`, se ajusta SOLO la lista del `forceFill` o del `insert`. El job expone `public readonly string $clientId`.

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 5 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/CierreDeSesionSsoTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde: `bash $S/verificar.sh hefesto-sso-oidc 5 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`

## Tarea 6: selector de herramientas, línea de destino en el ingreso y D4 en `/ingresar`

**Archivos:**
- `app/Http/Controllers/Sso/HerramientasController.php` y vista `resources/views/sso/herramientas.blade.php`.
- `config/sso.php`: lista `herramientas`.
- `app/Models/User.php:80-87`: `homePath()` devuelve `route('sso.herramientas', [], false)` para un fundador sin acceso al panel.
- `resources/views/cuenta/ingresar.blade.php`: línea de destino.
- `tests/Feature/Sso/HerramientasTest.php`.

**Contrato:**
- `config('sso.herramientas')`: Next-IA (`env('SSO_URL_NEXTIA', 'https://next-ia.cl')`), Next-IA Sitios (`https://sitios.next-ia.cl`), Consola de operación (`/consola`) y Panel de administración (`/admin`, `requiere_vpn=true`). URL desde la configuración, nunca del request.
- Vista: «Elige una herramienta», «Ingresaste como {correo enmascarado}, fundador.», una fila por herramienta con nombre, descripción, host en monoespaciada y «Continuar a {nombre}»; distintivo «Requiere VPN» en texto; formulario «Cerrar sesión» (POST `/oauth/logout`, CSRF) y «Cierra la sesión aquí, en Next-IA y en Next-IA Sitios a la vez.». Correo enmascarado: primera letra + `•••••` + `@dominio`.
- Ingreso: si `session('url.intended')` empieza por `url('/oauth/authorize').'?'` y su `client_id` existe, arriba del formulario va «Después de ingresar vuelves a {nombre del cliente}.», escapado y sin logo. Si no, nada.
- D4 en `/ingresar`: `AutenticadorDeClientes.php:128` no cambia.

**Test** (primero), `tests/Feature/Sso/HerramientasTest.php`:

```php
<?php

use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Passport\ClientRepository;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    config()->set('seguridad.ingreso_duracion_minima_us', 0);
    ssoLlaves();
    $this->seed(RolesSeeder::class);
});

it('el fundador ve el selector con las cuatro herramientas y su correo enmascarado', function () {
    $f = User::factory()->create(['email' => 'fundadora@ejemplo.cl']);
    $f->assignRole('fundador');

    $html = $this->actingAs($f)->withSession(['auth.momento' => now()->timestamp])
        ->get(route('sso.herramientas'))->assertOk()->getContent();

    expect($html)->toContain('Elige una herramienta')->toContain('Continuar a Next-IA')
        ->toContain('Continuar a Next-IA Sitios')->toContain('sitios.next-ia.cl')
        ->toContain('Requiere VPN')->toContain('f•••••@ejemplo.cl')->not->toContain('fundadora@ejemplo.cl');
});

it('quien no es fundador no ve el selector', function () {
    $this->actingAs(User::factory()->create())->withSession(['auth.momento' => now()->timestamp])
        ->get(route('sso.herramientas'))->assertForbidden();
});

it('el fundador que ingresa directo llega al selector', function () {
    $f = User::factory()->create(['email' => 'f@ejemplo.cl', 'password' => 'una-clave-larga-2026']);
    $f->assignRole('fundador');

    $this->post(route('ingresar.intentar'), ['email' => 'f@ejemplo.cl', 'password' => 'una-clave-larga-2026'])
        ->assertRedirect(route('sso.herramientas'));
});

it('un super_admin fundador no entra por la puerta pública (D4)', function () {
    $f = User::factory()->create(['email' => 'sa@ejemplo.cl', 'password' => 'una-clave-larga-2026']);
    $f->assignRole(['fundador', 'super_admin']);

    $this->post(route('ingresar.intentar'), ['email' => 'sa@ejemplo.cl', 'password' => 'una-clave-larga-2026'])
        ->assertSessionHasErrors(['email' => 'Correo o contraseña incorrectos.']);
    $this->assertGuest();
});

it('el ingreso muestra el destino escapado cuando viene de un authorize real', function () {
    $cliente = app(ClientRepository::class)->createAuthorizationCodeGrantClient('Next-IA <script>x</script>', ['https://app.next-ia.cl/cb'], true);

    $html = $this->withSession(['url.intended' => url('/oauth/authorize').'?client_id='.$cliente->getKey()])
        ->get(route('ingresar'))->getContent();

    expect($html)->toContain('Después de ingresar vuelves a Next-IA &lt;script&gt;')->not->toContain('<script>x</script>');
});

it('sin authorize, o con un cliente inexistente, no muestra destino', function (string $intended) {
    $this->withSession(['url.intended' => $intended])->get(route('ingresar'))->assertDontSee('Después de ingresar vuelves a');
})->with([fn () => url('/oauth/authorize').'?client_id=desconocido', fn () => url('/app/mi-sistema')]);
```

**Verificación:**
- Rojo: `bash $S/verificar.sh hefesto-sso-oidc 6 --rojo 'tools/dev/test-aislado.sh sso-oidc tests/Feature/Sso/HerramientasTest.php 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ failed" /tmp/sso.log'`
- Verde, suite completa: `bash $S/verificar.sh hefesto-sso-oidc 6 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`

## Tarea final

- `bash $S/verificar.sh hefesto-sso-oidc final 'tools/dev/test-aislado.sh sso-oidc 2>&1 | tee /tmp/sso.log; ! grep -qE "[0-9]+ (failed|warnings?)" /tmp/sso.log && grep -qE "[0-9]+ passed" /tmp/sso.log && [ "$(grep -oE "[0-9]+ skipped" /tmp/sso.log | grep -oE "^[0-9]+" || echo 0)" -le "$(cat .superpowers/minimax/hefesto-sso-oidc/linea-base-saltados.txt)" ]'`
- `bash $S/verificar.sh hefesto-sso-oidc final 'vendor/bin/pint --format agent $(git diff --name-only --diff-filter=AM origin/develop -- "*.php") && git diff --exit-code -- "*.php"'`
- `bash $S/verificar.sh hefesto-sso-oidc final 'composer audit'`
- `bash $S/verificar.sh hefesto-sso-oidc final 'red-team-fuzzer .'`
- `bash $S/verificar.sh hefesto-sso-oidc final 'universal-pattern-detector --with-semgrep .'`
- PHPStan nivel 8 y las suites en GitHub: el coordinador, con `ci-github.sh`, al publicar.
- Al terminar: `git checkout -- resources/js/consola/types/typescript-transformer-manifest.json` si cambió. Nada de push.

## Fuera de alcance

- **Prerrequisito de despliegue que decide César (D12):** hoy `SoloPorVpn` y `SoloHostDelPortal` dejan `/oauth/*`, `/.well-known/openid-configuration`, `/ingresar`, `/verificar-mfa`, `/livewire/*` y `/herramientas` fuera del alcance de Next-IA y de los navegadores públicos. Qué rutas se abren, con qué vhost y bajo qué host vive el emisor (que debe ser el de `APP_URL`) se decide antes de desplegar; el constructor no toca `SoloPorVpn`, `SoloHostDelPortal`, `config/portal.php` ni el `.env`.
- El cliente OIDC en `next-ia/filament-admin` (sin remoto, D6): plan aparte `next-ia-sso-cliente`.
- Registrar Next-IA Sitios como cliente (con el comando, cuando el sitio exista).
- Hashear `two_factor_code` (R7 de la spec).
- Abrir el SSO a quien no sea fundador y la política de privacidad de los claims (D7). Cerrar `/registro` (D8). Cambiar `form-action`.
- Crear llaves de producción, registrar clientes reales, push, PR, merge o despliegue.

PLAN_LISTO
