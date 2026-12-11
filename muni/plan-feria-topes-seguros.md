# Plan

Objetivo: que un valor mal puesto en `SEGURIDAD_INTENTOS_POR_CUENTA` o `SEGURIDAD_INTENTOS_POR_ORIGEN` (vacío, `0`, negativo, `true`, decimal, texto) no pueda dejar el panel bloqueado tras el primer intento fallido, y que cada `throttle:N,M` deje de compartir contador con las demás rutas limitadas por número (hoy 60 reportes CSP del navegador dejan sin la API del HUB al servidor que sale por la misma IP, y las búsquedas de personas de un funcionario le gastan el cupo de subidas y del cobro Webpay). Sin cambiar ningún número de límite ni ningún valor por omisión. De paso, el test de rutas Webpay deja de mirar `Route::gatherMiddleware()` y pasa a mirar el middleware resuelto.

Repo `feria-graneros` (municipal), rama `bugfix/claude-topes-seguros-20261121` desde `fe1cc93`, worktree `/tmp/ai-worktrees/feria-graneros-claude-topes-seguros`. Versiones (`composer.json`): PHP `^8.4` (CI y producción 8.5), `laravel/framework ^13.0`, `filament/filament ^5.10`, `livewire` v4, `pestphp/pest ^4.7`, `larastan/larastan ^3.0` (nivel 8 en `phpstan.neon`), `laravel/pint ^1.13`.

Preparación (una vez, antes de la Tarea 1; no forma parte del diff):
- El worktree NO trae `vendor/`. Instalarlo en el propio worktree desde su `composer.lock` (no copiar el `vendor/` de `~/Dev/muni/feria-graneros`: está en otra rama y su lock es distinto). Paquetes `muni-graneros/*` privados; el token se pasa por variable y nunca se imprime:
  `T="$(gh auth token --user muni-graneros)" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$T\"}}" composer install --no-progress --prefer-dist --no-interaction --no-scripts; unset T`
  y luego `bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php artisan package:discover"`. **No correr `composer update`.**
- La suite necesita MariaDB sembrada (los tests usan `DatabaseTransactions` sobre el baseline, `ci.yml:176-197`) y `tests/bootstrap.php` aborta si la base no es de pruebas. `make test` exige el contenedor `app` del compose, que no existe para el worktree. Se usa `.superpowers/minimax/topes-seguros/en-contenedor.sh` (ya creado, fuera del control de versiones por `.git/info/exclude`): corre el comando en `ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local` con el worktree en `/app`, contra MariaDB 11 y Redis 7 desechables en la red `feria-topes-net` (nada publicado al host), con las credenciales de prueba de `ci.yml:77-82` y `APP_KEY` aleatoria; la primera vez migra y siembra igual que el CI (migrate, `shield:generate --option=permissions`, `db:seed`, `SnapshotSeeder`). Probado sobre una copia del repo: suite completa 912 tests, todo verde salvo 8 que leen `.github/` (la copia hecha con `git archive` lo omite por `export-ignore`; con `.github/` presente pasan los 11 de esos archivos).
- **No crear archivo de entorno** en el worktree. Commits siempre con `git commit --only -- <rutas>` (índice compartido) y sin atribución a IA.

## Diagnóstico

