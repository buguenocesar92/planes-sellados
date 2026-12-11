## Diagnóstico

- La rama está limpia (`bugfix/claude-espera-webpay-20261121`); `vendor/` y `.env` no existen. No se imprimieron credenciales.
- `config/services.php:129` convierte `TRANSBANK_TIMEOUT` con `(int) env(...)`. Si vale `''`, resulta `0`.
- `app/Payments/Infrastructure/Transbank/TransbankPaymentGateway.php:61-72` pasa ese valor a `PendingRequest::timeout()`. En Guzzle, `0` significa sin límite.
- `config/session.php:36` tiene el mismo problema con `SESSION_LIFETIME`.
- La búsqueda completa encontró esos dos casts relevantes. Los timeouts de analítica y personas son constantes (`app/Services/AnaliticaFeriaService.php:76`, `app/Privacidad/PropagaSupresionAlMaestro.php:90`); `INERTIA_SSR_TIMEOUT` no usa `(int)` (`config/inertia.php:59`).
- `App\Support\VariableDeEntorno::entero()` existe en `app/Support/VariableDeEntorno.php:42-56`, pero `enteroPositivo()` no existe en `develop`. La rama `bugfix/claude-topes-seguros-20261121` sí lo incorpora. No se debe duplicar ni modificar esa clase.
- `tests/Unit/ConfigEnvVaciaTest.php:21-64` ya contiene el cargador aislado de configuraciones y `Container` ya está importado en la línea 5.
- Pest es la suite (`composer.json:31-47`); `make test` es el comando obligatorio (`Makefile:1-3,47-50`). CI usa PHP 8.5, MariaDB y Redis (`.github/workflows/ci.yml:75-105,114-145,176-222`).
- No hay archivo versionado de crítica o revisión anterior; `.superpowers/minimax/final-v2-2026-11-06/verificacion.txt` solo contiene verificaciones de otra tarea.

## Patrones de diseño (Refactoring Guru)

**No**. Es una normalización local de valores de configuración; introducir un patrón de diseño añadiría abstracción sin aportar comportamiento nuevo.

## Tarea 1: Normalizar timeouts y lifetime desde configuración

Archivos exactos a modificar:

- `tests/Unit/ConfigEnvVaciaTest.php`
- `config/services.php`
- `config/session.php`

No crear archivos nuevos.

### TDD: agregar primero este test completo

Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php
describe('TRANSBANK_TIMEOUT y SESSION_LIFETIME', function () {
    $conSesion = function (array $entorno): array {
        $previo = Container::getInstance();

        Container::setInstance(new class extends Container
        {
            public function storagePath(string $path = ''): string
            {
                return sys_get_temp_dir().($path === '' ? '' : DIRECTORY_SEPARATOR.$path);
            }
        });

        try {
            return configConEntornoVacio('session', $entorno);
        } finally {
            Container::setInstance($previo);
        }
    };

    it('valores ausentes, vacíos, cero, negativos o no enteros usan el valor por omisión', function () use ($conSesion) {
        foreach ([null, '', '  ', '0', '-1', 'true', 'false', '2.5', 'texto'] as $valor) {
            expect(configConEntornoVacio('services', [
                'TRANSBANK_TIMEOUT' => $valor,
            ])['transbank']['timeout'])
                ->toBe(30, 'TRANSBANK_TIMEOUT='.var_export($valor, true));

            expect($conSesion([
                'SESSION_LIFETIME' => $valor,
            ])['lifetime'])
                ->toBe(120, 'SESSION_LIFETIME='.var_export($valor, true));
        }
    });

    it('conserva un entero positivo explícito', function () use ($conSesion) {
        expect(configConEntornoVacio('services', [
            'TRANSBANK_TIMEOUT' => '45',
        ])['transbank']['timeout'])->toBe(45);

        expect($conSesion([
            'SESSION_LIFETIME' => '15',
        ])['lifetime'])->toBe(15);
    });
});
```

Antes de modificar producción, ejecutar exactamente:

```bash
verificar.sh --rojo
```

Salida esperada: termina con código distinto de cero y muestra fallos del nuevo `describe`, incluyendo valores obtenidos `0` para las variables vacías y `-1` para los negativos, en vez de `30` y `120`.

### Cambio crítico en `config/services.php`

Después del `use App\Support\VariableDeEntorno;` y antes del `return`, añadir un closure local no exportado:

```php
$enteroPositivo = static function (mixed $valor, int $porOmision): int {
    if (is_int($valor)) {
        return $valor >= 1 ? $valor : $porOmision;
    }

    if (! is_string($valor)) {
        return $porOmision;
    }

    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};
