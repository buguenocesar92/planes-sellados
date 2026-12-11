# Plan

Objetivo: que ningún valor de entorno mal puesto (vacío, `0`, negativo, `true`/`false`, decimal o texto) pueda (a) dejar el panel de RR.HH. bloqueado desde el primer intento fallido —por cuenta o, por origen, para toda la municipalidad, que sale por la misma IP— ni (b) acortar a 1 día el plazo de conservación de la bitácora de auditoría (Ley 21.719) que aplica `activitylog:clean`; que la subida temporal de Livewire deje de usar un contador de `throttle` sin prefijo propio; y que los candados de middleware de los tests miren el middleware resuelto y no den falso verde. Sin cambiar ningún número de límite ni ningún valor por omisión.

Repo `rrhh-graneros` (municipal), rama `bugfix/claude-topes-seguros-20261121` desde `develop` (`a4930ae`), worktree `/tmp/ai-worktrees/rrhh-graneros-claude-topes-seguros`. Versiones (`composer.json` / `composer.lock`): PHP `^8.4` (plataforma 8.5; imagen `rrhh-graneros-app:latest` con PHP 8.5.12), `laravel/framework ^13.0`, `filament/filament ^5.10`, `livewire` (el que trae Filament 5), `pestphp/pest ^4.7`, `laravel/pint ^1.13`, PHPStan con `phpstan.neon` (nivel 8), `muni-graneros/laravel-muni-mfa ^1.24`, `muni-graneros/laravel-muni-shared ^1.24`.

Preparación (ya hecha en el worktree; no forma parte del diff, todo está ignorado por `.gitignore`):
- `vendor/` instalado en el worktree con su propio `composer install --no-scripts` dentro de `rrhh-graneros-app:latest` (paquetes privados con `COMPOSER_AUTH` armado desde `gh auth token --user muni-graneros`, sin imprimir el token). **No correr `composer install` ni `composer update`.** Si faltara: `T="$(gh auth token --user muni-graneros)"; COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$T\"}}" docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -e COMPOSER_AUTH -v "$PWD":/app -w /app --entrypoint sh rrhh-graneros-app:latest -c 'composer install --no-interaction --no-progress --no-scripts'`.
- La suite necesita MariaDB (`RefreshDatabase`). El repo la corre con `make test` dentro del contenedor `app`, que no existe para el worktree. Se usa `.superpowers/minimax/topes-seguros/en-contenedor.sh '<comando>'` (ya creado): corre el comando en `rrhh-graneros-app:latest` contra una MariaDB 11 y un Redis 7 desechables (`topes-rrhh-db`, `topes-rrhh-redis`, red `topes-rrhh`) con las credenciales de PRUEBA públicas de `.github/workflows/ci.yml:64-70`, `APP_ENV=testing`, una `APP_KEY` desechable y `APP_LOCALE=es`/`APP_FALLBACK_LOCALE=en`/`APP_FAKER_LOCALE=es_ES`/`APP_TIMEZONE=America/Santiago` (lo que CI obtiene al copiar `.env.example`, `ci.yml:114-116`). Sin el locale, `PisoDeTiempoDeAutenticacionTest` falla también en `develop` intacto (compara `passwords.user` con `passwords.token`, que sólo coinciden en `lang/es`): no es un defecto de este plan. **No crear ni leer `.env`**: Pest muestra avisos de phpdotenv por el `.env` ausente; son esperados y no cambian el código de salida.
- Commits siempre con `git commit --only -- <rutas>` (índice compartido) y sin atribución a IA.

## Diagnóstico

