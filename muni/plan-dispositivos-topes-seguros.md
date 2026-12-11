# Plan

Objetivo (slug `topes-seguros`, repo `dispositivos-graneros`, rama `bugfix/claude-topes-seguros-20261121`): que ningún
tope, ventana, tamaño o expiración leído del entorno pueda quedar en 0, negativo o en 1 por un `true` mal puesto; que los
dos `throttle:N,M` sin prefijo tengan contador propio sin cambiar sus números; y que los candados de rutas lean el
middleware EFECTIVO (grupos expandidos, alias resueltos, `withoutMiddleware()` descontado) en vez de los nombres escritos.

Stack confirmado en `composer.json`: PHP ^8.4 (imagen con 8.5.13), Laravel ^13.0 (lock v13.42.0), Pest ^4.7, PHPStan
nivel 8 (`phpstan.neon`, rutas `app` y `tools`), Pint.

## Preparación (una vez, sin secretos reales)

El worktree no tiene `vendor/` y su `composer.lock` difiere del checkout principal (13.42.0 contra 13.30.1), así que
`tools/dev/test-aislado.sh` no sirve (además exige el stack `dispositivos-graneros-app-*` levantado, que no corre). Se
usa la imagen de producción ya construida con ESTE lock (`cve126714-dispositivos-graneros:latest`, md5 del lock
idéntico), una MariaDB y un Redis desechables con las credenciales de prueba de `.github/workflows/ci.yml`.

```bash
# 1. vendor/ con dependencias de desarrollo (ignorado por .gitignore). Paquetes muni-graneros privados: token por
#    nombre de cuenta, nunca impreso.
T="$(gh auth token --user muni-graneros)"; COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$T\"}}" \
  docker run --rm -e COMPOSER_AUTH --user "$(id -u):$(id -g)" -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer \
  -v "$PWD:/app" -w /app --entrypoint composer cve126714-dispositivos-graneros:latest \
  install --no-interaction --no-progress --no-scripts; unset T

# 2. BD y Redis desechables (si ya existen, no hace falta recrearlos).
docker network create topes-disp-net 2>/dev/null || true
docker run -d --name topes-disp-db --network topes-disp-net --network-alias db -e MARIADB_DATABASE=sistema_test \
  -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11 2>/dev/null || true
docker run -d --name topes-disp-redis --network topes-disp-net --network-alias redis redis:7-alpine 2>/dev/null || true

# 3. Envoltorio (en .superpowers/, ignorado por .gitignore:61). Un .env VACÍO evita el aviso de Laravel; nunca se
#    copia el .env de otro checkout.
mkdir -p .superpowers/minimax/topes-seguros
cat > .superpowers/minimax/topes-seguros/run.sh <<'EOF'
#!/usr/bin/env bash
# Corre un comando de PHP del worktree en un contenedor desechable con BD/Redis de prueba.
set -euo pipefail
raiz="$(git rev-parse --show-toplevel)"
[ -e "$raiz/.env" ] || : > "$raiz/.env"
exec docker run --rm --network topes-disp-net --user "$(id -u):$(id -g)" --entrypoint "" \
  -v "$raiz:/app" -w /app -e HOME=/tmp \
  -e APP_ENV=testing -e APP_KEY="base64:$(head -c 32 /dev/urandom | base64)" \
  -e DB_CONNECTION=mariadb -e DB_HOST=db -e DB_PORT=3306 -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass \
  -e REDIS_HOST=redis -e REVERB_APP_ID=t -e REVERB_APP_KEY=t -e REVERB_APP_SECRET=t \
  cve126714-dispositivos-graneros:latest "$@"
EOF
```

`phpunit.xml` fuerza `DB_DATABASE=sistema_test`, que es la base que crea el contenedor desechable: no toca ninguna BD real.
En el resto del plan `R='bash .superpowers/minimax/topes-seguros/run.sh'` se escribe completo en cada comando.

## Diagnóstico

Verificado en un prototipo (copia del worktree con `vendor/` instalado) con la suite real.

