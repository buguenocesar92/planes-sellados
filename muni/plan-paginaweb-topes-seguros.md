# Plan

Objetivo: que los topes de intentos del panel y la duración de la sesión de `paginaweb-graneros` no puedan quedar en 0, 1
o negativos por una variable de entorno vacía, booleana o mal escrita, y que cada ruta con `throttle:N,M` lleve su propio
contador (prefijo) en vez de compartir uno solo por visitante. Sin cambiar ningún número de tope.

Repo y rama: `paginaweb-graneros`, worktree `/tmp/ai-worktrees/paginaweb-graneros-claude-topes-seguros`, rama
`bugfix/claude-topes-seguros-20261121` (base `develop` = `237a61e`). Laravel 13.42.0, Filament 5, Livewire (vendor),
Pest 4, PHP 8.5 (`config.platform.php`), Larastan 3.

Aplicabilidad a `web-graneros`: `~/Dev/muni/web-graneros` NO es otro sistema: su `origin` es el mismo
`github.com/muni-graneros/paginaweb-graneros` y su worktree `/tmp/ai-worktrees/web-graneros-claude-topes-seguros` está en
el mismo commit `237a61e` y con la misma rama. Los ocho archivos que toca este plan son idénticos byte a byte en ambos
(comprobado con `git show <ref>:<archivo> | sha1sum`). El plan se aplica tal cual en cualquiera de los dos, pero se debe
construir y publicar en UNO solo: dos ramas homónimas empujadas al mismo remoto chocan.

### Preparación del entorno de pruebas (una vez, desde la raíz del worktree)

El worktree no tiene `vendor/` ni `.env`. Los tests corren en un contenedor desechable con la imagen local
`ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local` (PHP 8.5, sin composer) contra una MariaDB desechable con
credenciales de prueba (las de `ci.yml`: base `sistema_test`, usuario `sistema`; contraseña de prueba `prueba`). Nada de
secretos reales: `.env` sale de `.env.example` y `APP_KEY` se genera.

```bash
docker network create pw-topes-net 2>/dev/null || true
docker run -d --name pw-topes-db --network pw-topes-net \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=prueba \
  -e MARIADB_ROOT_PASSWORD=prueba-root mariadb:11.8
docker run -d --name pw-topes-redis --network pw-topes-net redis:7-alpine
# Paquetes muni-graneros/* privados: token de la cuenta muni-graneros, nunca impreso.
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  docker run --rm -e COMPOSER_AUTH -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/app -w /app composer:2.11.2 \
  install --no-interaction --no-progress --no-scripts --ignore-platform-reqs
cp .env.example .env
docker run --rm --entrypoint '' -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app \
  ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php artisan key:generate
```

`vendor/` y `.env` están ignorados por git: no entran a ningún commit. `phpunit.xml` fuerza `DB_DATABASE=sistema_test`,
caché y sesión `array` y cola `sync`; el contenedor necesita `DB_HOST=pw-topes-db`, `DB_PASSWORD=prueba` y
`REDIS_HOST=pw-topes-redis` (tres tests usan Redis). Nunca correr dos Pest a la vez contra la misma base: `RefreshDatabase`
se pisa y salen decenas de `QueryException` falsas. Al cerrar:
`docker rm -f pw-topes-db pw-topes-redis && docker network rm pw-topes-net`.

Fallos PREEXISTENTES de este entorno (idénticos en `237a61e` sin ningún cambio, comprobado): 9 tests que dependen de
herramientas que el contenedor no tiene o de `.git` accesible — `tests/Unit/CredencialesDeDesarrolloTest.php` (5:
`docker: not found` y el escáner sobre git), `tests/Feature/PaginarLibroTest.php` (3: conversión de PDF),
`tests/Feature/ImagenesDelPanelSeSirvenTest.php` (1: enlace público de storage). En CI (`ci.yml`) corren con sus
herramientas. La suite completa de la Tarea final saldrá con esos 9 en rojo y ninguno más: cualquier otro fallo es de
este cambio.

Prototipo: todo el plan se probó en una copia (`.../scratchpad/proto-topes-paginaweb/`): los tests de cada tarea fallan con
el código de `237a61e` y pasan con el cambio; PHPStan `[OK] No errors` y Pint `PASS` con el cambio aplicado.