```

Reemplazar exactamente:

```php
'timeout' => (int) env('TRANSBANK_TIMEOUT', 30),
```

por:

```php
'timeout' => $enteroPositivo(env('TRANSBANK_TIMEOUT', 30), 30),
```

### Cambio crítico en `config/session.php`

Después de los `use` y antes del `return`, añadir el mismo closure local no exportado:

```php
$enteroPositivo = static function (mixed $valor, int $porOmision): int {
    if (is_int($valor)) {
        return $valor >= 1 ? $valor : $porOmision;
    }

    if (! is_string($valor)) {
        return $porOmision;
    }

    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};
```

Reemplazar exactamente:

```php
'lifetime' => (int) env('SESSION_LIFETIME', 120),
```

por:

```php
'lifetime' => $enteroPositivo(env('SESSION_LIFETIME', 120), 120),
```

El closure debe ejecutarse durante la carga del archivo y nunca formar parte del array retornado, para que `config:cache` siga funcionando. No usar `VariableDeEntorno::enteroPositivo()` ni modificar `VariableDeEntorno.php`.

### Preparación si falta `vendor/`

La preparación debe ser desechable y no tocar archivos versionados:

```bash
tmp_vendor="$(mktemp -d)"
trap 'rm -rf "$tmp_vendor"' EXIT
set +x
COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" \
docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_AUTH \
  -e COMPOSER_HOME=/tmp/composer \
  -v "$PWD:/app:ro" \
  -v "$tmp_vendor:/app/vendor" \
  -w /app \
  composer:2 \
  composer install --no-interaction --no-progress --prefer-dist --no-scripts --optimize-autoloader
