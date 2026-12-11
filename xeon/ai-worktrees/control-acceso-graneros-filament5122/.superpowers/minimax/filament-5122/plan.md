# Plan filament-5122: Filament 5.12.0 → 5.12.3 por los avisos de seguridad del 28-nov — control-acceso-graneros

> **Ronda 4 (1-dic): antes de nada, leer la nota «Ronda 4» al final del plan; manda sobre todo lo demás.**

Worktree `/home/cesar/ai-worktrees/control-acceso-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `1df6e934edbf6c3dff28a0adf61f4c5242732079`** (`origin/develop` al 2026-11-30, traído por SSH desde
`git@github-graneros:muni-graneros/control-acceso-graneros.git`). Todos los diffs se hacen contra ese sha literal,
nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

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
  reproduce el job `tests` de `.github/workflows/ci.yml:44-132` (MariaDB 11 con base `sistema_test`, Redis 7,
  `artisan migrate --force` y `php -d memory_limit=1G ./vendor/bin/pest`) en una red docker interna y efímera, con
  entorno por variables. No crea ni lee ningún archivo de entorno.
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
- Plataforma: `composer.json` fija `config.platform.php = "8.5"`; `install`/`update` usan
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
| filament/* (10 paquetes) | packages | `v5.12.0` | `v5.12.3` | — |
| filament/upgrade | packages-dev | `v5.12.0` | `v5.12.3` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — (raíz: `--with-dependencies` no la toca) |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` |
| muni-graneros/laravel-muni-ui | packages | `v0.22.2` | `v0.22.2` | `0.22.2` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 v5.12.3 "league/csv"`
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
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 1df6e934edbf6c3dff28a0adf61f4c5242732079`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/control-acceso-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/control-acceso-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/`.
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

**Por qué.** Desde el 28-nov `composer audit --locked` sobre el lock de BASE da 13 avisos contra `filament/*`
`>=5.0.0,<5.12.1` (comprobado por el arquitecto el 2026-11-30): bypass de autorización de acciones montadas
(actions/schemas/tables), atributos pivot ocultos expuestos en el estado del UI (actions/forms/tables), XSS y
adjuntos privados del RichEditor (forms), enumeración de correos con entrada malformada en el login y verificación
de correo en cola (filament), inyección de fórmulas en exportaciones (actions), agotamiento por payload de
notificaciones (notifications) e inyección de CSS por paleta de colores (support). Se cierran con 5.12.1; se sube a
**5.12.2** (último parche) y el piso de `composer.json` pasa de `^5.10` a `^5.12.2` para que nadie resuelva de nuevo
una versión vulnerable.

**Prueba en seco** (2026-11-30, comando exacto de la Tarea 1 con `--dry-run --no-install`, sobre una copia de
`composer.json` ya con el piso `^5.12.2` y del lock de BASE): `0 installs, 11 updates, 0 removals`, solo los 11
`filament/*` `v5.12.0 => v5.12.2`; livewire, laravel, symfony, filament-shield, laravel-permission, muni-ui y muni-mfa
no se mueven; `No security vulnerability advisories found`.

**symfony y league/csv.** El lock de BASE tiene 23 paquetes symfony en la serie 8.2, 2 en la 8.1 y
`league/csv 9.30.0`, y `composer audit --locked` no da **ningún** aviso fuera de `filament/*` (comprobado el
2026-11-30). Por la regla del carril, el update de `symfony/*` y `league/csv` **no se corre** en este repo. Si al
construir `audit-cero.sh` lista avisos de symfony o league/csv, ver Tarea 1 paso 7.

**Livewire.** BASE ya está en `v4.4.10` (el 404 de `PersistentMiddleware.php:195` por `memo.route` ya rige) y
`tests/` no arma snapshots a mano (`grep -rlE "\[.memo.\]|memo\.route|Checksum::generate" tests/` vacío): no hay tarea.

**Delta de Filament 5.12.0 → 5.12.2 que puede romper a un adoptante** (diff de `vendor/filament` entre
`rrhh-graneros-deps` 5.12.0, `rrhh-graneros-deps1129` 5.12.1 y `laravel-muni-ui-foco-primario` 5.12.2):
- 5.12.1 agrega la regla `string` a `TextInput` no numérico (`forms/src/Components/TextInput.php` `setUp()`), y a
  `Textarea`, `ColorPicker`, `CodeEditor`, `MarkdownEditor` y `OneTimeCodeInput`. Rompe cualquier campo de esos cuyo
  estado llegue como entero, decimal, arreglo o booleano (columna numérica o cast sin `->numeric()`/`->integer()`),
  **aunque esté deshabilitado** (así se rompió el guardado de libros en paginaweb, `3c0abf2`).
- 5.12.1 agrega `prohibited` a `Select`, `CheckboxList` y `ToggleButtons` múltiple cuando el estado crudo está lleno y
  el estado casteado queda vacío (valor fuera de las opciones de un enum).
- 5.12.1 rehace `InteractsWithActions::callMountedAction()`: antes de correr, vuelve a exigir que la acción montada
  esté visible, habilitada y autorizada, que ningún componente padre del schema esté oculto, que la columna de la
  tabla no esté oculta, que una acción con `->url()` no se llame por Livewire, y que el registro de la tabla siga en
  la consulta (con filtros). Si no, desmonta y devuelve `null` en silencio. Un test que llamaba una acción en esas
  condiciones deja de ver el efecto.
- 5.12.1: `Login` liga el desafío MFA al hash de la contraseña (`passwordKey`); `RequestPasswordReset` usa `Timebox`
  y responde siempre «enviado» (también ante `RESET_THROTTLED`); el cambio de correo exige verificación; las rutas de
  descarga de exportaciones/importaciones suman el middleware `AuthenticateDownload`; `IdentifyTenant` da 404.
- 5.12.1: `FileUpload` resuelve la ruta con `FilesystemPathResolver` (rechaza salir del directorio); los campos ocultos
  no deshidratados ya no se cuelan en el estado; recorte (`trim`) pasa a ser un `TrimStateCast`; la búsqueda de tablas
  se corta a 1000 caracteres y 50 palabras; marca de requerido con `aria-hidden` y descripción para lector de pantalla.
- 5.12.1 y 5.12.2 cambian JS/CSS compilados (`filament/dist/index.js` y `theme.css`, `forms/dist/components/`
  `rich-editor.js`, `markdown-editor.js`, `select.js`, `support/dist/index.js`, `tables/dist/index.js` y
  `tables/dist/components/columns/select.js`): hay que republicar `public/js|css/filament`.
- 5.12.2 además: `fillForm()` de los tests aplica junto el arreglo de un campo con valor de arreglo
  (`schemas/src/Concerns/InteractsWithSchemas.php`, método `@internal`) y `select.js` descarta opciones sin etiqueta.
- Dependencias: `filament/support` 5.12.1 pide `league/flysystem ^3.0` (ya está, `3.36.0` vía Laravel);
  `filament/forms` pide `ueberdosis/tiptap-php ^2.2.1` (ya está en `2.2.1`); livewire sigue en `^4.4.9`.

**Barrido del delta en este repo** (arquitecto, 2026-11-30):
- Regla `string`: 36 `TextInput` y 2 `Textarea` en `app/`. Cruzando cada nombre con el tipo de columna de
  `database/migrations/` y los `casts` de `app/Models/`, ninguno queda sobre una columna numérica, JSON o booleana.
  Los dudosos son texto: `WorkScheduleResource.php:56` `scope_id` (`string`, migración
  `2026_08_13_100001_create_work_schedules_table.php:19`), `DeviceResource.php:55` y `DeviceUserResource.php:56`
  `device_id`, `DeviceUserResource.php:57` `user_id_device` (`string`, `2026_07_13_110003_create_device_users_table.php:18`)
  y `BridgeResource.php:68` `cidr`. No hay `ColorPicker`, `CodeEditor`, `MarkdownEditor` ni `OneTimeCodeInput`.
- `prohibited`: 14 `Select` y 1 `CheckboxList` (`PersonResource.php:149`), ninguno con opciones de enum.
- Login: `app/Filament/Pages/Auth/Ingresar.php:47` extiende `Login` y su `authenticate()` llama a
  `parent::authenticate()` (`:94`): hereda el `passwordKey`. Lo cubren `LlaveDeCuentaDelLimitadorTest`,
  `IntentosDeAccesoAlPanelTest` y `RecordarElCorreoNoLaSesionTest` en la suite.
- Perfil: `AdminPanelProvider.php:72` `->profile(isSimple: false)` (cambio de correo con verificación nueva).
- Acciones: con `->url()` solo los ítems del menú de usuario de `AdminPanelProvider.php:60-63`
  (`metodos-de-verificacion`) y `:64` (`MenuDeAjustesMfa::item()`, del paquete), que se dibujan como enlaces y no se
  llaman por Livewire; 4 archivos de test llaman acciones. Sin exportaciones ni
  importaciones; sin multi-tenancy.
- `FileUpload`: `PersonResource.php:101-109` con `->directory('rostros')->visibility('private')`, sin `..` ni nombre
  propio: el resolutor no lo rechaza (lo cubren `SubidaDeRostroSinExtensionDelClienteTest` y `RostroNoAceptaSvgTest`).
- Tema: `AdminPanelProvider.php:94` usa `->viteTheme('resources/css/filament/admin/theme.css')`, que importa
  `vendor/filament/filament/resources/css/theme.css` (`TemaDelPanelCompiladoTest`). `public/build` no se versiona: el
  CSS nuevo entra cuando el `Dockerfile` compila; no hay nada que commitear por eso.
- Evidencia previa: la rama local `bugfix/claude-deps-20261129` (worktree `control-acceso-graneros-deps1129`, sin push
  ni PR) corrió Unit y CSP con 5.12.1 sin fallos nuevos, y el arquitecto corrió ahí
  `tests/Feature/DeviceResourceFormularioTest.php` con `suite.sh`: 7 passed.
- **Conclusión: el delta no rompe nada conocido en este repo. No hay Tarea 3.** Si la suite final muestra un fallo
  nuevo, el constructor **no** lo corrige: se detiene y lo reporta (ver Final).

Pruebas que leen `composer.lock`/`CLAUDE.md` y siguen en verde porque lo que miran queda fijo o se actualiza en este
plan: `tests/Unit/PinDeFilamentShieldTest.php`, `MfaVersion1262Test.php`, `MuniUiVersion0222Test.php`,
`PlataformaPhpPisoRealTest.php`, `DependabotAccesoPrivadoTest.php`, `ImagenDeProduccionTest.php` y
`tests/Feature/DocumentacionNoMienteTest.php:49` («la tabla de versiones del CLAUDE.md coincide con composer.lock»).
Este último **se rompe con el update** si no se toca `CLAUDE.md:280` (`| filament/filament | \`v5.12.0\` |`): por eso
la Tarea 1 edita esa línea.

Assets: `ci.yml` de este repo no compara `public/` con el lock, pero el repo versiona 54 archivos de
`public/(js|css|fonts)/filament/`; `post-autoload-dump` (`composer.json`) corre `artisan filament:upgrade` en cada
install del CI. Se commitean para que `public/` versionado coincida con el lock (Tarea 2).

Línea base conocida: la suite Unit de BASE tiene un fallo previo, `RedisEndurecidoTest`
(`/home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt`). La suite completa se mide en el Paso 0.

Pint: `CLAUDE.md:253-254` manda `vendor/bin/pint --dirty --format agent` y prohíbe `--test`.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de dependencias por avisos de seguridad (lock, piso en `composer.json`, assets
publicados y una línea de documentación); no hay código de aplicación que diseñar.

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
   `test "$PWD" = /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1` no vacío), `rm -rf /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/vendor`
   (borra solo las entradas de este directorio). Si falla la primera comprobación, detenerse y reportar.
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh ca5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura ca5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE (puede tener fallos previos; se guarda, no se exige verde):
   `/home/cesar/bin/carga-segura ca5122-suite0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE "^\.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó: detenerse y reportar con la cola del log).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura ca5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura ca5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
5. Barrido de la regla `string` como evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/control-acceso-graneros-filament5122)"'`
   (heurística: confirma lo revisado a mano en el Diagnóstico; si lista algo: `bloqueo.md`).

## Tarea 1: Filament a 5.12.3 con piso `^5.12.2`, sin saltos mayores

1. **Rojo real, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` y, aparte,
   en verde y una sola vez, antes del update, la causa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'o="$(bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh)"; rc=$?; echo "$o"; test $rc -eq 1 && echo "$o" | grep -qE "filament/\*: \[.+\]"'`
   El primero tiene que listar los `filament/*` fuera de `v5.12.3`; el segundo exige que `audit-cero.sh` salga
   **1** con avisos en `filament/*` (salida 2 = no auditó: `bloqueo.md`). Los dos literales se
   registran después en verde (verificaciones de esta tarea).
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 | grep -E "^filament/\* fuera de v5\.12\.3: filament/"'`
2. Piso en `composer.json:19`, exactamente esa línea (`    "filament/filament": "^5.10",` → `    "filament/filament": "^5.12.2",`):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.10` en `require-dev` queda igual; su lock sube igual).
3. Update acotado, **una sola orden** (los `--with` de symfony se calculan dentro de ella, sobre el lock de BASE,
   y se cuentan antes de llamar a composer: 25 paquetes symfony 8.x, 2 en la serie 8.1, 23 en la serie 8.2, medido por el arquitecto en el lock de BASE el
   2026-11-30; `set -f` evita que el shell expanda los `8.x.*`; el subshell devuelve el código de composer):
   `( set -f; git -c core.fsmonitor= diff --quiet 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- composer.lock && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | wc -w)" = 25 && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | tr " " "\n" | grep -cE "^--with=symfony/[a-z0-9-]+:8\.1\.\*$")" = 2 && test "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock | tr " " "\n" | grep -cE "^--with=symfony/[a-z0-9-]+:8\.2\.\*$")" = 23 && bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh ca5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=muni-graneros/laravel-muni-mfa:1.26.2 $(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/with-symfony-serie.py composer.lock) --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*' )`
   Si sale ≠ 0 (lock ya tocado, conteo distinto o composer que no resuelve): `bloqueo.md` y detenerse.
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz. Composer ignora el comodín
   `--with='symfony/*:8.1.*'` (probado el 2026-11-30), por eso van uno por uno. Lo que cambie el lock lo juzga
   `solo-filament.py` (verificación 2).
4. Instalar lo resuelto:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh ca5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura ca5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
4b. **Rojo de la documentación**, con el lock ya en 5.12.2 y `CLAUDE.md` todavía en BASE:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo '/home/cesar/bin/carga-segura ca5122-docs -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 --colors=never tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock" > /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/docs-rojo.log 2>&1; rc=$?; tail -n 30 /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/docs-rojo.log; exit $rc'`
   Causa, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: +1 failed" /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/docs-rojo.log && grep -F "la tabla de versiones del CLAUDE.md coincide con composer.lock" /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/docs-rojo.log'`
   (`DocumentacionNoMienteTest.php:49`). Si no: `bloqueo.md`.
5. `CLAUDE.md:280`, exactamente esa línea: `` | filament/filament | `v5.12.0` | `` → `` | filament/filament | `v5.12.3` | ``
   `sed -i 's#^| filament/filament | `v5\.12\.0` |$#| filament/filament | `v5.12.3` |#' CLAUDE.md`
6. Resultado esperado: el lock cambia solo en los 11 `filament/*` (lo exige `solo-filament.py` en la verificación 2; cualquier otro
   paquete movido es `bloqueo.md`);
   ningún paquete fijado cambia; ningún salto mayor; ningún symfony cambia de serie.
7. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado en este repo).
   - Si lista avisos en `symfony/*` o `league/csv`: detenerse y reportar con la salida (el arquitecto decide las
     restricciones `--with` por serie; en BASE no había ninguno y este plan no las inventa).
   - Si lista avisos en `filament/*` o en otros paquetes: detenerse y reportar.

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.3 filament/upgrade=v5.12.3 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.22.2 muni-graneros/laravel-muni-mfa=v1.26.2'`
1b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.3'` (mismo literal que el rojo)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 v5.12.3 "league/csv"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- CLAUDE.md)" = "$(printf "1\t1\tCLAUDE.md")" && grep -qF "| filament/filament | \`v5.12.3\` |" CLAUDE.md'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. Tests que leen el lock (sin base de datos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura ca5122-pins -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MfaVersion1262Test.php tests/Unit/MuniUiVersion0222Test.php tests/Unit/PlataformaPhpPisoRealTest.php tests/Unit/DependabotAccesoPrivadoTest.php tests/Unit/ImagenDeProduccionTest.php'`
8. Documentación coherente con el lock (mismo literal que el rojo del paso 4b): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura ca5122-docs -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 --colors=never tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock"'`
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura ca5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
10. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'a="$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" && php ./vendor/bin/pint --dirty --format agent && test "$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" = "$a"'`

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 por los avisos de seguridad del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos)" --only -- composer.json composer.lock CLAUDE.md`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 4: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 5: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- CLAUDE.md)" = "$(printf "1\t1\tCLAUDE.md")" && grep -qF "| filament/filament | \`v5.12.3\` |" CLAUDE.md'`
- verificación 6: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.3 (commit propio)

1a. `vendor/` en 5.12.3 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.3\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
1b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
1. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura ca5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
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
2. Idempotencia sobre HEAD: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura ca5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`


Verificaciones de la ronda 2 (tras el commit):
- Verde del rojo de `public/` (lista los cambios, que tienen que ser ninguno), mismo literal: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/; git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
- Alcance del diff completo frente a BASE: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 1df6e934edbf6c3dff28a0adf61f4c5242732079 "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
- Qué prueba que se republicó: el rojo del paso de listado (había diferencias tras `filament:upgrade`), la
  verificación de `vendor/` en 5.12.2 y la idempotencia sobre HEAD (un segundo `filament:upgrade` no cambia nada):
  juntas dicen que `public/(js|css|fonts)/filament/` es exactamente lo que publica Filament 5.12.2.

## Final

Registrar con `final`, en este orden:
1. Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura ca5122-suitef -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/control-acceso-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/control-acceso-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos, y detenerse (el arquitecto
   agrega la Tarea 3 con su test en rojo).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura ca5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 v5.12.3 "league/csv"'`
5. Alcance, árbol limpio y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 1df6e934edbf6c3dff28a0adf61f4c5242732079 "composer\.json|composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 1df6e934edbf6c3dff28a0adf61f4c5242732079 .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 1df6e934edbf6c3dff28a0adf61f4c5242732079 .'`

Informe en `.superpowers/minimax/filament-5122/reporte.md` (con la línea obligatoria «E2E Playwright pendiente en CI:
assets 5.12.2 sin prueba de navegador»): commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación.


**Cobertura de los assets que semgrep no alcanza** (después de Final 7, con `verificar.sh … final`): `universal-pattern-detector` sale 0 pero avisa «semgrep: Timeout» en tres bundles minificados de terceros (`markdown-editor.js`, `rich-editor.js`, `support.js`, cientos de KB en una línea). No es código del sistema: son los `dist/` que publica Filament 5.12.3 tal cual, instalados desde el `composer.lock` (con su hash de distribución). La cobertura de esos tres archivos es probar que son byte a byte los de `vendor/` (código de terceros de una versión oficial de parche, que es justo lo que se quiere instalar): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'cmp vendor/filament/forms/dist/components/markdown-editor.js public/js/filament/forms/components/markdown-editor.js && cmp vendor/filament/forms/dist/components/rich-editor.js public/js/filament/forms/components/rich-editor.js && cmp vendor/filament/support/dist/index.js public/js/filament/support/support.js'` (sale 0). El aviso de timeout de esos tres archivos, y solo de esos, no es `bloqueo.md`; un timeout en cualquier otro archivo, o un `cmp` distinto de 0, sí.

## Respuesta a la crítica (ronda 2)

- 1 (credenciales): receta = `composer-privado.sh` (el ayudante pedido, con otro nombre).
- 2 (update abierto): `livewire/livewire` sale del update. Se mantiene `--with-dependencies` porque sin él composer no
  puede subir `filament/*` si 5.12.2 pidiera una transitiva nueva; a cambio, `solo-filament.py` (verificación 2 y
  Final 4) exige que solo cambien `filament/*`, y cualquier otro paquete movido es `bloqueo.md` sin reintentar.
- 3 (solo los 11): `solo-filament.py`. No compara `plugin-api-version`: lo fija la versión de Composer, que el Paso 0
  exige en la serie 2.11 (`grep "^Composer version 2\.11\."`), y lo vigila `PinDeFilamentShieldTest` en la
  verificación 7.
- 4 (rojo encadenado): dos `--rojo` separados; `audit-cero.sh` con salida 2 no vale.
- 5 (versión de composer): comprobada en el Paso 0.
- 6 (barrido `string`): registrado en el Paso 0 (hoy da 0 líneas sobre el worktree).
- 7 (`->url()`): diagnóstico corregido.
- 8 (escáneres): regla exacta en las reglas de la ronda 2.
- 9 (deriva previa de assets): línea base en el Paso 0 (`assets-base.txt`, restaurada antes de la Tarea 1).
- 10: borrado de `vendor` con ruta absoluta; `mkdir -p` no hace falta (el directorio del plan existe: es donde está
  este archivo); la suite final usa `comparar-completa.sh` (además exige no perder tests que pasan); `ci.yml:44-132`
  corregido. El audit del CI es `--no-dev` (`ci.yml:126`); el criterio de este carril es más estricto (prod + dev).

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
  que fija el literal y basta actualizarlo; aquí `DocumentacionNoMienteTest.php:49` fija la versión del lock contra `CLAUDE.md`,
  no el piso de `composer.json`; no se crea un test nuevo.
- 1 (`$WS`): una sola orden en subshell con `set -f`, probada en seco con el lock de BASE (37 argumentos: 25
  `--with` de symfony). Las recetas `ca5122-install0` y `ca5122-install` van con su literal completo.
- 2 (línea base sin acotar, `REVERB_*`): **se rebate en parte**. El valor de `REVERB_HOST` sale del archivo de
  entorno de ejemplo, que el arnés no deja leer a este plan; no se inventa. Un fallo de entorno en
  `PoliticaDeContenidoTest` ya en BASE no tapa una regresión del cambio: la suite final usa `comparar-completa.sh`
  (fallos nuevos por nombre, falla cerrado si el normalizador no funciona, y no puede pasar menos tests), y cada humo
  exige con `sin-fallos-en-base.sh` que sus tests no fallaran en BASE.
- 3 (`cmp -s` mudo): `test -f` de los seis archivos en verde y `cmp` sin `-s`; el mapeo se prueba en el Paso 0.
- 4 (deriva): decidida en el Paso 0, con `public/` limpio exigido antes; nada se restaura ni se borra.
- 5 (rojo de la documentación): paso 4b con su causa; la verificación 8 usa el mismo literal, acotado con `--filter`
  al test de la tabla.
- 6 (escáneres): ver arriba; no se agregan corridas intermedias: la evidencia de `b730012` ya cubre los assets.
- 7 (`.superpowers/` ignorado): en las herramientas del paso 0 (`git check-ignore`; hoy sí está ignorado).
- 8: re-registro con lista cerrada (4, 5 y 6); el `install` tras el `update` es una comprobación idempotente (no cambia
  nada si el lock y `vendor/` coinciden); `git ls-files` da 54 assets; `CHANGELOG.md` queda fuera de alcance (lo
  escribe el arquitecto al publicar, como en los carriles anteriores).
- 9 (JS sin navegador): línea obligatoria del informe.

## Docker permitido

Este plan necesita Docker solo a través de los ayudantes del carril: `php85-test` y `suite.sh`
(`docker run --rm --network=none`, PHP 8.5 del runtime municipal, para artisan, PHPStan y la suite) y
`composer-privado.sh`. No se levanta, detiene ni borra ningún otro contenedor, imagen ni volumen.

## Fuera de alcance

- `CHANGELOG.md` (lo escribe el arquitecto al publicar).

- Push, PR y CI (los hace el arquitecto). La rama local `bugfix/claude-deps-20261129` (Filament 5.12.1, sin push) queda
  superada por esta; no se toca ni se borra.
- El PR de dependabot «menores» #187: no se fusiona ni se comenta.
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.22.2,
  `laravel-muni-mfa` ≠ 1.26.2, subir laravel/framework o livewire.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 7). Excepción: `league/csv` 9.30.1, que arrastra Filament 5.12.3 (decisión del coordinador).
- Código de la aplicación, tests, workflows, `Dockerfile`, `vite`/`npm`, salvo lo que diga una tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- Crear, leer o editar el archivo de entorno de Laravel; tocar `~/.claude`, el arnés de revisión, `verificar.sh`,
  los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

> **Ronda 4 (1-dic, arquitecto) — qué cambió y qué se hace ahora.**
> Por qué: la compuerta de entrega toma el último resultado de cada par (tarea, comando literal). En la ronda anterior
> el constructor registró la verificación 1 de la Tarea 2 con un literal mal transcrito (le faltaba la `"` antes del
> `)` que cierra `$(`; bash sale 2 «EOF inesperado»). Ese literal no es del plan y no puede salir 0 nunca, así que dejaba
> un rojo permanente aunque el literal correcto ya estaba en verde. No hay defecto del código ni del plan. El arquitecto
> archivó el `verificacion.txt` completo en `.superpowers/minimax/filament-5122/archivo-r3/verificacion.txt` (ahí quedan,
> para el revisor, el Paso 0 y los rojos de TDD). **No se toca `verificacion.txt` salvo con `verificar.sh`.**
> **Qué hacer:** no se cambia código ni se hace ningún commit (HEAD = `8463ba4`, el commit de assets; árbol limpio).
> Solo se registran de nuevo con `verificar.sh`, sobre el HEAD actual, **los literales exactos de este plan, copiados
> carácter por carácter** (comprobar las comillas antes de ejecutar), en este orden: Tarea 1 verificaciones 1, 1b, 2,
> 3, 4, 5, 7, 8, 9 y 10; Tarea 2 verificaciones 1 y 2, «Verde del rojo de `public/`», «Contenido republicado» y
> «Alcance del diff completo»; Final 1 a 7. **No se repiten:** el Paso 0 (mide BASE), los `--rojo`, la 1a/1b de la
> Tarea 2 (estado previo a publicar) ni la verificación 6 de la Tarea 1 (su alcance vale solo antes del commit de la
> Tarea 2; el alcance completo lo cubren «Alcance del diff completo» y Final 5). Cualquier salida distinta de la
> esperada: `bloqueo.md` y detenerse (regla de parada).

> **Ronda 4b (1-dic, arquitecto), tras `revision-1.md` de la ronda 4.** (1) Orden: la secuencia de la nota de arriba se
> registra de nuevo **completa y en ese orden** (Tarea 1 `1, 1b, 2, 3, 4, 5, 7, 8, 9, 10`; Tarea 2 las cinco; Final
> `1–7` y la «Cobertura de los assets que semgrep no alcanza»), anexando con `verificar.sh`; lo ya registrado no se
> toca. (2) Cobertura del escáner: defecto del plan, no del cambio. Semgrep agota su tiempo en tres bundles minificados
> de Filament que no son código del sistema; el plan no lo había previsto. Se agregó en Final la verificación
> «Cobertura de los assets que semgrep no alcanza» (`cmp` contra `vendor/filament/*/dist`, medido por el arquitecto: 0).

PLAN_LISTO
