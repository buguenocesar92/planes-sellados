# Plan deps-1129: reemplazar el PR de dependabot «menores» #132 y subir Filament a 5.12.1 — rrhh-graneros

Worktree `/home/cesar/ai-worktrees/rrhh-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `862a2eb999a619bf6a09ef81709067690d92b24f`** (origin/develop al 2026-11-29 tras `fetch`). HEAD **no** es BASE:
encima van solo los commits del plan (`13ae981 plan: deps-1129` y el de este plan corregido), que tocan únicamente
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

Plataforma: `composer.json` fija `config.platform.php = "8.5"`, así que el PHP 8.4 del host no cuenta para resolver.
`update`/`install` usan `--ignore-platform-req='ext-*'` (solo las extensiones del host), **no** `--ignore-platform-reqs`.

Literales del campo `version` en el `composer.lock` de BASE (comprobados con `python3` sobre `packages` + `packages-dev`).
Los `--with=` de composer son restricciones y van **sin** `v`; las comprobaciones del lock usan el literal **exacto**:

| Paquete | Sección | BASE | Objetivo (literal) | `--with` |
|---|---|---|---|---|
| filament/filament, filament/support (y 8 más) | packages | `v5.12.0` | `v5.12.1` | — |
| filament/upgrade | **packages-dev** | `v5.12.0` | `v5.12.1` | — |
| spatie/laravel-csp | packages | `3.31.1` | `3.32.0` | — |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` |
| muni-graneros/laravel-muni-ui | packages | `v0.22.2` | `v0.22.2` | `0.22.2` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |

## Diagnóstico

PR #132 de dependabot (grupo «menores», rojo) sube:

```
bezhansalleh/filament-shield   4.2.0  -> 4.3.1   [NO: excluido]
filament/filament              5.12.0 -> 5.12.1  [sí]
muni-graneros/laravel-muni-mfa 1.26.2 -> 1.26.3  [NO: se mantiene la del lock; test la fija]
muni-graneros/laravel-muni-ui  0.22.2 -> 0.22.4  [NO: fuera de este carril]
spatie/laravel-csp             3.31.1 -> 3.32.0  [sí]
filament/upgrade               5.12.0 -> 5.12.1  [sí]
```

No se fusiona tal cual: cuela saltos que este repo no acepta (ver exclusiones) y parte de un lock viejo. Se rehace el
cambio útil sobre BASE. Laravel (`v13.44.1`) y Livewire (`v4.4.10`) **ya están** en el objetivo: no se tocan.

Prueba en seco (2026-11-29, `composer update … --dry-run` con el comando de la Tarea 1):

```
Lock file operations: 0 installs, 12 updates, 0 removals
  filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets} v5.12.0 => v5.12.1
  spatie/laravel-csp 3.31.1 => 3.32.0
No security vulnerability advisories found.   (rc=0)
```

(En esa prueba vendor traía además muni-ui `v0.21.0` frente a `v0.22.2` del lock: el `vendor/` enlazado venía de otra
rama. El install limpio del Paso 0 lo deja en `v0.22.2` antes de tocar el lock.)

Exclusiones (se fijan con `--with` a la versión actual del lock):
- `bezhansalleh/filament-shield` queda en `4.2.0`: la 4.3.x da 500 en el panel de roles; `tests/Unit/PinDeFilamentShieldTest.php` lo exige.
- `spatie/laravel-permission` queda en `7.4.2`: la 8.x es salto mayor.
- `muni-graneros/laravel-muni-ui` queda en `v0.22.2`: el PR la sube a 0.22.4; la orden es no tocar muni-ui en este carril.
- `muni-graneros/laravel-muni-mfa` queda en `v1.26.2`: el PR la sube a 1.26.3, pero `tests/Unit/MfaVersion1262Test.php` fija v1.26.2 con referencia `ccd1cd3` en el lock.

