# Plan

Objetivo: que `privacidad:purgar` no pueda borrar de más por un plazo mal escrito en el entorno, y que los topes de intentos de acceso al panel no queden en 0 o 1 por la misma vía. Hoy los cuatro plazos de `config/privacidad.php` y los dos topes de `config/seguridad.php` se leen con `(int) env()`: una variable vacía vale 0, `true` vale 1 y `12.5` vale 12, y el comando los usa sin validar. Tras el cambio: (a) `VariableDeEntorno::entero()` rechaza booleanos y no enteros (cae al valor por omisión); (b) nace `VariableDeEntorno::enteroPositivo()` para los topes que no pueden fallar cerrados; (c) la purga falla **sin borrar ni modificar nada** si algún plazo no es un entero de 1 o más, con un mensaje claro y sin la línea «Purga aplicada». Es el mismo patrón ya aplicado en `seguridad-graneros` (commits `f97a93ae`, `6e84a448`, `a5552a5d`).

Rama: `bugfix/claude-purgas-seguras-20261121` (desde `develop`), worktree `/tmp/ai-worktrees/control-acceso-graneros-claude-purgas-seguras`. Commits con `git commit --only -- <rutas>`. Sin cambios en `composer.json`, migraciones ni dependencias.

## Diagnóstico

