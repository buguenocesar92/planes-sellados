## Diagnóstico

- El provider ejecuta `protegerLivewire()` durante `boot()` en `src/MuniAccesoServiceProvider.php:46-48`.
- La protección persistente del segundo factor está separada y correcta en `src/MuniAccesoServiceProvider.php:81-89`; no debe tocarse.
- La subida temporal se reconstruye en `src/MuniAccesoServiceProvider.php:105-114`. El contrato real de Livewire v4.4.8 es:
  - `middleware => null` en `vendor/livewire/livewire/config/livewire.php:131-136`.
  - Si queda vacío, `FileUploadConfiguration::middleware()` devuelve `throttle:60,1` en `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadConfiguration.php:102-105`.
  - `FileUploadController` antepone `web` y usa esa configuración en `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadController.php:13-24`.
- `tests/CableadoTest.php:65-72` solo comprueba que existan `auth` y `mfa` en la configuración; no verifica la lista efectiva de la ruta `livewire.upload-file`.
- `tests/Http/SubidaLivewireTest.php:23-47` comprueba el throttle configurado, pero tampoco verifica el middleware resuelto por la ruta.
- `tests/Candados/CandadosDeAccesoTest.php:17` solo instala la batería. Los tres casos de endpoint real están definidos en `src/Candados/CandadosDeAcceso.php:468-492`.
- La ejecución local SQLite de esos casos no reprodujo fallos de aserción en este checkout: 8 casos y 11 aserciones. Pest generó warnings porque intentó escribir su caché bajo `vendor/`, bloqueado por el sandbox de solo lectura. No se debe considerar ese warning un fallo funcional.
- No existe archivo versionado de crítica/revisión previa.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección de composición y normalización de configuración de middleware; introducir un patrón de diseño aumentaría la superficie del cambio sin aportar una abstracción útil.

## Tarea 1: Añadir regresión sobre la ruta real de subida

**Archivos**

- Modificar `tests/Http/SubidaLivewireTest.php`.
- No modificar `tests/Candados/CandadosDeAccesoTest.php` ni `src/Candados/CandadosDeAcceso.php`.

**Qué cambiar**

Añadir:

```php
use Illuminate\Support\Facades\Route;
```

Añadir este test completo después del primer test existente:

```php
it('la ruta real de subida conserva web, throttle propio, auth y mfa', function () {
    $ruta = Route::getRoutes()->getByName('livewire.upload-file');

    if ($ruta === null) {
        throw new RuntimeException('No existe la ruta livewire.upload-file');
    }

    expect($ruta->gatherMiddleware())->toBe([
        'web',
        'throttle:60,1,subida-livewire',
        'auth',
        'mfa',
    ]);
});
```

La prueba debe verificar la lista cruda efectiva de la ruta, no únicamente `config()`. El orden contractual es `web`, throttle con prefijo propio, `auth`, `mfa`.

**Comando exacto**

```bash
vendor/bin/pest tests/Http/SubidaLivewireTest.php --filter='ruta real de subida'
```

**Salida esperada antes del arreglo**

Una falla indicando que faltan `auth`/`mfa`, que el throttle no tiene `,subida-livewire`, o que el orden/lista no coincide.

**Salida esperada después del arreglo**

```text
PASS  Tests\Http\SubidaLivewireTest
Tests: 1 passed
```

**Criterios de aceptación**

- La prueba inspecciona `livewire.upload-file`.
- La lista es exactamente `['web', 'throttle:60,1,subida-livewire', 'auth', 'mfa']`.
- No se modifican los candados ni sus fixtures.
- Los tres tests existentes de `SubidaLivewireTest.php` siguen pasando.

## Tarea 2: Normalizar la configuración sin perder middleware

**Archivos**

- Modificar únicamente `src/MuniAccesoServiceProvider.php:105-114`.

**Qué cambiar**

Mantener intactos:

- `src/MuniAccesoServiceProvider.php:85-89`, middleware persistente.
- `src/MuniAccesoServiceProvider.php:116-120`, middleware de previsualización.
- Alias, rutas y candados.

Reemplazar el bloque de construcción de `$subida` por este contrato exacto:

```php
$configurado = config('livewire.temporary_file_upload.middleware');

$subida = match (true) {
    is_array($configurado) && $configurado !== [] => $configurado,
    is_string($configurado) && $configurado !== '' => [$configurado],
    default => ['throttle:60,1'],
};

$subida = array_map(
    fn (mixed $middleware): mixed => is_string($middleware)
        && preg_match('/^throttle:\d+,\d+$/', $middleware) === 1
        ? $middleware.',subida-livewire'
        : $middleware,
    $subida,
);

config()->set(
    'livewire.temporary_file_upload.middleware',
    array_values(array_unique([...$subida, 'auth', 'mfa'])),
);
```

Contratos obligatorios:

- `null` o lista vacía produce `throttle:60,1,subida-livewire`.
- `throttle:N,M` se convierte exactamente en `throttle:N,M,subida-livewire`.
- `throttle:N,M,prefijo` queda intacto.
- `throttle:nombre` queda intacto.
- `auth` y `mfa` siempre quedan presentes una sola vez.
- No cambiar nombres a clases middleware.
- No aplicar el prefijo a limitadores nombrados.
- No tocar los candados.

**Comandos exactos**

SQLite, casos afectados:

```bash
vendor/bin/pest tests/Candados/CandadosDeAccesoTest.php \
  --filter='segundo factor protege las acciones del panel'
```

Salida esperada:

```text
PASS  Tests\Candados\CandadosDeAccesoTest
Tests: 8 passed
```

Suite SQLite completa:

```bash
composer test
```

Salida esperada: todos los tests pasan, sin `FAILURES` ni errores.

Suite MariaDB:

```bash
composer test:mariadb
```

Salida esperada: todos los tests pasan y termina con el mensaje de verificación de las dos migraciones del paquete registradas en MariaDB.

Verificaciones estáticas:

```bash
composer stan
composer lint
```

Ambos comandos deben terminar con código 0.

**Criterios de aceptación**

- Los tres casos de endpoint real de `src/Candados/CandadosDeAcceso.php:468-492` pasan.
- `composer test` pasa completo sobre SQLite.
- `composer test:mariadb` pasa sobre MariaDB.
- `composer stan` y `composer lint` pasan.
- El diff permanece por debajo de 20 KB.
- El commit, si se crea, usa:

```text
fix(livewire): conserva auth y mfa en la subida temporal
```

## Fuera de alcance

- No tocar `src/Candados/CandadosDeAcceso.php`.
- No tocar `tests/Candados/CandadosDeAccesoTest.php`.
- No modificar `TwoFactorAuthentication`, `PersistentMiddleware`, `AcotarVidaDeSesion` ni `RechazarSesionRecordada`.
- No modificar configuración de autenticación, sesiones, Filament, MariaDB o Testbench.
- No cambiar el throttle de previsualización salvo que una prueba existente lo exija.
- No leer ni modificar `.env`, credenciales, llaves, certificados o archivos SOPS.
- No añadir dependencias ni crear un patrón de diseño.
- No modificar README, CHANGELOG ni workflows CI para ocultar el fallo.

PLAN_LISTO
## Diagnóstico

- El provider ejecuta `protegerLivewire()` durante `boot()` en `src/MuniAccesoServiceProvider.php:46-48`.
- La protección persistente del segundo factor está separada y correcta en `src/MuniAccesoServiceProvider.php:81-89`; no debe tocarse.
- La subida temporal se reconstruye en `src/MuniAccesoServiceProvider.php:105-114`. El contrato real de Livewire v4.4.8 es:
  - `middleware => null` en `vendor/livewire/livewire/config/livewire.php:131-136`.
  - Si queda vacío, `FileUploadConfiguration::middleware()` devuelve `throttle:60,1` en `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadConfiguration.php:102-105`.
  - `FileUploadController` antepone `web` y usa esa configuración en `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadController.php:13-24`.
- `tests/CableadoTest.php:65-72` solo comprueba que existan `auth` y `mfa` en la configuración; no verifica la lista efectiva de la ruta `livewire.upload-file`.
- `tests/Http/SubidaLivewireTest.php:23-47` comprueba el throttle configurado, pero tampoco verifica el middleware resuelto por la ruta.
- `tests/Candados/CandadosDeAccesoTest.php:17` solo instala la batería. Los tres casos de endpoint real están definidos en `src/Candados/CandadosDeAcceso.php:468-492`.
- La ejecución local SQLite de esos casos no reprodujo fallos de aserción en este checkout: 8 casos y 11 aserciones. Pest generó warnings porque intentó escribir su caché bajo `vendor/`, bloqueado por el sandbox de solo lectura. No se debe considerar ese warning un fallo funcional.
- No existe archivo versionado de crítica/revisión previa.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección de composición y normalización de configuración de middleware; introducir un patrón de diseño aumentaría la superficie del cambio sin aportar una abstracción útil.

## Tarea 1: Añadir regresión sobre la ruta real de subida

**Archivos**

- Modificar `tests/Http/SubidaLivewireTest.php`.
- No modificar `tests/Candados/CandadosDeAccesoTest.php` ni `src/Candados/CandadosDeAcceso.php`.

**Qué cambiar**

Añadir:

```php
use Illuminate\Support\Facades\Route;
```

Añadir este test completo después del primer test existente:

```php
it('la ruta real de subida conserva web, throttle propio, auth y mfa', function () {
    $ruta = Route::getRoutes()->getByName('livewire.upload-file');

    if ($ruta === null) {
        throw new RuntimeException('No existe la ruta livewire.upload-file');
    }

    expect($ruta->gatherMiddleware())->toBe([
        'web',
        'throttle:60,1,subida-livewire',
        'auth',
        'mfa',
    ]);
});
```

La prueba debe verificar la lista cruda efectiva de la ruta, no únicamente `config()`. El orden contractual es `web`, throttle con prefijo propio, `auth`, `mfa`.

**Comando exacto**

```bash
vendor/bin/pest tests/Http/SubidaLivewireTest.php --filter='ruta real de subida'
```

**Salida esperada antes del arreglo**

Una falla indicando que faltan `auth`/`mfa`, que el throttle no tiene `,subida-livewire`, o que el orden/lista no coincide.

**Salida esperada después del arreglo**

```text
PASS  Tests\Http\SubidaLivewireTest
Tests: 1 passed
```

**Criterios de aceptación**

- La prueba inspecciona `livewire.upload-file`.
- La lista es exactamente `['web', 'throttle:60,1,subida-livewire', 'auth', 'mfa']`.
- No se modifican los candados ni sus fixtures.
- Los tres tests existentes de `SubidaLivewireTest.php` siguen pasando.

## Tarea 2: Normalizar la configuración sin perder middleware

**Archivos**

- Modificar únicamente `src/MuniAccesoServiceProvider.php:105-114`.

**Qué cambiar**

Mantener intactos:

- `src/MuniAccesoServiceProvider.php:85-89`, middleware persistente.
- `src/MuniAccesoServiceProvider.php:116-120`, middleware de previsualización.
- Alias, rutas y candados.

Reemplazar el bloque de construcción de `$subida` por este contrato exacto:

```php
$configurado = config('livewire.temporary_file_upload.middleware');

$subida = match (true) {
    is_array($configurado) && $configurado !== [] => $configurado,
    is_string($configurado) && $configurado !== '' => [$configurado],
    default => ['throttle:60,1'],
};

$subida = array_map(
    fn (mixed $middleware): mixed => is_string($middleware)
        && preg_match('/^throttle:\d+,\d+$/', $middleware) === 1
        ? $middleware.',subida-livewire'
        : $middleware,
    $subida,
);

config()->set(
    'livewire.temporary_file_upload.middleware',
    array_values(array_unique([...$subida, 'auth', 'mfa'])),
);
```

Contratos obligatorios:

- `null` o lista vacía produce `throttle:60,1,subida-livewire`.
- `throttle:N,M` se convierte exactamente en `throttle:N,M,subida-livewire`.
- `throttle:N,M,prefijo` queda intacto.
- `throttle:nombre` queda intacto.
- `auth` y `mfa` siempre quedan presentes una sola vez.
- No cambiar nombres a clases middleware.
- No aplicar el prefijo a limitadores nombrados.
- No tocar los candados.

**Comandos exactos**

SQLite, casos afectados:

```bash
vendor/bin/pest tests/Candados/CandadosDeAccesoTest.php \
  --filter='segundo factor protege las acciones del panel'
```

Salida esperada:

```text
PASS  Tests\Candados\CandadosDeAccesoTest
Tests: 8 passed
```

Suite SQLite completa:

```bash
composer test
```

Salida esperada: todos los tests pasan, sin `FAILURES` ni errores.

Suite MariaDB:

```bash
composer test:mariadb
```

Salida esperada: todos los tests pasan y termina con el mensaje de verificación de las dos migraciones del paquete registradas en MariaDB.

Verificaciones estáticas:

```bash
composer stan
composer lint
```

Ambos comandos deben terminar con código 0.

**Criterios de aceptación**

- Los tres casos de endpoint real de `src/Candados/CandadosDeAcceso.php:468-492` pasan.
- `composer test` pasa completo sobre SQLite.
- `composer test:mariadb` pasa sobre MariaDB.
- `composer stan` y `composer lint` pasan.
- El diff permanece por debajo de 20 KB.
- El commit, si se crea, usa:

```text
fix(livewire): conserva auth y mfa en la subida temporal
```

## Fuera de alcance

- No tocar `src/Candados/CandadosDeAcceso.php`.
- No tocar `tests/Candados/CandadosDeAccesoTest.php`.
- No modificar `TwoFactorAuthentication`, `PersistentMiddleware`, `AcotarVidaDeSesion` ni `RechazarSesionRecordada`.
- No modificar configuración de autenticación, sesiones, Filament, MariaDB o Testbench.
- No cambiar el throttle de previsualización salvo que una prueba existente lo exija.
- No leer ni modificar `.env`, credenciales, llaves, certificados o archivos SOPS.
- No añadir dependencias ni crear un patrón de diseño.
- No modificar README, CHANGELOG ni workflows CI para ocultar el fallo.

PLAN_LISTO
