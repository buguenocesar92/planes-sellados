## Diagnóstico

- En `config/licencias.php:121-125`, `VIGENCIA_RESIDENCIA_DIAS` y `VIGENCIA_MTT_DIAS` usan `(int) env(...)`. Una variable vacía o `0` termina en `0`; `true` termina en `1`. En `AgendaService.php:75-107` y `ValidacionDocumentalService.php:1089-1099`, esos valores determinan la caducidad de certificados. Con `0`, todo certificado resulta vencido.
- En `config/asistente.php:7,9,30-35,43`, los enteros también usan `(int) env(...)`: `timeout`, `top_k`, `cache_ttl`, `throttle`, `memoria_vueltas` y `voz.timeout`. El throttle se consume en `app/Livewire/Asistente/Widget.php:59-64,86-100` y `app/Filament/Pages/Asistente.php:50-55`; un valor inválido puede bloquear todas las consultas o alterar sus límites.
- Existe `Muni\Shared\Support\VariableDeEntorno`, pero su método `entero()` acepta cero, negativos y booleanos. `develop` no contiene `App\Support\EnteroDeEntorno`; el helper solo está en `bugfix/claude-purgas-seguras-20261121`. Se requiere un helper local, sin depender de esa rama.
- Ya existe el patrón de prueba de entornos manipulados en `tests/Unit/ConfigEnvVaciaTest.php:21-64`, y la retención documenta el mismo riesgo en `tests/Unit/ConfigEnvVaciaTest.php:159-173`.
- Los tests deben ejecutarse dentro de Docker según `CLAUDE.md:49-62` y `Makefile:88-89`. Este worktree no tiene `vendor/`. CI instala PHP 8.5 con `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` en `.github/workflows/ci.yml:122-128`, instala Composer en `.github/workflows/ci.yml:153-162` y corre Pest en `.github/workflows/ci.yml:207-208`.
- No se encontró un archivo versionado de crítica/revisión aplicable.

## Patrones de diseño (Refactoring Guru)

**No** — es una política pura de normalización de configuración con un único contrato; introducir Factory, Strategy o Adapter añadiría complejidad sin variar colaboraciones ni algoritmos.

## Tarea 1: Crear el normalizador local de enteros

Archivos:

- Crear `app/Support/EnteroDeEntorno.php`.
- Crear `tests/Unit/EnteroDeEntornoTest.php`.

Qué cambiar:

- Declarar `namespace App\Support;`, `declare(strict_types=1);` y una clase `final`.
- Firma exacta:

```php
public static function conMinimo(mixed $valor, int $porOmision, int $minimo): int
```

- Contrato:

  - Aceptar enteros nativos.
  - Aceptar cadenas que `FILTER_VALIDATE_INT` reconozca, después de `trim()`.
  - Rechazar `null`, booleanos, arreglos, cadenas vacías, decimales, exponentes y texto.
  - Devolver `$porOmision` si el entero es menor que `$minimo`.
  - El piso es inclusivo; por ejemplo, con mínimo `0`, la cadena `'0'` debe conservarse.

Fragmento crítico exacto:

```php
if (is_int($valor)) {
    $entero = $valor;
} elseif (is_string($valor)) {
    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);
} else {
    return $porOmision;
}

return is_int($entero) && $entero >= $minimo ? $entero : $porOmision;
```

Test completo, escrito antes del helper:

```php
<?php

declare(strict_types=1);

use App\Support\EnteroDeEntorno;

it('un entero explícito igual o mayor que el piso manda', function (mixed $valor, int $esperado): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe($esperado);
})->with([
    'cadena' => ['10', 10],
    'con espacios' => [' 45 ', 45],
    'el piso justo' => ['1', 1],
    'entero nativo' => [7, 7],
]);

it('vacío, en blanco, booleano, no entero o bajo el piso vale el valor por omisión', function (mixed $valor): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe(30);
})->with([
    'ausente' => [null],
    'vacía' => [''],
    'en blanco' => ['  '],
    'true' => [true],
    'false' => [false],
    'cero' => ['0'],
    'cero nativo' => [0],
    'negativo' => ['-5'],
    'decimal' => ['1.5'],
    'exponente' => ['1e3'],
    'texto' => ['treinta'],
    'arreglo' => [['30']],
]);

it('con piso 0 el cero explícito sí manda', function (): void {
    expect(EnteroDeEntorno::conMinimo('0', 12, 0))->toBe(0)
        ->and(EnteroDeEntorno::conMinimo('-1', 12, 0))->toBe(12)
        ->and(EnteroDeEntorno::conMinimo(true, 12, 0))->toBe(12);
});
```

