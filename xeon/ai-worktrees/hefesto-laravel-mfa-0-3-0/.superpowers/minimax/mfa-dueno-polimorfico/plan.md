# Plan `mfa-dueno-polimorfico`: credenciales MFA por dueño (tipo + id), rpId por contrato, passkey clonada y coexistencia con acceso 0.3.0

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md` (sección «Bloqueantes B1-B3»).
Origen: carril passkey-dueno,
`~/ai-worktrees/hefesto-passkey-dueno/docs/superpowers/specs/2026-12-01-passkey-dueno-cuenta-cliente-design.md` §5.
**Sin B1 no se publica la 0.3.0.**

Es un anexo sellado aparte. Orden: `mfa-canales` → `mfa-recuperacion-64bits` → `mfa-totp-passkeys` →
**`mfa-dueno-polimorfico`** → `mfa-valores-cesar` → `mfa-canales-debiles` → `mfa-ui-metodos`. Va después del slug 2 porque la tabla `passkeys` nace ahí, y antes
del slug 3, que crea `mfa_canales_confirmados` ya con el dueño polimórfico usando lo que deja este anexo.
Mismo worktree y misma rama.

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md` («Reglas para el constructor»):
- fuente muni 4bc09b0 solo lectura (aquí casi no hace falta);
- **prohibido subir o exportar `CARGA_MAX_*`**;
- todo lo pesado por `~/bin/carga-segura mfa-dueno-polimorfico -- …`;
- commits en español con `git -c core.fsmonitor=false commit --only`, sin atribución a IA;
- sin `stash`, sin leer `.env`, sin tocar planes ni tests de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea y los adaptados que nombra el plan.
- MiniMax no construye este slug (zona MFA): solo Claude.

**Adaptación autorizada** de los tests ya portados en los slugs 1 y 2: donde lean o escriban `user_id` en
`mfa_recovery_codes` o `mfa_dispositivos_confiables`, o `authenticatable_id` sin tipo en `passkeys`, pasan a
`authenticatable_type` + `authenticatable_id`. No se debilita ninguna aserción.

**Adaptaciones autorizadas por nombre** (crítica de Opus, objeciones 6 y 7), con el texto exacto:
- `tests/Feature/PasskeyAbusoTest.php` (aceptación del slug 2), dentro de `pkaPasskeyDe`:
  `return (new PasskeyModel)->forceFill(['authenticatable_type' => $dueno->getMorphClass(), 'authenticatable_id' => $dueno->getKey()]);`
- `tests/Feature/MfaFuerzaBrutaTest.php` y `tests/Feature/MensajesDeTiempoTest.php`: las llaves fijas
  (`'mfa:'.id` y similares) pasan a la llave nueva (`'hefesto-mfa:minuto:'.DuenoDeCredencial::clave($u)` o la
  que corresponda), sin cambiar las aserciones;
- los helpers de `tests/Pest.php`: `cerrojoDeLaCuenta` usa la llave nueva del cerrojo
  (`'hefesto-mfa:cuenta:'.DuenoDeCredencial::clave($usuario)`), y `confiarDispositivoDePrueba` guarda en
  `StepUp::CLAVE_DOS_FACTORES` el valor nuevo (`DuenoDeCredencial::clave(Auth::user())`);
- `tests/Feature/TopesTotpYPasskeyTest.php` (aceptación del slug 2): si construye la passkey con
  `forceFill(['authenticatable_id' => …])`, agrega `'authenticatable_type' => $this->cuenta->getMorphClass()`.

**El HMAC de `CodigoPendiente` NO cambia** (objeción 7): `two_factor_code` vive en la fila del propio modelo y
no se cruza entre tablas, y cambiarlo invalidaría los códigos pendientes en el despliegue. Por eso
`CodigoMfaHasheadoTest` y `PurgaDeCodigosEnClaroTest` no se tocan.

**API de webauthn-lib.** El contrato del contador se verifica en el `vendor/` **instalado**
(`vendor/web-auth/webauthn-lib/src/Counter/CounterChecker.php` y `CeremonyStep/CeremonyStepManagerFactory.php`),
no de memoria. Si la firma difiere de la que asume este plan, se usa la del vendor y se anota en
`verificacion.txt`.

v2 (1-dic): incorpora la crítica de Opus (agy sin sesión), objeciones 4-14.

## Diagnóstico

1. **B1, IDOR del segundo factor.** Las credenciales identifican al dueño **solo por id**:
   - muni `database/migrations/crear_passkeys.php.stub:13` (`authenticatable_id` con FK a `users`) y la
     comprobación de dueño en `src/Metodos/Passkey.php:111-120` (compara el id);
   - `crear_codigos_mfa_recuperacion.php.stub:13` (`user_id`) y `src/Support/CodigosDeRecuperacion.php:22,37`;
   - `crear_dispositivos_mfa_confiables.php.stub:13` (`user_id`) y `src/Support/TrustedDevice.php`;
   - `crear_canales_mfa_confirmados.php.stub:22` (`user_id`), que nace en el slug 3;
   - y las llaves de caché, sesión y cerrojo, que usan `getAuthIdentifier()` a secas: `mfa:{id}`,
     `mfa-hora:{id}`, `mfa-dia:{id}`, `mfa-recuperacion:{id}`, `mfa-cuenta:{id}` (`CerrojoDeCuenta`),
     `mfa-canal:{canal}:{id}` (`ChannelOtp`), la huella de `CodigoPendiente` y los valores de sesión de
     `MarcaDeVerificacion` y `StepUp::CLAVE_DOS_FACTORES`.

   Con el staff en `users` y los Dueños en `customers` (preset cuenta-cliente, otro guard), la passkey o los
   códigos del staff #5 valen para el cliente #5, y regenerar los de uno borra los del otro.

   Además, `InteractsWithPasskeys::getPassKeyId()` devuelve el id a secas, y ese valor es el *user handle* de
   WebAuthn: con el mismo rpId, el staff #5 y el cliente #5 comparten user handle, y un autenticador de
   plataforma **reemplaza** la credencial residente del otro (crítica de Opus, objeción 13).