1. **Topes de intentos que aceptan 0, negativos y booleanos.** `config/seguridad.php:48` y `:50` usan `(int) env('SEGURIDAD_INTENTOS_POR_CUENTA', 5)` y `(int) env('SEGURIDAD_INTENTOS_POR_ORIGEN', 20)`. `env()` aplica el valor por omisión sólo si la variable está AUSENTE: `X=` da `''` → 0, `X=true` da `true` → 1, `X=2.5` → 2, `X=-1` → -1. Los consumen `app/Filament/Pages/Auth/Ingresar.php:178-185` (panel) y `routes/web.php:104` (POST `/login` de la PWA) con `RateLimiter::tooManyAttempts($llave, $tope)`. En `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`, con tope ≤ 0 `attempts >= max` siempre se cumple y devuelve `true` apenas existe el `:timer` de la llave, que crea el primer `hit()` (`Ingresar.php:212-216`, 60 s): el PRIMER fallo deja la cuenta —o, por origen, a toda la municipalidad, que sale por la misma IP— fuera del panel el minuto completo, aun con la contraseña correcta. `.env.example:207-208` trae 5 y 20, pero basta dejar el valor en blanco.
2. **`VariableDeEntorno::entero()` deja pasar booleanos y decimales.** `app/Support/VariableDeEntorno.php:45-56`: `is_scalar(true)` y `is_numeric('1')` → devuelve 1; `is_numeric('2.5')` → `(int) '2.5'` = 2; `'1e3'` → 1000. Hoy no tiene llamadores (`grep -rn "VariableDeEntorno::entero"` sin resultados), así que endurecerlo no cambia ningún comportamiento vigente. Falta `enteroPositivo()`.
3. **`throttle:N,M` sin prefijo: contador compartido.** `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:85-105` arma la llave como `$prefix.$this->resolveRequestSignature($request)` y `:224-233` la firma es `sha1(dominio|IP)` o, con sesión, el id del usuario; los números no entran en la llave. Sin tercer argumento el prefijo es `''` y comparten contador:
   - por IP: `routes/web.php:67` (`/csp-report`, 60/min, lo manda el navegador solo), `routes/api.php:59` (`servicios/v1/*`, 60/min) y `routes/api.php:66` (`/api/hub/funcionarios`, 60/min);
   - por usuario: `routes/api.php:45` (`personas/*`, 30/min), `routes/api.php:71` (`POST pagos/webpay`, 30/min) y la subida temporal de Livewire, `app/Providers/AppServiceProvider.php:157` (60/min).
   - `config/filament-mcp.php:37` (60/min; sólo dev, apagado por omisión) tiene el mismo defecto.
   Reproducido en una copia: 60 POST `/csp-report` y luego `GET /api/hub/funcionarios` con token equivocado → **429** en vez de 401.
   Los `throttle:auth` (`routes/web.php:195,229`) son limitadores con nombre: llave propia, no se tocan.
4. **Test de rutas Webpay con `gatherMiddleware()`.** `tests/Feature/Payments/WebpayRoutesTest.php:33-38` compara los nombres escritos en la ruta (`Route::gatherMiddleware()`, `vendor/.../Routing/Route.php:1060-1071`), que no expande grupos ni alias ni descuenta `withoutMiddleware()` de la ruta; lo que corre es `Router::gatherRouteMiddleware()` (`vendor/.../Routing/Router.php:845-848`). Hoy da verde con razón (las tres rutas declaran `auth`, `can:usar-feria` y `mfa` explícitos), pero el candado no detectaría un alias redirigido ni una exclusión. Tampoco fija que `retorno`/`abandono` (los llama Transbank sin sesión) no lleven `auth`. El `withoutMiddleware()` de `:18` no afecta a ninguno de los dos métodos (sólo a la ejecución, `Router::runRouteWithinStack`).

Defectos del encargo que **no existen** en este repo:
- Interruptor booleano que se apaga con vacío: `SEGURIDAD_LIMITAR_INTENTOS` ya usa `VariableDeEntorno::interruptor()` (`config/seguridad.php:43-46`), igual que `MFA_ENABLED`, `SESSION_SECURE_COOKIE`, `SESSION_HTTP_ONLY` y `SSO_EXIGIR_EMAIL_VERIFICADO`, con candado en `tests/Unit/ConfigEnvVaciaTest.php:89-108`.
- Purga/retención que borre con plazo 0 o negativo: no hay. `auditoria:archivar` (`app/Console/Commands/ArchivarAuditoria.php:26`) acepta `--meses=0` o negativo, pero MUEVE a `activity_log_archivo` sin perder nada ni romper la cadena (ver Fuera de alcance). `queue:prune-failed --hours=336` y `backup:clean` son de vendor con valores fijos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es endurecer un helper estático de validación que ya existe (`VariableDeEntorno`) con un método más de cinco líneas, y añadir el tercer argumento del middleware en seis rutas: no hay variación de comportamiento que justifique Strategy ni otro patrón.