1. `app/Console/Commands/PurgarDatosPersonales.php:39`: `now()->subHours((int) config('privacidad.vencimiento_comando_sin_ack_horas', 48))`. Con 0 vence (marca `failed`, olvida el rostro y la clave de puerta) **todos** los comandos `pending`/`sent`, también los que un equipo encendido todavía iba a acusar. Esto corre en las líneas 41-61, ANTES de cualquier otra comprobación: una validación posterior llegaría tarde.
2. `app/Console/Commands/PurgarDatosPersonales.php:63`: `(int) config('privacidad.comandos_terminados_dias', 30)`; con 0 la consulta de 69-74 alcanza todos los comandos `done`/`failed` y la línea 104 los borra.
3. `app/Console/Commands/PurgarDatosPersonales.php:77`: `(int) config('privacidad.marcaciones_dias', 730)`; con 0 la línea 105 borra **todas** las marcaciones nominativas (`access_events`); con un negativo, también las de hoy.
4. `app/Console/Commands/PurgarDatosPersonales.php:79`: `(int) config('privacidad.volcado_crudo_dias', 30)`; con 0 las líneas 106-107 vacían todo `access_events.raw` y `device_users.raw`.
5. `config/privacidad.php:26,36,43,51`: los cuatro plazos son `(int) env('PRIVACIDAD_…', N)`. `env()` sólo aplica el default con la variable AUSENTE: `PRIVACIDAD_MARCACIONES_DIAS=` da `''` → 0; `=true` da el booleano `true` → 1; `=abc` → 0; `=12.5` → 12. Nombres reales de las variables: `PRIVACIDAD_COMANDOS_DIAS`, `PRIVACIDAD_COMANDO_SIN_ACK_HORAS`, `PRIVACIDAD_MARCACIONES_DIAS`, `PRIVACIDAD_VOLCADO_CRUDO_DIAS`.
6. `config/seguridad.php:39,41`: `intentos_por_cuenta` y `intentos_por_origen` con `(int) env()`. Los consume `app/Filament/Pages/Auth/Ingresar.php:174-177` (`RateLimiter::tooManyAttempts($llave, $tope)`). Verificado en `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128-139`: `tooManyAttempts()` devuelve `true` cuando `attempts >= $maxAttempts` **y** existe el `:timer`; el timer lo crea `hit()` (`increment()`, líneas 161-182) en el primer fallo (`contarIntentoFallido`, `Ingresar.php:204-212`, decay 60 s). Con tope 0 (variable vacía) o 1 (`true`): el primer ingreso pasa (no hay timer, `resetAttempts`), el PRIMER fallo crea el timer y desde ahí todo ingreso -incluido el correcto, porque `puedeSeguirIntentando()` se evalúa antes de autenticar- queda bloqueado 60 s. En el tope por ORIGEN eso deja sin panel a toda la municipalidad (salen por la misma IP) con una sola contraseña mal escrita. Con negativos, igual que 0. No es «sin límite»: es fallar cerrado como denegación de servicio. Por eso el tope cae al valor por omisión en vez de hacer fallar algo.
7. `app/Support/VariableDeEntorno.php:45-56` YA existe `entero()`, pero acepta `true` (`is_scalar(true)` y `is_numeric('1')`) → 1, y `'12.5'`/`'1e3'` (`is_numeric`) → 12/1000. Su único consumidor hoy es `config/activitylog.php:28` (`AUDITORIA_CONSERVACION_DIAS`): con `=true` el `activitylog:clean` diario borraba todo el registro de auditoría de más de un día. El arreglo de la Tarea 1 lo cubre también.
8. `config()` puede traer un valor no entero aun con la Tarea 2 (un `config()->set` o un `config:cache` hecho con otro código): por eso el comando valida `is_int($valor) && $valor >= 1` sobre lo que recibe, no sólo confía en el archivo de config.
9. Sin constancia de borrado: el comando no escribe `activity_log`; su única constancia es la línea `Purga aplicada: …` (`PurgarDatosPersonales.php:109-116`). Al fallar no debe imprimirla. Agendado en `routes/console.php:34-36` (`dailyAt('00:30')`); un `FAILURE` deja la tarea en rojo, que es lo que se quiere.
10. Tests existentes que tocan esto y deben seguir verdes: `tests/Feature/RetencionDatosPersonalesTest.php`, `tests/Feature/ComandosSinAckVencenTest.php`, `tests/Unit/ConfigEnvVaciaTest.php` (helper `configConEntornoVacio()`, líneas 19-63), `tests/Feature/IntentosDeAccesoAlPanelTest.php`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`. `tests/Unit/VariableDeEntornoTest.php` no existe.
11. Versiones (`composer.json` / boost): PHP `^8.4` (imagen 8.5), Laravel 13, Pest 4, PHPUnit 12, Larastan 3 (`phpstan.neon`, nivel 8, sólo `app`), Pint 1. Constantes de clase tipadas (`private const array`) son válidas desde PHP 8.3.
12. Cómo se corren los tests en este repo: `Makefile:69` (`make test` = `docker compose exec -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`) y `ci.yml:118-134` (`./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`, `php -d memory_limit=1G ./vendor/bin/pest`, contra MariaDB 11 `sistema_test`/`sistema`/`sistema_pass`). El worktree NO tiene `vendor/` ni stack levantado: los comandos del plan van por `.superpowers/minimax/purgas-seguras/en-contenedor.sh '<cmd>'` (imagen `control-acceso-graneros-app:latest`, PHP 8.5, MariaDB 11 `purgas-seguras-ca-db` y Redis 7 `purgas-seguras-ca-redis` desechables en la red `purgas-seguras-ca`, `APP_ENV=testing`; con `APP_ENV` distinto el chequeo de arranque de producción rechaza `DB_PASSWORD=sistema_pass` y PHPStan no arranca). Preparación única, antes de la Tarea 1 (la hace el arquitecto, no es tarea del plan): copiar el script a esa ruta e instalar dependencias con `COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" docker run --rm -u 1000:1000 -e HOME=/tmp -e COMPOSER_AUTH -v "$PWD":/app -w /app --entrypoint composer control-acceso-graneros-app:latest install --no-interaction --no-scripts --prefer-dist --no-progress` (los paquetes `muni-graneros/*` son privados). Los warnings `file_get_contents(/app/.env)` de Pest son por la ausencia de `.env` en el worktree y no cambian el código de salida. Fallas PREEXISTENTES de ese contenedor, idénticas con y sin el cambio (medido en el prototipo): 7 tests de `tests/Unit/RedisEndurecidoTest.php` («el ACL temporal…»), `tests/Feature/PoliticaDeContenidoTest.php` («el tiempo real puede abrir su websocket») y `tests/Feature/Seguridad/ReintentosDeRedEnCiTest.php` (5); dependen del entorno del runner de CI, no del diff.
13. Prototipo verificado fuera del repo (copia del worktree en `scratchpad/proto-purgas-control-acceso/`): sin el arreglo, los tests nuevos fallan (12 en `VariableDeEntornoTest`, 13 en `ConfigEnvVaciaTest`, 29 de 30 en `PurgaConPlazoInvalidoTest`); con el arreglo, verdes, `pint --test` PASS y PHPStan `[OK] No errors`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es validación de entrada en dos puntos (lectura del entorno y guarda al inicio del comando) sobre una clase de soporte estática que ya existe; un Strategy o un Value Object para cuatro enteros sería más código que el defecto.

