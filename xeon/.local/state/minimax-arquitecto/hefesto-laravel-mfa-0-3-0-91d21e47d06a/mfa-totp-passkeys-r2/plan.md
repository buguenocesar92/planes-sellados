# Plan `mfa-totp-passkeys`: métodos fuertes de la 0.3.0 (portado de muni v1.26.3 + correcciones)

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`. Va **después de `mfa-recuperacion-64bits`
aprobado** (orden: `mfa-canales` → `mfa-recuperacion-64bits` → este → `mfa-dueno-polimorfico` →
`mfa-valores-cesar` → `mfa-canales-debiles` → `mfa-ui-metodos`). Mismo worktree y misma rama (`feature/mfa-todos-los-canales`).

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md` («Reglas para el constructor»):
- fuente muni **4bc09b0** solo por `git show`/`git archive`, sin escribir en el repo muni;
- reemplazo de prefijos y marca;
- **prohibido subir o exportar `CARGA_MAX_*`**;
- todo lo pesado por `~/bin/carga-segura mfa-totp-passkeys -- …`;
- commits en español con `git -c core.fsmonitor=false commit --only`, sin atribución a IA;
- nunca `stash`, nunca leer `.env`, no tocar planes ni tests de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea.

**Dependencias.** `spatie/laravel-passkeys ^1.8`, `web-auth/webauthn-lib ^5.3.1` y `pragmarx/google2fa ^9.1`
ya las instala la T2a del slug 1. Este slug no agrega paquetes: si `composer.json` cambia, es un error.

v2 (2026-12-01): incorpora la crítica de Opus (agy sin sesión): objeciones 1, 8, 12, 13, 15 y 19.

## Diagnóstico

1. **No hay métodos fuertes en Hefesto.** Tras el slug 1, el registro solo tiene `Email` y `Recuperacion`.
   Muni los tiene en `src/Metodos/{Totp,Passkey}.php`, `src/Metodos/Passkey/*`,
   `src/Http/Controllers/PasskeyMfaController.php`, `src/Http/Middleware/GastarDesafioDePasskey.php`,
   `src/Support/GuionDePasskeys.php`, `resources/js/muni-mfa-passkeys.js` y las migraciones
   `agregar_totp_a_users` y `crear_passkeys`. Se registran en `src/MuniMfaServiceProvider.php:85-86,151-172`.
2. **TOTP, alta reutilizable.** Muni `src/Metodos/Totp.php:62` confirma el alta con `verifyCode($code, $secret)`
   sin anti-reuso: el mismo código sirve después para el ingreso, dentro de la ventana.
3. **TOTP, secreto en claro si el anfitrión no usa el trait de Filament.** Muni `src/Metodos/Totp.php:66` guarda
   con `saveAppAuthenticationSecret()`. El trait `InteractsWithAppAuthentication` de Filament ya castea
   `app_authentication_secret => encrypted`
   (`vendor/filament/filament/src/Auth/MultiFactor/App/Concerns/InteractsWithAppAuthentication.php:19`), pero
   un anfitrión que implementa `HasAppAuthentication` a mano, sin el trait ni el cast, guarda el secreto en
   claro.
4. **El anti-reuso de Filament es por paso de tiempo, no por código.** `AppAuthentication::verifyCode(...,
   shouldPreventCodeReuse: true)` (`AppAuthentication.php:173-208`) guarda en caché el último paso aceptado por
   secreto y rechaza ese paso y los anteriores. Google2FA usa `time()` nativo: **`$this->travel()` no mueve
   TOTP**. Los tests usan `oathTotp($secreto, $g2fa->getTimestamp() ± n)` en vez de viajar en el tiempo.
5. **Desafío de passkey corto.** Muni `src/Metodos/Passkey/GenerarOpcionesDeDesafio.php:29` usa
   `challenge: Str::random()` (16 caracteres alfanuméricos, unos 95 bits). WebAuthn recomienda al menos 16
   bytes aleatorios.