Verificación TDD:

```bash
verificar.sh --rojo
```

Salida esperada antes de crear el helper: código distinto de cero y fallo por `App\Support\EnteroDeEntorno` inexistente.

Después del helper:

```bash
./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php --compact
```

Salida esperada: `17 passed`, `0 failed`.

Criterios de aceptación:

- Los 17 casos pasan.
- No se modifica `Muni\Shared\Support\VariableDeEntorno`.
- No se incorpora dependencia Composer.
- El helper funciona desde archivos `config/*.php`, incluidos escenarios con `config:cache`.

## Tarea 2: Aplicar el piso a vigencias y configuración del asistente

Archivos:

- Modificar `config/licencias.php:3,123-124`.
- Modificar `config/asistente.php:7,9,30-35,43`.
- Modificar `tests/Unit/ConfigEnvVaciaTest.php`, agregando los bloques siguientes al final.

Qué cambiar:

En `config/licencias.php`, conservar `Muni\Shared\Support\VariableDeEntorno` y añadir:

```php
use App\Support\EnteroDeEntorno;
```

Reemplazar exactamente:

```php
'certificado_residencia' => EnteroDeEntorno::conMinimo(
    env('VIGENCIA_RESIDENCIA_DIAS'),
    60,
    1
),
'certificado_mtt' => EnteroDeEntorno::conMinimo(
    env('VIGENCIA_MTT_DIAS'),
    90,
    1
),
```

En `config/asistente.php`, añadir:

```php
use App\Support\EnteroDeEntorno;
```

y reemplazar únicamente los seis enteros:

```php
'timeout' => EnteroDeEntorno::conMinimo(env('ASISTENTE_TIMEOUT'), 120, 1),
'top_k' => EnteroDeEntorno::conMinimo(env('ASISTENTE_TOP_K'), 3, 1),
'cache_ttl' => EnteroDeEntorno::conMinimo(env('ASISTENTE_CACHE_TTL'), 86400, 1),
'throttle' => EnteroDeEntorno::conMinimo(env('ASISTENTE_THROTTLE'), 10, 1),
'memoria_vueltas' => EnteroDeEntorno::conMinimo(env('ASISTENTE_MEMORIA_VUELTAS'), 4, 1),
```

Dentro de `voz`:

```php
'timeout' => EnteroDeEntorno::conMinimo(env('ASISTENTE_VOZ_TIMEOUT'), 30, 1),
```

No modificar los umbrales flotantes `ASISTENTE_UMBRAL_MATCH` ni `ASISTENTE_UMBRAL_TOKENS`.

Test completo a agregar antes de modificar las configuraciones:

```php
describe('VIGENCIA_RESIDENCIA_DIAS y VIGENCIA_MTT_DIAS', function () {
    it('ausentes, vacías, cero, negativas, booleanas o no enteras conservan 60 y 90 días', function () {
        foreach ([null, '', ' ', '0', '-5', 'true', 'false', '1.5', 'noventa'] as $valor) {
            $vigencias = configConEntornoVacio('licencias', [
                'VIGENCIA_RESIDENCIA_DIAS' => $valor,
                'VIGENCIA_MTT_DIAS' => $valor,
            ])['validacion']['vigencia_certificados'];

            expect($vigencias['certificado_residencia'])->toBe(60, "RESIDENCIA='{$valor}'")
                ->and($vigencias['certificado_mtt'])->toBe(90, "MTT='{$valor}'");
        }
    });

    it('acepta enteros positivos explícitos y recorta espacios', function () {
        $vigencias = configConEntornoVacio('licencias', [
            'VIGENCIA_RESIDENCIA_DIAS' => ' 61 ',
            'VIGENCIA_MTT_DIAS' => '120',
        ])['validacion']['vigencia_certificados'];

        expect($vigencias['certificado_residencia'])->toBe(61)
            ->and($vigencias['certificado_mtt'])->toBe(120);
    });
});

describe('enteros de config/asistente.php', function () {
    it('usa el valor por omisión para cero, vacío, negativos, booleanos o texto', function () {
        foreach ([null, '', ' ', '0', '-5', 'true', 'false', '1.5', 'invalido'] as $valor) {
            $config = configConEntornoVacio('asistente', [
                'ASISTENTE_TIMEOUT' => $valor,
                'ASISTENTE_TOP_K' => $valor,
                'ASISTENTE_CACHE_TTL' => $valor,
                'ASISTENTE_THROTTLE' => $valor,
                'ASISTENTE_MEMORIA_VUELTAS' => $valor,
                'ASISTENTE_VOZ_TIMEOUT' => $valor,
            ]);

            expect($config['timeout'])->toBe(120, "TIMEOUT='{$valor}'")
                ->and($config['top_k'])->toBe(3, "TOP_K='{$valor}'")
                ->and($config['cache_ttl'])->toBe(86400, "CACHE_TTL='{$valor}'")
                ->and($config['throttle'])->toBe(10, "THROTTLE='{$valor}'")
                ->and($config['memoria_vueltas'])->toBe(4, "MEMORIA_VUELTAS='{$valor}'")
                ->and($config['voz']['timeout'])->toBe(30, "VOZ_TIMEOUT='{$valor}'");
        }
    });

    it('acepta enteros positivos explícitos en todas las claves', function () {
        $config = configConEntornoVacio('asistente', [
            'ASISTENTE_TIMEOUT' => '121',
            'ASISTENTE_TOP_K' => '5',
            'ASISTENTE_CACHE_TTL' => '3600',
            'ASISTENTE_THROTTLE' => '20',
            'ASISTENTE_MEMORIA_VUELTAS' => '6',
            'ASISTENTE_VOZ_TIMEOUT' => '45',
        ]);

        expect($config['timeout'])->toBe(121)
            ->and($config['top_k'])->toBe(5)
            ->and($config['cache_ttl'])->toBe(3600)
            ->and($config['throttle'])->toBe(20)
            ->and($config['memoria_vueltas'])->toBe(6)
            ->and($config['voz']['timeout'])->toBe(45);
    });
});
```

Verificación TDD antes de los reemplazos de configuración:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de cero; fallan los casos de `0`, vacío, negativos y `true` porque todavía se usa `(int) env(...)`.

Después de los reemplazos:

```bash
./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --compact
```

Salida esperada: los cuatro casos nuevos pasan y no hay fallos en el archivo.

Verificación del proyecto:

```bash
make pint-test && make stan && make test
```

Salida esperada: Pint sin archivos fuera de formato, PHPStan sin errores y Pest sin fallos.

Preparación si `vendor/` continúa ausente:

```bash
export COMPOSER_AUTH="$(gh auth token --user muni-graneros | php -r '$t=trim(stream_get_contents(STDIN)); echo json_encode(["github-oauth"=>["github.com"=>$t]], JSON_THROW_ON_ERROR);')"

docker build --rm -t licencias-graneros-php-test:tmp -f - . <<'DOCKERFILE'
FROM composer:2 AS composer
FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e00fd2cc0c72546da62f02daeee709635879730d34cbde1922ea43e6b94
COPY --from=composer /usr/bin/composer /usr/bin/composer
RUN install-php-extensions pdo_mysql pcntl opcache redis zip gd intl
WORKDIR /app
DOCKERFILE

docker run --rm --user "$(id -u):$(id -g)" \
  -e COMPOSER_AUTH -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer \
  -e APP_ENV=testing -e APP_KEY="base64:$(openssl rand -base64 32)" \
  -v "$PWD:/app" -w /app licencias-graneros-php-test:tmp \
  sh -lc 'composer install --no-interaction --prefer-dist --no-progress && ./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php --compact'

unset COMPOSER_AUTH
docker image rm licencias-graneros-php-test:tmp
```

