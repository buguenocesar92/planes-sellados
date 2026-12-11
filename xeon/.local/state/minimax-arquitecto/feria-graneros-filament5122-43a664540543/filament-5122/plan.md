# Plan filament-5122: Filament 5.12.1 → 5.12.3 y piso `^5.12.2` por los avisos de seguridad del 28-nov — feria-graneros

Worktree `/home/cesar/ai-worktrees/feria-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `2ccae269127814e28741975ffbd79078a858e9df`** (`origin/develop` al 2026-11-30). Todos los diffs se hacen contra
ese sha literal, nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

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
  la imagen PHP 8.5 no trae `git` y `--dirty` lo necesita.
- **Suite con base de datos — orden SUITE** (se usa idéntica en el Paso 0 y en el Final, cambiando solo el nombre de
  `carga-segura` y el log):
  `SUITE_DB=graneros_test SUITE_PRE="migrate --force --env=testing; shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing; db:seed --force --env=testing; db:seed --class=SnapshotSeeder --force --env=testing" /home/cesar/bin/carga-segura <nombre> -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/feria-graneros-filament5122 --colors=never`
  Reproduce el job `test` («Run Tests & Linters», el que bloquea el merge) de `.github/workflows/ci.yml:71-216`:
  MariaDB 11 con base `graneros_test` (`ci.yml:79`), Redis 7, y antes de la suite, en el mismo orden que el CI,
  `migrate --force` (`ci.yml:177`), `shield:generate --all --option=permissions --panel=feria` (`ci.yml:180-188`;
  `--option=permissions` es obligatorio: sin él regenera y machaca las policies de `app/Policies/`), `db:seed`
  (`ci.yml:191`) y `db:seed --class=SnapshotSeeder` (`ci.yml:197`); los tests usan `DatabaseTransactions` y asumen
  esos datos. El CI corre `php artisan test --env=testing` (`ci.yml:216`); `suite.sh` corre `./vendor/bin/pest` con
  `APP_ENV=testing`, que es lo mismo. `phpunit.xml:29` deja `sqlite` comentado y `:30` pide `graneros_test`; el driver
  `mariadb` y las credenciales los pone `suite.sh` por variables, que mandan sobre cualquier archivo de entorno
  versionado. El otro job con MariaDB (job `e2e`, base `sistema_test`, `ci.yml:255-424`) es el E2E de Playwright: no se reproduce
  (lo corre el CI). El paso «Prueba de arranque de Redis (ACL real)» (`tests/compose/redis-arranque.sh`) tampoco: no
  depende de Filament.
- Con `APP_ENV=testing`, Laravel carga el archivo de entorno de testing si está versionado (`ci.yml:289`, `:301-303`);
  las variables de `suite.sh` mandan sobre él. No es una desviación ni hay que tocarlo.
- **Ningún comando de este plan nombra el archivo de entorno de Laravel** (el arnés lo bloquea). Nada lo necesita:
  todo el entorno va por variables en los dos ayudantes de arriba. Si existiera uno sin versionar en el worktree, no
  se toca.
- **Credenciales de composer** (paquetes privados de `muni-graneros`): **único camino**
  `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh <nombre> <subcomando…>` (en adelante, «receta»; `<nombre>` es el nombre de
  `carga-segura`). El ayudante obtiene la credencial de la cuenta `muni-graneros`, la entrega solo al proceso de
  composer (por `carga-segura`, de a uno) y nunca la imprime. Prohibido: escribir otro envoltorio, obtener o manipular
  el token a mano (`gh auth token`, `COMPOSER_AUTH`, `auth.json`, `composer config`, `export`, `env`/`printenv`,
  `set -x`), `composer diagnose` y meter la receta dentro de un `verificar.sh`. Si el ayudante sale 65 (sin
  credencial) o el arnés deniega el comando: `bloqueo.md` y detenerse. `audit --locked`, `validate` y `show` no
  necesitan credenciales: van con `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` directo.
- Plataforma: este `composer.json` **no** fija `config.platform` (`require.php ^8.4`); composer resuelve con el PHP
  del host (8.4.28), que lo cumple. `install`/`update` usan `--ignore-platform-req='ext-*'` (solo extensiones del
  host), **nunca** `--ignore-platform-reqs`. La prueba en seco del arquitecto resolvió así sin problemas.
- Commits: `git -c core.fsmonitor= commit -m "<mensaje en español>" --only -- <rutas>` (`-m` antes de `--only --`).
  Todo `git` con `-c core.fsmonitor=`. Sin atribución a IA. El repo tiene `core.hooksPath=.githooks`: si un hook
  rechaza el commit, **no** usar `--no-verify`; detenerse y reportar con la salida.
- Los logs van a `.superpowers/minimax/filament-5122/` (excluido por `info/exclude` del repo; nunca `git add` ahí).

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
| muni-graneros/laravel-muni-ui | packages | `v0.22.4` | `v0.22.4` | `0.22.4` |
| muni-graneros/laravel-muni-shared | packages | `v1.26.0` | `v1.26.0` | — (no es dependencia de filament) |

Este repo no usa `laravel-muni-mfa`.

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 2ccae269127814e28741975ffbd79078a858e9df v5.12.3 "league/csv"`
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
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 2ccae269127814e28741975ffbd79078a858e9df`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/feria-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/feria-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/`.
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
**5.12.2** por coherencia con el resto de repos municipales y, sobre todo, para **fijar el piso**: `composer.json:15`
sigue en `"filament/filament": "^5.10"`, que admite resolver de nuevo una versión vulnerable; pasa a `^5.12.2`.

