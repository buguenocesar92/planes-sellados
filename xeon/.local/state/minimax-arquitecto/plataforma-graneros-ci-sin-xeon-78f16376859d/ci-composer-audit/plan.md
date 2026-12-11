# Plan: el CI rojo por `composer audit` (advisories Symfony y league/csv)

## Diagnóstico
- El job «personas — Pint + PHPStan + Pest» del PR #128 (run 46093239949) falla en el paso «Auditoría de dependencias»
  (`.github/workflows/ci.yml:184-185`, `composer audit --no-dev --format=plain`). Pint y PHPStan pasan; Migraciones y Pest se saltan.
- Causa: avisos publicados el 2026-11-22/25 contra versiones fijadas en los `composer.lock` de develop (el último verde, 9a07e98e,
  del 23-nov, es anterior a los avisos). Reproducido en local con `composer audit --locked --no-dev --format=plain`:
  - `personas-graneros/composer.lock`: 7 avisos (league/csv 9.28.0; symfony/html-sanitizer v7.4.23, http-kernel v7.4.23,
    mailer v7.4.22 (2), routing v7.4.23 (2)).
  - `registro-accesos-graneros`, `escaneo-archivos-graneros`, `mensajeria-graneros`, `firma-graneros`: 5 avisos cada uno
    (http-kernel, mailer x2, routing x2). Sus jobs de CI fallarán igual (el segundo bloque de `ci.yml:288`).
- Es preexistente: el diff del PR (`docker-compose.yml`) no toca ningún `composer.lock`; develop falla igual.
- `composer update 'symfony/*' league/csv --with-dependencies --no-install --dry-run` en personas termina con
  «No security vulnerability advisories found» (mailer 7.4.24, routing 7.4.24, http-kernel 7.4.25, html-sanitizer 7.4.25, league/csv 9.30.0).

## Patrones de diseño (Refactoring Guru)
Ninguno aplica: es solo actualización de dependencias. No tocar código de la aplicación.

## Tarea 1: actualizar los locks de los cinco servicios Laravel
En cada directorio (`personas-graneros`, `registro-accesos-graneros`, `escaneo-archivos-graneros`, `mensajeria-graneros`,
`firma-graneros`) ejecutar `composer update 'symfony/*' --with-dependencies --no-install --no-scripts --no-interaction`;
solo en `personas-graneros` añadir `league/csv`. No cambiar `composer.json` salvo que sea imprescindible (si un constraint
lo impide, explicarlo y parar). No usar `composer update` sin filtro. Solo cambian los `composer.lock`.
Test de aceptación (por servicio): `composer audit --locked --no-dev --format=plain` sale 0 con
«No security vulnerability advisories found», y `composer validate --no-check-publish` sale 0.
Verificación: en cada directorio, `composer audit --locked --no-dev --format=plain && composer validate --no-check-publish`.
Commit: `git commit --only -- '*/composer.lock'` con mensaje en español («Actualiza symfony y league/csv por los avisos de noviembre»).

## Tarea 2: que el código siga pasando sin tocar nada
En `personas-graneros`: `composer install --no-interaction --no-progress` y luego
`./vendor/bin/pint --test && php -d memory_limit=1G ./vendor/bin/phpstan analyse --no-progress` deben salir 0.
Pest no se corre (necesita MariaDB/Redis de CI); queda para el CI. Si pint/phpstan fallan por la actualización, reportarlo, no parchar el código.
Verificación: `cd personas-graneros && composer install --no-interaction --no-progress && ./vendor/bin/pint --test && php -d memory_limit=1G ./vendor/bin/phpstan analyse --no-progress`

## Fuera de alcance
- Cualquier cambio a `.github/workflows/ci.yml` (no volver a poner `|| true`), a `composer.json`, a código de app.
- Push, PR, relanzar CI, merge, deploy (el CI muni está reservado a seguridad).
- Pest local, otros servicios (Python, ocr, tts).

PLAN_LISTO
