# Plan deps-1129: Filament 5.12.1 — credenciales-graneros

Worktree `/home/cesar/ai-worktrees/credenciales-graneros-deps1129`, rama `bugfix/claude-deps-20261129`.
**BASE = `a22c015dc647696c4001ac86fe19ce41fc2d7979`** (origin/develop al 29-nov 14:45, `ls-remote`). HEAD **no** es
BASE: encima van solo los commits del plan (`ad19599 plan: deps-1129` y el de este plan corregido), que tocan
únicamente `.superpowers/minimax/deps-1129/plan.md` (comprobado con `git show --stat ad19599`). Todo diff se hace contra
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
- `.superpowers/` está en `.gitignore:45` (el `plan.md` se versionó a propósito). **Nunca** `git add` sobre
  `.superpowers/`.
- **Credenciales de composer** (solo `install` y `update`; `audit --locked` y `validate` corren sin ellas). Receta
  exacta, en una sola orden y en subshell (la variable muere con ella), cuenta `muni-graneros`:
  `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura <nombre> -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar <subcomando> … )`
  Si `gh` no entrega token en 10 s: detenerse y reportar. Prohibido: `export COMPOSER_AUTH`, `echo` del token,
  `set -x`, `env`/`printenv`, `composer config`, `composer diagnose`, `auth.json`, y meter la receta dentro de `VER`.
- `.env`: **nunca** leer, mostrar, copiar ni editar un `.env` que ya exista. Solo se crea uno temporal si no existe, con
  testigo en el directorio git del worktree, y solo se borra si el testigo existe (Paso 0 y Limpieza).
- Pint: `CLAUDE.md:229-230` manda `vendor/bin/pint --dirty --format agent` y prohíbe `pint --test`. Se usa esa orden.

## Literales del lock (BASE, `packages` + `packages-dev`, comprobados con jq el 29-nov)

| Paquete | Sección | BASE | Objetivo | `--with` | Por qué |
|---|---|---|---|---|---|
| filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets} | packages | `v5.12.0` | `v5.12.1` | — | parche |
| filament/upgrade | packages-dev | `v5.12.0` | `v5.12.1` | — | parche |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` | 4.3.1 da 500 en el panel de roles; `composer.json:16` fija `~4.2.0` |
| muni-graneros/laravel-muni-ui | packages | `v0.22.2` | `v0.22.2` | `0.22.2` | 0.23 es mayor en 0.x; `composer.json:23` pide `^0.22`; `tests/Feature/MuniUiAlDiaTest.php:9` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` | 8.x es mayor |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — | ya en el objetivo |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — | ya en el objetivo |

Este repo no usa `laravel-muni-mfa` ni `spatie/laravel-csp`.

## Diagnóstico

Reemplaza al PR rojo de dependabot **#94** (`dependabot/composer/develop/dependencias-menores-6ddd162993`,
«dependencias-menores», 4 updates), que cuela filament-shield 4.3.1 y muni-ui 0.23.0.

Pruebas en seco del arquitecto (29-nov, `--dry-run`, rc=0, «No security vulnerability advisories found»):
- Con `update filament/filament filament/upgrade -W`: **29 operaciones**: además de Filament arrastra 17 paquetes
  `symfony/*` de 8.1.x a **8.2.0**, quita `symfony/polyfill-uuid` y agrega `symfony/polyfill-deepclone`. Salto menor de
  Symfony recién salido que nada pide: **descartado** (decisión aprobada por el arquitecto: sin `-W`).
- Con `update 'filament/*'` **sin `-W`** (la orden del paso 3): **11 operaciones**, solo los 10 `filament/*` y
  `filament/upgrade` v5.12.0 → v5.12.1. Ningún otro paquete. `composer.json` **no cambia**.

Hallazgos que condicionan el plan:
- **`vendor/` está enlazado con `cp -al`** con `~/ai-worktrees/credenciales-graneros-deps/vendor` (`find vendor -type f
  -links +1` da miles de archivos). Composer reescribe en su sitio `vendor/composer/installed.{json,php}`,
  `autoload_*.php` y los proxies de `vendor/bin/`: sin romper los enlaces, el install/update corrompería el `vendor/`
  del otro worktree. Lo resuelve el Paso 0 (`rm -rf vendor` + install limpio).
- Estado de `vendor/` hoy (29-nov): `installed.json` ya trae `filament/filament v5.12.0` y `laravel-muni-ui v0.22.2`
  (alguien ya corrió `install` sobre BASE). No se saca conclusión de eso: se reinstala limpio y se comprueba con la
  verificación 4 de la Tarea 1.