6. **Lo que se verificó correcto en muni y se conserva:**
   - rpId y orígenes de configuración (`config/muni-mfa.php:239-241`, `ConfigurarCeremonia.php:14-17`);
   - `userVerification=REQUIRED`;
   - dueño comprobado (`Passkey.php:111-120`);
   - desafío con `pull` y gastado en `finally` (`GastarDesafioDePasskey.php:25-32`);
   - opciones de registro con dueño y que el cliente nunca manda (`Passkey.php:140-156,219-238`).
7. **Sin aviso al agregar o quitar.** Lo exige la T7 del slug 1 (`MetodoMfaCambiado`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** (el mismo del slug 1). TOTP y passkey son dos
  estrategias más de `MetodoMfa`, y se suman a correo, recuperación, Telegram y WhatsApp: hay más de 3 casos.
  No se introduce ningún patrón nuevo.
- Regla de conveniencia: «Usa el patrón Strategy cuando quieras utilizar distintas variantes de un algoritmo
  dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución». Enlace:
  https://refactoring.guru/es/design-patterns/strategy

## Tarea 1: TOTP (portado + alta no reutilizable + cifrado obligatorio)

**Archivos:**
- `src/Metodos/Totp.php`;
- migración `agregar_totp_a_users` (con `if (! Schema::hasColumn(...))`);
- binding `Totp` con `AppAuthentication::make()->codeWindow(1)`;
- `AdaptadorDeMetodoMfa(Totp)` en el registro, en la posición de muni;
- config `canales.totp.{enabled=true,priority=200}`;
- `tests/Fixtures/Usuario.php`: usa `InteractsWithAppAuthentication` (que ya castea `encrypted`) y oculta el
  campo, como el de muni.
- Fixture nuevo `tests/Fixtures/UsuarioSinCifrarTotp.php`: extiende `Authenticatable` sobre la tabla `users`,
  implementa `HasAppAuthentication` **a mano, sin el trait y sin cast**: `getAppAuthenticationSecret()` lee el
  atributo, `saveAppAuthenticationSecret()` lo guarda tal cual y `getAppAuthenticationHolderName()` devuelve el
  correo.

**Correcciones:**
1. `registrar` confirma el código de alta con `verifyCode($code, $secret, shouldPreventCodeReuse: true)`: así el
   paso del alta queda gastado en la caché de Filament y ese código (o uno anterior) no pasa un `verificar`
   posterior.
2. `Totp::secretoProtegido(Authenticatable $u): bool` es verdadero si el modelo castea
   `app_authentication_secret` como `encrypted` (o `encrypted:*`, o con una clase castable de cifrado).
   - `registrar` lanza `LogicException('El modelo debe cifrar app_authentication_secret (cast encrypted).')`
     si no está protegido, **antes** de guardar nada.
   - `registrado` devuelve `false` si no está protegido.
3. `#[\SensitiveParameter]` en `verificar($credencial)` y en `$datos` de `registrar`.
4. Al registrar con éxito se envía `MetodoMfaCambiado('totp','agregado')`. Al quitar, el aviso de
   `SelectorDeMetodos::quitar` del slug 1.

**Test de aceptación** `tests/Feature/TotpAbusoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Hefesto\Mfa\Tests\Fixtures\UsuarioSinCifrarTotp;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;

beforeEach(function (): void {
    Notification::fake();
    $this->totp = app(Totp::class);
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
    $this->secreto = $this->totp->nuevoSecreto();
    $this->g2fa = new Google2FA;
});

/** Código del paso anterior: válido en la ventana ±1, y deja libre el paso actual. */
function tapCodigoPrevio(Google2FA $g2fa, string $secreto): string
{
    return $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1);
}

it('el código usado para dar de alta no sirve después para entrar (reuso)', function (): void {
    $codigo = $this->g2fa->getCurrentOtp($this->secreto);
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => $codigo]);

    expect($this->totp->verificar($this->cuenta->fresh(), $codigo))->toBeFalse();
});

it('un código válido sirve una sola vez', function (): void {
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => tapCodigoPrevio($this->g2fa, $this->secreto)]);
    $codigo = $this->g2fa->getCurrentOtp($this->secreto);

    expect($this->totp->verificar($this->cuenta->fresh(), $codigo))->toBeTrue()
        ->and($this->totp->verificar($this->cuenta->fresh(), $codigo))->toBeFalse();
});

it('un código vencido (fuera de la ventana ±1) no sirve', function (): void {
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => tapCodigoPrevio($this->g2fa, $this->secreto)]);
    $viejo = $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp() - 3);

    expect($this->totp->verificar($this->cuenta->fresh(), $viejo))->toBeFalse();
});

it('fuerza bruta: códigos al azar no pasan', function (): void {
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => tapCodigoPrevio($this->g2fa, $this->secreto)]);
    $validos = [
        $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp()),
        $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp() + 1),
    ];

    foreach (['000000', '111111', '123456', '999999'] as $intento) {
        if (! in_array($intento, $validos, true)) {
            expect($this->totp->verificar($this->cuenta->fresh(), $intento))->toBeFalse();
        }
    }
});

it('el secreto queda cifrado en la base, nunca en claro', function (): void {
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => $this->g2fa->getCurrentOtp($this->secreto)]);

    $crudo = (string) DB::table('users')->where('id', $this->cuenta->id)->value('app_authentication_secret');

    expect($crudo)->not->toBe('')->and($crudo)->not->toContain($this->secreto);
});

it('falla cerrado si el modelo anfitrión no cifra el secreto', function (): void {
    $sinCifrar = UsuarioSinCifrarTotp::query()->findOrFail($this->cuenta->id);

    expect(fn () => $this->totp->registrar($sinCifrar, ['secret' => $this->secreto, 'code' => $this->g2fa->getCurrentOtp($this->secreto)]))
        ->toThrow(LogicException::class);
    expect(DB::table('users')->where('id', $this->cuenta->id)->value('app_authentication_secret'))->toBeNull()
        ->and($this->totp->registrado($sinCifrar))->toBeFalse();
});

it('avisa por correo al agregar el método', function (): void {
    $this->totp->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => $this->g2fa->getCurrentOtp($this->secreto)]);

    Notification::assertSentTo($this->cuenta, MetodoMfaCambiado::class,
        fn (MetodoMfaCambiado $aviso) => $aviso->toArray($this->cuenta) === ['metodo' => 'totp', 'accion' => 'agregado']);
});
```

**Tests portados:** `MfaTotpTest`, `MetodosDeVerificacionTotpTest` (la parte de servidor; la vista llega en el
slug 4) y los diferidos del slug 1 que necesitaban TOTP (ver su `verificacion.txt`).

**Verificación:** `bash $S/verificar.sh mfa-totp-passkeys-r2 1 '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/TotpAbusoTest.php tests/Feature/MfaTotpTest.php'`.
Primero `--rojo` y después verde.

## Tarea 2: passkeys (portado + desafío de 32 bytes)

**Archivos:**
- `src/Metodos/Passkey.php` y `src/Metodos/Passkey/{ConfigurarCeremonia,GenerarOpcionesDeRegistro,GenerarOpcionesDeDesafio}.php`;
- `src/Http/Controllers/PasskeyMfaController.php` y `src/Http/Middleware/GastarDesafioDePasskey.php`;
- `src/Support/GuionDePasskeys.php` y `resources/js/hefesto-mfa-passkeys.js` (`window.HefestoMfaPasskeys`);
- `resources/views/partials/passkeys-script.blade.php`;
- la migración `crear_passkeys`;
- las rutas `hefesto-mfa.passkey.{options,verify,register.options,register}` (con los paths bajo el prefijo
  del slug 1) y el limitador `hefesto-mfa-passkey`;
- la sobrescritura de `passkeys.*` en el proveedor;
- config `webauthn.{rp_id,rp_name,origenes_permitidos}` y `canales.passkey.{enabled=true,priority=300}`;
- `AdaptadorConDesafio(Passkey)` primero en el registro.

**Correcciones:**
1. En `GenerarOpcionesDeDesafio` y en `GenerarOpcionesDeRegistro`, el challenge sale de `random_bytes(32)`. Si
   la clase de la librería espera un string binario, pásale los bytes crudos; si espera otra cosa, usa el tipo
   que pida la firma de `web-auth/webauthn-lib` 5.x **instalada**, revisando su código en `vendor/`.
2. El `rpId` **nunca** sale del request: solo de `config('hefesto-mfa.webauthn.rp_id')`.
3. `MetodoMfaCambiado('passkey','agregado')` al registrar. Quitar pasa por el selector.
4. `#[\SensitiveParameter]` en `verificar($credencial)`.

**Test de aceptación** `tests/Feature/PasskeyAbusoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Metodos\Passkey;
use Hefesto\Mfa\Metodos\Passkey\GenerarOpcionesDeDesafio;
use Hefesto\Mfa\Metodos\Passkey\GenerarOpcionesDeRegistro;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

function pkaPasskeyDe(Usuario $dueno): PasskeyModel
{
    return (new PasskeyModel)->forceFill(['authenticatable_id' => $dueno->getKey()]);
}

function pkaBuscador(?PasskeyModel $passkey): void
{
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn($passkey);
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);
}

function pkaB64(string $valor): string
{
    return (string) base64_decode(strtr($valor, '-_', '+/').str_repeat('=', (4 - strlen($valor) % 4) % 4), true);
}

it('el desafío tiene al menos 32 bytes aleatorios y cambia en cada pedido', function (): void {
    $this->actingAs(Usuario::factory()->create());
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');

    $uno = json_decode(app(GenerarOpcionesDeDesafio::class)->execute(), true);
    $dos = json_decode(app(GenerarOpcionesDeDesafio::class)->execute(), true);

    expect(strlen(pkaB64((string) $uno['challenge'])))->toBeGreaterThanOrEqual(32)
        ->and($uno['challenge'])->not->toBe($dos['challenge'])
        ->and($uno['userVerification'])->toBe('required');
});

it('las opciones de REGISTRO también llevan un desafío de al menos 32 bytes', function (): void {
    $cuenta = Usuario::factory()->create();
    $this->actingAs($cuenta);
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');

    $opciones = json_decode(app(GenerarOpcionesDeRegistro::class)->execute($cuenta), true);

    expect(strlen(pkaB64((string) $opciones['challenge'])))->toBeGreaterThanOrEqual(32)
        ->and($opciones['rp']['id'])->toBe('panel.ejemplo.test');
});

it('el rpId sale de la configuración aunque el Host del request diga otra cosa', function (): void {
    $this->actingAs(Usuario::factory()->create());
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');

    $respuesta = $this->withHeader('Host', 'atacante.example')
        ->getJson(route('hefesto-mfa.passkey.options'));

    expect($respuesta->json('rpId'))->toBe('panel.ejemplo.test');
});

it('vinculación ajena: rechaza una passkey válida de otra cuenta', function (): void {
    $victima = Usuario::factory()->create();
    $atacante = Usuario::factory()->create();
    pkaBuscador(pkaPasskeyDe($atacante));
    $this->actingAs($victima);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');

    expect(app(Passkey::class)->verificar($victima, '{"id":"cred-del-atacante"}'))->toBeFalse();
});

it('reuso: el desafío se gasta al primer intento, acierte o falle', function (): void {
    $cuenta = Usuario::factory()->create();
    pkaBuscador(pkaPasskeyDe($cuenta));
    $this->actingAs($cuenta);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');

    expect(app(Passkey::class)->verificar($cuenta, '{"id":"cred"}'))->toBeTrue()
        ->and(app(Passkey::class)->verificar($cuenta, '{"id":"cred"}'))->toBeFalse();
});

it('fuerza bruta: el limitador propio corta a las 10 peticiones por minuto', function (): void {
    $this->actingAs(Usuario::factory()->create());
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');

    foreach (range(1, 10) as $vez) {
        $this->postJson(route('hefesto-mfa.passkey.verify'), ['credential' => '{}']);
    }

    $this->postJson(route('hefesto-mfa.passkey.verify'), ['credential' => '{}'])->assertStatus(429);
});
```

El cuerpo de `hefesto-mfa.passkey.verify` es `credential`, como en muni (`PasskeyMfaController.php:104`). Si `OPCIONES_DE_DESAFIO` tiene otro nombre en muni, usa el de
muni en el **código**. Si el test de aceptación no coincide con ese nombre, déjalo anotado en `bloqueo.md`:
el arquitecto corrige el test. No lo edites tú.

**Tests portados:** `MfaTopesTodosLosMetodosTest` (adaptado a los topes de fallos de la T6 del slug 1),
`AjustesExigenFactorFuerteTest`, `AjustesPidenElFactorQueFaltaTest`, `MfaPasskeyTest`, `MfaPasskeyDuenoTest`, `MfaPasskeyLimitadorPropioTest`,
`MfaPasskeySinDuplicadosTest`, `MetodosDeVerificacionPasskeyTest` (servidor), `MfaRegistroConcurrenteTest`,
`MfaRegistroExigeSegundoFactorTest`, `MfaEstadoDeRegistroConDuenoTest` y
`MetodosDeVerificacionDesdeElRegistroTest`, con sus fixtures (`create_passkeys_table` y los
`Fixtures/bin/*` que usen).

**Verificación:** `bash $S/verificar.sh mfa-totp-passkeys-r2 2 '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/PasskeyAbusoTest.php'`,
y después la suite completa.

## Tarea 3: topes de fallos para TOTP; passkey fuera de las ventanas

TOTP es adivinable (10^6 códigos, ventana ±1): entra en los dos topes de fallos de la T6 del slug 1 (hora y
día). La passkey no es adivinable y queda **fuera** de esas ventanas, con su limitador por minuto. Así, quien
tenga la contraseña y agote los topes con TOTP no deja a la víctima sin su passkey.

**Archivos:** `src/Support/DesafioMfa.php` (decide la ventana por un método del contrato o por una lista en
config `metodos_no_adivinables` = `['passkey']`; **no** por `instanceof` de la clase concreta), y lo que el
test exija.

**Test de aceptación** `tests/Feature/TopesTotpYPasskeyTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Passkey;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\DesafioMfa;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.intentos_por_minuto', 1000);
    config()->set('hefesto-mfa.intentos_por_hora', ['maximo' => 3, 'segundos' => 3600]);
    config()->set('hefesto-mfa.intentos_por_dia', ['maximo' => 5, 'segundos' => 86400]);
    Notification::fake();
    $this->g2fa = new Google2FA;
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
    $this->secreto = app(Totp::class)->nuevoSecreto();
    app(Totp::class)->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp() - 1)]);
});

function ttpFallarTotp(int $veces): void
{
    foreach (range(1, $veces) as $vez) {
        livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', '000000')->call('verificar');
    }
}

it('fuerza bruta de TOTP: tres fallos en la hora bloquean aunque llegue el código correcto', function (): void {
    ttpFallarTotp(3);

    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->getCurrentOtp($this->secreto))->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('fuerza bruta lenta de TOTP: el tope de 24 h acumula entre horas', function (): void {
    ttpFallarTotp(3);
    $this->travel(3601)->seconds();
    ttpFallarTotp(2);
    $this->travel(3601)->seconds();

    // travel() mueve los contadores (caché) pero no google2fa: el código actual sigue siendo válido.
    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->getCurrentOtp($this->secreto))->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('con los topes agotados por TOTP, la passkey sigue entrando', function (): void {
    ttpFallarTotp(6);
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn((new PasskeyModel)->forceFill(['authenticatable_id' => $this->cuenta->getKey()]));
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');

    expect(app(DesafioMfa::class)->verificar($this->cuenta, app(Passkey::class), '{"id":"cred"}'))->toBeTrue()
        ->and(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});
```

**Verificación:** `bash $S/verificar.sh mfa-totp-passkeys-r2 3 '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/TopesTotpYPasskeyTest.php'`.
Primero `--rojo` y después verde.

## Tarea 4: step-up con dos canales reales (correo + TOTP; TOTP + passkey)

Sin código nuevo de producción salvo que el test lo exija: el step-up es el de muni (`src/Support/StepUp.php`).

**Test de aceptación** `tests/Feature/StepUpConDosCanalesRealesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\StepUp;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.step_up.enabled', true);
    Notification::fake();
    $this->g2fa = new Google2FA;
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
    $this->secreto = app(Totp::class)->nuevoSecreto();
    // Alta con el paso anterior: el actual queda libre (google2fa usa time(); travel() no lo mueve).
    app(Totp::class)->registrar($this->cuenta, ['secret' => $this->secreto, 'code' => $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp() - 1)]);
});

it('con step-up, correo y TOTP: un solo factor no marca la sesión; los dos sí', function (): void {
    $this->cuenta->forceFill([
        'two_factor_code' => huellaDe($this->cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();

    expect(StepUp::exigido($this->cuenta->fresh()))->toBeTrue();

    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->getCurrentOtp($this->secreto))->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(StepUp::sesionConDosFactores())->toBeTrue();
});

it('con step-up, repetir el mismo canal no cuenta como segundo factor', function (): void {
    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->getCurrentOtp($this->secreto))->call('verificar');
    // El paso siguiente es un código TOTP válido y nuevo, pero es el mismo canal.
    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->oathTotp($this->secreto, $this->g2fa->getTimestamp() + 1))->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('la recuperación no completa por sí sola un step-up', function (): void {
    $codigos = app(\Hefesto\Mfa\Support\CodigosDeRecuperacion::class)->generar($this->cuenta);
    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $this->g2fa->getCurrentOtp($this->secreto))->call('verificar');
    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[0])->call('verificar');

    expect(StepUp::sesionConDosFactores())->toBeFalse();
});
```

El caso TOTP + passkey lo cubren `MfaStepUpTest` y `MfaDesafioPorMetodoTest` portados (con el buscador
simulado de la Tarea 2 de este slug). Si muni no lo cubre, agrega en un test **nuevo** (no en el de aceptación) un caso
`StepUpTotpYPasskeyTest` con el mismo patrón.

**Verificación:** `bash $S/verificar.sh mfa-totp-passkeys-r2 4 '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/StepUpConDosCanalesRealesTest.php'`.

## Tarea 5: verificación final del slug

PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota decidida por Brain/dev-1f y
validada por dev-74. El CI del PR #14 (buguenocesar92/hefesto-laravel-mfa) los corre en el job `pruebas`
(`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). La verificación final la registra
el arquitecto, no el constructor.

Remoto (CI del PR en HEAD, todo pass/skipping, headRefOid = HEAD):
```bash
bash $S/verificar.sh mfa-totp-passkeys-r2 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos, exit 0): `~/bin/carga-segura mfa-totp-passkeys-lint -- ./vendor/bin/pint --test`, `composer audit`,
`~/bin/carga-segura mfa-totp-passkeys-scan -- red-team-fuzzer .` y
`~/bin/carga-segura mfa-totp-passkeys-scan -- universal-pattern-detector --with-semgrep .` (salida distinta de 1).

`CHANGELOG.md` `[Sin publicar]` agrega además: «`MFA_TOPE_DIARIO=0` se aplica como tope 1 (más estricto que desactivar el tope; decisión de dev-8c, 2-dic)».

`CHANGELOG.md` y `README.md` documentan TOTP y passkey: el cast `encrypted` es obligatorio,
`MFA_*`/`webauthn.*` se configuran con HTTPS, y los orígenes salen de `app.url`.

## Fuera de alcance

- La pantalla `MetodosDeVerificacion` con el kit y las capturas (slug 4).
- Telegram y WhatsApp (slug 3).
- Passwordless (iniciar sesión solo con passkey).
- Lo marcado 0.3.1 en la spec.
- Escribir en el repo muni; PR, merge y etiqueta.
- **Subir `CARGA_MAX_*`**: prohibido.

## Estado al re-sellar (2-dic, slug `mfa-totp-passkeys-r2`)

Este es el mismo plan que `mfa-totp-passkeys`, con la misma base `be70976`, sellado en HEAD detached. Se abre un slug
nuevo por decisión de dev-8c, porque el slug viejo ya tenía rondas y no se re-sella a mitad de ellas. El código ya
está construido: los commits van de `01f837f` a `b2591b7` en `feature/mfa-0-3-0`. Las verificaciones se registran
desde cero en este slug.

1. **Tarea 3: el test de aceptación es de regresión, sin rojo.** `tests/Feature/TopesTotpYPasskeyTest.php` no puede
   fallar ni en la base ni en el padre de la Tarea 3. La T6 de `mfa-canales` ya dejó el comportamiento en la base:
   `git show be70976:src/Support/DesafioMfa.php`, línea 60, hace `$adivinable = ! $esRecuperacion && $id !== 'passkey';`.
   Se comprobó en worktrees desechables en `be70976` y en `9682992`, con 3 passed y exit 0 (evidencia en
   `.superpowers/minimax/mfa-totp-passkeys/verificacion.txt:1867-1877` y `:2166`, y en `constancia-rojo-t3.md`).
   La Tarea 3 solo pasa el id fijo `'passkey'` a la configuración `hefesto-mfa.metodos_no_adivinables` (`a30ef73`).
   **El rojo de la Tarea 3 es el de `tests/Feature/MetodosNoAdivinablesPorConfigTest.php`**, corrido en `9682992` (el
   padre de `a30ef73`): tiene que fallar por una aserción, no por un error de arranque.
2. **Cambios de las rondas del slug viejo, autorizados aquí:**
   - **`tests/Feature/StepUpTotpYPasskeyTest.php` (Tarea 4):** cubre el step-up con passkey y TOTP en los dos órdenes.
   - **Casts del secreto TOTP (Tarea 1, `src/Metodos/Totp.php`, `secretoProtegido`):** se aceptan `encrypted`,
     `encrypted:*` y, por FQCN exacto, `Hefesto\Shared\Casts\EncryptedSeguro` y
     `Hefesto\Shared\Privacidad\CifradoCast`. No se acepta ninguna clase por substring. Lo cubre
     `tests/Feature/TotpCastCifradoTest.php`:
     - `UnencryptedString` se rechaza;
     - `EncryptedSeguro` y `CifradoCast` se aceptan, y en ambos casos el valor en la BD está cifrado y vuelve
       descifrado.
   - **README:** recomienda `CifradoCast` para el secreto TOTP, porque falla cerrado.
   - **Tests existentes ajustados al anti-reuso de TOTP:** el alta se hace con el paso anterior (`MfaTotpTest`,
     `MfaStepUpTest`, `MfaTrustedDeviceTest` y `MfaDispositivosAuditoriaTest`). Además, `MfaTopesTodosLosMetodosTest`
     se adaptó a la T6, y se quitaron los skips del slug 2 y los stubs de rutas de `tests/Pest.php`.
3. **Riesgo aceptado, fuera de alcance:** `EncryptedSeguro` devuelve el valor crudo si no puede descifrar. dev-8c lo
   lleva a dev-86 como tema de laravel-shared.
4. **Confirmación de Opus:** debe verificar contra `be70976..HEAD` los puntos 1 y 2, y que ninguno de los cuatro tests
   de aceptación del plan se debilitó. El de step-up solo tiene un `use` en lugar del nombre completo, que puso el hook.

PLAN_LISTO
