# Plan deps-1129: reemplazar el PR de dependabot «menores» #192 y subir Filament a 5.12.1 — paginaweb-graneros

Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `676cf8a688bac7827c21707a85159e667af07a94`** (origin/develop al 2026-11-29 tras `fetch`). HEAD **no** es BASE:
encima van solo los commits del plan (`7df24c9 plan: deps-1129` y el de este plan corregido), que tocan únicamente
`.superpowers/minimax/deps-1129/`. Todos los diffs de este plan se hacen contra el sha BASE literal, nunca contra
`origin/develop` (puede moverse) ni contra `HEAD~N` salvo donde se indica «tras el commit».
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

Commits: `-m` va ANTES de `--only --` (después de `--` git lo toma como ruta).

Todo comando pesado (composer, pest, phpstan, artisan) va por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno.
No poner umbrales manuales de memoria: `carga-segura` ya hace fila sola (pide 16 GB de RAM disponibles y holgura en el
slice del usuario antes de arrancar).
php: `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 del runtime municipal en docker, sin red) para artisan, pest, pint y
phpstan; composer con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` (PHP 8.4.28 del host, con red).

**Credenciales de composer** (`laravel-muni-mfa`, `laravel-muni-ui` y otros paquetes privados de `muni-graneros`): SOLO
por `COMPOSER_AUTH` en el entorno del comando, con esta receta exacta y la cuenta `muni-graneros` (nunca la personal):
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
| muni-graneros/laravel-muni-ui | packages | `v0.21.0` | `v0.21.0` | `0.21.0` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |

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
cambio útil sobre BASE. Laravel (`v13.44.1`) y Livewire (`v4.4.10`) **ya están** en el objetivo: no se tocan.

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
- `muni-graneros/laravel-muni-ui` queda en `v0.21.0`: el PR la sube a `0.23.0` (salto en 0.x); la resuelve otro carril (#182).
- `muni-graneros/laravel-muni-mfa` queda en `v1.26.2`: el PR la sube a 1.26.3, pero `tests/Unit/MfaVersion1262Test.php` fija v1.26.2 con referencia `ccd1cd3` en el lock.

Comprobaciones hechas sobre BASE:
- **`vendor/` está enlazado con `cp -al`**: `find vendor -type f -links +1 | wc -l` = 28 459 archivos compartidos con otra
  copia de trabajo. Composer reescribe en su sitio `vendor/composer/installed.{json,php}` y `autoload_*.php`: sin romper
  los enlaces, el `update`/`install` corrompería el `vendor/` de origen. Lo resuelve el Paso 0.
- `composer.json` (`post-autoload-dump`): `ComposerScripts::postAutoloadDump`, `artisan package:discover --ansi` y
  `artisan filament:upgrade`. El CI (`ci.yml:150`) instala **con** scripts, y `ci.yml:152-163` falla si
  `git status --porcelain --untracked-files=all -- public/` (todo `public/`) no queda vacío. `filament:upgrade` =
  `filament:assets` + `config:clear` + `route:clear` + `view:clear`
  (`vendor/filament/support/src/Commands/UpgradeCommand.php:18-24`). El plan instala con `--no-scripts` (composer del
  host no debe correr artisan con PHP 8.4) y reproduce esas dos órdenes con `php85`. `post-update-cmd`
  (`vendor:publish … --force`) **no** se reproduce: el CI nunca corre `composer update`.
- `filament:assets` publica también los assets registrados por `asmit/filament-upload`, versionados en
  `public/css/asmit/filament-upload/filepond-pdf.css` y `public/js/asmit/filament-upload/components/filepond-pdf.js`.
  Rutas que el commit de la Tarea 2 acepta: `^public/((js|css|fonts)/filament|(js|css)/asmit)/`.
- No hay vistas de Filament copiadas con test de huella (`resources/views/vendor/` solo tiene `notifications`
  /`html`/`text` de Laravel; `resources/views/filament/` son vistas propias). Nada que re-copiar.
- `grep -rn "filament.notifications" app tests` no encuentra nada (comprobado 2026-11-29). Los `assertNotified` usan el
  helper de Filament.
- Los tests que leen `composer.lock` (PinDeFilamentShieldTest, MfaVersion1262Test, SymfonyMimeVersionTest,
  PlatformDePhpEnComposerTest, DependabotRegistroGitSinRutaTest) siguen en verde porque los paquetes que miran quedan fijos.
- `tests/Feature/AssetsDelPanelPublicadosTest.php:19-26` solo comprueba que los `/vendor/*.css|js` referenciados en
  `/admin/login` existan en `public_path()`: **no** compara contenido ni versión. Es prueba de humo; la prueba real de
  la Tarea 2 es la idempotencia de `filament:upgrade` sobre HEAD (lo mismo que mira el CI).
- Suite Unit en BASE: `5 failed, 3 skipped, 180 passed` (`/home/cesar/ai-worktrees/dev26/base-unit-paginaweb-graneros.log`);
  los 5 fallos previos (CredencialesDeDesarrolloTest) están en `/home/cesar/ai-worktrees/dev26/base-fallos-paginaweb.txt`
  (existe, 10 líneas). `comparar-unit.sh` exige 0 fallos **nuevos** frente a ese archivo. No hay que crearlo.
- Pint: `CLAUDE.md:378-379` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Este cambio no toca
  PHP; se corre igual la orden del repo y se exige que no quede ningún `.php` modificado.
- Este repo no tiene tabla «Versiones de ESTE repo» en el `CLAUDE.md`: no hay tarea de documentación.

## Patrones de diseño (Refactoring Guru)

No aplica: son actualizaciones de dependencias declaradas en el lock; no hay código de aplicación que diseñar.

## Paso 0: aislar `vendor/` y preparar `.env` (no se commitea)

1. Comprobar que se está en el worktree correcto y que `vendor` es un directorio real:
   `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/paginaweb-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla, detenerse y reportar (no borrar nada).
2. Romper los enlaces sin tocar el origen: `rm -rf vendor` (borra solo las entradas de este directorio; los inodos
   siguen vivos en la otra copia) y reinstalar limpio sobre el lock de BASE:
   `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura paginaweb-deps1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`
3. `.env` temporal (artisan y los tests Feature necesitan `APP_KEY`). **Nunca** leer, mostrar ni editar un `.env` que ya
   exista (el `CLAUDE.md` del repo indica copiarlo a los worktrees, así que puede haberlo). El testigo vive dentro del
   directorio git del worktree (no se versiona nunca):
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe; no crear testigo.

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'git -c core.fsmonitor= merge-base --is-ancestor 676cf8a688bac7827c21707a85159e667af07a94 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 676cf8a688bac7827c21707a85159e667af07a94 HEAD | grep -vE "^\.superpowers/")"'`
3. Línea base de PHPStan sobre el lock de BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v0-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` (si da rojo en BASE, detenerse y reportar: no es de este cambio).

## Tarea 1: composer update acotado

1. **Rojo real, antes del update:** registrar la comprobación del lock (verificación 1 de abajo) con `--rojo`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 --rojo '<mismo comando de la verificación 1>'`
   Tiene que salir ≠ 0 (el lock de BASE tiene filament `v5.12.0` y csp `3.31.1`).
2. No editar `composer.json` (las restricciones actuales ya admiten las versiones objetivo).
3. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura paginaweb-deps1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.21.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
4. `COMPOSER_AUTH="…receta…" /home/cesar/bin/carga-segura paginaweb-deps1129-install -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`
5. Reproducir el `post-autoload-dump` del CI (parte 1): `/home/cesar/bin/carga-segura paginaweb-deps1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
   (`filament:upgrade` va en la Tarea 2).
6. Resultado esperado: el lock cambia **solo** en los paquetes de la prueba en seco (o un subconjunto); ningún paquete
   fijado cambia; ningún salto mayor. Solo cambia `composer.lock`.

Verificación (cada una registrada con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'python3 -I -c "import json;d=json.load(open(\"composer.lock\"));l={p[\"name\"]:p[\"version\"] for p in d[\"packages\"]+d.get(\"packages-dev\",[])};e={\"filament/filament\":\"v5.12.1\",\"filament/support\":\"v5.12.1\",\"filament/upgrade\":\"v5.12.1\",\"spatie/laravel-csp\":\"3.32.0\",\"bezhansalleh/filament-shield\":\"4.2.0\",\"spatie/laravel-permission\":\"7.4.2\",\"muni-graneros/laravel-muni-ui\":\"v0.21.0\",\"muni-graneros/laravel-muni-mfa\":\"v1.26.2\",\"laravel/framework\":\"v13.44.1\",\"livewire/livewire\":\"v4.4.10\"};m=[k for k,v in e.items() if l.get(k)!=v];print(m);exit(1 if m else 0)"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/paginaweb-graneros-deps1129 676cf8a688bac7827c21707a85159e667af07a94 composer.lock'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(git -c core.fsmonitor= diff --name-only 676cf8a688bac7827c21707a85159e667af07a94 -- . | grep -vxE "composer\.lock|\.superpowers/.*")"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 'test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura paginaweb-v1-pint -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"'`

Commit: `git -c core.fsmonitor= commit -m "chore(deps): sube Filament a 5.12.1 con laravel-csp 3.32.0 (reemplaza #192; filament-shield, laravel-permission, laravel-muni-ui y laravel-muni-mfa quedan fijos)" --only -- composer.lock`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. Reproducir el `post-autoload-dump` del CI (parte 2), no solo `filament:assets`:
   `/home/cesar/bin/carga-segura paginaweb-deps1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
2. Listar los cambios de **todo** `public/` (lo que mira el CI): `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si la lista está **vacía**: 5.12.1 no cambió ningún asset. No hay commit ni rojo posible; registrar la verificación
     4 de abajo (idempotencia) y la 6 (humo) en verde, anotar en el informe que la tarea no produjo cambios, y omitir la 5.
   - Si aparece **cualquier ruta fuera de** `^public/((js|css|fonts)/filament|(js|css)/asmit)/`: detenerse y reportar
     sin commitear (el CI también fallaría; no es de este carril decidirlo).
   - Si hay cambios, todos dentro de esas rutas: **rojo real antes del commit** (prueba que había algo que republicar):
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron, sacadas de `git status` (nada de rutas fijas ni decisiones a mano; las
   sin rastrear necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
4. Idempotencia sobre HEAD, igual que el CI (prueba real de la tarea): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura paginaweb-v2-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade >/dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 'test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1..HEAD | grep -vE "^public/((js|css|fonts)/filament|(js|css)/asmit)/")"'`
6. Humo (no compara contenido): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura pag-v2-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php'`

## Final

Con el `.env` temporal todavía presente. Registrar con `final`:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-unit -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh paginaweb-graneros /home/cesar/ai-worktrees/paginaweb-graneros-deps1129'` (suite Unit sin MariaDB; 0 fallos nuevos frente a `base-fallos-paginaweb.txt`).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura pag-vf-feat -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/Seguridad/CabecerasDeEndurecimientoTest.php tests/Feature/Seguridad/PoliticaDeContenidoTest.php'` (Feature sin MariaDB: humo de assets y CSP con laravel-csp 3.32.0; línea base en BASE con `.env` temporal: 44 passed, rc=0).
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final '/home/cesar/bin/carga-segura paginaweb-vf-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/paginaweb-graneros-deps1129 676cf8a688bac7827c21707a85159e667af07a94 composer.lock'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'test -z "$(git -c core.fsmonitor= diff --name-only 676cf8a688bac7827c21707a85159e667af07a94 HEAD | grep -vE "^(composer\.lock|public/((js|css|fonts)/filament|(js|css)/asmit)/.*|\.superpowers/.*)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'red-team-fuzzer .'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'universal-pattern-detector --with-semgrep .'`

**Limpieza, después de las 8 anteriores** (nunca antes: la suite Unit y los Feature necesitan el `.env`):
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #192 de dependabot (lo hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x (500 en el panel de roles), `spatie/laravel-permission` 8.x,
  `muni-graneros/laravel-muni-ui` y `muni-graneros/laravel-muni-mfa` 1.26.3 (otro carril).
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
y HEAD = commits del plan encima; (h) líneas exactas de `CLAUDE.md` citadas (pint 378-379; no hay tabla de versiones);
(i) tabla de literales `v`/sin `v`; (j) línea base Unit con `base-fallos-paginaweb.txt` existente; (k)
`pint --dirty --format agent` según `CLAUDE.md:378-379`, sin `--test`.

1. **Verificación 4 de la Tarea 1 falla siempre (`filament/upgrade` en `packages-dev`)** — Aceptada. Confirmado en el
   lock. El diccionario se arma con `packages` + `packages-dev`; probado sobre el lock de BASE: falla solo por los
   paquetes que deben subir.
2. **Hardlinks de `vendor/`** — Aceptada. Confirmado: 28 459 archivos enlazados. Se elige `rm -rf vendor` + `install`
   limpio en vez de copiar solo `vendor/composer/`: los archivos de los paquetes que Composer no reemplaza entero
   también quedan compartidos, y un install limpio no deja ninguno. Se comprueba con `find vendor -type f -links +1`.
3. **`rm -f .env` puede borrar un `.env` preexistente** — Aceptada. Testigo en el directorio git (no en la raíz: un
   `.env.creado-*` no está en `.gitignore` y aparecería como archivo sin rastrear); borrado solo si existe el testigo.
4. **La Tarea 2 no repite lo que hace el CI** — Aceptada. Se corre `filament:upgrade` (y `package:discover` en la
   Tarea 1) con `php85`; la comprobación sigue siendo todo `public/` con `--untracked-files=all`.
5. **Cuándo corre la verificación 1 de la Tarea 2** — Aceptada. Rojo real registrado antes del commit (cambios
   pendientes en `public/`); idempotencia y humo, después.
6. **No hay prueba que falle antes del cambio** — Aceptada: verificación del lock con `--rojo` antes del update.
7. **`AssetsDelPanelPublicadosTest` no compara contenido** — Aceptada. El plan lo declara prueba de humo; la prueba real
   es la idempotencia de `filament:upgrade` sobre HEAD.
8. **Rutas fijas en el commit de la Tarea 2** — Aceptada. La lista sale de `git status --porcelain`; se aborta si hay
   algo fuera de `public/(js|css|fonts)/filament/` o `public/(js|css)/asmit/`.
9. **`COMPOSER_AUTH` ambiguo** — Aceptada. Receta exacta con `gh auth token --user muni-graneros`, sin `echo`, `set -x`,
   `env`, `composer config` ni `diagnose`, y fuera de los comandos de `verificar.sh`.
10. **`--ignore-platform-reqs` demasiado amplio** — Aceptada. `config.platform.php = "8.5"` ya cubre la versión de PHP;
    se usa `--ignore-platform-req='ext-*'`.
11. **Umbral de memoria menor que el del script** — Aceptada. Se quita el umbral manual; manda la fila de
    `carga-segura`.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
