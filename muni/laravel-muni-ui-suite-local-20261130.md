# laravel-muni-ui — suite y PHPStan locales sobre 0.23.0 (2026-11-30)

**Por qué:** los workflows `CI` y `Secretos` del repo están desactivados a mano en GitHub desde el 2026-11-14,
así que 0.22.2, 0.22.3, 0.22.4 y 0.23.0 (PR #48, #49, #50) entraron sin ninguna verificación. Esta corrida local
la pidió el coordinador para no dejarlas sin comprobar. No reemplaza al CI.

**Resultado: verde, con las dependencias instaladas y con las más nuevas que admite `composer.json`.**
PHPStan sin errores, Pint sin diferencias, gitleaks sin hallazgos y Pest 1.561 pasadas, 28 omitidas, 0 fallos
(7.597 aserciones) en las dos combinaciones. Detalle de la segunda en «Dependencias al día», al final.

## Qué se corrió

- Código: worktree del PR #51 en `53d6b6f`. Difiere de la etiqueta `v0.23.0` solo en `README.md`, `CHANGELOG.md`
  y `docs/PENDIENTE.md` (`git diff --stat v0.23.0 HEAD`).
- Xeon, por `~/bin/carga-segura`. PHP 8.4.28.
- Dependencias: copia del `vendor/` del checkout principal, no una instalación limpia: laravel/framework 13.38.0,
  filament 5.10.3, livewire 4.4.8, pest 4.7.8, larastan 3.11.0, testbench 11.2.0, laravel-muni-shared 1.16.0.
- Comandos, los mismos del workflow: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y `./vendor/bin/pest`.

## Corridas

| Corrida | PHPStan | Pest | Registro |
|---|---|---|---|
| 1, tal cual | `[OK] No errors` | 4 fallos, 28 omitidas, 1.557 pasadas | `laravel-muni-ui-suite-local-20261130-corrida1.log` |
| 2, con `CACHE_STORE=array` | no se repitió | 0 fallos, 28 omitidas, 1.561 pasadas (7.597 aserciones) | `laravel-muni-ui-suite-local-20261130-corrida2.log` |

## Los 4 fallos de la corrida 1 son del entorno local, no del código

Los cuatro son de `Tests\PanelArcopTest` y dan `no such table: cache_locks`. Causa comprobada: el `vendor/` del
checkout principal tiene un `.env` residual (13-sep) en `vendor/orchestra/testbench-core/laravel/` con
`CACHE_STORE=database`; el buzón de avisos de Filament pide un candado de caché
(`NotificationMailbox.php:183`) y la base en memoria no tiene esa tabla. El valor por defecto de testbench es
`array`; con él los 16 casos del archivo pasan. Una instalación limpia (la del CI) no tiene ese `.env`.

## Lo que esta corrida NO verifica

- **Las 28 omitidas** son los bancos que necesitan Chromium y la reja de accesibilidad (`a11y`): no corrieron.
- El job del catálogo (`demo/catalogo`: construir y verificar con navegador).
- `gitleaks dir` sobre el árbol completo y `gitleaks git` sobre todo el historial: acá se escaneó solo el rango
  `v0.22.1..v0.23.0`. `strix-guard` no se corrió aparte (en el repo es un hook, sin modo de escanear un rango).
- `node_modules/` es el del checkout principal, con un `package-lock.json` anterior al de `develop`.

## Pendiente

- César: decidir si se reactivan los workflows (`ci-repos-publicos-decision-20261123.md`).
- Sesión de muni-ui: borrar el `.env` residual del `vendor/` del checkout principal o reinstalar, para que la
  suite local no falle por entorno.

## Dependencias al día (corridas 3 y 4, 03:25–03:31)

Worktree aparte y desechable en la etiqueta `v0.23.0` (`2c7d25a`), sin tocar el `vendor/` del checkout principal.
`composer update` sin `composer.lock` resolvió: laravel/framework **13.44.1**, filament **5.12.2**, livewire 4.4.10,
laravel-muni-shared 1.27.0, testbench 11.3.0, larastan 3.15.0, pint 1.32.3, pest 4.7.8. Sin `.env` residual.

| Verificación | Resultado | Registro |
|---|---|---|
| `./vendor/bin/pint --test` | pasa | corrida3.log |
| `./vendor/bin/phpstan analyse` | `[OK] No errors` | corrida3.log |
| `gitleaks git --log-opts="v0.22.1..v0.23.0"` con `.gitleaks.toml` (gitleaks 8.30.1) | 12 commits, sin hallazgos | corrida3.log |
| `./vendor/bin/pest`, corrida 3 | 14 fallos, 28 omitidas, 1.547 pasadas | corrida3.log |
| `./vendor/bin/pest`, corrida 4, tras `npm ci` | 0 fallos, 28 omitidas, 1.561 pasadas (7.597 aserciones) | corrida4.log |

Los 14 fallos de la corrida 3 son un error de preparación de esta sesión, no del paquete: el worktree nuevo no
tenía `node_modules/`, y el caso «genera el banco de navegador» de 14 archivos exige `alpinejs` y
`@alpinejs/focus`. Con `npm ci` (el `package-lock.json` de la etiqueta) pasan.

## Versión 0.23.1 (corrida 5)

La 0.23.1 (PR #52) se fusionó el 2026-11-30 sin verificaciones, igual que las anteriores. Corrida
sobre `develop` `086519a` integrado en la rama de documentación (`b6c4c41`), tras `composer update`:
Laravel 13.44.1, Filament 5.12.2, Livewire 4.4.10, `laravel-muni-shared` 1.27.0.

- Pint `--test`: pasa (rc 0).
- PHPStan: `[OK] No errors` (rc 0), ya sin el baseline que la 0.23.1 eliminó.
- Pest: 1.573 pasaron, 28 omitidas, 0 fallos, 7.650 aserciones (rc 0).

No cubierto: bancos de Chromium, catálogo, gitleaks sobre `v0.23.0..v0.23.1`, y la 0.23.1 contra
Filament 5.10.3. Registro: `laravel-muni-ui-suite-local-20261130-corrida5.log`.
