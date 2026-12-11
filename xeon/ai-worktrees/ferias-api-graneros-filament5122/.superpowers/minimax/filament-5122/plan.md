# Plan filament-5122: Filament 5.12.1 → 5.12.3 y piso `^5.12.2` por los avisos de seguridad del 28-nov — ferias-api-graneros

> **Ronda 4 (1-dic): antes de nada, leer la nota «Ronda 4» al final del plan; manda sobre todo lo demás.**

Worktree `/home/cesar/ai-worktrees/ferias-api-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `59f2ef131dfd742090c6318cf239f881414dbdd1`** (`origin/develop` al 2026-11-30). Todos los diffs se hacen contra
ese sha literal, nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto). Ojo: en este repo el remoto SSH se
llama `graneros` (`git@github-graneros:muni-graneros/ferias-api-graneros.git`), no `origin`; el constructor no usa
ningún remoto.

## Reglas comunes (valen para todo el plan)

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` y
  `H=/home/cesar/ai-worktrees/_planes/filament-5122` (ayudantes de este carril, ya probados por el arquitecto; no se
  editan). En los comandos de este plan van **escritos con la ruta literal**, no con variables.
- Todo comando pesado (composer install/update, pest, phpstan, artisan) va por
  `/home/cesar/bin/carga-segura <nombre> -- <cmd>`, de a uno. Prohibido tocar `CARGA_MAX_*` o cualquier variable de
  cupo de `carga-segura`.
- **PHP:** artisan y phpstan con
  `/home/cesar/ai-worktrees/_planes/filament-5122/php85-test` (PHP 8.5 del runtime municipal en docker, sin red, con
  `APP_ENV=testing` y una `APP_KEY` efímera por variable). Composer con el PHP del host:
  `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`. **Pint con el PHP del host** (`php ./vendor/bin/pint`):
  la imagen PHP 8.5 no trae `git`.
- **Suite con base de datos:** `/home/cesar/ai-worktrees/_planes/filament-5122/suite.sh <worktree> [args de pest]`
  reproduce el job `tests` («Pint + Pest») de `.github/workflows/ci.yml:44-164` (MariaDB 11 con base `sistema_test`,
  Redis 7, `artisan migrate --force` (`ci.yml:161`) y `php -d memory_limit=1G ./vendor/bin/pest` (`ci.yml:164`)) en
  una red docker interna y efímera, con entorno por variables. Se usa con sus valores por omisión: este repo no
  necesita `SUITE_DB`, `SUITE_PRE` ni `SUITE_ENV`. El segundo pest del CI (`ci.yml:224`,
  `--filter=FirestoreRest`) solo corre si la variable de repositorio `FIRESTORE_EMULATOR_CI=si` levanta el emulador;
  sin emulador esas pruebas se saltan y ya entran en la suite normal: no se reproduce aparte.
- **Ningún comando de este plan nombra el archivo de entorno de Laravel** (el arnés lo bloquea). Nada lo necesita:
  todo el entorno va por variables en los dos ayudantes de arriba (el `cp` de ejemplo de `ci.yml:148` no se
  reproduce; BASE y final se miden con el mismo arnés, así que no altera la comparación). Si existiera uno en el
  worktree, no se toca.
