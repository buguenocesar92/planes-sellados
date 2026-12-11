# Plan: integrar los PR aplicables de dependabot — rrhh-graneros

Rama `bugfix/claude-deps-20261128` desde `bugfix/claude-ci-composer-audit-20261128` (804a25f), en el worktree `/home/cesar/ai-worktrees/rrhh-graneros-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

dependabot dejó PR abiertos con actualizaciones menores que el arquitecto clasificó como aplicables (sin saltos de versión
mayor). No se fusionan tal cual: sus locks parten de un develop viejo y chocan con el bump de seguridad ya aprobado
(`bugfix/claude-ci-composer-audit-20261128`). Se rehace el mismo cambio sobre la base actual.

PR a integrar (número, rama de dependabot y qué sube):

```
#128  dependabot/composer/develop/menores-8388d4ddad  (composer.json, composer.lock)
    bezhansalleh/filament-shield 4.2.0 -> 4.3.1  [NO se integra: la 4.3 da 500 en el panel de roles y cambia las claves de permisos sin migración (ver PinDeFilamentShieldTest en paginaweb)]
    egulias/email-validator 4.0.4 -> 4.0.5  [la base ya tiene 4.0.5: nada que hacer]
    filament/actions 5.10.2 -> 5.12.0
    filament/filament 5.10.2 -> 5.12.0
    filament/forms 5.10.2 -> 5.12.0
    filament/infolists 5.10.2 -> 5.12.0
    filament/notifications 5.10.2 -> 5.12.0
    filament/query-builder 5.10.2 -> 5.12.0
    filament/schemas 5.10.2 -> 5.12.0
    filament/support 5.10.2 -> 5.12.0
    filament/tables 5.10.2 -> 5.12.0
    filament/widgets 5.10.2 -> 5.12.0
    firebase/php-jwt 7.2.1 -> 7.2.2
    guzzlehttp/guzzle 8.5.0 -> 8.6.0
    guzzlehttp/promises 3.1.0 -> 3.2.0
    guzzlehttp/psr7 3.4.0 -> 3.6.0
    laravel/framework 13.42.0 -> 13.43.0
    laravel/octane 2.24.0 -> 2.25.0
    laravel/tinker 3.1.0 -> 3.2.0
    league/csv 9.29.0 -> 9.29.1  [la base ya tiene 9.30.0: nada que hacer]
    livewire/livewire 4.4.8 -> 4.4.9
    monolog/monolog 3.12.1 -> 3.13.0
    muni-graneros/laravel-muni-mfa 1.26.2 -> 1.26.3  [NO se integra: los tests MfaVersion1262Test fijan la versión exacta; su bump va en un carril aparte]
    muni-graneros/laravel-muni-shared 1.24.0 -> 1.26.0
    muni-graneros/laravel-muni-ui 0.21.0 -> 0.23.0  [SALTO MAYOR: NO se integra, queda en 0.21.0]
    openspout/openspout 4.32.0 -> 4.33.0
    ramsey/uuid 4.9.4 -> 4.10.0
    sentry/sentry 4.34.0 -> 4.38.0
    sentry/sentry-laravel 4.29.0 -> 4.31.0
    spatie/db-dumper 4.1.1 -> 4.2.0
    spatie/laravel-backup 10.4.0 -> 10.5.0
    spatie/laravel-permission 7.4.2 -> 8.5.0  [SALTO MAYOR: NO se integra, queda en 7.4.2]
    symfony/polyfill-php85 1.43.0 -> 1.44.0  [la base ya tiene 1.44.0: nada que hacer]
    vlucas/phpdotenv 5.8.0 -> 5.8.1
    filament/upgrade 5.10.2 -> 5.12.0
    filp/whoops 2.18.7 -> 2.19.3
    larastan/larastan 3.13.0 -> 3.15.0
    laravel/pint 1.32.1 -> 1.32.3
    laravel/sail 1.70.0 -> 1.71.0
    nunomaduro/collision 8.9.5 -> 8.9.6
    phpstan/phpstan 2.3.5 -> 2.3.7
    rector/rector 2.8.4 -> 2.8.5
