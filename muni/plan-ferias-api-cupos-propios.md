# Plan

Repo: `ferias-api-graneros` (municipal). Worktree: `/tmp/ai-worktrees/ferias-api-graneros-claude-cupos-propios`.
Rama: `bugfix/claude-cupos-propios-20261121`, que sale de `origin/develop` (`bbb14d1`). Slug: `cupos-propios`.
Stack confirmado en `composer.json`: PHP ^8.5, Laravel ^13, Sanctum ^4.2, Livewire 4 (vía Filament ^5.10), Pest ^4.7, Larastan ^3.10 y Pint ^1.13.

## Diagnóstico

**Los números de línea del encargo eran del checkout principal.** `/home/cesar/Dev/muni/ferias-api-graneros` está en `bugfix/minimax-strix-2026-10-27` (`742987a`, 6-nov). En esa copia, `routes/ferias.php:72/79/83/91` todavía tenían `throttle:10,1` y `throttle:60,1` sin nombre. En `develop` ese defecto ya está corregido:

- La confirmación (`routes/ferias.php:97`, `:104`, `:130`, `:137`, `:141`, `:242`) usa `throttle:ferias-confirmacion`.
- El catálogo (`:145`, `:164`, `:221`) usa `throttle:ferias-catalogo`.
- `auth/exchange` (`:192`) usa `throttle:ferias-auth`.

Esos limitadores con nombre están en `app/Providers/AppServiceProvider.php:556-561` y `:621-632`. Cada clave lleva el nombre del limitador y la huella HMAC de la IP. Además, Laravel separa por nombre a todo limitador con nombre: en `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:134` la clave es `md5($limiterName.$limit->key)`. Navegar el catálogo ya NO agota la confirmación ni el intercambio. Esas rutas no se tocan.

**Lo que sigue roto en `develop`: tres `throttle:N,M` numéricos sin prefijo.**

| Dónde | Middleware | Cupo |
|---|---|---|
| `routes/ferias.php:256` (aviso de asignación, fuera del modo legado) | `'throttle:10,1'` | 10/min |
| `routes/ferias.php:432` (grupo de configuración de una feria, 4 rutas) | `'throttle:30,1'` | 30/min |
| `app/Providers/AppServiceProvider.php:429` (subida temporal de Livewire del panel) | `'throttle:60,1'` | 60/min |

`ThrottleRequests.php:85-105` arma la clave numérica así: `$prefix.$this->resolveRequestSignature($request)`. Con usuario autenticado, `:224-233` la deja en `sha1($user->getAuthIdentifier())`. Sin el tercer parámetro, el prefijo queda vacío y los tres comparten **el mismo cubo por id**:

- La identidad de la API (`FirebaseIdentity`) que lee diez veces la configuración agota los 10 avisos de asignación de ese minuto. Además, cada aviso le gasta cupo a la configuración.
- `FirebaseIdentity` (Sanctum) y `User` (panel, guard `web`) son tablas distintas con ids enteros que se repiten. Un funcionario del panel con `users.id = N` que sube 30 archivos deja sin configuración a la identidad de la API con `firebase_identities.id = N`, porque los dos dan `sha1("N")`.

Lo comprobé imprimiendo `gatherRouteMiddleware()` con la app arrancada. **El middleware de autenticación corre antes que el throttle**: Laravel ordena por `middlewarePriority`. En `ferias.configuracion.mostrar` el orden real es `Authenticate:sanctum` → `ThrottleRequests:ferias-publico` → `ThrottleRequests:30,1`. En `livewire.upload-file` es `Authenticate` → `ThrottleRequests:60,1`. Así que en los tres casos `$request->user()` ya está resuelto y la clave es siempre la del id.

Arreglo: un prefijo propio como tercer parámetro, con los mismos números: `throttle:10,1,ferias-notificar`, `throttle:30,1,ferias-configuracion` y `throttle:60,1,livewire-subida`. Con tres parámetros, `ThrottleRequests::handle` no busca un limitador con nombre (`func_num_args() === 3` falla) y sigue el camino numérico con su prefijo. La configuración sigue con un cupo de grupo (30/min entre sus 4 rutas), como hoy.

**IP real y proxies.** La cadena es Cloudflare → Caddy del host → contenedor:

- Caddy (`deploy/Caddyfile.ferias-api:19-49`) solo acepta `CF-Connecting-IP` desde los rangos de Cloudflare (`client_ip_headers CF-Connecting-IP`). Hacia la app la borra (`header_up -CF-Connecting-IP`) y pone `X-Forwarded-For`.
- La app confía solo en `TRUSTED_PROXIES`: `config/proxies.php:42` con `VariableDeEntorno::lista`, vacía por omisión, la que falla cerrado.
- `ProxiesDeConfianza::comprobar()` y `::cerrarCaidas()` (`AppServiceProvider.php:394-396`) rechazan en producción `*` y los rangos de más de /16, y solo aceptan `X-Forwarded-For` y `-Proto`.
- La isla fija la lista en `deploy/isla-ferias-api.sh:417`: dieciséis /16 de Docker más `127.0.0.1` (`README-despliegue.md:405-427`).
- `App\Ferias\IpDelVisitante::de()` usa `$request->ip()` (y el /64 en IPv6), ya resuelto por TrustProxies.

Este arreglo no depende de la IP: los tres cubos son por identidad autenticada.

**`config/sanctum.php:19`** dice `'expiration' => (int) env('SANCTUM_EXPIRATION_MINUTES', 480)`. `Env::get` convierte `true`/`(true)` en el booleano `true`, y `(int) true` es 1. El Guard de Sanctum (`vendor/laravel/sanctum/src/Guard.php:128`) exige `created_at > now()->subMinutes(expiration)`, así que **con `true` los tokens duran 1 minuto**, aunque el `expires_at` diga 5. Corrijo una parte del encargo: **con 0 no caducan al emitirse**. El Guard apaga su vencimiento (`! 0`) y solo queda el `expires_at` que pone `ApiAuthenticationController.php:101`, con `max(5, …)`, o sea 5 minutos. Lo mismo pasa con un valor vacío o con texto. **Lo que sí los deja vencidos al emitirse es un negativo**: `created_at > now()+N` nunca se cumple.

**`app/Support/VariableDeEntorno.php:45-56`** ya existe. `entero()` acepta `true` (`is_scalar(true)` y `is_numeric('1')`, da 1), trunca `'1.5'` a 1 y lee `'1e3'` como 1000. Se endurece igual que en seguridad-graneros (`f97a93ae`, 19-nov): rechaza booleanos y todo lo que no sea un entero escrito como entero. Hoy lo usan `config/mfa.php:56,58`, `config/ferias.php:57,242,276,301,331,332,336,347,361,405,406`, `config/seguridad.php:120,122,140,142` y `app/Ferias/Purga/PurgaDeSinConfirmar.php:397`. Todos ganan con el cambio: un valor mal escrito vuelve al valor por omisión documentado en vez de a 1.

**`tests/Feature/ApiExigeSegundoFactorTest.php:196`** (y `:237`) usa `$ruta->gatherMiddleware()`. Es la línea `:84` del checkout viejo. Ese método (`Route.php:1060-1071`) devuelve los nombres tal como se escribieron y **no aplica `withoutMiddleware()`** ni expande grupos o alias. Eso deja un falso negativo peligroso: una ruta de `api/` con `['web','auth','mfa']` y `->withoutMiddleware('mfa')` pasa el candado sin segundo factor. También deja un falso positivo: `mfa` heredado de un grupo con nombre. `Router::gatherRouteMiddleware()` (`Router.php:844-847` y `:856-880`) resuelve alias y grupos, quita lo excluido y devuelve clases (`App\Http\Middleware\TwoFactorAuthentication`, `Illuminate\Auth\Middleware\Authenticate:sanctum`). Es lo que corre de verdad.

**Cómo se corren los tests en este repo.** Todo con `tools/dev/test-aislado.sh <nombre> [args de pest]`: un contenedor desechable con la imagen del stack, su propia base `sistema_def_<nombre>_test` y Redis 14/15 con prefijo propio. `make test` hace `docker compose exec` y prueba el checkout PRINCIPAL. Hoy el stack corre (`ferias-api-graneros-app-mariadb`, `-app-frankenphp`). **El worktree no tiene `vendor/`**, y su `composer.lock` difiere del checkout principal, así que el script se niega a montar el del principal. El `composer.lock` es idéntico en `/tmp/ai-worktrees/ferias-api-claude-invitar-rechazadas` (y en `correo-envio`, `correo-resto`, `correo-resto-2` y `exportar-contacto`), que sí tienen `vendor/` con directorios reales, sin enlaces de path repos. PHPStan corre en la imagen `ferias-api-graneros-app`: con el PHP del host falla el `platform_check`.

