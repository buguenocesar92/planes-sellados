# Auditoría hefesto-scaffold (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `a62d497a` (2026-11-28) · Stack: Laravel 13, Filament 5, Livewire 4, PHP 8.4 (+ presets Go/Rust/Python/Astro/Inertia) · Qué hace el repo: molde («base única») del que se generan los sistemas Hefesto y municipales · Toca: auth sí / cobro no en esta rama (no hay código de pagos ni organizaciones en `app/`) / datos personales sí (`personas`, `users`, ARCOP)
Worktree: `~/ai-worktrees/auditoria-20261201/hefesto-scaffold`

## Seguridad

Alcance leído (seguridad): `bootstrap/app.php`, `routes/{web,api,sitio}.php`, todos los middleware de `app/Http/Middleware`, `config/{headless,proxies,mfa,despliegue}.php`, `AppServiceProvider` (middleware persistente, proxies), `AdminPanelProvider` (middleware del panel), `Ingresar` (login), `VerificarMfa`, `User`, `Persona` + migración, `HeadlessApiToken`, `AutoFilamentApiController`, `FilamentResourceInspector`, `CmsRebuildWebhookController`, `CmsWebhookSignature`, `CloudflareGitRebuilder`, `OnboardingController`, `UserPolicy`, `UserResource` (roles), `RolePolicy` (paquete compartido), `Geocoder`, `docker-compose.prod.yml`.
Además: `CodigoDeRescate`, `RolePolicy` del paquete `hefesto/laravel-shared` (leído del `vendor` del checkout principal), `ArranqueDeProduccion`, `ProxiesDeConfianza`, `TrustedNetwork`, `config/session.php`, `.env.example`, preset `inertia-react` (`routes/consola.php`, controladores de consola), preset `mvp-supabase` (`001_init.sql`, RLS), `gateway-go` (`auth/tenant.go`, `auth/hmac.go`, `server/server.go` en el tramo de tenant/Bearer/HMAC), llamadas a procesos en `generador/` (grep) y un barrido de patrones de secretos en el árbol y en el historial de `origin/develop`.
No se leyó (seguridad): el resto de presets (`terreno`, `python-fastapi` salvo grep, `rust-wasm`, `polars`, `aegis-control-plane`, `astro-react` salvo doc); `data-py/hefesto_crud` más allá de la firma del repositorio y de cómo el factory deriva `scope`; `core-rs`; `packages/*`; casi todo `generador/`; el paquete ARCOP (`PanelArcopPlugin`/`BuscadorDePersonas`); las páginas Filament `Respaldos` y `SaludDelSistema`; `ProvisionEnvironment`; `ManageHeadlessTokenCommand`; `agent-harness`; `tools/`. No hay features con LLM en `app/` ni en `generador/`: el grep de anthropic/openai/llm/gemini/deepseek no devuelve código.
Nota: el encargo mencionaba organizaciones y cobro, pero en `origin/develop` no hay código de cobro y el único aislamiento por organización (RLS) es el preset `mvp-supabase`. Si esa funcionalidad vive en otra rama (cadena MVP→producción, freemium), quedó fuera de esta auditoría.

Valoración general: es el repositorio más endurecido del ecosistema que he visto: lista blanca por omisión en la Headless API, proxies de confianza fail-closed, MFA persistente en Livewire, cookie `__Host-`, arranque que se niega a subir mal configurado en producción, HMAC con `hash_equals` y anti-replay. Los hallazgos son de capa fina y casi todos requieren credenciales.

### [MEDIA] S1 La frontera VPN del backoffice solo cubre las rutas de Filament; Livewire, `/verificar-mfa`, `/api/onboarding/*` y la consola Inertia quedan alcanzables fuera de la VPN
- Categoría: seguridad
- Dónde:
  - `app/Providers/Filament/AdminPanelProvider.php:211-212`: `EnsureVpnOrTunnelAccess::class.':admin'` va en `->middleware([...])` con `isPersistent` por omisión (`false`), así que Filament no lo registra como middleware persistente de Livewire.
  - `app/Providers/AppServiceProvider.php:241-266`: la lista persistente (`TwoFactorAuthentication`, `AcotarVidaDeSesion`, `SinCacheParaAutenticados`) y los middleware de subida temporal y previsualización (`throttle`, `auth`, `mfa`) no incluyen la frontera VPN. El endpoint de actualización de Livewire se monta con `['web', RequireLivewireHeaders]` (vendor `livewire/.../HandleRequests.php:30`).
  - `routes/web.php:74` (`/verificar-mfa`), `routes/api.php:25` (`/api/onboarding/*`) y `presets/inertia-react/archivos/routes/consola.php:158-169` (`/consola`, que sirve la bitácora completa y el recuento de cuentas): ninguno lleva `vpn.admin`/`EnsureVpnOrTunnelAccess:admin`.
  - `config/despliegue.php:13` usa `HEFESTO_ROL=completo` por omisión, y `docker-compose.prod.yml` no fija `HEFESTO_ROL`, así que en ese modo de despliegue `FronteraDeRol` no separa nada y la única barrera de red es ese middleware. En `docker-compose.endurecido.yml` (`rol: backoffice`) el impacto depende de que el ingress del backoffice solo escuche por Tailscale.
