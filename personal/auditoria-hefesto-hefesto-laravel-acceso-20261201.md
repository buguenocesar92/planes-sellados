# Auditoría hefesto-laravel-acceso (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `93df29d` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-acceso`) · Stack: PHP 8.4, Laravel 13 (illuminate/*), Filament ^5.12, Livewire ^4.4 · Qué hace: puerta de entrada de los paneles (login Filament con topes propios, «Recordarme» que solo recuerda el correo, corte de sesión, rechazo de cookie de recordar, segundo factor por correo propio y middleware `mfa` persistente) · Toca: auth sí / cobro no / datos personales sí (correo, prefijo de IP en sesión, cookie con el correo)
Alcance leído: `src/HefestoAccesoServiceProvider.php`, `src/Http/Middleware/*.php`, `src/Livewire/VerificarMfa.php`, `src/Filament/Ingresar.php`, `src/Support/{Acceso,Exenciones,PrefijoDeRed}.php`, `src/Exenciones/SesionSso.php`, `src/Contratos/*`, `src/Notificaciones/CodigoDeAcceso.php` (firma), `config/acceso.php` (claves), migraciones, marcadores de accesibilidad de `resources/views/livewire/verificar-mfa.blade.php` y `layouts/seguridad.blade.php`.
No se leyó: `src/Candados/CandadosDeAcceso.php` en detalle (solo la lista de casos: es la batería que cada sistema corre), `src/Filament/HefestoAcceso.php`, `resources/views/partials/casillas-hefesto-ui.blade.php`, la suite `tests/`. Nada se ejecutó ni se verificó en navegador.

## Hallazgos

### [MEDIA] ACC-01 El tope de intentos de contraseña se comprueba antes y se cuenta después: peticiones concurrentes lo atraviesan
- Categoría: seguridad (fuerza bruta de contraseña)
- Dónde: `src/Filament/Ingresar.php:68` (`puedeSeguirIntentando` → `RateLimiter::tooManyAttempts` en `:167`), `:81` (`parent::authenticate()`, bcrypt de decenas de ms), `:87` → `:197-198` (el `hit` solo ocurre al fallar). Ventana por omisión `config/acceso.php:52-54` (5 por cuenta / 60 s, sin tope diario).
- Vector: sin cuenta, un atacante dispara N peticiones Livewire `authenticate` en paralelo contra la misma cuenta. Todas leen el contador antes de que ninguna haga `hit`, así que en cada ventana pasan `5 + concurrencia` contraseñas (con varios workers de Octane, decenas). Aun sin concurrencia, el tope por cuenta es 5/min sin tope diario: 7.200 contraseñas al día por cuenta repartiendo IPs (el tope por origen no ayuda con IPs distintas). `hefesto-laravel-mfa` ya corrigió este patrón («hit primero») para el OTP; aquí no.
- Test que lo reproduce:
```php
it('el tope por cuenta no se atraviesa con peticiones intercaladas', function () {
    $admin = User::factory()->create(['password' => Hash::make('correcta')]);
    // Simula concurrencia: todas las comprobaciones antes de cualquier conteo.
    $componentes = collect(range(1, 10))->map(fn () => livewire(Ingresar::class)
        ->set('data.email', $admin->email)->set('data.password', 'mala'));
    RateLimiter::spy();
    $componentes->each->call('authenticate');
    // con «hit primero», a partir del 6.º la credencial ni se comprueba:
    expect(RateLimiter::attempts(Ingresar::llaveDeCuenta($admin->email)))->toBeLessThanOrEqual(5); // hoy: 10
})->group('seguridad');
```
(Para la carrera real: Playwright/`curl --parallel` con 20 POST simultáneos a `/livewire/update` y contar respuestas que no traen el aviso de tope.)
- Arreglo sugerido: `RateLimiter::hit` antes de `parent::authenticate()` y decidir con el contador devuelto; limpiar con `clear` al acertar (ya se hace). Añadir un tope diario por cuenta.