1. **Topes de intentos del panel con `(int) env()`.** `config/seguridad.php:39` `'intentos_por_cuenta' => (int) env('SEGURIDAD_INTENTOS_POR_CUENTA', 5)` y `:41` `'intentos_por_origen' => (int) env('SEGURIDAD_INTENTOS_POR_ORIGEN', 20)`. `env('X', 5)` sólo aplica el default cuando la variable está AUSENTE: con `X=` devuelve `''` y `(int) ''` es 0; con `X=true` `Env::get` devuelve el booleano `true` y `(int) true` es 1. `app/Filament/Pages/Auth/Ingresar.php:176-182` pasa esos topes a `RateLimiter::tooManyAttempts()`. En `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`, con tope `0` (o negativo) `attempts >= max` siempre se cumple y en cuanto existe el `:timer` —lo crea el primer `RateLimiter::hit` de `Ingresar.php:210-211`— devuelve `true`: el **primer** fallo deja fuera del panel a la cuenta, y por origen a toda la municipalidad, durante 60 s, aun con la contraseña correcta. Con 1, el segundo intento. Reproducido en prototipo: `configConEntornoVacio('seguridad', [...=> ''])['intentos_por_cuenta']` da `0` (16 casos en rojo, ver Tarea 1).
2. **`VariableDeEntorno::entero()` acepta booleanos y decimales.** `app/Support/VariableDeEntorno.php:46-57`: `is_int(true)` es falso, `is_scalar(true)` verdadero e `is_numeric('1')` verdadero, así que `entero(true, 30)` da **1**; `entero('1.5', 30)` da 1. Hoy nadie en `app/` ni `config/` lo usa (sólo `interruptor` en `config/seguridad.php:34` y `lista` en `config/proxies.php:34`), así que endurecerlo no cambia ningún comportamiento vigente. Se agrega `enteroPositivo()` para topes y plazos.
3. **Plazo de conservación de la bitácora (purga/retención de datos personales).** `config/activitylog.php:52` `'clean_after_days' => max(1, VariableDeEntorno::entero(env('AUDITORIA_CONSERVACION_DIAS'), 365))` usa el `entero` de `Muni\Shared\Support\VariableDeEntorno` (`vendor/muni-graneros/laravel-muni-shared/src/Support/VariableDeEntorno.php:46-57`, mismo código que el punto 2): `AUDITORIA_CONSERVACION_DIAS=true` → 1, `=0` → 1, `=-30` → 1, `=1.5` → 1. Con 1 día, `activitylog:clean` (comando del paquete spatie; hoy NO está agendado en `routes/console.php`, se corre a mano) borra toda la bitácora salvo la de ayer: el registro de actividades de tratamiento de un sistema con RUN y fecha de nacimiento de toda la dotación. El comando es del vendor y no admite guarda propia; la defensa va en la config: lo inválido vale 365, nunca acorta. El test vigente `tests/Feature/ConfiguracionBitacoraTest.php:58-60` fija `'0'` → 1 y se reemplaza (decisión: un 0 no es un plazo válido). Reproducido: `0`, `-30`, `true` y `1.5` dan 1 (4 casos en rojo, Tarea 2).
4. **Subida temporal de Livewire con `throttle` sin prefijo.** `app/Providers/AppServiceProvider.php:66-70` (`throttle` en la `:67`) fija `livewire.temporary_file_upload.middleware` a `['throttle:60,1', 'auth', 'mfa']`. `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:85-98` arma la llave como `$prefix.$this->resolveRequestSignature($request)`; sin tercer argumento `$prefix` es `''` y la firma de `:224` es `sha1(id del usuario)` (o `sha1(dominio|IP)` sin sesión): cualquier otro `throttle:N,M` sin prefijo compartiría ese contador. Comprobado con `php artisan route:list --json -v`: hoy la única ruta con `ThrottleRequests` numérico es `POST livewire-53ac0bbe/upload-file` (`livewire.upload-file`, `ThrottleRequests:60,1`); las de passkey usan el limitador con nombre `muni-mfa-passkey` (llave propia). El choque es latente, no activo: el arreglo es el prefijo `livewire-subida` (mismos 60/1) y un candado que impide la siguiente ruta numérica sin prefijo. Rutas web/api propias: `routes/web.php` y `routes/api.php` no tienen ningún `throttle` (el `throttle:6,1` de `web.php:13` es un comentario histórico).
5. **Tests de middleware con `gatherMiddleware()`.** `tests/Feature/ApiExigeSegundoFactorTest.php:58` y `tests/Feature/MfaDelPaqueteTest.php:39`. `vendor/laravel/framework/src/Illuminate/Routing/Route.php:1060-1071` devuelve los nombres escritos sin expandir grupos ni descontar `excludedMiddleware()`; `Router::gatherRouteMiddleware()` (`Router.php:845-848`) es lo que corre de verdad. Reproducido: una ruta `api/` con `->middleware(['web','auth','mfa'])->withoutMiddleware('mfa')` pasa el candado actual (falso verde; 1 caso en rojo, Tarea 4). Y un `mfa` metido dentro de un grupo propio daría falso rojo.
6. **Lo que NO existe en este repo (no se incluye):** interruptor booleano que se apague con vacío — `SEGURIDAD_LIMITAR_INTENTOS` ya usa `VariableDeEntorno::interruptor` (`config/seguridad.php:34-37`, candado en `tests/Unit/ConfigEnvVaciaTest.php:85-106`), igual `MFA_ENABLED`/`MFA_SHOW_CODE` y `ACTIVITYLOG_ENABLED`; comandos propios de purga con plazo — `app/Console/Commands/CleanOperationalData.php` vacía tablas sin plazo (lista `TABLAS` vacía, exige `--force`/confirmación) y los respaldos (`config/backup.php:374-407`) y `queue:prune-failed --hours=24` (`routes/console.php:50`) tienen números fijos en código; otros `(int)/(float) env()` — sólo `config/sentry.php:45-66`, que no son topes ni plazos (tasas de muestreo e id de organización; fuera de alcance).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son guardas de validación al leer la config (un método estático más en el helper que ya existe), un argumento extra del middleware y dos candados de tests: no hay variación de comportamiento que justifique Strategy ni otro patrón.