2. **TOTP vive en la fila del propio modelo** (`app_authentication_secret`), así que no colisiona entre
   tablas. Pero la migración `agregar_totp_a_users` solo agrega la columna a `users`: otro modelo necesita la
   suya. Se documenta y se prueba la no colisión.
3. **B2, rpId fijo.** `webauthn.rp_id`, `rp_name` y `origenes_permitidos` salen de la configuración estática
   (`GenerarOpcionesDeDesafio`, `GenerarOpcionesDeRegistro`, `ConfigurarCeremonia`). Un tenant con dominio
   propio necesita su rpId, y mutar la configuración en cada petición se filtra entre peticiones en Octane.
4. **B3, contador de firmas.** `ConfigurarCeremonia` (muni `src/Metodos/Passkey/ConfigurarCeremonia.php`) no
   fija un `CounterChecker`. El de la librería lanza una excepción que `Passkey::verificar` atrapa con
   `catch (Throwable)` y vuelve un `false` igual a una firma mala: no queda rastro ni reacción ante una llave
   clonada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** para `ResuelveRelyingParty` (la app cambia
  en tiempo de ejecución cómo se resuelve el rpId: por configuración, por tenant, por dominio verificado) y
  para la política ante un contador inválido (`rechazar` o `rechazar_y_suspender`).
- Casos concretos: el resolvedor por omisión desde config, el del preset cuenta-cliente
  (`cuenta.passkeys.rp_id`) y el de dominios verificados por tenant que César puede pedir; más las dos
  políticas del contador.
- Regla de conveniencia: «Usa el patrón Strategy cuando quieras utilizar distintas variantes de un algoritmo
  dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución». Enlace:
  https://refactoring.guru/es/design-patterns/strategy

## Tarea 1: dueño polimórfico de las credenciales (B1)

**Archivos:**
- `src/Support/DuenoDeCredencial.php` (nuevo):
  - `public static function tipo(Authenticatable $u): string`: `getMorphClass()` del modelo (lanza
    `LogicException` si no es un `Model`);
  - `public static function id(Authenticatable $u): string`: `(string) getAuthIdentifier()`;
  - `public static function clave(Authenticatable $u): string`: `tipo.'|'.id`;
  - `public static function es(Authenticatable $u, ?string $tipo, int|string|null $id): bool`, que compara las
    dos partes con `hash_equals`.
- Stubs de migración (las tablas son nuevas en la 0.3.0, sin etiqueta): `crear_passkeys`,
  `crear_codigos_mfa_recuperacion` y `crear_dispositivos_mfa_confiables` usan
  `$table->string('authenticatable_type'); $table->unsignedBigInteger('authenticatable_id');` (o
  `morphs('authenticatable')`), con índice compuesto `(authenticatable_type, authenticatable_id, …)` en lugar
  de los índices y únicos por `user_id`. **Sin FK** a `users`.
- Migración nueva `agregar_tipo_de_dueno_a_credenciales_mfa` (idempotente, para sistemas que corrieron
  develop y para el portado a muni): si una de esas tablas tiene `user_id` y no `authenticatable_type`, agrega
  la columna, la rellena con el morph class de `config('auth.providers.users.model')` y renombra `user_id` a
  `authenticatable_id`. En `passkeys` solo agrega y rellena el tipo. Su `down()` no pierde datos.
- `src/Models/Passkey.php` (nuevo) extiende el modelo de Spatie con `authenticatable(): MorphTo`. Se registra
  en `config('passkeys.models.passkey')` desde el proveedor si el anfitrión no lo cambió.
- `src/Concerns/TieneCredencialesMfa.php` (nuevo trait para los modelos del anfitrión):
  - `passkeys(): HasMany` (la interfaz `HasPasskeys` de Spatie exige `HasMany`; `MorphMany` no es compatible):
    `return $this->hasMany(config('passkeys.models.passkey'), 'authenticatable_id')->withAttributes(['authenticatable_type' => $this->getMorphClass()]);`.
    `withAttributes` filtra por tipo y lo fija al crear (también en el `create` de `StorePasskeyAction`). Los
    modelos lo usan con
    `use InteractsWithPasskeys, TieneCredencialesMfa { TieneCredencialesMfa::passkeys insteadof InteractsWithPasskeys; TieneCredencialesMfa::getPassKeyId insteadof InteractsWithPasskeys; }`;
  - `getPassKeyId(): string` = `hash_hmac('sha256', DuenoDeCredencial::clave($this), <APP_KEY decodificada>)`
    (user handle distinto por tipo);
  - al borrar el modelo (`deleting`) borra sus passkeys, códigos, dispositivos confiables y canales
    confirmados, **cada tabla solo si `Schema::hasTable(...)`** (resultado guardado por proceso):
    `mfa_canales_confirmados` nace en un slug posterior. Sin FK, esto evita que un id reutilizado herede
    credenciales huérfanas.
