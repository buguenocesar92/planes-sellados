# Plan filament-5122: comprobar laravel-panel-base contra Filament 5.12.3 y symfony 8.1 parchado — laravel-panel-base

Worktree `/home/cesar/ai-worktrees/laravel-panel-base-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `86fe72633612b1b7d0d72a2062ab05372c81daef`** (`origin/develop` al 2026-11-30, traído por SSH desde
`git@github-graneros:muni-graneros/laravel-panel-base.git`).
**Solo local, sin cambios de código:** el único archivo versionado que cambia es `CHANGELOG.md` (Tarea 3, un commit
local que deja constancia de la compatibilidad comprobada). Sin push, PR ni CI (los hace el arquitecto).

## Reglas comunes

- Ayudantes del carril en `/home/cesar/ai-worktrees/_planes/filament-5122/` (probados por el arquitecto; no se editan).
  En los comandos van con la ruta literal.
- Todo comando pesado (composer install/update, pest, phpstan) va por `/home/cesar/bin/carga-segura <nombre> -- <cmd>`,
  de a uno. Prohibido tocar `CARGA_MAX_*` o cualquier variable de cupo de `carga-segura`.
- PHP: pest y phpstan con `/home/cesar/ai-worktrees/_planes/filament-5122/php85-test` (PHP 8.5 del runtime municipal,
  sin red). Composer con el PHP del host: `php /home/cesar/ai-worktrees/dev26/composer/composer.phar`. Pint con el PHP
  del host (`php ./vendor/bin/pint`).
- Este paquete no tiene dependencias privadas: composer **no** necesita credenciales; no se usa `COMPOSER_AUTH`.
  Prohibido `composer config`, `composer diagnose` y `auth.json`.
- Ningún comando nombra el archivo de entorno de Laravel (este paquete no lo usa: pruebas con Testbench).
- Cada verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 <N|final> [--rojo] '<cmd>'`.
- Todo `git` con `-c core.fsmonitor=`.

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Sesiones** (`CLAUDE.md:27-30` del repo): primer paso de todo, `/home/cesar/Dev/scripts/sesion estado /home/cesar/ai-worktrees/laravel-panel-base-filament5122` y
  `/home/cesar/Dev/scripts/sesion tomar /home/cesar/ai-worktrees/laravel-panel-base-filament5122 "filament-5122: compatibilidad con Filament 5.12.2"`; último paso (también tras escribir `bloqueo.md`),
  `/home/cesar/Dev/scripts/sesion soltar /home/cesar/ai-worktrees/laravel-panel-base-filament5122`.
- **Directorio.** Todo comando corre con el directorio actual en `/home/cesar/ai-worktrees/laravel-panel-base-filament5122` (`cd` al empezar, no se cambia):
  `php85-test` monta `$PWD`.
- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2, composer que no resuelve, una versión distinta de la esperada, un hook
  que corta el commit, un tiempo agotado esperando a `carga-segura`: se lanza con el tiempo máximo o en segundo plano y
  no se relanza encima) se trata igual: no se corrige nada, no se reintenta con otros flags ni `--with` adicionales, no
  se editan los ayudantes; se escribe `/home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene.
- **Rojo válido.** El rojo de la Tarea 1 cuenta solo si `audit-cero.sh` sale **1** con avisos listados; salida 2 (sin
  red, sin `php` o sin JSON) no vale: `bloqueo.md`.
- **Hook `pre-commit`** (`.githooks/`): corre gitleaks sobre lo preparado. Prohibido `--no-verify`/`-n`; si corta,
  `bloqueo.md`.
- **Logs** con ruta absoluta bajo `/home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/`.
- **Paridad con el CI.** El CI instala sin lock (`ci.yml:45`: hoy symfony 8.2) y su matriz incluye PHP 8.3 y 8.4
  (`ci.yml:30`). Este plan prueba pest, PHPStan y Pint sobre el lock de la Tarea 1 en PHP 8.5; el informe dice que no
  cubre lo que resuelve el CI (symfony 8.2; PHP 8.3 y 8.4).

## Diagnóstico

**Lock de la ronda 5 (decisión del coordinador, 1-dic).** Con 5.12.3 el update además deja `league/csv` 9.30.1, los
`symfony/{deprecation,event-dispatcher,service,translation}-contracts` 3.7 → 3.8.1 y `symfony/polyfill-php85` 1.43.0 →
1.44.0 (`archivo-5123b/bloqueo.md`). Se aceptan (últimas versiones; mismo mayor, dependencias transitivas) y el
update los fija con `--with` exactos. `series.py` marcaba los contracts como «cambio de serie symfony»: el ayudante
ahora aplica esa regla solo a los componentes symfony 8.x (los que fija `with-symfony-serie.py`); contracts (3.x) y
polyfills (1.x) siguen sin poder bajar ni cambiar de mayor. Este plan no usa `solo-filament.py` (el update del
paquete mueve 58 paquetes a propósito); si hiciera falta, el ayudante admite `--base-file <composer.lock.base>`.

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
- `ValidatePanelOrigin` toca el checksum del snapshot. Este repo no tiene tests que armen o validen snapshots del panel
  (grep de `Checksum::`, `memo`, `snapshot` en `tests/`, 2026-11-30); lo cubre la suite completa de la Tarea 2.

- Es un **paquete**, no una app: `composer.json` (BASE) pide `"filament/filament": "^5.10"`,
  `"bezhansalleh/filament-shield": "^4.3"`, `"illuminate/support": "^12.0|^13.0"` y `"php": "^8.3"`.
  `composer.lock` **no se versiona** (`.gitignore:2`). La restricción `^5.10` ya admite 5.12.2.
- CI (`.github/workflows/ci.yml`): el job `tests` corre `composer install` **sin lock** (resuelve lo último:
  hoy Filament 5.12.2 y symfony 8.2), luego `composer test`, `composer stan`, `vendor/bin/pint --test` y
  `composer audit --no-dev --format=plain` (bloqueante). El job `lowest` corre
  `composer update --prefer-lowest --prefer-stable` y solo Pest: valida el piso `^5.10` a propósito.
- Por instrucción del coordinador (2026-11-30) **no se sube el piso** de Filament en `require` (los paquetes de
  acceso y mfa también se quedan en `^5.10`): subirlo obligaría a todos los consumidores y vaciaría el sentido del job
  `lowest`. Tampoco se agrega `filament/filament` a `require-dev`: el job `lowest` pasaría a probar 5.12.2 en vez del
  piso. **Conclusión: no hay cambio versionado que hacer en este repo.** Lo que sí hay que hacer es comprobar que el
  paquete funciona con lo que van a tener los consumidores (Filament 5.12.2, symfony 8.1 parchado, league/csv 9.30).
- El lock **local** del checkout principal (`/home/cesar/Dev/muni/laravel-panel-base/composer.lock`, sin versionar) está
  viejo: Filament `v5.10.3`, laravel `v13.38.0`, livewire `v4.4.8`, symfony `http-kernel v8.1.9`, `routing v8.1.9`,
  `mailer v8.1.7`, `html-sanitizer v8.1.8`, `league/csv 9.28.0`. `composer audit --locked` sobre él da avisos en
  `filament/{actions,filament,forms,notifications,schemas,support,tables}`, `laravel/framework`, `league/csv`,
  `symfony/{html-sanitizer,http-foundation,http-kernel,mailer,routing,yaml}` (comprobado el 2026-11-30). Ese archivo
  **no se toca** (es del checkout principal); el plan trabaja sobre una copia en el worktree.
- **Prueba en seco** (2026-11-30, sobre una copia de ese lock, comando de la Tarea 1 con `--dry-run`):
  - Con `--with='symfony/*:8.1.*'` composer **ignora el comodín** y sube los 18 symfony 8.1 a `v8.2.0`. No sirve.
  - Con un `--with=<paquete>:8.1.*` por cada symfony 8.x (los genera
    `/home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py`): 58 updates; `filament/filament v5.10.3 =>
    v5.12.3`, `laravel/framework v13.38.0 => v13.44.1`, `league/csv 9.28.0 => 9.30.0`, `symfony/http-kernel v8.1.9 =>
    v8.1.13`, `html-sanitizer v8.1.8 => v8.1.13`, `yaml v8.1.9 => v8.1.13`, `console`, `mailer` y `routing => v8.1.12`,
    `guzzlehttp/guzzle 8.3.0 => 8.6.0` (misma mayor); ningún symfony en 8.2; `No security vulnerability advisories found`.
- Livewire queda en `v4.4.10`: los tests de este paquete no arman snapshots a mano (`grep -rnE "\[.memo.\]|memo\.route|Checksum::generate" tests/`
  vacío en BASE; las únicas apariciones de «memo» son `:memory:` de sqlite en `tests/TestCase.php:31,40`; se repite
  como verificación), así que el 404 de `PersistentMiddleware` de 4.4.10 no aplica.
- Delta de Filament 5.10.3 → 5.12.2 relevante para el paquete: regla `string` en campos de texto, re-verificación de
  acciones montadas (visibilidad, autorización, registro aún en la consulta), campos ocultos fuera del estado
  deshidratado y JS/CSS compilados nuevos. El paquete define widgets, una página `Escritorio`, acciones de papelera
  (`src/Papelera/BorrarConMotivo.php`, `RestaurarConBitacora.php`, `FiltroPapelera.php`, `MotivoSinDatosPersonales.php`)
  y CSS propio (`CssDelPaqueteTest`); no publica assets de Filament (no tiene `public/`), así que **no hay tarea de
  `filament:assets`**. Lo cubren `PapeleraConBitacoraTest`, `PermisosPorWidgetTest`, `EscritorioTest` y el resto de
  la suite.

## Patrones de diseño (Refactoring Guru)

No. Razón: no se escribe código; es una comprobación de compatibilidad del paquete con dependencias actualizadas.

## Paso 0: lock de partida y líneas base (no se commitea)

**Estado de partida (ronda 4):** los archivos versionados que tocó la corrida anterior se restauraron con
`git checkout -- <rutas>` y sus `bloqueo.md` y `verificacion.txt` están en `archivo-5123/` (rondas 5.12.2) y `archivo-5123b/` (5.12.3). `vendor/` quedó en 5.12.3:
no se borra; el install del Paso 0 sobre el lock de BASE lo vuelve a BASE antes de las líneas base, y el update de
la Tarea 1 lo lleva a 5.12.3.

0. **Antes de cualquier otro comando**, herramientas (PHP del host 8.4.x ≥ 8.4.1, Composer 2.11, normalizador,
   `carga-segura`, imagen y `pdo_sqlite`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php -r "exit(PHP_VERSION_ID >= 80401 && PHP_VERSION_ID < 80500 ? 0 : 1);" && php -v && php /home/cesar/ai-worktrees/dev26/composer/composer.phar --version | grep -E "^Composer version 2\.11\." && test -s /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh && test -x /home/cesar/bin/carga-segura && docker image inspect seguridad-graneros-app:php2shell-8.5.12 > /dev/null && /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -m | grep -qi "^pdo_sqlite$"'`
   Si sale ≠ 0: `bloqueo.md`.