- `composer.json:58-62`: `post-autoload-dump` corre `ComposerScripts::postAutoloadDump`, `artisan package:discover
  --ansi` y `artisan filament:upgrade`. El CI instala **con** scripts (`ci.yml:106` y `:215`), así que ejecuta esas dos
  órdenes; `filament:upgrade` = `filament:assets` + `config:clear` + `route:clear` + `view:clear`. El plan instala con
  `--no-scripts` y las reproduce con php85. `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament
  --force`) no se reproduce: el CI no corre `update` y muni-ui no cambia.
- Assets: el `Dockerfile` no corre `composer install` (solo copia el binario, `Dockerfile:76`, y hace `COPY . .`); el
  único `composer install` de la imagen está en `docker-entrypoint.sh:10-14` y solo corre si falta `/app/vendor`. Los
  assets de Filament van versionados en `public/{js,css,fonts}/filament` por convención. Patrón previo: `33d12fa
  chore(deps): republica los assets de Filament 5.12.0 en public/`.
- `CLAUDE.md:250` («### Versiones de ESTE repo (verificado en composer.lock)») y sus filas `:254-256` declaran
  versiones viejas (`v13.29.0`, `v4.4.2`, `v5.7.6`). No hay test que lo compare, pero miente: Tarea 3.
- Overrides de vistas: solo `resources/views/vendor/notifications/email.blade.php` (Laravel). `grep -rnE
  "filament\.notifications|NotificationMailbox" tests app resources` no encuentra nada.
- `tests/Feature/MuniUiAlDiaTest.php`: tres `it()` leen archivos (`:9` «exige y resuelve…», `:18` «la copia publicada…»,
  `:29` «el tema publicado trae…»); el de `:37` hace `GET /admin/login` y lo cubre el CI. Se corren los tres primeros.
- **Línea base Unit** (`/home/cesar/ai-worktrees/dev26/base-unit-credenciales-graneros.log`, 28-nov):
  `7 skipped, 99 passed`, sin fallos (no existe `base-fallos-credenciales.txt`). El Paso 0 la vuelve a medir y exige 0
  fallos.

## Paso 0: aislar `vendor/`, `.env` temporal y líneas base (no se commitea)

1. `test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/credenciales-graneros-deps1129 && test -d vendor && test ! -L vendor`
   Si falla: detenerse y reportar, sin borrar nada.
2. `rm -rf vendor` (quita solo las entradas de este directorio; los inodos siguen vivos en la otra copia) e instalar
   limpio sobre el lock de BASE:
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura cr1129-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs )`
   y luego `/home/cesar/bin/carga-segura cr1129-discover0 -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`.
3. `.env` temporal:
   `T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test ! -e .env; then cp .env.example .env && sed -i "s#^APP_KEY=.*#APP_KEY=base64:$(head -c32 /dev/urandom | base64)#" .env && touch "$T"; else echo ".env preexistente: no se toca"; fi`
   Si ya existía, anotarlo en el informe y no crear testigo.
4. Línea base Unit:
   `D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura cr1129-base -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/base-unit.log 2>&1; LC_ALL=C bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/base-unit.log > $D/base-unit.txt; grep -E "Tests:" $D/base-unit.log | tail -1`

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, ANTES del update):
1. `test -z "$(find vendor -type f -links +1 | head -1)"`
2. `git -c core.fsmonitor= merge-base --is-ancestor a22c015dc647696c4001ac86fe19ce41fc2d7979 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only a22c015dc647696c4001ac86fe19ce41fc2d7979 HEAD | grep -vxF .superpowers/minimax/deps-1129/plan.md)"`
3. Línea base válida y verde: `D=.superpowers/minimax/deps-1129; grep -qE "Tests:.*[0-9]+ passed" $D/base-unit.log && test ! -s $D/base-unit.txt`
   (si falla: detenerse y reportar).
