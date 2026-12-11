# Plan: traer develop (c3fac55) a la rama del PR #143 de discapacidad-graneros

Rama `bugfix/claude-laravel-13441-20261128`, HEAD `0189ab86ab5ca896e88c27e7ef8aee94bb6882df`, worktree
`/home/cesar/ai-worktrees/discapacidad-graneros-laravel` (todas las órdenes se corren desde esa raíz).
**Solo local:** el commit de merge queda local; el arquitecto publica.

Abreviaturas usadas en las órdenes (escribirlas completas al ejecutar):
- `D` = `/home/cesar/ai-worktrees/dev26` · `P` = `.superpowers/minimax/merge-develop`
- `V` = `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-develop`
- `G` = `git -c core.fsmonitor=`
- PHP del runtime: `D/php85` (contenedor **sin red**: sirve para artisan, pest, pint y phpstan, no para composer).
- Composer: `php D/composer/composer.phar` con el `php` del equipo (8.4), que sí tiene red; por eso lleva
  `--ignore-platform-reqs`, igual que la orden que funcionó en este worktree (`.superpowers/minimax/laravel/plan.md:21`).

## Diagnóstico

Medido por el arquitecto el 29-nov, con un merge de prueba en un clon `--shared` desechable:

- `origin/develop` = `c3fac55` (comprobado con `ls-remote`). Frente a la base común `d575c11` trae 6 rutas
  (`P/rutas-frente-a-la-rama.txt`): `a39f475` (laravel-muni-ui 0.19.0 → 0.22.2 en `composer.json:24` y `composer.lock`,
  `public/vendor/muni-ui/filament.css`, `CHANGELOG.md`, tabla de `CLAUDE.md`) y `ac3739d`
  (`tests/Feature/MuniUiAlDiaTest.php`).
- La rama cambió 32 rutas frente a `d575c11` (`P/rutas-frente-a-develop.txt`). No tocó `composer.json`, `CHANGELOG.md`
  ni `public/vendor/muni-ui/`.