Comprobaciones hechas al redactar, en una copia fuera del repo (`/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-cupos-ferias-api/`):

- Los tests de la Tarea 1 corridos contra el código de hoy: **6 en rojo**. Son `true`, `'1.5'`, `'1e3'` y `1.5` en `VariableDeEntornoTest`, y los dos primeros `SANCTUM_EXPIRATION_MINUTES`.
- La regla nueva de `entero()` probada con `php -r` en la imagen: da los valores esperados en los 19 casos.
- Línea base verde: `ApiExigeSegundoFactorTest`, `RutasIntegradasTest`, `LimiteDeConfirmacionPorIpTest`, `ConfiguracionFeriaApiTest` y `AvisoAsignacionAtomicoTest`, con 91 tests pasados.
- Los tests de las Tareas 2 y 3 **no se corrieron**: el hook de arquitecto bloqueó escribirlos incluso en el scratchpad. El constructor confirma su rojo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres cambios de configuración: un prefijo en tres middlewares, una regla más estricta en un helper que ya existe y un candado de tests que pasa a leer el middleware resuelto. Un patrón no aporta nada que una línea de configuración no resuelva.

## Tarea 1

**Objetivo.** `VariableDeEntorno::entero()` rechaza los booleanos y lo que no sea un entero escrito como entero. `config/sanctum.php` lee la expiración con esa función y nunca deja un valor menor o igual que 0.

**Paso 0 (preparación del entorno, antes del primer test).** El worktree no tiene `vendor/`:

```bash
cmp composer.lock /tmp/ai-worktrees/ferias-api-claude-invitar-rechazadas/composer.lock \
  && cp -a /tmp/ai-worktrees/ferias-api-claude-invitar-rechazadas/vendor ./vendor
```

`vendor/` está en `.gitignore` (línea 11), así que no entra en ningún commit. Si `cmp` falla, para y repórtalo: no hagas `composer install` contra otro lock.

