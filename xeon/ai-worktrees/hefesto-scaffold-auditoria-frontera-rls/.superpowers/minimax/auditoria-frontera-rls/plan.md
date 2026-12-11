# Auditoría hefesto-scaffold 2026-12-01: frontera VPN del backoffice (S1) y RLS del MVP Supabase (S3)

> **Verificación ajustada 2-dic: sin Xeon; evidencia remota (gh pr checks) donde hace falta base de datos.**
> Regla de César (2-dic): en el Xeon solo código y tests puntuales livianos; nada de docker, suites completas, E2E ni
> builds pesados. Salen del local `tools/dev/test-aislado.sh` (docker + MariaDB del stack), `pest-con-postgres.sh`
> (docker + PostgreSQL) y PHPStan/Pest completos. Alcance, archivos y tests de aceptación **no cambian**.
> - **Local (host, sin contenedor):** `php -l`, Pint por archivo, y Pest puntual de los tests de `tests/Generador/` que
>   no usan base (`ConsolaDetrasDeLaVpnTest`, la capa de texto de `RlsDelMvpSupabaseTest`, `CascaronesDETest`).
>   Comprobado en el repo: `config/database.php:26` cae en `mariadb` sin `DB_CONNECTION` y `phpunit.xml` no define
>   SQLite (fuerza `DB_DATABASE=sistema_test`), así que **todo test con `RefreshDatabase` necesita MariaDB**: la
>   Tarea 1 entera va por CI. `tests/Pest.php:16-18` no aplica `RefreshDatabase` a `Generador`, y `TestCase` solo
>   llama `withoutVite()`: esos tests de texto no abren conexión.
> - **Remota:** el job `tests` («Pint + Pest») de `.github/workflows/ci.yml:23-189` corre en un PR hacia `develop`
>   (`:10-11`), en `ubuntu-24.04` (`:27`: `RUNNER_CI` no existe; `gh variable list -R buguenocesar92/hefesto-scaffold`
>   devuelve vacío el 2-dic y el dueño es una cuenta de usuario, sin variables de organización), con MariaDB 11 y
>   `postgres:17-alpine` como `services:` (`:36-59`) y `PORTABILIDAD_PGSQL_HOST/PORT/PASSWORD` exportados (`:76-78`):
>   ahí `RlsDelMvpSupabaseTest` corre el caso de PostgreSQL **sin omitirse**, y Pint, PHPStan nivel 8 y Pest completo
>   corren en el mismo job. **No hace falta job nuevo** (y `.github/` sigue fuera de alcance).
> - **Pushes previstos: dos.** Push 1 (rojos): los dos commits que solo traen los tests de T1 y T3. Push 2 (verdes):
>   la implementación de T1, la T2 completa (es local, y su viñeta de CHANGELOG cuelga de la entrada de T1) y la
>   implementación de T3. Cada push dispara en el PR `ci.yml`, `generador.yml`,
>   `preview.yml`, `supply-chain.yml` e `integracion-nucleo.yml` (este por `presets/**`); sin filtros de ruta nuevos
>   porque los workflows están fuera de alcance. No empujar entre medio: `concurrency.cancel-in-progress` cancelaría
>   el run anterior y gastaría minutos en vano.
> - El constructor **no empuja ni abre PR**: se detiene en cada «PUNTO DE CONTROL N: esperar al orquestador».

- Repo: `hefesto-scaffold` (Hefesto, cuenta personal). Rama `fix/auditoria-frontera-rls`.
- Base: `origin/develop` @ `a62d497aa966e27734c01b855bd912628aacaee0`.
- Worktree: `/home/cesar/ai-worktrees/hefesto-scaffold-auditoria-frontera-rls` (trabajar solo aquí; hay otras
  sesiones en el checkout principal `~/Dev/personal/hefesto-scaffold`).
- Hallazgos que cubre (informe `~/Dev/reports/personal/auditoria-hefesto-hefesto-scaffold-20261201.md`): **S1** y **S3**.
  Ambos re-verificados en la base (ver Diagnóstico). No cubre S2, S4, S5, A11Y-* ni PERF-*.
- Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md). B1 (descargas de
  Filament fuera de la frontera + invariante sobre todas las rutas), M1 (aislamiento entre organizaciones y fila del ex
  miembro intacta), M2 (motor con `docker`/`_PASSWORD` declarado), M3 (nota en CHANGELOG) y M4 (precondición de tablas
  libres en PostgreSQL) incorporados.
- Versiones (de `composer.lock` de la base): laravel/framework v13.42.0, livewire/livewire v4.4.8, filament y
  filament/actions **v5.11.0** (ref `35a082b`; el `vendor/` del checkout principal tiene v5.10.1 y está desfasado de su
  propio lock: el `routes/web.php` y el `ActionsServiceProvider` de filament/actions son idénticos en ambas, comprobado
  en el zip de la caché de composer de la ref `35a082b`), pestphp/pest v4.7.8, phpunit 12.5.33. PHP del host 8.4.28 (sin `pdo_pgsql`); imagen del stack
  `hefesto-scaffold-app:release-20261122` con PHP 8.5.13 y `pdo_pgsql`.

## Preparación (una sola vez, antes de la Tarea 1; no es verificación)

1. El worktree no tiene `vendor/` y su `composer.lock` difiere del checkout principal; Pint y el Pest puntual del host
   lo necesitan:
   `cd /home/cesar/ai-worktrees/hefesto-scaffold-auditoria-frontera-rls && ~/bin/carga-segura frontera-composer -- composer install --no-interaction --no-progress --prefer-dist`
   (usa `~/.config/composer/auth.json` del host para los tres repos vcs privados de `composer.json:102-110`).
   Si falla por credenciales: **detenerse**, escribir `bloqueo.md` con el error literal; no copiar `vendor/` de otro
   checkout. Es instalación de dependencias, sin docker.
2. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Cómo se corre cada cosa en este worktree (ajuste 2-dic; nada usa docker):
- Pest puntual en el host, **solo** para los archivos de `tests/Generador/` que nombra este plan:
  `~/bin/carga-segura frontera-pest -- ./vendor/bin/pest <archivos>`. Nunca `make test`, nunca `tools/dev/test-aislado.sh`,
  nunca Pest sin archivos ni un test de `tests/Feature/` (necesitan MariaDB: van por CI).
  Si uno de esos tests de `Generador` falla por conexión a base o por algo ajeno al test, `bloqueo.md` con el error
  literal y esa verificación queda solo remota; no se inventa configuración de base.
- Pint por archivo: `./vendor/bin/pint <archivos PHP de la tarea>` antes de cada commit (el CI corre `pint --test`
  sobre todo el repo: un test sin formatear pondría el rojo en el paso equivocado).
- Sintaxis: `php -l <archivo>`.
- Pest con MariaDB/PostgreSQL, Pint completo y PHPStan nivel 8: **solo en CI**, job `tests` de `ci.yml`.
- Evidencia remota (la registra **el orquestador**, nunca el constructor), literal de la coordinación 2-dic:
  - Rojo: `bash $S/verificar.sh auditoria-frontera-rls <N> --rojo 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300'`
  - Verde y final: `bash $S/verificar.sh auditoria-frontera-rls <N|final> 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 191 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 191 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
  - `191` lo reemplaza el orquestador al re-sellar tras abrir el PR borrador (`--draft --base develop`).
  - Justo después de cada push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks antes de
    correr `verificar.sh`. Ese mensaje **no** vale como rojo, ni un check pendiente: el rojo es solo con checks
    registrados y terminados.
  - Un rojo remoto solo vale si falla el paso «Pest» del job `tests` por los tests de la tarea. El orquestador lo
    comprueba con `gh run view <id> -R buguenocesar92/hefesto-scaffold --log-failed` y busca el nombre del archivo de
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
- **Livewire**: la lista persistente es `app/Providers/AppServiceProvider.php:241-255`
  (`TwoFactorAuthentication`, `AcotarVidaDeSesion`, `SinCacheParaAutenticados`): la frontera no está. Las acciones del
  panel viajan por `POST /livewire-{hash}/update`, que solo reaplica los persistentes tomados de la ruta de origen.
  Resultado: con una cookie de sesión verificada, desde Internet se opera el panel por Livewire aunque `GET /admin`
  dé 403. Mismo patrón y mismo motivo que ya documenta `.ai/rules/middleware-del-panel.md` («`authMiddleware` solo
  cubre la primera carga»).
- **Subida temporal y previsualización** de Livewire: `app/Providers/AppServiceProvider.php:261-266`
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
  - `headless.v1.*` y `observability.health.ready` / `observability.metrics` (`routes/api.php:34-57,72-77`): llevan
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
   (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:203-211`, v4.4.8):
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