- `git merge --no-ff --no-commit c3fac55` sale con código 1 y un único archivo sin fusionar: `CLAUDE.md`. El conflicto
  es solo la línea 220 (la fecha del título de la tabla); el repo usa estilo `diff3`, así que aparecen los cuatro
  marcadores (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`). La fila de muni-ui (`CLAUDE.md:229`) se fusiona sola.
- Tras el merge, `composer.json` queda idéntico al de `c3fac55`, con `"muni-graneros/laravel-muni-ui": "^0.22.2"`.
- El delta del lock en `a39f475` es una sola entrada, `muni-graneros/laravel-muni-ui` en `packages`
  (v0.19.0 `436f1c1` → v0.22.2 `704b86136aa83469a89162017a084a4f10070269`), más `content-hash`
  (`754b5903fa305aab88020d46585e27e8`) y `plugin-api-version` (2.11.0 → 2.6.0, ruido de otra versión de Composer).
  `packages-dev` no cambia.
- El merge textual del lock arrastra ese `plugin-api-version: 2.6.0`. La orden de composer del paso 6, probada en
  seco con `--no-install`, movió solo ese paquete (`1 update`), dejó `plugin-api-version` en 2.11.0 y produjo un lock
  igual, clave por clave, al de `0189ab8` con la entrada de muni-ui de `c3fac55` y su `content-hash`
  (sha256 del archivo: `2547ac2545f99c6646e5040767067b1254f022ece64b5eb1d4fd99c6369b7905`). Por eso el lock se regenera.
- muni-ui 0.22.2 publica cuatro archivos en `public/vendor/muni-ui/`: `filament.css`, `filepond-video.js` y
  `nombre-accesible-select.js` (tag `muni-ui-filament`) y `logo-graneros.png` (tag `muni-ui-images`). Comparados con
  el paquete descargado, los cuatro son idénticos a los de `c3fac55`; frente a la rama solo cambia `filament.css`.
- `git merge --abort` **no** revierte `composer.lock` si ya se regeneró (lo deja modificado) ni borra archivos nuevos:
  el abandono necesita la receta de «Si algo falla».
- Sin medir por el arquitecto (la cola de `carga-segura` estaba llena): la instalación en `vendor/`, las publicaciones
  con artisan y la suite Feature. El plan las mide y trae su condición de parada.

## Patrones de diseño (Refactoring Guru)

**No.** Es una integración de ramas (merge y regeneración del lock); no hay código nuevo que diseñar.

## Tarea 1 — merge de develop con el lock regenerado

Reglas de toda la tarea: nunca `--no-verify`, nunca `set -x`, nunca `git add -A` ni `git add .`, no editar los archivos
de apoyo de `P/` (`comparar-lock.py`, `rutas-*.txt`, `tabla-esperada.txt`) ni ningún test. Lo pesado (pest, phpstan,
escáneres) va por `~/bin/carga-segura disc-merge -- <orden>`, de a uno.

### Si algo falla

Ante cualquier condición de parada de los pasos 3 a 9, en este orden y sin reintentar con otras opciones:
1. `G merge --abort`
2. `G checkout 0189ab8 -- composer.lock CLAUDE.md public/vendor/muni-ui` y `G clean -fdq -- public/vendor/muni-ui`
3. Si el paso 6 llegó a correr: la orden de `install` de ese paso, para devolver `vendor/` al lock de la rama.
4. Comprobar `G status --short` vacío y `G rev-parse HEAD` = `0189ab8…`.
5. Escribir `P/bloqueo.md` con el paso, la orden y su salida (sin credenciales), y detenerse.

### Pasos

1. **Sesión y precondiciones.** `/home/cesar/Dev/scripts/sesion estado .` y luego
   `/home/cesar/Dev/scripts/sesion tomar . "merge de develop c3fac55 en el PR #143"`. Exigir:
   - `G status --short` vacío (con no rastreados) y `G rev-parse HEAD` = `0189ab86ab5ca896e88c27e7ef8aee94bb6882df`.
   - `G ls-remote origin refs/heads/develop` devuelve `c3fac556625535f2c3be78e54cce18e04a70afbb` y
     `G cat-file -e c3fac55^{commit}` sale 0.
   - Los archivos de apoyo están intactos: `sha256sum P/comparar-lock.py P/rutas-frente-a-develop.txt P/rutas-frente-a-la-rama.txt P/tabla-esperada.txt`
     da, en ese orden, `6e2e92b1…bae6df`, `91492195…73b7e1`, `1fa896da…0c0586`, `46294c9e…49d412` (valores completos
     en la verificación 1).
   Si algo no coincide: escribir `P/bloqueo.md` y detenerse (todavía no hay nada que deshacer).

2. **Línea base de la suite Feature, antes del merge** (no hay MariaDB: los tests que la piden fallan igual antes y
   después; el criterio es no sumar fallos):
   `~/bin/carga-segura disc-merge -- bash -c "D/php85 -d memory_limit=1G vendor/bin/pest --colors=never --testsuite=Feature > P/feature-antes.log 2>&1; true"`
   y luego `bash D/normalizar-fallos.sh pest < P/feature-antes.log > P/feature-antes.txt`.
   Si `grep -E "^ *Tests:" P/feature-antes.log` no encuentra la línea de resumen, la suite no arranca sin base de datos:
   escribir `P/bloqueo.md` y detenerse.

3. **Merge.** `G merge --no-ff --no-commit c3fac55` (sale 1 por el conflicto: es lo esperado). Exigir que
   `G diff --name-only --diff-filter=U` sea exactamente `CLAUDE.md`. Otro conflicto → «Si algo falla».

4. **`composer.json`.** Exigir `G diff --quiet c3fac55 -- composer.json` y
   `grep -c "\"muni-graneros/laravel-muni-ui\": \"^0.22.2\"" composer.json` = 1. Si no → «Si algo falla».

5. **`CLAUDE.md`.** Es el archivo de la rama con una sola fila cambiada; se escribe así, sin editar a mano:
   ``G show 0189ab8:CLAUDE.md | sed 's#^| muni-graneros/laravel-muni-ui | `v0\.19\.0` |$#| muni-graneros/laravel-muni-ui | `v0.22.2` |#' > CLAUDE.md``
   Las líneas 220-229 quedan exactamente como `P/tabla-esperada.txt` (fecha `2026-11-29`; `laravel/framework`
   `v13.44.1`, `livewire/livewire` `v4.4.10`, `filament/filament` `v5.12.1`, `bezhansalleh/filament-shield` `4.2.0`,
   `muni-graneros/laravel-muni-shared` `v1.24.0`, `muni-graneros/laravel-muni-ui` `v0.22.2`). Exigir
   `diff <(sed -n 220,229p CLAUDE.md) P/tabla-esperada.txt` vacío y
   `test "$(G diff 0189ab8 -- CLAUDE.md | grep -c "^[+-][^+-]")" = 2`. Si no → «Si algo falla».

6. **`composer.lock`.** Partir del de la rama y aplicar solo el cambio de develop. Estas dos órdenes se corren
   directamente (no por `V`, para que no queden en `verificacion.txt`); el token se arma dentro de la misma orden desde
   la cuenta `muni-graneros` y nunca se exporta, se imprime ni se guarda en un archivo:

   ```bash
   git -c core.fsmonitor= checkout 0189ab8 -- composer.lock
   COMPOSER_AUTH="$(gh auth token --user muni-graneros | python3 -c 'import json,sys; print(json.dumps({"github-oauth":{"github.com":sys.stdin.read().strip()}}))')" \
     php /home/cesar/ai-worktrees/dev26/composer/composer.phar update muni-graneros/laravel-muni-ui \
     --with=muni-graneros/laravel-muni-ui:0.22.2 --no-interaction --no-scripts --no-progress --ignore-platform-reqs
   ```

   Debe salir 0 y anunciar `Lock file operations: 0 installs, 1 update, 0 removals` con
   `Upgrading muni-graneros/laravel-muni-ui (v0.19.0 => v0.22.2)`. Nada de `-W`, `--with-dependencies` ni
   `composer config`/`auth.json`. Orden de `install` (solo para «Si algo falla», con el mismo prefijo `COMPOSER_AUTH=…`):
   `php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs`.
   Si sale ≠ 0, mueve otro paquete o `gh auth token` no entrega token → «Si algo falla».

7. **Lo que `--no-scripts` omitió** (`composer.json:61-70`), con el PHP del runtime:
   `D/php85 artisan package:discover --ansi`,
   `D/php85 artisan vendor:publish --tag=laravel-assets --ansi --force`,
   `D/php85 artisan vendor:publish --tag=muni-ui-filament --ansi --force`,
   `D/php85 artisan vendor:publish --tag=muni-ui-images --ansi --force` y `D/php85 artisan filament:assets`.
   Si artisan exige `.env`: crear uno temporal desde `.env.example` con un `APP_KEY` de prueba, no commitearlo y
   borrarlo al terminar el paso. Exigir después:
   - `G diff --quiet c3fac55 -- public/vendor/muni-ui` (los cuatro archivos idénticos a develop);
   - `G status --short -- public/` muestra una sola línea, `public/vendor/muni-ui/filament.css` (sin archivos nuevos
     ni cambios en `public/js|css|fonts/filament`).
   Si no → «Si algo falla».

8. **Pint** (`CLAUDE.md:199`): `D/php85 vendor/bin/pint --dirty --format agent`. El único PHP del merge es
   `tests/Feature/MuniUiAlDiaTest.php`, que viene de develop y no se reformatea acá: exigir
   `G diff --quiet c3fac55 -- tests/Feature/MuniUiAlDiaTest.php`; si Pint lo cambió, restaurarlo con
   `G checkout c3fac55 -- tests/Feature/MuniUiAlDiaTest.php` y anotarlo en `P/reporte.md`.

9. **Índice y commit.**
   `G add -- composer.lock CLAUDE.md public/vendor/muni-ui/filament.css public/vendor/muni-ui/filepond-video.js public/vendor/muni-ui/nombre-accesible-select.js public/vendor/muni-ui/logo-graneros.png`
   Exigir `G diff --quiet` (nada sin añadir), `test -z "$(G ls-files -u)"` y `test -z "$(G status --short | grep "^??")"`.
   Commit: `G commit -m "Merge develop en bugfix/claude-laravel-13441-20261128: trae laravel-muni-ui 0.22.2 (#131)"`
   (sin atribución a IA). Si un hook de `.githooks` lo rechaza → «Si algo falla» (el pre-commit corre gitleaks y Pint
   sobre lo que está en el índice; no saltarlo).

10. **Suite Feature después del merge:**
    `~/bin/carga-segura disc-merge -- bash -c "D/php85 -d memory_limit=1G vendor/bin/pest --colors=never --testsuite=Feature > P/feature-despues.log 2>&1; true"`
    y `bash D/normalizar-fallos.sh pest < P/feature-despues.log > P/feature-despues.txt`.

11. `/home/cesar/Dev/scripts/sesion soltar .` al terminar (también si la tarea se detuvo con `bloqueo.md`).

Si una verificación de abajo falla después del commit: no enmendar ni revertir; escribir `P/bloqueo.md` con la salida
y detenerse (el arquitecto decide).

### Verificaciones

Cada una con `V 1 '<orden>'` (rutas ya expandidas; ninguna lleva comillas simples):

1. Archivos de apoyo intactos:
   `echo "6e2e92b1b9c42639b2d9837bd1b6d7fc0d4a269df5393bd4658e45de36bae6df  .superpowers/minimax/merge-develop/comparar-lock.py" | sha256sum -c - && echo "914921958a82d2c76cb8ef2b8d45fd73d89cee0afdd20d7363d1d6a28473b7e1  .superpowers/minimax/merge-develop/rutas-frente-a-develop.txt" | sha256sum -c - && echo "1fa896dac149f42a4766c86ee023e728bff59e6e0d83861be49a118b010c0586  .superpowers/minimax/merge-develop/rutas-frente-a-la-rama.txt" | sha256sum -c - && echo "46294c9e3f301dc0869e81547993d074683693f29e420e8f148015b8ff49d412  .superpowers/minimax/merge-develop/tabla-esperada.txt" | sha256sum -c -`
2. Es un merge de dos padres, `0189ab8` y `c3fac55`:
   `test "$(git -c core.fsmonitor= rev-list --parents -n1 HEAD | cut -d" " -f2-)" = "0189ab86ab5ca896e88c27e7ef8aee94bb6882df c3fac556625535f2c3be78e54cce18e04a70afbb"`
3. Alcance exacto frente a develop (lo que la rama traía, ni más ni menos):
   `diff <(git -c core.fsmonitor= diff --name-only c3fac55 HEAD | LC_ALL=C sort) .superpowers/minimax/merge-develop/rutas-frente-a-develop.txt`
4. Alcance exacto frente a la rama (lo que develop traía):
   `diff <(git -c core.fsmonitor= diff --name-only 0189ab8 HEAD | LC_ALL=C sort) .superpowers/minimax/merge-develop/rutas-frente-a-la-rama.txt`
5. Lo de develop entra sin retoques y lo commiteado es lo que hay en disco:
   `git -c core.fsmonitor= diff --quiet c3fac55 HEAD -- composer.json CHANGELOG.md tests/Feature/MuniUiAlDiaTest.php public/vendor/muni-ui && git -c core.fsmonitor= diff --quiet HEAD -- composer.lock CLAUDE.md composer.json public/vendor/muni-ui && test -z "$(git -c core.fsmonitor= status --short)"`
6. El lock es el de `0189ab8` más exactamente el delta de muni-ui (`packages` y `packages-dev`, en HEAD y en disco):
   `python3 .superpowers/minimax/merge-develop/comparar-lock.py .`
   (informativo, no bloquea: `sha256sum composer.lock` debería dar `2547ac25…369b7905`; si el script pasa y la suma
   difiere, anotarlo en `P/reporte.md`.)
7. Lock al día con `composer.json` y `vendor/` sincronizado:
   `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --dry-run --no-interaction --no-scripts --no-progress --ignore-platform-reqs 2>&1 | grep -q "Nothing to install, update or remove"`
8. Sin avisos de seguridad:
   `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c "^Package:")" = 0`