```

Para ver cada cambio: `git -C /home/cesar/ai-worktrees/rrhh-graneros-deps -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin <rama>`
y luego `git diff 804a25f123ffffb9ddcd2a706d2314350756951e...FETCH_HEAD -- <archivo>`.

Línea base de la suite Unit sobre la base: Tests:    20 skipped, 177 passed (3410 assertions)

## Patrones de diseño (Refactoring Guru)

No. Son actualizaciones de dependencias declaradas en los manifiestos y sus locks; no hay código de aplicación que
diseñar.

## Tarea 1: Composer (#128)

Paquetes que el PR sube y que **no** se integran (decisión del arquitecto: saltos mayores, filament-shield y laravel-muni-mfa; van en un carril aparte):
`bezhansalleh/filament-shield` (queda en 4.2.0), `muni-graneros/laravel-muni-mfa` (queda en 1.26.2), `muni-graneros/laravel-muni-ui` (queda en 0.21.0), `spatie/laravel-permission` (queda en 7.4.2).

1. Aplicar a `composer.json` los cambios de restricción que trae cada PR de Composer (mirar su diff de
   `composer.json`), **salvo** los de los paquetes excluidos, que conservan la restricción actual.
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/actions filament/filament filament/forms filament/infolists filament/notifications filament/query-builder filament/schemas filament/support filament/tables filament/upgrade filament/widgets filp/whoops firebase/php-jwt guzzlehttp/guzzle guzzlehttp/promises guzzlehttp/psr7 larastan/larastan laravel/framework laravel/octane laravel/pint laravel/sail laravel/tinker livewire/livewire monolog/monolog muni-graneros/laravel-muni-shared nunomaduro/collision openspout/openspout phpstan/phpstan ramsey/uuid rector/rector sentry/sentry sentry/sentry-laravel spatie/db-dumper spatie/laravel-backup vlucas/phpdotenv --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --with=muni-graneros/laravel-muni-ui:^0.21 --with=spatie/laravel-permission:^7 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   (credenciales de github.com solo por `COMPOSER_AUTH` en el entorno del comando; nunca `composer config --global`
   ni un `auth.json`).
3. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`.
4. Las versiones finales de los paquetes listados deben ser **iguales o mayores** que las del PR, sin cruzar a otra
   versión mayor. Ningún paquete sube de versión mayor. Los avisos de seguridad siguen en 0.
5. Solo pueden cambiar `composer.json` y `composer.lock`.

Commit local: `git -c core.fsmonitor= commit --only -- composer.json composer.lock` (si `composer.json` no cambió,
solo el lock), con mensaje `chore(deps): …` en español que nombre los PR integrados (`#N`) y las versiones; sin
atribución a IA.

6. **Assets de Filament (segundo commit).** El repo versiona los assets publicados de Filament en `public/` y el CI
   tiene un paso que falla si no coinciden con la versión instalada. El Dockerfile instala con `--no-scripts`, así
   que la imagen no los regenera. Con `vendor/` ya sincronizado, ejecutar
   `/home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`. Si artisan exige `.env`, crear uno temporal desde
   `.env.example`, con un `APP_KEY` de prueba que nunca se commitea, y borrarlo después. Solo pueden cambiar archivos
   bajo `public/js/filament/`, `public/css/filament/` y `public/fonts/filament/`. Commit local con
   `git -c core.fsmonitor= commit --only -- public/js/filament public/css/filament public/fonts/filament` y el mensaje
   `chore(deps): republica los assets de Filament <versión> en public/`. Si no hubo cambios, no se hace commit.

Verificación (cada una con `verificar.sh … 1`):
1. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
3. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros /home/cesar/ai-worktrees/rrhh-graneros-deps`
4. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/rrhh-graneros-deps 804a25f123ffffb9ddcd2a706d2314350756951e composer.lock`
5. `/home/cesar/ai-worktrees/dev26/php85 artisan filament:assets >/dev/null && git -c core.fsmonitor= diff --quiet -- public/`
   (publicar de nuevo no deja diferencias: los assets commiteados son los de la versión instalada).
6. `test -z "$(git -c core.fsmonitor= diff --name-only 804a25f123ffffb9ddcd2a706d2314350756951e..HEAD | grep -vE '^(composer\.(json|lock)|public/(js|css|fonts)/filament/.*|(e2e/)?package(-lock)?\.json|demo/catalogo/package(-lock)?\.json|\.github/workflows/.*)$')"`


## Final

Registrar con `final`:
1. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros /home/cesar/ai-worktrees/rrhh-graneros-deps`
2. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR y CI. Cerrar o comentar los PR de dependabot.
- Saltos de versión mayor y PR que el arquitecto clasificó como «rompe»: ninguno en este repo.
- Código de la aplicación, tests y workflows, salvo lo que diga una tarea.
- Los fallos de la suite Unit que ya existían en la base (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las suites que piden MariaDB: las corre el CI.

PLAN_LISTO
