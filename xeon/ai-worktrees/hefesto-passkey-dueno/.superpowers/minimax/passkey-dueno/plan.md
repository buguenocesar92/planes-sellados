# passkey-dueno — passkey del Dueño como 2FA fuerte en el preset `cuenta-cliente`

Repo: hefesto-scaffold (Hefesto, cuenta `buguenocesar92`). Spec:
`docs/superpowers/specs/2026-12-01-passkey-dueno-cuenta-cliente-design.md`. Solo commits locales con
`git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. Sin push.

> **BORRADOR SIN SELLAR.** Este plan no se sella, y no lleva todavía el marcador de cierre que exige el
> arquitecto, hasta que se cumplan las cuatro compuertas de la spec §2:
> 1. `hefesto/laravel-mfa` 0.3.0 publicada, con passkeys;
> 2. César aprueba las pantallas rediseñadas con la marca ya decidida (paleta de hefesto-studio.cl, estructura de
>    hefesto.css, siempre `var(--hf-*)`; https://claude.ai/artifact/MyFJLBgoqpX1Dci8JPQPzW);
> 3. `nucleo-adopta-mfa` está integrado en develop;
> 4. el preset `cuenta-cliente` de U7 existe en develop (rebanadas 1, 2 y 5).
>
> Además hacen falta las brechas B1 a B3 del paquete (spec §5).
>
> **Al sellar**, la rama de trabajo nace de develop actualizado. Antes de sellar hay que:
> - re-verificar cada `archivo:línea` de abajo, porque hoy apuntan a specs y a la fuente de muni, no a código del
>   preset;
> - correr los comandos de verificación;
> - ajustar los nombres a los que U7 haya fijado.
> El orden de construcción queda **estricto**: las tareas de pantallas (T9 y T10) no empiezan sin el visto bueno de
> César.

## Diagnóstico (1-dic, contra `origin/develop` `a62d497a`)
- `presets/cuenta-cliente/` **no existe** en develop. U7 está solo en spec
  (`feature/cuenta-cliente-al-nucleo-spec` `b33f9e07`). Guard `customer` y modelo `App\Models\Customer`: §5.1. MFA
  opcional: §7.6. Tenant resuelto en el servidor: §5.3.
- La passkey de mfa 0.3.0 se porta de muni `4bc09b0`:
  - `src/Metodos/Passkey.php`: `verificar` compara solo `authenticatable_id`, y `registrar` usa
    `config('…webauthn.rp_id')`, que es estático;
  - `src/Metodos/Passkey/GenerarOpcionesDeRegistro.php`: UV required, resident key required, attestation none,
    `excludeCredentials`;
  - `src/Metodos/Passkey/GenerarOpcionesDeDesafio.php`: rpId estático; en 0.3.0 el desafío pasa a 32 bytes;
  - `src/Metodos/Passkey/ConfigurarCeremonia.php`: orígenes desde configuración;
  - `database/migrations/crear_passkeys.php.stub`: FK a `users`, sin `authenticatable_type`;
  - `src/Support/CodigosDeRecuperacion.php:16,22,37`: 8 códigos `XXXX-XXXX` con `user_id`, sin tipo;
  - `src/Http/Middleware/ExigirSegundoFactor.php:173` (`Auth::user()`) y `PasskeyMfaController` (`request()->user()`)
    usan el guard por omisión.
- Brechas que dependen del paquete (spec §5):
  - **B1:** morph en `passkeys` y `mfa_recovery_codes`;
  - **B2:** contrato `ResuelveRelyingParty`;
  - **B3:** `CounterChecker` con evento.
  Sin ellas, las tareas T3, T5 y T1 quedan en rojo **a propósito**.
- `.superpowers/` está en `.gitignore:54`: el plan se versiona con `git add -f`, igual que
  `.superpowers/minimax/fix-secretos-redirect-fifo/plan.md`.

## Patrones de diseño (Refactoring Guru)
- **Strategy** (ya existe en el paquete): la passkey es una estrategia más detrás de `VerificarMfa` y
  `SelectorDeMetodos`. El preset no agrega estrategias.
- **Adapter:** `ResuelveRelyingPartyDelTenant` adapta el resolvedor de tenant de U7 al contrato del paquete.
- No se agregan otros patrones. Las Actions del preset siguen el estilo de U7 (§5.1).

## Tarea 1 — configuración y rpId desde el tenant (B2)
Agregar `passkeys` a `presets/cuenta-cliente/archivos/config/cuenta.php`:
- `enabled`, con `false` por omisión hasta B1;
- `rp_id` y `rp_name`;
- los valores de sesión **definitivos** de la spec §6.2 bajo `cuenta.sesion`: `sudo_minutos` = 15,
  `app_horas` = 8, `reautenticacion_mfa_minutos` = 60 (1 factor), `absoluta_horas` = 12 y `mfa_obligatoria` = true.
  La IP de la auditoría va truncada o con hash, con el mismo método que fije el núcleo.

Agregar también `app/Support/Account/ResuelveRelyingPartyDelTenant.php`, que implementa el contrato del paquete y
lee el rpId de la configuración del tenant resuelto (nunca de la petición). El binding va en el proveedor del preset.

Test de aceptación (`tests/Feature/Account/Passkeys/RelyingPartyTest.php` del sistema generado):
```php
it('el rpId de las opciones no depende de Host ni de X-Forwarded-Host', function (): void {
    config(['cuenta.passkeys.rp_id' => 'app.ejemplo.test']);
    $duenio = Customer::factory()->verified()->create();

    $opciones = $this->actingAs($duenio, 'customer')
        ->withHeaders(['Host' => 'evil.test', 'X-Forwarded-Host' => 'evil.test'])
        ->postJson(route('cuenta.passkeys.opciones-desafio'))
        ->assertOk()->json();

    expect($opciones['rpId'])->toBe('app.ejemplo.test');
});