La instalación usa `COMPOSER_AUTH` solo en memoria y no lo imprime. Para la suite completa, levantar los servicios y variables de prueba declarados en `.github/workflows/ci.yml:47-117`, sin copiar credenciales a archivos ni mostrarlas.

Criterios de aceptación:

- Las dos vigencias aceptan solo enteros `>= 1`; cualquier valor inválido vuelve a `60` o `90`.
- Las seis configuraciones enteras del asistente aceptan solo enteros `>= 1`.
- `ASISTENTE_THROTTLE=0`, vacío, negativo o `true` conserva `10`.
- No cambia ningún consumidor PHP, ruta, middleware, servicio externo ni archivo de secretos.
- `config:cache` termina correctamente.
- Commit final en español y Conventional Commits:

```text
fix(config): aplica piso a vigencias y asistente
```

## Fuera de alcance

- No modificar `routes/web.php`, especialmente el middleware throttle encadenado después de `->group()` en `routes/web.php:456`; queda como decisión del dueño.
- No cambiar `app/Livewire/Asistente/Widget.php`, `app/Filament/Pages/Asistente.php` ni `app/Services/Asistente/VozService.php`; consumen la configuración ya normalizada.
- No modificar `VariableDeEntorno`, `composer.json`, `composer.lock` ni agregar dependencias.
- No tocar `.env`, `.env.example`, `auth.json`, llaves, certificados, archivos SOPS ni valores de credenciales.
- No cambiar umbrales flotantes del asistente ni otras variables `env()` de `config/licencias.php`.
- No cambiar `AgendaService`, `ValidacionDocumentalService` ni reglas de caducidad existentes.
- No agregar documentación funcional, migraciones, cambios de base de datos, assets, E2E ni refactors generales.
- Mantener el diff limitado al helper, sus tests y las dos configuraciones objetivo, por debajo de 20 KB.

PLAN_LISTO
## Diagnóstico

- En `config/licencias.php:121-125`, `VIGENCIA_RESIDENCIA_DIAS` y `VIGENCIA_MTT_DIAS` usan `(int) env(...)`. Una variable vacía o `0` termina en `0`; `true` termina en `1`. En `AgendaService.php:75-107` y `ValidacionDocumentalService.php:1089-1099`, esos valores determinan la caducidad de certificados. Con `0`, todo certificado resulta vencido.
- En `config/asistente.php:7,9,30-35,43`, los enteros también usan `(int) env(...)`: `timeout`, `top_k`, `cache_ttl`, `throttle`, `memoria_vueltas` y `voz.timeout`. El throttle se consume en `app/Livewire/Asistente/Widget.php:59-64,86-100` y `app/Filament/Pages/Asistente.php:50-55`; un valor inválido puede bloquear todas las consultas o alterar sus límites.
- Existe `Muni\Shared\Support\VariableDeEntorno`, pero su método `entero()` acepta cero, negativos y booleanos. `develop` no contiene `App\Support\EnteroDeEntorno`; el helper solo está en `bugfix/claude-purgas-seguras-20261121`. Se requiere un helper local, sin depender de esa rama.
- Ya existe el patrón de prueba de entornos manipulados en `tests/Unit/ConfigEnvVaciaTest.php:21-64`, y la retención documenta el mismo riesgo en `tests/Unit/ConfigEnvVaciaTest.php:159-173`.
- Los tests deben ejecutarse dentro de Docker según `CLAUDE.md:49-62` y `Makefile:88-89`. Este worktree no tiene `vendor/`. CI instala PHP 8.5 con `pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, opcache` en `.github/workflows/ci.yml:122-128`, instala Composer en `.github/workflows/ci.yml:153-162` y corre Pest en `.github/workflows/ci.yml:207-208`.
- No se encontró un archivo versionado de crítica/revisión aplicable.

## Patrones de diseño (Refactoring Guru)

**No** — es una política pura de normalización de configuración con un único contrato; introducir Factory, Strategy o Adapter añadiría complejidad sin variar colaboraciones ni algoritmos.