### [MEDIA] ACC-02 `eximir_tokens_api` exime del segundo factor a CUALQUIER token personal de Sanctum, incluido el de alcance total `*`
- Categoría: seguridad (salto de MFA, opt-in)
- Dónde: `src/Http/Middleware/TwoFactorAuthentication.php:83` y `:152-160` (basta `is_a($token, PersonalAccessToken)`); `config/acceso.php:161`.
- Vector: con la opción encendida, quien robe o cree un token personal (de cualquier alcance) opera todas las rutas con `mfa` sin segundo factor. `hefesto-laravel-mfa` ya restringe esto (nunca `*`, solo una lista blanca); aquí no hay restricción alguna.
- Test que lo reproduce:
```php
it('un token con alcance total no exime del segundo factor', function () {
    config()->set('acceso.mfa.eximir_tokens_api', true);
    $u = User::factory()->create();
    $u->withAccessToken($u->createToken('x', ['*'])->accessToken);
    $this->actingAs($u);
    Route::middleware('mfa')->get('/api/x', fn () => 'ok');
    $this->getJson('/api/x')->assertRedirect(route('mfa.verify')); // hoy: 200
});
```
- Arreglo sugerido: portar `entroConTokenPersonalSeguro()` de `hefesto-laravel-mfa` (nunca `*`, lista blanca explícita no vacía).

### [MEDIA] ACC-03 Con el segundo factor apagado, la pantalla MARCA la sesión como verificada: al volver a encenderlo esas sesiones siguen sin segundo factor
- Categoría: seguridad (salto de MFA condicionado)
- Dónde: `src/Livewire/VerificarMfa.php:67-68` (`if (! config('acceso.mfa.activa')) { TwoFactorAuthentication::marcar($usuario); … }`); la marca vive toda la sesión (`TwoFactorAuthentication.php:46-67`) y el corte absoluto de sesión está apagado por omisión (`config/acceso.php:89`).
- Vector: el escenario realista es apagar `MFA_ENABLED` durante una caída del correo. Toda sesión que pase por `/verificar-mfa` mientras tanto (incluida la de quien tenga una contraseña robada) queda marcada; al reencender, no se le pide código hasta que la sesión muera. `hefesto-laravel-mfa` documenta y evita justo esto («apagado deja pasar SIN marcar»).
- Test que lo reproduce:
```php
it('lo que entró con el segundo factor apagado no queda verificado al encenderlo', function () {
    config()->set('acceso.mfa.activa', false);
    $u = User::factory()->create(); $this->actingAs($u);
    livewire(VerificarMfa::class);
    config()->set('acceso.mfa.activa', true);
    expect(TwoFactorAuthentication::estaVerificada($u))->toBeFalse(); // hoy: true
});
```
- Arreglo sugerido: con el control apagado, redirigir sin llamar a `marcar()`.

### [BAJA] ACC-04 El código OTP se comprueba y se consume en dos pasos, y un código heredado en claro da 500
- Categoría: seguridad (endurecimiento)
- Dónde: `src/Livewire/VerificarMfa.php:150-172` (`Hash::check` y luego `forceFill([...null])->save()` sin condición sobre el hash leído; `Hash::check` sin `try`).
- Vector: dos sesiones que presentan el mismo código a la vez pasan las dos (relevante si el código se intercepta: el código no es de un solo uso bajo concurrencia). Con un `two_factor_code` en claro de una versión anterior, `Hash::check` lanza `RuntimeException` (bcrypt verify) y la pantalla responde 500.
- Test que lo reproduce:
```php
it('un código heredado en claro se rechaza sin 500', function () {
    $u = User::factory()->create(); $u->forceFill(['two_factor_code' => '123456', 'two_factor_expires_at' => now()->addMinutes(5)])->save();
    $this->actingAs($u);
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar')->assertHasErrors('code'); // hoy: excepción
});
```
- Arreglo sugerido: portar `CodigoPendiente::comprobar/consumir` de `hefesto-laravel-mfa` (UPDATE condicional por hash y `try` en `Hash::check`).

### [BAJA] ACC-05 La exención `SesionSso` apaga TODOS los controles y no está ligada a la cuenta
- Categoría: seguridad (endurecimiento, opt-in)
- Dónde: `src/Exenciones/SesionSso.php:14` (ignora `$control` y solo mira `session('sso') === true`); se consulta en `TwoFactorAuthentication.php:89`, `AcotarVidaDeSesion.php:21` y `RechazarSesionRecordada.php:20`.
- Vector: una sesión SSO queda exenta también del tope absoluto de vida y del rechazo de la cookie de recordar, no solo del MFA. Y como la marca no guarda el id de la cuenta (a diferencia de la del segundo factor), si el sistema anfitrión hace un `Auth::login` de otra cuenta sin invalidar la sesión, la segunda cuenta hereda la exención.
- Test que lo reproduce:
```php
it('la marca SSO no exime a otra cuenta que entra en la misma sesión', function () {
    config()->set('acceso.exenciones', [SesionSso::class]);
    session(['sso' => true]);
    $this->actingAs(User::factory()->create());
    Route::middleware(['web', 'mfa'])->get('/x', fn () => 'ok');
    $this->get('/x')->assertRedirect(route('mfa.verify')); // hoy: 200
});
```
- Arreglo sugerido: guardar `session(['sso' => (string) Auth::id()])` y comparar con la cuenta; eximir solo `TwoFactorAuthentication::class` salvo que el sistema pida más.

