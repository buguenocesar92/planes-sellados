# Plan: feria-sesion-fiscalizador

Repo: `feria-graneros` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/feria-sesion-fiscalizador`, rama
`feature/claude-sesion-fiscalizador-20261206`, base `d2f175f` (origin/develop).

Pedido de César (2026-12-06): en la PWA de terreno los usuarios con rol `fiscalizador` mantienen la sesión hasta las
23:59:59 (America/Santiago) del día en que ingresaron, sin corte por inactividad. Los demás roles y el panel siguen con
120 minutos de inactividad. El servidor impone el vencimiento; hay cierre remoto desde el panel con auditoría; cookie
Secure, HttpOnly, SameSite=Lax y regeneración del id al ingresar. Va a producción durante la temporada de ferias
(excepción de César): la imagen nueva tiene que tolerar una base SIN la columna nueva (la migración se aplica aparte,
con su propia autorización y respaldo). Se prueba con el ingreso local (POST /login y el login del panel): el SSO
municipal está apagado en este sistema (Diagnóstico 17).

Zona sensible: sí. Construye: sonnet (`CONSTRUCTOR_MODELO=sonnet bash /home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-api-construye.sh feria-sesion-fiscalizador`), NUNCA MiniMax. Revisión de otra casa (agy directo) antes de fusionar.

Despliegue en ventana fuera de horario de feria, con respaldo previo verificado y reversa probada en seco; lo autoriza César.

El lanzador del constructor lee además `.superpowers/minimax/feria-sesion-fiscalizador/anexo-coordinador.md` (cómo
encaja su prompt con este plan: `verificar.sh` en vez de `tee`, `git add` de archivos nuevos exactos). Si el plan y el
anexo chocan, manda el plan.

## Docker permitido: no

## Datos de cliente: no

## Diagnóstico

1. **La PWA de terreno es `/fiscalizar`, no `/terreno`.** `routes/web.php:276-319`: `/fiscalizar`, `/fiscalizar/puestos`,
   `/fiscalizar/registro`, `/fiscalizar/historial` (Inertia) y los JSON `/fiscalizar/buscar`, `/fiscalizar/visitas`,
   `/fiscalizar/sincronizar`, `/fiscalizar/registro/*`, todos con `['auth', 'can:usar-feria', 'mfa']`. No existe ninguna
   ruta `/terreno`. Login propio de la PWA: `POST /login` (`routes/web.php:96-138`), que ya hace
   `$request->session()->regenerate()` (`:120`) tras `Auth::attempt()`.
2. **La vida de la sesión es global.** `config/session.php:59`: `'lifetime' => $enteroPositivo(env('SESSION_LIFETIME', 120), 120)`.
   Es a la vez el TTL del almacén (Redis en `.env.example:40`; GC por lotería con `database`) y la caducidad de la
   cookie. `expire_on_close` (`:61`) por defecto `false`. Cookie: `secure` (`:214`, encendido fuera de `local`),
   `http_only` (`:230`, `true`), `same_site` (`:247`, `lax`). Efectivo en `testing` (medido con
   `php artisan config:show session --env=testing`): driver `array`, lifetime 120, secure true, http_only true, lax.
3. **«Recordarme» no interfiere.** `app/Http/Middleware/IgnorarCookieDeRecordar.php:36-48` quita la cookie de recordar
   antes de que ningún guard la vea (primero en «web», `bootstrap/app.php:87-89`, y primero en el panel,
   `app/Providers/Filament/FeriaPanelProvider.php:238`); `POST /login` no la emite. No hay sesión que reviva sola.
4. **Ya existe la marca del instante de ingreso.** `app/Listeners/MarcarInstanteDeIngreso.php:41-77` (descubierto por
   Laravel) escribe en la sesión `RescateDelSegundoFactor::CLAVE_INGRESO` = `'auth.ingreso_en'`
   (`app/Support/RescateDelSegundoFactor.php:58`), en ms, en CADA `Login`, y la huella `password_hash_web`. Se
   reutiliza como «inicio de sesión» calculado en el servidor.
5. **Pilas de middleware.** Grupo «web»: `bootstrap/app.php:75-81` (append: Cabeceras, Nonce, CSP, `LatidoActividad`,
   `HandleInertiaRequests` al final a propósito) y `:120` `authenticateSessions()`. El panel NO pasa por «web»: su pila
   está en `FeriaPanelProvider.php:234-255` (`StartSession` `:248`, `AuthenticateSession` `:249`). Invitados →
   `/ingresar` (`bootstrap/app.php:131`, `redirectGuestsTo`).
6. **Livewire pasa por «web», no por la pila del panel.** La ruta de actualización la registra
   `vendor/livewire/livewire/src/Mechanisms/HandleRequests/HandleRequests.php:28-31`:
   `Route::post($path, $handle)->middleware(['web', RequireLivewireHeaders::class])->name('default-livewire.update')`.
   Medido con `php artisan route:list --name=livewire.update --env=testing`: `POST livewire-1c51d009/update
   default-livewire.update` (el prefijo es un hash: en los tests se usa `route('default-livewire.update')`).
   `RequireLivewireHeaders.php:15-16` responde 404 si falta la cabecera `X-Livewire` o el cuerpo no es JSON. El panel
   va en `->spa()` (`FeriaPanelProvider.php:88`): casi toda la navegación del panel es este POST.
7. **El panel sondea cada 15 s.** `FeriaPanelProvider.php:232`: `->databaseNotificationsPolling('15s')`: con una
   pestaña del panel abierta llega un POST Livewire cada 15 s, que cuenta como actividad. Hoy ya pasa igual con el
   TTL de 120 min (cada petición lo renueva). Ver Riesgos y Fuera de alcance.
8. **Todos los ingresos pasan por `SessionGuard::login()`, que escribe la llave del guard en la sesión.** Verificado en
   `vendor/` (base `d2f175f`):
   - PWA: `routes/web.php` `Auth::attempt()` → `vendor/laravel/framework/src/Illuminate/Auth/SessionGuard.php:446`
     `$this->login($user, $remember)`.
   - Panel: `app/Filament/Pages/Auth/Ingresar.php:98` `parent::authenticate()` →
     `vendor/filament/filament/src/Auth/Pages/Login.php:188` `$authGuard->attemptWhen(…)` → `SessionGuard.php:483`
     `$this->login(…)`.
   - SSO municipal: apagado en este sistema (Diagnóstico 17); si se encendiera, también entra por `Auth::login()`
     (`vendor/muni-graneros/laravel-muni-shared/src/Sso/KeycloakSsoController.php:261`).
   - `SessionGuard.php:571-573`: `login()` llama a `updateSession($id)`, que escribe la llave.
   - Barrido de `app/`, `routes/` y `vendor/muni-graneros/*/src` por `loginUsingId|->login(|Auth::login|setUser(|onceUsingId`:
     solo el SSO apagado (`:261`) y la configuración del panel (`->login(Ingresar::class)`, `FeriaPanelProvider.php:45`). No hay
     camino de ingreso que autentique sin escribir la llave: la exención de `actingAs` (sin llave, sin vencimiento) no
     abre nada en producción.
9. **Zona horaria.** `config/app.php:68`: `'timezone' => env('APP_TIMEZONE', 'UTC')`; `.env.example:11`:
   `APP_TIMEZONE=America/Santiago` (producción probablemente en Santiago). `phpunit.xml` no fija zona; `.env.testing`
   existe y está versionado (no se leyó): el efecto medido con `php artisan config:show app.timezone --env=testing` es
   **`UTC`**. Una columna `timestamp` guarda la hora de pared de `app.timezone`: en Santiago, durante la hora repetida
   del cambio de horario de abril, un cierre hecho en la segunda pasada se releería una hora antes y dejaría viva una
   sesión abierta en la primera pasada. Por eso `sesiones_cerradas_en` es un **entero de época** (Diseño).
10. **Roles y permisos.** `app/Support/Roles.php:27-31` (`administrador`, `feria`, `fiscalizador`); permisos custom en
    `app/Support/Permisos.php:26-63` y `config/filament-shield.php:137-143`; el administrador los recibe porque
    `shield:generate` le da todo lo que genera (`define_via_gate => false`; no hay `Gate::before` en `app/`). Candados:
    `tests/Feature/ClavesPermisosShieldTest.php` + `tests/Fixtures/claves-permisos-shield.json` y
    `tests/Feature/PermisosPersonalizadosDeShieldTest.php`. El rol `feria` recibe sus custom en
    `database/seeders/PermisosRolesSeeder.php:96-101` (incluye `ACCESO_PANEL_FERIA` y `GESTIONAR_FISCALIZADORES`).
11. **Fiscalizador ↔ cuenta.** `app/Models/Fiscalizador.php` tiene `user_id` (nullable) y `user()`; el `Select user_id` del
    formulario (`FiscalizadorResource.php:56-59`) ofrece **todas** las cuentas; `recordActions` solo tiene `EditAction`
    (`:126-128`); policy `app/Policies/FiscalizadorPolicy.php` sin acotar por feria; el cargo admite `administrador`
    (`:96-101`). Vector IDOR: ver Tarea 4.
12. **Auditoría.** `spatie/laravel-activitylog` 5.1.6; patrón del repo:
    `activity('seguridad')->performedOn($usuario)->withProperties([...])->log('…')`
    (`app/Console/Commands/CodigoDeRescate.php:85-88`), sin correo ni secretos en las propiedades.
13. **Despliegue.** `docker/docker-entrypoint.prod.sh:82-89`: las migraciones **NO** se aplican al arrancar; se aplican
    aparte, antes de levantar la imagen, con respaldo (README, «Migraciones: nunca solas», `README.md:163`). El
    entrypoint sí corre `shield:generate` (`:92`) y `PermisosRolesSeeder` (`:98`). Si la imagen sube sin la migración,
    «Cerrar sesiones» da 500 al guardar (columna inexistente); el middleware no falla (Eloquent no está en modo
    estricto: `grep shouldBeStrict|preventAccessingMissingAttributes app/ bootstrap/` vacío) pero el cierre remoto no existe.
14. **Service worker y cola offline.** `public/sw.js`: navegación red-primero sin guardar la respuesta (`:126-131`), solo
    estáticos del propio origen en caché (`:139-158`), XHR/fetch no interceptado (`:161-165`): **no hay respuestas
    autenticadas en caché**. Cola: `resources/js/hooks/useColaOffline.ts:50-90` + `resources/js/lib/http.ts:46-59`:
    `postJson` no mira el status; ante 401/419 `respuesta.pendientes.includes` lanza (`:78`), el `finally` corre y la
    visita **NO se elimina** de IndexedDB; se reintenta al montar y al volver la red (`:93-113`), o sea tras el nuevo
    ingreso. El plan no toca JS.
15. **Quién más usa el tiempo de vida de la sesión (medido sobre `d2f175f`).** La Tarea 2 cambia lo que significa
    `session.lifetime` (de 120 a 1500 min), así que se barrió todo lo que podría calcular con ese valor:
    - Tests y paquetes: `grep -rn "lifetime\|getMiddlewareGroups\|getMiddleware()" tests/ vendor/muni-graneros/` da
      exactamente `tests/Unit/ConfigEnvVaciaTest.php:239` y `:251` (`['lifetime']`), que la Tarea 2 ajusta. Ningún
      test ni paquete `muni-graneros/*` fija la lista de middleware de «web» o del panel.
    - Código de la app: `grep -rnE "session\.lifetime|SESSION_LIFETIME|getSessionConfig|\[.lifetime.\]" app config routes resources docker bootstrap --include=*.php --include=*.yml --include=*.yaml --include=*.ts --include=*.tsx --include=*.sh`
      da exactamente tres líneas:
      `config/services.php:11` (comentario del closure `$enteroPositivo` de ese archivo: «con SESSION_LIFETIME en 0 la
      sesión no expira nunca»; es texto, no lee el valor), `config/session.php:8` (comentario equivalente en
      `config/session.php`) y `config/session.php:59` (la definición que cambia la Tarea 2). En `app/`, `config/`,
      `routes/`, `resources/`, `docker/` y `bootstrap/` nadie más lee el valor: no hay aviso de «sesión por vencer»,
      cookie propia ni TTL derivado. En `vendor/` sí lo leen, además del almacén y la cookie de sesión
      (`Illuminate/Session/SessionManager.php`, `Session/Middleware/StartSession.php:257-259`): la cookie `XSRF-TOKEN`
      (`Illuminate/Foundation/Http/Middleware/PreventRequestForgery.php:244`) y el buzón de notificaciones flash de
      Filament (`filament/notifications/src/NotificationMailbox.php:103,188`). Los dos pasan de 2 a 25 h (Riesgos).
    - Despliegue: `cat docker-compose.yml docker-compose.prod.yml Dockerfile docker-entrypoint.sh docker/docker-entrypoint.prod.sh | grep -cE "SESSION_LIFETIME|lifetime"`
      da `0` (los cinco archivos existen): ningún compose ni entrypoint fija `SESSION_LIFETIME`, así que en producción vale lo que diga el
      `.env` del servidor (por omisión 120, que sigue significando «minutos sin actividad»).
    - El paso 2.0 repite este barrido como compuerta antes de tocar la configuración.
16. **Tests y entorno.** Sin MariaDB local (`DB_DATABASE=graneros_test`, `phpunit.xml:30`): los tests con base
    (DatabaseTransactions sobre la BD sembrada) **no corren en local**; los corre el CI de GitHub
    (`.github/workflows/ci.yml:171-211`: migrate → shield:generate → db:seed → SnapshotSeeder → `php artisan test`).
    Corren en local (medido): `tests/Unit/*` puros, `ClavesPermisosShieldTest`, `VencerSesionRegistradaTest`,
    `VencerSesionInactividadTest`, `CierreRemotoSinColumnaTest` y dos casos de `PermisosPersonalizadosDeShieldTest`. PHPStan (nivel 8) corre en local.
17. **El SSO municipal (Keycloak) está apagado en feria-graneros y no existe en producción.** Cómo se apaga, en el
    código (efecto de `SSO_ENABLED` distinto de `true`):
    - `config/services.php:129`: `'enabled' => env('SSO_ENABLED', false)`; `.env.example:159`: `SSO_ENABLED=false`.
    - `routes/web.php:375-385`: las cuatro rutas `/auth/sso`, `/auth/sso/callback`, `/auth/sso/logout` y
      `/auth/sso/backchannel` solo se registran dentro de `if (config('services.keycloak.enabled'))`: apagado, no
      existen (404). Con `route:cache` la condición se evalúa al cachear.
    - `resources/views/auth/sso-boton.blade.php:1` (`@if (config('services.keycloak.enabled'))`) hasta `:78`
      (`@endif`): el botón y el auto-login silencioso (`:30`, `:58-62`, `?silent=1` a los 700 ms) no se dibujan, ni en
      `/ingresar` (`resources/views/auth/ingresar.blade.php:27`) ni en el login del panel
      (`app/Providers/Filament/FeriaPanelProvider.php:48`).
    - El controlador del paquete corta igual si alguien llegara a él: `abort_unless(config('services.keycloak.enabled'), 404)`
      en `KeycloakSsoController.php:108`, `:154` y `:346`; y `urlLogout()` devuelve el login local cuando está apagado
      (`:514`), así que `/salir` (`routes/web.php:233-246`) termina en `/ingresar`.
    - Consecuencia para este plan: no hay cierre de Keycloak que hacer; el vencimiento y el cierre remoto se prueban con
      el ingreso local. Si algún día se activa `SSO_ENABLED`, el cierre remoto y el vencimiento NO cierran la sesión de
      Keycloak, y el auto-login silencioso (`sso-boton.blade.php:38-62`) los rodea: antes de activarlo hay que agregar
      el single logout (Fuera de alcance y Aviso).
18. **El panel tiene su propio login.** `route:list`: `GET feria/login` (`filament.feria.auth.login`); las rutas del
    panel se llaman `filament.feria.*` y su pila empieza por `panel:feria`
    (`vendor/filament/filament/src/Panel/Concerns/HasMiddleware.php:99-105`), que fija el panel actual: ahí
    `Filament::getLoginUrl()` da `…/feria/login`. Sin `redirectTo`, una `AuthenticationException` usa
    `redirectGuestsTo('/ingresar')` (`bootstrap/app.php:131`), que es el login de la PWA.
19. **La suite existente que hace ingresos reales o mueve el reloj** (medido; el detalle por archivo está en 3.0). Sin
    BD no se puede correr, así que se analizó leyendo el código: `MarcarInstanteDeIngreso` sella `auth.ingreso_en` en
    TODO `Login` (también `Auth::login()` en el código del test, porque escribe en el almacén del guard), y en los tests
    el almacén de sesiones conserva sus datos entre peticiones del mismo test
    (`vendor/laravel/framework/src/Illuminate/Session/Store.php:116`, `array_replace`). `actingAs` no escribe la llave
    del guard. Ningún test existente usa `/salir`.
20. **El corte de 120 minutos cubre el panel y a toda cuenta que no es fiscalizador de terreno** (subir
    `session.lifetime` a 1500 cambia el TTL y la GC del almacén para TODAS las sesiones, así que el corte tiene que
    ponerlo el middleware en todos los caminos con sesión):
    - Decisión: `User::tieneSesionDeJornadaCompleta()` (Tarea 3, B) es verdadera SOLO para el rol `fiscalizador` sin
      rol administrador y sin `acceso_panel_feria`; cualquier otra cuenta (feria, administrador, fiscalizador con panel,
      cuenta sin rol, o un fiscalizador que perdió el rol) cae en la rama de inactividad de
      `VigenciaDeSesion::motivoDeCierre()` con `session.inactividad` (120).
    - El panel: entrar exige `acceso_panel_feria` o ser administrador (`app/Models/User.php:88-97`,
      `canAccessPanel()`), así que en el panel nunca hay jornada completa: siempre 120 minutos.
    - Caminos con sesión y dónde corre `VencerSesion`: grupo «web» (`bootstrap/app.php:75-81`, se agrega después de
      `AddCspHeaders` `:78`), que cubre `routes/web.php` (`ApplicationBuilder.php:229-233` lo envuelve en `web`), las
      rutas de `routes/api.php` con sesión (`:25`, `:45`, `:71`, `:75`, `:76`, todas con `'web'`), Livewire
      (`HandleRequests.php:28-31`) y la autorización de canales
      (`bootstrap/app.php:30` → `ApplicationBuilder.php:126-129` → `BroadcastManager.php:89`, `['web']` por omisión);
      la pila propia del panel (`FeriaPanelProvider.php:234-255`, se agrega después de `AuthenticateSession` `:249`).
      Sin sesión (no aplica): `routes/api.php:59` (`TokenServicio`), `:66` (`throttle`), `config/filament-mcp.php:36-38`
      (solo `throttle`).
    - Efecto en la GC: las claves de sesión viven en Redis hasta 25 h desde la última petición (antes 2 h), pero pasados
      120 minutos sin actividad la primera petición las invalida (`invalidate()`) y no sirven para entrar. Lo prueban
      `VencerSesionInactividadTest` (local, con `session.lifetime` = 1500) y los casos de 120 minutos de
      `SesionDeJornadaDelFiscalizadorTest` (CI, con ingreso real por POST /login y por el login del panel).
21. **Dónde se despliega feria-graneros (lo que dice el repo).**
    - No hay workflow de despliegue: `.github/workflows/ci.yml:7-12` («Este proyecto NO despliega al VPS ni publica la
      imagen»); los únicos workflows son `ci.yml` y `secretos.yml`. Variables de Actions del repo (medido con
      `gh variable list`): solo `RUNNER_CI`; **no existe `APLICAR_MIGRACIONES` en este repo**.
    - La imagen se construye y publica a mano (`README.md:134-158`, `ghcr.io/muni-graneros/feria-graneros:sha-…`) y se
      despliega «en el VPS» por tag fijo, que deja a mano la reversa (`README.md:160-161`;
      `docker-compose.prod.yml:35-42`, `image: ${APP_IMAGE:-…:latest}`).
    - Runbook de migración: `README.md:163-190` («Migraciones: nunca solas»: `COMPOSE="docker compose -f
      docker-compose.yml -f docker-compose.prod.yml"` en `:174`, `migrate:status --pending=1`, `migrate --pretend`,
      respaldo `mariadb-dump`, `migrate --force` con la imagen nueva y recién después `up -d --wait`). La compuerta
      `APLICAR_MIGRACIONES` está descrita para cuando exista un workflow de despliegue (`README.md:196-203`).
    - Nombres del stack: contenedores `feria-graneros-frankenphp`, `-reverb`, `-worker`, `-mariadb`, `-redis`
      (`docker-compose.yml:3`, `:63`, `:113`, `:158`, `:185`), volumen `mariadb_feria_data` (`:243`), red
      `municipio_servicios` (`:239`), volumen de storage `feria-graneros_storage` (`docker-compose.prod.yml:203`).
    - **Dato pendiente para el coordinador:** el host y la ruta del stack en el VPS NO están en el repo. `/srv/app-ferias`
      corre `ferias-api-graneros`, no este sistema. Antes de la ventana, el coordinador fija host, ruta y quién/cómo
      enciende `APLICAR_MIGRACIONES` (no hay workflow que la lea en este repo) y lo anota en `reporte.md`.

## Diseño

- **Una decisión pura** `App\Support\VigenciaDeSesion::motivoDeCierre(ingresoMs, actividadMs, jornadaCompleta,
  cerradasEnSegundos, ahora, minutosDeInactividad): ?MotivoDeCierreDeSesion` (null = vigente), sin BD ni reloj propio.
  Jornada completa: vence cuando `ahora >= inicio del día siguiente (Santiago) al del ingreso`, sin corte por
  inactividad. Resto: vence si `ahora - max(actividad, ingreso) >= minutos`. Ambos: vence si
  `intdiv(ingresoMs, 1000) <= cerradasEnSegundos`. Sin ingreso: vence.
- **`users.sesiones_cerradas_en` es un entero de época** (`unsignedBigInteger`, cast `integer`, `@property int|null`):
  el cierre remoto no depende de `app.timezone` ni de la hora repetida de abril (Diagnóstico 9; caso unitario propio).
- **Valor de vida: `session.lifetime` = `max(1500, inactividad)`** y **`session.inactividad` = `SESSION_LIFETIME`**
  (120 por omisión). 1500 min = 25 h, el día más largo del año en Santiago: el sábado del cambio de horario de abril
  (2026-04-04) a las 24:00 los relojes vuelven a las 23:00, así que ese día dura 25 h. Un ingreso a las 00:00:00 tiene
  que llegar vivo a 23:59:59 (segunda pasada) aunque no haya ni una petición entre medio (TTL de Redis, GC de
  `database` y caducidad de la cookie se renuevan desde la última respuesta; peor caso: ingreso 00:00:00 y una sola
  petición a las 23:59:59 de la segunda pasada = 1499 min 59 s < 1500). Con 1440 el almacén moriría a las 23:00 de la
  segunda pasada, una hora antes de que termine la jornada; un caso unitario fija el invariante. `SESSION_LIFETIME` conserva
  su sentido para quien opera («minutos sin actividad»): no hay que tocar el `.env` de producción.
- **Middleware `App\Http\Middleware\VencerSesion`** en «web» (PWA, Livewire, `/salir`, API con sesión) y en la pila del
  panel: si la sesión tiene la llave del guard y la cuenta resuelta, evalúa `VigenciaDeSesion`. Si sigue vigente, anota
  `auth.actividad_en` (ms). Al vencer: `logout`, `invalidate`, `regenerateToken` y `AuthenticationException`
  (401 JSON / 302): en las rutas del panel (`filament.*`) con `redirectTo = Filament::getLoginUrl()` (`/feria/login`);
  en el resto, `/ingresar` como hoy (`redirectGuestsTo`).
- **Base sin la columna** (imagen nueva, migración aún sin aplicar, o vuelta a la imagen anterior y otra vez a esta):
  `VencerSesion` lee `sesiones_cerradas_en`, que llega `null` (Eloquent sin modo estricto, comprobado en el test) y no
  falla; el ingreso no la toca. El cierre remoto queda deshabilitado: `App\Support\EsquemaDeSesiones`
  (`Schema::hasColumn('users', 'sesiones_cerradas_en')`, una consulta por petición gracias a `#[Scoped]`) y
  `FiscalizadorPolicy::cerrarSesiones()` lo niega mientras no esté la columna: la acción no aparece y forzarla no
  escribe (en vez de un 500 al guardar). Al migrar, aparece en la petición siguiente sin reiniciar.
- **Jornada completa** = `User::tieneSesionDeJornadaCompleta()`: rol `fiscalizador` y NO administrador y SIN
  `acceso_panel_feria`. Se evalúa en cada petición.
- **Cierre remoto**: acción `cerrarSesiones` en la tabla de `FiscalizadorResource`, autorizada por
  `FiscalizadorPolicy::cerrarSesiones()`: permiso nuevo `cerrar_sesiones_fiscalizadores`; cuenta enlazada; un
  administrador cierra cualquiera; quien no es administrador solo cierra cuentas de terreno (ni administradoras ni con
  `acceso_panel_feria`). Registro `activity('seguridad')`. No se borran filas del almacén.
- **Permiso al rol `feria`** en `PermisosRolesSeeder`; el administrador lo recibe por `shield:generate`.
- **Despliegue**: aplicar ANTES la migración, aparte y con respaldo («Migraciones: nunca solas»); el entrypoint no migra.
  Las sesiones abiertas sin `auth.ingreso_en` y las no-fiscalizador con ingreso de hace más de 120 min caen una vez en
  su siguiente petición.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una función pura de decisión, un middleware y una acción de
  Filament; dos ramas de política (jornada / inactividad) no justifican un Strategy y no hay acoplamiento probado.

## Entorno (léelo entero antes de empezar)

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- **Paso 0 (antes de la Tarea 1).** `.superpowers/` no está en el `.gitignore` del repo: lo excluye
  `.git/info/exclude:24` (medido con `git check-ignore -v`). Las compuertas de árbol limpio dependen de eso. Corre:
  `bash $S/verificar.sh feria-sesion-fiscalizador 1 'git check-ignore -q .superpowers/minimax/feria-sesion-fiscalizador/verificacion.txt && echo SUPERPOWERS_IGNORADO'`.
  Esperado (medido): `SUPERPOWERS_IGNORADO`, exit 0. Si no → `bloqueo.md` y PARA (no edites `.gitignore`). Además,
  todo `git status` de este plan va acotado con `-- . ':(exclude).superpowers'`.
- Directorio actual: `/home/cesar/ai-worktrees/feria-sesion-fiscalizador` (`verificar.sh` corre con `bash -c` en la raíz
  del repo). Nunca encadenes un cambio de directorio con `&&` (lo bloquea un hook): para git usa
  `git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador`.
- PHP 8.5: todos los comandos llevan `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`. `vendor/` ya está instalado
  (ignorado por git). Si faltara: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer install --no-interaction --no-scripts --no-progress -d /home/cesar/ai-worktrees/feria-sesion-fiscalizador`.
- **Sin `.env`**: no leas, crees ni edites ningún `.env*` (tampoco `.env.testing`). Sin Docker, sin `gh`, sin push ni PR.
  No toques `.githooks/`. No uses `--no-verify`, `core.hooksPath` ni variables `*_OMITIR`.
- **Sin MariaDB local.** Los tests marcados «CI» NO se corren en local (fallarían por conexión, no por el código): en
  local solo `php -l` y `--list-tests`. Su rojo/verde lo mide el CI de GitHub tras el push del coordinador.
- `/tmp`: antes de la Tarea 1 corre `df -i /tmp`; si `IUse%` es 100 %, prefija cada comando de Pest con
  `TMPDIR=/home/cesar/.cache/feria-sesion-fiscalizador-tmp` (créalo con `mkdir -p`) y anótalo en `reporte.md`. No borres
  nada en `/tmp`.
- Todo comando de Pest lleva `--colors=never`.
- `verificacion.txt` es de solo anexar. Reporte: `/home/cesar/ai-worktrees/feria-sesion-fiscalizador/.superpowers/minimax/feria-sesion-fiscalizador/reporte.md`.
  Bloqueo: `/home/cesar/ai-worktrees/feria-sesion-fiscalizador/.superpowers/minimax/feria-sesion-fiscalizador/bloqueo.md`:
  escríbelo y PARA ante cualquier cifra distinta de la esperada, un hook que bloquea, un escáner con salida ≠ 0 o un
  ancla de reemplazo que no aparece exactamente una vez.
- Pint puede reordenar imports (`ordered_imports`); si reformatea un archivo, vuelve a correr el verde de la tarea
  antes del commit. Medido por el arquitecto con el código de este plan: Pint solo reordena los imports de
  `FiscalizadorResource.php`.
- Alcance cerrado (24 archivos, únicos que se tocan): los que listan los commits de las Tareas 1 a 5.
- Commits: uno por tarea con los comandos literales de cada tarea, mensaje en español, sin atribución a ninguna IA. El
  pre-commit corre gitleaks, Pint y PHPStan: si bloquea → `bloqueo.md` y PARA.

## Tarea 1: decisión pura de vigencia (`VigenciaDeSesion`)

Archivos: `tests/Unit/VigenciaDeSesionTest.php` (nuevo), `app/Support/MotivoDeCierreDeSesion.php` (nuevo),
`app/Support/VigenciaDeSesion.php` (nuevo).

### 1.1 Test (créalo con EXACTAMENTE este contenido)

`tests/Unit/VigenciaDeSesionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\MotivoDeCierreDeSesion;
use App\Support\VigenciaDeSesion;
use Carbon\CarbonImmutable;

/*
 * Cuándo vence una sesión, decidido en el servidor y sin base de datos.
 *
 * Fiscalizador de terreno (jornada completa): no hay corte por inactividad; la
 * sesión vale hasta el fin del día de Santiago en que ingresó (a las 00:00:00
 * del día siguiente ya no). Cualquier otra cuenta: 120 minutos sin actividad.
 * En los dos casos, un cierre remoto posterior al ingreso la mata.
 *
 * Las horas se escriben en hora de Santiago, que es como las piensa el
 * municipio; las del cambio de horario, en UTC para que no haya ambigüedad.
 * El cierre remoto viaja como segundos de época (users.sesiones_cerradas_en es
 * un entero): no depende de ninguna zona horaria.
 */

function vigenciaEnSantiago(string $fechaHora): CarbonImmutable
{
    return CarbonImmutable::parse($fechaHora, VigenciaDeSesion::ZONA);
}

function vigenciaMotivo(
    CarbonImmutable $ingreso,
    ?CarbonImmutable $actividad,
    bool $jornadaCompleta,
    CarbonImmutable $ahora,
    ?CarbonImmutable $cerradasEn = null,
): ?MotivoDeCierreDeSesion {
    return VigenciaDeSesion::motivoDeCierre(
        $ingreso->getTimestampMs(),
        $actividad?->getTimestampMs(),
        $jornadaCompleta,
        $cerradasEn?->getTimestamp(),
        $ahora,
        120,
    );
}

it('el fiscalizador sigue dentro tras 3 horas sin actividad', function () {
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 08:00:00'),
        vigenciaEnSantiago('2026-12-07 08:05:00'),
        true,
        vigenciaEnSantiago('2026-12-07 11:05:00'),
    ))->toBeNull();
});

