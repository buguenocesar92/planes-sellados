# Auditoría recordatorios (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `5173f992f122` (2026-11-21, «Merge pull request #32») · Worktree: `~/ai-worktrees/auditoria-20261201/recordatorios`
Stack: Laravel 13, PHP 8.4, Filament 5.10.1 (+ Shield 4.2), Livewire, Octane, spatie/csp, Pest 4 · Qué hace: MVP de recordatorios de obligaciones; hoy solo es una landing con **lista de espera con doble opt-in por correo** y un panel Filament del dueño tras VPN.
Toca: auth (panel + MFA por correo) **sí** · cobro **no** (no hay pasarela ni webhooks) · datos personales **sí** (correo, comuna, intereses, hash de IP).
**No existe envío por WhatsApp ni SMS, ni webhooks entrantes**: el único canal saliente es el correo de confirmación de la lista (destinatario = el correo que escribe quien se inscribe, contenido fijo de plantilla; ver «Lo que está bien»).

Alcance leído: `routes/*` completas, `bootstrap/app.php`, `WaitlistController`, `app/Waitlist/*` (SignupService, ConfirmationToken, EnviarConfirmacionDeLista, EnlacesDeLaLista, ClaveDeOrigen), `WaitlistSignup`, `VerificarOrigenDelFormulario`, `Turnstile`, `SoloDesdeLaVpn`, `ProxiesDeConfianza`, `TwoFactorAuthentication`, `Livewire/VerificarMfa` (+ vista), `User` (acceso al panel, fillable/hidden), `UserPolicy`, `UserResource` (acciones de borrado), `GuardaDeRolAdministrador`, límites en `AppServiceProvider`, `config/mfa.php`, `config/seguridad.php`, `.env.example`, migración de `waitlist_signups`, formulario de `sitio/portada.blade.php`. gitleaks sobre todo el historial: sin hallazgos.
No se leyó: `Filament/Pages/*` (Métricas, Respaldos, SaludDelSistema), widgets, comandos de consola (CleanData, Doctor, Provision, CodigoDeRescate, GeocodeAddresses), `Ingresar.php` en detalle (solo la estructura de límites), `RolePolicy`/`ActivityPolicy`, `CredencialesDePlantilla` en detalle, CSP en detalle, vistas legales, e2e. Nada se verificó en navegador ni se ejecutó.

## Hallazgos

### [MEDIA] R-01 Borrado masivo de usuarios no aplica la policy por registro: un rol delegado puede borrar a un super_admin (o a sí mismo)
- Categoría: seguridad
- Dónde: `app/Filament/Resources/UserResource.php:142` y `:181-193` (`deleteBulkAction()` con `->action()` propio, sin `authorizeIndividualRecords`); la regla que se salta está en `app/Policies/UserPolicy.php:52-71` (`delete`), y la bulk solo exige `deleteAny` (`UserPolicy.php:73-76`). El único freno restante es `GuardaDeRolAdministrador::antesDeQuitar` (`app/Support/GuardaDeRolAdministrador.php:70-88`), que solo protege al **último** super_admin.
- Vector: una cuenta con rol delegado que tenga `delete_user` + `delete_any_user` (dentro de VPN y con MFA) selecciona en la tabla a un super_admin (habiendo dos o más) o a su propia cuenta y usa «Eliminar seleccionados»: se borra, cosa que la acción por fila le prohíbe. Impacto acotado (panel tras VPN, pocas cuentas en un MVP), pero es exactamente la escalada/sabotaje que la policy pretende impedir.
- Test que lo reproduce:
```php
it('la acción masiva no deja a un rol delegado borrar a un super_admin', function () {
    $delegado = User::factory()->create();
    $delegado->givePermissionTo(['view_any_user', 'delete_user', 'delete_any_user', 'access_panel_admin']);
    $jefe1 = User::factory()->create()->assignRole('super_admin');
    User::factory()->create()->assignRole('super_admin'); // hay otro, el candado no salta

    $this->actingAs($delegado)->withSession(['auth.two_factor_verified' => true]);
    livewire(ListUsers::class)->callTableBulkAction(DeleteBulkAction::class, [$jefe1]);

    expect(User::find($jefe1->id))->not->toBeNull(); // hoy falla: se borró
});
```
- Arreglo sugerido: `DeleteBulkAction::make()->authorizeIndividualRecords('delete')` (Filament 5 lo trae en `CanBeAuthorized`) o filtrar `$records` con `Gate::allows('delete', $r)` y abortar si alguno no pasa.