## Tarea 1: Crear el normalizador local de enteros

Archivos:

- Crear `app/Support/EnteroDeEntorno.php`.
- Crear `tests/Unit/EnteroDeEntornoTest.php`.

Qué cambiar:

- Declarar `namespace App\Support;`, `declare(strict_types=1);` y una clase `final`.
- Firma exacta:

```php
public static function conMinimo(mixed $valor, int $porOmision, int $minimo): int
```

- Contrato:

  - Aceptar enteros nativos.
  - Aceptar cadenas que `FILTER_VALIDATE_INT` reconozca, después de `trim()`.
  - Rechazar `null`, booleanos, arreglos, cadenas vacías, decimales, exponentes y texto.
  - Devolver `$porOmision` si el entero es menor que `$minimo`.
  - El piso es inclusivo; por ejemplo, con mínimo `0`, la cadena `'0'` debe conservarse.

Fragmento crítico exacto:

```php
if (is_int($valor)) {
    $entero = $valor;
} elseif (is_string($valor)) {
    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);
} else {
    return $porOmision;
}

return is_int($entero) && $entero >= $minimo ? $entero : $porOmision;
```

Test completo, escrito antes del helper:

```php
<?php

declare(strict_types=1);

use App\Support\EnteroDeEntorno;

it('un entero explícito igual o mayor que el piso manda', function (mixed $valor, int $esperado): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe($esperado);
})->with([
    'cadena' => ['10', 10],
    'con espacios' => [' 45 ', 45],
    'el piso justo' => ['1', 1],
    'entero nativo' => [7, 7],
]);

it('vacío, en blanco, booleano, no entero o bajo el piso vale el valor por omisión', function (mixed $valor): void {
    expect(EnteroDeEntorno::conMinimo($valor, 30, 1))->toBe(30);
})->with([
    'ausente' => [null],
    'vacía' => [''],
    'en blanco' => ['  '],
    'true' => [true],
    'false' => [false],
    'cero' => ['0'],
    'cero nativo' => [0],
    'negativo' => ['-5'],
    'decimal' => ['1.5'],
    'exponente' => ['1e3'],
    'texto' => ['treinta'],
    'arreglo' => [['30']],
]);

it('con piso 0 el cero explícito sí manda', function (): void {
    expect(EnteroDeEntorno::conMinimo('0', 12, 0))->toBe(0)
        ->and(EnteroDeEntorno::conMinimo('-1', 12, 0))->toBe(12)
        ->and(EnteroDeEntorno::conMinimo(true, 12, 0))->toBe(12);
});
```

Verificación TDD:

```bash
verificar.sh --rojo
```

Salida esperada antes de crear el helper: código distinto de cero y fallo por `App\Support\EnteroDeEntorno` inexistente.

Después del helper:

```bash
./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php --compact
```

Salida esperada: `17 passed`, `0 failed`.

Criterios de aceptación:

- Los 17 casos pasan.
- No se modifica `Muni\Shared\Support\VariableDeEntorno`.
- No se incorpora dependencia Composer.
- El helper funciona desde archivos `config/*.php`, incluidos escenarios con `config:cache`.

## Tarea 2: Aplicar el piso a vigencias y configuración del asistente

Archivos:

- Modificar `config/licencias.php:3,123-124`.
- Modificar `config/asistente.php:7,9,30-35,43`.
- Modificar `tests/Unit/ConfigEnvVaciaTest.php`, agregando los bloques siguientes al final.

Qué cambiar:

En `config/licencias.php`, conservar `Muni\Shared\Support\VariableDeEntorno` y añadir:

```php
use App\Support\EnteroDeEntorno;
```

Reemplazar exactamente:

```php
'certificado_residencia' => EnteroDeEntorno::conMinimo(
    env('VIGENCIA_RESIDENCIA_DIAS'),
    60,
    1
),
'certificado_mtt' => EnteroDeEntorno::conMinimo(
    env('VIGENCIA_MTT_DIAS'),
    90,
    1
),
```

En `config/asistente.php`, añadir:

```php
use App\Support\EnteroDeEntorno;
```

y reemplazar únicamente los seis enteros:

```php
'timeout' => EnteroDeEntorno::conMinimo(env('ASISTENTE_TIMEOUT'), 120, 1),
'top_k' => EnteroDeEntorno::conMinimo(env('ASISTENTE_TOP_K'), 3, 1),
'cache_ttl' => EnteroDeEntorno::conMinimo(env('ASISTENTE_CACHE_TTL'), 86400, 1),
'throttle' => EnteroDeEntorno::conMinimo(env('ASISTENTE_THROTTLE'), 10, 1),
'memoria_vueltas' => EnteroDeEntorno::conMinimo(env('ASISTENTE_MEMORIA_VUELTAS'), 4, 1),
```

Dentro de `voz`:

```php
'timeout' => EnteroDeEntorno::conMinimo(env('ASISTENTE_VOZ_TIMEOUT'), 30, 1),
```

No modificar los umbrales flotantes `ASISTENTE_UMBRAL_MATCH` ni `ASISTENTE_UMBRAL_TOKENS`.

Test completo a agregar antes de modificar las configuraciones:

```php
describe('VIGENCIA_RESIDENCIA_DIAS y VIGENCIA_MTT_DIAS', function () {
    it('ausentes, vacías, cero, negativas, booleanas o no enteras conservan 60 y 90 días', function () {
        foreach ([null, '', ' ', '0', '-5', 'true', 'false', '1.5', 'noventa'] as $valor) {
            $vigencias = configConEntornoVacio('licencias', [
                'VIGENCIA_RESIDENCIA_DIAS' => $valor,
                'VIGENCIA_MTT_DIAS' => $valor,
            ])['validacion']['vigencia_certificados'];

            expect($vigencias['certificado_residencia'])->toBe(60, "RESIDENCIA='{$valor}'")
                ->and($vigencias['certificado_mtt'])->toBe(90, "MTT='{$valor}'");
        }
    });

    it('acepta enteros positivos explícitos y recorta espacios', function () {
        $vigencias = configConEntornoVacio('licencias', [
            'VIGENCIA_RESIDENCIA_DIAS' => ' 61 ',
            'VIGENCIA_MTT_DIAS' => '120',
        ])['validacion']['vigencia_certificados'];

        expect($vigencias['certificado_residencia'])->toBe(61)
            ->and($vigencias['certificado_mtt'])->toBe(120);
    });
});

describe('enteros de config/asistente.php', function () {
    it('usa el valor por omisión para cero, vacío, negativos, booleanos o texto', function () {
        foreach ([null, '', ' ', '0', '-5', 'true', 'false', '1.5', 'invalido'] as $valor) {
            $config = configConEntornoVacio('asistente', [
                'ASISTENTE_TIMEOUT' => $valor,
                'ASISTENTE_TOP_K' => $valor,
                'ASISTENTE_CACHE_TTL' => $valor,
                'ASISTENTE_THROTTLE' => $valor,
                'ASISTENTE_MEMORIA_VUELTAS' => $valor,
                'ASISTENTE_VOZ_TIMEOUT' => $valor,
            ]);

            expect($config['timeout'])->toBe(120, "TIMEOUT='{$valor}'")
                ->and($config['top_k'])->toBe(3, "TOP_K='{$valor}'")
                ->and($config['cache_ttl'])->toBe(86400, "CACHE_TTL='{$valor}'")
                ->and($config['throttle'])->toBe(10, "THROTTLE='{$valor}'")
                ->and($config['memoria_vueltas'])->toBe(4, "MEMORIA_VUELTAS='{$valor}'")
                ->and($config['voz']['timeout'])->toBe(30, "VOZ_TIMEOUT='{$valor}'");
        }
    });

    it('acepta enteros positivos explícitos en todas las claves', function () {
        $config = configConEntornoVacio('asistente', [
            'ASISTENTE_TIMEOUT' => '121',
            'ASISTENTE_TOP_K' => '5',
            'ASISTENTE_CACHE_TTL' => '3600',
            'ASISTENTE_THROTTLE' => '20',
            'ASISTENTE_MEMORIA_VUELTAS' => '6',
            'ASISTENTE_VOZ_TIMEOUT' => '45',
        ]);

        expect($config['timeout'])->toBe(121)
            ->and($config['top_k'])->toBe(5)
            ->and($config['cache_ttl'])->toBe(3600)
            ->and($config['throttle'])->toBe(20)
            ->and($config['memoria_vueltas'])->toBe(6)
            ->and($config['voz']['timeout'])->toBe(45);
    });
});
```