it('el fiscalizador sigue dentro a las 23:59:59 y queda fuera a las 00:00:00', function () {
    $ingreso = vigenciaEnSantiago('2026-12-07 08:00:00');
    $actividad = vigenciaEnSantiago('2026-12-07 23:59:00');

    expect(vigenciaMotivo($ingreso, $actividad, true, vigenciaEnSantiago('2026-12-07 23:59:59')))->toBeNull()
        ->and(vigenciaMotivo($ingreso, $actividad, true, vigenciaEnSantiago('2026-12-08 00:00:00')))
        ->toBe(MotivoDeCierreDeSesion::FinDeJornada);
});

it('si ingresó a las 23:50 sale a las 00:00, diez minutos después', function () {
    $ingreso = vigenciaEnSantiago('2026-12-07 23:50:00');

    expect(VigenciaDeSesion::finDeJornada($ingreso->getTimestampMs())->getTimestamp() - $ingreso->getTimestamp())->toBe(600)
        ->and(vigenciaMotivo($ingreso, null, true, vigenciaEnSantiago('2026-12-07 23:59:59')))->toBeNull()
        ->and(vigenciaMotivo($ingreso, null, true, vigenciaEnSantiago('2026-12-08 00:00:00')))
        ->toBe(MotivoDeCierreDeSesion::FinDeJornada);
});

it('la actividad no estira la jornada del fiscalizador más allá de la medianoche', function () {
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 08:00:00'),
        vigenciaEnSantiago('2026-12-08 00:30:00'),
        true,
        vigenciaEnSantiago('2026-12-08 00:30:01'),
    ))->toBe(MotivoDeCierreDeSesion::FinDeJornada);
});

it('otra cuenta sigue dentro a los 119 minutos sin actividad y queda fuera a los 120', function () {
    $ingreso = vigenciaEnSantiago('2026-12-07 08:00:00');
    $actividad = vigenciaEnSantiago('2026-12-07 09:30:00');

    expect(vigenciaMotivo($ingreso, $actividad, false, vigenciaEnSantiago('2026-12-07 11:29:00')))->toBeNull()
        ->and(vigenciaMotivo($ingreso, $actividad, false, vigenciaEnSantiago('2026-12-07 11:30:00')))
        ->toBe(MotivoDeCierreDeSesion::Inactividad);
});

it('otra cuenta queda fuera a las 2 horas aunque sea de día', function () {
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 08:00:00'),
        null,
        false,
        vigenciaEnSantiago('2026-12-07 10:00:00'),
    ))->toBe(MotivoDeCierreDeSesion::Inactividad);
});

it('otra cuenta activa no tiene corte a medianoche', function () {
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 23:00:00'),
        vigenciaEnSantiago('2026-12-07 23:59:00'),
        false,
        vigenciaEnSantiago('2026-12-08 00:30:00'),
    ))->toBeNull();
});

it('un fiscalizador que perdió el rol vuelve a la regla de 120 minutos', function () {
    // Mismos instantes que el primer caso: con jornada completa seguía dentro.
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 08:00:00'),
        vigenciaEnSantiago('2026-12-07 08:05:00'),
        false,
        vigenciaEnSantiago('2026-12-07 11:05:00'),
    ))->toBe(MotivoDeCierreDeSesion::Inactividad);
});

it('una actividad anotada antes del ingreso no cuenta: manda el ingreso', function () {
    expect(vigenciaMotivo(
        vigenciaEnSantiago('2026-12-07 10:00:00'),
        vigenciaEnSantiago('2026-12-07 07:00:00'),
        false,
        vigenciaEnSantiago('2026-12-07 11:00:00'),
    ))->toBeNull();
});

it('una sesión sin instante de ingreso se cierra', function (mixed $ingreso) {
    expect(VigenciaDeSesion::motivoDeCierre(
        $ingreso,
        null,
        true,
        null,
        vigenciaEnSantiago('2026-12-07 10:00:00'),
        120,
    ))->toBe(MotivoDeCierreDeSesion::SinInicio);
})->with([
    'ausente' => [null],
    'texto' => ['1765112400000'],
    'cero' => [0],
    'negativo' => [-1],
]);

it('el cierre remoto mata la sesión iniciada antes y respeta la iniciada después', function (bool $jornadaCompleta) {
    $cerradasEn = vigenciaEnSantiago('2026-12-07 10:00:00');
    $ahora = vigenciaEnSantiago('2026-12-07 10:10:00');

    expect(vigenciaMotivo(vigenciaEnSantiago('2026-12-07 08:00:00'), $ahora, $jornadaCompleta, $ahora, $cerradasEn))
        ->toBe(MotivoDeCierreDeSesion::CierreRemoto)
        ->and(vigenciaMotivo(vigenciaEnSantiago('2026-12-07 10:05:00'), $ahora, $jornadaCompleta, $ahora, $cerradasEn))
        ->toBeNull();
})->with(['fiscalizador' => [true], 'otra cuenta' => [false]]);

it('una sesión iniciada en el mismo segundo del cierre remoto también cae', function () {
    $cerradasEn = vigenciaEnSantiago('2026-12-07 10:00:00');
    $ingreso = $cerradasEn->addMilliseconds(700);

    expect(vigenciaMotivo($ingreso, null, true, $cerradasEn->addSeconds(5), $cerradasEn))
        ->toBe(MotivoDeCierreDeSesion::CierreRemoto);
});

it('un cierre remoto en la hora repetida de abril corta a la sesión abierta en la primera pasada de esa hora', function () {
    // Sábado 2026-04-04: a las 24:00 (UTC-3) los relojes vuelven a las 23:00
    // (UTC-4). El ladrón ingresa a las 23:30 de la primera pasada (02:30 UTC);
    // el cierre se hace a las 23:10 de la segunda pasada (03:10 UTC). En hora
    // de pared el cierre parece ANTERIOR al ingreso; en segundos de época no.
    $ingreso = CarbonImmutable::parse('2026-04-05 02:30:00', 'UTC');
    $cerradasEn = CarbonImmutable::parse('2026-04-05 03:10:00', 'UTC');

    expect(vigenciaMotivo($ingreso, null, true, CarbonImmutable::parse('2026-04-05 03:11:00', 'UTC'), $cerradasEn))
        ->toBe(MotivoDeCierreDeSesion::CierreRemoto);
});

it('cambio de horario de abril: el día de ingreso termina a las 00:00 del domingo (UTC-4)', function () {
    // Sábado 2026-04-04 22:00 en Santiago (UTC-3). A las 24:00 de ese sábado
    // los relojes vuelven a las 23:00 (UTC-4): la hora 23 se repite.
    $ingreso = CarbonImmutable::parse('2026-04-05 01:00:00', 'UTC');

    expect(VigenciaDeSesion::finDeJornada($ingreso->getTimestampMs())->getTimestamp())
        ->toBe(CarbonImmutable::parse('2026-04-05 04:00:00', 'UTC')->getTimestamp())
        ->and(vigenciaMotivo($ingreso, null, true, CarbonImmutable::parse('2026-04-05 03:59:59', 'UTC')))->toBeNull()
        ->and(vigenciaMotivo($ingreso, null, true, CarbonImmutable::parse('2026-04-05 04:00:00', 'UTC')))
        ->toBe(MotivoDeCierreDeSesion::FinDeJornada);
});

