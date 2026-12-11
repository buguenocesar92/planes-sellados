# Evaluación PHP 8.6 para Hefesto (hefesto-scaffold)

Fecha: 2026-11-28. Solo lectura. Hechos generales de PHP/imágenes (no municipales); los datos de repos municipales no entran acá.

## Hechos de plataforma (mismas fuentes que el informe general)
- PHP 8.6.0 GA el 19 nov 2026: https://www.php.net/supported-versions.php y https://www.php.net/ChangeLog-8.php (8.6.0 es la entrada más reciente; sin RC/beta por encima). Último parche: 8.6.0.
- `php:8.6` y `dunglas/frankenphp:1.14.0-php8.6[-alpine]` existen (Docker Hub API: https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags?name=php8.6). FrankenPHP **v1.14.0** (2026-11-21, https://github.com/php/frankenphp/releases/tag/v1.14.0) es la primera con 8.6. Imágenes oficiales 8.6 siempre ZTS; sin mbstring ni PECL (docker-library/php `8.6/trixie/cli/Dockerfile`; notas de 1.14.0). No hice pull ni `php -m`: "no confirmado" por ejecución.

## Hefesto hoy (hefesto-scaffold, rama feature/headless-api-openapi-contract)
- Dockerfile:149 `FROM dunglas/frankenphp:1.13.1-php8.5-alpine`. Extensiones (Dockerfile:166-180): `pdo_mysql pdo_pgsql pcntl opcache redis zip gd intl pcov`. composer.json: php `^8.4`; lock platform `^8.4`.
- Versiones de lock: laravel/framework v13.30.1 (php ^8.3), filament/filament v5.11.0 (^8.2), livewire/livewire v4.4.8 (^8.1), laravel/octane v2.19.1 (^8.1.0), horizon no instalado. (CLAUDE.md del repo cita v13.20.0 y otras versiones: está desactualizado frente al lock.)

## Extensiones (README de https://github.com/mlocati/docker-php-extension-installer, release 2.13.4 del 2026-11-24, columna 8.6)
- Soportadas en 8.6: pdo_mysql, pdo_pgsql, pcntl, opcache, zip, gd, intl, mbstring.
- **Sin soporte en IPE para 8.6: redis y pcov** (celdas vacías). redis: PECL estable 6.3.0 (2025-11-06), 6.4.0RC1 (2026-11-23) https://pecl.php.net/package/redis; phpredis añadió 8.6 al CI el 2026-11-19 (PR #3013). pcov: no pude confirmar release con soporte 8.6 (no hay releases en GitHub); "no confirmado". Las notas de FrankenPHP 1.14.0 dicen que redis e imagick no tienen release para 8.6.
- mbstring: ya no viene en la imagen; añadirla a `install-php-extensions`.

## Frameworks
- laravel/framework 13.x: soporte 8.6 desde PR #61771 (fusionado 2026-11-20) y CI con 8.6 (workflows/tests.yml:54-60). Lock actual 13.30.1: sin ese parche; subir a >=13.44.1 (2026-11-24).
- filament 5.x: CI incluye 8.6 (workflows/tests.yml:36). Lock 5.11.0 (última 5.12.0).
- livewire 4: CI 8.4/8.5 (test-4.x.yml:102), sin 8.6.
- octane: CI 8.2-8.5, sin 8.6 (última 2.26.0; lock 2.19.1).
- Cualquier cambio de Octane implica revisar el mínimo de FrankenPHP del par (Dockerfile + tests del repo).

## Cambios incompatibles de 8.6 relevantes (https://raw.githubusercontent.com/php/php-src/PHP-8.6/UPGRADING)
Sin mbstring/PECL en la imagen; sesión con strict_mode/httponly/samesite=Lax por defecto; trim recorta `\f`; deprecaciones de `SORT_LOCALE_STRING`, `strcoll`, `spl_object_hash`, `is_long`; cambios en gd/zip/intl/pcntl (ValueError/TypeError). Detalle completo en el informe general.

## Veredicto Hefesto
Hay 8.6 estable e imágenes, pero hoy bloquean redis y pcov en install-php-extensions, y el lock de Laravel es anterior al parche 8.6. Subir exige: Laravel >=13.44.1, `mbstring` explícito, esperar phpredis estable (o instalar la RC/rama a mano y asumir el riesgo) y resolver pcov (solo para cobertura).