1. **`(int) env()` y `entero()` laxo en topes, ventanas, tamaños y expiración** (defecto 1: SÍ existe).
   - `config/seguridad.php:124` `ancho_maximo_de_imagen => (int) env('SEGURIDAD_ANCHO_MAXIMO_IMAGEN', 2000)`,
     `:138` `subida_maxima_kb => (int) env('SEGURIDAD_SUBIDA_MAXIMA_KB', 20480)`,
     `:196` `filtraciones.espera_segundos => (int) env('SEGURIDAD_FILTRACIONES_ESPERA', 3)`,
     `config/session.php:36` `lifetime => (int) env('SESSION_LIFETIME', 120)`. Vacío → 0; `true` → `env()` lo
     convierte en bool y `(int) true` = 1. Consecuencias: `subida_maxima_kb` 0 llega a `FileUpload::maxSize(0)`
     (`app/Providers/AppServiceProvider.php:179`) y rechaza toda subida; `SESSION_LIFETIME=` deja sesiones de 0 minutos.
   - `config/seguridad.php:120,122,140,142` ya usan `VariableDeEntorno::entero()`, pero `app/Support/VariableDeEntorno.php:46-57`
     acepta `true` (`is_scalar` + `is_numeric("1")` → 1), decimales (`'1.5'` → 1), `'1e3'` → 1000 y deja pasar 0 y negativos.
     `intentos_por_cuenta`/`intentos_por_origen` se consumen en `app/Filament/Pages/Auth/Ingresar.php:180-181` con
     `RateLimiter::tooManyAttempts($llave, $tope)`. Comprobado en `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`:
     con `$maxAttempts` 0 (o 1 por `true`), sin `:timer` previo resetea y deja pasar; tras el primer `hit` bloquea. Es
     decir, 0, negativo o `true` = UN fallo por minuto por llave; en la llave por origen (`Ingresar::llaveDelOrigen`, IP)
     eso estrangula a toda la municipalidad, que sale por la misma IP.
   - `tests/Unit/ConfigEnvVaciaTest.php:134-136` hoy AFIRMA el defecto: `SEGURIDAD_CODIGOS_POR_VENTANA='0'` → 0 «manda».
   - `codigos_por_ventana` y `ventana_de_codigos_en_minutos` no se consumen en `app/` ni en `vendor/muni-graneros` (el
     paquete MFA usa sus propios `envios_por_ventana` fijos): se endurecen igual porque son topes y cuestan una línea.
   - `config/muni-mfa.php:70,72` usan `Muni\Mfa\Support\VariableDeEntorno::entero()` del paquete, que ya hace
     `max(1, …)` y sólo acepta `/^\s*-?\d+\s*$/`: correcto, no se toca.
2. **Interruptores booleanos que se apagan vacíos** (defecto 2: NO existe). `config/seguridad.php:27`
   (`limitar_intentos`), `config/muni-mfa.php:23` (`enabled`) y `config/session.php:191` (`http_only`) ya pasan por
   `interruptor()`, que trata vacío/inválido como el valor seguro; cubierto por `tests/Unit/ConfigEnvVaciaTest.php`.
   `SEGURIDAD_FILTRACIONES` vacío cae en `VerificadorDeFiltraciones::sinComprobar()` (`app/Support/VerificadorDeFiltraciones.php:128`),
   que sólo acepta con `'abierto'`: falla cerrado. Sin cambios.
3. **`throttle:N,M` sin prefijo** (defecto 3: SÍ existe, latente). `routes/catalogo.php:35` `throttle:30,1`
   (`catalogo.vigente`, pública) y `app/Providers/AppServiceProvider.php:250` `throttle:60,1` (subida temporal de
   Livewire). `ThrottleRequests::handle` arma la llave `$prefix.resolveRequestSignature()` = sha1(usuario) o
   sha1(dominio|IP) (`vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:98,224-233`): toda
   ruta con `throttle:N,M` sin prefijo comparte contador con las demás del mismo tipo. Hoy no chocan (la subida corre
   tras `Authenticate` y cuenta por usuario; `vigente` no tiene sesión y cuenta por IP), pero la próxima ruta así
   compartiría. Prefijo propio sin cambiar números. `tests/Feature/Catalogo/VersionVigenteTest.php:66` afirma el texto
   `'throttle:30,1'` y hay que actualizarlo.
4. **Purgas que aceptan plazo 0 o negativo** (defecto 4: NO existe). Las purgas programadas (`routes/console.php:56`
   `queue:prune-failed --hours=168`, `:62` `activitylog:clean`, `:69` `mfa:olvidar-codigos-en-claro`) tienen plazos fijos
   en código; ningún `config/*.php` lee un plazo de retención del entorno.