Verificación TDD antes de los reemplazos de configuración:

```bash
verificar.sh --rojo
```

Salida esperada: código distinto de cero; fallan los casos de `0`, vacío, negativos y `true` porque todavía se usa `(int) env(...)`.

Después de los reemplazos:

```bash
./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --compact
```

Salida esperada: los cuatro casos nuevos pasan y no hay fallos en el archivo.

Verificación del proyecto:

```bash
make pint-test && make stan && make test
```

Salida esperada: Pint sin archivos fuera de formato, PHPStan sin errores y Pest sin fallos.

Preparación si `vendor/` continúa ausente:

```bash
export COMPOSER_AUTH="$(gh auth token --user muni-graneros | php -r '$t=trim(stream_get_contents(STDIN)); echo json_encode(["github-oauth"=>["github.com"=>$t]], JSON_THROW_ON_ERROR);')"

docker build --rm -t licencias-graneros-php-test:tmp -f - . <<'DOCKERFILE'
FROM composer:2 AS composer
FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:0b064e00fd2cc0c72546da62f02daeee709635879730d34cbde1922ea43e6b94
COPY --from=composer /usr/bin/composer /usr/bin/composer
RUN install-php-extensions pdo_mysql pcntl opcache redis zip gd intl
WORKDIR /app
DOCKERFILE

docker run --rm --user "$(id -u):$(id -g)" \
  -e COMPOSER_AUTH -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer \
  -e APP_ENV=testing -e APP_KEY="base64:$(openssl rand -base64 32)" \
  -v "$PWD:/app" -w /app licencias-graneros-php-test:tmp \
  sh -lc 'composer install --no-interaction --prefer-dist --no-progress && ./vendor/bin/pest tests/Unit/EnteroDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php --compact'

unset COMPOSER_AUTH
docker image rm licencias-graneros-php-test:tmp
```

La instalación usa `COMPOSER_AUTH` solo en memoria y no lo imprime. Para la suite completa, levantar los servicios y variables de prueba declarados en `.github/workflows/ci.yml:47-117`, sin copiar credenciales a archivos ni mostrarlas.

Criterios de aceptación:

- Las dos vigencias aceptan solo enteros `>= 1`; cualquier valor inválido vuelve a `60` o `90`.
- Las seis configuraciones enteras del asistente aceptan solo enteros `>= 1`.
- `ASISTENTE_THROTTLE=0`, vacío, negativo o `true` conserva `10`.
- No cambia ningún consumidor PHP, ruta, middleware, servicio externo ni archivo de secretos.
- `config:cache` termina correctamente.
- Commit final en español y Conventional Commits:

```text
fix(config): aplica piso a vigencias y asistente
```

## Fuera de alcance

- No modificar `routes/web.php`, especialmente el middleware throttle encadenado después de `->group()` en `routes/web.php:456`; queda como decisión del dueño.
- No cambiar `app/Livewire/Asistente/Widget.php`, `app/Filament/Pages/Asistente.php` ni `app/Services/Asistente/VozService.php`; consumen la configuración ya normalizada.
- No modificar `VariableDeEntorno`, `composer.json`, `composer.lock` ni agregar dependencias.
- No tocar `.env`, `.env.example`, `auth.json`, llaves, certificados, archivos SOPS ni valores de credenciales.
- No cambiar umbrales flotantes del asistente ni otras variables `env()` de `config/licencias.php`.
- No cambiar `AgendaService`, `ValidacionDocumentalService` ni reglas de caducidad existentes.
- No agregar documentación funcional, migraciones, cambios de base de datos, assets, E2E ni refactors generales.
- Mantener el diff limitado al helper, sus tests y las dos configuraciones objetivo, por debajo de 20 KB.

PLAN_LISTO
