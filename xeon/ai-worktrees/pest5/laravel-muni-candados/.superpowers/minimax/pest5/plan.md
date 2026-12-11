## Diagnóstico

- El único cambio local es `composer.json`: el requisito pasó de `^4.0` a `"^4.0 || ^5.0"` en `composer.json:12-16`. Debe conservarse exactamente ese rango porque Pest es una dependencia de ejecución del paquete, no sólo de desarrollo.
- `composer.lock` está ignorado deliberadamente en `.gitignore:1-4`; por tanto, `composer update` actualizará el entorno local, pero el lock no debe añadirse al commit.
- El entorno ya resuelto contiene Pest `5.3.7` y PHPUnit `13.4.7`. Pest 5 exige PHPUnit 13 en `vendor/pestphp/pest/composer.json:20-28`, mientras Testbench acepta PHPUnit 11, 12 o 13 en `vendor/orchestra/testbench/composer.json:23-34`.
- La integración más sensible usa `test()` y `Pest\Support\HigherOrderTapProxy::$target` en `src/Candado.php:78-87`. Pest 5.3.7 mantiene ese contrato en `vendor/pestphp/pest/src/Functions.php:106-120` y `vendor/pestphp/pest/src/Support/HigherOrderTapProxy.php:13-18`; no hay una incompatibilidad concreta que justifique modificar `src/`.
- Las expectativas `toThrow()` utilizadas por la suite siguen teniendo una firma compatible en `vendor/pestphp/pest/src/Mixins/Expectation.php:812-818`.
- La configuración asigna Testbench a `Adopcion/` y `Candados/`, la fixture negativa a `NoCumple/`, y deja `Unit/` sobre PHPUnit puro en `tests/Pest.php:8-20`. Pest 5 descubre correctamente 132 casos.
- PHPStan ya está fijado en nivel 8, sobre `src/` y sin baseline, en `phpstan.neon:1-8`. Pint usa el preset Laravel en `pint.json:1-3`.
- `make check` ya ejecuta Pint, PHPStan y la suite completa, en ese orden, según `Makefile:6-18`.
- El CI versionado cubre PHP 8.4 y 8.5 en `.github/workflows/ci.yml:29-35`; la comprobación solicitada sobre PHP 8.6 será una validación local con la imagen existente `php86-eval/app-test:86`, no una ampliación de la matriz.
- Existe también la imagen local de pruebas `pest-ciaudit-php85:latest` para PHP 8.5.
- No hay archivo versionado o no ignorado de crítica/revisión anterior que corregir.
- No se ejecutó la suite completa durante esta investigación: `~/bin/carga-segura` no puede crear su log bajo el sandbox arquitectónico de sólo lectura. Tampoco se eludió el wrapper. La fase de implementación debe ejecutar los comandos indicados abajo.
- PHPUnit 13 depreca `--do-not-cache-result`; no debe incorporarse ese flag a scripts ni documentación. Los comandos de verificación no lo usarán.

## Patrones de diseño (Refactoring Guru)

**No**. Es una ampliación de compatibilidad de dependencias y una verificación de matriz; no introduce colaboración nueva entre objetos ni amerita un patrón de diseño.

## Tarea 1: Resolver Pest 5/PHPUnit 13 y verificar PHP 8.5 y 8.6

### Archivos exactos

Modificar únicamente:

- `composer.json`

No crear archivos.

Archivos generados localmente pero no versionados:

- `composer.lock`
- `vendor/`

No modificar:

- `src/**`
- `tests/**`
- `.github/workflows/ci.yml`
- `phpunit.xml`
- `phpstan.neon`
- `pint.json`
- `Makefile`

### Cambio exacto

En `composer.json`, conservar exactamente:

```json
"pestphp/pest": "^4.0 || ^5.0"
```

No mover Pest a `require-dev`, no subir el mínimo a `^5.0`, no añadir un requisito directo de PHPUnit y no modificar restricciones de otros paquetes.

No hay firmas PHP, SQL, expresiones regulares ni configuración adicional que cambiar. La resolución de Composer debe seleccionar Pest 5 y, transitivamente, PHPUnit 13 sin alterar los contratos del paquete.

### Test completo (TDD)

No crear un test que afirme que siempre se ejecuta Pest 5: eso rompería deliberadamente a consumidores que resuelvan la rama `^4.0`. La prueba funcional completa ya existente que registra la adopción real es `tests/Adopcion/TodosTest.php`; debe permanecer exactamente así:

```php
<?php

declare(strict_types=1);

use Muni\Candados\Candados;

/*
 * La adopción tal cual la escribe un sistema del ecosistema: una línea.
 *
 * Corre sobre la aplicación de mentira que CUMPLE (tests/Fixtures/Cumple y el
 * TestCase que la arma), con los valores por omisión de cada candado —los
 * mismos que usan los sistemas generados desde el scaffold—, así que todo lo
 * que registra tiene que quedar en verde y sin un solo test omitido. La
 * contraprueba de cada candado está en tests/Candados y tests/NoCumple.
 */
Candados::todos();
```

El ciclo TDD de esta tarea es de resolución:

1. Con el requisito anterior `^4.0`, Composer no puede satisfacer una actualización forzada a Pest 5.
2. Con `^4.0 || ^5.0`, Composer debe resolver Pest 5/PHPUnit 13.
3. Los 132 casos existentes deben pasar sin modificar comportamiento ni añadir pruebas condicionadas por versión.

### Verificación exacta en PHP 8.5

Desde la raíz del repo:

```bash
~/bin/carga-segura docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_HOME=/tmp/composer \
  -e XDEBUG_MODE=off \
  -v "$PWD:/app" \
  -w /app \
  --entrypoint /bin/sh \
  pest-ciaudit-php85:latest \
  -lc '
php -r '\''
if (PHP_VERSION_ID < 80500 || PHP_VERSION_ID >= 80600) {
    fwrite(STDERR, "Se esperaba PHP 8.5.x, se obtuvo ".PHP_VERSION.PHP_EOL);
    exit(1);
}
echo "PHP_SERIE=8.5".PHP_EOL;
'\''
composer update --no-interaction --prefer-dist --no-progress
php -r '\''
require "vendor/autoload.php";

$esperadas = [
    "pestphp/pest" => 5,
    "phpunit/phpunit" => 13,
];

foreach ($esperadas as $paquete => $major) {
    $version = Composer\InstalledVersions::getVersion($paquete);

    if ($version === null || (int) strtok($version, ".") !== $major) {
        fwrite(STDERR, "{$paquete}: versión inesperada ".($version ?? "ausente").PHP_EOL);
        exit(1);
    }

    echo "{$paquete} {$version}".PHP_EOL;
}
'\''
php -r '\''
$composer = json_decode(
    file_get_contents("composer.json"),
    true,
    512,
    JSON_THROW_ON_ERROR,
);
$actual = $composer["require"]["pestphp/pest"] ?? null;
$esperado = "^4.0 || ^5.0";

if ($actual !== $esperado) {
    fwrite(STDERR, "Rango inesperado: ".var_export($actual, true).PHP_EOL);
    exit(1);
}

echo "RANGO_PEST={$actual}".PHP_EOL;
'\''
make check
'
```

Salida esperada relevante:

```text
PHP_SERIE=8.5
pestphp/pest 5...
phpunit/phpunit 13...
RANGO_PEST=^4.0 || ^5.0
```

Además:

- Composer termina con código 0.
- Pint muestra `PASS`.
- PHPStan muestra `[OK] No errors`.
- Pest informa `132 passed`, sin fallos, errores, tests omitidos ni riesgosos.

### Verificación exacta en PHP 8.6

Reutilizando el lock ignorado producido en PHP 8.5:

```bash
~/bin/carga-segura docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_HOME=/tmp/composer \
  -e XDEBUG_MODE=off \
  -v "$PWD:/app" \
  -w /app \
  --entrypoint /bin/sh \
  php86-eval/app-test:86 \
  -lc '
php -r '\''
if (PHP_VERSION_ID < 80600 || PHP_VERSION_ID >= 80700) {
    fwrite(STDERR, "Se esperaba PHP 8.6.x, se obtuvo ".PHP_VERSION.PHP_EOL);
    exit(1);
}
echo "PHP_SERIE=8.6".PHP_EOL;
'\''
composer install --no-interaction --prefer-dist --no-progress
php -r '\''
require "vendor/autoload.php";

$esperadas = [
    "pestphp/pest" => 5,
    "phpunit/phpunit" => 13,
];

foreach ($esperadas as $paquete => $major) {
    $version = Composer\InstalledVersions::getVersion($paquete);

    if ($version === null || (int) strtok($version, ".") !== $major) {
        fwrite(STDERR, "{$paquete}: versión inesperada ".($version ?? "ausente").PHP_EOL);
        exit(1);
    }

    echo "{$paquete} {$version}".PHP_EOL;
}
'\''
make check
'
```

Salida esperada relevante:

```text
PHP_SERIE=8.6
pestphp/pest 5...
phpunit/phpunit 13...
```

Además:

- `composer install` termina con código 0 y no informa incompatibilidades de plataforma.
- Pint muestra `PASS`.
- PHPStan muestra `[OK] No errors`.
- Pest informa `132 passed`, sin fallos, errores, tests omitidos ni riesgosos.

### Verificación final del diff

Ejecutar:

```bash
composer validate --strict --no-interaction
git diff --check
git status --short --untracked-files=all
git diff -- composer.json
```

Salida esperada:

- `composer validate`: `./composer.json is valid`.
- `git diff --check`: sin salida.
- `git status`: únicamente ` M composer.json`.
- El diff de `composer.json` contiene una sola sustitución:

```diff
-        "pestphp/pest": "^4.0"
+        "pestphp/pest": "^4.0 || ^5.0"
```

`composer.lock` y `vendor/` no deben aparecer porque están ignorados.

### Criterios de aceptación

- `composer.json` conserva exactamente `^4.0 || ^5.0`.
- La resolución efectiva usa Pest 5.x y PHPUnit 13.x.
- Los 132 tests pasan tanto en PHP 8.5 como en PHP 8.6.
- Pint y PHPStan nivel 8 pasan en ambos entornos.
- No aparecen warnings de incompatibilidad de plataforma.
- No se modifica código de producción, fixtures, tests, configuración de calidad o CI.
- El diff versionable es sólo la línea de `composer.json`.
- El diff total queda ampliamente por debajo de 20 KB.

## Fuera de alcance

- Subir el mínimo a Pest 5 o eliminar compatibilidad declarada con Pest 4.
- Añadir `phpunit/phpunit` como dependencia directa.
- Cambiar restricciones de Laravel, Filament, Testbench, Larastan, PHPStan, Pint o cualquier otro paquete.
- Versionar `composer.lock` o contenido de `vendor/`.
- Cambiar `src/**`, `tests/**` o el comportamiento de los candados.
- Añadir compatibilidad condicional por versión cuando no existe una falla reproducible.
- Ampliar la matriz permanente de GitHub Actions a PHP 8.6.
- Cambiar el mínimo de PHP `^8.4`.
- Modificar changelog, documentación, hooks, imágenes Docker o configuración de Composer ajena al rango de Pest.

PLAN_LISTO
## Diagnóstico

- El único cambio local es `composer.json`: el requisito pasó de `^4.0` a `"^4.0 || ^5.0"` en `composer.json:12-16`. Debe conservarse exactamente ese rango porque Pest es una dependencia de ejecución del paquete, no sólo de desarrollo.
- `composer.lock` está ignorado deliberadamente en `.gitignore:1-4`; por tanto, `composer update` actualizará el entorno local, pero el lock no debe añadirse al commit.
- El entorno ya resuelto contiene Pest `5.3.7` y PHPUnit `13.4.7`. Pest 5 exige PHPUnit 13 en `vendor/pestphp/pest/composer.json:20-28`, mientras Testbench acepta PHPUnit 11, 12 o 13 en `vendor/orchestra/testbench/composer.json:23-34`.
- La integración más sensible usa `test()` y `Pest\Support\HigherOrderTapProxy::$target` en `src/Candado.php:78-87`. Pest 5.3.7 mantiene ese contrato en `vendor/pestphp/pest/src/Functions.php:106-120` y `vendor/pestphp/pest/src/Support/HigherOrderTapProxy.php:13-18`; no hay una incompatibilidad concreta que justifique modificar `src/`.
- Las expectativas `toThrow()` utilizadas por la suite siguen teniendo una firma compatible en `vendor/pestphp/pest/src/Mixins/Expectation.php:812-818`.
- La configuración asigna Testbench a `Adopcion/` y `Candados/`, la fixture negativa a `NoCumple/`, y deja `Unit/` sobre PHPUnit puro en `tests/Pest.php:8-20`. Pest 5 descubre correctamente 132 casos.
- PHPStan ya está fijado en nivel 8, sobre `src/` y sin baseline, en `phpstan.neon:1-8`. Pint usa el preset Laravel en `pint.json:1-3`.
- `make check` ya ejecuta Pint, PHPStan y la suite completa, en ese orden, según `Makefile:6-18`.
- El CI versionado cubre PHP 8.4 y 8.5 en `.github/workflows/ci.yml:29-35`; la comprobación solicitada sobre PHP 8.6 será una validación local con la imagen existente `php86-eval/app-test:86`, no una ampliación de la matriz.
- Existe también la imagen local de pruebas `pest-ciaudit-php85:latest` para PHP 8.5.
- No hay archivo versionado o no ignorado de crítica/revisión anterior que corregir.
- No se ejecutó la suite completa durante esta investigación: `~/bin/carga-segura` no puede crear su log bajo el sandbox arquitectónico de sólo lectura. Tampoco se eludió el wrapper. La fase de implementación debe ejecutar los comandos indicados abajo.
- PHPUnit 13 depreca `--do-not-cache-result`; no debe incorporarse ese flag a scripts ni documentación. Los comandos de verificación no lo usarán.