9. Tabla del `CLAUDE.md` (comprobación propia del paso 5):
   `diff <(git -c core.fsmonitor= show HEAD:CLAUDE.md | sed -n 220,229p) .superpowers/minimax/merge-develop/tabla-esperada.txt && test "$(git -c core.fsmonitor= diff 0189ab8 HEAD -- CLAUDE.md | grep -c "^[+-][^+-]")" = 2 && test "$(git -c core.fsmonitor= show HEAD:CLAUDE.md | sha256sum | cut -d" " -f1)" = c2c73772c5221be3c4474972bc024402c9a1bf195f3c573d6d2587d5f85ef20e`
10. Sin marcadores de conflicto (los cuatro) en los archivos que trae el merge, y sin espacios rotos:
    `git -c core.fsmonitor= diff --check HEAD^1 HEAD && ! git -c core.fsmonitor= grep -nE "^(<<<<<<<|\|\|\|\|\|\|\||=======|>>>>>>>)( |$)" HEAD -- CHANGELOG.md CLAUDE.md composer.json composer.lock public/vendor/muni-ui/filament.css tests/Feature/MuniUiAlDiaTest.php`
11. Assets de Filament y de muni-ui al día con lo instalado:
    `/home/cesar/ai-worktrees/dev26/php85 artisan filament:assets >/dev/null && /home/cesar/ai-worktrees/dev26/php85 artisan vendor:publish --tag=muni-ui-filament --force >/dev/null && /home/cesar/ai-worktrees/dev26/php85 artisan vendor:publish --tag=muni-ui-images --force >/dev/null && test -z "$(git -c core.fsmonitor= status --short -- public/)"`