## Tarea 1

`VariableDeEntorno::entero()` endurecido + `enteroPositivo()` + topes de intentos del panel seguros.

Archivos: modificar `app/Support/VariableDeEntorno.php` (método `entero`, líneas 42-57, y nuevo `enteroPositivo` a continuación), `config/seguridad.php:39,41`; crear `tests/Unit/VariableDeEntornoTest.php`; añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`.

Tests de aceptación. `tests/Unit/VariableDeEntornoTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/**
 * `(int) env()` convierte una variable vacía en 0 y `X=true` en 1 (`env()`
 * devuelve el booleano `true` y `(int) true` es 1). En un tope de intentos o en
 * un plazo de conservación cualquiera de los dos invierte la regla: con tope 0
 * el primer fallo deja fuera a la cuenta —o a toda la municipalidad, que sale
 * por la misma IP— y con un plazo de 1 día `activitylog:clean` vacía la
 * bitácora. Sólo un entero escrito tal cual manda; lo demás vale el valor por
 * omisión.
 */
describe('entero', function () {
    it('un entero escrito tal cual manda, también el cero y los negativos', function (mixed $valor, int $esperado): void {
        expect(VariableDeEntorno::entero($valor, 30))->toBe($esperado);
    })->with([
        'cadena' => ['10', 10],
        'con espacios' => [' 45 ', 45],
        'cero' => ['0', 0],
        'negativo' => ['-5', -5],
        'entero nativo' => [7, 7],
    ]);

    it('vacío, booleano, decimal o texto vale el valor por omisión', function (mixed $valor): void {
        expect(VariableDeEntorno::entero($valor, 30))->toBe(30);
    })->with([
        'ausente' => [null],
        'vacía' => [''],
        'en blanco' => ['  '],
        'true' => [true],
        'false' => [false],
        'decimal' => ['1.5'],
        'decimal nativo' => [2.0],
        'exponente' => ['1e3'],
        'texto' => ['treinta'],
        'arreglo' => [['30']],
    ]);
});

describe('enteroPositivo', function () {
    it('un entero de 1 o más manda', function (mixed $valor, int $esperado): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 20))->toBe($esperado);
    })->with([
        'el piso justo' => ['1', 1],
        'cadena' => ['50', 50],
        'entero nativo' => [3, 3],
    ]);

    it('cero, negativo, vacío, booleano o no entero vale el valor por omisión', function (mixed $valor): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 20))->toBe(20);
    })->with([
        'cero' => ['0'],
        'cero nativo' => [0],
        'negativo' => ['-1'],
        'vacía' => [''],
        'true' => [true],
        'false' => [false],
        'decimal' => ['0.5'],
        'texto' => ['veinte'],
    ]);
});
```

Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php` (usa su helper `configConEntornoVacio`, definido en el mismo archivo):

