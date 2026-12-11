# Plan deps-1129: Filament 5.12.1 y laravel-csp 3.32.0 — control-acceso-graneros

Worktree `/home/cesar/ai-worktrees/control-acceso-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `1df6e934edbf6c3dff28a0adf61f4c5242732079`** (origin/develop al 29-nov 14:45, `ls-remote`). HEAD **no** es
BASE: encima van solo los commits del plan (`9b3425b plan: deps-1129` y el de este plan corregido), que tocan
únicamente `.superpowers/minimax/deps-1129/plan.md` (comprobado con `git show --stat 9b3425b`). Todo diff se hace contra
el sha BASE literal, nunca contra `origin/develop` (puede moverse).
**Solo local:** commits locales, sin push, sin PR, sin CI (los publica el arquitecto).

## Reglas de ejecución

- Todo lo pesado (composer install/update/audit, pest, phpstan, pint, artisan, escáneres) va SOLO por
  `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Sin umbrales manuales de memoria.
- PHP: `/home/cesar/ai-worktrees/dev26/php85` (PHP 8.5 del runtime municipal en docker, sin red, con intl/zip/gd/redis;
  monta el directorio actual) para **artisan, pest, phpstan y pint**. Composer: `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`
  (PHP 8.4 del host, con red) y siempre con `--no-scripts --ignore-platform-reqs` en `install`/`update` (los scripts
  de `post-autoload-dump` se reproducen a mano con php85, ver Tarea 1 paso 5 y Tarea 2).
- `VER` abrevia `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`; `D` abrevia
  `.superpowers/minimax/deps-1129`. En los comandos se escriben completos o se definen dentro del propio comando.
- Commits: `git -c core.fsmonitor= commit -m "<mensaje>" --only -- <rutas>` (el `-m` va ANTES de `--only --`), mensaje
  en español, **sin atribución a IA**.
- `.superpowers/` **no** está en `.gitignore` de este repo (`*.log` sí, `.gitignore:33`): los `.txt` de medición quedan
  sin versionar. **Nunca** `git add` sobre `.superpowers/`.
- **Credenciales de composer** (solo `install` y `update`; `audit --locked` y `validate` corren sin ellas). Receta
  exacta, en una sola orden y en subshell (la variable muere con ella), cuenta `muni-graneros`:
  `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura <nombre> -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar <subcomando> … )`
  Si `gh` no entrega token en 10 s: detenerse y reportar. Prohibido: `export COMPOSER_AUTH`, `echo` del token,
  `set -x`, `env`/`printenv`, `composer config`, `composer diagnose`, `auth.json`, y meter la receta dentro de `VER`
  (quedaría escrita en `verificacion.txt`).
- `.env`: **nunca** leer, mostrar, copiar ni editar un `.env` que ya exista. Solo se crea uno temporal si no existe, con
  testigo en el directorio git del worktree, y solo se borra si el testigo existe (Paso 0 y Limpieza).
- Pint: `CLAUDE.md:253-254` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Se usa esa orden.

## Literales del lock (BASE, `packages` + `packages-dev`, comprobados con jq el 29-nov)

Los `--with=` son restricciones y van **sin** `v`; las comprobaciones del lock usan el literal exacto.

