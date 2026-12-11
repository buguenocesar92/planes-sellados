# Plan: estabilizar CI del PR #254 sin ampliar el alcance

## Diagnóstico

- `sesion` no está instalado. Git está limpio en `bugfix/minimax-cve-2026-10-27`, con cuatro commits locales adelantados respecto de `origin`.
- La corrección de capturas ya está aplicada: `tests/Feature/CapturasDelManualTest.php:35-48` exige importar y llamar `sembrarCodigoMfa`; `e2e/manual/capturas.spec.ts:3-4,40-43` cumple ese contrato.
- La prueba concurrente todavía captura el prefijo desde configuración en `tests/Feature/MfaTopesDeIntentosTest.php:119-121`, no desde el store efectivo. Además, el hijo cambia configuración después de arrancar el `RedisManager` (`:137-149`), por lo que puede conservar otra configuración.
- `Cache::store('redis')->getPrefix()` es una API disponible: Laravel delega el método al `RedisStore` (`vendor/laravel/framework/src/Illuminate/Cache/Repository.php:1080-1086`; `RedisStore.php:461-474`).
- La prueba del manifiesto ya evita la redirección MFA y siembra la huella correctamente (`tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php:59-93`).
- El helper E2E ya escribe mediante SQL crudo y `CodigoPendiente::huella` (`e2e/tests/tinker.ts:42-55`), necesario porque `two_factor_code` no es fillable y tiene cast `hashed` (`app/Models/User.php:139-170`).
- `resources/views/vendor/muni-mfa/layout.blade.php:1` es una copia de producción fuera del alcance. El layout del paquete no contiene el manifiesto (`vendor/muni-graneros/laravel-muni-mfa/resources/views/layout.blade.php:14-23`).

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones locales de pruebas y helpers sobre APIs existentes; introducir un patrón añadiría abstracción sin resolver una variación estructural.

## Cambios al plan

La combinación “CI completo verde” y “no tocar el layout/producto” es imposible con la versión fijada del paquete: el test del manifiesto exige contenido que solo aporta la vista publicada localmente. Por ello se elimina esa vista del entregable y el comportamiento del manifiesto MFA queda fuera de este plan, para un cambio separado de producto o del paquete.

Las tareas 1, 3 y 4 ya cumplidas se conservan sin reimplementarlas. Solo se reescribe la tarea repetida del prefijo Redis.

## Tarea 1: conservar el contrato de capturas MFA

Archivos: no modificar; conservar:

- `tests/Feature/CapturasDelManualTest.php`
- `e2e/manual/capturas.spec.ts`

El test completo que debe permanecer es:

```php
it('el spec pasa el segundo factor antes de capturar, como los otros specs de e2e', function () {
    $spec = specDeCapturasDelManual();

    expect($spec)->toContain("url().includes('/verificar-mfa')")
        ->and($spec)->toContain('input.muni-otp')
        ->and($spec)->toMatch('/import\s*\{[^}]*\bsembrarCodigoMfa\b[^}]*\}\s*from\s*[\'"]\.\.\/tests\/tinker[\'"]/s')
        ->and($spec)->toMatch('/^\s*(?:await\s+)?sembrarCodigoMfa\(\s*email\s*,\s*CODIGO_MFA_DE_PRUEBA\s*\)\s*;/m');
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/CapturasDelManualTest.php --filter='el spec pasa el segundo factor'
```

Salida esperada:

```text
PASS  Tests\Feature\CapturasDelManualTest
Tests: 1 passed
```

Criterios de aceptación:

- La importación apunta exactamente a `../tests/tinker`.
- La llamada contiene `email` y `CODIGO_MFA_DE_PRUEBA`.
- No se restaura la búsqueda obsoleta de `enLaAplicacion(`.

## Tarea 2: hacer que los hijos usen exactamente el Redis del padre

Archivo a modificar:

- `tests/Feature/MfaTopesDeIntentosTest.php:104-227`

No cambiar las aserciones finales `range(1, $procesos)` ni el incremento total.

En el padre, sustituir las líneas de configuración por:

```php
$store = Cache::store('redis');
$limiter = new RedisRateLimiter($store);
$procesos = 8;
$clave = 'mfa:concurrencia:'.$this->usuario->getKey().':'.bin2hex(random_bytes(8));
$basePath = base_path();
$script = tempnam(sys_get_temp_dir(), 'mfa-concurrencia-');

$prefijoCache = (string) $store->getPrefix();
$prefijoRedis = (string) config('database.redis.options.prefix', '');
$conexionCache = (string) config('cache.stores.redis.connection', 'cache');
```

El script hijo debe aplicar la configuración y recrear las instancias en este orden exacto, antes de construir `RateLimiter`:

```php
$app = require $basePath.'/bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

config()->set('cache.prefix', $prefijoCache);
config()->set('database.redis.options.prefix', $prefijoRedis);
config()->set('cache.stores.redis.connection', $conexionCache);

app()->forgetInstance('redis');
Illuminate\Support\Facades\Cache::forgetDriver('redis');

$store = Illuminate\Support\Facades\Cache::store('redis');

if ((string) $store->getPrefix() !== $prefijoCache) {
    fwrite(STDERR, "prefijo Redis distinto al padre\n");
    exit(2);
}

$limiter = new Illuminate\Cache\RateLimiter($store);
```

El hijo debe conservar estos contratos de salida:

```php
if ($modo === 'leer') {
    fwrite(STDOUT, 'MFA-ATTEMPTS:'.$limiter->attempts($clave)."\n");
} else {
    fwrite(STDOUT, 'MFA-HIT:'.$limiter->hit($clave, 60)."\n");
}
```

La prueba completa debe conservar esta secuencia:

```php
$limiter->hit($clave, 60);
$inicial = (int) $limiter->attempts($clave);

$control = Process::path($basePath)
    ->timeout(60)
    ->command(['php', $script, $basePath, $clave, $prefijoCache, $prefijoRedis, $conexionCache, 'leer'])
    ->run();

expect($control->successful())->toBeTrue(
    'el hijo de control no pudo leer el contador: '.$control->errorOutput()
);

preg_match('/MFA-ATTEMPTS:(\d+)/', $control->output(), $lectura);

expect((int) ($lectura[1] ?? -1))->toBe(
    $inicial,
    "el hijo no ve el contador del padre (prefijo «{$prefijoCache}»)"
);

$resultados = Process::pool(function (Pool $pool) use (
    $script,
    $basePath,
    $clave,
    $prefijoCache,
    $prefijoRedis,
    $conexionCache,
    $procesos
): void {
    for ($i = 0; $i < $procesos; $i++) {
        $pool->as((string) $i)
            ->path($basePath)
            ->timeout(60)
            ->command(['php', $script, $basePath, $clave, $prefijoCache, $prefijoRedis, $conexionCache]);
    }
})->run();

expect($resultados->successful())->toBeTrue()
    ->and($resultados->failed())->toBeFalse()
    ->and($resultados->collect())->toHaveCount($procesos);

$valores = $resultados->collect()
    ->map(function ($resultado): int {
        preg_match('/MFA-HIT:(\d+)/', $resultado->output(), $coincidencia);

        return (int) ($coincidencia[1] ?? -1);
    })
    ->sort()
    ->values()
    ->all();

expect(array_map(fn (int $valor): int => $valor - $inicial, $valores))
    ->toBe(range(1, $procesos))
    ->and((int) $limiter->attempts($clave) - $inicial)
    ->toBe($procesos);
```

TDD:

1. Ejecutar primero con la captura antigua basada en `config('cache.stores.redis.prefix')`.
2. Debe fallar el control con el mensaje `el hijo no ve el contador del padre`.
3. Aplicar la captura mediante `Cache::store('redis')->getPrefix()`.
4. Recrear `redis` antes de `Cache::store('redis')`.
5. Ejecutar de nuevo.

Verificación paralela:

```bash
php -d memory_limit=1G ./vendor/bin/pest --parallel --processes=4 tests/Feature/MfaTopesDeIntentosTest.php --filter='incrementa el limitador MFA'
```