**Test nuevo `tests/Unit/VariableDeEntornoTest.php`** (completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
| `VariableDeEntorno::entero()` solo acepta un entero escrito como entero.
|
| `env()` convierte la palabra «true» en el booleano `true`, y `(int) true`
| —o `(string) true`, que es '1'— es 1: un `SANCTUM_EXPIRATION_MINUTES=true`
| mal escrito dejaba los tokens de la API en UN minuto. Y `is_numeric()`
| acepta «1.5» o «1e3»: «1.5» se truncaba a 1 y «1e3» valía 1000 sin que
| nadie lo hubiera escrito así. Mismo arreglo que recibió seguridad-graneros
| el 19-nov-2026.
*/

it('un booleano vale el valor por omisión, nunca 1 ni 0', function (bool $valor) {
    expect(VariableDeEntorno::entero($valor, 480))->toBe(480);
})->with([true, false]);

it('lo que no es un entero escrito como entero vale el valor por omisión', function (mixed $valor) {
    expect(VariableDeEntorno::entero($valor, 480))->toBe(480);
})->with([
    'vacío' => '',
    'en blanco' => '   ',
    'texto' => 'abc',
    'decimal' => '1.5',
    'exponente' => '1e3',
    'hexadecimal' => '0x1A',
    'con unidad' => '60m',
    'decimal real' => 1.5,
    'nulo' => null,
    'lista' => [[1]],
]);

it('un entero explícito manda, con espacios alrededor y con signo', function (mixed $valor, int $esperado) {
    expect(VariableDeEntorno::entero($valor, 480))->toBe($esperado);
})->with([
    'entero' => [15, 15],
    'texto' => ['15', 15],
    'con espacios' => [' 15 ', 15],
    'cero' => ['0', 0],
    'negativo' => ['-5', -5],
    'con más' => ['+7', 7],
]);
```

**Agregar al FINAL de `tests/Unit/ConfigEnvVaciaTest.php`**. Usa la función `configConEntornoVacio()` que ese archivo ya define (líneas 28-73):

```php

describe('SANCTUM_EXPIRATION_MINUTES', function () {
    // Sanctum compara `created_at` con `now()->subMinutes(expiration)`: un 1
    // (lo que daba «true» con `(int) env()`) deja los tokens en un minuto, y
    // un negativo los deja vencidos al emitirse. Con 0 el Guard no vence
    // nunca por esa vía y solo queda el `expires_at` del token.
    it('sin la variable, vacía, en blanco, no entera o booleana vale 480 minutos', function () {
        foreach ([null, '', ' ', 'x', '1.5', 'true', 'false', '(true)'] as $valor) {
            $config = configConEntornoVacio('sanctum', ['SANCTUM_EXPIRATION_MINUTES' => $valor]);
            expect($config['expiration'])->toBe(480, "SANCTUM_EXPIRATION_MINUTES='{$valor}'");
        }
    });

    it('en cero o negativa también vale 480: los tokens nunca quedan inmortales ni vencidos al nacer', function () {
        foreach (['0', '-5'] as $valor) {
            $config = configConEntornoVacio('sanctum', ['SANCTUM_EXPIRATION_MINUTES' => $valor]);
            expect($config['expiration'])->toBe(480, "SANCTUM_EXPIRATION_MINUTES='{$valor}'");
        }
    });

    it('un entero positivo explícito manda', function () {
        expect(configConEntornoVacio('sanctum', ['SANCTUM_EXPIRATION_MINUTES' => ' 60 '])['expiration'])->toBe(60);
    });
});
```

**Rojo esperado:** 6 fallos. Son `true`, `decimal`, `exponente` y `decimal real` en `VariableDeEntornoTest`, y los dos primeros `it` de `SANCTUM_EXPIRATION_MINUTES` (`''` da 0 y `'0'` da 0).

**Implementación mínima.**

1. En `app/Support/VariableDeEntorno.php:41-56`, reemplazar el docblock y el cuerpo de `entero()`:

```php
    /**
     * Entero: vacío, en blanco o que no sea un entero escrito como entero
     * (con signo opcional) = valor por omisión. Un `0` explícito sí manda.
     *
     * Un BOOLEANO también vale el valor por omisión: `env()` convierte la
     * palabra «true» en el booleano `true`, y `(int) true` —o `(string) true`,
     * que es '1'— es 1. Un `SANCTUM_EXPIRATION_MINUTES=true` mal escrito
     * dejaba los tokens de la API en UN minuto. Y `is_numeric()` no basta:
     * «1.5» se truncaba a 1 y «1e3» valía 1000. Mismo arreglo que
     * seguridad-graneros (19-nov-2026).
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (! is_string($valor) || preg_match('/\A[+-]?\d+\z/', trim($valor)) !== 1) {
            return $porOmision;
        }

        return (int) trim($valor);
    }
```

2. En `config/sanctum.php`, agregar `use App\Support\VariableDeEntorno;` como primer `use`, después de `declare(strict_types=1);`. Luego reemplazar la línea 19 y su comentario:

```php
    // Los tokens de la API no quedan infinitos: se renuevan mediante el
    // intercambio de identidad y se revocan al cerrar sesión.
    //
    // Se lee con VariableDeEntorno y no con `(int) env()`: «true» valía 1
    // (tokens de UN minuto), un negativo dejaba todo token vencido al
    // emitirse y un 0 apagaba el vencimiento del Guard. Lo que no es un
    // entero positivo vale los 480 minutos por omisión.
    'expiration' => max(0, VariableDeEntorno::entero(env('SANCTUM_EXPIRATION_MINUTES'), 480)) ?: 480,
```

No toques `ApiAuthenticationController.php:101`: su `max(5, …)` queda como piso.

Verificación:
```bash
bash "$S/verificar.sh" cupos-propios 1 --rojo 'bash tools/dev/test-aislado.sh cupos_t1 tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" cupos-propios 1 'bash tools/dev/test-aislado.sh cupos_t1 tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Unit/Ferias/TenantEstrictoTest.php tests/Feature/Ferias/PurgaSinConfirmarTest.php tests/Feature/Sanctum tests/Feature/Ferias/ConfiguracionFeriaApiTest.php'
```

Commit: `fix(config): la expiración de los tokens de Sanctum ya no se lee como 1 minuto con «true» ni vence al emitirse con un negativo`
(`git commit --only -- app/Support/VariableDeEntorno.php config/sanctum.php tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php`)

## Tarea 2

**Objetivo.** El aviso de asignación, la configuración de una feria y la subida temporal de Livewire tienen cada uno su cubo, con los mismos números.

**Test nuevo `tests/Feature/Ferias/CuposPropiosTest.php`** (completo):

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Routing\RouteCollection;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

/*
| Cada `throttle:N,M` sin prefijo cuenta en el MISMO cubo.
|
| La clave de `throttle:N,M` es el prefijo (tercer parámetro, vacío por
| omisión) más `sha1(getAuthIdentifier())` del usuario, que ya está resuelto
| porque Laravel ordena la autenticación antes del throttle. Sin prefijo, el
| aviso de asignación (10/min), la configuración de una feria (30/min) y la
| subida de Livewire del panel (60/min) comparten el cubo del id: diez
| lecturas de la configuración agotaban el aviso, y como `FirebaseIdentity`
| y `User` son tablas distintas con ids que se repiten, un funcionario del
| panel que subía archivos gastaba el cupo de la identidad de la API con su
| mismo id. Cada uno lleva ahora su prefijo, con los mismos números.
*/

uses(RefreshDatabase::class);

/**
 * @param  list<string>  $abilities
 * @return array{0: FirebaseIdentity, 1: string}
 */
function identidadDeCuposConToken(array $abilities): array
{
    $identidad = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => 'uid-admin', 'active' => true]);

    return [$identidad, $identidad->createToken('ferias-web', $abilities, now()->addHour())->plainTextToken];
}

