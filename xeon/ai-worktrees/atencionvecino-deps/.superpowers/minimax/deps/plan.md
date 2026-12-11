# Plan: integrar los PR aplicables de dependabot — atencionvecino

Rama `bugfix/claude-deps-20261128` desde `bugfix/claude-ci-composer-audit-20261128` (6ad5223), en el worktree `/home/cesar/ai-worktrees/atencionvecino-deps`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

dependabot dejó PR abiertos con actualizaciones menores que el arquitecto clasificó como aplicables (sin saltos de versión
mayor). No se fusionan tal cual: sus locks parten de un develop viejo y chocan con el bump de seguridad ya aprobado
(`bugfix/claude-ci-composer-audit-20261128`). Se rehace el mismo cambio sobre la base actual.

PR a integrar (número, rama de dependabot y qué sube):

```
#176  dependabot/composer/develop/menores-5bd57f1513  (composer.lock)
    egulias/email-validator 4.0.4 -> 4.0.5  [la base ya tiene 4.0.5: nada que hacer]
    firebase/php-jwt 7.2.1 -> 7.2.2
    guzzlehttp/guzzle 8.5.0 -> 8.6.0
    guzzlehttp/promises 3.1.0 -> 3.2.0
    guzzlehttp/psr7 3.4.0 -> 3.6.0
    laravel/framework 13.42.0 -> 13.43.0
    laravel/octane 2.24.0 -> 2.25.0
    laravel/tinker 3.1.0 -> 3.2.0
    maatwebsite/excel 4.0.6 -> 4.0.7
    monolog/monolog 3.12.1 -> 3.13.0
    muni-graneros/laravel-muni-shared 1.24.0 -> 1.24.1
    phpoffice/phpspreadsheet 5.11.0 -> 5.12.0
    ramsey/uuid 4.9.4 -> 4.10.0
    symfony/clock 8.1.9 -> 8.0.8  [la base ya tiene 8.1.9: nada que hacer]
    symfony/console 8.1.11 -> 7.4.23  [la base ya tiene 8.1.11: nada que hacer]
    symfony/css-selector 8.1.10 -> 8.0.9  [la base ya tiene 8.1.10: nada que hacer]
    symfony/error-handler 8.1.10 -> 8.0.15  [la base ya tiene 8.1.10: nada que hacer]
    symfony/event-dispatcher 8.1.5 -> 8.0.15  [la base ya tiene 8.1.5: nada que hacer]
    symfony/finder 8.1.11 -> 8.0.14  [la base ya tiene 8.1.11: nada que hacer]
    symfony/http-foundation 8.1.11 -> 7.4.23  [la base ya tiene 8.1.13: nada que hacer]
    symfony/http-kernel 8.1.11 -> 7.4.23  [la base ya tiene 8.1.13: nada que hacer]
    symfony/mailer 8.1.10 -> 8.0.15  [la base ya tiene 8.1.12: nada que hacer]
    symfony/mime 8.1.10 -> 7.4.22  [la base ya tiene 8.1.12: nada que hacer]
    symfony/polyfill-php85 1.43.0 -> 1.44.0  [la base ya tiene 1.44.0: nada que hacer]
    symfony/process 8.1.10 -> 8.0.13  [la base ya tiene 8.1.10: nada que hacer]
    symfony/psr-http-message-bridge 8.1.9 -> 8.0.8  [la base ya tiene 8.1.9: nada que hacer]
    symfony/routing 8.1.11 -> 7.4.23  [la base ya tiene 8.1.12: nada que hacer]
    symfony/string 8.1.10 -> 8.0.15  [la base ya tiene 8.1.10: nada que hacer]
    symfony/translation 8.1.11 -> 8.0.14  [la base ya tiene 8.1.11: nada que hacer]
    symfony/uid 8.1.9 -> 8.0.9  [la base ya tiene 8.1.9: nada que hacer]
    symfony/var-dumper 8.1.10 -> 8.0.15  [la base ya tiene 8.1.12: nada que hacer]
    vlucas/phpdotenv 5.8.0 -> 5.8.1
```

Para ver cada cambio: `git -C /home/cesar/ai-worktrees/atencionvecino-deps -c core.fsmonitor= -c url.git@github-graneros:.insteadOf=https://github.com/ fetch origin <rama>`
y luego `git diff 6ad52232bbe4d481f61ac2ebad99fb7c86e9b739...FETCH_HEAD -- <archivo>`.

Línea base de la suite Unit sobre la base: Tests: 208, Assertions: 1303, Failures: 10, Deprecations: 2, Skipped: 14. (fallos previos listados; el criterio es no sumar fallos nuevos)

## Patrones de diseño (Refactoring Guru)

No. Son actualizaciones de dependencias declaradas en los manifiestos y sus locks; no hay código de aplicación que
diseñar.

## Tarea 1: Composer (#176)

Paquetes que el PR sube y que **no** se integran (decisión del arquitecto: saltos mayores, filament-shield y laravel-muni-mfa; van en un carril aparte):
ninguno.

1. Aplicar a `composer.json` los cambios de restricción que trae cada PR de Composer (mirar su diff de
   `composer.json`), **salvo** los de los paquetes excluidos, que conservan la restricción actual.
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar update firebase/php-jwt guzzlehttp/guzzle guzzlehttp/promises guzzlehttp/psr7 laravel/framework laravel/octane laravel/tinker maatwebsite/excel monolog/monolog muni-graneros/laravel-muni-shared phpoffice/phpspreadsheet ramsey/uuid vlucas/phpdotenv --with-dependencies --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   (credenciales de github.com solo por `COMPOSER_AUTH` en el entorno del comando; nunca `composer config --global`
   ni un `auth.json`).
3. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`.
4. Las versiones finales de los paquetes listados deben ser **iguales o mayores** que las del PR, sin cruzar a otra
   versión mayor. Ningún paquete sube de versión mayor. Los avisos de seguridad siguen en 0.
5. Solo pueden cambiar `composer.json` y `composer.lock`.

Commit local: `git -c core.fsmonitor= commit --only -- composer.json composer.lock` (si `composer.json` no cambió,
solo el lock), con mensaje `chore(deps): …` en español que nombre los PR integrados (`#N`) y las versiones; sin
atribución a IA.

Verificación (cada una con `verificar.sh … 1`):
1. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
3. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh atencionvecino /home/cesar/ai-worktrees/atencionvecino-deps`
4. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/atencionvecino-deps 6ad52232bbe4d481f61ac2ebad99fb7c86e9b739 composer.lock`


## Final

Registrar con `final`:
1. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh atencionvecino /home/cesar/ai-worktrees/atencionvecino-deps`
2. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR y CI. Cerrar o comentar los PR de dependabot.
- Saltos de versión mayor y PR que el arquitecto clasificó como «rompe»: #177 (phpunit 11 → 13) y #165 (symfony/yaml 7 → 8).
- Código de la aplicación, tests y workflows, salvo lo que diga una tarea.
- Los fallos de la suite Unit que ya existían en la base (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las suites que piden MariaDB: las corre el CI.

PLAN_LISTO