Verificación serial:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaTopesDeIntentosTest.php --filter='incrementa el limitador MFA'
```

Salida esperada:

```text
PASS  Tests\Feature\MfaTopesDeIntentosTest
Tests: 1 passed
```

Criterios de aceptación:

- El prefijo del padre proviene literalmente de `Cache::store('redis')->getPrefix()`.
- El hijo ejecuta `app()->forgetInstance('redis')` y `Cache::forgetDriver('redis')` antes de crear el limitador.
- El hijo de control lee el contador creado por el padre.
- Los ocho resultados son `1..8` relativos al contador inicial.
- El contador final aumenta exactamente en ocho.
- No se relajan las aserciones de atomicidad.

## Tarea 3: retirar el override de layout fuera de alcance

Archivo a eliminar del entregable:

- `resources/views/vendor/muni-mfa/layout.blade.php`

No crear otro layout ni mover esta lógica a `app/`, `resources/views/` o al paquete.

Conservar sin cambios la corrección ya aplicada en:

- `tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php:59-93`

La prueba de esta tarea es estructural:

```bash
test ! -e resources/views/vendor/muni-mfa/layout.blade.php
```

Salida esperada: código `0` y ninguna salida.

Criterios de aceptación:

- El archivo no aparece en `git diff --name-status`.
- No se modifica código de producción para compensar su eliminación.
- El manifiesto de `/verificar-mfa` queda documentado como trabajo separado, no se oculta debilitando el test.

## Tarea 4: conservar la siembra HMAC del helper E2E

Archivo: no modificar; conservar:

- `e2e/tests/tinker.ts:42-55`
- `e2e/tests/auth.setup.ts:32-48`

La escritura crítica debe seguir siendo exactamente equivalente a:

```php
DB::table($u->getTable())
    ->where($u->getKeyName(), $u->getKey())
    ->update([
        'two_factor_code' => CodigoPendiente::huella($u, $codigo),
        'two_factor_expires_at' => now()->addMinutes(10)->toDateTimeString(),
    ]);
