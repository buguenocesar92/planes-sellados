# Auditoría portafolio-backend (1-dic-2026)

Rama y commit auditados: el remoto `origin` (github.com/buguenocesar92/portafolio-backend) **no tiene ninguna rama publicada** (`git ls-remote` vacío), así que se auditó el HEAD local `feature/proyectos-y-entradas` @ `acd9575` (24 commits por delante de `develop` local `6ea8958`). Worktree: `~/ai-worktrees/auditoria-20261201/portafolio-backend`.
· Stack: Laravel 13 + Filament 5.12.2 + Livewire, PHP 8.4, Octane/FrankenPHP, spatie csp/activitylog/backup, filament-shield; generado desde hefesto-scaffold.
· Qué hace: CMS privado (panel tras VPN) donde se redactan casos, proyectos y entradas bilingües, y se exporta una instantánea JSON firmada con Ed25519 que consume el front `portafolio`.
· Toca: auth sí (panel con TOTP obligatorio + OTP por correo) / cobro no / datos personales sí, marginal (usuarios del panel; tabla `personas` del módulo ARCOP de fábrica, sin uso propio en este repo).

Alcance leído: `routes/*`, `bootstrap/app.php`, middleware `EnsureVpnOrTunnelAccess`, `TwoFactorAuthentication`, `TrustedNetwork`, `config/headless.php`, `config/mfa.php`, `config/contenido.php`, `config/filesystems.php`, `AutoFilamentApiController` (index/show/store/update/destroy), `CmsRebuildWebhookController` + `CmsWebhookSignature`, `HeadlessApiToken` + `HeadlessApiTokenResource` + `ListHeadlessApiTokens`, `VerificarMfa` (componente y vista), `Ingresar` (login) y `Login::authenticate` de Filament en vendor, `AdminPanelProvider`, `User`, `Persona`, `Caso`/`Proyecto`/`Entrada` + `EsContenidoBilingue`, `ExportadorDeInstantanea`, `FirmanteEd25519`, `ImportadorDeCasosMarkdown`, `ContenidoGenerarClave`, `Respaldos`, `OnboardingController`, `PortadaController`, migraciones de contenido/usuarios, `ServeFile` de Laravel en vendor. Gitleaks sobre las 26 confirmaciones del historial: sin secretos.
· No se leyó: `CloudflareGitRebuilder` y el outbox en detalle, `UserResource`/`GuardaDeRolAdministrador` (tienen tests propios de escalada), `AcotarVidaDeSesion`, `CodigoDeRescate`, `SaludDelSistema`, widgets, `tools/`, `docker/`, `e2e/`, paquetes `hefesto/laravel-shared` y `laravel-ui` (ARCOP). Nada se verificó en navegador ni se ejecutó.

Contexto que baja la severidad de todo lo de abajo: el panel `/admin` exige IP de Tailscale (`EnsureVpnOrTunnelAccess:admin`, falla cerrado), y la Headless API además de VPN/Cloudflare Access exige token y hoy no publica ningún recurso (`headless.allowed_resources = []`).

## Hallazgos

### [MEDIA] B1 Emitir y revocar tokens de la Headless API solo exige el permiso de LECTURA de usuarios
- Categoría: seguridad
- Dónde: `app/Filament/Resources/HeadlessApiTokenResource.php:42-45` (`canViewAny` → `can('view_any_user')`); la acción `issueToken` de `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:20-60` no tiene `->authorize()`/`->visible()` propio; `revoke` en `HeadlessApiTokenResource.php` (acción de fila) tampoco. `HeadlessApiToken::issue()` (`app/Models/HeadlessApiToken.php:70-94`) se llama sin `expires_at` → tokens sin caducidad. No hay `activity()->log()` en la emisión.
- Vector: un usuario del panel (con VPN y MFA) cuyo rol tenga solo `view_any_user` —p. ej. un rol de consulta— emite un token `write:cms` permanente y sin restricción de IP, o revoca el token que usa el build del front (corte del sitio). Hoy `write:cms` no da acceso a recursos porque `allowed_resources`/`writable_resources` están vacíos, pero sí a `/api/health/ready` y `/api/observability/metrics`; en cuanto se publique un recurso escribible, ese token borra/edita contenido. Tampoco queda rastro de quién lo emitió.
- Test que lo reproduce (Pest):
  ```php
  use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
  use App\Models\{HeadlessApiToken, User};
  use Spatie\Permission\Models\{Permission, Role};
  use function Pest\Livewire\livewire;

  it('un rol que solo puede VER usuarios no emite tokens de escritura', function () {
      $rol = Role::create(['name' => 'consulta']);
      $rol->givePermissionTo(Permission::findOrCreate('view_any_user'), Permission::findOrCreate('access_panel_admin'));
      $usuario = User::factory()->create()->assignRole($rol);
      $this->actingAs($usuario)->withSession(['auth.two_factor_verified' => true]);

      livewire(ListHeadlessApiTokens::class)
          ->callAction('issueToken', ['name' => 'x', 'abilities' => ['write:cms']]);

      expect(HeadlessApiToken::count())->toBe(0); // hoy: 1
  });
  ```
