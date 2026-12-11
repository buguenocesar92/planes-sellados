# Plan filament-5122: Filament 5.12.1 → 5.12.3 (coherencia con el carril de los avisos del 28-nov) — discapacidad-graneros

Worktree `/home/cesar/ai-worktrees/discapacidad-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `9a6ef3126cfbb3f70675f41d86fab5d88352d3ec`**: head del PR #143 (rama `bugfix/claude-laravel-13441-20261128`,
aprobado; sube a Filament 5.12.1 y Laravel 13.44.1; solo lo frena un E2E que se arregla en otro PR). Todos los diffs
se hacen contra ese sha literal, nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto). **El PR de esta rama se abre cuando
#143 esté en `develop`**: en ese momento el arquitecto rebasa esta rama sobre `develop` (o trae `develop`) y repite la
verificación final. El repo despliega a producción al fusionar a `main`.

## Reglas comunes (valen para todo el plan)

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` y
  `H=/home/cesar/ai-worktrees/_planes/filament-5122` (ayudantes de este carril, ya probados por el arquitecto; no se
  editan). En los comandos de este plan van **escritos con la ruta literal**, no con variables.
- Todo comando pesado (composer install/update, pest, phpstan, artisan) va por
  `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Prohibido tocar `CARGA_MAX_*` o cualquier variable de
  cupo de `carga-segura`.
- **PHP:** artisan, phpstan y los tests sin base de datos con
  `/home/cesar/ai-worktrees/_planes/filament-5122/php85-test` (PHP 8.5 del runtime municipal en docker, sin red, con
  `APP_ENV=testing` y una `APP_KEY` efímera por variable). Composer con el PHP del host:
  `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`. **Pint con el PHP del host** (`php ./vendor/bin/pint`):
  la imagen PHP 8.5 no trae `git` y `--dirty` lo necesita.
- **Suite con base de datos:** `/home/cesar/ai-worktrees/_planes/filament-5122/suite.sh <worktree> [args de pest]`
  adaptado al job `test` de `.github/workflows/ci-cd.yml:61-208` (este repo no tiene `ci.yml`). Ese job usa
  **MariaDB 11** con base `graneros_test` (`ci-cd.yml:66-72`, `:101-106`; el `phpunit.xml:29` tiene SQLite
  comentado y `:30` fija `DB_DATABASE=graneros_test`, que el entorno del contenedor pisa), Redis 7, y antes de Pest
  corre `migrate` → `shield:generate --all --option=permissions --panel=discapacidad` → `db:seed`
  (`ci-cd.yml:191-205`, los tests usan `DatabaseTransactions` y necesitan los datos sembrados) con una credencial de
  siembra efímera `SEED_DEMO_PASSWORD` (`ci-cd.yml:179-183`; `app/Support/CredencialDeSiembra.php:47` exige ≥ 12
  caracteres y solo la admite en `local`/`testing`). Por eso **toda** corrida de `suite.sh` en este plan va con este
  prefijo exacto (en adelante, «entorno de suite»):
  `env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379"`
  (`semilla-local-filament5122` es un valor de prueba inventado para la base efímera en tmpfs de `suite.sh`, no una
  credencial de ningún sistema). `suite.sh` levanta MariaDB+Redis en una red docker interna y efímera, con entorno
  por variables; no crea ni lee ningún archivo de entorno. El CI corre `php artisan test --env=testing`; `suite.sh`
  corre `./vendor/bin/pest` con el mismo entorno por variables: es equivalente para comparar BASE con final.
- **Ningún comando de este plan nombra el archivo de entorno de Laravel** (el arnés lo bloquea). Nada lo necesita:
  todo el entorno va por variables en los dos ayudantes de arriba. Si existiera uno en el worktree, no se toca.
- **Credenciales de composer** (paquetes privados de `muni-graneros`): **único camino**
  `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh <nombre> <subcomando…>` (en adelante, «receta»; `<nombre>` es el nombre de
  `carga-segura`). El ayudante obtiene la credencial de la cuenta `muni-graneros`, la entrega solo al proceso de
  composer (por `carga-segura`, de a uno) y nunca la imprime. Prohibido: escribir otro envoltorio, obtener o manipular
  el token a mano (`gh auth token`, `COMPOSER_AUTH`, `auth.json`, `composer config`, `export`, `env`/`printenv`,
  `set -x`), `composer diagnose` y meter la receta dentro de un `verificar.sh`. Si el ayudante sale 65 (sin
  credencial) o el arnés deniega el comando: `bloqueo.md` y detenerse. `audit --locked`, `validate` y `show` no
  necesitan credenciales: van con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` directo.
- Plataforma: `composer.json:101-102` fija `config.platform.php = "8.5"`; `install`/`update` usan
  `--ignore-platform-req='ext-*'` (solo extensiones del host), **nunca** `--ignore-platform-reqs`.
- Commits: `git -c core.fsmonitor= commit -m "<mensaje en español>" --only -- <rutas>` (`-m` antes de `--only --`).
  Todo `git` con `-c core.fsmonitor=`.
- Cada verificación se registra con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 <N|final> [--rojo] '<cmd>'`.
- Los logs de la suite van a `.superpowers/minimax/filament-5122/` (no se versiona nada de esa carpeta salvo lo que
  ya maneje el arnés).

