# Plan deps-1129: Filament 5.12.1 y menores seguros — control-acceso-graneros

Worktree `/home/cesar/ai-worktrees/control-acceso-graneros-deps1129`, rama `bugfix/claude-deps-20261129`, base
`origin/develop` = `1df6e934edbf6c3dff28a0adf61f4c5242732079` (verificado con `ls-remote` el 29-nov 14:45; HEAD = base,
worktree limpio).
**Solo local:** commits locales, sin push, sin PR, sin CI (los publica el arquitecto).

Reglas de ejecución:
- Todo lo pesado (composer, pest, phpstan, pint, artisan) va SOLO por `~/bin/carga-segura <nombre> -- <cmd>`, de a uno.
- Commits: `git -c core.fsmonitor= commit --only -- <rutas>`, mensaje en español, **sin atribución a IA**.
- Credenciales de composer solo en el entorno del comando (nunca `composer config --global`, nunca `auth.json`,
  nunca imprimir el token). Antes de cada comando composer:
  `export COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}"`
- `C` abrevia `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` y `P85` abrevia
  `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 en contenedor sin red, con intl/zip/gd/redis; monta el directorio
  actual). En los comandos se escriben completos.
- `verificar.sh` = `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.

## Diagnóstico

Reemplaza al PR rojo de dependabot **#186** (`dependabot/composer/develop/menores-2af76b6b6c`, «menores», 6 updates).
El grupo «menores» cuela cambios que no se aceptan:

| Paquete | develop (lock) | #186 propone | Este carril | Por qué |
|---|---|---|---|---|
| filament/filament (+ actions, forms, infolists, notifications, query-builder, schemas, support, tables, widgets) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| filament/upgrade (dev) | v5.12.0 | v5.12.1 | **v5.12.1** | parche |
| spatie/laravel-csp | 3.31.1 | 3.32.0 | **3.32.0** | menor, dentro de `^3.29` |
| bezhansalleh/filament-shield | 4.2.0 | 4.3.1 | **4.2.0 (fijo)** | 4.3.1 da 500 en el panel de roles; `composer.json` fija `~4.2.0` y `tests/Unit/PinDeFilamentShieldTest.php` lo exige |
| muni-graneros/laravel-muni-mfa | v1.26.2 | v1.26.3 | **v1.26.2 (fijo)** | se mantiene la del lock de develop; `tests/Unit/MfaVersion1262Test.php` la fija |
| muni-graneros/laravel-muni-ui | v0.22.2 | v0.22.4 | **v0.22.2 (fijo)** | se mantiene la del lock de develop; `tests/Unit/MuniUiVersion0222Test.php` la fija |
| spatie/laravel-permission | 7.4.2 | — | **7.4.2 (fijo)** | 8.x es mayor |
| laravel/framework | v13.44.1 | — | sin cambio | ya en el objetivo |
| livewire/livewire | v4.4.10 | — | sin cambio | ya en el objetivo |

Prueba en seco del arquitecto (29-nov 14:55, `--dry-run`, rc=0): cambian exactamente 12 paquetes (10 `filament/*` de
arriba, `filament/upgrade`, `spatie/laravel-csp`), 0 altas, 0 bajas, «No security vulnerability advisories found».
`composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- `vendor/` está enlazado con `cp -al` desde `~/ai-worktrees/control-acceso-graneros-deps/vendor` y está **desfasado**
  (`muni-graneros/laravel-muni-ui v0.21.0` instalado, `v0.22.2` en el lock). Se sincroniza con `composer install` antes
  de medir. Nunca editar archivos de `vendor/` en sitio (el enlace duro tocaría el otro worktree); composer borra y
  re-extrae, eso sí es seguro.
- Host con PHP 8.4 sin intl/zip; `config.platform.php = 8.5` e imagen 8.5: composer con `--ignore-platform-reqs`,
  artisan y pest con php85.
- Dockerfile con `--no-scripts`: la imagen sirve los assets commiteados en `public/{js,css,fonts}/filament` (54
  archivos versionados). Patrón previo: `87f7d70 chore(deps): republica los assets de Filament 5.12.0 en public/`.
- `tests/Feature/DocumentacionNoMienteTest.php:49` compara la tabla «Versiones de ESTE repo» del `CLAUDE.md`
  (`CLAUDE.md:280`: `filament/filament | v5.12.0`) con `composer.lock`: rompe tras el bump hasta actualizarla.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel, no Filament). No hay
  override de Filament ni test de huella sobre él: nada que re-copiar.
- `NotificationMailbox` de Filament 5.12: `grep -rnE "filament\.notifications|NotificationMailbox" tests app resources`
  no encuentra nada. Los `->assertNotified(...)` (`tests/Feature/BridgeResourceTest.php:81`,
  `tests/Feature/LlaveDeCuentaDelLimitadorTest.php:87`) usan el helper de Filament, que ya lee el mailbox. No se toca.

## Tarea 1: sincronizar vendor y subir Filament 5.12.1 + laravel-csp 3.32.0

1. Sincronizar `vendor/` con el lock de develop, sin tocar el lock:
   `~/bin/carga-segura deps1129-ca-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
   y comprobar `git -c core.fsmonitor= diff --quiet -- composer.lock composer.json`.
2. Línea base de la suite Unit sobre develop (queda en `.superpowers/`, que está en `.gitignore`; no se commitea):
   `~/bin/carga-segura deps1129-ca-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/base-unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/base-unit.log > .superpowers/minimax/deps-1129/base-unit.txt; grep -E "Tests:" .superpowers/minimax/deps-1129/base-unit.log | tail -1`
   (referencia del 28-nov: `1 failed, 16 skipped, 196 passed`; el fallo previo es de `RedisEndurecidoTest`).