**Prueba en seco** (arquitecto, 2026-11-30, el `update` de la Tarea 1 con `--dry-run --no-install`, emulando el piso
nuevo con `--with='filament/filament:^5.12.2'` porque en seco no se edita `composer.json`): rc=0,
`Lock file operations: 0 installs, 11 updates, 0 removals`, solo `filament/{actions,filament,forms,infolists,
notifications,query-builder,schemas,support,tables,upgrade,widgets}` `v5.12.1 => v5.12.2`; laravel/framework,
pragmarx/google2fa, rector/rector y mockery quedan fijos por ser raíz; ningún symfony, livewire, shield, permission
ni muni-ui se mueve; `No security vulnerability advisories found`.

**symfony y league/csv.** El lock de BASE tiene 20 paquetes symfony en la serie 8.2, 1 en la 8.1 y
`league/csv 9.30.0`; `composer audit --locked` no da ningún aviso. Por la regla del carril, su update **no se corre**.
Si al construir `audit-cero.sh` lista avisos, ver Tarea 1 paso 7 (el arquitecto decide; nunca `--with='symfony/*:…'`,
composer ignora el comodín).

**Delta de Filament que llega a este repo:**
- 5.12.0 → 5.12.1 (regla `string` en `TextInput`/`Textarea`/etc., `prohibited` en `Select` múltiple con enum,
  re-verificación de acciones montadas, `Login` ligado al hash de la contraseña, `RequestPasswordReset` con `Timebox`,
  `FilesystemPathResolver`, `AuthenticateDownload`, etc.): **ya absorbido** en BASE (lock en `v5.12.1`).
- 5.12.1 → 5.12.2 (diminuto): `fillForm()` de los tests aplica junto el arreglo de un campo con valor de arreglo sin
  componentes hijos (`schemas/src/Concerns/InteractsWithSchemas.php`, método `@internal`; `updating*` corre una vez
  por campo en vez de una por ítem); `select.js` (`forms/dist/components/select.js` y
  `tables/dist/components/columns/select.js`) descarta opciones sin etiqueta; traducción ko. Requiere republicar los
  assets (Tarea 2).

**Barrido del delta 5.12.2 en este repo** (arquitecto, 2026-11-30):
- `fillForm` con arreglos: `'ferias' => [...]` en `tests/Feature/Feria/FiscalizadorVariasFeriasTest.php:159,181,201`
  y `tests/Feature/Feria/AdminAbsorbidoEnPanelTest.php:123,141,161`, sobre `Select::make('ferias')` con
  `->relationship('ferias', 'nombre')` (`app/Filament/Feria/Resources/FiscalizadorResource.php:54`; los roles, con
  `->relationship('roles', 'name')`, `UserResource.php:93`); la única prueba de que no cambia es Final 1
  (`app/Filament/Feria/Resources/FiscalizadorResource.php:51`); `'roles' => [id]` en
  `tests/Feature/GestionDeUsuariosTest.php:104,127` y `tests/Feature/EscaladaRealPorFormularioTest.php:65,85,103`,
  sobre `Select::make('roles')` (`app/Filament/Feria/Resources/UserResource.php:92`). Los dos son `Select` múltiples
  sin componentes hijos ni `afterStateUpdated`/`live()` (los únicos `live()`+`afterStateUpdated` del panel son el RUT,
  un campo de texto: `FiscalizadorResource.php:78-79` y `FiscalizadoresRelationManager.php:47-48`). Con 5.12.2 el
  estado final es el mismo (se parte del arreglo actual y se fijan los mismos índices; `'ferias' => []` no entra al
  camino nuevo); solo cambia cuántas veces corre `updating*`, y en `app/` no hay hooks `updatingData*`/`updatedData*`
  (`EscanerCedula.php:42` `updatedFoto` es una propiedad Livewire que ningún test llena con `fillForm`).