## Tarea 1

`VariableDeEntorno::entero()` estricto, `enteroPositivo()` nuevo y topes de intentos del panel con piso de 1.

Archivos: crear `tests/Unit/VariableDeEntornoTest.php`; añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`; modificar `app/Support/VariableDeEntorno.php:41-56` y `config/seguridad.php:48,50`.

Tests de aceptación. `tests/Unit/VariableDeEntornoTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/**
 * `(int) env()` convierte una variable vacía en 0 y `X=true` en 1, y el
 * `entero()` anterior aceptaba booleanos (`true` → 1) y decimales (`'2.5'` → 2).
 * En un tope de intentos cualquiera de esos valores invierte la regla: con 0
 * el primer fallo bloquea la cuenta —o, por origen, a toda la municipalidad—
 * durante la ventana. Sólo manda un entero escrito tal cual; todo lo demás vale
 * el valor por omisión.
 */
describe('entero', function () {
    it('un entero escrito tal cual manda, incluido el 0 y los negativos', function (mixed $valor, int $esperado): void {
        expect(VariableDeEntorno::entero($valor, 30))->toBe($esperado);
    })->with([
        'cadena' => ['10', 10],
        'con espacios' => [' 45 ', 45],
        'cero' => ['0', 0],
        'negativo' => ['-5', -5],
        'entero nativo' => [7, 7],
    ]);

    it('vacío, en blanco, booleano, decimal o texto vale el valor por omisión', function (mixed $valor): void {
        expect(VariableDeEntorno::entero($valor, 30))->toBe(30);
    })->with([
        'ausente' => [null],
        'vacía' => [''],
        'en blanco' => ['  '],
        'true' => [true],
        'false' => [false],
        'decimal' => ['2.5'],
        'decimal nativo' => [2.5],
        'exponente' => ['1e3'],
        'texto' => ['cinco'],
        'arreglo' => [['5']],
    ]);
});

describe('enteroPositivo', function () {
    it('un entero mayor o igual que 1 manda', function (mixed $valor, int $esperado): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 20))->toBe($esperado);
    })->with([
        'uno' => ['1', 1],
        'cadena' => ['50', 50],
        'con espacios' => [' 3 ', 3],
        'entero nativo' => [8, 8],
    ]);

    it('cero, negativo, vacío, booleano, decimal o texto vale el valor por omisión', function (mixed $valor): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 20))->toBe(20);
    })->with([
        'ausente' => [null],
        'vacía' => [''],
        'cero' => ['0'],
        'cero nativo' => [0],
        'negativo' => ['-1'],
        'true' => [true],
        'false' => [false],
        'decimal' => ['2.5'],
        'texto' => ['veinte'],
    ]);
});
```

Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` (usa su helper `configConEntornoVacio`):

```php

describe('SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN', function () {
    // RateLimiter::tooManyAttempts($llave, 0) es verdadero apenas existe el
    // temporizador de la llave: con tope 0 el PRIMER fallo dejaba la cuenta —o,
    // por origen, a toda la municipalidad, que sale por la misma IP— fuera del
    // panel durante el minuto completo, aun con la contraseña correcta.
    it('ausentes, vacías, en cero, negativas, booleanas o no enteras valen 5 y 20', function () {
        foreach ([null, '', ' ', '0', '-1', 'true', 'false', '2.5', 'cinco'] as $valor) {
            $seguridad = configConEntornoVacio('seguridad', [
                'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
                'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
            ]);

            expect($seguridad['intentos_por_cuenta'])->toBe(5, 'CUENTA='.var_export($valor, true))
                ->and($seguridad['intentos_por_origen'])->toBe(20, 'ORIGEN='.var_export($valor, true));
        }
    });

    it('un entero positivo explícito manda', function () {
        $seguridad = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '3',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => ' 50 ',
        ]);

        expect($seguridad['intentos_por_cuenta'])->toBe(3)
            ->and($seguridad['intentos_por_origen'])->toBe(50);
    });
});
```

