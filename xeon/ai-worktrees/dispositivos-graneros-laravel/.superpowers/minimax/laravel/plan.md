# Plan: Laravel 13 y Filament 5 en su última versión, sin cambiar de PHP — dispositivos-graneros

Rama `bugfix/claude-laravel-13441-20261128` desde `origin/develop` (e70a608), en el worktree `/home/cesar/ai-worktrees/dispositivos-graneros-laravel`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

`composer.lock` de develop fija `laravel/framework` en v13.42.0. El parche de Laravel 13 para PHP 8.6 llegó en la
13.44.1 (laravel/framework#61771; ver `/home/cesar/Dev/reports/muni/php86-evaluacion.md`, «Orden de adopción»,
paso 2). Subir a ≥ 13.44.1 ahora, todavía sobre PHP ^8.4, deja el repo listo para el piloto de 8.6 sin mezclar los
dos cambios. Es una versión menor dentro de Laravel 13: no cambia `composer.json` (la restricción ya admite 13.x).

Línea base de la suite Unit sobre develop, medida por el arquitecto: Tests:    3 failed, 16 warnings, 40 skipped, 264 passed (2363 assertions) (fallos previos en `/home/cesar/ai-worktrees/dev26/base-fallos-dispositivos.txt`; el criterio es no sumar fallos nuevos)

## Patrones de diseño (Refactoring Guru)

No. Es una actualización de una dependencia en el archivo de bloqueo; no hay código de aplicación que diseñar.

## Tarea 1: bump de laravel/framework

1. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar update laravel/framework 'filament/*' --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   (César, 28-nov: Laravel 13 y Filament 5 en su última versión. Hoy son 13.44.1 y 5.12.0.)
   (credenciales de github.com solo por `COMPOSER_AUTH` en el entorno del comando; nunca `composer config --global`
   ni un `auth.json`).
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`.
3. `laravel/framework` queda en ≥ 13.44.1 y < 14. Ningún paquete sube de versión mayor (en 0.x, la menor cuenta como
   mayor). Los avisos de seguridad siguen en 0. Solo cambia `composer.lock`.
4. Paquetes que no se mueven aunque Composer lo permita (decisión del arquitecto): `bezhansalleh/filament-shield` (queda en 4.2.0), `muni-graneros/laravel-muni-mfa` (queda en 1.26.2), `spatie/laravel-permission` (queda en 7.4.2), `muni-graneros/laravel-muni-ui` (queda en 0.19.0).

Commit local: `git -c core.fsmonitor= commit --only -- composer.lock`, mensaje
`chore(deps): laravel/framework <versión> y filament <versión> para preparar PHP 8.6` en español, con las versiones de
antes → después de los paquetes que cambiaron; sin atribución a IA.

5. **Assets de Filament (segundo commit).** El repo versiona los assets publicados en `public/` y el CI tiene un paso
   que falla si no coinciden con la versión instalada. El Dockerfile usa `--no-scripts`, así que la imagen no los
   regenera. Con `vendor/` sincronizado, ejecutar `/home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`. Si
   artisan exige `.env`, crear uno temporal desde `.env.example`, con un `APP_KEY` de prueba que no se commitea, y
   borrarlo después. Solo pueden cambiar `public/js/filament/`, `public/css/filament/` y `public/fonts/filament/`.
   Commit con `git -c core.fsmonitor= commit --only -- public/js/filament public/css/filament public/fonts/filament`
   y el mensaje `chore(deps): republica los assets de Filament <versión> en public/`. Si no hubo cambios, no se hace
   commit.

Verificación (cada una con `verificar.sh … 1`):
1. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
3. `php -r '$l=json_decode(file_get_contents("composer.lock"),true); foreach($l["packages"] as $p) if($p["name"]==="laravel/framework") exit(version_compare(ltrim($p["version"],"v"),"13.44.1",">=") && version_compare(ltrim($p["version"],"v"),"14.0.0","<") ? 0 : 1); exit(1);'`
4. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/dispositivos-graneros-laravel e70a60803bf3a5ddb1e83e84378f9d975277c096 composer.lock`
5. `test -z "$(git -c core.fsmonitor= diff --name-only e70a60803bf3a5ddb1e83e84378f9d975277c096..HEAD | grep -vE '^(composer\.lock|public/(js|css|fonts)/filament/.*)$')"`
7. `php -r '$l=json_decode(file_get_contents("composer.lock"),true); foreach($l["packages"] as $p) if($p["name"]==="filament/filament") exit(version_compare(ltrim($p["version"],"v"),"5.12.0",">=") && version_compare(ltrim($p["version"],"v"),"6.0.0","<") ? 0 : 1); exit(0);'`
8. `/home/cesar/ai-worktrees/dev26/php85 artisan filament:assets >/dev/null && git -c core.fsmonitor= diff --quiet -- public/`
6. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh dispositivos-graneros /home/cesar/ai-worktrees/dispositivos-graneros-laravel`

## Final

Registrar con `final`:
1. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh dispositivos-graneros /home/cesar/ai-worktrees/dispositivos-graneros-laravel`
2. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR y CI. Cambiar de PHP o tocar la imagen base.
- `composer.json`, código de la aplicación, tests y workflows.
- Los fallos de la suite Unit que ya existían en develop (lista en
  `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`), la suite Feature y las suites que piden MariaDB: las corre el
  CI.

PLAN_LISTO