- `Metodos\Passkey::registrar` pasa a `StorePasskeyAction` el rpId de `ResuelveRelyingParty` (T2), no el de
  config.
- Toda consulta del paquete sobre esas tablas filtra por **tipo e id**: `CodigosDeRecuperacion`,
  `Metodos\Passkey` (`verificar`, `quitar`, listado y `excludeCredentials` de `GenerarOpcionesDeRegistro`),
  `Metodos\Recuperacion` (`quitar`), `Support\RescateDeCuenta`, `TrustedDevice`, `SelectorDeMetodos` y
  `MetodosDeVerificacion`.
- Toda llave de caché, cerrojo o sesión del paquete que hoy use el id (`Auth::id()` o `getAuthIdentifier()`,
  unos 24 usos en `src/`) usa `DuenoDeCredencial::clave($u)`: topes, `CerrojoDeCuenta`, `ChannelOtp`, los
  valores de `MarcaDeVerificacion` y de `StepUp` (`CLAVE_DOS_FACTORES`, `CLAVE_FACTOR_FUERTE`,
  `sesionConFactorFuerte`) y `RefuerzoDeSesion`. **Excepción:** el HMAC de `CodigoPendiente` sigue igual.
- **Migraciones de fixture** en `tests/Fixtures/migrations` (las que carga `TestCase::defineDatabaseMigrations`):
  `passkeys` (con `authenticatable_type` y, para la T3, `suspendida_en`), `mfa_recovery_codes` y
  `mfa_dispositivos_confiables`, con las mismas columnas que los stubs.
- Fixtures: `tests/Fixtures/ClienteDePrueba.php` (tabla `clientes_de_prueba`, con `HasAppAuthentication` +
  `InteractsWithAppAuthentication`, `HasPasskeys` + `TieneCredencialesMfa` y `Notifiable`), su factory y su
  migración de fixture con las columnas que el paquete agrega a `users` (`app_authentication_secret`,
  `two_factor_code`, `two_factor_expires_at`, `sesiones_validas_desde` y `mfa_respaldo_ofrecido_en`).
  `Usuario` también usa `TieneCredencialesMfa`.