it('los orígenes permitidos son exactamente https://<rpId>', function (): void {
    config(['cuenta.passkeys.rp_id' => 'app.ejemplo.test']);
    expect(app(\Hefesto\Mfa\Contratos\ResuelveRelyingParty::class)->origenes())
        ->toBe(['https://app.ejemplo.test']);
});
```
Verificación: `./vendor/bin/pest tests/Feature/Account/Passkeys/RelyingPartyTest.php` en el sistema de prueba que
genere U7 (rebanada 1), más `./vendor/bin/phpstan analyse --memory-limit=2G`.

## Tarea 2 — rutas del Dueño con guard `customer` (B4)
Crear las rutas `/app/cuenta/seguridad/passkeys/{opciones-registro,registrar,opciones-desafio,verificar}` y
`DELETE …/{credential}`:
- middleware `web`, `auth:customer` y un middleware del preset que hace `Auth::shouldUse('customer')`;
- `GastarDesafioDePasskey` antes de `throttle:hefesto-mfa-passkey`;
- controladores delgados que delegan en `PasskeyMfaController` o en las Actions del paquete.

Test de aceptación (`tests/Feature/Account/Passkeys/GuardTest.php`):
```php
it('una sesión de staff no entra a las rutas de passkey del Dueño', function (): void {
    $staff = User::factory()->create();
    $this->actingAs($staff, 'web')
        ->postJson(route('cuenta.passkeys.opciones-registro'))
        ->assertUnauthorized();
});