- Vector: alguien con una cookie de sesión válida y ya verificada con MFA (robada de un equipo compartido, de un respaldo o de un navegador sincronizado) la usa desde Internet. Con `GET /admin` recibe 403 por la frontera, pero con un snapshot de Livewire capturado en la misma sesión puede ejecutar acciones del panel (editar, borrar, subir archivos) por `POST /livewire-*/update`. También puede leer `/consola/eventos` completo en los proyectos con preset `inertia-react`. Era justo el escenario que la VPN debía cortar como defensa en profundidad.
- Test que lo reproduce (Pest, `tests/Feature/FronteraVpnCubreLivewireTest.php`):
  ```php
  use App\Http\Middleware\EnsureVpnOrTunnelAccess;
  use Livewire\Livewire;

  it('declara la frontera VPN como middleware persistente de Livewire', function () {
      config(['headless.vpn_only_admin' => true]);
      expect(collect(Livewire::getPersistentMiddleware())
          ->contains(fn ($m) => str_starts_with($m, EnsureVpnOrTunnelAccess::class)))->toBeTrue();
  });

  it('niega /verificar-mfa y /api/onboarding a una IP fuera de la VPN', function () {
      config(['headless.vpn_only_admin' => true, 'mfa.enabled' => true]);
      $u = \App\Models\User::factory()->create();
      $this->actingAs($u)->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
          ->get('/verificar-mfa')->assertForbidden();
      $this->actingAs($u)->withSession(['auth.two_factor_verified' => true])
          ->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
          ->getJson('/api/onboarding/tour')->assertForbidden();
  });
  ```
  Hoy el primero falla porque la frontera no está en la lista, y el segundo falla porque las respuestas son 200/302.
- Arreglo sugerido: `->middleware([...], isPersistent: true)` solo para `EnsureVpnOrTunnelAccess:admin` (o agregarlo a `Livewire::addPersistentMiddleware` y a los middleware de subida y previsualización), y `vpn.admin` en `/verificar-mfa`, `/api/onboarding/*` y el grupo `/consola` del preset.