## Tarea 1

`VariableDeEntorno::entero()` rechaza booleanos y no enteros; nace `enteroPositivo()`.

Archivos: `app/Support/VariableDeEntorno.php` (modificar `entero()`, agregar `enteroPositivo()`), `tests/Unit/VariableDeEntornoTest.php` (nuevo).

Implementación (mínima):

```php
    /**
     * Entero: vacío, en blanco, no numérico o con decimales = valor por
     * omisión. Un `0` o un negativo explícitos sí mandan: quien los usa decide
     * si los acepta (la purga de `privacidad:purgar` los rechaza).
     *
     * Un BOOLEANO también vale el valor por omisión: `env()` convierte la
     * palabra «true» en el booleano `true`, y `(int) true` —o `(string) true`,
     * que es `'1'`— es 1. `PRIVACIDAD_MARCACIONES_DIAS=true` dejaba la
     * conservación de las marcaciones en UN día. Y `'12.5'` no es un plazo en
     * días: antes se truncaba a 12 en silencio.
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (is_bool($valor) || ! is_scalar($valor) || preg_match('/^[+-]?\d+$/', trim((string) $valor)) !== 1) {
            return $porOmision;
        }

        return (int) trim((string) $valor);
    }

    /**
     * Entero de 1 o más: la regla de `entero()` y, además, un cero o un
     * negativo valen el valor por omisión. Para los topes que no pueden fallar
     * cerrados, como los intentos de acceso al panel: con 0, el limitador de
     * Laravel bloquea la cuenta (o la oficina entera, en el tope por origen)
     * tras el primer intento fallido.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero >= 1 ? $entero : $porOmision;
    }
```

Test de aceptación, `tests/Unit/VariableDeEntornoTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
 * `env()` convierte la palabra «true» en el booleano `true`, y `(int) true` o
 * `(string) true` dan 1: un `PRIVACIDAD_MARCACIONES_DIAS=true` mal escrito
 * dejaba la conservación de las marcaciones en UN día. Un booleano, un texto o
 * un número con decimales no son un entero: valen el valor por omisión
 * (auditoría del 21-nov-2026, mismo criterio que seguridad-graneros).
 */
describe('VariableDeEntorno::entero', function () {
    it('un valor que no es un entero vale el valor por omisión', function (mixed $valor) {
        expect(VariableDeEntorno::entero($valor, 90))->toBe(90);
    })->with([
        'true' => [true],
        'false' => [false],
        'vacía' => [''],
        'en blanco' => ['  '],
        'ausente' => [null],
        'texto' => ['abc'],
        'con decimales' => ['12.5'],
        'notación científica' => ['1e3'],
        'un arreglo' => [[]],
    ]);

    it('un entero o un texto entero manda, incluidos el cero y los negativos', function (mixed $valor, int $esperado) {
        expect(VariableDeEntorno::entero($valor, 90))->toBe($esperado);
    })->with([
        'entero' => [30, 30],
        'texto' => ['30', 30],
        'con espacios' => [' 45 ', 45],
        'cero' => ['0', 0],
        'cero entero' => [0, 0],
        'negativo' => ['-5', -5],
    ]);
});

describe('VariableDeEntorno::enteroPositivo', function () {
    it('cero, negativo o no entero vale el valor por omisión', function (mixed $valor) {
        expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
    })->with([
        'true' => [true],
        'false' => [false],
        'vacía' => [''],
        'cero' => ['0'],
        'cero entero' => [0],
        'negativo' => ['-5'],
        'texto' => ['abc'],
        'con decimales' => ['12.5'],
    ]);

    it('un entero de 1 o más manda', function () {
        expect(VariableDeEntorno::enteroPositivo('1', 5))->toBe(1)
            ->and(VariableDeEntorno::enteroPositivo(8, 5))->toBe(8)
            ->and(VariableDeEntorno::enteroPositivo(' 12 ', 5))->toBe(12);
    });
});
```

