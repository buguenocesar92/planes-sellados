# Plan deps-1129: reemplazar el PR de dependabot «menores» #178 y subir Filament a 5.12.1 — licencias-graneros

Worktree `/home/cesar/ai-worktrees/licencias-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `01423a62f80315cf6bef94cf412647e9df99687b`** (origin/develop al 2026-11-29 tras `fetch`). HEAD **no** es BASE:
encima van solo los commits del plan (`3317367 plan: deps-1129` y el de este plan corregido), que tocan únicamente
`.superpowers/minimax/deps-1129/`. Todos los diffs de este plan se hacen contra el sha BASE literal, nunca contra
`origin/develop` (puede moverse) ni contra `HEAD~N` salvo donde se indica «tras el commit».
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

Commits: `-m` va ANTES de `--only --` (después de `--` git lo toma como ruta).

Todo comando pesado (composer, pest, phpstan, artisan) va por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
No poner umbrales manuales de memoria: `carga-segura` ya hace fila sola (pide 16 GB de RAM disponibles y holgura en el
slice del usuario antes de arrancar).
php: `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 del runtime municipal en docker, sin red) para artisan, pest, pint y
phpstan; composer con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` (PHP 8.4.28 del host, con red).

**Credenciales de composer** (paquetes privados de `muni-graneros`): SOLO por `COMPOSER_AUTH` en el entorno del comando,
con esta receta exacta y la cuenta `muni-graneros` (nunca la personal):
`COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" /home/cesar/bin/carga-segura <nombre> -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar <subcomando> …`
Prohibido: `echo` del token o de `COMPOSER_AUTH`, `set -x`, `env`/`printenv`, `composer config` (global o local),
`composer diagnose`, `auth.json` en el repo, y meter esa receta dentro de un `verificar.sh` (queda escrita en
`verificacion.txt`). `audit --locked` y `validate` no necesitan credenciales.

Plataforma: este `composer.json` no fija `config.platform` y pide `"php": "^8.4"` (`composer.json:15`); el host corre
8.4.28 y producción 8.5. Se mantiene `--ignore-platform-reqs` en `update`/`install` (como en el carril anterior); el
riesgo de que entre un paquete que pida otra extensión o PHP lo acotan la verificación del lock (literal por paquete) y
`sin-mayores.sh`.

Literales del campo `version` en el `composer.lock` de BASE (comprobados con `python3` sobre `packages` + `packages-dev`).
Los `--with=` de composer son restricciones y van **sin** `v`; las comprobaciones del lock usan el literal **exacto**:

| Paquete | Sección | BASE | Objetivo (literal) | `--with` |
|---|---|---|---|---|
| filament/filament, filament/support (y 8 más) | packages | `v5.12.0` | `v5.12.1` | — |
| filament/upgrade | **packages-dev** | `v5.12.0` | `v5.12.1` | — |
| spatie/laravel-csp | packages | `3.31.1` | `3.32.0` | — |
| typesense/typesense-php | packages | `v6.0.0` | `v6.1.1` | — |
| php-http/discovery | packages | `1.20.0` | `1.21.0` | — |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` |
| muni-graneros/laravel-muni-ui | packages | `v0.19.0` | `v0.19.0` | `0.19.0` |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |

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
cambio útil sobre BASE. Laravel (`v13.44.1`) y Livewire (`v4.4.10`) **ya están** en el objetivo: no se tocan.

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
- `muni-graneros/laravel-muni-ui` queda en `v0.19.0`: el PR la sube a `0.23.0` (salto de menor en 0.x = mayor); la resuelve otro carril (#167).

Comprobaciones hechas sobre BASE:
- **`vendor/` está enlazado con `cp -al`**: `find vendor -type f -links +1 | wc -l` = 28 955 archivos compartidos con otra
  copia de trabajo. Composer reescribe en su sitio `vendor/composer/installed.{json,php}` y `autoload_*.php`: sin romper
  los enlaces, el `update`/`install` corrompería el `vendor/` de origen. Lo resuelve el Paso 0.
- `composer.json:72-76`: `post-autoload-dump` corre `ComposerScripts::postAutoloadDump` (borra la caché compilada),
  `artisan package:discover --ansi` y `artisan filament:upgrade`. El CI (`ci.yml:156`) instala **con** scripts, así que
  ejecuta las dos órdenes de artisan; `filament:upgrade` = `filament:assets` + `config:clear` + `route:clear` +
  `view:clear` (`vendor/filament/support/src/Commands/UpgradeCommand.php:18-24`). Luego `ci.yml:158-167` falla si
  `git status --porcelain -- public/js/filament public/css/filament public/fonts/filament` no queda vacío. El plan
  instala con `--no-scripts` (composer del host no debe correr artisan con PHP 8.4) y reproduce esas dos órdenes con
  `php85`. `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament --force`) **no** se reproduce: el
  CI nunca corre `composer update`.
- No hay vistas de Filament copiadas con test de huella (`resources/views/vendor/` solo tiene `notifications`
  de Laravel; `resources/views/filament/` son vistas propias). Nada que re-copiar.
- `grep -rn "filament.notifications" app tests` no encuentra nada (comprobado 2026-11-29): el `NotificationMailbox` de
  Filament 5.12 no rompe nada acá. Los `assertNotified` usan el helper de Filament.
- Los tests que leen `composer.lock` (SinDompdfTest, SymfonyMimeCveTest, CdEsperaAlCiTest) no miran paquetes de este
  cambio. `tests/Unit/TypesenseComposeTest.php` mira el compose, no la versión del cliente.
- Suite Unit en BASE: `21 skipped, 197 passed`, rc=0 (`/home/cesar/ai-worktrees/dev26/base-unit-licencias-graneros.log`).
  No existe ni hace falta crear `/home/cesar/ai-worktrees/dev26/base-fallos-licencias.txt`: sin ese archivo
  `comparar-unit.sh` exige 0 fallos, que es lo correcto para una base verde.
- Pint: `CLAUDE.md:440-441` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Este cambio no toca
  PHP; se corre igual la orden del repo y se exige que no quede ningún `.php` modificado.

## Patrones de diseño (Refactoring Guru)

No aplica: son actualizaciones de dependencias declaradas en el lock; no hay código de aplicación que diseñar.

## Paso 0: aislar `vendor/` y preparar `.env` (no se commitea)

1. Comprobar que se está en el worktree correcto y que `vendor` es un directorio real:
   `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/licencias-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla, detenerse y reportar (no borrar nada).
2. Romper los enlaces sin tocar el origen: `rm -rf vendor` (borra solo las entradas de este directorio; los inodos
   siguen vivos en la otra copia) y reinstalar limpio sobre el lock de BASE:
   `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura licencias-deps1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
3. `.env` temporal (artisan y los tests Feature necesitan `APP_KEY`). **Nunca** leer, mostrar ni editar un `.env` que ya
   exista. El testigo vive dentro del directorio git del worktree (no se versiona nunca):
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe; no crear testigo.

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'git -c core.fsmonitor= merge-base --is-ancestor 01423a62f80315cf6bef94cf412647e9df99687b HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 01423a62f80315cf6bef94cf412647e9df99687b HEAD | grep -vE "^\.superpowers/")"'`
3. Línea base de PHPStan sobre el lock de BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v0-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` (si da rojo en BASE, detenerse y reportar: no es de este cambio).

## Tarea 1: composer update acotado

1. **Rojo real, antes del update:** registrar la comprobación del lock (verificación 1 de abajo) con `--rojo`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 --rojo '<mismo comando de la verificación 1>'`
   Tiene que salir ≠ 0 (el lock de BASE tiene filament `v5.12.0`, csp `3.31.1`, typesense `v6.0.0`).
2. No editar `composer.json` (las restricciones actuales ya admiten las versiones objetivo).
3. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura licencias-deps1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp typesense/typesense-php --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
4. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura licencias-deps1129-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`
5. Reproducir el `post-autoload-dump` del CI (parte 1): `/home/cesar/bin/carga-segura licencias-deps1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
   (`filament:upgrade` va en la Tarea 2).
6. Resultado esperado: el lock cambia **solo** en los paquetes de la prueba en seco (o un subconjunto); ningún paquete
   fijado cambia; ningún salto mayor. Solo cambia `composer.lock`.