- **Credenciales de composer** (paquetes privados de `muni-graneros`): **único camino**
  `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh <nombre> <subcomando…>` (en adelante, «receta»; `<nombre>` es el nombre de
  `carga-segura`). El ayudante obtiene la credencial de la cuenta `muni-graneros`, la entrega solo al proceso de
  composer (por `carga-segura`, de a uno) y nunca la imprime. Prohibido: escribir otro envoltorio, obtener o manipular
  el token a mano (`gh auth token`, `COMPOSER_AUTH`, `auth.json`, `composer config`, `export`, `env`/`printenv`,
  `set -x`), `composer diagnose` y meter la receta dentro de un `verificar.sh`. Si el ayudante sale 65 (sin
  credencial) o el arnés deniega el comando: `bloqueo.md` y detenerse. `audit --locked`, `validate` y `show` no
  necesitan credenciales: van con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` directo.
- Plataforma: `composer.json` fija `config.platform.php = "8.5.12"` (y `require.php ^8.5`); `install`/`update` usan
  `--ignore-platform-req='ext-*'` (solo extensiones del host), **nunca** `--ignore-platform-reqs`.
- Commits: `git -c core.fsmonitor= commit -m "<mensaje en español>" --only -- <rutas>` (`-m` antes de `--only --`).
  Todo `git` con `-c core.fsmonitor=`. Sin atribución a IA. El repo tiene `core.hooksPath=.githooks` (su `pre-commit`
  corre Pint y PHPStan sobre los PHP preparados): si un hook rechaza el commit, **no** usar `--no-verify`; detenerse y
  reportar con la salida.
- Los logs van a `.superpowers/minimax/filament-5122/` (ignorado por `.gitignore:60`; nunca `git add` ahí).
- Marcador de `sesion` ajeno (carril `queue-prefork`, rama `feature/queue-prefork`, en el checkout principal
  `/home/cesar/Dev/muni/ferias-api-graneros`): el directorio git es común, así que `sesion estado` lo muestra también
  aquí. No se suelta ni se toca; este worktree tiene su propio índice y rama, y nada de este plan cambia de rama,
  hace reset ni toca el checkout principal.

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
| muni-graneros/laravel-muni-ui | packages | `v0.19.0` | `v0.19.0` | `0.19.0` |
| muni-graneros/laravel-muni-shared | packages | `v1.24.0` | `v1.24.0` | — (no es dependencia de filament) |
| symfony/mime | packages | (8.x ≥ 8.1.10) | sin cambio | — (lo vigila `LockSinMimeVulnerableTest`) |

Este repo no usa `laravel-muni-mfa`.

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 59f2ef131dfd742090c6318cf239f881414dbdd1 v5.12.3 "league/csv"`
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
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 59f2ef131dfd742090c6318cf239f881414dbdd1`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/ferias-api-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/ferias-api-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/`.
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

**Por qué.** Desde el 28-nov hay 13 avisos de seguridad contra `filament/*` `>=5.0.0,<5.12.1`: bypass de
autorización de acciones montadas (actions/schemas/tables), atributos pivot ocultos expuestos en el estado del UI,
XSS y adjuntos privados del RichEditor, enumeración de correos con entrada malformada en el login y verificación de
correo en cola, inyección de fórmulas en exportaciones, agotamiento por payload de notificaciones e inyección de CSS
por paleta de colores. **Este repo ya está en 5.12.1 en BASE**, así que `composer audit --locked` ya no marca nada
(`audit-cero.sh` sobre BASE el 2026-11-30: `avisos: 0`, ni filament, ni symfony, ni league/csv, ni otros). Se sube a
**5.12.2** por coherencia con el resto de repos municipales y, sobre todo, para **fijar el piso**: `composer.json:19`
sigue en `"filament/filament": "^5.10"`, que admite resolver de nuevo una versión vulnerable; pasa a `^5.12.2`.

**Prueba en seco** (arquitecto, 2026-11-30, el `update` de la Tarea 1 con `--dry-run --no-install`, emulando el piso
nuevo con `--with='filament/filament:^5.12.2'` porque en seco no se edita `composer.json`): rc=0,
`Lock file operations: 0 installs, 11 updates, 0 removals`, solo `filament/{actions,filament,forms,infolists,
notifications,query-builder,schemas,support,tables,upgrade,widgets}` `v5.12.1 => v5.12.2`; laravel/framework y
mockery quedan fijos por ser raíz; ningún symfony, livewire, shield, permission ni muni-ui se mueve;
`No security vulnerability advisories found`.

**symfony y league/csv.** El lock de BASE tiene 17 paquetes symfony en la serie 8.2, 4 en la 8.1 y
`league/csv 9.30.0`; `composer audit --locked` no da ningún aviso. Por la regla del carril, su update **no se corre**.
Si al construir `audit-cero.sh` lista avisos, ver Tarea 1 paso 9 (el arquitecto decide; nunca `--with='symfony/*:…'`,
composer ignora el comodín).

**Delta de Filament que llega a este repo:**
- 5.12.0 → 5.12.1 (regla `string` en `TextInput`/`Textarea`/etc., `prohibited` en `Select` múltiple con enum,
  re-verificación de acciones montadas en `callMountedAction()`, `Login` ligado al hash de la contraseña,
  `RequestPasswordReset` con `Timebox`, `FilesystemPathResolver`, middleware `AuthenticateDownload`, etc.): **ya
  absorbido** en BASE (lock en `v5.12.1`, CI de develop en verde).