1. Worktree correcto: `test "$PWD" = /home/cesar/ai-worktrees/laravel-panel-base-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/laravel-panel-base-filament5122`.
   - Si **no** existe `/home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base` (primera vez): `test ! -e composer.lock && test ! -e vendor` y copiar el
     lock local (solo lectura del origen) y su copia de base:
     `cp /home/cesar/Dev/muni/laravel-panel-base/composer.lock composer.lock && cp composer.lock /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base`
   - Si ya existe (reintento): `cp /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base composer.lock` y seguir.
1b. Lock de partida, el que midió el arquitecto el 2026-11-30, comprobado antes del install: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base filament/filament=v5.10.3 livewire/livewire=v4.4.8 league/csv=9.28.0 laravel/framework=v13.38.0 && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base | tr " " "\n" | grep -cE "^--with=symfony/[a-z0-9-]+:8\.1\.\*$")" = 18 && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base | wc -w)" = 18'`
2. `/home/cesar/bin/carga-segura pb5122-install0 -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-progress --prefer-dist --ignore-platform-req='ext-*'`
3. Línea base de la suite sobre el lock viejo (se guarda; se exige abajo que no tenga fallos):
   `/home/cesar/bin/carga-segura pb5122-test0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never > /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; echo "PEST_EXIT=$?" >> /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log`