**Test de aceptación** `tests/Feature/CredencialesPorDuenoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Metodos\Passkey;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\ChannelOtp;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\DuenoDeCredencial;
use Hefesto\Mfa\Support\TrustedDevice;
use Hefesto\Mfa\Tests\Fixtures\ClienteDePrueba;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;

/** Staff y cliente con el MISMO id, en tablas distintas. */
function cpdParConMismoId(): array
{
    $staff = Usuario::factory()->create();
    $cliente = ClienteDePrueba::factory()->create(['id' => $staff->getKey()]);
    expect($cliente->getKey())->toBe($staff->getKey());

    return [$staff, $cliente];
}

/** Por la tabla: el mutador de `data` del modelo de Spatie exige un PublicKeyCredentialSource. */
function cpdPasskeyDe(Model $dueno, string $credencial): Hefesto\Mfa\Models\Passkey
{
    $id = DB::table('passkeys')->insertGetId([
        'authenticatable_type' => $dueno->getMorphClass(), 'authenticatable_id' => $dueno->getKey(),
        'name' => 'llave de prueba', 'credential_id' => $credencial, 'data' => '{}',
        'created_at' => now(), 'updated_at' => now(),
    ]);

    return Hefesto\Mfa\Models\Passkey::query()->findOrFail($id);
}

beforeEach(fn () => Notification::fake());

it('la clave del dueño distingue el tipo aunque el id coincida', function (): void {
    [$staff, $cliente] = cpdParConMismoId();

    expect(DuenoDeCredencial::clave($staff))->not->toBe(DuenoDeCredencial::clave($cliente))
        ->and(DuenoDeCredencial::es($staff, DuenoDeCredencial::tipo($cliente), $cliente->getKey()))->toBeFalse();
});

it('los códigos de recuperación del staff no sirven al cliente con el mismo id', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    $codigos = app(CodigosDeRecuperacion::class);
    $delStaff = $codigos->generar($staff);

    expect($codigos->consumir($cliente, $delStaff[0]))->toBeFalse()
        ->and($codigos->consumir($staff, $delStaff[0]))->toBeTrue();
});

it('regenerar los códigos de uno no toca los del otro', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    $codigos = app(CodigosDeRecuperacion::class);
    $delStaff = $codigos->generar($staff);
    $codigos->generar($cliente);
    $codigos->generar($cliente);

    expect($codigos->consumir($staff, $delStaff[1]))->toBeTrue()
        ->and(DB::table('mfa_recovery_codes')->where('authenticatable_type', DuenoDeCredencial::tipo($staff))
            ->where('authenticatable_id', $staff->getKey())->count())->toBeGreaterThan(0);
});

it('la passkey del staff no vale para el cliente con el mismo id', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    $llave = cpdPasskeyDe($staff, 'cred-del-staff');
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn($llave);
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);

    $this->actingAs($cliente, 'web');
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');
    expect(app(Passkey::class)->verificar($cliente, '{"id":"cred-del-staff"}'))->toBeFalse();

    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');
    expect(app(Passkey::class)->verificar($staff, '{"id":"cred-del-staff"}'))->toBeTrue();
});

it('quitar la passkey de uno no borra la del otro, y el registro solo excluye las propias', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    cpdPasskeyDe($staff, 'cred-a');
    $delCliente = cpdPasskeyDe($cliente, 'cred-b');

    expect($staff->passkeys()->make(['name' => 'x'])->getAttribute('authenticatable_type'))->toBe(DuenoDeCredencial::tipo($staff))
        ->and($staff->getPassKeyId())->not->toBe($cliente->getPassKeyId());
    expect($staff->passkeys()->pluck('credential_id')->all())->toBe(['cred-a'])
        ->and($cliente->passkeys()->pluck('credential_id')->all())->toBe(['cred-b']);

    $cliente->passkeys()->whereKey($delCliente->getKey())->delete();
    expect($staff->passkeys()->count())->toBe(1);
});

it('el TOTP de uno no sirve para el otro', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    $g2fa = new Google2FA;
    $totp = app(Totp::class);
    $secreto = $totp->nuevoSecreto();
    $totp->registrar($staff, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);

    expect($totp->registrado($cliente->fresh()))->toBeFalse()
        ->and($totp->verificar($cliente->fresh(), $g2fa->getCurrentOtp($secreto)))->toBeFalse();
});

it('el OTP de canal y los dispositivos confiables no se cruzan entre tipos', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    $otp = app(ChannelOtp::class);
    $codigo = $otp->generar($staff, 'correo');

    expect($otp->comprobar($cliente, 'correo', $codigo))->toBeFalse()
        ->and($otp->comprobar($staff, 'correo', $codigo))->toBeTrue();

    $this->actingAs($staff);
    confiarDispositivoDePrueba('Navegador del staff');
    expect(TrustedDevice::dispositivos($staff))->toHaveCount(1)
        ->and(TrustedDevice::dispositivos($cliente))->toHaveCount(0);
});

it('borrar un dueño borra solo sus credenciales', function (): void {
    [$staff, $cliente] = cpdParConMismoId();
    app(CodigosDeRecuperacion::class)->generar($staff);
    app(CodigosDeRecuperacion::class)->generar($cliente);
    cpdPasskeyDe($staff, 'cred-a');

    $staff->delete();

    expect(DB::table('mfa_recovery_codes')->where('authenticatable_type', DuenoDeCredencial::tipo($cliente))->count())->toBeGreaterThan(0)
        ->and(DB::table('mfa_recovery_codes')->where('authenticatable_type', DuenoDeCredencial::tipo($staff))->count())->toBe(0)
        ->and(DB::table('passkeys')->where('authenticatable_type', DuenoDeCredencial::tipo($staff))->count())->toBe(0);
});
```

Las columnas `name`, `credential_id` y `data` son las de `spatie/laravel-passkeys` 1.8.2 (verificado). Si el
instalado difiere, el **helper** `cpdPasskeyDe` es lo único que puede cambiar y se escribe `bloqueo.md` con los nombres reales: el
arquitecto ajusta el test.

**Test de aceptación** `tests/Feature/MigracionTipoDeDuenoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

it('rellena el tipo con el modelo de usuarios en una tabla vieja con user_id, sin perder filas, y es idempotente', function (): void {
    Schema::dropIfExists('mfa_recovery_codes');
    Schema::create('mfa_recovery_codes', function (Blueprint $t): void {
        $t->id();
        $t->unsignedBigInteger('user_id');
        $t->string('code_hash');
        $t->timestamp('used_at')->nullable();
        $t->timestamps();
    });
    DB::table('mfa_recovery_codes')->insert(['user_id' => 7, 'code_hash' => 'h', 'created_at' => now(), 'updated_at' => now()]);
    config()->set('auth.providers.users.model', \Hefesto\Mfa\Tests\Fixtures\Usuario::class);

    $migracion = require dirname(__DIR__, 2).'/database/migrations/agregar_tipo_de_dueno_a_credenciales_mfa.php.stub';
    $migracion->up();
    $migracion->up();

    $fila = DB::table('mfa_recovery_codes')->first();
    expect(Schema::hasColumn('mfa_recovery_codes', 'user_id'))->toBeFalse()
        ->and((int) $fila->authenticatable_id)->toBe(7)
        ->and($fila->authenticatable_type)->toBe((new \Hefesto\Mfa\Tests\Fixtures\Usuario)->getMorphClass());
});
```

Si el nombre real de la columna de la huella en `mfa_recovery_codes` no es `code_hash`, se usa el real en el
`Schema::create` del test vía `bloqueo.md` (lo ajusta el arquitecto).

**Verificación:** `bash $S/verificar.sh mfa-dueno-polimorfico 1 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Feature/CredencialesPorDuenoTest.php tests/Feature/MigracionTipoDeDuenoTest.php'`.
Primero `--rojo` y después verde, más la suite completa.

## Tarea 2: rpId por contrato (B2)