4. Línea base PHPStan: `/home/cesar/bin/carga-segura cr1129-stan0 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   (si da rojo en BASE: detenerse y reportar).

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es de dependencias, resolución de merge o ajuste de tests a la API real del paquete; no introduce clases ni colaboraciones nuevas que diseñar.

## Tarea 1: subir Filament 5.12.1 (sin `-W`)

1. **Rojo real, antes del update:** `VER deps-1129 1 --rojo '<mismo comando de la verificación 1>'`. Tiene que salir ≠ 0.
2. No editar `composer.json`.
3. Actualizar, exactamente (sin `-W`, a propósito: ver diagnóstico):
   `( t="$(timeout 10 gh auth token --user muni-graneros)" && test -n "$t" && COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$t\"}}" /home/cesar/bin/carga-segura cr1129-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update 'filament/*' --with=bezhansalleh/filament-shield:4.2.0 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=spatie/laravel-permission:7.4.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs )`
   Debe dar las mismas 11 operaciones de la prueba en seco. Si aparece otro paquete (en especial `symfony/*`):
   **detenerse** y reportar.
4. Solo cambia `composer.lock` (más `vendor/`, no versionado).
5. Reproducir el `post-autoload-dump` del CI (parte 1):
   `/home/cesar/bin/carga-segura cr1129-discover -- /home/cesar/ai-worktrees/dev26/php85 artisan package:discover --ansi`
6. Commit: `git -c core.fsmonitor= commit -m "chore(deps): Filament 5.12.1; reemplaza #94 sin filament-shield 4.3, muni-ui 0.23 ni Symfony 8.2" --only -- composer.lock`

Verificación (`VER deps-1129 1 '<cmd>'`, en verde, tras el commit):
1. `jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | grep -Fx -e "bezhansalleh/filament-shield 4.2.0" -e "filament/actions v5.12.1" -e "filament/filament v5.12.1" -e "filament/forms v5.12.1" -e "filament/infolists v5.12.1" -e "filament/notifications v5.12.1" -e "filament/query-builder v5.12.1" -e "filament/schemas v5.12.1" -e "filament/support v5.12.1" -e "filament/tables v5.12.1" -e "filament/upgrade v5.12.1" -e "filament/widgets v5.12.1" -e "laravel/framework v13.44.1" -e "livewire/livewire v4.4.10" -e "muni-graneros/laravel-muni-ui v0.22.2" -e "spatie/laravel-permission 7.4.2" | wc -l | grep -qx 16`
2. Exactamente esos 11 paquetes cambian (ni altas, ni bajas, ni `symfony/*`):
   `export LC_ALL=C; q="(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version"; d="$(diff <(git -c core.fsmonitor= show a22c015dc647696c4001ac86fe19ce41fc2d7979:composer.lock | jq -r "$q" | sort) <(jq -r "$q" composer.lock | sort))"; e="filament/actions filament/filament filament/forms filament/infolists filament/notifications filament/query-builder filament/schemas filament/support filament/tables filament/upgrade filament/widgets"; test "$(echo "$d" | grep "^>" | cut -d" " -f2 | paste -sd" ")" = "$e" && test "$(echo "$d" | grep "^<" | cut -d" " -f2 | paste -sd" ")" = "$e"`
3. `test "$(git -c core.fsmonitor= diff --name-only a22c015dc647696c4001ac86fe19ce41fc2d7979 HEAD -- composer.json composer.lock)" = composer.lock`
4. `export LC_ALL=C; diff <(jq -r ".packages[]|.name+\" \"+.version" vendor/composer/installed.json | sort) <(jq -r "(.packages+.[\"packages-dev\"])[]|.name+\" \"+.version" composer.lock | sort)`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/credenciales-graneros-deps1129 a22c015dc647696c4001ac86fe19ce41fc2d7979 composer.lock`
6. `/home/cesar/bin/carga-segura cr1129-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
7. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
8. `test -z "$(find vendor -type f -links +1 | head -1)"`
9. `/home/cesar/bin/carga-segura cr1129-stan1 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
10. `/home/cesar/bin/carga-segura cr1129-pint1 -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --dirty --format agent && test -z "$(git -c core.fsmonitor= status --porcelain -- "*.php")"`
11. Unit sin fallos nuevos y sin caída de aprobados (orden **UNIT**, se repite en el Final):
    `export LC_ALL=C; D=.superpowers/minimax/deps-1129; /home/cesar/bin/carga-segura cr1129-unit -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --testsuite=Unit --colors=never > $D/unit.log 2>&1; bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < $D/unit.log > $D/unit.txt; grep -E "Tests:" $D/unit.log | tail -1; n="$(comm -13 $D/base-unit.txt $D/unit.txt)"; echo "$n"; test -z "$n" && grep -qE "Tests:.*[0-9]+ passed" $D/unit.log && test "$(grep -oE "[0-9]+ passed" $D/unit.log | tail -1 | cut -d" " -f1)" -ge "$(grep -oE "[0-9]+ passed" $D/base-unit.log | tail -1 | cut -d" " -f1)"`
12. `/home/cesar/bin/carga-segura cr1129-muniui -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/MuniUiAlDiaTest.php --filter="exige y resuelve|copia publicada|tema publicado trae" --colors=never`

## Tarea 2: republicar los assets de Filament 5.12.1 (lo que hace el CI)

1. `/home/cesar/bin/carga-segura cr1129-upgrade -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade`
2. Listar los cambios: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- . ':!.superpowers'`.
   - Cualquier ruta fuera de `^public/(js|css|fonts)/filament/` (modificada o nueva): detenerse y reportar, sin
     commitear ni borrar nada.
   - Lista **vacía**: 5.12.1 no cambió assets. Sin commit ni rojo: registrar solo la verificación 1 y anotarlo.
   - Cambios, todos dentro de esas rutas: **rojo real antes del commit**:
     `VER deps-1129 2 --rojo 'git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron:
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.1 en public/" --only -- "${R[@]}"`

Verificación (`VER deps-1129 2 '<cmd>'`, en verde, **tras el commit**):
1. `/home/cesar/bin/carga-segura cr1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"`
2. (solo si hubo commit) `test -z "$(git -c core.fsmonitor= diff --name-only HEAD~1 HEAD | grep -vE "^public/(js|css|fonts)/filament/")"`

## Tarea 3: tabla de versiones del CLAUDE.md

1. **Rojo antes de editar:** `VER deps-1129 3 --rojo '<mismo comando de la verificación 1>'` (BASE declara `v13.29.0`).
2. Bajo el título `CLAUDE.md:250`, reemplazar **exactamente** estas tres líneas y nada más del archivo:
   - `CLAUDE.md:254`: `` | laravel/framework | `v13.29.0` | `` → `` | laravel/framework | `v13.44.1` | ``
   - `CLAUDE.md:255`: `` | livewire/livewire | `v4.4.2` | `` → `` | livewire/livewire | `v4.4.10` | ``
   - `CLAUDE.md:256`: `` | filament/filament | `v5.7.6` | `` → `` | filament/filament | `v5.12.1` | ``
3. Commit: `git -c core.fsmonitor= commit -m "docs: CLAUDE.md declara las versiones reales del lock (Laravel 13.44.1, Livewire 4.4.10, Filament 5.12.1)" --only -- CLAUDE.md`

Verificación (`VER deps-1129 3 '<cmd>'`, en verde, tras el commit):
1. `for p in laravel/framework livewire/livewire filament/filament; do v=$(jq -r --arg p "$p" "(.packages+.[\"packages-dev\"])[]|select(.name==\$p).version" composer.lock); grep -qF "| $p | \`$v\` |" CLAUDE.md || { echo "CLAUDE.md no declara $p $v"; exit 1; }; done`
2. `test "$(git -c core.fsmonitor= diff --numstat HEAD~1 HEAD)" = "$(printf "3\t3\tCLAUDE.md")"`

## Final

Con el `.env` temporal todavía presente. Registrar con `VER deps-1129 final '<cmd>'`:
1. La orden **UNIT** (Tarea 1, verificación 11) con el nombre `cr1129-fin-unit`.
2. La verificación 12 de la Tarea 1 (MuniUiAlDiaTest filtrado) con el nombre `cr1129-fin-muniui`.
3. `/home/cesar/bin/carga-segura cr1129-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction`
4. `/home/cesar/bin/carga-segura cr1129-fin-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
5. `bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/credenciales-graneros-deps1129 a22c015dc647696c4001ac86fe19ce41fc2d7979 composer.lock`
6. `test -z "$(git -c core.fsmonitor= diff --name-only a22c015dc647696c4001ac86fe19ce41fc2d7979 HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)"`
7. `command -v red-team-fuzzer universal-pattern-detector && /home/cesar/bin/carga-segura cr1129-rtf -- red-team-fuzzer .`
8. `/home/cesar/bin/carga-segura cr1129-upd -- universal-pattern-detector --with-semgrep .`
   (7 y 8 son la invocación del CLAUDE.md global. Si alguno sale 1: reportar cada hallazgo con su ruta; si todos están
   bajo `vendor/` o en archivos que este carril no toca, anotarlo como preexistente; nunca editar `vendor/`.)

**Limpieza, después de las 8 anteriores:**
`T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"; if test -e "$T"; then rm -f .env "$T"; else echo ".env no lo creó este plan: no se toca"; fi`

## Fuera de alcance

- Push, PR, CI, y cerrar o comentar el PR #94 (lo hace el arquitecto al publicar).
- `bezhansalleh/filament-shield` 4.3.x, `muni-graneros/laravel-muni-ui` 0.23.x, `spatie/laravel-permission` 8.x:
  quedan como en el lock de BASE.
- Symfony 8.2 (lo arrastraría `-W`): carril aparte si se quiere.
- `composer.json`, npm, workflows, Dockerfile, `docker-entrypoint.sh`, código y tests de la aplicación, salvo
  `CLAUDE.md:254-256` en la Tarea 3.
- `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament`): el CI no corre `update`.
- Los `woff2` de Inter huérfanos en `public/fonts/filament/` que `index.css` no referencia (la crítica cuenta 7): no se tocan
  (`filament:upgrade` no borra archivos viejos; limpiarlos es otro cambio).
- El `it()` de login de `MuniUiAlDiaTest.php:37`, la suite Feature que pide MariaDB y el E2E: los corre el CI.
- Leer, mostrar o modificar un `.env` que no haya creado este plan; tocar el `vendor/` de otro worktree.
- `~/.claude`, el arnés de revisión y `verificar.sh`.

## Respuesta a la crítica

Correcciones comunes del arquitecto (a-k): (a) Paso 0 con `rm -rf vendor` + install limpio y `find -links +1` vacío;
(b) toda lectura del lock usa `packages` + `packages-dev`; (c) lock en `--rojo` antes del update y en verde después;
(d) `.env` con testigo en el directorio git, borrado solo si lo creó el plan, nunca leído; (e) assets: rojo antes del
commit, idempotencia tras el commit, commit solo con las rutas de `git status --porcelain`; (f) `package:discover` y
`filament:upgrade` con php85; (g) sha BASE literal, `merge-base --is-ancestor` y solo `plan.md` encima; (h)
`CLAUDE.md:250` título y `:254-256` filas con texto viejo y nuevo; (i) tabla de literales; (j) línea base Unit medida en
el Paso 0 y exigida sin fallos; (k) `pint --dirty --format agent` según `CLAUDE.md:229-230`, sin `--test`. Se mantiene
la decisión de **no usar `-W`** (aprobada por el arquitecto: evita arrastrar Symfony 8.2).

1. **La orden Unit pasa con la suite rota** — Aceptada. UNIT exige línea `Tests: … passed`, aprobados ≥ base y `comm`
   con `LC_ALL=C`; la base se valida (Paso 0 v3: verde y con `passed`).
2. **`MuniUiAlDiaTest` no solo lee archivos** — Aceptada. Confirmado (`:37` hace `GET /admin/login`). Se filtra a los
   tres `it()` de archivos; el de login queda para el CI y así lo dice «Fuera de alcance».
3. **`rm -f .env` puede borrar uno real** — Aceptada. Testigo en el directorio git (`rev-parse --git-dir`), creado solo
   si no había `.env`; la Limpieza borra solo con testigo. Se descarta `test ! -e .env`.
4. **Enlaces duros de `vendor/`** — Aceptada. Confirmado: miles de archivos con más de un enlace. `rm -rf vendor` +
   install limpio (más barato que copiar ~30 mil archivos con `cp -p` uno por uno).
5. **Premisa del Dockerfile falsa** — Aceptada. Confirmado (`Dockerfile:76` solo copia el binario;
   `docker-entrypoint.sh:10-14`). Diagnóstico reescrito.
6. **«vendor desfasado» contradice el disco** — Aceptada. Confirmado: ya trae muni-ui `v0.22.2`. Reescrito como «se
   reinstala limpio y se comprueba con la verificación 4».
7. **PHPStan y Pint sin intérprete definido** — Aceptada. Ambos con php85; PHPStan además con línea base en BASE.
8. **«11 operaciones» sin comprobación** — Aceptada. Tarea 1 v2 compara altas y bajas del diff del lock contra la lista
   exacta de 11 nombres (cualquier `symfony/*` la rompe).
9. **Menores de la Tarea 2** — Aceptada. Los woff2 huérfanos van a «Fuera de alcance». Comprobado que `ad19599` solo
   toca `.superpowers/minimax/deps-1129/plan.md`; el Final 6 lo permite de forma literal.
10. **`COMPOSER_AUTH` exportado** — Aceptada. Receta en subshell de una sola orden (no hay `export` ni `unset`
    pendiente), con `timeout`; `audit` y `validate` sin token.

> Crítica del plan (29-nov): claude (claude-opus-5-5) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