- Ojo con la suite: `phpunit.xml:30` fija `HEFESTO_ADMIN_VPN_ONLY=false`, así que los tests existentes no ven la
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
  `sistema` y exporta `PORTABILIDAD_PGSQL_*` (`.github/workflows/ci.yml:49-58,76-78`); el patrón de conexión y de
  omisión sin host es el de `tests/Feature/MigracionesPortablesTest.php:32-67,89-95`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son cuatro líneas de middleware en rutas y listas ya existentes y
  tres políticas SQL corregidas: un arreglo de causa sobre mecanismos del framework (middleware persistente de
  Livewire, RLS de PostgreSQL), sin tres variantes concretas ni acoplamiento probado que un patrón resuelva.

## Reglas para el constructor

- TDD estricto por tarea: crear el test **copiado tal cual** de este plan. Lo local se registra tú mismo con
  `bash $S/verificar.sh auditoria-frontera-rls <N> [--rojo] '<comando local literal de la tarea>'`. Lo remoto
  (`gh pr checks …`) lo registra **solo el orquestador**: tú commiteas, te detienes en el «PUNTO DE CONTROL» y no
  corres `gh`.
- Orden de trabajo con dos pushes (ajuste 2-dic): **Fase R**: test de T1 (commit solo del test) y test de T3
  (commit solo del test) → PUNTO DE CONTROL 1. **Fase V**: implementación de T1, T2 completa (rojo y verde locales;
  va después de T1 porque su viñeta de CHANGELOG cuelga de la entrada de T1) e implementación de T3, cada una con su
  commit → PUNTO DE CONTROL 2. Los commits de la tarea se parten en «test» e «implementación»;
  los mensajes de commit del plan van en el de implementación, y el del test es `test(seguridad): <lo que prueba>, en rojo`.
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

## Tarea 1: la frontera VPN cubre Livewire, subidas, `/verificar-mfa`, `/api/onboarding` y las descargas de Filament

Archivos:
- `tests/Feature/FronteraVpnDelBackofficeTest.php` (nuevo, el de abajo).
- `app/Providers/AppServiceProvider.php`:
  - `use App\Http\Middleware\EnsureVpnOrTunnelAccess;`
  - en `Livewire::addPersistentMiddleware([...])` (`:241-255`) agregar `EnsureVpnOrTunnelAccess::class` **sin
    parámetro**, con un comentario corto: Livewire compara el nombre de clase antes de `:` y reaplica el de la ruta
    (con su `:admin`); con el parámetro en la lista no se reaplicaría nunca; y por eso no se usa `isPersistent` de
    Filament.
  - `livewire.temporary_file_upload.middleware` (`:261-265`) → `['throttle:60,1', EnsureVpnOrTunnelAccess::class.':admin', 'auth', 'mfa']`.
  - `FilePreviewController::$middleware` (`:266`) → `['web', EnsureVpnOrTunnelAccess::class.':admin', 'auth', 'mfa']`.
  - Actualizar el comentario de `:257-260` para que diga que también llevan la frontera VPN.
  - Justo después, en el mismo `boot()`:
    `app('router')->prependMiddlewareToGroup('filament.actions', EnsureVpnOrTunnelAccess::class.':admin');`
    con un comentario corto: Filament registra las descargas de exportaciones e importaciones fuera del panel con el
    grupo `filament.actions` = `['web']`; va antepuesta para cortar por IP antes de que `SubstituteBindings` consulte
    la base; `prepend` solo actúa si el grupo existe, y en `boot()` ya existe (lo define `packageRegistered()`); si un
    día no existiera, `FronteraVpnDelBackofficeTest` lo detecta.