Verificación (cada una registrada con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'python3 -I -c "import json;d=json.load(open(\"composer.lock\"));l={p[\"name\"]:p[\"version\"] for p in d[\"packages\"]+d.get(\"packages-dev\",[])};e={\"filament/filament\":\"v5.12.1\",\"filament/support\":\"v5.12.1\",\"filament/upgrade\":\"v5.12.1\",\"spatie/laravel-csp\":\"3.32.0\",\"typesense/typesense-php\":\"v6.1.1\",\"bezhansalleh/filament-shield\":\"4.2.0\",\"spatie/laravel-permission\":\"7.4.2\",\"muni-graneros/laravel-muni-ui\":\"v0.19.0\",\"laravel/framework\":\"v13.44.1\",\"livewire/livewire\":\"v4.4.10\"};m=[k for k,v in e.items() if l.get(k)!=v];print(m);exit(1 if m else 0)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/licencias-graneros-deps1129 01423a62f80315cf6bef94cf412647e9df99687b composer.lock'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(git -c core.fsmonitor= diff --name-only 01423a62f80315cf6bef94cf412647e9df99687b -- . | grep -vxE "composer\.lock|\.superpowers/.*")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura licencias-v1-pint -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 y typesense-php 6.1.1 (reemplaza #178; filament-shield, laravel-permission y laravel-muni-ui quedan fijos)" --only -- composer.lock`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. **Rojo del test de huella, antes de republicar** (vendor ya en 5.12.1, `public/` todavía en 5.12.0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 --rojo '/home/cesar/bin/carga-segura lic-v2-feat-rojo -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php'`
   `AssetsDeFilamentAlineadosTest.php:35` compara sha256 de cada asset publicado con el de vendor: es rojo solo si
   5.12.1 cambió algún JS/CSS/fuente. Si sale verde aquí, no registrarlo como rojo (el arnés lo marcará): anotar en el
   informe que el test no prueba nada en esta tarea y seguir.
2. Reproducir el `post-autoload-dump` del CI (parte 2), no solo `filament:assets`:
   `/home/cesar/bin/carga-segura licencias-deps1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
3. Listar los cambios: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si la lista está **vacía**: 5.12.1 no cambió ningún asset. No hay commit ni rojo posible; registrar la verificación
     4 de abajo (idempotencia) y la 6 (test de huella) en verde, anotar en el informe que la tarea no produjo cambios,
     y omitir la 5.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear.
   - Si hay cambios, todos dentro de esas rutas: **rojo real antes del commit**:
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
4. Commit con **solo** las rutas que cambiaron (las sin rastrear necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
4. Idempotencia sobre HEAD, igual que el CI: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura licencias-v2-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade >/dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 'test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1..HEAD | grep -vE "^public/(js|css|fonts)/filament/")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura lic-v2-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php'`

(La numeración 4-6 sigue a los pasos; los únicos registros rojos de la Tarea 2 son los de los pasos 1 y 3.)

## Tarea 3: tabla de versiones del CLAUDE.md

La tabla bajo el título `CLAUDE.md:461` («### Versiones de ESTE repo (verificado en composer.lock)») está desfasada.
Reemplazar **exactamente** estas tres líneas (y nada más del archivo):

- `CLAUDE.md:465`: `` | laravel/framework | `v13.35.0` | `` → `` | laravel/framework | `v13.44.1` | ``
- `CLAUDE.md:466`: `` | livewire/livewire | `v4.4.8` | `` → `` | livewire/livewire | `v4.4.10` | ``
- `CLAUDE.md:467`: `` | filament/filament | `v5.10.1` | `` → `` | filament/filament | `v5.12.1` | ``

Los valores son el literal `version` de `composer.lock` tras la Tarea 1.

Verificación:
1. Rojo antes de editar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 --rojo '<mismo comando que la 2>'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'for p in laravel/framework livewire/livewire filament/filament; do v=$(python3 -I -c "import json,sys;d=json.load(open(\"composer.lock\"));print(next(x[\"version\"] for x in d[\"packages\"]+d.get(\"packages-dev\",[]) if x[\"name\"]==sys.argv[1]))" $p); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "falta $p $v"; exit 1; }; done'`
3. (tras el commit) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'test "$(git -c core.fsmonitor= diff --numstat HEAD~1..HEAD)" = "$(printf "3\t3\tCLAUDE.md")"'`

Commit: `git -c core.fsmonitor= commit -m "docs: actualiza la tabla de versiones del CLAUDE.md a Filament 5.12.1" --only -- CLAUDE.md`.

## Final

Con el `.env` temporal todavía presente. Registrar con `final`:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-unit -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh licencias-graneros /home/cesar/ai-worktrees/licencias-graneros-deps1129'` (suite Unit sin MariaDB; línea base BASE `21 skipped, 197 passed`, sin `base-fallos-licencias.txt`: exige 0 fallos).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura lic-vf-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/CabecerasDeEndurecimientoTest.php'` (Feature sin MariaDB: assets y cabeceras/CSP con laravel-csp 3.32.0; línea base en BASE con `.env` temporal: 7 passed, rc=0).
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura licencias-vf-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/licencias-graneros-deps1129 01423a62f80315cf6bef94cf412647e9df99687b composer.lock'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'test -z "$(git -c core.fsmonitor= diff --name-only 01423a62f80315cf6bef94cf412647e9df99687b HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/.*)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'red-team-fuzzer .'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'universal-pattern-detector --with-semgrep .'`

**Limpieza, después de las 8 anteriores** (nunca antes: la suite Unit y los Feature necesitan el `.env`):
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #178 de dependabot (lo hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x (500 en el panel de roles), `spatie/laravel-permission` 8.x,
  `muni-graneros/laravel-muni-ui` (otro carril).
- Editar `composer.json`, código de la aplicación, workflows o tests, salvo lo que diga una tarea.
- Leer, mostrar o modificar un `.env` que no haya creado este plan.
- Tocar el `vendor/` de otra copia de trabajo (el Paso 0 rompe los enlaces antes de cualquier escritura).
- La suite Feature completa y todo lo que pida MariaDB: lo corre el CI.
- Los fallos de la suite Unit que ya existían en BASE.
- Tocar `~/.claude`, el arnés de revisión o `verificar.sh`.

## Respuesta a la crítica

Correcciones comunes del arquitecto (a-k), aplicadas: (a) Paso 0 con `rm -rf vendor` + `install` limpio y
`find -links +1` vacío; (b) toda lectura del lock usa `packages` + `packages-dev`; (c) verificación del lock en `--rojo`
antes del update y en verde después; (d) `.env` con testigo en el directorio git, borrado solo si lo creó el plan y
nunca leído; (e) assets verificados tras el commit con republicación idempotente y commit con las rutas de
`git status --porcelain`; (f) `package:discover` y `filament:upgrade` como en `post-autoload-dump`; (g) sha BASE fijo
y HEAD = commits del plan encima; (h) líneas exactas 461/465-467; (i) tabla de literales `v`/sin `v`; (j) línea base
Unit explícita, sin archivo base-fallos; (k) `pint --dirty --format agent` según `CLAUDE.md:440-441`, sin `--test`.

1. **Hardlinks de `vendor/`** — Aceptada. Confirmado: 28 955 archivos con más de un enlace. Se usa `rm -rf vendor` +
   `install` limpio por `carga-segura` (Paso 0) en lugar de `cp -a vendor vendor.tmp`, que duplicaría ~29 mil archivos
   para luego tirarlos. Se verifica con `find vendor -type f -links +1` vacío en el Paso 0, la Tarea 1 y el Final.
2. **Verificación 1 de la Tarea 2 antes del commit** — Aceptada. Ahora la idempotencia corre tras el commit, y antes
   del commit se registra un rojo real (`public/` con cambios pendientes).
3. **El test de huella puede no estar en rojo** — Aceptada. El rojo de `AssetsDeFilamentAlineadosTest` se registra
   antes de `filament:upgrade` y el plan dice explícitamente que solo vale si sale rojo de verdad; si 5.12.1 no cambió
   assets, la tarea no produce commit y el informe lo dice. Se descartó comprobarlo con `git stash` (frágil con
   archivos sin rastrear).
4. **`--no-scripts` no equivale al CI** — Aceptada. Se corren `package:discover` (Tarea 1) y `filament:upgrade`
   (Tarea 2) con `php85`; el commit acepta solo `public/(js|css|fonts)/filament/`. Se deja constancia de que
   `post-update-cmd` no se reproduce porque el CI no corre `update`.
5. **Referencia `CLAUDE.md:467` imprecisa** — Aceptada: título en 461, filas 465-467, con el texto viejo y nuevo de
   cada línea.
6. **Versión de muni-ui inconsistente** — Aceptada. Confirmado en el lock de BASE: `v0.19.0` (con `v`), `3.31.1`,
   `4.2.0`, `7.4.2` (sin `v`). Tabla de literales al inicio; `--with` sin `v` es una restricción válida que composer
   compara con `v0.19.0`.
7. **Línea base Unit y orden del `rm .env`** — Aceptada. La limpieza va explícitamente después de las 8
   verificaciones finales; la base está documentada con su log.
8. **Estado de HEAD** — Aceptada. Confirmado que `3317367` toca solo `.superpowers/minimax/deps-1129/plan.md`. El plan
   ya no afirma HEAD == origin/develop y el Paso 0 verifica que BASE es ancestro de HEAD y que encima solo hay
   `.superpowers/`.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