- 5.12.1 → 5.12.2 (diminuto): `fillForm()` de los tests aplica junto el arreglo de un campo con valor de arreglo sin
  componentes hijos (`schemas/src/Concerns/InteractsWithSchemas.php`, método `@internal`; `updating*` corre una vez
  por campo en vez de una por ítem); `select.js` (`forms/dist/components/select.js` y
  `tables/dist/components/columns/select.js`) descarta opciones sin etiqueta; traducción ko. Requiere republicar los
  assets (Tarea 2).

**Barrido del delta 5.12.2 en este repo** (arquitecto, 2026-11-30):
- `fillForm` con arreglos: `tests/Feature/EscaladaDeRolesTest.php:71,86,117,136,149,184` y
  `tests/Feature/UserCorreoMinusculasTest.php:60,81,99` con `'roles' => [id]`
  sobre `Select::make('roles')->relationship('roles', 'name')` (`app/Filament/Resources/UserResource.php:115-116`), un
  `Select` múltiple sin componentes hijos ni `afterStateUpdated`/`live()`. Con 5.12.2 el estado final es el mismo
  (se parte del arreglo actual y se fijan los mismos índices); solo cambia cuántas veces corre `updating*`, y en `app/`
  no hay hooks `updatingData*`/`updatedData*` (los únicos `updated*` son `Recordatorios.php:89`
  `updatedEnviarRecordatorio` y `EstadisticasDeFeria.php:119` `updatedFeriaId`, propiedades Livewire que ningún test
  llena con `fillForm`). El resto de `fillForm` son campos escalares (email, password, remember).
- `select.js`: cambio de presentación en el navegador; no lo cubre Pest.
- Livewire: `v4.4.10` en BASE. Los ayudantes de snapshot con `memo.route` ya están (commit `5493536`, ancestro de
  BASE; `tests/Feature/MfaProtegeAccionesTest.php:155`). No hace falta tarea de Livewire.
- **Conclusión: no hay tarea de código de aplicación.** Si la suite final muestra un fallo nuevo, el constructor **no** lo corrige: se
  detiene y lo reporta (ver Final).

**Pruebas que leen `composer.json`/`composer.lock`/assets** (todas en `tests/Feature/`, sin base de datos pero se
corren con `suite.sh` igual que en el CI):
- `PisoDeFilamentTest.php`: hoy exige ≥ 5.10.0 en `require`/`require-dev` y en todo `filament/*` del lock. Se
  actualiza (Tarea 1) para exigir el piso nuevo: `filament/filament` en `require` ≥ **5.12.2** y todo `filament/*` del
  lock ≥ **5.12.2**; `filament/upgrade` (`require-dev`, herramienta que no llega a producción) conserva su piso
  5.10.0 (no se toca su restricción). Es el **rojo natural** de la Tarea 1: con BASE falla por las dos razones
  (`filament/filament en require admite 5.10.0` y `filament/actions v5.12.1 está bajo 5.12.2`).
- `AssetsDeFilamentAlineadosTest.php`: compara el sha256 de cada asset registrado en `vendor/` con su copia en
  `public/`. Se pone **rojo** tras el update (select.js de 5.12.2) y vuelve a verde con la Tarea 2: es su rojo real.
- `AssetsDeFilamentEnLaImagenTest.php`, `PoliticaDeAuditoriaDeDependenciasTest.php`,
  `VersionDelPaqueteCompartidoTest.php`, `Ferias/LockSinMimeVulnerableTest.php`: miran Dockerfile, ci.yml,
  `policy.advisories.block`, la versión de muni-shared y `symfony/mime`; nada de eso cambia: siguen en verde.
- `CLAUDE.md` de este repo no tiene tabla de versiones de Filament: no se toca.

**Assets.** El repo versiona 47 archivos de `public/(js|css|fonts)/filament/`; `post-autoload-dump`
(`composer.json`) corre `artisan filament:upgrade`, y `ci.yml:133-144` falla si tras `composer install` hay cambios
en esas rutas. Se commitean en la Tarea 2. `post-update-cmd` (`vendor:publish --tag=laravel-assets|muni-ui-filament
--force`) no se reproduce: el CI no corre `update` y muni-ui queda fijo.

**Despliegue.** Este repo **despliega a producción al fusionar a `main`** (`desplegar.yml`, `/srv/app-ferias/app`).
Este carril llega solo a `develop`; el arquitecto revisa los prerrequisitos del runbook antes de cualquier release.

