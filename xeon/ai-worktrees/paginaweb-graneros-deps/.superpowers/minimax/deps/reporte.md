# Reporte — deps (paginaweb-graneros, PR #185 de dependabot)

Rama `bugfix/claude-deps-20261128` desde `origin/develop` (1aa574c). Worktree
`/home/cesar/ai-worktrees/paginaweb-graneros-deps`. Todo local: sin push, sin PR, sin CI.

## Qué se hizo

Tarea 1 (Composer, PR #185) completa. Dos commits:

| Commit | Qué lleva |
|---|---|
| `7177659` | `composer.lock` con las actualizaciones del PR #185 rehechas sobre la base actual |
| `7f92669` | `public/` con los assets publicados de Filament 5.12 republicados |

`composer.json` **no cambia**: el PR #185 solo tocaba dos restricciones, y las dos son de
paquetes que el arquitecto dejó fuera (`bezhansalleh/filament-shield` `~4.2.0` y
`muni-graneros/laravel-muni-ui` `^0.21`). Las restricciones actuales ya permiten todas las
versiones objetivo del resto. Comprobado contra el diff real del PR (rama
`dependabot/composer/develop/menores-439d97dc75`, descargada con `git fetch`).

### Versiones resultantes (63 cambios en el lock, 0 saltos de versión mayor)

- `filament/*` 5.11.3 → 5.12.0 (actions, filament, forms, infolists, notifications,
  query-builder, schemas, support, tables, upgrade, widgets)
- `laravel/framework` 13.42.0 → 13.44.1, `laravel/octane` 2.24.0 → 2.26.0,
  `laravel/tinker` 3.1.0 → 3.2.0, `laravel/prompts` 0.3.27 → 0.3.28
- `laravel/pint` 1.32.1 → 1.32.3, `laravel/sail` 1.70.0 → 1.71.0
- `livewire/livewire` 4.4.8 → 4.4.10, `monolog/monolog` 3.12.1 → 3.13.0,
  `league/commonmark` 2.10.7 → 2.10.10, `nyholm/psr7` 1.8.2 → 1.8.3
- `guzzlehttp/guzzle` 8.5.0 → 8.6.0, `guzzlehttp/promises` 3.1.0 → 3.2.0,
  `guzzlehttp/psr7` 3.4.0 → 3.6.0
- `sentry/sentry` 4.34.0 → 4.38.0, `sentry/sentry-laravel` 4.29.0 → 4.31.0
- `spatie/db-dumper` 4.1.1 → 4.2.0, `spatie/laravel-backup` 10.4.0 → 10.5.0
- `firebase/php-jwt` 7.2.1 → 7.2.2, `filp/whoops` 2.18.6 → 2.19.3,
  `openspout/openspout` 4.32.0 → 4.33.0, `ramsey/uuid` 4.9.4 → 4.10.0,
  `vlucas/phpdotenv` 5.8.0 → 5.8.1, `phpstan/phpstan` 2.3.5 → 2.3.7,
  `phpstan/phpdoc-parser` 2.4.1 → 2.5.1, `rector/rector` 2.8.4 → 2.9.2,
  `nunomaduro/collision` 8.9.5 → 8.9.6
- `muni-graneros/laravel-muni-shared` 1.24.0 → 1.26.0
- Transitivos que suben con `--with-dependencies`: `symfony/*` 8.1.x → 8.2.0 (sigue en la
  major 8), `nikic/php-parser` 5.9.0 → 5.10.0, `league/uri*` 7.10.0 → 7.10.1; se sale
  `symfony/polyfill-uuid` y entra `symfony/polyfill-deepclone`.

Sin cambios en `app/`, `resources/`, `tests/`, `database/`, `routes/` ni `config/`.

### Paquetes que quedan en un carril aparte (sin tocar)

`bezhansalleh/filament-shield` 4.2.0, `muni-graneros/laravel-muni-mfa` 1.26.2,
`muni-graneros/laravel-muni-ui` 0.21.0, `spatie/laravel-permission` 7.4.2.

## Verificaciones (todas en `verificacion.txt` con su código de salida real)

Tarea 1:

| # | Verificación | exit |
|---|---|---|
| 0 | Test rojo: los 38 paquetes objetivo por debajo de la versión del PR | 1 (rojo esperado) |
| 1 | `composer audit --no-dev --locked` → 0 avisos | 0 |
| 2 | `composer validate --no-check-publish --no-check-all` | 0 |
| 3 | `sin-mayores.sh` contra 1aa574c → 63 cambios, 0 saltos mayores | 0 |
| 4 | Versiones: cada objetivo ≥ la del PR y sin cruzar de major; los 4 fijados intactos | 0 |
| 5 | `comparar-unit.sh` (suite Unit) | 1 → 0 (ver nota) |
| 6 | `artisan filament:assets` → `public/` sin diferencias | 0 |
| 7 | Solo cambian `composer.lock` y `public/{js,css,fonts}/filament/` | 0 |

Cierre (`final`):

| # | Verificación | exit |
|---|---|---|
| 1 | `comparar-unit.sh` → 5 failed, 3 skipped, 180 passed (1247 assertions), sin fallos nuevos | 0 |
| 2 | `composer audit --no-dev --locked` → 0 avisos | 0 |
| 3 | `red-team-fuzzer .` → 0 ALTO, 0 MEDIO | 0 |
| 4 | `universal-pattern-detector --with-semgrep .` → 0 ALTO | 0 |
| 5 | PHPStan nivel 8 sobre `app/` con las dependencias nuevas → sin errores | 0 |
| 6 | Compuerta del CI de assets: `public/` limpio tras `composer install` con scripts | 0 |

### Nota sobre la entrada con exit=1 (verificación 5 de la tarea 1)

La primera corrida de `comparar-unit.sh` devolvió 1 con «FALLOS NUEVOS: ⨯ it la excepción
del escáner exime solo el literal exacto y solo en…». No es un fallo real: Pest **trunca**
los nombres largos de test según el ancho de la terminal, y esa corrida capturó la variante
truncada del nombre (sin la línea completa que trae el resumen). Con el mismo normalizador
(`LC_ALL=C`) sobre la salida cruda, el conjunto de tests fallidos es **idéntico** al de la
línea base (`base-fallos-paginaweb.txt`): los mismos 5 tests de `CredencialesDeDesarrolloTest`,
que fallan porque el contenedor de `php85` no trae el binario `gitleaks` (ya fallaban en
`develop`). La segunda corrida del mismo comando devolvió 0 («sin fallos nuevos frente a
develop (10 previos)») y es la que queda como verificación válida; la primera queda
registrada con su código real.

## Lo que queda fuera de alcance y por tanto no se corrió

Suite Feature y suites que piden MariaDB (las corre el CI), y el push/PR: el plan los deja
explícitamente fuera y dice que los publica el arquitecto.

## Hallazgos de los escáneres (para que el arquitecto no los reinterprete)

`universal-pattern-detector` reporta 22 MEDIO y 33 BAJO, **todos dentro de
`public/js/filament/**`**: son los assets minificados del propio Filament
(`innerHTML` con valor no literal, `switch` con muchas ramas, `fetch`/`curl_*`). El propio
salida del escáner los marca como «hallazgo de seguridad de semgrep, no un olor de código» y
«aquí no aplica un patrón de diseño». No son código del sistema: el recuento de `innerHTML`
es idéntico en la base (Filament 5.11.3) y en la versión republicada
(`select.js` 7→7, `tables.js` 1→1, `file-upload.js` 11→11). No se introduce ningún patrón
nuevo, que es lo que el plan pide.

`red-team-fuzzer` no encuentra nada. El código de aplicación no cambió.

## Desviación del plan (una, ya contemplada por el propio plan)

El paso 5 de la tarea 1 dice «solo pueden cambiar `composer.json` y `composer.lock`», pero el
**paso 6 de la misma tarea** manda republicar los assets de Filament y commitearlos, y la
verificación 7 acepta `public/(js|css|fonts)/filament/`. Con el lock nuevo, `composer install`
corre `filament:upgrade` (script `post-autoload-dump`) y Filament 5.12 republica 24 assets
versionados en `public/`. El CI tiene una compuerta dura para eso
(`.github/workflows/ci.yml:156-162`, «Assets publicados al día con el lock») que falla si
`public/` queda distinto de lo versionado. Por eso el segundo commit: contiene **solo assets
generados de Filament** (nada de código de aplicación). Se comprobó que con esos assets
versionados un `composer install` completo (como el del CI, con scripts) deja `public/` limpio:
la compuerta pasa.

## Pendiente que el arquitecto debe decidir

- Publicar la rama (push/PR) y cerrar o comentar el PR #185 de dependabot: fuera de alcance
  por el plan.
- La suite Feature y las que piden MariaDB quedan para el CI; si el bump de Filament 5.12
  tocara alguna, el CI lo dirá.