Comprobaciones hechas sobre BASE:
- **`vendor/` está enlazado con `cp -al` desde `rrhh-graneros-deps`** (y `vendor/composer/installed.php` trae muni-ui
  `v0.21.0` y otra referencia raíz). Composer reescribe en su sitio `vendor/composer/installed.{json,php}` y
  `autoload_*.php`: sin romper los enlaces, el `update`/`install` corrompería el `vendor/` del otro worktree. Lo
  resuelve el Paso 0.
- **Este repo NO tiene en el CI un control de assets** (a diferencia de licencias y paginaweb): ningún workflow corre
  `git status --porcelain -- public/`. Lo que sí pasa: cada `composer install` del CI/CD corre con scripts
  (`ci.yml:106`, `ci.yml:242`, `ci.yml:368`, `cd.yml:179`) y `post-autoload-dump` (`composer.json`) ejecuta
  `artisan package:discover --ansi` y `artisan filament:upgrade`, que republica los assets en el árbol del runner antes
  del `COPY . .` (`Dockerfile:118`). Se commitean igual para que `public/` versionado coincida con `composer.lock`
  (el repo los versiona; sin el commit quedan los JS/CSS de 5.12.0 en git y en cualquier build sin ese install previo).
  `filament:upgrade` = `filament:assets` + `config:clear` + `route:clear` + `view:clear`
  (`vendor/filament/support/src/Commands/UpgradeCommand.php:18-24`). El plan instala con `--no-scripts` (composer del
  host no debe correr artisan con PHP 8.4) y reproduce esas dos órdenes con `php85`. `post-update-cmd` **no** se
  reproduce: el CI nunca corre `composer update`.
- No hay vistas de Filament copiadas con test de huella (`resources/views/vendor/` solo tiene `notifications`
  de Laravel; `resources/views/filament/` son vistas propias). Nada que re-copiar.
- `grep -rn "filament.notifications" app tests` no encuentra nada (comprobado 2026-11-29); queda además como
  verificación de la Tarea 1.
- Los tests que leen `composer.lock` (PinDeFilamentShieldTest, MfaVersion1262Test, PlatformDePhpEnComposerTest,
  DependabotRegistroGitSinRutaTest, TemaMuniUiPublicadoTest) siguen en verde porque los paquetes que miran quedan fijos.
  `tests/Feature/TemaMuniUiPublicadoTest.php` compara por sha256 `public/vendor/muni-ui/filament.css` con el CSS del
  paquete en vendor (lee `packages`, líneas 30-31; muni-ui está en `packages`): es el que detecta un desfase de
  muni-ui al pasar vendor de `v0.21.0` a `v0.22.2`. Se mide en el Paso 0 y se repite en el Final.
- Suite Unit en BASE: `20 skipped, 177 passed`, rc=0 (`/home/cesar/ai-worktrees/dev26/base-unit-rrhh-graneros.log`).
  No existe ni hace falta crear `/home/cesar/ai-worktrees/dev26/base-fallos-rrhh.txt`: sin ese archivo
  `comparar-unit.sh` exige 0 fallos, que es lo correcto para una base verde.
- Pint: `CLAUDE.md:247-248` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Este cambio no toca
  PHP; se corre igual la orden del repo y se exige que no quede ningún `.php` modificado.

## Patrones de diseño (Refactoring Guru)

No aplica: son actualizaciones de dependencias declaradas en el lock; no hay código de aplicación que diseñar.

## Paso 0: aislar `vendor/` y preparar `.env` (no se commitea)