3. Actualizar, exactamente:
   `~/bin/carga-segura deps1129-ca-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp -W --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   Debe dar las mismas 12 operaciones de la prueba en seco. Si aparece otro paquete, **detenerse** y reportar.
4. Solo cambia `composer.lock`. Commit:
   `git -c core.fsmonitor= commit --only -m "chore(deps): Filament 5.12.1 y laravel-csp 3.32.0; reemplaza #186 sin filament-shield 4.3, muni-mfa 1.26.3 ni muni-ui 0.22.4" -- composer.lock`

Verificación (cada una con `verificar.sh deps-1129 1 '<cmd>'`):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-mfa v1.26.2" -e "muni-graneros/laravel-muni-ui v0.22.2" -e "spatie/laravel-csp 3.32.0" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 18`
2. `test "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079..HEAD -- composer.json composer.lock)" = composer.lock`
3. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 1df6e934edbf6c3dff28a0adf61f4c5242732079 composer.lock`
4. `diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `~/bin/carga-segura deps1129-ca-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
6. `~/bin/carga-segura deps1129-ca-validate -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
7. `~/bin/carga-segura deps1129-ca-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
8. `~/bin/carga-segura deps1129-ca-pint -- ./vendor/bin/pint --test`
9. `~/bin/carga-segura deps1129-ca-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > .superpowers/minimax/deps-1129/unit.log 2>&1; grep -E "Tests:" .superpowers/minimax/deps-1129/unit.log | tail -1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .superpowers/minimax/deps-1129/unit.log > .superpowers/minimax/deps-1129/unit.txt; comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt; test -z "$(comm -13 .superpowers/minimax/deps-1129/base-unit.txt .superpowers/minimax/deps-1129/unit.txt)"`

## Tarea 2: republicar los assets de Filament 5.12.1 (commit propio)

1. `~/bin/carga-segura deps1129-ca-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`
   Si artisan exige `.env`/`APP_KEY`: `.env` temporal copiado de `.env.example` con un `APP_KEY` de prueba generado en
   el momento (`base64:` + 32 bytes aleatorios); **nunca se commitea** y se borra al terminar (`rm -f .env`). No leer
   ni copiar ningún `.env` real.
2. Solo pueden cambiar archivos bajo `public/js/filament/`, `public/css/filament/`, `public/fonts/filament/`. Cualquier
   otra ruta modificada se revierte con `git checkout -- <ruta>` y se reporta.
3. Commit (solo si hubo cambios):
   `git -c core.fsmonitor= add -A -- public/js/filament public/css/filament public/fonts/filament && git -c core.fsmonitor= commit --only -m "chore(deps): republica los assets de Filament 5.12.1 en public/" -- public/js/filament public/css/filament public/fonts/filament`

Verificación (`verificar.sh deps-1129 2 '<cmd>'`):
1. `~/bin/carga-segura deps1129-ca-assets2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets > /dev/null && git -c core.fsmonitor= diff --quiet -- public/ && test -z "$(git -c core.fsmonitor= ls-files --others --exclude-standard -- public/)"`
2. `test ! -e .env`
3. `test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079..HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/.*)$")"`

## Tarea 3: tabla de versiones del CLAUDE.md

`tests/Feature/DocumentacionNoMienteTest.php` exige que la tabla «Versiones de ESTE repo» coincida con el lock (no pide
MariaDB: solo lee archivos).

1. Registrar el rojo antes de editar:
   `verificar.sh deps-1129 3 --rojo '~/bin/carga-segura deps1129-ca-doc -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php --colors=never'`
2. En `CLAUDE.md:280` cambiar `v5.12.0` por `v5.12.1` en la fila `filament/filament`. Ningún otro cambio en el archivo.
3. Commit: `git -c core.fsmonitor= commit --only -m "docs: CLAUDE.md declara Filament 5.12.1" -- CLAUDE.md`

Verificación (`verificar.sh deps-1129 3 '<cmd>'`):
1. `~/bin/carga-segura deps1129-ca-doc2 -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MuniUiVersion0222Test.php tests/Unit/MfaVersion1262Test.php --colors=never`
2. `test "$(git -c core.fsmonitor= diff 1df6e934edbf6c3dff28a0adf61f4c5242732079..HEAD -- CLAUDE.md | grep -cE "^[-+][^-+]")" = 2`

## Final

Registrar con `verificar.sh deps-1129 final '<cmd>'`:
1. `~/bin/carga-segura deps1129-ca-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
2. `~/bin/carga-segura deps1129-ca-fin-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
3. `~/bin/carga-segura deps1129-ca-fin-pint -- ./vendor/bin/pint --test`
4. La orden 9 de la Tarea 1 (Unit sin fallos nuevos frente a `base-unit.txt`), con nombre `deps1129-ca-fin-unit`.
5. `test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"`
6. `~/bin/carga-segura deps1129-ca-rtf -- red-team-fuzzer .`
7. `~/bin/carga-segura deps1129-ca-upd -- universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #186 (lo hace el arquitecto al publicar).
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-mfa` 1.26.3, `muni-graneros/laravel-muni-ui`
  0.22.4+, `spatie/laravel-permission` 8.x: quedan como en el lock de develop.
- `composer.json`, npm (`package.json`, `e2e/`), workflows, Dockerfile, código y tests de la aplicación, salvo
  `CLAUDE.md` en la Tarea 3.
- Otros publicadores (`vendor:publish --tag=laravel-assets`, `filament:upgrade`): solo se corre `filament:assets`.
- La suite Feature que pide MariaDB (`DB_DATABASE=sistema_test`) y el E2E: los corre el CI.
- Fallos de la suite Unit que ya existen en develop (quedan en `base-unit.txt`).
- `~/.claude` y el arnés de revisión.

PLAN_LISTO