Rojo esperado: fallan `true`, `con decimales`, `notación científica` de `entero` y todo `enteroPositivo` (método inexistente). Confirmarlo ANTES de implementar.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 1 --rojo 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/VariableDeEntornoTest.php"'
bash "$S/verificar.sh" purgas-seguras 1 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php"'
```

Commit: `fix(config): un booleano o un número con decimales en el .env ya no se leen como entero`

## Tarea 2

Los cuatro plazos de `config/privacidad.php` se leen con `VariableDeEntorno::entero()`.

Archivos: `config/privacidad.php` (agregar `use App\Support\VariableDeEntorno;` tras `<?php` y reemplazar las cuatro lecturas, mismos nombres de variable y mismos defaults: `VariableDeEntorno::entero(env('PRIVACIDAD_COMANDOS_DIAS'), 30)`, `…(env('PRIVACIDAD_COMANDO_SIN_ACK_HORAS'), 48)`, `…(env('PRIVACIDAD_MARCACIONES_DIAS'), 730)`, `…(env('PRIVACIDAD_VOLCADO_CRUDO_DIAS'), 30)`), `tests/Unit/ConfigEnvVaciaTest.php` (agregar al final; no tocar lo existente).

Test de aceptación, agregar al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php

/*
 * Plazos de conservación de `privacidad:purgar` (Ley 21.719). Con `(int) env()`,
 * `PRIVACIDAD_MARCACIONES_DIAS=true` valía 1 día y `PRIVACIDAD_MARCACIONES_DIAS=`
 * valía 0: la purga nocturna borraba todas las marcaciones nominativas. Un valor
 * que no es un entero vale el valor por omisión documentado; un 0 o un negativo
 * explícitos llegan tal cual y es el comando el que se niega a purgar con ellos.
 */
describe('Plazos de config/privacidad.php', function () {
    $plazos = [
        'PRIVACIDAD_COMANDOS_DIAS' => ['comandos_terminados_dias', 30],
        'PRIVACIDAD_COMANDO_SIN_ACK_HORAS' => ['vencimiento_comando_sin_ack_horas', 48],
        'PRIVACIDAD_MARCACIONES_DIAS' => ['marcaciones_dias', 730],
        'PRIVACIDAD_VOLCADO_CRUDO_DIAS' => ['volcado_crudo_dias', 30],
    ];

    it('un valor que no es un entero vale el plazo por omisión, nunca 1 ni 0', function (string $valor) use ($plazos) {
        foreach ($plazos as $variable => [$clave, $porOmision]) {
            expect(configConEntornoVacio('privacidad', [$variable => $valor])[$clave])->toBe($porOmision, "{$variable}='{$valor}'");
        }
    })->with(['true', 'false', '', ' ', 'abc', '12.5']);

    it('sin la variable vale el plazo por omisión', function () use ($plazos) {
        foreach ($plazos as $variable => [$clave, $porOmision]) {
            expect(configConEntornoVacio('privacidad', [$variable => null])[$clave])->toBe($porOmision, $variable);
        }
    });

    it('un entero explícito manda, también el cero y los negativos', function (string $valor, int $esperado) use ($plazos) {
        foreach ($plazos as $variable => [$clave]) {
            expect(configConEntornoVacio('privacidad', [$variable => $valor])[$clave])->toBe($esperado, "{$variable}={$valor}");
        }
    })->with([['45', 45], ['0', 0], ['-5', -5]]);
});

describe('AUDITORIA_CONSERVACION_DIAS con un booleano o decimales', function () {
    it('true, false o 12.5 valen los 365 días por omisión, nunca 1', function (string $valor) {
        expect(configConEntornoVacio('activitylog', ['AUDITORIA_CONSERVACION_DIAS' => $valor])['delete_records_older_than_days'])->toBe(365);
    })->with(['true', 'false', '12.5']);
});
```