it('una sesión del Dueño no entra al panel', function (): void {
    $duenio = Customer::factory()->verified()->create();
    $this->actingAs($duenio, 'customer')->get('/admin')->assertForbidden();
});
```
Si U7 fija otra respuesta para el panel (404), se usa esa.

## Tarea 3 — sin cruce de ids entre staff y Dueños (B1)
Solo un test del preset; el arreglo vive en el paquete. Queda **rojo** hasta que el paquete traiga el morph.
Mientras tanto, `cuenta.passkeys.enabled` queda en `false` y el test se marca `->todo()` con el motivo
«pendiente B1 de hefesto/laravel-mfa».

```php
it('una llave o un código del staff #N no vale para el Dueño #N', function (): void {
    $staff = User::factory()->create(['id' => 50]);
    $duenio = Customer::factory()->verified()->create(['id' => 50]);
    $autenticador = new AutenticadorVirtual('app.ejemplo.test');
    $autenticador->registrarPara($staff, guard: 'web');
    $codigos = app(CodigosDeRecuperacion::class)->regenerar($staff);

    $this->actingAs($duenio, 'customer');
    $opciones = $this->postJson(route('cuenta.passkeys.opciones-desafio'))->json();
    $this->postJson(route('cuenta.passkeys.verificar'), ['credential' => $autenticador->firmar($opciones)])
        ->assertUnprocessable();
    expect(app(CodigosDeRecuperacion::class)->verificar($duenio, $codigos[0]))->toBeFalse();
});
```

## Tarea 4 — autenticador virtual y registro
Crear `tests/Support/AutenticadorVirtual.php`, solo con ext-openssl y el CBOR de web-auth, sin dependencias
nuevas. Arma:
- la clave ES256 y la clave COSE;
- `clientDataJSON` con `type`, `challenge` y `origin`;
- `authenticatorData` con `sha256(rpId)`, los flags UP (0x01), UV (0x04) y AT (0x40) y `signCount`;
- `attestationObject` con `fmt: none`.

Banderas configurables: `uv: false`, `origen`, `rpId` y `contador`.

Test de aceptación (`tests/Feature/Account/Passkeys/RegistroTest.php`):
```php
it('registra una llave y muestra los 8 códigos una sola vez', function (): void {
    $duenio = Customer::factory()->verified()->create();
    $a = new AutenticadorVirtual('app.ejemplo.test');
    $this->actingAs($duenio, 'customer')->confirmarClave();

    $op = $this->postJson(route('cuenta.passkeys.opciones-registro'))->assertOk()->json();
    $this->postJson(route('cuenta.passkeys.registrar'), ['credential' => $a->crear($op), 'name' => 'Mac'])->assertOk();

    expect($duenio->passkeys()->count())->toBe(1);
    $this->get(route('cuenta.seguridad'))->assertInertia(fn ($p) => $p->has('codigosRecienCreados', 8));
    $this->get(route('cuenta.seguridad'))->assertInertia(fn ($p) => $p->missing('codigosRecienCreados'));
});

it('rechaza registrar sin contraseña reciente, con opciones del cliente o de otra cuenta', function (): void {
    // tres casos con dataset: sin confirmarClave → 423; `options` en el cuerpo ignorado (las de la sesión mandan);
    // opciones pedidas por otro Dueño en la misma sesión → 422. En los tres, passkeys()->count() === 0.
})->with(['sin-clave', 'options-del-cliente', 'otra-cuenta']);
```

## Tarea 5 — desafío al ingresar, sin correo como 2FA con passkey o TOTP, contador (B3)
Test de aceptación (`tests/Feature/Account/Passkeys/DesafioTest.php`):
```php
it('con passkey el selector no ofrece el correo; al verificar regenera la sesión', function (): void {
    [$duenio, $a] = duenioConLlave();
    $this->post(route('cuenta.ingresar'), credencialesDe($duenio));
    expect(app(SelectorDeMetodos::class)->disponibles($duenio)->pluck('id')->all())
        ->toContain('passkey')->not->toContain('email');

    $antes = session()->getId();
    $op = $this->postJson(route('cuenta.passkeys.opciones-desafio'))->json();
    $this->postJson(route('cuenta.passkeys.verificar'), ['credential' => $a->firmar($op)])->assertOk();
    expect(session()->getId())->not->toBe($antes);
});

it('rechaza y gasta el desafío con UV apagado, otro origen, otro rpId o desafío reusado', function (string $caso): void {
    // cada caso: 422 y un segundo intento con la misma respuesta también 422.
})->with(['sin-uv', 'otro-origen', 'otro-rpid', 'reuso']);

