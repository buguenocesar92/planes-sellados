# Auditoría hefesto-laravel-mfa (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `7d52801` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-mfa`) · Stack: PHP 8.4, Laravel 13 (illuminate/*), Filament ^5.12, Livewire ^4.4 · Qué hace: segundo factor por correo para paneles Filament (pantalla Livewire, middleware `mfa`, códigos de recuperación, dispositivos confiables/step-up, comandos de rescate) · Toca: auth sí / cobro no / datos personales sí (correo, ids, auditoría)
Alcance leído: `routes/web.php`, `src/Http/Middleware/ExigirSegundoFactor.php`, `src/Livewire/VerificarMfa.php`, `src/Livewire/DispositivosMfa.php`, `src/Channels/CorreoMfaChannel.php`, `src/Support/{CodigoPendiente,MarcaDeVerificacion,TrustedDeviceManager,MfaStepUp,MfaRecoveryCodeManager,MfaChannelRegistry,MfaSettingsRepository}.php`, `src/Filament/Pages/MfaSettings.php`, `src/Console/*.php`, `src/HefestoMfaServiceProvider.php`, `src/Notifications/CodigoDeAcceso.php`, `config/hefesto-mfa.php` (claves), vistas `verificar-mfa`, `dispositivos-mfa`, `filament/pages/mfa-settings`, migración de dispositivos.
No se leyó: `PatronesDelPanel.php` en detalle, `Auditoria.php` completo (solo firmas), `layout.blade.php` completo, `Estilos.php`, la suite `tests/` (solo `MfaTopeDiarioTest.php` para el estilo), componentes de `hefesto/laravel-ui` (`x-hefesto::otp-input`, contraste de tokens). Nada se verificó en navegador ni se ejecutó.

## Hallazgos

### [MEDIA] MFA-01 El tope diario bloquea también el código de rescate y los de recuperación: un atacante con la contraseña deja fuera a la víctima 24 h sin salida
- Categoría: seguridad (disponibilidad / lógica de recuperación)
- Dónde: `src/Livewire/VerificarMfa.php:366-379` (tope `mfa-dia:{id}`, se evalúa ANTES de la rama de recuperación en `:382` y del canal en `:412`); mensaje que promete la salida en `:376`; `src/Console/CodigoDeRescate.php:66` (genera el código pero no toca el limitador); `src/Console/CodigosDeRecuperacion.php:146` (ídem).
- Vector: quien tiene la contraseña (phishing, reutilización) envía 30 códigos bien formados y erróneos respetando la ventana del minuto (~6 min). A partir de ahí, `mfa-dia:{id}` > 30 y TODO intento de esa cuenta se rechaza antes de compararse: el código del correo, el código de rescate que el administrador entrega por `panel:codigo-de-rescate` (se verifica por la misma ruta `verificar()`), y los códigos de recuperación (`verificarRecuperacion()` también pasa por `:366`). La pantalla le dice a la víctima «pide un código de rescate», pero ese código tampoco entra. Repetible cada día; el único arreglo es borrar a mano la clave de caché.
- Test que lo reproduce:
```php
it('un código de rescate entra aunque la cuenta haya agotado el tope diario', function () {
    config()->set('hefesto-mfa.enabled', true);
    Notification::fake();
    $usuario = Usuario::factory()->create();
    $this->actingAs($usuario);
    $c = livewire(VerificarMfa::class);
    for ($i = 1; $i <= 30; $i++) {               // el atacante agota el día
        $c->set('code', '000000')->call('verificar');
        if ($i % 5 === 0) { test()->travel(61)->seconds(); }
    }
    test()->travel(61)->seconds();
    $this->artisan('panel:codigo-de-rescate', ['correo' => $usuario->email])->assertSuccessful();
    $codigo = /* capturar el código impreso por el comando (expectsOutputToContain / Artisan::output) */;
    $c->set('code', $codigo)->call('verificar');
    expect(session('auth.two_factor_verified'))->toBe((string) $usuario->id); // hoy: null
})->group('seguridad');

it('un código de recuperación válido entra aunque se haya agotado el tope diario del OTP', function () {
    // mismo arranque; luego:
    $codigos = app(MfaRecoveryCodeManager::class)->regenerar($usuario);
    livewire(VerificarMfa::class)->call('verificarRecuperacion', $codigos[0]);
    expect(session('auth.two_factor_verified'))->toBe((string) $usuario->id); // hoy: null
});
```
- Arreglo sugerido: `panel:codigo-de-rescate` y `panel:codigos-de-recuperacion` hacen `RateLimiter::clear('mfa-dia:'.$id)` (y `mfa:`) al emitir; y la rama de recuperación usa solo los topes propios de `MfaRecoveryCodeManager` (ya existen) en vez de `mfa-dia`.

