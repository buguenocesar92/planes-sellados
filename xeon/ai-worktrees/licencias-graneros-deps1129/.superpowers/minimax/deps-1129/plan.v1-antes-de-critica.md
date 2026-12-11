# Plan deps-1129: reemplazar el PR de dependabot «menores» #178 y subir Filament a 5.12.1 — licencias-graneros

Worktree `/home/cesar/ai-worktrees/licencias-graneros-deps1129`, rama `bugfix/claude-deps-20261129`, base **origin/develop = `01423a62f80315cf6bef94cf412647e9df99687b`** (verificado el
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

PR #178 de dependabot (grupo «menores», rojo) sube:

```
bezhansalleh/filament-shield  4.2.0  -> 4.3.1   [NO: excluido]
filament/filament             5.12.0 -> 5.12.1  [sí]
muni-graneros/laravel-muni-ui 0.19.0 -> 0.23.0  [NO: excluido, otro carril]
spatie/laravel-csp            3.31.1 -> 3.32.0  [sí]
typesense/typesense-php       6.0.0  -> 6.1.1   [sí]
filament/upgrade              5.12.0 -> 5.12.1  [sí]
```

No se fusiona tal cual: cuela saltos que este repo no acepta (ver exclusiones) y parte de un lock viejo. Se rehace el
cambio útil sobre develop actual.

Versiones en el lock de develop (`01423a6`) → objetivo:

```
laravel/framework           v13.44.1 -> v13.44.1 (sin cambio)
livewire/livewire           v4.4.10  -> v4.4.10  (sin cambio)
filament/* (11 paquetes)    v5.12.0  -> v5.12.1
spatie/laravel-csp          3.31.1   -> 3.32.0
typesense/typesense-php     v6.0.0   -> v6.1.1
php-http/discovery          1.20.0   -> 1.21.0   (dependencia de typesense)
bezhansalleh/filament-shield 4.2.0 | spatie/laravel-permission 7.4.2 | laravel-muni-ui v0.19.0  (fijos)
```

Laravel (`v13.44.1`) y Livewire (`v4.4.10`) **ya están** en el objetivo: no se tocan.

Prueba en seco (2026-11-29, `composer update … --dry-run` con el comando de la Tarea 1):

```
Lock file operations: 0 installs, 14 updates, 0 removals
  filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets} v5.12.0 => v5.12.1
  php-http/discovery 1.20.0 => 1.21.0
  spatie/laravel-csp 3.31.1 => 3.32.0
  typesense/typesense-php v6.0.0 => v6.1.1
No security vulnerability advisories found.   (rc=0)
```

Exclusiones (se fijan con `--with` a la versión actual del lock):
- `bezhansalleh/filament-shield` queda en `4.2.0`: la 4.3.x da 500 en el panel de roles y cambia la colocación de policies y las claves de permisos sin migración.
- `spatie/laravel-permission` queda en `7.4.2`: la 8.x es salto mayor (la permite shield 4.3, que tampoco entra).
- `muni-graneros/laravel-muni-ui` queda en `0.19.0`: el PR la sube 0.19.0 -> 0.23.0 (salto de menor en 0.x = mayor); la resuelve otro carril (#167).

Comprobaciones hechas sobre develop:
- No hay vistas de Filament copiadas con test de huella (`resources/views/vendor/` solo tiene `notifications`
  de Laravel; `resources/views/filament/` son vistas propias). Nada que re-copiar.
- Ningún test ni código lee `session('filament.notifications')` (grep en `tests/` y `app/`): el
  `NotificationMailbox` de Filament 5.12 no rompe nada acá. Los `assertNotified` usan el helper de Filament.
- No existe DocumentacionNoMienteTest / ConfiguracionCoherenteTest. Los tests que leen `composer.lock` (SinDompdfTest, SymfonyMimeCveTest, CdEsperaAlCiTest) no miran paquetes de este cambio. `tests/Unit/TypesenseComposeTest.php` mira el compose, no la versión del cliente.
- El Dockerfile instala con `--no-scripts` y el CI falla si `git status --porcelain` de `public/js/filament`,
  `public/css/filament`, `public/fonts/filament` no queda limpio tras instalar: el bump exige `filament:assets` commiteado.

## Patrones de diseño (Refactoring Guru)

No aplica: son actualizaciones de dependencias declaradas en el lock; no hay código de aplicación que diseñar.

## Tarea 1: composer update acotado

1. No editar `composer.json` (las restricciones actuales ya admiten las versiones objetivo).
2. `/home/cesar/bin/carga-segura licencias-deps1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp typesense/typesense-php --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
3. `/home/cesar/bin/carga-segura licencias-deps1129-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
4. Resultado esperado: el lock cambia **solo** en los paquetes de la prueba en seco (o un subconjunto de ellos);
   ningún paquete fijado cambia; ningún salto mayor. Solo cambia `composer.lock`.

Verificación (cada una registrada con `verificar.sh … 1`):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/licencias-graneros-deps1129 01423a62f80315cf6bef94cf412647e9df99687b composer.lock'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'python3 -c "import json;l={p[\"name\"]:p[\"version\"] for p in json.load(open(\"composer.lock\"))[\"packages\"]};e={\"filament/filament\":\"v5.12.1\",\"filament/support\":\"v5.12.1\",\"filament/upgrade\":\"v5.12.1\",\"spatie/laravel-csp\":\"3.32.0\",\"typesense/typesense-php\":\"v6.1.1\",\"bezhansalleh/filament-shield\":\"4.2.0\",\"spatie/laravel-permission\":\"7.4.2\",\"muni-graneros/laravel-muni-ui\":\"v0.19.0\",\"laravel/framework\":\"v13.44.1\",\"livewire/livewire\":\"v4.4.10\"};m=[k for k,v in e.items() if l.get(k)!=v];print(m);exit(1 if m else 0)"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(git -c core.fsmonitor= diff --name-only 01423a62f80315cf6bef94cf412647e9df99687b -- . | grep -vxE "composer\.lock|\.superpowers/.*")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-pint -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 y typesense-php 6.1.1 (reemplaza #178; filament-shield, laravel-permission y laravel-muni-ui quedan fijos)" --only -- composer.lock`

## Tarea 2: republicar los assets de Filament 5.12.1

Con `vendor/` ya en 5.12.1 y el `.env` temporal de la Preparación:
`/home/cesar/bin/carga-segura licencias-deps1129-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets`. Solo pueden cambiar archivos bajo `public/js/filament/`,
`public/css/filament/` y `public/fonts/filament/`.

Verificación:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura licencias-v2-assets -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:assets >/dev/null && git -c core.fsmonitor= diff --quiet -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
2. (tras el commit) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 'test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1..HEAD | grep -vE "^public/(js|css|fonts)/filament/")"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura lic-v2-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php'` (compara el hash de cada asset publicado con el de vendor; en rojo antes de esta tarea, en verde después).

Commit: `git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- public/js/filament public/css/filament public/fonts/filament`
(si `filament:assets` no produjo cambios, no hay commit y la verificación 2 se omite).

## Tarea 3: tabla de versiones del CLAUDE.md

`CLAUDE.md:467` («Versiones de ESTE repo (verificado en composer.lock)») está desfasada
(dice laravel v13.35.0, livewire v4.4.8, filament v5.10.1). Ningún test la compara con el lock, pero el título dice «verificado» y miente. Dejar
exactamente estas tres filas, con el valor de `version` de `composer.lock` tras la Tarea 1:

| Paquete | Versión |
|---|---|
| laravel/framework | `v13.44.1` |
| livewire/livewire | `v4.4.10` |
| filament/filament | `v5.12.1` |

No tocar nada más del archivo.

Verificación:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'for p in laravel/framework livewire/livewire filament/filament; do v=$(python3 -c "import json,sys;print(next(x[\"version\"] for x in json.load(open(\"composer.lock\"))[\"packages\"] if x[\"name\"]==sys.argv[1]))" $p); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "falta $p $v"; exit 1; }; done'`
2. (tras el commit) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'test "$(git -c core.fsmonitor= diff --numstat HEAD~1..HEAD)" = "$(printf "3\t3\tCLAUDE.md")"'`

Commit: `git -c core.fsmonitor= commit -m "docs: actualiza la tabla de versiones del CLAUDE.md a Filament 5.12.1" --only -- CLAUDE.md`.

## Final

Registrar con `final`:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-unit -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh licencias-graneros /home/cesar/ai-worktrees/licencias-graneros-deps1129'` (suite Unit; no pide MariaDB.
   Línea base de develop: 21 skipped, 197 passed, sin fallos: exige 0 fallos.)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura lic-vf-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/CabecerasDeEndurecimientoTest.php'` (Feature sin MariaDB: assets de Filament y cabeceras/CSP con laravel-csp 3.32.0). Línea base en develop con `.env` temporal: 7 passed, rc=0.
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/licencias-graneros-deps1129 01423a62f80315cf6bef94cf412647e9df99687b composer.lock'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'red-team-fuzzer .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #178 de dependabot (lo hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x (500 en el panel de roles), `spatie/laravel-permission` 8.x,
  `muni-graneros/laravel-muni-ui` (otro carril).
- Editar `composer.json`, código de la aplicación, workflows o tests, salvo lo que diga una tarea.
- La suite Feature completa y todo lo que pida MariaDB: lo corre el CI.
- Los fallos de la suite Unit que ya existían en develop.
- Tocar `~/.claude`, el arnés de revisión o `verificar.sh`.

PLAN_LISTO