- `select.js`: cambio de presentación en el navegador; no lo cubre Pest.
- Livewire: `v4.4.10` en BASE: no hace falta tarea de helpers de snapshot `memo.route`.
- Ningún test de este repo lee `composer.json`, `composer.lock` ni `CLAUDE.md` (`grep -rlE
  "composer\.(lock|json)|CLAUDE\.md" tests` vacío).
- **Conclusión: No hay Tarea 3.** Si la suite final muestra un fallo nuevo, el constructor **no** lo corrige: se
  detiene y lo reporta (ver Final).

**Documentación.** `CLAUDE.md:221` (`### Versiones de ESTE repo (verificado en composer.lock el 2026-11-29)`) y
`CLAUDE.md:227` (`` | filament/filament | `v5.12.1` | ``) quedarían mintiendo: la Tarea 1 cambia esas dos líneas
(fecha 2026-11-30 y `v5.12.3`), probado por el arquitecto en una copia (numstat `2 2`). Las demás filas
(laravel `v13.44.1`, livewire `v4.4.10`, candados `v0.6.1`, npm) siguen siendo ciertas.

**Assets.** El repo versiona 47 archivos de `public/(js|css|fonts)/filament/`; `post-autoload-dump`
(`composer.json`) corre `artisan filament:upgrade` en cada install del CI. El `ci.yml` de este repo no compara
`public/` con el lock, pero se commitean para que lo versionado coincida (patrón previo
`d4a0142 chore(deps): republica los assets de Filament 5.12.0 en public/`).

**Despliegue.** Este repo no tiene workflow de despliegue (`ci.yml` y `secretos.yml`).

Pint: `CLAUDE.md:200-201` manda `vendor/bin/pint --dirty --format agent` y prohíbe `--test`. Este plan no cambia PHP.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de dependencias por avisos de seguridad (lock, piso en `composer.json`, assets
publicados y dos líneas de documentación); no hay código de aplicación que diseñar.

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
   `test "$PWD" = /home/cesar/ai-worktrees/feria-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/feria-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si falla, detenerse y reportar. Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1`
   no vacío), `rm -rf /home/cesar/ai-worktrees/feria-graneros-filament5122/vendor` (borra solo las entradas de este directorio).
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fe5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura fe5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE con la orden SUITE (puede tener fallos previos; se guarda, no se exige verde):
   `SUITE_DB=graneros_test SUITE_PRE="migrate --force --env=testing; shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing; db:seed --force --env=testing; db:seed --class=SnapshotSeeder --force --env=testing" /home/cesar/bin/carga-segura fe5122-suite0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/feria-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`
4. `shield:generate` no debe haber tocado nada versionado: `git -c core.fsmonitor= status --porcelain --untracked-files=no`
   tiene que salir vacío. Si no, detenerse y reportar sin restaurar nada.

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 2ccae269127814e28741975ffbd79078a858e9df HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 2ccae269127814e28741975ffbd79078a858e9df HEAD | grep -vE "^\.superpowers/")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no | grep -vE "^.. \.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó —p. ej. falló una siembra—: detenerse y reportar con
   la cola del log; el arquitecto ajusta `SUITE_PRE`/`SUITE_ENV`).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura fe5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura fe5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
5. Barrido de la regla `string` como evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/feria-graneros-filament5122)"'`
   (heurística: confirma lo revisado a mano en el Diagnóstico; si lista algo: `bloqueo.md`).

## Tarea 1: Filament a 5.12.3 con piso `^5.12.2`, sin saltos mayores