**Archivos:**
- `src/Contratos/ResuelveRelyingParty.php` (nuevo):
  - `public function rpId(Request $request): string;`
  - `public function rpName(Request $request): string;`
  - `/** @return list<string> */ public function origenesPermitidos(Request $request): array;`
- `src/Support/RelyingPartyDesdeConfig.php`: la implementación por omisión desde `webauthn.*` (y
  `app.url` para los orígenes si la lista está vacía, como hoy).
- Binding `scoped` en el proveedor, con `bindIf` para que el anfitrión lo reemplace.
- `GenerarOpcionesDeDesafio`, `GenerarOpcionesDeRegistro` y `ConfigurarCeremonia` piden el contrato y le pasan
  `request()`. **Ninguno** llama `config()->set(...)` ni lee el `Host` o el `Origin` del request para decidir
  el rpId: el resolvedor del anfitrión puede leer el tenant ya resuelto (por ejemplo, un atributo del request
  que puso su middleware), nunca un valor que mande el cliente sin validar.

**Test de aceptación** `tests/Feature/RelyingPartyPorContratoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Contratos\ResuelveRelyingParty;
use Hefesto\Mfa\Metodos\Passkey\GenerarOpcionesDeDesafio;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Http\Request;

/** Resolvedor de prueba: el tenant lo pone el middleware del anfitrión como atributo del request. */
final class RpcResolvedorPorTenant implements ResuelveRelyingParty
{
    public function rpId(Request $request): string
    {
        return match ($request->attributes->get('tenant')) {
            'uno' => 'uno.ejemplo.test',
            'dos' => 'dos.ejemplo.test',
            default => 'panel.ejemplo.test',
        };
    }

    public function rpName(Request $request): string
    {
        return 'Tenant '.(string) $request->attributes->get('tenant', 'base');
    }

    public function origenesPermitidos(Request $request): array
    {
        return ['https://'.$this->rpId($request)];
    }
}

it('por omisión el rpId sale de la configuración', function (): void {
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');
    $this->actingAs(Usuario::factory()->create());

    $opciones = json_decode(app(GenerarOpcionesDeDesafio::class)->execute(), true);

    expect($opciones['rpId'])->toBe('panel.ejemplo.test');
});

it('el anfitrión lo reemplaza por tenant, sin mutar la configuración entre peticiones', function (): void {
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');
    app()->bind(ResuelveRelyingParty::class, RpcResolvedorPorTenant::class);
    $this->actingAs(Usuario::factory()->create());

    request()->attributes->set('tenant', 'uno');
    $uno = json_decode(app(GenerarOpcionesDeDesafio::class)->execute(), true);
    request()->attributes->set('tenant', 'dos');
    $dos = json_decode(app(GenerarOpcionesDeDesafio::class)->execute(), true);

    expect($uno['rpId'])->toBe('uno.ejemplo.test')
        ->and($dos['rpId'])->toBe('dos.ejemplo.test')
        ->and(config('hefesto-mfa.webauthn.rp_id'))->toBe('panel.ejemplo.test');
});

it('el cliente no decide el rpId: un Host falso no cambia nada', function (): void {
    config()->set('hefesto-mfa.webauthn.rp_id', 'panel.ejemplo.test');
    $this->actingAs(Usuario::factory()->create());

    $this->withHeader('Host', 'atacante.example')->getJson(route('hefesto-mfa.passkey.options'))
        ->assertJsonPath('rpId', 'panel.ejemplo.test');
});

it('ninguna clase del paquete muta la configuración de webauthn en tiempo de petición', function (): void {
    $salida = shell_exec('grep -rn "config()->set\|Config::set" '.escapeshellarg(dirname(__DIR__, 2).'/src'));

    // El proveedor fija passkeys.relying_party.id una vez al arrancar (no por petición): eso se permite.
    expect((string) $salida)->not->toMatch('/(config\(\)->set|Config::set)\([\'"]hefesto-mfa\.webauthn/');
});
```

**Verificación:** `bash $S/verificar.sh mfa-dueno-polimorfico 2 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Feature/RelyingPartyPorContratoTest.php'`.

## Tarea 3: contador de firmas que no avanza (B3)

**Archivos:**
- `src/Metodos/Passkey/ContadorDeFirmas.php` (nuevo), que implementa el `CounterChecker` de webauthn-lib 5.x
  (firma del vendor instalado). `check()` delega en:
  `public function evaluar(string $credentialId, int $guardado, int $actual): void` (el id ya codificado, con
  `Passkey::encodeCredentialId($registro->publicKeyCredentialId)`; la firma real del contrato es
  `check(CredentialRecord $registro, int $actual): void`, verificada en webauthn-lib 5.3.17), con estas reglas:
  - `$actual > $guardado` → bien;
  - `$guardado === 0 && $actual === 0` → bien (passkeys sincronizadas, que no cuentan; no es un clon);
  - otro caso → posible clon: dispara `Hefesto\Mfa\Eventos\PasskeyPosiblementeClonada` (propiedades
    `authenticatableType`, `authenticatableId` y `passkeyId`; **nunca** la credencial ni la clave pública),
    audita `mfa.passkey_posiblemente_clonada` con `['metodo' => 'passkey', 'motivo' => 'contador_invalido']`,
    aplica la política y lanza la excepción del contrato de la librería (la firma se rechaza).