12. Test de muni-ui y los de Seguridad del layout, en verde:
    `~/bin/carga-segura disc-merge -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/MuniUiAlDiaTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php`
13. Suite Feature completa (incluye todo `tests/Feature/Seguridad`): ningún fallo nuevo frente a la línea base del
    paso 2 y no bajan los tests en verde:
    `d=.superpowers/minimax/merge-develop; a=$(grep -E "^ *Tests:" $d/feature-antes.log | tail -1 | grep -oE "[0-9]+ passed" | cut -d" " -f1); b=$(grep -E "^ *Tests:" $d/feature-despues.log | tail -1 | grep -oE "[0-9]+ passed" | cut -d" " -f1); echo "en verde: antes=$a despues=$b"; n=$(LC_ALL=C comm -13 $d/feature-antes.txt $d/feature-despues.txt); echo "fallos nuevos: ${n:-ninguno}"; test -n "$a" && test -n "$b" && test -z "$n" && test "$b" -ge "$a"`
14. Suite Unit sin fallos nuevos frente a develop:
    `~/bin/carga-segura disc-merge -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh discapacidad-graneros /home/cesar/ai-worktrees/discapacidad-graneros-laravel`
15. PHPStan nivel 8:
    `~/bin/carga-segura disc-merge -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/phpstan analyse --memory-limit=2G`

## Final