5. **Candados de rutas sobre `gatherMiddleware()`** (defecto 5: SÍ existe). `Route::gatherMiddleware()` devuelve nombres
   sin expandir grupos ni descontar `withoutMiddleware()`; `Router::gatherRouteMiddleware()` es lo que arma la tubería.
   - `tests/Feature/Catalogo/InstalarTest.php:91-96`: `not->toContain('auth')` sobre `['web','throttle:catalogo-instalar','sin-cache']`;
     un `auth` que llegara por un grupo pasaría. Comprobado con el middleware efectivo: HOY `instalar.formulario` e
     `instalar.verificar` no llevan ninguna clase `AuthenticatesRequests` (lo que pretenden), pero sí
     `Illuminate\Session\Middleware\AuthenticateSession` (lo agrega `$middleware->authenticateSessions()` en
     `bootstrap/app.php:124` a todo «web»): por eso un `not->toContain('Authenticate')` sobre la lista expandida daría
     falso rojo, y la comprobación correcta es «ninguna clase que implemente `AuthenticatesRequests`».
   - `tests/Feature/RutasPublicasTest.php:31-33`: regex sobre los nombres; un login por grupo propio queda contado como
     público (falso rojo) y un `AuthenticateSession` suelto como login (falso verde).
   - `tests/Feature/ApiExigeSegundoFactorTest.php:58`: `in_array('mfa', gatherMiddleware())`; una ruta `api/` con
     `->withoutMiddleware('mfa')` sigue listando `'mfa'` → falso verde (reproducido con una ruta sonda).
   - `tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:126`: filtra por el nombre `'auth'`, así que las rutas del
     panel Filament (cuyo login es la clase `Filament\Http\Middleware\Authenticate`) ni se miden.
   - `CerrarSesionesRevocadasTest.php:225-245`, `MfaDelPaqueteTest.php:44` y `SinCabecerasArtesanalesTest.php:104`
     comprueban PRESENCIA de nombres declarados en rutas puntuales con expansión de un nivel: no dan falso verde por
     grupos; quedan fuera de alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos métodos estáticos de saneo en una clase de soporte que ya
  existe y una clase de ayuda de tests; un patrón agregaría indirección sin variar comportamiento.

## Tarea 1

`VariableDeEntorno::entero()` estricto y nuevo `enteroPositivo()`.

Archivo de test nuevo `tests/Unit/Support/VariableDeEntornoEnteroTest.php` (unitario puro, sin aplicación):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
 * `env()` convierte `true`/`false` del entorno en booleanos, y un `(int)` los
 * vuelve 1 y 0. Con `SEGURIDAD_INTENTOS_POR_ORIGEN=true` el tope quedaba en un
 * intento fallido por minuto para toda la municipalidad (sale por la misma IP);
 * con 0 pasa lo mismo: Illuminate\Cache\RateLimiter::tooManyAttempts deja pasar
 * el primer fallo y bloquea desde ahí.
 */

describe('VariableDeEntorno::entero', function () {
    it('acepta enteros nativos y en texto, con signo y espacios', function () {
        expect(VariableDeEntorno::entero(7, 5))->toBe(7)
            ->and(VariableDeEntorno::entero('12', 5))->toBe(12)
            ->and(VariableDeEntorno::entero(' 12 ', 5))->toBe(12)
            ->and(VariableDeEntorno::entero('0', 5))->toBe(0)
            ->and(VariableDeEntorno::entero('-3', 5))->toBe(-3);
    });

    it('rechaza booleanos, decimales, notación científica y texto: vale el valor por omisión', function () {
        foreach ([true, false, null, '', '  ', '1.5', '2.0', 1.5, '1e3', '0x1A', 'veinte', '20abc', '+'] as $valor) {
            expect(VariableDeEntorno::entero($valor, 5))->toBe(5, 'valor: '.var_export($valor, true));
        }
    });
});