- **Política:** config `webauthn.contador_invalido` = `env('MFA_PASSKEY_CONTADOR_INVALIDO', 'rechazar_y_suspender')`,
  con valores `rechazar` o `rechazar_y_suspender`. Con `rechazar_y_suspender`, la passkey queda con
  `suspendida_en = now()` (columna nueva nullable en `passkeys`, en el stub y en la migración del anexo) y
  se envía `MetodoMfaCambiado('passkey', 'suspendido')` (se agrega `suspendido` a las acciones válidas).
  Un valor desconocido se trata como `rechazar_y_suspender` (falla cerrado).
- `Metodos\Passkey::verificar` rechaza una passkey suspendida antes de comprobar la firma, y
  `registrado()` no cuenta las suspendidas.
- `ConfigurarCeremonia` fija el checker con `setCounterChecker(app(ContadorDeFirmas::class))` (o el método que
  tenga el vendor).

**Test de aceptación** `tests/Feature/PasskeyPosiblementeClonadaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Eventos\PasskeyPosiblementeClonada;
use Hefesto\Mfa\Metodos\Passkey;
use Hefesto\Mfa\Metodos\Passkey\ConfigurarCeremonia;
use Hefesto\Mfa\Metodos\Passkey\ContadorDeFirmas;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;

beforeEach(function (): void {
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $id = DB::table('passkeys')->insertGetId([
        'authenticatable_type' => $this->cuenta->getMorphClass(), 'authenticatable_id' => $this->cuenta->getKey(),
        'name' => 'llave', 'credential_id' => 'cred-1', 'data' => '{}', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $this->llave = Hefesto\Mfa\Models\Passkey::query()->findOrFail($id);
});

it('un contador que avanza, o 0 constante, no es un clon', function (): void {
    Event::fake([PasskeyPosiblementeClonada::class]);
    $contador = app(ContadorDeFirmas::class);

    $contador->evaluar('cred-1', 10, 11);
    $contador->evaluar('cred-1', 0, 0);

    Event::assertNotDispatched(PasskeyPosiblementeClonada::class);
});

it('un contador que no avanza rechaza, emite el evento, audita y suspende la llave', function (): void {
    Event::fake([PasskeyPosiblementeClonada::class]);

    expect(fn () => app(ContadorDeFirmas::class)->evaluar('cred-1', 10, 10))->toThrow(Throwable::class);

    Event::assertDispatched(PasskeyPosiblementeClonada::class,
        fn (PasskeyPosiblementeClonada $e) => (string) $e->passkeyId === (string) $this->llave->getKey());
    expect(DB::table('activity_log')->where('event', 'mfa.passkey_posiblemente_clonada')->count())->toBe(1)
        ->and(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('cred-1')
        ->and($this->llave->fresh()->suspendida_en)->not->toBeNull();
    Notification::assertSentTo($this->cuenta, MetodoMfaCambiado::class,
        fn (MetodoMfaCambiado $a) => $a->toArray($this->cuenta) === ['metodo' => 'passkey', 'accion' => 'suspendido']);
});

it('con la política «rechazar» rechaza y audita, pero no suspende', function (): void {
    config()->set('hefesto-mfa.webauthn.contador_invalido', 'rechazar');

    expect(fn () => app(ContadorDeFirmas::class)->evaluar('cred-1', 10, 3))->toThrow(Throwable::class);

    expect($this->llave->fresh()->suspendida_en)->toBeNull()
        ->and(DB::table('activity_log')->where('event', 'mfa.passkey_posiblemente_clonada')->count())->toBe(1);
});

it('una llave suspendida ya no sirve para entrar ni cuenta como registrada', function (): void {
    $this->llave->forceFill(['suspendida_en' => now()])->save();
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn($this->llave->fresh());
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);
    $this->actingAs($this->cuenta);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');

    expect(app(Passkey::class)->verificar($this->cuenta, '{"id":"cred-1"}'))->toBeFalse()
        ->and(app(Passkey::class)->registrado($this->cuenta->fresh()))->toBeFalse();
});

it('la ceremonia usa este contador', function (): void {
    $fabrica = app(ConfigurarCeremonia::class)->execute();
    $encontrado = false;
    foreach ((new ReflectionObject($fabrica))->getProperties() as $propiedad) {
        $propiedad->setAccessible(true);
        if ($propiedad->isInitialized($fabrica) && $propiedad->getValue($fabrica) instanceof ContadorDeFirmas) {
            $encontrado = true;
        }
    }

    expect($encontrado)->toBeTrue();
});
```

**Verificación:** `bash $S/verificar.sh mfa-dueno-polimorfico 3 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php'`.

## Tarea 4: instalación conjunta con hefesto-laravel-acceso 0.3.0

Acceso **0.3.0** (la versión que se planificó como «0.2.2» no existe: se publica como 0.3.0; plan en
`~/ai-worktrees/hefesto-laravel-acceso-022/.superpowers/minimax/acceso-022/plan.md`) pasa sus
nombres a `hefesto-acceso.*` y agrega `two_factor_code` y `two_factor_expires_at` a `users` con `hasColumn`
(`database/migrations/2026_09_05_000000_agregar_columnas_del_segundo_factor.php`). Hoy mfa espera que esas
columnas las traiga el anfitrión.