## Diagnóstico

1. **Topes de intentos con `(int) env()`** — `config/seguridad.php:39` (`'intentos_por_cuenta' => (int)
   env('SEGURIDAD_INTENTOS_POR_CUENTA', 5)`) y `config/seguridad.php:41` (`'intentos_por_origen' => (int)
   env('SEGURIDAD_INTENTOS_POR_ORIGEN', 20)`). `Illuminate\Support\Env::get()` aplica el valor por omisión sólo si la
   variable está AUSENTE: `X=` llega `''` y `(int) ''` = 0; `X=true` llega `true` (Laravel convierte `true`/`(true)`) y
   `(int) true` = 1; `X=2.5` = 2; `X=-5` = -5. Lo consume `app/Filament/Pages/Auth/Ingresar.php:178-179` →
   `RateLimiter::tooManyAttempts($llave, $tope)`. En el vendor (`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`):
   `attempts >= maxAttempts` con tope 0 es siempre cierto, y en cuanto existe el `:timer` (lo crea el primer `hit()` de
   `Ingresar.php:211-212`, ventana 60 s) devuelve `true`. Es decir: tope 0 o negativo = UN intento fallido por minuto, y
   tope 1 (`true`) = lo mismo. El tope por ORIGEN cuenta por IP y la municipalidad sale por una sola: un error de
   contraseña de cualquier funcionario deja a toda la municipalidad sin panel un minuto, repetible por cualquiera desde
   fuera con una cuenta inventada.
2. **Duración de sesión con `(int) env()`** — `config/session.php:36` (`'lifetime' => (int) env('SESSION_LIFETIME', 120)`).
   `SESSION_LIFETIME=` = 0: la cookie de sesión se emite ya vencida (nadie logra entrar); `true` = 1 minuto. No abre un
   hueco, pero es una expiración de seguridad leída igual de mal; se arregla con el mismo helper y el archivo ya importa
   `App\Support\VariableDeEntorno` (línea 3).
3. **`VariableDeEntorno::entero()` acepta lo que debería rechazar** — `app/Support/VariableDeEntorno.php:45-56`: con
   `is_scalar()` + `is_numeric()` deja pasar `true` (→ `'1'` → 1), `'2.5'` (→ 2) y `'5e1'` (→ 5). Hoy no lo llama nadie en
   `app/` ni `config/` (las llamadas de `config/muni-mfa.php:71,73` usan `Muni\Mfa\Support\VariableDeEntorno`, del paquete,
   que ya es estricta y con piso 1). Se endurece y se agrega `enteroPositivo()` para topes.
4. **`throttle:N,M` sin prefijo comparte contador** — `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:85-98`:
   la llave es `$prefix.$this->resolveRequestSignature($request)`, y la firma (`:224-233`) es `sha1(id de usuario)` o
   `sha1(dominio|IP)`; los números NO entran en la llave. Rutas afectadas:
   - `routes/sitio.php:52-54` — `sitio.buscar`, `throttle:20,1` (público, por IP).
   - `routes/sitio.php:204-206` — `sitio.ferias.en-vivo`, `throttle:60,1` (público, por IP; el navegador lo consulta
     periódicamente). Comparte llave con el buscador: 20 consultas del resumen en vivo en un minuto, desde la IP
     municipal, dejan el buscador en 429 para toda la oficina.
   - `routes/api.php:20` — grupo `onboarding.*` (`tour`, `complete`, `reset`), `throttle:60,1` (por cuenta).
   - Subida temporal de Livewire (`livewire.upload-file`): `config('livewire.temporary_file_upload.middleware')` no está
     definido (no hay `config/livewire.php`; `AppServiceProvider.php:203-212` sólo fija `preview_mimes` y `rules`), así que
     `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadConfiguration.php:104` usa `throttle:60,1` a
     secas: misma llave por cuenta que el tour (y que el buscador si el funcionario navega el sitio con sesión).
   `sitio.ferias.consulta-inscripcion` (`routes/sitio.php:215`) usa el limitador con nombre `consulta-inscripcion`
   (`AppServiceProvider.php:455`), que arma su propia llave: no está afectado.