- `routes/web.php`: `use App\Http\Middleware\EnsureVpnOrTunnelAccess;` y, en `/verificar-mfa` (`:74-81`),
  `EnsureVpnOrTunnelAccess::class.':admin'` justo después de `RequestContextMiddleware::class`. Una línea de
  comentario en el bloque de `:61-73`: es pantalla del backoffice y es Livewire, así que va tras la VPN como el panel.
- `routes/api.php`: `use App\Http\Middleware\EnsureVpnOrTunnelAccess;` y en el grupo `onboarding` (`:25`)
  `[RequestContextMiddleware::class, EnsureVpnOrTunnelAccess::class.':admin', 'web', 'auth', 'mfa', 'sin-cache']`,
  con una línea en el comentario de `:16-24`.
- `.ai/rules/middleware-del-panel.md`: en «`authMiddleware` solo cubre la primera carga», un párrafo nuevo:
  «Middleware con parámetros (`EnsureVpnOrTunnelAccess:admin`): en `addPersistentMiddleware` va la clase SIN
  parámetro; Livewire compara `Str::before($m, ':')` y reaplica el de la ruta. Por la misma razón no sirve
  `isPersistent: true` de Filament. Y el alias `vpn.admin` es el modo API (sin parámetro): en rutas del backoffice
  se escribe `EnsureVpnOrTunnelAccess::class.':admin'`. Las descargas de Filament (`filament.actions`) van con
  `prependMiddlewareToGroup` en `AppServiceProvider::boot()`. Toda ruta nueva con `auth`, `mfa` o nombre `filament.*`
  nace con la frontera o el candado falla: `FronteraVpnDelBackofficeTest` recorre todas las rutas. Y al retirar o
  renombrar una página del panel, Livewire ya no reaplica nada a un snapshot viejo cuyo `memo.path` no resuelve:
  mantener la ruta o rotar la `APP_KEY`.»
- `CHANGELOG.md`, bajo `## Sin publicar`, primera entrada:
  `### Seguridad: la frontera VPN del backoffice cubre Livewire, el segundo factor y el onboarding`, con viñetas:
  qué pasaba (acciones del panel por `/livewire-*/update`, subida/previsualización, `/verificar-mfa`,
  `/api/onboarding/*` y las descargas de Filament `/filament/exports/{export}/download` y
  `/filament/imports/{import}/failed-rows/download` alcanzables fuera de la VPN con una cookie válida); qué cambia
  (incluida la invariante: toda ruta con `auth`, `mfa` o nombre `filament.*` exige la frontera, con excepciones
  declaradas en el test); **cambio de comportamiento**: con `HEFESTO_ADMIN_VPN_ONLY=true` esas rutas dan 403 fuera de
  la VPN, incluida cualquier subida de archivos de Livewire y cualquier descarga de exportación de Filament de un
  usuario autenticado; y «En un sistema ya generado: traerse los cambios de `AppServiceProvider`, `routes/web.php`,
  `routes/api.php` y el test; si el sistema añadió rutas autenticadas propias, el test dirá cuáles faltan».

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
        app('router')->getRoutes()->match(Request::create($path, 'GET'));
    } catch (NotFoundHttpException) {
        throw new RuntimeException("«{$path}» no resuelve contra ninguna ruta: el caso no probaría nada.");
    }

    $snapshot = $snapshotBase;
    $snapshot['memo']['path'] = ltrim($path, '/');
    $snapshot['memo']['method'] = 'GET';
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