Registrar con `V final '<orden>'`:
1. La verificación 15 (PHPStan) y la 12 (pest de muni-ui y Seguridad), con las mismas órdenes.
2. La verificación 13 (Feature sin fallos nuevos) y la 6 (`comparar-lock.py`).
3. `~/bin/carga-segura disc-merge -- red-team-fuzzer .`
4. `~/bin/carga-segura disc-merge -- universal-pattern-detector --with-semgrep .`
5. `test -z "$(git -c core.fsmonitor= status --short)" && test "$(git -c core.fsmonitor= rev-parse HEAD^1)" = 0189ab86ab5ca896e88c27e7ef8aee94bb6882df`

## Ronda 2 — verificaciones 12 y 13 contra MariaDB (el merge ya está commiteado)

**Bloqueo de la ronda 1** (`P/bloqueo.md`): las verificaciones 12 y 13 corrieron con `D/php85` (sin red, sin base de
datos y sin `APP_KEY`). La 13 dio `776 failed` y 0 passed antes y después, así que su criterio «N passed» no se podía
cumplir; la 12 dio 3 fallos (`MissingAppKeyException` en `LayoutDelPanelRenderizadoTest`, y los otros dos por la
misma falta de entorno). Las verificaciones 1–11, 14 y 15 salieron en verde. Faltan los registros de «Final».
Es un defecto del plan, no del merge: el job `test` de `.github/workflows/ci-cd.yml:61-208` corre Pest contra MariaDB
11 y Redis 7, con la base migrada, los permisos de Shield generados y la base sembrada antes de los tests (la suite usa
`DatabaseTransactions`, no `RefreshDatabase`).

**Decisión del arquitecto.** Se agrega `P/ci-php.sh`, que es del arquitecto (el constructor no lo edita). Reproduce el
job `test`:
- MariaDB 11 (base `graneros_test`, usuario `graneros`) y Redis 7, efímeros, sin puertos publicados, en la red docker
  propia `disc-merge-develop-net`;
- las variables de la plantilla de pruebas versionada que el CI copia (leídas con phpdotenv por dentro del script:
  ninguna orden nombra archivos de entorno), y encima las del bloque `env:` del job;
- `APP_KEY`, `SEED_DEMO_PASSWORD` y la contraseña de la base generadas al levantar, nunca impresas, borradas por `abajo`;
- imagen `ci-php85-conflictos:8.5.13` (PHP 8.5.13 con las extensiones del job y Composer 2.11.3), `--cpus` por
  `CI_PHP_CPUS` (defecto 4), git común montado en solo lectura, caché de composer compartida;
- subcomandos `arriba`, `preparar` (migrate → `shield:generate --all --option=permissions --panel=discapacidad` →
  `db:seed`, como `ci-cd.yml:191-205`), `abajo`, `composer <args>`, `php <args>` y cualquier otro comando.
- `CI_PHP_RAIZ=<worktree>` lo corre sobre otro worktree (la línea base).
Probado por el arquitecto el 30-nov: `arriba`, `preparar`, los tres tests de la verificación 12 y `abajo` (ver
«Prueba del arquitecto» al final de esta sección).

Abreviaturas de esta ronda (escribirlas completas al ejecutar):
- `CI` = `bash /home/cesar/ai-worktrees/discapacidad-graneros-laravel/.superpowers/minimax/merge-develop/ci-php.sh`
- `PA` = `/home/cesar/ai-worktrees/discapacidad-graneros-laravel/.superpowers/minimax/merge-develop` (ruta absoluta de `P`)
- `B` = `/home/cesar/ai-worktrees/_tmp-disc-merge-base` (worktree desechable de la línea base)
- `CS` = `/home/cesar/bin/carga-segura disc-merge --`

### Reglas de la ronda

1. **NO** se rehace el merge, no se enmienda ni se revierte `9a6ef31`, no hay commits nuevos en la rama, ni push.
2. No se edita `ci-php.sh`, ningún test, código, `composer.*` ni archivo de apoyo de `P/`.
3. Ninguna orden nombra archivos de entorno (el arnés las deniega): las variables las pone `ci-php.sh`. Nada de crear
   archivos de entorno en ningún worktree.
4. Todo lo pesado va por `CS` (pest, composer install, preparar, phpstan, escáneres), de a uno. Prohibido exportar o
   anteponer cualquier `CARGA_MAX_*` u otra variable `CARGA_*`.
5. Nada de `rm -rf` ni `mv` sobre ningún `vendor/`. Nada de `git worktree remove --force`, `git clean` en `B` ni
   `git stash`.
6. Si un paso falla: escribir `P/bloqueo.md` (paso, orden y salida, sin credenciales), hacer igual la limpieza del
   paso 8 y detenerse.

### Pasos