### [MEDIA] MFA-02 `eximir_tokens_personales` trata un token Sanctum con `abilities = []` como «permisos mínimos» y lo exime del segundo factor
- Categoría: seguridad (salto de MFA, opt-in)
- Dónde: `src/Http/Middleware/ExigirSegundoFactor.php:72` (activación), `:181-184` (`$abilities === []` → exime); `config/hefesto-mfa.php:218,241`.
- Vector: con la opción encendida, cualquier `PersonalAccessToken` con lista de abilities vacía salta el MFA. En Sanctum un token `[]` no «tiene permisos mínimos»: solo falla en `tokenCan()`; toda ruta protegida únicamente con `auth:sanctum` (lo habitual) le da acceso completo. Quien obtenga o cree un token así (fuga, endpoint del sistema que emite tokens sin `abilities` explícitas — por defecto `createToken('x')` da `['*']`, pero `createToken('x', [])` da `[]`) opera sin segundo factor.
- Test que lo reproduce:
```php
it('un token personal sin abilities NO exime del segundo factor', function () {
    config()->set('hefesto-mfa.eximir_tokens_personales', true);
    $usuario = Usuario::factory()->create();
    $token = $usuario->createToken('srv', [])->accessToken;
    $usuario->withAccessToken($token);
    $this->actingAs($usuario);
    Route::middleware('mfa')->get('/api/datos', fn () => 'ok');
    $this->getJson('/api/datos')->assertRedirect(route('mfa.verify')); // hoy: 200 'ok'
});
```
- Arreglo sugerido: eximir solo si `abilities_exentas` es no vacía y el token es subconjunto de ella; `[]` no exime.

### [BAJA] MFA-03 Dispositivos confiables sin ciclo de vida: no se revocan al cambiar contraseña ni al regenerar códigos, no se purgan, `last_used_at` nunca se escribe
- Categoría: seguridad (endurecimiento)
- Dónde: `src/Support/TrustedDeviceManager.php:15-52` (no hay `revocarTodos`, ni actualización de `last_used_at`), migración `2026_11_17_000004_create_mfa_trusted_devices_table.php.stub:16`; `src/Console/CodigosDeRecuperacion.php:146` y `CodigoDeRescate.php:66` no tocan dispositivos.
- Vector: tras un compromiso, la víctima cambia la contraseña y regenera códigos, pero una cookie `hefesto_mfa_device` robada sigue rebajando el step-up de dos canales a uno durante 30 días. Además la tabla crece sin poda.
- Test que lo reproduce:
```php
it('regenerar códigos de recuperación revoca los dispositivos confiables', function () {
    $u = Usuario::factory()->create();
    app(TrustedDeviceManager::class)->issue($u);
    $this->artisan('panel:codigos-de-recuperacion', ['correo' => $u->email]);
    expect(MfaTrustedDevice::where('user_id', (string) $u->id)->count())->toBe(0); // hoy: 1
});
```
- Arreglo sugerido: `TrustedDeviceManager::revocarTodos($usuario)` llamado desde rescate/regeneración y expuesto para el evento `PasswordReset`/cambio de contraseña; comando de poda de vencidos; actualizar `last_used_at` en `isTrusted`.

### [BAJA] MFA-04 La regeneración de códigos de recuperación no queda auditada
- Categoría: seguridad (trazabilidad, Ley 21.719)
- Dónde: `src/Console/CodigosDeRecuperacion.php:126-150` (sin `Auditoria::registrarDesdeConsola`), a diferencia de `CodigoDeRescate.php:67`.
- Vector: un operador con consola emite ocho credenciales de acceso para cualquier cuenta sin dejar constancia; tampoco se audita `mfa.dispositivo_revocado` en `DispositivosMfa::revocar` (`src/Livewire/DispositivosMfa.php:19-26`).
- Test que lo reproduce:
```php
it('regenerar códigos de recuperación deja constancia', function () {
    $u = Usuario::factory()->create();
    $this->artisan('panel:codigos-de-recuperacion', ['correo' => $u->email]);
    expect(Activity::where('description', 'mfa.recuperacion_regenerada')->exists())->toBeTrue(); // hoy: false
});
```
- Arreglo sugerido: `Auditoria::registrarDesdeConsola('mfa.recuperacion_regenerada', $usuario)` y auditar la revocación de dispositivos.

