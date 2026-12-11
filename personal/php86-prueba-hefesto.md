# Prueba PHP 8.6 en hefesto-php-runtime (Hefesto, solo local)

Fecha 2026-11-28. Sin push, PR, tags ni imágenes publicadas.

## Veredicto
La imagen base funciona con PHP 8.6.0 (estable, ZTS), pero NO con un simple cambio de versión: phpredis y pcov
no salen del instalador de extensiones y hubo que compilarlos del código (uno es RC, otro es rama master).
La suite del scaffold da el mismo resultado en 8.6.0 y en 8.5.13.

## 1. Imágenes base
- PHP 8.6.0 estable desde el 19-nov (php:8.6-zts y dunglas/frankenphp:php8.6 existen; verificado con manifest y API de Docker Hub).
- Usada: `dunglas/frankenphp:1.14.0-php8.6.0-alpine` (digest sha256:0b1a04c3...) y builder `1.14.0-builder-php8.6.0-alpine`
  (sha256:6a4ec189...). Se mantuvo la familia alpine del repo (el tag corto `1.14.0-php8.6` es Debian).
- Docker Hub dio 429 anónimo: se tiró de `mirror.gcr.io` (mismos digests) y se etiquetó localmente.

## 2. Cambio y build (repo hefesto-scaffold, worktree ~/ai-worktrees/php86-hefesto-runtime, rama local feature/evaluar-php86, commit 8759a9d)
Archivos: docker/base/php-runtime/Dockerfile, smoke.sh, tests/Generador/ImagenesBaseTest.php.
Nota: el repo `hefesto-php-runtime` no existe como repo; la base vive en hefesto-scaffold (docker/base/php-runtime, desde origin/develop 7ce2117).
- FrankenPHP 1.13.6 -> 1.14.0 (1.13.6 también tiene tag 8.6.0; se eligió 1.14.0 por instrucción). 1.14.0 aún enlaza go-jose v3.0.5: el parche de go-jose se conserva y compila.
- mbstring: las imágenes 8.6 no la traen; se instala con install-php-extensions (OK).
- install-php-extensions 2.13.2: OK para mbstring, pdo_mysql, pdo_pgsql, pcntl, zip, gd, intl, opcache.
- phpredis: instalador FALLA (no compila en 8.6). `pecl` no existe en la imagen (la instrucción `pecl install` no es aplicable). Por git+phpize:
  6.3.0 FALLA (INI_INT/INI_STR); **6.4.0RC1 funciona** (versión cargada: 6.4.0RC1, es una RC).
- pcov: instalador FALLA (pcov.c INI_STR); **rama master (3795c08) compila y carga** (reporta 1.0.13-dev). Sin release estable.
- Compilación en un grupo apk virtual que se borra: la imagen final no trae gcc/make/git (smoke lo comprueba).
- Resultado: `php -v` PHP 8.6.0 ZTS; módulos presentes: pcntl, posix, redis, intl, gd, Zend OPcache, zip, pdo_mysql, pdo_pgsql, mbstring, pcov. `SMOKE_OK php-runtime`. build-info lleva el parche go-jose.
- Tests del repo: `pest tests/Generador/ImagenesBaseTest.php` verde (30 warnings en 8.4 host, sin fallos, idénticos al estado base).
- Flujo: plan sellado php86-base, constructor minimax-construye.sh (MiniMax), verificación (pest, smoke, red-team-fuzzer y universal-pattern-detector con 0 hallazgos), revisión Gemini (aprobado provisional) y confirmación Claude (aprobado).

## 3. Suite de la app (scaffold) en contenedor, DB (MariaDB 11.8) y Redis efímeros, 3 GB
Se comparó rama (8.6.0) contra develop 7ce2117 sobre una base 8.5.13 construida de su Dockerfile (develop actual).
| | develop PHP 8.5.13 | rama PHP 8.6.0 |
|---|---|---|
| Pest | 1429 pasan, 7 fallan, 48 skip, 2 risky | 1431 pasan, 7 fallan, 48 skip, 2 risky |
| PHPStan | sin errores | sin errores (rc 0) |
| `composer check-platform-reqs` | n/a | todas las extensiones y paquetes OK en 8.6.0 |
- Fallos nuevos con 8.6: **ninguno**. Los 7 fallos son idénticos en ambos y preexistentes en este montaje (el árbol copiado no trae .git ni assets publicados: AssetsDelPanelPublicados, AssetsDeHefestoUi, ComandoNew, Meta, OperacionesDeArchivos, Resumen). No se investigó su causa real más allá de comprobar que son idénticos.
- Deprecaciones de PHP 8.6: ninguna en la salida de Pest (corrido con error_reporting=-1).
- Hallazgo: PHPStan carga la extensión `phpstan_turbo` compilada para module API 20260924 (PHP 8.5): en 8.6 avisa «Unable to initialize module ... need to match». PHPStan corre igual, solo sin turbo. Hay que recompilarla o deshabilitarla para 8.6.
- Laravel 13.30.1 no se subió (el parche de 8.6 llega en 13.44.1, según el coordinador); la suite pasó igual.
- Vendor: `composer install` dentro del contenedor falló por 404 de paquetes privados hefesto/* (falta token); se reutilizó el vendor instalado en el host (mismo lock) y se verificaron plataforma y autoload en 8.6. La resolución de dependencias bajo 8.6 no se probó.

## Limitaciones
- No se levantó la app con tráfico real (solo suite, no FrankenPHP/Octane en ejecución con requests).
- La imagen raíz de la app (Dockerfile raíz) no se tocó: sigue en 8.5.13 / 1.13.6.
- Dependencia de RC de phpredis y master de pcov: no apto para producción hasta que haya releases estables.

## Limpieza
Contenedores y redes efímeros eliminados (trap en el script). Imágenes locales conservadas: php86-eval/hefesto-runtime:local y php85-eval/hefesto-runtime:local; borradas las de sondeo. Worktree y rama quedan locales.