Rojo esperado (comprobado en la copia): `entero` falla con `true`, `'2.5'`, `2.5` y `'1e3'`; los 13 casos de `enteroPositivo` fallan con «Call to undefined method»; el de config falla con `''` → 0 (`(int) ''`) y el resto de la lista.

Implementación. `app/Support/VariableDeEntorno.php`: reemplazar el docblock y el cuerpo de `entero()` (líneas 41-56) por lo siguiente, y añadir `enteroPositivo()` justo después (antes del docblock de `lista()`):

```php
    /**
     * Entero: sólo un entero escrito tal cual (con signo, sin decimales ni
     * exponente) manda, y un `0` explícito también. Vacío, en blanco, booleano
     * (`env()` convierte `X=true` en `true`, que con `(int)` valía 1), decimal o
     * texto = valor por omisión.
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (! is_string($valor)) {
            return $porOmision;
        }

        $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

        return is_int($entero) ? $entero : $porOmision;
    }

    /**
     * Entero de al menos 1, para topes de intentos y ventanas: además de lo que
     * rechaza `entero()`, un `0` o un negativo valen el valor por omisión. Con
     * tope 0 el limitador bloquea apenas hay un fallo; con ventana 0 no limita.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero >= 1 ? $entero : $porOmision;
    }
```

`config/seguridad.php`: reemplazar las líneas 48-50 por (el `use App\Support\VariableDeEntorno;` de la línea 20 ya está):

```php
    // Con tope 0 (vacía, `0`, o un negativo) el limitador bloquea apenas hay un
    // fallo: la cuenta —o, por origen, toda la municipalidad— queda fuera del
    // panel el minuto completo. `true` valía 1 y `2.5` valía 2. Todo lo que no
    // sea un entero de al menos 1 vale el valor por omisión.
    'intentos_por_cuenta' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5),

    'intentos_por_origen' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20),
```

No tocar `Ingresar.php` ni `routes/web.php:104`: siguen leyendo la config, que ya no puede valer menos de 1 desde el entorno.

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php"'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LoginLegadoLimitaPorCuentaTest.php tests/Feature/LimiteLoginTest.php"'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
```

(En la copia: verde 85 tests, 244 aserciones.)

Commit: `fix(seguridad): los topes de intentos del panel no aceptan vacío, 0, negativos ni booleanos`

## Tarea 2

Prefijo propio en cada `throttle:N,M` (mismos números) y test de rutas Webpay sobre el middleware resuelto.

Archivos: `routes/web.php:67`, `routes/api.php:45,59,66,71`, `app/Providers/AppServiceProvider.php:157`, `config/filament-mcp.php:37`; crear `tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php` (el directorio ya existe); modificar `tests/Feature/Payments/WebpayRoutesTest.php` (imports y el primer test, líneas 32-39).

Tests de aceptación. `tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Routing\Route as Ruta;
use Illuminate\Support\Facades\Route;

/**
 * `throttle:N,M` sin tercer argumento arma la llave sólo con el dominio y la IP
 * (o con el id del usuario autenticado), así que TODAS las rutas limitadas así
 * comparten un contador: sesenta reportes CSP —que el navegador manda solo, sin
 * que nadie haga clic— dejaban sin la API del HUB al servidor que sale por la
 * misma IP, y treinta búsquedas de personas de un funcionario le cortaban las
 * subidas de archivos y el cobro Webpay. Cada ruta lleva su propio prefijo; los
 * números no cambian.
 *
 * Se mira con `gatherRouteMiddleware()` del router, que expande grupos y alias
 * y quita lo excluido: `Route::gatherMiddleware()` sólo ve lo escrito en la
 * ruta y no detectaría un throttle puesto en un grupo.
 */
function throttlesResueltos(Ruta $ruta): array
{
    return array_values(array_filter(
        app('router')->gatherRouteMiddleware($ruta),
        static fn (mixed $middleware): bool => is_string($middleware) && str_starts_with($middleware, ThrottleRequests::class),
    ));
}