5. **Tests con `gatherMiddleware()`** — `tests/Feature/OnboardingProtegidoTest.php:21` y `:27-28` miran la lista DECLARADA
   (`vendor/.../Routing/Route.php:1060-1071`: middleware de la ruta + del controlador, sin restar `excludedMiddleware` ni
   resolver alias). Un `->withoutMiddleware('mfa')` en esas rutas dejaría el test en verde con la ruta desprotegida; y
   `str_starts_with($m, 'throttle:')` no comprueba el contador. Lo que corre es `app('router')->gatherRouteMiddleware($ruta)`
   (`Router.php:845-848`: alias resueltos, grupos expandidos, excluidos restados), como ya hacen
   `tests/Feature/CerrarSesionesRevocadasTest.php:232` y `tests/Feature/Ferias/ConsultaDeInscripcionRutaTest.php:233`.

Defectos del encargo que NO existen en este repo:
- **Interruptor booleano que se apaga vacío**: ya resuelto. `config/seguridad.php:34-37` usa
  `VariableDeEntorno::interruptor()` y `tests/Unit/ConfigEnvVaciaTest.php` lo cubre (vacío = valor seguro).
- **Purgas/retención con plazo 0 o negativo**: no hay ningún comando de purga con plazo configurable.
  `app/Console/Commands/CleanOperationalData.php` vacía tablas por lista fija (hoy vacía), sin plazo; `config/backup.php`
  usa constantes, no `env()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos funciones puras en una clase de soporte que ya existe
  (`App\Support\VariableDeEntorno`) y un tercer parámetro en cuatro declaraciones de `throttle`; un patrón sólo añadiría
  indirección.

## Tarea 1

Endurecer `VariableDeEntorno::entero()`, agregar `enteroPositivo()` y usarlo en los dos topes de `config/seguridad.php`
y en `SESSION_LIFETIME`.

Cambios (exactos):

`app/Support/VariableDeEntorno.php` — reemplazar el docblock y el cuerpo de `entero()` (líneas 41-56) por lo siguiente, y
agregar `enteroPositivo()` justo debajo (antes de `lista()`):

```php
    /**
     * Entero: sólo un entero escrito tal cual (`5`, ` 5 `, `-3`) manda. Vacío,
     * en blanco, booleano (`true` en el `.env` llega como `true` y `(int)` lo
     * leería 1), decimal, notación científica o texto = valor por omisión.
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
     * Entero positivo, para topes y ventanas: lo que `entero()` rechaza y
     * además el cero o un negativo = valor por omisión. Un tope 0 no apaga el
     * limitador: deja pasar uno por ventana, y en una municipalidad que sale a
     * internet por una sola dirección eso deja fuera a todos.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero >= 1 ? $entero : $porOmision;
    }
```

`config/seguridad.php:39,41`:

```php
    'intentos_por_cuenta' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5),

    'intentos_por_origen' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20),
```

`config/session.php:36`:

```php
    'lifetime' => VariableDeEntorno::enteroPositivo(env('SESSION_LIFETIME'), 120),
```

Tests de aceptación.

Nuevo `tests/Unit/VariableDeEntornoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/**
 * Lo que devuelve `env()` no es siempre una cadena: Laravel convierte `true`,
 * `false`, `null` y `empty` escritos en el `.env` a sus valores de PHP. Un
 * `(int)` suelto leía `true` como 1 y una cadena vacía como 0, y en un tope de
 * intentos las dos cosas dejan a la municipalidad entera fuera del panel.
 */