0. **Sesión y precondiciones.** `/home/cesar/Dev/scripts/sesion estado .` y
   `/home/cesar/Dev/scripts/sesion tomar . "ronda 2 merge-develop: verificaciones con MariaDB"`. Exigir:
   `git -c core.fsmonitor= rev-parse HEAD` = `9a6ef3126cfbb3f70675f41d86fab5d88352d3ec`,
   `test -z "$(git -c core.fsmonitor= status --short)"`, `test ! -e /home/cesar/ai-worktrees/_tmp-disc-merge-base` y
   `docker image inspect ci-php85-conflictos:8.5.13 mariadb:11 redis:7-alpine` con salida 0. Si no: `P/bloqueo.md` y
   detenerse.

1. **Evidencia de la ronda 1 archivada.** Las órdenes viejas de 12 y 13 no pueden pasar nunca (no tienen base), y la
   compuerta exige que el último resultado de cada orden sea verde; por eso la ronda 2 repite TODAS las verificaciones
   sobre un registro nuevo y guarda el de la ronda 1 tal cual:
   `cp PA/verificacion.txt PA/verificacion.ronda1.txt && cp PA/bloqueo.md PA/bloqueo.ronda1.md && : > PA/verificacion.txt`.
   Los logs de la ronda 1 (`feature-antes.*`, `feature-despues.*`) no se tocan.

2. **Línea base con base de datos (0189ab8), en un worktree desechable:**
   1. `git -c core.fsmonitor= worktree add --detach /home/cesar/ai-worktrees/_tmp-disc-merge-base 0189ab86ab5ca896e88c27e7ef8aee94bb6882df`
   2. Dependencias del lock de la rama (el mismo `composer install` del job, sin scripts para no tocar `public/` de
      `B`; el token se arma en la misma orden y no se exporta, imprime ni guarda):
      ```bash
      COMPOSER_AUTH="$(gh auth token --user muni-graneros | python3 -c 'import json,sys; print(json.dumps({"github-oauth":{"github.com":sys.stdin.read().strip()}}))')" \
        CI_PHP_RAIZ=/home/cesar/ai-worktrees/_tmp-disc-merge-base /home/cesar/bin/carga-segura disc-merge -- \
        bash /home/cesar/ai-worktrees/discapacidad-graneros-laravel/.superpowers/minimax/merge-develop/ci-php.sh \
        composer install --no-progress --prefer-dist --optimize-autoloader --no-scripts --no-interaction
      ```
   3. `CI_PHP_RAIZ=B CS CI arriba`
   4. `CI_PHP_RAIZ=B CI php artisan package:discover --ansi` (lo que `--no-scripts` omitió; liviano)
   5. `CI_PHP_RAIZ=B CS CI preparar` (debe salir 0)
   6. Suite Feature de la línea base; la primera línea del log es el commit evaluado:
      `CI_PHP_RAIZ=B CS bash -c "git -C B -c core.fsmonitor= rev-parse HEAD > PA/feature-antes-bd.log; CI php -d memory_limit=1G vendor/bin/pest --colors=never --testsuite=Feature >> PA/feature-antes-bd.log 2>&1; true"`
      y `bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < PA/feature-antes-bd.log > PA/feature-antes-bd.txt`.
   7. `CI_PHP_RAIZ=B CI abajo`
   Condición de parada: si `grep -E "^ *Tests:" PA/feature-antes-bd.log` no trae `N passed` ni `N warnings` (suma > 0), la
   línea base no sirve: `P/bloqueo.md` con la línea de resumen y los 20 primeros fallos, limpieza y detenerse.

3. **Después del merge (9a6ef31), en el worktree del carril:**
   1. `CS CI arriba`
   2. `CS CI preparar` (debe salir 0)
   3. `CS bash -c "git -c core.fsmonitor= rev-parse HEAD > PA/feature-despues-bd.log; CI php -d memory_limit=1G vendor/bin/pest --colors=never --testsuite=Feature >> PA/feature-despues-bd.log 2>&1; true"`
      y `bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < PA/feature-despues-bd.log > PA/feature-despues-bd.txt`.
   El entorno queda arriba para los pasos 4 y 5.

