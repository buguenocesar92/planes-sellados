# Reporte — deps (PR #162 de dependabot) · licencias-graneros

Worktree: `/home/cesar/ai-worktrees/licencias-graneros-deps` · rama `bugfix/claude-deps-20261128`
Base: `f3e42be` · sin push, sin PR, sin CI (los publica el arquitecto).

## Qué se hizo (Tarea 1 del plan)

`composer.json` **quedó sin cambios**: el único diff de `composer.json` que trae el PR #162 es
`bezhansalleh/filament-shield` (`~4.2.0` → `~4.3.1`) y `muni-graneros/laravel-muni-ui`
(`^0.19` → `^0.22`), los dos **excluidos** por el arquitecto. Los paquetes que el PR sube ya
estaban permitidos por las restricciones actuales, así que no hay nada que cambiar en el manifiesto.

`composer.lock` sí cambió: se aplicó el `composer update` del plan (los mismos paquetes, las mismas
restricciones `--with` para los excluidos y `--with-dependencies`), y luego `composer install` para
que `vendor/` quedara sincronizado con el lock.

Versiones finales (las del PR #162 o posteriores, sin cruzar de versión mayor):

| Paquete | Base | Final | Destino del PR |
|---|---|---|---|
| filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets} | 5.11.3 | **5.12.0** | 5.12.0 |
| laravel/framework | 13.42.0 | **13.44.1** | 13.43.0 |
| laravel/octane | 2.24.0 | **2.26.0** | 2.25.0 |
| livewire/livewire | 4.4.8 | **4.4.10** | 4.4.9 |
| laravel/reverb | 1.13.0 | **1.14.0** | 1.14.0 |
| laravel/scout | 11.10.0 | **11.11.0** | 11.11.0 |
| laravel/tinker | 3.1.0 | **3.2.0** | 3.2.0 |
| laravel/sail | 1.70.0 | **1.71.0** | 1.71.0 |
| monolog/monolog | 3.12.1 | **3.13.0** | 3.13.0 |
| firebase/php-jwt | 7.2.1 | **7.2.2** | 7.2.2 |
| guzzlehttp/guzzle | 8.5.0 | **8.6.0** | 8.6.0 |
| guzzlehttp/promises | 3.1.0 | **3.2.0** | 3.2.0 |
| guzzlehttp/psr7 | 3.4.0 | **3.6.0** | 3.6.0 |
| openspout/openspout | 4.32.0 | **4.33.0** | 4.33.0 |
| paragonie/constant_time_encoding | 3.1.4 | **3.1.5** | 3.1.5 |
| phpstan/phpstan | 2.3.5 | **2.3.7** | 2.3.7 |
| ramsey/uuid | 4.9.4 | **4.10.0** | 4.10.0 |
| rector/rector | 2.8.4 | **2.9.2** | 2.8.5 |
| sentry/sentry | 4.37.0 | **4.38.0** | 4.38.0 |
| sentry/sentry-laravel | 4.30.0 | **4.31.0** | 4.31.0 |
| spatie/laravel-backup | 10.4.0 | **10.5.0** | 10.5.0 |
| webmozart/assert | 2.5.0 | **2.5.1** | 2.5.1 |
| muni-graneros/laravel-muni-shared | 1.24.0 | **1.26.0** | 1.24.1 |

Fijados (salto mayor excluido por el arquitecto): `bezhansalleh/filament-shield` 4.2.0,
`muni-graneros/laravel-muni-ui` 0.19.0, `spatie/laravel-permission` 7.4.2.
Sin cambios (la base ya tenía la versión del PR o una posterior): `egulias/email-validator` 4.0.5,
`league/csv` 9.30.0, `symfony/polyfill-php85` 1.44.0.

Subidas transitivas de `--with-dependencies`: `symfony/*` 8.1 → 8.2, `league/commonmark` 2.10.7 → 2.10.10,
`league/uri*`, `nyholm/psr7` 1.8.3, `spatie/db-dumper` 4.2.0, `vlucas/phpdotenv` 5.8.1,
`laravel/prompts` 0.3.28; entra `symfony/polyfill-deepclone` y sale `symfony/polyfill-uuid`.

## Commits (locales)

- `6e8d29d` — `chore(deps): integra las actualizaciones menores del PR #162` (solo `composer.lock`)
- `03be5a8` — `chore(deps): republica los assets de Filament 5.12.0 en public/` (24 archivos bajo
  `public/{js,css}/filament/`; `public/fonts/filament/` no cambió)

## Verificaciones (todas en `verificacion.txt`, con su código de salida real)

Tarea 1 — las 6 del plan, más 3 que cubren el riesgo del plan:

| # | Verificación | exit |
|---|---|---|
| rojo | mínimos del PR + paquetes fijados (helper, **rojo antes del cambio**) | 1 |
| rojo | `filament:assets` + `git diff --quiet -- public/` (**rojo antes del cambio**) | 1 |
| 1 | `composer audit --no-dev --locked` sin avisos | 0 |
| 2 | `composer validate` | 0 |
| 3 | suite Unit contra la base (21 skipped, 197 passed, 1333 assertions) | 0 |
| 4 | `sin-mayores.sh` (62 cambios, 0 saltos mayores) | 0 |
| 5 | `filament:assets` sin diferencias en `public/` | 0 |
| 6 | solo cambian `composer.*` y `public/*/filament/` | 0 |
| + | mínimos del PR + fijados (verde) | 0 |
| + | suite Feature completa (1 skipped, 1126 passed, 4129 assertions) | 0 |
| + | Pint `--test` (568 archivos) y PHPStan nivel 8 (0 errores) | 0 |

Final — `comparar-unit.sh`, `composer audit`, `red-team-fuzzer .` (0 alto, 0 medio) y
`universal-pattern-detector --with-semgrep .` (0 alto; los 14 medios y 33 bajos están todos en los
assets JS servidos de Filament, no en código del repo): los cuatro en 0.

Las tres verificaciones que el plan no pedía (Feature, Pint, PHPStan) se corrieron porque el cambio
toca Filament de punta a punta y shield 4.2.0 era justamente el punto que el arquitecto apartó
(la 4.3 da 500 en el panel de roles): sin ellas, el plan no comprobaba que Filament 5.12 + shield
4.2.0 sigan conviviendo.

## Notas y desviaciones

- **Sin bloqueo**: no hizo falta `bloqueo.md`. El plan se cumple entero.
- El helper de mínimos quedó **fuera del repo**, en
  `/home/cesar/ai-worktrees/dev26/deps/versiones-minimas.sh` (junto a `sin-mayores.sh`), para que las
  verificaciones 4 y 5 sean reproducibles sin ensuciar el diff.
- `universal-pattern-detector` avisó de **7 archivos sin analizar** (semgrep: timeout o parsing parcial)
  — todos assets de Filament; el resultado no cubre ese 100 % del alcance.
- Entorno efímero de las pruebas (MariaDB, Redis y Typesense propios en loopback, `.env` temporal):
  los containers y el volumen quedaron eliminados salvo el volumen `deps-lg-ts-data`, que el guard de
  `docker volume rm` no dejó borrar (vacío, sin uso). El `.env` temporal se borró.
- Fuera de alcance respetado: sin push, sin PR, sin CI, sin tocar código de aplicación, tests ni
  workflows; `composer.json` y `composer.lock` son los únicos archivos de código que cambian.
