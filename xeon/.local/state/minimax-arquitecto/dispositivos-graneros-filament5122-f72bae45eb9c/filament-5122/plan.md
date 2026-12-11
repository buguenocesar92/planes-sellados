# Plan filament-5122: Filament 5.12.0 → 5.12.2 por los avisos de seguridad del 28-nov — dispositivos-graneros

Worktree `/home/cesar/ai-worktrees/dispositivos-graneros-filament5122`, rama `bugfix/claude-filament-5122-20261130`.
**BASE = `03339c044b15a6e25a45a49ff73471f444ef3e60`** (`origin/develop` al 2026-11-30, merge del PR #144). Todos los
diffs se hacen contra ese sha literal, nunca contra `origin/develop` (se mueve) ni contra `HEAD~N`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto). El repo despliega a producción al
fusionar a `main`.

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
  `php /home/cesar/ai-worktrees/dev26/composer/composer.phar` (Composer 2.11.3). **Pint con el PHP del host**
  (`php ./vendor/bin/pint`): la imagen PHP 8.5 no trae `git` y `--dirty` lo necesita.
- **Suite con base de datos:** `/home/cesar/ai-worktrees/_planes/filament-5122/suite.sh <worktree> [args de pest]`
  reproduce el job `tests` de `.github/workflows/ci.yml:38-151` (MariaDB 11 con base `sistema_test`, `:44-50` y
  `:65-70`, `artisan migrate --force` `:148` y `php -d memory_limit=1G ./vendor/bin/pest` `:151`) en una red docker
  interna y efímera, con entorno por variables. Se usa con sus valores por omisión (sin `SUITE_*`). No crea ni lee
  ningún archivo de entorno.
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
- Plataforma: este repo **no** fija `config.platform` (`composer.json:91` solo tiene `config.policy`); composer
  resuelve con el PHP del host (8.4.28, compatible con `"php": "^8.4"`, `composer.json:15`; el lock declara
  `platform: {php: ^8.4}`). `install`/`update` usan `--ignore-platform-req='ext-*'` (solo extensiones del host),
  **nunca** `--ignore-platform-reqs`. No se agrega `config.platform` (cambiaría el `content-hash` y está fuera de
  alcance).
- Commits: `git -c core.fsmonitor= commit -m "<mensaje en español>" --only -- <rutas>` (`-m` antes de `--only --`).
  Todo `git` con `-c core.fsmonitor=`.
