# Plan deps-1129: Filament 5.12.1 y menores seguros — feria-graneros

Worktree `/home/cesar/ai-worktrees/feria-graneros-deps1129`, rama `bugfix/claude-deps-20261129`, base
`origin/develop` = `514581a34ecbf213f12df23fed1d41bd09327143` (verificado con `ls-remote` el 29-nov 14:45; HEAD = base
más el commit de este plan, worktree limpio).
**Solo local:** commits locales, sin push, sin PR, sin CI (los publica el arquitecto).

Reglas de ejecución:
- Todo lo pesado (composer, pest, phpstan, pint, artisan) va SOLO por `~/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- Commits: `git -c core.fsmonitor= commit --only -- <rutas>`, mensaje en español, **sin atribución a IA**.
- Credenciales de composer solo en el entorno del comando (nunca `composer config --global`, nunca `auth.json`,
  nunca imprimir el token). Antes de cada comando composer:
  `export COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}"`
- composer = `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`; artisan y pest con
  `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 en contenedor sin red, con intl/zip/gd/redis; monta el directorio
  actual). En los comandos se escriben completos.
- `verificar.sh` = `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.
- **No tocar** `config/sentry.php` ni `app/Support/VariableDeEntorno.php`: son del PR #145, que resuelve otro carril.

## Diagnóstico

Reemplaza al PR rojo de dependabot **#156** (`dependabot/composer/develop/menores-f59ec93e40`, «menores», 6 updates):

| Paquete | develop (lock) | #156 propone | Este carril | Por qué |
|---|---|---|---|---|
| filament/filament (+ actions, forms, infolists, notifications, query-builder, schemas, support, tables, widgets) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| filament/upgrade (dev) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| spatie/laravel-csp | 3.31.1 | 3.32.0 | **3.32.0** | menor, dentro de `^3.28` |
| inertiajs/inertia-laravel | v3.7.0 | v3.8.0 | **v3.8.0** | menor, dentro de `^3.5` (agrega `Inertia::forgetFlashed()`, sin cambios de contrato) |
| bezhansalleh/filament-shield | 4.2.0 | 4.3.1 | **4.2.0 (fijo)** | 4.3.1 da 500 en el panel de roles; `composer.json` ya fija `~4.2.0` |
| muni-graneros/laravel-muni-ui | v0.22.4 | v0.23.0 | **v0.22.4 (fijo)** | 0.23 es mayor en 0.x; se mantiene la del lock de develop |
| spatie/laravel-permission | 7.4.2 | — | **7.4.2 (fijo)** | 8.x es mayor |
| laravel/framework | v13.44.1 | — | sin cambio | ya en el objetivo |
| livewire/livewire | v4.4.10 | — | sin cambio | ya en el objetivo |

Este repo no usa `laravel-muni-mfa`.