describe('entero', function () {
    it('un entero escrito tal cual manda, también el cero y los negativos', function () {
        expect(VariableDeEntorno::entero('7', 5))->toBe(7)
            ->and(VariableDeEntorno::entero(' 7 ', 5))->toBe(7)
            ->and(VariableDeEntorno::entero('0', 5))->toBe(0)
            ->and(VariableDeEntorno::entero('-3', 5))->toBe(-3)
            ->and(VariableDeEntorno::entero(9, 5))->toBe(9);
    });

    it('booleanos, decimales, notación científica, texto, vacío y ausente valen el valor por omisión', function (mixed $valor) {
        expect(VariableDeEntorno::entero($valor, 5))->toBe(5);
    })->with([
        'true' => [true],
        'false' => [false],
        'null' => [null],
        'vacía' => [''],
        'en blanco' => ['   '],
        'decimal' => ['2.5'],
        'float' => [2.5],
        'científica' => ['5e1'],
        'texto' => ['cinco'],
        'número con texto' => ['5 intentos'],
        'arreglo' => [['5']],
    ]);
});

describe('enteroPositivo', function () {
    it('un entero mayor que cero manda', function () {
        expect(VariableDeEntorno::enteroPositivo('1', 5))->toBe(1)
            ->and(VariableDeEntorno::enteroPositivo('40', 5))->toBe(40)
            ->and(VariableDeEntorno::enteroPositivo(12, 5))->toBe(12);
    });

    it('cero, negativos y todo lo que entero() rechaza valen el valor por omisión', function (mixed $valor) {
        expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
    })->with([
        'cero' => ['0'],
        'cero entero' => [0],
        'negativo' => ['-1'],
        'true' => [true],
        'vacía' => [''],
        'decimal' => ['0.5'],
        'texto' => ['muchos'],
    ]);
});
```

Agregar al FINAL de `tests/Unit/ConfigEnvVaciaTest.php` (usa su helper `configConEntornoVacio()` y los `use` de
`Container` y `Application` que el archivo ya tiene):

```php

describe('SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN', function () {
    // Con un tope 0 el limitador deja pasar UN intento por ventana: un solo
    // error de contraseña cierra el panel un minuto a toda la municipalidad,
    // que sale a internet por la misma dirección. `true` se leía 1: lo mismo.
    $variables = ['intentos_por_cuenta' => ['SEGURIDAD_INTENTOS_POR_CUENTA', 5], 'intentos_por_origen' => ['SEGURIDAD_INTENTOS_POR_ORIGEN', 20]];

    it('sin la variable, vacía, booleana, cero, negativa, decimal o no numérica valen el tope por omisión', function () use ($variables) {
        foreach ($variables as $clave => [$variable, $porOmision]) {
            foreach ([null, '', '  ', 'true', 'false', '(true)', '0', '-5', '2.5', 'veinte'] as $valor) {
                expect(configConEntornoVacio('seguridad', [$variable => $valor])[$clave])
                    ->toBe($porOmision, "{$variable}=".var_export($valor, true));
            }
        }
    });

    it('un entero positivo explícito manda', function () use ($variables) {
        foreach ($variables as $clave => [$variable]) {
            expect(configConEntornoVacio('seguridad', [$variable => '8'])[$clave])->toBe(8)
                ->and(configConEntornoVacio('seguridad', [$variable => ' 1 '])[$clave])->toBe(1);
        }
    });
});

describe('SESSION_LIFETIME', function () {
    // 0 deja la cookie de sesión vencida al emitirla (nadie puede entrar) y
    // `true` la dejaba en un minuto. Misma aplicación prestada que en
    // SESSION_HTTP_ONLY: config/session.php llama a storage_path().
    $duracion = function (?string $valor): mixed {
        $previo = Container::getInstance();
        new Application(dirname(__DIR__, 2));

        try {
            return configConEntornoVacio('session', ['SESSION_LIFETIME' => $valor])['lifetime'];
        } finally {
            Container::setInstance($previo);
        }
    };

    it('sin la variable, vacía, booleana, cero, negativa o no numérica vale 120 minutos', function () use ($duracion) {
        foreach ([null, '', 'true', '0', '-1', '1.5', 'dos horas'] as $valor) {
            expect($duracion($valor))->toBe(120, 'SESSION_LIFETIME='.var_export($valor, true));
        }
    });

    it('un entero positivo explícito manda', function () use ($duracion) {
        expect($duracion('480'))->toBe(480);
    });
});
```

Comprobado en el prototipo: con el código de `237a61e` fallan 14 (los de `enteroPositivo` por método inexistente, los de
`entero` con `true`/`'2.5'`/`'5e1'`, y los de config con `''`/`true`/`0`); con el cambio pasan 39 (102 aserciones).

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" topes-seguros 1 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php'
```