it('el día de 25 horas (sábado del cambio de horario de abril) cabe entero en la vida del almacén', function () {
    // Sábado 2026-04-04 00:00:00 en Santiago (UTC-3) = 03:00 UTC. A las 24:00
    // los relojes vuelven a las 23:00 (UTC-4): ese día dura 25 horas y termina
    // a las 00:00 del domingo (04:00 UTC del 5). Peor caso: ingreso a las
    // 00:00:00 y la siguiente petición a las 23:59:59 de la segunda pasada; el
    // almacén y la cookie (session.lifetime) tienen que seguir vivos hasta ahí.
    $ingreso = CarbonImmutable::parse('2026-04-04 03:00:00', 'UTC');
    $ultimoSegundo = CarbonImmutable::parse('2026-04-05 03:59:59', 'UTC');

    expect(VigenciaDeSesion::finDeJornada($ingreso->getTimestampMs())->getTimestamp() - $ingreso->getTimestamp())
        ->toBe(25 * 3600)
        ->and(vigenciaMotivo($ingreso, null, true, $ultimoSegundo))->toBeNull()
        ->and($ultimoSegundo->getTimestamp() - $ingreso->getTimestamp())
        ->toBeLessThan(VigenciaDeSesion::MINUTOS_DE_UN_DIA * 60);
});

it('cambio de horario de septiembre: el día de ingreso termina cuando empieza el domingo (01:00 UTC-3)', function () {
    // Sábado 2026-09-05 22:00 en Santiago (UTC-4). A las 24:00 de ese sábado
    // los relojes saltan a las 01:00 (UTC-3): las 00:00 del domingo no existen.
    $ingreso = CarbonImmutable::parse('2026-09-06 02:00:00', 'UTC');

    expect(VigenciaDeSesion::finDeJornada($ingreso->getTimestampMs())->getTimestamp())
        ->toBe(CarbonImmutable::parse('2026-09-06 04:00:00', 'UTC')->getTimestamp())
        ->and(vigenciaMotivo($ingreso, null, true, CarbonImmutable::parse('2026-09-06 03:59:59', 'UTC')))->toBeNull()
        ->and(vigenciaMotivo($ingreso, null, true, CarbonImmutable::parse('2026-09-06 04:00:00', 'UTC')))
        ->toBe(MotivoDeCierreDeSesion::FinDeJornada);
});
```

### 1.2 Rojo (antes de crear las clases)

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 1 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/VigenciaDeSesionTest.php --colors=never'
```

Esperado (medido por el arquitecto sobre `d2f175f`): **`Tests:    20 failed (0 assertions)`**, todos con
`Class "App\Support\VigenciaDeSesion" not found`. Otra cifra → `bloqueo.md` y PARA.

### 1.3 Implementación (créala con EXACTAMENTE este contenido)

`app/Support/MotivoDeCierreDeSesion.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * Por qué el servidor da por vencida una sesión autenticada.
 */
enum MotivoDeCierreDeSesion
{
    /** La sesión no trae el instante de ingreso (nació antes de este control). */
    case SinInicio;

    /** Se cerraron a distancia las sesiones de la cuenta después de este ingreso. */
    case CierreRemoto;

    /** Fiscalizador: terminó el día de Santiago en que ingresó. */
    case FinDeJornada;

    /** Cualquier otra cuenta: pasó el tope de minutos sin actividad. */
    case Inactividad;
}
```

`app/Support/VigenciaDeSesion.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support;

use Carbon\CarbonImmutable;
use Carbon\CarbonInterface;

/**
 * Cuándo vence una sesión autenticada. Lo decide el servidor en cada petición
 * (App\Http\Middleware\VencerSesion); el cliente no opina.
 *
 *  - Jornada completa (fiscalizador de terreno sin acceso al panel): no hay
 *    corte por inactividad; la sesión vale hasta que empieza el día siguiente,
 *    en hora de Santiago, al día en que ingresó. Se calcula como «inicio del
 *    día siguiente», un instante que no es ambiguo con el cambio de horario
 *    (en abril la hora 23 del sábado se repite; en septiembre las 00:00 del
 *    domingo no existen).
 *  - Cualquier otra cuenta: vence tras `$minutosDeInactividad` sin peticiones.
 *  - En los dos casos, un cierre remoto (`users.sesiones_cerradas_en`, segundos
 *    de época) en el mismo segundo del ingreso o después la mata. Va como
 *    entero y no como fecha para que ninguna zona horaria (ni la hora repetida
 *    de abril) lo mueva.
 *
 * Sin base de datos, sin sesión y sin reloj propio: recibe todo como dato
 * para poder probarlo en `tests/Unit`.
 */
final class VigenciaDeSesion
{
    /** Instante (ms) de la última petición autenticada de esta sesión. */
    public const CLAVE_ACTIVIDAD = 'auth.actividad_en';

    /** La jornada se cuenta en la hora de Chile continental. */
    public const ZONA = 'America/Santiago';

    /**
     * Minutos de vida que necesita el almacén de sesiones (y la cookie) para
     * que una sesión iniciada a las 00:00:00 llegue con vida a las 23:59:59
     * también el día más largo del año: el sábado del cambio de horario de
     * abril dura 25 horas en Santiago (la hora 23 se repite).
     */
    public const MINUTOS_DE_UN_DIA = 1500;

    /**
     * @param  mixed  $ingresoEnMs  {@see RescateDelSegundoFactor::CLAVE_INGRESO} tal como viene de la sesión
     * @param  mixed  $actividadEnMs  {@see self::CLAVE_ACTIVIDAD} tal como viene de la sesión
     * @param  int|null  $cerradasEnSegundos  `users.sesiones_cerradas_en` (segundos de época)
     * @return MotivoDeCierreDeSesion|null null = la sesión sigue vigente
     */
    public static function motivoDeCierre(
        mixed $ingresoEnMs,
        mixed $actividadEnMs,
        bool $jornadaCompleta,
        ?int $cerradasEnSegundos,
        CarbonInterface $ahora,
        int $minutosDeInactividad,
    ): ?MotivoDeCierreDeSesion {
        if (! is_int($ingresoEnMs) || $ingresoEnMs <= 0) {
            return MotivoDeCierreDeSesion::SinInicio;
        }

        if ($cerradasEnSegundos !== null && intdiv($ingresoEnMs, 1000) <= $cerradasEnSegundos) {
            return MotivoDeCierreDeSesion::CierreRemoto;
        }

        $ahoraMs = $ahora->getTimestampMs();

        if ($jornadaCompleta) {
            return $ahoraMs >= self::finDeJornada($ingresoEnMs)->getTimestampMs()
                ? MotivoDeCierreDeSesion::FinDeJornada
                : null;
        }

        $ultima = is_int($actividadEnMs) ? max($actividadEnMs, $ingresoEnMs) : $ingresoEnMs;

        return $ahoraMs - $ultima >= $minutosDeInactividad * 60_000
            ? MotivoDeCierreDeSesion::Inactividad
            : null;
    }

    /** Primer instante del día siguiente (en Santiago) al del ingreso. */
    public static function finDeJornada(int $ingresoEnMs): CarbonImmutable
    {
        return CarbonImmutable::createFromTimestampMs($ingresoEnMs, self::ZONA)->addDay()->startOfDay();
    }
}
```

### 1.4 Verde

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/VigenciaDeSesionTest.php --colors=never'
```

Esperado (medido con esta misma implementación): **`Tests:    20 passed (32 assertions)`**, exit 0. (Medido además
con `MINUTOS_DE_UN_DIA = 1440`: `1 failed, 19 passed`, «Failed asserting that 89999 is less than 86400.»: el caso del
día de 25 horas fija el valor 1500. No lo repitas.)

### 1.5 PHPStan, Pint y commit

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/phpstan analyse --no-progress --memory-limit=2G app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php'
bash $S/verificar.sh feria-sesion-fiscalizador 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --format agent app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php tests/Unit/VigenciaDeSesionTest.php'
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador add -- app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php tests/Unit/VigenciaDeSesionTest.php
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador commit --only -m "Sesión: decisión pura de vigencia (jornada del fiscalizador, inactividad, cierre remoto)" -- app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php tests/Unit/VigenciaDeSesionTest.php
```

Esperado: PHPStan `[OK] No errors`; Pint `{"tool":"pint","result":"passed"}`; commit con 3 archivos.

## Tarea 2: `SESSION_LIFETIME` pasa a ser el tope de inactividad; el almacén vive un día

Archivos: `tests/Unit/ConfigEnvVaciaTest.php`, `config/session.php`.

### 2.0 Barrido previo (compuerta, antes de editar)

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 2 'test "$(grep -rnE "session\.lifetime|SESSION_LIFETIME|getSessionConfig|\[.lifetime.\]" app config routes resources docker bootstrap --include=*.php --include=*.yml --include=*.yaml --include=*.ts --include=*.tsx --include=*.sh | cut -d: -f1,2 | tr "\n" " ")" = "config/services.php:11 config/session.php:8 config/session.php:59 " && ls docker-compose.yml docker-compose.prod.yml Dockerfile docker-entrypoint.sh docker/docker-entrypoint.prod.sh >/dev/null && test "$(cat docker-compose.yml docker-compose.prod.yml Dockerfile docker-entrypoint.sh docker/docker-entrypoint.prod.sh | grep -cE "SESSION_LIFETIME|lifetime")" = 0 && echo BARRIDO_OK'
```

Esperado (medido sobre `d2f175f`): `BARRIDO_OK`, exit 0. Las tres líneas están analizadas en el Diagnóstico 15 (dos
comentarios y la definición que se cambia). La compuerta falla también si falta alguno de los cinco archivos de
despliegue (`ls`) o si `cat`/`grep` fallan (la cuenta no sería `0`). Si sale otra lista, alguien empezó a leer el tiempo de vida entre la base
y tu rama: `bloqueo.md` con la salida y PARA. Corre este paso ANTES de 2.1: después de 2.3 la salida cambia a propósito.

### 2.1 Test: dos reemplazos en `tests/Unit/ConfigEnvVaciaTest.php`

Reemplazo A (aparece una vez):

```php
            expect($conSesion([
                'SESSION_LIFETIME' => $valor,
            ])['lifetime'])
                ->toBe(120, 'SESSION_LIFETIME='.var_export($valor, true));
```

por:

```php
            $sesion = $conSesion(['SESSION_LIFETIME' => $valor]);

            // SESSION_LIFETIME es ahora el tope de INACTIVIDAD (lo aplica
            // VencerSesion); el almacén vive el día más largo (25 h) para la jornada
            // del fiscalizador (VigenciaDeSesion).
            expect($sesion['inactividad'])
                ->toBe(120, 'SESSION_LIFETIME='.var_export($valor, true))
                ->and($sesion['lifetime'])
                ->toBe(1500, 'SESSION_LIFETIME='.var_export($valor, true));
```

Reemplazo B (aparece una vez):

```php
        expect($conSesion([
            'SESSION_LIFETIME' => '15',
        ])['lifetime'])->toBe(15);
```

por:

```php
        $sesion = $conSesion(['SESSION_LIFETIME' => '15']);

        expect($sesion['inactividad'])->toBe(15)
            ->and($sesion['lifetime'])->toBe(1500);

        // Un tope de inactividad mayor que un día estira también el almacén:
        // si no, la sesión vencería antes de lo que dice la configuración.
        $largo = $conSesion(['SESSION_LIFETIME' => '2000']);

        expect($largo['inactividad'])->toBe(2000)
            ->and($largo['lifetime'])->toBe(2000);
```

### 2.2 Rojo

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 2 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php --colors=never'
```

Esperado (medido): **`Tests:    2 failed, 23 passed (102 assertions)`**.

### 2.3 Implementación: tres reemplazos en `config/session.php`

Reemplazo A (una vez): `use App\Support\VariableDeEntorno;` → esa línea seguida de `use App\Support\VigenciaDeSesion;`.

Reemplazo B (una vez):

```php
    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};
```

por:

```php
    return is_int($entero) && $entero >= 1 ? $entero : $porOmision;
};

/*
 * SESSION_LIFETIME sigue siendo, para quien opera el sistema, «minutos sin
 * actividad»: ahora lo aplica App\Http\Middleware\VencerSesion en cada
 * petición. El almacén de sesiones y la cookie viven el día más largo del
 * año (VigenciaDeSesion::MINUTOS_DE_UN_DIA, 25 h: el sábado del cambio de
 * horario de abril), lo que necesita la jornada del fiscalizador de terreno:
 * un ingreso a las 00:00:00 tiene que seguir vivo a las 23:59:59 aunque no
 * haya tocado el teléfono en todo el día.
 */
$inactividad = $enteroPositivo(env('SESSION_LIFETIME', 120), 120);
```

Reemplazo C (una vez):

```php
    'lifetime' => $enteroPositivo(env('SESSION_LIFETIME', 120), 120),
```

por:

```php
    'lifetime' => max(VigenciaDeSesion::MINUTOS_DE_UN_DIA, $inactividad),

    'inactividad' => $inactividad,
```

No cambies nada más (`expire_on_close`, `secure`, `http_only`, `same_site` quedan como están).

### 2.4 Verde

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 2 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VigenciaDeSesionTest.php --colors=never'
```

Esperado (medido): **`Tests:    45 passed (162 assertions)`** (25 + 20), exit 0.

### 2.5 Pint y commit

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 2 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --format agent config/session.php tests/Unit/ConfigEnvVaciaTest.php'
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador commit --only -m "Sesión: el almacén vive un día y SESSION_LIFETIME pasa a ser el tope de inactividad" -- config/session.php tests/Unit/ConfigEnvVaciaTest.php
```

Esperado: Pint `passed`; commit con 2 archivos.

## Tarea 3: middleware `VencerSesion` en «web» y en el panel, y columna de cierre remoto

Archivos: `tests/Feature/VencerSesionRegistradaTest.php` (nuevo, local), `tests/Feature/VencerSesionInactividadTest.php`
(nuevo, local), `tests/Feature/SesionDeJornadaDelFiscalizadorTest.php` (nuevo, CI), migración nueva,
`app/Models/User.php`, `app/Http/Middleware/VencerSesion.php` (nuevo), `bootstrap/app.php`,
`app/Providers/Filament/FeriaPanelProvider.php`.

### 3.0 Compuerta: la suite existente que hace ingresos reales, mueve el reloj o usa /salir

Antes de crear los tests nuevos (que también coinciden con el patrón):

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 3 'test "$(grep -rlE "Auth::login\(|loginUsingId|attempt\(|post\(.\/login.|call\(.authenticate.\)|sso/callback|->travel|travelTo|setTestNow|/salir|login_web_" tests/Feature | LC_ALL=C sort | tr "\n" " ")" = "tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/LimiteLoginTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/LoginLegadoLimitaPorCuentaTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/MfaEndurecidoTest.php tests/Feature/RecordarElCorreoNoLaSesionTest.php tests/Feature/RestaurarBackupSinClaveEnArgvTest.php tests/Feature/SsoCallbackTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php " && echo SUITE_REVISADA'
```

Esperado (medido sobre `d2f175f`): `SUITE_REVISADA`, exit 0. Si la lista cambió, un test nuevo entró en la zona que
toca `VencerSesion`: `bloqueo.md` con la lista y PARA. Análisis de cada archivo (leído, sin BD; ninguno necesita ajuste):

| Archivo | Qué hace | Con `VencerSesion` |
|---|---|---|
| `IntentosDeAccesoAlPanelTest.php` | `Livewire::test(Ingresar::class)->call('authenticate')` (`:49-51`, `:151-156`): ingreso real, sin peticiones HTTP después ni reloj movido | Igual: `Livewire::test` no pasa por la pila HTTP; el ingreso sella `auth.ingreso_en`. Sin cambios. |
| `LimiteLoginTest.php` | `POST /login` (`:15`, `:26`, `:33`) con la cuenta sembrada `feria`; mira la respuesta del mismo POST | Igual: en el POST la sesión aún no tiene la llave cuando corre `VencerSesion` (invitado); no hay petición posterior ni reloj movido. |
| `LlaveDeCuentaDelLimitadorTest.php` | `Livewire::test(Ingresar)->call('authenticate')` (`:115-122`) y `assertGuest` | Igual (sin HTTP, sin reloj). |
| `LoginLegadoLimitaPorCuentaTest.php` | `POST /login` (`:33`) e `Ingresar` por Livewire (`:68-70`, `:123-128`); `assertGuest` | Igual: los ingresos fallidos no dejan llave; el correcto (`:89`) no hace más peticiones. |
| `MfaCodigoDeRescateTest.php` | `Auth::login()` en el test (`:74`, `:306`) y `POST /verificar-mfa`; `travel(11)->minutes()` ANTES del ingreso (`:202-204`); `travel(1)->seconds()` (`:281`, `:307`); `Carbon::setTestNow` en 2026-10-09 con ingreso y peticiones en el mismo instante congelado (`:332-376`); ingreso por «recordarme» a nivel de guard (`:87-98`, sin petición HTTP después) | Igual: el ingreso sella `auth.ingreso_en` y ninguna petición llega 120 min después del ingreso (como mucho segundos). La cuenta no es fiscalizador. Los casos que esperan `assertGuest` (`:356`, `:271`) siguen fuera por la huella de la contraseña, antes y después. |
| `MfaEndurecidoTest.php` | `actingAs` + `travel(61)->seconds()` y `travel(1)->days()` (`:95-107`) | Igual: `actingAs` no escribe la llave del guard en la sesión; `VencerSesion` no la vence (contrato fijado en `SesionDeJornadaDelFiscalizadorTest`). |
| `RecordarElCorreoNoLaSesionTest.php` | `Livewire::test(Ingresar)->call('authenticate')` (`:40-42`) y luego, en otros casos, `GET` del login del panel como invitado (`:95`, `:103`) | Igual: sin reloj movido; los GET son de invitado sin marca de SSO. |
| `RestaurarBackupSinClaveEnArgvTest.php` | `travelTo(now())` (`:78`) en un comando de consola | No pasa por HTTP. Sin cambios. |
| `SsoCallbackTest.php` | `GET /auth/sso/callback` (`:91`) por una ruta `web` del test; el ingreso ocurre dentro de esa petición | Igual: `VencerSesion` corre antes del controlador, con la sesión de invitado y sin marca; no hay petición posterior. |
| `TopeDeRecuperacionPorCuentaTest.php` | `travelTo` (`:62`…`:520`) en el flujo de «olvidé mi contraseña», como invitado | Igual: invitado, sin llave del guard. |

### 3.1 Tests (créalos con EXACTAMENTE este contenido)

`tests/Feature/VencerSesionRegistradaTest.php` (sin base de datos: corre en local):

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\VencerSesion;
use Filament\Facades\Filament;
use Illuminate\Session\Middleware\StartSession;

/*
 * VencerSesion tiene que correr en las DOS pilas: el grupo «web» (PWA de
 * terreno, Livewire, onboarding) y la del panel Filament, que no pasa por
 * «web». Sin base de datos: mira la configuración ya cargada.
 */

it('VencerSesion corre en el grupo web', function () {
    expect(app('router')->getMiddlewareGroups()['web'] ?? [])->toContain(VencerSesion::class);
});

it('VencerSesion corre en el panel, después de abrir la sesión', function () {
    $pila = Filament::getPanel('feria')->getMiddleware();

    expect($pila)->toContain(VencerSesion::class)
        ->and(array_search(VencerSesion::class, $pila, true))
        ->toBeGreaterThan(array_search(StartSession::class, $pila, true));
});

it('el almacén de sesiones cubre un día y la inactividad sigue en 120 minutos', function () {
    expect(config('session.lifetime'))->toBe(1500)
        ->and(config('session.inactividad'))->toBe(120);
});
```

