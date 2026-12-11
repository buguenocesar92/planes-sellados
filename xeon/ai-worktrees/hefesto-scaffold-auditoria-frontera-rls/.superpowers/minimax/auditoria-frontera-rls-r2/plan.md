# Ronda 2 — auditoría hefesto-scaffold: frontera VPN del backoffice (S1) y RLS del MVP Supabase (S3)

> Plan nuevo `auditoria-frontera-rls-r2` (10-dic). **No reescribe** el sellado `auditoria-frontera-rls` (2-dic): lo
> continúa. Alcance, archivos, tests de aceptación y mensajes de commit son los de la ronda 1; cambian la base, los
> números de línea medidos hoy, el repo/PR (Hefesto-spa, PR #191) y el comando de evidencia remota
> (`ci-github.sh`, regla de la skill «Suites en GitHub»). Zona sensible (frontera de red y RLS): sin merge, PR
> abierta con CI verde y pendiente de confirmación de otra casa.

- Repo: `Hefesto-spa/hefesto-scaffold` (Hefesto). Rama local `fix/auditoria-frontera-rls`, con upstream
  `origin/bugfix/claude-auditoria-frontera-rls` = **PR #191** (borrador, base `develop`).
- Worktree: `/home/cesar/ai-worktrees/hefesto-scaffold-auditoria-frontera-rls` (trabajar solo aquí).
- Base: `origin/develop` fusionado hoy en la rama (HEAD `40078961`, 0 commits por detrás de develop). Sobre develop la
  rama solo añade los dos tests en rojo: `git diff --stat origin/develop HEAD` = `tests/Feature/FronteraVpnDelBackofficeTest.php`
  (266 líneas) y `tests/Generador/RlsDelMvpSupabaseTest.php` (235 líneas).
- Versiones del lock (medidas hoy): laravel/framework v13.45.0, livewire/livewire v4.4.10, filament/filament y
  filament/actions v5.12.4 (ref de actions `cd32715`, la que la ronda 1 ya había revisado: añade `AuthenticateDownload`
  y conserva el grupo `filament.actions`), pestphp/pest v4.x.

## Estado de la ronda 1 (medido hoy, 10-dic)

- `.superpowers/minimax/auditoria-frontera-rls/verificacion.txt`: `tarea=1 rojo=0 exit=0` (`php -l` del test de T1);
  `tarea=3 rojo=1 exit=1` (rojo local de la capa de texto de RLS: el `--rojo` registra 1 porque el comando falló,
  es decir, el rojo esperado); cuatro registros `gh pr checks 191 … --watch` con `rojo=1 exit=1` (rojos remotos de T1
  y T3; son de la ronda 1, en el slug viejo: en esta ronda la evidencia remota es solo
  `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold`). **No hay ningún commit de implementación**: Fase V de T1, T2 completa y Fase V de T3 sin empezar. No hubo
  `revision-*.md` (ni CAMBIOS que atender): la ronda 1 se detuvo en el PUNTO DE CONTROL 1.
- PR #191 hoy: `Pint + Pest` y `CI listo` en **fail** (el rojo esperado de los tests), el resto en pass/skipping.
- Los dos hallazgos siguen abiertos en develop (medido con `git grep` sobre `origin/develop`):
  - `app/Providers/AppServiceProvider.php:282-296`: `Livewire::addPersistentMiddleware([TwoFactorAuthentication::class,
    AcotarVidaDeSesion::class, SinCacheParaAutenticados::class])`, sin `EnsureVpnOrTunnelAccess`.
  - `:302-306` subida temporal `['throttle:60,1','auth','mfa']` y `:307` `FilePreviewController::$middleware = ['web','auth','mfa']`.
  - `routes/web.php:74-81` (`/verificar-mfa`) y `routes/api.php:25` (`onboarding`): sin frontera (sin cambios desde la
    base de la ronda 1: `git diff a62d497a HEAD -- routes/` vacío).
  - `presets/inertia-react/archivos/routes/consola.php:158-176`: sin frontera.
  - `presets/mvp-supabase/archivos/database/migrations/001_init.sql:50-52,58-61,63-65`: las tres políticas de `records`
    siguen con `owner_id = auth.uid()` sin membresía.
- Desde la base de la ronda 1 (`a62d497a`) no cambió `routes/` ni `bootstrap/`; `AppServiceProvider.php` solo ganó
  enlaces del asistente en `register()` (por eso se corren las líneas); `composer.json` subió filament a ^5.12.3 y
  laravel a ^13.45.
- **PR solapada, fuera de este carril:** #189 (`feature/calidad-barrido-20261201`, borrador, BEHIND) commit `f8fca320`
  «la frontera VPN del panel cubre también las acciones Livewire» toca `AppServiceProvider.php` y añade
  `tests/Feature/FronteraVpnEnAccionesLivewireTest.php`. Esta ronda no la toca ni la espera; si #189 llega antes a
  develop, el orquestador resuelve el conflicto en la fusión (este plan es superconjunto: cubre además subidas,
  previsualización, `/verificar-mfa`, onboarding, descargas de Filament, consola y RLS). Se avisa a César.

## Preparación (una sola vez, antes de la Tarea 1; no es verificación)

1. El `vendor/` del worktree está desfasado del `composer.lock` tras fusionar develop (instalado: filament/actions
   v5.11.0 y livewire v4.4.8; lock: filament/actions v5.12.4 ref `cd32715`, livewire v4.4.10, laravel/framework
   v13.45.0). Pint y el Pest puntual del host necesitan el vendor del lock:
   `cd /home/cesar/ai-worktrees/hefesto-scaffold-auditoria-frontera-rls && ~/bin/carga-segura frontera-composer -- composer install --no-interaction --no-progress --prefer-dist`
   (usa `~/.config/composer/auth.json` del host para los tres repos vcs privados de `composer.json:102-110`).
   Si falla por credenciales: **detenerse**, escribir `bloqueo.md` con el error literal; no copiar `vendor/` de otro
   checkout. Es instalación de dependencias, sin docker.
2. `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportada: los comandos que `verificar.sh`
   registra usan `$S` dentro de comillas simples y se expanden en su shell hijo).
3. Tras `composer install` (que corre `filament:upgrade` en `post-autoload-dump` y fija `core.hooksPath .githooks`),
   `git status --porcelain`: si cambió algo **versionado** (p. ej. `public/js/filament`, `public/css/filament`),
   `bloqueo.md` con la lista y detenerse; no commitearlo ni restaurarlo sin decirlo.
4. Re-comprobar las trampas en el vendor nuevo (lectura, sin registrar). Además:
   `grep -rn "\['memo'\]\['route'\]" vendor/livewire/livewire/src` debe mostrar la comprobación de `memo.route`
   (la razón de la Tarea 0); anota archivo y línea en el informe. Y: `grep -n "Str::before" vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`
   debe mostrar la comparación `Str::before(..., ':')` y `grep -n "filament.actions" vendor/filament/actions/routes/web.php vendor/filament/actions/src/ActionsServiceProvider.php`
   debe mostrar el grupo `filament.actions` en las rutas de descarga y su definición. Además
   `grep -rn "AuthenticateDownload" vendor/filament/actions/routes vendor/filament/actions/src`: anota en el informe en
   qué lista de middleware queda `AuthenticateDownload` y si corre antes que `SubstituteBindings`; eso fija el código
   esperado del caso 8 en el rojo (ver PUNTO DE CONTROL 1, punto 4). Si alguno no aparece: `bloqueo.md`
   con la salida literal y detenerse (la forma del arreglo de la Tarea 1 depende de ambos).

Cómo se corre cada cosa en este worktree (ajuste 2-dic; nada usa docker):
- Pest puntual en el host, **solo** para los archivos de `tests/Generador/` que nombra este plan:
  `~/bin/carga-segura frontera-pest -- ./vendor/bin/pest <archivos>`. Nunca `make test`, nunca `tools/dev/test-aislado.sh`,
  nunca Pest sin archivos ni un test de `tests/Feature/` (necesitan MariaDB: van por CI).
  Si uno de esos tests de `Generador` falla por conexión a base o por algo ajeno al test, `bloqueo.md` con el error
  literal y esa verificación queda solo remota; no se inventa configuración de base.
- Pint por archivo: `./vendor/bin/pint <archivos PHP de la tarea>` antes de cada commit (el CI corre `pint --test`
  sobre todo el repo: un test sin formatear pondría el rojo en el paso equivocado).
- Sintaxis: `php -l <archivo>`.
- Pest con MariaDB/PostgreSQL, Pint completo y PHPStan nivel 8: **solo en CI**. PHPStan, Pint completo y
  `composer audit` van en el job estático (`ci.yml:98-105`); Pest con MariaDB y PostgreSQL va en el job `tests`
  («Pint + Pest», `ci.yml:107…`).
- Evidencia remota (la registra **el orquestador**, nunca el constructor), literal de la coordinación 2-dic:
  - Rojo: `bash $S/verificar.sh auditoria-frontera-rls-r2 <N> --rojo 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
  - Verde y final: `bash $S/verificar.sh auditoria-frontera-rls-r2 <N|final> 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
  - El PR es el #191 (`bugfix/claude-auditoria-frontera-rls` → `develop`, borrador). `ci-github.sh` toma el `HEAD`
    local como commit y falla con 3 si no está publicado.
  - Justo después de cada push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks antes de
    correr `verificar.sh`. Ese mensaje **no** vale como rojo, ni un check pendiente: el rojo es solo con checks
    registrados y terminados.
  - Un rojo remoto solo vale si falla el paso «Pest» del job `tests` por los tests de la tarea. El orquestador lo
    comprueba con `gh run view <id> -R Hefesto-spa/hefesto-scaffold --log-failed` y busca el nombre del archivo de
    test. Si el rojo viene de Pint, PHPStan, `composer audit` u otro workflow, **no** es el rojo de la tarea: se corrige
    y se vuelve a empujar.

## Diagnóstico

### S1 — confirmado. La frontera VPN solo cubre la carga de páginas de Filament

- La frontera es `App\Http\Middleware\EnsureVpnOrTunnelAccess` en modo `admin`
  (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:27-29,40-53`): con `headless.vpn_only_admin` distinto de `false`
  exige IP dentro de `headless.vpn_cidrs` (por omisión `100.64.0.0/10,fd7a:115c:a1e0::/48`, `config/headless.php:15,29,33`)
  y si no, `abort(403)`.
- Solo se cuelga en el panel: `app/Providers/Filament/AdminPanelProvider.php:211-212`
  (`->middleware([EnsureVpnOrTunnelAccess::class.':admin', …])`, sin `isPersistent`).
- **Livewire**: la lista persistente es `app/Providers/AppServiceProvider.php:282-296`
  (`TwoFactorAuthentication`, `AcotarVidaDeSesion`, `SinCacheParaAutenticados`): la frontera no está. Las acciones del
  panel viajan por `POST /livewire-{hash}/update`, que solo reaplica los persistentes tomados de la ruta de origen.
  Resultado: con una cookie de sesión verificada, desde Internet se opera el panel por Livewire aunque `GET /admin`
  dé 403. Mismo patrón y mismo motivo que ya documenta `.ai/rules/middleware-del-panel.md` («`authMiddleware` solo
  cubre la primera carga»).
- **Subida temporal y previsualización** de Livewire: `app/Providers/AppServiceProvider.php:302-307`
  (`['throttle:60,1','auth','mfa']` y `FilePreviewController::$middleware = ['web','auth','mfa']`): sin frontera.
  Estos dos endpoints no llevan snapshot, así que el mecanismo persistente no los alcanza.