it('sesenta reportes CSP desde la misma IP no agotan el cupo de la API del HUB', function (): void {
    config(['services.hub.token' => 'el-token-de-verdad']);

    for ($i = 0; $i < 60; $i++) {
        $this->postJson('/csp-report', ['csp-report' => ['violated-directive' => "script-src 'self'"]])
            ->assertNoContent();
    }

    // 401 (token equivocado) y no 429: el HUB tiene su propio cupo.
    $this->getJson('/api/hub/funcionarios', ['X-Service-Token' => 'otro'])->assertStatus(401);
});

it('el receptor CSP sigue cortando en la petición 61 del minuto', function (): void {
    for ($i = 0; $i < 60; $i++) {
        $this->postJson('/csp-report', ['csp-report' => ['violated-directive' => "script-src 'self'"]])
            ->assertNoContent();
    }

    $this->postJson('/csp-report', ['csp-report' => ['violated-directive' => "script-src 'self'"]])
        ->assertStatus(429);
});

it('ninguna ruta usa un throttle numérico sin prefijo propio', function (): void {
    $sinPrefijo = [];
    foreach (Route::getRoutes() as $ruta) {
        foreach (throttlesResueltos($ruta) as $middleware) {
            if (preg_match('/:\d+,\d+$/', $middleware) === 1) {
                $sinPrefijo[] = $ruta->uri().' => '.$middleware;
            }
        }
    }

    expect($sinPrefijo)->toBe([]);
});

it('cada ruta conserva sus números con un prefijo propio', function (): void {
    $esperados = [
        'csp-report' => '60,1,csp-report',
        'api/personas/buscar' => '30,1,personas-buscar',
        'api/servicios/v1/puestos' => '60,1,servicios-v1',
        'api/hub/funcionarios' => '60,1,hub-funcionarios',
        'api/pagos/webpay' => '30,1,webpay-crear',
    ];

    foreach ($esperados as $uri => $parametros) {
        $ruta = collect(Route::getRoutes()->getRoutes())->first(fn (Ruta $r): bool => $r->uri() === $uri);

        expect($ruta)->not->toBeNull("no existe la ruta {$uri}")
            ->and(throttlesResueltos($ruta))->toBe([ThrottleRequests::class.':'.$parametros], $uri);
    }

    $subida = Route::getRoutes()->getByName('livewire.upload-file');

    expect($subida)->not->toBeNull()
        ->and(throttlesResueltos($subida))->toBe([ThrottleRequests::class.':60,1,livewire-subida']);
});
```

`tests/Feature/Payments/WebpayRoutesTest.php`: añadir los imports `use App\Http\Middleware\TwoFactorAuthentication;` (antes de `use App\Models\User;`) y `use Illuminate\Auth\Middleware\Authenticate;`, `use Illuminate\Auth\Middleware\Authorize;`, `use Illuminate\Routing\Middleware\ThrottleRequests;` (después de `use App\Support\Roles;`), y reemplazar el test `it('protects payment management routes with feria permission and MFA', …)` (líneas 32-39) por:

```php
it('protects payment management routes with feria permission and MFA', function () {
    // gatherRouteMiddleware() del router expande grupos y alias y quita lo
    // excluido: es lo que de verdad corre. Route::gatherMiddleware() sólo ve los
    // nombres escritos en la ruta y daba verde aunque un alias apuntara a otra
    // clase o un withoutMiddleware() de la ruta lo anulara.
    $resueltos = fn (string $nombre): array => app('router')->gatherRouteMiddleware(Route::getRoutes()->getByName($nombre));

    foreach (['payments.webpay.create', 'payments.webpay.status', 'payments.webpay.refund'] as $nombre) {
        expect($resueltos($nombre))->toContain(
            Authenticate::class,
            Authorize::class.':usar-feria',
            TwoFactorAuthentication::class,
        );
    }

    // El cobro tiene su propio cupo: no lo comparte con las búsquedas de personas.
    expect($resueltos('payments.webpay.create'))->toContain(ThrottleRequests::class.':30,1,webpay-crear');

    // El retorno y el abandono los llama Transbank, sin sesión: no llevan auth.
    foreach (['payments.webpay.return', 'payments.webpay.abandon'] as $nombre) {
        expect($resueltos($nombre))->not->toContain(Authenticate::class);
    }
});
```

Rojo esperado (comprobado en la copia): el primero recibe **429** en vez de 401 («Expected response status code [401] but received 429»); el estructural lista las seis rutas sin prefijo; el de prefijos no encuentra `ThrottleRequests:60,1,csp-report`; el de Webpay no encuentra `ThrottleRequests:30,1,webpay-crear`. El segundo (corte en la petición 61) pasa antes y después: es el candado de que el número no cambió.

Implementación (sólo el argumento del middleware):
- `routes/web.php:67` `->middleware('throttle:60,1')` → `->middleware('throttle:60,1,csp-report')`
- `routes/api.php:45` `'throttle:30,1'` → `'throttle:30,1,personas-buscar'`
- `routes/api.php:59` `'throttle:60,1'` → `'throttle:60,1,servicios-v1'`
- `routes/api.php:66` `->middleware('throttle:60,1')` → `->middleware('throttle:60,1,hub-funcionarios')`
- `routes/api.php:71` `'throttle:30,1'` → `'throttle:30,1,webpay-crear'`
- `app/Providers/AppServiceProvider.php:157` `'throttle:60,1',` → `'throttle:60,1,livewire-subida',`
- `config/filament-mcp.php:37` `'throttle:60,1',` → `'throttle:60,1,filament-mcp',`

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php tests/Feature/Payments/WebpayRoutesTest.php"'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php tests/Feature/Payments tests/Feature/HubFuncionariosTest.php tests/Feature/PersonaBuscarEndpointTest.php tests/Feature/FiscalizacionEvidenciaUploadTest.php tests/Feature/CspPorRutaTest.php tests/Feature/SeoPublicoTest.php"'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
```

