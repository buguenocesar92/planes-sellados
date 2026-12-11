# Auditoría calify-fit-api (1-dic-2026)
Rama y commit auditados: `origin/develop` · `de2b836f259efb777585206b8378cd57a55d2791` (30-nov-2026), worktree `~/ai-worktrees/auditoria-20261201/calify-fit-api` · Stack: Laravel 13 + Filament 5 + Sanctum 4 (modo SPA por cookie, sin bearer) + Octane/FrankenPHP; PostgreSQL con RLS (o MariaDB sin RLS) · Qué hace: API de la PWA Calify & Fit (perfil de salud, peso, hábitos, diario, pánico, nutrición, comidas, bóveda cifrada en el cliente) + cobro Webpay Plus + panel Filament interno · Toca: auth sí / cobro sí / datos personales y de salud sí

Alcance leído: `routes/api.php`, `routes/web.php`, `bootstrap/app.php` (alias y Sentry), `config/{cors,sanctum,session,headless,mfa,proxies,calify}.php`; controladores `Api/V1/{Auth,Account,Password,Billing,Health,Meal,Panic,VaultRecord,CmsRebuildWebhook}` y `Billing/WebpayReturnController`; `Support/Calify/Billing/{Billing,Webpay/WebpayReturn,Webpay/WebpayPlusGateway}`; `Support/Calify/RegistroDePacientes`, `Support/Calify/Rls/ContextoDelTitular`, `Support/Seguridad/{LimiteDeAccesoDePacientes,SesionDelGateway}` (parcial); middleware `EnsureVpnOrTunnelAccess`, `FijarTitularEnLaBase`, `FronteraDeRol`, `AmarrarSesionDelGateway`, `ExigirPuertaDelGateway`, `TwoFactorAuthentication`, `RequestContextMiddleware`; `Livewire/VerificarMfa` y su vista; migración RLS; casts de los modelos de salud; `Services/HeadlessApi/{CmsWebhookSignature,FilamentResourceInspector}` (parcial); `SessionGuard::attemptWhen` del vendor del checkout principal (timebox).
No se leyó: `VaultStore` completo, `VaultController` (cabecera/migración), `ConsentController`/`HealthConsent`/`RequireHealthConsent`, `ProfileController`, `NutritionPlan`/`Journal`/`Habit`/`Weight` (solo sus consultas), `VerifyPwaCsrfToken`, `PuertaDelGateway` (firma HMAC v1/v2 y nonce), `AutoFilamentApiController` completo, recursos/policies Filament, `Geocoder`, `bin/scaffold` y herramientas del generador, paquete `hefesto/laravel-shared` (no está en el árbol), `docker/` y CI. Nada se verificó en ejecución ni en navegador.

Resumen: el repo está muy endurecido (RLS forzado por titular, CORS sin comodines, Sanctum solo cookie, precio desde el catálogo, idempotencia, confirmación de Webpay desde el servidor con `hash_equals` y comparación de monto, headless API con lista blanca y fallo cerrado, proxies de confianza acotados). No encontré nada CRÍTICO ni ALTO. Los hallazgos son de MFA del panel, endurecimiento y accesibilidad.

## Hallazgos