function rutasDeFeriasSinLegadoParaCupos(): void
{
    // phpunit.xml fija FERIAS_LEGACY_FIREBASE_AUTH=true; el aviso solo lleva
    // Sanctum y su `throttle:10,…` con el legado apagado, que es producción.
    // Mismo recargado que RutasIntegradasTest.
    config()->set('ferias.legacy_firebase_auth', false);
    $router = app('router');
    $router->setRoutes(new RouteCollection);
    $router->middleware('api')->prefix('api/v1')->group(base_path('routes/ferias.php'));
}

beforeEach(function () {
    Cache::flush();
    Notification::fake();
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.tenant_id', null);
    config()->set('ferias.roles_configurar', ['devs', 'admin']);

    $repo = new RepositorioFeriasEnMemoria;
    $repo->definirFeria('f1', ['nombre' => 'Feria de Primavera', 'activa' => true, 'tenantId' => 'graneros']);
    $repo->usuarios = ['uid-admin' => ['rol' => 'admin', 'activo' => true, 'permisos' => ['ventas', 'gestion_ferias']]];
    $repo->inscripciones['f1']['aaaaaaaaaaaaaaaaaaaa'] = [
        'nombrePersona' => 'Ana', 'email' => 'ana@correo.cl', 'estado' => 'asignado',
        'puestosAsignados' => [['sector' => 'Sector Molino', 'numero' => 5]],
    ];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso([
        'uid-admin' => new UsuarioOperativo(uid: 'uid-admin', rol: 'admin', activo: true, feriasAsignadas: ['f1'], puedeAutorizar: false, tenantId: 'graneros', permisos: ['gestion_ferias', 'ventas']),
    ]));
});

it('leer diez veces la configuración no agota el cupo del aviso de asignación', function () {
    rutasDeFeriasSinLegadoParaCupos();
    [, $token] = identidadDeCuposConToken(['ferias:read', 'ferias:configurar', 'ferias:notify']);

    for ($i = 0; $i < 10; $i++) {
        expect($this->withToken($token)->getJson('/api/v1/ferias/f1/configuracion')->status())->not->toBe(429);
    }

    expect($this->withToken($token)
        ->postJson('/api/v1/inscripciones/f1/notificar-asignacion', ['inscripcionId' => 'aaaaaaaaaaaaaaaaaaaa'])
        ->status())->not->toBe(429);
});

it('el aviso de asignación sigue cortando en la petición 11', function () {
    rutasDeFeriasSinLegadoParaCupos();
    [, $token] = identidadDeCuposConToken(['ferias:read', 'ferias:notify']);
    $url = '/api/v1/inscripciones/f1/notificar-asignacion';

    for ($i = 0; $i < 10; $i++) {
        expect($this->withToken($token)->postJson($url, ['inscripcionId' => 'aaaaaaaaaaaaaaaaaaaa'])->status())->not->toBe(429);
    }

    // «ferias-publico» deja 30 por ruta y por IP: el 429 de la petición 11
    // solo puede venir del tope de 10 por identidad.
    $this->withToken($token)->postJson($url, ['inscripcionId' => 'aaaaaaaaaaaaaaaaaaaa'])->assertStatus(429);
});