1. Comprobar que se está en el worktree correcto y que `vendor` es un directorio real:
   `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/rrhh-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla, detenerse y reportar (no borrar nada).
2. Romper los enlaces sin tocar el origen: `rm -rf vendor` (borra solo las entradas de este directorio; los inodos
   siguen vivos en `rrhh-graneros-deps`) y reinstalar limpio sobre el lock de BASE:
   `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura rrhh-deps1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`
   y `/home/cesar/bin/carga-segura rrhh-deps1129-discover0 -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`.
3. `.env` temporal (artisan y los tests Feature necesitan `APP_KEY`). **Nunca** leer, mostrar ni editar un `.env` que ya
   exista (`.gitignore:12`: no aparece en `git status`). El testigo vive dentro del directorio git del worktree (no se
   versiona nunca):
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe; no crear testigo.

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'git -c core.fsmonitor= merge-base --is-ancestor 862a2eb999a619bf6a09ef81709067690d92b24f HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 862a2eb999a619bf6a09ef81709067690d92b24f HEAD | grep -vE "^\.superpowers/")"'`
3. Línea base de PHPStan sobre el lock de BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura rrhh-v0-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base del tema muni-ui con vendor ya en `v0.22.2`: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura rrhh-v0-tema -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/TemaMuniUiPublicadoTest.php'`.
   Si da rojo en BASE: es un desfase previo de develop (fuera de alcance). Registrarlo con `--rojo`, anotarlo en el
   informe y sacar ese archivo de la verificación final 2; no corregir nada.

## Tarea 1: composer update acotado

