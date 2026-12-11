# Plan deps-1129: reemplazar el PR de dependabot «menores» #192 y subir Filament a 5.12.1 — paginaweb-graneros

Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-deps1129`, rama `bugfix/claude-deps-20261129`, base **origin/develop = `676cf8a688bac7827c21707a85159e667af07a94`** (verificado el
2026-11-29 tras `fetch`; HEAD == origin/develop, árbol limpio, `vendor/` enlazado con `cp -al` y coincide con el lock).
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

Commits: `-m` va ANTES de `--only --` (después de `--` git lo toma como ruta).

Todo comando pesado (composer, pest, phpstan, artisan) va por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Si
`free -g` da < 8 GB disponibles o la carga pasa de 30, esperar (carga-segura ya hace fila sola).
php: `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 del runtime municipal en docker, sin red) para artisan, pest y phpstan;
composer con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` (necesita red; credenciales de github.com SOLO por `COMPOSER_AUTH` en el entorno del
comando, nunca `composer config --global` ni `auth.json` en el repo).

## Preparación (no se commitea)

Los tests Feature y `artisan` necesitan `APP_KEY` (sin él: `MissingAppKeyException`). Antes de la Tarea 2:
`test ! -e .env && cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env`
(`.env` está en `.gitignore`; comprobar con `git -c core.fsmonitor= check-ignore -q .env`). Clave de prueba, nunca
se commitea; `rm -f .env` al terminar la verificación final.

## Diagnóstico

PR #192 de dependabot (grupo «menores», rojo) sube:

```
bezhansalleh/filament-shield   4.2.0  -> 4.3.1   [NO: excluido]
filament/filament              5.12.0 -> 5.12.1  [sí]
muni-graneros/laravel-muni-mfa 1.26.2 -> 1.26.3  [NO: se mantiene la del lock; test la fija]
muni-graneros/laravel-muni-ui  0.21.0 -> 0.23.0  [NO: excluido, otro carril]
spatie/laravel-csp             3.31.1 -> 3.32.0  [sí]
filament/upgrade               5.12.0 -> 5.12.1  [sí]
```

No se fusiona tal cual: cuela saltos que este repo no acepta (ver exclusiones) y parte de un lock viejo. Se rehace el
cambio útil sobre develop actual.

Versiones en el lock de develop (`676cf8a`) → objetivo:

```
laravel/framework           v13.44.1 -> v13.44.1 (sin cambio)
livewire/livewire           v4.4.10  -> v4.4.10  (sin cambio)
filament/* (11 paquetes)    v5.12.0  -> v5.12.1
spatie/laravel-csp          3.31.1   -> 3.32.0
filament-shield 4.2.0 | laravel-permission 7.4.2 | laravel-muni-ui v0.21.0 | laravel-muni-mfa v1.26.2  (fijos)
```

Laravel (`v13.44.1`) y Livewire (`v4.4.10`) **ya están** en el objetivo: no se tocan.

Prueba en seco (2026-11-29, `composer update … --dry-run` con el comando de la Tarea 1):

```
Lock file operations: 0 installs, 12 updates, 0 removals
  filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets} v5.12.0 => v5.12.1
  spatie/laravel-csp 3.31.1 => 3.32.0
No security vulnerability advisories found.   (rc=0)
```

Exclusiones (se fijan con `--with` a la versión actual del lock):
- `bezhansalleh/filament-shield` queda en `4.2.0`: la 4.3.x da 500 en el panel de roles; `tests/Unit/PinDeFilamentShieldTest.php` lo exige.
- `spatie/laravel-permission` queda en `7.4.2`: la 8.x es salto mayor.
- `muni-graneros/laravel-muni-ui` queda en `0.21.0`: el PR la sube 0.21.0 -> 0.23.0 (salto en 0.x); la resuelve otro carril (#182).
- `muni-graneros/laravel-muni-mfa` queda en `1.26.2`: el PR la sube a 1.26.3, pero `tests/Unit/MfaVersion1262Test.php` fija v1.26.2 con referencia `ccd1cd3` en el lock: se mantiene la del lock de develop.

Comprobaciones hechas sobre develop:
- No hay vistas de Filament copiadas con test de huella (`resources/views/vendor/` solo tiene `notifications`
  /`html`/`text` de Laravel; `resources/views/filament/` son vistas propias). Nada que re-copiar.
- Ningún test ni código lee `session('filament.notifications')` (grep en `tests/` y `app/`): el
  `NotificationMailbox` de Filament 5.12 no rompe nada acá. Los `assertNotified` usan el helper de Filament.
- No existe DocumentacionNoMienteTest / ConfiguracionCoherenteTest. Los tests que leen `composer.lock` (PinDeFilamentShieldTest, MfaVersion1262Test, SymfonyMimeVersionTest, PlatformDePhpEnComposerTest, DependabotRegistroGitSinRutaTest) siguen en verde porque los paquetes que miran quedan fijos.
- El Dockerfile instala con `--no-scripts` y el CI falla si `git status --porcelain` de `public/js/filament`,
  `public/css/filament`, `public/fonts/filament` no queda limpio tras instalar: el bump exige `filament:assets` commiteado.

## Patrones de diseño (Refactoring Guru)

No aplica: son actualizaciones de dependencias declaradas en el lock; no hay código de aplicación que diseñar.

## Tarea 1: composer update acotado

1. No editar `composer.json` (las restricciones actuales ya admiten las versiones objetivo).
2. `/home/cesar/bin/carga-segura paginaweb-deps1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.21.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
3. `/home/cesar/bin/carga-segura paginaweb-deps1129-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
4. Resultado esperado: el lock cambia **solo** en los paquetes de la prueba en seco (o un subconjunto de ellos);
   ningún paquete fijado cambia; ningún salto mayor. Solo cambia `composer.lock`.

Verificación (cada una registrada con `verificar.sh … 1`):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/paginaweb-graneros-deps1129 676cf8a688bac7827c21707a85159e667af07a94 composer.lock'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'python3 -c "import json;l={p[\"name\"]:p[\"version\"] for p in json.load(open(\"composer.lock\"))[\"packages\"]};e={\"filament/filament\":\"v5.12.1\",\"filament/support\":\"v5.12.1\",\"filament/upgrade\":\"v5.12.1\",\"spatie/laravel-csp\":\"3.32.0\",\"bezhansalleh/filament-shield\":\"4.2.0\",\"spatie/laravel-permission\":\"7.4.2\",\"muni-graneros/laravel-muni-ui\":\"v0.21.0\",\"muni-graneros/laravel-muni-mfa\":\"v1.26.2\",\"laravel/framework\":\"v13.44.1\",\"livewire/livewire\":\"v4.4.10\"};m=[k for k,v in e.items() if l.get(k)!=v];print(m);exit(1 if m else 0)"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(git -c core.fsmonitor= diff --name-only 676cf8a688bac7827c21707a85159e667af07a94 -- . | grep -vxE "composer\.lock|\.superpowers/.*")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-pint -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 (reemplaza #192; filament-shield, laravel-permission, laravel-muni-ui y laravel-muni-mfa quedan fijos)" --only -- composer.lock`

## Tarea 2: republicar los assets de Filament 5.12.1

Con `vendor/` ya en 5.12.1 y el `.env` temporal de la Preparación:
`/home/cesar/bin/carga-segura paginaweb-deps1129-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`. Solo pueden cambiar archivos bajo `public/js/filament/`,
`public/css/filament/` y `public/fonts/filament/` (el paso del CI mira todo `public/` con `--untracked-files=all`: si `filament:assets` también republica `public/css/asmit/filament-upload` o `public/js/asmit/filament-upload`, esos cambios entran en el mismo commit).

Verificación:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura paginaweb-v2-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets >/dev/null && git -c core.fsmonitor= diff --quiet -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
2. (tras el commit) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 'test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1..HEAD | grep -vE "^public/((js|css|fonts)/filament|(js|css)/asmit)/")"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura pag-v2-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- public/js/filament public/css/filament public/fonts/filament` (añadir `public/css/asmit public/js/asmit` al final si cambiaron)
(si `filament:assets` no produjo cambios, no hay commit y la verificación 2 se omite).

## Final

Registrar con `final`:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-unit -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh paginaweb-graneros /home/cesar/ai-worktrees/paginaweb-graneros-deps1129'` (suite Unit; no pide MariaDB.
   Línea base de develop: 5 fallos previos de CredencialesDeDesarrolloTest en `base-fallos-paginaweb.txt`; exige 0 fallos nuevos.)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura pag-vf-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/Seguridad/CabecerasDeEndurecimientoTest.php tests/Feature/Seguridad/PoliticaDeContenidoTest.php'` (Feature sin MariaDB: assets y CSP con laravel-csp 3.32.0). Línea base en develop con `.env` temporal: 44 passed, rc=0.
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/paginaweb-graneros-deps1129 676cf8a688bac7827c21707a85159e667af07a94 composer.lock'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'red-team-fuzzer .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #192 de dependabot (lo hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x (500 en el panel de roles), `spatie/laravel-permission` 8.x,
  `muni-graneros/laravel-muni-ui` y `muni-graneros/laravel-muni-mfa` 1.26.3 (otro carril).
- Editar `composer.json`, código de la aplicación, workflows o tests, salvo lo que diga una tarea.
- La suite Feature completa y todo lo que pida MariaDB: lo corre el CI.
- Los fallos de la suite Unit que ya existían en develop.
- Tocar `~/.claude`, el arnés de revisión o `verificar.sh`.

PLAN_LISTO