Fase R (constructor):
1. Crear `tests/Feature/FronteraVpnDelBackofficeTest.php` tal cual.
2. `bash $S/verificar.sh auditoria-frontera-rls 1 'php -l tests/Feature/FronteraVpnDelBackofficeTest.php'` → salida 0.
3. `./vendor/bin/pint tests/Feature/FronteraVpnDelBackofficeTest.php` y commit **solo del test**:
   `git commit --only -- tests/Feature/FronteraVpnDelBackofficeTest.php -m "test(seguridad): candado de la frontera VPN sobre Livewire, subidas, segundo factor, onboarding y descargas de Filament, en rojo"`.
4. Seguir con la Fase R de la Tarea 3 (no esperar).

PUNTO DE CONTROL 1 (tras el test de T3; ver allí): el orquestador registra
`bash $S/verificar.sh auditoria-frontera-rls 1 --rojo 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300'`
y confirma en `--log-failed` que el paso «Pest» falla en `FronteraVpnDelBackofficeTest` (casos 1, 2, 4, 6, 7, 8 y 9
del «Rojo esperado»).

Fase V (constructor, después del PUNTO DE CONTROL 1):
1. Cambios de `AppServiceProvider.php`, `routes/web.php`, `routes/api.php`, `.ai/rules/middleware-del-panel.md` y
   `CHANGELOG.md` descritos arriba.
2. `bash $S/verificar.sh auditoria-frontera-rls 1 'php -l app/Providers/AppServiceProvider.php && php -l routes/web.php && php -l routes/api.php'` → salida 0.
3. `./vendor/bin/pint app/Providers/AppServiceProvider.php routes/web.php routes/api.php` y el commit de abajo (sin
   el test, que ya está commiteado).
4. Seguir con la Tarea 2.

PUNTO DE CONTROL 2 (tras la implementación de T3; ver allí): el orquestador registra el verde
`bash $S/verificar.sh auditoria-frontera-rls 1 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 191 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 191 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`.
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
  docblock de `:17-71`, cambiar «Y cuatro más» por «Y cinco más» y agregar la viñeta: «`EnsureVpnOrTunnelAccess:admin`
  la deja tras la VPN, como `/admin`; con una cookie robada desde Internet daba la bitácora completa. Vigilado por
  `ConsolaSoloPorVpnTest`.» No usar el alias `vpn.admin` (trampa 2).
- `CHANGELOG.md`: una viñeta más en la entrada de la Tarea 1: «Preset `inertia-react`: `/consola` y
  `/consola/eventos` también quedan tras la VPN (`routes/consola.php`). En un sistema ya generado con la consola:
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

Rojo esperado hoy: los dos casos del candado (no hay frontera en el grupo; el test del preset aún no existe si se
corre antes de crearlo: crear primero `ConsolaDetrasDeLaVpnTest.php`, verificar el rojo, y después el test del preset
y el cambio de rutas).

Verificación:
(Ajuste 2-dic: la Tarea 2 es **entera local** y va en la Fase V, después de la implementación de T1 y antes de la de
T3; el candado lee texto y no abre base. No tiene punto de control propio: su código viaja en el push 2 y el verde
del PUNTO DE CONTROL 2 la cubre además con Pint/PHPStan completos del CI. Al terminarla, seguir con la Fase V de la
Tarea 3.)
- `bash $S/verificar.sh auditoria-frontera-rls 2 --rojo '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/ConsolaDetrasDeLaVpnTest.php'`
- `bash $S/verificar.sh auditoria-frontera-rls 2 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/ConsolaDetrasDeLaVpnTest.php'` → salida 0.
- Pint de lo que toca: `./vendor/bin/pint tests/Generador/ConsolaDetrasDeLaVpnTest.php presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php presets/inertia-react/archivos/routes/consola.php` antes del commit.
- Sintaxis de lo que viaja: `bash $S/verificar.sh auditoria-frontera-rls 2 'php -l presets/inertia-react/archivos/routes/consola.php && php -l presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php'` → salida 0.
- El test del preset corre de verdad en el proyecto generado (`generador.yml`, push a develop/main). **No generar un
  proyecto inertia-react a mano** para probarlo: exige npm, composer contra los repos privados y una base; queda
  declarado como verificación de CI.