it('un contador menor suspende la llave y deja evento', function (): void {
    [$duenio, $a] = duenioConLlave(contador: 10);
    $a->contador = 3;
    // … 422, evento mfa.passkey_contador_invalido en activity_log, llave suspendida
})->todo('pendiente B3 de hefesto/laravel-mfa');
```

## Tarea 6 — códigos de respaldo
Test (`tests/Feature/Account/Passkeys/CodigosDeRespaldoTest.php`): un solo uso; da igual mayúsculas o minúsculas y
el guion; tope 5 cada 900 s fuera de `mfa-hora` y `mfa-dia`; aviso `CodigoDeRecuperacionUsado` en cola
(`Notification::fake`); no completa un step-up por sí solo.

## Tarea 7 — recuperación por correo con espera de 24 h (B7; decisión de César, 1-dic)
Crear:
- migración del preset `customer_mfa_recoveries`: `customer_id`, `aplicar_en`, `cancelacion_hash` (solo la huella
  del token), `estado` (`pendiente`, `cancelada` o `aplicada`), `motivo_cancelacion` y marcas de tiempo; un índice
  único parcial o un cerrojo que deje **una sola pendiente** por cuenta;
- `app/Actions/Account/RequestCustomerMfaRecovery.php`:
  - solo después de una contraseña correcta;
  - topes de 3 por hora por cuenta y 6 por minuto por IP hasheada;
  - crea la pendiente con `aplicar_en = now()->addHours(24)`, o devuelve la que ya existe **sin reiniciar el
    plazo**;
  - manda en el acto `RecuperacionMfaPedida` (en cola y `ShouldBeEncrypted`), con el enlace firmado para cancelar,
    válido hasta `aplicar_en`;
- `app/Actions/Account/CancelCustomerMfaRecovery.php`: desde el enlace (de un solo uso), desde la pantalla o al
  entrar con una llave o con un código de respaldo. Tope del enlace: 10 por minuto por IP hasheada;
- job `app/Jobs/Account/ApplyCustomerMfaRecovery.php`, que se programa para `aplicar_en`. Es idempotente y corre bajo
  `CerrojoDeCuenta`. Vuelve a comprobar `estado = pendiente` y `aplicar_en <= now()`; si no se cumple, no hace nada.
  Si se cumple:
  - borra passkeys y códigos;
  - fija `sesiones_validas_desde`;
  - revoca los tokens Sanctum;
  - manda `RecuperacionMfaAplicada`;
- eventos `cuenta.mfa_recuperacion_solicitada`, `cuenta.mfa_recuperacion_cancelada` (`motivo`) y
  `cuenta.mfa_recuperacion_aplicada`, sin correo, token ni IP.

Test de aceptación (`tests/Feature/Account/Passkeys/RecuperacionConEsperaTest.php`; reloj congelado):
```php
beforeEach(function (): void {
    Notification::fake();
    [$this->duenio, $this->llave] = duenioConLlave();
    $this->codigos = app(CodigosDeRecuperacion::class)->regenerar($this->duenio);
    $this->otraSesion = sesionParalelaDe($this->duenio);
    $this->token = $this->duenio->createToken('movil', ['cuenta:leer'])->plainTextToken;
    $this->actingAs($this->duenio, 'customer')->trasContrasenaCorrecta();
});

it('pedirla la deja pendiente 24 h y avisa en el acto con enlace de cancelación', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'))->assertAccepted();

    $r = CustomerMfaRecovery::sole();
    expect($r->estado)->toBe('pendiente')
        ->and($r->aplicar_en->equalTo(now()->addHours(24)))->toBeTrue();
    Notification::assertSentTo($this->duenio, RecuperacionMfaPedida::class,
        fn ($n) => str_contains($n->toMail($this->duenio)->actionUrl, 'signature='));
    expect(actividad('cuenta.mfa_recuperacion_solicitada'))->toHaveCount(1);
});

it('no aplica nada antes de las 24 h, aunque el job corra antes', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $this->travel(24 * 60 - 1)->minutes();
    (new ApplyCustomerMfaRecovery(CustomerMfaRecovery::sole()->id))->handle();

    expect($this->duenio->passkeys()->count())->toBe(1)
        ->and(app(CodigosDeRecuperacion::class)->quedan($this->duenio))->toBe(8)
        ->and(CustomerMfaRecovery::sole()->estado)->toBe('pendiente');
    $this->otraSesion->get(route('cuenta.seguridad'))->assertOk();
    $this->withToken($this->token)->getJson('/api/v1/cuenta')->assertOk();
});

it('se cancela desde el enlace del aviso y después el job no aplica nada', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $url = enlaceDeCancelacionEnviadoA($this->duenio);

    $this->get($url)->assertOk();
    $this->get($url)->assertForbidden();               // un solo uso
    $this->travel(25)->hours();
    (new ApplyCustomerMfaRecovery(CustomerMfaRecovery::sole()->id))->handle();

    expect(CustomerMfaRecovery::sole()->estado)->toBe('cancelada')
        ->and($this->duenio->passkeys()->count())->toBe(1);
    expect(actividad('cuenta.mfa_recuperacion_cancelada')->first()->properties['motivo'])->toBe('enlace');
});