(En la copia: verde 27 tests, 407 aserciones.)

Commit: `fix(seguridad): cada throttle numérico con prefijo propio para que las rutas no compartan cupo`

## Tarea final

Suite completa (equivalente a `make test` y al job de CI, contra la MariaDB efímera sembrada), PHPStan nivel 8, Pint y los escáneres sobre el diff:

```bash
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest --colors=never"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

Antes de `revisar`: `git status --short` sin archivos sueltos (ningún archivo de entorno, nada fuera de las rutas de las tareas; `vendor/` y `.superpowers/` están ignorados). Si un test ajeno a este diff ya falla en `fe1cc93`, se anota con evidencia (corriéndolo sobre ese commit) y no se arregla acá.

## Fuera de alcance

- `auditoria:archivar --meses=0` o negativo (`app/Console/Commands/ArchivarAuditoria.php:26`) archivaría TODA la auditoría viva; no borra datos (mueve a `activity_log_archivo` y la cadena sigue íntegra) y el programador lo llama con `--meses=12` fijo (`routes/console.php:81`). Una guarda ahí es otra tarea.
- Otros `(int) env()` sin piso que no son topes de seguridad: `config/session.php:36` (`SESSION_LIFETIME=` → 0), `config/services.php:129` (`TRANSBANK_TIMEOUT=` → 0, que en Guzzle es «sin límite»), `config/queue.php:42,50,70`, `config/inertia.php:241-245`, `config/sentry.php`. Mismo patrón, otra tarea.
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:300` usa `gatherMiddleware()` para `throttle:auth`, que está escrito en la propia ruta (`routes/web.php:195`): no da un resultado falso. No se toca.
- Llevar `entero()`/`enteroPositivo()` a `muni-graneros/laravel-muni-shared` (este repo tiene su propia copia en `app/Support`).
- Cambiar números de límites, valores por omisión, los limitadores con nombre (`auth`) o la documentación (`docs/sistema/PLANTILLA_PRODUCCION_PENDIENTE.md:83-84`, `.env.example:206-208`).

PLAN_LISTO
