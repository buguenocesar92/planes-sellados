# Plan deps-1129: Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0 — feria-graneros

Worktree `/home/cesar/ai-worktrees/feria-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `514581a34ecbf213f12df23fed1d41bd09327143`** (origin/develop al 29-nov 14:45, `ls-remote`). HEAD **no** es
BASE: encima van solo los commits del plan (`36bec02 plan: deps-1129` y el de este plan corregido), que tocan
únicamente `.superpowers/minimax/deps-1129/plan.md` (comprobado con `git show --stat 36bec02`). Todo diff se hace contra
el sha BASE literal, nunca contra `origin/develop` (puede moverse).
**Solo local:** commits locales, sin push, sin PR, sin CI (los publica el arquitecto).

## Reglas de ejecución

- Todo lo pesado (composer install/update/audit, pest, phpstan, pint, artisan, escáneres) va SOLO por
  `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Sin umbrales manuales de memoria.
- PHP: `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 del runtime municipal en docker, sin red, con intl/zip/gd/redis;
  monta el directorio actual) para **artisan, pest, phpstan y pint**. Composer: `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`
  (PHP 8.4 del host, con red) y siempre con `--no-scripts --ignore-platform-reqs` en `install`/`update` (los scripts
  de `post-autoload-dump` se reproducen a mano con php85, ver Tarea 1 paso 6 y Tarea 2).
- `VER` abrevia `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`; `D` abrevia
  `.superpowers/minimax/deps-1129`. En los comandos se escriben completos o se definen dentro del propio comando.
- Commits: `git -c core.fsmonitor= commit -m "<mensaje>" --only -- <rutas>` (el `-m` va ANTES de `--only --`), mensaje
  en español, **sin atribución a IA**.
- `.superpowers/` **no** está en `.gitignore` de este repo (`*.log` sí, `.gitignore:31`): los `.txt` de medición quedan
  sin versionar. **Nunca** `git add` sobre `.superpowers/`.
- **No tocar** `config/sentry.php` ni `app/Support/VariableDeEntorno.php`: son del PR #145, que resuelve otro carril.
- **Credenciales de composer** (solo `install` y `update`; `audit --locked` y `validate` corren sin ellas). Receta
  exacta, en una sola orden y en subshell (la variable muere con ella), cuenta `muni-graneros`:
  `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura <nombre> -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar <subcomando> … )`
  Si `gh` no entrega token en 10 s (se ha visto colgarse): detenerse y reportar; no seguir con un JSON vacío.
  Prohibido: `export COMPOSER_AUTH`, `echo` del token, `set -x`, `env`/`printenv`, `composer config`,
  `composer diagnose`, `auth.json`, y meter la receta dentro de `VER`.
- `.env`: **nunca** leer, mostrar, copiar ni editar un `.env` que ya exista (`.gitignore:9` lo ignora, así que «worktree
  limpio» no prueba que no haya uno). Solo se crea uno temporal si no existe, con testigo en el directorio git del
  worktree, y solo se borra si el testigo existe (Paso 0 y Limpieza).
- Pint: `CLAUDE.md:200-201` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Se usa esa orden.
- Toda comparación de listas ordenadas (`comm`, `sort`) corre con `LC_ALL=C` (`normalizar-fallos.sh` ordena así y las
  líneas llevan `⨯`).

## Literales del lock (BASE, `packages` + `packages-dev`, comprobados con jq el 29-nov)

| Paquete | Sección | BASE | Objetivo | `--with` | Por qué |
|---|---|---|---|---|---|
| filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets} | packages | `v5.12.0` | `v5.12.1` | — | parche |
| filament/upgrade | packages-dev | `v5.12.0` | `v5.12.1` | — | parche |
| spatie/laravel-csp | packages | `3.31.1` | `3.32.0` | — | menor, dentro de `^3.28` |
| inertiajs/inertia-laravel | packages | `v3.7.0` | `v3.8.0` | — | menor, dentro de `^3.5` |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` | 4.3.1 da 500 en el panel de roles; `composer.json` fija `~4.2.0` |
| muni-graneros/laravel-muni-ui | packages | `v0.22.4` | `v0.22.4` | `0.22.4` | 0.23 es mayor en 0.x |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` | 8.x es mayor |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — | ya en el objetivo |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — | ya en el objetivo |

Este repo no usa `laravel-muni-mfa`.

## Diagnóstico

Reemplaza al PR rojo de dependabot **#156** (`dependabot/composer/develop/menores-f59ec93e40`, «menores», 6 updates),
que cuela filament-shield 4.3.1 y muni-ui 0.23.0.

Prueba en seco del arquitecto (29-nov 15:16, orden del paso 3 con `--dry-run`, rc=0): «Lock file operations: 0
installs, 13 updates, 0 removals»: los 10 `filament/*` y `filament/upgrade` v5.12.0 → v5.12.1,
`inertiajs/inertia-laravel` v3.7.0 → v3.8.0, `spatie/laravel-csp` 3.31.1 → 3.32.0. Ningún otro paquete. «No security
vulnerability advisories found». `composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- **`vendor/` está enlazado con `cp -al`** con `~/ai-worktrees/feria-graneros-deps/vendor` (`find vendor -type f -links
  +1` da miles de archivos). Composer reescribe en su sitio `vendor/composer/installed.{json,php}`, `autoload_*.php` y
  los proxies de `vendor/bin/`: sin romper los enlaces, el `update` dejaría al otro worktree declarando 5.12.1 con
  código de 5.12.0. Lo resuelve el Paso 0 (`rm -rf vendor` + install limpio).
- `composer.json:62`: `post-autoload-dump` corre `ComposerScripts::postAutoloadDump`, `artisan package:discover --ansi`
  y `artisan filament:upgrade`. El CI instala **con** scripts (`ci.yml:139`, `:350`, `:472`), así que ejecuta esas dos
  órdenes; `filament:upgrade` = `filament:assets` + `config:clear` + `route:clear` + `view:clear`. El plan instala con
  `--no-scripts` y las reproduce con php85. `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament
  --force`) no se reproduce: el CI no corre `update` y muni-ui queda fijo.
- Assets: el `Dockerfile` no corre `composer install` (copia el binario, `Dockerfile:82`, y un `vendor/` que deja
  `ci.yml:472`). Los assets de Filament van versionados en `public/{js,css,fonts}/filament` por convención (47
  archivos). Patrón previo: `d4a0142 chore(deps): republica los assets de Filament 5.12.0 en public/`.
- Clave de tema del panel: Filament 5.10.2+ ya usa `filament:theme:mode` y `e2e/tests/accesibilidad.spec.ts` ya la usa.
  `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php:25` lo vigila leyendo el vendor: entra en la suite Unit.
- `CLAUDE.md:221` («### Versiones de ESTE repo (verificado en composer.lock el 2026-10-11)») y sus filas `:225-227`
  declaran versiones viejas (`v13.35.0`, `v4.4.7`, `v5.10.1`). No hay test que lo compare, pero miente: Tarea 3.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel). `grep -rnE
  "filament\.notifications|NotificationMailbox" tests app resources` no encuentra nada.
- **Línea base Unit** (`/home/cesar/ai-worktrees/dev26/base-unit-feria-graneros.log`, 28-nov):
  `26 failed, 13 skipped, 133 passed`; los 26 fallos son `PDOException` por falta de MariaDB (`GeocoderTest`,
  `ModelsTest`, `PersonaResolverTest`) y están en `/home/cesar/ai-worktrees/dev26/base-fallos-feria.txt`. El Paso 0 la
  vuelve a medir y exige que no tenga fallos fuera de ese archivo.
- **CSP e Inertia (cambio con impacto de seguridad):** tests de Feature sin base de datos: `CspPorRutaTest`,
  `CabecerasDeEndurecimientoTest`, `ConnectSrcSinComodinTest`, `SinCabecerasArtesanalesTest` (ninguno usa
  `RefreshDatabase` ni factories). Se miden en BASE (Paso 0) y tras el update. `tests/Feature/Inertia/FundacionInertiaTest.php`
  usa factories (MariaDB): lo corre el CI. La afirmación previa «inertia 3.8.0 sin cambios de contrato» era **NO
  VERIFICADA**: la Tarea 1 lee las notas de versión antes de commitear.

## Paso 0: aislar `vendor/`, `.env` temporal y líneas base (no se commitea)

1. `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/feria-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla: detenerse y reportar, sin borrar nada.
2. `rm -rf vendor` (quita solo las entradas de este directorio; los inodos siguen vivos en la otra copia) e instalar
   limpio sobre el lock de BASE:
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura fe1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs )`
   y luego `/home/cesar/bin/carga-segura fe1129-discover0 -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`.
3. `.env` temporal:
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe y no crear testigo.
4. Línea base Unit:
   `D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura fe1129-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/base-unit.log 2>&1; LC_ALL=C bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/base-unit.log > $D/base-unit.txt; grep -E "Tests:" $D/base-unit.log | tail -1`
5. Línea base CSP (Feature sin MariaDB):
   `D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura fe1129-csp0 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest tests/Feature/CspPorRutaTest.php tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/ConnectSrcSinComodinTest.php tests/Feature/SinCabecerasArtesanalesTest.php --colors=never > $D/base-csp.log 2>&1; LC_ALL=C bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/base-csp.log > $D/base-csp.txt; grep -E "Tests:" $D/base-csp.log | tail -1`
   Si `base-csp.log` no trae línea `Tests: … passed` (no arrancó): anotar «CSP: PENDIENTE CI» en el informe, omitir la
   verificación 13 de la Tarea 1 y la Final 2; el arquitecto no aprueba la publicación sin el CI en verde.

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, ANTES del update):
1. `test -z "$(find vendor -type f -links +1 | head -1)"`
2. `git -c core.fsmonitor= merge-base --is-ancestor 514581a34ecbf213f12df23fed1d41bd09327143 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 514581a34ecbf213f12df23fed1d41bd09327143 HEAD | grep -vxF .superpowers/minimax/deps-1129/plan.md)"`
3. Línea base válida: `export LC_ALL=C; D=.superpowers/minimax/deps-1129; grep -qE "Tests:.*[0-9]+ passed" $D/base-unit.log && test -z "$(comm -13 /home/cesar/ai-worktrees/dev26/base-fallos-feria.txt $D/base-unit.txt)"`
   (si falla: detenerse y reportar; no se compara contra una base vacía o rota).
4. Línea base PHPStan: `/home/cesar/bin/carga-segura fe1129-stan0 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   (si da rojo en BASE: detenerse y reportar).

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1: subir Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0

1. **Rojo real, antes del update:** `VER deps-1129 1 --rojo '<mismo comando de la verificación 1>'`. Tiene que salir ≠ 0.
2. No editar `composer.json`.
3. Actualizar, exactamente:
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura fe1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp inertiajs/inertia-laravel -W --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-ui:0.22.4 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs )`
   Debe dar las mismas 13 operaciones de la prueba en seco. Si aparece otro paquete: **detenerse** y reportar.
4. **Notas de versión (obligatorio, antes del commit):**
   - laravel-csp: leer `vendor/spatie/laravel-csp/CHANGELOG.md` entre 3.31.1 y 3.32.0.
   - inertia-laravel (el paquete no trae CHANGELOG en `dist`): `GH_TOKEN="$(timeout 10 gh auth token --user muni-graneros)" gh api repos/inertiajs/inertia-laravel/releases/tags/v3.8.0 --jq .body`
     (repo público; solo lectura; cuenta `muni-graneros`).
   - Citar en el informe del carril las líneas que tocan nonce, políticas, cabeceras, el middleware de Inertia, props
     compartidas o flash. Si alguna anuncia un cambio incompatible o de comportamiento por defecto en esos puntos:
     **detenerse** y reportar sin commitear.
5. Solo cambia `composer.lock` (más `vendor/`, no versionado).
6. Reproducir el `post-autoload-dump` del CI (parte 1):
   `/home/cesar/bin/carga-segura fe1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
7. Commit: `git -c core.fsmonitor= commit -m "chore(deps): Filament 5.12.1, laravel-csp 3.32.0 e inertia-laravel 3.8.0; reemplaza #156 sin filament-shield 4.3 ni muni-ui 0.23" --only -- composer.lock`

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, tras el commit):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "inertiajs/inertia-laravel v3.8.0" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-ui v0.22.4" -e "spatie/laravel-csp 3.32.0" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 18`
2. Exactamente esos 13 paquetes cambian (ni altas, ni bajas, ni otros):
   `export LC_ALL=C; q="(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version"; d="$(diff <(git -c core.fsmonitor= show 514581a34ecbf213f12df23fed1d41bd09327143:composer.lock | jq -r "$q" | sort) <(jq -r "$q" composer.lock | sort))"; e="filament/actions filament/filament filament/forms filament/infolists filament/notifications filament/query-builder filament/schemas filament/support filament/tables filament/upgrade filament/widgets inertiajs/inertia-laravel spatie/laravel-csp"; test "$(echo "$d" | grep "^>" | cut -d" " -f2 | paste -sd" ")" = "$e" && test "$(echo "$d" | grep "^<" | cut -d" " -f2 | paste -sd" ")" = "$e"`
3. `test "$(git -c core.fsmonitor= diff --name-only 514581a34ecbf213f12df23fed1d41bd09327143 HEAD -- composer.json composer.lock)" = composer.lock`
4. `export LC_ALL=C; diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/feria-graneros-deps1129 514581a34ecbf213f12df23fed1d41bd09327143 composer.lock`
6. `/home/cesar/bin/carga-segura fe1129-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
7. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
8. `test -z "$(find vendor -type f -links +1 | head -1)"`
9. `/home/cesar/bin/carga-segura fe1129-stan1 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
10. `/home/cesar/bin/carga-segura fe1129-pint1 -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"`
11. Unit sin fallos nuevos y sin caída de aprobados (orden **UNIT**, se repite en el Final):
    `export LC_ALL=C; D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura fe1129-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/unit.log > $D/unit.txt; grep -E "Tests:" $D/unit.log | tail -1; n="$(comm -13 $D/base-unit.txt $D/unit.txt)"; echo "$n"; test -z "$n" && grep -qE "Tests:.*[0-9]+ passed" $D/unit.log && test "$(grep -oE "[0-9]+ passed" $D/unit.log | tail -1 | cut -d" " -f1)" -ge "$(grep -oE "[0-9]+ passed" $D/base-unit.log | tail -1 | cut -d" " -f1)"`
12. `git -c core.fsmonitor= diff --quiet 514581a34ecbf213f12df23fed1d41bd09327143 HEAD -- config/sentry.php app/Support/VariableDeEntorno.php && git -c core.fsmonitor= diff --quiet -- config/sentry.php app/Support/VariableDeEntorno.php`
13. CSP sin fallos nuevos frente a BASE (orden **CSP**, se repite en el Final; omitir solo si el Paso 0.5 quedó
    «PENDIENTE CI»):
    `export LC_ALL=C; D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura fe1129-csp -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest tests/Feature/CspPorRutaTest.php tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/ConnectSrcSinComodinTest.php tests/Feature/SinCabecerasArtesanalesTest.php --colors=never > $D/csp.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/csp.log > $D/csp.txt; grep -E "Tests:" $D/csp.log | tail -1; n="$(comm -13 $D/base-csp.txt $D/csp.txt)"; echo "$n"; test -z "$n" && grep -qE "Tests:.*[0-9]+ passed" $D/csp.log && test "$(grep -oE "[0-9]+ passed" $D/csp.log | tail -1 | cut -d" " -f1)" -ge "$(grep -oE "[0-9]+ passed" $D/base-csp.log | tail -1 | cut -d" " -f1)"`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. `/home/cesar/bin/carga-segura fe1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
2. Listar los cambios: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- . ':!.superpowers'`.
   - Cualquier ruta fuera de `^public/(js|css|fonts)/filament/` (modificada o **nueva**, p. ej. assets de un plugin):
     detenerse y reportar las rutas, sin commitear ni borrar nada.
   - Lista **vacía**: 5.12.1 no cambió assets. Sin commit ni rojo: registrar solo la verificación 1 y anotarlo.
   - Cambios, todos dentro de esas rutas: **rojo real antes del commit**:
     `VER deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron:
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (`VER deps-1129 2 '<cmd>'`, en verde, **tras el commit**):
1. `/home/cesar/bin/carga-segura fe1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"`
2. (solo si hubo commit) `test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1 HEAD | grep -vE "^public/(js|css|fonts)/filament/")"`

## Tarea 3: tabla de versiones del CLAUDE.md

1. **Rojo antes de editar:** `VER deps-1129 3 --rojo '<mismo comando de la verificación 1>'` (BASE declara `v13.35.0`).
2. Reemplazar **exactamente** estas cuatro líneas y nada más del archivo:
   - `CLAUDE.md:221`: `### Versiones de ESTE repo (verificado en composer.lock el 2026-10-11)` →
     `### Versiones de ESTE repo (verificado en composer.lock el 2026-11-29)`
   - `CLAUDE.md:225`: `` | laravel/framework | `v13.35.0` | `` → `` | laravel/framework | `v13.44.1` | ``
   - `CLAUDE.md:226`: `` | livewire/livewire | `v4.4.7` | `` → `` | livewire/livewire | `v4.4.10` | ``
   - `CLAUDE.md:227`: `` | filament/filament | `v5.10.1` | `` → `` | filament/filament | `v5.12.1` | ``
   Las filas de `laravel-muni-candados`, tailwindcss y vite (`:228-230`) no se tocan.
3. Commit: `git -c core.fsmonitor= commit -m "docs: CLAUDE.md declara las versiones reales del lock (Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1)" --only -- CLAUDE.md`

Verificación (`VER deps-1129 3 '<cmd>'`, en verde, tras el commit):
1. `for p in laravel/framework livewire/livewire filament/filament; do v=$(jq -r --arg p "$p" "(.packages+.[\"packages-dev\"])[]|select(.name==\$p).version" composer.lock); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "CLAUDE.md no declara $p $v"; exit 1; }; done`
2. `test "$(git -c core.fsmonitor= diff --numstat HEAD~1 HEAD)" = "$(printf "4\t4\tCLAUDE.md")"`

## Final

Con el `.env` temporal todavía presente. Registrar con `VER deps-1129 final '<cmd>'`:
1. La orden **UNIT** (Tarea 1, verificación 11) con el nombre `fe1129-fin-unit`.
2. La orden **CSP** (Tarea 1, verificación 13) con el nombre `fe1129-fin-csp` (omitir solo si quedó «PENDIENTE CI»).
3. `/home/cesar/bin/carga-segura fe1129-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
4. `/home/cesar/bin/carga-segura fe1129-fin-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/feria-graneros-deps1129 514581a34ecbf213f12df23fed1d41bd09327143 composer.lock`
6. `test -z "$(git -c core.fsmonitor= diff --name-only 514581a34ecbf213f12df23fed1d41bd09327143 HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"`
7. `command -v red-team-fuzzer universal-pattern-detector && /home/cesar/bin/carga-segura fe1129-rtf -- red-team-fuzzer .`
8. `/home/cesar/bin/carga-segura fe1129-upd -- universal-pattern-detector --with-semgrep .`
   (7 y 8 son la invocación del CLAUDE.md global. Si alguno sale 1: reportar cada hallazgo con su ruta; si todos están
   bajo `vendor/` o en archivos que este carril no toca, anotarlo como preexistente; nunca editar `vendor/`.)

**Limpieza, después de las 8 anteriores** (nunca antes: Unit y CSP necesitan el `.env`):
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #156 (lo hace el arquitecto al publicar).
- PR #145 y sus archivos (`config/sentry.php`, `app/Support/VariableDeEntorno.php`): otro carril.
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-ui` 0.23.x, `spatie/laravel-permission` 8.x:
  quedan como en el lock de BASE.
- `composer.json`, npm (`package.json`, `e2e/`), workflows, Dockerfile, código y tests de la aplicación, salvo
  `CLAUDE.md:221,225-227` en la Tarea 3.
- `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament`): el CI no corre `update`.
- La suite Feature que pide MariaDB (incluye `tests/Feature/Inertia/FundacionInertiaTest.php`) y el E2E: los corre el CI
  antes de fusionar; el arquitecto no publica sin ese CI en verde.
- Levantar una suite aislada con MariaDB/Redis propios en el Xeon para este carril.
- Fallos de la suite Unit que ya existen en BASE (`base-unit.txt`).
- Leer, mostrar o modificar un `.env` que no haya creado este plan; tocar el `vendor/` de otro worktree.
- `~/.claude`, el arnés de revisión y `verificar.sh`.

## Respuesta a la crítica

Correcciones comunes del arquitecto (a-k): (a) Paso 0 con `rm -rf vendor` + install limpio y `find -links +1` vacío
(Paso 0, Tarea 1 v8, Final 6); (b) toda lectura del lock usa `packages` + `packages-dev`; (c) lock en `--rojo` antes del
update y en verde después; (d) `.env` con testigo en el directorio git, borrado solo si lo creó el plan, nunca leído;
(e) assets: rojo antes del commit, idempotencia tras el commit, commit solo con las rutas de `git status --porcelain`;
(f) `package:discover` y `filament:upgrade` con php85; (g) sha BASE literal, `merge-base --is-ancestor` y solo `plan.md`
encima; (h) `CLAUDE.md:221` y `:225-227` con texto viejo y nuevo; (i) tabla de literales; (j) línea base Unit medida
en el Paso 0 y validada contra `base-fallos-feria.txt`; (k) `pint --dirty --format agent` según `CLAUDE.md:200-201`,
sin `--test`.

1. **`composer update` escribe en `vendor/` compartido (grave)** — Aceptada. Confirmado: miles de archivos con más de
   un enlace. Paso 0 con `rm -rf vendor` + install limpio en vez de `cp -a vendor vendor.solo` (duplicaría ~30 mil
   archivos para tirarlos); misma comprobación `find -links +1` vacía, registrada en el Paso 0.
2. **Unit pasa aunque Pest no corra (grave)** — Aceptada. UNIT y CSP exigen `Tests: … passed` y aprobados ≥ base; la
   base Unit se valida en el Paso 0 v3 y la CSP sin línea `Tests:` pasa a «PENDIENTE CI».
3. **`comm` con otra configuración regional** — Aceptada. `LC_ALL=C` en toda comparación ordenada.
4. **`gh auth token` puede colgarse** — Aceptada en parte. `timeout 10` y `test -n "$t"` en la receta. Rechazado el
   «si falla, seguir sin token»: no está verificado que todos los `muni-graneros/*` sean públicos; si no hay token, se
   detiene y se reporta.
5. **`.env` puede borrar uno real y choca con la verificación** — Aceptada. Testigo en el directorio git, `.env` creado
   una vez en el Paso 0 y borrado en la Limpieza final solo con testigo; desaparece `test ! -e .env`.
6. **Archivos nuevos sin versionar en la Tarea 2** — Aceptada en parte. Se listan con `status --untracked-files=all`;
   cualquier ruta nueva o modificada fuera de `public/(js|css|fonts)/filament/` **detiene** la tarea y se reporta.
   Rechazado borrarlas con `rm`: sería decidir sin el arquitecto qué publica un plugin.
7. **`.superpowers/` no está ignorado** — Aceptada. Confirmado. Texto corregido y el Final 6 exige que en
   `.superpowers/` solo cambie `plan.md` frente a BASE.
8. **CSP e Inertia sin prueba de comportamiento** — Aceptada en parte. Se añaden: lectura obligatoria del CHANGELOG de
   laravel-csp y de las notas de versión de inertia-laravel 3.8.0 (con parada si hay cambio incompatible), y los 4
   tests de CSP sin MariaDB medidos en BASE y tras el update. La frase «sin cambios de contrato» queda marcada NO
   VERIFICADA hasta esa lectura. Rechazado levantar una suite aislada con MariaDB/Redis en el Xeon: carga pesada en un
   equipo con historial de cuelgues por memoria, y `FundacionInertiaTest` y el resto de Feature los corre el CI antes
   de fusionar; el arquitecto no publica sin ese verde.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