```php

describe('SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN', function () {
    it('vacías, en cero, negativas, booleanas o no enteras valen 5 y 20, nunca 0 ni 1', function () {
        // RateLimiter::tooManyAttempts() con tope 0 da verdadero apenas existe el
        // temporizador de la llave: el PRIMER fallo dejaba fuera a la cuenta o, por
        // origen, a toda la municipalidad, aun con la contraseña correcta.
        // `X=true` llega como booleano y `(int) true` es 1: el mismo efecto.
        foreach (['', '  ', '0', '-3', 'true', 'false', '1.5', 'cinco'] as $valor) {
            $seguridad = configConEntornoVacio('seguridad', [
                'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
                'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
            ]);

            expect($seguridad['intentos_por_cuenta'])->toBe(5, "SEGURIDAD_INTENTOS_POR_CUENTA='{$valor}'")
                ->and($seguridad['intentos_por_origen'])->toBe(20, "SEGURIDAD_INTENTOS_POR_ORIGEN='{$valor}'");
        }
    });

    it('sin las variables valen 5 y 20', function () {
        $seguridad = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => null,
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => null,
        ]);

        expect($seguridad['intentos_por_cuenta'])->toBe(5)->and($seguridad['intentos_por_origen'])->toBe(20);
    });

    it('un valor explícito de 1 o más manda', function () {
        $seguridad = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '3',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => '50',
        ]);

        expect($seguridad['intentos_por_cuenta'])->toBe(3)->and($seguridad['intentos_por_origen'])->toBe(50);
    });
});
```

Rojo esperado (comprobado en prototipo): 16 fallos — `enteroPositivo` no existe (11 casos), `entero(true|false|'1.5'|2.0|'1e3', 30)` no da 30 (4 casos: `true` da 1, `'1.5'` da 1, `2.0` da 2, `'1e3'` da 1000) y `SEGURIDAD_INTENTOS_POR_CUENTA=''` da 0.

Implementación. En `app/Support/VariableDeEntorno.php` reemplazar el docblock y el cuerpo de `entero` (líneas 42-57) por lo siguiente, y dejar `lista` igual:

```php
    /**
     * Entero: sólo un entero escrito tal cual (con o sin espacios alrededor)
     * manda, incluido un `0` explícito. Vacío, en blanco, booleano (`env()`
     * convierte `X=true` en `true`, y `(int) true` es 1), decimal, exponente o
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
     * Entero de 1 o más, para topes de intentos, ventanas y plazos de
     * conservación: un `0` o un negativo explícito también vale el valor por
     * omisión. Con tope 0, `RateLimiter::tooManyAttempts()` bloquea desde el
     * primer fallo; con plazo 0 una purga lo borra todo.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero >= 1 ? $entero : $porOmision;
    }
```

En `config/seguridad.php` reemplazar las líneas 39-41 por:

```php
    // Vacía, en cero, negativa, booleana o no entera = el valor por omisión:
    // con tope 0 el PRIMER fallo dejaba fuera a la cuenta (o, por origen, a
    // toda la municipalidad, que sale por la misma IP) durante el minuto.
    'intentos_por_cuenta' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5),

    'intentos_por_origen' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20),
```