(Son tests Unit: no necesitan la MariaDB.)

Commit: `fix(config): los topes de intentos y la duración de sesión no caen a 0 o 1 por una variable vacía o booleana`

## Tarea 2

Prefijo propio en cada `throttle:N,M` (mismos números) y tests que miran el middleware que de verdad corre.

Cambios (exactos):

`routes/sitio.php:52-54` — el buscador:

```php
        // Con prefijo propio: sin él, la llave del contador es sólo quién
        // pregunta y suma con cualquier otra ruta con `throttle:N,M`.
        Route::get('/buscar', BuscadorController::class)
            ->name('buscar')
            ->middleware('throttle:20,1,buscador');
```

`routes/sitio.php:206` — el resumen en vivo de la feria: `->middleware('throttle:60,1');` pasa a
`->middleware('throttle:60,1,ferias-en-vivo');` (sólo esa línea de la ruta `ferias.en-vivo`).

`routes/api.php:18-20` — completar el comentario y el prefijo del grupo:

```php
// Sesenta por minuto es holgado para lo que hace el tour —una lectura al entrar
// y una escritura al terminarlo— y corta cualquier repetición automática. Con
// prefijo propio, para no sumar en el mismo contador que la subida de archivos
// del panel o el buscador (`throttle:N,M` a secas arma la llave sólo con la
// cuenta).
Route::middleware(['web', 'auth', 'mfa', 'throttle:60,1,onboarding'])
```

`app/Providers/AppServiceProvider.php` — al PRINCIPIO de `register()` (línea 59-60, antes del comentario de la cookie de
sesión). **En `register()`, nunca en `boot()`**: `vendor/muni-graneros/laravel-muni-mfa/src/MuniMfaServiceProvider.php:295-303`
(`protegerSubidasYPrevisualizaciones()`, en el `boot()` del paquete) lee este mismo valor y le agrega `auth` y `mfa`.
Fijarlo en el `boot()` del sistema corre DESPUÉS y los borra: la subida temporal queda sin sesión ni segundo factor
(comprobado en el prototipo: falla `MfaDelPaqueteTest` «la subida temporal y la previsualización siguen exigiendo sesión y
segundo factor»).

```php
        // Livewire limita la subida temporal con `throttle:60,1` a secas: sin
        // prefijo, ese contador es el mismo de cualquier otra ruta con
        // `throttle:N,M` para la misma cuenta. Mismo tope, contador propio.
        // Va en register() y NO en boot(): laravel-muni-mfa, en SU boot(), le
        // agrega «auth» y «mfa» a este mismo valor; fijarlo después en boot()
        // los borraba y dejaba la subida sin sesión ni segundo factor.
        config()->set('livewire.temporary_file_upload.middleware', 'throttle:60,1,livewire-subida');

```

Tests de aceptación.