Criterios: candado en verde; `routes/consola.php` del preset con la frontera como primer middleware del grupo; nada
más del preset cambia. Commit:
`git commit --only -- tests/Generador/ConsolaDetrasDeLaVpnTest.php presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php presets/inertia-react/archivos/routes/consola.php CHANGELOG.md -m "fix(seguridad): la consola Inertia del preset va tras la VPN como el panel; servía la bitácora completa a una cookie robada desde Internet"`

## Tarea 3: RLS del MVP Supabase exige membresía vigente para leer, editar y borrar

Archivos:
- `tests/Generador/RlsDelMvpSupabaseTest.php` (nuevo, el de abajo).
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
- `CHANGELOG.md`, bajo `## Sin publicar`: `### Seguridad: el MVP Supabase ya no deja al ex miembro leer ni borrar lo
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
omite por diseño); el caso de PostgreSQL real corre en CI, donde `ci.yml:76-78` exporta el host y el test **no** se
omite. `--fail-on-skipped` ya no se usa en local (allí la omisión es esperada); en CI la evidencia de que no se omitió
la da el log del paso «Pest», que el orquestador revisa.

Fase R (constructor):
1. Crear `tests/Generador/RlsDelMvpSupabaseTest.php` tal cual.
2. Rojo local de la capa de texto:
   `bash $S/verificar.sh auditoria-frontera-rls 3 --rojo '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/RlsDelMvpSupabaseTest.php'`
   (fallan los tres casos del dataset; el de PostgreSQL sale omitido).
3. `./vendor/bin/pint tests/Generador/RlsDelMvpSupabaseTest.php` y commit **solo del test**:
   `git commit --only -- tests/Generador/RlsDelMvpSupabaseTest.php -m "test(seguridad): RLS del MVP Supabase exige membresía vigente, en rojo"`.
4. **PUNTO DE CONTROL 1: esperar al orquestador.** No sigas con la Fase V hasta que te lo indique.

PUNTO DE CONTROL 1 (orquestador):
1. Comprobar que la rama tiene, sobre la base, solo los dos commits de test de T1 y T3 (`git log --oneline a62d497a..HEAD`).
2. Empujar `fix/auditoria-frontera-rls` y abrir el PR borrador hacia `develop`; reemplazar `191` en este plan y
   re-sellar (`claude-arquitecto.sh sellar auditoria-frontera-rls`; `base.txt` tras re-sellar).
3. Esperar a que aparezcan los checks y registrar:
   - `bash $S/verificar.sh auditoria-frontera-rls 1 --rojo 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300'`
   - `bash $S/verificar.sh auditoria-frontera-rls 3 --rojo 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300'`
   (el mismo run sirve para los dos; el literal por tarea es igual).
4. Con `gh run view <id> --log-failed`, confirmar que el paso «Pest» falla en `FronteraVpnDelBackofficeTest` y en
   `RlsDelMvpSupabaseTest` (dataset y caso de PostgreSQL: el ex miembro ve 1 registro), y que Pint, PHPStan y
   `composer audit` pasaron. Si no, el rojo no vale: diagnosticar antes de seguir.
5. Indicar al constructor que siga con la Fase V.

Fase V (constructor):
1. Las tres políticas, el comentario SQL y la entrada de `CHANGELOG.md`.
2. Verde local:
   - `bash $S/verificar.sh auditoria-frontera-rls 3 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/RlsDelMvpSupabaseTest.php'` → salida 0, 3 pasados, 1 omitido.
   - Regresión del candado de texto existente: `bash $S/verificar.sh auditoria-frontera-rls 3 '~/bin/carga-segura frontera-pest -- ./vendor/bin/pest tests/Generador/CascaronesDETest.php tests/Generador/RlsDelMvpSupabaseTest.php'` → salida 0.