Literales del campo `version` de `composer.lock` (BASE medido con `python3` sobre `packages` + `packages-dev`).
Los `--with=` de composer van **sin** `v`; las comprobaciones del lock usan el literal exacto:

| Paquete | Sección | BASE | Objetivo (literal) | `--with` |
|---|---|---|---|---|
| filament/* (10 paquetes) | packages | `v5.12.1` | `v5.12.3` | — |
| filament/upgrade | packages-dev | `v5.12.1` | `v5.12.3` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — (raíz: `--with-dependencies` no la toca) |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` |
| muni-graneros/laravel-muni-ui | packages | `v0.22.2` | `v0.22.2` | `0.22.2` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |
| muni-graneros/laravel-muni-shared | packages | `v1.24.0` | `v1.24.0` | — (no depende de filament/*: no se mueve) |
| league/csv | packages | `9.30.0` | `9.30.1` | `9.30.1` (lo arrastra Filament 5.12.3) |

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec v5.12.3 "league/csv"`
  exige: al menos un cambio en el lock frente a BASE, que todo paquete agregado, quitado o con versión distinta sea
  `filament/*` o `league/csv` (9.30.1, aceptado), y que todos los `filament/*` queden en `v5.12.3`. Si sale ≠ 0:
  `bloqueo.md` y detenerse (no se reintenta con otros `--with`). `livewire/livewire` no se nombra en el update.
- **Hook `pre-commit`.** `core.hooksPath=.githooks` (compartido con el checkout principal) corre gitleaks sobre lo
  preparado y Pint (PHP del host) sobre los `.php` preparados, y vuelve a agregar lo que Pint reformatee; en algunos
  repos también PHPStan sobre los `.php` preparados. Prohibido `--no-verify`/`-n`. Si el hook corta el commit:
  `bloqueo.md` y detenerse. Tras cada commit se vuelve a registrar, con el mismo literal, la verificación de
  numstat/sha de los archivos de esa tarea: tiene que seguir en 0 (el texto esperado ya es la forma de Pint).
- **Pint antes del commit.** La verificación de Pint pasa solo si `pint --dirty` no cambió nada en los `.php` del
  diff (compara el `sha256` del `git diff` antes y después). Si cambió algo, se registra de nuevo; si el archivo
  queda distinto de lo que fija el plan (numstat/sha), `bloqueo.md`.
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/discapacidad-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/discapacidad-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/`.
- **Humos dirigidos.** Un humo con base de datos exige primero que sus tests no fallaran en BASE
  (`/home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh`, falla cerrado) y se registra comparando contra `suite-base.log` con
  `/home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh` (sale 0 si no hay fallos nuevos por nombre). Un fallo que ya estaba en BASE no se corrige ni se
  anota como verde: queda en el informe.

## Diagnóstico

**`league/csv` 9.30.1 (decisión del coordinador, 1-dic).** Con 5.12.3, el update también sube `league/csv` 9.30.0 → 9.30.1
(parche; `filament/actions` pide `league/csv ^9.27`), y es el único cambio fuera de `filament/*` (`solo-filament.py`,
`archivo-5123b/bloqueo.md`). Se acepta por la regla «últimas versiones en todo»: el update lo fija con
`--with=league/csv:9.30.1` y `solo-filament.py` lo admite como extra (`"league/csv"`).

**Objetivo 5.12.3 (decisión del coordinador, 30-nov, orden «últimas versiones en todo»).** Filament 5.12.3 salió en
Packagist el 30-nov a las 15:48 UTC, después de la prueba en seco; la ronda anterior se detuvo porque el update resolvió
`v5.12.3` (`archivo-5123/bloqueo.md`). El objetivo del lock pasa a `v5.12.3`; el piso de `composer.json` sigue en
`^5.12.2` (piso de seguridad pedido por dev-ec, igual que dispositivos). El update lleva `--with=filament/filament:5.12.3`
para ser determinista; si aun así resuelve otra cosa: `bloqueo.md`. Delta 5.12.2 → 5.12.3
(`gh api repos/filamentphp/filament/compare/v5.12.2...v5.12.3`, coordinador):
- Solo PHP: `Select`, `MorphToSelect`/`Type`, `ModalTableSelect` y `SelectColumn` admiten claves de relación con cast a
  enum; `Livewire/ValidatePanelOrigin` valida la estructura del snapshot del panel antes del checksum; los operadores de
  `TextConstraint` tratan texto de PostgreSQL en columnas JSON; traducciones ar/pl.
- Sin cambios de JS ni CSS compilados: el arquitecto comparó el `vendor/` 5.12.3 que dejó la corrida anterior
  (control-acceso) con el 5.12.2 de `laravel-muni-ui-foco-primario`: todos los `dist/` de `filament/*` son idénticos
  (`diff -rq`), los `require` de cada `composer.json` también, y en `resources/` solo cambian traducciones ar/pl;
  el `base.blade.php` del layout conserva el sha256 `fb1f134a…`. Los `cmp` y los assets de la Tarea 2 son los mismos
  que con 5.12.2.
- `ValidatePanelOrigin` toca el checksum del snapshot: la Tarea 1 suma un humo con los tests de snapshot/MFA que
  existan en este repo (ver «Humo de snapshots»).

**Por qué.** Los 13 avisos de seguridad del 28-nov contra `filament/*` son `>=5.0.0,<5.12.1` y BASE ya está en
5.12.1: `composer audit --locked` sobre el lock de BASE da **0 avisos** de cualquier paquete (comprobado por el
arquitecto el 2026-11-30 con `audit-cero.sh`: `avisos: 0`, salida 0). Este cambio **no cierra avisos**: sube a
**5.12.2** (último parche) por coherencia con el resto del carril, y sube el piso de `composer.json` de `^5.10` a
`^5.12.2` para que nadie resuelva de nuevo una versión vulnerable.

**Prueba en seco** (2026-11-30, en este worktree, con la receta y el mismo subcomando de la Tarea 1 más
`--dry-run --no-install`, sobre el `composer.json` de BASE): `Lock file operations: 0 installs, 11 updates,
0 removals`, solo `filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets,upgrade}`
`v5.12.1 => v5.12.2`; laravel/framework, rector y mockery quedan fijos por ser raíz; livewire, filament-shield,
laravel-permission, muni-ui, muni-mfa no se mueven; `No security vulnerability advisories found`.

**Livewire.** El lock de BASE ya tiene `livewire/livewire` `v4.4.10`: no hace falta tarea para los helpers de snapshot
`memo.route` (llegaron antes de 4.4.10).

**symfony y league/csv.** El lock de BASE tiene 17 paquetes symfony en la serie 8.2, 8 en la 8.1 y `league/csv 9.30.0`,
y `composer audit --locked` no da **ningún** aviso (arriba). Por la regla del carril, el update de `symfony/*` y
`league/csv` **no se corre**. El update de la Tarea 1 usa `--with-dependencies` (no `-W`) y en seco no movió ningún
symfony; `series.py` lo comprueba. Nunca se escribe un `--with='symfony/*:…'` (composer ignora el comodín). Si al
construir `audit-cero.sh` lista avisos de symfony o league/csv, ver Tarea 1 paso 7.

**Delta de Filament 5.12.1 → 5.12.2** (diff de `vendor/filament` entre `rrhh-graneros-deps1129` 5.12.1 y
`laravel-muni-ui-foco-primario` 5.12.2, `diff -rq`, 2026-11-30). Es diminuto; el delta grande (regla `string`,
`prohibited`, `callMountedAction`, Login/MFA, RequestPasswordReset, FileUpload, etc.) ya entró en BASE con el PR #143:
- `schemas/src/Concerns/InteractsWithSchemas.php`: `fillForm()` de los tests aplica junto el arreglo de un campo de
  valor arreglo sin componentes hijos (método `@internal` nuevo `getFieldStatePathHoldingNestedStatePathForTesting`).
  Puede cambiar el resultado de un test que llena un campo de arreglo por partes.
- `forms/dist/components/select.js`, `tables/dist/components/columns/select.js` y
  `support/resources/js/utilities/select.js`: descartan opciones sin etiqueta. Hay que republicar `public/js/filament`.
- Traducciones `ko` (`email-change-verification-controller.php`, `required-mark.php` nuevo). Sin cambios de
  `composer.json` de los paquetes (mismas dependencias que 5.12.1).

**Barrido del delta en este repo** (arquitecto, 2026-11-30):
- `fillForm` con valor de arreglo: 26 llamadas en `tests/`; con arreglo solo `tests/Feature/UsuariosSinEscaladaTest.php:33`
  y `:46` (campo `roles`, `Select` múltiple por relación, sin componentes hijos: el arreglo se aplica entero, que es
  lo que el test ya pasa). Se corre en la Tarea 1 (verificación 8).
- `select.js`: no hay opciones sin etiqueta conocidas; es solo de navegador y no hay test PHP que lo toque. Lo cubre
  la verificación del arquitecto antes del PR (sección propia, abajo).
- Layout: `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php:23` fija el sha256 `fb1f134a…ef65` del
  `base.blade.php` del paquete; el arquitecto comprobó el 2026-11-30 que 5.12.1 y 5.12.2 tienen ese mismo sha
  (`vendor` de `rrhh-graneros-deps1129` y de `laravel-muni-ui-foco-primario`): el override no se toca.
- Layout copiado: `resources/views/vendor/filament-panels/components/layout/base.blade.php` (candado
  `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php:23`, sha256 `fb1f134a…ef65`). El archivo del paquete
  `vendor/filament/filament/resources/views/components/layout/base.blade.php` tiene **el mismo** sha256 en 5.12.0, 5.12.1
  y 5.12.2 (medido en los tres vendors de referencia): el candado sigue en verde sin tocar nada.
- `tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php:53` nombra 5.12.1 en el título y comprueba nombres de
  variables CSS; 5.12.2 no cambia `theme.css` ni ninguna vista: sigue en verde, no se edita.
- Assets: `public/js/filament/forms/components/select.js` y `public/js/filament/tables/components/columns/select.js`
  de BASE son los de 5.12.1 (sha256 `23215017…` y `a0923768…`, iguales al `dist` de 5.12.1); los de 5.12.2 son
  `8688dca4…` y `e062ace5…`. `filament/app.js` no cambia (`51029ede…` en ambas). Se esperan **exactamente esos dos
  archivos** en la Tarea 2.
- **Conclusión: el delta no rompe nada conocido en este repo. No hay Tarea 3.** Si la suite final muestra un fallo
  nuevo, el constructor **no** lo corrige: se detiene y lo reporta (ver Final).

Pruebas que leen `composer.lock`/`composer.json`/`CLAUDE.md` y siguen en verde porque lo que miran queda fijo, se
recalcula o se actualiza en este plan: `tests/Unit/MfaVersion1262Test.php`, `tests/Unit/DependabotPaquetePrivadoTest.php`
(`:167-197` recalcula el `content-hash` desde `composer.json`: lo deja al día el propio update),
`tests/Unit/PlataformaPhpRealTest.php`, `tests/Feature/MuniUiAlDiaTest.php`, `tests/Feature/StrixDependenciasTest.php`,
`tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php`, `tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php`
y `tests/Feature/ConfiguracionCoherenteTest.php:8-14` («CLAUDE.md declara las versiones reales del composer.lock», con
`filament/filament`). Este último **se rompe con el update** si no se toca `CLAUDE.md:226`
(`| filament/filament | \`v5.12.1\` |`): por eso la Tarea 1 edita esa línea (y solo esa).

Assets: `ci-cd.yml` no compara `public/` con el lock, pero el repo versiona 54 archivos de
`public/(js|css|fonts)/filament/` y `post-autoload-dump` (`composer.json:61-64`) corre `artisan filament:upgrade` en
cada install. Se commitean para que `public/` versionado coincida con el lock (Tarea 2).

Pint: `CLAUDE.md:199-200` manda `vendor/bin/pint --dirty --format agent` y prohíbe `--test`.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de parche de una dependencia (lock, piso en `composer.json`, dos assets publicados y
una línea de documentación); no hay código de aplicación que diseñar.

## Paso 0: vendor limpio y líneas base (no se commitea)

**Estado de partida (ronda 4):** los archivos versionados que tocó la corrida anterior se restauraron con
`git checkout -- <rutas>` y sus `bloqueo.md` y `verificacion.txt` están en `archivo-5123/` (rondas 5.12.2) y `archivo-5123b/` (5.12.3). `vendor/` quedó en 5.12.3:
no se borra; el install del Paso 0 sobre el lock de BASE lo vuelve a BASE antes de las líneas base, y el update de
la Tarea 1 lo lleva a 5.12.3.

0. **Antes de cualquier otro comando**, herramientas (PHP del host en la serie 8.4, Composer 2.11, cada escáner por
   separado, normalizador, `carga-segura`, `.superpowers/` ignorado por git e imágenes de docker):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php -r "exit(PHP_VERSION_ID >= 80400 && PHP_VERSION_ID < 80500 ? 0 : 1);" && php -v && php /home/cesar/ai-worktrees/dev26/composer/composer.phar --version | grep -E "^Composer version 2\.11\." && command -v red-team-fuzzer && command -v universal-pattern-detector && test -s /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh && test -x /home/cesar/bin/carga-segura && test -s /home/cesar/ai-worktrees/dev26/composer/composer.phar && git -c core.fsmonitor= check-ignore -q .superpowers/minimax/filament-5122/plan.md && docker image inspect seguridad-graneros-app:php2shell-8.5.12 mariadb:11 redis:7-alpine > /dev/null'`
   Si sale ≠ 0: `bloqueo.md`.
1. Worktree correcto y sin `vendor` heredado:
   `test "$PWD" = /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1` no vacío), `rm -rf /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/vendor`
   (borra solo las entradas de este directorio). Si falla la primera comprobación, detenerse y reportar.
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh di5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura di5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE (puede tener fallos previos; se guarda, no se exige verde):
   `/home/cesar/bin/carga-segura di5122-suite0 -- env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec HEAD | grep -vE "^\.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó —por ejemplo, falló una orden previa—: detenerse y
   reportar con la cola del log).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura di5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura di5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
5. Barrido de la regla `string` como evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/discapacidad-graneros-filament5122)"'`
   (heurística: confirma lo revisado a mano en el Diagnóstico; si lista algo: `bloqueo.md`).

## Tarea 1: Filament a 5.12.3 con piso `^5.12.2`, sin saltos mayores

1. **Rojo real, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'`
   Tiene que listar los `filament/*` fuera de `v5.12.3`. `audit-cero.sh` **no** se registra en rojo en este repo:
   BASE ya está en 5.12.1 y no tiene avisos (sale 0). El literal se registra después en verde.
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 | grep -E "^filament/\* fuera de v5\.12\.3: filament/"'`
2. Piso en `composer.json:15`, exactamente esa línea (`        "filament/filament": "^5.10",` → `        "filament/filament": "^5.12.2",`):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.0` en `require-dev`, `composer.json:33`, queda igual;
   su lock sube a 5.12.3 con el `--with` de la receta).
3. Update acotado (receta, literal completo):
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh di5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=filament/upgrade:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz (laravel/framework, guzzle, etc.).
4. Instalar lo resuelto :
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh di5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura di5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
5. `CLAUDE.md:226`, exactamente esa línea: `` | filament/filament | `v5.12.1` | `` → `` | filament/filament | `v5.12.3` | ``
   `sed -i 's#^| filament/filament | `v5\.12\.1` |$#| filament/filament | `v5.12.3` |#' CLAUDE.md`
   y la cabecera `CLAUDE.md:220`, exactamente esa línea (`### Versiones de ESTE repo (verificado en composer.lock el 2026-11-29)`
   → `… el 2026-11-30)`): `sed -i 's|^\(### Versiones de ESTE repo (verificado en composer.lock el \)2026-11-29)$|\12026-11-30)|' CLAUDE.md`
   El resto de la tabla no se toca (sus filas siguen siendo las del lock: las fija `lock.py` en la verificación 1).
6. Resultado esperado: el lock cambia solo en los 11 `filament/*` y `league/csv` y en el `content-hash`; ningún paquete fijado
   cambia; ningún salto mayor; ningún symfony cambia de serie.
7. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado en este repo).
   - Si lista avisos en `symfony/*` o `league/csv`: detenerse y reportar con la salida (el arquitecto decide las
     restricciones `--with` por serie; en BASE no había ninguno y este plan no las inventa).
   - Si lista avisos en `filament/*` o en otros paquetes: detenerse y reportar.

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 filament/upgrade=v5.12.3 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.22.2 muni-graneros/laravel-muni-mfa=v1.26.2 muni-graneros/laravel-muni-shared=v1.24.0 league/csv=9.30.1'`
1b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` (mismo literal que el rojo)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec v5.12.3 "league/csv"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- CLAUDE.md)" = "$(printf "2\t2\tCLAUDE.md")" && grep -qxF "### Versiones de ESTE repo (verificado en composer.lock el 2026-11-30)" CLAUDE.md && grep -qF "| filament/filament | \`v5.12.3\` |" CLAUDE.md'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. Tests unitarios que leen el lock (sin base de datos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura di5122-pins -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/MfaVersion1262Test.php tests/Unit/DependabotPaquetePrivadoTest.php tests/Unit/PlataformaPhpRealTest.php'`
8. Documentación, lock, layout y `fillForm` con arreglo (con base de datos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/ConfiguracionCoherenteTest.php tests/Feature/MuniUiAlDiaTest.php tests/Feature/StrixDependenciasTest.php tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php tests/Feature/UsuariosSinEscaladaTest.php && /home/cesar/bin/carga-segura di5122-docs -- env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 --colors=never tests/Feature/ConfiguracionCoherenteTest.php tests/Feature/MuniUiAlDiaTest.php tests/Feature/StrixDependenciasTest.php tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php tests/Feature/Seguridad/OverrideDeLayoutDeFilamentTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php tests/Feature/UsuariosSinEscaladaTest.php'`
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura di5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
10. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'a="$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" && php ./vendor/bin/pint --dirty --format agent && test "$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" = "$a"'`

Humo de snapshots (5.12.3 cambia `ValidatePanelOrigin`), con el mismo entorno de suite que la base: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/MfaDelPaqueteTest.php && /home/cesar/bin/carga-segura di5122-snapshot -- env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 --colors=never tests/Feature/MfaDelPaqueteTest.php > /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings?)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`
Fallo nuevo o test ya rojo en BASE: `bloqueo.md`.

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 por coherencia con los avisos del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos)" --only -- composer.json composer.lock CLAUDE.md`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 4: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 5: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- CLAUDE.md)" = "$(printf "2\t2\tCLAUDE.md")" && grep -qxF "### Versiones de ESTE repo (verificado en composer.lock el 2026-11-30)" CLAUDE.md && grep -qF "| filament/filament | \`v5.12.3\` |" CLAUDE.md'`
- verificación 6: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.3 (commit propio)

1a. `vendor/` en 5.12.3 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.3\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
1b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
1. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura di5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
2. Listar: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear.
   - Se esperan exactamente `public/js/filament/forms/components/select.js` y
     `public/js/filament/tables/components/columns/select.js` (Diagnóstico). Si aparecen otras rutas **dentro** de
     `public/(js|css|fonts)/filament/`, se commitean igual (son del lock instalado) y se listan en el informe.
   - Si la lista está vacía: `bloqueo.md` y detenerse (5.12.1 y 5.12.2 cambian JS compilado: una
     lista vacía dice que `vendor/` o el comando no son los esperados). No se registra ningún rojo.
   - Si hay cambios dentro de esas rutas, **rojo real antes del commit**:
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron (las nuevas necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && test -z "$(printf "%s\n" "${R[@]}" | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.3 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'test -z "$(git -c core.fsmonitor= show --name-only --format= HEAD | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= show -s --format=%s HEAD | grep -qF "assets de Filament 5.12.3" && cmp public/js/filament/forms/components/select.js vendor/filament/forms/dist/components/select.js && cmp public/js/filament/tables/components/columns/select.js vendor/filament/tables/dist/components/columns/select.js'`
2. Idempotencia sobre HEAD: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura di5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`


Verificaciones de la ronda 2 (tras el commit):
- Verde del rojo de `public/` (lista los cambios, que tienen que ser ninguno), mismo literal: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
- Alcance del diff completo frente a BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
- Qué prueba que se republicó: el rojo del paso de listado (había diferencias tras `filament:upgrade`), la
  verificación de `vendor/` en 5.12.2 y la idempotencia sobre HEAD (un segundo `filament:upgrade` no cambia nada):
  juntas dicen que `public/(js|css|fonts)/filament/` es exactamente lo que publica Filament 5.12.2.
- Humo de assets (solo detecta regresión del layout y de los assets de `/vendor/` que pide el panel; **no** prueba la
  republicación, que la prueban el `cmp` y la idempotencia): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php && /home/cesar/bin/carga-segura di5122-assetsR2 -- env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php tests/Feature/Seguridad/LayoutDelPanelRenderizadoTest.php > /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/assets-r2.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/assets-r2.log'`

## Sin Tarea 3 (el delta no rompe nada en este repo)

No hay Tarea 3. Evidencia (Diagnóstico): el delta 5.12.1 → 5.12.2 son `fillForm` de test (los únicos usos con
arreglo, `UsuariosSinEscaladaTest.php:33,46`, se corren en la verificación 8 de la Tarea 1), `select.js` (Tarea 2) y
traducciones `ko`; el layout copiado tiene el mismo sha256 en 5.12.1 y 5.12.2. Regla: si la suite final muestra un
fallo nuevo frente a BASE, el constructor no corrige nada, escribe `bloqueo.md` y se detiene (ver Final).

## Final

Registrar con `final`, en este orden:
1. Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura di5122-suitef -- env SUITE_DB=graneros_test SUITE_PRE="migrate --force;shield:generate --all --option=permissions --panel=discapacidad --no-interaction;db:seed --force" SUITE_ENV="SEED_DEMO_PASSWORD=semilla-local-filament5122 REDIS_PORT=6379" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/discapacidad-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos, y detenerse (el arquitecto
   agrega la Tarea 3 con su test en rojo).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura di5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec v5.12.3 "league/csv"'`
5. Alcance, árbol limpio y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec .'`

Informe en `.superpowers/minimax/filament-5122/reporte.md`: commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación.

## Verificación del arquitecto antes del PR (no la hace el constructor)

El único cambio que llega al navegador en producción son los `select.js` de 5.12.2, y el repo publica
`vendor/muni-ui/nombre-accesible-select.js` (`tests/Feature/MuniUiAlDiaTest.php:36`), que opera sobre el select de
Filament. Antes de abrir el PR, el arquitecto abre en el navegador (Playwright, reduced-motion, cerrando al terminar)
un formulario con `Select` simple, el `Select` múltiple de roles de `EditUser` y una columna select de tabla, y comprueba
que abren, filtran, seleccionan y conservan el nombre accesible; y corre los spec de `e2e/` que tocan selects. El
`reporte.md` del constructor lo lista como **pendiente del arquitecto**.

## Respuesta a la crítica (ronda 2)

- 1 (update y solo los 11): `livewire/livewire` fuera del update; `solo-filament.py` en la verificación 2 y en
  Final 4. Se conserva `--with-dependencies` con esa guarda (otro paquete movido = `bloqueo.md`, sin reintentar).
- 2 (`sin-mayores.sh` en vacío): reemplazado por `solo-filament.py`, que exige al menos un cambio.
- 3 (regla de parada): «Parada general» en las reglas de la ronda 2, para todo el plan. El sha del layout en 5.12.2
  se comprobó: no cambia.
- 4 (criterio de aceptación del `select.js`): sección «Verificación del arquitecto antes del PR»; además el `cmp` de
  contenido de la Tarea 2 asegura que se publicó el `select.js` de 5.12.2.
- 5 (guarda del commit): el comando rechaza rutas fuera de `public/(js|css|fonts)/filament/` antes del `git add`.
- 6 (escáneres): regla exacta en las reglas de la ronda 2; los dos binarios están en `/usr/local/bin` y el Paso 0
  lo comprueba.
- 7 (log relativo): todos los logs con ruta absoluta.
- 8 (test de assets): la Tarea 2 corre `AssetsDelPanelPublicadosTest` y `LayoutDelPanelRenderizadoTest` (solo detectan
  regresión del layout y de los assets de `/vendor/`; la republicación la prueban el `cmp` y la idempotencia), comparados
  con `suite-base.log`.
- 9 (fecha de `CLAUDE.md:220`): se actualiza; el numstat pasa a `2\t2`.

## Respuesta a la crítica (ronda 3)

- Escáneres: **se rebate** que bloqueen seguro. El arquitecto los corrió con `--base` sobre la republicación real de
  30 assets de Filament de dispositivos (`b730012`): `red-team-fuzzer` exit 0 y 0 hallazgos;
  `universal-pattern-detector --with-semgrep` exit 0 y 0 ALTO (`/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt`
  y `…-upd.txt`). La regla se mantiene: salida ≠ 0 = `bloqueo.md`.
- Herramientas: paso 0 del Paso 0, antes de cualquier uso; serie de PHP con `PHP_VERSION_ID`, cada escáner con su
  `command -v`, normalizador, `carga-segura`, `.superpowers/` ignorado e imágenes de docker. Sin `$PWD` dentro de
  `verificar.sh` (es tautológico: `verificar.sh` hace `cd` a la raíz); el `$PWD` va en el primer comando suelto.
- Deriva de assets: se decide en el Paso 0 (`test ! -s assets-base.txt` con `public/` limpio antes); no se restaura
  ni se borra nada. El mapeo de los `cmp` se prueba ahí con el `vendor/` de BASE.
- Rojos con causa: `cmp` sin `-s` tras un `test -f` de los seis archivos; causa de `filament-todos.py` registrada en
  verde; `vendor/` en 5.12.2 leído de `installed.json` (no del formato de `composer show`).
- Ayudantes endurecidos (solo su forma de fallar): `audit-cero.sh` sale 2 sin JSON, sin `advisories` o con código de
  composer distinto de 0/1; `comparar.sh` sale 2 si falta o falla el normalizador, o si `Tests:` dice que hubo
  fallos y el normalizador no lista ninguno; `alcance.sh` cuenta también los archivos nuevos sin seguimiento (árbol
  limpio de verdad); nuevo `sin-fallos-en-base.sh` para que un humo no pase con su test ya roto en BASE.
- Re-registro tras el commit: lista cerrada de literales escrita bajo el commit.
- Receta: literales completos de `composer-privado.sh` en cada paso; un comando fuera de `verificar.sh` que salga
  ≠ 0 es `bloqueo.md`.
- Piso con test permanente: **no en este carril** (decisión del coordinador): solo se acepta cuando ya existe un test
  que fija el literal y basta actualizarlo; aquí `ConfiguracionCoherenteTest` mira la tabla de `CLAUDE.md` contra el lock, no el piso; no se crea un test nuevo.
- 1 (humo de assets sin el entorno de suite): ahora lleva el prefijo exacto del «entorno de suite», igual que
  `suite-base.log`, y la guarda de BASE.
- 2 (el humo no prueba la republicación): dicho en el paso y en la respuesta 8 de la ronda 2.
- 3 (rojos mudos): `test -f` de los seis archivos y `cmp` sin `-s`; el rojo de `public/` imprime antes la lista de
  cambios y tiene su verde del mismo literal tras el commit.
- 4 (`command -v` de los dos): cada escáner por separado.
- 5 (`$PWD` tautológico): quitado de `verificar.sh`; el `$PWD` va en el primer comando suelto del Paso 0 y la regla
  «Directorio» vale para todos los comandos sueltos (`sed`, receta, `php85-test`): el directorio no se cambia nunca.
- 6 («Fuera de alcance» contra la cabecera de `CLAUDE.md:220`): reescrito.
- 7 (re-registro): lista cerrada (4, 5 y 6).
- 8 (verificación 8 sin línea base): guarda `sin-fallos-en-base.sh` con los siete archivos, sobre `suite-base.log`
  (misma suite y mismo entorno de BASE).
- 9 (`CHANGELOG.md`): en «Fuera de alcance» con el motivo (rama apilada sobre #143).

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto, después de que #143 esté en `develop`). El PR #143 y su rama
  `bugfix/claude-laravel-13441-20261128` no se tocan; tampoco el arreglo del E2E que lo frena (va en otro PR).
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.22.2,
  `laravel-muni-mfa` ≠ 1.26.2, `laravel-muni-shared` ≠ 1.24.0, subir laravel/framework o livewire.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 7). Excepción: `league/csv` 9.30.1, que arrastra Filament 5.12.3 (decisión del coordinador).
- Cualquier línea de `CLAUDE.md` distinta de `:220` y `:226`; el título de `LayoutDelPanelRenderizadoTest.php`.
- `CHANGELOG.md` (su sección «Sin publicar» existe, `CHANGELOG.md:5`): esta rama va apilada sobre #143, todavía abierto,
  y la entrada de la pila completa (5.12.1 de #143 más este 5.12.2) la escribe el arquitecto al fusionar, para no
  chocar con #143.
- Código de la aplicación, tests, workflows, `Dockerfile`, `vite`/`npm`, salvo lo que diga una tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- Crear, leer o editar el archivo de entorno de Laravel o su plantilla; tocar `~/.claude`, el arnés de revisión,
  `verificar.sh`, los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

> Ronda 2 (1-dic): en los subconjuntos de humo la cláusula exige `passed` **o** `warnings`. Sin `.env` (el carril no lo crea, `suite.sh` pasa el entorno con `-e`), phpdotenv deja un warning y pest cuenta los tests de `Feature` como «warnings», no «passed» (medido en `suite-base.log`). Siguen exigidos: sin fallos nuevos frente a BASE y ningún `failed|skipped|incomplete|risky`.

> Ronda 4 (1-dic, arquitecto): `filament/upgrade` (require-dev `^5.0`, sin `--with`) resolvió **v5.12.4**, publicada
> después de escribir el plan, y la corrida anterior se detuvo bien en `bloqueo.md` (archivado como
> `bloqueo-ronda3-upgrade-5124.md`). Defecto del plan: la receta del update ahora fija `--with=filament/upgrade:5.12.3`
> (restricción temporal de esa corrida; `composer.json` sigue con `^5.0`), así que salen 12 operaciones: los 11
> `filament/*` a v5.12.3 y `league/csv` a 9.30.1. Además, la cláusula de los humos acepta `warning` en singular
> (`warnings?`): con un solo test Pest escribe `1 warning`. **Estado de partida:** el arquitecto restauró
> `composer.json` y `composer.lock` a BASE con `git checkout`; `vendor/` quedó con lo resuelto antes (el update y el
> install de la Tarea 1 lo dejan en lo correcto). El Paso 0 y los rojos de la Tarea 1 ya están registrados en
> `verificacion.txt`: **no se repiten**; se sigue desde el paso 2 de la Tarea 1 (el `sed` del piso).

PLAN_LISTO