- Arreglo sugerido: permiso propio (`manage_headless_token`, o restringir a `super_admin`) en `canViewAny`, en `issueToken` y en `revoke`; `expires_at` obligatorio (p. ej. 90 días) y `activity()->log('emisión de token headless')`.

### [MEDIA] B2 El OTP por correo de 6 dígitos se puede probar a ritmo constante sin bloqueo progresivo
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:233-261` (`RateLimiter` 5 intentos por cuenta con `decaySeconds: 60`, el código no se invalida tras fallos); el código se renueva por `mount()`/`reenviar()` (`:75-115`, `:165-217`).
- Vector: quien tiene la contraseña de una cuenta que todavía no configuró TOTP (cuenta nueva o recién restablecida; las que tienen TOTP pasan por `Ingresar::marcarSegundoFactorSuperado`) llama `verificar` 5 veces por minuto indefinidamente: ~7.200 intentos/día contra 900.000 valores ≈ 0,8 % de acierto por día, ~20 % en un mes, sin que nada lo corte ni avise más allá de los correos de código. Mitigado por la frontera VPN del panel.
- Test que lo reproduce (Pest):
  ```php
  use App\Livewire\VerificarMfa;
  use App\Models\User;
  use Illuminate\Support\Facades\Notification;
  use function Pest\Livewire\livewire;

  it('tras muchos fallos el código deja de servir y la cuenta se frena', function () {
      Notification::fake();
      config(['mfa.enabled' => true]);
      $u = User::factory()->create();
      $this->actingAs($u);
      $c = livewire(VerificarMfa::class);
      $real = $u->fresh()->two_factor_code;

      foreach (range(1, 4) as $_) { $c->set('code', '000000')->call('verificar'); }
      $this->travel(61)->seconds();
      foreach (range(1, 4) as $_) { $c->set('code', '000000')->call('verificar'); }
      $this->travel(61)->seconds();

      $c->set('code', $real)->call('verificar');
      expect(session('auth.two_factor_verified'))->not->toBeTrue(); // hoy: true (8 fallos no invalidan nada)
  });
  ```
- Arreglo sugerido: invalidar `two_factor_code` tras N fallos (p. ej. 5) y aplicar un segundo limitador por cuenta de ventana larga (p. ej. 20 fallos/24 h) que exija rescate; opcionalmente avisar por correo.

### [BAJA] B3 El código del segundo factor se guarda en claro en `users.two_factor_code`
- Categoría: seguridad (datos de autenticación)
- Dónde: `database/migrations/0001_01_01_000000_create_users_table.php:20`, `app/Livewire/VerificarMfa.php:133-135` y comparación en `:244-246`; `app/Models/User.php:107-128` (sin cast).
- Vector: quien lea la base (respaldo filtrado, réplica, consola SQL) mientras un código está vigente pasa el segundo factor de esa cuenta. El TOTP de Filament sí va cifrado (`encrypted`), este no.
- Test que lo reproduce (Pest):
  ```php
  it('el código del segundo factor no queda legible en la base', function () {
      Illuminate\Support\Facades\Notification::fake();
      config(['mfa.enabled' => true]);
      $u = App\Models\User::factory()->create();
      $this->actingAs($u);
      Pest\Livewire\livewire(App\Livewire\VerificarMfa::class);
      $crudo = DB::table('users')->where('id', $u->id)->value('two_factor_code');
      expect($crudo)->not->toMatch('/^\d{6}$/'); // hoy: 6 dígitos en claro
  });
  ```
- Arreglo sugerido: guardar `hash_hmac('sha256', $codigo, config('app.key'))` y comparar con `hash_equals` contra el HMAC del intento.

### [BAJA] B4 La clave privada Ed25519 de firma vive dentro de la raíz del disco `local`, que está «servido»
- Categoría: seguridad (defensa en profundidad)
- Dónde: `config/contenido.php:10-13` (por omisión `storage/app/private/claves/contenido-ed25519.key`); `config/filesystems.php:37-42` (`local` con `root => storage/app/private` y `'serve' => true`); ruta `GET/PUT /storage/{path}` de `vendor/laravel/framework/src/Illuminate/Filesystem/FilesystemServiceProvider.php:111-125` (exige firma: `ServeFile::hasValidSignature`).
- Vector: hoy no es explotable (la ruta exige URL firmada y nadie genera `temporaryUrl` del disco `local`). Pero cualquier código futuro que firme una URL a partir de una ruta controlable (vista previa de `FileUpload` en disco `local`, un enlace de descarga) entrega la clave que autentica todo el contenido del sitio público; además la clave viaja en cada respaldo de `storage/`.
- Test que lo reproduce (Pest):
  ```php
  it('la clave de firma no está bajo la raíz de ningún disco servido', function () {
      $clave = realpath(dirname(config('contenido.clave_privada_archivo'))) ?: dirname(config('contenido.clave_privada_archivo'));
      foreach (config('filesystems.disks') as $disco) {
          if (($disco['serve'] ?? false) && isset($disco['root'])) {
              expect(str_starts_with($clave, $disco['root']))->toBeFalse(); // hoy: true
          }
      }
  });
  ```
- Arreglo sugerido: ruta por omisión fuera de `storage/app` (p. ej. secreto montado `/run/secrets/…` vía `SecretosDeArchivo`) y `'serve' => false` en `local` si no se usa.

### [BAJA] B5 La escritura por Headless API se salta la validación del formulario (latente)
- Categoría: seguridad (mass assignment/validación)
- Dónde: `app/Http/Controllers/Api/V1/AutoFilamentApiController.php:217-219` (`create($request->only($fillable))`) y `:248-251` (`fill`), sin reglas; `estado` y `publicado_en` son `fillable` en `Caso`/`Entrada`/`Proyecto`.
- Vector: hoy inaplicable (`writable_resources` vacío). Si se habilita `casos` como escribible, un token `write:cms` publica directamente (`estado=publicado`) saltándose la revisión del panel; las únicas barreras son los `saving` de los modelos.
- Test que lo reproduce (Pest):
  ```php
  it('un token de escritura no publica por la API', function () {
      config(['headless.allowed_resources' => ['casos'], 'headless.writable_resources' => ['casos'], 'headless.require_tunnel_or_vpn_for_api' => false]);
      ['plainTextToken' => $t] = App\Models\HeadlessApiToken::issue('t', ['write:cms']);
      $caso = App\Models\Caso::factory()->create(['estado' => 'borrador']);
      $this->withToken($t)->patchJson("/api/v1/resources/casos/{$caso->slug}", ['estado' => 'publicado', 'publicado_en' => '2026-01-01']);
      expect($caso->fresh()->estado->value)->toBe('borrador'); // hoy: publicado
  });
  ```
- Arreglo sugerido: reglas de validación por recurso y lista blanca de campos escribibles por API distinta de `$fillable`.

### [BAJA] B6 Datos personales de `personas` y `users.direccion` sin cifrar
- Categoría: seguridad / Ley 21.719
- Dónde: `app/Models/Persona.php` (casts sin `EncryptedSeguro` para `nro_documento`, `telefono`, `fecha_nacimiento`, `direccion`), `app/Models/User.php:107-128` (`direccion`, y `latitud`/`longitud` en la migración `0001_01_01_000000_create_users_table.php:22-24`). El cast existe (`Hefesto\Shared\Casts\EncryptedSeguro`, `tests/Feature/EncryptedSeguroTest.php`) pero ningún modelo lo usa.
- Vector: lectura de la base o de un respaldo expone documento, fecha de nacimiento y domicilio. En este repo el impacto es acotado porque no hay flujo propio que cargue personas (solo el panel ARCOP de fábrica).
- Test que lo reproduce (Pest):
  ```php
  it('el documento de una persona no queda en claro en la base', function () {
      $p = App\Models\Persona::factory()->create(['nro_documento' => '12.345.678-5']);
      expect(DB::table('personas')->where('id', $p->id)->value('nro_documento'))->not->toBe('12.345.678-5');
  });
  ```
- Arreglo sugerido: si el portafolio no necesita `personas` ni dirección/geo de usuarios, eliminarlos (minimización); si se mantienen, cast `EncryptedSeguro` y columna normalizada con HMAC para búsquedas.

### [BAJA] A1 Pantalla «Verificar MFA»: el error no está asociado a la casilla ni se anuncia, y el borde de la casilla no llega a 3:1
- Categoría: accesibilidad (WCAG 1.3.1, 3.3.1, 4.1.3, 1.4.11). Leído en plantilla, no verificado en navegador.
- Dónde: `resources/views/livewire/verificar-mfa.blade.php:172-175` (input sin `aria-invalid`/`aria-describedby`; `<div class="error-message">` sin `id` ni `role="alert"`, a diferencia del aviso de reenvío en `:200`); borde `rgba(255,255,255,0.15)` sobre `rgba(15,23,42,0.6)` en `:49`.
- Vector: un usuario de lector de pantalla envía un código incorrecto y no oye «El código ingresado es incorrecto o ha expirado»; con baja visión no distingue el límite de la casilla.
- Test que lo reproduce (Playwright):
  ```ts
  test('el error del código queda ligado a la casilla', async ({ page }) => {
    await loginSinSegundoFactor(page);            // helper existente de e2e
    await page.goto('/verificar-mfa');
    await page.fill('#code', '000000');
    await page.click('button[type=submit]');
    const input = page.locator('#code');
    await expect(input).toHaveAttribute('aria-invalid', 'true');
    const id = await input.getAttribute('aria-describedby');
    await expect(page.locator(`#${id}`)).toContainText('incorrecto');
  });
  ```
- Arreglo sugerido: `id="code-error" role="alert"` en el mensaje, `aria-invalid`/`aria-describedby` condicionales en el input y borde de al menos `rgba(255,255,255,0.45)`.

## Rendimiento
Sin hallazgos con impacto: tablas de contenido pequeñas con `slug` único e índice en `estado`; el exportador corre por consola (`contenido:exportar`), no en la petición; la API pagina con tope 200; la portada responde con ETag y `cache.headers`. Si `casos` crece, un índice compuesto `(estado, publicado_en)` cubre el `orderByDesc('publicado_en')` del exportador (`app/Services/Contenido/ExportadorDeInstantanea.php`, método `casos()`).

## Por confirmar
- **La instantánea solo exporta casos.** `ExportadorDeInstantanea::RECURSOS = ['casos' => Caso::class]`: los modelos nuevos `Proyecto` y `Entrada` (esta rama) no salen hacia el front. Puede ser intencional en esta etapa; si no, lo publicado en el panel nunca llega al sitio.
- **`Proyecto.repo_fuente` acepta `../..`**: el patrón `/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+$/D` (`app/Models/Proyecto.php`) admite segmentos `.`/`..`. Inofensivo si el front solo arma `https://github.com/{repo}`; revisar cuando `Proyecto` se exporte.
- **`OnboardingController::reset` con `user_id` ajeno** se autoriza con un permiso de lectura (`view_any_onboarding::tour`, `app/Http/Controllers/OnboardingController.php`, método `reset`). Impacto mínimo (solo reinicia el tour de otro); conviene `update_onboarding::tour`.
- **El remoto no tiene ramas**: o el repo nunca se publicó o se publicó en otro remoto. Las conclusiones valen para el HEAD local.

## Lo que está bien (breve)
- Frontera de red fallando cerrada para `/admin` y la API, con rechazo de CIDR amplios (`TrustedNetwork::isSafeCidr`) y comparación de `CF-Access-*` con `hash_equals`.
- Tokens de API guardados como SHA-256, con scope por método, IP opcional y revocación; webhook CMS con HMAC sobre `timestamp.eventId.payload`, ventana de 300 s e idempotencia por `event_id`.
- MFA cubre Livewire (middleware persistente), `/api/*` y la sesión se invalida al rotar contraseña (`authenticateSessions`); TOTP de Filament obligatorio y cifrado; login con límite por cuenta y por origen.
- Contenido validado en el modelo (slug, enlaces solo `https://` sin caracteres de control, publicables con campos mínimos); importador Markdown sin YAML (parser propio de claves cerradas), con topes de tamaño/cantidad y rechazo de symlinks.
- Firma Ed25519 con clave creada `0600`/`umask 0077`, que nunca se imprime (solo la pública); descarga de respaldos con doble chequeo de nombre y bitácora.
- Sin secretos en el árbol ni en el historial (gitleaks, 26 commits).