### [BAJA] MFA-05 Volumen de correos por cuenta: ~46 códigos por hora contra la casilla de la víctima
- Categoría: seguridad (abuso de correo)
- Dónde: `src/Livewire/VerificarMfa.php:226-237` (`reenvios` 3/300 s, no cuenta en `mfa-envio`), `:664-677` (`envios_por_ventana` 5/1800 s solo al recargar).
- Vector: con la contraseña, alternar «Enviar otro código» (36/h) y recargas tras vencer (10/h) manda ~46 correos/hora indefinidamente; topes independientes, sin tope diario de envíos.
- Test que lo reproduce:
```php
it('no se envían más de N códigos al día a una cuenta', function () {
    Notification::fake(); $u = Usuario::factory()->create(); $this->actingAs($u);
    for ($h = 0; $h < 24; $h++) {
        for ($i = 0; $i < 12; $i++) { livewire(VerificarMfa::class)->call('reenviar'); test()->travel(25)->seconds(); }
    }
    expect(Notification::sent($u, CodigoDeAcceso::class)->count())->toBeLessThanOrEqual(20); // hoy: cientos
});
```
- Arreglo sugerido: un tope diario de envíos por cuenta compartido entre `mount()` y `reenviar()`.

### [BAJA] MFA-06 «Confiar en este dispositivo durante 30 días» promete algo que no hace y con un plazo fijo
- Categoría: seguridad (UX engañosa) / accesibilidad (3.3.2 instrucciones)
- Dónde: `resources/views/verificar-mfa.blade.php:139-142` (texto fijo «30 días»; la casilla se ofrece siempre) vs `config/hefesto-mfa.php:105` (`step_up.duracion_dias`) y `src/Support/MfaStepUp.php:19-24` (el dispositivo confiable solo rebaja el step-up; nunca evita el MFA).
- Vector: la persona cree que no volverá a pedir código; con step-up apagado (por omisión) la casilla solo crea una fila y una cookie inútiles. Si se configura otro plazo, el texto miente.
- Test que lo reproduce:
```php
it('la pantalla no ofrece confiar el dispositivo si el step-up está apagado, y usa el plazo configurado', function () {
    config()->set('hefesto-mfa.step_up.duracion_dias', 7);
    livewire(VerificarMfa::class)->assertDontSee('30 días');
});
```
- Arreglo sugerido: mostrar la casilla solo con step-up activo y pintar `duracion_dias` desde config.

### [BAJA] MFA-07 Envío automático al completar el sexto dígito (WCAG 3.2.2, técnica fallida F36)
- Categoría: accesibilidad
- Dónde: `resources/views/verificar-mfa.blade.php:72-78` (`if (codigo.length === 6) $wire.verificar()`).
- Vector: al llenar la última casilla el formulario se envía y, si acierta, cambia de contexto (redirección) sin aviso previo; quien corrige un dígito con lector de pantalla o dictado puede enviar sin querer (y gastar un intento del tope diario, que es de 30).
- Test que lo reproduce (Playwright):
```ts
test('completar seis dígitos no envía sin acción explícita', async ({ page }) => {
  let enviado = false;
  page.on('request', r => { if (r.url().includes('/livewire') && r.postData()?.includes('verificar')) enviado = true; });
  for (const [i, d] of [...'123456'].entries()) await page.locator('.hf-otp').nth(i).fill(d);
  await page.waitForTimeout(500);
  expect(enviado).toBe(false); // hoy: true
});
```
- Arreglo sugerido: avisar en el texto de la bajada que se envía solo al completar, o quitar el autoenvío y dejar el botón.