(El `use App\Support\VariableDeEntorno;` ya está en la línea 30.) No tocar `Ingresar.php`.

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php"'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php"'
```

Commit: `fix(seguridad): topes de intentos del panel sin cero ni booleanos desde el entorno`

## Tarea 2

Plazo de conservación de la bitácora: un valor inválido nunca lo acorta.

Archivos: modificar `config/activitylog.php` (import de la línea 3, comentario de las líneas 43-47 y línea 52); modificar `tests/Feature/ConfiguracionBitacoraTest.php:58-60`.

Test de aceptación. En `tests/Feature/ConfiguracionBitacoraTest.php` reemplazar el test de las líneas 58-60 (`it('un plazo de conservación en cero tampoco puede borrar toda la bitácora', ... ->toBe(1); });`) por:

```php
it('un plazo de conservación en cero, negativo, booleano o no entero vale el año por omisión', function (string $valor) use ($configConVariable) {
    // Con 0 —o con `true`, que env() convierte en booleano y el entero leía
    // como 1— el plazo quedaba en un día y `activitylog:clean` borraba toda la
    // bitácora salvo la de ayer. El registro de actividades de tratamiento es
    // obligatorio: un valor que no sea un plazo válido no puede acortarlo.
    expect($configConVariable($valor)['clean_after_days'])->toBe(365, "AUDITORIA_CONSERVACION_DIAS={$valor}");
})->with(['0', '-30', 'true', 'false', '1.5', 'un año']);
```

Rojo esperado (comprobado): 4 fallos (`0`, `-30`, `true`, `1.5` dan 1); `false` y `un año` ya dan 365.

Implementación. En `config/activitylog.php`:
- línea 3: `use Muni\Shared\Support\VariableDeEntorno;` → `use App\Support\VariableDeEntorno;` (su `interruptor`, usado en la línea 28, es idéntico al del paquete).
- reemplazar las líneas 43-47 del comentario por:

```php
     * La variable DEFINIDA PERO VACÍA (`AUDITORIA_CONSERVACION_DIAS=`) no vale 0:
     * `VariableDeEntorno::enteroPositivo()` la trata como ausente y manda 365.
     * Lo mismo un 0, un negativo, un booleano (`X=true` llega como `true` y se
     * leía como 1) o un no entero: con un plazo de 0 o 1 día `activitylog:clean`
     * borraría la bitácora entera, y el registro de actividades es obligatorio.
     * Un valor que no es un plazo válido nunca ACORTA la conservación.
```

- línea 52: `'clean_after_days' => VariableDeEntorno::enteroPositivo(env('AUDITORIA_CONSERVACION_DIAS'), 365),`

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ConfiguracionBitacoraTest.php"'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ConfiguracionBitacoraTest.php tests/Unit/ActividadActivitylog5Test.php"'
```

Commit: `fix(auditoria): plazo de conservación de la bitácora sin acortarse por un valor inválido`

## Tarea 3

Prefijo propio en el `throttle` de la subida temporal de Livewire + candado.

Archivos: modificar `app/Providers/AppServiceProvider.php:66-67` (`throttle:60,1` en la `:67`); crear `tests/Feature/ThrottleConPrefijoPropioTest.php`.

Test de aceptación. `tests/Feature/ThrottleConPrefijoPropioTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\Route;

/**
 * `throttle:N,M` sin tercer argumento arma la llave del contador como
 * `'' . sha1(id del usuario)` (o `sha1(dominio|IP)` sin sesión): toda ruta
 * limitada así comparte UN contador con las demás, cada una con su propio tope.
 * En una municipalidad, donde todos salen por la misma IP, una ruta ruidosa
 * agotaría el cupo de otra que no tiene nada que ver. Cada `throttle` numérico
 * lleva su prefijo propio; los limitadores con nombre (`throttle:muni-mfa-passkey`)
 * ya tienen llave propia.
 *
 * Se mira el middleware RESUELTO (`gatherRouteMiddleware`): expande grupos y
 * alias y descuenta lo excluido, que es lo que de verdad corre.
 */

/** @return list<string> «uri → middleware» de cada throttle numérico sin prefijo */
function throttlesNumericosSinPrefijo(): array
{
    $sinPrefijo = [];

    foreach (Route::getRoutes() as $ruta) {
        foreach (app('router')->gatherRouteMiddleware($ruta) as $middleware) {
            if (! is_string($middleware) || ! str_starts_with($middleware, ThrottleRequests::class.':')) {
                continue;
            }

            $parametros = explode(',', substr($middleware, strlen(ThrottleRequests::class) + 1));

            if (is_numeric($parametros[0]) && trim($parametros[2] ?? '') === '') {
                $sinPrefijo[] = $ruta->uri().' → '.$middleware;
            }
        }
    }

    return $sinPrefijo;
}

it('ningún throttle numérico comparte contador con otro: todos llevan prefijo propio', function () {
    $sinPrefijo = throttlesNumericosSinPrefijo();

    expect($sinPrefijo)->toBe([], "throttle sin prefijo propio:\n".implode("\n", $sinPrefijo));
});

it('la subida temporal de Livewire conserva su tope de 60 por minuto con contador propio', function () {
    $ruta = Route::getRoutes()->getByName('livewire.upload-file');

    expect($ruta)->not->toBeNull()
        ->and(app('router')->gatherRouteMiddleware($ruta))
        ->toContain(ThrottleRequests::class.':60,1,livewire-subida');
});

it('el candado detecta un throttle numérico sin prefijo', function () {
    Route::middleware('throttle:5,1')->get('/sonda-throttle-sin-prefijo', fn () => 'ok');

    expect(throttlesNumericosSinPrefijo())->toContain('sonda-throttle-sin-prefijo → '.ThrottleRequests::class.':5,1');
});
```