### [MEDIA] API-1 El código MFA del panel se puede adivinar sin tope total: 5 intentos/minuto indefinidamente y el código no se invalida tras fallar
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:236-262` (`verificar()`: `RateLimiter::tooManyAttempts($clave, maxAttempts: 5)` con `RateLimiter::hit($clave, decaySeconds: 60)`); el código vive 10 min y no se borra al fallar (`:244-256`).
- Vector: alguien con la contraseña de un funcionario y acceso a la VPN (el panel es solo VPN, `EnsureVpnOrTunnelAccess` modo admin) prueba 5 códigos por minuto sin fin: 7.200 intentos/día contra un espacio de 900.000 (~0,8 %/día, ~20 %/mes por cuenta). El límite de reenvío no cuenta los fallos, y nada bloquea la cuenta ni invalida el código tras N fallos.
- Test que lo reproduce:
```php
it('invalida el código y bloquea tras demasiados fallos acumulados', function () {
    config(['mfa.enabled' => true]);
    $user = User::factory()->create(['two_factor_code' => '123456', 'two_factor_expires_at' => now()->addMinutes(10)]);
    $user->assignRole('super_admin');
    $this->actingAs($user);

    foreach (range(1, 4) as $minuto) {              // 4 ventanas de 1 min × 5 fallos = 20 fallos
        foreach (range(1, 5) as $i) {
            Livewire::test(VerificarMfa::class)->set('code', '000000')->call('verificar');
        }
        $this->travel(61)->seconds();
    }

    // Hoy: el código sigue vigente y el acierto entra. Esperado: código invalidado / cuenta trabada.
    Livewire::test(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(session('auth.two_factor_verified'))->not->toBeTrue();
});
```
- Arreglo sugerido: contador de fallos por cuenta con ventana larga (p. ej. 10 fallos/hora) que borre `two_factor_code` y exija uno nuevo; y/o invalidar el código tras 5 fallos.

### [BAJA] API-2 El código MFA se guarda en claro en `users.two_factor_code`
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:133` (`$user->two_factor_code = (string) random_int(...)`), comparación en `:244-246`; `app/Console/Commands/CodigoDeRescate.php:61`; `app/Models/User.php:177-182` (fillable, sin cast).
- Vector: quien lea la tabla `users` (respaldo `spatie/laravel-backup`, réplica, consulta SQL de un operador) obtiene el segundo factor vigente de cualquier funcionario.
- Test que lo reproduce:
```php
it('no guarda el código MFA en claro', function () {
    config(['mfa.enabled' => true]);
    $user = User::factory()->create(); $user->assignRole('super_admin');
    $this->actingAs($user);
    Livewire::test(VerificarMfa::class);
    $crudo = DB::table('users')->where('id', $user->id)->value('two_factor_code');
    expect($crudo)->not->toMatch('/^\d{6}$/');
});
```
- Arreglo sugerido: guardar `hash_hmac('sha256', $codigo, app.key)` y comparar con `hash_equals` contra el HMAC del intento.

### [BAJA] API-3 Bloqueo del inicio de sesión de un paciente por terceros (tope por cuenta de 5/min sin prueba de posesión)
- Categoría: seguridad
- Dónde: `app/Support/Seguridad/LimiteDeAccesoDePacientes.php:62-77` (cubeta `cuenta:<hmac del correo>` cuenta todo 422) aplicada en `routes/api.php` `auth.login`.
- Vector: sin cuenta, quien conoce el correo de un paciente manda 5 contraseñas malas por minuto (desde varias IP para no topar la cubeta de origen de 20/min) y lo deja sin poder entrar mientras dure. Impacto acotado (disponibilidad), pero el botón de pánico vive detrás del login.
- Test que lo reproduce:
```php
it('un tercero no deja sin acceso al titular', function () {
    $user = User::factory()->create(['password' => 'ContrasenaSegura123']);
    foreach (range(1, 5) as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => "203.0.113.$i"])
            ->postJson('/api/v1/auth/login', ['email' => $user->email, 'password' => 'mala'.$i]);
    }
    $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.7'])
        ->postJson('/api/v1/auth/login', ['email' => $user->email, 'password' => 'ContrasenaSegura123'])
        ->assertOk(); // hoy: 429
});
```
- Arreglo sugerido: combinar la cubeta por cuenta con el origen (cuenta+/24 o /64) y dejar una cubeta solo-cuenta más alta (p. ej. 30/15 min) como tope global.

### [BAJA] API-4 Actividad diaria (pasos y minutos) sin cifrar, a diferencia del resto de datos de salud
- Categoría: seguridad (Ley 21.719, dato de salud)
- Dónde: `app/Models/DailyActivity.php:27-41` (`steps`, `walk_minutes` como `integer`); escrito con `DB::table` en `app/Http/Controllers/Api/V1/HealthController.php:60-86`. Los demás modelos de salud usan `encrypted`/`encrypted:array`.
- Vector: un respaldo o una lectura directa de la base expone la actividad física por persona en claro (en MariaDB, sin RLS). Impacto bajo, pero rompe la regla de cifrado uniforme.
- Test que lo reproduce:
```php
it('no guarda la actividad diaria en claro', function () {
    $user = pacienteConConsentimiento();
    $this->actingAs($user)->postJson('/api/v1/health/activity', ['steps_delta' => 4321, 'walk_minutes_delta' => 12])->assertOk();
    expect(DB::table('calify_daily_activity')->where('user_id', $user->id)->value('steps'))->not->toBe(4321);
});
```
- Arreglo sugerido: decidir explícitamente; si se cifra, el incremento atómico debe pasar a leer-descifrar-sumar con la fila bloqueada (ya se bloquea con `lockForUpdate`).

### [BAJA] API-5 El error del código MFA no se anuncia ni se asocia al campo
- Categoría: accesibilidad (WCAG 3.3.1, 4.1.3)
- Dónde: `resources/views/livewire/verificar-mfa.blade.php:172-175` (input sin `aria-invalid`/`aria-describedby`; el `div.error-message` no tiene `id` ni `role="alert"`). El aviso de reenvío (`:200`) sí lleva `role="alert"`.
- Vector: un funcionario con lector de pantalla envía un código erróneo y no recibe anuncio del error.
- Test que lo reproduce (Playwright, no ejecutado):
```ts
test('el error del OTP queda asociado al campo', async ({ page }) => {
  await loginHastaMfa(page);
  await page.fill('#code', '000000');
  await page.click('button[type=submit]');
  const input = page.locator('#code');
  await expect(input).toHaveAttribute('aria-invalid', 'true');
  const id = await input.getAttribute('aria-describedby');
  await expect(page.locator(`#${id}`)).toContainText('incorrecto');
});
```
- Arreglo sugerido: `aria-invalid="true"` y `aria-describedby="code-error"` cuando hay error; `id="code-error" role="alert"` en el mensaje.

## Por confirmar
- **Cuerpos de petición en el reporte de errores.** `bootstrap/app.php:185-187` engancha Sentry (`sentry/sentry` 4.30.0) hacia GlitchTip propio; no hay `config/sentry.php` en el repo y el depurado vive en `hefesto/laravel-shared` (`ReporteDeErrores`), que no está en el árbol. Si no se fija `max_request_body_size => 'none'` o un `before_send`, una excepción en `POST /journal`, `/profile`, `/panic/trigger` enviaría el cuerpo en claro (dato de salud) al servidor de errores. Confirmar en el paquete compartido.
- **Cuentas del panel en la API de la PWA.** `ResolvesPatient::patient()` no rechaza usuarios con rol, y las rutas `v1/*` no pasan por `mfa`. En despliegue dividido (`FronteraDeRol`, hosts distintos, cookie host-only) una sesión del panel no llega a la API; en rol `completo` (desarrollo) sí, sin MFA. Impacto esperado nulo (la cuenta del panel no tiene datos de salud), confirmar que producción nunca corre en `completo`.
- **Webpay `commit` dentro de la petición de retorno** (`WebpayReturn.php:58` → `Billing::confirm` → `WebpayPlusGateway::verify`, timeout configurable): es lo que pide Transbank, pero un Transbank lento retiene un worker de Octane. Revisar `WEBPAY_TIMEOUT` y que exista la conciliación periódica que el comentario menciona.
- `config/session.php:50` `SESSION_ENCRYPT=false` por omisión: la sesión solo guarda identificadores; no se revisó si algo más se guarda en ella.

## Lo que está bien (breve)
- RLS `FORCE` por titular en las diez tablas de salud/bóveda, fijado por transacción (seguro con Octane).
- Ninguna ruta de la PWA recibe un id de usuario; órdenes y registros de bóveda se buscan siempre desde `$user->...` (sin IDOR).
- Cobro: monto/moneda desde el catálogo, `Idempotency-Key` obligatoria con carrera resuelta por índice único, verificación server-side con Transbank, comparación de monto/moneda/orden/sesión (`hash_equals`), transiciones con `lockForUpdate`, tope de órdenes pendientes.
- CORS con orígenes explícitos y credenciales; Sanctum solo `web` (sin bearer); `X-XSRF-TOKEN`; sesión regenerada al entrar; logout invalida sesión y clave del gateway.
- Registro sin enumeración directa, con tope de cuentas bajo candado; contraseña de 12+; cambio de contraseña cierra las demás sesiones y tokens; borrado de cuenta exige contraseña y purga bitácora.
- Throttle con prefijo propio en cada grupo; cuotas de la bóveda (registros, filas y bytes).
- Headless API: VPN/Cloudflare Access + bearer con scope e IP, lista blanca vacía por omisión (fallo cerrado), atributos sensibles excluidos; webhook CMS con HMAC, ventana de tiempo e idempotencia por event id.
- `TRUSTED_PROXIES` validado (rechaza `*` y rangos anchos), así que `request()->ip()` no se falsifica vía `X-Forwarded-For`.
- Comidas: sin foto y sin LLM (no hay features de IA en la API).