Pint: el CI corre `./vendor/bin/pint --test` (`ci.yml:152`) sobre todo el repo. El único PHP que cambia es
`tests/Feature/PisoDeFilamentTest.php`, cuyo contenido esperado ya pasó `pint --test` (preset laravel) en manos del
arquitecto.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de dependencias por avisos de seguridad (lock, piso en `composer.json`, assets
publicados y el umbral de un test que ya existe); no hay código de aplicación que diseñar.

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
   `test "$PWD" = /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si falla, detenerse y reportar. Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1`
   no vacío), `rm -rf /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/vendor` (borra solo las entradas de este directorio).
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fa5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura fa5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE (puede tener fallos previos; se guarda, no se exige verde):
   `/home/cesar/bin/carga-segura fa5122-suite0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`

Verificación (registrada con `verificar.sh … 1`, ANTES de tocar nada):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 59f2ef131dfd742090c6318cf239f881414dbdd1 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 59f2ef131dfd742090c6318cf239f881414dbdd1 HEAD | grep -vE "^\.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó: detenerse y reportar con la cola del log).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura fa5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura fa5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
5. Barrido de la regla `string` como evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/ferias-api-graneros-filament5122)"'`
   (heurística: confirma lo revisado a mano en el Diagnóstico; si lista algo: `bloqueo.md`).

Evidencia del barrido de `fillForm` (no se exige un número; queda en `verificacion.txt`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -rn "fillForm(" tests | cut -d: -f1 | sort | uniq -c'`
Literales del lock de BASE (la tabla de las reglas), antes del update: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.1 filament/upgrade=v5.12.1 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.19.0 muni-graneros/laravel-muni-shared=v1.24.0'`
Si sale 1: `bloqueo.md`.

## Tarea 1: Filament a 5.12.3 con piso `^5.12.2`, test del piso actualizado, sin saltos mayores

1. **Rojo real del lock, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'`
   Tiene que listar los `filament/*` fuera de `v5.12.3`. `audit-cero.sh` **no** se registra en rojo en este repo:
   BASE ya está en 5.12.1 y no tiene avisos (sale 0). El literal se registra después en verde.
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 | grep -E "^filament/\* fuera de v5\.12\.3: filament/"'`
2. **Test del piso** (contenido exacto, preparado y validado con Pint por el arquitecto):
   `cp /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/PisoDeFilamentTest.esperado.php tests/Feature/PisoDeFilamentTest.php`
   Cambios frente a BASE (16 líneas agregadas, 7 quitadas): un párrafo nuevo en el comentario de cabecera sobre los
   avisos del 28-nov; el primer `it(...)` pasa a llamarse `'composer.json exige el piso de Filament'` y recibe
   `string $piso` como tercer dato (`'5.12.2'` para `filament/filament`, `'5.10.0'` para `filament/upgrade`); el
   segundo `it(...)` exige `5.12.2` en todo `filament/*` del lock. No se edita a mano.
3. **Rojo real del test, antes de `composer.json`:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo '/home/cesar/bin/carga-segura fa5122-piso0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/PisoDeFilamentTest.php > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/piso-rojo.log 2>&1; rc=$?; tail -n 40 /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/piso-rojo.log; exit $rc'`
   Tiene que salir ≠ 0. **Inmediatamente después, antes del paso 4**, se registra la verificación 1 de esta tarea (la
   razón del rojo): si falla (por ejemplo, MariaDB no arrancó y `suite.sh` salió 3), `bloqueo.md` con el lock intacto.
4. Piso en `composer.json:19`, exactamente esa línea (`        "filament/filament": "^5.10",` →
   `        "filament/filament": "^5.12.2",`), probado por el arquitecto en una copia (solo cambia la línea 19):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.10` en `require-dev` queda igual; su lock sube igual).
5. Update acotado (receta, literal completo):
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fa5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz. Lo que cambie el lock lo juzga
   `solo-filament.py` (verificación 4); si se movió otro paquete: `bloqueo.md` y detenerse, sin reintentar.
6. Instalar lo resuelto :
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fa5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura fa5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
7. `CLAUDE.md`: no se toca (no tiene tabla de versiones de Filament).
8. Resultado esperado: el lock cambia solo en los 11 `filament/*`; ningún paquete fijado cambia; ningún salto mayor;
   ningún symfony cambia de serie.
9. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado).
   - Si lista avisos en `symfony/*`, `league/csv`, `filament/*` u otros: detenerse y reportar con la salida (el
     arquitecto decide; este plan no inventa restricciones `--with`).

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update):
1. El rojo fue por la razón correcta: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -qF "admite 5.10.0" /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/piso-rojo.log && grep -qF "está bajo 5.12.2" /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/piso-rojo.log && grep -qE "Tests: .*2 failed" /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/piso-rojo.log'`
   (Esperado: 2 fallos, el dato `filament/filament` del primer test y el segundo test; `filament/upgrade` pasa.)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(sha256sum < tests/Feature/PisoDeFilamentTest.php | cut -d" " -f1)" = be14dbacb9a6d30ee80ae3e580767d62ca9260eb10aab9faba23c01b9a27d9c2 && test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- tests/Feature/PisoDeFilamentTest.php)" = "$(printf "16\t7\ttests/Feature/PisoDeFilamentTest.php")"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 filament/upgrade=v5.12.3 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.19.0 muni-graneros/laravel-muni-shared=v1.24.0'`
3b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` (mismo literal que el rojo)
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 59f2ef131dfd742090c6318cf239f881414dbdd1 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 59f2ef131dfd742090c6318cf239f881414dbdd1 v5.12.3 "league/csv"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;d=json.load(open(\"composer.json\"));r=d[\"require\"][\"filament/filament\"];u=d[\"require-dev\"][\"filament/upgrade\"];print(r,u);exit(0 if (r,u)==(\"^5.12.2\",\"^5.10\") else 1)" && test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 59f2ef131dfd742090c6318cf239f881414dbdd1 -- . | grep -vxE "composer\.json|composer\.lock|README\.md|CHANGELOG\.md|tests/Feature/PisoDeFilamentTest\.php|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
8. Tests del lock en verde (piso nuevo y los que no deben moverse): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura fa5122-pins -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/PisoDeFilamentTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/Ferias/LockSinMimeVulnerableTest.php'`
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura fa5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
10. Pint como el CI, sobre el único PHP que cambia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php ./vendor/bin/pint --test tests/Feature/PisoDeFilamentTest.php'`