Rojo esperado (comprobado): 2 fallos — el candado lista `livewire-53ac0bbe/upload-file → Illuminate\Routing\Middleware\ThrottleRequests:60,1` y la subida no contiene `:60,1,livewire-subida`. El tercero (el candado detecta la sonda) pasa ya en rojo: es la prueba de que el candado no es ciego.

Implementación. En `app/Providers/AppServiceProvider.php`, en el bloque que empieza en la línea 62 («Y dos puntos que ese mecanismo NO alcanza…»), dejar el comentario y cambiar sólo:

```php
        //
        // El tercer argumento del throttle es el prefijo de su contador: sin él la
        // llave es sólo el id del usuario y la compartiría cualquier otro
        // `throttle:N,M` del sistema (ver ThrottleConPrefijoPropioTest).
        config()->set('livewire.temporary_file_upload.middleware', [
            'throttle:60,1,livewire-subida',
            'auth',
            'mfa',
        ]);
```

(las cuatro líneas de comentario se insertan justo antes de `config()->set(`; `'auth'`, `'mfa'` y `FilePreviewController::$middleware` no cambian).

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 3 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ThrottleConPrefijoPropioTest.php"'
bash "$S/verificar.sh" topes-seguros 3 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ThrottleConPrefijoPropioTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/LivewireSinVistaPreviaSvgTest.php"'
```

Commit: `fix(livewire): contador propio para el throttle de la subida temporal`

## Tarea 4

Candados de middleware con el middleware resuelto (`gatherRouteMiddleware`), no con `gatherMiddleware()`.

Archivos: modificar `tests/Feature/ApiExigeSegundoFactorTest.php` (import y el test de las líneas 55-64) y `tests/Feature/MfaDelPaqueteTest.php` (imports y líneas 37-44).

Paso rojo (TDD sobre el propio candado). En `tests/Feature/ApiExigeSegundoFactorTest.php`, añadir `use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;` tras `use Illuminate\Support\Facades\Route;` y reemplazar el test de las líneas 55-64 (`it('ninguna ruta del grupo api queda sin el segundo factor', ...)`) por el bloque de abajo, pero **primero con la línea `->reject(...)` del helper escrita con la lógica vieja**: `->reject(fn ($ruta): bool => in_array('mfa', $ruta->gatherMiddleware(), true))`. Correr la verificación `--rojo`: el test «el candado detecta una ruta de api/ que excluye el segundo factor» falla (`Failed asserting that an array contains 'api/sonda-sin-segundo-factor'`) — es el falso verde. Luego dejar el `->reject(...)` como en el bloque (resuelto) y correr la verificación verde.

Bloque final (completo):

```php
/**
 * Las rutas de `api/` cuyo middleware RESUELTO no incluye el segundo factor.
 *
 * `$ruta->gatherMiddleware()` devuelve los nombres tal como se escribieron: no
 * expande grupos (un `mfa` metido en un grupo propio daba falso rojo) ni descuenta
 * `withoutMiddleware('mfa')` (una ruta que lo excluye daba falso verde). Lo que
 * corre de verdad es lo que arma `gatherRouteMiddleware()`.
 *
 * @return list<string>
 */