| Paquete | Sección | BASE | Objetivo | `--with` | Por qué |
|---|---|---|---|---|---|
| filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets} | packages | `v5.12.0` | `v5.12.1` | — | parche |
| filament/upgrade | packages-dev | `v5.12.0` | `v5.12.1` | — | parche |
| spatie/laravel-csp | packages | `3.31.1` | `3.32.0` | — | menor, dentro de `^3.29` |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` | 4.3.1 da 500 en el panel de roles; `composer.json` fija `~4.2.0`; `tests/Unit/PinDeFilamentShieldTest.php` lo exige |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` | `tests/Unit/MfaVersion1262Test.php` la fija |
| muni-graneros/laravel-muni-ui | packages | `v0.22.2` | `v0.22.2` | `0.22.2` | `tests/Unit/MuniUiVersion0222Test.php` la fija |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` | 8.x es mayor |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — | ya en el objetivo |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — | ya en el objetivo |

## Diagnóstico

Reemplaza al PR rojo de dependabot **#186** (`dependabot/composer/develop/menores-2af76b6b6c`, «menores», 6 updates),
que cuela filament-shield 4.3.1, muni-mfa 1.26.3 y muni-ui 0.22.4.

Prueba en seco del arquitecto (29-nov 14:55, orden del paso 3 con `--dry-run`, rc=0): cambian exactamente 12 paquetes
(los 10 `filament/*`, `filament/upgrade`, `spatie/laravel-csp`), 0 altas, 0 bajas, «No security vulnerability
advisories found». `composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- **`vendor/` está enlazado con `cp -al`** con `~/ai-worktrees/control-acceso-graneros-deps/vendor` (`find vendor -type f
  -links +1` da miles de archivos). Composer reescribe en su sitio `vendor/composer/installed.{json,php}`,
  `autoload_*.php` y los proxies de `vendor/bin/`: sin romper los enlaces, el install/update corrompería el `vendor/`
  del otro worktree. Lo resuelve el Paso 0 (`rm -rf vendor` + install limpio).
- Estado de `vendor/` hoy (29-nov): `installed.json` ya trae `filament/filament v5.12.0` y `laravel-muni-ui v0.22.2`
  (alguien corrió `install` sobre BASE). No se saca ninguna conclusión de eso: se reinstala limpio y se comprueba con la
  verificación 4 de la Tarea 1.
- `composer.json:64-68`: `post-autoload-dump` corre `ComposerScripts::postAutoloadDump`, `artisan package:discover
  --ansi` y `artisan filament:upgrade`. El CI instala **con** scripts (`ci.yml:108` y `:251`, `imagen.yml:123`), así que
  ejecuta esas dos órdenes de artisan; `filament:upgrade` = `filament:assets` + `config:clear` + `route:clear` +
  `view:clear`. El plan instala con `--no-scripts` (composer del host no debe correr artisan con PHP 8.4) y reproduce
  `package:discover` (Tarea 1) y `filament:upgrade` (Tarea 2) con php85. `post-update-cmd` no se reproduce: el CI
  nunca corre `composer update`.
- Assets: el `Dockerfile` no corre `composer install` (solo copia el binario, `Dockerfile:100`). Los assets de Filament
  van versionados en `public/{js,css,fonts}/filament` por convención del repo. Patrón previo: `87f7d70 chore(deps):
  republica los assets de Filament 5.12.0 en public/`.
- `tests/Feature/DocumentacionNoMienteTest.php:49` («la tabla de versiones del CLAUDE.md coincide con composer.lock»)
  compara la tabla `CLAUDE.md:274` («### Versiones de ESTE repo (verificado en composer.lock)») con el lock leyendo
  `packages` + `packages-dev` (`:42`). La fila `CLAUDE.md:280` (`` | filament/filament | `v5.12.0` | ``) rompe tras el
  bump hasta actualizarla; el mensaje esperado sale de `:68`.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel). Nada de Filament que
  re-copiar. `grep -rnE "filament\.notifications|NotificationMailbox" tests app resources` no encuentra nada; los
  `->assertNotified(...)` (`tests/Feature/BridgeResourceTest.php:81`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php:87`)
  usan el helper de Filament.
- **Línea base Unit** (`/home/cesar/ai-worktrees/dev26/base-unit-control-acceso-graneros.log`, 28-nov):
  `1 failed, 16 skipped, 196 passed`; el único fallo es `RedisEndurecidoTest` y está en
  `/home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt`. El plan vuelve a medirla en este worktree (Paso 0) y
  exige que no tenga fallos fuera de ese archivo.
- CSP (laravel-csp 3.32.0): tests de Feature sin `RefreshDatabase`: `CabecerasDeEndurecimientoTest`,
  `PoliticaDeSpatieTest`, `PoliticaDeContenidoTest`, `SinCabecerasArtesanalesTest`. Se miden en BASE (Paso 0) y se
  exige que no aparezcan fallos nuevos. `CspConnectSrcAcotadoTest` usa `RefreshDatabase`: lo corre el CI.

## Paso 0: aislar `vendor/`, `.env` temporal y líneas base (no se commitea)

1. Comprobar worktree y que `vendor` es un directorio real:
   `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla: detenerse y reportar, sin borrar nada.
2. Romper los enlaces sin tocar el origen: `rm -rf vendor` (quita solo las entradas de este directorio; los inodos
   siguen vivos en la otra copia) e instalar limpio sobre el lock de BASE:
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura ca1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs )`
   y luego `/home/cesar/bin/carga-segura ca1129-discover0 -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`.
3. `.env` temporal:
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe y no crear testigo.
4. Línea base Unit en este worktree:
   `D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura ca1129-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/base-unit.log 2>&1; LC_ALL=C bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/base-unit.log > $D/base-unit.txt; grep -E "Tests:" $D/base-unit.log | tail -1`
5. Línea base CSP (Feature sin MariaDB):
   `D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura ca1129-csp0 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/PoliticaDeSpatieTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/SinCabecerasArtesanalesTest.php --colors=never > $D/base-csp.log 2>&1; LC_ALL=C bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/base-csp.log > $D/base-csp.txt; grep -E "Tests:" $D/base-csp.log | tail -1`
   Si `base-csp.log` no trae línea `Tests:` (no arrancó), anotar «CSP: PENDIENTE CI» en el informe y omitir la
   verificación Final 2; el arquitecto no aprueba la publicación sin el CI en verde.

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, ANTES del update):
1. `test -z "$(find vendor -type f -links +1 | head -1)"`
2. `git -c core.fsmonitor= merge-base --is-ancestor 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vxF .superpowers/minimax/deps-1129/plan.md)"`
3. Línea base válida: `export LC_ALL=C; D=.superpowers/minimax/deps-1129; grep -qE "Tests:.*[0-9]+ passed" $D/base-unit.log && test -z "$(comm -13 /home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt $D/base-unit.txt)"`
   (si falla: detenerse y reportar; no se compara contra una base vacía o rota).
4. Línea base PHPStan: `/home/cesar/bin/carga-segura ca1129-stan0 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   (si da rojo en BASE: detenerse y reportar, no es de este cambio).

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1: subir Filament 5.12.1 y laravel-csp 3.32.0

1. **Rojo real, antes del update:** registrar la verificación 1 de abajo con
   `VER deps-1129 1 --rojo '<mismo comando de la verificación 1>'`. Tiene que salir ≠ 0 (BASE tiene `v5.12.0` y `3.31.1`).
2. No editar `composer.json`.
3. Actualizar, exactamente:
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura ca1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update filament/filament filament/upgrade spatie/laravel-csp -W --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs )`
   Debe dar las mismas 12 operaciones de la prueba en seco. Si aparece otro paquete: **detenerse** y reportar.
4. Solo cambia `composer.lock` (más `vendor/`, no versionado).
5. Reproducir el `post-autoload-dump` del CI (parte 1):
   `/home/cesar/bin/carga-segura ca1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
   (`filament:upgrade` va en la Tarea 2).
6. Commit: `git -c core.fsmonitor= commit -m "chore(deps): Filament 5.12.1 y laravel-csp 3.32.0; reemplaza #186 sin filament-shield 4.3, muni-mfa 1.26.3 ni muni-ui 0.22.4" --only -- composer.lock`

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, tras el commit):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-mfa v1.26.2" -e "muni-graneros/laravel-muni-ui v0.22.2" -e "spatie/laravel-csp 3.32.0" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 18`
2. Exactamente esos 12 paquetes cambian (ni altas, ni bajas, ni otros):
   `export LC_ALL=C; q="(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version"; d="$(diff <(git -c core.fsmonitor= show 1df6e934edbf6c3dff28a0adf61f4c5242732079:composer.lock | jq -r "$q" | sort) <(jq -r "$q" composer.lock | sort))"; e="filament/actions filament/filament filament/forms filament/infolists filament/notifications filament/query-builder filament/schemas filament/support filament/tables filament/upgrade filament/widgets spatie/laravel-csp"; test "$(echo "$d" | grep "^>" | cut -d" " -f2 | paste -sd" ")" = "$e" && test "$(echo "$d" | grep "^<" | cut -d" " -f2 | paste -sd" ")" = "$e"`
3. `test "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD -- composer.json composer.lock)" = composer.lock`
4. `export LC_ALL=C; diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 1df6e934edbf6c3dff28a0adf61f4c5242732079 composer.lock`
6. `/home/cesar/bin/carga-segura ca1129-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
7. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
8. `test -z "$(find vendor -type f -links +1 | head -1)"`
9. `/home/cesar/bin/carga-segura ca1129-stan1 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
10. `/home/cesar/bin/carga-segura ca1129-pint1r3 -- php ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"`
11. Unit sin fallos nuevos y sin caída de aprobados (orden **UNIT**, se repite en el Final):
    `export LC_ALL=C; D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura ca1129-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/unit.log > $D/unit.txt; grep -E "Tests:" $D/unit.log | tail -1; n="$(comm -13 $D/base-unit.txt $D/unit.txt)"; echo "$n"; test -z "$n" && grep -qE "Tests:.*[0-9]+ passed" $D/unit.log && test "$(grep -oE "[0-9]+ passed" $D/unit.log | tail -1 | cut -d" " -f1)" -ge "$(grep -oE "[0-9]+ passed" $D/base-unit.log | tail -1 | cut -d" " -f1)"`
12. Pines: `/home/cesar/bin/carga-segura ca1129-pines -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MuniUiVersion0222Test.php tests/Unit/MfaVersion1262Test.php --colors=never`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. Reproducir el `post-autoload-dump` del CI (parte 2), no solo `filament:assets`:
   `/home/cesar/bin/carga-segura ca1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
2. Listar los cambios: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- . ':!.superpowers'`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/` (modificada o nueva): detenerse y
     reportar las rutas, sin commitear ni borrar nada.
   - Si la lista está **vacía**: 5.12.1 no cambió ningún asset. Sin commit ni rojo posible: registrar solo la
     verificación 1 de abajo y anotar en el informe que la tarea no produjo cambios.
   - Si hay cambios, todos dentro de esas rutas: **rojo real antes del commit**:
     `VER deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron (las nuevas necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (`VER deps-1129 2 '<cmd>'`, en verde, **tras el commit**):
1. Idempotencia sobre HEAD, igual que el CI: `/home/cesar/bin/carga-segura ca1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"`
2. (solo si hubo commit) `c=$(git -c core.fsmonitor= log -1 --format=%H --grep="^chore(deps): republica los assets de Filament 5.12.1") && test -n "$c" && test -z "$(git -c core.fsmonitor= diff --name-only $c~1 $c | grep -vE "^public/(js|css|fonts)/filament/")"`

## Tarea 3: tabla de versiones del CLAUDE.md

1. **Rojo acotado al `it()` de la tabla**, antes de editar:
   `VER deps-1129 3 --rojo '/home/cesar/bin/carga-segura ca1129-doc0 -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock" --colors=never'`
   Leer la salida: el fallo tiene que ser «El CLAUDE.md dice que filament/filament es v5.12.0 y composer.lock tiene
   v5.12.1» (`DocumentacionNoMienteTest.php:68`). Si falla por otra causa (arranque, entorno): detenerse y reportar.
2. Bajo el título `CLAUDE.md:274`, reemplazar **exactamente** la línea `CLAUDE.md:280`:
   `` | filament/filament | `v5.12.0` | `` → `` | filament/filament | `v5.12.1` | ``. Ningún otro cambio en el archivo.
3. Commit: `git -c core.fsmonitor= commit -m "docs: CLAUDE.md declara Filament 5.12.1" --only -- CLAUDE.md`

Verificación (`VER deps-1129 3 '<cmd>'`, en verde, tras el commit):
1. `/home/cesar/bin/carga-segura ca1129-doc1 -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock" --colors=never`
2. `c=$(git -c core.fsmonitor= log -1 --format=%H --grep="^docs: CLAUDE.md declara Filament 5.12.1") && test -n "$c" && test "$(git -c core.fsmonitor= diff --numstat $c~1 $c)" = "$(printf "1\t1\tCLAUDE.md")"`

## Final

Con el `.env` temporal todavía presente. Registrar con `VER deps-1129 final '<cmd>'`:
1. La orden **UNIT** (Tarea 1, verificación 11) con el nombre `ca1129-fin-unit`.
2. CSP sin fallos nuevos frente a BASE (omitir solo si el Paso 0.5 quedó «PENDIENTE CI»):
   `export LC_ALL=C; D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura ca1129-fin-csp -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/PoliticaDeSpatieTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/SinCabecerasArtesanalesTest.php --colors=never > $D/csp.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/csp.log > $D/csp.txt; grep -E "Tests:" $D/csp.log | tail -1; n="$(comm -13 $D/base-csp.txt $D/csp.txt)"; echo "$n"; test -z "$n" && grep -qE "Tests:.*[0-9]+ passed" $D/csp.log && test "$(grep -oE "[0-9]+ passed" $D/csp.log | tail -1 | cut -d" " -f1)" -ge "$(grep -oE "[0-9]+ passed" $D/base-csp.log | tail -1 | cut -d" " -f1)"`
3. `/home/cesar/bin/carga-segura ca1129-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
4. `/home/cesar/bin/carga-segura ca1129-fin-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 1df6e934edbf6c3dff28a0adf61f4c5242732079 composer.lock`
6. `test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"`
7. `command -v red-team-fuzzer universal-pattern-detector && /home/cesar/bin/carga-segura ca1129-rtf -- red-team-fuzzer .`
8. `/home/cesar/bin/carga-segura ca1129-upd -- universal-pattern-detector --with-semgrep .`
   (7 y 8 son la invocación del CLAUDE.md global. Si alguno sale 1: reportar cada hallazgo con su ruta; si todos están
   bajo `vendor/` o en archivos que este carril no toca, anotarlo como preexistente para el arquitecto; nunca editar
   `vendor/`.)

**Limpieza, después de las 8 anteriores** (nunca antes: Unit y CSP necesitan el `.env`):
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Ronda 3: solo se repiten las verificaciones (el trabajo ya está commiteado)

La revisión 2 no encontró fallos en el cambio. Los rojos que reportó salen de tres comandos de verificación que el
plan escribió mal y que ya están corregidos arriba:
- **Pint (Tarea 1, verificación 10).** La imagen `php85` no tiene `git`, y `pint --dirty` lo exige («The [--dirty]
  option is only available when using Git»). Ahora corre con el `php` del host (8.4), igual que en paginaweb.
- **Tarea 2, verificación 2.** Usaba `HEAD~1 HEAD` cuando HEAD ya no era el commit de los assets. Ahora busca ese
  commit por su asunto. La primera versión de esta verificación además tenía mal las comillas (salida 2).
- **Tarea 3, verificación 2.** Tenía el mismo problema con el commit de `CLAUDE.md`.

El arquitecto comprobó a mano que el commit de los assets (`15c2b49`) toca solo 8 archivos, todos bajo
`public/(js|css|fonts)/filament/`.

En esta ronda:
1. **NO** se repite ningún paso de construcción: nada de `composer update`, `filament:upgrade` con commit, ni
   editar `CLAUDE.md`. Tampoco se hacen commits nuevos fuera de `.superpowers/`.
2. El arquitecto ya apartó el registro anterior como `verificacion-ronda1-2.txt`, que queda como evidencia de los rojos de las rondas 1 y 2. No se toca.
3. Del Paso 0 se rehace **solo el punto 3**, el `.env` temporal con su testigo, porque el Final lo necesita.
   - **NO** se rehacen los puntos 1, 2, 4 y 5. El punto 2 (`rm -rf vendor` + install del lock de BASE) dejaría
     `vendor/` en BASE y rompería las verificaciones.
   - Tampoco se repiten las verificaciones «ANTES del update» del Paso 0. Las líneas base `base-unit.*` y
     `base-csp.*` ya están en esta carpeta y se reutilizan tal cual.
   - El `vendor/` actual ya es el del lock nuevo y sin enlaces duros: lo comprueban las verificaciones 4 y 8 de la
     Tarea 1.
4. Se registran con `VER`, contra el estado actual y **en verde**, todas las verificaciones no `--rojo`, en este
   orden: Tarea 1 (1 a 12), Tarea 2 (1 y 2), Tarea 3 (1 y 2) y Final (1 a 8). Las de la Tarea 1 que comparan
   contra BASE (`1df6e934…`) siguen valiendo tal cual.
5. Al terminar se deshace el Paso 0: se borran el `.env` temporal y su testigo, como dice el plan.
6. Si alguna verificación sale en rojo: `bloqueo.md` con el comando y su salida. No se corrige nada del código.

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #186 (lo hace el arquitecto al publicar).
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-mfa` 1.26.3, `muni-graneros/laravel-muni-ui`
  0.22.4+, `spatie/laravel-permission` 8.x: quedan como en el lock de BASE.
- `composer.json`, npm (`package.json`, `e2e/`), workflows, Dockerfile, código y tests de la aplicación, salvo
  `CLAUDE.md:280` en la Tarea 3.
- `post-update-cmd` (`vendor:publish --tag=laravel-assets`): el CI no corre `update`.
- La suite Feature que pide MariaDB (`DB_DATABASE=sistema_test`, incluye `CspConnectSrcAcotadoTest`) y el E2E: los
  corre el CI antes de fusionar.
- Fallos de la suite Unit que ya existen en BASE (`base-unit.txt`).
- Leer, mostrar o modificar un `.env` que no haya creado este plan; tocar el `vendor/` de otro worktree.
- `~/.claude`, el arnés de revisión y `verificar.sh`.

## Respuesta a la crítica

Correcciones comunes del arquitecto (a-k): (a) Paso 0 con `rm -rf vendor` + install limpio y `find -links +1` vacío
(Paso 0, Tarea 1 v8, Final 6); (b) toda lectura del lock usa `packages` + `packages-dev` (jq); (c) la verificación del
lock se registra con `--rojo` antes del update y en verde después; (d) `.env` con testigo en el directorio git, borrado
solo si lo creó el plan, nunca leído; (e) assets: rojo antes del commit, idempotencia tras el commit, commit solo con las
rutas de `git status --porcelain`; (f) `package:discover` y `filament:upgrade` con php85, como el `post-autoload-dump`
del CI; (g) sha BASE literal, `merge-base --is-ancestor` y solo `plan.md` encima; (h) `CLAUDE.md:274` título y `:280`
fila, texto viejo y nuevo; (i) tabla de literales con y sin `v`; (j) línea base Unit medida en el Paso 0 y validada
contra `base-fallos-control-acceso.txt`; (k) `pint --dirty --format agent` según `CLAUDE.md:253-254`, sin `--test`.

1. **Escribir en `vendor/` afecta al otro worktree** — Aceptada. Confirmado: `find vendor -type f -links +1` da miles
   de archivos. Paso 0: `rm -rf vendor` + install limpio (más barato que `cp -a` de ~30 mil archivos para tirarlos).
2. **Diagnóstico de `vendor/` desactualizado** — Aceptada. Confirmado: `installed.json` ya trae muni-ui `v0.22.2`. La
   frase se reemplazó por «se reinstala limpio y se comprueba con la verificación 4».
3. **`.superpowers/` no está en `.gitignore`** — Aceptada. Confirmado. Texto corregido («quedan sin versionar; nunca
   `git add`») y el Final 6 exige que en `.superpowers/` solo cambie `plan.md` frente a BASE.
4. **La orden Unit pasa aunque Pest no corra** — Aceptada. UNIT exige línea `Tests: … passed`, aprobados ≥ base y
   `comm` con `LC_ALL=C`; la base se valida (Paso 0 v3) antes de usarla.
5. **Nada comprueba «exactamente 12 paquetes»** — Aceptada. Tarea 1 v2 compara altas y bajas del diff del lock contra
   la lista exacta de 12 nombres.
6. **`.env` temporal y verificación se contradicen** — Aceptada. El `.env` se crea una vez en el Paso 0 y vive hasta la
   Limpieza final; desaparece `test ! -e .env`. No se usa `trap` porque el `.env` debe sobrevivir entre órdenes; la
   Limpieza con testigo cubre el caso de fallo (si el carril se corta, el testigo indica que el `.env` es del plan).
7. **Rojo débil en la Tarea 3** — Aceptada en parte. Rojo y verde acotados con `--filter` al `it()` de `:49` y el
   constructor confirma el mensaje de `:68`. Rechazado registrar el rojo como verde con `grep` del mensaje: duplicaría
   la inversión y el arnés lo leería como un verde; el `--filter` ya aísla la causa.
8. **Credenciales ambiguas** — Aceptada. Receta en una sola orden y en subshell, con `timeout`, solo en `install` y
   `update`; `audit`/`validate` sin token; prohibido meterla en `VER`.
9. **Escáneres sobre `.` incluyen `vendor/`** — Aceptada en parte. Se añade `command -v` (comprobado: ambos en
   `/usr/local/bin`). Se mantiene `.`: es la invocación que fija el `CLAUDE.md` global; si sale 1 por `vendor/` se
   reporta como preexistente, sin tocar `vendor/`.
10. **`post-autoload-dump`, archivos nuevos y PHPStan con PHP del host** — Aceptada. `--no-scripts` como regla dura,
    `package:discover`/`filament:upgrade` con php85, cualquier ruta nueva o modificada fuera de
    `public/(js|css|fonts)/filament/` detiene la tarea, y PHPStan/Pint corren con php85.
11. **Confirmaciones** — Sin cambios.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