Humo de snapshots (5.12.3 cambia `ValidatePanelOrigin`), con el mismo entorno de suite que la base: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php && /home/cesar/bin/carga-segura fa5122-snapshot -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`
Fallo nuevo o test ya rojo en BASE: `bloqueo.md`.

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 tras los avisos de seguridad del 28-nov; el test del piso lo exige (shield, permission y muni-ui quedan fijos)" --only -- composer.json composer.lock tests/Feature/PisoDeFilamentTest.php`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 2: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(sha256sum < tests/Feature/PisoDeFilamentTest.php | cut -d" " -f1)" = be14dbacb9a6d30ee80ae3e580767d62ca9260eb10aab9faba23c01b9a27d9c2 && test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- tests/Feature/PisoDeFilamentTest.php)" = "$(printf "16\t7\ttests/Feature/PisoDeFilamentTest.php")"'`
- verificación 6: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;d=json.load(open(\"composer.json\"));r=d[\"require\"][\"filament/filament\"];u=d[\"require-dev\"][\"filament/upgrade\"];print(r,u);exit(0 if (r,u)==(\"^5.12.2\",\"^5.10\") else 1)" && test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 7: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 59f2ef131dfd742090c6318cf239f881414dbdd1 -- . | grep -vxE "composer\.json|composer\.lock|README\.md|CHANGELOG\.md|tests/Feature/PisoDeFilamentTest\.php|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.3 (commit propio)

1. **Rojo real antes de republicar** (el CI lo detecta igual, `ci.yml:133-144`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo '/home/cesar/bin/carga-segura fa5122-assets0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log 2>&1; rc=$?; tail -n 40 /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log; exit $rc'`
   Causa, registrada enseguida en verde y antes de `filament:upgrade`: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'grep -qF "commitear public/js/filament" /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log && grep -qE "Tests: +1 failed" /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log'`
   (mensaje de `AssetsDeFilamentAlineadosTest.php:44`; el segundo test, `:47`, sigue pasando). Si no: `bloqueo.md`.
   Tiene que salir ≠ 0 (5.12.2 cambia los dos `select.js`, comprobado por el arquitecto). Si sale 0: `bloqueo.md`.
2a. `vendor/` en 5.12.3 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.3\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
2b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
2. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura fa5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
3. Listar: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear.
   - Si la lista está vacía: `bloqueo.md` y detenerse (5.12.1 y 5.12.2 cambian JS compilado: una
     lista vacía dice que `vendor/` o el comando no son los esperados). No se registra ningún rojo.
4. Commit con **solo** las rutas que cambiaron (las nuevas necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && test -z "$(printf "%s\n" "${R[@]}" | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.3 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'test -z "$(git -c core.fsmonitor= show --name-only --format= HEAD | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= show -s --format=%s HEAD | grep -qF "assets de Filament 5.12.3"'`
2. Idempotencia sobre HEAD (lo que exige `ci.yml:139`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura fa5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura fa5122-assets1 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php'`


Verificaciones de la ronda 2 (tras el commit):
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
- Alcance del diff completo frente a BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 59f2ef131dfd742090c6318cf239f881414dbdd1 "composer\.json|composer\.lock|README\.md|CHANGELOG\.md|tests/Feature/PisoDeFilamentTest\.php|public/(js|css|fonts)/filament/.*"'`
- Qué prueba que se republicó: el rojo del paso de listado (había diferencias tras `filament:upgrade`), la
  verificación de `vendor/` en 5.12.2 y la idempotencia sobre HEAD (un segundo `filament:upgrade` no cambia nada):
  juntas dicen que `public/(js|css|fonts)/filament/` es exactamente lo que publica Filament 5.12.2.

## Tarea 3: README y CHANGELOG al día (commit propio)

`README.md:28` dice que sus versiones se leen de `composer.json` y `composer.lock`, y `README.md:34` quedaría falso
(`| Filament | 5.12.1 (\`^5.10\`) · Shield 4.2.0 |`). `CHANGELOG.md` registra cada bump bajo «Sin publicar»
(`CHANGELOG.md:10-20`). Ningún test los mira (`HigieneDeDespliegueTest.php:75-86` solo veta textos viejos).

1. `README.md:34`, exactamente esa línea:
   `sed -i 's#^| Filament | 5\.12\.1 (`\^5\.10`) · Shield 4\.2\.0 |$#| Filament | 5.12.3 (`^5.12.2`) · Shield 4.2.0 |#' README.md`
2. `CHANGELOG.md`: insertar, justo antes de la línea `### Dependencias, CI y operación (27 al 30-nov-2026)`, este bloque
   exacto (con una línea en blanco después):
   ```
   ### Filament 5.12.3 (30-nov-2026)

   - **Filament 5.12.1 → 5.12.3 y piso `^5.12.2`** (rama `bugfix/claude-filament-5122-20261130`): los 11 `filament/*`
     suben al último parche y el piso de `composer.json` pasa de `^5.10` a `^5.12.2` para que nadie vuelva a resolver
     una versión con los avisos de seguridad del 28-nov; `PisoDeFilamentTest` lo exige. Los assets de Filament de
     `public/` se republicaron con 5.12.3.
   ```
   Con `python3 -I` (sin indentación de este plan):
   `python3 -I -c "import pathlib;p=pathlib.Path(\"CHANGELOG.md\");t=p.read_text(encoding=\"utf-8\");a=\"### Dependencias, CI y operación (27 al 30-nov-2026)\";b=\"### Filament 5.12.3 (30-nov-2026)\n\n- **Filament 5.12.1 → 5.12.3 y piso \`^5.12.2\`** (rama \`bugfix/claude-filament-5122-20261130\`): los 11 \`filament/*\`\n  suben al último parche y el piso de \`composer.json\` pasa de \`^5.10\` a \`^5.12.2\` para que nadie vuelva a resolver\n  una versión con los avisos de seguridad del 28-nov; \`PisoDeFilamentTest\` lo exige. Los assets de Filament de\n  \`public/\` se republicaron con 5.12.3.\n\n\";assert t.count(a)==1;p.write_text(t.replace(a,b+a),encoding=\"utf-8\")"`
3. Commit: `git -c core.fsmonitor= commit -m "docs: README y CHANGELOG con Filament 5.12.3 y su piso ^5.12.2" --only -- README.md CHANGELOG.md`

Verificación (en verde, tras el commit):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 3 'test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- README.md)" = "$(printf "1\t1\tREADME.md")" && grep -qF "| Filament | 5.12.3 (\`^5.12.2\`) · Shield 4.2.0 |" README.md && test "$(git -c core.fsmonitor= diff --numstat 59f2ef131dfd742090c6318cf239f881414dbdd1 -- CHANGELOG.md)" = "$(printf "7\t0\tCHANGELOG.md")" && grep -qF "### Filament 5.12.3 (30-nov-2026)" CHANGELOG.md'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 3 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 59f2ef131dfd742090c6318cf239f881414dbdd1 "composer\.json|composer\.lock|README\.md|CHANGELOG\.md|tests/Feature/PisoDeFilamentTest\.php|public/(js|css|fonts)/filament/.*"'`

## Final

Registrar con `final`, en este orden:
1. Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura fa5122-suitef -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos (primeros sospechosos: `EscaladaDeRolesTest` y
   `UserCorreoMinusculasTest`, `fillForm` con arreglos), y detenerse (el arquitecto agrega una Tarea 4 con su test en rojo).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura fa5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 59f2ef131dfd742090c6318cf239f881414dbdd1 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 59f2ef131dfd742090c6318cf239f881414dbdd1 v5.12.3 "league/csv"'`
5. Alcance, árbol limpio y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 59f2ef131dfd742090c6318cf239f881414dbdd1 "composer\.json|composer\.lock|README\.md|CHANGELOG\.md|tests/Feature/PisoDeFilamentTest\.php|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 59f2ef131dfd742090c6318cf239f881414dbdd1 .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 59f2ef131dfd742090c6318cf239f881414dbdd1 .'`
   (6 y 7: regla de los escáneres de las reglas de la ronda 2: salida 1 o 2, sin tocar nada, `bloqueo.md`.)
8. El test commiteado es el esperado (el hook pudo pasarle Pint): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'test "$(git -c core.fsmonitor= show HEAD:tests/Feature/PisoDeFilamentTest.php | sha256sum | cut -d" " -f1)" = be14dbacb9a6d30ee80ae3e580767d62ca9260eb10aab9faba23c01b9a27d9c2'`
9. Pint completo, como `ci.yml:152`: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'php ./vendor/bin/pint --test'` (si sale ≠ 0 por archivos que este
   carril no toca: `bloqueo.md`, no se formatea nada).

Informe en `.superpowers/minimax/filament-5122/reporte.md`: commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación.

## Respuesta a la crítica (ronda 2)

- 1 (solo los 11): `solo-filament.py` en la verificación 4 y en Final 4 (el ayudante pedido, reutilizable).
- 2 (livewire en el update): quitado. La prueba en seco previa no se agrega: `solo-filament.py` corre antes de
  cualquier commit y, si el lock movió otra cosa, `bloqueo.md` deja el lock sin commitear (BASE intacta en git).
- 3 (README y CHANGELOG): nueva Tarea 3; `alcance.sh` admite `README.md` y `CHANGELOG.md`.
- 4 (rojo del piso sin salida): el comando imprime la cola del log y la razón se registra antes del update.
- 5 (rojos sin verde con la misma cadena): **se rebate en parte**. La compuerta ignora los bloques `rojo=1`
  (`comprobar-entrega.sh:103`, `[[ "$rojo" == "0" ]] || continue`): un rojo nunca deja un par abierto. Igual,
  `filament-todos.py` se registra en verde con el mismo literal.
- 6 (línea base de assets): Paso 0, `assets-base.txt`.
- 7 («anotarlo y seguir»): ahora es `bloqueo.md`; la lista vacía también.
- 8 (hook y sha): Final 8 compara el sha del test en HEAD; Final 9 corre `pint --test` completo como el CI. El sha
  `be14dbac…` es el de `PisoDeFilamentTest.esperado.php` (`sha256sum`, 2026-11-30).
- 9 (conteos): la suite final usa `comparar-completa.sh` (no pasa si pasan menos tests que en BASE).
- 10 (escáneres): regla exacta en las reglas de la ronda 2 (bundles de upstream: no se editan; salida 2: `bloqueo.md`).
- 11: BASE de este repo está en 5.12.1 (lock de BASE) y no tiene avisos: por eso no hay rojo de `audit-cero.sh`.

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
  que fija el literal y basta actualizarlo; aquí ya existe: `tests/Feature/PisoDeFilamentTest.php`, que la Tarea 1 actualiza
  a `^5.12.2`; es el test permanente del piso.
- 1 (barrido de `fillForm`): corregido con `UserCorreoMinusculasTest.php:60,81,99`; evidencia `grep -rn "fillForm("` en el
  Paso 0; los dos archivos son los primeros sospechosos de Final 1.
- 2 (rojo de assets por infraestructura): log `assets-rojo.log` y causa en verde (mensaje de `:44` y `1 failed`).
- 3 («Tarea 3» con tres sentidos): «no hay tarea de código de aplicación»; un fallo nuevo lleva a una Tarea 4.
- 4 (árbol limpio): `alcance.sh` ahora cuenta también archivos nuevos sin seguimiento (Final 5).
- 5 (`checkout` contra la regla): el Paso 0 ya no restaura con `checkout` (decide la deriva sin tocar `public/`); la
  regla dice «no cambia de rama ni hace reset».
- 6 (tabla de BASE): `lock.py` con los literales antes del update.
- 7 (codificación): `read_text`/`write_text` con `encoding="utf-8"`.
- Riesgo del token: los paquetes privados existen (`laravel-muni-shared`, `ci.yml:123-125`), así que la credencial
  hace falta; el token va solo por entorno al proceso de composer y no se imprime. Reducirlo a un PAT de solo lectura
  es otra tarea.

## Fuera de alcance

- Push, PR, CI, merge y despliegue (los hace el arquitecto; el merge a `main` despliega a producción).
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.19.0,
  `laravel-muni-shared`, subir laravel/framework o livewire, la restricción de `filament/upgrade`.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 9). Excepción: `league/csv` 9.30.1, que arrastra Filament 5.12.3 (decisión del coordinador).
- Código de la aplicación, otros tests, workflows, `Dockerfile`, `CLAUDE.md`, `vite`/`npm`, salvo lo que diga una
  tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- El marcador de `sesion` del carril `queue-prefork` y el checkout principal `/home/cesar/Dev/muni/ferias-api-graneros`.
- Crear, leer o editar el archivo de entorno de Laravel; tocar `~/.claude`, el arnés de revisión, `verificar.sh`,
  los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

> Ronda 2 (1-dic): en los subconjuntos de humo la cláusula exige `passed` **o** `warnings`. Sin `.env` (el carril no lo crea, `suite.sh` pasa el entorno con `-e`), phpdotenv deja un warning y pest cuenta los tests de `Feature` como «warnings», no «passed» (medido en `suite-base.log`). Siguen exigidos: sin fallos nuevos frente a BASE y ningún `failed|skipped|incomplete|risky`.

> **Ronda 4 (1-dic, arquitecto) — qué cambió y qué se hace ahora.**
> Por qué: la compuerta de entrega toma el último resultado de cada par (tarea, comando literal). Quedaban dos rojos que
> ningún constructor puede volver a poner en 0: (1) el literal viejo del humo de snapshots (exigía `passed`; la ronda 2
> lo cambió a `passed|warnings` y el viejo quedó en rojo para siempre) y (2) la verificación 7 de la Tarea 1 repetida
> después del commit de la Tarea 2: su literal solo admite los archivos de la Tarea 1, así que con `public/` ya
> commiteado sale 1. Ninguno es defecto del código. El arquitecto archivó el `verificacion.txt` completo en
> `.superpowers/minimax/filament-5122/archivo-r3/verificacion.txt` (ahí quedan, para el revisor, el Paso 0, los rojos de
> TDD y los verdes de la verificación 7 y de la verificación 1 de la Tarea 2 registrados en su momento).
> **No se toca `verificacion.txt` salvo con `verificar.sh`.**
> **Qué hacer:** no se cambia código ni se hace ningún commit (HEAD = `910f187`, el commit de docs; árbol limpio). Solo
> se registran de nuevo con `verificar.sh`, sobre el HEAD actual, **los literales exactos de este plan, copiados
> carácter por carácter**, en este orden: Tarea 1 verificaciones 1, 2, 3, 3b, 4, 5, 6, 8, 9, 10 y «Humo de snapshots»
> (literal vigente, con `passed|warnings`); Tarea 2 verificaciones 2 y 3, «Contenido republicado» y «Alcance del diff
> completo»; Tarea 3 verificaciones 1 y 2; Final 1 a 9. **No se repiten:** el Paso 0 (mide BASE), los `--rojo`, la 2a/2b
> de la Tarea 2 (estado previo a publicar), la verificación 7 de la Tarea 1 (alcance válido solo antes del commit de la
> Tarea 2) ni la verificación 1 de la Tarea 2 (mira `HEAD`, que ahora es el commit de docs); el alcance completo lo
> cubren «Alcance del diff completo», la Tarea 3 verificación 2 y Final 5. Cualquier salida distinta de la esperada:
> `bloqueo.md` y detenerse (regla de parada).

PLAN_LISTO