it('se cancela sola al entrar con la llave o con un código', function (string $factor): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    entrarCon($this->duenio, $factor, llave: $this->llave, codigo: $this->codigos[0]);
    expect(CustomerMfaRecovery::sole()->estado)->toBe('cancelada');
})->with(['llave', 'codigo']);

it('un enlace de cancelación alterado o vencido se rechaza sin decir si existe la recuperación', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $url = enlaceDeCancelacionEnviadoA($this->duenio);
    $this->get($url.'x')->assertForbidden();
    $this->travel(25)->hours();
    $this->get($url)->assertForbidden();
});

it('pedirla otra vez no reinicia el plazo ni crea otra', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $this->travel(5)->hours();
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'))->assertAccepted();
    expect(CustomerMfaRecovery::count())->toBe(1)
        ->and(CustomerMfaRecovery::sole()->aplicar_en->equalTo(now()->addHours(19)))->toBeTrue();
});

it('a las 24 h aplica todo una sola vez y manda el segundo aviso', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $this->travel(24)->hours();
    $job = new ApplyCustomerMfaRecovery(CustomerMfaRecovery::sole()->id);
    $job->handle();
    $job->handle();                                    // idempotente

    expect($this->duenio->passkeys()->count())->toBe(0)
        ->and(app(CodigosDeRecuperacion::class)->quedan($this->duenio))->toBe(0)
        ->and(CustomerMfaRecovery::sole()->estado)->toBe('aplicada');
    $this->otraSesion->get(route('cuenta.seguridad'))->assertUnauthorized();
    $this->withToken($this->token)->getJson('/api/v1/cuenta')->assertUnauthorized();
    Notification::assertSentToTimes($this->duenio, RecuperacionMfaAplicada::class, 1);
    expect(actividad('cuenta.mfa_recuperacion_aplicada'))->toHaveCount(1);
});

it('el tope de solicitudes responde 429', function (): void {
    foreach (range(1, 3) as $_) {
        $this->postJson(route('cuenta.mfa.recuperacion.pedir'))->assertAccepted();
    }
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'))->assertTooManyRequests();
});

it('la bitácora de la recuperación no guarda correo, token ni IP', function (): void {
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'));
    $url = enlaceDeCancelacionEnviadoA($this->duenio);
    $this->get($url);
    $todo = Activity::query()->where('event', 'like', 'cuenta.mfa_recuperacion_%')->get()->toJson();
    expect($todo)->not->toContain($this->duenio->email)
        ->not->toContain(parse_url($url, PHP_URL_QUERY))
        ->not->toContain('127.0.0.1');
});
```
Los helpers (`duenioConLlave`, `sesionParalelaDe`, `entrarCon`, `enlaceDeCancelacionEnviadoA`, `actividad`) van en
`tests/Support/` del preset. Sus nombres finales se ajustan a U7 al sellar.

Verificación: `./vendor/bin/pest tests/Feature/Account/Passkeys/RecuperacionConEsperaTest.php` en el sistema de
prueba, con `carga-segura`, más PHPStan completo.

Test adicional de la tarea 5 (`tests/Feature/Account/Passkeys/CorreoNoEsFactorTest.php`; aprobado por César,
1-dic: con passkey o TOTP el correo deja de ser factor de ingreso y queda solo para recuperar):
```php
it('con passkey o TOTP el correo no es factor de ingreso', function (string $fuerte): void {
    $duenio = $fuerte === 'passkey' ? duenioConLlave()[0] : duenioConTotp();
    $this->post(route('cuenta.ingresar'), credencialesDe($duenio));

    expect(app(SelectorDeMetodos::class)->disponibles($duenio)->pluck('id')->all())->not->toContain('email');
    Notification::fake();
    $this->postJson(route('hefesto-mfa.codigo.enviar'), ['metodo' => 'email'])->assertUnprocessable();
    Notification::assertNothingSent();
    $this->postJson(route('hefesto-mfa.verificar'), ['metodo' => 'email', 'codigo' => '123456'])
        ->assertUnprocessable();
    $this->get(route('cuenta.mfa.desafio'))->assertDontSee('Enviar un código a mi correo');
})->with(['passkey', 'totp']);