## Patrones de diseño (Refactoring Guru)

**No**. Es una ampliación de compatibilidad de dependencias y una verificación de matriz; no introduce colaboración nueva entre objetos ni amerita un patrón de diseño.

## Tarea 1: Resolver Pest 5/PHPUnit 13 y verificar PHP 8.5 y 8.6

### Archivos exactos

Modificar únicamente:

- `composer.json`

No crear archivos.

Archivos generados localmente pero no versionados:

- `composer.lock`
- `vendor/`

No modificar:

- `src/**`
- `tests/**`
- `.github/workflows/ci.yml`
- `phpunit.xml`
- `phpstan.neon`
- `pint.json`
- `Makefile`

### Cambio exacto

En `composer.json`, conservar exactamente:

```json
"pestphp/pest": "^4.0 || ^5.0"
```

No mover Pest a `require-dev`, no subir el mínimo a `^5.0`, no añadir un requisito directo de PHPUnit y no modificar restricciones de otros paquetes.

No hay firmas PHP, SQL, expresiones regulares ni configuración adicional que cambiar. La resolución de Composer debe seleccionar Pest 5 y, transitivamente, PHPUnit 13 sin alterar los contratos del paquete.

### Test completo (TDD)

No crear un test que afirme que siempre se ejecuta Pest 5: eso rompería deliberadamente a consumidores que resuelvan la rama `^4.0`. La prueba funcional completa ya existente que registra la adopción real es `tests/Adopcion/TodosTest.php`; debe permanecer exactamente así:

```php
<?php

declare(strict_types=1);

use Muni\Candados\Candados;

/*
 * La adopción tal cual la escribe un sistema del ecosistema: una línea.
 *
 * Corre sobre la aplicación de mentira que CUMPLE (tests/Fixtures/Cumple y el
 * TestCase que la arma), con los valores por omisión de cada candado —los
 * mismos que usan los sistemas generados desde el scaffold—, así que todo lo
 * que registra tiene que quedar en verde y sin un solo test omitido. La
 * contraprueba de cada candado está en tests/Candados y tests/NoCumple.
 */
Candados::todos();
```

El ciclo TDD de esta tarea es de resolución:

1. Con el requisito anterior `^4.0`, Composer no puede satisfacer una actualización forzada a Pest 5.
2. Con `^4.0 || ^5.0`, Composer debe resolver Pest 5/PHPUnit 13.
3. Los 132 casos existentes deben pasar sin modificar comportamiento ni añadir pruebas condicionadas por versión.

### Verificación exacta en PHP 8.5

Desde la raíz del repo:

```bash
~/bin/carga-segura docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_HOME=/tmp/composer \
  -e XDEBUG_MODE=off \
  -v "$PWD:/app" \
  -w /app \
  --entrypoint /bin/sh \
  pest-ciaudit-php85:latest \
  -lc '
php -r '\''
if (PHP_VERSION_ID < 80500 || PHP_VERSION_ID >= 80600) {
    fwrite(STDERR, "Se esperaba PHP 8.5.x, se obtuvo ".PHP_VERSION.PHP_EOL);
    exit(1);
}
echo "PHP_SERIE=8.5".PHP_EOL;
'\''
composer update --no-interaction --prefer-dist --no-progress
php -r '\''
require "vendor/autoload.php";

$esperadas = [
    "pestphp/pest" => 5,
    "phpunit/phpunit" => 13,
];

foreach ($esperadas as $paquete => $major) {
    $version = Composer\InstalledVersions::getVersion($paquete);

    if ($version === null || (int) strtok($version, ".") !== $major) {
        fwrite(STDERR, "{$paquete}: versión inesperada ".($version ?? "ausente").PHP_EOL);
        exit(1);
    }

    echo "{$paquete} {$version}".PHP_EOL;
}
'\''
php -r '\''
$composer = json_decode(
    file_get_contents("composer.json"),
    true,
    512,
    JSON_THROW_ON_ERROR,
);
$actual = $composer["require"]["pestphp/pest"] ?? null;
$esperado = "^4.0 || ^5.0";

if ($actual !== $esperado) {
    fwrite(STDERR, "Rango inesperado: ".var_export($actual, true).PHP_EOL);
    exit(1);
}

echo "RANGO_PEST={$actual}".PHP_EOL;
'\''
make check
'
```

