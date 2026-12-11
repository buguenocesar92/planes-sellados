# Reporte — filament-5-12-2-seguridad

## Tarea 1 (ronda 1 + ampliación ronda 2) — commit `8a86ce6`

### Ronda 1 (conservada)

- Rojo: `composer audit` salió 1 con 25 avisos en 12 paquetes (filament/*, league/csv, symfony/*).
- `composer.json`: `filament/filament` `^5.10.1` → `^5.12.2` (único cambio en `composer.json`).
- `composer update "filament/*" --with-dependencies --no-interaction --no-scripts`: salida 0, sin
  `--with-all-dependencies`. `filament-shield` intacto en 4.2.0; Livewire solo sube de parche (4.4.8 → 4.4.10).
- `composer install --no-interaction`: salida 0, scripts completos (incluido `filament:upgrade`).

### Ronda 2

**Decisión que conviene revisar:** la ronda 1 había dejado nueve `symfony/*` en **8.2.0** (console, error-handler,
event-dispatcher, finder, html-sanitizer, http-foundation, process, string y var-dumper), arrastrados por
`--with-dependencies`. En `origin/develop` no había ninguno en 8.2, así que la nueva comprobación `sin-symfony-8.2`
no admitía excepción. Para cumplirla, a esos paquetes también los fijé en la serie 8.1 con `--with`. El resultado
queda en el último parche 8.1, **siempre en la versión de `origin/develop` o por encima**: comparados con develop,
ninguno baja. Comparados con el árbol de la ronda 1, sí bajan de 8.2.0 a 8.1.x, y además desaparece
`symfony/polyfill-deepclone`, que había entrado con 8.2. `symfony/mime` subía a 8.2.0 como dependencia de mailer,
así que también lo fijé en `~8.1.0`. No hubo cambios en `composer.json`.

Dry-run previo (sin 8.2 ni versiones mayores) y luego el comando real (registrado en `verificacion.txt`, tarea 1):

```
composer update symfony/mailer symfony/routing symfony/mime symfony/console symfony/error-handler
  symfony/event-dispatcher symfony/finder symfony/html-sanitizer symfony/http-foundation symfony/process
  symfony/string symfony/var-dumper --with "symfony/mailer:~8.1.12" --with "symfony/routing:~8.1.12"
  --with "symfony/mime:~8.1.0" --with "symfony/console:~8.1.0" --with "symfony/error-handler:~8.1.0"
  --with "symfony/event-dispatcher:~8.1.0" --with "symfony/finder:~8.1.0" --with "symfony/html-sanitizer:~8.1.12"
  --with "symfony/http-foundation:~8.1.0" --with "symfony/process:~8.1.0" --with "symfony/string:~8.1.0"
  --with "symfony/var-dumper:~8.1.0" --with-dependencies --no-interaction
```

`league/csv` ya quedó en 9.30.0 en la ronda 1, y `symfony/http-kernel` en 8.1.13: el audit no volvió a nombrarlos.

Verde (todos con salida 0 en `verificacion.txt`, tarea 1):
- `composer audit --locked --no-dev --format=plain` → «No security vulnerability advisories found».
- Versiones `filament/*` → `filament>=5.12.2 ['v5.12.2']`.
- `composer validate --no-check-publish --strict` → válido.
- `sin-symfony-8.2` → OK.
- PHPStan → `[OK] No errors`. Pint `--test` → passed.

### Paquetes que cambiaron (origin/develop → HEAD)

Los que no son `filament/*` llevan ⚠.

- ⚠ blade-ui-kit/blade-icons: 1.10.1 → 1.11.0
- ⚠ composer/class-map-generator: 1.8.0 → 1.9.0
- ⚠ egulias/email-validator: 4.0.4 → 4.0.5
- filament/actions, filament, forms, infolists, notifications, query-builder, schemas, support, tables, widgets: v5.11.0 → v5.12.2
- filament/upgrade: v5.10.1 → v5.12.2
- ⚠ kirschbaum-development/eloquent-power-joins: 4.3.4 → 4.3.6
- ⚠ laravel/prompts: v0.3.27 → v0.3.28
- ⚠ league/csv: 9.28.0 → 9.30.0
- ⚠ league/uri: 7.10.0 → 7.10.1
- ⚠ league/uri-components: 7.8.1 → 7.10.1
- ⚠ league/uri-interfaces: 7.10.0 → 7.10.1
- ⚠ livewire/livewire: v4.4.8 → v4.4.10
- ⚠ masterminds/html5: 2.11.0 → 2.12.0
- ⚠ nette/php-generator: v4.2.2 → v4.2.4
- ⚠ openspout/openspout: v4.32.0 → v4.33.0
- ⚠ paragonie/constant_time_encoding: v3.1.3 → v3.1.5
- ⚠ phpstan/phpstan: 2.3.1 → 2.3.7
- ⚠ rector/rector: 2.7.0 → 2.9.2
- ⚠ spatie/invade: 2.1.1 → 2.2.0
- ⚠ symfony/console: v8.1.11 → v8.1.12
- ⚠ symfony/finder: v8.1.11 → v8.1.13
- ⚠ symfony/html-sanitizer: v8.1.11 → v8.1.13
- ⚠ symfony/http-foundation: v8.1.11 → v8.1.13
- ⚠ symfony/http-kernel: v8.1.11 → v8.1.13
- ⚠ symfony/mailer: v8.1.10 → v8.1.12
- ⚠ symfony/mime: v8.1.10 → v8.1.12
- ⚠ symfony/polyfill-php85: v1.43.0 → v1.44.0
- ⚠ symfony/process: v8.1.10 → v8.1.12
- ⚠ symfony/routing: v8.1.11 → v8.1.12
- ⚠ symfony/string: v8.1.10 → v8.1.13
- ⚠ symfony/var-dumper: v8.1.10 → v8.1.12
- ⚠ ueberdosis/tiptap-php: 2.2.0 → 2.2.1

(`symfony/error-handler` y `symfony/event-dispatcher` quedan igual que en develop: 8.1.10 y 8.1.5.)

### Assets regenerados por `filament:upgrade` (en el mismo commit)

`public/css/filament/filament/app.css` y 24 archivos bajo `public/js/filament/**` (filament, forms, notifications,
schemas, support, tables, widgets). No hubo arreglos de código.

## Tarea 2

- Suite completa: **suite no corrida en local; queda al CI del PR.** `tools/dev/test-aislado.sh f5122` salió 1 con
  «No corre calify-fit-api-app-mariadb: levanta el stack (make up) en el checkout principal.» (registrado en
  `verificacion.txt`, tarea 2). No había ningún contenedor de calify corriendo, ni MariaDB ni el carril
  `calify-pgtest-postgres`, y el plan prohíbe levantar nada. Lo sustituí por la comprobación del plan:
  `php artisan --version && php artisan route:list --except-vendor > /dev/null && echo arranca`, que salió 0
  (`Laravel Framework 13.42.0`, `arranca`; el worktree no tiene `.env` y aun así arranca).
- `red-team-fuzzer .` → 0 (0 ALTO, 0 MEDIO).
- `universal-pattern-detector --with-semgrep .` → 0, con **0 ALTO, 22 MEDIO y 34 BAJO**
  (`verificacion.txt:763`). Los 22 MEDIO son `js-innerhtml-variable` de semgrep y los BAJO son olores de código
  («switch con muchas ramas»); todos caen en el JS minificado de Filament bajo `public/js/filament/**` que publica
  `filament:upgrade`: código de terceros, no editable aquí. Además, **6 archivos quedaron sin analizar**
  (`verificacion.txt:754-759`): `forms/components/code-editor.js`, `markdown-editor.js`, `rich-editor.js`,
  `support/support.js` y `widgets/components/chart.js` por timeout de semgrep, y `forms/components/color-picker.js`
  por parseo parcial. El resultado no cubre todo el alcance.
- `sin-atribucion` → OK.
- `git status --porcelain` de composer.json, composer.lock, app, config, resources, routes y tests → sin salida.

**Compuerta de entrega:** la corrí a mano y sale 1 con «Verificación en rojo (tarea 2, exit 1):
~/bin/carga-segura cal-f5122-pest -- tools/dev/test-aislado.sh f5122». Es justamente el bloque de la suite que no
pudo correr porque el stack no estaba levantado. `verificacion.txt` no se edita, así que ese par queda en rojo hasta
que alguien, con el stack levantado, repita el mismo comando o el CI del PR cubra la suite.

## Ronda de corrección 1 (revision-1.md)

- **Arreglo de test por Livewire 4.4.10** (autorizado por el plan): `tests/Feature/MfaProtegeAccionesTest.php`, helper
  `actualizacionLivewireDesde()`. Guarda la ruta que ya resolvía (`$ruta = …->match(...)`) y fija
  `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()]` antes de firmar, para que
  `PersistentMiddleware` (línea 195) no aborte con 404 al comparar contra `memo.path`. Sin tocar aserciones.
  Commit `f26f7c2`. Pint `--test` y PHPStan repetidos (tarea 1) → 0.
- **Test no corrido en local:** el stack de calify no está levantado (`calify-pgtest-*` y `calify-fit-api-app-redis`
  detenidos, `calify-fit-api-app-frankenphp` solo creado; no hay MariaDB). Por indicación de la revisión no se levantó
  ni se corrió `tools/dev/test-aislado.sh f5122 tests/Feature/MfaProtegeAccionesTest.php`: **pendiente del CI del PR.**
- Resumen de `universal-pattern-detector` corregido con las cifras reales (arriba, Tarea 2).

## Deuda

- Suite de Pest sin correr en local (stack de calify apagado; no se levanta por regla del plan): queda al CI del PR.