1. **Rojo real, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'`
   Tiene que listar los `filament/*` fuera de `v5.12.3`. `audit-cero.sh` **no** se registra en rojo en este repo:
   BASE ya está en 5.12.1 y no tiene avisos (sale 0). El literal se registra después en verde.
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 | grep -E "^filament/\* fuera de v5\.12\.3: filament/"'`
1c. **Rojo del piso**, antes del `sed`: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)"'` (imprime `^5.10`).
2. Piso en `composer.json:15`, exactamente esa línea (`        "filament/filament": "^5.10",` →
   `        "filament/filament": "^5.12.2",`), probado por el arquitecto en una copia (solo cambia la línea 15):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   Verde del piso, mismo literal que su rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)"'`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.0` en `require-dev` queda igual; su lock sube a 5.12.3 con el `--with` de la receta).
3. Update acotado (receta, literal completo):
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fe5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=filament/upgrade:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.4 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz. Tiene que dar 12 operaciones: los 11 `filament/*`
   (incluido `filament/upgrade`) a v5.12.3 y `league/csv` a 9.30.1; si aparece otro paquete, detenerse y reportar.
4. Instalar lo resuelto :
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh fe5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura fe5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
5. `CLAUDE.md`, exactamente estas dos líneas:
   - `:221` `### Versiones de ESTE repo (verificado en composer.lock el 2026-11-29)` → misma línea con `2026-11-30`:
     `sed -i 's#^\(.*Versiones de ESTE repo (verificado en composer.lock el \)2026-11-29)$#\12026-11-30)#' CLAUDE.md`
   - `:227` `` | filament/filament | `v5.12.1` | `` → `` | filament/filament | `v5.12.3` | ``:
     `sed -i 's#^| filament/filament | `v5\.12\.1` |$#| filament/filament | `v5.12.3` |#' CLAUDE.md`
6. Resultado esperado: el lock cambia solo en los 11 `filament/*` y `league/csv`; ningún paquete fijado cambia; ningún salto mayor;
   ningún symfony cambia de serie.
7. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado).
   - Si lista avisos en `symfony/*`, `league/csv`, `filament/*` u otros: detenerse y reportar con la salida (el
     arquitecto decide; este plan no inventa restricciones `--with`).

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 filament/upgrade=v5.12.3 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.22.4 muni-graneros/laravel-muni-shared=v1.26.0'`
1b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` (mismo literal que el rojo)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 2ccae269127814e28741975ffbd79078a858e9df && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 2ccae269127814e28741975ffbd79078a858e9df v5.12.3 "league/csv"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;d=json.load(open(\"composer.json\"));r=d[\"require\"][\"filament/filament\"];u=d[\"require-dev\"][\"filament/upgrade\"];print(r,u);exit(0 if (r,u)==(\"^5.12.2\",\"^5.0\") else 1)" && test "$(git -c core.fsmonitor= diff --numstat 2ccae269127814e28741975ffbd79078a858e9df -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 2ccae269127814e28741975ffbd79078a858e9df -- CLAUDE.md)" = "$(printf "2\t2\tCLAUDE.md")" && grep -qxF "| filament/filament | \`v5.12.3\` |" CLAUDE.md && grep -qxF "### Versiones de ESTE repo (verificado en composer.lock el 2026-11-30)" CLAUDE.md'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 2ccae269127814e28741975ffbd79078a858e9df -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura fe5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
8. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'a="$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" && php ./vendor/bin/pint --dirty --format agent && test "$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" = "$a"'`