### [BAJA] ACC-06 Propiedades públicas del componente de verificación sin `#[Locked]`
- Categoría: seguridad (endurecimiento)
- Dónde: `src/Livewire/VerificarMfa.php:48-53` (`otpParaMostrar`, `correoEnmascarado`, `minutosDeVigencia`).
- Vector: el navegador puede reescribirlas (`$wire.set('otpParaMostrar', …)`); hoy solo cambia lo que ve el propio usuario, pero `otpParaMostrar` pinta un bloque «código de prueba» con texto arbitrario. El paquete hermano las bloquea.
- Test que lo reproduce:
```php
it('el cliente no puede escribir otpParaMostrar', function () {
    $this->actingAs(User::factory()->create());
    expect(fn () => livewire(VerificarMfa::class)->set('otpParaMostrar', '999999'))
        ->toThrow(\Livewire\Features\SupportLockedProperties\CannotUpdateLockedPropertyException::class); // hoy: no lanza
});
```
- Arreglo sugerido: `#[Locked]` en las tres.

### [BAJA] ACC-07 Sin tope absoluto de sesión ni vigilancia de red por omisión
- Categoría: seguridad (endurecimiento)
- Dónde: `config/acceso.php:89-90` (`duracion_maxima_horas` = 0, `vigilar_red` = false); `src/Http/Middleware/AcotarVidaDeSesion.php:40-46`.
- Vector: una sesión con MFA verificada y actividad constante (o robada por cookie) dura indefinidamente; solo la corta la inactividad.
- Test que lo reproduce:
```php
it('por omisión una sesión no vive más de 12 horas', function () {
    $this->actingAs(User::factory()->create());
    session([AcotarVidaDeSesion::CLAVE_INICIO => now()->subHours(13)->getTimestamp()]);
    Route::middleware(['web', 'sesion.acotada'])->get('/x', fn () => 'ok');
    $this->get('/x')->assertRedirect(); // hoy: 200
});
```
- Arreglo sugerido: valor por omisión razonable (p. ej. 12 h) y dejar el 0 como opción explícita.

## Por confirmar
- **Choque con `hefesto-laravel-mfa`**: ambos paquetes registran la ruta `mfa.verify` en `/verificar-mfa`, el alias `mfa`, la marca `auth.two_factor_verified` y las llaves `mfa:{id}`/`mfa-dia:{id}`. Si un sistema instala los dos, gana el provider que arranque último y los arreglos de uno (hit-primero, PAT `*`, apagado sin marcar) pueden no aplicar. No verifiqué qué sistemas los combinan; conviene que `acceso` delegue el segundo factor en `hefesto-laravel-mfa` o deje de registrar la ruta cuando ese paquete esté presente.
- `paths_exentos` / `rutas_exentas` (`TwoFactorAuthentication.php:115-122`) aceptan comodines sin filtrar: un `'*'` o `'filament.*'` en la configuración de un sistema apaga el segundo factor del panel sin aviso (el paquete `mfa` sí los filtra con `cubreElPanel`).
- El tope por origen usa `request()->ip()` (`Ingresar.php:209`); su eficacia depende de `TrustProxies` del sistema (lo vigila `hefesto-laravel-candados`).
- La cookie `correo_recordado` (90 días, `config/acceso.php:62-64`) guarda el correo cifrado: dato personal en el equipo; aceptable si el aviso de privacidad lo menciona (Ley 21.719).

## Lo que está bien (breve)
Middleware de segundo factor persistente en Livewire y añadido a subidas y previsualizaciones. Marca de MFA ligada al id de la cuenta. Cookie de recordar descartada antes de los guards, sesiones «via remember» cerradas con `invalidate()` + `regenerateToken()`, migración que anula los `remember_token`. Login con topes independientes por cuenta (sin IP) y por origen, y el limitador de fábrica neutralizado con justificación. OTP con `random_int`, guardado como bcrypt, vigencia comprobada antes del hash, `session()->regenerate()` antes de marcar, topes por minuto, por día y de envíos. Notificación encolada y `ShouldBeEncrypted`. `mostrar_codigo` restringido a `local`/`testing`. `Acceso::interruptor` evita que un `.env` vacío apague controles. Vista del código con `label`, `aria-invalid` + `aria-errormessage`, `role="alert"`, foco visible de 3 px y `prefers-reduced-motion` (por lectura; no se midió contraste). Sin secretos en el árbol.
