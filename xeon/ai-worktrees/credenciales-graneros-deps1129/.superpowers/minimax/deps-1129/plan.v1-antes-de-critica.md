# Plan deps-1129: Filament 5.12.1 — credenciales-graneros

Worktree `/home/cesar/ai-worktrees/credenciales-graneros-deps1129`, rama `bugfix/claude-deps-20261129`, base
`origin/develop` = `a22c015dc647696c4001ac86fe19ce41fc2d7979` (verificado con `ls-remote` el 29-nov 14:45; HEAD = base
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

## Diagnóstico

Reemplaza al PR rojo de dependabot **#94** (`dependabot/composer/develop/dependencias-menores-6ddd162993`,
«dependencias-menores», 4 updates):

| Paquete | develop (lock) | #94 propone | Este carril | Por qué |
|---|---|---|---|---|
| filament/filament (+ actions, forms, infolists, notifications, query-builder, schemas, support, tables, widgets) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| filament/upgrade (dev) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| bezhansalleh/filament-shield | 4.2.0 | 4.3.1 | **4.2.0 (fijo)** | 4.3.1 da 500 en el panel de roles; `composer.json` ya fija `~4.2.0` |
| muni-graneros/laravel-muni-ui | v0.22.2 | v0.23.0 | **v0.22.2 (fijo)** | 0.23 es mayor en 0.x; `tests/Feature/MuniUiAlDiaTest.php:14` exige `^0.22` y `v0.22.2` |
| spatie/laravel-permission | 7.4.2 | — | **7.4.2 (fijo)** | 8.x es mayor |
| laravel/framework | v13.44.1 | — | sin cambio | ya en el objetivo |
| livewire/livewire | v4.4.10 | — | sin cambio | ya en el objetivo |

Este repo no usa `laravel-muni-mfa` ni `spatie/laravel-csp`.

Pruebas en seco del arquitecto (29-nov, `--dry-run`, rc=0, «No security vulnerability advisories found»):
- Con `update filament/filament filament/upgrade -W`: **29 operaciones**. Además de Filament arrastra 17 paquetes
  `symfony/*` de 8.1.x a **8.2.0** (console, http-kernel, http-foundation, routing, mailer, mime, process, string,
  translation, uid, var-dumper, ...), quita `symfony/polyfill-uuid` y agrega `symfony/polyfill-deepclone`. Es un salto
  menor de Symfony recién salido que nada pide (Filament 5.12.1 resuelve sin él): **descartado** para este carril.
- Con `update 'filament/*'` **sin `-W`** (la orden del paso 3): **11 operaciones**, solo los 10 `filament/*` (actions,
  filament, forms, infolists, notifications, query-builder, schemas, support, tables, widgets) y `filament/upgrade`
  v5.12.0 → v5.12.1. Ningún otro paquete.
`composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- `vendor/` está enlazado con `cp -al` desde `~/ai-worktrees/credenciales-graneros-deps/vendor` y está **desfasado**
  (`muni-graneros/laravel-muni-ui v0.17.1` instalado, `v0.22.2` en el lock). Se sincroniza con `composer install`
  antes de medir. Nunca editar archivos de `vendor/` en sitio (el enlace duro tocaría el otro worktree).
- Host con PHP 8.4 sin intl/zip; imagen PHP 8.5: composer con `--ignore-platform-reqs`, artisan y pest con php85.
- Dockerfile con `--no-scripts`: la imagen sirve los assets commiteados en `public/{js,css,fonts}/filament` (54
  archivos versionados). Patrón previo: `33d12fa chore(deps): republica los assets de Filament 5.12.0 en public/`.
- `post-update-cmd` publica también `muni-ui-filament --force`; como se usa `--no-scripts` y muni-ui no cambia, no se
  corre ese publicador (los assets de muni-ui quedan como en develop).
- `CLAUDE.md:254-256` declara versiones viejas (`laravel/framework v13.29.0`, `livewire v4.4.2`, `filament v5.7.6`).
  No hay test que lo compare (no existe `DocumentacionNoMienteTest` ni `ConfiguracionCoherenteTest` aquí), pero la
  tabla dice «verificado en composer.lock» y miente: se corrige en la Tarea 3.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel). Ningún override de
  Filament ni test de huella: nada que re-copiar.
- `NotificationMailbox` de Filament 5.12: `grep -rnE "filament\.notifications|NotificationMailbox" tests app resources`
  no encuentra nada. Ningún test lee la sesión de notificaciones.

## Tarea 1: sincronizar vendor y subir Filament 5.12.1

1. Sincronizar `vendor/` con el lock de develop, sin tocar el lock:
   `~/bin/carga-segura deps1129-cr-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
   y comprobar `git -c core.fsmonitor= diff --quiet -- composer.lock composer.json`.
2. Línea base de la suite Unit sobre develop (en `.superpowers/`, ignorado; no se commitea):
   `~/bin/carga-segura deps1129-cr-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/base-unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/base-unit.log > .superpowers/minimax/deps-1129/base-unit.txt; grep -E "Tests:" .superpowers/minimax/deps-1129/base-unit.log | tail -1`
   (referencia del 28-nov: `7 skipped, 99 passed`, sin fallos).