1. **Rojo real, antes del update:** registrar la comprobación del lock (verificación 1 de abajo) con `--rojo`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 --rojo '<mismo comando de la verificación 1>'`
   Tiene que salir ≠ 0 (el lock de BASE tiene filament `v5.12.0` y csp `3.31.1`).
2. No editar `composer.json` (las restricciones actuales ya admiten las versiones objetivo).
3. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura rrhh-deps1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
4. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura rrhh-deps1129-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`
5. Reproducir el `post-autoload-dump` del CI (parte 1): `/home/cesar/bin/carga-segura rrhh-deps1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
   (`filament:upgrade` va en la Tarea 2).
6. Resultado esperado: el lock cambia **solo** en los paquetes de la prueba en seco (o un subconjunto); ningún paquete
   fijado cambia; ningún salto mayor. Solo cambia `composer.lock`.

Verificación (cada una registrada con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'python3 -I -c "import json;d=json.load(open(\"composer.lock\"));l={p[\"name\"]:p[\"version\"] for p in d[\"packages\"]+d.get(\"packages-dev\",[])};e={\"filament/filament\":\"v5.12.1\",\"filament/support\":\"v5.12.1\",\"filament/upgrade\":\"v5.12.1\",\"spatie/laravel-csp\":\"3.32.0\",\"bezhansalleh/filament-shield\":\"4.2.0\",\"spatie/laravel-permission\":\"7.4.2\",\"muni-graneros/laravel-muni-ui\":\"v0.22.2\",\"muni-graneros/laravel-muni-mfa\":\"v1.26.2\",\"laravel/framework\":\"v13.44.1\",\"livewire/livewire\":\"v4.4.10\"};m=[k for k,v in e.items() if l.get(k)!=v];print(m);exit(1 if m else 0)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura rrhh-v1-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/rrhh-graneros-deps1129 862a2eb999a619bf6a09ef81709067690d92b24f composer.lock'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(git -c core.fsmonitor= diff --name-only 862a2eb999a619bf6a09ef81709067690d92b24f -- . | grep -vxE "composer\.lock|\.superpowers/.*")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '! grep -rqn "filament.notifications" app tests'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura rrhh-v1-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura rrhh-v1-pint -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 (reemplaza #132; filament-shield, laravel-permission, laravel-muni-ui y laravel-muni-mfa quedan fijos)" --only -- composer.lock`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. Reproducir el `post-autoload-dump` del CI (parte 2), no solo `filament:assets`:
   `/home/cesar/bin/carga-segura rrhh-deps1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
2. Listar los cambios: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si la lista está **vacía**: 5.12.1 no cambió ningún asset. No hay commit ni rojo posible; registrar la verificación
     4 de abajo (idempotencia) y la 6 (humo) en verde, guardar en el informe la salida (vacía) de ese `git status`
     como evidencia, y omitir la 5.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/` (por ejemplo `public/vendor/muni-ui/`):
     detenerse y reportar sin commitear.
   - Si hay cambios, todos dentro de esas rutas: **rojo real antes del commit** (prueba que `filament:upgrade` hizo algo):
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron, sacadas de `git status` (las sin rastrear necesitan `git add` antes de
   `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
4. Idempotencia sobre HEAD: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura rrhh-v2-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade >/dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 'test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1..HEAD | grep -vE "^public/(js|css|fonts)/filament/")"'`
6. Humo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura rrhh-v2-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php'`

## Tarea 3: tabla de versiones del CLAUDE.md

La tabla bajo el título `CLAUDE.md:268` («### Versiones de ESTE repo (verificado en composer.lock)») está desfasada.
Reemplazar **exactamente** estas tres líneas (y nada más del archivo; las versiones viejas no aparecen en otra parte):

- `CLAUDE.md:272`: `` | laravel/framework | `v13.37.0` | `` → `` | laravel/framework | `v13.44.1` | ``
- `CLAUDE.md:273`: `` | livewire/livewire | `v4.4.7` | `` → `` | livewire/livewire | `v4.4.10` | ``
- `CLAUDE.md:274`: `` | filament/filament | `v5.10.2` | `` → `` | filament/filament | `v5.12.1` | ``

Los valores son el literal `version` de `composer.lock` tras la Tarea 1.

Verificación:
1. Rojo antes de editar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 --rojo '<mismo comando que la 2>'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'for p in laravel/framework livewire/livewire filament/filament; do v=$(python3 -I -c "import json,sys;d=json.load(open(\"composer.lock\"));print(next(x[\"version\"] for x in d[\"packages\"]+d.get(\"packages-dev\",[]) if x[\"name\"]==sys.argv[1]))" $p); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "falta $p $v"; exit 1; }; done'`
3. (tras el commit) `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 'test "$(git -c core.fsmonitor= diff --numstat HEAD~1..HEAD)" = "$(printf "3\t3\tCLAUDE.md")"'`

Commit: `git -c core.fsmonitor= commit -m "docs: actualiza la tabla de versiones del CLAUDE.md a Filament 5.12.1" --only -- CLAUDE.md`.

## Final

Con el `.env` temporal todavía presente. Registrar con `final`:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura rrhh-vf-unit -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros /home/cesar/ai-worktrees/rrhh-graneros-deps1129'` (suite Unit sin MariaDB; línea base BASE `20 skipped, 177 passed`, sin `base-fallos-rrhh.txt`: exige 0 fallos).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura rrhh-vf-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/TemaMuniUiPublicadoTest.php'` (Feature sin MariaDB; `AssetsDelPanelExistenTest` y los tests de CSP de rrhh crean tablas con REGEXP_REPLACE (MariaDB) y los corre el CI. Si `TemaMuniUiPublicadoTest` dio rojo en BASE (Paso 0, verificación 4), quitarlo de esta línea y decirlo en el informe).
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura rrhh-vf-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura rrhh-vf-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/rrhh-graneros-deps1129 862a2eb999a619bf6a09ef81709067690d92b24f composer.lock'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'test -z "$(git -c core.fsmonitor= diff --name-only 862a2eb999a619bf6a09ef81709067690d92b24f HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/.*)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'red-team-fuzzer .'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'universal-pattern-detector --with-semgrep .'`

**Limpieza, después de las 8 anteriores** (nunca antes: la suite Unit y los Feature necesitan el `.env`):
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #132 de dependabot (lo hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x (500 en el panel de roles), `spatie/laravel-permission` 8.x,
  `muni-graneros/laravel-muni-ui` (0.22.4) y `muni-graneros/laravel-muni-mfa` 1.26.3 (otro carril).
- Editar `composer.json`, código de la aplicación, workflows o tests, salvo lo que diga una tarea.
- Agregar al CI un control de assets como el de licencias/paginaweb (decisión aparte).
- Leer, mostrar o modificar un `.env` que no haya creado este plan.
- Tocar el `vendor/` de `rrhh-graneros-deps` u otra copia (el Paso 0 rompe los enlaces antes de cualquier escritura).
- La suite Feature completa y todo lo que pida MariaDB: lo corre el CI.
- Los fallos de la suite Unit que ya existían en BASE.
- Tocar `~/.claude`, el arnés de revisión o `verificar.sh`.

## Respuesta a la crítica

Correcciones comunes del arquitecto (a-k), aplicadas: (a) Paso 0 con `rm -rf vendor` + `install` limpio y
`find -links +1` vacío; (b) toda lectura del lock usa `packages` + `packages-dev`; (c) verificación del lock en `--rojo`
antes del update y en verde después; (d) `.env` con testigo en el directorio git, borrado solo si lo creó el plan y
nunca leído; (e) assets verificados tras el commit con republicación idempotente y commit con las rutas de
`git status --porcelain`; (f) `package:discover` y `filament:upgrade` como en `post-autoload-dump`; (g) sha BASE fijo
y HEAD = commits del plan encima; (h) líneas exactas 268/272-274 y pint 247-248; (i) tabla de literales `v`/sin `v`;
(j) línea base Unit explícita, sin archivo base-fallos; (k) `pint --dirty --format agent` según `CLAUDE.md:247-248`,
sin `--test`.

1. **Verificación 4 de la Tarea 1 no puede pasar** — Aceptada. `filament/upgrade` está en `packages-dev` (confirmado);
   el diccionario usa ambas secciones y la verificación se registra antes con `--rojo`.
2. **Hardlinks de `vendor/`** — Aceptada, con la primera opción propuesta: `rm -rf vendor` + `install` limpio sobre el
   lock de BASE en el Paso 0, antes del update, y `find vendor -type f -links +1` vacío en Paso 0, Tarea 1 y Final.
3. **`rm -f .env` sin condición** — Aceptada. Testigo dentro del directorio git (un `.env.deps1129-temporal` en la raíz
   no está en `.gitignore` y aparecería sin rastrear); borrado solo si existe el testigo; un `.env` previo no se toca.
4. **El diagnóstico afirma un control de CI inexistente** — Aceptada, con un matiz. Confirmado: ningún workflow de rrhh
   mira `public/`. Pero tampoco es exacto que la imagen sirva los assets de 5.12.0: `cd.yml:179` corre `composer install`
   con scripts antes del `COPY . .`, y `filament:upgrade` los republica en el runner. El motivo que queda escrito es la
   coherencia de `public/` versionado con el lock. La Tarea 2 se mantiene.
5. **Cuándo corre la verificación 1 de la Tarea 2** — Aceptada. Rojo real antes del commit; idempotencia después; si no
   hubo cambios, se guarda la salida de `git status` como evidencia y no se commitea.
6. **Línea del CLAUDE.md** — Aceptada: título 268, filas 272-274, con el texto viejo y nuevo de cada una.
7. **`pint --test` sin línea base; PHPStan sin línea base** — Aceptada. Pint pasa a la orden del repo
   (`--dirty --format agent`, que no depende del estado de develop) más la comprobación de que no hay `.php`
   modificados. PHPStan se mide primero sobre el lock de BASE (Paso 0, verificación 3) y, si da rojo, el carril se
   detiene.
8. **Falta `TemaMuniUiPublicadoTest`, grep no verificado, `--ignore-platform-reqs` amplio** — Aceptada en sus tres
   partes. El test se mide en el Paso 0 (vendor ya en `v0.22.2`) y se repite en el Final; el grep lo corrí (sin
   resultados) y queda como verificación 7 de la Tarea 1; se usa `--ignore-platform-req='ext-*'` porque
   `config.platform.php = "8.5"` ya fija PHP.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