**Archivos:**
- Migración nueva `agregar_columnas_del_codigo_por_correo.php.stub`:
  - `up()`: si existe `users`, agrega cada columna **solo si no existe** (`Schema::hasColumn`):
    `two_factor_code` (`string`, nullable, sin largo fijo) y `two_factor_expires_at` (`timestamp`, nullable);
  - `down()`: **no borra** esas columnas. Son compartidas con acceso y con el anfitrión, y el paquete no sabe
    si las creó él. Queda dicho en un comentario y en el README.
- **Llaves con prefijo.** Toda llave de caché, limitador y cerrojo del paquete empieza con `hefesto-mfa:` (por
  ejemplo `hefesto-mfa:hora:{clave}`, `hefesto-mfa:cuenta:{clave}`, `hefesto-mfa:canal:{canal}:{clave}`),
  combinada con `DuenoDeCredencial::clave` de la T1. Ningún contador de mfa puede chocar con uno de acceso.
- `composer.json`: `"conflict": {"hefesto/laravel-acceso": "<0.3 || >=0.4"}` (las anteriores usan los nombres
  `mfa.*` que chocan; las 0.4+ no están verificadas) y README «compatible con `hefesto/laravel-acceso` `^0.3`».
  Se verifica con `composer validate --strict` (comando abajo); no se agrega `hefesto/laravel-acceso` como require.
- **Publicación de la migración nueva.** Se agrega al grupo existente `hefesto-mfa-new-migrations` del
  ServiceProvider (el de las tablas nuevas; el grupo `hefesto-mfa-migrations` es solo la purga del código en claro),
  con destino `database_path('migrations/2026_12_02_000001_agregar_columnas_del_codigo_por_correo.php')`.
  README: el paso 3 deja de exigir que el anfitrión cree `two_factor_code`/`two_factor_expires_at` (las agrega esa
  migración si faltan; el `$hidden` y el cast se mantienen) y el paso 8 la nombra en la lista de lo que publica
  `php artisan vendor:publish --tag=hefesto-mfa-new-migrations` seguido de `php artisan migrate`.
- **Un solo MFA por panel.** README, sección de convivencia: si el panel usa `laravel-mfa`, el anfitrión pone
  `acceso.mfa.activa=false` y `acceso.mfa.registrar_ruta=false`. Ambos paquetes comparten `two_factor_code` y
  `two_factor_expires_at`: con los dos factores activos se pisan los códigos y no es una integración soportada.
- El test de abajo usa una **réplica** de la migración de acceso: prueba el contrato supuesto (columnas y
  `hasColumn`), no la migración real. Queda dicho en el docblock de la réplica y en el README.
- `tests/Feature/CoexistenciaConAccesoTest.php` (del slug 1) **no** se edita. Se agrega el archivo nuevo de
  abajo.

**Test de aceptación** `tests/Feature/InstalacionConjuntaConAccesoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Schema;

/** Réplica de la migración de hefesto/laravel-acceso ^0.3 (no se agrega la dependencia): prueba el contrato supuesto, no la migración real. */
function icaMigracionDeAcceso(): Migration
{
    return new class extends Migration
    {
        public function up(): void
        {
            Schema::table('users', function (Blueprint $table): void {
                if (! Schema::hasColumn('users', 'two_factor_code')) {
                    $table->string('two_factor_code')->nullable();
                }
                if (! Schema::hasColumn('users', 'two_factor_expires_at')) {
                    $table->timestamp('two_factor_expires_at')->nullable();
                }
            });
        }

        public function down(): void {}
    };
}

function icaMigracionDeMfa(): Migration
{
    return require dirname(__DIR__, 2).'/database/migrations/agregar_columnas_del_codigo_por_correo.php.stub';
}

function icaUsersSinColumnas(): void
{
    Schema::table('users', function (Blueprint $table): void {
        foreach (['two_factor_code', 'two_factor_expires_at'] as $columna) {
            if (Schema::hasColumn('users', $columna)) {
                $table->dropColumn($columna);
            }
        }
    });
}

it('las dos migraciones corren en cualquier orden, dos veces, sin error', function (string $orden): void {
    icaUsersSinColumnas();
    $migraciones = $orden === 'mfa-primero'
        ? [icaMigracionDeMfa(), icaMigracionDeAcceso()]
        : [icaMigracionDeAcceso(), icaMigracionDeMfa()];

    foreach ([...$migraciones, ...$migraciones] as $migracion) {
        $migracion->up();
    }

    expect(Schema::hasColumn('users', 'two_factor_code'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'two_factor_expires_at'))->toBeTrue();
})->with(['mfa-primero', 'acceso-primero']);

it('revertir la migración de mfa no borra las columnas que usa acceso', function (): void {
    icaUsersSinColumnas();
    icaMigracionDeAcceso()->up();
    icaMigracionDeMfa()->up();

    icaMigracionDeMfa()->down();

    expect(Schema::hasColumn('users', 'two_factor_code'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'two_factor_expires_at'))->toBeTrue();
});

it('el paquete no registra nombres de acceso ni usa llaves de caché sin su prefijo', function (): void {
    $alias = array_keys(app('router')->getMiddleware());
    $rutas = array_filter(array_map(fn ($r) => $r->getName(), iterator_to_array(app('router')->getRoutes())));
    $nuestras = array_filter($rutas, fn (string $n) => str_contains($n, 'mfa'));

    expect(array_filter($alias, fn (string $a) => str_starts_with($a, 'hefesto-acceso')))->toBe([])
        ->and(array_filter($nuestras, fn (string $n) => ! str_starts_with($n, 'hefesto-mfa.')))->toBe([]);

    // Solo llaves con separador ('mfa:', 'mfa-hora:', 'mfa-canal-fallos:'…) y el cerrojo de ajustes. Los
    // eventos de Livewire ('mfa-fallido') y los ids del DOM ('mfa-foco') no son llaves y no caen.
    $fuente = shell_exec('grep -rnE "[\'\"]mfa(:|-[a-z-]*:)|[\'\"]mfa-ajustes[\'\"]" '.escapeshellarg(dirname(__DIR__, 2).'/src').' | grep -v hash_hmac');
    expect(trim((string) $fuente))->toBe('');
});
```

