# Plan php86-base: evaluar PHP 8.6.0 en hefesto-php-runtime (solo local, sin publicar)

## Diagnóstico
- docker/base/php-runtime/Dockerfile:12 y :27 fijan `dunglas/frankenphp:1.13.6-builder-php8.5.13-alpine@sha256:de4abd91...` y `1.13.6-php8.5.13-alpine@sha256:8a719033...`; :40 instala `pdo_mysql pdo_pgsql pcntl opcache redis zip gd intl pcov` con install-php-extensions 2.13.2.
- PHP 8.6.0 es estable (19-nov-2026). Digests verificados en Docker Hub y en la caché local:
  - `dunglas/frankenphp:1.14.0-builder-php8.6.0-alpine@sha256:6a4ec18989b6189b236ccbd572130379f836d31f2439afbed5ab1e8801993452`
  - `dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:0b1a04c35c52056de21f09983a01d7bdfe0c16ee7e66b2f9c238a0c8688e6469`
  FrankenPHP 1.14.0 todavía enlaza go-jose v3.0.5 (verificado con `frankenphp build-info`): el parche se mantiene.
- Sondeo hecho (imagen 1.14.0 alpine, sin repo): la imagen NO trae mbstring; install-php-extensions 2.13.2 instala bien mbstring, pdo_mysql, pdo_pgsql, pcntl, zip, gd, intl, pero FALLA con `redis` (no compila con 8.6) y con `pcov` estable (`INI_STR` int-conversion). No existe `pecl` en la imagen. Compilan con phpize: phpredis tag `6.4.0RC1` (6.3.0 falla) y pcov rama master (commit 3795c08).
- smoke.sh:12 exige `"8.5"`; :13 piso 8.5.13 se conserva; :11 lista de extensiones; :18 exige `FrankenPHP v1.13.6`.
- tests/Generador/ImagenesBaseTest.php:116-131 fija el builder `1\.13\.6-builder-php8\.5\.13` y la final `1.13.6-php8.5.13`; :143-160 mira smoke.sh; :232 pide `COPY --from=mlocati/php-extension-installer:2.13.2@sha256:4fd453...`.

## Patrones de diseño (Refactoring Guru)
No. Cambio de versión de datos (cadenas de imagen) y pasos de build, sin lógica nueva que amerite un patrón.

## Tarea 1: subir la base a FrankenPHP 1.14.0 + PHP 8.6.0 (RC de phpredis marcada)
Cambios (solo estos tres archivos):
1. docker/base/php-runtime/Dockerfile:
   - Las dos FROM pasan a las imágenes 1.14.0/8.6.0 con los digests de arriba; en la etapa de parche `FrankenPHP v1.13.6` -> `FrankenPHP v1.14.0` en el ldflags CustomVersion.
   - Reemplazar el `RUN install-php-extensions pdo_mysql ... pcov` por:
     a) `RUN install-php-extensions mbstring pdo_mysql pdo_pgsql pcntl opcache zip gd intl`
     b) un `RUN` como root que instale `$PHPIZE_DEPS git linux-headers` en un grupo virtual (`apk add --no-cache --virtual .build-deps ...`), clone con `git clone --depth 1 -b 6.4.0RC1 https://github.com/phpredis/phpredis` y compile con `phpize && ./configure && make -j"$(nproc)" && make install`, haga lo mismo con `https://github.com/krakjoe/pcov` (rama master por defecto, sin tag estable que compile), ejecute `docker-php-ext-enable redis pcov`, borre /tmp/clones y `apk del .build-deps`. Comentar en el Dockerfile: «phpredis 6.4.0RC1 (RC, 6.3.0 no compila en 8.6) y pcov master: quitar cuando haya releases estables que compilen con 8.6».
   - Mantener `pcov.enabled=0`, `USER www-data` y el `COPY --from=mlocati/...` sin cambios. El `USER` root solo mientras dura el bloque de compilación.
   - Actualizar el comentario de cabecera y el LABEL description a 8.6.
2. docker/base/php-runtime/smoke.sh: `"8.5"` -> `"8.6"` con mensaje «PHP no es 8.6»; añadir `mbstring` a la lista de extensiones; `FrankenPHP v1.13.6` -> `FrankenPHP v1.14.0` (en la condición y el mensaje). Conservar la línea del piso 8.5.13 con CVE-2026-126714 y la comprobación de go-jose.
3. tests/Generador/ImagenesBaseTest.php: en el test de la línea 116 cambiar a `1\.14\.0-builder-php8\.6\.0-alpine@sha256:`, `CustomVersion=FrankenPHP v1.14.0 PHP $PHP_VERSION Caddy` y el prefijo final `FROM dunglas/frankenphp:1.14.0-php8.6.0-alpine@sha256:`. No tocar los otros tests (el de la línea 210 acepta >= 8.5.13 y exige misma versión en ambas etapas).
Rojo primero: ajustar el test y ver que falla contra el Dockerfile viejo; luego cambiar Dockerfile y smoke.
Tests de aceptación y verificación: `./vendor/bin/pest tests/Generador/ImagenesBaseTest.php` en verde.

## Fuera de alcance
Dockerfile raíz, CHANGELOG, docs, tools/auditar.sh, composer.json y subir Laravel, push, PR, tags, imágenes publicadas. El `docker build` lo hace el arquitecto.

PLAN_LISTO