3. Actualizar, exactamente:
   `~/bin/carga-segura deps1129-cr-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update 'filament/*' --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   (sin `-W`, a propósito: ver diagnóstico). Debe dar las mismas 11 operaciones de la prueba en seco. Si aparece otro
   paquete (en especial cualquier `symfony/*`), **detenerse** y reportar.
4. Solo cambia `composer.lock`. Commit:
   `git -c core.fsmonitor= commit --only -m "chore(deps): Filament 5.12.1; reemplaza #94 sin filament-shield 4.3 ni muni-ui 0.23" -- composer.lock`

Verificación (cada una con `verificar.sh deps-1129 1 '<cmd>'`):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-ui v0.22.2" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 16`
2. `test "$(git -c core.fsmonitor= diff --name-only a22c015dc647696c4001ac86fe19ce41fc2d7979..HEAD -- composer.json composer.lock)" = composer.lock`
3. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/credenciales-graneros-deps1129 a22c015dc647696c4001ac86fe19ce41fc2d7979 composer.lock`
4. `diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `~/bin/carga-segura deps1129-cr-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
6. `~/bin/carga-segura deps1129-cr-validate -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
7. `~/bin/carga-segura deps1129-cr-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
8. `~/bin/carga-segura deps1129-cr-pint -- ./vendor/bin/pint --test`
9. `~/bin/carga-segura deps1129-cr-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/unit.log 2>&1; grep -E "Tests:" .superpowers/minimax/deps-1129/unit.log | tail -1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/unit.log > .superpowers/minimax/deps-1129/unit.txt; comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt; test -z "$(comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt)"`
10. `~/bin/carga-segura deps1129-cr-muniui -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/MuniUiAlDiaTest.php --colors=never`

## Tarea 2: republicar los assets de Filament 5.12.1 (commit propio)

1. `~/bin/carga-segura deps1129-cr-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`
   Si artisan exige `.env`/`APP_KEY`: `.env` temporal copiado de `.env.example` con un `APP_KEY` de prueba generado en
   el momento; **nunca se commitea** y se borra al terminar (`rm -f .env`). No leer ni copiar ningún `.env` real.
2. Solo pueden cambiar archivos bajo `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/`. Cualquier
   otra ruta modificada se revierte con `git checkout -- <ruta>` y se reporta.
3. Commit (solo si hubo cambios):
   `git -c core.fsmonitor= add -A -- public/js/filament public/css/filament public/fonts/filament && git -c core.fsmonitor= commit --only -m "chore(deps): republica los assets de Filament 5.12.1 en public/" -- public/js/filament public/css/filament public/fonts/filament`

Verificación (`verificar.sh deps-1129 2 '<cmd>'`):
1. `~/bin/carga-segura deps1129-cr-assets2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets > /dev/null && git -c core.fsmonitor= diff --quiet -- public/ && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard -- public/)"`
2. `test ! -e .env`
3. `test -z "$(git -c core.fsmonitor= diff --name-only a22c015dc647696c4001ac86fe19ce41fc2d7979..HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/.*)$")"`

## Tarea 3: tabla de versiones del CLAUDE.md

1. En `CLAUDE.md:254-256` dejar las tres filas con lo que dice el lock tras la Tarea 1:
   `| laravel/framework | \`v13.44.1\` |`, `| livewire/livewire | \`v4.4.10\` |`, `| filament/filament | \`v5.12.1\` |`.
   Ningún otro cambio en el archivo.
2. Commit: `git -c core.fsmonitor= commit --only -m "docs: CLAUDE.md declara las versiones reales del lock (Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1)" -- CLAUDE.md`

Verificación (`verificar.sh deps-1129 3 '<cmd>'`):
1. `for p in laravel/framework livewire/livewire filament/filament; do v=$(jq -r --arg p "$p" "(.packages+.[\"packages-dev\"])[]|select(.name==\$p).version" composer.lock); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "CLAUDE.md no declara $p $v"; exit 1; }; done`
2. `test "$(git -c core.fsmonitor= diff a22c015dc647696c4001ac86fe19ce41fc2d7979..HEAD -- CLAUDE.md | grep -cE "^[-+][^-+]")" = 6`

## Final

Registrar con `verificar.sh deps-1129 final '<cmd>'`:
1. `~/bin/carga-segura deps1129-cr-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
2. `~/bin/carga-segura deps1129-cr-fin-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. `~/bin/carga-segura deps1129-cr-fin-pint -- ./vendor/bin/pint --test`
4. La orden 9 de la Tarea 1 (Unit sin fallos nuevos frente a `base-unit.txt`), con nombre `deps1129-cr-fin-unit`.
5. `test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"`
6. `~/bin/carga-segura deps1129-cr-rtf -- red-team-fuzzer .`
7. `~/bin/carga-segura deps1129-cr-upd -- universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #94 (lo hace el arquitecto al publicar).
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-ui` 0.23.x, `spatie/laravel-permission` 8.x:
  quedan como en el lock de develop.
- Symfony 8.2 (lo arrastraría `-W`): carril aparte si se quiere.
- `composer.json`, npm, workflows, Dockerfile, código y tests de la aplicación, salvo `CLAUDE.md` en la Tarea 3.
- Otros publicadores (`vendor:publish --tag=laravel-assets`, `--tag=muni-ui-filament`, `filament:upgrade`): solo se
  corre `filament:assets`.
- La suite Feature que pide MariaDB y el E2E: los corre el CI (`MuniUiAlDiaTest` solo lee archivos y sí se corre).
- `~/.claude` y el arnés de revisión.

PLAN_LISTO