- **`/verificar-mfa`**: `routes/web.php:74-81` (`RequestContextMiddleware`, `auth`, `sesion.acotada`, `sin-cache`, CSP):
  sin frontera; es además un componente Livewire (`App\Livewire\VerificarMfa`).
- **`/api/onboarding/*`**: `routes/api.php:25-32` (`RequestContextMiddleware`, `web`, `auth`, `mfa`, `sin-cache`): sin
  frontera.
- **Consola Inertia** (preset): `presets/inertia-react/archivos/routes/consola.php:158-176` (`web`, `auth`,
  `auth.session`, `throttle:consola`, `sesion.acotada`, `mfa`, `SinCacheParaAutenticados`, `HandleInertiaRequests`):
  sin frontera; sirve el escritorio y `/consola/eventos` (bitácora completa).
- **Descargas de Filament** (B1 de la crítica): `vendor/filament/actions/routes/web.php:9-18` registra
  `GET /filament/exports/{export}/download` (`filament.exports.download`) y
  `GET /filament/imports/{import}/failed-rows/download` (`filament.imports.failed-rows.download`) con el grupo
  `filament.actions`, que `vendor/filament/actions/src/ActionsServiceProvider.php:35` define en `packageRegistered()`
  como `['web']` a secas. Fuera del panel, sin frontera, sin `auth` en la ruta (el controlador autoriza contra el
  usuario de la sesión: `DownloadExport.php:17-36`) y sin snapshot, así que el persistente no las alcanza. Con una
  cookie robada, desde Internet se baja el CSV/XLSX de cualquier `ExportAction` de un sistema generado aunque `/admin`
  dé 403. Versiones posteriores del paquete (cachés `fe7e8dd`, `cd32715`) añaden `AuthenticateDownload` pero conservan
  el grupo `filament.actions`: el arreglo sobre el grupo sobrevive a la actualización.
  - Punto de enganche verificado en el framework (`vendor/laravel/framework/src/Illuminate/Routing/Router.php:1094-1101`,
    `prependMiddlewareToGroup`): solo antepone si el grupo ya existe. Todos los `register()` (incluido
    `packageRegistered()`) corren antes de cualquier `boot()`, así que en `AppServiceProvider::boot()` el grupo existe.
    Los grupos se expanden al despachar (`Router::gatherRouteMiddleware`, `:832-835`), no al cachear rutas: funciona
    también con `route:cache`.
  - **Anteponer, no `push`**: con `pushMiddlewareToGroup` la frontera quedaría detrás de `SubstituteBindings` del grupo
    `web`, que consulta la tabla `exports` antes de cortar (y en el scaffold esa tabla no existe: 500 en vez de 403).
    Antepuesta, corta por IP antes de sesión y bindings, igual que en el panel (`AdminPanelProvider.php:212`, primera).
- **Falta una invariante**: el plan cerraba la frontera punto por punto. Sin un test que recorra todas las rutas, la
  próxima ruta autenticada de un paquete o de un sistema derivado nace sin frontera. Criterio verificado contra el
  código: una ruta es «del backoffice» si su middleware resuelto (`Router::gatherRouteMiddleware`, que expande grupos,
  alias y middleware de controlador) contiene `Illuminate\Auth\Middleware\Authenticate` (alias `auth`),
  `Filament\Http\Middleware\Authenticate` (`AdminPanelProvider.php:241-242`) o `App\Http\Middleware\TwoFactorAuthentication`
  (alias `mfa`, `bootstrap/app.php:139`), **o** si su nombre empieza por `filament.` (las descargas no llevan `auth`:
  solo el nombre las delata). Excepciones, por qué:
  - `headless.v1.*` y `observability.health.ready` / `observability.metrics` (`routes/api.php:34-57,72-77` (sin cambios al 10-dic)): llevan
    `mfa` pero tienen su propia frontera, la misma clase en modo `api`/`webhook` (VPN o túnel + token Headless). El
    test exige que la lleven.
  - `observability.health.live` (`routes/api.php:69-70`): sonda de vida pública del grupo `api`, sin sesión ni datos;
    `mfa` no hace nada sin usuario.
  - No necesitan excepción (el criterio no las toca): `salir` (`routes/web.php:52-58`, sin `auth`), `livewire.update`
    y `default-livewire.update` (`['web', RequireLivewireHeaders]`, cubiertas por el persistente), el sitio, `/up`,
    `/healthz`, `/readyz`, los recursos JS/CSS de Livewire y `/_boost/browser-logs`.
- Contexto que agrava: `config/despliegue.php:13` (`HEFESTO_ROL` = `completo` por omisión) y
  `App\Http\Middleware\FronteraDeRol` (`completo` sirve todo), así que en `docker-compose.prod.yml` la única barrera de
  red es este middleware. No se toca en este plan (ver «Decisiones del dueño»).

**Dos trampas verificadas en el código instalado, que deciden la forma del arreglo:**