it('subir archivos en el panel no agota el cupo de la configuración de la identidad con el mismo id', function () {
    [$identidad, $token] = identidadDeCuposConToken(['ferias:read', 'ferias:configurar']);
    $usuario = User::factory()->create(['id' => $identidad->getKey()]);

    for ($i = 0; $i < 30; $i++) {
        $this->actingAs($usuario)->post(route('livewire.upload-file'));
    }

    app('auth')->forgetGuards();

    expect($this->withToken($token)->getJson('/api/v1/ferias/f1/configuracion')->status())->not->toBe(429);
});

it('ningún throttle numérico queda sin prefijo propio, y los números siguen siendo los de siempre', function () {
    $sinPrefijo = [];
    foreach (Route::getRoutes() as $ruta) {
        foreach ($ruta->gatherMiddleware() as $middleware) {
            if (is_string($middleware) && preg_match('/^throttle:\d+,\d+$/', $middleware) === 1) {
                $sinPrefijo[] = $ruta->getName().' → '.$middleware;
            }
        }
    }
    expect($sinPrefijo)->toBe([], 'throttle numérico sin prefijo: '.implode(', ', $sinPrefijo));

    expect(config('livewire.temporary_file_upload.middleware'))->toContain('throttle:60,1,livewire-subida');
    expect(Route::getRoutes()->getByName('ferias.configuracion.mostrar')?->gatherMiddleware())
        ->toContain('throttle:30,1,ferias-configuracion');

    rutasDeFeriasSinLegadoParaCupos();
    expect(Route::getRoutes()->getByName('ferias.inscripciones.notificar-asignacion')?->gatherMiddleware())
        ->toContain('throttle:10,1,ferias-notificar');
});
```

**Rojo esperado:** fallan el 1.º (429 en el aviso), el 3.º (429 en la configuración) y el 4.º (`throttle:10,1`, `throttle:30,1` y `throttle:60,1` sin prefijo). El 2.º puede pasar ya en rojo: el tope de 10 ya existe, y ese test cuida que el arreglo no lo pierda. Si el 1.º o el 3.º NO salen 429 en rojo, para y diagnostica antes de tocar código: sin ese 429 el test no mide el defecto. Si el controlador del aviso o el de configuración responden algo distinto de lo que asume el `beforeEach`, no importa: los tests solo miran que no haya 429.

**Implementación mínima** (solo los tres literales, más un comentario):

1. `routes/ferias.php:256`: `'throttle:10,1'` → `'throttle:10,1,ferias-notificar'`. Agrega al comentario de `:253-254`: «con prefijo propio: sin él contaría en el mismo cubo por identidad que la configuración (`throttle:30,1,…`)».
2. `routes/ferias.php:432`: `'throttle:30,1'` → `'throttle:30,1,ferias-configuracion'`.
3. `app/Providers/AppServiceProvider.php:429`: `'throttle:60,1'` → `'throttle:60,1,livewire-subida'`. Agrega encima una línea de comentario: el tercer parámetro es el prefijo del cubo. Sin él, la subida contaría con la clave `sha1(id)` del usuario, la misma que los demás `throttle:N,M` y que la identidad de la API con ese id.

No cambies ningún número ni ningún limitador con nombre.

Verificación:
```bash
bash "$S/verificar.sh" cupos-propios 2 --rojo 'bash tools/dev/test-aislado.sh cupos_t2 tests/Feature/Ferias/CuposPropiosTest.php'
bash "$S/verificar.sh" cupos-propios 2 'bash tools/dev/test-aislado.sh cupos_t2 tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/RutasIntegradasTest.php tests/Feature/Ferias/ConfiguracionFeriaApiTest.php tests/Feature/Ferias/AvisoAsignacionAtomicoTest.php tests/Feature/Ferias/LimiteDeConfirmacionPorIpTest.php tests/Feature/Ferias/LimitePrevioPorIpTest.php tests/Feature/Ferias/Panel/LimitePrevioPanelTest.php'
```

Commit: `fix(ferias): el aviso de asignación, la configuración y la subida del panel cuentan cada uno en su cubo`
(`git commit --only -- routes/ferias.php app/Providers/AppServiceProvider.php tests/Feature/Ferias/CuposPropiosTest.php`)

## Tarea 3

**Objetivo.** El candado de `tests/Feature/ApiExigeSegundoFactorTest.php` mide el middleware que corre de verdad: alias y grupos expandidos, y sin lo que se quitó con `withoutMiddleware()`.

**Paso A (rojo).** Extrae la detección de `:193-207` a una función de archivo, **con la lógica de hoy** (`gatherMiddleware()` y la cadena `'mfa'`). Agrega dos tests que prueban el candado. Va al principio del archivo, después de `uses(RefreshDatabase::class);`:

```php
/**
 * Las rutas de «api/» que llegan al controlador sin el segundo factor.
 *
 * @param  array<string, list<string>>  $excepciones  nombre de ruta => métodos exentos
 * @return list<string>
 */