Rojo esperado (con la Tarea 1 ya hecha): fallan los seis casos de «un valor que no es un entero…» (config todavía en `(int) env()`); el bloque de `AUDITORIA_CONSERVACION_DIAS` ya pasa por la Tarea 1 (es candado de regresión, no parte del rojo). El `--rojo` se mide sobre el `describe` de privacidad.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 2 --rojo 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --filter=\"Plazos de config/privacidad.php\""'
bash "$S/verificar.sh" purgas-seguras 2 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VariableDeEntornoTest.php"'
```

Commit: `fix(privacidad): los plazos de conservación se leen con VariableDeEntorno y no con (int) env()`

## Tarea 3

`privacidad:purgar` falla sin borrar ni modificar nada si algún plazo no es un entero de 1 o más.

Archivos: `app/Console/Commands/PurgarDatosPersonales.php`, `tests/Feature/PurgaConPlazoInvalidoTest.php` (nuevo).

Implementación (mínima):

- Constante tras `$description`:

```php
    /** Claves de `config/privacidad.php` que tienen que ser enteros de 1 o más. */
    private const array PLAZOS = [
        'vencimiento_comando_sin_ack_horas',
        'comandos_terminados_dias',
        'marcaciones_dias',
        'volcado_crudo_dias',
    ];
```

- Inmediatamente después de `$simulacion = (bool) $this->option('dry-run');` y ANTES del bloque de comandos sin ack (también corta el `--dry-run`):

```php
        // Un plazo de cero o negativo no es un plazo: `subDays(0)` alcanza todo
        // lo anterior a este instante y uno negativo también lo de hoy, y un
        // `true` de config valía 1. Antes de tocar NADA -ni siquiera vencer los
        // comandos sin ack- se exige que los cuatro sean enteros de 1 o más; si
        // uno no lo es, el comando falla (la tarea programada queda en rojo)
        // sin borrar ni modificar una sola fila.
        $plazos = [];
        foreach (self::PLAZOS as $clave) {
            $valor = config("privacidad.{$clave}");

            if (! is_int($valor) || $valor < 1) {
                $this->error(sprintf(
                    'Plazo de conservación inválido en privacidad.%s (%s): no se borra nada.',
                    $clave,
                    var_export($valor, true),
                ));

                return self::FAILURE;
            }

            $plazos[$clave] = $valor;
        }
```

- Reemplazar las cuatro lecturas `(int) config('privacidad.…', N)` (líneas 39, 63, 77, 79) por `$plazos['vencimiento_comando_sin_ack_horas']`, `$plazos['comandos_terminados_dias']`, `$plazos['marcaciones_dias']`, `$plazos['volcado_crudo_dias']`. Nada más cambia en el comando.

Test de aceptación, `tests/Feature/PurgaConPlazoInvalidoTest.php` (completo):

```php
<?php

declare(strict_types=1);

use App\Models\AccessEvent;
use App\Models\DeviceCommand;
use App\Models\DeviceUser;
use Illuminate\Foundation\Testing\RefreshDatabase;