```

El token no debe imprimirse, registrarse ni escribirse en el árbol. Para la corrida Pest, usar un contenedor PHP con las extensiones de CI y las variables de prueba definidas en `.github/workflows/ci.yml:78-82,102-104`; no copiar sus valores al plan ni mostrarlos en salida.

### Verificación

Con las dependencias disponibles:

```bash
APP_ENV=testing DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync \
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php
```

Salida esperada: el archivo termina en `PASS`, todos los tests pasan y no hay fallos.

Luego ejecutar la suite obligatoria:

```bash
make test
```

Salida esperada: código `0`, Pest sin fallos ni errores, usando exclusivamente `graneros_test`.

Verificaciones de calidad:

```bash
make pint
make stan
git diff --check
git diff --stat
```

Salida esperada: Pint, PHPStan y `git diff --check` terminan con código `0`; el diff contiene solo los tres archivos indicados, sin dependencias nuevas y por debajo de 20 KB.

Commit requerido:

```bash
git commit -m "fix(config): evita timeouts y sesiones sin límite"
```

Criterios de aceptación:

- `TRANSBANK_TIMEOUT` vacío, ausente, cero, negativo, booleano, decimal o texto produce `30`.
- `SESSION_LIFETIME` vacío, ausente, cero, negativo, booleano, decimal o texto produce `120`.
- Los enteros positivos explícitos se conservan.
- `PendingRequest::timeout()` nunca recibe `0` ni un valor negativo desde `services.transbank.timeout`.
- No se modifica el gateway ni el comportamiento de valores positivos existentes.
- La prueba nueva falla antes del arreglo y pasa después.
- La configuración continúa siendo cacheable.

## Fuera de alcance

- No modificar `app/Support/VariableDeEntorno.php`.
- No tocar `TransbankPaymentGateway.php`.
- No cambiar `config/inertia.php`, `config/queue.php`, `config/seguridad.php` ni timeouts constantes de otros servicios.
- No modificar `composer.json`, `composer.lock`, `Makefile`, CI, Dockerfile, `.env*`, llaves, certificados ni archivos de credenciales.
- No crear `verificar.sh`.
- No introducir dependencias, patrones de diseño ni una nueva clase auxiliar.
- No cambiar retries, endpoints, headers, sesiones fuera de `SESSION_LIFETIME` ni comportamiento de pagos.

PLAN_LISTO
## Diagnóstico

- La rama está limpia (`bugfix/claude-espera-webpay-20261121`); `vendor/` y `.env` no existen. No se imprimieron credenciales.
- `config/services.php:129` convierte `TRANSBANK_TIMEOUT` con `(int) env(...)`. Si vale `''`, resulta `0`.
- `app/Payments/Infrastructure/Transbank/TransbankPaymentGateway.php:61-72` pasa ese valor a `PendingRequest::timeout()`. En Guzzle, `0` significa sin límite.
- `config/session.php:36` tiene el mismo problema con `SESSION_LIFETIME`.
- La búsqueda completa encontró esos dos casts relevantes. Los timeouts de analítica y personas son constantes (`app/Services/AnaliticaFeriaService.php:76`, `app/Privacidad/PropagaSupresionAlMaestro.php:90`); `INERTIA_SSR_TIMEOUT` no usa `(int)` (`config/inertia.php:59`).
- `App\Support\VariableDeEntorno::entero()` existe en `app/Support/VariableDeEntorno.php:42-56`, pero `enteroPositivo()` no existe en `develop`. La rama `bugfix/claude-topes-seguros-20261121` sí lo incorpora. No se debe duplicar ni modificar esa clase.
- `tests/Unit/ConfigEnvVaciaTest.php:21-64` ya contiene el cargador aislado de configuraciones y `Container` ya está importado en la línea 5.
- Pest es la suite (`composer.json:31-47`); `make test` es el comando obligatorio (`Makefile:1-3,47-50`). CI usa PHP 8.5, MariaDB y Redis (`.github/workflows/ci.yml:75-105,114-145,176-222`).
- No hay archivo versionado de crítica o revisión anterior; `.superpowers/minimax/final-v2-2026-11-06/verificacion.txt` solo contiene verificaciones de otra tarea.

## Patrones de diseño (Refactoring Guru)

**No**. Es una normalización local de valores de configuración; introducir un patrón de diseño añadiría abstracción sin aportar comportamiento nuevo.

## Tarea 1: Normalizar timeouts y lifetime desde configuración

Archivos exactos a modificar:

- `tests/Unit/ConfigEnvVaciaTest.php`
- `config/services.php`
- `config/session.php`

No crear archivos nuevos.

### TDD: agregar primero este test completo

Añadir al final de `tests/Unit/ConfigEnvVaciaTest.php`:

```php
describe('TRANSBANK_TIMEOUT y SESSION_LIFETIME', function () {
    $conSesion = function (array $entorno): array {
        $previo = Container::getInstance();

        Container::setInstance(new class extends Container
        {
            public function storagePath(string $path = ''): string
            {
                return sys_get_temp_dir().($path === '' ? '' : DIRECTORY_SEPARATOR.$path);
            }
        });

        try {
            return configConEntornoVacio('session', $entorno);
        } finally {
            Container::setInstance($previo);
        }
    };

    it('valores ausentes, vacíos, cero, negativos o no enteros usan el valor por omisión', function () use ($conSesion) {
        foreach ([null, '', '  ', '0', '-1', 'true', 'false', '2.5', 'texto'] as $valor) {
            expect(configConEntornoVacio('services', [
                'TRANSBANK_TIMEOUT' => $valor,
            ])['transbank']['timeout'])
                ->toBe(30, 'TRANSBANK_TIMEOUT='.var_export($valor, true));

            expect($conSesion([
                'SESSION_LIFETIME' => $valor,
            ])['lifetime'])
                ->toBe(120, 'SESSION_LIFETIME='.var_export($valor, true));
        }
    });

    it('conserva un entero positivo explícito', function () use ($conSesion) {
        expect(configConEntornoVacio('services', [
            'TRANSBANK_TIMEOUT' => '45',
        ])['transbank']['timeout'])->toBe(45);

        expect($conSesion([
            'SESSION_LIFETIME' => '15',
        ])['lifetime'])->toBe(15);
    });
});
```

Antes de modificar producción, ejecutar exactamente:

```bash
verificar.sh --rojo
```

Salida esperada: termina con código distinto de cero y muestra fallos del nuevo `describe`, incluyendo valores obtenidos `0` para las variables vacías y `-1` para los negativos, en vez de `30` y `120`.

### Cambio crítico en `config/services.php`

Después del `use App\Support\VariableDeEntorno;` y antes del `return`, añadir un closure local no exportado:

```php
$enteroPositivo = static function (mixed $valor, int $porOmision): int {
    if (is_int($valor)) {
        return $valor >= 1 ? $valor : $porOmision;
    }

    if (! is_string($valor)) {
        return $porOmision;
    }

    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};