describe('VariableDeEntorno::enteroPositivo', function () {
    it('acepta enteros de 1 en adelante', function () {
        expect(VariableDeEntorno::enteroPositivo('1', 20))->toBe(1)
            ->and(VariableDeEntorno::enteroPositivo(' 300 ', 20))->toBe(300)
            ->and(VariableDeEntorno::enteroPositivo(8, 20))->toBe(8);
    });

    it('cero, negativos, booleanos y lo inválido valen el valor por omisión', function () {
        foreach (['0', 0, '-1', -5, true, false, null, '', ' ', '2.5', 'abc'] as $valor) {
            expect(VariableDeEntorno::enteroPositivo($valor, 20))->toBe(20, 'valor: '.var_export($valor, true));
        }
    });
});
```

Implementación en `app/Support/VariableDeEntorno.php` (reemplaza el método `entero` actual, líneas 41-57, y agrega
`enteroPositivo` justo después; `interruptor` y `lista` no se tocan):

```php
    /**
     * Entero: sólo dígitos con signo opcional (y espacios alrededor). Vacío, en
     * blanco, booleano (`env()` convierte `true`/`false` en bool, y `(int) true`
     * es 1), decimal, notación científica o texto = valor por omisión. Un `0`
     * explícito sí manda: para topes y ventanas usar `enteroPositivo()`.
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (! is_string($valor) || preg_match('/^\s*-?\d+\s*$/D', $valor) !== 1) {
            return $porOmision;
        }

        return (int) trim($valor);
    }

    /**
     * Entero de 1 en adelante, para topes de intentos, ventanas y tamaños: un
     * 0 o un negativo no es «sin límite» sino un tope que deja pasar un solo
     * intento por ventana (RateLimiter::tooManyAttempts) o una ventana que no
     * dura nada. Lo que no sirve vale el valor por omisión.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero >= 1 ? $entero : $porOmision;
    }
```

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Unit/Support/VariableDeEntornoEnteroTest.php'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Unit/Support/VariableDeEntornoEnteroTest.php tests/Unit/ConfigEnvVaciaTest.php'
```
(Rojo comprobado en el prototipo: 3 fallos, `valor: true` y `Call to undefined method …enteroPositivo()`.)

Commit: `fix(config): entero estricto y enteroPositivo en VariableDeEntorno para que true, decimales y 0 no fijen topes`

## Tarea 2

Topes, ventanas, tamaños y la vida de sesión pasan a `enteroPositivo()`.

Test: en `tests/Unit/ConfigEnvVaciaTest.php`:

(a) En el `it('un número explícito manda', …)` del `describe('topes enteros de seguridad.php')` (líneas 133-137),
cambiar `'SEGURIDAD_CODIGOS_POR_VENTANA' => '0'` por `'SEGURIDAD_CODIGOS_POR_VENTANA' => '9'` y
`expect($config['codigos_por_ventana'])->toBe(0);` por `expect($config['codigos_por_ventana'])->toBe(9);` (el `0` que
«mandaba» era el defecto).

(b) Agregar al final del archivo (usa el helper `configConEntornoVacio()` ya definido en el mismo archivo):

```php

describe('topes, ventanas y tamaños: nunca 0, negativos ni booleanos', function () {
    $positivos = [
        'session' => [
            'SESSION_LIFETIME' => ['lifetime', 120],
        ],
        'seguridad' => [
            'SEGURIDAD_CODIGOS_POR_VENTANA' => ['codigos_por_ventana', 5],
            'SEGURIDAD_VENTANA_CODIGOS_MINUTOS' => ['ventana_de_codigos_en_minutos', 30],
            'SEGURIDAD_INTENTOS_POR_CUENTA' => ['intentos_por_cuenta', 5],
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => ['intentos_por_origen', 20],
            'SEGURIDAD_SUBIDA_MAXIMA_KB' => ['subida_maxima_kb', 20480],
            'SEGURIDAD_ANCHO_MAXIMO_IMAGEN' => ['ancho_maximo_de_imagen', 2000],
            'SEGURIDAD_FILTRACIONES_ESPERA' => ['filtraciones.espera_segundos', 3],
        ],
    ];

    it('0, negativos, true/false, decimales, vacíos o texto valen el valor por omisión', function () use ($positivos) {
        // 'true' y 'false' llegan a config/ como booleanos: env() los convierte.
        foreach (['0', '-1', 'true', 'false', '(true)', '1.5', '', ' ', 'x'] as $valor) {
            foreach ($positivos as $archivo => $variables) {
                $config = configConEntornoVacio($archivo, array_fill_keys(array_keys($variables), $valor));
                foreach ($variables as $variable => [$clave, $porOmision]) {
                    expect(data_get($config, $clave))->toBe($porOmision, "{$variable}='{$valor}'");
                }
            }
        }
    });

    it('un entero positivo explícito manda', function () use ($positivos) {
        foreach ($positivos as $archivo => $variables) {
            $config = configConEntornoVacio($archivo, array_fill_keys(array_keys($variables), ' 7 '));
            foreach ($variables as $variable => [$clave]) {
                expect(data_get($config, $clave))->toBe(7, $variable);
            }
        }
    });
});
```

Implementación (sólo estas líneas; los comentarios y el resto de los archivos no cambian):
- `config/seguridad.php:120` `VariableDeEntorno::entero(env('SEGURIDAD_CODIGOS_POR_VENTANA'), 5)` → `VariableDeEntorno::enteroPositivo(env('SEGURIDAD_CODIGOS_POR_VENTANA'), 5)`.
- `:122` ídem `SEGURIDAD_VENTANA_CODIGOS_MINUTOS`, 30.
- `:124` `(int) env('SEGURIDAD_ANCHO_MAXIMO_IMAGEN', 2000)` → `VariableDeEntorno::enteroPositivo(env('SEGURIDAD_ANCHO_MAXIMO_IMAGEN'), 2000)`.
- `:138` `(int) env('SEGURIDAD_SUBIDA_MAXIMA_KB', 20480)` → `VariableDeEntorno::enteroPositivo(env('SEGURIDAD_SUBIDA_MAXIMA_KB'), 20480)`.
- `:140` y `:142` `entero(` → `enteroPositivo(` (`SEGURIDAD_INTENTOS_POR_CUENTA` 5, `SEGURIDAD_INTENTOS_POR_ORIGEN` 20).
- `:196` `(int) env('SEGURIDAD_FILTRACIONES_ESPERA', 3)` → `VariableDeEntorno::enteroPositivo(env('SEGURIDAD_FILTRACIONES_ESPERA'), 3)`.
- `config/session.php:36` `(int) env('SESSION_LIFETIME', 120)` → `VariableDeEntorno::enteroPositivo(env('SESSION_LIFETIME'), 120)`
  (el `use App\Support\VariableDeEntorno;` ya está en la línea 3).

Comprobación posterior: `grep -nE '\(int\) env\(|\(float\) env\(' config/*.php` no devuelve nada.

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Unit/Support/VariableDeEntornoEnteroTest.php && ! grep -nE "\((int|float)\) env\(" config/*.php'
```
(Rojo comprobado: `SESSION_LIFETIME='0'` → `Failed asserting that 0 is identical to 120`.)

Commit: `fix(config): topes, ventanas, tamaño de subida y vida de sesión nunca en 0, negativos ni booleanos`

## Tarea 3

Candados de rutas sobre el middleware efectivo.

Clase de ayuda nueva `tests/Support/MiddlewareDeRuta.php` (patrón de `tests/Support/ExpresionDeActions.php`; autoload
`Tests\\` ya cubre `tests/`):

```php
<?php

declare(strict_types=1);

namespace Tests\Support;

use App\Http\Middleware\AutenticarDispositivo;
use Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Routing\Route;

/**
 * El middleware que de verdad corre en una ruta, para los candados de rutas.
 *
 * `Route::gatherMiddleware()` devuelve los nombres tal como se escribieron:
 * no expande los grupos («web», «api», uno propio), no traduce los alias
 * («auth», «mfa») y no descuenta lo quitado con `withoutMiddleware()`. Un
 * candado escrito sobre esa lista da falso verde (una ruta con
 * `withoutMiddleware('mfa')` sigue listando «mfa») y falso rojo («auth» que
 * llega por un grupo no aparece). Acá se usa
 * `Router::gatherRouteMiddleware()`, que es lo que arma la tubería real: clases
 * con sus parámetros («Clase:param1,param2»).
 */