`tests/Feature/VencerSesionInactividadTest.php` (sin base de datos: corre en local; 6 casos):

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\VencerSesion;
use App\Models\User;
use App\Support\RescateDelSegundoFactor;
use App\Support\VigenciaDeSesion;
use Carbon\CarbonImmutable;
use Filament\Facades\Filament;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Http\Request;
use Illuminate\Routing\Route;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

/*
 * El corte por inactividad con el tiempo de vida nuevo.
 *
 * `session.lifetime` sube a 1500 minutos para que la jornada del fiscalizador
 * quepa entera: el almacén ya NO corta a nadie a las 2 horas. El corte de 120
 * minutos de las demás cuentas (feria, administrador, fiscalizador con panel,
 * cuenta sin rol) y del panel lo pone ahora VencerSesion: la decisión depende
 * solo de User::tieneSesionDeJornadaCompleta(), que acá se fija en memoria.
 * Los recorridos por HTTP con cuentas y roles reales están en
 * SesionDeJornadaDelFiscalizadorTest (CI, con base de datos).
 *
 * Sin base de datos: se llama al middleware directo, con una cuenta en
 * memoria y el almacén de sesiones de la aplicación.
 */

afterEach(function () {
    Carbon::setTestNow();
});

/** Cuenta en memoria, sin BD; `$jornada` = fiscalizador de terreno. */
function inactCuenta(bool $jornada): User
{
    $cuenta = $jornada
        ? new class extends User
        {
            public function tieneSesionDeJornadaCompleta(): bool
            {
                return true;
            }
        }
    : new class extends User
    {
        public function tieneSesionDeJornadaCompleta(): bool
        {
            return false;
        }
    };

    $cuenta->forceFill(['id' => 4242, 'remember_token' => null]);

    return $cuenta;
}

/** Sesión que ingresó a las 08:00 (Santiago) y no hizo nada más; reloj en `$ahora`. */
function inactSesion(bool $jornada, string $ahora): void
{
    Carbon::setTestNow(CarbonImmutable::parse($ahora, VigenciaDeSesion::ZONA)->utc());

    $guard = Auth::guard('web');
    $guard->setUser(inactCuenta($jornada));

    $ingreso = CarbonImmutable::parse('2026-12-07 08:00:00', VigenciaDeSesion::ZONA)->getTimestampMs();
    $sesion = app('session.store');
    $sesion->put($guard->getName(), 4242);
    $sesion->put(RescateDelSegundoFactor::CLAVE_INGRESO, $ingreso);
    $sesion->put(VigenciaDeSesion::CLAVE_ACTIVIDAD, $ingreso);
}

function inactPeticion(string $uri, ?string $nombreDeRuta = null): Request
{
    $peticion = Request::create($uri);
    $peticion->setLaravelSession(app('session.store'));

    if ($nombreDeRuta !== null) {
        $ruta = (new Route(['GET'], ltrim($uri, '/'), fn () => null))->name($nombreDeRuta);
        $peticion->setRouteResolver(fn () => $ruta);
    }

    return $peticion;
}

function inactPasar(Request $peticion): Response
{
    return app(VencerSesion::class)->handle($peticion, fn () => response('siguió'));
}

/** El corte: la excepción, con la cuenta fuera y la sesión sin la llave del guard. */
function inactCorte(Request $peticion): AuthenticationException
{
    try {
        inactPasar($peticion);
    } catch (AuthenticationException $corte) {
        expect(Auth::guard('web')->check())->toBeFalse()
            ->and(app('session.store')->has(Auth::guard('web')->getName()))->toBeFalse();

        return $corte;
    }

    throw new RuntimeException('VencerSesion no cortó la sesión');
}

it('el almacén vive 1500 minutos, pero el tope de inactividad sigue en 120', function () {
    expect(config('session.lifetime'))->toBe(1500)
        ->and(config('session.inactividad'))->toBe(120);
});

it('una cuenta que no es fiscalizador de terreno sigue en la PWA a los 119 minutos y la petición cuenta como actividad', function () {
    inactSesion(false, '2026-12-07 09:59:00');

    expect(inactPasar(inactPeticion('/fiscalizar'))->getContent())->toBe('siguió')
        ->and(app('session.store')->get(VigenciaDeSesion::CLAVE_ACTIVIDAD))
        ->toBe(CarbonImmutable::parse('2026-12-07 09:59:00', VigenciaDeSesion::ZONA)->getTimestampMs());
});

it('una cuenta que no es fiscalizador de terreno queda fuera de la PWA a los 120 minutos y va a /ingresar', function () {
    inactSesion(false, '2026-12-07 10:00:00');

    $corte = inactCorte(inactPeticion('/fiscalizar'));

    // Sin destino propio: redirectGuestsTo (bootstrap/app.php:131).
    expect($corte->redirectTo(inactPeticion('/fiscalizar')))->toBe('/ingresar');
});

it('en el panel sigue a los 119 minutos', function () {
    Filament::setCurrentPanel('feria');
    inactSesion(false, '2026-12-07 09:59:00');

    expect(inactPasar(inactPeticion('/feria', 'filament.feria.pages.dashboard'))->getContent())->toBe('siguió');
});

it('en el panel queda fuera a los 120 minutos y va al login del panel', function () {
    Filament::setCurrentPanel('feria');
    inactSesion(false, '2026-12-07 10:00:00');

    $peticion = inactPeticion('/feria', 'filament.feria.pages.dashboard');
    $corte = inactCorte($peticion);

    expect($corte->redirectTo($peticion))->toBe(Filament::getLoginUrl())
        ->toEndWith('/feria/login');
});

it('el fiscalizador de terreno, con el mismo reloj, sigue dentro tras 3 horas y queda fuera a las 00:00', function () {
    inactSesion(true, '2026-12-07 11:00:00');
    expect(inactPasar(inactPeticion('/fiscalizar'))->getContent())->toBe('siguió');

    inactSesion(true, '2026-12-08 00:00:00');
    inactCorte(inactPeticion('/fiscalizar'));
});
```

`tests/Feature/SesionDeJornadaDelFiscalizadorTest.php` (con base de datos: CI; 21 casos):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Models\User;
use App\Support\Permisos;
use App\Support\RescateDelSegundoFactor;
use App\Support\Roles;
use App\Support\VigenciaDeSesion;
use Carbon\CarbonImmutable;
use Illuminate\Auth\SessionGuard;
use Illuminate\Foundation\Testing\DatabaseTransactions;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Str;
use Illuminate\Testing\TestResponse;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/*
 * La sesión del fiscalizador de terreno dura la jornada; la de los demás, 120
 * minutos sin actividad. Lo impone el servidor (App\Http\Middleware\VencerSesion)
 * en cada petición, en la PWA (/fiscalizar), en el panel (/feria) y en las
 * peticiones Livewire del panel (que pasan por «web», no por la pila del panel).
 *
 * Casi todos los casos arman la sesión como las deja un ingreso real (la llave del guard, la
 * huella de la contraseña y el instante de ingreso que anota
 * MarcarInstanteDeIngreso) y el guard se olvida antes de cada petición, para
 * que la cuenta la resuelva la SESIÓN y no la memoria del test. `actingAs` no
 * sirve acá: no escribe la llave del guard en la sesión, y una sesión sin esa
 * llave no tiene nada que vencer (ver el último caso). Los casos «con el
 * ingreso real» entran de verdad, por POST /login (PWA) o por el login del
 * panel (Filament), y siguen con la sesión que dejó ese ingreso.
 *
 * Corre sobre la BD sembrada (graneros_test) con DatabaseTransactions: en local
 * sin MariaDB no corre; la verifica el CI de GitHub.
 */
uses(DatabaseTransactions::class);

beforeEach(function () {
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    Permission::findOrCreate(Permisos::USAR_APP_FERIA, 'web');
    Permission::findOrCreate(Permisos::ACCESO_PANEL_FERIA, 'web');
    Role::findOrCreate(Roles::FISCALIZADOR, 'web');
    Role::findOrCreate(Roles::FERIA, 'web');
});

afterEach(function () {
    Carbon::setTestNow();
});

/** @param  list<string>  $permisos */
function jornadaCuenta(string $rol, array $permisos = [Permisos::USAR_APP_FERIA]): User
{
    $cuenta = User::factory()->create(['password' => 'clave-de-prueba-larga-123']);
    $cuenta->assignRole($rol);
    $cuenta->givePermissionTo($permisos);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $cuenta->fresh();
}

function jornadaHora(string $fechaHora): CarbonImmutable
{
    return CarbonImmutable::parse($fechaHora, VigenciaDeSesion::ZONA);
}

/** @return array<string, mixed> */
function jornadaSesion(User $cuenta, CarbonImmutable $ingreso, ?CarbonImmutable $actividad = null): array
{
    $guard = Auth::guard('web');
    assert($guard instanceof SessionGuard);

    return [
        $guard->getName() => $cuenta->getKey(),
        'password_hash_web' => $guard->hashPasswordForCookie($cuenta->getAuthPassword()),
        RescateDelSegundoFactor::CLAVE_INGRESO => $ingreso->getTimestampMs(),
        VigenciaDeSesion::CLAVE_ACTIVIDAD => ($actividad ?? $ingreso)->getTimestampMs(),
    ];
}

function jornadaPedir(string $ruta, User $cuenta, CarbonImmutable $ingreso, ?CarbonImmutable $actividad, CarbonImmutable $ahora, bool $json = false): TestResponse
{
    Carbon::setTestNow($ahora->utc());

    // El guard recuerda la cuenta entre peticiones del mismo test: se olvida
    // para que la resuelva la sesión, como en producción.
    Auth::forgetGuards();

    $prueba = test()->withSession(jornadaSesion($cuenta, $ingreso, $actividad));

    return $json
        ? $prueba->postJson($ruta, ['visitas' => []])
        : $prueba->get($ruta);
}

function jornadaFuera(TestResponse $respuesta): void
{
    $respuesta->assertRedirect();
    expect($respuesta->headers->get('Location'))->toContain('ingresar');
    expect(Auth::guard('web')->check())->toBeFalse();
}

/** Ingreso real por POST /login (el de la PWA), a la hora `$cuando` de Santiago. */
function jornadaIngresarPorPwa(User $cuenta, string $cuando): void
{
    Carbon::setTestNow(jornadaHora($cuando)->utc());

    test()->post('/login', ['email' => $cuenta->email, 'password' => 'clave-de-prueba-larga-123'])
        ->assertRedirect();
    test()->assertAuthenticatedAs($cuenta);
}

/** Ingreso real por el login del panel (Filament, Livewire), a la hora `$cuando` de Santiago. */
function jornadaIngresarPorPanel(User $cuenta, string $cuando): void
{
    Carbon::setTestNow(jornadaHora($cuando)->utc());

    Livewire::test(Ingresar::class)
        ->fillForm(['email' => $cuenta->email, 'password' => 'clave-de-prueba-larga-123'])
        ->call('authenticate')
        ->assertHasNoFormErrors();
    test()->assertAuthenticatedAs($cuenta);
}

/** Petición posterior con la sesión que dejó el ingreso; el guard se olvida para que la cuenta la resuelva la sesión. */
function jornadaVolver(string $ruta, string $cuando): TestResponse
{
    Carbon::setTestNow(jornadaHora($cuando)->utc());
    Auth::forgetGuards();

    return test()->get($ruta);
}

it('el fiscalizador sigue dentro tras 3 horas sin actividad', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    $respuesta = jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 08:00:00'), null, jornadaHora('2026-12-07 11:00:00'));

    $respuesta->assertOk();
    $this->assertAuthenticatedAs($cuenta);
    $respuesta->assertSessionHas(VigenciaDeSesion::CLAVE_ACTIVIDAD, jornadaHora('2026-12-07 11:00:00')->getTimestampMs());
});

it('el fiscalizador queda fuera a las 00:00 aunque haya usado la app a las 23:59', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    jornadaFuera(jornadaPedir(
        '/fiscalizar',
        $cuenta,
        jornadaHora('2026-12-07 08:00:00'),
        jornadaHora('2026-12-07 23:59:00'),
        jornadaHora('2026-12-08 00:00:00'),
    ));
});

it('si ingresó a las 23:50 sigue dentro a las 23:59:59 y queda fuera a las 00:00', function (string $ahora, bool $dentro) {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    $respuesta = jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 23:50:00'), null, jornadaHora($ahora));

    if ($dentro) {
        $respuesta->assertOk();
    } else {
        jornadaFuera($respuesta);
    }
})->with([
    'a las 23:59:59' => ['2026-12-07 23:59:59', true],
    'a las 00:00:00' => ['2026-12-08 00:00:00', false],
]);

it('otra cuenta sigue dentro a los 119 minutos sin actividad y queda fuera a los 120', function (string $ahora, bool $dentro) {
    // Con el tiempo de vida nuevo: el almacén ya no corta a las 2 horas.
    expect(config('session.lifetime'))->toBe(1500);
    $cuenta = jornadaCuenta(Roles::FERIA);

    $respuesta = jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 08:00:00'), null, jornadaHora($ahora));

    if ($dentro) {
        $respuesta->assertOk();
    } else {
        jornadaFuera($respuesta);
    }
})->with([
    '119 minutos' => ['2026-12-07 09:59:00', true],
    '120 minutos' => ['2026-12-07 10:00:00', false],
]);

it('la cola offline con la sesión vencida recibe 401 en JSON, no una redirección', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    jornadaPedir(
        '/fiscalizar/sincronizar',
        $cuenta,
        jornadaHora('2026-12-07 08:00:00'),
        null,
        jornadaHora('2026-12-08 00:00:01'),
        json: true,
    )->assertUnauthorized()->assertExactJson(['message' => 'Unauthenticated.']);
});

it('un fiscalizador que también entra al panel sigue la regla de 120 minutos', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR, [Permisos::USAR_APP_FERIA, Permisos::ACCESO_PANEL_FERIA]);

    jornadaFuera(jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 08:00:00'), null, jornadaHora('2026-12-07 11:00:00')));
});

it('si pierde el rol de fiscalizador a media jornada vuelve a la regla de 120 minutos', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);
    $cuenta->removeRole(Roles::FISCALIZADOR);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    jornadaFuera(jornadaPedir('/fiscalizar', $cuenta->fresh(), jornadaHora('2026-12-07 08:00:00'), null, jornadaHora('2026-12-07 11:00:00')));
});

it('el cierre remoto saca a la sesión iniciada antes y deja entrar a la iniciada después', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);
    // Segundos de época: la columna es un entero, sin zona horaria.
    $cuenta->forceFill(['sesiones_cerradas_en' => jornadaHora('2026-12-07 10:00:00')->getTimestamp()])->save();

    jornadaFuera(jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 08:00:00'), null, jornadaHora('2026-12-07 10:01:00')));

    jornadaPedir('/fiscalizar', $cuenta, jornadaHora('2026-12-07 10:05:00'), null, jornadaHora('2026-12-07 10:06:00'))
        ->assertOk();
});

it('una sesión autenticada sin instante de ingreso (anterior a este control) se cierra', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);
    Carbon::setTestNow(jornadaHora('2026-12-07 10:00:00')->utc());
    Auth::forgetGuards();

    $guard = Auth::guard('web');
    assert($guard instanceof SessionGuard);

    jornadaFuera($this->withSession([$guard->getName() => $cuenta->getKey()])->get('/fiscalizar'));
});

it('en el panel, una cuenta queda fuera a las 2 horas sin actividad y va al login del panel', function (string $ahora, bool $dentro) {
    expect(config('session.lifetime'))->toBe(1500);
    $cuenta = jornadaCuenta(Roles::FERIA, [Permisos::USAR_APP_FERIA, Permisos::ACCESO_PANEL_FERIA]);

    $respuesta = jornadaPedir('/feria', $cuenta, jornadaHora('2026-12-07 08:00:00'), null, jornadaHora($ahora));

    if ($dentro) {
        $respuesta->assertOk();
    } else {
        $respuesta->assertRedirect();
        expect($respuesta->headers->get('Location'))->toEndWith('/feria/login');
        expect(Auth::guard('web')->check())->toBeFalse();
    }
})->with([
    '119 minutos' => ['2026-12-07 09:59:00', true],
    '120 minutos' => ['2026-12-07 10:00:00', false],
]);

it('una petición Livewire del panel con la sesión vencida recibe 401 y queda fuera', function () {
    // /livewire-*/update (ruta `default-livewire.update`) solo pasa por el
    // grupo «web», no por la pila del panel: con el panel en ->spa() es el
    // camino de casi toda la navegación.
    $cuenta = jornadaCuenta(Roles::FERIA, [Permisos::USAR_APP_FERIA, Permisos::ACCESO_PANEL_FERIA]);
    Carbon::setTestNow(jornadaHora('2026-12-07 10:00:00')->utc());
    Auth::forgetGuards();

    $this->withSession(jornadaSesion($cuenta, jornadaHora('2026-12-07 08:00:00')))
        ->withHeader('X-Livewire', 'true')
        ->postJson(route('default-livewire.update'), ['components' => []])
        ->assertUnauthorized();

    expect(Auth::guard('web')->check())->toBeFalse();
});

it('con el ingreso real por POST /login, el fiscalizador sigue dentro todo el día y queda fuera a las 00:00', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    jornadaIngresarPorPwa($cuenta, '2026-12-07 08:00:00');

    jornadaVolver('/fiscalizar', '2026-12-07 11:00:00')->assertOk();
    jornadaVolver('/fiscalizar', '2026-12-07 23:59:59')->assertOk();
    $this->assertAuthenticatedAs($cuenta);

    jornadaFuera(jornadaVolver('/fiscalizar', '2026-12-08 00:00:00'));
});

it('con el ingreso real por POST /login, otra cuenta queda fuera a los 120 minutos de su última petición', function () {
    expect(config('session.lifetime'))->toBe(1500);
    $cuenta = jornadaCuenta(Roles::FERIA);

    jornadaIngresarPorPwa($cuenta, '2026-12-07 08:00:00');

    // 09:59 cuenta como actividad: el corte es a las 11:59, no a las 10:00.
    jornadaVolver('/fiscalizar', '2026-12-07 09:59:00')->assertOk();
    jornadaVolver('/fiscalizar', '2026-12-07 11:58:00')->assertOk();

    jornadaFuera(jornadaVolver('/fiscalizar', '2026-12-07 13:58:00'));
});

it('con el ingreso real por POST /login, el cierre remoto saca a la sesión abierta y deja volver a ingresar', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);

    jornadaIngresarPorPwa($cuenta, '2026-12-07 08:00:00');
    jornadaVolver('/fiscalizar', '2026-12-07 09:00:00')->assertOk();

    // Lo que marca la acción «Cerrar sesiones» del panel (segundos de época).
    $cuenta->forceFill(['sesiones_cerradas_en' => jornadaHora('2026-12-07 10:00:00')->getTimestamp()])->save();

    jornadaFuera(jornadaVolver('/fiscalizar', '2026-12-07 10:01:00'));

    jornadaIngresarPorPwa($cuenta, '2026-12-07 10:05:00');
    jornadaVolver('/fiscalizar', '2026-12-07 10:06:00')->assertOk();
});

it('con el ingreso real por el login del panel, la cuenta queda fuera a los 120 minutos y vuelve al login del panel', function () {
    expect(config('session.lifetime'))->toBe(1500);
    $cuenta = jornadaCuenta(Roles::FERIA, [Permisos::USAR_APP_FERIA, Permisos::ACCESO_PANEL_FERIA]);

    jornadaIngresarPorPanel($cuenta, '2026-12-07 08:00:00');

    jornadaVolver('/feria', '2026-12-07 09:59:00')->assertOk();

    $respuesta = jornadaVolver('/feria', '2026-12-07 11:59:00');

    $respuesta->assertRedirect();
    expect($respuesta->headers->get('Location'))->toEndWith('/feria/login');
    expect(Auth::guard('web')->check())->toBeFalse();
});

it('al ingresar se regenera el id de sesión y la cookie sale Secure, HttpOnly y SameSite=Lax', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);
    $fijado = Str::random(40);

    $respuesta = $this->withCookie((string) config('session.cookie'), $fijado)
        ->post('/login', ['email' => $cuenta->email, 'password' => 'clave-de-prueba-larga-123']);

    $respuesta->assertRedirect();
    $this->assertAuthenticatedAs($cuenta);
    expect(session()->getId())->not->toBe($fijado)
        ->and(session(RescateDelSegundoFactor::CLAVE_INGRESO))->toBeInt();

    $cookie = $respuesta->getCookie((string) config('session.cookie'));

    expect($cookie)->not->toBeNull()
        ->and($cookie->getValue())->toBe(session()->getId())
        ->and($cookie->isSecure())->toBeTrue()
        ->and($cookie->isHttpOnly())->toBeTrue()
        ->and($cookie->getSameSite())->toBe('lax');
});

it('un ingreso fallido conserva el id fijado (control: el caso anterior no pasa por casualidad)', function () {
    $cuenta = jornadaCuenta(Roles::FISCALIZADOR);
    $fijado = Str::random(40);

    $this->withCookie((string) config('session.cookie'), $fijado)
        ->post('/login', ['email' => $cuenta->email, 'password' => 'otra-clave-que-no-es-la-suya']);

    $this->assertGuest();
    expect(session()->getId())->toBe($fijado);
});

it('una cuenta autenticada sin la llave del guard en la sesión (actingAs) no pasa por el vencimiento', function () {
    // Contrato que usa el resto de la suite: `actingAs` pone la cuenta en el
    // guard sin escribir la sesión. En producción todo ingreso escribe la
    // llave: POST /login (Auth::attempt) y el login del panel (Filament
    // attemptWhen) terminan en SessionGuard::login() → updateSession().
    $cuenta = jornadaCuenta(Roles::FERIA);
    Carbon::setTestNow(jornadaHora('2026-12-08 03:00:00')->utc());

    $this->actingAs($cuenta)->get('/fiscalizar')->assertOk();
});
```