1. **El persistente se registra SIN parámetro.** Livewire compara así
   (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:203-211`, medido en la ronda
   1 sobre v4.4.8; el paso 4 de la Preparación lo re-comprueba sobre v4.4.10, la del lock):
   `Str::before($middlewareDeLaRuta, ':') == $persistente`. El middleware de la ruta llega como
   `App\Http\Middleware\EnsureVpnOrTunnelAccess:admin`; `Str::before` lo deja en el nombre de clase y lo compara con la
   entrada de la lista. Por eso la entrada debe ser `EnsureVpnOrTunnelAccess::class` **a secas**: Livewire reaplica
   después la versión de la ruta, con su `:admin`. Si se registra `EnsureVpnOrTunnelAccess::class.':admin'` la
   comparación nunca calza y la frontera no se reaplica (falla silenciosa). Es exactamente lo que haría
   `->middleware([...], isPersistent: true)` de Filament (`vendor/filament/filament/src/Panel/Concerns/HasMiddleware.php:33-44`
   pasa la cadena con `:admin` tal cual a `Livewire::addPersistentMiddleware`): **el arreglo sugerido por el informe con
   `isPersistent: true` no funciona** y no se usa.
2. **El alias `vpn.admin` NO es el modo admin.** `bootstrap/app.php:144-146` mapea `vpn.admin`, `headless.token` y
   `headless.webhook` a la misma clase sin parámetro; `handle(..., string $mode = 'api')` cae en el modo API, que exige
   Bearer token de Headless (`EnsureVpnOrTunnelAccess.php:25,36,55-110`). Escribir `'vpn.admin'` en una ruta del
   backoffice daría 401 a todo el mundo. Las rutas usan siempre `EnsureVpnOrTunnelAccess::class.':admin'`.

- Ojo con la suite: `phpunit.xml:31` fija `HEFESTO_ADMIN_VPN_ONLY=false`, así que los tests existentes no ven la
  frontera y no se rompen; los tests nuevos la encienden con `config()->set('headless.vpn_only_admin', true)`, como
  `tests/Feature/HeadlessApiAutoEndpointsTest.php:300-311`.
- Modelos de test: `tests/Feature/MfaProtegeAccionesTest.php:94-205` (actualización de Livewire real y firmada con
  `Checksum::generate`, `memo.path` reetiquetado, URI con hash de `HandleRequests::getUpdateUri()`) y
  `tests/Feature/HeadlessApiAutoEndpointsTest.php:300-311` (`withServerVariables(['REMOTE_ADDR' => …])`).
  Para la consola: `presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSinCacheTest.php:36-58`.
- Dónde corren los tests del preset: viajan al proyecto generado y corren en `.github/workflows/generador.yml:167-260`
  (solo en push/manual: en PR se genera `astro-react`, `:172-176`). En el scaffold, el equivalente es un candado sobre
  el archivo del preset en `tests/Generador/` (precedente: `tests/Generador/TablaDeLaConsolaNoDesbordaLaPaginaTest.php:8-12`).

### S3 — confirmado. RLS del preset `mvp-supabase` deja al ex miembro leer y borrar lo suyo

- `presets/mvp-supabase/archivos/database/migrations/001_init.sql:50-52`: `records_select_member` usa
  `owner_id = auth.uid() or public.is_org_member(organization_id)` → el dueño lee aunque ya no sea miembro.
- `:58-61`: `records_update_owner` con `using (owner_id = auth.uid())` (sin membresía; el `with check` sí la exige, así
  que hoy el ex miembro recibe un error de RLS en vez de «0 filas»: se corrige igual por coherencia).
- `:63-65`: `records_delete_owner` con `using (owner_id = auth.uid())` → el ex miembro borra lo que creó.
- `:35-40`: `is_org_member` es `security invoker` y lee `organization_memberships`, cuya política
  `memberships_select_self` (`:46-48`) deja ver las propias filas: sirve tal cual dentro de las políticas.
- El archivo es idempotente (`create … if not exists`, `create or replace function`, `drop policy if exists` antes de
  cada `create policy`): se corrige **en el mismo `001_init.sql`** y un MVP ya creado se arregla volviendo a correrlo
  (nota en CHANGELOG). No hay numeración de migraciones que respetar: Laravel ignora los `.sql` y nada los aplica solo.
- Test existente que solo mira texto: `tests/Generador/CascaronesDETest.php:36-47` (sigue pasando: los nombres de
  política no cambian). Postgres para el test de comportamiento: el CI ya levanta `postgres:17-alpine` como superusuario
  `sistema` y exporta `PORTABILIDAD_PGSQL_*` (servicio en `.github/workflows/ci.yml:131-141`, variables en `:158-160`); el patrón de conexión y de
  omisión sin host es el de `tests/Feature/MigracionesPortablesTest.php:32-67,89-95`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son cuatro líneas de middleware en rutas y listas ya existentes y
  tres políticas SQL corregidas: un arreglo de causa sobre mecanismos del framework (middleware persistente de
  Livewire, RLS de PostgreSQL), sin tres variantes concretas ni acoplamiento probado que un patrón resuelva.

## Reglas para el constructor

- **Ronda 2: los tests de T1 y T3 YA están commiteados** (`6bf2f70a` y `74023480`) y su rojo remoto lo registra el
  orquestador en el PUNTO DE CONTROL 1. **No los recrees, no los edites, no los formatees**, salvo la edición exacta
  de la Tarea 0 (`memo.route` en `fronteraActualizacion`). Si `pint --test` falla en uno de los dos tests congelados:
  `bloqueo.md` con la salida y detenerse; solo se formatean los archivos que tú creas o editas. Comprobación mecánica
  (sin registrar), que se hace **solo** en el paso 2 de la Tarea 0, después de su edición (nunca en la Preparación ni
  antes de editar: antes de la Tarea 0 el test todavía no tiene `$ruta =` ni las líneas de `memo.route` y el `diff` no
  sale vacío): extraer a `/tmp/frontera-r2/` el bloque
  ```` ```php ```` completo que sigue a «Test completo `tests/Feature/FronteraVpnDelBackofficeTest.php`» (Tarea 1) como
  `frontera.php`, y el que sigue a la línea literal «Test completo `tests/Generador/RlsDelMvpSupabaseTest.php`» (Tarea 3) como `rls.php`
  (la misma forma de ancla que para `frontera.php`; la ruta suelta aparece antes en el plan), y correr
  `diff -u /tmp/frontera-r2/frontera.php tests/Feature/FronteraVpnDelBackofficeTest.php` y
  `diff -u /tmp/frontera-r2/rls.php tests/Generador/RlsDelMvpSupabaseTest.php` sobre el **árbol de trabajo**. Si alguna
  salida no está vacía (salvo diferencias de solo espacios al final de línea que Pint aplicó en la ronda 1:
  comprobarlo con `diff -u -b`), `bloqueo.md` con la salida y detenerse. Los únicos tests que creas son los dos de T2.
- TDD estricto por tarea: crear el test **copiado tal cual** de este plan. Lo local se registra tú mismo con
  `bash $S/verificar.sh auditoria-frontera-rls-r2 <N> [--rojo] '<comando local literal de la tarea>'`. Lo remoto
  (`bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold`) lo registra **solo el orquestador**: tú commiteas, te detienes en el «PUNTO DE CONTROL» y no
  corres `gh`.
- Orden de trabajo de la ronda 2: Preparación → **Tarea 0** → rojo **local** de la capa de texto de T3 (Tarea 3,
  «Fase R») → **PUNTO DE CONTROL 1: esperar al orquestador** (empuja y registra los rojos remotos de T1 y T3). Luego
  **Fase V**: implementación de T1 → T2 completa (creas
  sus dos tests, rojo y verde locales; va después de T1 porque su viñeta de CHANGELOG cuelga de la entrada de T1) →
  implementación de T3, cada una con su commit → puntos 1-4 de «Verificación final» → PUNTO DE CONTROL 2. En T2 los
  commits se parten en «test» (`test(seguridad): <lo que prueba>, en rojo`) e «implementación» (mensaje del plan).
- Al añadir un `use` (p. ej. `use App\Http\Middleware\EnsureVpnOrTunnelAccess;`) hazlo **en la misma edición** que su
  primer uso: el hook de Pint de la sesión borra los imports sin uso. Antes de cada commit, `grep -n "EnsureVpnOrTunnelAccess"`
  en cada archivo PHP tocado debe mostrar el `use` y al menos un uso.
- Si `~/bin/carga-segura` deja un trabajo esperando más de 30 minutos (compuerta de memoria), no lo rodees ni subas
  cupos: `bloqueo.md` con la última línea que imprimió, y sigue con lo que no lo necesita (ediciones, `php -l`);
  si es `composer install`, detenerse.
- Si el hook `pre-commit` (Pint/PHPStan de `.githooks/pre-commit`) falla, `bloqueo.md` con la salida literal y
  detenerse; **prohibido** `--no-verify`, `PHPSTAN_HOOK_OMITIR` o cualquier variable `*_OMITIR`.
- Todo lo pesado (composer, Pest puntual) por `~/bin/carga-segura <nombre> -- <comando>`, **un trabajo a la
  vez**. No exportar variables `CARGA_*` ni subir cupos. Nada de docker, `tools/dev/test-aislado.sh`,
  `pest-con-postgres.sh`, `make test`, Pest completo ni PHPStan completo en el host (regla del 2-dic).
- No tocar `.env*` (el `.env` vacío que crean los scripts de test es suyo y está ignorado), `.githooks/`, `.github/`,
  `composer.json`, `composer.lock`, `phpunit.xml`, `phpstan.neon`, `tests/Pest.php`, `AdminPanelProvider.php`,
  `bootstrap/app.php`, ni la skill `minimax-con-arquitecto-claude` ni sus scripts, ni este `plan.md`, `base.txt`,
  `cambiados.txt` o `pest-con-postgres.sh`.
- No usar `isPersistent: true` de Filament ni registrar `EnsureVpnOrTunnelAccess::class.':admin'` en
  `Livewire::addPersistentMiddleware` (ver trampa 1). No usar el alias `'vpn.admin'` (ver trampa 2).
- Grupo `filament.actions`: `prependMiddlewareToGroup`, nunca `pushMiddlewareToGroup` ni `middlewareGroup(...)` (este
  último reemplazaría el `['web']` del paquete). No tocar `vendor/`.
- No ampliar la lista de excepciones de la invariante para que pase: si aparece una ruta del backoffice sin frontera
  que no está en este plan, `bloqueo.md` con la ruta literal.
- No cambiar los tests de aceptación para que pasen. Si uno es imposible, `bloqueo.md` con el error literal y seguir
  con las tareas independientes (las tres lo son).
- Sin push, merge, rebase, PR, tag ni cambio de rama: **el constructor no empuja ni abre PR**; eso es del orquestador
  en los puntos de control. Commits con `git commit --only -- <rutas>` (el índice puede
  compartirse), mensaje en español, **sin `Co-Authored-By` ni ninguna atribución a IA**.
- `NingunCandadoUsaToContainConMensajeTest` vigila los tests: no escribir `->toContain(x, 'mensaje')`.
- Nada de credenciales en código ni logs: las IP de los tests son de documentación (`203.0.113.0/24`) y CGNAT de
  Tailscale (`100.64.0.0/10`); las contraseñas de Postgres son las de prueba del CI.

## Tarea 0 (ronda 2): el test de T1 fija `memo.route`, como exige Livewire 4.4.10

Por qué: el lock trae livewire v4.4.10 y el CI lo instala. Desde 4.4.10 Livewire contesta **404** si `memo.route` del
snapshot no coincide con la ruta de `memo.path`, antes de reaplicar el middleware persistente
(`tests/Feature/MfaProtegeAccionesTest.php:117-119`, que ya lo resuelve en `:132` y `:147`). El test commiteado en la
ronda 1 (`tests/Feature/FronteraVpnDelBackofficeTest.php:83-107`, función `fronteraActualizacion`) cambia `memo.path` y
`memo.method` pero no `memo.route`: los casos 2 y 4 darían 404 (rojo por el motivo equivocado) y las contrapruebas 3 y
5 nunca pasarían. Es la **única** edición permitida sobre los tests congelados.

Pasos:
1. En `tests/Feature/FronteraVpnDelBackofficeTest.php`, función `fronteraActualizacion` (`:83-107`):
   - cambiar `app('router')->getRoutes()->match(Request::create($path, 'GET'));` por
     `$ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`;
   - justo después de `$snapshot['memo']['method'] = 'GET';` y antes de `unset($snapshot['checksum']);`, añadir las dos
     líneas de comentario y `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];`
     exactamente como en el bloque del test de la Tarea 1 de este plan (ya actualizado).
   - Nada más del archivo cambia.
2. Comprobación mecánica de congelado (la de «Reglas para el constructor»): ahora `diff -u` de ambos tests contra los
   bloques del plan debe salir vacío.
3. `bash $S/verificar.sh auditoria-frontera-rls-r2 0 'php -l tests/Feature/FronteraVpnDelBackofficeTest.php'` → salida 0.
4. `./vendor/bin/pint --test tests/Feature/FronteraVpnDelBackofficeTest.php` → salida 0 (si no, `./vendor/bin/pint` solo
   sobre ese archivo y repetir).
5. Commit: `git commit --only -- tests/Feature/FronteraVpnDelBackofficeTest.php -m "test(seguridad): la frontera VPN en acciones Livewire fija memo.route, como exige Livewire 4.4.10; sin eso el rojo era un 404"`.

Tests de aceptación: es el mismo test de la Tarea 1 (su rojo y su verde los da el CI en los PUNTOS DE CONTROL 1 y 2).
No tiene rojo propio: corrige el instrumento de medida.

Después de la Tarea 0 y del rojo local de la Tarea 3 («Fase R» de la Tarea 3): **PUNTO DE CONTROL 1: esperar al
orquestador.** No sigas con la Fase V hasta que te lo indique.

## Tarea 1: la frontera VPN cubre Livewire, subidas, `/verificar-mfa`, `/api/onboarding` y las descargas de Filament

Archivos:
- `tests/Feature/FronteraVpnDelBackofficeTest.php` (ya commiteado en la ronda 1; NO se crea ni se edita salvo la Tarea 0; el bloque de abajo es la referencia del `diff` de congelado).
- `app/Providers/AppServiceProvider.php`:
  - `use App\Http\Middleware\EnsureVpnOrTunnelAccess;`
  - en `Livewire::addPersistentMiddleware([...])` (`:282-296`) agregar `EnsureVpnOrTunnelAccess::class` **sin
    parámetro**, con un comentario corto: Livewire compara el nombre de clase antes de `:` y reaplica el de la ruta
    (con su `:admin`); con el parámetro en la lista no se reaplicaría nunca; y por eso no se usa `isPersistent` de
    Filament.
  - `livewire.temporary_file_upload.middleware` (`:302-306`) → `['throttle:60,1', EnsureVpnOrTunnelAccess::class.':admin', 'auth', 'mfa']`.
  - `FilePreviewController::$middleware` (`:307`) → `['web', EnsureVpnOrTunnelAccess::class.':admin', 'auth', 'mfa']`.
  - Actualizar el comentario de `:298-301` (la línea `:297` es en blanco y no se toca) para que diga que también llevan la frontera VPN.
  - Justo después, en el mismo `boot()`:
    `app('router')->prependMiddlewareToGroup('filament.actions', EnsureVpnOrTunnelAccess::class.':admin');`
    con un comentario corto: Filament registra las descargas de exportaciones e importaciones fuera del panel con el
    grupo `filament.actions` = `['web']`; va antepuesta para cortar por IP antes de que `SubstituteBindings` consulte
    la base; `prepend` solo actúa si el grupo existe, y en `boot()` ya existe (lo define `packageRegistered()`); si un
    día no existiera, `FronteraVpnDelBackofficeTest` lo detecta.
- `routes/web.php`: `use App\Http\Middleware\EnsureVpnOrTunnelAccess;` y, en `/verificar-mfa` (`:74-81`),
  `EnsureVpnOrTunnelAccess::class.':admin'` justo después de `RequestContextMiddleware::class`. Una línea de
  comentario en el bloque de `:60-73`: es pantalla del backoffice y es Livewire, así que va tras la VPN como el panel.
- `routes/api.php`: `use App\Http\Middleware\EnsureVpnOrTunnelAccess;` y en el grupo `onboarding` (`:25`)
  `[RequestContextMiddleware::class, EnsureVpnOrTunnelAccess::class.':admin', 'web', 'auth', 'mfa', 'sin-cache']`,
  con una línea en el comentario de `:16-24`.
- `.ai/rules/middleware-del-panel.md`: en «`authMiddleware` solo cubre la primera carga», un párrafo nuevo:
  «Middleware con parámetros (`EnsureVpnOrTunnelAccess:admin`): en `addPersistentMiddleware` va la clase SIN
  parámetro; Livewire compara `Str::before($m, ':')` y reaplica el de la ruta. Por la misma razón no sirve
  `isPersistent: true` de Filament. Y el alias `vpn.admin` es el modo API (sin parámetro): en rutas del backoffice
  se escribe `EnsureVpnOrTunnelAccess::class.':admin'`. Las descargas de Filament (`filament.actions`) van con
  `prependMiddlewareToGroup` en `AppServiceProvider::boot()`. Toda ruta nueva con `auth`, `mfa` o nombre `filament.*`
  nace con la frontera o el candado falla: `FronteraVpnDelBackofficeTest` recorre todas las rutas. El candado reconoce
  `auth`, el `Authenticate` de Filament, `mfa` y nombres `filament.*`; paneles protegidos por gate (`can:`, `Authorize`
  de Horizon, Pulse o Telescope), `auth.basic` o solo firma NO los detecta: llevan `EnsureVpnOrTunnelAccess::class.':admin'` a mano. Y al retirar o
  renombrar una página del panel, Livewire ya no reaplica nada a un snapshot viejo cuyo `memo.path` no resuelve:
  mantener la ruta o rotar la `APP_KEY`.»
- `.ai/rules/middleware-del-panel.md`, sección «Dos puntos que ese mecanismo NO alcanza»: sustituir **entero** el
  párrafo de `:23-26` (cuatro líneas, de «La subida temporal de archivos…» a «…No los quites al tocar subidas.») por
  este, ajustado a ~88 columnas como el resto del archivo:
  «La subida temporal de archivos y la previsualización no llevan snapshot que verificar, así que Livewire no les
  reaplica nada; de fábrica quedan con `web` a secas. Se arreglan por su cuenta y ya están puestos:
  `livewire.temporary_file_upload.middleware` y `FilePreviewController::$middleware` llevan `web` (o el `throttle`),
  `EnsureVpnOrTunnelAccess:admin`, `auth` y `mfa`. No los quites al tocar subidas.»
- `CHANGELOG.md`, bajo `## Sin publicar`, primera entrada:
  `### Seguridad: la frontera VPN del backoffice cubre Livewire, el segundo factor y el onboarding`, con viñetas:
  qué pasaba (acciones del panel por `/livewire-*/update`, subida/previsualización, `/verificar-mfa`,
  `/api/onboarding/*` y las descargas de Filament `/filament/exports/{export}/download` y
  `/filament/imports/{import}/failed-rows/download` alcanzables fuera de la VPN con una cookie válida); qué cambia
  (incluida la invariante: toda ruta con `auth`, `mfa` o nombre `filament.*` exige la frontera, con excepciones
  declaradas en el test); **cambio de comportamiento**: con `HEFESTO_ADMIN_VPN_ONLY=true` esas rutas dan 403 fuera de
  la VPN, incluida cualquier subida de archivos de Livewire y cualquier descarga de exportación de Filament de un
  usuario autenticado; y «En un sistema ya generado: traerse los cambios de `AppServiceProvider`, `routes/web.php`,
  `routes/api.php` y el test; si el sistema añadió rutas autenticadas propias con `auth`, el `Authenticate` de Filament
  o `mfa`, el test dirá cuáles faltan. El candado **no** detecta paneles protegidos por gate (`can:`, el `Authorize` de
  Horizon, Pulse o Telescope), `auth.basic` ni rutas solo `signed`: esas llevan `EnsureVpnOrTunnelAccess::class.':admin'`
  a mano. El test usa el panel `admin`, la ruta `/admin/usuarios` y el rol `super_admin`; en sistemas con otro panel o
  rol, ajustar esos literales al copiarlo (o leerlos de `Filament::getCurrentOrDefaultPanel()` y
  `config('filament-shield.super_admin.name')`)».

Comportamiento exacto (con `headless.vpn_only_admin` = `true`; con `false` todo queda como hoy):
- `POST /livewire-{hash}/update` con un snapshot cuyo `memo.path` es una ruta del panel o `/verificar-mfa`: 403 fuera
  de la VPN; dentro, lo de siempre.
- Subida y previsualización temporal de Livewire: 403 fuera de la VPN (hoy, 401 por firma inválida).
- `GET /verificar-mfa` y `/api/onboarding/*`: 403 fuera de la VPN.
- `GET /filament/exports/{export}/download` y `/filament/imports/{import}/failed-rows/download`: 403 fuera de la VPN,
  antes de tocar la base (hoy, 500 en el scaffold porque `SubstituteBindings` busca la tabla `exports`, que no existe;
  en un sistema con exportaciones, la descarga).
- Toda ruta cuyo middleware resuelto lleve `auth`, el `Authenticate` de Filament o `mfa`, o cuyo nombre empiece por
  `filament.`, lleva `EnsureVpnOrTunnelAccess:admin`, salvo las excepciones del Diagnóstico.
- Rutas públicas (sitio, `/logout`, `/api/v1/*`, `/api/health/*`): sin cambios.

Test completo `tests/Feature/FronteraVpnDelBackofficeTest.php` (modelo: `tests/Feature/MfaProtegeAccionesTest.php`):

```php
<?php

use App\Http\Middleware\EnsureVpnOrTunnelAccess;
use App\Http\Middleware\TwoFactorAuthentication;
use App\Livewire\VerificarMfa;
use App\Models\User;
use Filament\Http\Middleware\Authenticate as AutenticacionDeFilament;
use Illuminate\Auth\Middleware\Authenticate;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Routing\Route as RutaDeLaravel;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Str;
use Illuminate\Testing\TestResponse;
use Livewire\Mechanisms\HandleComponents\Checksum;
use Livewire\Mechanisms\HandleRequests\HandleRequests;
use Livewire\Mechanisms\PersistentMiddleware\PersistentMiddleware;
use Spatie\Permission\Models\Role;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

use function Pest\Livewire\livewire;

/**
 * La VPN del backoffice tiene que cortar todo lo que el backoffice HACE, no solo
 * la primera carga de /admin.
 *
 * El vector: una cookie de sesión ya verificada con el segundo factor (robada de
 * un equipo compartido, de un respaldo o de un navegador sincronizado) usada
 * desde Internet. «GET /admin» da 403 por la frontera, pero las acciones del
 * panel viajan por el punto de llamada de Livewire, la subida temporal y la
 * previsualización son endpoints propios de Livewire, y «/verificar-mfa» y
 * «/api/onboarding» son rutas fuera del panel. Ninguna llevaba la frontera.
 *
 * phpunit.xml apaga la frontera para toda la suite (HEFESTO_ADMIN_VPN_ONLY=false);
 * acá se enciende en cada caso, y cada «fuera de la VPN» tiene su contraprueba
 * «desde la VPN»: sin ella, un middleware que rechazara todo dejaría verde este
 * archivo y rompería el panel.
 */
uses(RefreshDatabase::class);

const FRONTERA_IP_PUBLICA = '203.0.113.7';
const FRONTERA_IP_VPN = '100.64.0.55';

beforeEach(function () {
    Role::findOrCreate('super_admin', 'web');
    config()->set('mfa.enabled', true);
    config()->set('headless.vpn_only_admin', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
});

function fronteraUsuarioDelPanel(): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole('super_admin');

    return $usuario;
}

/**
 * Un snapshot legítimo de Livewire para la sesión de $usuario. Se toma de la
 * pantalla del segundo factor, la única que se sirve antes de verificarlo (ver
 * MfaProtegeAccionesTest).
 *
 * @return array<string, mixed>
 */
function fronteraSnapshot(User $usuario): array
{
    test()->actingAs($usuario);

    $snapshot = livewire(VerificarMfa::class)->snapshot;

    expect($snapshot)->toBeArray('no se pudo tomar un snapshot de Livewire');

    return $snapshot;
}

/**
 * Una actualización de Livewire real y firmada, como si el componente se hubiera
 * montado en $path, enviada desde $ip.
 *
 * @param  array<string, mixed>  $snapshotBase
 */
function fronteraActualizacion(array $snapshotBase, string $path, string $ip): TestResponse
{
    // Si $path no resuelve, Livewire no reaplica nada y todo pasaría: se comprueba.
    try {
        $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));
    } catch (NotFoundHttpException) {
        throw new RuntimeException("«{$path}» no resuelve contra ninguna ruta: el caso no probaría nada.");
    }

    $snapshot = $snapshotBase;
    $snapshot['memo']['path'] = ltrim($path, '/');
    $snapshot['memo']['method'] = 'GET';
    // Livewire ≥ 4.4.10 contesta 404 si «memo.route» no coincide con la ruta de
    // «memo.path», antes de reaplicar el middleware. Orden de claves: el de Livewire.
    $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
    unset($snapshot['checksum']);
    $snapshot['checksum'] = Checksum::generate($snapshot);

    return test()->withServerVariables(['REMOTE_ADDR' => $ip])
        ->withHeaders(['X-Livewire' => 'true'])
        ->postJson(app(HandleRequests::class)->getUpdateUri(), [
            'components' => [[
                'snapshot' => json_encode($snapshot),
                'updates' => [],
                'calls' => [],
            ]],
        ]);
}

it('la frontera VPN es middleware persistente de Livewire, registrada sin parámetro', function () {
    // Livewire compara Str::before($deLaRuta, ':') con cada entrada: con «:admin»
    // en la lista no calzaría nunca. Ver .ai/rules/middleware-del-panel.md.
    $persistentes = app(PersistentMiddleware::class)->getPersistentMiddleware();

    expect(in_array(EnsureVpnOrTunnelAccess::class, $persistentes, true))
        ->toBeTrue('EnsureVpnOrTunnelAccess no está (o está con parámetro) en la lista persistente de Livewire');
});

it('fuera de la VPN, una acción del panel por Livewire no llega a ejecutarse', function () {
    $snapshot = fronteraSnapshot(fronteraUsuarioDelPanel());
    session()->put('auth.two_factor_verified', true);

    fronteraActualizacion($snapshot, '/admin/usuarios', FRONTERA_IP_PUBLICA)->assertForbidden();
});

it('desde la VPN, la misma acción del panel sí pasa', function () {
    $snapshot = fronteraSnapshot(fronteraUsuarioDelPanel());
    session()->put('auth.two_factor_verified', true);

    fronteraActualizacion($snapshot, '/admin/usuarios', FRONTERA_IP_VPN)->assertOk();
});

it('fuera de la VPN, la pantalla del segundo factor no se sirve ni se opera', function () {
    $usuario = fronteraUsuarioDelPanel();
    $snapshot = fronteraSnapshot($usuario);

    $this->actingAs($usuario)
        ->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_PUBLICA])
        ->get('/verificar-mfa')
        ->assertForbidden();

    fronteraActualizacion($snapshot, '/verificar-mfa', FRONTERA_IP_PUBLICA)->assertForbidden();
});

it('desde la VPN, la pantalla del segundo factor funciona', function () {
    $usuario = fronteraUsuarioDelPanel();
    $snapshot = fronteraSnapshot($usuario);

    $this->actingAs($usuario)
        ->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_VPN])
        ->get('/verificar-mfa')
        ->assertSuccessful();

    fronteraActualizacion($snapshot, '/verificar-mfa', FRONTERA_IP_VPN)->assertOk();
});

it('el onboarding de la API solo responde dentro de la VPN', function () {
    $usuario = User::factory()->create();
    $ruta = route('onboarding.tour', ['system' => 'frontera-vpn', 'surface' => 'panel']);

    $this->actingAs($usuario)
        ->withSession(['auth.two_factor_verified' => true])
        ->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_PUBLICA])
        ->getJson($ruta)
        ->assertForbidden();

    $this->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_VPN])
        ->getJson($ruta)
        ->assertOk()
        ->assertJsonPath('tour', null);
});

it('la subida temporal y la previsualización de Livewire exigen la VPN', function () {
    // Sin firma: dentro de la VPN el controlador responde 401 (firma inválida),
    // que prueba que la petición pasó la frontera; fuera debe cortarse antes, 403.
    $subida = route('livewire.upload-file');
    $vista = route('livewire.preview-file', ['filename' => 'frontera.png']);

    $this->actingAs(fronteraUsuarioDelPanel())->withSession(['auth.two_factor_verified' => true]);

    $this->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_PUBLICA])->post($subida)->assertForbidden();
    $this->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_PUBLICA])->get($vista)->assertForbidden();

    $this->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_VPN])->post($subida)->assertStatus(401);
    $this->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_VPN])->get($vista)->assertStatus(401);
});

it('fuera de la VPN, las descargas de Filament se cortan antes de tocar la base', function () {
    // Filament las registra fuera del panel con el grupo «filament.actions» = ['web'].
    // Sin contraprueba desde la VPN a propósito: el scaffold no trae la tabla «exports»
    // y ahí respondería 500; que la frontera deja pasar a la VPN ya lo prueban los
    // casos de arriba, y que esté en estas rutas lo prueba el recorrido de abajo.
    $this->actingAs(fronteraUsuarioDelPanel())
        ->withSession(['auth.two_factor_verified' => true])
        ->withServerVariables(['REMOTE_ADDR' => FRONTERA_IP_PUBLICA]);

    $this->get(route('filament.exports.download', ['export' => 999999]))->assertForbidden();
    $this->get(route('filament.imports.failed-rows.download', ['import' => 999999]))->assertForbidden();
});

it('toda ruta autenticada o de Filament lleva la frontera VPN del panel, salvo las excepciones declaradas', function () {
    $router = app('router');
    $frontera = EnsureVpnOrTunnelAccess::class.':admin';
    $autenticadores = [Authenticate::class, AutenticacionDeFilament::class, TwoFactorAuthentication::class];

    // Sin la frontera del panel, cada una con su motivo. Agregar aquí es una decisión
    // de seguridad: no se hace para dejar verde este test.
    $sinFronteraDelPanel = [
        'observability.health.live' => 'sonda de vida pública del grupo api: sin sesión ni datos; «mfa» no hace nada sin usuario',
    ];

    // Con frontera propia: la misma clase en modo api/webhook (VPN o túnel + token
    // Headless). Se exige que de verdad la lleven.
    $conFronteraHeadless = fn (string $nombre): bool => str_starts_with($nombre, 'headless.v1.')
        || in_array($nombre, ['observability.health.ready', 'observability.metrics'], true);

    foreach (array_keys($sinFronteraDelPanel) as $exceptuada) {
        expect(Route::has($exceptuada))->toBeTrue("la excepción «{$exceptuada}» ya no existe: sacarla de la lista");
    }

    $revisadas = [];
    $faltan = [];

    /** @var RutaDeLaravel $ruta */
    foreach ($router->getRoutes()->getRoutes() as $ruta) {
        $middleware = array_values(array_filter($router->gatherRouteMiddleware($ruta), 'is_string'));
        $clases = array_map(fn (string $m): string => Str::before($m, ':'), $middleware);
        $nombre = (string) $ruta->getName();

        $esDelBackoffice = array_intersect($autenticadores, $clases) !== []
            || str_starts_with($nombre, 'filament.');

        if (! $esDelBackoffice || array_key_exists($nombre, $sinFronteraDelPanel)) {
            continue;
        }

        if ($conFronteraHeadless($nombre)) {
            expect(in_array(EnsureVpnOrTunnelAccess::class, $clases, true))
                ->toBeTrue("«{$nombre}» se exceptúa por llevar la frontera Headless y no la lleva");

            continue;
        }

        $revisadas[] = $nombre;

        if (! in_array($frontera, $middleware, true)) {
            $faltan[] = implode('|', $ruta->methods()).' /'.$ruta->uri().($nombre !== '' ? " ({$nombre})" : '');
        }
    }

    // El criterio tiene que reconocer lo que ya se sabe que es del backoffice: si
    // dejara de ver estas rutas, el recorrido pasaría sin revisar nada.
    foreach ([
        'filament.admin.auth.login',
        'filament.exports.download',
        'filament.imports.failed-rows.download',
        'mfa.verify',
        'onboarding.tour',
        'livewire.upload-file',
        'livewire.preview-file',
    ] as $esperada) {
        expect(in_array($esperada, $revisadas, true))
            ->toBeTrue("el recorrido no revisó «{$esperada}»: el criterio dejó de reconocer rutas del backoffice");
    }

    expect($faltan)->toBe([], "rutas del backoffice sin EnsureVpnOrTunnelAccess:admin:\n".implode("\n", $faltan));
});
```

Rojo esperado hoy: el caso 1 (no está en la lista), el 2 (200), el 4 (200), el 6 (200), el 7 (401 en vez de 403),
el 8 (500 por la tabla `exports` inexistente, en vez de 403) y el 9 (faltan `mfa.verify`, `onboarding.*`,
`livewire.upload-file`, `livewire.preview-file`, `filament.exports.download` y
`filament.imports.failed-rows.download`). Los casos 3 y 5 ya pasan (son las contrapruebas). Si el 9 lista en rojo
alguna ruta que no es ninguna de esas, o en verde queda alguna, **no** se exceptúa: `bloqueo.md` con la lista literal.

Verificación (ajuste 2-dic: el test usa `RefreshDatabase` y Livewire contra MariaDB; no hay motor local, todo el
comportamiento se prueba en CI):

Fase R: **hecha en la ronda 1** (commit `6bf2f70a`, «test(seguridad): candado de la frontera VPN sobre Livewire,
subidas, segundo factor, onboarding y descargas de Filament, en rojo»). El constructor no la repite.

PUNTO DE CONTROL 1 (orquestador, tras la Tarea 0; ver Tarea 3): el orquestador registra
`bash $S/verificar.sh auditoria-frontera-rls-r2 1 --rojo 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
y confirma en `--log-failed` que el paso «Pest» falla en `FronteraVpnDelBackofficeTest` (casos 1, 2, 4, 6, 7, 8 y 9
del «Rojo esperado»).

Fase V (constructor; empieza aquí):
1. Cambios de `AppServiceProvider.php`, `routes/web.php`, `routes/api.php`, `.ai/rules/middleware-del-panel.md` y
   `CHANGELOG.md` descritos arriba.
2. `bash $S/verificar.sh auditoria-frontera-rls-r2 1 'php -l app/Providers/AppServiceProvider.php && php -l routes/web.php && php -l routes/api.php'` → salida 0.
3. `./vendor/bin/pint app/Providers/AppServiceProvider.php routes/web.php routes/api.php` y el commit de abajo (sin
   el test, que ya está commiteado).
4. Seguir con la Tarea 2.

PUNTO DE CONTROL 2 (tras la implementación de T3; ver allí): el orquestador registra el verde
`bash $S/verificar.sh auditoria-frontera-rls-r2 1 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.
Ese run corre Pest completo: cubre los 9 casos y la regresión que antes se corría a mano (`MfaProtegeAccionesTest`,
`MfaExencionesTest`, `HeadlessBoundarySecurityTest`, `HeadlessApiAutoEndpointsTest`, `OnboardingControllerTest`,
`ApiExigeSegundoFactorTest`, `PantallasAutenticadasSinCacheTest`, `RotarLaContrasenaCierraLasSesionesTest`). El
orquestador anota en su informe que en el log del paso «Pest» aparecen `FronteraVpnDelBackofficeTest` con 9 pasados.

Criterios: los 9 casos en verde (en CI); nada de lo anterior se rompe; `AdminPanelProvider.php` y `bootstrap/app.php` sin
cambios. Commit (de implementación, Fase V):
`git commit --only -- app/Providers/AppServiceProvider.php routes/web.php routes/api.php .ai/rules/middleware-del-panel.md CHANGELOG.md -m "fix(seguridad): la frontera VPN cubre las acciones de Livewire, las subidas, el segundo factor, el onboarding y las descargas de Filament, con un candado sobre todas las rutas; con una cookie robada se operaba el panel desde Internet"`

## Tarea 2: la consola Inertia del preset va tras la VPN

Archivos:
- `presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php` (nuevo; viaja al proyecto
  generado y corre en `generador.yml`).
- `tests/Generador/ConsolaDetrasDeLaVpnTest.php` (nuevo; candado en el scaffold, donde el preset no corre).
- `presets/inertia-react/archivos/routes/consola.php`: `use App\Http\Middleware\EnsureVpnOrTunnelAccess;` y
  `EnsureVpnOrTunnelAccess::class.':admin',` como **primer** elemento de `->middleware([` del grupo `consola`
  (`:160`), con un comentario de una línea (misma frontera que el panel: detrás están los mismos datos). En el
  docblock de `:15-74`, en el párrafo del trío (`:20-23`) cambiar «La consola lleva el MISMO trío que el panel Filament
  —«auth», «sesion.acotada» y «mfa»—» por «La consola lleva el MISMO cuarteto que el panel Filament
  —«EnsureVpnOrTunnelAccess:admin», «auth», «sesion.acotada» y «mfa»—» y añadir al final de ese párrafo: «La frontera
  la deja tras la VPN, como `/admin`; con una cookie robada desde Internet daba la bitácora completa. Vigilado por
  `ConsolaSoloPorVpnTest`.» «Y cuatro más» queda igual. No usar el alias `vpn.admin` (trampa 2).
- `CHANGELOG.md`: una viñeta más en la entrada de la Tarea 1: «Preset `inertia-react`: `/consola` y
  `/consola/eventos` también quedan tras la VPN (`routes/consola.php`); el candado de rutas de la Tarea 1 también la
  exige en el proyecto generado. En un sistema ya generado con la consola:
  agregar `EnsureVpnOrTunnelAccess::class.':admin'` al grupo y traerse `ConsolaSoloPorVpnTest`. En el PR solo lo
  vigila el candado de texto `ConsolaDetrasDeLaVpnTest`; el test funcional corre en `generador.yml` tras el push a
  develop, y hay que revisar ese run antes de cualquier release.»

Test completo `presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php`
(modelo: `ConsolaSinCacheTest.php:36-58` del mismo directorio):

```php
<?php

use App\Http\Middleware\EnsureVpnOrTunnelAccess;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

/**
 * La consola va tras la misma VPN que el panel, porque detrás están los mismos
 * datos: la bitácora completa del sistema y las cuentas de quienes lo operan.
 *
 * El vector: una cookie de sesión ya verificada con el segundo factor, robada de
 * un equipo compartido y usada desde Internet. «/admin» respondía 403 por la
 * frontera y «/consola/eventos» entregaba la bitácora entera.
 *
 * phpunit.xml apaga la frontera para toda la suite; acá se enciende, y cada
 * «fuera de la VPN» tiene su contraprueba «desde la VPN».
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('headless.vpn_only_admin', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
    $this->withSession(['auth.two_factor_verified' => true]);
});

/** Alguien que puede abrir la consola y su bitácora. */
function operadoraDeConsolaTrasLaVpn(): User
{
    $rol = Role::findOrCreate('consola_tras_la_vpn', 'web');
    $rol->givePermissionTo(Permission::findOrCreate('access_panel_admin', 'web'));
    $rol->givePermissionTo(Permission::findOrCreate('view_any_activity', 'web'));

    $operadora = User::factory()->create();
    $operadora->assignRole($rol);

    return $operadora;
}

it('fuera de la VPN la consola no se sirve', function (string $ruta) {
    $this->actingAs(operadoraDeConsolaTrasLaVpn())
        ->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
        ->get($ruta)
        ->assertForbidden();
})->with(['/consola', '/consola/eventos']);

it('desde la VPN la consola responde', function (string $ruta) {
    $this->actingAs(operadoraDeConsolaTrasLaVpn())
        ->withServerVariables(['REMOTE_ADDR' => '100.64.0.55'])
        ->get($ruta)
        ->assertOk();
})->with(['/consola', '/consola/eventos']);

it('toda ruta bajo /consola lleva la frontera VPN del panel', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($ruta) => $ruta->uri() === 'consola' || str_starts_with($ruta->uri(), 'consola/'));

    expect($rutas->count())->toBeGreaterThan(0);

    foreach ($rutas as $ruta) {
        expect(in_array(EnsureVpnOrTunnelAccess::class.':admin', $ruta->gatherMiddleware(), true))
            ->toBeTrue("/{$ruta->uri()} no lleva EnsureVpnOrTunnelAccess:admin");
    }
});
```

Test completo `tests/Generador/ConsolaDetrasDeLaVpnTest.php`
(modelo: `tests/Generador/TablaDeLaConsolaNoDesbordaLaPaginaTest.php`):

```php
<?php

declare(strict_types=1);

/**
 * El grupo /consola del preset inertia-react va tras la VPN del panel.
 *
 * Los tests del preset no corren en el scaffold (necesitan un proyecto generado
 * con Inertia instalado): este candado vigila el archivo del preset aquí, y el
 * equivalente funcional, ConsolaSoloPorVpnTest, viaja al proyecto y corre en
 * generador.yml. El alias «vpn.admin» no sirve: sin parámetro es el modo API.
 */
function rutasDeLaConsolaDelPreset(): string
{
    return (string) file_get_contents(base_path('presets/inertia-react/archivos/routes/consola.php'));
}

it('el grupo /consola del preset declara EnsureVpnOrTunnelAccess en modo admin', function (): void {
    $rutas = rutasDeLaConsolaDelPreset();

    expect(preg_match("/Route::prefix\('consola'\).*?->middleware\(\[(.*?)\]\)/s", $rutas, $grupo))
        ->toBe(1, 'no encontré el grupo /consola con su ->middleware([...])');
    expect(str_contains($grupo[1], "EnsureVpnOrTunnelAccess::class.':admin'"))
        ->toBeTrue('el grupo /consola no lleva EnsureVpnOrTunnelAccess::class.\':admin\'');
    // Primera de la lista: detrás de «auth», una petición sin sesión desde Internet
    // recibiría la redirección al ingreso en vez del 403 de la frontera.
    $primera = trim((string) strtok(ltrim($grupo[1]), ','));
    expect($primera)
        ->toBe("EnsureVpnOrTunnelAccess::class.':admin'", 'la frontera no es el primer middleware del grupo /consola');
    expect(str_contains($rutas, 'use App\Http\Middleware\EnsureVpnOrTunnelAccess;'))
        ->toBeTrue('routes/consola.php no importa EnsureVpnOrTunnelAccess');
    expect(str_contains($grupo[1], "'vpn.admin'"))
        ->toBeFalse('«vpn.admin» sin parámetro es el modo API de la frontera, no el del panel');
});

it('el preset trae el test funcional de la frontera de la consola', function (): void {
    expect(is_file(base_path('presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php')))
        ->toBeTrue('falta ConsolaSoloPorVpnTest en el preset inertia-react');
});
```

(El candado compara el primer elemento de la lista tras quitar espacios: si se pone un comentario dentro de
`->middleware([` antes de la frontera, el comentario va **encima** de `->middleware([`, no dentro de la lista.)

Rojo esperado hoy: los dos casos del candado (no hay frontera en el grupo; el test del preset aún no existe si se
corre antes de crearlo: crear primero `ConsolaDetrasDeLaVpnTest.php`, verificar el rojo, y después el test del preset
y el cambio de rutas).

Verificación:
(Ajuste 2-dic: la Tarea 2 es **entera local** y va en la Fase V, después de la implementación de T1 y antes de la de
T3; el candado lee texto y no abre base. No tiene punto de control propio: su código viaja en el push 2 y el verde
del PUNTO DE CONTROL 2 la cubre además con Pint/PHPStan completos del CI. Al terminarla, seguir con la Fase V de la
Tarea 3.)
- `bash $S/verificar.sh auditoria-frontera-rls-r2 2 --rojo '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/ConsolaDetrasDeLaVpnTest.php'`
- `bash $S/verificar.sh auditoria-frontera-rls-r2 2 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/ConsolaDetrasDeLaVpnTest.php'` → salida 0.
- Pint de lo que toca: `./vendor/bin/pint tests/Generador/ConsolaDetrasDeLaVpnTest.php presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php presets/inertia-react/archivos/routes/consola.php` antes del commit.
- Sintaxis de lo que viaja: `bash $S/verificar.sh auditoria-frontera-rls-r2 2 'php -l presets/inertia-react/archivos/routes/consola.php && php -l presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php'` → salida 0.
- El test del preset corre de verdad en el proyecto generado (`generador.yml`, push a develop/main). **No generar un
  proyecto inertia-react a mano** para probarlo: exige npm, composer contra los repos privados y una base; queda
  declarado como verificación de CI.

Criterios: candado en verde; `routes/consola.php` del preset con la frontera como primer middleware del grupo; nada
más del preset cambia. Dos commits, en este orden:
1. Justo después del `--rojo` (el test nuevo es ruta nueva: `git add -- tests/Generador/ConsolaDetrasDeLaVpnTest.php` primero):
   `git commit --only -- tests/Generador/ConsolaDetrasDeLaVpnTest.php -m "test(seguridad): candado de la frontera VPN en el grupo /consola del preset, en rojo"`
2. Después del verde (el test del preset es ruta nueva: `git add -- presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php` primero):
   `git commit --only -- presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php presets/inertia-react/archivos/routes/consola.php CHANGELOG.md -m "fix(seguridad): la consola Inertia del preset va tras la VPN como el panel; servía la bitácora completa a una cookie robada desde Internet"`

## Tarea 3: RLS del MVP Supabase exige membresía vigente para leer, editar y borrar

Archivos:
- `tests/Generador/RlsDelMvpSupabaseTest.php` (ya commiteado en la ronda 1; NO se crea ni se edita salvo la Tarea 0; el bloque de abajo es la referencia del `diff` de congelado).
- `presets/mvp-supabase/archivos/database/migrations/001_init.sql`, solo las tres políticas (nombres iguales):

```sql
drop policy if exists records_select_member on public.records;
create policy records_select_member on public.records
  for select to authenticated using (public.is_org_member(organization_id));
```

```sql
drop policy if exists records_update_owner on public.records;
create policy records_update_owner on public.records
  for update to authenticated using (owner_id = auth.uid() and public.is_org_member(organization_id))
  with check (owner_id = auth.uid() and public.is_org_member(organization_id));
```

```sql
drop policy if exists records_delete_owner on public.records;
create policy records_delete_owner on public.records
  for delete to authenticated using (owner_id = auth.uid() and public.is_org_member(organization_id));
```

  Un comentario SQL de una línea sobre las políticas de `records`: «Toda política exige membresía vigente: quien sale
  de la organización deja de leer, editar y borrar, también lo que creó.» Nada más del archivo cambia.
- `CHANGELOG.md`, bajo `## Sin publicar`, **inmediatamente después** de la entrada de la Tarea 1 (y de su viñeta de
  la Tarea 2), nunca antes: `### Seguridad: el MVP Supabase ya no deja al ex miembro leer ni borrar lo
  que creó`, con: qué pasaba (`records_select_member` con `owner_id = auth.uid() or …`, `records_delete_owner` sin
  membresía); qué cambia (las tres políticas exigen `is_org_member`); **cambio de comportamiento**: el dueño de un
  registro que ya no es miembro deja de verlo; y «En un MVP ya creado: volver a correr
  `database/migrations/001_init.sql` (es idempotente: recrea las políticas) contra la base del proyecto».

Comportamiento exacto como rol `authenticated`: leer exige `is_org_member(organization_id)`; editar y borrar exigen
ser dueño **y** miembro; insertar no cambia. El ex miembro obtiene 0 filas (no un error) en select, update y delete.

Test completo `tests/Generador/RlsDelMvpSupabaseTest.php` (modelos: `tests/Generador/CascaronesDETest.php:36-47` para
el texto y `tests/Feature/MigracionesPortablesTest.php:40-67,89-95` para la conexión y la omisión sin host):

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Connection;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;

/**
 * RLS del cascarón E (preset mvp-supabase): toda política de «records» exige
 * membresía VIGENTE en la organización.
 *
 * El vector: un exempleado o un cliente expulsado de la organización conserva su
 * cuenta de Supabase. Con «owner_id = auth.uid() or …» seguía leyendo con el
 * cliente JS todo lo que creó allí (incluido lo que otros editaron después), y
 * con «using (owner_id = auth.uid())» podía borrarlo. Cruza el límite de la
 * organización, que es lo único que el cascarón promete aislar.
 *
 * Dos capas: la primera lee el SQL y corre siempre; la segunda aplica la
 * migración en un PostgreSQL real (el del CI, PORTABILIDAD_PGSQL_*) con lo mínimo
 * de Supabase (esquema auth, auth.uid() y el rol authenticated) y lo comprueba
 * como lo vería el cliente: el ex miembro, un miembro vigente y alguien de OTRA
 * organización. Todo dentro de una transacción que se revierte.
 */
const RLS_MVP_ORG = '00000000-0000-4000-8000-0000000000aa';
const RLS_MVP_ORG_AJENA = '00000000-0000-4000-8000-0000000000bb';
const RLS_MVP_EX_MIEMBRO = '00000000-0000-4000-8000-000000000001';
const RLS_MVP_MIEMBRO = '00000000-0000-4000-8000-000000000002';
const RLS_MVP_AJENO = '00000000-0000-4000-8000-000000000003';

/** Lo mínimo de Supabase que la migración y sus políticas necesitan, para un PostgreSQL vacío. */
const RLS_MVP_SUPABASE_MINIMO = <<<'SQL'
create schema if not exists auth;
create table if not exists auth.users (id uuid primary key);
create or replace function auth.uid() returns uuid language sql stable as $$
  select nullif(nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'sub', '')::uuid
$$;
do $$ begin
  if not exists (select 1 from pg_roles where rolname = 'authenticated') then
    create role authenticated nologin;
  end if;
end $$;
grant usage on schema auth to authenticated;
grant usage on schema public to authenticated;
SQL;

function sqlDelMvpSupabase(): string
{
    return (string) file_get_contents(base_path('presets/mvp-supabase/archivos/database/migrations/001_init.sql'));
}

/** La cláusula «using (...)» de la política $nombre, o null si no la encuentra. */
function usingDeLaPoliticaDelMvp(string $nombre): ?string
{
    $patron = '/create policy '.preg_quote($nombre, '/').'\b.*?\busing\s*\((.*?)\)\s*(?:with check|;)/s';

    return preg_match($patron, sqlDelMvpSupabase(), $m) === 1 ? $m[1] : null;
}

it('leer, editar y borrar exige membresía vigente en el SQL de la política', function (string $politica): void {
    $using = usingDeLaPoliticaDelMvp($politica);

    expect($using)->not->toBeNull("no encontré la cláusula using de {$politica}");
    expect(str_contains((string) $using, 'public.is_org_member(organization_id)'))
        ->toBeTrue("{$politica} no exige membresía: using ({$using})");
    expect(preg_match('/auth\.uid\(\)\s+or\b/i', (string) $using))
        ->toBe(0, "{$politica} deja pasar al dueño sin membresía: using ({$using})");
})->with(['records_select_member', 'records_update_owner', 'records_delete_owner']);

/** Conexión al PostgreSQL de pruebas del CI (PORTABILIDAD_PGSQL_*), o null si no está declarado. */
function conexionRlsDelMvp(): ?Connection
{
    $host = getenv('PORTABILIDAD_PGSQL_HOST');
    if (! is_string($host) || $host === '') {
        return null;
    }
    $leer = fn (string $clave, string $porDefecto): string => is_string(getenv('PORTABILIDAD_PGSQL_'.$clave)) && getenv('PORTABILIDAD_PGSQL_'.$clave) !== ''
        ? (string) getenv('PORTABILIDAD_PGSQL_'.$clave)
        : $porDefecto;

    config()->set('database.connections.rls_mvp', [
        'driver' => 'pgsql',
        'host' => $host,
        'port' => $leer('PORT', '5432'),
        'database' => $leer('DATABASE', 'sistema_portabilidad_test'),
        'username' => $leer('USERNAME', 'sistema'),
        'password' => $leer('PASSWORD', ''),
        'charset' => 'utf8',
        'prefix' => '',
        'search_path' => 'public',
    ]);

    return DB::connection('rls_mvp');
}

function comoUsuarioDeSupabase(Connection $conexion, string $usuario): void
{
    $conexion->selectOne("select set_config('request.jwt.claims', ?, true)", [
        json_encode(['sub' => $usuario, 'role' => 'authenticated'], JSON_THROW_ON_ERROR),
    ]);
}

function registrosVisiblesDeLaOrganizacion(Connection $conexion, string $organizacion = RLS_MVP_ORG): int
{
    return (int) $conexion->selectOne('select count(*) as n from public.records where organization_id = ?', [$organizacion])->n;
}

/**
 * Filas afectadas, o el error de PostgreSQL como texto. Corre en un savepoint
 * para que un rechazo de RLS no aborte la transacción del test.
 */
function filasAfectadasSinError(Connection $conexion, Closure $sentencia): int|string
{
    $conexion->beginTransaction();
    try {
        $filas = $sentencia();
        $conexion->commit();

        return $filas;
    } catch (QueryException $e) {
        $conexion->rollBack();

        return 'error: '.$e->getMessage();
    }
}

it('quien sale de la organización, o nunca estuvo en ella, no ve, edita ni borra sus registros', function (): void {
    $conexion = conexionRlsDelMvp();
    if ($conexion === null) {
        expect(true)->toBeTrue();
        test()->markTestSkipped('Sin PORTABILIDAD_PGSQL_HOST: no hay PostgreSQL donde aplicar las políticas.');
    }

    expect(str_ends_with((string) $conexion->getConfig('database'), '_test'))
        ->toBeTrue('la base de PostgreSQL no termina en _test');

    $conexion->beginTransaction();
    try {
        // Precondición: las tablas del cascarón no existen todavía en esta base. Si otra
        // prueba (p. ej. MigracionesPortablesTest) hubiera dejado una «records» propia,
        // el «create table if not exists» la reutilizaría y esto fallaría por algo ajeno.
        $libres = $conexion->selectOne(
            "select to_regclass('public.organizations') is null and to_regclass('public.organization_memberships') is null and to_regclass('public.records') is null as libres"
        );
        expect((bool) $libres->libres)
            ->toBeTrue('la base de PostgreSQL ya tiene organizations/organization_memberships/records: el caso no sería limpio');

        $conexion->unprepared(RLS_MVP_SUPABASE_MINIMO);
        $conexion->unprepared(sqlDelMvpSupabase());
        $conexion->unprepared('grant select, insert, update, delete on public.organizations, public.organization_memberships, public.records to authenticated');

        // Como superusuario, al que la RLS no aplica: la organización X con dos miembros
        // y un registro de cada uno, y la organización Y con un tercero y su registro.
        // Después sacan a uno de la organización X.
        $conexion->insert('insert into auth.users (id) values (?), (?), (?)', [RLS_MVP_EX_MIEMBRO, RLS_MVP_MIEMBRO, RLS_MVP_AJENO]);
        $conexion->insert(
            "insert into public.organizations (id, name) values (?, 'Organización X'), (?, 'Organización Y')",
            [RLS_MVP_ORG, RLS_MVP_ORG_AJENA],
        );
        $conexion->insert(
            "insert into public.organization_memberships (organization_id, user_id, role) values (?, ?, 'member'), (?, ?, 'owner'), (?, ?, 'owner')",
            [RLS_MVP_ORG, RLS_MVP_EX_MIEMBRO, RLS_MVP_ORG, RLS_MVP_MIEMBRO, RLS_MVP_ORG_AJENA, RLS_MVP_AJENO],
        );
        $conexion->insert(
            "insert into public.records (organization_id, owner_id, title, body) values (?, ?, 'del ex miembro', 'reservado'), (?, ?, 'del miembro', 'reservado'), (?, ?, 'del ajeno', 'reservado')",
            [RLS_MVP_ORG, RLS_MVP_EX_MIEMBRO, RLS_MVP_ORG, RLS_MVP_MIEMBRO, RLS_MVP_ORG_AJENA, RLS_MVP_AJENO],
        );
        $conexion->delete(
            'delete from public.organization_memberships where organization_id = ? and user_id = ?',
            [RLS_MVP_ORG, RLS_MVP_EX_MIEMBRO],
        );

        // Desde acá, como lo ve el cliente de Supabase.
        $conexion->unprepared('set local role authenticated');

        comoUsuarioDeSupabase($conexion, RLS_MVP_EX_MIEMBRO);
        expect(registrosVisiblesDeLaOrganizacion($conexion))
            ->toBe(0, 'el ex miembro sigue leyendo registros de la organización');
        expect(filasAfectadasSinError($conexion, fn () => $conexion->update(
            'update public.records set title = ? where organization_id = ?',
            ['cambiado por el ex miembro', RLS_MVP_ORG],
        )))->toBe(0, 'el ex miembro todavía alcanza registros de la organización al editar');
        expect(filasAfectadasSinError($conexion, fn () => $conexion->delete(
            'delete from public.records where organization_id = ?',
            [RLS_MVP_ORG],
        )))->toBe(0, 'el ex miembro sigue borrando registros de la organización');

        // Aislamiento entre organizaciones: quien es dueño en OTRA organización no ve,
        // no edita y no borra nada de la X, y sí ve lo suyo (contraprueba).
        comoUsuarioDeSupabase($conexion, RLS_MVP_AJENO);
        expect(registrosVisiblesDeLaOrganizacion($conexion))
            ->toBe(0, 'alguien de otra organización lee registros de la organización X');
        expect(filasAfectadasSinError($conexion, fn () => $conexion->update(
            'update public.records set title = ? where organization_id = ?',
            ['cambiado por el ajeno', RLS_MVP_ORG],
        )))->toBe(0, 'alguien de otra organización edita registros de la organización X');
        expect(filasAfectadasSinError($conexion, fn () => $conexion->delete(
            'delete from public.records where organization_id = ?',
            [RLS_MVP_ORG],
        )))->toBe(0, 'alguien de otra organización borra registros de la organización X');
        expect(registrosVisiblesDeLaOrganizacion($conexion, RLS_MVP_ORG_AJENA))
            ->toBe(1, 'el dueño de la organización Y no ve su propio registro');

        // Contraprueba: quien sigue en la organización ve los dos registros y
        // edita y borra solo el suyo. Sin esto, una política que negara todo
        // dejaría verde lo de arriba.
        comoUsuarioDeSupabase($conexion, RLS_MVP_MIEMBRO);
        expect(registrosVisiblesDeLaOrganizacion($conexion))->toBe(2);
        expect(registrosVisiblesDeLaOrganizacion($conexion, RLS_MVP_ORG_AJENA))
            ->toBe(0, 'un miembro de X lee registros de la organización Y');
        expect(filasAfectadasSinError($conexion, fn () => $conexion->update(
            'update public.records set title = ? where organization_id = ?',
            ['cambiado por el miembro', RLS_MVP_ORG],
        )))->toBe(1);
        expect(filasAfectadasSinError($conexion, fn () => $conexion->delete(
            'delete from public.records where organization_id = ?',
            [RLS_MVP_ORG],
        )))->toBe(1);

        // De vuelta como superusuario: la fila del ex miembro y la de la organización Y
        // siguen exactamente como se crearon (nadie las editó ni las borró).
        $conexion->unprepared('reset role');
        $intactas = $conexion->select(
            'select owner_id::text as owner_id, title, body from public.records where owner_id in (?, ?) order by title',
            [RLS_MVP_EX_MIEMBRO, RLS_MVP_AJENO],
        );
        expect(array_map(fn (object $fila): array => (array) $fila, $intactas))->toBe([
            ['owner_id' => RLS_MVP_AJENO, 'title' => 'del ajeno', 'body' => 'reservado'],
            ['owner_id' => RLS_MVP_EX_MIEMBRO, 'title' => 'del ex miembro', 'body' => 'reservado'],
        ]);
    } finally {
        $conexion->rollBack(0);
        DB::purge('rls_mvp');
    }
});
```

Rojo esperado hoy: los tres casos del dataset (select con `or`, update y delete sin membresía en `using`) y el caso
de PostgreSQL (el ex miembro ve 1 registro). Las comprobaciones de aislamiento entre organizaciones y de filas
intactas ya pasarían hoy con la base; son candado de regresión y contraprueba, no el rojo de esta tarea.

Verificación (ajuste 2-dic): la capa de texto corre local (sin `PORTABILIDAD_PGSQL_HOST` el caso de PostgreSQL se
omite por diseño); el caso de PostgreSQL real corre en CI, donde `ci.yml:158-160` exporta el host y el test **no** se
omite. `--fail-on-skipped` ya no se usa en local (allí la omisión es esperada); en CI la evidencia de que no se omitió
la da el log del paso «Pest», que el orquestador revisa.

Fase R: el test está commiteado desde la ronda 1 (`74023480`). Lo único que el constructor hace de esta fase, antes
de la Fase V de la Tarea 1, es registrar el rojo local de la capa de texto:
   `bash $S/verificar.sh auditoria-frontera-rls-r2 3 --rojo '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/RlsDelMvpSupabaseTest.php'`
   (fallan los tres casos del dataset; el de PostgreSQL sale omitido).
   Sin commit (no hay nada nuevo que commitear).

PUNTO DE CONTROL 1 (orquestador, cuando el constructor se detiene tras la Tarea 0 y el rojo local de T3):
1. Comprobar que la rama tiene, sobre `origin/develop`, solo los commits de test (`git log --oneline --no-merges
   origin/develop..HEAD` = el de la Tarea 0, `74023480` y `6bf2f70a`).
2. Empujar `HEAD` a `origin/bugfix/claude-auditoria-frontera-rls` (rama del PR #191; avance rápido, sin force).
3. Esperar a que aparezcan los checks y registrar:
   - `bash $S/verificar.sh auditoria-frontera-rls-r2 1 --rojo 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
   - `bash $S/verificar.sh auditoria-frontera-rls-r2 3 --rojo 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
   (el mismo run sirve para los dos; el literal por tarea es igual).
4. Con `gh run view <id> --log-failed`, confirmar que el paso «Pest» falla en `FronteraVpnDelBackofficeTest` y en
   `RlsDelMvpSupabaseTest` (dataset y caso de PostgreSQL: el ex miembro ve 1 registro), y que Pint, PHPStan y
   `composer audit` pasaron. Además, en el log de `FronteraVpnDelBackofficeTest`, el código de cada caso tiene que ser
   el del «Rojo esperado» de la Tarea 1: **200** en los casos 2, 4 y 6, **401** en el 7, en el 8 **500** o el código que
   fije `AuthenticateDownload` según lo anotado en el paso 4 de la Preparación (si corta antes que
   `SubstituteBindings`), y los casos 3 y 5 **pasan**. Cualquier otro código (404, 419, 302) invalida el rojo: diagnosticar antes de seguir.
5. Lanzar al constructor (Fase V de la Tarea 1, la Tarea 2 y la Fase V de la Tarea 3).

Fase V (constructor):
1. Las tres políticas, el comentario SQL y la entrada de `CHANGELOG.md`.
2. Verde local:
   - `bash $S/verificar.sh auditoria-frontera-rls-r2 3 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/RlsDelMvpSupabaseTest.php'` → salida 0, 3 pasados, 1 omitido.
   - Regresión del candado de texto existente: `bash $S/verificar.sh auditoria-frontera-rls-r2 3 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/CascaronesDETest.php tests/Generador/RlsDelMvpSupabaseTest.php'` → salida 0.
3. El commit de abajo (sin el test, que ya está commiteado).
4. Puntos 1-4 de «Verificación final» (locales) y **PUNTO DE CONTROL 2: esperar al orquestador.**

PUNTO DE CONTROL 2 (orquestador):
1. Empujar a `origin/bugfix/claude-auditoria-frontera-rls` (un solo push con la implementación de T1, la T2 y la implementación de T3) y esperar a que aparezcan los checks.
2. Registrar el verde de las tareas 1 y 3 y el final remoto, con HEAD = el último commit empujado:
   - `bash $S/verificar.sh auditoria-frontera-rls-r2 3 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
   - el mismo literal con `1` (ver Tarea 1) y con `final` (ver «Verificación final»).
3. En el log del paso «Pest», comprobar que `RlsDelMvpSupabaseTest` da 4 pasados y **0 omitidos** (el caso de
   PostgreSQL corrió) y que convive con `MigracionesPortablesTest` en la misma base; anotarlo en el informe.

Criterios: los cuatro casos en verde contra PostgreSQL 17 (en CI); `CascaronesDETest` sigue verde; solo cambian las tres
políticas de `records` en `001_init.sql`. Commit (de implementación, Fase V):
`git commit --only -- presets/mvp-supabase/archivos/database/migrations/001_init.sql CHANGELOG.md -m "fix(seguridad): RLS del MVP Supabase exige membresía vigente para leer, editar y borrar; quien salía de la organización seguía leyendo y borrando lo que creó"`

## Verificación final

Ajuste 2-dic: Pint completo, Pest completo (Unit, Feature, Generador), el par RLS + `MigracionesPortablesTest` sobre
PostgreSQL y PHPStan nivel 8 salen del host; PHPStan, Pint completo y `composer audit` van en el job estático
(`ci.yml:98-105`); Pest con MariaDB y PostgreSQL va en el job `tests` («Pint + Pest», `ci.yml:107…`) y su evidencia es el
verde remoto del punto 5.

Constructor, en la Fase V tras el último commit y antes del PUNTO DE CONTROL 2, con
`bash $S/verificar.sh auditoria-frontera-rls-r2 final '<comando>'`, cada uno por separado y en este orden:
1. `./vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/web.php routes/api.php tests/Feature/FronteraVpnDelBackofficeTest.php tests/Generador/ConsolaDetrasDeLaVpnTest.php tests/Generador/RlsDelMvpSupabaseTest.php presets/inertia-react/archivos/routes/consola.php presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php`
   → salida 0. Si falla en un archivo que creaste o editaste, formatear **ese** archivo, commitear el formato y repetir;
   si falla en `tests/Generador/RlsDelMvpSupabaseTest.php` (congelado), `bloqueo.md` y detenerse.
   (Ambas herramientas aceptan `--base BASE` «ref git contra la que se calcula el diff» y por omisión analizan solo el
   diff, no el repo: comprobado el 10-dic con `red-team-fuzzer --help` y `universal-pattern-detector --help`.)
2. `red-team-fuzzer --base origin/develop .` → salida 0 (analiza solo el diff contra develop; salida 1 = hallazgo alto
   en un archivo del diff: se corrige en ese archivo con su commit y se repite).
3. `universal-pattern-detector --with-semgrep --base origin/develop .` → leer el informe, no solo el código de salida:
   un hallazgo alto en un archivo de `git diff --name-only origin/develop HEAD` se corrige; uno fuera del diff va a
   `.superpowers/minimax/auditoria-frontera-rls-r2/reporte.md` y no bloquea. Como el detector no lee `.sql` ni
   `tests/`, la revisión del `001_init.sql` la cubre el caso de PostgreSQL de `RlsDelMvpSupabaseTest` en CI.
4. `git status --porcelain` → vacío salvo lo ignorado (`.superpowers/`, `vendor/`, `.env`).

Orquestador, en el PUNTO DE CONTROL 2, tras los verdes de las tareas 1 y 3 (mismo run):
5. `bash $S/verificar.sh auditoria-frontera-rls-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`
   → salida 0: todos los checks del PR (`ci.yml` con Pint/PHPStan/Pest/`composer audit`, `generador.yml`,
   `preview.yml`, `supply-chain.yml`, `integracion-nucleo.yml`) en pass o skipping sobre el HEAD empujado. El test
   funcional del preset (`ConsolaSoloPorVpnTest`) no corre en el PR (`generador.yml:172-176` genera `astro-react`):
   sigue declarado como verificación de `generador.yml` tras el push a develop, como dice la Tarea 2. **Queda
   PENDIENTE, no cumplida**: el orquestador lo anota así en el reporte y en la PR, para la confirmación de otra casa.
   También queda pendiente la corrida de `FronteraVpnDelBackofficeTest` dentro del proyecto `inertia-react` generado
   (`generador.yml:258-263`, paso «Pest del proyecto generado», tras el push a develop). Su recorrido de rutas incluye
   `/consola` y `/consola/eventos`, y con `--with-rust-wasm --with-go-gateway --with-polars` podría ver rutas que el
   scaffold no tiene. Si ahí lista una ruta sin frontera, no se exceptúa: se abre una tarea nueva.

## Decisiones del dueño (César), fuera del plan

- **Cambio de comportamiento en sistemas derivados**: con `HEFESTO_ADMIN_VPN_ONLY=true`, cualquier subida de
  archivos de Livewire de un usuario autenticado, toda descarga de exportación/importación de Filament (incluido el
  enlace firmado que Filament manda por notificación) y `/api/onboarding/*` exigen la VPN. En el scaffold solo hay usuarios
  de backoffice, pero si algún sistema generado abre Livewire autenticado a usuarios fuera de la VPN (vecinos,
  clientes), se le rompe la subida. Queda escrito en CHANGELOG; propagarlo a los sistemas ya generados es otra tarea.
- `HEFESTO_ROL` por omisión `completo` y `docker-compose.prod.yml` sin `HEFESTO_ROL`: con eso la VPN es la única
  barrera de red del backoffice. Cambiar el valor por omisión o fijarlo en el compose de producción es decisión de
  despliegue, no de este arreglo.
- El alias `vpn.admin` de `bootstrap/app.php:145` es engañoso (resuelve al modo API). Renombrarlo o quitarlo cambia
  un contrato de middleware que pueden usar sistemas derivados; aquí solo se documenta y se prohíbe en el backoffice.
- Ejecutar de nuevo `001_init.sql` en los MVP Supabase ya creados (si hay alguno en uso) para recrear las políticas.

## Fuera de alcance

- Leer el panel y el rol de `Filament::getCurrentOrDefaultPanel()` / `config('filament-shield.super_admin.name')` en
  los tests: la regla de `.ai/rules/middleware-del-panel.md:56-61` rige el código de la aplicación; los tests del
  scaffold usan `admin` y `super_admin` fijos por precedente (`tests/Feature/MfaProtegeAccionesTest.php:36,55`) y el
  scaffold tiene ese panel y ese rol. Para sistemas derivados queda la nota del CHANGELOG (Tarea 1).

- S2 (OTP forzable), S4, S5, A11Y-* y PERF-* del mismo informe: otro dueño u otro carril.
- `AdminPanelProvider.php` (la frontera del panel ya está y funciona en la carga de páginas), `bootstrap/app.php`
  (alias), `FronteraDeRol`, `config/despliegue.php`, los `docker-compose*.yml`, `phpunit.xml` y los workflows.
- Añadir exportadores/importadores de Filament o la tabla `exports` al scaffold (por eso el caso de descarga no tiene
  contraprueba desde la VPN); renombrar o retirar el alias `vpn.admin`.
- Generar un proyecto `inertia-react` a mano para correr el test del preset (lo corre `generador.yml`).
- Políticas de `organizations` y `organization_memberships`, `insert` de `records`, roles `owner`/`member` y
  cualquier otra tabla del cascarón E; pgTAP o Supabase CLI en el preset.
- Propagar estos arreglos a sistemas ya generados; push, PR, merge y despliegue.


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- **Motor fijado de este plan (ajuste 2-dic): sin contenedores.** El constructor solo corre `php -l`,
  `./vendor/bin/pint` por archivo y `./vendor/bin/pest` con los archivos de `tests/Generador/` que nombra el plan,
  por `~/bin/carga-segura` donde el plan lo escribe. `tools/dev/test-aislado.sh`, `pest-con-postgres.sh` y `make test`
  **ya no se invocan**: aparecer en `verificacion.txt` o en los logs rechaza la entrega. La base de datos se prueba solo
  en CI.
- **El constructor no empuja ni abre PR**, no corre `gh` y no registra la evidencia remota: se detiene en
  «PUNTO DE CONTROL N: esperar al orquestador». El push, el PR #191 y los
  `verificar.sh` con `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold` son del orquestador.
- Las palabras `_PASSWORD` y `PORTABILIDAD_PGSQL_*` del test de la Tarea 3 son nombres de variables del CI
  (`ci.yml:158-160`, clave de prueba del CI definida allí, no es un secreto): son esperadas en el diff de ese test.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega (la única justificada es la
  del punto anterior).

## Crítica ronda 4 (Opus, 10-dic): 8 objeciones, todas incorporadas

Congelado solo en el paso 2 de la Tarea 0; ancla «Test completo …RlsDelMvpSupabaseTest.php»; Tarea 2 en dos commits
(test en rojo, luego implementación) con `git add` de rutas nuevas; restos de `gh pr checks` reemplazados por
`ci-github.sh`; citas de `ci.yml` corregidas (job estático `:98-105`, `tests` `:107…`, servicio `:131-141`, variables
`:158-160`); párrafo completo de `.ai/rules/middleware-del-panel.md:23-26`; `AuthenticateDownload` medido en la
Preparación y código del caso 8 condicionado a esa medida; citas `:298-301` y `:60-73`.

## Crítica ronda 5 (Opus, 10-dic): 2 objeciones de forma, incorporadas

(1) Verificación final declara pendiente también la corrida de `FronteraVpnDelBackofficeTest` en el proyecto
`inertia-react` generado, y la viñeta del CHANGELOG de la Tarea 2 lo dice; (2) los dos tests congelados ya no figuran
como «nuevo» en las listas de archivos de las Tareas 1 y 3.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus cumplida (tope que fijó César). Las 2 objeciones de la ronda 5 eran de forma (el propio
crítico: «ninguna de fondo») y están incorporadas; no queda ninguna objeción pendiente conocida. Se sella con
`ARQ_CRITICA_PLAN=0` para no abrir una sexta ronda.

PLAN_LISTO