final class MiddlewareDeRuta
{
    /** @return list<string> */
    public static function efectivo(Route $ruta): array
    {
        return array_values(array_map(
            static fn (mixed $middleware): string => is_string($middleware) ? $middleware : get_debug_type($middleware),
            app('router')->gatherRouteMiddleware($ruta),
        ));
    }

    public static function contiene(Route $ruta, string $clase): bool
    {
        foreach (self::efectivo($ruta) as $middleware) {
            if (is_a(self::clase($middleware), $clase, true)) {
                return true;
            }
        }

        return false;
    }

    /**
     * Exige una sesión iniciada o un token de dispositivo. «AuthenticateSession»
     * (va en todo el grupo «web») NO cuenta: sólo invalida sesiones viejas y
     * deja pasar a quien no la tiene; por eso no sirve buscar «Authenticate» en
     * el texto.
     */
    public static function exigeLogin(Route $ruta): bool
    {
        return self::contiene($ruta, AuthenticatesRequests::class)
            || self::contiene($ruta, AutenticarDispositivo::class);
    }

    /**
     * Los parámetros de cada «throttle» de la ruta: ['30', '1', 'prefijo'] o
     * ['nombre-del-limitador'].
     *
     * @return list<list<string>>
     */
    public static function parametrosDeThrottle(Route $ruta): array
    {
        $throttles = [];

        foreach (self::efectivo($ruta) as $middleware) {
            if (is_a(self::clase($middleware), ThrottleRequests::class, true)) {
                $parametros = str_contains($middleware, ':') ? explode(':', $middleware, 2)[1] : '';
                $throttles[] = explode(',', $parametros);
            }
        }

        return $throttles;
    }