function rutasDeApiSinSegundoFactor(array $excepciones): array
{
    return collect(Route::getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with($ruta->uri(), 'api/'))
        ->reject(function ($ruta) use ($excepciones): bool {
            if (in_array('mfa', $ruta->gatherMiddleware(), true)) {
                return true;
            }

            // La excepción cubre el nombre de la ruta Y sus métodos: si
            // mañana esa ruta respondiera además a un GET, ese GET no
            // quedaría exento por herencia.
            $permitidos = $excepciones[$ruta->getName()] ?? [];

            return $permitidos !== [] && array_diff($ruta->methods(), $permitidos) === [];
        })
        ->map(fn ($ruta): string => $ruta->uri())
        ->values()
        ->all();
}
```

En el test `'ninguna ruta del grupo api queda sin el segundo factor'`, reemplaza el bloque `$sinMfa = collect(...)...->all();` (`:193-207`) por `$sinMfa = rutasDeApiSinSegundoFactor($publicasDeFerias);`. El `expect` de `:209` no cambia.

Agrega al final del archivo:

```php
it('el candado ve lo que corre de verdad: una ruta que se quita «mfa» con withoutMiddleware queda marcada', function () {
    Route::middleware(['web', 'auth', 'mfa'])
        ->get('api/prueba-candado-excluida', fn () => 'x')
        ->name('prueba.candado.excluida')
        ->withoutMiddleware('mfa');

    expect(rutasDeApiSinSegundoFactor([]))->toContain('api/prueba-candado-excluida');
});