Humo de snapshots (5.12.3 cambia `ValidatePanelOrigin`), con el mismo entorno de suite que la base: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/MfaProtegeAccionesTest.php && SUITE_DB=graneros_test SUITE_PRE="migrate --force --env=testing; shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing; db:seed --force --env=testing; db:seed --class=SnapshotSeeder --force --env=testing" /home/cesar/bin/carga-segura fe5122-snapshot -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/feria-graneros-filament5122 --colors=never tests/Feature/MfaProtegeAccionesTest.php > /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings?)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`
Fallo nuevo o test ya rojo en BASE: `bloqueo.md`.

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 tras los avisos de seguridad del 28-nov (shield, permission y muni-ui quedan fijos)" --only -- composer.json composer.lock CLAUDE.md`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 4: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;d=json.load(open(\"composer.json\"));r=d[\"require\"][\"filament/filament\"];u=d[\"require-dev\"][\"filament/upgrade\"];print(r,u);exit(0 if (r,u)==(\"^5.12.2\",\"^5.0\") else 1)" && test "$(git -c core.fsmonitor= diff --numstat 2ccae269127814e28741975ffbd79078a858e9df -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 5: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 2ccae269127814e28741975ffbd79078a858e9df -- CLAUDE.md)" = "$(printf "2\t2\tCLAUDE.md")" && grep -qxF "| filament/filament | \`v5.12.3\` |" CLAUDE.md && grep -qxF "### Versiones de ESTE repo (verificado en composer.lock el 2026-11-30)" CLAUDE.md'`
- verificación 6: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 2ccae269127814e28741975ffbd79078a858e9df -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.3 (commit propio)

1a. `vendor/` en 5.12.3 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.3\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
1b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
1. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura fe5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
2. Listar: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear.
   - Si la lista está vacía: `bloqueo.md` y detenerse (5.12.1 y 5.12.2 cambian JS compilado: una
     lista vacía dice que `vendor/` o el comando no son los esperados). No se registra ningún rojo.
   - Si hay cambios dentro de esas rutas, **rojo real antes del commit**:
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. Commit con **solo** las rutas que cambiaron (las nuevas necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && test -z "$(printf "%s\n" "${R[@]}" | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.3 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'test -z "$(git -c core.fsmonitor= show --name-only --format= HEAD | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= show -s --format=%s HEAD | grep -qF "assets de Filament 5.12.3"'`
2. Idempotencia sobre HEAD: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura fe5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`


Verificaciones de la ronda 2 (tras el commit):
- Verde del rojo de `public/` (lista los cambios, que tienen que ser ninguno), mismo literal: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
- Alcance del diff completo frente a BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 2ccae269127814e28741975ffbd79078a858e9df "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
- Qué prueba que se republicó: el rojo del paso de listado (había diferencias tras `filament:upgrade`), la
  verificación de `vendor/` en 5.12.2 y la idempotencia sobre HEAD (un segundo `filament:upgrade` no cambia nada):
  juntas dicen que `public/(js|css|fonts)/filament/` es exactamente lo que publica Filament 5.12.2.

## Final

Registrar con `final`, en este orden:
1. Suite completa (orden SUITE): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'SUITE_DB=graneros_test SUITE_PRE="migrate --force --env=testing; shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing; db:seed --force --env=testing; db:seed --class=SnapshotSeeder --force --env=testing" /home/cesar/bin/carga-segura fe5122-suitef -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/feria-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos (en especial `fillForm` con
   `ferias`/`roles`), y detenerse (el arquitecto agrega la Tarea 3 con su test en rojo).
   **Único reintento permitido:** si el único fallo nuevo es `RecuperacionDeContrasenaEncoladaTest` (mide tiempo real y
   falla con la máquina cargada): primero `cp` de `suite-final.log` a `suite-final-1.log`; después, una vez:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'SUITE_DB=graneros_test SUITE_PRE="migrate --force --env=testing; shield:generate --all --option=permissions --panel=feria --no-interaction --env=testing; db:seed --force --env=testing; db:seed --class=SnapshotSeeder --force --env=testing" /home/cesar/bin/carga-segura fe5122-reintento -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/feria-graneros-filament5122 --colors=never tests/Feature/RecuperacionDeContrasenaEncoladaTest.php > /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/reintento.log 2>&1; l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/feria-graneros-filament5122/.superpowers/minimax/filament-5122/reintento.log | tail -1)"; echo "$l"; echo "$l" | grep -qE "[0-9]+ (passed|warnings?)" && ! echo "$l" | grep -qE "failed|skipped"'`
   Si sale 0: se anota en el informe y se registra otra vez, idéntico, el comando de Final 1. Si sale ≠ 0, o si Final 1
   vuelve a fallar, o si hay cualquier otro fallo nuevo: `bloqueo.md`.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura fe5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 2ccae269127814e28741975ffbd79078a858e9df && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 2ccae269127814e28741975ffbd79078a858e9df v5.12.3 "league/csv"'`
5. Alcance, árbol limpio (incluye que `shield:generate` no tocó `app/Policies/`) y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 2ccae269127814e28741975ffbd79078a858e9df "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 2ccae269127814e28741975ffbd79078a858e9df .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 2ccae269127814e28741975ffbd79078a858e9df .'`
   (6 y 7: regla de los escáneres de las reglas de la ronda 2: salida 1 o 2, sin tocar nada, `bloqueo.md`.)

Informe en `.superpowers/minimax/filament-5122/reporte.md`: commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación.

## Respuesta a la crítica (ronda 2)

- 1 (escáneres): regla exacta en las reglas de la ronda 2; el paréntesis viejo de Final 6 y 7 queda sin efecto (las
  reglas de la ronda 2 mandan sobre cualquier texto anterior). Los escáneres excluyen `vendor/` por sí solos
  (`/usr/local/bin/red-team-fuzzer:45`).
- 2 (solo los 11): `solo-filament.py` en la verificación 2 y en Final 4.
- 3 (livewire en el update): quitado; `solo-filament.py` detecta cualquier otro paquete movido.
- 4 (rojo de tres partes): dos rojos separados, `filament-todos.py` y el piso; `audit-cero.sh` no va en rojo (BASE
  en 5.12.1, sale 0).
- 5 (test inestable y pérdida de tests): reintento único y acotado de `RecuperacionDeContrasenaEncoladaTest`; la suite
  final usa `comparar-completa.sh` (no pasa si pasan menos tests que en BASE).
- 6 (credenciales): receta = `composer-privado.sh`, con `timeout 10` dentro; sin credencial sale 65 y es
  `bloqueo.md`. No se deja una rama sin credencial: `laravel-muni-shared` es privado (`ci.yml:123-125`).
- 7 (`vendor/` en 5.12.2): verificación antes de publicar (`composer show`, lee `installed.json`) y `cmp` de contenido.
- 8 (PHPStan y memoria): **se mantiene** 2G; una salida 137 o 255 sin errores de análisis es de infraestructura:
  `bloqueo.md` por la regla de parada, no un rojo de BASE.
- 9 (lista vacía): ahora es `bloqueo.md` y no se registra ningún rojo.
- 10: `ci.yml:255-424` corregido; nota del archivo de entorno de testing en las reglas.

## Respuesta a la crítica (ronda 3)

- PHPStan: ahora `-d memory_limit=1G --memory-limit=1G`, como el CI; corrige lo dicho en la ronda 2 (el contenedor
  tiene 2 GB y con 2G el kernel podía matar el proceso sin mensaje).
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
  que fija el literal y basta actualizarlo; aquí no hay ninguno que nombre `^5.10` ni `filament/filament` en `tests/`
  (grep del 2026-11-30).
- 1 (escáneres): ver arriba. No se adelantan: la evidencia de `b730012` ya mide el caso de los assets.
- 2 (rojo del piso): paso 1c, con su verde del mismo literal tras el `sed`.
- 3 (reintento): orden completa con la orden SUITE, nombre `fe5122-reintento`, log `reintento.log`, copia previa de
  `suite-final.log` y criterio mecánico de «pasa».
- 4 (`cmp -s` y rutas de `vendor/`): `test -f` de los seis archivos junto a la verificación de `installed.json`;
  `cmp` sin `-s`.
- 5 (credencial): `composer-privado.sh` usa `timeout 10`; si `gh` se cuelga sale 65 y es `bloqueo.md`.
  `carga-segura` pasa `COMPOSER_AUTH` por entorno y no lo registra (`carga-segura:185-186`, leído por la crítica de
  control-acceso y dispositivos en esta ronda).
- 6 (citas de `fillForm`): corregidas (`:159,181,201` y `:123,141,161`), con `relationship()` nombrado.
- 7 (lectores de `composer.json`/lock/`CLAUDE.md`): `grep -rlnE "composer\.(lock|json)|CLAUDE\.md" tests` da 0
  archivos (2026-11-30).
- 8 (deriva): decidida en el Paso 0.

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto). La rama local `bugfix/claude-deps-20261129` (worktree
  `feria-graneros-deps1129`) no se toca ni se borra.
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.22.4 (0.23 es mayor
  en 0.x), `laravel-muni-shared`, subir laravel/framework o livewire, la restricción de `filament/upgrade`.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 7). Excepción: `league/csv` 9.30.1, que arrastra Filament 5.12.3 (decisión del coordinador).
- Código de la aplicación, tests, workflows, `Dockerfile`, `vite`/`npm`, E2E y la prueba de arranque de Redis, salvo
  lo que diga una tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- Crear, leer o editar el archivo de entorno de Laravel; tocar `~/.claude`, el arnés de revisión, `verificar.sh`,
  los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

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