/*
 * Un plazo de cero o negativo no es un plazo (auditoría del 21-nov-2026): con
 * `(int) config()` un 0 -o un '' / 'abc' que valían 0- dejaba
 * `privacidad:purgar` borrando todos los comandos terminados, venciendo todos
 * los pendientes, borrando todas las marcaciones nominativas y vaciando todo el
 * crudo; un `true` valía 1. El comando tiene que fallar SIN tocar una sola
 * fila y sin informar una purga que no hizo.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    // Plazos válidos y largos para todo lo que el caso no rompe: lo único que
    // podría alcanzar a estas filas de hace dos horas es el plazo inválido.
    config()->set('privacidad.comandos_terminados_dias', 3650);
    config()->set('privacidad.vencimiento_comando_sin_ack_horas', 87600);
    config()->set('privacidad.marcaciones_dias', 3650);
    config()->set('privacidad.volcado_crudo_dias', 3650);

    $this->terminado = DeviceCommand::query()->create([
        'device_id' => 'EQ-1', 'action' => DeviceCommand::ENROLL_USER,
        'payload' => ['user_id_device' => '1'], 'status' => 'done',
        'completed_at' => now()->subHours(2),
    ]);

    $this->pendiente = DeviceCommand::query()->create([
        'device_id' => 'EQ-1', 'action' => DeviceCommand::ENROLL_USER,
        'payload' => ['user_id_device' => '2', 'face_b64' => 'ROSTRO==', 'password' => '1234'],
        'status' => 'pending',
    ]);
    $this->pendiente->forceFill(['created_at' => now()->subHours(2)])->saveQuietly();

    $this->marcacion = AccessEvent::query()->create([
        'device_id' => 'EQ-1', 'create_time' => now()->subHours(2)->timestamp,
        'event_at' => now()->subHours(2), 'event_hash' => sha1('reciente'),
        'raw' => ['card' => '1'],
    ]);

    $this->padron = DeviceUser::query()->create([
        'device_id' => 'EQ-1', 'user_id_device' => '9',
        'raw' => ['CardName' => 'x'], 'synced_at' => now()->subHours(2),
    ]);
});

$plazos = [
    'comandos_terminados_dias',
    'vencimiento_comando_sin_ack_horas',
    'marcaciones_dias',
    'volcado_crudo_dias',
];

$invalidos = [
    'true' => [true],
    'false' => [false],
    'vacío' => [''],
    'cero' => [0],
    'negativo' => [-5],
    'texto' => ['abc'],
    'con decimales' => ['12.5'],
];

it('con un plazo inválido falla sin borrar ni modificar nada', function (string $clave, mixed $valor) {
    config()->set("privacidad.{$clave}", $valor);

    $this->artisan('privacidad:purgar')
        ->expectsOutputToContain('no se borra nada')
        ->doesntExpectOutputToContain('Purga aplicada')
        ->assertFailed();

    $pendiente = DeviceCommand::query()->findOrFail($this->pendiente->id);

    expect(DeviceCommand::query()->find($this->terminado->id))->not->toBeNull()
        ->and($pendiente->status)->toBe('pending')
        ->and($pendiente->payload['face_b64'])->toBe('ROSTRO==')
        ->and($pendiente->payload['password'])->toBe('1234')
        ->and(AccessEvent::query()->findOrFail($this->marcacion->id)->raw)->toBe(['card' => '1'])
        ->and(DeviceUser::query()->findOrFail($this->padron->id)->raw)->toBe(['CardName' => 'x']);
})->with($plazos)->with($invalidos)->group('seguridad');

it('el dry-run también falla con un plazo inválido y no informa cifras', function () {
    config()->set('privacidad.marcaciones_dias', 0);

    $this->artisan('privacidad:purgar', ['--dry-run' => true])
        ->expectsOutputToContain('no se borra nada')
        ->doesntExpectOutputToContain('marcaciones a borrar')
        ->assertFailed();
})->group('seguridad');

it('con los cuatro plazos válidos la purga sigue funcionando', function () {
    $this->artisan('privacidad:purgar')
        ->expectsOutputToContain('Purga aplicada')
        ->assertSuccessful();

    expect(DeviceCommand::query()->find($this->terminado->id))->not->toBeNull()
        ->and(AccessEvent::query()->find($this->marcacion->id))->not->toBeNull();
})->group('seguridad');
```

Rojo esperado: 29 de 30 fallan (los 28 casos 4 plazos × 7 valores y el dry-run); «con los cuatro plazos válidos…» ya pasa (candado de que la guarda no rompe la purga normal).

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 3 --rojo 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Feature/PurgaConPlazoInvalidoTest.php"'
bash "$S/verificar.sh" purgas-seguras 3 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Feature/PurgaConPlazoInvalidoTest.php tests/Feature/RetencionDatosPersonalesTest.php tests/Feature/ComandosSinAckVencenTest.php"'
```

Commit: `fix(privacidad): la purga no borra nada con un plazo menor a uno o que no es un entero`

## Tarea 4

Los topes de intentos de acceso al panel se leen con `VariableDeEntorno::enteroPositivo()` y una línea en el CHANGELOG para las cuatro tareas.

Archivos: `config/seguridad.php:39,41` (`VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5)` y `VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20)`; el `use App\Support\VariableDeEntorno;` ya está en la línea 30), `tests/Unit/ConfigEnvVaciaTest.php` (agregar al final), `CHANGELOG.md` (bajo `## [Unreleased]`, crear `### Fixed` tras `### Security` si no existe, con una viñeta que diga qué cambió, que «Al desplegar: nada que configurar» y los candados `tests/Unit/VariableDeEntornoTest.php`, `tests/Unit/ConfigEnvVaciaTest.php`, `tests/Feature/PurgaConPlazoInvalidoTest.php`).

Test de aceptación, agregar al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php

/*
 * Topes de intentos de acceso al panel. Con un tope de 0 (`(int) ''`) o de 1
 * (`(int) true`), `RateLimiter::tooManyAttempts()` da `attempts >= tope` con el
 * timer vivo tras el PRIMER fallo: la cuenta -o, en el tope por origen, toda la
 * municipalidad detrás de la misma IP- queda sin panel 60 segundos por cada
 * contraseña mal escrita. El tope no puede fallar cerrado: cae al por omisión.
 */
