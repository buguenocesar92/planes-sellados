# Plan filament-5122: Filament 5.12.1 → 5.12.3 (coherencia con el carril de los avisos del 28-nov) — paginaweb-graneros

Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `3c0abf2d594fe9be0ee058bd564221997f3dac7c`**: head del PR #193 (abierto, rama `bugfix/claude-deps-20261129`,
CI verde), que sube Filament a 5.12.1 y ya arregla el guardado de libros con `->integer()` (commit `3c0abf2`).
`develop` sigue en 5.12.0 (`dac34097d2ba4d2b9e286db6af1c34b8d582510d`). Todos los diffs se hacen contra el sha
literal de BASE, nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto). **El PR de esta rama se abre cuando
#193 esté en `develop`** (rebasando o trayendo `develop` en ese momento y repitiendo la verificación final), **o se
apila sobre #193** con base `bugfix/claude-deps-20261129`; lo decide el arquitecto. El repo despliega a producción al
fusionar a `main`. `/home/cesar/Dev/muni/web-graneros` es otro clon del mismo repositorio: no se toca ni tiene plan
aparte.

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
  reproduce (sin la plantilla de entorno del CI, `ci.yml:174-175`: solo pasa las variables que necesita, así que el
  veredicto definitivo es el CI del PR; por eso todo se compara contra `suite-base.log` con el mismo arnés) el job
  `tests` de `.github/workflows/ci.yml:46-261`: MariaDB 11 con base `sistema_test` (`:59-64`,
  `:94-102`), Redis 7 (`:50-57`), `artisan storage:link` (`:180`), `artisan migrate --force` (`:220-221`) y
  `php -d memory_limit=1G ./vendor/bin/pest` (`:254-255`). Toda corrida de `suite.sh` en este plan va con este prefijo
  exacto (en adelante, «entorno de suite»): `env SUITE_PRE="storage:link;migrate --force"`. `storage:link` crea
  `public/storage`, que está ignorado (`.gitignore:8`). `suite.sh` levanta todo en una red docker interna y efímera,
  con entorno por variables; no crea ni lee ningún archivo de entorno. La imagen PHP 8.5 no trae `gitleaks` ni
  `pdftoppm` (el CI los instala, `ci.yml:173`, `:231-252`): los tests que los ejecutan fallan igual en BASE y en el
  final, y `comparar.sh` solo mira fallos **nuevos**.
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
- Plataforma: `composer.json:91-92` fija `config.platform.php = "8.5"`; `install`/`update` usan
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
| muni-graneros/laravel-muni-ui | packages | `v0.21.0` | `v0.21.0` | `0.21.0` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |
| muni-graneros/laravel-muni-shared | packages | `v1.26.0` | `v1.26.0` | — (no depende de filament/*: no se mueve) |
| league/csv | packages | `9.30.0` | `9.30.1` | `9.30.1` (lo arrastra Filament 5.12.3) |

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 3c0abf2d594fe9be0ee058bd564221997f3dac7c v5.12.3 "league/csv"`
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
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 3c0abf2d594fe9be0ee058bd564221997f3dac7c`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Enlace `public/docs/docs`.** Es un enlace simbólico versionado con destino absoluto (`/app/storage/app/public/docs`),
  y el arnés del arquitecto se niega a trabajar con él. Durante el carril el arquitecto lo oculta con
  `/home/cesar/ai-worktrees/dev26/ocultar-enlaces-absolutos.sh <worktree>` (`skip-worktree` y fuera del árbol) y lo
  restaura al terminar con `… restaurar`. El constructor no lo toca, no lo recrea y no lo cuenta como cambio:
  con `skip-worktree`, `git status` no lo lista.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/paginaweb-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/paginaweb-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/`.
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
- `ValidatePanelOrigin` toca el checksum del snapshot. Este repo no tiene tests que armen o validen snapshots del panel
  (grep de `Checksum::`, `memo`, `snapshot` en `tests/`, 2026-11-30); lo cubre la suite completa de Final 1.

**Por qué.** Los 13 avisos de seguridad del 28-nov contra `filament/*` son `>=5.0.0,<5.12.1` y BASE (PR #193) ya está
en 5.12.1: `composer audit --locked` sobre el lock de BASE da **0 avisos** de cualquier paquete (comprobado por el
arquitecto el 2026-11-30 con `audit-cero.sh`: `avisos: 0`, salida 0). Este cambio **no cierra avisos**: sube a
**5.12.2** (último parche) por coherencia con el resto del carril, y sube el piso de `composer.json` de `^5.10` a
`^5.12.2` para que nadie resuelva de nuevo una versión vulnerable (hoy `develop`, en 5.12.0, sí la tiene).

**Prueba en seco** (2026-11-30, en este worktree, con la receta y el mismo subcomando de la Tarea 1 más
`--dry-run --no-install`, sobre el `composer.json` de BASE): `Lock file operations: 0 installs, 11 updates,
0 removals`, solo `filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets,upgrade}`
`v5.12.1 => v5.12.2`; laravel/framework y mockery quedan fijos por ser raíz; livewire, filament-shield,
laravel-permission, muni-ui y muni-mfa no se mueven; `No security vulnerability advisories found`.

**Livewire.** El lock de BASE ya tiene `livewire/livewire` `v4.4.10`: no hace falta tarea para los helpers de snapshot
`memo.route`.

**symfony y league/csv.** El lock de BASE tiene 20 paquetes symfony en la serie 8.2, 5 en la 8.1 y `league/csv 9.30.0`,
y `composer audit --locked` no da **ningún** aviso. Por la regla del carril, el update de `symfony/*` y `league/csv`
**no se corre**. El update de la Tarea 1 usa `--with-dependencies` (no `-W`) y en seco no movió ningún symfony;
`series.py` lo comprueba. Nunca se escribe un `--with='symfony/*:…'` (composer ignora el comodín). Si al construir
`audit-cero.sh` lista avisos de symfony o league/csv, ver Tarea 1 paso 6.

**Delta de Filament 5.12.1 → 5.12.2** (diff de `vendor/filament` entre `rrhh-graneros-deps1129` 5.12.1 y
`laravel-muni-ui-foco-primario` 5.12.2, `diff -rq`, 2026-11-30). Es diminuto; el delta grande de 5.12.1 (regla
`string`, `prohibited`, `callMountedAction`, Login/MFA, RequestPasswordReset, descargas con `AuthenticateDownload`,
inyección de fórmulas en exportaciones, FileUpload) ya entró en BASE con el PR #193, que además arregló libros:
- `schemas/src/Concerns/InteractsWithSchemas.php`: `fillForm()` de los tests aplica junto el arreglo de un campo de
  valor arreglo sin componentes hijos (método `@internal` nuevo `getFieldStatePathHoldingNestedStatePathForTesting`;
  para un `Repeater`/`Builder`, que sí tiene hijos, no cambia nada).
- `forms/dist/components/select.js`, `tables/dist/components/columns/select.js` y
  `support/resources/js/utilities/select.js`: descartan opciones sin etiqueta. Hay que republicar `public/js/filament`.
- Traducciones `ko`. Sin cambios de `composer.json` de los paquetes (mismas dependencias que 5.12.1).

**Barrido del delta en este repo** (arquitecto, 2026-11-30):
- `fillForm` con valor de arreglo: 76 llamadas en `tests/`; con arreglo en
  `tests/Feature/EscaladaAlCrearCuentaTest.php:56,76,94` (`roles`), `tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePanelTest.php:42,73,81`
  (`aviso_puntos`), `tests/Feature/Ferias/FeriaEnVivoBannerYPosicionTest.php:189,197,234,261` (`banner`),
  `tests/Feature/Ferias/FeriaEnVivoPanelTest.php:65` (`fechas_extra`), `tests/Feature/FormulariosEnElPanelTest.php:64`
  (`secciones`), `tests/Feature/Migracion/PanelCrudNoticiaTest.php:29` y `PanelCrudPlanBTest.php:36,61,86`
  (`url_imagen`/`url_archivo`), `tests/Feature/Seguridad/SubidasSinSvgTest.php:118,152`,
  `tests/Feature/SubidaNoConservaExtensionDelClienteTest.php:48` y `tests/Feature/VentanaDeServiciosTest.php:42,79,188`
  (`popup_botones`, `documento`). Son justo los que el cambio de 5.12.2 puede afectar: se corren todos en la Tarea 1
  (verificación 8) antes del commit, además de en la suite final.
- `select.js`: solo navegador; ningún test PHP lo toca.
- Vistas copiadas en `resources/views/vendor/`: solo `html/`, `text/` y `notifications/` (correo de Laravel), ninguna
  de Filament: el delta no las toca.
- Auth: `app/Filament/Pages/Auth/Ingresar.php:50` (Login), `SolicitarRestablecimiento.php:83` (RequestPasswordReset),
  `RestablecerContrasena.php:20` (ResetPassword), `AdminPanelProvider.php:51,64,65`; exportaciones
  (`app/Filament/Exports/*Exporter.php`, 5) y acciones con `->url()` (`NoticiaResource.php:299,310`,
  `OrganizacionsTable.php:48`): todo lo que toca 5.12.1 ya está en BASE con CI verde; 5.12.2 no cambia nada de eso.
- Assets: `public/js/filament/forms/components/select.js` y `public/js/filament/tables/components/columns/select.js`
  de BASE son los de 5.12.1 (sha256 `23215017…` y `a0923768…`, iguales al `dist` de 5.12.1); los de 5.12.2 son
  `8688dca4…` y `e062ace5…`; `filament/app.js` no cambia. Se esperan **exactamente esos dos archivos** en la Tarea 2.
- **Conclusión: el delta no rompe nada conocido en este repo. No hay Tarea 3.** Si la suite final muestra un fallo
  nuevo, el constructor **no** lo corrige: se detiene y lo reporta (ver Final).

Pruebas que leen `composer.lock`/`composer.json` y siguen en verde porque lo que miran queda fijo o se recalcula:
`tests/Unit/PinDeFilamentShieldTest.php` (`:208-215` recalcula el `content-hash` desde `composer.json`: lo deja al día
el propio update), `tests/Unit/MfaVersion1262Test.php`, `tests/Unit/SymfonyMimeVersionTest.php`,
`tests/Unit/PlatformDePhpEnComposerTest.php`, `tests/Unit/DependabotRegistroGitSinRutaTest.php`.
`CLAUDE.md` no declara la versión de parche de Filament (`CLAUDE.md:230`: `filament/filament (FILAMENT) - v5`) y
`README.md:7` dice «Filament 5»: no hay línea que actualizar.

Assets: el CI **falla** si `composer install` republica algo distinto de lo versionado
(`ci.yml:158-165`, `git status --porcelain --untracked-files=all -- public/`), y `post-autoload-dump`
(`composer.json:65-68`) corre `artisan filament:upgrade`. Por eso la Tarea 2 es obligatoria.

Pint: `CLAUDE.md:378` manda `vendor/bin/pint --dirty --format agent`.

**Barrido de `select.js` 5.12.2 (descarta opciones sin etiqueta), arquitecto, 2026-11-30.** 41 `Select`/`SelectColumn`
en `app/Filament`. Las opciones fijas (`->options([...])` y constantes de clase) tienen todas etiqueta literal. Las que
salen de la base: `UserResource.php:103` (`roles.name`, del paquete de permisos), `NoticiaResource.php:135`,
`DepartamentoResource.php:86` y `:199` y `FeriaEnVivoResource.php:69`/`:447-453` (`formularios_embebidos.titulo`,
`string(150)` sin `nullable`, `2026_10_26_171515_create_formularios_embebidos_table.php:29`), `MenuItemResource.php:59`
(`menu_items.titulo`, `string(120)` sin `nullable`, `2026_08_20_190000_crear_menu_items.php:28`),
`ConcejoDocResource.php:76` (`nombre`, `string(150)` sin `nullable`, `2026_08_06_000003_create_documentos_tables.php:42`) y
`OnboardingTourResource.php:66` (`roles.name`). Ninguna etiqueta admite nulo; una cadena vacía no la impide el esquema,
así que queda como pendiente del arquitecto (abajo), sin Tarea 3.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de parche de una dependencia (lock, piso en `composer.json` y dos assets
publicados); no hay código de aplicación que diseñar.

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
   `test "$PWD" = /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1` no vacío), `rm -rf /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/vendor`
   (borra solo las entradas de este directorio). Si falla la primera comprobación, detenerse y reportar.
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh pw5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura pw5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE (puede tener fallos previos; se guarda, no se exige verde):
   `/home/cesar/bin/carga-segura pw5122-suite0 -- env SUITE_PRE="storage:link;migrate --force" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 3c0abf2d594fe9be0ee058bd564221997f3dac7c HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 3c0abf2d594fe9be0ee058bd564221997f3dac7c HEAD | grep -vE "^\.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó: detenerse y reportar con la cola del log).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura pw5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura pw5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`

Barrido de la regla `string` como evidencia, con su salida exacta: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 | cut -d" " -f1 | sort | tr "\n" " ")" = "app/Filament/Resources/Hitos/Schemas/HitoForm.php:65 app/Filament/Resources/NoticiaResource.php:120 "'`
   Las dos líneas son falsos positivos de la heurística: `resumen` es `text` en `hitos` y en `noticias`
   (`2026_08_17_235316_create_hitos_table.php:35`, `2026_08_06_000002_create_publicaciones_tables.php:18`); el `json`
   es de otra tabla (`2026_11_11_000001_crear_ferias_en_vivo.php:79`, `FeriaEnVivo.php:210`). Otra salida: `bloqueo.md`.

Literales del lock de BASE (la tabla de las reglas), antes del update: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/upgrade=v5.12.1 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.21.0 muni-graneros/laravel-muni-mfa=v1.26.2 muni-graneros/laravel-muni-shared=v1.26.0 league/csv=9.30.0'`
Si sale 1: `bloqueo.md`.

## Tarea 1: Filament a 5.12.3 con piso `^5.12.2`, sin saltos mayores

1. **Rojo real, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'`
   Tiene que listar los `filament/*` fuera de `v5.12.3`. `audit-cero.sh` **no** se registra en rojo en este repo:
   BASE ya está en 5.12.1 y no tiene avisos (sale 0). El literal se registra después en verde.
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 | grep -E "^filament/\* fuera de v5\.12\.3: filament/"'`
2. Piso en `composer.json:20`, exactamente esa línea (`        "filament/filament": "^5.10",` → `        "filament/filament": "^5.12.2",`):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.10` en `require-dev`, `composer.json:35`, queda igual;
   su lock sube a 5.12.3 con el `--with` de la receta).
3. Update acotado (receta, literal completo):
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh pw5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=filament/upgrade:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.21.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz (laravel/framework, guzzle, etc.).
4. Instalar lo resuelto :
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh pw5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura pw5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
5. Resultado esperado: el lock cambia solo en los 11 `filament/*` y `league/csv` y en el `content-hash`; ningún paquete fijado
   cambia; ningún salto mayor; ningún symfony cambia de serie. `CLAUDE.md` no se toca (Diagnóstico).
6. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado en este repo).
   - Si lista avisos en `symfony/*` o `league/csv`: detenerse y reportar con la salida (el arquitecto decide las
     restricciones `--with` por serie; en BASE no había ninguno y este plan no las inventa).
   - Si lista avisos en `filament/*` o en otros paquetes: detenerse y reportar.

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 filament/upgrade=v5.12.3 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.21.0 muni-graneros/laravel-muni-mfa=v1.26.2 muni-graneros/laravel-muni-shared=v1.26.0 league/csv=9.30.1'`
1b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` (mismo literal que el rojo)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 3c0abf2d594fe9be0ee058bd564221997f3dac7c && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 3c0abf2d594fe9be0ee058bd564221997f3dac7c v5.12.3 "league/csv"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 3c0abf2d594fe9be0ee058bd564221997f3dac7c -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 3c0abf2d594fe9be0ee058bd564221997f3dac7c -- . | grep -vxE "composer\.json|composer\.lock|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
6. Tests unitarios que leen el lock (sin base de datos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura pw5122-pins -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MfaVersion1262Test.php tests/Unit/SymfonyMimeVersionTest.php tests/Unit/PlatformDePhpEnComposerTest.php tests/Unit/DependabotRegistroGitSinRutaTest.php'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura pw5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
8. Tests con `fillForm` sobre campos de arreglo (el cambio de 5.12.3) y libros (con base de datos; `VentanaDeServiciosTest.php` queda fuera porque ya falla en BASE y lo cubre la suite final por comparación): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/EscaladaAlCrearCuentaTest.php tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePanelTest.php tests/Feature/Ferias/FeriaEnVivoBannerYPosicionTest.php tests/Feature/Ferias/FeriaEnVivoPanelTest.php tests/Feature/FormulariosEnElPanelTest.php tests/Feature/Migracion/PanelCrudNoticiaTest.php tests/Feature/Migracion/PanelCrudPlanBTest.php tests/Feature/Seguridad/SubidasSinSvgTest.php tests/Feature/SubidaNoConservaExtensionDelClienteTest.php tests/Feature/LibrosPanelTest.php && /home/cesar/bin/carga-segura pw5122-fill -- env SUITE_PRE="storage:link;migrate --force" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 --colors=never tests/Feature/EscaladaAlCrearCuentaTest.php tests/Feature/Ferias/FeriaEnVivoAvisoEntradaLibrePanelTest.php tests/Feature/Ferias/FeriaEnVivoBannerYPosicionTest.php tests/Feature/Ferias/FeriaEnVivoPanelTest.php tests/Feature/FormulariosEnElPanelTest.php tests/Feature/Migracion/PanelCrudNoticiaTest.php tests/Feature/Migracion/PanelCrudPlanBTest.php tests/Feature/Seguridad/SubidasSinSvgTest.php tests/Feature/SubidaNoConservaExtensionDelClienteTest.php tests/Feature/LibrosPanelTest.php > /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/pw5122-fill.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/pw5122-fill.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/pw5122-fill.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings?)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`
   Sale 0 si no hay fallos nuevos frente a BASE (`comparar.sh`, por nombre). Fallo nuevo: no corregir,
   `bloqueo.md` (test, cola del log y punto del delta que parece tocarlo) y detenerse.
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'a="$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" && php ./vendor/bin/pint --dirty --format agent && test "$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" = "$a"'`

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 por coherencia con los avisos del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos)" --only -- composer.json composer.lock`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 4: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 3c0abf2d594fe9be0ee058bd564221997f3dac7c -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 5: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 3c0abf2d594fe9be0ee058bd564221997f3dac7c -- . | grep -vxE "composer\.json|composer\.lock|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.3 (commit propio)

1a. `vendor/` en 5.12.3 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.3\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
1b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
1. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura pw5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
2. Listar: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear
     (el control de assets del CI, `ci.yml:158-165`, mira todo `public/`).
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
2. Idempotencia sobre HEAD (lo mismo que exige `ci.yml:158-165`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura pw5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`


Si gitleaks (hook `pre-commit`) marca un `select.js` publicado: `bloqueo.md`; no se edita `.gitleaks.toml`.

Verificaciones de la ronda 2 (tras el commit):
- Verde del rojo de `public/` (lista los cambios, que tienen que ser ninguno), mismo literal: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
- Alcance del diff completo frente a BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 3c0abf2d594fe9be0ee058bd564221997f3dac7c "composer\.json|composer\.lock|public/(js|css|fonts)/filament/.*"'`
- Qué prueba que se republicó: el rojo del paso de listado (había diferencias tras `filament:upgrade`), la
  verificación de `vendor/` en 5.12.2 y la idempotencia sobre HEAD (un segundo `filament:upgrade` no cambia nada):
  juntas dicen que `public/(js|css|fonts)/filament/` es exactamente lo que publica Filament 5.12.2.
- Humo de assets (solo detecta regresión del layout y de los assets de `/vendor/` que pide el panel; **no** prueba la
  republicación, que la prueban el `cmp` y la idempotencia): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/AssetsDelPanelPublicadosTest.php && /home/cesar/bin/carga-segura pw5122-assetsR2 -- env SUITE_PRE="storage:link;migrate --force" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 --colors=never tests/Feature/AssetsDelPanelPublicadosTest.php > /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/assets-r2.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/assets-r2.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/assets-r2.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings?)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`

## Sin Tarea 3 (el delta no rompe nada en este repo)

No hay Tarea 3. Evidencia (Diagnóstico): el delta 5.12.1 → 5.12.2 son `fillForm` de test (todos los usos con arreglo
se corren en la verificación 8 de la Tarea 1), `select.js` (Tarea 2) y traducciones `ko`; el resto del delta de
5.12.1 ya está en BASE con CI verde (PR #193). Regla: si la suite final muestra un fallo nuevo frente a BASE, el
constructor no corrige nada, escribe `bloqueo.md` y se detiene (ver Final).

## Final

Registrar con `final`, en este orden:
1. Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura pw5122-suitef -- env SUITE_PRE="storage:link;migrate --force" /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa-prefijo.sh /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/paginaweb-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos, y detenerse (el arquitecto
   agrega la Tarea 3 con su test en rojo).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura pw5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 3c0abf2d594fe9be0ee058bd564221997f3dac7c && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 3c0abf2d594fe9be0ee058bd564221997f3dac7c v5.12.3 "league/csv"'`
5. Alcance, árbol limpio y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 3c0abf2d594fe9be0ee058bd564221997f3dac7c "composer\.json|composer\.lock|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 3c0abf2d594fe9be0ee058bd564221997f3dac7c .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 3c0abf2d594fe9be0ee058bd564221997f3dac7c .'`
8. Vistas como el CI (`ci.yml:188-189`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura pw5122-views -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan view:cache && /home/cesar/bin/carga-segura pw5122-views2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan view:clear'`
   (si sale ≠ 0, también por entorno: `bloqueo.md` con la salida).
9. Pint completo como el CI (`ci.yml:182-183`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'php ./vendor/bin/pint --test'` (si sale ≠ 0 por
   archivos que este carril no toca: `bloqueo.md`, no se formatea nada).
10. Lista de assets commiteados, para el revisor: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'git -c core.fsmonitor= diff --name-status 3c0abf2d594fe9be0ee058bd564221997f3dac7c HEAD -- public/'`
    El informe la copia y marca como desviación cualquier archivo que no sea uno de los dos `select.js`.

Pendiente del arquitecto, antes de fusionar: mirar el E2E del PR y hacer un humo manual de un `Select` del panel
(uno con opciones de la base, por ejemplo el de formularios embebidos de Noticias).

Informe en `.superpowers/minimax/filament-5122/reporte.md`: commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación (incluidos fallos previos de BASE por
herramientas ausentes en la imagen).


**Cobertura de los assets que semgrep no alcanza** (después de Final 7, con `verificar.sh … final`): `universal-pattern-detector` sale 0 pero avisa «semgrep: Timeout» en tres bundles minificados de terceros (`markdown-editor.js`, `rich-editor.js`, `support.js`, cientos de KB en una línea). No es código del sistema: son los `dist/` que publica Filament 5.12.3 tal cual, instalados desde el `composer.lock` (con su hash de distribución). La cobertura de esos tres archivos es probar que son byte a byte los de `vendor/` (código de terceros de una versión oficial de parche, que es justo lo que se quiere instalar): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'cmp vendor/filament/forms/dist/components/markdown-editor.js public/js/filament/forms/components/markdown-editor.js && cmp vendor/filament/forms/dist/components/rich-editor.js public/js/filament/forms/components/rich-editor.js && cmp vendor/filament/support/dist/index.js public/js/filament/support/support.js'` (sale 0). El aviso de timeout de esos tres archivos, y solo de esos, no es `bloqueo.md`; un timeout en cualquier otro archivo, o un `cmp` distinto de 0, sí.

## Respuesta a la crítica (ronda 2)

- 1 (update no determinista): sin `livewire/livewire`; se conserva `--with-dependencies` con la guarda de
  `solo-filament.py` (otro paquete movido = `bloqueo.md`, sin reintentar).
- 2 (solo los 11): `solo-filament.py` en la verificación 2 y en Final 4.
- 3 (verificación 8 ambigua): compara con `suite-base.log` (`comparar.sh`); el párrafo «Si alguno falla…» se fue.
- 4 (versión de Composer): Paso 0 exige `Composer version 2.11.`.
- 5 (escáneres): regla exacta en las reglas de la ronda 2.
- 6 (parada general): en las reglas de la ronda 2, con el directorio actual fijo en la raíz del worktree. `audit-cero.sh`
  con salida 2 es `bloqueo.md` (sin reintento: el arquitecto mira la red).
- 7 (pasos del CI): Final 8 (`view:cache`/`view:clear`) y Final 9 (`pint --test` completo).
- 8 (paridad con el CI): dicho en las reglas: el veredicto definitivo es el CI del PR.
- 9 (lista de assets): Final 10 la imprime y el informe marca la desviación.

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
  que fija el literal y basta actualizarlo; `grep -rnE "5\.12|\^5\.10" tests .github` (2026-11-30) solo da un comentario de
  `LibrosPanelTest.php:88` y textos ajenos (`MitigacionPhp2ShellTest.php:14`, RUT en `tests/js`): no hay test del piso.
- 1 (`select.js` sin barrido): barrido en el Diagnóstico; ninguna etiqueta que venga de la base admite nulo. El vacío
  queda como pendiente explícito del arquitecto (E2E del PR y humo manual de un `Select`), sin Tarea 3.
- 2 (verificación 8 sin probar): guarda de BASE (`sin-fallos-en-base.sh`) y línea `Tests:` sin
  `failed|skipped|incomplete|risky`.
- 3 (normalizador y herramientas): en el paso 0; además `comparar.sh` ahora falla cerrado si el normalizador falta o
  falla.
- 4 (humo de assets sin prefijo): ahora con `env SUITE_PRE="storage:link;migrate --force"` y dicho que no prueba la
  republicación.
- 5 (re-registro): lista cerrada (4 y 5).
- 6 (serie de PHP): `PHP_VERSION_ID` entre 80400 y 80499.
- 7 (escáneres): ver arriba.
- 8 (gitleaks sobre JS): nota en la Tarea 2: es `bloqueo.md`, no se toca `.gitleaks.toml`.
- 9 (verde del rojo de `public/`): mismo literal tras el commit.
- 10 (`composer show`): `installed.json` con `python3 -I`.
- 11 (`install` redundante): es una comprobación idempotente (no cambia nada si el lock y `vendor/` coinciden).
- 12: literales del lock de BASE con `lock.py` antes del update; `grep` de versiones pegado arriba; `.superpowers/`
  ignorado (paso 0); `carga-segura` pasa `COMPOSER_AUTH` por entorno y no lo registra (`carga-segura:185-186`). Lo de
  `.gitleaks.toml` es ajeno a este carril y se reporta aparte.

## Docker permitido

Este plan necesita Docker solo a través de los ayudantes del carril: `php85-test` y `suite.sh`
(`docker run --rm --network=none`, PHP 8.5 del runtime municipal, para artisan, PHPStan y la suite) y
`composer-privado.sh`. No se levanta, detiene ni borra ningún otro contenedor, imagen ni volumen.

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto, cuando #193 esté en `develop` o apilando sobre #193). El PR #193 y su rama
  `bugfix/claude-deps-20261129` no se tocan.
- El otro clon `/home/cesar/Dev/muni/web-graneros`: no se toca.
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.21.0,
  `laravel-muni-mfa` ≠ 1.26.2, `laravel-muni-shared` ≠ 1.26.0, subir laravel/framework o livewire.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 6). Excepción: `league/csv` 9.30.1, que arrastra Filament 5.12.3 (decisión del coordinador).
- `CLAUDE.md` y `README.md` (no declaran la versión de parche de Filament).
- Código de la aplicación, tests, workflows, `Dockerfile`, `vite`/`npm`, salvo lo que diga una tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- Crear, leer o editar el archivo de entorno de Laravel o su plantilla; tocar `~/.claude`, el arnés de revisión,
  `verificar.sh`, los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

> Ronda 2 (1-dic): en los subconjuntos de humo la cláusula exige `passed` **o** `warnings`. Sin `.env` (el carril no lo crea, `suite.sh` pasa el entorno con `-e`), phpdotenv deja un warning y pest cuenta los tests de `Feature` como «warnings», no «passed» (medido en `suite-base.log`). Siguen exigidos: sin fallos nuevos frente a BASE y ningún `failed|skipped|incomplete|risky`.

> Ronda 4 (1-dic, arquitecto): `filament/upgrade` (require-dev `^5.10`, sin `--with`) resolvió **v5.12.4**, publicada
> después de escribir el plan, y la corrida anterior se detuvo bien en `bloqueo.md` (archivado como
> `bloqueo-ronda3-upgrade-5124.md`). Defecto del plan: la receta del update ahora fija `--with=filament/upgrade:5.12.3`
> (restricción temporal de esa corrida; `composer.json` sigue con `^5.10`), así que salen 12 operaciones: los 11
> `filament/*` a v5.12.3 y `league/csv` a 9.30.1. Además, la cláusula de los humos acepta `warning` en singular
> (`warnings?`): con un solo test Pest escribe `1 warning`. **Estado de partida:** el arquitecto restauró
> `composer.json` y `composer.lock` a BASE con `git checkout`; `vendor/` quedó con lo resuelto antes (el update y el
> install de la Tarea 1 lo dejan en lo correcto). El Paso 0 y los rojos de la Tarea 1 ya están registrados en
> `verificacion.txt`: **no se repiten**; se sigue desde el paso 2 de la Tarea 1 (el `sed` del piso).

> Ronda 4, también: el rojo de `filament-todos.py` registrado sin `--rojo` tras el update (`verificacion.txt:40`)
> queda superado al registrar la verificación 1b, que es ese mismo literal, en verde tras el update corregido.
> Se agregó en Final la «Cobertura de los assets que semgrep no alcanza» (semgrep agota su tiempo en tres bundles
> minificados de Filament en otros carriles) y el plan declara `## Docker permitido`.

> **Ronda 4b (1-dic, arquitecto), tras el `bloqueo.md` de la verificación 8.** Defecto del plan:
> `tests/Feature/VentanaDeServiciosTest.php` ya falla en BASE (2 tests en `suite-base.log`), y `sin-fallos-en-base.sh`
> falla cerrado si un archivo del humo ya fallaba, así que el literal no podía salir 0 nunca. Se quitó de la
> verificación 8 (de las dos listas); el Diagnóstico lo sigue citando y la suite final (Final 1) lo compara contra BASE
> por nombre. El bloqueo quedó archivado como `bloqueo-ronda4-ventana-en-base.md`. Como el rojo del literal viejo (salida
> 2) quedaba permanente en la compuerta, el arquitecto archivó el `verificacion.txt` completo en
> `.superpowers/minimax/filament-5122/archivo-r4/verificacion.txt` (ahí quedan el Paso 0, los rojos de TDD y las
> verificaciones 1–7 y 9 en verde). **No se toca `verificacion.txt` salvo con `verificar.sh`.**
> **Estado de partida:** `composer.json` y `composer.lock` ya actualizados (12 cambios, correctos), **sin commit**;
> `vendor/` en el lock nuevo. **Qué hacer:** no repetir el Paso 0, los `--rojo` ni el update; registrar con
> `verificar.sh` la Tarea 1 verificaciones 1, 1b, 2, 3, 4, 5, 6, 7, 8 (literal nuevo) y 9; hacer el commit de la
> Tarea 1 y seguir el plan desde ahí (lo de «tras el commit», Tarea 2 completa y Final con la «Cobertura»).

> **Ronda 4c (1-dic, arquitecto), tras el `bloqueo.md` de Final 1.** Falso positivo del comparador, comprobado por el
> arquitecto: BASE y final dan los mismos totales (`102 failed, 2161 warnings, 3 skipped, 183 passed`) y la misma lista
> de fallos; solo cambia que Pest truncó con «…» un nombre en la final (`suite-final.log:174`) al imprimir la columna
> de duración, que en BASE (`suite-base.log:174`) sale completo. Final 1 ahora usa
> `comparar-completa-prefijo.sh` (nuevo, del arquitecto; los ayudantes existentes no se tocaron): igual que
> `comparar-completa.sh`, pero un fallo que termina en «…» no cuenta como nuevo si es prefijo de un fallo de BASE, y
> además exige no tener más fallos que BASE. Probado sobre los dos logs (sale 0) y con un nombre truncado inventado
> (sale 1). Bloqueo archivado como `bloqueo-ronda4-nombre-truncado.md`. El rojo del literal viejo de Final 1 quedaba
> permanente: el `verificacion.txt` se archivó en `archivo-r4b/verificacion.txt` (ahí está todo lo registrado en esta
> ronda, con las Tareas 1 y 2 en verde). **No se toca `verificacion.txt` salvo con `verificar.sh`.**
> **Qué hacer:** no se cambia código ni se hace ningún commit (HEAD = `65b6a9b`, árbol limpio). Se registran con
> `verificar.sh`, sobre el HEAD actual y con los literales exactos: Tarea 1 verificaciones 1, 1b, 2, 3, 4, 6, 7, 8 y 9;
> Tarea 2 verificaciones 1 y 2, «Verde del rojo de `public/`», «Contenido republicado», «Alcance del diff completo» y la
> lista de assets de la Tarea 2 si la hay; Final 1 (literal nuevo) a 10 y la «Cobertura de los assets que semgrep no
> alcanza»; luego `reporte.md`. **No se repiten:** el Paso 0, los `--rojo`, la 1a/1b de la Tarea 2 ni la verificación 5
> de la Tarea 1 (alcance válido solo antes del commit de la Tarea 2).

PLAN_LISTO