Nuevo `tests/Feature/ThrottleConPrefijoPropioTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\Route;

/**
 * `throttle:N,M` sin tercer parámetro arma la llave del contador sólo con quién
 * pregunta (la cuenta, o el dominio y la IP): todas las rutas que lo usan suman
 * en el MISMO contador aunque declaren topes distintos. Veinte refrescos del
 * resumen de una feria dejaban sin buscador a quien lo tenía abierto, y como
 * la municipalidad sale por una sola dirección, a toda la oficina. Cada ruta
 * lleva su prefijo y los números no cambian.
 *
 * Se mira lo que de verdad corre (`gatherRouteMiddleware`: alias resueltos,
 * grupos expandidos y lo excluido con `withoutMiddleware` ya restado), no la
 * lista declarada.
 */
if (! function_exists('throttlesQueCorren')) {
    /**
     * @return list<string> parámetros de cada ThrottleRequests de la ruta
     */
    function throttlesQueCorren(string $nombre): array
    {
        $ruta = Route::getRoutes()->getByName($nombre);
        expect($ruta)->not->toBeNull("No existe la ruta {$nombre}");

        return collect(app('router')->gatherRouteMiddleware($ruta))
            ->filter(fn (mixed $m): bool => is_string($m) && str_starts_with($m, ThrottleRequests::class.':'))
            ->map(fn (string $m): string => substr($m, strlen(ThrottleRequests::class) + 1))
            ->values()
            ->all();
    }
}

it('cada ruta limitada conserva su tope y lleva su propio contador', function (string $nombre, string $parametros) {
    expect(throttlesQueCorren($nombre))->toBe([$parametros]);
})->with([
    'buscador público' => ['sitio.buscar', '20,1,buscador'],
    'resumen en vivo de la feria' => ['sitio.ferias.en-vivo', '60,1,ferias-en-vivo'],
    'tour: leer' => ['onboarding.tour', '60,1,onboarding'],
    'tour: completar' => ['onboarding.complete', '60,1,onboarding'],
    'tour: reiniciar' => ['onboarding.reset', '60,1,onboarding'],
    'subida temporal de Livewire' => ['livewire.upload-file', '60,1,livewire-subida'],
]);

it('el contador propio de la subida no le quita la sesión ni el segundo factor que agrega laravel-muni-mfa', function () {
    $ruta = Route::getRoutes()->getByName('livewire.upload-file');
    $corre = app('router')->gatherRouteMiddleware($ruta);

    expect($corre)->toContain(app('router')->getMiddleware()['mfa'])
        ->and(collect($corre)->contains(fn (mixed $m): bool => is_string($m) && str_starts_with($m, app('router')->getMiddleware()['auth'])))->toBeTrue();
});

it('ninguna ruta usa un tope numérico sin prefijo, y ningún prefijo se comparte entre rutas distintas', function () {
    $porPrefijo = [];

    foreach (Route::getRoutes() as $ruta) {
        foreach (app('router')->gatherRouteMiddleware($ruta) as $middleware) {
            if (! is_string($middleware) || ! str_starts_with($middleware, ThrottleRequests::class.':')) {
                continue;
            }

            $parametros = explode(',', substr($middleware, strlen(ThrottleRequests::class) + 1));
            if (! is_numeric($parametros[0])) {
                continue; // limitador con nombre: su llave la arma RateLimiter::for()
            }

            $donde = $ruta->getName() ?? $ruta->uri();
            expect($parametros[2] ?? '')->not->toBe('', "{$donde} usa throttle sin prefijo");
            $porPrefijo[$parametros[2]][] = $donde;
        }
    }

    // Las tres rutas del tour comparten cupo a propósito: es un solo uso.
    $grupos = collect($porPrefijo)->map(fn (array $rutas): array => collect($rutas)->sort()->values()->all())->sortKeys()->all();
    expect($grupos)->toBe([
        'buscador' => ['sitio.buscar'],
        'ferias-en-vivo' => ['sitio.ferias.en-vivo'],
        'livewire-subida' => ['livewire.upload-file'],
        'onboarding' => ['onboarding.complete', 'onboarding.reset', 'onboarding.tour'],
    ]);
});
```

`tests/Feature/OnboardingProtegidoTest.php` — agregar `use Illuminate\Routing\Middleware\ThrottleRequests;` después de
`use Illuminate\Foundation\Testing\RefreshDatabase;`, y reemplazar los dos primeros tests (líneas 17-31) por:

```php
// Se mira lo que de verdad corre (`gatherRouteMiddleware`: alias resueltos,
// grupos expandidos y lo excluido con `withoutMiddleware` ya restado). La lista
// declarada (`gatherMiddleware`) seguía diciendo «mfa» aunque la ruta lo
// excluyera.
it('las rutas del tour exigen el segundo factor', function (string $nombre) {
    $ruta = Route::getRoutes()->getByName($nombre);
    expect($ruta)->not->toBeNull();

    $mfa = app('router')->getMiddleware()['mfa'];

    expect(app('router')->gatherRouteMiddleware($ruta))->toContain($mfa);
})->with(['onboarding.tour', 'onboarding.complete', 'onboarding.reset']);

it('las rutas del tour están limitadas por intentos, con su propio contador', function (string $nombre) {
    $ruta = Route::getRoutes()->getByName($nombre);
    expect($ruta)->not->toBeNull();

    expect(app('router')->gatherRouteMiddleware($ruta))
        ->toContain(ThrottleRequests::class.':60,1,onboarding');
})->with(['onboarding.tour', 'onboarding.complete', 'onboarding.reset']);
```

