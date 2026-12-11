# Auditoría hefesto-laravel-candados (1-dic-2026)

Rama y commit auditados: `origin/develop` @ `641ef01` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-candados`)
· Stack: paquete PHP 8.4, Laravel 13, Pest 4, Filament 5.10 (dev) · Qué hace: «candados», tests heredables que hacen
fallar la suite de un sistema consumidor si viola una regla de seguridad del ecosistema · Toca: auth (indirecto:
vigila remember-me, proxies, policies), cobro no, datos personales no (vigila su salida al extranjero).

Alcance leído: los 11 candados de `src/Candados/*.php`, `src/Candado.php`, `src/Candados.php`, `src/CasoDePrueba.php`,
fixtures relevantes (`tests/Fixtures/App/Support/ReporteDeErrores.php`, `tests/Fixtures/App/Policies/*`),
`.github/workflows/ci.yml`, `.githooks/pre-push` (por encima), y `vendor/filament/filament/src/helpers.php` +
`Resources/Pages/*` del checkout principal para confirmar el comportamiento de Filament.
No se leyó: el resto de `tests/` (suite del paquete), README, CHANGELOG, el código de `laravel-shared`
(no pude verificar qué hace la guarda real). No se ejecutó nada (regla del brief): todos los tests de abajo son de
lectura, no corridos.

Riesgo principal del repo: **falso verde**. No hay ejecución de procesos ni shell en `src/` (`grep` de
exec/proc_open/Process/system/backticks: cero), no hay path traversal explotable (las rutas las fija el propio
consumidor en su test), no hay secretos en el árbol ni en el historial (barrido de patrones ghp_/github_pat_/AKIA/
PRIVATE KEY/sk-: cero). El único `require` dinámico (`CookieDeRecordarInerte.php:196`) carga una migración del propio
consumidor, que ya es código suyo.

Severidad aplicada a un paquete de controles: ALTA = el candado da verde con la forma MÁS COMÚN de la violación
que promete atrapar (el sistema consumidor queda con el hueco real y la suite dice que no); MEDIA = evasión plausible
pero no la forma por omisión; BAJA = endurecimiento.

Contagio: consumidores con `CandadosDelEcosistemaTest.php` en `~/Dev/personal`: calify-fit-api, hefesto-cotizador,
hefesto-scaffold, portafolio-backend (+ hefesto-laravel-acceso lo requiere). El gemelo municipal
`laravel-muni-candados` contiene las mismas líneas para H-01, H-02, H-03 y H-05 (comprobado por `grep` de las
constantes); no se audita aquí por separación de entidades: auditarlo aparte.

## Hallazgos

### [ALTA] H-01 NingunResourceSinAutorizacion: una policy sin `update`/`delete` pasa el candado y Filament concede
- Categoría: seguridad
- Dónde: `src/Candados/NingunResourceSinAutorizacion.php:82` (`Gate::getPolicyFor($modelo) !== null` basta) y
  `:130-139` (cualquier `canViewAny()` propio basta). Cadena en Filament 5: `vendor/filament/filament/src/helpers.php:62`
  solo consulta la policy si `method_exists($policy, $accion)`; si no, cae a `:91` `Response::allow()`.
  `Resources/Pages/EditRecord.php:100` autoriza solo con `canEdit()`. La propia fixture «que cumple»
  (`tests/Fixtures/App/Policies/PoliticaDeOtroModeloDePaquete.php`) tiene solo `viewAny()`.
- Vector: cualquier usuario del panel que pase `viewAny` (p. ej. un rol de solo lectura) abre
  `/admin/<recurso>/<id>/edit` o dispara Delete/ForceDelete y Filament lo deja, porque la policy registrada no tiene
  el método. Lo mismo con un Resource que sobreescribe solo `canViewAny()` sin policy: `canEdit/canDelete/canCreate`
  siguen en `allow()`. El candado está verde en ambos casos.
- Test que lo reproduce (en la suite del paquete):
  ```php
  it('marca en rojo una policy registrada a la que le faltan update y delete', function () {
      Gate::policy(OtroModeloDePaquete::class, PoliticaDeOtroModeloDePaquete::class); // solo viewAny()
      expect(fn () => (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad())
          ->toThrow(AssertionFailedError::class); // hoy NO lanza: falso verde
      // demostración de que Filament concede:
      $this->actingAs(Usuario::factory()->create());
      expect(ResourceConPolicyRegistrada::canEdit(new OtroModeloDePaquete))->toBeTrue();
      expect(ResourceConPolicyRegistrada::canDelete(new OtroModeloDePaquete))->toBeTrue();
  });
  ```
- Arreglo sugerido: para cada Resource, exigir que la policy tenga (o el Resource sobreescriba) cada habilidad que
  sus páginas/acciones usan (`viewAny, view, create, update, delete, deleteAny`, y `restore/forceDelete` si hay
  SoftDeletes); o exigir `->strictAuthorization()` en el panel. Recorrer también RelationManagers.
- Relacionado (por confirmar, no se midió): con `Filament::getPanels()` vacío en `testing` (panel registrado solo
  fuera de testing) el barrido hace `assertSame([], [])` y queda verde sin revisar nada; falta un
  `assertNotEmpty` de Resources recorridos.

### [ALTA] H-02 SeedersSinCredencialesEnProduccion: solo reconoce `Hash::make(` y cualquier mención de `environment('production')`
- Categoría: seguridad
- Dónde: `src/Candados/SeedersSinCredencialesEnProduccion.php:26` (`SIEMBRA = 'Hash::make('`), `:65` (sin esa
  cadena el seeder se salta), `:40,129-143` (la guardia es la mera PRESENCIA de la cadena, en cualquier sentido).
- Vector: el `DatabaseSeeder` por omisión de Laravel 11+ hace `User::factory()->create(['email' => 'admin@...'])`:
  la contraseña `password` la pone la factory (en `database/factories`, fuera del barrido) y el modelo la hashea con el
  cast `'password' => 'hashed'`. Tampoco detecta `bcrypt('…')`, `User::create(['password' => 'secreto'])` con cast
  `hashed`, ni `DB::table('users')->insert`. Y la guardia se da por buena aunque esté invertida
  (`if (app()->environment('production')) { …Hash::make('admin')… }`), negada
  (`if (! app()->environment(['local'])) {…}`, `:152-171` acepta la lista sin mirar el `!`) o en un comentario.
  Un deploy que corre `db:seed` en producción deja una cuenta con contraseña conocida y la suite verde.
- Test que lo reproduce:
  ```php
  it('detecta credenciales sembradas por factory y guardias invertidas', function () {
      $dir = sys_get_temp_dir().'/seeders-'.uniqid(); mkdir($dir);
      file_put_contents("$dir/DatabaseSeeder.php", '<?php class DatabaseSeeder extends Seeder { public function run(): void {
          User::factory()->create(["email" => "admin@example.test"]); } }');
      file_put_contents("$dir/AdminSeeder.php", '<?php class AdminSeeder extends Seeder { public function run(): void {
          if (app()->environment("production")) { User::create(["password" => Hash::make("admin")]); } } }');
      $c = new SeedersSinCredencialesEnProduccion($dir);
      expect(fn () => $c->ningunSeederSiembraCredencialesSinExcluirProduccion())
          ->toThrow(AssertionFailedError::class); // hoy pasa en verde con los dos
  });
  ```
- Arreglo sugerido: tratar como siembra también `factory(`, `::create(`/`updateOrCreate(` sobre el modelo de usuario,
  `bcrypt(`, `'password' =>`; y verificar la guardia por comportamiento (correr `db:seed` con `APP_ENV=production` en
  una base de prueba y afirmar cero usuarios) en vez de por cadena.

### [ALTA] H-03 NadieEmiteCookieDeRecordar: no ve `Auth::login($u, true)`, `attempt([...], …)` ni `attempt($this->only(...), …)`
- Categoría: seguridad
- Dónde: `src/Candados/NadieEmiteCookieDeRecordar.php:26-31` (patrones) y `:71` (solo `app/` y `routes/`).
- Vector: las formas más comunes de pedir la cookie no calzan con ningún patrón:
  `Auth::login($user, true)` (posicional, sin `remember:`), `auth()->login($u, true)`, `Auth::loginUsingId($id, true)`,
  `Auth::attempt(['email' => $e, 'password' => $p], $request->filled('remember'))` (primer argumento array literal),
  `Auth::attempt($this->only(['email','password']), $this->remember)` (es exactamente el `LoginForm` de Breeze-Livewire,
  en `app/`: `\$\w+\s*,` exige coma tras la variable), `remember: $request->remember`. Volt en
  `resources/views/livewire/**` no se recorre. Resultado: cookie de 14 meses emitida y candado verde; si la ruta queda
  fuera del middleware que la rechaza, el segundo factor vuelve a ser único factor.
- Test que lo reproduce:
  ```php
  it('detecta las formas posicionales y con array de pedir la cookie', function (string $codigo) {
      $dir = sys_get_temp_dir().'/app-'.uniqid(); mkdir($dir);
      file_put_contents("$dir/Login.php", "<?php $codigo");
      expect(fn () => (new NadieEmiteCookieDeRecordar([$dir]))->ningunCodigoDelSistemaVuelveAPedirLaCookieDeRecordar())
          ->toThrow(AssertionFailedError::class);
  })->with([
      'Auth::login($user, true);',
      'Auth::attempt(["email" => $e, "password" => $p], $request->filled("remember"));',
      'Auth::attempt($this->only(["email", "password"]), $this->remember);',
      'Auth::loginUsingId($id, true);',
  ]); // hoy los cuatro pasan en verde
  ```
- Arreglo sugerido: parsear con `nikic/php-parser` (ya viene con PHPStan) y marcar toda llamada `login/attempt/
  loginUsingId/once…` con segundo argumento distinto de `false` literal; añadir `resources/views` (Volt) al barrido.

### [MEDIA] H-04 ProxiesDeConfianza: se comprueba el valor de `testing`, no el de producción; y no ve comodines equivalentes
- Categoría: seguridad
- Dónde: `src/Candados/ProxiesDeConfianza.php:36` (solo `'*'`, `'**'`), `:70-81` (lee el valor del proceso de test),
  `:89-92` (`assertNotNull` acepta `'*'`), `:126-157` (comportamiento con la config de testing).
- Vector: la lista sale de `config('proxies.confiables')` ← variable de entorno. En la suite (phpunit.xml) la
  variable no está o vale otra cosa, así que las cuatro pruebas pasan; producción puede tener `TRUSTED_PROXIES=*` y el
  candado no lo ve. Además `0.0.0.0/0`, `::/0` o `REMOTE_ADDR` (marcador que Symfony trata como «confía en quien
  conecta», igual que `*`) no figuran en `COMODINES`. Con eso cualquier cliente fija su IP vía `X-Forwarded-For` y
  evade el throttle de login/MFA por IP.
- Test que lo reproduce:
  ```php
  it('rechaza comodines equivalentes', function (string|array $valor) {
      TrustProxies::at($valor);
      expect(fn () => (new ProxiesDeConfianza)->noSeConfiaEnCualquierProxy())
          ->toThrow(AssertionFailedError::class);
  })->with([['0.0.0.0/0'], [['0.0.0.0/0', '::/0']], [['REMOTE_ADDR']]]); // hoy verdes
  ```
- Arreglo sugerido: ampliar `COMODINES` (y cualquier CIDR /0), y que el candado lea además el `.env.example`/config de
  despliegue o falle si en `APP_ENV=production` el valor resuelto es comodín (comprobación de arranque, no solo test).
- Gotcha conocido del ecosistema: es justo el «`trustProxies` con comodín»; el candado lo vigila solo en testing.

### [MEDIA] H-05 ErroresNoSalenDelPais: bendice una lista negra de `sentry.io`; otro destino extranjero o un punto final pasan
- Categoría: seguridad (Ley 21.719, transferencia internacional)
- Dónde: `src/Candados/ErroresNoSalenDelPais.php:38-63` (los únicos DSN «ajenos» son de `sentry.io`), `:194-205`
  (`str_contains` de `ReporteDeErrores::vaADestinoPropio()` en `bootstrap/app.php`, en cualquier parte).
  Fixture que el candado da por correcta: `tests/Fixtures/App/Support/ReporteDeErrores.php` (AJENOS = `['sentry.io']`).
- Vector: (a) `SENTRY_LARAVEL_DSN=https://k@o1.ingest.sentry.io./1` — con punto final el host no termina en
  `.sentry.io`, la clase «que cumple» lo acepta y DNS lo resuelve igual; (b) cualquier SaaS extranjero que no sea
  sentry.io (GlitchTip en la nube, un Sentry autoalojado en un VPS fuera de Chile) se acepta; (c) la comprobación de
  forma pasa con la llamada en un comentario o en `if (ReporteDeErrores::vaADestinoPropio() || true)`; (d) el SDK de
  Sentry, si el DSN está puesto, envía también transacciones de rendimiento y logs del canal `sentry` sin pasar por el
  enganche de excepciones, y eso no se mira.
- Test que lo reproduce:
  ```php
  it('rechaza un DSN de sentry.io con punto final y otros SaaS', function (string $dsn) {
      $c = new ErroresNoSalenDelPais(clase: ReporteDeErrores::class);
      expect(fn () => $c->rechazaUnDsnAjeno($dsn))->not->toThrow(AssertionFailedError::class);
  })->with(['https://k@o1.ingest.sentry.io./1', 'https://k@app.glitchtip.com/1']); // hoy lanza: la fixture los acepta
  ```
- Arreglo sugerido: invertir a lista blanca (hosts propios declarados por config, o resolución a rango chileno/IP
  privada), normalizar el host (minúsculas, sin punto final); añadir a `DSN_AJENOS` casos con punto final y otros SaaS;
  vigilar `traces_sample_rate`/canal de log `sentry`.

### [MEDIA] H-06 HigieneDeLaEtapaDeAssets: el flag se busca en la línea, no en lo que ejecuta la shell
- Categoría: seguridad (cadena de suministro de la imagen)
- Dónde: `src/Candados/HigieneDeLaEtapaDeAssets.php:91-113` (`str_contains` de `--omit=dev`/`--ignore-scripts` sobre la
  línea `RUN npm ci…`), `:190` (solo la etapa `FROM node:… AS assets`), `:161` (sin `resolved` no se mira).
- Vector: pasan en verde `RUN npm ci # --omit=dev --ignore-scripts` (en forma shell el `#` comenta los flags),
  `RUN npm ci --omit=dev --ignore-scripts && npm rebuild` o `&& npm install ffmpeg-static` (re-ejecuta postinstall),
  un `RUN npm install x` aparte en la misma etapa, o una segunda etapa node con otro nombre cuyo `public/build` se copia
  a la imagen final. Dependencias `file:`/`link:` del lock no tienen `resolved` y no se revisan.
- Test que lo reproduce:
  ```php
  it('no acepta flags comentados ni instalaciones encadenadas', function (string $run) {
      $df = tempnam(sys_get_temp_dir(), 'df');
      file_put_contents($df, "FROM node:22-alpine AS assets\n$run\nFROM dunglas/frankenphp:1.12.7-php8.5-alpine\n");
      expect(fn () => (new HigieneDeLaEtapaDeAssets(dockerfile: $df))->laEtapaNoInstalaDeMas())
          ->toThrow(AssertionFailedError::class);
  })->with(['RUN npm ci # --omit=dev --ignore-scripts', 'RUN npm ci --omit=dev --ignore-scripts && npm rebuild']);
  ```
- Arreglo sugerido: cortar la línea en el primer `#`, tokenizar por `&&`/`;`/`|` y exigir que no haya otro
  `npm|npx|pnpm|yarn` que instale o reconstruya; mirar todas las etapas `FROM node`.
- Nota: no está en `todos()` (ver H-10).

### [MEDIA] H-07 PwaSinRestosDelScaffold: el service worker del scaffold, registrado, pasa en verde
- Categoría: seguridad
- Dónde: `src/Candados/PwaSinRestosDelScaffold.php:179-185` (si alguna vista menciona el nombre, `return` sin mirar el
  hash), `:110` y `:138` (solo `public/sw*.js` y `public/manifest*.webmanifest`, sin subdirectorios).
- Vector: el docblock (`:97-103`) describe el riesgo: el `sw.js` del scaffold cachea toda respuesta GET 200 sin
  mirar autenticación, y basta registrarlo para que el panel quede en disco tras cerrar sesión. Ese es justo el caso que
  el candado aprueba: copiar `navigator.serviceWorker.register('/sw.js')` en una vista lo vuelve verde aunque el hash
  sea el del andamio. También basta mencionarlo en un comentario Blade (`{{-- sw.js ya no se usa --}}`), y un worker
  llamado `service-worker.js` o servido desde `public/js/` no se revisa.
- Test que lo reproduce:
  ```php
  it('rechaza el sw del scaffold aunque esté registrado', function () {
      [$pub, $vis] = [tmpdir(), tmpdir()];
      copy(fixture('NoCumple/public/sw.js'), "$pub/sw.js"); // mismo SHA-256 del andamio
      file_put_contents("$vis/app.blade.php", "<script>navigator.serviceWorker.register('/sw.js')</script>");
      expect(fn () => (new PwaSinRestosDelScaffold($pub, $vis))->noSeSirveNingunServiceWorkerQueNadieRegistre())
          ->toThrow(AssertionFailedError::class); // hoy verde
  });
  ```
  (Verificar que la fixture `NoCumple/public/sw.js` es la de hash del andamio; si no, usar el original.)
- Arreglo sugerido: comprobar el hash del andamio ANTES de mirar si está registrado; detectar el registro con regex de
  `serviceWorker.register(` y no por `str_contains` del nombre; barrer `public/**/*.js` buscando `self.addEventListener('fetch'`.

### [MEDIA] H-08 CookieDeRecordarInerte: «ninguna ruta» se prueba en tres; la de acceso con otro nombre se omite
- Categoría: seguridad
- Dónde: `src/Candados/CookieDeRecordarInerte.php:76-98` (portada, `ingresar`, panel por omisión), `:124-126` y
  `:222-224` (`omitir` si la ruta no se llama `ingresar`/`ingresar.post`), `:396` (solo
  `Filament::getCurrentOrDefaultPanel()`).
- Vector: un sistema con un segundo panel (`/operador`) o con la ruta Laravel estándar `login` (middleware `guest`,
  que resuelve al usuario desde la cookie) queda sin probar: las dos pruebas salen como «skipped», que en CI es verde.
  Si esa ruta o ese panel están fuera del middleware que vence la cookie, la cookie autentica y el MFA se salta.
- Test que lo reproduce (en un consumidor con ruta `login` y sin `ingresar`):
  ```php
  it('no omite la prueba de acceso cuando la ruta de acceso se llama login', function () {
      Route::middleware(['web', 'guest'])->get('/login', fn () => 'ok')->name('login');
      $r = (new ReflectionMethod(CookieDeRecordarInerte::class, 'laPantallaDeAccesoDeFueraDelPanelTampocoAutenticaDesdeLaCookie'));
      expect(fn () => $r->invoke(new CookieDeRecordarInerte))->not->toThrow(SkippedTest::class); // hoy se omite
  });
  ```
- Arreglo sugerido: recorrer todas las rutas GET del grupo `web` y todos los paneles (`Filament::getPanels()`) enviando
  la cookie; si no hay ruta de acceso propia, fallar en vez de omitir salvo opt-out explícito con motivo.

### [BAJA] H-09 SinCdnDeFuentesNiIconos: regex sensible a mayúsculas/puerto/query y CSP permisiva pasa
- Categoría: seguridad (privacidad, Ley 21.719)
- Dónde: `src/Candados/SinCdnDeFuentesNiIconos.php:47-52` (cuatro hosts), `:117-124` (`str_contains` del host en la
  CSP), `:154` (exige `/ " ' ) espacio` tras el host, sin `/i`), `:129` (solo `resources/`).
- Vector: `https://FONTS.GOOGLEAPIS.COM/css2?...`, `//fonts.googleapis.com:443/css2`, `use.fontawesome.com`,
  `cdn.jsdelivr.net`, `unpkg.com` o un `<link>` inyectado con `FilamentView::registerRenderHook` desde `app/` pasan.
  Una CSP con `font-src https:` o `*` no «nombra» ningún host y pasa, aunque permite la fuga. Solo se mira el panel por
  omisión y la URL de login.
- Test: `expect(fn () => $c->ningunArchivo…())->toThrow(...)` con `resources/views/x.blade.php` que contenga
  `<link href="https://FONTS.GOOGLEAPIS.COM/css2?family=Inter">` (hoy verde).
- Arreglo sugerido: regex con `/i` y puerto opcional, ampliar la lista, barrer `app/` y `public/` (no `build`), y en la
  CSP exigir que `font-src`/`style-src` no contengan `*`, `https:` ni hosts ajenos.

### [BAJA] H-10 Tres candados de autorización/suministro no están en `todos()`
- Categoría: seguridad
- Dónde: `src/Candados.php:42-52` (no incluye `ningunResourceSinAutorizacion`, `higieneDeLaEtapaDeAssets`,
  `sinCdnDeFuentesNiIconos`, ver docblocks `:199-204`, `:231-234`, `:251-257`).
- Vector: un sistema que llama `Candados::todos()` cree estar cubierto; el de Resources sin autorización (el más
  importante para IDOR en paneles) no corre. Verificado: los cuatro consumidores de `~/Dev/personal` (calify-fit-api,
  hefesto-cotizador, hefesto-scaffold, portafolio-backend) registran a mano `higieneDeLaEtapaDeAssets` pero ninguno
  `ningunResourceSinAutorizacion` ni `sinCdnDeFuentesNiIconos` (`tests/Feature/CandadosDelEcosistemaTest.php:24-55`; el `grep` de
  `Candados::ningunResourceSinAutorizacion` fuera del paquete dio cero).
- Arreglo sugerido: medir la adopción y moverlo a `todos()`, o que `todos()` lo registre como `->todo()`/skipped
  visible con el motivo para que no pase desapercibido.

### [BAJA] H-11 ImagenDeProduccion: HEALTHCHECK, FROM y curl se miran por la primera coincidencia
- Categoría: rendimiento/disponibilidad
- Dónde: `src/Candados/ImagenDeProduccion.php:54` (`^FROM\s+dunglas/frankenphp:` no ve `FROM --platform=…` ni
  `docker.io/dunglas/…`), `:109` (primer `HEALTHCHECK`; Docker usa el último y el de la etapa final), `:118-139` (no exige
  `curl -f`/`--fail` ni `|| exit 1`), `:151` (`apk add curl` en cualquier etapa).
- Vector: `HEALTHCHECK CMD curl http://localhost:8000/up || true` o un segundo HEALTHCHECK con `:2019` al final dejan el
  contenedor «sano» con Octane caído; una etapa `FROM --platform=$BUILDPLATFORM dunglas/frankenphp:1-php8.5` flotante no
  se revisa.
- Test: Dockerfile con `HEALTHCHECK CMD curl -sf localhost:8000/up || exit 1` seguido de
  `HEALTHCHECK CMD curl localhost:2019/metrics` → `laImagenSabeDecirSiEstaSana…()` hoy verde.
- Arreglo sugerido: tomar la última etapa y su último HEALTHCHECK; exigir `-f|--fail` y `|| exit 1`; aceptar
  `--platform` y prefijo de registro en el FROM.

### [BAJA] H-12 CI: acciones sin fijar por SHA y Dependabot enrutado al runner propio
- Categoría: seguridad (cadena de suministro)
- Dónde: `.github/workflows/ci.yml:35` (`github.actor == 'dependabot[bot]'` → self-hosted `xeon-ci`), `:47,50`
  (`actions/checkout@v7`, `shivammathur/setup-php@v2` por etiqueta).
- Vector: una PR de Dependabot ejecuta `composer install` con una versión nueva (con scripts de Composer) en hardware
  propio; una etiqueta movida de una acción de terceros también. Riesgo acotado (permisos `contents: read`, VM efímera
  según el comentario; no verificado).
- Arreglo sugerido: fijar acciones por SHA; `composer install --no-scripts` en CI.

## Por confirmar
- H-01: si algún consumidor usa `->strictAuthorization()` (anularía el hueco en ese sistema); no se midió.
- H-01: si `Filament::getPanels()` vuelve vacío en `testing` en algún consumidor (verde sin revisar nada).
- GuardaDeCredencialesDePlantilla (`src/Candados/GuardaDeCredencialesDePlantilla.php:67-143`): solo comprueba requisito,
  `dont-discover` y versión instalada; no que la guarda corra de verdad (p. ej. desactivada por config/env dentro de
  `laravel-shared`). No leí `laravel-shared`, así que no sé si existe tal interruptor. Con versión `dev-*` en
  `installed.json` el `version_compare` da rojo falso (no verde).
- H-06: si `npm ci` con un `.npmrc` que cambia el registro reescribe los `resolved` del lock (afectaría a
  `produccionSoloHablaConElRegistroDeNpm`).

## Lo que está bien (breve)
- Sin ejecución de procesos ni shell con entrada del consumidor; sin secretos en árbol ni historial.
- Los candados que pueden quedar mudos ante lo vacío ya fuerzan una aserción (`Seeders…:119`, `Pwa…:255-267`).
- `NingunResourceSinAutorizacion` pregunta a `Gate::getPolicyFor()` (lo que Filament consulta) y no al nombre del archivo.
- `ProxiesDeConfianza` incluye una prueba de comportamiento real (cabecera falsificada), no solo de forma.
- `CookieDeRecordarInerte` construye el nombre y el valor de la cookie desde el guard, no a mano, y prueba la migración
  que invalida testigos viejos.
- `GuardaDeCredencialesDePlantilla` mira `installed.json` (lo instalado) y no solo el `composer.json`.
- CI con `permissions: contents: read` y PR de forks fuera del hardware propio.