4. **Verificaciones, todas de nuevo** con `V 1 '<orden>'`, en orden: las 1 a 11, 14 y 15 con su orden **literal** de
   la sección «Verificaciones» de arriba, y en lugar de la 12 y la 13 estas dos:

   12'. Test de muni-ui y los de Seguridad del layout, en verde contra MariaDB:
   `/home/cesar/bin/carga-segura disc-merge -- bash /home/cesar/ai-worktrees/discapacidad-graneros-laravel/.superpowers/minimax/merge-develop/ci-php.sh php -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/MuniUiAlDiaTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php`

   13'. Suite Feature completa contra MariaDB: los logs son de los commits correctos, la línea base tiene tests en
   verde, no hay fallos nuevos y no bajan los verdes:
   `d=.superpowers/minimax/merge-develop; test "$(head -1 $d/feature-antes-bd.log)" = 0189ab86ab5ca896e88c27e7ef8aee94bb6882df && test "$(head -1 $d/feature-despues-bd.log)" = 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec && v(){ grep -E "^ *Tests:" "$1" | tail -1 | grep -oE "[0-9]+ (passed|warnings?)" | cut -d" " -f1 | paste -sd+ | bc; }; a=$(v $d/feature-antes-bd.log); b=$(v $d/feature-despues-bd.log); echo "sin fallar (passed+warnings): antes=$a despues=$b"; grep -E "^ *Tests:" $d/feature-antes-bd.log $d/feature-despues-bd.log; n=$(LC_ALL=C comm -13 $d/feature-antes-bd.txt $d/feature-despues-bd.txt); echo "fallos nuevos: ${n:-ninguno}"; test -n "$a" && test "$a" -gt 0 && test -n "$b" && test -z "$n" && test "$b" -ge "$a"`

   Si la 12' o la 13' sale en rojo: no se toca código ni tests; `P/bloqueo.md` con la salida (para la 13', la lista
   de fallos nuevos y el bloque de error de cada uno en `feature-despues-bd.log`), limpieza y detenerse. Los fallos
   que ya estaban en la línea base no se arreglan (fuera de alcance) pero se listan en `P/reporte.md`.

5. **Final**, con `V final '<orden>'`, en este orden:
   1. La verificación 15 (orden literal) y la 12'.
   2. La 13' y la 6 (orden literal).
   3. `/home/cesar/bin/carga-segura disc-merge -- red-team-fuzzer .`
   4. `/home/cesar/bin/carga-segura disc-merge -- universal-pattern-detector --with-semgrep .`
   5. `test -z "$(git -c core.fsmonitor= status --short)" && test "$(git -c core.fsmonitor= rev-parse HEAD)" = 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec && test "$(git -c core.fsmonitor= rev-parse HEAD^1)" = 0189ab86ab5ca896e88c27e7ef8aee94bb6882df`
   Salida 1 de un escáner = hallazgo alto: se anota en `P/bloqueo.md` con el hallazgo y se detiene (no se corrige en
   esta ronda: el merge no trae código propio).

6. **`P/reporte.md`**: resumen de `Tests:` antes/después, fallos de la línea base (si hay) y el resultado de los
   escáneres.

7. **Limpieza** (también tras una parada):
   1. `CI abajo` (y `CI_PHP_RAIZ=B CI abajo` si se detuvo en el paso 2). Exigir después
      `test -z "$(docker ps -aq --filter name=disc-merge-develop)"` y que `docker network inspect disc-merge-develop-net`
      salga ≠ 0.
   2. `git -c core.fsmonitor= worktree remove /home/cesar/ai-worktrees/_tmp-disc-merge-base` **sin `--force`**. Si se
      niega (archivos sin rastrear o cambios en `B`), no forzar: anotar en `P/reporte.md` la salida de
      `git -C /home/cesar/ai-worktrees/_tmp-disc-merge-base -c core.fsmonitor= status --short` y dejarlo.
   3. `/home/cesar/Dev/scripts/sesion soltar .`
   4. Si las verificaciones 1–11, 12', 13', 14, 15 y los cinco registros de «Final» salieron en 0: borrar
      `P/bloqueo.md` (el de la ronda 1 queda en `P/bloqueo.ronda1.md`).

### Prueba del arquitecto (30-nov)

Todo por `carga-segura` (la cola tardó 149 min en dar paso a `arriba`: hay que contar con esa espera):
- `CI arriba` → exit 0: `disc-merge-develop-db sano tras 7s`, `disc-merge-develop-redis sano tras 1s`; `docker ps`
  muestra `3306/tcp` y `6379/tcp` sin publicar; la lista de la plantilla quedó con 47 variables (las pisadas por el
  job, fuera).
- `CI preparar` → exit 0 (migrate, shield:generate y los seeders hasta `FinalidadesPrivacidadSeeder`, `DONE`).
- Los tres archivos de la verificación 12' → `Tests: 18 warnings (55 assertions)`, pest exit 0, **0 failed**.
  Los 18 «warnings» son esperables y no cuentan como fallo: phpdotenv avisa de que no existe el archivo de entorno
  de la raíz (`tests/TestCase.php:27` → `Reader.php:73`); el CI no los tiene porque copia la plantilla antes de probar.
  No crear ese archivo para silenciarlos (regla 3).
- `CI abajo` → exit 0; `docker ps -aq --filter name=disc-merge-develop` vacío, la red ya no existe, sin credenciales
  en `P/`, y `git status --short` vacío antes y después.

## Ronda 3: la cifra de la 13' es «passed + warnings» (decisión del arquitecto, 30-nov)

En la ronda 2 la línea base con MariaDB terminó en `9 failed, 1067 warnings` y 0 `passed`.

- **Los warnings son de entorno.** Casi todos los tests terminan como WARN, no como PASS, por el aviso de phpdotenv
  sobre el archivo de entorno raíz (`tests/TestCase.php:27`). El arnés no deja crear ese archivo. El test no falla:
  Pest lo cuenta aparte.