3. El commit de abajo (sin el test, que ya está commiteado).
4. Puntos 1-4 de «Verificación final» (locales) y **PUNTO DE CONTROL 2: esperar al orquestador.**

PUNTO DE CONTROL 2 (orquestador):
1. Empujar (un solo push con la implementación de T1, la T2 y la implementación de T3) y esperar a que aparezcan los checks.
2. Registrar el verde de las tareas 1 y 3 y el final remoto, con HEAD = el último commit empujado:
   - `bash $S/verificar.sh auditoria-frontera-rls 3 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 191 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 191 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   - el mismo literal con `1` (ver Tarea 1) y con `final` (ver «Verificación final»).
3. En el log del paso «Pest», comprobar que `RlsDelMvpSupabaseTest` da 4 pasados y **0 omitidos** (el caso de
   PostgreSQL corrió) y que convive con `MigracionesPortablesTest` en la misma base; anotarlo en el informe.

Criterios: los cuatro casos en verde contra PostgreSQL 17 (en CI); `CascaronesDETest` sigue verde; solo cambian las tres
políticas de `records` en `001_init.sql`. Commit (de implementación, Fase V):
`git commit --only -- presets/mvp-supabase/archivos/database/migrations/001_init.sql CHANGELOG.md -m "fix(seguridad): RLS del MVP Supabase exige membresía vigente para leer, editar y borrar; quien salía de la organización seguía leyendo y borrando lo que creó"`

## Verificación final

Ajuste 2-dic: Pint completo, Pest completo (Unit, Feature, Generador), el par RLS + `MigracionesPortablesTest` sobre
PostgreSQL y PHPStan nivel 8 salen del host; los corre el job `tests` de `ci.yml` (`:153-189`) y su evidencia es el
verde remoto del punto 5.

Constructor, en la Fase V tras el último commit y antes del PUNTO DE CONTROL 2, con
`bash $S/verificar.sh auditoria-frontera-rls final '<comando>'`, cada uno por separado y en este orden:
1. `./vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/web.php routes/api.php tests/Feature/FronteraVpnDelBackofficeTest.php tests/Generador/ConsolaDetrasDeLaVpnTest.php tests/Generador/RlsDelMvpSupabaseTest.php presets/inertia-react/archivos/routes/consola.php presets/inertia-react/archivos/tests/Feature/Consola/ConsolaSoloPorVpnTest.php`
   → salida 0 (si sale distinto, formatear, commitear el formato y repetir).
2. `red-team-fuzzer .` → salida 0.
3. `universal-pattern-detector --with-semgrep .` → salida 0.
4. `git status --porcelain` → vacío salvo lo ignorado (`.superpowers/`, `vendor/`, `.env`).

Orquestador, en el PUNTO DE CONTROL 2, tras los verdes de las tareas 1 y 3 (mismo run):
5. `bash $S/verificar.sh auditoria-frontera-rls final 'gh pr checks 191 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 191 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 191 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   → salida 0: todos los checks del PR (`ci.yml` con Pint/PHPStan/Pest/`composer audit`, `generador.yml`,
   `preview.yml`, `supply-chain.yml`, `integracion-nucleo.yml`) en pass o skipping sobre el HEAD empujado. El test
   funcional del preset (`ConsolaSoloPorVpnTest`) no corre en el PR (`generador.yml:172-176` genera `astro-react`):
   sigue declarado como verificación de `generador.yml` tras el push a develop, como dice la Tarea 2.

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
  «PUNTO DE CONTROL N: esperar al orquestador». El push, el PR borrador, el re-sellado con `191` y los
  `verificar.sh` con `gh pr checks` son del orquestador.
- Las palabras `_PASSWORD` y `PORTABILIDAD_PGSQL_*` del test de la Tarea 3 son nombres de variables del CI
  (`ci.yml:76-78`, clave de prueba `sistema_pass`, no es un secreto): son esperadas en el diff de ese test.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega (la única justificada es la
  del punto anterior).

PLAN_LISTO