it('sin factor fuerte el correo sí es factor de ingreso', function (): void {
    $duenio = Customer::factory()->verified()->create();
    $this->post(route('cuenta.ingresar'), credencialesDe($duenio));
    expect(app(SelectorDeMetodos::class)->disponibles($duenio)->pluck('id')->all())->toContain('email');
});

it('con factor fuerte, el correo sigue sirviendo para pedir la recuperación', function (string $fuerte): void {
    $duenio = $fuerte === 'passkey' ? duenioConLlave()[0] : duenioConTotp();
    $this->post(route('cuenta.ingresar'), credencialesDe($duenio));
    $this->postJson(route('cuenta.mfa.recuperacion.pedir'))->assertAccepted();
})->with(['passkey', 'totp']);
```
Los nombres de ruta del paquete (`hefesto-mfa.*`) se ajustan a los de 0.3.0 al sellar. `duenioConTotp()` va en
`tests/Support/` y usa el alta de TOTP del paquete.

## Tarea 8 — quitar una llave y cerrar las otras sesiones
Test (`tests/Feature/Account/Passkeys/RevocacionTest.php`):
- quitar con contraseña → `mfa.metodo_quitado` y aviso `MetodoMfaCambiado`;
- `cerrar_otras=1` → otra sesión del mismo Dueño recibe 401;
- quitar una llave ajena (otro `credential_id`) → 404;
- al quitar la última llave **sin TOTP**, el selector vuelve a ofrecer `email`; **con TOTP**, no lo ofrece y el
  2FA es el TOTP.

## Tarea 8b — valores de sesión definitivos (spec §6.2)
Test de aceptación (`tests/Feature/Account/SesionDelDuenioTest.php`, reloj congelado):
```php
it('el sudo vence a los 15 min', function (): void {
    [$duenio] = duenioConLlave();
    $this->actingAs($duenio, 'customer')->confirmarClave();
    $this->travel(14)->minutes();
    $this->postJson(route('cuenta.passkeys.opciones-registro'))->assertOk();
    $this->travel(2)->minutes();
    $this->postJson(route('cuenta.passkeys.opciones-registro'))->assertStatus(423);
});

it('pasada 1 h, lo que exige MFA pide reautenticar con un factor', function (): void {
    [$duenio] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    $this->travel(61)->minutes();
    $this->get(route('cuenta.seguridad'))->assertRedirect(route('cuenta.reautenticar'));
});

it('la sesión vence a las 8 h sin uso y a las 12 h en cualquier caso', function (): void {
    [$duenio] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    foreach (range(1, 11) as $_) {                      // uso continuo: renueva la sesión de 8 h
        $this->travel(59)->minutes();
        reautenticarConUnFactor($this, $duenio);
        $this->get(route('cuenta.inicio'))->assertOk();
    }
    $this->travel(60)->minutes();                       // pasa las 12 h absolutas
    $this->get(route('cuenta.inicio'))->assertRedirect(route('cuenta.ingresar'));
});

it('ninguna operación deja al Dueño sin MFA', function (bool $conTotp): void {
    [$duenio, $llave] = duenioConLlave();
    if ($conTotp) {
        activarTotp($duenio);
    }
    quitarLlave($this, $duenio, $llave);
    $metodos = app(SelectorDeMetodos::class)->disponibles($duenio)->pluck('id')->all();
    expect($metodos)->not->toBeEmpty()
        ->and($metodos)->toContain($conTotp ? 'totp' : 'email');
    if ($conTotp) {
        expect($metodos)->not->toContain('email');
    }
    $this->post(route('cuenta.mfa.desactivar'))->assertNotFound();
})->with(['sin TOTP' => false, 'con TOTP' => true]);