Salida esperada relevante:

```text
PHP_SERIE=8.5
pestphp/pest 5...
phpunit/phpunit 13...
RANGO_PEST=^4.0 || ^5.0
```

Además:

- Composer termina con código 0.
- Pint muestra `PASS`.
- PHPStan muestra `[OK] No errors`.
- Pest informa `132 passed`, sin fallos, errores, tests omitidos ni riesgosos.

### Verificación exacta en PHP 8.6

Reutilizando el lock ignorado producido en PHP 8.5:

```bash
~/bin/carga-segura docker run --rm \
  --user "$(id -u):$(id -g)" \
  -e COMPOSER_HOME=/tmp/composer \
  -e XDEBUG_MODE=off \
  -v "$PWD:/app" \
  -w /app \
  --entrypoint /bin/sh \
  php86-eval/app-test:86 \
  -lc '
php -r '\''
if (PHP_VERSION_ID < 80600 || PHP_VERSION_ID >= 80700) {
    fwrite(STDERR, "Se esperaba PHP 8.6.x, se obtuvo ".PHP_VERSION.PHP_EOL);
    exit(1);
}
echo "PHP_SERIE=8.6".PHP_EOL;
'\''
composer install --no-interaction --prefer-dist --no-progress
php -r '\''
require "vendor/autoload.php";

$esperadas = [
    "pestphp/pest" => 5,
    "phpunit/phpunit" => 13,
];

foreach ($esperadas as $paquete => $major) {
    $version = Composer\InstalledVersions::getVersion($paquete);

    if ($version === null || (int) strtok($version, ".") !== $major) {
        fwrite(STDERR, "{$paquete}: versión inesperada ".($version ?? "ausente").PHP_EOL);
        exit(1);
    }

    echo "{$paquete} {$version}".PHP_EOL;
}
'\''
make check
'
```

Salida esperada relevante:

```text
PHP_SERIE=8.6
pestphp/pest 5...
phpunit/phpunit 13...
```

Además:

- `composer install` termina con código 0 y no informa incompatibilidades de plataforma.
- Pint muestra `PASS`.
- PHPStan muestra `[OK] No errors`.
- Pest informa `132 passed`, sin fallos, errores, tests omitidos ni riesgosos.

### Verificación final del diff

Ejecutar:

```bash
composer validate --strict --no-interaction
git diff --check
git status --short --untracked-files=all
git diff -- composer.json
```

Salida esperada:

- `composer validate`: `./composer.json is valid`.
- `git diff --check`: sin salida.
- `git status`: únicamente ` M composer.json`.
- El diff de `composer.json` contiene una sola sustitución:

```diff
-        "pestphp/pest": "^4.0"
+        "pestphp/pest": "^4.0 || ^5.0"
```

`composer.lock` y `vendor/` no deben aparecer porque están ignorados.

### Criterios de aceptación

- `composer.json` conserva exactamente `^4.0 || ^5.0`.
- La resolución efectiva usa Pest 5.x y PHPUnit 13.x.
- Los 132 tests pasan tanto en PHP 8.5 como en PHP 8.6.
- Pint y PHPStan nivel 8 pasan en ambos entornos.
- No aparecen warnings de incompatibilidad de plataforma.
- No se modifica código de producción, fixtures, tests, configuración de calidad o CI.
- El diff versionable es sólo la línea de `composer.json`.
- El diff total queda ampliamente por debajo de 20 KB.

## Fuera de alcance

- Subir el mínimo a Pest 5 o eliminar compatibilidad declarada con Pest 4.
- Añadir `phpunit/phpunit` como dependencia directa.
- Cambiar restricciones de Laravel, Filament, Testbench, Larastan, PHPStan, Pint o cualquier otro paquete.
- Versionar `composer.lock` o contenido de `vendor/`.
- Cambiar `src/**`, `tests/**` o el comportamiento de los candados.
- Añadir compatibilidad condicional por versión cuando no existe una falla reproducible.
- Ampliar la matriz permanente de GitHub Actions a PHP 8.6.
- Cambiar el mínimo de PHP `^8.4`.
- Modificar changelog, documentación, hooks, imágenes Docker o configuración de Composer ajena al rango de Pest.

PLAN_LISTO