`AjustesMfa::CERROJO` pasa a `'hefesto-mfa:ajustes'`. Si aun así el `grep` da un falso positivo, escribe `bloqueo.md` con la línea: el arquitecto ajusta el test.

**Verificación:** `bash $S/verificar.sh mfa-dueno-polimorfico 4 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Feature/InstalacionConjuntaConAccesoTest.php'`.
Y además: `bash $S/verificar.sh mfa-dueno-polimorfico 4 'composer validate --strict'` y
`bash $S/verificar.sh mfa-dueno-polimorfico 4 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Unit/ConflictoConAccesoTest.php'`.

**Test de resolución del `conflict`** `tests/Unit/ConflictoConAccesoTest.php` (agrega `"composer/semver": "^3.4"` a
`require-dev`; hoy llega transitivo, 3.6.0 instalado):

```php
<?php

declare(strict_types=1);

use Composer\Semver\Semver;

it('el conflict con acceso rechaza 0.2.x y 0.4+ y deja instalar 0.3.x', function (string $version, bool $choca): void {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, flags: JSON_THROW_ON_ERROR);
    $restriccion = $composer['conflict']['hefesto/laravel-acceso'] ?? null;

    expect($restriccion)->toBe('<0.3 || >=0.4')
        ->and(Semver::satisfies($version, $restriccion))->toBe($choca);
})->with([
    ['0.2.2', true],
    ['0.2.9', true],
    ['0.3.0', false],
    ['0.3.7', false],
    ['0.4.0', true],
    ['1.0.0', true],
]);
```

## Tarea 5: documentación y verificación final del anexo

- README:
  - los modelos autenticables usan `TieneCredencialesMfa` (y los contratos de Filament y Spatie);
  - otro modelo distinto de `User` necesita las columnas que el paquete agrega a `users` (lista);
  - cómo reemplazar `ResuelveRelyingParty` por tenant, sin mutar la configuración y sin confiar en el
    `Host`;
  - la política `MFA_PASSKEY_CONTADOR_INVALIDO`;
  - la instalación junto a `hefesto-laravel-acceso` (columnas compartidas, `down()` que no las borra, nombres
    `hefesto-mfa.*` frente a `hefesto-acceso.*`, misma regla de `abilities_exentas`).
- CHANGELOG `[Sin publicar]`: B1, B2 y B3, y la migración `agregar_tipo_de_dueno_a_credenciales_mfa`.
- Verificación final. PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota
  decidida por Brain/dev-1f y validada por dev-74. Los corre el job `pruebas` del PR #14
  (`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). El `final` lo registra el
  arquitecto, no el constructor.
  - Remoto:
    `bash $S/verificar.sh mfa-dueno-polimorfico final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
  - Local, liviano: Pint `--test`, `composer audit`, `red-team-fuzzer .` y
    `universal-pattern-detector --with-semgrep .` (salida distinta de 1), por `~/bin/carga-segura`.
- La Tarea 5 se verifica con `bash $S/verificar.sh mfa-dueno-polimorfico 5 '~/bin/carga-segura mfa-dueno-polimorfico -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php'`.

## Fuera de alcance

- B4 (rutas del paquete con otro guard: `Auth::user()` y `request()->user()` leen el guard por omisión). Lo
  resuelve el preset con `auth:customer` y `Auth::shouldUse`. Queda anotado en la spec como 0.3.1.
- B5-B7 (UI Inertia del preset, autenticador virtual y recuperación por correo): son del preset.
- `mfa_canales_confirmados`: nace polimórfica en el slug 3, con `DuenoDeCredencial`.
- Portar a muni. PR, merge y etiqueta.
- **Subir `CARGA_MAX_*`**: prohibido.

## Crítica (2-dic, Copilot, tras el cambio a acceso 0.3.0)
Ronda 1: OBJECIONES (conflict demasiado abierto, falta «un solo MFA por panel», publicación de la migración nueva sin etiqueta). Corregidas arriba.
Ronda 2: OBJECIONES (validate no prueba la resolución). Se agrega `ConflictoConAccesoTest` con `Composer\Semver\Semver`.
Ronda 3: OBJECIONES (fijar la cadena exacta). El test afirma `toBe('<0.3 || >=0.4')` antes de los casos.
Ronda 4: CRITICA: SIN_OBJECIONES.

PLAN_LISTO