### [MEDIA] R-02 OTP del segundo factor: el código no se invalida tras fallos y el límite es de ventana fija de 60 s
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:235` (tope `maxAttempts: 5`) y `:260` (`RateLimiter::hit($clave, decaySeconds: 60)`); el código (`:133`, `random_int(100000, 999999)`, vigencia 10 min) solo se borra al acertar. `reenviar()` y `mount()` regeneran códigos sin reiniciar la cuenta de fallos.
- Vector: quien ya tiene la contraseña de una cuenta (y está dentro de la VPN) puede probar 5 códigos por minuto indefinidamente: ~50 intentos por código y ~7.200 al día, ≈0,7 % diario de acertar un OTP de 6 dígitos, ≈20 % en un mes de intentos sostenidos, sin bloqueo de la cuenta ni invalidación del código. Las protecciones previas (VPN, contraseña de 12 con `uncompromised`) bajan mucho la probabilidad real; por eso MEDIA y no ALTA.
- Test que lo reproduce:
```php
it('invalida el código tras 5 fallos', function () {
    $u = User::factory()->create(['two_factor_code' => '123456', 'two_factor_expires_at' => now()->addMinutes(10)]);
    $this->actingAs($u);
    $c = livewire(VerificarMfa::class);
    foreach (range(1, 5) as $_) { $c->set('code', '000000')->call('verificar'); }
    $this->travel(61)->seconds();
    $c->set('code', '123456')->call('verificar');
    expect(session('auth.two_factor_verified'))->not->toBeTrue(); // hoy falla: entra
});
```
- Arreglo sugerido: al 5.º fallo anular `two_factor_code` (obliga a pedir otro) y añadir un tope acumulado por cuenta (p. ej. 20 fallos/hora → cierre de sesión y aviso por correo).

### [BAJA] R-03 El OTP se guarda en claro en `users.two_factor_code`
- Categoría: seguridad
- Dónde: `app/Livewire/VerificarMfa.php:133` (asignación directa) y `app/Models/User.php:114,122` (en `fillable` y `hidden`, sin cast ni hash).
- Vector: quien lea la tabla `users` (respaldo, réplica, dump de soporte) en la ventana de 10 min tiene el segundo factor de quien esté entrando. Requiere además la contraseña: endurecimiento.
- Test que lo reproduce:
```php
it('no guarda el OTP en claro', function () {
    $u = User::factory()->create();
    $this->actingAs($u);
    livewire(VerificarMfa::class);
    expect(DB::table('users')->where('id', $u->id)->value('two_factor_code'))->not->toMatch('/^\d{6}$/');
});
```
- Arreglo sugerido: guardar `hash_hmac('sha256', $codigo, app.key)` y comparar con `hash_equals` sobre el hash; quitar `two_factor_code` de `$fillable`.

### [BAJA] R-04 Enumeración por tiempo en el alta de la lista de espera
- Categoría: seguridad (datos personales)
- Dónde: `app/Waitlist/SignupService.php:102-110` — si el correo ya está confirmado (o en enfriamiento) se retorna antes de guardar y encolar; si no, hay `save()` + `forceFill()->save()` + `dispatch()` (`:136-140`, `:79`).
- Vector: un tercero mide la latencia de `POST /lista-de-espera` con un correo ajeno y distingue «ya inscrito y confirmado» de «nuevo». El mensaje es idéntico, pero el tiempo no. Atenuado por Turnstile (un token por intento) y 5/min por IP; el impacto es saber que una persona se inscribió en el servicio.
- Test que lo reproduce: no es determinista en Pest; como verificación estructural:
```php
it('hace el mismo trabajo exista o no el correo', function () {
    Queue::fake();
    WaitlistSignup::factory()->confirmed()->create(['email' => 'ana@ejemplo.cl']);
    DB::enableQueryLog();
    app(SignupService::class)->register('ana@ejemplo.cl', null, [], '1.2.3.4');
    $conocido = count(DB::getQueryLog());
    DB::flushQueryLog();
    app(SignupService::class)->register('otra@ejemplo.cl', null, [], '1.2.3.4');
    expect($conocido)->toBe(count(DB::getQueryLog())); // hoy falla
});
```
- Arreglo sugerido: mover todo `register()` a un trabajo en cola (la petición solo valida + Turnstile + `dispatch`), de modo que la respuesta no dependa del estado del correo.

### [BAJA] R-05 Pantalla MFA: el error del código no está enlazado al campo
- Categoría: accesibilidad (por lectura; no verificado en navegador)
- Dónde: `resources/views/livewire/verificar-mfa.blade.php:172-175` — el `<input id="code">` no lleva `aria-invalid` ni `aria-describedby`, y el `<div class="error-message">` no tiene `id` ni `role="alert"` (el aviso de reenvío de la línea 200 sí lo tiene). Además `outline: none` (`:55`) deja como único indicador de foco el cambio de borde de 1,5 px + un anillo al 20 % de opacidad: cumple 2.4.7 probablemente, pero conviene medir el contraste del anillo (3:1) en el navegador.
- Vector: un lector de pantalla no anuncia «El código ingresado es incorrecto o ha expirado» al fallar (WCAG 3.3.1 / 4.1.3).
- Test que lo reproduce (Playwright):
```ts
test('el error del OTP se anuncia y se asocia al campo', async ({ page }) => {
  // tras iniciar sesión con MFA activa
  await page.fill('#code', '000000'); await page.click('button[type=submit]');
  const input = page.locator('#code');
  await expect(input).toHaveAttribute('aria-invalid', 'true');
  const id = await input.getAttribute('aria-describedby');
  await expect(page.locator(`#${id}`)).toContainText('incorrecto');
});
```
- Arreglo sugerido: `id="code-error" role="alert"` en el mensaje y `aria-invalid`/`aria-describedby` condicionales en el input; usar `outline` sólido en `:focus-visible` en lugar del anillo translúcido.

## Por confirmar
- Login del panel (`app/Filament/Pages/Auth/Ingresar.php:148-215`): límites por cuenta (5/min) y por origen (20/min) con decaimiento de 60 s; no se leyó el flujo completo (respuesta idéntica cuenta inexistente/contraseña errónea, bloqueo prolongado). Con `SEGURIDAD_LIMITAR_INTENTOS` desactivable por env (`config/seguridad.php:21-24`), confirmar que `CredencialesDePlantilla` lo exige en producción (sí lo hace para `mfa.enabled`, `CredencialesDePlantilla.php:85`).
- Recuperación de contraseña del panel (`->passwordReset()` de Filament): no se leyó su throttle ni si el aviso es genérico.
- Páginas `Respaldos`, `SaludDelSistema` y `Metricas`: no se revisó su autorización (¿solo super_admin?) ni si `Respaldos` permite descargar dumps con los correos cifrados + la clave.
- Rendimiento de `Metricas`/widgets: no leído.

## Lo que está bien (breve)
- Lista de espera muy cuidada: correo cifrado (`EncryptedSeguro`) + `email_hash` HMAC con sal; IP solo como HMAC; token de confirmación de 32 bytes guardado como sha256 con índice único y comparación `hash_equals`; vencimiento 72 h y vida máxima; confirmar y dar de baja son POST (no GET que vistas previas de correo disparen); baja firmada RFC 8058; encuesta con URL firmada temporal y respuesta única; borrado real (Ley 21.719).
- Destinatario y contenido del único envío: el destinatario es el correo que la persona escribe, con Turnstile verificado en servidor (URL y secreto desde config, sin SSRF, falla cerrado y comprueba hostname), límites por IP (/64 en IPv6), por dominio y global, enfriamiento de 24 h por buzón normalizado (anti mail-bombing) y comprobación MX en la cola, no en la petición. El trabajo solo lleva el id; el error del transporte se reemplaza por uno genérico para no guardar el correo en `failed_jobs`.
- CSRF sin sesión por `Sec-Fetch-Site`/`Origin`, fallando cerrado; landing sin cookies y con caché pública segura.
- Panel: 404 fuera de la VPN antes que `auth`; proxies de confianza explícitos (solo XFF/Proto, nunca XF-Host); MFA obligatoria con `mfa.enabled` exigido en producción; middleware MFA sin exención para Livewire; rotar la contraseña cierra todas las sesiones; candado contra escalada a super_admin al asignar roles.
- Formulario de la portada con labels, `aria-invalid`, `aria-describedby`, resumen de errores con `role="alert"`, objetivos de 44 px y `prefers-reduced-motion`/`:focus-visible` en `sitio.css`.
- Rendimiento: comunas cacheadas 24 h, índices en `email_hash`, `confirm_token_hash`, `confirm_expires_at`, `confirmed_at`; envío de correo y DNS en cola.