// Las 4 acciones con step-up, literal de la decisión de César (1-dic): «exportar PII, cambiar MFA o passkeys,
// gestionar tokens y cambiar datos de pago». Step-up = una verificación MFA fresca (passkey o, sin passkey, el código
// por correo) dentro de la ventana de sudo de 15 min, además de la sesión.
dataset('acciones_con_step_up', [
    'exportar PII'              => ['post',   'cuenta.exportar',                  []],
    'cambiar MFA: agregar llave' => ['post',   'cuenta.passkeys.opciones-registro', []],
    'cambiar MFA: quitar llave'  => ['delete', 'cuenta.passkeys.destroy',          ['credential' => 'cred-a']],
    'cambiar MFA: códigos'       => ['post',   'cuenta.mfa.codigos.regenerar',     []],
    'gestionar tokens: crear'    => ['post',   'cuenta.tokens.store',              []],
    'gestionar tokens: revocar'  => ['delete', 'cuenta.tokens.destroy',            ['token' => 1]],
    'cambiar datos de pago'      => ['put',    'cuenta.pago.update',               []],
]);

it('sin step-up fresco, cada una de las 4 acciones se rechaza y no cambia nada', function (string $metodo, string $ruta, array $params): void {
    [$duenio] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    $this->travel(16)->minutes();                       // la verificación MFA ya no es fresca
    $antes = huellaDeEstado($duenio);                   // llaves, códigos, tokens, datos de pago, exportaciones en cola

    $this->json($metodo, route($ruta, $params))->assertStatus(423)->assertJson(['requiere' => 'step-up']);

    expect(huellaDeEstado($duenio->fresh()))->toBe($antes);
})->with('acciones_con_step_up');

it('con step-up fresco, cada una de las 4 acciones pasa', function (string $metodo, string $ruta, array $params): void {
    [$duenio, $llave] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    hacerStepUp($this, $duenio, $llave);                // passkey verificada recién

    $respuesta = $this->json($metodo, route($ruta, $params));

    expect($respuesta->status())->not->toBeIn([401, 403, 423]);
})->with('acciones_con_step_up');

it('el step-up vence a los 15 min, igual que el sudo', function (): void {
    [$duenio, $llave] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    hacerStepUp($this, $duenio, $llave);
    $this->travel(14)->minutes();
    $this->postJson(route('cuenta.exportar'))->assertSuccessful();
    $this->travel(2)->minutes();
    $this->postJson(route('cuenta.exportar'))->assertStatus(423);
});

it('una acción fuera de la lista no pide step-up', function (): void {
    [$duenio] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    $this->travel(16)->minutes();
    $this->get(route('cuenta.seguridad'))->assertOk();
});