    private static function clase(string $middleware): string
    {
        return explode(':', $middleware, 2)[0];
    }
}
```

Test de aceptación nuevo `tests/Feature/MiddlewareDeRutaTest.php` (cada caso es uno que `gatherMiddleware()` lee mal):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Route;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Tests\Support\MiddlewareDeRuta;

/*
 * Los candados de rutas (RutasPublicasTest, ApiExigeSegundoFactorTest,
 * Catalogo/InstalarTest) leían `gatherMiddleware()`, que no expande grupos ni
 * descuenta `withoutMiddleware()`. Cada caso de acá es uno que esa lista leía mal.
 */

it('ve el login que llega por un grupo propio, que gatherMiddleware() no expande', function () {
    app('router')->middlewareGroup('sonda-panel', ['web', 'auth']);
    $ruta = Route::middleware('sonda-panel')->get('/sonda-auth-por-grupo', fn () => 'ok');

    expect($ruta->gatherMiddleware())->not->toContain('auth')
        ->and(MiddlewareDeRuta::exigeLogin($ruta))->toBeTrue();
});

it('descuenta lo quitado con withoutMiddleware(), que gatherMiddleware() sigue listando', function () {
    $ruta = Route::middleware(['web', 'auth', 'mfa'])->get('/api/sonda-sin-mfa', fn () => 'ok')
        ->withoutMiddleware('mfa');

    expect($ruta->gatherMiddleware())->toContain('mfa')
        ->and(MiddlewareDeRuta::contiene($ruta, ExigirSegundoFactor::class))->toBeFalse();
});

it('AuthenticateSession del grupo web no cuenta como login', function () {
    $ruta = Route::middleware('web')->get('/sonda-solo-web', fn () => 'ok');

    expect(implode(' ', MiddlewareDeRuta::efectivo($ruta)))->toContain('AuthenticateSession')
        ->and(MiddlewareDeRuta::exigeLogin($ruta))->toBeFalse();
});

it('el token de dispositivo del catálogo cuenta como login', function () {
    expect(MiddlewareDeRuta::exigeLogin(Route::getRoutes()->getByName('catalogo.ultima')))->toBeTrue();
});

it('separa los parámetros de cada throttle', function () {
    $ruta = Route::middleware(['throttle:30,1,sonda', 'throttle:catalogo-instalar'])->get('/sonda-throttle', fn () => 'ok');

    expect(MiddlewareDeRuta::parametrosDeThrottle($ruta))->toBe([['30', '1', 'sonda'], ['catalogo-instalar']]);
});
```

Cambios en los candados existentes (reemplazos exactos):

- `tests/Feature/Catalogo/InstalarTest.php`, cuerpo del `it('las dos rutas van por el grupo web (sesión y CSRF) y ninguna exige login', …)`
  (líneas 91-100) pasa a:
  ```php
      // El middleware EFECTIVO (grupos expandidos, alias resueltos): un «auth»
      // que llegara por un grupo no aparece en gatherMiddleware().
      foreach (['instalar.formulario', 'instalar.verificar'] as $nombre) {
          $ruta = Route::getRoutes()->getByName($nombre);
          expect($ruta)->not->toBeNull($nombre);

          expect(MiddlewareDeRuta::efectivo($ruta))->toContain(StartSession::class)
              ->and(MiddlewareDeRuta::efectivo($ruta))->toContain(PreventRequestForgery::class)
              ->and(MiddlewareDeRuta::exigeLogin($ruta))->toBeFalse("{$nombre} exige login");
      }

      expect(MiddlewareDeRuta::efectivo(Route::getRoutes()->getByName('instalar.verificar')))
          ->toContain(ThrottleRequests::class.':catalogo-instalar');
  ```
  y se agregan, en orden alfabético con los demás `use`:
  `use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;` (antes de `…Testing\RefreshDatabase`),
  `use Illuminate\Routing\Middleware\ThrottleRequests;` y `use Illuminate\Session\Middleware\StartSession;` (después de
  `…Log\Events\MessageLogged`), `use Tests\Support\MiddlewareDeRuta;` (al final).