it('y una ruta que recibe «mfa» de un grupo de middleware no queda marcada', function () {
    app('router')->middlewareGroup('prueba-con-segundo-factor', ['web', 'auth', 'mfa']);
    Route::middleware('prueba-con-segundo-factor')
        ->get('api/prueba-candado-grupo', fn () => 'x')
        ->name('prueba.candado.grupo');

    expect(rutasDeApiSinSegundoFactor([]))->not->toContain('api/prueba-candado-grupo');
});
```

**Rojo esperado:** fallan los dos tests nuevos y los tres que ya existían siguen verdes.

**Paso B (verde).** En `rutasDeApiSinSegundoFactor()`, cambia la condición por el middleware resuelto:

```php
        ->reject(function ($ruta) use ($excepciones): bool {
            // Lo que corre de verdad: alias y grupos expandidos, y sin lo que
            // la ruta se quitó con withoutMiddleware(). `gatherMiddleware()`
            // devuelve los nombres como se escribieron y no ve ninguna de
            // las dos cosas.
            if (in_array(TwoFactorAuthentication::class, app('router')->gatherRouteMiddleware($ruta), true)) {
                return true;
            }
```

El resto de la función queda igual. En el test `'las rutas que aceptan el ID token directo…'`, reemplaza `:237-242`:

```php
        $resueltos = app('router')->gatherRouteMiddleware($ruta);
        $conSanctum = collect($resueltos)->contains(
            fn ($m): bool => is_string($m)
                && str_starts_with($m, Authenticate::class.':')
                && in_array('sanctum', explode(',', substr($m, strlen(Authenticate::class) + 1)), true),
        );

        // Ni «mfa» ni Sanctum: por eso la credencial tiene que mirarla el
        // controlador, y por eso está en la lista de excepciones.
        expect(in_array(TwoFactorAuthentication::class, $resueltos, true) || $conSanctum)
```

El `->toBeFalse(...)` que sigue no cambia. Agrega los `use`: `use App\Http\Middleware\TwoFactorAuthentication;` y `use Illuminate\Auth\Middleware\Authenticate;`, en orden alfabético con los demás.

Verificación:
```bash
bash "$S/verificar.sh" cupos-propios 3 --rojo 'bash tools/dev/test-aislado.sh cupos_t3 tests/Feature/ApiExigeSegundoFactorTest.php'
bash "$S/verificar.sh" cupos-propios 3 'bash tools/dev/test-aislado.sh cupos_t3 tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/Ferias/RutasIntegradasTest.php tests/Feature/Ferias/Panel/PanelExigeSegundoFactorTest.php'
```

El `--rojo` se registra al final del Paso A y el verde al final del Paso B. Hay un solo commit, al final del Paso B.

Commit: `test(seguridad): el candado del segundo factor mide el middleware que corre de verdad y no los nombres escritos`
(`git commit --only -- tests/Feature/ApiExigeSegundoFactorTest.php`)

## Tarea final

```bash
bash "$S/verificar.sh" cupos-propios final 'bash tools/dev/test-aislado.sh cupos_final'
bash "$S/verificar.sh" cupos-propios final 'docker run --rm -v "$PWD":/app -w /app --user "$(id -u):$(id -g)" --entrypoint php ferias-api-graneros-app -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" cupos-propios final 'bash tools/dev/test-aislado.sh cupos_pint --pint'
bash "$S/verificar.sh" cupos-propios final 'red-team-fuzzer .'
bash "$S/verificar.sh" cupos-propios final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada:

- Pest completo en verde. Corre en serie: `--parallel` no funciona con la base aislada.
- PHPStan nivel 8 `[OK] No errors`, con `phpstan.neon` sin baseline.
- Pint sin cambios.
- Los escáneres, sin hallazgos altos (salida 1 = se corrige).

Seguridad (vector y efecto):

- **Abuso de cupo.** Ningún cupo nuevo es más ancho que antes y ningún número cambia. Solo se separan cubos que se pisaban. La clave sigue siendo por identidad autenticada: no hay IP en claro ni un cubo nuevo por cabecera.
- **Tokens.** La expiración ya no se puede dejar en 1 minuto, en «inmortal por el Guard» ni en «vencido al nacer» con un valor mal escrito.
- **Candado de MFA.** Deja de aceptar una ruta de `api/` que se quita `mfa` con `withoutMiddleware()`.
- No hay endpoints, permisos, migraciones ni variables nuevas.

## Fuera de alcance

- **Zona sensible:** `config/sanctum.php` y `routes/` están en `zonas-sensibles.txt`. Una aprobación de Copilot queda provisional y la confirma otra casa, que no puede ser Codex.
- **Orden real del límite previo.** Los comentarios de `routes/ferias.php:194-195` y `:253-254` dicen que `ferias-publico` va «antes de Sanctum». Con `middlewarePriority`, Laravel corre `Authenticate:sanctum` ANTES que cualquier `ThrottleRequests`, como mostró `gatherRouteMiddleware()`. La búsqueda del token Sanctum (una consulta y `hash_equals`) ocurre antes del límite por IP. No es criptografía cara ni JWKS, pero el comentario promete algo que no pasa. Va en un plan aparte: corregir el comentario o sacar el límite previo del orden por prioridad.
- `config/session.php:36`, `'lifetime' => (int) env('SESSION_LIFETIME', 120)`: tiene el mismo defecto de `(int) env()` (`true` da 1 minuto de sesión). No está en el encargo y es zona sensible. Va en un seguimiento.
- Los demás usos de `gatherMiddleware()` en tests, que no expanden grupos ni aplican `withoutMiddleware()`: `CerrarSesionesRevocadasTest`, `SinCabecerasArtesanalesTest`, `RotarLaContrasenaCierraLasSesionesTest`, `RutasIntegradasTest`, `AutocorreccionDeCorreoApiTest`, `ResumenPublicoTest`, `LimiteDeConfirmacionPorIpTest`, `LimitePrevioPorIpTest`, `LimiteDeConsultaTest`, `LimitePrevioPanelTest` y `FormulariosAdminLecturaTest`. Ninguno es un candado de seguridad de la misma forma. Se revisan aparte con `variante-en-ecosistema`.
- Los limitadores con nombre de la confirmación, el catálogo y `auth/exchange`, que ya están bien en `develop`.
- `.env.example`, `TRUSTED_PROXIES`, el Caddyfile y el despliegue: no cambian.
- Llevar el arreglo de `VariableDeEntorno::entero()` al scaffold y a los demás sistemas municipales: seguimiento con `propagador`.

PLAN_LISTO