function rutasApiSinSegundoFactor(): array
{
    return collect(Route::getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with($ruta->uri(), 'api/'))
        ->reject(fn ($ruta): bool => in_array(ExigirSegundoFactor::class, app('router')->gatherRouteMiddleware($ruta), true))
        ->map(fn ($ruta): string => $ruta->uri())
        ->values()
        ->all();
}

it('ninguna ruta del grupo api queda sin el segundo factor', function () {
    $sinMfa = rutasApiSinSegundoFactor();

    expect($sinMfa)->toBe([], 'hay rutas de api/ sin el segundo factor: '.implode(', ', $sinMfa));
});

it('el candado detecta una ruta de api/ que excluye el segundo factor', function () {
    Route::middleware(['web', 'auth', 'mfa'])
        ->withoutMiddleware('mfa')
        ->get('api/sonda-sin-segundo-factor', fn () => 'ok');

    expect(rutasApiSinSegundoFactor())->toContain('api/sonda-sin-segundo-factor');
});
```

En `tests/Feature/MfaDelPaqueteTest.php`: añadir `use Illuminate\Auth\Middleware\Authenticate;` tras `use App\Models\User;` y `use Illuminate\Session\Middleware\StartSession;` tras `use Illuminate\Foundation\Testing\RefreshDatabase;`, y reemplazar las líneas 39-44 (desde `$middleware = collect($ruta->gatherMiddleware())...` hasta `->toBeTrue();`) por:

```php
    // El middleware RESUELTO (grupos y alias expandidos, exclusiones descontadas):
    // `gatherMiddleware()` sólo ve los nombres escritos y no se entera de un
    // `withoutMiddleware()`.
    $middleware = collect(app('router')->gatherRouteMiddleware($ruta))->map(fn ($m) => (string) $m);

    expect($ruta->uri())->toBe('verificar-mfa')
        ->and((string) $ruta->getAction('uses'))->toContain(VerificarMfa::class)
        ->and($middleware->all())->toContain(StartSession::class, Authenticate::class, RechazarSesionRecordada::class)
        ->and($middleware->contains(fn (string $m) => str_contains($m, 'PoliticaDelPanel')))->toBeTrue();
```

(`StartSession` viene del grupo `web`, `Authenticate` del alias `auth`, `RechazarSesionRecordada` del alias `sesion.no.recordada` de `bootstrap/app.php:58`; ya importado en la línea 3.) Ningún otro test del repo usa `gatherMiddleware()` (comprobado con grep).

Verificación:

```bash
bash "$S/verificar.sh" topes-seguros 4 --rojo 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ApiExigeSegundoFactorTest.php"'
bash "$S/verificar.sh" topes-seguros 4 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/MfaDelPaqueteTest.php" && ! grep -rnE "^[[:space:]]*[^*/[:space:]].*->gatherMiddleware\(" tests'
```

Commit: `test(rutas): candados de middleware sobre el middleware resuelto`

## Tarea final

```bash
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "php -d memory_limit=1G vendor/bin/pest"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/en-contenedor.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- Los paquetes compartidos: `Muni\Shared\Support\VariableDeEntorno::entero()` (`laravel-muni-shared`, mismo defecto con booleanos y decimales; afecta a todo repo que lo use para topes o plazos) y `Muni\Mfa\Support\VariableDeEntorno::entero()` (`laravel-muni-mfa`, piso 1: `MFA_TOPE_DIARIO=0` da 1 código por día; fijado por `tests/Unit/ConfigEnvVaciaTest.php:138-144`). Se corrigen en sus repos.
- `config/sentry.php:45-66` (`(int)`/`(float) env()` de muestreo e id de organización): no son topes ni plazos.
- `app/Console/Commands/CleanOperationalData.php`: vacía tablas sin plazo, con confirmación y lista vacía; no es una purga por retención.
- Agendar `activitylog:clean` o cambiar el plazo de 365 días (lo fija el municipio).
- Cambiar números de límite, ventanas o valores por omisión; tocar `Ingresar.php`, las rutas de passkey (`throttle:muni-mfa-passkey`) o `FilePreviewController::$middleware`.
- `composer install`/`update`, `.env`, el `docker-compose*.yml` y los workflows.

PLAN_LISTO