Verificación (registrada con `verificar.sh … 1`, antes del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log && grep -qx "PEST_EXIT=0" /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log && test -z "$(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log)" && git -c core.fsmonitor= check-ignore -q composer.lock && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'`
   (si la suite de BASE ya tiene fallos: `bloqueo.md` con ellos; el objetivo es «funciona», no «no empeora»).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '! grep -rnE "\[.memo.\]|memo\.route|Checksum::generate" tests/'`

## Tarea 1: lock local a Filament 5.12.3, symfony 8.1 parchado y league/csv 9.30.1, con cero avisos

1. **Rojo, mecánico:** registrado en verde y una sola vez, antes del update: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'o="$(bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh)"; rc=$?; echo "$o"; test $rc -eq 1 && echo "$o" | grep -qE "filament/\*: \[.+\]"'`
   (`audit-cero.sh` tiene que salir **1** con avisos de `filament/*`; la salida 2 —no auditó— hace fallar esta
   verificación).
2. Update acotado, **una sola orden** (los `--with` de symfony se calculan dentro, sobre el lock de partida, y se
   cuentan: 18, todos 8.1; `set -f` evita que el shell expanda `8.1.*`; el subshell devuelve el código de composer):
   `( set -f; test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | wc -w)" = 18 && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | tr " " "\n" | grep -cE "^--with=symfony/[a-z0-9-]+:8\.1\.\*$")" = 18 && /home/cesar/bin/carga-segura pb5122-update -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar update 'filament/*' --with=filament/filament:5.12.3 --with=league/csv:9.30.1 --with=symfony/deprecation-contracts:3.8.1 --with=symfony/event-dispatcher-contracts:3.8.1 --with=symfony/service-contracts:3.8.1 --with=symfony/translation-contracts:3.8.1 --with=symfony/polyfill-php85:1.44.0 livewire/livewire 'symfony/*' league/csv laravel/framework -W $(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock) --no-interaction --no-progress --ignore-platform-req='ext-*' )`
   `composer.json` no se toca. Aquí sí se nombran `livewire/livewire`, `symfony/*`, `league/csv` y `laravel/framework`
   con `-W`: es un lock local de prueba (no versionado) que tiene que quedar como el de un consumidor parchado.
3. Resultado esperado: el de la prueba en seco del Diagnóstico. Si composer no resuelve, algún paquete sube de mayor,
   algún symfony pasa a 8.2 o alguna versión de la verificación 1 difiere: `bloqueo.md` (regla de parada).

Verificación (con `verificar.sh … 1`, en verde):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 league/csv=9.30.1 livewire/livewire=v4.4.10'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'git -c core.fsmonitor= diff --quiet 86fe72633612b1b7d0d72a2062ab05372c81daef -- . ":!.superpowers" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"'`

Sin commit: `composer.lock` está en `.gitignore:2`.

## Tarea 2: el paquete pasa pest, PHPStan y Pint sobre el lock de la Tarea 1 (PHP 8.5)

No reproduce el CI entero (ver «Paridad con el CI»). No se corrige nada: todo rojo es `bloqueo.md`.

**Excepción medida (ronda 1, `bloqueo.md`):** `tests/PluginTest.php:27-33` lee por reflexión la propiedad protegida
`Panel::$renderHooks`. Desde Filament v5.12.0 `HasRenderHooks::renderHook()` guarda `['hook' => Closure, 'scopes' => [...]]`
en vez de `[$scope][] = Closure`, así que `flatten()` entrega también el nombre de scope (`''`) y el
`map(fn (Closure $hook) …)` revienta con `TypeError`. El paquete en runtime no está afectado (la firma pública
`renderHook()` no cambió). Antes de las verificaciones de abajo:

a. Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo '/home/cesar/bin/carga-segura pb5122-plugin -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/PluginTest.php'` (sale **distinto de 0** —Pest da **2** cuando el fallo es un error como este `TypeError`, y 1 si fuera una aserción; los dos valen como rojo aquí— y la salida muestra `TypeError` en `tests/PluginTest.php:32` sobre el lock de la Tarea 1; cualquier otro motivo de fallo es `bloqueo.md`).
b. En `tests/PluginTest.php`, entre `->flatten()` y `->map(fn (Closure $hook): string => (string) $hook())`, insertar
   exactamente esta línea (misma sangría que `->flatten()`):
   ```php
        ->filter(fn (mixed $hook): bool => $hook instanceof Closure)
   ```
   Sirve con las dos estructuras (en 5.10/5.11 `flatten()` ya devolvía solo `Closure`). No tocar nada más del archivo.
c. Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura pb5122-plugin -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/PluginTest.php'`
d. Commit: `git -c core.fsmonitor= commit -m "test: lee los render hooks con la estructura de Filament 5.12" --only -- tests/PluginTest.php`

Verificación (con `verificar.sh … 2`):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura pb5122-test1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never > /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; echo "PEST_EXIT=$?" >> /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-final.log; grep -qx "PEST_EXIT=0" /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-final.log && bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-final.log && test -z "$(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/suite-final.log)"'`
   (sin ningún fallo y sin perder tests que pasan frente a la base).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura pb5122-stan -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'php ./vendor/bin/pint --test'`

## Tarea 3: constancia en `CHANGELOG.md`

Sin un cambio versionado, `revisar` no puede cerrar el carril (`claude-arquitecto.sh` arma `cambiados.txt` con
`git diff --name-only <base>` y, vacío, responde CAMBIOS). La constancia es útil para los consumidores: dice con qué
versiones se probó el paquete sin tocar su piso.

1. Insertar, justo antes de la línea `## [0.3.0] - 2026-10-16`, este bloque exacto (con una línea en blanco después):
   ```
   ## [Sin publicar]

   ### Comprobado

   - Compatible con Filament 5.12.3 (corrige los avisos de seguridad de Filament anteriores a 5.12.1), symfony 8.1 parchado y league/csv 9.30.1: pest y PHPStan pasan en PHP 8.5 y Pint con el PHP del host, sobre un lock con esas versiones. El piso sigue en `^5.10` (lo valida el job `lowest`); no cubre lo que resuelve el CI sin lock (symfony 8.2; PHP 8.3 y 8.4).
   ```
   Con: `python3 -I -c "import pathlib;p=pathlib.Path(\"CHANGELOG.md\");t=p.read_text();a=\"## [0.3.0] - 2026-10-16\";b=\"## [Sin publicar]\n\n### Comprobado\n\n- Compatible con Filament 5.12.3 (corrige los avisos de seguridad de Filament anteriores a 5.12.1), symfony 8.1 parchado y league/csv 9.30.1: pest y PHPStan pasan en PHP 8.5 y Pint con el PHP del host, sobre un lock con esas versiones. El piso sigue en \`^5.10\` (lo valida el job \`lowest\`); no cubre lo que resuelve el CI sin lock (symfony 8.2; PHP 8.3 y 8.4).\n\n\";assert t.count(a)==1;p.write_text(t.replace(a,b+a))"`
2. Commit: `git -c core.fsmonitor= commit -m "docs: compatibilidad comprobada con Filament 5.12.3, symfony 8.1 parchado y league/csv 9.30" --only -- CHANGELOG.md`

Verificación (en verde, tras el commit):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 3 'test "$(git -c core.fsmonitor= diff --numstat 86fe72633612b1b7d0d72a2062ab05372c81daef -- CHANGELOG.md)" = "$(printf "6\t0\tCHANGELOG.md")" && grep -qxF "## [Sin publicar]" CHANGELOG.md && bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 86fe72633612b1b7d0d72a2062ab05372c81daef "CHANGELOG\.md|tests/PluginTest\.php"'`

## Final

1. Criterio de cierre, cero avisos de cualquier paquete: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py /home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/composer.lock.base'`
3. Solo cambiaron `CHANGELOG.md` y `tests/PluginTest.php` (dos commits): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 86fe72633612b1b7d0d72a2062ab05372c81daef "CHANGELOG\.md|tests/PluginTest\.php" && test "$(git -c core.fsmonitor= rev-list --count 86fe72633612b1b7d0d72a2062ab05372c81daef..HEAD)" = 2'`

4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 86fe72633612b1b7d0d72a2062ab05372c81daef .'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 86fe72633612b1b7d0d72a2062ab05372c81daef .'`

Los escáneres entran porque ahora cambia un `.php` (`comprobar-entrega.sh`, regla 5).

Informe en `/home/cesar/ai-worktrees/laravel-panel-base-filament5122/.superpowers/minimax/filament-5122/reporte.md`: líneas `Tests:` de base y final, salida de `audit-cero.sh` y de `series.py`, la
línea de paridad con el CI y la recomendación de llevar el lock local del checkout principal a este mismo resultado
(lo decide César; este plan no lo toca).

## Respuesta a la crítica (ronda 2)

- 1 (`revisar` sale 2 sin diff): Tarea 3, un commit local de `CHANGELOG.md` con la compatibilidad comprobada.
- 2 (rojo sin avisos): regla de rojo válido (salida 1; la 2 es `bloqueo.md`).
- 3 (lock de partida): verificación 3 del Paso 0 con los literales medidos hoy y el conteo de 18 symfony en 8.1.
- 4 (Paso 0 re-ejecutable): el paso 1 restaura desde `composer.lock.base` si ya existe.
- 5 (`comparar.sh` aprueba fallos): la base tiene que estar sin fallos y la final también; `comparar-completa.sh`
  exige además no perder tests que pasan.
- 6 (PHP del host): `version_compare` ≥ 8.4.1 en el Paso 0 (hoy `php` es 8.4.28; la prueba en seco se hizo con él).
- 7 (escáneres): quitados, con la razón escrita en Final.
- 8 (paridad con el CI): reescrito; el informe lo dice.
- 9 (supuestos externos): `pdo_sqlite` en la imagen y Composer 2.11 en el Paso 0.
- 10 (versiones sin parada): regla de parada general.
- 11 (sesiones): primer y último paso.
- 12 (rótulo del Paso 0): **se mantiene** `1`: la compuerta lo admite y así el Paso 0 y la Tarea 1 comparten el
  número que exige su bloque verde; no cambia nada operativo.

## Respuesta a la crítica (ronda 3)

- 1 (`audit-cero.sh` sin auditar): el ayudante ahora falla cerrado: sale 2 sin JSON, sin la clave `advisories` o con un
  código de composer distinto de 0/1 (probado: sin lock sale 2; con el lock de dispositivos sale 1 y lista 13 avisos).
- 2 (`$WS`): una sola orden en subshell con `set -f`; probada en seco con el lock de partida (18 `--with`).
- 3 (rojo no mecánico): reemplazado por una verificación verde que exige salida 1 y avisos de `filament/*`.
- 4 (código de Pest): `PEST_EXIT=$?` al log y `grep -qx "PEST_EXIT=0"` en la base y en la final.
- 5 (orden del Paso 0): herramientas en el paso 0 y el lock de partida justo después del `cp`. Si `install` rechaza
  el lock con avisos: `bloqueo.md` sin flags nuevos.
- 6: `sesion soltar` también tras `bloqueo.md`; tiempo agotado de `carga-segura` en la parada general; el CHANGELOG dice
  «pest y PHPStan en PHP 8.5 y Pint con el PHP del host» y no cita una fecha sin verificar.

## Fuera de alcance

- Cambiar `composer.json` (piso de Filament, filament-shield, require-dev) o el CI (job `lowest`).
- El `composer.lock` y el `vendor/` del checkout principal `/home/cesar/Dev/muni/laravel-panel-base` (solo se lee el lock).
- Push, PR, tag o release del paquete (solo los dos commits locales del plan).
- Corregir fallos de la suite (salvo la línea de `tests/PluginTest.php` de la Tarea 2): si aparece otro, `bloqueo.md`.
- Tocar `~/.claude`, el arnés, `verificar.sh`, los ayudantes del carril o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

> Ronda 4 (1-dic, arquitecto): el rojo de la Tarea 2 (`verificacion.txt:209`) salió **2**, no 1, porque Pest
> devuelve 2 ante un error (`TypeError`) y 1 ante una aserción fallida. El motivo es exactamente el previsto (TypeError
> en `tests/PluginTest.php:32`), así que es un defecto del literal del plan, no del cambio: el paso a ahora acepta
> cualquier salida distinta de 0 con ese `TypeError`. No cambia ningún comando ni el código. El constructor no rehace
> nada: el rojo (exit 2) y el verde ya están registrados; solo confirma que el árbol está limpio.

PLAN_LISTO