- `tests/Feature/RutasPublicasTest.php:31-35`: las líneas `$middleware = implode(' ', $ruta->gatherMiddleware());` y el
  `if (preg_match('/(^|\s)auth(:|\s|$)|Authenticate|AutenticarDispositivo/', $middleware) === 1) { continue; }` pasan a
  ```php
          // Middleware efectivo, no los nombres escritos: ver Tests\Support\MiddlewareDeRuta.
          if (MiddlewareDeRuta::exigeLogin($ruta)) {
              continue;
          }
  ```
  y `use Tests\Support\MiddlewareDeRuta;` tras `use Illuminate\Support\Facades\Route;`. La lista esperada NO cambia
  (comprobado en el prototipo).
- `tests/Feature/ApiExigeSegundoFactorTest.php:58`: `->reject(fn ($ruta): bool => in_array('mfa', $ruta->gatherMiddleware(), true))`
  → `->reject(fn ($ruta): bool => MiddlewareDeRuta::contiene($ruta, ExigirSegundoFactor::class))`, con
  `use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;` tras `use Illuminate\Support\Facades\Route;` y
  `use Tests\Support\MiddlewareDeRuta;` tras `use Spatie\Permission\Models\Role;`.
- `tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:109-131`: se borran el comentario de «gatherMiddleware()»,
  `$grupos`, el closure `$expandir` y el `filter`/`reject` actuales; quedan
  ```php
      // Middleware EFECTIVO (Tests\Support\MiddlewareDeRuta): filtrar por el
      // nombre «auth» dejaba fuera las rutas cuyo login llega por un grupo o por
      // la clase del panel, y el candado no las medía.
      $sinControl = collect(Route::getRoutes())
          ->filter(fn ($ruta): bool => MiddlewareDeRuta::contiene($ruta, AuthenticatesRequests::class))
          ->reject(fn ($ruta): bool => MiddlewareDeRuta::contiene($ruta, AuthenticateSession::class))
          ->map(fn ($ruta): string => $ruta->uri())
          ->values()
          ->all();
  ```
  con `use Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests;` entre `use App\Models\User;` y
  `use Illuminate\Foundation\Testing\RefreshDatabase;`, y `use Tests\Support\MiddlewareDeRuta;` al final de los `use`
  (Pint `ordered_imports`).

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 3 --rojo 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Feature/MiddlewareDeRutaTest.php'
bash "$S/verificar.sh" topes-seguros 3 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Feature/MiddlewareDeRutaTest.php tests/Feature/Catalogo/InstalarTest.php tests/Feature/RutasPublicasTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php && ! grep -n "gatherMiddleware()" tests/Feature/Catalogo/InstalarTest.php tests/Feature/RutasPublicasTest.php tests/Feature/ApiExigeSegundoFactorTest.php'
```
(Rojo comprobado: `Class "Tests\Support\MiddlewareDeRuta" not found`. Con el arreglo: 25 tests en verde en los cuatro
primeros archivos y 15 en Rotar + VersionVigente.)

Commit: `test(rutas): candados sobre el middleware efectivo para no dar falso verde con grupos ni withoutMiddleware`

## Tarea 4

Prefijo propio en los dos `throttle:N,M`, sin cambiar números.

Test nuevo `tests/Feature/ThrottleConPrefijoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\Route;
use Tests\Support\MiddlewareDeRuta;

/*
 * `throttle:N,M` sin tercer parámetro cuenta con la llave
 * sha1(usuario) o sha1(dominio|IP) (ThrottleRequests::resolveRequestSignature):
 * dos rutas así comparten contador, y como en la municipalidad todos salen por
 * la misma IP, gastar una deja sin la otra a toda la oficina. Cada tope por
 * números lleva un prefijo propio de su ruta; los limitadores con nombre
 * («throttle:catalogo-instalar») ya tienen su propia llave.
 */