```

Y debe conservar:

```php
RateLimiter::clear(CodigoPendiente::claveDeFallos($u));
```

Verificación:

```bash
cd e2e && npx playwright test --project=setup --retries=0
```

Salida esperada:

```text
1 passed
```

Verificación del consumidor:

```bash
cd e2e && npx playwright test tests/auth-anillo-de-foco.spec.ts --retries=0
```

Salida esperada:

```text
passed
```

Criterios de aceptación:

- No se usa `$u->update([...])`.
- No se escribe el código en claro.
- No se usa el cast `hashed` para guardar la huella.
- `auth.setup.ts` llega a `/admin`, `/dashboard` o `/consola` sin agotar `waitForURL`.

## Tarea 5: cierre y commits válidos

Archivos permitidos en el cambio nuevo:

```text
tests/Feature/MfaTopesDeIntentosTest.php
resources/views/vendor/muni-mfa/layout.blade.php
```

Verificación:

```bash
git diff --check
git status --short
git diff --name-status
```

Salida esperada: solo la modificación de la prueba concurrente y la eliminación del layout.

Los commits nuevos deben usar tipos permitidos por `AGENTS.md`; nunca usar `test:`:

```text
fix(mfa): comparte el prefijo efectivo en la ráfaga
fix(ci): retira el layout MFA fuera de alcance
```

No crear ni modificar `log.txt`; si una bitácora externa registra commits, debe usar esos asuntos válidos.

## Fuera de alcance

- `app/`, salvo lectura diagnóstica.
- `resources/views/vendor/muni-mfa/layout.blade.php` como código de producción: debe eliminarse, no recrearse.
- Código del paquete `vendor/muni-graneros/laravel-muni-mfa`.
- `composer.json`, `composer.lock`, `Dockerfile` y `.github/`.
- Cambiar `RateLimiter::hit()` o implementar un limitador nuevo.
- Debilitar o eliminar la prueba del manifiesto para ocultar el desfase del paquete.
- Reescribir commits históricos existentes sin autorización.
- Push, PR, merge y despliegue.
- Lectura o modificación de `.env`, llaves, certificados, `auth.json`, archivos SOPS o cualquier credencial.

PLAN_LISTO
# Plan: estabilizar CI del PR #254 sin ampliar el alcance

## Diagnóstico

- `sesion` no está instalado. Git está limpio en `bugfix/minimax-cve-2026-10-27`, con cuatro commits locales adelantados respecto de `origin`.
- La corrección de capturas ya está aplicada: `tests/Feature/CapturasDelManualTest.php:35-48` exige importar y llamar `sembrarCodigoMfa`; `e2e/manual/capturas.spec.ts:3-4,40-43` cumple ese contrato.
- La prueba concurrente todavía captura el prefijo desde configuración en `tests/Feature/MfaTopesDeIntentosTest.php:119-121`, no desde el store efectivo. Además, el hijo cambia configuración después de arrancar el `RedisManager` (`:137-149`), por lo que puede conservar otra configuración.
- `Cache::store('redis')->getPrefix()` es una API disponible: Laravel delega el método al `RedisStore` (`vendor/laravel/framework/src/Illuminate/Cache/Repository.php:1080-1086`; `RedisStore.php:461-474`).
- La prueba del manifiesto ya evita la redirección MFA y siembra la huella correctamente (`tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php:59-93`).
- El helper E2E ya escribe mediante SQL crudo y `CodigoPendiente::huella` (`e2e/tests/tinker.ts:42-55`), necesario porque `two_factor_code` no es fillable y tiene cast `hashed` (`app/Models/User.php:139-170`).
- `resources/views/vendor/muni-mfa/layout.blade.php:1` es una copia de producción fuera del alcance. El layout del paquete no contiene el manifiesto (`vendor/muni-graneros/laravel-muni-mfa/resources/views/layout.blade.php:14-23`).

## Patrones de diseño (Refactoring Guru)

**No**. Son correcciones locales de pruebas y helpers sobre APIs existentes; introducir un patrón añadiría abstracción sin resolver una variación estructural.

## Cambios al plan

La combinación “CI completo verde” y “no tocar el layout/producto” es imposible con la versión fijada del paquete: el test del manifiesto exige contenido que solo aporta la vista publicada localmente. Por ello se elimina esa vista del entregable y el comportamiento del manifiesto MFA queda fuera de este plan, para un cambio separado de producto o del paquete.

Las tareas 1, 3 y 4 ya cumplidas se conservan sin reimplementarlas. Solo se reescribe la tarea repetida del prefijo Redis.

## Tarea 1: conservar el contrato de capturas MFA

Archivos: no modificar; conservar:

- `tests/Feature/CapturasDelManualTest.php`
- `e2e/manual/capturas.spec.ts`

El test completo que debe permanecer es:

```php
it('el spec pasa el segundo factor antes de capturar, como los otros specs de e2e', function () {
    $spec = specDeCapturasDelManual();

    expect($spec)->toContain("url().includes('/verificar-mfa')")
        ->and($spec)->toContain('input.muni-otp')
        ->and($spec)->toMatch('/import\s*\{[^}]*\bsembrarCodigoMfa\b[^}]*\}\s*from\s*[\'"]\.\.\/tests\/tinker[\'"]/s')
        ->and($spec)->toMatch('/^\s*(?:await\s+)?sembrarCodigoMfa\(\s*email\s*,\s*CODIGO_MFA_DE_PRUEBA\s*\)\s*;/m');
});
```

Verificación:

```bash
./vendor/bin/pest tests/Feature/CapturasDelManualTest.php --filter='el spec pasa el segundo factor'
```

Salida esperada:

```text
PASS  Tests\Feature\CapturasDelManualTest
Tests: 1 passed
```

Criterios de aceptación:

- La importación apunta exactamente a `../tests/tinker`.
- La llamada contiene `email` y `CODIGO_MFA_DE_PRUEBA`.
- No se restaura la búsqueda obsoleta de `enLaAplicacion(`.

## Tarea 2: hacer que los hijos usen exactamente el Redis del padre

Archivo a modificar:

- `tests/Feature/MfaTopesDeIntentosTest.php:104-227`

No cambiar las aserciones finales `range(1, $procesos)` ni el incremento total.

En el padre, sustituir las líneas de configuración por:

```php
$store = Cache::store('redis');
$limiter = new RedisRateLimiter($store);
$procesos = 8;
$clave = 'mfa:concurrencia:'.$this->usuario->getKey().':'.bin2hex(random_bytes(8));
$basePath = base_path();
$script = tempnam(sys_get_temp_dir(), 'mfa-concurrencia-');

$prefijoCache = (string) $store->getPrefix();
$prefijoRedis = (string) config('database.redis.options.prefix', '');
$conexionCache = (string) config('cache.stores.redis.connection', 'cache');
```

El script hijo debe aplicar la configuración y recrear las instancias en este orden exacto, antes de construir `RateLimiter`:

```php
$app = require $basePath.'/bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

config()->set('cache.prefix', $prefijoCache);
config()->set('database.redis.options.prefix', $prefijoRedis);
config()->set('cache.stores.redis.connection', $conexionCache);

app()->forgetInstance('redis');
Illuminate\Support\Facades\Cache::forgetDriver('redis');

$store = Illuminate\Support\Facades\Cache::store('redis');

if ((string) $store->getPrefix() !== $prefijoCache) {
    fwrite(STDERR, "prefijo Redis distinto al padre\n");
    exit(2);
}

$limiter = new Illuminate\Cache\RateLimiter($store);
```

El hijo debe conservar estos contratos de salida:

```php
if ($modo === 'leer') {
    fwrite(STDOUT, 'MFA-ATTEMPTS:'.$limiter->attempts($clave)."\n");
} else {
    fwrite(STDOUT, 'MFA-HIT:'.$limiter->hit($clave, 60)."\n");
}
```

La prueba completa debe conservar esta secuencia:

```php
$limiter->hit($clave, 60);
$inicial = (int) $limiter->attempts($clave);

$control = Process::path($basePath)
    ->timeout(60)
    ->command(['php', $script, $basePath, $clave, $prefijoCache, $prefijoRedis, $conexionCache, 'leer'])
    ->run();

expect($control->successful())->toBeTrue(
    'el hijo de control no pudo leer el contador: '.$control->errorOutput()
);

preg_match('/MFA-ATTEMPTS:(\d+)/', $control->output(), $lectura);

expect((int) ($lectura[1] ?? -1))->toBe(
    $inicial,
    "el hijo no ve el contador del padre (prefijo «{$prefijoCache}»)"
);

$resultados = Process::pool(function (Pool $pool) use (
    $script,
    $basePath,
    $clave,
    $prefijoCache,
    $prefijoRedis,
    $conexionCache,
    $procesos
): void {
    for ($i = 0; $i < $procesos; $i++) {
        $pool->as((string) $i)
            ->path($basePath)
            ->timeout(60)
            ->command(['php', $script, $basePath, $clave, $prefijoCache, $prefijoRedis, $conexionCache]);
    }
})->run();

expect($resultados->successful())->toBeTrue()
    ->and($resultados->failed())->toBeFalse()
    ->and($resultados->collect())->toHaveCount($procesos);

$valores = $resultados->collect()
    ->map(function ($resultado): int {
        preg_match('/MFA-HIT:(\d+)/', $resultado->output(), $coincidencia);

        return (int) ($coincidencia[1] ?? -1);
    })
    ->sort()
    ->values()
    ->all();

expect(array_map(fn (int $valor): int => $valor - $inicial, $valores))
    ->toBe(range(1, $procesos))
    ->and((int) $limiter->attempts($clave) - $inicial)
    ->toBe($procesos);
```

TDD:

1. Ejecutar primero con la captura antigua basada en `config('cache.stores.redis.prefix')`.
2. Debe fallar el control con el mensaje `el hijo no ve el contador del padre`.
3. Aplicar la captura mediante `Cache::store('redis')->getPrefix()`.
4. Recrear `redis` antes de `Cache::store('redis')`.
5. Ejecutar de nuevo.

Verificación paralela:

```bash
php -d memory_limit=1G ./vendor/bin/pest --parallel --processes=4 tests/Feature/MfaTopesDeIntentosTest.php --filter='incrementa el limitador MFA'
```

Verificación serial:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaTopesDeIntentosTest.php --filter='incrementa el limitador MFA'
```

Salida esperada:

```text
PASS  Tests\Feature\MfaTopesDeIntentosTest
Tests: 1 passed
```

Criterios de aceptación:

- El prefijo del padre proviene literalmente de `Cache::store('redis')->getPrefix()`.
- El hijo ejecuta `app()->forgetInstance('redis')` y `Cache::forgetDriver('redis')` antes de crear el limitador.
- El hijo de control lee el contador creado por el padre.
- Los ocho resultados son `1..8` relativos al contador inicial.
- El contador final aumenta exactamente en ocho.
- No se relajan las aserciones de atomicidad.

## Tarea 3: retirar el override de layout fuera de alcance

Archivo a eliminar del entregable:

- `resources/views/vendor/muni-mfa/layout.blade.php`

No crear otro layout ni mover esta lógica a `app/`, `resources/views/` o al paquete.

Conservar sin cambios la corrección ya aplicada en:

- `tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php:59-93`

La prueba de esta tarea es estructural:

```bash
test ! -e resources/views/vendor/muni-mfa/layout.blade.php
```

Salida esperada: código `0` y ninguna salida.

Criterios de aceptación:

- El archivo no aparece en `git diff --name-status`.
- No se modifica código de producción para compensar su eliminación.
- El manifiesto de `/verificar-mfa` queda documentado como trabajo separado, no se oculta debilitando el test.

## Tarea 4: conservar la siembra HMAC del helper E2E

Archivo: no modificar; conservar:

- `e2e/tests/tinker.ts:42-55`
- `e2e/tests/auth.setup.ts:32-48`

La escritura crítica debe seguir siendo exactamente equivalente a:

```php
DB::table($u->getTable())
    ->where($u->getKeyName(), $u->getKey())
    ->update([
        'two_factor_code' => CodigoPendiente::huella($u, $codigo),
        'two_factor_expires_at' => now()->addMinutes(10)->toDateTimeString(),
    ]);
```

Y debe conservar:

```php
RateLimiter::clear(CodigoPendiente::claveDeFallos($u));
```

Verificación:

```bash
cd e2e && npx playwright test --project=setup --retries=0
```

Salida esperada:

```text
1 passed
```

Verificación del consumidor:

```bash
cd e2e && npx playwright test tests/auth-anillo-de-foco.spec.ts --retries=0
```

Salida esperada:

```text
passed
```

Criterios de aceptación:

- No se usa `$u->update([...])`.
- No se escribe el código en claro.
- No se usa el cast `hashed` para guardar la huella.
- `auth.setup.ts` llega a `/admin`, `/dashboard` o `/consola` sin agotar `waitForURL`.

## Tarea 5: cierre y commits válidos

Archivos permitidos en el cambio nuevo:

```text
tests/Feature/MfaTopesDeIntentosTest.php
resources/views/vendor/muni-mfa/layout.blade.php
```

Verificación:

```bash
git diff --check
git status --short
git diff --name-status
```

Salida esperada: solo la modificación de la prueba concurrente y la eliminación del layout.

Los commits nuevos deben usar tipos permitidos por `AGENTS.md`; nunca usar `test:`:

```text
fix(mfa): comparte el prefijo efectivo en la ráfaga
fix(ci): retira el layout MFA fuera de alcance
```

No crear ni modificar `log.txt`; si una bitácora externa registra commits, debe usar esos asuntos válidos.

## Fuera de alcance

- `app/`, salvo lectura diagnóstica.
- `resources/views/vendor/muni-mfa/layout.blade.php` como código de producción: debe eliminarse, no recrearse.
- Código del paquete `vendor/muni-graneros/laravel-muni-mfa`.
- `composer.json`, `composer.lock`, `Dockerfile` y `.github/`.
- Cambiar `RateLimiter::hit()` o implementar un limitador nuevo.
- Debilitar o eliminar la prueba del manifiesto para ocultar el desfase del paquete.
- Reescribir commits históricos existentes sin autorización.
- Push, PR, merge y despliegue.
- Lectura o modificación de `.env`, llaves, certificados, `auth.json`, archivos SOPS o cualquier credencial.

PLAN_LISTO