### 3.2 Rojo

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 3 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 3 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php -l tests/Feature/SesionDeJornadaDelFiscalizadorTest.php && test "$(PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/SesionDeJornadaDelFiscalizadorTest.php --list-tests --colors=never | grep -c "^ - ")" = 21 && echo LISTA_21'
```

Esperado (medido, con la Tarea 2 ya aplicada): el primero **`Tests:    7 failed, 2 passed (6 assertions)`**: los dos de
pila (`Failed asserting that an array contains 'App\Http\Middleware\VencerSesion'.`) y 5 de
`VencerSesionInactividadTest` (`BindingResolutionException`: la clase no existe); pasan el de configuración de
`VencerSesionRegistradaTest` y el de `session.lifetime` = 1500 (los dos ya los da la Tarea 2). Medido además, con la
Tarea 3 terminada: si el middleware no manda al panel a su login (`redirectTo` null), `VencerSesionInactividadTest` da
`1 failed, 5 passed`; si `VigenciaDeSesion` ignora la jornada completa, `1 failed, 5 passed`. No repitas esas dos
mediciones. El segundo: `No syntax errors detected …` y `LISTA_21`, exit 0. **No corras
`SesionDeJornadaDelFiscalizadorTest` en local** (sin MariaDB falla por conexión). Su rojo en CI sobre la base (con
`VigenciaDeSesion` presente, ver 5.3 A): 17 fallos y 4 pasan; lo mide el coordinador en CI (5.3 A).

### 3.3 Implementación

**A. Migración nueva** `database/migrations/2026_12_06_120000_add_sesiones_cerradas_en_to_users_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Cierre remoto de sesiones (teléfono perdido o robado).
 *
 * Desde el panel se marca el instante del cierre; App\Http\Middleware\VencerSesion
 * echa en la petición siguiente a toda sesión de la cuenta que ingresó en ese
 * segundo o antes. No se borran filas del almacén de sesiones: la marca vale
 * igual con Redis (sin tabla que borrar) y con `database`.
 *
 * Segundos de época (entero), no `timestamp`: Eloquent guarda una fecha con la
 * hora de pared de `app.timezone`, y en la hora repetida del cambio de horario
 * de abril un cierre se releería una hora antes y dejaría viva la sesión del
 * ladrón abierta en esa hora.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table): void {
            $table->unsignedBigInteger('sesiones_cerradas_en')->nullable()->after('remember_token');
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table): void {
            $table->dropColumn('sesiones_cerradas_en');
        });
    }
};
```

**B. `app/Models/User.php`**, tres reemplazos (cada ancla aparece una vez):

1. ` * @property Carbon|null $two_factor_confirmed_at` → esa línea seguida de ` * @property int|null $sesiones_cerradas_en`.
2. En `casts()`:
   ```php
               'two_factor_confirmed_at' => 'datetime',
               'password' => 'hashed',
   ```
   por:
   ```php
               'two_factor_confirmed_at' => 'datetime',
               'sesiones_cerradas_en' => 'integer',
               'password' => 'hashed',
   ```
3. Después del método `puedeFeria()` (ancla: `        return $this->hasRole(Roles::ADMINISTRADOR) || $this->can(Permisos::USAR_APP_FERIA);\n    }`), agrega:
   ```php

    /**
     * ¿Su sesión dura la jornada completa (hasta el fin del día de Santiago en
     * que ingresó, sin corte por inactividad)? Solo el fiscalizador de terreno
     * que NO entra al panel: quien entra al panel sigue con el corte por
     * inactividad también en la PWA. Se evalúa en cada petición
     * (App\Http\Middleware\VencerSesion): si pierde el rol a media
     * jornada, vuelve a la regla común.
     */
    public function tieneSesionDeJornadaCompleta(): bool
    {
        return $this->hasRole(Roles::FISCALIZADOR)
            && ! $this->hasRole(Roles::ADMINISTRADOR)
            && ! $this->can(Permisos::ACCESO_PANEL_FERIA);
    }
   ```

**C. Middleware nuevo** `app/Http/Middleware/VencerSesion.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Models\User;
use App\Support\RescateDelSegundoFactor;
use App\Support\VigenciaDeSesion;
use Closure;
use Filament\Facades\Filament;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

/**
 * Vence la sesión autenticada según {@see VigenciaDeSesion}, en el servidor y
 * en cada petición: el fiscalizador de terreno, al terminar el día de Santiago
 * en que ingresó; cualquier otra cuenta, a los `session.inactividad` minutos
 * sin actividad; todas, si se cerraron a distancia después de su ingreso
 * (`users.sesiones_cerradas_en`, segundos de época).
 *
 * `session.lifetime` (almacén y cookie) es de 25 horas (el día más largo
 * del año): sin este middleware cualquier sesión viviría 25 horas sin
 * actividad.
 *
 * Solo se vence lo que esta sesión autenticó: sin la llave del guard en la
 * sesión no hay ingreso que vencer (así entra `actingAs` en los tests; en
 * producción todo ingreso —POST /login y el login del panel— pasa por
 * `SessionGuard::login()`, que la escribe). Una sesión con la llave pero sin
 * el instante de ingreso nació antes de este control y se cierra.
 *
 * Sin la columna `users.sesiones_cerradas_en` (imagen nueva con la migración
 * aún sin aplicar) el atributo llega null y no hay cierre remoto que mirar:
 * la jornada y la inactividad siguen funcionando.
 *
 * Al vencer: logout, sesión invalidada, token CSRF nuevo y
 * AuthenticationException: 401 JSON (la cola offline de la PWA conserva la
 * visita y la reintenta tras el nuevo ingreso) o redirección al login (el del
 * panel en las rutas del panel; `/ingresar` en el resto). Se lanza en vez de
 * seguir como invitado porque el `auth` de la ruta puede correr ANTES que este
 * middleware y ya habría dejado pasar a la cuenta.
 *
 * Va en el grupo «web» (PWA, Livewire, onboarding, /salir) y en la pila del
 * panel, que no pasa por «web».
 */
class VencerSesion
{
    /** @throws AuthenticationException */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->hasSession()) {
            return $next($request);
        }

        $sesion = $request->session();

        // El guard por omisión es «web» (SessionGuard): Larastan ya lo tipa así.
        $guard = Auth::guard();

        if (! $sesion->has($guard->getName())) {
            return $next($request);
        }

        $cuenta = $guard->user();

        if (! $cuenta instanceof User) {
            return $next($request);
        }

        $motivo = VigenciaDeSesion::motivoDeCierre(
            $sesion->get(RescateDelSegundoFactor::CLAVE_INGRESO),
            $sesion->get(VigenciaDeSesion::CLAVE_ACTIVIDAD),
            $cuenta->tieneSesionDeJornadaCompleta(),
            $cuenta->sesiones_cerradas_en,
            now(),
            config()->integer('session.inactividad', 120),
        );

        if ($motivo === null) {
            $sesion->put(VigenciaDeSesion::CLAVE_ACTIVIDAD, now()->getTimestampMs());

            return $next($request);
        }

        $guard->logout();
        $sesion->invalidate();
        $sesion->regenerateToken();

        throw new AuthenticationException(
            'Unauthenticated.',
            [Auth::getDefaultDriver()],
            // Panel → su propio login; el resto → redirectGuestsTo (/ingresar).
            $request->routeIs('filament.*') ? Filament::getLoginUrl() : null,
        );
    }
}
```

(Sin `instanceof SessionGuard`: Larastan ya tipa `Auth::guard()` como `SessionGuard` y lo marca
`instanceof.alwaysTrue`; medido.)

**D. `bootstrap/app.php`**, dos reemplazos:

1. `use App\Http\Middleware\TwoFactorAuthentication;` → esa línea seguida de `use App\Http\Middleware\VencerSesion;`.
2. Ancla (una vez):
   ```php
            AddCspHeaders::class,
            LatidoActividad::class,
            HandleInertiaRequests::class,
        ]);
   ```
   por:
   ```php
            AddCspHeaders::class,
            // Vence la sesión (jornada del fiscalizador / inactividad / cierre
            // remoto) antes de que nada la use. Ver el docblock del middleware.
            VencerSesion::class,
            LatidoActividad::class,
            HandleInertiaRequests::class,
        ]);
   ```

**E. `app/Providers/Filament/FeriaPanelProvider.php`**, dos reemplazos:

1. `use App\Http\Middleware\NoncePorPeticion;` → esa línea seguida de `use App\Http\Middleware\VencerSesion;`.
2. Ancla (una vez):
   ```php
                StartSession::class,
                AuthenticateSession::class,
                ShareErrorsFromSession::class,
   ```
   por:
   ```php
                StartSession::class,
                AuthenticateSession::class,
                // El panel no pasa por «web»: el vencimiento de la sesión
                // (120 minutos sin actividad, cierre remoto) se repite acá.
                VencerSesion::class,
                ShareErrorsFromSession::class,
   ```

No cambies nada más de esos archivos.

### 3.4 Verde local

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 3 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Unit/VigenciaDeSesionTest.php tests/Unit/ConfigEnvVaciaTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 3 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/phpstan analyse --no-progress --memory-limit=2G app/Http/Middleware/VencerSesion.php app/Models/User.php app/Providers/Filament/FeriaPanelProvider.php app/Support/VigenciaDeSesion.php'
bash $S/verificar.sh feria-sesion-fiscalizador 3 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --format agent app/Http/Middleware/VencerSesion.php app/Models/User.php bootstrap/app.php app/Providers/Filament/FeriaPanelProvider.php database/migrations/2026_12_06_120000_add_sesiones_cerradas_en_to_users_table.php tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/SesionDeJornadaDelFiscalizadorTest.php'
```

Esperado (medido): **`Tests:    54 passed (182 assertions)`** (3 + 6 + 20 + 25), exit 0; PHPStan `[OK] No errors`; Pint
`passed`. Verde de `SesionDeJornadaDelFiscalizadorTest` (**`21 passed`**): en CI, no en local.

### 3.5 Commit

```bash
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador add -- app/Http/Middleware/VencerSesion.php database/migrations/2026_12_06_120000_add_sesiones_cerradas_en_to_users_table.php tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/SesionDeJornadaDelFiscalizadorTest.php
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador commit --only -m "Sesión: el fiscalizador de terreno dura la jornada y el resto 120 minutos sin actividad, impuesto en el servidor" -- app/Http/Middleware/VencerSesion.php app/Models/User.php bootstrap/app.php app/Providers/Filament/FeriaPanelProvider.php database/migrations/2026_12_06_120000_add_sesiones_cerradas_en_to_users_table.php tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/SesionDeJornadaDelFiscalizadorTest.php
```

Esperado: commit con 8 archivos.

## Tarea 4: cierre remoto desde el panel (permiso propio, policy, acción y auditoría)

Archivos: `tests/Feature/CierreRemotoDeSesionesTest.php` (nuevo, CI), `tests/Feature/CierreRemotoSinColumnaTest.php`
(nuevo, local), `tests/Feature/ClavesPermisosShieldTest.php`, `tests/Fixtures/claves-permisos-shield.json`,
`app/Support/Permisos.php`, `app/Support/EsquemaDeSesiones.php` (nuevo), `config/filament-shield.php`,
`database/seeders/PermisosRolesSeeder.php`, `app/Policies/FiscalizadorPolicy.php`,
`app/Filament/Feria/Resources/FiscalizadorResource.php`.

**Base sin la columna.** La imagen puede llegar a producción antes que la migración (se aplica aparte, con su propia
autorización y respaldo) o volver a correr sobre una base migrada tras una reversa. Sin `users.sesiones_cerradas_en`,
guardar el cierre daría 500 (columna inexistente; Eloquent no está en modo estricto, así que leerla da null y no
falla). Por eso `FiscalizadorPolicy::cerrarSesiones()` empieza preguntando a `App\Support\EsquemaDeSesiones` si la
columna existe (`Schema::hasColumn`, una consulta por petición: la clase es `#[Scoped]`, y Octane descarta las
instancias de alcance al terminar cada petición) y niega si no: la acción no aparece, forzarla no escribe y nada da 500.
Se eligió la policy y no un `try` alrededor del guardado porque la policy ya es el único punto que Filament evalúa al
dibujar Y al ejecutar, y un `try` dejaría la acción visible y fallando. Lo prueban `CierreRemotoSinColumnaTest` (local:
la consulta, la policy y el middleware con el atributo ausente) y un caso de `CierreRemotoDeSesionesTest` (CI: acción
oculta y petición forzada sin escritura).

**Vector (IDOR):** el registro sobre el que corre la acción lo manda el cliente por Livewire, y el formulario deja
enlazar **cualquier** cuenta como fiscalizador (Diagnóstico 11). Por eso la regla vive en el servidor, en
`FiscalizadorPolicy::cerrarSesiones()`, que Filament evalúa al dibujar Y al ejecutar (`->authorize('cerrarSesiones')`;
sin autorización la acción queda oculta y no se puede montar): permiso propio `cerrar_sesiones_fiscalizadores`; cuenta
enlazada; un administrador cierra cualquiera; quien no es administrador solo cierra cuentas de terreno, ni
administradoras ni con `acceso_panel_feria` (si no, el rol `feria` podría enlazar a un colega del panel o a un
administrador y echarlo cuantas veces quisiera). El cierre no borra datos: el peor abuso restante es obligar a un
fiscalizador de terreno a volver a ingresar, y queda en la auditoría.

Los cuatro casos de denegación no se quedan en «la acción no aparece»: además **fuerzan** la petición Livewire
(`mountAction` + `callMountedAction` sobre el registro, como haría un cliente que la fabrica) y exigen que no se haya
escrito nada (ni `sesiones_cerradas_en` ni actividad `seguridad`). Filament 5 no lanza excepción ante una acción no
autorizada: `callMountedAction()` comprueba la disponibilidad de cada acción montada y devuelve null sin ejecutarla
(`vendor/filament/actions/src/Concerns/InteractsWithActions.php:529-536`; `isMountedActionAvailable()` en `:1527-1529`
mira `isAuthorized()`). No se usa `callTableAction()` para forzar: el helper exige antes que la acción sea visible
(`vendor/filament/actions/src/Testing/TestsActions.php:90`) y cortaría el test sin llegar al servidor. Dos casos
repiten la petición forzada con un administrador como control (sí escribe): prueba que la petición está bien armada.
Si alguien cambiara `->authorize('cerrarSesiones')` por un `->visible(...)`, la petición forzada escribiría
(`isMountedActionAvailable()` no mira `isHidden()`) y estos casos fallarían.

### 4.1 Tests

**A. `tests/Fixtures/claves-permisos-shield.json`**: en la lista `"custom"`, reemplaza (una vez)
`        "acceso_panel_feria",` por esa línea seguida de `        "cerrar_sesiones_fiscalizadores",`.

**B. `tests/Feature/ClavesPermisosShieldTest.php`**: en el tercer caso, reemplaza (una vez)
`        'acceso_panel_feria',` por esa línea seguida de `        'cerrar_sesiones_fiscalizadores',`.
(Cambiar la instantánea es una decisión de autorización: la pidió César, «permiso propio vía Shield».)

**C. `tests/Feature/CierreRemotoDeSesionesTest.php`** (CI; 8 casos), EXACTAMENTE:

```php
<?php

declare(strict_types=1);

use App\Filament\Feria\Resources\FiscalizadorResource\Pages\ListFiscalizadores;
use App\Models\Fiscalizador;
use App\Models\User;
use App\Support\EsquemaDeSesiones;
use App\Support\Permisos;
use App\Support\RescateDelSegundoFactor;
use App\Support\Roles;
use App\Support\VigenciaDeSesion;
use Carbon\CarbonImmutable;
use Illuminate\Auth\SessionGuard;
use Illuminate\Foundation\Testing\DatabaseTransactions;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Auth;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/*
 * Cierre remoto de las sesiones de un fiscalizador desde el panel (teléfono
 * perdido o robado). Marca `users.sesiones_cerradas_en` (segundos de época);
 * VencerSesion echa en la petición siguiente a toda sesión que ingresó en ese
 * segundo o antes.
 *
 * El registro lo elige el cliente (llega por Livewire), así que la regla de
 * quién puede cerrar a quién vive en FiscalizadorPolicy::cerrarSesiones():
 * permiso propio `cerrar_sesiones_fiscalizadores`; una cuenta administradora o
 * con acceso al panel solo la cierra un administrador. Sin la columna (imagen
 * nueva con la migración aún sin aplicar) la policy lo niega siempre
 * (EsquemaDeSesiones): la acción no aparece y nada da 500.
 *
 * Corre sobre la BD sembrada (graneros_test) con DatabaseTransactions: en local
 * sin MariaDB no corre; la verifica el CI de GitHub.
 */
uses(DatabaseTransactions::class);

beforeEach(function () {
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    foreach ([Permisos::CERRAR_SESIONES_FISCALIZADORES, Permisos::ACCESO_PANEL_FERIA, Permisos::USAR_APP_FERIA, 'view_any_fiscalizador'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    Role::findOrCreate(Roles::FISCALIZADOR, 'web');
    Role::findOrCreate(Roles::ADMINISTRADOR, 'web');

    Carbon::setTestNow(CarbonImmutable::parse('2026-12-07 10:00:00', VigenciaDeSesion::ZONA)->utc());
});

afterEach(function () {
    Carbon::setTestNow();
});

function cierreGestor(bool $conPermiso): User
{
    $gestor = User::factory()->create();
    $gestor->givePermissionTo(array_merge(
        ['view_any_fiscalizador', Permisos::ACCESO_PANEL_FERIA],
        $conPermiso ? [Permisos::CERRAR_SESIONES_FISCALIZADORES] : [],
    ));
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $gestor->fresh();
}

/** @param  list<string>  $permisos */
function cierreFiscalizador(string $rol = Roles::FISCALIZADOR, array $permisos = [Permisos::USAR_APP_FERIA]): Fiscalizador
{
    $cuenta = User::factory()->create();
    $cuenta->assignRole($rol);
    $cuenta->givePermissionTo($permisos);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return Fiscalizador::factory()->create(['user_id' => $cuenta->id]);
}

function cierreAdministrador(): User
{
    $administrador = cierreGestor(true);
    $administrador->assignRole(Roles::ADMINISTRADOR);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    return $administrador->fresh();
}

/**
 * Lo que haría un cliente que fabrica la petición Livewire: montar y ejecutar
 * la acción sobre ese registro aunque la tabla no la dibuje. No se usa
 * `callTableAction()`: el helper de pruebas exige antes que la acción sea
 * visible (vendor/filament/actions/src/Testing/TestsActions.php:90) y cortaría
 * el test sin llegar al servidor. Filament no lanza excepción ante una acción
 * no autorizada: `callMountedAction()` revisa que cada acción montada siga
 * disponible (autorizada) y, si no, devuelve null sin ejecutarla
 * (vendor/filament/actions/src/Concerns/InteractsWithActions.php:529-536, con
 * `isMountedActionAvailable()` en :1527-1529; al resolver, :1045-1047). Por eso
 * se comprueba que no se escribió nada.
 */
function cierreForzarPorLivewire(User $quien, Fiscalizador $fiscalizador): void
{
    Livewire::actingAs($quien)
        ->test(ListFiscalizadores::class)
        ->call('mountAction', 'cerrarSesiones', [], ['table' => true, 'recordKey' => $fiscalizador->getKey()])
        ->call('callMountedAction');
}

function cierreActividadDeSeguridadDesde(int $desde): int
{
    return Activity::query()->where('id', '>', $desde)->where('log_name', 'seguridad')->count();
}

it('con el permiso cierra las sesiones del fiscalizador y deja constancia en la auditoría', function () {
    $gestor = cierreGestor(true);
    $fiscalizador = cierreFiscalizador();
    $desde = (int) (Activity::query()->max('id') ?? 0);

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->assertTableActionVisible('cerrarSesiones', $fiscalizador)
        ->callTableAction('cerrarSesiones', $fiscalizador)
        ->assertHasNoTableActionErrors();

    $cuenta = User::findOrFail($fiscalizador->user_id);

    expect($cuenta->sesiones_cerradas_en)->toBe(now()->getTimestamp());

    $registros = Activity::query()
        ->where('id', '>', $desde)
        ->where('log_name', 'seguridad')
        ->get();

    expect($registros)->toHaveCount(1);

    $registro = $registros->first();

    expect($registro->description)->toBe('sesiones cerradas a distancia desde el panel')
        ->and($registro->subject_type)->toBe($cuenta->getMorphClass())
        ->and((int) $registro->subject_id)->toBe($cuenta->id)
        ->and((int) $registro->causer_id)->toBe($gestor->id)
        ->and($registro->properties?->get('fiscalizador_id'))->toBe($fiscalizador->id)
        ->and($registro->properties?->get('origen'))->toBe('panel');
});

it('tras el cierre remoto, la sesión que el fiscalizador tenía abierta queda fuera', function () {
    $gestor = cierreGestor(true);
    $fiscalizador = cierreFiscalizador();
    $cuenta = User::findOrFail($fiscalizador->user_id);

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->callTableAction('cerrarSesiones', $fiscalizador);

    // Un minuto después, el teléfono perdido hace una petición con la sesión
    // que abrió a las 08:00.
    Carbon::setTestNow(CarbonImmutable::parse('2026-12-07 10:01:00', VigenciaDeSesion::ZONA)->utc());
    Auth::forgetGuards();

    $guard = Auth::guard('web');
    assert($guard instanceof SessionGuard);

    $respuesta = $this->withSession([
        $guard->getName() => $cuenta->getKey(),
        RescateDelSegundoFactor::CLAVE_INGRESO => CarbonImmutable::parse('2026-12-07 08:00:00', VigenciaDeSesion::ZONA)->getTimestampMs(),
    ])->get('/fiscalizar');

    $respuesta->assertRedirect();
    expect($respuesta->headers->get('Location'))->toContain('ingresar');
    expect(Auth::guard('web')->check())->toBeFalse();
});

it('sin el permiso la acción no aparece, la policy la niega y forzarla no escribe nada', function () {
    $gestor = cierreGestor(false);
    $fiscalizador = cierreFiscalizador();
    $desde = (int) (Activity::query()->max('id') ?? 0);

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->assertTableActionHidden('cerrarSesiones', $fiscalizador);

    cierreForzarPorLivewire($gestor, $fiscalizador);

    expect($gestor->can('cerrarSesiones', $fiscalizador))->toBeFalse()
        ->and(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBeNull()
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(0);
});

it('solo un administrador puede cerrar las sesiones de una cuenta administradora', function () {
    $gestor = cierreGestor(true);
    $fiscalizador = cierreFiscalizador(Roles::ADMINISTRADOR);
    $desde = (int) (Activity::query()->max('id') ?? 0);

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->assertTableActionHidden('cerrarSesiones', $fiscalizador);

    cierreForzarPorLivewire($gestor, $fiscalizador);

    expect($gestor->can('cerrarSesiones', $fiscalizador))->toBeFalse()
        ->and(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBeNull()
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(0);

    // Control: la misma petición forzada, hecha por un administrador, sí
    // cierra. Prueba que la petición está bien armada y que lo que frenó al
    // gestor fue la policy.
    cierreForzarPorLivewire(cierreAdministrador(), $fiscalizador);

    expect(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBe(now()->getTimestamp())
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(1);
});

it('un gestor feria no cierra las sesiones de una cuenta con acceso al panel enlazada como fiscalizador', function () {
    // El formulario deja enlazar cualquier cuenta: sin esta regla, un gestor
    // podría enlazar a un colega del panel y echarlo cuantas veces quisiera.
    $gestor = cierreGestor(true);
    $fiscalizador = cierreFiscalizador(Roles::FISCALIZADOR, [Permisos::USAR_APP_FERIA, Permisos::ACCESO_PANEL_FERIA]);
    $desde = (int) (Activity::query()->max('id') ?? 0);

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->assertTableActionHidden('cerrarSesiones', $fiscalizador);

    cierreForzarPorLivewire($gestor, $fiscalizador);

    expect($gestor->can('cerrarSesiones', $fiscalizador))->toBeFalse()
        ->and(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBeNull()
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(0);

    // Control: un administrador sí puede.
    cierreForzarPorLivewire(cierreAdministrador(), $fiscalizador);

    expect(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBe(now()->getTimestamp())
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(1);
});

it('un fiscalizador sin cuenta enlazada no ofrece la acción y forzarla no escribe nada', function () {
    $gestor = cierreGestor(true);
    $fiscalizador = Fiscalizador::factory()->create(['user_id' => null]);
    $desde = (int) (Activity::query()->max('id') ?? 0);
    $cerradasAntes = User::query()->whereNotNull('sesiones_cerradas_en')->count();

    Livewire::actingAs($gestor)
        ->test(ListFiscalizadores::class)
        ->assertTableActionHidden('cerrarSesiones', $fiscalizador);

    cierreForzarPorLivewire($gestor, $fiscalizador);

    expect($gestor->can('cerrarSesiones', $fiscalizador))->toBeFalse()
        ->and(User::query()->whereNotNull('sesiones_cerradas_en')->count())->toBe($cerradasAntes)
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(0);
});

it('sin la columna (imagen nueva con la migración sin aplicar) la acción no aparece y forzarla no escribe nada ni da error', function () {
    // Se simula la base sin la columna: EsquemaDeSesiones responde que no está.
    app()->instance(EsquemaDeSesiones::class, new class extends EsquemaDeSesiones
    {
        public function admiteCierreRemoto(): bool
        {
            return false;
        }
    });
    $administrador = cierreAdministrador();
    $fiscalizador = cierreFiscalizador();
    $desde = (int) (Activity::query()->max('id') ?? 0);

    Livewire::actingAs($administrador)
        ->test(ListFiscalizadores::class)
        ->assertOk()
        ->assertTableActionHidden('cerrarSesiones', $fiscalizador);

    cierreForzarPorLivewire($administrador, $fiscalizador);

    expect($administrador->can('cerrarSesiones', $fiscalizador))->toBeFalse()
        ->and(User::findOrFail($fiscalizador->user_id)->sesiones_cerradas_en)->toBeNull()
        ->and(cierreActividadDeSeguridadDesde($desde))->toBe(0);
});

it('en la base sembrada el rol feria puede cerrar sesiones de fiscalizadores y el fiscalizador no', function () {
    $feria = User::where('email', 'feria@graneros.cl')->firstOrFail();
    $fiscalizador = User::where('email', 'fiscalizador@graneros.cl')->firstOrFail();

    expect($feria->can(Permisos::CERRAR_SESIONES_FISCALIZADORES))->toBeTrue()
        ->and($fiscalizador->can(Permisos::CERRAR_SESIONES_FISCALIZADORES))->toBeFalse();
});
```

**D. `tests/Feature/CierreRemotoSinColumnaTest.php`** (sin base de datos: corre en local; 5 casos), EXACTAMENTE:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\VencerSesion;
use App\Models\Fiscalizador;
use App\Models\User;
use App\Policies\FiscalizadorPolicy;
use App\Support\EsquemaDeSesiones;
use App\Support\RescateDelSegundoFactor;
use App\Support\Roles;
use App\Support\VigenciaDeSesion;
use Carbon\CarbonImmutable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Schema;

/*
 * La imagen nueva sobre una base SIN la columna `users.sesiones_cerradas_en`
 * (la migración se aplica aparte, con su propia autorización y respaldo; o se
 * vuelve a la imagen anterior y después a esta). Sin la columna:
 *  - nada da 500 ni rompe el ingreso: VencerSesion lee el atributo, que llega
 *    null porque Eloquent no está en modo estricto;
 *  - el cierre remoto queda deshabilitado: la policy lo niega (la acción no
 *    aparece y forzarla por Livewire no escribe; eso se prueba con BD en
 *    CierreRemotoDeSesionesTest).
 *
 * Sin base de datos: el esquema se simula (fachada Schema o EsquemaDeSesiones
 * falso) y las cuentas viven en memoria.
 */

afterEach(function () {
    Carbon::setTestNow();
});

/** EsquemaDeSesiones que responde lo que se le diga, sin consultar la base. */
function sinColEsquema(bool $hayColumna): void
{
    app()->instance(EsquemaDeSesiones::class, new class($hayColumna) extends EsquemaDeSesiones
    {
        public function __construct(private readonly bool $hayColumna) {}

        public function admiteCierreRemoto(): bool
        {
            return $this->hayColumna;
        }
    });
}

/** Cuenta en memoria con todos los permisos y, si `$administradora`, el rol administrador. */
function sinColCuenta(bool $administradora): User
{
    $cuenta = new class extends User
    {
        public bool $administradora = false;

        public function can($abilities, $arguments = []): bool
        {
            return true;
        }

        public function hasRole($roles, ?string $guard = null): bool
        {
            return $this->administradora && $roles === Roles::ADMINISTRADOR;
        }
    };

    $cuenta->administradora = $administradora;

    return $cuenta;
}

function sinColFiscalizador(): Fiscalizador
{
    $fiscalizador = new Fiscalizador;
    $fiscalizador->setRelation('user', sinColCuenta(false));

    return $fiscalizador;
}

it('EsquemaDeSesiones consulta el esquema una sola vez por petición', function () {
    Schema::shouldReceive('hasColumn')->once()->with('users', 'sesiones_cerradas_en')->andReturn(false);

    expect(app(EsquemaDeSesiones::class)->admiteCierreRemoto())->toBeFalse()
        ->and(app(EsquemaDeSesiones::class)->admiteCierreRemoto())->toBeFalse()
        ->and(app(EsquemaDeSesiones::class))->toBe(app(EsquemaDeSesiones::class));
});

it('tras migrar, la petición siguiente ya ve la columna (la instancia es por petición)', function () {
    Schema::shouldReceive('hasColumn')->twice()->with('users', 'sesiones_cerradas_en')->andReturn(false, true);

    expect(app(EsquemaDeSesiones::class)->admiteCierreRemoto())->toBeFalse();

    // Lo que hace Octane (y el fin de una petición) entre una y otra.
    app()->forgetScopedInstances();

    expect(app(EsquemaDeSesiones::class)->admiteCierreRemoto())->toBeTrue();
});

it('sin la columna, la policy niega el cierre remoto incluso a un administrador con el permiso', function () {
    sinColEsquema(false);

    expect((new FiscalizadorPolicy)->cerrarSesiones(sinColCuenta(true), sinColFiscalizador()))->toBeFalse();
});

it('con la columna, el mismo administrador sí puede (control del caso anterior)', function () {
    sinColEsquema(true);

    expect((new FiscalizadorPolicy)->cerrarSesiones(sinColCuenta(true), sinColFiscalizador()))->toBeTrue();
});

it('sin la columna, VencerSesion deja seguir a una sesión vigente (el atributo llega null, sin error)', function () {
    // El supuesto del que depende: Eloquent sin modo estricto devuelve null
    // para un atributo que la fila no trae.
    expect(Model::preventsAccessingMissingAttributes())->toBeFalse();

    $cuenta = new class extends User
    {
        public function tieneSesionDeJornadaCompleta(): bool
        {
            return true;
        }
    };
    // Como la hidrata Eloquent desde una tabla sin la columna.
    $cuenta->setRawAttributes(['id' => 4242, 'remember_token' => null], true);
    expect(array_key_exists('sesiones_cerradas_en', $cuenta->getAttributes()))->toBeFalse()
        ->and($cuenta->sesiones_cerradas_en)->toBeNull();

    Carbon::setTestNow(CarbonImmutable::parse('2026-12-07 11:00:00', VigenciaDeSesion::ZONA)->utc());
    $guard = Auth::guard('web');
    $guard->setUser($cuenta);
    $sesion = app('session.store');
    $sesion->put($guard->getName(), 4242);
    $sesion->put(RescateDelSegundoFactor::CLAVE_INGRESO, CarbonImmutable::parse('2026-12-07 08:00:00', VigenciaDeSesion::ZONA)->getTimestampMs());

    $peticion = Request::create('/fiscalizar');
    $peticion->setLaravelSession($sesion);

    expect(app(VencerSesion::class)->handle($peticion, fn () => response('siguió'))->getContent())->toBe('siguió');
});
```

### 4.2 Rojo

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 4 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/ClavesPermisosShieldTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 4 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/CierreRemotoSinColumnaTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 4 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php -l tests/Feature/CierreRemotoDeSesionesTest.php && test "$(PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/CierreRemotoDeSesionesTest.php --list-tests --colors=never | grep -c "^ - ")" = 8 && echo LISTA_8'
```

Esperado (medido): el primero **`Tests:    3 failed (4 assertions)`**; el segundo **`Tests:    4 failed, 1 passed (6
assertions)`** (dos `BindingResolutionException` porque `EsquemaDeSesiones` no existe y dos `Error` porque la policy no
tiene `cerrarSesiones()`; pasa el del middleware con el atributo ausente, que ya da la Tarea 3); el tercero
`No syntax errors detected …` y `LISTA_8`, exit 0. **No corras `CierreRemotoDeSesionesTest` en local** (sin MariaDB).
Su rojo en CI sobre la base: 8 fallos (`Permisos::CERRAR_SESIONES_FISCALIZADORES` no existe); lo mide el coordinador en
CI (5.3 A).

### 4.3 Implementación

**A0. Clase nueva** `app/Support/EsquemaDeSesiones.php`, EXACTAMENTE:

```php
<?php

declare(strict_types=1);

namespace App\Support;

use Illuminate\Container\Attributes\Scoped;
use Illuminate\Support\Facades\Schema;

/**
 * ¿Existe ya en la base la columna del cierre remoto
 * (`users.sesiones_cerradas_en`)?
 *
 * La migración se aplica aparte del despliegue, con su propia autorización y
 * respaldo (README, «Migraciones: nunca solas»): una imagen nueva puede correr
 * días sobre una base sin la columna. Mientras tanto el cierre remoto queda
 * deshabilitado (FiscalizadorPolicy::cerrarSesiones() lo niega, así que la
 * acción no aparece y forzarla no escribe), en vez de dar 500 al guardar.
 *
 * Una consulta al esquema por petición: `#[Scoped]` deja una sola instancia
 * por petición (Octane la descarta al terminar cada una), así que después de
 * migrar la acción aparece en la petición siguiente, sin reiniciar nada.
 */
#[Scoped]
class EsquemaDeSesiones
{
    public const TABLA = 'users';

