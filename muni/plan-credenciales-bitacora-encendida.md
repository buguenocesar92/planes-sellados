## Diagnóstico

- `config/activitylog.php:12` usa `env('ACTIVITYLOG_ENABLED', true)`. Laravel solo aplica el valor por defecto si la variable está ausente; una variable vacía devuelve `''`, apagando la bitácora.
- `config/activitylog.php:25` fija `clean_after_days` en `365`; no permite configurar el plazo mediante entorno.
- `routes/console.php:56-58` ya agenda `activitylog:clean` diariamente; no debe modificarse.
- `app/Support/VariableDeEntorno.php:24-36` ya define el criterio para enteros inválidos, pero no sirve para retención: convertir `true` o texto inválido al valor por defecto podría borrar registros.
- `origin/develop` no contiene `App\Support\InterruptorDeEntorno`; por tanto, debe crearse, no duplicarse.
- `composer.lock:6659-6677` fija `spatie/laravel-activitylog` 5.1.5. Su comando valida que `--days` sea entero positivo antes de ejecutar el borrado ([implementación oficial](https://raw.githubusercontent.com/spatie/laravel-activitylog/5.1.5/src/Commands/CleanActivitylogCommand.php)).
- `vendor/` no existe. `Makefile:61-62` ejecuta Pest dentro de Docker con `sistema_test`; CI usa PHP 8.5, MariaDB 11, Redis 7 y `composer install` antes de Pest (`.github/workflows/ci.yml`).
- No se encontró archivo separado de crítica o revisión anterior.

## Patrones de diseño (Refactoring Guru)

**No.** Es validación defensiva de configuración y uso del guard existente del comando de Spatie; no hay objetos intercambiables, familias de objetos ni algoritmo con variantes que justifique un patrón.

## Tarea 1: Crear el interruptor de entorno seguro

**Archivos:**

- Crear `app/Support/InterruptorDeEntorno.php`.
- Crear `tests/Unit/InterruptorDeEntornoTest.php`.

**Qué cambiar:**

Crear exactamente esta API:

```php
<?php

declare(strict_types=1);

namespace App\Support;

final class InterruptorDeEntorno
{
    public static function leer(mixed $valor, bool $porOmision): bool
    {
        if (is_bool($valor)) {
            return $valor;
        }

        if (! is_string($valor) || trim($valor) === '') {
            return $porOmision;
        }

        return filter_var(
            trim($valor),
            FILTER_VALIDATE_BOOL,
            FILTER_NULL_ON_FAILURE,
        ) ?? $porOmision;
    }
}
```

Solo `false`, `0`, `off` y `no` deben apagar; solo `true`, `1`, `on` y `yes` deben encender. Valores vacíos o no reconocidos deben devolver `$porOmision`.

**Test TDD completo:**

```php
<?php

declare(strict_types=1);

use App\Support\InterruptorDeEntorno;

describe('InterruptorDeEntorno::leer', function () {
    it('usa el valor por omisión para ausente, vacío o inválido', function () {
        foreach ([null, '', '   ', 'quizas', 'enabled', '2', []] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeTrue()
                ->and(InterruptorDeEntorno::leer($valor, false))->toBeFalse();
        }
    });

    it('solo valores explícitos apagan', function () {
        foreach ([false, 'false', '0', 'off', 'no', 'FALSE', ' Off '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeFalse();
        }
    });

    it('solo valores explícitos encienden', function () {
        foreach ([true, 'true', '1', 'on', 'yes', 'TRUE', ' Yes '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, false))->toBeTrue();
        }
    });
});
```

**Verificación roja antes del arreglo:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh credenciales-graneros-bitacora-encendida 1 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Unit/InterruptorDeEntornoTest.php'
```

Salida esperada antes del arreglo: fallo por clase inexistente. Después: `3 passed`.

**Criterios de aceptación:**

- La clase tiene exactamente el método `leer(mixed $valor, bool $porOmision): bool`.
- No modifica `VariableDeEntorno`.
- No cambia ninguna configuración distinta de Activity Log.
- El test falla antes de crear la clase y pasa después.

## Tarea 2: Mantener encendida la bitácora y hacer segura la retención

**Archivos:**

- Modificar `config/activitylog.php`.
- Modificar `tests/Feature/ActivitylogCleanAgendadoTest.php`.

**Qué cambiar:**

Añadir:

```php
use App\Support\InterruptorDeEntorno;
```

Reemplazar `config/activitylog.php:12` por:

```php
'enabled' => InterruptorDeEntorno::leer(
    env('ACTIVITYLOG_ENABLED'),
    true,
),
```

Reemplazar `config/activitylog.php:25` por:

```php
'clean_after_days' => env('ACTIVITYLOG_CLEAN_AFTER_DAYS', 365),
```

No hacer cast a entero ni usar `VariableDeEntorno::entero`: `0`, negativos, `true`, vacío y texto inválido deben llegar al comando de Spatie, que debe rechazarlos antes de ejecutar el `DELETE`.

**Test TDD completo:**

```php
<?php

declare(strict_types=1);

use Illuminate\Console\Command;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

if (! function_exists('activitylogConfigConEntorno')) {
    function activitylogConfigConEntorno(array $entorno): array
    {
        $previos = [];

        foreach (array_keys($entorno) as $variable) {
            $previos[$variable] = [
                $_SERVER[$variable] ?? null,
                $_ENV[$variable] ?? null,
                getenv($variable),
            ];
        }

        $fijar = static function (
            string $variable,
            string|bool|null $valor,
        ): void {
            if ($valor === null || $valor === false) {
                unset($_SERVER[$variable], $_ENV[$variable]);
                putenv($variable);

                return;
            }

            $_SERVER[$variable] = $valor;
            $_ENV[$variable] = $valor;
            putenv($variable.'='.$valor);
        };

        try {
            foreach ($entorno as $variable => $valor) {
                $fijar($variable, $valor);
            }

            return require config_path('activitylog.php');
        } finally {
            foreach ($previos as $variable => [$server, $env, $getenv]) {
                $fijar($variable, $getenv);

                if ($server === null) {
                    unset($_SERVER[$variable]);
                } else {
                    $_SERVER[$variable] = $server;
                }

                if ($env === null) {
                    unset($_ENV[$variable]);
                } else {
                    $_ENV[$variable] = $env;
                }
            }
        }
    }
}

it('mantiene encendida la bitácora con valores vacíos o inválidos', function (
    string $valor,
) {
    expect(activitylogConfigConEntorno([
        'ACTIVITYLOG_ENABLED' => $valor,
    ])['enabled'])->toBeTrue();
})->with([
    'vacío' => '',
    'espacios' => '   ',
    'texto' => 'enabled',
    'número inválido' => '2',
    'texto inválido' => 'quizas',
]);

it('rechaza 0, negativos y true sin borrar registros', function (string $dias) {
    $tabla = config('activitylog.table_name');
    $plazoAnterior = config('activitylog.clean_after_days');
    $configuracion = activitylogConfigConEntorno([
        'ACTIVITYLOG_CLEAN_AFTER_DAYS' => $dias,
    ]);

    config([
        'activitylog.clean_after_days' => $configuracion['clean_after_days'],
    ]);

    $id = DB::table($tabla)->insertGetId([
        'log_name' => 'default',
        'description' => 'Registro de prueba',
        'created_at' => now()->subDays(366),
        'updated_at' => now()->subDays(366),
    ]);

    try {
        $this->artisan('activitylog:clean')
            ->assertExitCode(Command::FAILURE);

        expect(DB::table($tabla)->where('id', $id)->exists())->toBeTrue();
    } finally {
        config(['activitylog.clean_after_days' => $plazoAnterior]);
    }
})->with([
    'cero' => '0',
    'negativo' => '-1',
    'booleano' => 'true',
]);

it('usa un plazo positivo configurado y elimina solo lo vencido', function () {
    $tabla = config('activitylog.table_name');
    $plazoAnterior = config('activitylog.clean_after_days');
    $configuracion = activitylogConfigConEntorno([
        'ACTIVITYLOG_CLEAN_AFTER_DAYS' => '30',
    ]);

    config([
        'activitylog.clean_after_days' => $configuracion['clean_after_days'],
    ]);

    $id = DB::table($tabla)->insertGetId([
        'log_name' => 'default',
        'description' => 'Registro vencido',
        'created_at' => now()->subDays(31),
        'updated_at' => now()->subDays(31),
    ]);

    try {
        $this->artisan('activitylog:clean')
            ->assertSuccessful();

        expect(DB::table($tabla)->where('id', $id)->exists())->toBeFalse();
    } finally {
        config(['activitylog.clean_after_days' => $plazoAnterior]);
    }
});

it('mantiene agendada la limpieza diaria de activity_log', function () {
    $comandos = collect(app(Schedule::class)->events())
        ->map(fn ($evento) => $evento->command)
        ->filter()
        ->values();

    expect($comandos->contains(
        fn (string $comando): bool => str_contains($comando, 'activitylog:clean'),
    ))->toBeTrue();
});
```

**Verificación roja antes del arreglo:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh credenciales-graneros-bitacora-encendida 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/ActivitylogCleanAgendadoTest.php'
```

Salida esperada antes del arreglo: fallan las pruebas de `ACTIVITYLOG_ENABLED`, configuración del plazo y protección contra borrado. Después: `10 passed`.

**Criterios de aceptación:**

- `ACTIVITYLOG_ENABLED=` y valores no reconocidos producen `config('activitylog.enabled') === true`.
- `ACTIVITYLOG_CLEAN_AFTER_DAYS=0`, `-1` o `true` termina con `Command::FAILURE` y conserva la fila.
- Un plazo positivo continúa limpiando registros vencidos.
- `routes/console.php` permanece sin cambios.
- No se crea un comando propio ni se modifica `vendor/`.

## Tarea 3: Ejecutar TDD en contenedores desechables sin secretos

**Archivos:**

- Ningún archivo versionado.
- No crear `.env`, `auth.json`, llaves ni certificados dentro del repositorio.

**Preparación exacta:**

Exportar localmente, sin imprimirlos, los valores de prueba correspondientes al bloque `jobs.tests.services.mariadb.env` y `jobs.tests.env` de `.github/workflows/ci.yml` en estas variables temporales:

`TEST_DB_NAME`, `TEST_DB_USER`, `TEST_DB_PASSWORD`, `TEST_DB_ROOT_PASSWORD`.

Después ejecutar con trazas desactivadas:

```bash
set -eu

tmp_root="$(mktemp -d)"
network_name="activitylog-test-network"
db_name="activitylog-test-db"
redis_name="activitylog-test-redis"
image_name="activitylog-test-image"

cleanup() {
    docker rm -f "$db_name" "$redis_name" >/dev/null 2>&1 || true
    docker network rm "$network_name" >/dev/null 2>&1 || true
    docker image rm "$image_name" >/dev/null 2>&1 || true
    rm -rf "$tmp_root"
}
trap cleanup EXIT

tar \
    --exclude='./.git' \
    --exclude='./vendor' \
    --exclude='./.env' \
    --exclude='*.pem' \
    --exclude='./auth.json' \
    -cf - . | tar -xf - -C "$tmp_root"

cp "$tmp_root/.env.example" "$tmp_root/.env"

composer_token="$(gh auth token --user muni-graneros)"
export COMPOSER_AUTH
COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$composer_token")"
unset composer_token

docker build --tag "$image_name" .

docker network create "$network_name" >/dev/null

docker run --detach --rm \
    --name "$db_name" \
    --network "$network_name" \
    --network-alias mariadb \
    --env MARIADB_DATABASE="$TEST_DB_NAME" \
    --env MARIADB_USER="$TEST_DB_USER" \
    --env MARIADB_PASSWORD="$TEST_DB_PASSWORD" \
    --env MARIADB_ROOT_PASSWORD="$TEST_DB_ROOT_PASSWORD" \
    mariadb:11 >/dev/null

docker run --detach --rm \
    --name "$redis_name" \
    --network "$network_name" \
    --network-alias redis \
    redis:7-alpine >/dev/null

until docker exec "$db_name" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; do
    sleep 2
done

until docker exec "$redis_name" redis-cli ping >/dev/null 2>&1; do
    sleep 1
done

docker run --rm \
    --network "$network_name" \
    --volume "$tmp_root:/app" \
    --workdir /app \
    --env COMPOSER_AUTH \
    --env APP_ENV=testing \
    --env DB_CONNECTION=mariadb \
    --env DB_HOST=mariadb \
    --env DB_PORT=3306 \
    --env DB_DATABASE="$TEST_DB_NAME" \
    --env DB_USERNAME="$TEST_DB_USER" \
    --env DB_PASSWORD="$TEST_DB_PASSWORD" \
    --env REDIS_HOST=redis \
    "$image_name" \
    sh -lc '
        composer install --no-interaction --prefer-dist --no-progress &&
        php artisan key:generate --force &&
        php artisan migrate --force &&
        php -d memory_limit=1G ./vendor/bin/pest \
            tests/Unit/InterruptorDeEntornoTest.php \
            tests/Feature/ActivitylogCleanAgendadoTest.php
    '
```

`COMPOSER_AUTH` se mantiene únicamente en memoria y no se imprime. Los valores de contraseña no deben copiarse al plan, logs ni comandos mostrados.

**Salida esperada:**

- Composer instala correctamente.
- Migraciones terminan correctamente.
- Pest informa `10 passed` y código de salida `0`.
- Los contenedores, red, imagen temporal y directorio temporal se eliminan mediante `trap`.

**Criterios de aceptación:**

- El diff versionado permanece por debajo de 20 KB.
- Pint pasa sobre los cuatro archivos modificados/creados:

```bash
./vendor/bin/pint --test \
    app/Support/InterruptorDeEntorno.php \
    config/activitylog.php \
    tests/Unit/InterruptorDeEntornoTest.php \
    tests/Feature/ActivitylogCleanAgendadoTest.php
```

- Commit final, en español y Conventional Commits:

```bash
git commit -m "fix(activitylog): mantiene encendida la bitácora y evita purgas inválidas"
```

## Fuera de alcance

- No modificar `routes/console.php`: la tarea ya está agendada.
- No modificar `vendor/` ni cambiar la versión de Spatie.
- No crear migraciones ni alterar la tabla `activity_log`.
- No modificar `.env`, archivos SOPS, llaves, certificados, `auth.json` ni credenciales de despliegue.
- No cambiar `VariableDeEntorno`, `config/seguridad.php` ni otras políticas de retención.
- No modificar CI, Docker Compose de producción, Redis, MFA, E2E ni frontend.
- No añadir documentación ni dependencias nuevas.
- No cambiar el comportamiento de limpieza cuando el plazo es entero positivo.

PLAN_LISTO
## Diagnóstico

- `config/activitylog.php:12` usa `env('ACTIVITYLOG_ENABLED', true)`. Laravel solo aplica el valor por defecto si la variable está ausente; una variable vacía devuelve `''`, apagando la bitácora.
- `config/activitylog.php:25` fija `clean_after_days` en `365`; no permite configurar el plazo mediante entorno.
- `routes/console.php:56-58` ya agenda `activitylog:clean` diariamente; no debe modificarse.
- `app/Support/VariableDeEntorno.php:24-36` ya define el criterio para enteros inválidos, pero no sirve para retención: convertir `true` o texto inválido al valor por defecto podría borrar registros.
- `origin/develop` no contiene `App\Support\InterruptorDeEntorno`; por tanto, debe crearse, no duplicarse.
- `composer.lock:6659-6677` fija `spatie/laravel-activitylog` 5.1.5. Su comando valida que `--days` sea entero positivo antes de ejecutar el borrado ([implementación oficial](https://raw.githubusercontent.com/spatie/laravel-activitylog/5.1.5/src/Commands/CleanActivitylogCommand.php)).
- `vendor/` no existe. `Makefile:61-62` ejecuta Pest dentro de Docker con `sistema_test`; CI usa PHP 8.5, MariaDB 11, Redis 7 y `composer install` antes de Pest (`.github/workflows/ci.yml`).
- No se encontró archivo separado de crítica o revisión anterior.

## Patrones de diseño (Refactoring Guru)

**No.** Es validación defensiva de configuración y uso del guard existente del comando de Spatie; no hay objetos intercambiables, familias de objetos ni algoritmo con variantes que justifique un patrón.

## Tarea 1: Crear el interruptor de entorno seguro

**Archivos:**

- Crear `app/Support/InterruptorDeEntorno.php`.
- Crear `tests/Unit/InterruptorDeEntornoTest.php`.

**Qué cambiar:**

Crear exactamente esta API:

```php
<?php

declare(strict_types=1);

namespace App\Support;

final class InterruptorDeEntorno
{
    public static function leer(mixed $valor, bool $porOmision): bool
    {
        if (is_bool($valor)) {
            return $valor;
        }

        if (! is_string($valor) || trim($valor) === '') {
            return $porOmision;
        }

        return filter_var(
            trim($valor),
            FILTER_VALIDATE_BOOL,
            FILTER_NULL_ON_FAILURE,
        ) ?? $porOmision;
    }
}
```

Solo `false`, `0`, `off` y `no` deben apagar; solo `true`, `1`, `on` y `yes` deben encender. Valores vacíos o no reconocidos deben devolver `$porOmision`.

**Test TDD completo:**

```php
<?php

declare(strict_types=1);

use App\Support\InterruptorDeEntorno;

describe('InterruptorDeEntorno::leer', function () {
    it('usa el valor por omisión para ausente, vacío o inválido', function () {
        foreach ([null, '', '   ', 'quizas', 'enabled', '2', []] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeTrue()
                ->and(InterruptorDeEntorno::leer($valor, false))->toBeFalse();
        }
    });

    it('solo valores explícitos apagan', function () {
        foreach ([false, 'false', '0', 'off', 'no', 'FALSE', ' Off '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeFalse();
        }
    });

    it('solo valores explícitos encienden', function () {
        foreach ([true, 'true', '1', 'on', 'yes', 'TRUE', ' Yes '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, false))->toBeTrue();
        }
    });
});
```

**Verificación roja antes del arreglo:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh credenciales-graneros-bitacora-encendida 1 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Unit/InterruptorDeEntornoTest.php'
```

Salida esperada antes del arreglo: fallo por clase inexistente. Después: `3 passed`.

**Criterios de aceptación:**

- La clase tiene exactamente el método `leer(mixed $valor, bool $porOmision): bool`.
- No modifica `VariableDeEntorno`.
- No cambia ninguna configuración distinta de Activity Log.
- El test falla antes de crear la clase y pasa después.

## Tarea 2: Mantener encendida la bitácora y hacer segura la retención

**Archivos:**

- Modificar `config/activitylog.php`.
- Modificar `tests/Feature/ActivitylogCleanAgendadoTest.php`.

**Qué cambiar:**

Añadir:

```php
use App\Support\InterruptorDeEntorno;
```

Reemplazar `config/activitylog.php:12` por:

```php
'enabled' => InterruptorDeEntorno::leer(
    env('ACTIVITYLOG_ENABLED'),
    true,
),
```

Reemplazar `config/activitylog.php:25` por:

```php
'clean_after_days' => env('ACTIVITYLOG_CLEAN_AFTER_DAYS', 365),
```

No hacer cast a entero ni usar `VariableDeEntorno::entero`: `0`, negativos, `true`, vacío y texto inválido deben llegar al comando de Spatie, que debe rechazarlos antes de ejecutar el `DELETE`.

**Test TDD completo:**

```php
<?php

declare(strict_types=1);

use Illuminate\Console\Command;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

if (! function_exists('activitylogConfigConEntorno')) {
    function activitylogConfigConEntorno(array $entorno): array
    {
        $previos = [];

        foreach (array_keys($entorno) as $variable) {
            $previos[$variable] = [
                $_SERVER[$variable] ?? null,
                $_ENV[$variable] ?? null,
                getenv($variable),
            ];
        }

        $fijar = static function (
            string $variable,
            string|bool|null $valor,
        ): void {
            if ($valor === null || $valor === false) {
                unset($_SERVER[$variable], $_ENV[$variable]);
                putenv($variable);

                return;
            }

            $_SERVER[$variable] = $valor;
            $_ENV[$variable] = $valor;
            putenv($variable.'='.$valor);
        };

        try {
            foreach ($entorno as $variable => $valor) {
                $fijar($variable, $valor);
            }

            return require config_path('activitylog.php');
        } finally {
            foreach ($previos as $variable => [$server, $env, $getenv]) {
                $fijar($variable, $getenv);

                if ($server === null) {
                    unset($_SERVER[$variable]);
                } else {
                    $_SERVER[$variable] = $server;
                }

                if ($env === null) {
                    unset($_ENV[$variable]);
                } else {
                    $_ENV[$variable] = $env;
                }
            }
        }
    }
}

it('mantiene encendida la bitácora con valores vacíos o inválidos', function (
    string $valor,
) {
    expect(activitylogConfigConEntorno([
        'ACTIVITYLOG_ENABLED' => $valor,
    ])['enabled'])->toBeTrue();
})->with([
    'vacío' => '',
    'espacios' => '   ',
    'texto' => 'enabled',
    'número inválido' => '2',
    'texto inválido' => 'quizas',
]);

it('rechaza 0, negativos y true sin borrar registros', function (string $dias) {
    $tabla = config('activitylog.table_name');
    $plazoAnterior = config('activitylog.clean_after_days');
    $configuracion = activitylogConfigConEntorno([
        'ACTIVITYLOG_CLEAN_AFTER_DAYS' => $dias,
    ]);

    config([
        'activitylog.clean_after_days' => $configuracion['clean_after_days'],
    ]);

    $id = DB::table($tabla)->insertGetId([
        'log_name' => 'default',
        'description' => 'Registro de prueba',
        'created_at' => now()->subDays(366),
        'updated_at' => now()->subDays(366),
    ]);

    try {
        $this->artisan('activitylog:clean')
            ->assertExitCode(Command::FAILURE);

        expect(DB::table($tabla)->where('id', $id)->exists())->toBeTrue();
    } finally {
        config(['activitylog.clean_after_days' => $plazoAnterior]);
    }
})->with([
    'cero' => '0',
    'negativo' => '-1',
    'booleano' => 'true',
]);

it('usa un plazo positivo configurado y elimina solo lo vencido', function () {
    $tabla = config('activitylog.table_name');
    $plazoAnterior = config('activitylog.clean_after_days');
    $configuracion = activitylogConfigConEntorno([
        'ACTIVITYLOG_CLEAN_AFTER_DAYS' => '30',
    ]);

    config([
        'activitylog.clean_after_days' => $configuracion['clean_after_days'],
    ]);

    $id = DB::table($tabla)->insertGetId([
        'log_name' => 'default',
        'description' => 'Registro vencido',
        'created_at' => now()->subDays(31),
        'updated_at' => now()->subDays(31),
    ]);

    try {
        $this->artisan('activitylog:clean')
            ->assertSuccessful();

        expect(DB::table($tabla)->where('id', $id)->exists())->toBeFalse();
    } finally {
        config(['activitylog.clean_after_days' => $plazoAnterior]);
    }
});

it('mantiene agendada la limpieza diaria de activity_log', function () {
    $comandos = collect(app(Schedule::class)->events())
        ->map(fn ($evento) => $evento->command)
        ->filter()
        ->values();

    expect($comandos->contains(
        fn (string $comando): bool => str_contains($comando, 'activitylog:clean'),
    ))->toBeTrue();
});
```

**Verificación roja antes del arreglo:**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh credenciales-graneros-bitacora-encendida 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/ActivitylogCleanAgendadoTest.php'
```

Salida esperada antes del arreglo: fallan las pruebas de `ACTIVITYLOG_ENABLED`, configuración del plazo y protección contra borrado. Después: `10 passed`.

**Criterios de aceptación:**

- `ACTIVITYLOG_ENABLED=` y valores no reconocidos producen `config('activitylog.enabled') === true`.
- `ACTIVITYLOG_CLEAN_AFTER_DAYS=0`, `-1` o `true` termina con `Command::FAILURE` y conserva la fila.
- Un plazo positivo continúa limpiando registros vencidos.
- `routes/console.php` permanece sin cambios.
- No se crea un comando propio ni se modifica `vendor/`.

## Tarea 3: Ejecutar TDD en contenedores desechables sin secretos

**Archivos:**

- Ningún archivo versionado.
- No crear `.env`, `auth.json`, llaves ni certificados dentro del repositorio.

**Preparación exacta:**

Exportar localmente, sin imprimirlos, los valores de prueba correspondientes al bloque `jobs.tests.services.mariadb.env` y `jobs.tests.env` de `.github/workflows/ci.yml` en estas variables temporales:

`TEST_DB_NAME`, `TEST_DB_USER`, `TEST_DB_PASSWORD`, `TEST_DB_ROOT_PASSWORD`.

Después ejecutar con trazas desactivadas:

```bash
set -eu

tmp_root="$(mktemp -d)"
network_name="activitylog-test-network"
db_name="activitylog-test-db"
redis_name="activitylog-test-redis"
image_name="activitylog-test-image"

cleanup() {
    docker rm -f "$db_name" "$redis_name" >/dev/null 2>&1 || true
    docker network rm "$network_name" >/dev/null 2>&1 || true
    docker image rm "$image_name" >/dev/null 2>&1 || true
    rm -rf "$tmp_root"
}
trap cleanup EXIT

tar \
    --exclude='./.git' \
    --exclude='./vendor' \
    --exclude='./.env' \
    --exclude='*.pem' \
    --exclude='./auth.json' \
    -cf - . | tar -xf - -C "$tmp_root"

cp "$tmp_root/.env.example" "$tmp_root/.env"

composer_token="$(gh auth token --user muni-graneros)"
export COMPOSER_AUTH
COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$composer_token")"
unset composer_token

docker build --tag "$image_name" .

docker network create "$network_name" >/dev/null

docker run --detach --rm \
    --name "$db_name" \
    --network "$network_name" \
    --network-alias mariadb \
    --env MARIADB_DATABASE="$TEST_DB_NAME" \
    --env MARIADB_USER="$TEST_DB_USER" \
    --env MARIADB_PASSWORD="$TEST_DB_PASSWORD" \
    --env MARIADB_ROOT_PASSWORD="$TEST_DB_ROOT_PASSWORD" \
    mariadb:11 >/dev/null

docker run --detach --rm \
    --name "$redis_name" \
    --network "$network_name" \
    --network-alias redis \
    redis:7-alpine >/dev/null

until docker exec "$db_name" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; do
    sleep 2
done

until docker exec "$redis_name" redis-cli ping >/dev/null 2>&1; do
    sleep 1
done

docker run --rm \
    --network "$network_name" \
    --volume "$tmp_root:/app" \
    --workdir /app \
    --env COMPOSER_AUTH \
    --env APP_ENV=testing \
    --env DB_CONNECTION=mariadb \
    --env DB_HOST=mariadb \
    --env DB_PORT=3306 \
    --env DB_DATABASE="$TEST_DB_NAME" \
    --env DB_USERNAME="$TEST_DB_USER" \
    --env DB_PASSWORD="$TEST_DB_PASSWORD" \
    --env REDIS_HOST=redis \
    "$image_name" \
    sh -lc '
        composer install --no-interaction --prefer-dist --no-progress &&
        php artisan key:generate --force &&
        php artisan migrate --force &&
        php -d memory_limit=1G ./vendor/bin/pest \
            tests/Unit/InterruptorDeEntornoTest.php \
            tests/Feature/ActivitylogCleanAgendadoTest.php
    '
```

`COMPOSER_AUTH` se mantiene únicamente en memoria y no se imprime. Los valores de contraseña no deben copiarse al plan, logs ni comandos mostrados.

**Salida esperada:**

- Composer instala correctamente.
- Migraciones terminan correctamente.
- Pest informa `10 passed` y código de salida `0`.
- Los contenedores, red, imagen temporal y directorio temporal se eliminan mediante `trap`.

**Criterios de aceptación:**

- El diff versionado permanece por debajo de 20 KB.
- Pint pasa sobre los cuatro archivos modificados/creados:

```bash
./vendor/bin/pint --test \
    app/Support/InterruptorDeEntorno.php \
    config/activitylog.php \
    tests/Unit/InterruptorDeEntornoTest.php \
    tests/Feature/ActivitylogCleanAgendadoTest.php
```

- Commit final, en español y Conventional Commits:

```bash
git commit -m "fix(activitylog): mantiene encendida la bitácora y evita purgas inválidas"
```

## Fuera de alcance

- No modificar `routes/console.php`: la tarea ya está agendada.
- No modificar `vendor/` ni cambiar la versión de Spatie.
- No crear migraciones ni alterar la tabla `activity_log`.
- No modificar `.env`, archivos SOPS, llaves, certificados, `auth.json` ni credenciales de despliegue.
- No cambiar `VariableDeEntorno`, `config/seguridad.php` ni otras políticas de retención.
- No modificar CI, Docker Compose de producción, Redis, MFA, E2E ni frontend.
- No añadir documentación ni dependencias nuevas.
- No cambiar el comportamiento de limpieza cuando el plazo es entero positivo.

PLAN_LISTO