- **Los 9 failed también son de entorno.** Son `RedisAutenticadoTest > valida la clave contando las líneas que
  phpdotenv leería`, que lee ese archivo.

Decisión:
- La 13' compara **passed + warnings** antes y después. Sigue exigiendo cero fallos nuevos por nombre (`comm -13`)
  y que la cifra después no sea menor que la de antes.
- La condición de parada del paso 2 acepta una línea base con `passed` o `warnings` cuya suma sea mayor que 0.
- No se crea ni se nombra el archivo de entorno.

En esta ronda:
1. El arquitecto ya archivó el registro de la ronda 2 (`verificacion.ronda2.txt`) y su bloqueo (`bloqueo.ronda2.md`); no se tocan.
2. Se repite la ronda 2 completa, tal como está escrita, **salvo su paso de archivar** (`verificacion.ronda1.txt` y `bloqueo.ronda1.md` ya existen y no se sobrescriben), sobre un `verificacion.txt` nuevo: línea base, después,
   12', 13' con el criterio nuevo, Final y limpieza.
3. Si la 13' sale en rojo, `bloqueo.md` lista los fallos nuevos por nombre.

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto). Las suites que piden MariaDB las corre el CI.
- Cualquier otro paquete del lock, `-W`/`--with-dependencies`, `composer.json` a mano.
- Editar tests, código de la aplicación, `CHANGELOG.md` o los archivos de apoyo de `P/`.
- Arreglar fallos que ya estaban en la línea base (Unit o Feature).
- Editar `P/ci-php.sh` (es del arquitecto), crear archivos de entorno, construir imágenes docker nuevas.

## Respuesta a la crítica

1. **Falta el `git add`** — aceptada. Paso 9: `git add` explícito del lock, `CLAUDE.md` y los cuatro archivos de
   `public/vendor/muni-ui`, con `git diff --quiet` y `ls-files -u` vacío antes del commit; verificación 5 contra HEAD.
   Confirmado en la prueba: tras regenerar, el índice conserva el lock viejo.
2. **`composer.json` sin comprobar** — aceptada. Paso 4. Medido: el merge lo deja idéntico a `c3fac55` (`^0.22.2`).
3. **Hueco en `COMPOSER_AUTH`** — aceptada. Paso 6 trae la orden completa, armada desde
   `gh auth token --user muni-graneros` en la misma orden, sin `export`, sin `set -x` y fuera de `verificar.sh`.
4. **Opciones de composer y salida ante fallo** — aceptada. Mismas opciones que funcionaron en este worktree
   (`--no-interaction --no-scripts --no-progress --ignore-platform-reqs`, esta última porque composer corre con el PHP
   8.4 del equipo: `php85` no tiene red). Fallo → «Si algo falla», sin `-W`.
5. **Deriva del lock** — aceptada y endurecida. `P/comparar-lock.py` compara la entrada completa de cada paquete (no
   solo versión y referencia), el orden, las claves de primer nivel y el `content-hash`, en HEAD y en disco. Delta
   calculado en seco: una sola entrada. Se añade `install --dry-run` (verificación 7).
6. **`--no-scripts` omite discover y publicaciones** — aceptada. Paso 7 corre `package:discover` y las tres
   publicaciones de `post-update-cmd`; se exige `public/vendor/muni-ui` idéntico a `c3fac55` y `public/` sin archivos
   nuevos. `a39f475` solo cambió `filament.css`; los otros tres archivos de 0.22.2 son iguales a los ya versionados.
7. **Verificación de alcance no ejecutable** — aceptada. Verificaciones 2, 3 y 4, con las listas exactas en
   `P/rutas-frente-a-develop.txt` (32) y `P/rutas-frente-a-la-rama.txt` (6), probadas sobre el merge de prueba.
8. **Cobertura insuficiente** — aceptada. Suite Feature completa con línea base antes/después (13), los tres tests
   dirigidos (12), `comparar-unit.sh` (14), `audit` (8), PHPStan (15) y los dos escáneres en «Final».
9. **Paso 4 sin comprobación propia** — aceptada. Verificación 9: tabla exacta contra `P/tabla-esperada.txt`, dos
   líneas de diferencia frente a la rama y sha256 del archivo. Medido: develop no tocó nada más de `CLAUDE.md`.
10. **Chequeo de marcadores débil** — aceptada. Verificación 10: los cuatro marcadores (hay `|||||||` porque el repo
    usa `diff3`), solo en los seis archivos del merge, sobre HEAD, más `git diff --check`.
11. **Faltan salidas de error** — aceptada. Sección «Si algo falla», con la limpieza que `merge --abort` no hace
    (probada: deja el lock modificado), `--no-verify` prohibido y el conflicto único exigido en el paso 3.
12. **Marcador de sesión** — aceptada. Pasos 1 y 11.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