it('la auditoría guarda la IP truncada o con hash, nunca en claro', function (): void {
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.77']);
    [$duenio] = duenioConLlave();
    ingresarConMfa($this, $duenio);
    expect(Activity::all()->toJson())->not->toContain('203.0.113.77');
});
```
Los nombres de ruta de exportar (U7 `ExportCustomerData`), tokens (U7 §7.7) y datos de pago se ajustan a los
que existan al sellar; si «cambiar datos de pago» todavía no tiene ruta en el preset, su caso del dataset queda
en rojo y se reporta, no se borra. `huellaDeEstado`, `ingresarConMfa` y `hacerStepUp` van en `tests/Support/`.
La reautenticación, el tope de 8 h y el de 12 h pueden venir del núcleo o de U7. Si ya existen ahí, esta tarea solo
agrega los tests para el Dueño y no duplica el mecanismo.

## Tarea 9 — páginas Inertia + React + TS (SOLO tras el visto bueno de César)
Crear `resources/js/Pages/Cuenta/Seguridad/{Llaves,AgregarLlave}.tsx` y `resources/js/Pages/Cuenta/DesafioLlave.tsx`,
fieles al diseño aprobado, con:
- **solo `var(--hf-*)`** y el espejo React de los componentes `x-hefesto::*` del kit: ningún color hexadecimal ni
  fuente fija en el código. Marca decidida por César: paleta de hefesto-studio.cl y estructura de `hefesto.css`;
- ningún componente o token inventado: si falta, se pide a dev-2c y la tarea queda bloqueada en ese punto (hoy:
  P1 a P5 de la spec §8, solo para la variante del sitio);
- el hook `resources/js/cuenta/usePasskey.ts`, portado de `hefesto-mfa-passkeys.js`: solo API nativa
  (`parseCreationOptionsFromJSON` y `parseRequestOptionsFromJSON`), sin `console.*` y sin librerías nuevas;
- Data classes (`spatie/laravel-data`) con los tipos TS generados por `typescript-transformer`, nunca escritos a
  mano.

Verificación:
- `npx tsc --noEmit` y PHPStan;
- capturas en escritorio y móvil, claro y oscuro, con los cuatro estados interactivos;
- `revisor-a11y` (WCAG 2.2 AA, 3.3.8).

## Tarea 10 — e2e Playwright
Crear `e2e/tests/cuenta-passkey.spec.ts`:
- Chromium headless con `--disable-webgl --disable-3d-apis` y `reducedMotion: 'reduce'`;
- autenticador virtual de CDP (`WebAuthn.enable`, `WebAuthn.addVirtualAuthenticator` con `ctap2`, `internal`,
  `hasResidentKey`, `hasUserVerification` e `isUserVerified: true`);
- `browser.close()` en `afterAll` y en `finally`.

Recorridos de la spec §7.2, más axe. Se corre con `carga-segura`.

## Tarea 11 — el generador
Test `tests/Generador/CuentaClientePasskeysTest.php`. `scaffold new --con=cuenta-cliente` debe generar:
- la configuración `cuenta.passkeys`;
- las rutas;
- el binding de `ResuelveRelyingParty`;
- el `AutenticadorVirtual`.

El sistema generado tiene que pasar `pest` y PHPStan nivel 8.

Verificación: `./vendor/bin/pest tests/Generador/CuentaClientePasskeysTest.php`.

## Verificación final
- PHPStan nivel 8 completo y la suite Pest del sistema generado.
- `tsc --noEmit` y Playwright.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
- Revisión del arquitecto (zona sensible: auth y MFA): la aprobación provisional la confirma otra casa.

## Restricciones del constructor (regla de dev-8a, 1-dic)
- **Prohibido `docker`** y cualquier inspección de contenedores o procesos ajenos (`docker inspect`, `docker exec`,
  `ps e`, `/proc/<pid>/environ` y similares).
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores, y prohibido leer `.env`.
- **Prohibido editar `verificacion.txt` a mano:** solo lo escribe `verificar.sh`.
- **El motor de pruebas queda fijo:** Pest para PHP (`./vendor/bin/pest` con la ruta del test de cada tarea),
  Playwright para e2e (T10), `tsc --noEmit` para TS y PHPStan nivel 8. No se cambia de motor, ni de configuración del
  motor, para pasar un test.
- **Antes de cada `revisar`**, el arquitecto corre
  `grep -nE 'docker|inspect|_PASSWORD'` sobre el diff de la rama, los logs del constructor y `verificacion.txt`.
  Si aparece algo, no se revisa: se reporta al coordinador.

## Al sellar (reglas vigentes de César, `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`)
- **Zona sensible** (auth, MFA, datos personales): la crítica del plan la hace **Copilot** con `copilot-worker`, en
  un directorio temporal con el plan y los archivos que cita, y `COPILOT_CUENTA=buguenocesar92`. El veredicto
  (`CRITICA: SIN_OBJECIONES` u `OBJECIONES`) se anota acá; con objeciones se corrige y se vuelve a criticar. Opus de
  solo lectura solo si Copilot falla.
- **Construcción:** primero `bash $S/minimax-construye.sh passkey-dueno`, dentro del envoltorio de carga de la
  sesión. Si falla, se reporta el mensaje exacto al coordinador y recién entonces se usa sonnet o haiku headless.
  Nunca fable.
- **Revisión:** `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto`, precedida del grep de «Restricciones del constructor».
- **Carga:** un solo trabajo pesado a la vez; nada nuevo con la carga de 1 min sobre 40; sin nice ni ionice.
- **Publicación:** PR a develop de a uno, sin tags, sin `--delete-branch`; las pantallas paran antes de main.

## Fuera de alcance
- Arreglar B1, B2 y B3 dentro del paquete (es trabajo del carril `mfa-totp-passkeys` o de la 0.3.1).
- Passkeys del staff en Filament, ingreso sin contraseña, TOTP, Telegram y WhatsApp en `/app`, y migrar el portal.
- Tocar `config/hefesto-mfa.php` del núcleo o la adopción del paquete (carril `nucleo-adopta-mfa`).
- Subir `CARGA_MAX_TRABAJOS` o cualquier cupo de `carga-segura`.
- Tocar la skill del arquitecto o sus scripts.