### [MEDIA] S2 El OTP del segundo factor se puede forzar por fuerza bruta sin límite total: 5 intentos/min sostenidos y el código no se invalida al fallar
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:233-260` (limitador `mfa:{id}`, 5 intentos con decaimiento de 60 s, sin tope acumulado ni bloqueo); `:75-77` + `:117` (el código vigente se reutiliza durante 10 min, `:19`); `:133` (espacio de 900 000 códigos).
- Vector: alguien con la contraseña de un funcionario, sin su correo, deja un script que envía 5 códigos por minuto de forma indefinida. Eso son 7 200 intentos al día, cerca de un 0,8 % diario de acertar, que se acumula a ~21 % en un mes. Nada lo corta y nada avisa: el limitador se reinicia cada 60 s y el código no se anula tras N fallos. Salta el MFA en la cuenta atacada.
- Test que lo reproduce:
  ```php
  it('anula el código tras 10 fallos acumulados', function () {
      config(['mfa.enabled' => true]);
      $u = \App\Models\User::factory()->create();
      $this->actingAs($u);
      $c = Livewire::test(\App\Livewire\VerificarMfa::class);
      $bueno = $u->fresh()->two_factor_code;
      foreach (range(1, 10) as $i) {
          $this->travel(61)->seconds();
          $c->set('code', $bueno === '000000' ? '111111' : '000000')->call('verificar');
      }
      $this->travel(61)->seconds();
      $c->set('code', $bueno)->call('verificar');
      expect(session('auth.two_factor_verified'))->not->toBeTrue(); // hoy: true
  });
  ```
- Arreglo sugerido: un contador por usuario de ventana larga (p. ej. 10 fallos en 1 h) que anule `two_factor_code`, obligue a pedir uno nuevo y deje constancia en `activity()`. Guardar el código hasheado (ver S4).

### [MEDIA] S3 RLS del preset `mvp-supabase`: quien sale de una organización sigue leyendo y borrando los registros que creó en ella
- Categoría: seguridad (aislamiento por organización)
- Dónde: `presets/mvp-supabase/archivos/database/migrations/001_init.sql:51-52` (`records_select_member`: `owner_id = auth.uid() OR is_org_member(...)`) y `:63-65` (`records_delete_owner`: `using (owner_id = auth.uid())` sin exigir membresía).
- Vector: un exempleado o un cliente expulsado de la organización X conserva su sesión de Supabase (o crea una nueva con su cuenta, que sigue existiendo). Con el cliente JS consulta `records` y obtiene todo lo que creó en X, incluido el `body` y lo que otros hayan editado después. Además puede borrarlo con `delete().eq('organization_id', X)`. Cruza el límite de la organización.
- Test que lo reproduce (pgTAP contra Supabase local):
  ```sql
  -- como service_role: org X, usuario U miembro, U crea un record; luego se borra su membresía
  delete from organization_memberships where organization_id = :x and user_id = :u;
  set local role authenticated; set local request.jwt.claims = '{"sub":":u"}';
  select is((select count(*) from records where organization_id = :x), 0::bigint, 'ex miembro no ve registros'); -- hoy: 1
  select is((with d as (delete from records where organization_id = :x returning 1) select count(*) from d), 0::bigint, 'ex miembro no borra'); -- hoy: 1
  ```
- Arreglo sugerido: exigir `public.is_org_member(organization_id)` siempre: `is_org_member(...)` para leer y `owner_id = auth.uid() and is_org_member(...)` para actualizar y borrar.

### [BAJA] S4 `two_factor_code` en `$fillable` y en texto plano en la base
- Categoría: seguridad
- Dónde: `app/Models/User.php:107-108` (`two_factor_code` y `two_factor_expires_at` son asignables en masa) y `:118-124` (sin cast `hashed`/`encrypted`).
- Vector: (a) cualquier código futuro de un sistema derivado que haga `$user->fill($request->validated())` o `User::create($request->all())` deja fijar un OTP conocido y su vigencia, con lo que salta el MFA; el molde lo hereda a todos los proyectos. (b) Quien lea la tabla `users` (respaldo filtrado, réplica, consulta de soporte) tiene los OTP vigentes en claro.
- Test que lo reproduce:
  ```php
  it('no permite asignar el OTP en masa', function () {
      $u = new \App\Models\User;
      $u->fill(['two_factor_code' => '123456', 'two_factor_expires_at' => now()->addHour()]);
      expect($u->two_factor_code)->toBeNull(); // hoy: '123456'
  });
  ```
- Arreglo sugerido: sacarlos de `$fillable` (ya se asignan por propiedad en `VerificarMfa` y `CodigoDeRescate`) y guardar `hash('sha256', $codigo)` comparando con `hash_equals`.

### [BAJA] S5 La bandera `auth.two_factor_verified` no está atada al usuario
- Categoría: seguridad
- Dónde: `app/Http/Middleware/TwoFactorAuthentication.php:42`; `app/Livewire/VerificarMfa.php:63,249`. Es un booleano en sesión sin `user_id`, y `Auth::login` migra la sesión conservando sus datos.
- Vector: hoy no encontré un camino explotable, porque logout, `AcotarVidaDeSesion` y `AuthenticateSession` invalidan la sesión. Pero un cambio de cuenta dentro de la misma sesión (impersonación, «entrar como», un login de otro guard en un sistema derivado) heredaría el MFA ya verificado de la cuenta anterior.
- Test que lo reproduce:
  ```php
  it('no hereda el MFA verificado al cambiar de cuenta en la misma sesión', function () {
      config(['mfa.enabled' => true]);
      [$a, $b] = \App\Models\User::factory()->count(2)->create();
      $this->actingAs($a)->withSession(['auth.two_factor_verified' => true]);
      \Illuminate\Support\Facades\Auth::login($b);
      $this->get('/api/onboarding/tour')->assertRedirect(route('mfa.verify')); // hoy: 200
  });
  ```
- Arreglo sugerido: guardar `auth.two_factor_verified = $user->getAuthIdentifier()` y compararlo con el usuario actual; limpiar la clave en el evento `Login`.

### [BAJA] S6 Escritura de la Headless API sin validación: el token `write:cms` fija cualquier atributo `$fillable`
- Categoría: seguridad
- Dónde: `app/Http/Controllers/Api/V1/AutoFilamentApiController.php`, `store()` y `update()` (`$request->only($fillable)` y luego `create`/`fill` sin reglas); el grupo `/api/v1` de `routes/api.php` no tiene `throttle`.
- Vector: un token de servicio con `write:cms` (por ejemplo, el de un CMS externo comprometido) en un recurso declarado en `HEFESTO_HEADLESS_WRITABLE_RESOURCES` puede escribir columnas de publicación, dueño o estado que el formulario de Filament validaría o no mostraría, y tipos arbitrarios. Además, nada limita escrituras masivas.
- Test que lo reproduce:
  ```php
  it('rechaza un payload inválido en la escritura headless', function () {
      // recurso de prueba escribible con 'titulo' requerido string max:200
      $this->withToken($tokenEscritura)
          ->postJson('/api/v1/resources/noticias', ['titulo' => str_repeat('x', 5000)])
          ->assertUnprocessable(); // hoy: 201
  });
  ```
- Arreglo sugerido: exigir que el modelo escribible implemente un contrato `headlessRules()` (o reutilizar las reglas del form de Filament) y rechazar la escritura si no lo hace; poner `throttle` por token al grupo.

### [BAJA] S7 `RolePolicy`: quien tiene `update_role` se otorga cualquier permiso a sí mismo, y `delete_role` puede borrar `super_admin`
- Categoría: seguridad (escalada dentro del panel)
- Dónde: `vendor/hefesto/laravel-shared/src/Auditoria/RolePolicy.php` (`update`/`delete` solo miran el permiso, sin excluir el rol propio ni `super_admin`), usado por `app/Policies/RolePolicy.php`. Contrasta con `UserPolicy::update` y `UserResource`, que sí protegen `super_admin` y la cuenta propia.
- Vector: un rol delegado con `update_role` (por ejemplo, una jefatura a la que se le encarga dar permisos) edita su propio rol en Shield y marca todos los permisos. Resultado: hace todo lo que hace `super_admin` salvo el `Gate::before`, incluido gestionar tokens headless y la bitácora.
- Test que lo reproduce:
  ```php
  it('no deja editar el rol propio ni borrar super_admin a un rol delegado', function () {
      $rol = Role::create(['name' => 'jefatura']);
      $rol->givePermissionTo(['update_role', 'delete_role']);
      $u = User::factory()->create()->assignRole($rol);
      expect($u->can('update', $rol))->toBeFalse()                                  // hoy: true
          ->and($u->can('delete', Role::findByName('super_admin')))->toBeFalse();   // hoy: true
  });
  ```
- Arreglo sugerido: en la policy compartida, devolver `false` para el rol `super_admin` y para los roles que la persona tiene, salvo que sea `super_admin`. Hay que confirmar que la versión del paquete en `composer.lock` de develop coincide con la del vendor que se leyó.

### [BAJA] S8 Datos personales de `personas` en claro (RUT, teléfono, correo, dirección, fecha de nacimiento)
- Categoría: seguridad / Ley 21.719
- Dónde: `database/migrations/2026_08_18_120000_create_personas_table.php:64-107`; `app/Models/Persona.php` (sin casts cifrados).
- Vector: una filtración de la base o de un respaldo expone el padrón completo de personas atendidas. La decisión de indexar `nro_documento_norm`/`telefono_norm` impide un cifrado no determinista directo.
- Test que lo reproduce: `expect(DB::table('personas')->value('nro_documento'))->not->toBe($persona->nro_documento);` hoy falla porque el valor está igual en la base.
- Arreglo sugerido: cifrar `nro_documento`, `telefono`, `email`, `direccion` y `fecha_nacimiento` (`EncryptedSeguro`) y mantener columnas `*_norm` como HMAC con clave propia (blind index) para buscar.

### [BAJA] S9 Endurecimientos menores
- `app/Console/Commands/CodigoDeRescate.php`: entrega un OTP vigente sin dejar rastro en `activity()`. Un operador con shell puede saltar el MFA de cualquiera sin que quede registrado. Arreglo: `activity('seguridad')->performedOn($usuario)->log('código de rescate emitido')`. Test: tras `artisan panel:codigo-de-rescate`, `Activity::where('description','código de rescate emitido')->exists()` debe ser `true` (hoy `false`).
- `app/Http/Controllers/OnboardingController.php` `reset()`: un permiso de lectura (`view_any_onboarding::tour`) habilita borrar el progreso de otra cuenta. El impacto es mínimo; conviene usar un permiso de escritura.
- `app/Models/HeadlessApiToken.php` `issue()`: los tokens nacen sin vencimiento (`expires_at` nulo) por omisión. Conviene un vencimiento por omisión en `hefesto:api-token`.

### Por confirmar (seguridad)
- **gateway-go, tenant con Bearer o HMAC v1**: `internal/server/server.go:141-163` toma `X-Hefesto-Tenant` del cliente y lo reenvía. Solo la firma v2 lo incluye en el material firmado (`auth/hmac.go:94-104`, `:182-256`); con Bearer estático o v1, el portador del secreto elige cualquier tenant. Es aceptable si esos secretos solo los tienen servicios propios de un único tenant (o se usa `FixedTenant`). Hay que confirmarlo en cada proyecto que active el gateway con más de un tenant.
- **Snapshot de Livewire del login reutilizable fuera de la VPN** (variante de S1): el snapshot de `Ingresar` no es por usuario. Quien lo haya capturado alguna vez desde la VPN podría llamar `authenticate` por `/livewire-*/update` desde Internet. No lo verifiqué ejecutando; el limitador por cuenta y por origen de `Ingresar` sigue aplicando.
- **`ArranqueDeProduccion::comprobar()`** retorna sin comprobar nada si `APP_KEY` está vacío. Laravel fallará igual al cifrar cookies, pero conviene confirmar que ningún proceso de arranque (`migrate`, worker) corre en producción con esos chequeos saltados.

### Lo que está bien (seguridad, breve)
- Headless API con **lista blanca vacía por omisión** (`allowed_resources => []`), exclusión de `usuarios`/`auditoria`/`headless-api-tokens` por alias, atributos sensibles filtrados al serializar, filtros solo sobre campos declarados, y tokens hasheados con SHA-256 y búsqueda por hash, con IP permitida y habilidades.
- Webhook CMS con HMAC sobre `timestamp.event_id.body`, `hash_equals`, ventana de tolerancia, idempotencia por `event_id` (`firstOrCreate`) y outbox que no guarda el body. Destinos de salida (GitHub/Cloudflare) fijados por configuración: sin SSRF.
- Proxies de confianza fail-closed, sin `X-Forwarded-Host`/`Port`, y rechazo de comodines en producción. Bearer y Cloudflare service token comparados con `hash_equals`.
- MFA en la lista persistente de Livewire y en subida/previsualización; `AuthenticateSession` en todo el grupo `web`; «Recordarme» anulado; sesión acotada a 12 h; cookie `__Host-` y `secure` exigidas en producción; `MFA_ENABLED`/`MFA_SHOW_CODE` comprobados al arrancar.
- Login con límite por cuenta y por origen (huella de la IP); recuperación de contraseña de Filament con enlace firmado.
- `UserResource`/`UserPolicy` impiden repartir o tocar `super_admin` sin tenerlo y editarse a sí mismo.
- `generador/` invoca procesos siempre con arreglos (`new Process([...])`), sin shell. `Geocoder` va a hosts fijos y no sale si no hay contacto declarado.
- Sin secretos en el árbol ni en el historial de `origin/develop` (barrido de `ghp_`, `github_pat_`, `AKIA`, claves privadas y `APP_KEY=base64:`); `.env.example` sin valores reales.

<!-- Secciones Accesibilidad y Rendimiento: agente a11y/rendimiento. Si reescribes el archivo, consérvalas. -->

## Accesibilidad

Alcance leído (a11y): `resources/views/**` (landing `sitio/`, `components/sitio/*`, `components/imagen`, `layouts/app`,
`livewire/verificar-mfa`, `filament/widgets/*`, `filament/pages/{respaldos,salud-del-sistema}`, `onboarding/scripts`),
`resources/css/{app,sitio}.css`, `public/css/panel.css` (hasta l. 400), `resources/js/{app,panel,tour}.js`, preset
`inertia-react` (`Modal`, `Tabla`, `Campo`, `Boton`, `SelectorDeTema`, `Eventos`, `consola.blade.php`, tokens de
`consola.css`), preset `astro-react` (`index.astro`, `ResourceExplorer.tsx`, `Reveal.tsx`). Verificación de las variables
de color de Filament contra `vendor/` del checkout principal (misma versión 5.x del lock).
**Todo por lectura de código: nada se verificó en navegador** (ni contraste por píxel, ni recorrido con teclado).
No se leyó (a11y): `packages/hefesto-astro-ui`, `packages/hefesto-mobile-ui`, el tema de `hefesto/laravel-ui` en vendor,
`public/js/onboarding.js`, `public/css/onboarding.css`, `filament/pages/componentes.blade.php` completo, `Marco.tsx`,
`BaseLayout.astro`, `design-system.css`, plantillas de correo, formularios de los Resources de Filament.

### [MEDIA] A11Y-1 El aviso «urgente» del escritorio no se ve ni se lee: solo color, y el color no se pinta
- Categoría: accesibilidad
- Dónde: `resources/views/filament/widgets/requiere-tu-atencion.blade.php:40-46` (el comentario dice «junto al punto va
  la palabra», pero no se imprime ninguna palabra; el punto es `aria-hidden`) · `public/css/panel.css:91`
  (`background: rgb(var(--danger-500))`) · en Filament 5 `--danger-500` vale `oklch(...)`
  (`vendor/filament/support/src/Colors/Color.php:50`, `ColorManager.php:186`), así que `rgb(oklch(...))` es inválido y el
  navegador descarta la declaración: el punto queda transparente.
- Vector: cualquier usuario del panel (vidente o con lector de pantalla) no puede distinguir un aviso urgente de uno normal;
  incumple WCAG 1.4.1 (uso del color) y 1.3.1 (información y relaciones). El propio `panel.css:163-168` documenta la trampa
  de `rgb(var(--…))`, pero quedó sin aplicar a las clases `pb-*`.
- Test que lo reproduce (Pest, render del widget con una fuente de avisos falsa):
  ```php
  it('anuncia en texto que un aviso es urgente', function () {
      app(RegistroDeFuentes::class)->registrar(FuenteFalsaConUnAvisoUrgente::class);
      actingAs(User::factory()->administrador()->create());
      Livewire::test(RequiereTuAtencion::class)
          ->assertSeeText('Urgente'); // hoy falla: solo hay un <span aria-hidden> vacío
  });
  ```
  y en Playwright: `expect(await page.locator('.pb-punto--urgente').evaluate(e => getComputedStyle(e).backgroundColor)).not.toBe('rgba(0, 0, 0, 0)')`.
- Arreglo sugerido: imprimir «Urgente» (badge de Filament con color `danger`) y cambiar los `rgb(var(--x))` por `var(--x)`.

### [BAJA] A11Y-2 Todas las reglas `rgb(var(--…))` de `panel.css` son letra muerta en Filament 5
- Categoría: accesibilidad
- Dónde: `public/css/panel.css:68, 78, 88-91, 94-99, 102, 104-105, 107-112` (mismo origen que A11Y-1).
- Vector: los puntos de estado de «Estado del sistema» quedan invisibles (la palabra sí sale, así que no rompe 1.4.1), y la
  caja de error `.pb-error` pierde fondo y color rojo: el error se lee como texto normal. Los textos heredan el color del
  tema, por lo que no se detectó una caída de contraste, pero los tonos `success/warning/danger` medidos nunca se aplican.
- Test que lo reproduce: Playwright en `/admin` con `huboError` forzado:
  `expect(getComputedStyle(document.querySelector('.pb-error')).backgroundColor).not.toBe('rgba(0, 0, 0, 0)')`.
- Arreglo sugerido: `var(--danger-50)` etc. sin `rgb()`; añadir al test de CSS existente un grep que prohíba `rgb(var(--`.

### [MEDIA] A11Y-3 MFA: el error del código no se asocia al campo ni se anuncia
- Categoría: accesibilidad
- Dónde: `resources/views/livewire/verificar-mfa.blade.php:172-175` (input sin `aria-invalid` ni `aria-describedby`; el
  `<div class="error-message">` no tiene `role="alert"` ni región viva).
- Vector: quien usa lector de pantalla escribe un código errado, pulsa «Verificar» y no oye nada: Livewire re-renderiza
  en silencio y el foco sigue en el botón. Incumple 3.3.1 (identificación del error, en la práctica) y 4.1.3 (mensajes de
  estado). Es la pantalla que bloquea el acceso al panel entero.
- Test que lo reproduce:
  ```php
  it('marca el código inválido y lo enlaza al mensaje', function () {
      $u = User::factory()->create(); actingAs($u);
      Livewire::test(VerificarMfa::class)->set('code', '000000')->call('verificar')
          ->assertSeeHtml('aria-invalid="true"')
          ->assertSeeHtml('aria-describedby="code-error"')
          ->assertSeeHtml('id="code-error"');
  });
  ```
- Arreglo sugerido: `aria-invalid`/`aria-describedby` condicionados a `$errors->has('code')` y `role="alert"` en el mensaje
  (el componente `Campo.tsx` de la consola ya lo hace bien: copiar el patrón).

### [BAJA] A11Y-4 MFA: título de página «Seguridad» y sin `<h1>`
- Categoría: accesibilidad
- Dónde: `resources/views/layouts/app.blade.php:6` (`$title ?? 'Seguridad'`, resto del sistema municipal) ·
  `app/Livewire/VerificarMfa.php:297` (no pasa `->title()`) · `verificar-mfa.blade.php:134` (`<h2>` como único encabezado).
- Vector: la pestaña y el lector anuncian «Seguridad» en un sistema Hefesto cualquiera (2.4.2 Titulado de páginas) y la
  página no tiene encabezado de nivel 1 (1.3.1, buena práctica). Además arrastra nombre de otro sistema a Hefesto.
- Test que lo reproduce: `actingAs($u)->get('/verificar-mfa')->assertSee('<title>Verificación en dos pasos', false);`
- Arreglo sugerido: `->title('Verificación en dos pasos · '.config('app.name'))` y `<h1>` en la tarjeta.

### [BAJA] A11Y-5 MFA y widgets: foco perdido al deshabilitar, foco del input débil y movimiento sin `reduced-motion`
- Categoría: accesibilidad
- Dónde: `verificar-mfa.blade.php:178` (`wire:loading.attr="disabled"` en «Verificar Código»: el mismo defecto que el propio
  archivo corrige en «Enviar otro código», l. 185-187) · `actividad-reciente.blade.php:21`,
  `requiere-tu-atencion.blade.php:23,62` (mismo patrón en «Reintentar»/«resolver») · `verificar-mfa.blade.php:55-61`
  (`outline: none`; el anillo `box-shadow` mide ~1,55:1 según el comentario de l. 105-107; queda solo el cambio de color del
  borde de 1,5 px) · `verificar-mfa.blade.php:56,78,80-83` (`transition: all` y `translateY` en hover sin
  `prefers-reduced-motion`).
- Vector: usuario de teclado que activa el botón con clic/Enter sobre el botón pierde el foco al `<body>`; foco del campo
  OTP poco perceptible (2.4.7 probablemente cumple por el borde, 2.4.13 no).
- Test que lo reproduce: Playwright: `await page.getByRole('button',{name:'Verificar Código'}).press('Enter'); await expect(page.locator(':focus')).not.toHaveCount(0)` tras el re-render.
- Arreglo sugerido: `wire:loading.attr="aria-disabled"` + `aria-busy`; `outline: 3px solid #38bdf8` en `:focus-visible` del
  input; envolver transiciones en `@media (prefers-reduced-motion: no-preference)`.

### [BAJA] A11Y-6 Hora exacta del movimiento solo en `title`
- Categoría: accesibilidad
- Dónde: `resources/views/filament/widgets/movimiento-reciente.blade.php:33-36`.
- Vector: el dato que el comentario declara necesario para reconstruir un incidente solo aparece en hover con ratón; no es
  accesible por teclado ni táctil, y los lectores no siempre leen `title`.
- Test que lo reproduce: `Livewire::test(MovimientoReciente::class)->assertSeeHtml('<time datetime=');`
- Arreglo sugerido: `<time datetime="{{ iso }}">{{ cuando }}<span class="sr-only"> ({{ fecha }})</span></time>`.

### [BAJA] A11Y-7 Explorador de la landing Astro filtra sin anunciar resultados
- Categoría: accesibilidad
- Dónde: `presets/astro-react/archivos/frontend-astro/src/components/react/ResourceExplorer.tsx:87-138`.
- Vector: con lector de pantalla, escribir en «Buscar término» cambia la grilla sin aviso (4.1.3). La consola Inertia sí lo
  resuelve (`presets/inertia-react/.../pages/Eventos.tsx:111-119`, región `aria-live`).
- Test que lo reproduce (vitest + Testing Library):
  `render(<ResourceExplorer .../>); await user.type(screen.getByLabelText(/buscar término/i),'zzz'); expect(screen.getByRole('status')).toHaveTextContent(/0/);`
- Arreglo sugerido: `<p role="status">` con «N de M registros».

### [BAJA] A11Y-8 Regla latente de migas de pan que pintaría gris claro sobre fondo claro
- Categoría: accesibilidad
- Dónde: `public/css/panel.css:173-176`: el segundo selector `.fi-breadcrumbs-item-label[data-current]` no lleva `.dark`, y
  asigna `#e4e4e7` también en modo claro (~1,2:1). Hoy lo tapa la regla más específica de l. 17-21; si esa se borra (el
  comentario la llama «parche temporal»), la miga actual queda ilegible.
- Test que lo reproduce: test de CSS que falle si existe un selector `[data-current]` con `#e4e4e7` sin `.dark`.
- Arreglo sugerido: borrar el bloque duplicado 155-176 (ya cubierto por 17-32).

## Rendimiento

Alcance leído (rendimiento): widgets del escritorio y sus clases PHP, `SaludDelSistema`/`Respaldos` (consultas), Resources de
Filament (columnas), migración de `activity_log`, `routes/console.php` (poda), `VerificarMfa`, notificaciones de auth,
`AutoFilamentApiController` + `FilamentResourceInspector`, `PortadaController`, `EventosController`, `app.tsx` de la
consola (carga de páginas), `index.astro` + `hefesto-api.ts`, `vite.config.js`, `package.json`.
No se midió nada (sin servidor ni build): las cifras citadas son las del propio repo.

### [MEDIA] PERF-1 El escritorio desvanece las tarjetas desde opacidad 0 por CSS, justo lo que el JS evitó por LCP
- Categoría: rendimiento
- Dónde: `public/css/panel.css:119-129` (`.fi-wi > * { animation: pb-entrada … }` con `from { opacity: 0 }`; `.fi-wi` es el
  contenedor de widgets de Filament, `vendor/filament/widgets/resources/views/components/widgets.blade.php:19`) frente a
  `resources/js/panel.js:39-60`, que documenta que animar opacidad costaba **+536 ms de LCP (1424 vs 1088 ms)** y por eso
  anima solo `y`. Las dos animaciones corren a la vez sobre los mismos nodos (CSS en el hijo de `.fi-wi`, Motion en
  `.fi-wi-widget`).
- Vector: cada carga del escritorio paga el retraso de LCP que el equipo ya midió y quiso eliminar; doble trabajo de
  composición en cada entrada.
- Test que lo reproduce (Playwright, presupuesto que ya usa el repo):
  `const anim = await page.locator('.fi-wi > *').first().evaluate(e => getComputedStyle(e).animationName); expect(anim).toBe('none');`
  o medir LCP de `/admin` con `PerformanceObserver` y exigir < 1100 ms.
- Arreglo sugerido: borrar el bloque CSS 114-129 (la entrada ya la hace `panel.js`) o quitar `opacity` del keyframe.

### [MEDIA] PERF-2 Correo de MFA y de restablecimiento se envían dentro de la petición (SMTP síncrono)
- Categoría: rendimiento
- Dónde: `app/Notifications/SystemNotification.php:12` (no implementa `ShouldQueue`) ·
  `app/Notifications/Auth/MfaCodeNotification.php:12` y `RestablecerContrasenaNotification.php:17` (heredan sin
  `ShouldQueue`; `BienvenidaUsuarioNotification` sí la implementa) · disparo en `app/Livewire/VerificarMfa.php:148` (al montar
  y en «Enviar otro código») y `app/Models/User.php:57`. `.env.example:141` ya trae `QUEUE_CONNECTION=redis`.
- Vector: cada ingreso espera el diálogo SMTP completo antes de pintar `/verificar-mfa` (1-5 s típicos; minutos si el relé
  cuelga hasta el timeout), y el clic en «Enviar otro código» bloquea el hilo de Livewire (INP). En restablecimiento, la
  diferencia de tiempo entre correo existente/inexistente además permite enumerar cuentas (aviso para la sección de
  seguridad).
- Test que lo reproduce:
  ```php
  it('encola los correos de autenticación', function (string $clase) {
      expect(is_subclass_of($clase, ShouldQueue::class))->toBeTrue();
  })->with([MfaCodeNotification::class, RestablecerContrasenaNotification::class]);
  ```
- Arreglo sugerido: `implements ShouldQueue` + `afterCommit()` en una cola de prioridad alta (`->onQueue('auth')`) con
  Horizon atendiéndola primero.

### [MEDIA] PERF-3 La portada Astro serializa el catálogo completo en las props de una isla `client:load`
- Categoría: rendimiento
- Dónde: `presets/astro-react/archivos/frontend-astro/src/pages/index.astro:8-11, 40-44` · `src/lib/hefesto-api.ts:119-143`
  (recorre todas las páginas de 200 de cada recurso).
- Vector: cada registro publicado de cada recurso, con todos sus atributos, viaja en el HTML de la portada y se hidrata al
  cargar: el peso de la página y el tiempo de hidratación crecen linealmente con el contenido (LCP/INP en móvil). Con unos
  miles de registros la portada pesa megas.
- Test que lo reproduce: fixture de 5.000 registros para `getResourceRecords` + `scripts/check-performance-budget.mjs`
  exigiendo `dist/index.html` < 100 kB (hoy crece sin tope).
- Arreglo sugerido: pasar solo los primeros N por recurso, `client:visible`/`client:idle`, y buscar contra un índice JSON
  estático pedido bajo demanda.

### [BAJA] PERF-4 `activity_log` sin índice en `created_at` para el gráfico del escritorio
- Categoría: rendimiento
- Dónde: `database/migrations/2026_06_02_124830_create_activity_log_table.php:11-22` (solo índices de morphs y `log_name`) ·
  `app/Filament/Widgets/ActividadReciente.php:56-65` (`WHERE created_at >= ? GROUP BY DATE(created_at)`).
- Vector: barrido completo de la bitácora cada 10 min y en cada «Reintentar» (`:108` olvida la caché). Lo amortigua la poda
  `activitylog:clean` (`routes/console.php:75`), por eso es BAJA.
- Test que lo reproduce: `expect(collect(Schema::getIndexes('activity_log'))->pluck('columns')->flatten())->toContain('created_at');`
- Arreglo sugerido: migración que agregue `index('created_at')`.

### [BAJA] PERF-5 Onboarding: observador de mutaciones permanente y scripts en cada página del panel
- Categoría: rendimiento
- Dónde: `resources/views/onboarding/scripts.blade.php:25-37` (`MutationObserver` sobre `document.body` con `subtree:true`
  que hace `querySelectorAll` en cada mutación, toda la sesión SPA, incluido cada morph de Livewire) · `:4` (driver.js por
  Vite en cada página aunque no haya recorrido pendiente) · `:18` (`onboarding.js?v=1`: versión fija, tras un despliegue el
  navegador puede seguir con el JS viejo).
- Vector: trabajo extra en el hilo principal en cada interacción del panel (INP); caché obsoleta tras deploy.
- Test que lo reproduce: Playwright: contar llamadas al callback (`page.exposeFunction`) durante 20 clics de tabla; o test
  Blade que exija que el `src` de `onboarding.js` use `AssetVersionado::url`.
- Arreglo sugerido: observar solo mientras el recorrido está activo y desconectar al terminar; versionar con
  `AssetVersionado` como `panel.css`.

### [BAJA] PERF-6 `/api/v1/schema` sin caché: 2 consultas por recurso en cada llamada
- Categoría: rendimiento
- Dónde: `app/Http/Controllers/Api/V1/AutoFilamentApiController.php:36-61` (`count()` + `select … limit 500` por recurso);
  `:140-145` permite filtrar por cualquier campo expuesto, sin índice garantizado.
- Vector: con token headless, cada build/consulta recorre todas las tablas expuestas; filtros por columnas sin índice son
  barridos completos. Impacto acotado (consumidor de build, tope 200 por página).
- Test que lo reproduce: `DB::enableQueryLog(); getJson('/api/v1/schema', $auth); expect(count(DB::getQueryLog()))->toBeLessThan(3);`
- Arreglo sugerido: `Cache::remember` invalidado por el outbox de rebuild que ya existe.

## Por confirmar (accesibilidad y rendimiento)
- `resources/views/filament/pages/salud-del-sistema.blade.php:4-31` usa utilidades Tailwind (`grid`, `sm:grid-cols-2`,
  `flex`, `text-gray-950`…) en una página del panel sin `viteTheme`; `panel.css:37-42` afirma que el CSS compilado de
  Filament no trae utilidades sueltas («letra muerta»). Si es así, la página sale sin rejilla y con el título pegado a la
  insignia. Verificar en navegador.
- `presets/astro-react/.../Reveal.tsx:9`: con SSR `useReducedMotion()` no conoce la preferencia, así que el HTML sale con
  `opacity:0` hasta hidratar (contenido invisible sin JS y fundido aun con `reduce`). Hoy no se usa en ninguna página
  (solo definido): confirmar antes de adoptarlo.
- `ActivityResource.php:53`: búsqueda sobre `causer.name` (relación `morphTo`); confirmar que Filament 5 no lance error ni
  haga un `whereHas` costoso.

## Lo que está bien (accesibilidad y rendimiento)
- Landing Blade sin JS ni fuentes web, `ETag` sin nonce (`PortadaController`), enlace «Saltar al contenido», foco visible
  por token en claro y oscuro, objetivos `min-h-11` (44 px), `scroll-behavior` respetando `reduced-motion`.
- `<x-imagen>` obliga `width`/`height` + `aspect-ratio`, `fetchpriority="high"` en la prioritaria y `lazy` en el resto (CLS).
- `panel.js` respeta `prefers-reduced-motion`, evita animar opacidad en carga inicial y no duplica en `livewire:navigated`.
- Gráfico de actividad en SVG con tabla alternativa `sr-only`; estado del sistema con palabra además del punto.
- Consola Inertia: `<dialog>` nativo con devolución de foco y `Esc`, `Campo` con `aria-describedby` + `role="alert"`,
  `Boton` con `aria-disabled`/`aria-busy` en vez de `disabled`, `Tabla` con `caption`, `scope`, `aria-sort` y región
  desplazable enfocable, páginas cargadas bajo demanda (`import.meta.glob`), tema sin parpadeo.
- Consultas: `MovimientoReciente` y `EventosController` con eager loading y tope (10/100), API headless paginada (máx. 200),
  bitácora podada por `activitylog:clean`, conteo de actividad en caché 10 min.