Los tests `sin identificarse no se llega al tour` y `con el segundo factor pendiente tampoco` quedan como están.

Comprobado en el prototipo: con el código de `237a61e` fallan 10 (6 del dataset, el barrido global —primero
`livewire.upload-file usa throttle sin prefijo`— y los 3 de throttle del tour; los 3 de `mfa` pasan, el código es
correcto ahí; también pasa el nuevo de `auth`/`mfa` de la subida, que es un candado contra la regresión de `boot()`); con
el cambio pasan 16 y, junto con `MfaDelPaqueteTest`, 27 (80 aserciones).

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" --network pw-topes-net -e DB_HOST=pw-topes-db -e DB_PASSWORD=prueba -e REDIS_HOST=pw-topes-redis -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php -d memory_limit=1G vendor/bin/pest tests/Feature/ThrottleConPrefijoPropioTest.php tests/Feature/OnboardingProtegidoTest.php'
bash "$S/verificar.sh" topes-seguros 2 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" --network pw-topes-net -e DB_HOST=pw-topes-db -e DB_PASSWORD=prueba -e REDIS_HOST=pw-topes-redis -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php -d memory_limit=1G vendor/bin/pest tests/Feature/ThrottleConPrefijoPropioTest.php tests/Feature/OnboardingProtegidoTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/Ferias/ConsultaDeInscripcionRutaTest.php'
```

Commit: `fix(rutas): cada throttle lleva su propio contador y los tests miran el middleware que corre`

## Tarea final

Suite completa: esperado en este contenedor `9 failed` exactamente, los preexistentes listados en la preparación
(prototipo, suite completa sin Redis y con la versión `boot()` del cambio: `13 failed, 75 skipped, 2291 passed` = los 9
de entorno + 3 de Redis + el de `MfaDelPaqueteTest` que motivó pasar a `register()`; después del arreglo a `register()`
y con Redis se re-corrieron sólo los archivos afectados, NO la suite completa). Cualquier otro
nombre en rojo se corrige antes de pedir revisión.

```bash
bash "$S/verificar.sh" topes-seguros final 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" --network pw-topes-net -e DB_HOST=pw-topes-db -e DB_PASSWORD=prueba -e REDIS_HOST=pw-topes-redis -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local php -d memory_limit=1G vendor/bin/pest'
bash "$S/verificar.sh" topes-seguros final 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" topes-seguros final 'docker run --rm --entrypoint "" -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/pint --test'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- Cambiar cualquier número de tope o ventana (20/min del buscador, 60/min del resumen en vivo, del tour y de la subida,
  5/20 de intentos de ingreso, 120 min de sesión).
- `(int) env()` que no son de seguridad: `config/flickr.php:34`, `config/youtube.php:27,29,31,58` (cachés y cantidades de
  contenido; un 0 sólo deja de cachear o trae menos).
- `config/muni-mfa.php:71,73`: ya usan `Muni\Mfa\Support\VariableDeEntorno::entero()` del paquete, estricta y con piso 1.
- Otros tests que usan `gatherMiddleware()` (`tests/Feature/MfaDelPaqueteTest.php:36-41`,
  `tests/Feature/CacheDePaginaNoLlevaTokenTest.php:43`, `tests/Feature/CerrarSesionesRevocadasTest.php:204`,
  `tests/Feature/Ferias/ConsultaDeInscripcionRutaTest.php:228`): no son de throttle y los dos últimos ya contrastan con
  `gatherRouteMiddleware`; revisarlos es otra tarea.
- `Ingresar.php:178-179` (`(int) config(...)`): con la config saneada ya no recibe 0; no se toca.
- Publicar `config/livewire.php`, comandos de purga (no existen), `CleanOperationalData`.
- Push, PR y despliegue; construir la misma rama también en `~/Dev/muni/web-graneros` (mismo remoto).

PLAN_LISTO