- Cada verificación se registra con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 <N|final> [--rojo] '<cmd>'`.
- Los logs de la suite van a `.superpowers/minimax/filament-5122/` (no se versiona nada de esa carpeta salvo lo que
  ya maneje el arnés).

Literales del campo `version` de `composer.lock` (BASE medido con `python3` sobre `packages` + `packages-dev`).
Los `--with=` de composer van **sin** `v`; las comprobaciones del lock usan el literal exacto:

| Paquete | Sección | BASE | Objetivo (literal) | `--with` |
|---|---|---|---|---|
| filament/* (10 paquetes) | packages | `v5.12.0` | `v5.12.2` | — |
| filament/upgrade | packages-dev | `v5.12.1` | `v5.12.2` | — |
| livewire/livewire | packages | `v4.4.10` | `v4.4.10` | — |
| laravel/framework | packages | `v13.44.1` | `v13.44.1` | — (raíz: `--with-dependencies` no la toca) |
| bezhansalleh/filament-shield | packages | `4.2.0` | `4.2.0` | `4.2.0` |
| spatie/laravel-permission | packages | `7.4.2` | `7.4.2` | `7.4.2` |
| muni-graneros/laravel-muni-ui | packages | `v0.19.0` | `v0.19.0` | `0.19.0` |
| muni-graneros/laravel-muni-mfa | packages | `v1.26.2` | `v1.26.2` | `1.26.2` |
| muni-graneros/laravel-muni-shared | packages | `v1.24.0` | `v1.24.0` | — (no depende de filament/*: no se mueve) |
| league/csv | packages | `9.30.0` | `9.30.0` | — |

### Reglas de la ronda 2 de crítica (mandan sobre cualquier texto anterior que las contradiga)

- **Parada general.** Todo resultado distinto del que el plan anuncia (un comando sin `--rojo` que no sale 0, un
  `--rojo` que sale 0, un ayudante que sale 2/64/65, un hook que corta, composer que no resuelve, cualquier comando fuera de `verificar.sh` —receta, `sed`,
  `php85-test`, `git commit`— que salga ≠ 0, o un tiempo agotado esperando a `carga-segura`) se trata igual: no se
  corrige nada, no se reintenta con otros flags, se escribe
  `/home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/bloqueo.md` (comando, salida o cola del log, qué esperaba el plan) y se
  detiene la construcción.
- **Rojos válidos.** Cada `--rojo` va con una verificación verde que muestra su causa (la nombra su paso); si esa
  verificación sale ≠ 0, el rojo no vale: `bloqueo.md`. `audit-cero.sh` sale 2 (falla cerrado: sin JSON, sin la clave
  `advisories` o con un código de composer distinto de 0/1) y eso nunca es rojo ni verde: `bloqueo.md`. Lista cerrada
  de rojos con verde del mismo literal: `filament-todos.py` (Tarea 1), el piso de `composer.json` donde la Tarea 1 lo
  registra en rojo (verde tras el `sed`) y el `cmp` de contenido (Tarea 2, tras el commit). La compuerta ignora los
  bloques `--rojo` (`comprobar-entrega.sh:111`).
- **Lock solo en `filament/*`.** Tras el update, `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 03339c044b15a6e25a45a49ff73471f444ef3e60 v5.12.2`
  exige: al menos un cambio en el lock frente a BASE, que todo paquete agregado, quitado o con versión distinta sea
  `filament/*`, y que todos los `filament/*` queden en `v5.12.2`. Si sale ≠ 0:
  `bloqueo.md` y detenerse (no se reintenta con otros `--with`). `livewire/livewire` no se nombra en el update.
- **Hook `pre-commit`.** `core.hooksPath=.githooks` (compartido con el checkout principal) corre gitleaks sobre lo
  preparado y Pint (PHP del host) sobre los `.php` preparados, y vuelve a agregar lo que Pint reformatee; en algunos
  repos también PHPStan sobre los `.php` preparados. Prohibido `--no-verify`/`-n`. Si el hook corta el commit:
  `bloqueo.md` y detenerse. Tras cada commit se vuelve a registrar, con el mismo literal, la verificación de
  numstat/sha de los archivos de esa tarea: tiene que seguir en 0 (el texto esperado ya es la forma de Pint).
- **Pint antes del commit.** La verificación de Pint pasa solo si `pint --dirty` no cambió nada en los `.php` del
  diff (compara el `sha256` del `git diff` antes y después). Si cambió algo, se registra de nuevo; si el archivo
  queda distinto de lo que fija el plan (numstat/sha), `bloqueo.md`.
- **Escáneres (Final).** Corren sobre el diff frente a BASE (`--base 03339c044b15a6e25a45a49ff73471f444ef3e60`). Ya excluyen `vendor/`,
  `node_modules/`, `public/build/`, `storage/` y `*.min.js`/`*.min.css` (`/usr/local/bin/red-team-fuzzer:45,491`,
  `/usr/local/bin/universal-pattern-detector:935-936,1596`), pero **no** `public/(js|css|fonts)/filament/` ni
  `composer.lock`, y no tienen opción de exclusión ni la compuerta admite línea base. Medido por el arquitecto el 2026-11-30 sobre una republicación real de 30 assets de Filament
  (`public/js/filament/**`, dispositivos `b730012`, con `--base`): `red-team-fuzzer` sale 0 con 0 hallazgos y
  `universal-pattern-detector --with-semgrep` sale 0 con 0 ALTO (evidencia en
  `/home/cesar/ai-worktrees/_planes/filament-5122/escaner-assets-b730012-rtf.txt` y `…-upd.txt`). Regla exacta: si un escáner sale
  1, **no se toca ningún archivo** (ni assets publicados, ni `vendor/`, ni el lock, ni código): `bloqueo.md` con la
  salida completa y detenerse; el arquitecto decide. Salida 2 = el escáner no corrió: `bloqueo.md`.
- **Directorio.** Todo comando del plan corre con el directorio actual en la raíz del worktree: `cd /home/cesar/ai-worktrees/dispositivos-graneros-filament5122` al
  empezar y no se cambia (`php85-test` y `suite.sh` montan `$PWD`; los `sed` y `git` usan rutas relativas). Paso 0.1
  lo comprueba además con `test "$PWD" = /home/cesar/ai-worktrees/dispositivos-graneros-filament5122`.
- **Logs.** Todo log va con ruta absoluta bajo `/home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/`.
- **Humos dirigidos.** Un humo con base de datos exige primero que sus tests no fallaran en BASE
  (`/home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh`, falla cerrado) y se registra comparando contra `suite-base.log` con
  `/home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh` (sale 0 si no hay fallos nuevos por nombre). Un fallo que ya estaba en BASE no se corrige ni se
  anota como verde: queda en el informe.

## Diagnóstico

**Por qué.** Desde el 28-nov `composer audit --locked` sobre el lock de BASE da **13 avisos** contra `filament/*`
`>=5.0.0,<5.12.1` en `filament/{actions,filament,forms,notifications,schemas,support,tables}` y ninguno en otro
paquete (comprobado por el arquitecto el 2026-11-30 con `audit-cero.sh`: `avisos: 13`, symfony/league-csv `[]`,
otros `[]`, salida 1): bypass de autorización de acciones montadas, atributos pivot ocultos expuestos en el estado,
XSS y adjuntos privados del RichEditor, enumeración de correos en el login y verificación de correo en cola, inyección
de fórmulas en exportaciones, agotamiento por payload de notificaciones e inyección de CSS por paleta. Se cierran con
5.12.1; se sube a **5.12.2** (último parche) y el piso de `composer.json` pasa de `^5.10` a `^5.12.2` para que nadie
resuelva de nuevo una versión vulnerable. El repo despliega a producción al fusionar a `main`: hoy producción sirve
Filament 5.12.0.

**Prueba en seco** (2026-11-30, en este worktree, con la receta y el mismo subcomando de la Tarea 1 más
`--dry-run --no-install`, sobre el `composer.json` de BASE): `Lock file operations: 0 installs, 11 updates,
0 removals`, solo `filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets}`
`v5.12.0 => v5.12.2` y `filament/upgrade` `v5.12.1 => v5.12.2`; laravel/framework y mockery quedan fijos por ser raíz;
livewire, filament-shield, laravel-permission, muni-ui y muni-mfa no se mueven; `No security vulnerability advisories
found`.

**Livewire.** El lock de BASE ya tiene `livewire/livewire` `v4.4.10` (lo que pide `filament/*` 5.12.1, `^4.4.9`): no
hace falta tarea para los helpers de snapshot `memo.route`.

**symfony y league/csv.** El lock de BASE tiene 17 paquetes symfony en la serie 8.2, 8 en la 8.1 y `league/csv 9.30.0`,
y `composer audit --locked` no da **ningún** aviso fuera de `filament/*`. Por la regla del carril, el update de
`symfony/*` y `league/csv` **no se corre**. El update usa `--with-dependencies` (no `-W`) y en seco no movió ningún
symfony; `series.py` lo comprueba. Nunca se escribe un `--with='symfony/*:…'` (composer ignora el comodín). Si al
construir `audit-cero.sh` lista avisos de symfony o league/csv, ver Tarea 1 paso 9.

**Delta de Filament 5.12.0 → 5.12.2 que puede romper a un adoptante** (diff de `vendor/filament` entre
`rrhh-graneros-deps` 5.12.0, `rrhh-graneros-deps1129` 5.12.1 y `laravel-muni-ui-foco-primario` 5.12.2):
- 5.12.1 agrega la regla `string` a `TextInput` no numérico, `Textarea`, `ColorPicker`, `CodeEditor`,
  `MarkdownEditor` y `OneTimeCodeInput`. Rompe cualquier campo cuyo estado llegue como entero, decimal, arreglo o
  booleano sin `->numeric()`/`->integer()`, **aunque esté deshabilitado** (así se rompió libros en paginaweb, `3c0abf2`).
- 5.12.1 agrega `prohibited` a `Select`, `CheckboxList` y `ToggleButtons` múltiple cuando el estado crudo está lleno y
  el casteado queda vacío (valor fuera de las opciones de un enum).
- 5.12.1 rehace `InteractsWithActions::callMountedAction()`: re-verifica visibilidad, habilitación, autorización,
  padres ocultos del schema, columna oculta, acción con `->url()` y registro aún en la consulta; si no, devuelve
  `null` en silencio.
- 5.12.1: `Login` liga el desafío MFA al hash de la contraseña; `RequestPasswordReset` usa `Timebox` y responde
  siempre «enviado»; el cambio de correo del perfil exige verificación; descargas con `AuthenticateDownload`;
  `IdentifyTenant` da 404.
- 5.12.1: `FileUpload` resuelve la ruta con `FilesystemPathResolver`; los campos ocultos no deshidratados ya no se
  cuelan en el estado; `TrimStateCast`; búsqueda de tablas cortada a 1000 caracteres y 50 palabras.
- 5.12.1 y 5.12.2 cambian JS/CSS compilados (`filament/dist/index.js`, `theme.css`, `rich-editor.js`,
  `markdown-editor.js`, `select.js`, `support/dist/index.js`, `tables/dist/index.js`, `tables/.../columns/select.js`):
  hay que republicar `public/js|css/filament`.
- 5.12.2: `fillForm()` de los tests aplica junto el arreglo de un campo de valor arreglo
  (`schemas/src/Concerns/InteractsWithSchemas.php`, método `@internal`) y `select.js` descarta opciones sin etiqueta.
- Dependencias: `filament/support` pide `league/flysystem ^3.0` (ya está, `3.36.0`); `filament/forms` pide
  `ueberdosis/tiptap-php ^2.2.1` (ya está, `2.2.1`); livewire `^4.4.9` (ya está, `v4.4.10`).

**Barrido del delta en este repo** (arquitecto, 2026-11-30):
- Regla `string`: `barrido-string.py` da 0 hallazgos, **pero** la heurística lee `$\w+->` (`barrido-string.py:14`, sí ve `$tabla->`) y la migración del
  catálogo usa `$tabla->` (`database/migrations/2026_10_01_000001_create_catalogo_tables.php`), así que se confirmó a
  mano. Son 16 campos en `app/`: `ListDispositivos.php:44,48` `alias`/`inventario` (`string`, migración `:41,48`),
  `AplicacionResource.php:47,52,53` `paquete`/`nombre`/`huella_certificado` (`string`/`char`, migración `:15,17`),
  `AplicacionResource.php:62` `version_minima` con `->numeric()`, `ListVersionesDeAplicacion.php:40` `notas` (`text`,
  `:30`), `UserResource.php:57,58,60` (`name`, `email`, `password`), `OnboardingTourResource.php:50` `name` y
  `StepsRelationManager.php:28,33,39,44` (`string`/`text`, `2026_06_07_000001_create_onboarding_system_tables.php:14,33-36`)
  y `StepsRelationManager.php:59-61` `order` con `->numeric()`. Ninguno queda sobre columna numérica, JSON o booleana
  sin `->numeric()`. No hay `ColorPicker`, `CodeEditor`, `MarkdownEditor` ni `OneTimeCodeInput`.
- `prohibited`: 7 `Select`; el único múltiple es `UserResource.php:102` `roles` (por relación, sin enum). Sin
  `CheckboxList` ni `ToggleButtons` en `app/` (barrido también en `app/Filament/Pages/{Respaldos,Componentes,SaludDelSistema}.php`
  y `OnboardingTourResource/RelationManagers/ProgressRelationManager.php`: ningún campo de formulario). El formulario de
  roles de `filament-shield` 4.2.0 sí usa `CheckboxList` (`vendor/bezhansalleh/filament-shield/src/Traits/HasShieldFormComponents.php:205-207`,
  leído en `/home/cesar/Dev/muni/dispositivos-graneros/vendor`), sin enum: en 5.12.2 su cast es `OptionsArrayStateCast`
  (`filament/forms/src/Components/CheckboxList.php:515-521`), que normaliza el arreglo sin filtrarlo por las opciones
  (`filament/schemas/src/Components/StateCasts/OptionsArrayStateCast.php:19-33`), así que `prohibited`
  (`CheckboxList.php:78`: estado crudo lleno y casteado vacío) no se dispara con permisos elegidos de sus opciones.
  Ningún test guarda un rol por ese formulario; el humo suma los candados de rol y de permisos de Shield.
- Login: `app/Filament/Pages/Auth/Ingresar.php:49` extiende `Login` y su `authenticate()` (`:78`) llama a
  `parent::authenticate()` (`:96`): hereda el `passwordKey`. Lo cubren `LlaveDeCuentaDelLimitadorTest`,
  `LimiteDeIntentosDelPanelTest`, `RecordarElCorreoNoLaSesionTest`, `UnaSolaPuertaDeAccesoTest`.
- Recuperación: `app/Filament/Pages/Auth/SolicitarRecuperacion.php:70` extiende `RequestPasswordReset` pero
  sobrescribe `request()` entero (`:106-155`): no hereda el `Timebox` de 5.12.1, pero ya responde siempre «enviado»
  (`:152`), neutraliza toda excepción (`:139-150`) y el broker cronometra con su propio Timebox
  (`auth.timebox_duration`). Los métodos del padre que usa siguen en 5.12.2 con la misma firma
  (`getRateLimitedNotification` `:123`, `getSentNotification` `:151`, `getCredentialsFromFormData` `:264` de
  `vendor/filament/filament/src/Auth/Pages/PasswordReset/RequestPasswordReset.php`). Lo cubre
  `TopePorCuentaEnRecuperacionTest` (incluido «tardan lo mismo», `:395`) y `CorreoRestablecerContrasenaTest`.
- Perfil: `AdminPanelProvider.php:73` `->profile(isSimple: false)` (el cambio de correo pasa a pedir verificación:
  es el comportamiento seguro que trae el aviso, no se compensa).
- Acciones: con `->url()` hay dos ítems del menú de usuario, `AdminPanelProvider.php:94-97` `metodos-de-verificacion` y
  `:101` `MenuDeAjustesMfa::item()` (del paquete `laravel-muni-mfa`); ninguno se ejecuta con `callMountedAction`
  (son enlaces). `MfaAjustesAccesoTest` entra al humo de la verificación 8. Tests que llaman acciones: `Catalogo/PanelDeDispositivosTest`, `Catalogo/PanelDeVersionesTest`,
  `Catalogo/EnlaceDeInstalacionTest`, `CerrarSesionesRevocadasTest`, `EscaladaDeRolesTest`. Sin exportaciones,
  importaciones ni multi-tenancy.
- `FileUpload`: `ListVersionesDeAplicacion.php:35-36` `apk` con `->disk('local')->directory('subidas-apk')->visibility('private')`,
  sin `..` ni nombre propio: el resolutor no lo rechaza (lo cubre `Catalogo/PanelDeVersionesTest`).
- `fillForm` con arreglo (5.12.2): `tests/Feature/EscaladaDeRolesTest.php:71,86,117,136,149,184` (`roles`, `Select`
  múltiple sin hijos: el arreglo se aplica entero).
- Vistas copiadas en `resources/views/vendor/`: solo `notifications/email.blade.php` (de Laravel); ninguna de Filament.
- **Conclusión: el delta no rompe nada conocido en este repo. No hay Tarea 3.** Los tests de las zonas tocadas se
  corren en la Tarea 1 (verificación 8). Si la suite final muestra un fallo nuevo, el constructor **no** lo corrige:
  se detiene y lo reporta (ver Final).

**Pruebas que leen `composer.lock`/`composer.json`/`CLAUDE.md`/`public/`:**
- `tests/Unit/ComposerLockDeReleaseTest.php` **se rompe con el cambio del piso**: fija el `content-hash` literal
  `beb0b3ea4531058e22987bde92979f67` (`:51`, repetido en el comentario `:33`) y además lo recalcula desde
  `composer.json` (`:155-160`). El arquitecto calculó con el mismo algoritmo del test (claves relevantes +
  `config.policy`, `md5(json_encode(...))`) el valor del `composer.json` de BASE (`beb0b3ea…`, coincide con el lock) y
  el del `composer.json` con el piso `^5.12.2`: **`17183696afc3072b729e706452d222ce`**. La Tarea 1 cambia ese literal
  (las dos apariciones) tras ver el rojo. El resto del test queda en verde: `plugin-api-version` `2.11.0` (Composer
  2.11.3 escribe `2.11.0`, como en los locks de discapacidad y paginaweb ya regenerados), `platform` `{php: ^8.4}`,
  `symfony/mime` ≥ 8.1.10, `laravel-muni-shared` `v1.24.x` y los polyfills con su referencia no se mueven.
- `tests/Unit/MfaVersion1262Test.php`, `tests/Feature/VersionDelPaqueteCompartidoTest.php`,
  `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php`: lo que miran queda fijo.
- `CLAUDE.md:438` (`| filament/filament | \`v5.10.2\` — piso \`^5.10\` por las cuatro advisories del 2026-10-08 |`)
  no tiene test, pero está desactualizada y este cambio toca justo eso: la Tarea 1 la cambia (solo esa línea; el
  resto de la tabla, también vieja, queda fuera de alcance).
- Assets: `ci.yml:127-131` **falla** el CI con `git diff --exit-code -- public/js/filament public/css/filament public/fonts/filament`
  tras `composer install` (`post-autoload-dump` corre `artisan filament:upgrade`, `composer.json:61-64`), y
  `tests/Feature/AssetsDeFilamentAlineadosTest.php:16-45` compara cada asset publicado con el de `vendor` (y `:47` la
  clave de localStorage del menú). BASE tiene los assets de 5.12.0 (`public/js/filament/filament/app.js` sha256
  `97a9daca…`, igual al `dist` de 5.12.0). Tras la Tarea 1 ese test queda en rojo: es el rojo de la Tarea 2.
  `AssetsDeFilamentEnLaImagenTest.php` mira el `Dockerfile` y el `ci.yml`: no cambia.

Pint: `CLAUDE.md:254-255` manda `vendor/bin/pint --dirty --format agent` y prohíbe `--test`.

## Patrones de diseño (Refactoring Guru)

No. Razón: es una actualización de dependencias por avisos de seguridad (lock, piso en `composer.json`, un literal de
`content-hash` en un test, assets publicados y una línea de documentación); no hay código de aplicación que diseñar.

## Paso 0: vendor limpio y líneas base (no se commitea)

0. **Antes de cualquier otro comando**, herramientas (PHP del host en la serie 8.4, Composer 2.11, cada escáner por
   separado, normalizador, `carga-segura`, `.superpowers/` ignorado por git e imágenes de docker):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php -r "exit(PHP_VERSION_ID >= 80400 && PHP_VERSION_ID < 80500 ? 0 : 1);" && php -v && php /home/cesar/ai-worktrees/dev26/composer/composer.phar --version | grep -E "^Composer version 2\.11\." && command -v red-team-fuzzer && command -v universal-pattern-detector && test -s /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh && test -x /home/cesar/bin/carga-segura && test -s /home/cesar/ai-worktrees/dev26/composer/composer.phar && git -c core.fsmonitor= check-ignore -q .superpowers/minimax/filament-5122/plan.md && docker image inspect seguridad-graneros-app:php2shell-8.5.12 mariadb:11 redis:7-alpine > /dev/null'`
   Si sale ≠ 0: `bloqueo.md`.
1. Worktree correcto y sin `vendor` heredado:
   `test "$PWD" = /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 && test "$(git -c core.fsmonitor= rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 && test "$(git -c core.fsmonitor= branch --show-current)" = bugfix/claude-filament-5122-20261130`
   Si `vendor` existe y tiene enlaces duros (`find vendor -type f -links +1 | head -1` no vacío), `rm -rf /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/vendor`
   (borra solo las entradas de este directorio). Si falla la primera comprobación, detenerse y reportar.
2. Instalar sobre el lock de BASE:
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh dp5122-install0 install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y luego
   `/home/cesar/bin/carga-segura dp5122-discover0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
3. Suite completa de BASE (puede tener fallos previos; se guarda, no se exige verde):
   `/home/cesar/bin/carga-segura dp5122-suite0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log 2>&1; true`

Verificación (registrada con `verificar.sh … 1`, ANTES del update):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(find vendor -type f -links +1 | head -1)" && git -c core.fsmonitor= merge-base --is-ancestor 03339c044b15a6e25a45a49ff73471f444ef3e60 HEAD && test -z "$(git -c core.fsmonitor= diff --name-only 03339c044b15a6e25a45a49ff73471f444ef3e60 HEAD | grep -vE "^\.superpowers/")"'`
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: " /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log'`
   (si no aparece la línea `Tests:`, la suite de BASE no terminó: detenerse y reportar con la cola del log).
3. Línea base de PHPStan: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura dp5122-stan0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (si da rojo en BASE, detenerse y reportar: no es de este cambio).
4. Línea base de assets, decidida aquí. `public/` tiene que estar limpio antes; `filament:upgrade` publica los assets
   de **todos** los paquetes registrados en `FilamentAsset` (`AssetsCommand.php:25-67` de 5.12.2), así que sobre BASE
   no puede cambiar nada en `public/`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)" && /home/cesar/bin/carga-segura dp5122-upgrade0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/upgrade-base.log 2>&1 && git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | tee /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt && test ! -s /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-base.txt'`
   Si sale ≠ 0 (`public/` sucio antes, el comando falló o BASE ya tiene deriva de cualquier paquete): **no se
   restaura ni se borra nada**; `bloqueo.md` con `assets-base.txt` y la cola de `upgrade-base.log`, y el arquitecto
   decide un commit previo aparte. Con esto medido, en la Tarea 2 solo puede cambiar lo que cambia el update
   (`filament/*`), y la regex `public/(js|css|fonts)/filament/` es exactamente eso.
   Mapeo de los `cmp` de la Tarea 2, con el `vendor/` de BASE recién publicado (tiene que dar 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js && cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
6. `composer validate` en BASE (si ya falla, no es de este cambio: `bloqueo.md` antes de tocar nada): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`
5. Barrido de la regla `string` como evidencia: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/barrido-string.py /home/cesar/ai-worktrees/dispositivos-graneros-filament5122)"'`
   (heurística: confirma lo revisado a mano en el Diagnóstico; si lista algo: `bloqueo.md`).

## Tarea 1: Filament a 5.12.2 con piso `^5.12.2`, sin saltos mayores

1. **Rojo real, antes de tocar nada:**
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.2'` y, aparte,
   en verde y una sola vez, antes del update, la causa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'o="$(bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh)"; rc=$?; echo "$o"; test $rc -eq 1 && echo "$o" | grep -qE "filament/\*: \[.+\]"'`
   El primero tiene que listar los `filament/*` fuera de `v5.12.2`; el segundo exige que `audit-cero.sh` salga
   **1** con avisos en `filament/*` (salida 2 = no auditó: `bloqueo.md`). Los dos literales se
   registran después en verde (verificaciones de esta tarea).
   Causa del rojo, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.2 | grep -E "^filament/\* fuera de v5\.12\.2: filament/"'`
2. Piso en `composer.json:19`, exactamente esa línea (`        "filament/filament": "^5.10",` → `        "filament/filament": "^5.12.2",`):
   `sed -i -E 's#^(\s*"filament/filament": )"\^5\.10",$#\1"^5.12.2",#' composer.json`
   No se toca ninguna otra restricción (`filament/upgrade` `^5.10` en `require-dev`, `composer.json:35`, queda igual;
   su lock sube igual).
3. Update acotado (receta, literal completo):
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh dp5122-update update 'filament/*' --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`
   `--with-dependencies` (no `-W`): no sube dependencias que sean raíz (laravel/framework, guzzle, etc.).
4. Instalar lo resuelto :
   `bash /home/cesar/ai-worktrees/_planes/filament-5122/composer-privado.sh dp5122-install install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-req='ext-*'`; y
   `/home/cesar/bin/carga-segura dp5122-discover -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan package:discover --ansi`
5. El `content-hash` que escribió composer tiene que ser el calculado por el arquitecto:
   `python3 -I -c "import json;h=json.load(open(\"composer.lock\"))[\"content-hash\"];print(h);exit(0 if h==\"17183696afc3072b729e706452d222ce\" else 1)"`
   Si sale ≠ 0: detenerse y reportar el valor (no se adapta el test a un hash que el plan no previó).
6. **Rojo real del candado del lock** (falla porque el literal sigue siendo el de BASE):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 --rojo '/home/cesar/bin/carga-segura dp5122-hash0 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/ComposerLockDeReleaseTest.php > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/hash-rojo.log 2>&1; rc=$?; tail -n 30 /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/hash-rojo.log; exit $rc'`
   Causa, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'grep -E "^ *Tests: +1 failed, 5 passed" /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/hash-rojo.log && grep -F "el lock esta en sintonia con el manifiesto" /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/hash-rojo.log'`
   (el archivo tiene 6 tests, `ComposerLockDeReleaseTest.php:145-201`; solo cae el de `:145`). Si no: `bloqueo.md`.
7. Literal del `content-hash` en `tests/Unit/ComposerLockDeReleaseTest.php:33` (comentario) y `:51` (valor), las dos
   apariciones y nada más:
   `sed -i 's#beb0b3ea4531058e22987bde92979f67#17183696afc3072b729e706452d222ce#g' tests/Unit/ComposerLockDeReleaseTest.php`
8. `CLAUDE.md:438`, exactamente esa línea:
   `` | filament/filament | `v5.10.2` — piso `^5.10` por las cuatro advisories del 2026-10-08 | `` →
   `` | filament/filament | `v5.12.2` — piso `^5.12.2` por los avisos de seguridad del 2026-11-28 | ``
   `sed -i 's#^| filament/filament | `v5\.10\.2` — piso `\^5\.10` por las cuatro advisories del 2026-10-08 |$#| filament/filament | `v5.12.2` — piso `^5.12.2` por los avisos de seguridad del 2026-11-28 |#' CLAUDE.md`
9. **symfony y league/csv (condicional).** Correr `bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh`.
   - Si sale 0: no se corre nada más (es lo esperado en este repo).
   - Si lista avisos en `symfony/*` o `league/csv`: detenerse y reportar con la salida (el arquitecto decide las
     restricciones `--with` por serie; en BASE no había ninguno y este plan no las inventa).
   - Si lista avisos en `filament/*` o en otros paquetes: detenerse y reportar.

Verificación (cada una con `verificar.sh … 1`, en verde, tras el update y las ediciones):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.2 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/lock.py composer.lock filament/filament=v5.12.2 filament/upgrade=v5.12.2 livewire/livewire=v4.4.10 laravel/framework=v13.44.1 bezhansalleh/filament-shield=4.2.0 spatie/laravel-permission=7.4.2 muni-graneros/laravel-muni-ui=v0.19.0 muni-graneros/laravel-muni-mfa=v1.26.2 muni-graneros/laravel-muni-shared=v1.24.0 league/csv=9.30.0'`
1b. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/filament-todos.py composer.lock v5.12.2'` (mismo literal que el rojo)
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 03339c044b15a6e25a45a49ff73471f444ef3e60 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 03339c044b15a6e25a45a49ff73471f444ef3e60 v5.12.2'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- CLAUDE.md)" = "$(printf "1\t1\tCLAUDE.md")" && grep -qF "| filament/filament | \`v5.12.2\` — piso \`^5.12.2\` por los avisos de seguridad del 2026-11-28 |" CLAUDE.md && test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- tests/Unit/ComposerLockDeReleaseTest.php)" = "$(printf "2\t2\ttests/Unit/ComposerLockDeReleaseTest.php")" && test "$(grep -c 17183696afc3072b729e706452d222ce tests/Unit/ComposerLockDeReleaseTest.php)" = 2'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 03339c044b15a6e25a45a49ff73471f444ef3e60 -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|tests/Unit/ComposerLockDeReleaseTest\.php|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`
7. Tests unitarios que leen el lock (sin base de datos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura dp5122-pins -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/ComposerLockDeReleaseTest.php tests/Unit/MfaVersion1262Test.php'`
8. Zonas del delta y lectores del manifiesto (con base de datos), contra la línea base: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/RecordarElCorreoNoLaSesionTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/Catalogo/PanelDeDispositivosTest.php tests/Feature/Catalogo/PanelDeVersionesTest.php tests/Feature/Catalogo/EnlaceDeInstalacionTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/CandadoDeRolAdministradorTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaAjustesAccesoTest.php && /home/cesar/bin/carga-segura dp5122-delta -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 --colors=never tests/Feature/VersionDelPaqueteCompartidoTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/RecordarElCorreoNoLaSesionTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/EscaladaDeRolesTest.php tests/Feature/Catalogo/PanelDeDispositivosTest.php tests/Feature/Catalogo/PanelDeVersionesTest.php tests/Feature/Catalogo/EnlaceDeInstalacionTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/CandadoDeRolAdministradorTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaAjustesAccesoTest.php > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/delta.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/delta.log'`
   Sale 0 si no hay fallos nuevos frente a BASE (`comparar.sh:12`, `comm -13`, sirve para un subconjunto). Fallo nuevo:
   no corregir, `bloqueo.md` (test, cola de `delta.log` y punto del delta que parece tocarlo) y detenerse. Suma, frente
   a la ronda 1, el formulario de roles de Shield (`NomenclaturaPermisosShieldTest`, `CandadoDeRolAdministradorTest`)
   y las páginas de MFA del paquete (`MfaDelPaqueteTest`, `MfaAjustesAccesoTest`).
9. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 '/home/cesar/bin/carga-segura dp5122-stan1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
10. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'a="$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" && php ./vendor/bin/pint --dirty --format agent && test "$(git -c core.fsmonitor= diff -- "*.php" | sha256sum)" = "$a"'`

Commit: `git -c core.fsmonitor= commit -m "fix(deps): sube Filament a 5.12.2 y su piso a ^5.12.2 por los avisos de seguridad del 28-nov (filament-shield, laravel-permission, muni-ui y muni-mfa quedan fijos; content-hash del candado al día)" --only -- composer.json composer.lock CLAUDE.md tests/Unit/ComposerLockDeReleaseTest.php`
Tras el commit (el hook `pre-commit` corre gitleaks y, si hay `.php`, Pint): volver a registrar exactamente estos
literales, y solo estos; tienen que seguir en 0. Si el hook corta o alguno sale ≠ 0: `bloqueo.md`.
- verificación 4: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all && python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)" && test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- composer.json)" = "$(printf "1\t1\tcomposer.json")"'`
- verificación 5: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- CLAUDE.md)" = "$(printf "1\t1\tCLAUDE.md")" && grep -qF "| filament/filament | \`v5.12.2\` — piso \`^5.12.2\` por los avisos de seguridad del 2026-11-28 |" CLAUDE.md && test "$(git -c core.fsmonitor= diff --numstat 03339c044b15a6e25a45a49ff73471f444ef3e60 -- tests/Unit/ComposerLockDeReleaseTest.php)" = "$(printf "2\t2\ttests/Unit/ComposerLockDeReleaseTest.php")" && test "$(grep -c 17183696afc3072b729e706452d222ce tests/Unit/ComposerLockDeReleaseTest.php)" = 2'`
- verificación 6: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(git -c core.fsmonitor= diff --name-only 03339c044b15a6e25a45a49ff73471f444ef3e60 -- . | grep -vxE "composer\.json|composer\.lock|CLAUDE\.md|tests/Unit/ComposerLockDeReleaseTest\.php|\.superpowers/.*")" && test -z "$(find vendor -type f -links +1 | head -1)"'`

## Tarea 2: republicar los assets de Filament 5.12.2 (commit propio)

1. **Rojo real antes de republicar** (assets de 5.12.0 contra vendor de 5.12.2):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo '/home/cesar/bin/carga-segura dp5122-assets0 -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log 2>&1; rc=$?; tail -n 30 /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log; exit $rc'`
   Causa, registrada enseguida en verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'grep -E "^ *Tests: +[0-9]+ failed" /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log && grep -F "public/js/filament/" /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/assets-rojo.log'`
   (la lista de desfasados de `AssetsDeFilamentAlineadosTest.php:37,44`). Si no: `bloqueo.md`.
1b. `vendor/` en 5.12.2 antes de publicar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if len(m) >= 10 and set(m.values())=={\"v5.12.2\"} else 1)" && test -f vendor/filament/forms/dist/components/select.js && test -f public/js/filament/forms/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f public/js/filament/tables/components/columns/select.js && test -f vendor/filament/filament/dist/index.js && test -f public/js/filament/filament/app.js'`
   (lee `vendor/composer/installed.json`, sin credenciales ni formato de `composer show`; y los seis archivos del `cmp` existen). Si sale ≠ 0, `vendor/` no está en 5.12.2: `bloqueo.md`.
2b. **Rojo de contenido, antes de `filament:upgrade`** (`cmp` sin `-s` imprime el byte que difiere; los archivos ya se comprobaron en el paso anterior): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 --rojo 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`
   (los JS publicados son los de BASE y los dos `select.js` cambian en 5.12.2 frente a 5.12.0 y a 5.12.1; `app.js`
   cambia de 5.12.0 a 5.12.2 y no de 5.12.1 a 5.12.2. Comprobado por el arquitecto el 2026-11-30 con `cmp` entre los
   `dist/` de 5.12.0, 5.12.1 y 5.12.2 y el `public/` de dispositivos y rrhh en BASE).
   Si sale 0: `bloqueo.md`.
2. Reproducir el `post-autoload-dump` del CI (parte 2):
   `/home/cesar/bin/carga-segura dp5122-upgrade -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade`
3. Listar: `git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/`.
   - Si aparece **cualquier ruta fuera de** `^public/(js|css|fonts)/filament/`: detenerse y reportar sin commitear.
   - Si la lista está vacía: `bloqueo.md` y detenerse (5.12.1 y 5.12.2 cambian JS compilado: una
     lista vacía dice que `vendor/` o el comando no son los esperados). No se registra ningún rojo.
4. Commit con **solo** las rutas que cambiaron (las nuevas necesitan `git add` antes de `--only`):
   `mapfile -t R < <(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/ | cut -c4-) && test ${#R[@]} -gt 0 && test -z "$(printf "%s\n" "${R[@]}" | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= add -- "${R[@]}" && git -c core.fsmonitor= commit -m "chore(deps): republica los assets de Filament 5.12.2 en public/" --only -- "${R[@]}"`

Verificación (en verde, **tras el commit**):
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'test -z "$(git -c core.fsmonitor= show --name-only --format= HEAD | grep -vE "^public/(js|css|fonts)/filament/")" && git -c core.fsmonitor= show -s --format=%s HEAD | grep -qF "assets de Filament 5.12.2"'`
2. Lo mismo que exige `ci.yml:127-131`, idempotente sobre HEAD: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura dp5122-upgrade2 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --exit-code -- public/js/filament public/css/filament public/fonts/filament && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'`
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura dp5122-assets -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 --colors=never tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php'`
4. Alcance del commit: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 03339c044b15a6e25a45a49ff73471f444ef3e60 "composer\.json|composer\.lock|CLAUDE\.md|tests/Unit/ComposerLockDeReleaseTest\.php|public/(js|css|fonts)/filament/.*"'`

Verificaciones de la ronda 2 (tras el commit):
- Contenido republicado, mismo literal que el rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 'cmp vendor/filament/forms/dist/components/select.js public/js/filament/forms/components/select.js && cmp vendor/filament/tables/dist/components/columns/select.js public/js/filament/tables/components/columns/select.js && cmp vendor/filament/filament/dist/index.js public/js/filament/filament/app.js'`

## Sin Tarea 3 (el delta no rompe nada en este repo)

No hay Tarea 3. Evidencia (Diagnóstico): ningún campo de texto queda sobre columna no textual sin `->numeric()`
(revisión manual de los 16, porque la heurística no ve `$tabla->`), ningún `Select` múltiple con enum, la única
acción con `->url()` no se llama por Livewire, `Ingresar` hereda `authenticate()` y `SolicitarRecuperacion` reescribe
`request()` con respuesta constante y usa métodos del padre que siguen iguales en 5.12.2. Los tests de esas zonas se
corren en la Tarea 1 (verificación 8). Regla: si la suite final muestra un fallo nuevo frente a BASE, el constructor
no corrige nada, escribe `bloqueo.md` y se detiene (ver Final).

## Final

Registrar con `final`, en este orden:
1. Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura dp5122-suitef -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122 --colors=never > /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar-completa.sh /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/suite-final.log'`
   Sin fallos nuevos frente a BASE. **Si hay fallos nuevos: no corregir nada**; escribir `bloqueo.md` con los nombres
   de los tests, la cola del log y cuál punto del delta del Diagnóstico parece tocarlos, y detenerse (el arquitecto
   agrega la Tarea 3 con su test en rojo).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final '/home/cesar/bin/carga-segura dp5122-stanf -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
3. Criterio de cierre, **cero avisos de cualquier paquete**: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh'`
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 03339c044b15a6e25a45a49ff73471f444ef3e60 && python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 03339c044b15a6e25a45a49ff73471f444ef3e60 v5.12.2'`
5. Alcance, árbol limpio y vendor sin enlaces: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'bash /home/cesar/ai-worktrees/_planes/filament-5122/alcance.sh 03339c044b15a6e25a45a49ff73471f444ef3e60 "composer\.json|composer\.lock|CLAUDE\.md|tests/Unit/ComposerLockDeReleaseTest\.php|public/(js|css|fonts)/filament/.*"'`
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'red-team-fuzzer --base 03339c044b15a6e25a45a49ff73471f444ef3e60 .'`
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 final 'universal-pattern-detector --with-semgrep --base 03339c044b15a6e25a45a49ff73471f444ef3e60 .'`

Informe en `.superpowers/minimax/filament-5122/reporte.md` (incluye la línea obligatoria «cambio de comportamiento sin
test: `->profile(isSimple: false)` pasa a exigir verificación del correo nuevo con 5.12.1; decidirlo antes de
fusionar a `main`» y «E2E del navegador pendiente en CI»): commits, líneas `Tests:` de BASE y final, salida de
`audit-cero.sh`, lista de assets commiteados y cualquier desviación.

## Respuesta a la crítica (ronda 2)

- 1 (Pint en rojo siempre): la verificación 10 ahora compara el `sha256` del `git diff` de los `.php` antes y después
  de `pint --dirty`; pasa con el test modificado y sin commitear.
- 2 (contingencia de la verificación 8): reemplazada por `comparar.sh` contra `suite-base.log`.
- 3 (`gh auth token` en línea): receta = `composer-privado.sh`.
- 4 (update abierto): `livewire/livewire` fuera del update; `solo-filament.py` en la verificación 2 y en Final 4.
- 5 (rojo encadenado): dos `--rojo` separados; `audit-cero.sh` con salida 2 no vale.
- 6 (`sin-mayores.sh` en vacío): reemplazado por `solo-filament.py`, que exige al menos un cambio.
- 7 (barrido): ampliado con evidencia del vendor de Shield y de Filament 5.12.2; humo con Shield y MFA. Corregido el
  diagnóstico del `->url()` (son dos ítems de menú).
- 8 (hook): declarado en las reglas; re-verificación del numstat tras el commit.
- 9 (escáneres): regla exacta en las reglas; herramientas comprobadas en el Paso 0.
- 10 (`APP_ENV=testing` en `filament:upgrade`): **se rebate**. `filament:upgrade` publica los assets que registran
  `FilamentAsset::register`/`->assets()`. Ni `app/` ni los paquetes de `vendor/muni-graneros/*` ni `filament-shield`
  registran assets (grep del 2026-11-30 sobre `/home/cesar/Dev/muni/dispositivos-graneros/vendor`), y ningún archivo
  de `app/` que registre assets depende del entorno: los assets publicados son solo los de `filament/*`, iguales en
  cualquier `APP_ENV`. La verificación 2 de la Tarea 2 queda con `APP_ENV=testing`.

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
  que fija el literal y basta actualizarlo; aquí ya existe uno equivalente: `tests/Unit/ComposerLockDeReleaseTest.php` fija el
  `content-hash` del manifiesto y la Tarea 1 actualiza su literal; devolver el piso a `^5.10` lo rompe.
- 1 (rojos con cualquier fallo): el candado y el rojo de assets dejan log y su causa se registra en verde (`1 failed,
  5 passed` con el test de `:145`; la lista `public/js/filament/` de `AssetsDeFilamentAlineadosTest`).
- 2 (rojo de `audit-cero.sh`): reemplazado por la verificación verde que exige salida 1 y avisos de `filament/*`.
- 3 (`composer validate` sin línea base): verificación 6 del Paso 0.
- 4 (PHPStan y memoria): **se acepta**: `-d memory_limit=1G --memory-limit=1G`, como `ci.yml:142`.
- 5 (Diagnóstico): corregida la frase del barrido (`barrido-string.py:14` usa `$\w+->`) y `ci.yml:127-131`. El
  cambio de correo del perfil queda como línea obligatoria del informe.

## Fuera de alcance

- Push, PR y CI (los hace el arquitecto).
- `bezhansalleh/filament-shield` 4.3.x, `spatie/laravel-permission` 8.x, `laravel-muni-ui` ≠ 0.19.0,
  `laravel-muni-mfa` ≠ 1.26.2, `laravel-muni-shared` ≠ 1.24.0, subir laravel/framework o livewire.
- Update de `symfony/*` y `league/csv`: BASE no tiene avisos; si aparecen, se reporta (Tarea 1 paso 9).
- Agregar `config.platform` a `composer.json`; las demás filas (desactualizadas) de la tabla de versiones de
  `CLAUDE.md`; cualquier otra línea de `ComposerLockDeReleaseTest.php`.
- Reescribir `SolicitarRecuperacion::request()` para usar el `Timebox` de Filament (ya responde constante y el broker
  cronometra; si se quisiera, es otra tarea con su test).
- Código de la aplicación, otros tests, workflows, `Dockerfile`, `vite`/`npm`, salvo lo que diga una tarea.
- Corregir fallos de la suite: si aparece uno nuevo se reporta; los previos de BASE no se tocan.
- Crear, leer o editar el archivo de entorno de Laravel o su plantilla; tocar `~/.claude`, el arnés de revisión,
  `verificar.sh`, los ayudantes de `/home/cesar/ai-worktrees/_planes/filament-5122/` o el cupo de `carga-segura`.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