### [BAJA] MFA-08 Errores del código de recuperación no quedan asociados a su campo; botones «Revocar» indistinguibles y sin mensaje de estado
- Categoría: accesibilidad (3.3.1, 1.3.1, 2.4.6, 4.1.3)
- Dónde: `resources/views/verificar-mfa.blade.php:131-133` (el error se pinta como `#mfa-error-code` bajo las casillas OTP) y `:152-159` (el input de recuperación no recibe `aria-invalid` ni `aria-describedby` al error); `resources/views/dispositivos-mfa.blade.php:5-6` (todos los botones se llaman «Revocar», el dispositivo no se identifica —ni fecha de alta ni navegador—, y tras revocar no hay `role="status"`).
- Vector: quien usa lector de pantalla oye «incorrecto» sin saber de qué campo; en la lista de dispositivos no puede distinguir cuál revoca.
- Test que lo reproduce:
```php
it('el error de recuperación queda descrito en su propio campo', function () {
    livewire(VerificarMfa::class)->call('verificarRecuperacion', 'AAAAAAAA-'.str_repeat('a', 43))
        ->assertSeeHtml('aria-describedby="mfa-recovery-help mfa-error-recovery"'); // hoy: no
});
it('cada botón Revocar nombra su dispositivo', function () {
    $u = Usuario::factory()->create(); app(TrustedDeviceManager::class)->issue($u); $this->actingAs($u);
    livewire(DispositivosMfa::class)->assertSeeHtml('aria-label="Revocar dispositivo'); // hoy: no
});
```
- Arreglo sugerido: bag de error propio (`recovery`) con id ligado al input; `aria-label` con fecha/alta del dispositivo y un `<p role="status">` tras revocar.

## Por confirmar
- `MfaSettings::guardar()` (`src/Filament/Pages/MfaSettings.php:40`) no vuelve a llamar `canAccess()`; solo exige la marca de MFA. Depende de que Filament 5 reautorice la página en cada actualización Livewire (en v3 era solo `mountCanAuthorizeAccess`). Si no, quien perdió el permiso con la página abierta sigue pudiendo apagar el step-up. Confirmar en `vendor/filament` y, si aplica, añadir `abort_unless(static::canAccess(), 403)` en `guardar()`.
- El gate `hefesto-mfa.superadmin` no se define en el paquete: falla cerrado salvo que el sistema tenga un `Gate::before` amplio (p. ej. super-admin de spatie), en cuyo caso la página aparece en TODOS los paneles registrados (`HefestoMfaServiceProvider.php:190-192` la añade a cada `Panel`). Revisar en cada sistema.
- La atomicidad de `RateLimiter::hit` (en la que se apoyan los comentarios de `VerificarMfa.php:229,308`) depende del driver de caché; con `file` o `database` sin bloqueo no es atómica. Confirmar que producción usa Redis.
- `MarcaDeVerificacion` (`src/Support/MarcaDeVerificacion.php:29-36`) sobrevive a un `Auth::logout()` si el sistema no invalida la sesión: la misma cuenta vuelve a entrar con contraseña sin segundo factor en ese navegador. Depende de `hefesto-laravel-acceso`/del sistema; un `Event::listen(Logout::class, fn () => session()->forget(MarcaDeVerificacion::CLAVE))` en el paquete lo cerraría.
- Con un panel cuyo `authGuard` no es el guard por omisión, `ExigirSegundoFactor` usa `Auth::check()`/`Auth::id()` del guard por omisión; funciona solo porque el `Authenticate` de Filament hace `shouldUse()` antes. La ruta `/mfa/dispositivos` usa `auth` a secas. No verificado con un panel de guard distinto.

## Lo que está bien (breve)
OTP de 6 dígitos con `random_int`, guardado como bcrypt y comprobado con `Hash::check` (tiempo constante) y consumo atómico por `UPDATE … WHERE two_factor_code = hash`; restauración del código anterior también condicionada. Tope por minuto con `hit` antes de decidir, tope diario que no se limpia al acertar. `session()->regenerate()` antes de marcar (anti fijación) y marca ligada al id de la cuenta. Propiedades `#[Locked]` y `$code` sin tipo para no reventar al hidratar. Códigos de recuperación de 256 bits con identificador y Argon2id, una sola comparación por intento y consumo condicional. Notificación en cola con `ShouldBeEncrypted` y sin el código en `toArray`. `show_code` restringido a `local`/`testing` en dos sitios. Middleware persistente de Livewire y protección de subidas/previsualizaciones. Exenciones que filtran comodines sobre el panel; PAT con `*` nunca exime. Correo enmascarado en pantalla. Vistas sin `{!! !!}` salvo el CSS propio con nonce. Sin secretos en el árbol (`git ls-files` sin `.env` ni llaves).