Prueba en seco del arquitecto: ver «Resultado de la prueba en seco» abajo (13 paquetes). `composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- `vendor/` está enlazado con `cp -al` desde `~/ai-worktrees/feria-graneros-deps/vendor` y **coincide** con el lock de
  develop. Igual se corre `composer install` (no-op) para partir de un estado comprobado. Nunca editar archivos de
  `vendor/` en sitio (el enlace duro tocaría el otro worktree).
- Host con PHP 8.4 sin intl/zip; imagen PHP 8.5: composer con `--ignore-platform-reqs`, artisan y pest con php85.
- Dockerfile con `--no-scripts`: la imagen sirve los assets commiteados en `public/{js,css,fonts}/filament` (47
  archivos versionados). Patrón previo: `d4a0142 chore(deps): republica los assets de Filament 5.12.0 en public/`.
- `post-update-cmd` publica también `muni-ui-filament --force`; con `--no-scripts` y muni-ui fijo no se corre.
- Clave de tema del panel: Filament 5.10.2+ ya usa `filament:theme:mode` y `e2e/tests/accesibilidad.spec.ts` ya la
  usa (absorbido). `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php` lo vigila leyendo el vendor: entra en la suite Unit.
- `CLAUDE.md:225-227` declara versiones viejas (`laravel/framework v13.35.0`, `livewire v4.4.7`, `filament v5.10.1`) y
  el título dice «verificado en composer.lock el 2026-10-11». No hay test que lo compare, pero miente: Tarea 3.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel). Ningún override de
  Filament ni test de huella: nada que re-copiar.
- `NotificationMailbox` de Filament 5.12: `grep -rnE "filament\.notifications|NotificationMailbox" tests app resources`
  no encuentra nada. Ningún test lee la sesión de notificaciones.
- La suite Unit de develop ya tiene fallos por falta de MariaDB (`PDOException` en `GeocoderTest`, `ModelsTest`,
  `PersonaResolverTest`; 26 fallos el 28-nov). Se comparan contra una línea base medida en el paso 2.

### Resultado de la prueba en seco

29-nov 15:16, con exactamente la orden del paso 3 más `--dry-run`, rc=0: «Lock file operations: 0 installs, 13
updates, 0 removals»: los 10 `filament/*` (actions, filament, forms, infolists, notifications, query-builder, schemas,
support, tables, widgets) y `filament/upgrade` v5.12.0 → v5.12.1, `inertiajs/inertia-laravel` v3.7.0 → v3.8.0,
`spatie/laravel-csp` 3.31.1 → 3.32.0. Ningún otro paquete. «No security vulnerability advisories found».

## Tarea 1: subir Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0

1. Comprobar `vendor/` contra el lock de develop, sin tocar el lock:
   `~/bin/carga-segura deps1129-fe-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
   y comprobar `git -c core.fsmonitor= diff --quiet -- composer.lock composer.json`.
2. Línea base de la suite Unit sobre develop (en `.superpowers/`, ignorado; no se commitea):
   `~/bin/carga-segura deps1129-fe-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/base-unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/base-unit.log > .superpowers/minimax/deps-1129/base-unit.txt; grep -E "Tests:" .superpowers/minimax/deps-1129/base-unit.log | tail -1`
3. Actualizar, exactamente:
   `~/bin/carga-segura deps1129-fe-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp inertiajs/inertia-laravel -W --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-ui:0.22.4 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   Debe dar las mismas 13 operaciones de la prueba en seco. Si aparece otro paquete, **detenerse** y reportar.
4. Solo cambia `composer.lock`. Commit:
   `git -c core.fsmonitor= commit --only -m "chore(deps): Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0; reemplaza #156 sin filament-shield 4.3 ni muni-ui 0.23" -- composer.lock`

Verificación (cada una con `verificar.sh deps-1129 1 '<cmd>'`):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "inertiajs/inertia-laravel v3.8.0" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-ui v0.22.4" -e "spatie/laravel-csp 3.32.0" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 18`
2. `test "$(git -c core.fsmonitor= diff --name-only 514581a34ecbf213f12df23fed1d41bd09327143..HEAD -- composer.json composer.lock)" = composer.lock`
3. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/feria-graneros-deps1129 514581a34ecbf213f12df23fed1d41bd09327143 composer.lock`
4. `diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `~/bin/carga-segura deps1129-fe-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
6. `~/bin/carga-segura deps1129-fe-validate -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
7. `~/bin/carga-segura deps1129-fe-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
8. `~/bin/carga-segura deps1129-fe-pint -- ./vendor/bin/pint --test`
9. `~/bin/carga-segura deps1129-fe-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/unit.log 2>&1; grep -E "Tests:" .superpowers/minimax/deps-1129/unit.log | tail -1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/unit.log > .superpowers/minimax/deps-1129/unit.txt; comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt; test -z "$(comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt)"`
10. `git -c core.fsmonitor= diff --quiet 514581a34ecbf213f12df23fed1d41bd09327143..HEAD -- config/sentry.php app/Support/VariableDeEntorno.php`

## Tarea 2: republicar los assets de Filament 5.12.1 (commit propio)

1. `~/bin/carga-segura deps1129-fe-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`
   Si artisan exige `.env`/`APP_KEY`: `.env` temporal copiado de `.env.example` con un `APP_KEY` de prueba generado en
   el momento; **nunca se commitea** y se borra al terminar (`rm -f .env`). No leer ni copiar ningún `.env` real.
2. Solo pueden cambiar archivos bajo `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/`. Cualquier
   otra ruta modificada se revierte con `git checkout -- <ruta>` y se reporta.
3. Commit (solo si hubo cambios):
   `git -c core.fsmonitor= add -A -- public/js/filament public/css/filament public/fonts/filament && git -c core.fsmonitor= commit --only -m "chore(deps): republica los assets de Filament 5.12.1 en public/" -- public/js/filament public/css/filament public/fonts/filament`

Verificación (`verificar.sh deps-1129 2 '<cmd>'`):
1. `~/bin/carga-segura deps1129-fe-assets2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets > /dev/null && git -c core.fsmonitor= diff --quiet -- public/ && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard -- public/)"`
2. `test ! -e .env`
3. `test -z "$(git -c core.fsmonitor= diff --name-only 514581a34ecbf213f12df23fed1d41bd09327143..HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/.*)$")"`

## Tarea 3: tabla de versiones del CLAUDE.md

1. En `CLAUDE.md:221` cambiar «verificado en composer.lock el 2026-10-11» por «verificado en composer.lock el
   2026-11-29», y en `CLAUDE.md:225-227` dejar: `| laravel/framework | \`v13.44.1\` |`,
   `| livewire/livewire | \`v4.4.10\` |`, `| filament/filament | \`v5.12.1\` |`. Las filas de `laravel-muni-candados`,
   tailwindcss y vite no se tocan. Ningún otro cambio en el archivo.
2. Commit: `git -c core.fsmonitor= commit --only -m "docs: CLAUDE.md declara las versiones reales del lock (Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1)" -- CLAUDE.md`

Verificación (`verificar.sh deps-1129 3 '<cmd>'`):
1. `for p in laravel/framework livewire/livewire filament/filament; do v=$(jq -r --arg p "$p" "(.packages+.[\"packages-dev\"])[]|select(.name==\$p).version" composer.lock); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "CLAUDE.md no declara $p $v"; exit 1; }; done`
2. `test "$(git -c core.fsmonitor= diff 514581a34ecbf213f12df23fed1d41bd09327143..HEAD -- CLAUDE.md | grep -cE "^[-+][^-+]")" = 8`

## Final

Registrar con `verificar.sh deps-1129 final '<cmd>'`:
1. `~/bin/carga-segura deps1129-fe-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
2. `~/bin/carga-segura deps1129-fe-fin-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. `~/bin/carga-segura deps1129-fe-fin-pint -- ./vendor/bin/pint --test`
4. La orden 9 de la Tarea 1 (Unit sin fallos nuevos frente a `base-unit.txt`), con nombre `deps1129-fe-fin-unit`.
5. `test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"`
6. `~/bin/carga-segura deps1129-fe-rtf -- red-team-fuzzer .`
7. `~/bin/carga-segura deps1129-fe-upd -- universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #156 (lo hace el arquitecto al publicar).
- PR #145 y sus archivos (`config/sentry.php`, `app/Support/VariableDeEntorno.php`): otro carril.
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-ui` 0.23.x, `spatie/laravel-permission` 8.x:
  quedan como en el lock de develop.
- `composer.json`, npm (`package.json`, `e2e/`), workflows, Dockerfile, código y tests de la aplicación, salvo
  `CLAUDE.md` en la Tarea 3.
- Otros publicadores (`vendor:publish --tag=laravel-assets`, `--tag=muni-ui-filament`, `filament:upgrade`): solo se
  corre `filament:assets`.
- La suite Feature que pide MariaDB (incluye `tests/Feature/Inertia/FundacionInertiaTest.php` y los de CSP) y el E2E:
  los corre el CI.
- Fallos de la suite Unit que ya existen en develop (quedan en `base-unit.txt`).
- `~/.claude` y el arnés de revisión.

PLAN_LISTO
