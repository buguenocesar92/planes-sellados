# Anexo 1 — ci-composer-audit: entorno local y alcance de la ronda 3

## 1. Por qué la verificación estaba en rojo (y no era culpa del cambio)

La revisión 2 marcó como rojo dos comandos del plan. Los dos morían en **PHPStan**, no en el
código:

| Comando | Síntoma | Causa |
|---|---|---|
| `composer install … && composer audit … && ./vendor/bin/phpstan analyse` | exit 255, `Composer detected issues in your platform: Your Composer dependencies require a PHP version ">= 8.5.0". You are running 8.4.28.` | el `php` del PATH es 8.4 y el proyecto exige `php: ^8.5` |
| `composer audit … && php8.5 ./vendor/bin/phpstan analyse` | exit 1, `Class "ZipArchive" not found` | el `php8.5` del host no trae `ext-zip` (y `config/backup.php:146` usa `ZipArchive::CM_DEFAULT` al cargar la config) |

El host no tiene `sudo` sin password, así que no se puede instalar `php8.5-zip` con apt. La
solución fue **rootless**: se bajaron los `.deb` de Ubuntu de las extensiones 8.5, se
extrajeron con `dpkg-deb -x` a `/home/cesar/Dev/tmp/php85ext/` y se cargaron con
`PHP_INI_SCAN_DIR=/etc/php/8.5/cli/conf.d:/home/cesar/Dev/tmp/php85ext/ini`, más un shim
`php -> /usr/bin/php8.5` en el PATH. Con eso PHP 8.5.13 corre con `zip`, `mbstring`, `dom`,
`xml`, `intl`, `gd` y `bcmath`: los mismos que pide el CI (`ci.yml:86`). Nada de esto toca el
repo: es entorno local del carril.

## 2. Por qué el alcance creció (el plan se selló el 27-nov)

El plan sellado el 27-nov atacaba 7 avisos de `league/csv` y `symfony/*`, y su criterio de
aceptación es `composer audit --no-dev --locked` **sale 0**. Entre el 2 y el 8 de dic se
publicaron 53 avisos más, en 11 paquetes:

- `laravel/framework` 25 (13.42.0 → 13.46.0)
- `filament/*` 15 (5.10.3 → 5.12.5: actions, filament, forms, notifications, schemas, support, tables)
- `guzzlehttp/guzzle` 5 (8.5.0 → 8.7.0)
- `league/commonmark` 3 (2.10.7 → 2.10.11)
- `nesbot/carbon` 2 (3.15.1 → 3.15.2)

Mientras `composer audit` salga 1, **los dos comandos que la compuerta marca como rojo no pueden
salir en verde**, porque los dos contienen `composer audit --no-dev --locked`. Por eso el lock
se sube a las versiones parcheadas: es el mismo cierre que ya se usó en el ecosistema
(`composer update <paquetes afectados> --with-dependencies`, sin tocar `composer.json`). Las
versiones parcheadas caben en las restricciones actuales (`laravel/framework: ^13.0`,
`filament/filament: ^5.10`), así que **`composer.json` no cambió**.

## 3. Los assets de Filament

`composer install` en el CI corre `post-autoload-dump` → `php artisan filament:upgrade` → que
publica los assets. Con Filament 5.12 los assets versionados cambian, y el paso «Assets de
Filament al día con composer.lock» (`ci.yml:133-144`) falla si no están al día. Por eso el
commit incluye `public/{js,css,fonts}/filament/**` republicados con `php artisan filament:assets`
(el propio CI dice cómo se arregla en su comentario).

## 4. Qué NO se pudo verificar localmente

- **Pest**: necesita MariaDB (`DB_HOST=db`, `phpunit.xml:28` `sistema_test`) y este host no tiene
  servidor de base de datos; Docker está prohibido en este carril. Corre en el CI de GitHub.
  Como señal parcial: la suite **Unit** pasa (1535 tests, 6051 aserciones) y las 7 fallas son
  de conexión a la base de datos, no de código.
- **PHPStan nivel 8 sin baseline**: verde con el lock nuevo (`[OK] No errors`, 346 archivos).
- Los escáneres (`red-team-fuzzer`, `universal-pattern-detector`) salen 0; los pocos hallazgos
  BAJO que reportan son smells en los `.js` generados de Filament, no en código del proyecto.

## 5. Commits de la ronda

- `d30931a` — `fix(deps)`: lock a las versiones parcheadas + assets de Filament republicados.
- `e2f7c69` — `chore(assets)`: los archivos de assets nuevos que `filament:assets` deja.