```

Reemplazar exactamente:

```php
'timeout' => (int) env('TRANSBANK_TIMEOUT', 30),
```

por:

```php
'timeout' => $enteroPositivo(env('TRANSBANK_TIMEOUT', 30), 30),
```

### Cambio crítico en `config/session.php`

Después de los `use` y antes del `return`, añadir el mismo closure local no exportado:

```php
$enteroPositivo = static function (mixed $valor, int $porOmision): int {
    if (is_int($valor)) {
        return $valor >= 1 ? $valor : $porOmision;
    }

    if (! is_string($valor)) {
        return $porOmision;
    }

    $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};
```

Reemplazar exactamente:

```php
'lifetime' => (int) env('SESSION_LIFETIME', 120),
```

por:

```php
'lifetime' => $enteroPositivo(env('SESSION_LIFETIME', 120), 120),
```

El closure debe ejecutarse durante la carga del archivo y nunca formar parte del array retornado, para que `config:cache` siga funcionando. No usar `VariableDeEntorno::enteroPositivo()` ni modificar `VariableDeEntorno.php`.

### Preparación si falta `vendor/`

La preparación debe ser desechable y no tocar archivos versionados:

```bash
tmp_vendor="$(mktemp -d)"
trap 'rm -rf "$tmp_vendor"' EXIT
set +x
COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$(gh auth token --user muni-graneros)")" \
docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_AUTH \
  -e COMPOSER_HOME=/tmp/composer \
  -v "$PWD:/app:ro" \
  -v "$tmp_vendor:/app/vendor" \
  -w /app \
  composer:2 \
  composer install --no-interaction --no-progress --prefer-dist --no-scripts --optimize-autoloader
```

El token no debe imprimirse, registrarse ni escribirse en el árbol. Para la corrida Pest, usar un contenedor PHP con las extensiones de CI y las variables de prueba definidas en `.github/workflows/ci.yml:78-82,102-104`; no copiar sus valores al plan ni mostrarlos en salida.

### Verificación

Con las dependencias disponibles:

```bash
APP_ENV=testing DB_DATABASE=graneros_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync \
php -d memory_limit=1G ./vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php
```

Salida esperada: el archivo termina en `PASS`, todos los tests pasan y no hay fallos.

Luego ejecutar la suite obligatoria:

```bash
make test
```

Salida esperada: código `0`, Pest sin fallos ni errores, usando exclusivamente `graneros_test`.

Verificaciones de calidad:

```bash
make pint
make stan
git diff --check
git diff --stat
```

Salida esperada: Pint, PHPStan y `git diff --check` terminan con código `0`; el diff contiene solo los tres archivos indicados, sin dependencias nuevas y por debajo de 20 KB.

Commit requerido:

```bash
git commit -m "fix(config): evita timeouts y sesiones sin límite"
```

Criterios de aceptación:

- `TRANSBANK_TIMEOUT` vacío, ausente, cero, negativo, booleano, decimal o texto produce `30`.
- `SESSION_LIFETIME` vacío, ausente, cero, negativo, booleano, decimal o texto produce `120`.
- Los enteros positivos explícitos se conservan.
- `PendingRequest::timeout()` nunca recibe `0` ni un valor negativo desde `services.transbank.timeout`.
- No se modifica el gateway ni el comportamiento de valores positivos existentes.
- La prueba nueva falla antes del arreglo y pasa después.
- La configuración continúa siendo cacheable.

## Fuera de alcance

- No modificar `app/Support/VariableDeEntorno.php`.
- No tocar `TransbankPaymentGateway.php`.
- No cambiar `config/inertia.php`, `config/queue.php`, `config/seguridad.php` ni timeouts constantes de otros servicios.
- No modificar `composer.json`, `composer.lock`, `Makefile`, CI, Dockerfile, `.env*`, llaves, certificados ni archivos de credenciales.
- No crear `verificar.sh`.
- No introducir dependencias, patrones de diseño ni una nueva clase auxiliar.
- No cambiar retries, endpoints, headers, sesiones fuera de `SESSION_LIFETIME` ni comportamiento de pagos.

PLAN_LISTO