describe('SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN', function () {
    it('un valor que no es un entero de 1 o más vale el tope por omisión', function (string $valor) {
        $config = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
        ]);

        expect($config['intentos_por_cuenta'])->toBe(5)
            ->and($config['intentos_por_origen'])->toBe(20);
    })->with(['true', 'false', '', '0', '-5', 'abc', '12.5']);

    it('un entero de 1 o más manda', function () {
        $config = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '8',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => '40',
        ]);

        expect($config['intentos_por_cuenta'])->toBe(8)
            ->and($config['intentos_por_origen'])->toBe(40);
    });
});
```

Rojo esperado: fallan los siete casos del dataset (hoy `(int) env()` da 1, 0, 0, 0, -5, 0 y 12).

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 4 --rojo 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --filter=\"SEGURIDAD_INTENTOS_POR_CUENTA y SEGURIDAD_INTENTOS_POR_ORIGEN\""'
bash "$S/verificar.sh" purgas-seguras 4 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php"'
```

Commit: `fix(seguridad): un tope de intentos vacío, booleano o menor a uno vale el por omisión`

## Tarea final

```bash
bash "$S/verificar.sh" purgas-seguras final 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "php -d memory_limit=1G ./vendor/bin/pest"'
bash "$S/verificar.sh" purgas-seguras final 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
bash "$S/verificar.sh" purgas-seguras final 'bash .superpowers/minimax/purgas-seguras/en-contenedor.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" purgas-seguras final 'red-team-fuzzer .'
bash "$S/verificar.sh" purgas-seguras final 'universal-pattern-detector --with-semgrep .'
```

La suite completa puede salir distinta de 0 sólo por las 7 fallas preexistentes listadas en el Diagnóstico (punto 12); cualquier otra falla es del cambio y se corrige. Si la suite completa falla en otro test ajeno al diff, comprobar que también falla en `develop` sin el cambio (misma imagen y BD) y reportarlo con la causa; no arreglarlo acá.

## Fuera de alcance

- Los demás `(int) env()` de `config/` (`camaras.php:24-25`, `personas.php:23,25`, `asistencia.php:8,14`, `ingest.php:24`, `sentry.php:34-55`): no borran datos ni abren o cierran el acceso; van en un cambio aparte si se quieren.
- `AUDITORIA_CONSERVACION_DIAS=0` explícito: `activitylog:clean` (diario, 00:45) sigue borrando todo el registro de auditoría con 0. La Tarea 1 sólo cierra `true`/decimales; la guarda equivalente para `activitylog:clean` es otro cambio.
- Defensa en `Ingresar::puedeSeguirIntentando()` contra un `config()` no entero (sólo se protege la lectura del entorno).
- Cambiar los plazos por omisión (730 días de marcaciones sigue pendiente de decisión del municipio, `docs/privacidad.md`).
- `docs/privacidad.md` y `docs/WIKI.md`: no cambian (los nombres de variable y los defaults son los mismos).
- `laravel-muni-shared`/`laravel-muni-mfa` (`Muni\Mfa\Support\VariableDeEntorno`): paquete aparte.
- Push, PR, merge y despliegue.

PLAN_LISTO