it('todo throttle por números lleva un prefijo propio y ninguno se comparte entre rutas', function () {
    $sinPrefijo = [];
    $rutasPorPrefijo = [];

    foreach (Route::getRoutes() as $ruta) {
        foreach (MiddlewareDeRuta::parametrosDeThrottle($ruta) as $parametros) {
            if (! is_numeric($parametros[0])) {
                continue;
            }

            $prefijo = trim($parametros[2] ?? '');

            if ($prefijo === '') {
                $sinPrefijo[] = $ruta->uri();
            } else {
                $rutasPorPrefijo[$prefijo][] = $ruta->uri();
            }
        }
    }

    expect($sinPrefijo)->toBe([], 'throttle sin prefijo en: '.implode(', ', $sinPrefijo));

    foreach ($rutasPorPrefijo as $prefijo => $uris) {
        expect(array_values(array_unique($uris)))->toHaveCount(1, "prefijo «{$prefijo}» compartido por: ".implode(', ', $uris));
    }
});

it('los topes conservan sus números: 30 por minuto la consulta vigente y 60 la subida del panel', function () {
    expect(MiddlewareDeRuta::efectivo(Route::getRoutes()->getByName('catalogo.vigente')))
        ->toContain(ThrottleRequests::class.':30,1,catalogo-vigente');

    $subida = collect(Route::getRoutes())->first(fn ($ruta): bool => str_ends_with($ruta->uri(), '/upload-file'));
    expect($subida)->not->toBeNull()
        ->and(MiddlewareDeRuta::efectivo($subida))->toContain(ThrottleRequests::class.':60,1,livewire-subida');
});
```

Implementación:
- `routes/catalogo.php:35` `->middleware('throttle:30,1')` → `->middleware('throttle:30,1,catalogo-vigente')`.
- `app/Providers/AppServiceProvider.php:250` `'throttle:60,1',` → `'throttle:60,1,livewire-subida',`.
- `tests/Feature/Catalogo/VersionVigenteTest.php:66` `->toContain('throttle:30,1')` → `->toContain('throttle:30,1,catalogo-vigente')`.

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 4 --rojo 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Feature/ThrottleConPrefijoTest.php'
bash "$S/verificar.sh" topes-seguros 4 'bash .superpowers/minimax/topes-seguros/run.sh php vendor/bin/pest tests/Feature/ThrottleConPrefijoTest.php tests/Feature/Catalogo/VersionVigenteTest.php'
```
(Rojo comprobado: `throttle sin prefijo en: livewire-<hash>/upload-file, catalogo/v1/apps/{paquete}/vigente`.)

Commit: `fix(rutas): prefijo propio en los throttle por números de la consulta vigente y la subida de Livewire`

## Tarea final

```bash
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/run.sh php -d memory_limit=1G vendor/bin/pest --exclude-group=lento --exclude-filter="AclDeRedisDelDespliegueTest|VersionDeFrankenphpTest"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/run.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/run.sh ./vendor/bin/pint --test'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

Se excluye el grupo `lento` (preset que exige `npm` en el PATH, `ci.yml:85`; la imagen de producción no lo trae) y
los dos archivos de abajo; el CI del Xeon corre la suite completa al abrir el PR. No se edita `phpunit.xml` ni `ci.yml`.

Línea base del prototipo con este contenedor (`--exclude-group=lento`): 1112 pasan, 57 omitidos, 3 riesgosos y 3 fallos
que YA fallan sin el cambio (comprobado con `git stash`): `tests/Unit/AclDeRedisDelDespliegueTest.php` (2 casos, salida
127: la imagen de producción no trae el binario que el test invoca) y `tests/Unit/VersionDeFrankenphpTest.php` (1 caso,
lista de archivos distinta en esta copia). Son del entorno, no de este plan, y ninguno toca config, rutas ni
middleware: por eso se excluyen con `--exclude-filter` y no se modifican. Con esa exclusión el prototipo queda en verde.

## Fuera de alcance

- Paquete `laravel-muni-mfa` (`Muni\Mfa\Support\VariableDeEntorno`): ya sanea con `max(1, …)`.
- `config/mail.php:44` `MAIL_PORT` sin cast (no es un tope de seguridad) y demás `env()` de fábrica de Laravel.
- Borrar `codigos_por_ventana`/`ventana_de_codigos_en_minutos` aunque no se consuman: se decide aparte.
- `CerrarSesionesRevocadasTest.php`, `MfaDelPaqueteTest.php:44`, `SinCabecerasArtesanalesTest.php:104`: comprueban
  presencia en rutas puntuales; no dan falso verde por grupos.
- Defectos 2 (interruptores) y 4 (purgas con plazo 0): no existen en este repo.
- Cambiar los números de cualquier `throttle` o limitador con nombre, `phpunit.xml`, `ci.yml`, `.env*`, despliegue.
- Los archivos de `.superpowers/` (preparación local, ignorados por git) no se commitean.

PLAN_LISTO