    public const COLUMNA_CIERRE = 'sesiones_cerradas_en';

    private ?bool $admiteCierreRemoto = null;

    public function admiteCierreRemoto(): bool
    {
        return $this->admiteCierreRemoto ??= Schema::hasColumn(self::TABLA, self::COLUMNA_CIERRE);
    }
}
```

**A. `app/Support/Permisos.php`**: después de la constante `REEMBOLSAR_PAGOS` (ancla:
`    public const REEMBOLSAR_PAGOS = 'reembolsar_pagos';`) agrega:

```php

    /**
     * Cerrar a distancia las sesiones de un fiscalizador desde el panel
     * (teléfono perdido o robado). La regla de a quién se le puede cerrar vive
     * en FiscalizadorPolicy::cerrarSesiones().
     */
    public const CERRAR_SESIONES_FISCALIZADORES = 'cerrar_sesiones_fiscalizadores';
```

y en `todos()`, reemplaza (una vez) `            self::REEMBOLSAR_PAGOS,` por esa línea seguida de
`            self::CERRAR_SESIONES_FISCALIZADORES,`.

**B. `config/filament-shield.php`**: en `custom_permissions`, reemplaza (una vez) `        'reembolsar_pagos',` por esa
línea seguida de `        'cerrar_sesiones_fiscalizadores',`.

**C. `database/seeders/PermisosRolesSeeder.php`**: reemplaza (una vez)

```php
                Permisos::GESTIONAR_FISCALIZADORES,
            ])
```

por:

```php
                Permisos::GESTIONAR_FISCALIZADORES,
                // Quien gestiona fiscalizadores es quien recibe el aviso del
                // teléfono perdido: puede cerrarles la sesión a distancia.
                Permisos::CERRAR_SESIONES_FISCALIZADORES,
            ])
```

**D. `app/Policies/FiscalizadorPolicy.php`**: reemplaza (una vez) `use App\Models\Fiscalizador;` por esa línea seguida de
`use App\Models\User;` y `use App\Support\EsquemaDeSesiones;`, y `use App\Support\Permisos;` por esa línea seguida de
`use App\Support\Roles;`. Antes de la
llave final de la clase (ancla: `        return $authUser->can('reorder_fiscalizador');\n    }`), agrega:

```php

    /**
     * Cerrar a distancia las sesiones de la cuenta de un fiscalizador. El
     * registro lo elige el cliente (llega por Livewire), así que la regla vive
     * acá y no en la vista:
     *  - hace falta el permiso propio `cerrar_sesiones_fiscalizadores`;
     *  - el fiscalizador tiene que tener cuenta enlazada;
     *  - un administrador puede cerrar cualquiera;
     *  - quien no es administrador solo cierra cuentas de terreno: ni
     *    administradoras ni con acceso al panel. El formulario deja enlazar
     *    cualquier cuenta como fiscalizador; sin esto, el rol feria podría
     *    enlazar a un colega del panel (o a un administrador) y echarlo cuantas
     *    veces quisiera.
     */
    public function cerrarSesiones(AuthUser $authUser, Fiscalizador $fiscalizador): bool
    {
        // Sin la columna (imagen nueva con la migración aún sin aplicar) no hay
        // dónde marcar el cierre: se niega, así que la acción no aparece y
        // forzarla no escribe nada (en vez de un 500 al guardar).
        if (! app(EsquemaDeSesiones::class)->admiteCierreRemoto()) {
            return false;
        }

        $cuenta = $fiscalizador->user;

        if (! $cuenta instanceof User || ! $authUser->can(Permisos::CERRAR_SESIONES_FISCALIZADORES)) {
            return false;
        }

        if ($authUser instanceof User && $authUser->hasRole(Roles::ADMINISTRADOR)) {
            return true;
        }

        return ! $cuenta->hasRole(Roles::ADMINISTRADOR)
            && ! $cuenta->can(Permisos::ACCESO_PANEL_FERIA);
    }
```

**E. `app/Filament/Feria/Resources/FiscalizadorResource.php`**: reemplaza (una vez) `use App\Models\Fiscalizador;` por
esa línea seguida de `use App\Models\User;`, `use Filament\Actions\Action;` y `use Filament\Notifications\Notification;`
(Pint los ordena) y reemplaza (una vez)

```php
            ->recordActions([
                EditAction::make(),
            ])
```

por:

```php
            ->recordActions([
                EditAction::make(),
                // Teléfono perdido o robado: echa todas las sesiones de la cuenta
                // en su próxima petición (VencerSesion). Quién puede: policy
                // `cerrarSesiones`, evaluada en el servidor al dibujar y al ejecutar.
                Action::make('cerrarSesiones')
                    ->label('Cerrar sesiones')
                    ->icon('heroicon-o-arrow-right-start-on-rectangle')
                    ->color('danger')
                    ->authorize('cerrarSesiones')
                    ->requiresConfirmation()
                    ->modalHeading('Cerrar todas las sesiones de este fiscalizador')
                    ->modalDescription('Úsalo si perdió el teléfono o se lo robaron. La sesión se cierra en todos sus equipos y tendrá que volver a ingresar con su contraseña. Queda registrado en la auditoría.')
                    ->modalSubmitActionLabel('Cerrar sesiones')
                    ->action(function (Fiscalizador $record): void {
                        $cuenta = $record->user;
                        $quien = auth()->user();

                        if (! $cuenta instanceof User || ! $quien instanceof User) {
                            return;
                        }

                        // Segundos de época: sin zona horaria (ver la migración).
                        $cuenta->forceFill(['sesiones_cerradas_en' => now()->getTimestamp()])->save();

                        // Quién, a qué cuenta y desde qué fiscalizador; sin correo.
                        activity('seguridad')
                            ->performedOn($cuenta)
                            ->causedBy($quien)
                            ->withProperties(['origen' => 'panel', 'fiscalizador_id' => $record->getKey()])
                            ->log('sesiones cerradas a distancia desde el panel');

                        Notification::make()
                            ->title('Sesiones cerradas')
                            ->body('Tendrá que volver a ingresar en todos sus equipos.')
                            ->success()
                            ->send();
                    }),
            ])
```

### 4.4 Verde local

```bash
bash $S/verificar.sh feria-sesion-fiscalizador 4 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/ClavesPermisosShieldTest.php tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/CierreRemotoSinColumnaTest.php tests/Unit/VigenciaDeSesionTest.php tests/Unit/ConfigEnvVaciaTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 4 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/PermisosPersonalizadosDeShieldTest.php --filter="todo permiso personalizado del código|no declara permisos personalizados" --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador 4 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/phpstan analyse --no-progress --memory-limit=2G app/Policies/FiscalizadorPolicy.php app/Filament/Feria/Resources/FiscalizadorResource.php app/Support/Permisos.php app/Support/EsquemaDeSesiones.php'
bash $S/verificar.sh feria-sesion-fiscalizador 4 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --format agent app/Policies/FiscalizadorPolicy.php app/Filament/Feria/Resources/FiscalizadorResource.php app/Support/Permisos.php config/filament-shield.php database/seeders/PermisosRolesSeeder.php tests/Feature/CierreRemotoDeSesionesTest.php tests/Feature/ClavesPermisosShieldTest.php app/Support/EsquemaDeSesiones.php tests/Feature/CierreRemotoSinColumnaTest.php'
```

Esperado (medido): **`Tests:    62 passed (199 assertions)`** (3 + 3 + 6 + 5 + 20 + 25); **`Tests:    2 passed (12 assertions)`**;
PHPStan `[OK] No errors`; Pint exit 0 (reordena los imports de `FiscalizadorResource.php`: si lo hace, repite el primer
comando y espera la misma cifra). Verde de `CierreRemotoDeSesionesTest` (**`8 passed`**): en CI.

### 4.5 Commit

```bash
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador add -- tests/Feature/CierreRemotoDeSesionesTest.php tests/Feature/CierreRemotoSinColumnaTest.php app/Support/EsquemaDeSesiones.php
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador commit --only -m "Panel: cierre remoto de las sesiones de un fiscalizador, con permiso propio y auditoría; deshabilitado mientras falte la columna" -- tests/Feature/CierreRemotoDeSesionesTest.php tests/Feature/CierreRemotoSinColumnaTest.php app/Support/EsquemaDeSesiones.php tests/Feature/ClavesPermisosShieldTest.php tests/Fixtures/claves-permisos-shield.json app/Support/Permisos.php config/filament-shield.php database/seeders/PermisosRolesSeeder.php app/Policies/FiscalizadorPolicy.php app/Filament/Feria/Resources/FiscalizadorResource.php
```

Esperado: commit con 10 archivos.

## Tarea 5: CHANGELOG y verificación final local

### 5.1 `CHANGELOG.md`

Reemplaza exactamente (aparece una vez) `### 2026-12-06 · Dependencias` por:

```text
### 2026-12-06 · Seguridad

- **El fiscalizador de terreno mantiene la sesión hasta el fin del día; el resto de las cuentas y el panel, 120 minutos sin actividad.** Lo impone el servidor en cada petición (`App\Http\Middleware\VencerSesion`, en el grupo «web» y en la pila del panel) con una decisión pura (`App\Support\VigenciaDeSesion`): jornada completa solo para el rol `fiscalizador` sin acceso al panel, hasta que empieza el día siguiente en America/Santiago (también con cambio de horario); si pierde el rol, vuelve a los 120 minutos. `SESSION_LIFETIME` pasa a ser el tope de inactividad (`session.inactividad`); el almacén y la cookie viven `max(1500, SESSION_LIFETIME)` minutos. Al vencer: 401 JSON para la cola offline y Livewire (la cola conserva la visita y la reintenta tras el nuevo ingreso) y, en una navegación, redirección a `/ingresar` (PWA) o a `/feria/login` (panel). La cookie `XSRF-TOKEN` y el buzón de notificaciones de Filament pasan a vivir 25 h (siguen a `session.lifetime`). Con una pestaña del panel abierta, el sondeo de notificaciones (15 s) cuenta como actividad: el corte de 120 minutos solo aplica con el panel cerrado (igual que antes).
- **Cierre remoto desde el panel.** Acción «Cerrar sesiones» en Fiscalizadores, con el permiso nuevo `cerrar_sesiones_fiscalizadores` (Shield; administrador y rol feria), policy `FiscalizadorPolicy::cerrarSesiones()` (una cuenta administradora o con acceso al panel solo la cierra un administrador) y registro en la auditoría (`seguridad`). Marca `users.sesiones_cerradas_en` (segundos de época, sin zona horaria); no borra filas del almacén.
  Mientras la base no tenga la columna (migración aún sin aplicar, o vuelta a una imagen anterior y otra vez a esta), el cierre remoto queda deshabilitado (`App\Support\EsquemaDeSesiones`; la policy lo niega: la acción no aparece y nada da 500); la jornada y la inactividad funcionan igual.
  **Al desplegar:** ventana fuera de horario de feria, respaldo previo verificado y reversa probada en seco (plan, «Despliegue»). La migración (`users.sesiones_cerradas_en`, aditiva: columna nullable, sin DROP ni cambio de tipo) va aparte, con su propia autorización y respaldo, según el README, «Migraciones: nunca solas»; el entrypoint no migra. `shield:generate` y `PermisosRolesSeeder` sí los corre el entrypoint. En la primera petición tras el despliegue se cierran las sesiones abiertas sin instante de ingreso y las de cuentas que no son fiscalizador con ingreso de hace más de 120 minutos. Comprobar que producción no tenga `SESSION_EXPIRE_ON_CLOSE=true` (cortaría la jornada al cerrar la app). El SSO municipal sigue apagado (`SSO_ENABLED`): si algún día se activa, antes hay que agregar el single logout.

### 2026-12-06 · Dependencias
```

### 5.1b Commit del CHANGELOG (antes de 5.2)

```bash
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador commit --only -m "CHANGELOG: sesión de jornada del fiscalizador y cierre remoto" -- CHANGELOG.md
```

Después, comprueba (sin `verificar.sh`, es un paso de git):
`git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador check-ignore -q .superpowers/minimax/feria-sesion-fiscalizador/verificacion.txt && test -z "$(git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador status --porcelain -- . ':(exclude).superpowers')" && echo LIMPIO`.
Esperado: commit con 1 archivo y `LIMPIO`.

### 5.2 Verificación final local

```bash
bash $S/verificar.sh feria-sesion-fiscalizador final 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/ClavesPermisosShieldTest.php tests/Feature/VencerSesionRegistradaTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/CierreRemotoSinColumnaTest.php tests/Unit/VigenciaDeSesionTest.php tests/Unit/ConfigEnvVaciaTest.php --colors=never'
bash $S/verificar.sh feria-sesion-fiscalizador final 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/phpstan analyse --no-progress --memory-limit=2G app/Http/Middleware/VencerSesion.php app/Models/User.php app/Providers/Filament/FeriaPanelProvider.php app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php app/Support/EsquemaDeSesiones.php app/Policies/FiscalizadorPolicy.php app/Filament/Feria/Resources/FiscalizadorResource.php app/Support/Permisos.php'
bash $S/verificar.sh feria-sesion-fiscalizador final 'test "$(git diff --name-only d2f175f..HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md app/Filament/Feria/Resources/FiscalizadorResource.php app/Http/Middleware/VencerSesion.php app/Models/User.php app/Policies/FiscalizadorPolicy.php app/Providers/Filament/FeriaPanelProvider.php app/Support/EsquemaDeSesiones.php app/Support/MotivoDeCierreDeSesion.php app/Support/Permisos.php app/Support/VigenciaDeSesion.php bootstrap/app.php config/filament-shield.php config/session.php database/migrations/2026_12_06_120000_add_sesiones_cerradas_en_to_users_table.php database/seeders/PermisosRolesSeeder.php tests/Feature/CierreRemotoDeSesionesTest.php tests/Feature/CierreRemotoSinColumnaTest.php tests/Feature/ClavesPermisosShieldTest.php tests/Feature/SesionDeJornadaDelFiscalizadorTest.php tests/Feature/VencerSesionInactividadTest.php tests/Feature/VencerSesionRegistradaTest.php tests/Fixtures/claves-permisos-shield.json tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VigenciaDeSesionTest.php " && git check-ignore -q .superpowers/minimax/feria-sesion-fiscalizador/verificacion.txt && test -z "$(git status --porcelain -- . ":(exclude).superpowers")" && echo ALCANCE_OK'
bash $S/verificar.sh feria-sesion-fiscalizador final 'red-team-fuzzer --base d2f175f .'
bash $S/verificar.sh feria-sesion-fiscalizador final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base d2f175f .'
```

Esperado: **`Tests:    62 passed (199 assertions)`**; PHPStan `[OK] No errors`; `ALCANCE_OK` (exactamente esos 24
archivos —3 + 2 + 8 + 10 + 1— y árbol limpio); escáneres exit 0. Salida ≠ 0 de un escáner → `bloqueo.md` con la salida
y PARA (no lo arregles fuera de alcance).

### 5.3 Suites con base de datos: rojo y verde en el CI (los corre el COORDINADOR, no el constructor)

El constructor no hace push: este paso lo ejecuta el coordinador después de que el constructor termine 5.4. Los 29 casos
con base de datos no se pueden medir en local, así que su rojo y su verde se miden en GitHub.

**A. Rojo en una rama descartable (sin PR y sin merge).** Base `d2f175f` más los dos archivos de tests con BD y las
tres clases nuevas que importan o que necesitan, ninguna cableada: `app/Support/VigenciaDeSesion.php` (los tests usan
`VigenciaDeSesion::ZONA` y `::CLAVE_ACTIVIDAD`; sin ella casi todos los casos fallarían por `Class not found`, no por
comportamiento), `app/Support/MotivoDeCierreDeSesion.php` (tipo de retorno de la anterior) y
`app/Support/EsquemaDeSesiones.php` (la importa `CierreRemotoDeSesionesTest`; solo consulta el esquema cuando alguien
la llama, y en la base nadie la llama). Sin `VencerSesion`, sin la migración, sin la guarda en la policy y sin el
permiso, el comportamiento es el de la base. El resto de lo que importan los tests ya existe en `d2f175f`
(`Filament\Pages\Auth\Ingresar`, la página `ListFiscalizadores`, `Models\Fiscalizador`, `Models\User`,
`Support\Permisos`, `Support\RescateDelSegundoFactor`, `Support\Roles`). Lo único nuevo que NO se trae es la constante
`Permisos::CERRAR_SESIONES_FISCALIZADORES`: vive en una clase cableada (`Permisos::todos()` alimenta Shield, el seeder y
`PermisosPersonalizadosDeShieldTest`) y traerla cambiaría el comportamiento de la base; su ausencia ES la falta del
permiso.

```bash
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador worktree add /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo -b descartable/rojo-sesion-fiscalizador-20261206 d2f175f
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo checkout feature/claude-sesion-fiscalizador-20261206 -- tests/Feature/SesionDeJornadaDelFiscalizadorTest.php tests/Feature/CierreRemotoDeSesionesTest.php app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php app/Support/EsquemaDeSesiones.php
git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo commit --only -m "Rojo descartable: tests de sesión sin implementación (no fusionar)" -- tests/Feature/SesionDeJornadaDelFiscalizadorTest.php tests/Feature/CierreRemotoDeSesionesTest.php app/Support/VigenciaDeSesion.php app/Support/MotivoDeCierreDeSesion.php app/Support/EsquemaDeSesiones.php
```

Control antes del push (guárdalo como `/home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo.control.sh`, fuera del
repo, y córrelo con `env -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo bash /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo.control.sh`):

```bash
test "$(git diff --name-only d2f175f..HEAD | LC_ALL=C sort | tr "\n" " ")" = "app/Support/EsquemaDeSesiones.php app/Support/MotivoDeCierreDeSesion.php app/Support/VigenciaDeSesion.php tests/Feature/CierreRemotoDeSesionesTest.php tests/Feature/SesionDeJornadaDelFiscalizadorTest.php " \
  && test -z "$(sed -nE 's/^use App\\(.*);$/\1/p' tests/Feature/SesionDeJornadaDelFiscalizadorTest.php tests/Feature/CierreRemotoDeSesionesTest.php | LC_ALL=C sort -u | tr '\\' / | while IFS= read -r c; do test -f "app/$c.php" || echo "$c"; done)" \
  && test "$(sed -nE 's/^use App\\(.*);$/\1/p' tests/Feature/SesionDeJornadaDelFiscalizadorTest.php tests/Feature/CierreRemotoDeSesionesTest.php | LC_ALL=C sort -u | tr "\n" " ")" = 'Filament\Feria\Resources\FiscalizadorResource\Pages\ListFiscalizadores Filament\Pages\Auth\Ingresar Models\Fiscalizador Models\User Support\EsquemaDeSesiones Support\Permisos Support\RescateDelSegundoFactor Support\Roles Support\VigenciaDeSesion ' \
  && test "$(grep -c "CERRAR_SESIONES_FISCALIZADORES" app/Support/Permisos.php)" = 0 \
  && test "$(grep -c "EsquemaDeSesiones" app/Policies/FiscalizadorPolicy.php)" = 0 \
  && echo ROJO_PREPARADO
```

Esperado (medido por el arquitecto en un clon local de `d2f175f` con esos cinco archivos): `ROJO_PREPARADO`, exit 0.
Comprueba: la rama trae exactamente esos cinco archivos; toda clase `App\…` que importan los dos tests existe; la
lista de clases importadas es la analizada (si un test nuevo importa otra, cambia y para); la constante del permiso
sigue ausente y la policy no está cableada. Sin `VigenciaDeSesion.php` el mismo control sale 1 (medido). Salida ≠ 0 →
no hagas push: anota y corrige con un plan `-r2`.

Push de esa rama y `bash $S/verificar.sh feria-sesion-fiscalizador final --rojo 'bash $S/ci-github.sh --repo Graneros-Municipalidad/feria-graneros'`
sobre ese commit. Esperado: el job de tests falla, y en su log fallan **exactamente 25 casos nuevos**:
- `SesionDeJornadaDelFiscalizadorTest`: **17 fallan y 4 pasan** (revisados uno por uno contra `d2f175f`):

  | Caso | En la base | Por qué |
  |---|---|---|
  | 3 horas sin actividad sigue dentro | falla | 200, pero `auth.actividad_en` queda en 08:00 (nadie la anota) y el test espera 11:00 |
  | fuera a las 00:00 aunque usó la app a las 23:59 | falla | sin vencimiento: 200 en vez de 302 |
  | ingresó 23:50: «a las 23:59:59» | **pasa** | 200, como espera |
  | ingresó 23:50: «a las 00:00:00» | falla | 200 en vez de 302 |
  | otra cuenta: «119 minutos» | falla | `session.lifetime` es 120 en la base, el test exige 1500 |
  | otra cuenta: «120 minutos» | falla | `session.lifetime` 120 ≠ 1500 (y además 200 en vez de 302) |
  | cola offline vencida → 401 JSON | falla | autenticada: no hay 401 |
  | fiscalizador con panel → 120 min | falla | 200 en vez de 302 |
  | pierde el rol → 120 min | falla | conserva `usar_app_feria`: 200 en vez de 302 |
  | cierre remoto antes/después | falla | `forceFill(['sesiones_cerradas_en' => …])->save()`: columna inexistente |
  | sesión sin instante de ingreso se cierra | falla | `AuthenticateSession` guarda la huella que falta y sigue: 200 |
  | panel: «119 minutos» | falla | `session.lifetime` 120 ≠ 1500 |
  | panel: «120 minutos» → `/feria/login` | falla | `session.lifetime` 120 ≠ 1500 (y además 200 en vez de 302) |
  | Livewire vencida → 401 | falla | autenticada: no hay 401 |
  | ingreso real por POST /login: el fiscalizador todo el día, fuera a las 00:00 | falla | a las 00:00 sigue dentro (200) |
  | ingreso real por POST /login: otra cuenta fuera a los 120 min | falla | `session.lifetime` 120 ≠ 1500 |
  | ingreso real por POST /login: cierre remoto | falla | columna inexistente al guardar la marca |
  | ingreso real por el login del panel: fuera a los 120 min | falla | `session.lifetime` 120 ≠ 1500 |
  | al ingresar se regenera el id; cookie Secure/HttpOnly/Lax | **pasa** | la base ya lo cumple (`routes/web.php:120`) |
  | un ingreso fallido conserva el id fijado | **pasa** | control |
  | `actingAs` no pasa por el vencimiento | **pasa** | contrato de la suite |

- `CierreRemotoDeSesionesTest`: **8 fallan**, todos en el `beforeEach` con `Undefined constant
  App\Support\Permisos::CERRAR_SESIONES_FISCALIZADORES` (la base no tiene el permiso, ni la acción ni la columna).
- El resto de la suite, igual que en `develop`.

Cualquier otra cifra, o un caso que falle por otra razón (conexión, fábrica, ruta, `Class not found`), invalida el rojo:
se anota y se corrige con un plan `-r2`. Después: borrar la rama remota, el worktree y el control
(`git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador worktree remove /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo`,
`git -C /home/cesar/ai-worktrees/feria-sesion-fiscalizador branch -D descartable/rojo-sesion-fiscalizador-20261206` y
`rm /home/cesar/ai-worktrees/feria-sesion-fiscalizador-rojo.control.sh`).

**B. Verde de la rama real.** Tras el push de `feature/claude-sesion-fiscalizador-20261206` y su PR:
`bash $S/verificar.sh feria-sesion-fiscalizador final 'bash $S/ci-github.sh --repo Graneros-Municipalidad/feria-graneros'`.
Esperado: exit 0, con `SesionDeJornadaDelFiscalizadorTest` (21) y `CierreRemotoDeSesionesTest` (8) en verde dentro de
la suite completa.

**El entregable son los tests en verde con su rojo medido.** Si A no se corrió, `reporte.md` lo declara
**pendiente** en una línea propia («Rojo en CI de los 29 casos con BD: pendiente») y la tarea no se da por cerrada.

### 5.4 `reporte.md`

Hashes de los 5 commits, cifras rojo/verde copiadas de `verificacion.txt`, salida de los escáneres, lo que quedó para
CI (incluida la línea «Rojo en CI de los 29 casos con BD: pendiente», que el coordinador reemplaza por la cifra medida
en 5.3 A) y, OBLIGATORIA, esta sección tal cual:

```text
## Aviso a César

- Una sesión que dura todo el día en un teléfono es un riesgo: si el teléfono se pierde o lo roban con la PWA abierta,
  quien lo tenga entra hasta la medianoche sin contraseña. Lo mitiga el cierre remoto («Fiscalizadores» → «Cerrar
  sesiones» en el panel; rol feria y administrador): corta en la petición siguiente. Conviene que el equipo de feria
  sepa que existe y que el teléfono tenga bloqueo de pantalla.
- Despliegue en ventana fuera de horario de feria, con respaldo previo verificado y reversa probada en seco; lo
  autoriza César. La migración (users.sesiones_cerradas_en, aditiva) va aparte, con su propia autorización y respaldo:
  hasta que se aplique, «Cerrar sesiones» no aparece (no da 500) y la jornada y la inactividad funcionan igual. Caen una
  vez las sesiones abiertas sin instante de ingreso y las de cuentas que no son fiscalizador con ingreso de hace más de
  120 minutos (en plena feria: avisar al equipo que vuelvan a ingresar).
- Falta un dato para el runbook: host y ruta del stack de feria-graneros en el VPS (no están en el repo; /srv/app-ferias
  es ferias-api-graneros). En este repo no hay workflow de despliegue ni variable APLICAR_MIGRACIONES.
- Con una pestaña del panel abierta, el sondeo de notificaciones (15 s) cuenta como actividad: el corte de 120 minutos
  solo aplica con el panel cerrado (igual que antes). Excluir el sondeo de la actividad es otro slug.
- Revisar en producción que SESSION_EXPIRE_ON_CLOSE no esté en true (la jornada se cortaría al cerrar la app) y que
  SESSION_LIFETIME, si está, siga en 120: ahora significa «minutos sin actividad».
- Si algún día se activa SSO_ENABLED, el cierre remoto y el vencimiento NO cierran la sesión de Keycloak, y el
  auto-login silencioso (sso-boton.blade.php:38-62) los rodea; antes de activarlo hay que agregar el single logout.
- El rol feria recibe cerrar_sesiones_fiscalizadores (solo sobre cuentas de terreno); se puede quitar desde «Roles».
```

Un `reporte.md` sin esa sección no cierra la tarea.

## Despliegue (lo hace el coordinador con la autorización de César; el constructor NO)

Ventana fuera de horario de feria. Base: `README.md:134-190` (construir/publicar la imagen y «Migraciones: nunca
solas») y Diagnóstico 21. **Dato pendiente:** host y ruta del stack de feria-graneros en el VPS (no están en el repo;
`/srv/app-ferias` es `ferias-api-graneros`, otro sistema). Sin ese dato no se despliega. Todo se corre en la ruta del
stack, con `COMPOSE="docker compose -f docker-compose.yml -f docker-compose.prod.yml"` (`README.md:174`) e
`IMG=ghcr.io/muni-graneros/feria-graneros:sha-<12 del commit fusionado>`. No se imprimen valores del `.env` ni
secretos en ningún paso ni en el reporte.

1. **Prerrequisitos.** CI verde del commit fusionado; imagen `IMG` publicada (`README.md:134-158`); ventana acordada con
   César; nadie fiscalizando en ese momento.
2. **Imagen actual (para la reversa).** `PREV="$(docker inspect feria-graneros-frankenphp --format '{{.Config.Image}}')"`
   (contenedor: `docker-compose.yml:3`). Si es `:latest`, anotar también su digest (`docker image inspect "$PREV"
   --format '{{index .RepoDigests 0}}'`) y desplegar la reversa por digest.
3. **Reversa probada en seco.** `APP_IMAGE="$PREV" $COMPOSE config --quiet && docker image inspect "$PREV" >/dev/null &&
   echo REVERSA_LISTA`. Esperado `REVERSA_LISTA`. La migración es aditiva: la reversa NO la baja (la imagen anterior
   ignora la columna nueva).
4. **Respaldo previo verificado** (`README.md:184`): `mariadb-dump` de la base de producción a un archivo `600` fuera
   del repo, y comprobarlo antes de seguir: tamaño > 0 y la última línea contiene `Dump completed`.
5. **Configuración de sesión** (sin imprimir el `.env`): `APP_IMAGE="$IMG" $COMPOSE run --rm --no-deps -T app php
   artisan config:show session.expire_on_close` → `false`; `… config:show session.inactividad` → `120`;
   `… config:show session.lifetime` → `1500`.
6. **Migración (solo si César la autoriza para esta ventana; si no, se salta: el código la tolera).**
   - `APP_IMAGE="$IMG" $COMPOSE run --rm --no-deps -T app php artisan migrate:status --pending=1` (código 1 = hay
     pendientes) y `… migrate --pretend`: tiene que mostrar SOLO el `alter table` de
     `2026_12_06_120000_add_sesiones_cerradas_en_to_users_table` que agrega `sesiones_cerradas_en` (bigint unsigned,
     nullable); comprobar `… migrate --pretend | grep -ciE "drop|modify|change"` = `0`. Si no → parar.
   - `APLICAR_MIGRACIONES=true` SOLO para este despliegue, si el mecanismo de despliegue que usa el coordinador la lee
     (en este repo no hay workflow que la lea ni variable de Actions con ese nombre: el paso equivalente es el
     `migrate --force` manual de `README.md:186`, con la imagen nueva y ANTES de levantarla). Después del despliegue,
     de vuelta a `false`, y anotarlo en el reporte.
7. **Levantar la imagen nueva:** `APP_IMAGE="$IMG" $COMPOSE up -d --wait`.
8. **Verificación en producción** (sección siguiente). Si algo falla: `APP_IMAGE="$PREV" $COMPOSE up -d --wait` (la
   reversa del paso 3) y avisar a César.

## Verificación en producción (la hace el coordinador después de desplegar; el constructor NO)

Con cuentas de prueba que designe César (una de rol `fiscalizador`, una del panel con rol `feria`). El reporte lleva
solo OK/FALLA por paso, hora y código HTTP: sin correos, nombres, IP, cookies, tokens ni contenido de la base.
`HOST` = el dominio público de feria-graneros (dato pendiente, junto con el del despliegue).

1. **SSO apagado, por su efecto** (sin leer el `.env` ni imprimir valores):
   `curl -s -o /dev/null -w '%{http_code}\n' "https://$HOST/auth/sso"` → `404` (rutas no registradas,
   `routes/web.php:375-385`); `curl -s "https://$HOST/ingresar" | grep -c 'silent=1'` → `0` y
   `curl -s "https://$HOST/feria/login" | grep -c 'auth/sso'` → `0` (botón y auto-login no dibujados,
   `sso-boton.blade.php:1-78`). Si alguno no da eso, el SSO está encendido: avisar a César (Fuera de alcance: falta el
   single logout).
2. **Cookie de sesión** (solo atributos, sin el valor): `curl -sI "https://$HOST/ingresar" | grep -i '^set-cookie:' |
   sed -E 's/=[^;]*/=<omitido>/'` → la cookie de sesión trae `secure`, `httponly` y `samesite=lax`.
3. **Sesión larga del fiscalizador (ingreso local por `/ingresar`).** Ingresar con la cuenta de prueba en un teléfono;
   dejarla 3 h sin uso; abrir `/fiscalizar` → sigue dentro. Al día siguiente, después de las 00:00 → la PWA va a
   `/ingresar`.
4. **Corte de 120 minutos en el panel (login del panel).** Ingresar por `/feria/login` con la cuenta de prueba del
   panel, cerrar la pestaña (el sondeo de 15 s cuenta como actividad), volver pasados 120 minutos → `/feria/login`.
5. **Cierre remoto** (solo si la migración se aplicó; si no, comprobar que «Cerrar sesiones» NO aparece en
   «Fiscalizadores» y que la lista carga sin error). Con la sesión del paso 3 abierta, desde el panel con la cuenta
   `feria`: «Cerrar sesiones» sobre el fiscalizador de prueba → la siguiente petición del teléfono va a `/ingresar`;
   volver a ingresar funciona. En la auditoría hay una entrada nueva en `seguridad` (contarla, no copiarla).
6. **Sin errores nuevos:** los logs de `feria-graneros-frankenphp` desde la hora del despliegue no traen respuestas 500
   ni `QueryException` (contar líneas, no copiarlas al reporte).

## Fuera de alcance

- JS de la PWA (`useColaOffline.ts`, `http.ts`): hoy un 401/419 deja la visita en la cola por el `TypeError` de
  `respuesta.pendientes.includes` (`useColaOffline.ts:78`), no por diseño. Hacerlo explícito (mirar el status, avisar
  «vuelve a ingresar») es otro slug; no hay runner de tests JS en el repo.
- `public/sw.js`: no guarda respuestas autenticadas (Diagnóstico 14); no se toca.
- Excluir el sondeo de notificaciones del panel (`databaseNotificationsPolling('15s')`, `FeriaPanelProvider.php:232`)
  de la actividad: con una pestaña abierta el panel no vence por inactividad. Otro slug.
- Unificar `RescateDelSegundoFactor::rotarCredenciales()` (que solo borra filas con driver `database`) con
  `sesiones_cerradas_en`: otro slug.
- Si algún día se activa `SSO_ENABLED`, el cierre remoto y el vencimiento NO cierran la sesión de Keycloak, y el
  auto-login silencioso (`sso-boton.blade.php:38-62`) los rodea; antes de activarlo hay que agregar el single logout.
- La policy `cerrarSesiones` no acota por feria: el rol feria puede cerrar las sesiones de cualquier fiscalizador de
  terreno, igual que hoy puede editarlo (`update`). Acotar por feria es otro slug.
- Pantalla propia de «tu sesión venció» en la PWA; comportamiento de Inertia ante el 302 a `/ingresar` (igual que hoy).
- Para el constructor: push, PR, merge, despliegue, migración en producción, Docker, `.env*`. El despliegue y su
  verificación son del coordinador (secciones «Despliegue» y «Verificación en producción»).

## Riesgos

- **Tests con base no medidos en local.** `SesionDeJornadaDelFiscalizadorTest` (21) y `CierreRemotoDeSesionesTest` (8)
  se escribieron contra APIs verificadas en `vendor/` (Filament 5.12.5 `callTableAction`/`assertTableActionHidden`,
  `Action::authorize()` oculta sin autorización; Laravel 13.45 `SessionGuard::hashPasswordForCookie()`,
  `AuthManager::forgetGuards()`, `TestResponse::getCookie()`; Livewire `default-livewire.update` +
  `RequireLivewireHeaders`; activitylog 5.1.6) y se comprobó en local que Pest los carga (21 y 8 casos). Los cuatro casos con ingreso real (POST /login y `Livewire::test(Ingresar::class)`)
  siguen el patrón de `IntentosDeAccesoAlPanelTest` y `MfaCodigoDeRescateTest` (el almacén de sesiones del test
  conserva los datos entre peticiones, `Store.php:116`); el MFA está apagado en la suite (`phpunit.xml:50`). Su rojo/verde
  solo lo da el CI (5.3: rojo en rama descartable y verde en la rama real). Si en CI falla un caso por la forma del test
  y no por el código, se corrige con un plan `-r2`, no editando el test a mano.
- **Caso Livewire.** Espera 401 porque `VencerSesion` lanza antes de que Livewire lea el cuerpo; sin el middleware la
  cuenta sigue autenticada y la respuesta no es 401 (rojo que mide 5.3 A). Si Livewire devolviera otro código por el cuerpo
  vacío `{"components":[]}` con la sesión vigente, no afecta: el caso solo prueba la sesión vencida.
- **`XSRF-TOKEN` y buzón de notificaciones a 25 h.** Siguen a `session.lifetime` en `vendor/`
  (`PreventRequestForgery.php:244`, `NotificationMailbox.php:103,188`). La cookie `XSRF-TOKEN` no es credencial: solo
  vale junto con la cookie de sesión, que el middleware invalida (`regenerateToken`) al vencer. Las notificaciones flash
  de Filament pueden quedar hasta 25 h en caché en vez de 2 h. Sin cambio de seguridad.
- **Cambio de comportamiento del panel**: al vencer por inactividad ahora va a `/feria/login` (su pantalla), no a
  `/ingresar`; fijado por casos de `SesionDeJornadaDelFiscalizadorTest` y de `VencerSesionInactividadTest`.
- **Sondeo del panel cada 15 s** (`FeriaPanelProvider.php:232`): con una pestaña abierta, el panel no vence por
  inactividad (cada sondeo anota actividad). Igual que antes del cambio; el test de 120 min del panel lo prueba sin
  sondeo. Documentado en el CHANGELOG y en el Aviso.
- **`actingAs` no pasa por el vencimiento** (sin llave del guard en la sesión). Verificado que en producción todos los
  ingresos escriben la llave (Diagnóstico 8); fijado por el último caso de `SesionDeJornadaDelFiscalizadorTest`.
- **Redis**: con lifetime 1500 las claves de sesión viven hasta 25 h desde la última petición (antes 2 h). Más claves
  en memoria, sin riesgo de seguridad: el corte lo pone el middleware.
- **Despliegue sin migrar** → el cierre remoto no está disponible (la acción no aparece) hasta migrar; la jornada y la
  inactividad sí funcionan. En plena feria, un teléfono perdido en ese intervalo solo se corta a medianoche: conviene
  migrar en la misma ventana si César lo autoriza. `EsquemaDeSesiones` hace una consulta a `information_schema` por
  petición que dibuja o ejecuta la acción (no en la PWA).
- **Una cuenta del panel que también es fiscalizador de terreno** no existe por regla (`tieneSesionDeJornadaCompleta()`
  excluye a quien tiene `acceso_panel_feria`), así que ninguna sesión con acceso al panel dura la jornada.
- **Mutante equivalente**: `endOfDay()->addMicrosecond()` en lugar de `addDay()->startOfDay()` da los mismos instantes
  en 2026 (medido); el test no lo distingue y no hace falta.

PLAN_LISTO
