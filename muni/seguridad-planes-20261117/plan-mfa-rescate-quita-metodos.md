# Plan: el rescate de una cuenta quita los métodos de verificación registrados (1.26.0)

## Diagnóstico

### Contexto y reglas de la construcción

Repo: `muni-graneros/laravel-muni-mfa` (`/home/cesar/Dev/muni/laravel-muni-mfa`). Slug: `rescate-quita-metodos`.
Base: `origin/develop` **con la 1.25.2 ya integrada** (rama `bugfix/claude-corte-con-token-20261116`: solo toca
`src/Http/Middleware/CerrarSesionesRevocadas.php`, agrega `tests/Feature/CorteDeSesionesPorGuardTest.php` y un test de
la 1.25.2 en `DocumentacionTest.php`; no cruza ningún archivo de `src/` de este plan). Rama: `feature/rescate-quita-metodos`.

Reglas de la construcción:

- **NO correr `composer install` ni `composer update`**: los paquetes hermanos en `vendor/muni-graneros` son copias.
  Antes de empezar, comprobar que existe `vendor/spatie/laravel-passkeys/` (en el checkout principal no estaba el
  2026-11-17: sin él la suite no arranca). Si falta, DETENERSE y reportarlo; no instalar.
- TDD: test rojo → mínimo → verde → commit local por tarea con `git commit --only -- <rutas>`.
- Commits en español, Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni pie «Generated with»).
- No tocar `.githooks/`, ni la skill del arquitecto, ni `composer.json`/`composer.lock`.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

### Estado del código

Referencias `archivo:línea` de la etiqueta `v1.25.1` (`git show v1.25.1:<ruta>`).

**Qué hace hoy el rescate, de punta a punta**

1. `src/Console/CodigoDeRescate.php:43-44` — firma `panel:codigo-de-rescate {correo} {--force}`. Valida el modelo
   (`:52-61`), busca la cuenta por correo (`:62-71`), exige la columna del corte (`:74-82`).
2. Confirmación (`:88-105`): sin terminal y sin `--force` se niega; en terminal pregunta
   `¿Rescatar la cuenta X? Su contraseña cambia por una temporal y se cierran todas sus sesiones abiertas.` (`:99`).
3. `RescateDeCuenta::cortar()` (`:118` → `src/Support/RescateDeCuenta.php:58-95`): en UNA transacción de la conexión
   del usuario (`:74-92`) rota `password` (`:75`), rota `remember_token` (`:77-79`), `save()` (`:81`), escribe el corte
   `sesiones_validas_desde` en crudo (`:85-87`) y, con driver `database`, borra las filas de sesión (`:91`,
   `:127-139`). Devuelve la contraseña temporal en claro.
4. `CodigoPendiente::generarDeRescate()` (`CodigoDeRescate.php:119` → `src/Support/CodigoPendiente.php:89-97`):
   escribe la huella en `two_factor_code`, vigencia corta, y marca la caché `mfa-rescate:{id}`. Va FUERA de la
   transacción.
5. Auditoría (`CodigoDeRescate.php:122-126` → `src/Support/Auditoria.php:72-94`): evento `mfa.rescate_emitido` con
   `confirmacion`, `contrasena_rotada`, `sesiones_cortadas`, `origen`, `ejecutado_por`, `sudo_por`, `cuando`.
   `registrarDesdeConsola()` no filtra llaves; todas las propiedades son cadenas.
6. Salida (`:128-162`): contraseña temporal, código, vigencia, advertencias.

**El hueco.** Ni `CodigoDeRescate.php` ni `RescateDeCuenta.php` tocan `passkeys`, `users.app_authentication_secret`
ni `mfa_recovery_codes`. Una passkey o un TOTP que registró el intruso, o los códigos de recuperación que copió,
sobreviven al rescate. Le falta además la contraseña nueva (defensa en profundidad), pero el rescate es la respuesta a
«me robaron la cuenta» y no deja la cuenta limpia.

**Cómo entra después el dueño.** No hay un `Metodos\Rescate`: el código de rescate se verifica por el camino del
correo. `src/Livewire/VerificarMfa.php:307` elige el método con `SelectorDeMetodos::elegir()`; el camino `email`
(`:337-466`) consulta `CodigoPendiente::esDeRescate()` (`:378`), rechaza una sesión anterior al corte (`:383-388`), se
salta el tope diario (`:391`), usa `rescate.fallos` (`:428`) y audita `mfa.verificado` con `via: rescate` (`:461`).
`reenviar()` no reemplaza un rescate vigente (`:252-258`). Tras verificar, `redirectAfterVerification()`
(`:636-654`) desvía a `mfa.respaldo` si `OfertaDeRespaldo::corresponde()` (`src/Support/OfertaDeRespaldo.php:42-67`:
columna `mfa_respaldo_ofrecido_en` nula y sin método fuerte) y la marca (`:74-92`).

**Cómo se dan de baja hoy los métodos (pantalla «Métodos de verificación»)**

- TOTP: `MetodosDeVerificacion::quitarTotp()` (`src/Livewire/MetodosDeVerificacion.php:268-291`) →
  `Totp::quitar()` (`src/Metodos/Totp.php:69-86`) → `saveAppAuthenticationSecret(null)`. Audita `mfa.metodo_quitado`.
- Passkey: `quitarPasskey()` (`MetodosDeVerificacion.php:297-324`) → `Passkey::quitar()` (`src/Metodos/Passkey.php:187-217`)
  → `$actual->passkeys()->delete()` (sin identificador, todas).
- Códigos: `Recuperacion::quitar()` (`src/Metodos/Recuperacion.php:109-120`) y `CodigosDeRecuperacion::regenerar()`
  (`src/Support/CodigosDeRecuperacion.php:60-74`) los invalidan con `used_at = now()` (no borran filas).
- Todas las bajas pasan por `SelectorDeMetodos::quitar()` (`src/Support/SelectorDeMetodos.php:133-150`): cerrojo
  `mfa-cuenta:{id}` (`src/Support/CerrojoDeCuenta.php:47-56`) + política `seguiriaCumpliendoSin()` (`:85-111`), que
  lanza `BajaDeMetodoRechazada::porPolitica()`. **No son reutilizables para el rescate**: con `metodo_minimo` se
  negarían a quitar el último método fuerte, que es justo lo que el rescate tiene que hacer.
- Detección de «sistema que no adoptó»: `instanceof HasPasskeys` / `HasAppAuthentication`
  (`Passkey.php:55`, `Totp.php:36`, `Recuperacion.php:66`), tabla `passkeys` ausente (`Passkey.php:61-75`),
  `Schema::hasTable('mfa_recovery_codes')` (`Recuperacion.php:141-144`, `MetodosDeVerificacion.php:532,543`), columna
  de respaldo (`OfertaDeRespaldo.php:138-145`).

**`metodo_minimo`.** `SelectorDeMetodos::disponibles()` (`:33-55`) deja fuera todo método más débil que el mínimo
(`:44`). Con `metodo_minimo = totp|passkey` y una cuenta sin método fuerte, `elegir($usuario, 'email')` lanza
(`:173-181`) y `VerificarMfa::verificar()` responde «El método MFA seleccionado no está permitido» (`:308-315`):
**hoy el código de rescate tampoco entra** en ese caso (leído del código, no ejecutado). Es decir, la «primera vez»
de una cuenta sin método fuerte bajo `metodo_minimo` no está resuelta en el paquete. Ningún sistema lo configura hoy
(`config/muni-mfa.php:40` es `null` y ninguno de web, paginaweb, discapacidad, dispositivos, rrhh, control-acceso lo
publica con otro valor), pero quitar los métodos en el rescate convertiría ese hueco en un bloqueo seguro.

**Tests existentes.** `tests/Feature/MfaCodigoDeRescateTest.php` (rescate v1 y v2; ayudantes globales
`emitirRescate`, `rescatarCuenta`, `entrarTrasElRescate`, `ingresarAlPanel`, `preguntaDeRescate` con el texto literal
de la pregunta, `:39-93,237-243`), `tests/Feature/RescateDelPanelTest.php` (salida del comando),
`tests/Feature/MfaAuditoriaTest.php:115-149`. Fixtures: `tests/Fixtures/Usuario.php` implementa `HasPasskeys` y
`HasAppAuthentication`; el TOTP se siembra con `Usuario::factory()->create(['app_authentication_secret' => '…'])`; la
passkey con `(new PasskeyModel)->setRawAttributes([...])->saveQuietly()` (`tests/Feature/MfaDesafioPorMetodoTest.php:51-56`);
los códigos con `app(CodigosDeRecuperacion::class)->generar($usuario, N)`; la columna de respaldo con el stub
`database/migrations/agregar_respaldo_ofrecido_a_users.php.stub` + `OfertaDeRespaldo::olvidarEsquema()`
(`tests/Feature/MfaRespaldoCuentaNuevaTest.php:31-35`); el cerrojo tomado «por otra petición» con
`cerrojoDeLaCuenta()` (`tests/Pest.php:68-77`). `tests/Fixtures/UsuarioSinInicio.php` es un `User` sin interfaces.
Las funciones de un `*Test.php` solo existen si ese archivo se carga: los tests nuevos traen sus propios ayudantes
con nombres únicos (prefijo `rqm`/`rmm`).

**Compatibilidad observada en los consumidores.** `discapacidad-graneros` y `rrhh-graneros` afirman en sus tests el
texto literal de la pregunta de confirmación (`tests/Feature/MfaCodigoDeRescateTest.php`, `PREGUNTA_RESCATE`):
**la pregunta existente no se cambia**. `control-acceso-graneros` llama `RescateDeCuenta::cortar($usuario)` directo
en sus tests: **`cortar()` sin argumentos conserva su comportamiento**. `seguridad-graneros` tiene todavía su propio
`app/Console/Commands/CodigoDeRescate.php`: no recibe este cambio hasta que adopte el paquete.

### Diseño elegido

- Por omisión el rescate **quita** todos los métodos registrados (borra las passkeys, anula el secreto TOTP, invalida
  los códigos de recuperación sin usar) y **vuelve a nulo** `mfa_respaldo_ofrecido_en`, dentro de la MISMA transacción
  que rota la contraseña y corta las sesiones, y bajo el cerrojo de la cuenta (`mfa-cuenta:{id}`) cuando el sistema
  admite métodos. Si algo falla, no cambia nada (ni contraseña, ni corte, ni métodos) y no se emite código.
- No pasa por `SelectorDeMetodos::quitar()`: el rescate es un acto administrativo que está por encima de
  `metodo_minimo`. Lo hace una clase nueva y pequeña, `Support\MetodosRegistrados`, que cuenta y quita con las mismas
  detecciones que ya usa el paquete.
- `--conservar-metodos`: para «olvidé la contraseña pero mi teléfono está a salvo». En terminal pide una SEGUNDA
  confirmación explícita; con `--force` la opción ya es explícita. No quita nada ni toca la columna de respaldo.
- La salida y la auditoría dicen qué se quitó, solo con conteos (nunca nombres de passkeys, `credential_id`,
  secretos ni códigos).
- Con `metodo_minimo`, el código de rescate entra aunque la política excluya el correo, **solo** si la cuenta no
  tiene ningún método que cumpla la política (si conserva uno, se usa ese). Después cae en la pantalla de respaldo.
- Atomicidad real solo si `users`, `passkeys` y `mfa_recovery_codes` están en la misma conexión (es el caso de todos
  los sistemas); con conexiones distintas la transacción cubre solo la del usuario (se documenta en el README).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una operación más dentro de una transacción que ya existe y un objeto de valor con tres conteos; hay un solo consumidor (el comando) y un solo modo alternativo (`--conservar-metodos`), no tres casos concretos que justifiquen Strategy, Command ni Template Method. Se reutilizan las detecciones existentes (`instanceof`, `Schema::hasTable`) y el cerrojo de la cuenta.

## Tarea 1

**El rescate quita los métodos de la cuenta en la misma transacción (`RescateDeCuenta` + `MetodosRegistrados`).**

Archivos:

- Crear `tests/Feature/MfaRescateQuitaMetodosTest.php`
- Crear `src/Support/MetodosRegistrados.php`
- Modificar `src/Support/RescateDeCuenta.php`
- Modificar `src/Support/OfertaDeRespaldo.php`
- Modificar `src/Console/CodigoDeRescate.php`

### Test (escribirlo primero, completo)

`tests/Feature/MfaRescateQuitaMetodosTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Schema;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Muni\Mfa\Support\OfertaDeRespaldo;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioSinInicio;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

/**
 * El rescate es la respuesta a «sospecho que me robaron la cuenta». Si el
 * intruso alcanzó a registrar su passkey o su aplicación autenticadora, o copió
 * los códigos de recuperación, esos métodos no pueden sobrevivir al rescate.
 */
beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    Notification::fake();
});

const RQM_CLAVE_DE_ANTES = 'la-de-antes-del-rescate-2026';

const RQM_PREGUNTA_CONSERVAR = '¿Conservar los métodos de verificación de esta cuenta? Solo si la persona tiene sus dispositivos en su poder y nadie más pudo registrar uno.';

function rqmPasskey(Model $usuario, string $credencial, string $nombre = 'Llave del intruso'): void
{
    // Una fila basta para que la passkey cuente como registrada.
    // `setRawAttributes` esquiva el mutador de `data`.
    (new PasskeyModel)->setRawAttributes([
        'authenticatable_id' => $usuario->getKey(),
        'name' => $nombre,
        'credential_id' => $credencial,
        'data' => '{}',
    ])->saveQuietly();
}

/**
 * Una cuenta con dos passkeys, aplicación autenticadora y tres códigos de
 * recuperación sin usar.
 *
 * @return array{0: Usuario, 1: array<int, string>}
 */
function rqmCuentaConTodo(): array
{
    $usuario = Usuario::factory()->create([
        'password' => RQM_CLAVE_DE_ANTES,
        'app_authentication_secret' => 'secreto-totp-del-intruso',
    ]);
    rqmPasskey($usuario, 'cred-intruso-uno');
    rqmPasskey($usuario, 'cred-intruso-dos');
    $codigos = app(CodigosDeRecuperacion::class)->generar($usuario, 3);

    return [$usuario, $codigos];
}

/**
 * @param  array<string, mixed>  $opciones
 */
function rqmRescatar(Model $usuario, array $opciones = []): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->getAttribute('email'), '--force' => true] + $opciones))->toBe(0);

    return Artisan::output();
}

function rqmPasskeysDe(Model $usuario): int
{
    return DB::table('passkeys')->where('authenticatable_id', $usuario->getKey())->count();
}

function rqmCodigosVigentesDe(Model $usuario): int
{
    return DB::table('mfa_recovery_codes')->where('user_id', $usuario->getKey())->whereNull('used_at')->count();
}

function rqmSecretoDe(Model $usuario): mixed
{
    return DB::table('users')->where('id', $usuario->getKey())->value('app_authentication_secret');
}

function rqmPreguntaDeRescate(Model $usuario): string
{
    return '¿Rescatar la cuenta '.$usuario->getAttribute('email').'? Su contraseña cambia por una temporal y se cierran todas sus sesiones abiertas.';
}

/** El sistema que ya publicó y aplicó la migración de la columna de respaldo. */
function rqmConLaColumnaDeRespaldo(): void
{
    (require __DIR__.'/../../database/migrations/agregar_respaldo_ofrecido_a_users.php.stub')->up();
    OfertaDeRespaldo::olvidarEsquema();
}

// ── Por omisión, el rescate deja la cuenta limpia ────────────────────────────

it('quita las passkeys, la aplicación autenticadora y los códigos de recuperación, y lo dice', function (): void {
    [$usuario] = rqmCuentaConTodo();
    $otra = Usuario::factory()->create(['app_authentication_secret' => 'secreto-de-otra-cuenta']);
    rqmPasskey($otra, 'cred-de-otra-cuenta', 'Llave de otra persona');
    app(CodigosDeRecuperacion::class)->generar($otra, 2);

    $salida = rqmRescatar($usuario);

    expect(rqmPasskeysDe($usuario))->toBe(0)
        ->and(rqmSecretoDe($usuario))->toBeNull()
        ->and(rqmCodigosVigentesDe($usuario))->toBe(0)
        ->and($salida)->toContain('Se quitaron sus métodos de verificación: 2 passkeys, la aplicación autenticadora y 3 códigos de recuperación.')
        // Lo de otra cuenta no se toca.
        ->and(rqmPasskeysDe($otra))->toBe(1)
        ->and(rqmSecretoDe($otra))->not->toBeNull()
        ->and(rqmCodigosVigentesDe($otra))->toBe(2);
})->group('seguridad');

it('un código de recuperación copiado antes del rescate deja de servir', function (): void {
    [$usuario, $codigos] = rqmCuentaConTodo();

    rqmRescatar($usuario);

    expect(app(CodigosDeRecuperacion::class)->consumir($usuario, $codigos[0]))->toBeFalse();
})->group('seguridad');

it('dice las cantidades en singular cuando hay uno de cada uno', function (): void {
    $usuario = Usuario::factory()->create();
    rqmPasskey($usuario, 'cred-unica');
    app(CodigosDeRecuperacion::class)->generar($usuario, 1);

    expect(rqmRescatar($usuario))->toContain('Se quitaron sus métodos de verificación: 1 passkey y 1 código de recuperación.');
});

it('si la cuenta no tenía métodos lo dice y rescata igual', function (): void {
    $usuario = Usuario::factory()->create(['password' => RQM_CLAVE_DE_ANTES]);

    $salida = rqmRescatar($usuario);

    expect($salida)->toContain('La cuenta no tenía passkeys, aplicación autenticadora ni códigos de recuperación que quitar.')
        ->and(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->refresh()->password))->toBeFalse();
});

// ── --conservar-metodos ──────────────────────────────────────────────────────

it('con --conservar-metodos no quita nada, pero rota la contraseña y lo advierte', function (): void {
    [$usuario] = rqmCuentaConTodo();

    $salida = rqmRescatar($usuario, ['--conservar-metodos' => true]);

    expect(rqmPasskeysDe($usuario))->toBe(2)
        ->and(rqmSecretoDe($usuario))->not->toBeNull()
        ->and(rqmCodigosVigentesDe($usuario))->toBe(3)
        ->and(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->refresh()->password))->toBeFalse()
        ->and($salida)->toContain('Se CONSERVARON sus métodos de verificación (--conservar-metodos): 2 passkeys, la aplicación autenticadora y 3 códigos de recuperación.')
        ->and($salida)->not->toContain('Se quitaron');

    $registro = Activity::query()->where('event', 'mfa.rescate_emitido')->sole();
    expect($registro->properties['metodos'])->toBe('conservados')
        ->and($registro->properties->has('passkeys_quitadas'))->toBeFalse();
})->group('seguridad');

it('en una terminal, --conservar-metodos pide una segunda confirmación y con «no» no cambia nada', function (): void {
    [$usuario] = rqmCuentaConTodo();

    $this->artisan('panel:codigo-de-rescate', ['correo' => $usuario->email, '--conservar-metodos' => true])
        ->expectsConfirmation(rqmPreguntaDeRescate($usuario), 'yes')
        ->expectsConfirmation(RQM_PREGUNTA_CONSERVAR, 'no')
        ->assertFailed();

    $usuario->refresh();
    expect(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->password))->toBeTrue()
        ->and($usuario->sesiones_validas_desde)->toBeNull()
        ->and($usuario->two_factor_code)->toBeNull()
        ->and(rqmPasskeysDe($usuario))->toBe(2)
        ->and(Activity::query()->where('event', 'mfa.rescate_emitido')->count())->toBe(0);
})->group('seguridad');

it('en una terminal, confirmando las dos veces, conserva los métodos', function (): void {
    [$usuario] = rqmCuentaConTodo();

    $this->artisan('panel:codigo-de-rescate', ['correo' => $usuario->email, '--conservar-metodos' => true])
        ->expectsConfirmation(rqmPreguntaDeRescate($usuario), 'yes')
        ->expectsConfirmation(RQM_PREGUNTA_CONSERVAR, 'yes')
        ->assertSuccessful();

    expect(rqmPasskeysDe($usuario))->toBe(2)
        ->and(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->refresh()->password))->toBeFalse();
});

it('en una terminal, sin la opción, avisa lo que va a quitar y hace la misma pregunta de siempre', function (): void {
    [$usuario] = rqmCuentaConTodo();

    $this->artisan('panel:codigo-de-rescate', ['correo' => $usuario->email])
        ->expectsOutputToContain('Esta cuenta tiene registrados: 2 passkeys, la aplicación autenticadora y 3 códigos de recuperación.')
        ->expectsConfirmation(rqmPreguntaDeRescate($usuario), 'no')
        ->assertFailed();

    expect(rqmPasskeysDe($usuario))->toBe(2)
        ->and(rqmSecretoDe($usuario))->not->toBeNull();
});

// ── Sistemas que no adoptaron los tres métodos ───────────────────────────────

it('en un sistema sin interfaces ni tablas nuevas el rescate no falla', function (): void {
    Schema::dropIfExists('passkeys');
    Schema::dropIfExists('mfa_recovery_codes');
    Schema::table('users', fn ($tabla) => $tabla->dropColumn('app_authentication_secret'));
    config()->set('auth.providers.users.model', UsuarioSinInicio::class);

    $usuario = UsuarioSinInicio::query()->forceCreate([
        'name' => 'Ana', 'email' => 'ana-sin-adopcion@municipalidadgraneros.cl', 'password' => bcrypt(RQM_CLAVE_DE_ANTES),
    ]);

    $salida = rqmRescatar($usuario);

    expect($salida)->toContain('La cuenta no tenía passkeys, aplicación autenticadora ni códigos de recuperación que quitar.')
        ->and(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->refresh()->password))->toBeFalse()
        ->and($usuario->two_factor_code)->not->toBeNull();

    $registro = Activity::query()->where('event', 'mfa.rescate_emitido')->sole();
    expect($registro->properties['metodos'])->toBe('quitados')
        ->and($registro->properties['passkeys_quitadas'])->toBe('0')
        ->and($registro->properties['totp_quitado'])->toBe('no')
        ->and($registro->properties['codigos_invalidados'])->toBe('0');
});

it('con las interfaces pero sin publicar las tablas, quita lo que hay y no falla', function (): void {
    $usuario = Usuario::factory()->create(['app_authentication_secret' => 'secreto-totp-del-intruso']);
    Schema::dropIfExists('passkeys');
    Schema::dropIfExists('mfa_recovery_codes');

    $salida = rqmRescatar($usuario);

    expect(rqmSecretoDe($usuario))->toBeNull()
        ->and($salida)->toContain('Se quitaron sus métodos de verificación: la aplicación autenticadora.');
});

// ── Auditoría: cuenta lo quitado, sin datos sensibles ────────────────────────

it('la auditoría cuenta lo que se quitó y no guarda nombres, credenciales, secretos ni códigos', function (): void {
    [$usuario, $codigos] = rqmCuentaConTodo();

    rqmRescatar($usuario);

    $registro = Activity::query()->where('event', 'mfa.rescate_emitido')->sole();
    $todo = (string) json_encode(Activity::query()->get()->toArray());

    expect($registro->properties['metodos'])->toBe('quitados')
        ->and($registro->properties['passkeys_quitadas'])->toBe('2')
        ->and($registro->properties['totp_quitado'])->toBe('si')
        ->and($registro->properties['codigos_invalidados'])->toBe('3')
        // Lo que ya decía el rescate v2 sigue ahí.
        ->and($registro->properties['contrasena_rotada'])->toBe('si')
        ->and($registro->properties['sesiones_cortadas'])->toBe('si')
        ->and($registro->properties['origen'])->toBe('consola')
        ->and($todo)->not->toContain('cred-intruso-uno')
        ->and($todo)->not->toContain('Llave del intruso')
        ->and($todo)->not->toContain('secreto-totp-del-intruso')
        ->and($todo)->not->toContain($codigos[0]);
})->group('seguridad');

it('la salida del comando tampoco muestra nombres de passkeys, credenciales ni secretos', function (): void {
    [$usuario] = rqmCuentaConTodo();

    $salida = rqmRescatar($usuario);

    expect($salida)->not->toContain('cred-intruso-uno')
        ->and($salida)->not->toContain('Llave del intruso')
        ->and($salida)->not->toContain('secreto-totp-del-intruso');
})->group('seguridad');

// ── La pantalla de respaldo se vuelve a ofrecer ──────────────────────────────

it('mfa_respaldo_ofrecido_en vuelve a nulo para que se le ofrezca registrar un método de nuevo', function (): void {
    [$usuario] = rqmCuentaConTodo();
    // La cuenta ya existía al migrar: queda marcada.
    rqmConLaColumnaDeRespaldo();
    expect(DB::table('users')->where('id', $usuario->id)->value('mfa_respaldo_ofrecido_en'))->not->toBeNull();

    $salida = rqmRescatar($usuario);

    expect(DB::table('users')->where('id', $usuario->id)->value('mfa_respaldo_ofrecido_en'))->toBeNull()
        ->and(OfertaDeRespaldo::corresponde(Usuario::query()->findOrFail($usuario->id)))->toBeTrue()
        ->and($salida)->toContain('le ofrecerá registrar uno de nuevo');
});

it('con --conservar-metodos la marca de respaldo no se toca', function (): void {
    [$usuario] = rqmCuentaConTodo();
    rqmConLaColumnaDeRespaldo();

    rqmRescatar($usuario, ['--conservar-metodos' => true]);

    expect(DB::table('users')->where('id', $usuario->id)->value('mfa_respaldo_ofrecido_en'))->not->toBeNull();
});

// ── Atomicidad ───────────────────────────────────────────────────────────────

it('si quitar los métodos falla, no cambia nada: ni contraseña, ni corte, ni métodos, ni código', function (): void {
    [$usuario] = rqmCuentaConTodo();

    DB::listen(function ($consulta): void {
        if (str_starts_with($consulta->sql, 'update') && str_contains($consulta->sql, 'mfa_recovery_codes')) {
            throw new RuntimeException('falla simulada al invalidar los códigos');
        }
    });

    expect(fn () => Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->email, '--force' => true]))
        ->toThrow(RuntimeException::class, 'falla simulada');

    $usuario = Usuario::query()->findOrFail($usuario->id);
    expect(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->password))->toBeTrue()
        ->and($usuario->sesiones_validas_desde)->toBeNull()
        ->and($usuario->two_factor_code)->toBeNull()
        ->and(rqmPasskeysDe($usuario))->toBe(2)
        ->and(rqmSecretoDe($usuario))->not->toBeNull()
        ->and(rqmCodigosVigentesDe($usuario))->toBe(3)
        ->and(Activity::query()->where('event', 'mfa.rescate_emitido')->count())->toBe(0);
})->group('seguridad');

it('si hay otro cambio de métodos en curso, el rescate no corre y lo dice', function (): void {
    [$usuario] = rqmCuentaConTodo();
    // Otra petición tiene tomado el cerrojo de la cuenta.
    expect(cerrojoDeLaCuenta($usuario, 60)->get())->toBeTrue();

    $codigo = Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->email, '--force' => true]);

    $usuario = Usuario::query()->findOrFail($usuario->id);
    expect($codigo)->toBe(1)
        ->and(Artisan::output())->toContain('No se cambió nada')
        ->and(Hash::check(RQM_CLAVE_DE_ANTES, (string) $usuario->password))->toBeTrue()
        ->and($usuario->two_factor_code)->toBeNull()
        ->and(rqmPasskeysDe($usuario))->toBe(2);
})->group('seguridad');

it('RescateDeCuenta::cortar() sin argumentos sigue sin tocar los métodos', function (): void {
    [$usuario] = rqmCuentaConTodo();

    Muni\Mfa\Support\RescateDeCuenta::cortar($usuario);

    expect(rqmPasskeysDe($usuario))->toBe(2)
        ->and(rqmSecretoDe($usuario))->not->toBeNull()
        ->and(rqmCodigosVigentesDe($usuario))->toBe(3);
});
```

Rojo:

```bash
bash "$S/verificar.sh" rescate-quita-metodos 1 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaRescateQuitaMetodosTest.php'
```

### Implementación

**1. Crear `src/Support/MetodosRegistrados.php`**

```php
<?php

declare(strict_types=1);

namespace Muni\Mfa\Support;

use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Muni\Mfa\Metodos\Passkey;
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;

/**
 * Lo que una cuenta tiene registrado además del correo: passkeys, aplicación
 * autenticadora y códigos de recuperación sin usar. Solo conteos: nunca
 * nombres de passkeys, credenciales, secretos ni códigos.
 *
 * `quitarDe()` es del RESCATE (`RescateDeCuenta`): no pasa por
 * `SelectorDeMetodos::quitar()` porque el rescate está por encima de
 * `metodo_minimo` (tiene que poder quitar también el último método fuerte).
 * La pantalla «Métodos de verificación» sigue dando de baja por el selector.
 *
 * Un sistema que no adoptó los métodos (el `User` no implementa las
 * interfaces, las tablas no existen) da cero y no consulta nada que no exista.
 */
final class MetodosRegistrados
{
    private const TABLA_DE_CODIGOS = 'mfa_recovery_codes';

    public function __construct(
        public readonly int $passkeys = 0,
        public readonly bool $totp = false,
        public readonly int $codigos = 0,
    ) {}

    /** Si el sistema puede tener algo que quitar (decide si hace falta el cerrojo de la cuenta). */
    public static function admite(Model $usuario): bool
    {
        return $usuario instanceof HasPasskeys
            || $usuario instanceof HasAppAuthentication
            || Schema::hasTable(self::TABLA_DE_CODIGOS);
    }

    /** Lo que la cuenta tiene hoy, sin tocar nada. */
    public static function de(Model $usuario): self
    {
        return new self(
            self::passkeys($usuario, quitar: false),
            self::totp($usuario, quitar: false),
            self::codigos($usuario, quitar: false),
        );
    }

    /**
     * Quita todo y devuelve lo que quitó. Quien llama abre la transacción
     * (`RescateDeCuenta::cortar()`).
     */
    public static function quitarDe(Model $usuario): self
    {
        return new self(
            self::passkeys($usuario, quitar: true),
            self::totp($usuario, quitar: true),
            self::codigos($usuario, quitar: true),
        );
    }

    public function hayAlguno(): bool
    {
        return $this->passkeys > 0 || $this->totp || $this->codigos > 0;
    }

    /** «2 passkeys, la aplicación autenticadora y 3 códigos de recuperación». Vacío si no hay nada. */
    public function descripcion(): string
    {
        $partes = [];

        if ($this->passkeys > 0) {
            $partes[] = $this->passkeys === 1 ? '1 passkey' : $this->passkeys.' passkeys';
        }

        if ($this->totp) {
            $partes[] = 'la aplicación autenticadora';
        }

        if ($this->codigos > 0) {
            $partes[] = $this->codigos === 1 ? '1 código de recuperación' : $this->codigos.' códigos de recuperación';
        }

        $ultima = (string) array_pop($partes);

        return $partes === [] ? $ultima : implode(', ', $partes).' y '.$ultima;
    }

    /**
     * @return array<string, string>
     */
    public function paraAuditoria(): array
    {
        return [
            'passkeys_quitadas' => (string) $this->passkeys,
            'totp_quitado' => $this->totp ? 'si' : 'no',
            'codigos_invalidados' => (string) $this->codigos,
        ];
    }

    private static function passkeys(Model $usuario, bool $quitar): int
    {
        // `Passkey::registrado()` ya resuelve «el sistema no publicó la tabla».
        if (! $usuario instanceof Authenticatable || ! $usuario instanceof HasPasskeys || ! app(Passkey::class)->registrado($usuario)) {
            return 0;
        }

        $passkeys = $usuario->passkeys();

        return $quitar ? (int) $passkeys->delete() : (int) $passkeys->count();
    }

    private static function totp(Model $usuario, bool $quitar): bool
    {
        if (! $usuario instanceof HasAppAuthentication || blank($usuario->getAppAuthenticationSecret())) {
            return false;
        }

        if ($quitar) {
            $usuario->saveAppAuthenticationSecret(null);
        }

        return true;
    }

    private static function codigos(Model $usuario, bool $quitar): int
    {
        if (! Schema::hasTable(self::TABLA_DE_CODIGOS)) {
            return 0;
        }

        $vigentes = DB::table(self::TABLA_DE_CODIGOS)
            ->where('user_id', $usuario->getKey())
            ->whereNull('used_at');

        // Igual que `Recuperacion::quitar()`: invalidar es marcarlos usados.
        return $quitar
            ? $vigentes->update(['used_at' => now(), 'updated_at' => now()])
            : $vigentes->count();
    }
}
```

(Si PHPStan nivel 8 objeta algún estrechamiento de tipos, ajustar con `instanceof`/`assert`, sin `@phpstan-ignore`
ni baseline.)

**2. `src/Support/OfertaDeRespaldo.php`** — agregar, debajo de `marcar()`:

```php
    /**
     * El rescate quitó los métodos de la cuenta: vuelve a ser «nueva» para
     * que, al entrar, se le ofrezca registrar uno. Sin la columna no hace nada.
     */
    public static function reiniciar(Model $usuario): void
    {
        if (! self::tieneColumna($usuario)) {
            return;
        }

        $usuario->getConnection()
            ->table($usuario->getTable())
            ->where($usuario->getKeyName(), $usuario->getKey())
            ->update([self::COLUMNA => null]);

        $usuario->setRawAttributes([...$usuario->getAttributes(), self::COLUMNA => null]);
        $usuario->syncOriginalAttribute(self::COLUMNA);
    }
```

**3. `src/Support/RescateDeCuenta.php`**

- Firma nueva de `cortar` (compatible: sin el segundo argumento hace lo de siempre):

```php
    /**
     * @param  (Closure(Model): void)|null  $ademas  corre DENTRO de la transacción, después del corte: si lanza, no se rota ni se corta nada
     */
    public static function cortar(Model $usuario, ?Closure $ademas = null): string
```

  Dentro del `transaction(...)`, después de `self::borrarSesionesGuardadas($usuario);`:

```php
            if ($ademas !== null) {
                $ademas($usuario);
            }
```

  (agregar `$ademas` al `use` del closure e `use Closure;` arriba).

- Método nuevo:

```php
    /**
     * El rescate completo: además de rotar y cortar, QUITA los métodos de
     * verificación de la cuenta (passkeys, aplicación autenticadora, códigos de
     * recuperación) y la deja como «nueva» para la pantalla de respaldo. Todo en
     * la misma transacción, y bajo el cerrojo de la cuenta cuando el sistema
     * admite métodos: un alta o una baja en curso no se cruza con el rescate.
     *
     * @return array{0: string, 1: MetodosRegistrados} la contraseña temporal en claro y lo que se quitó
     *
     * @throws LockTimeoutException si hay otro cambio de métodos en curso: no cambió nada
     */
    public static function cortarQuitandoMetodos(Model $usuario): array
    {
        $quitados = new MetodosRegistrados;

        $rescatar = function (Model $cuenta) use (&$quitados): string {
            return self::cortar($cuenta, function (Model $actual) use (&$quitados): void {
                $quitados = MetodosRegistrados::quitarDe($actual);
                OfertaDeRespaldo::reiniciar($actual);
            });
        };

        // Un sistema que no adoptó los métodos no tiene qué serializar: no se
        // le exige un store con cerrojos para poder rescatar.
        if (! $usuario instanceof Authenticatable || ! MetodosRegistrados::admite($usuario)) {
            return [$rescatar($usuario), $quitados];
        }

        $contrasena = app(CerrojoDeCuenta::class)->ejecutar(
            $usuario,
            fn (Authenticatable $actual): string => $rescatar($actual instanceof Model ? $actual : $usuario),
        );

        // El cerrojo trabajó sobre la cuenta recién leída: el modelo de quien
        // llamó se pone al día (lo usa `CodigoPendiente::generarDeRescate()`).
        $usuario->refresh();

        return [$contrasena, $quitados];
    }
```

  Imports: `Illuminate\Contracts\Auth\Authenticatable`, `Illuminate\Contracts\Cache\LockTimeoutException`.
  Actualizar el docblock de la clase: agregar la viñeta «quita los métodos de verificación registrados (salvo
  `--conservar-metodos`)».

**4. `src/Console/CodigoDeRescate.php`**

- Firma:

```php
    protected $signature = 'panel:codigo-de-rescate {correo : La dirección de quien está intentando entrar}
        {--force : Emitir sin pedir confirmación (obligatorio sin terminal)}
        {--conservar-metodos : No quitar las passkeys, la aplicación autenticadora ni los códigos de recuperación (solo si la persona tiene sus dispositivos en su poder)}';

    protected $description = 'Rescata una cuenta: rota su contraseña, cierra sus sesiones, quita sus métodos de verificación y muestra un código del segundo factor.';
```

- Después de `$enMicrosegundos = …` (`:83`):

```php
        $conservar = $this->option('conservar-metodos') === true;
        $registrados = MetodosRegistrados::de($usuario);
```

- En la rama interactiva (`:90-105`), ANTES de la pregunta existente (que **no cambia de texto**):

```php
            if (! $conservar && $registrados->hayAlguno()) {
                $this->line('');
                $this->line('  Esta cuenta tiene registrados: '.$registrados->descripcion().'.');
                $this->line('  El rescate los QUITA: la persona vuelve a registrarlos al entrar. Para no quitarlos, cancela y repite con --conservar-metodos.');
                $this->line('');
            }
```

  y DESPUÉS de la pregunta existente, dentro del mismo `if (! $forzado)`:

```php
            if ($conservar && ! $this->confirm('¿Conservar los métodos de verificación de esta cuenta? Solo si la persona tiene sus dispositivos en su poder y nadie más pudo registrar uno.')) {
                $this->line('  No se cambió nada.');

                return self::FAILURE;
            }
```

- Reemplazar `$contrasena = RescateDeCuenta::cortar($usuario);` (`:118`) por:

```php
        try {
            [$contrasena, $quitados] = $conservar
                ? [RescateDeCuenta::cortar($usuario), null]
                : RescateDeCuenta::cortarQuitandoMetodos($usuario);
        } catch (LockTimeoutException) {
            $this->line('');
            $this->line('  <fg=red>Hay otro cambio en los métodos de verificación de esa cuenta en curso. No se cambió nada: repite el comando en unos segundos.</>');
            $this->line('');

            return self::FAILURE;
        }
```

- Auditoría (`:122-126`): agregar al arreglo

```php
            'metodos' => $quitados === null ? 'conservados' : 'quitados',
            ...($quitados?->paraAuditoria() ?? []),
```

- Salida: después de la línea «La contraseña anterior ya no sirve…» (`:139`):

```php
        if ($quitados === null) {
            $this->line('  <fg=yellow>Se CONSERVARON sus métodos de verificación (--conservar-metodos)'
                .($registrados->hayAlguno() ? ': '.$registrados->descripcion() : '').'.</>');
            $this->line('  <fg=yellow>Si hay cualquier sospecha de que alguien más entró a la cuenta, repite el rescate sin esa opción.</>');
        } elseif ($quitados->hayAlguno()) {
            $this->line('  Se quitaron sus métodos de verificación: '.$quitados->descripcion().'.');
            $this->line('  Al entrar con el código de rescate, el sistema le ofrecerá registrar uno de nuevo.');
        } else {
            $this->line('  La cuenta no tenía passkeys, aplicación autenticadora ni códigos de recuperación que quitar.');
        }
```

  Imports: `Illuminate\Contracts\Cache\LockTimeoutException`, `Muni\Mfa\Support\MetodosRegistrados`. Actualizar el
  docblock de la clase con un párrafo «Rescate v3 (auditoría 2026-11)».

Verde y regresión del rescate:

```bash
bash "$S/verificar.sh" rescate-quita-metodos 1 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaRescateQuitaMetodosTest.php'
bash "$S/verificar.sh" rescate-quita-metodos 1 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/RescateDelPanelTest.php tests/Feature/MfaAuditoriaTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php'
bash "$S/verificar.sh" rescate-quita-metodos 1 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `feat(rescate): el rescate quita los métodos de verificación de la cuenta`

## Tarea 2

**Con `metodo_minimo`, el dueño vuelve a entrar con el código de rescate y pasa por la pantalla de respaldo.**

Archivos:

- Crear `tests/Feature/MfaRescateConMetodoMinimoTest.php`
- Modificar `src/Livewire/VerificarMfa.php`

### Test (escribirlo primero, completo)

`tests/Feature/MfaRescateConMetodoMinimoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\OfertaDeRespaldo;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

/**
 * Una política que exige passkey o aplicación autenticadora deja fuera al
 * correo. El rescate quita justo esos métodos: el código de rescate —que emite
 * quien administra el servidor y solo vale con la contraseña temporal— tiene
 * que dejar entrar a la cuenta que quedó sin ningún método que cumpla, para
 * que registre uno de nuevo.
 */
beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    Notification::fake();

    (require __DIR__.'/../../database/migrations/agregar_respaldo_ofrecido_a_users.php.stub')->up();
    OfertaDeRespaldo::olvidarEsquema();
});

/**
 * @param  array<string, mixed>  $opciones
 */
function rmmCodigoDeRescate(Model $usuario, array $opciones = []): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $usuario->getAttribute('email'), '--force' => true] + $opciones))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $coincidencia);

    return $coincidencia[1] ?? '';
}

/** Una sesión que ingresó DESPUÉS del rescate (con la contraseña temporal). */
function rmmEntrarTrasElRescate(Usuario $usuario): void
{
    test()->travel(2)->seconds();
    test()->actingAs($usuario->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));
}

function rmmPasskey(Model $usuario): void
{
    (new PasskeyModel)->setRawAttributes([
        'authenticatable_id' => $usuario->getKey(),
        'name' => 'Llave',
        'credential_id' => 'cred-'.$usuario->getKey(),
        'data' => '{}',
    ])->saveQuietly();
}

it('con metodo_minimo, tras el rescate el dueño entra con el código y llega a la pantalla de respaldo', function (string $minimo): void {
    config()->set('muni-mfa.metodo_minimo', $minimo);
    $usuario = Usuario::factory()->create(['app_authentication_secret' => 'secreto-totp']);
    rmmPasskey($usuario);

    $codigo = rmmCodigoDeRescate($usuario);
    rmmEntrarTrasElRescate($usuario);

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.respaldo'));

    // No se mandó ningún correo: el código vigente es el de rescate.
    Notification::assertNothingSent();

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(Activity::query()->where('event', 'mfa.verificado')->sole()->properties['via'])->toBe('rescate');
})->with(['totp', 'passkey'])->group('seguridad');

it('sin rescate, la política sigue dejando fuera al código por correo', function (): void {
    config()->set('muni-mfa.metodo_minimo', 'totp');
    $usuario = Usuario::factory()->create();
    $usuario->forceFill([
        'two_factor_code' => huellaDe($usuario, '123456'),
        'two_factor_expires_at' => now()->addMinutes(9),
    ])->save();
    $this->actingAs($usuario);

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar')->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('si la cuenta conserva un método que cumple la política, el código de rescate no la rebaja', function (): void {
    config()->set('muni-mfa.metodo_minimo', 'totp');
    $usuario = Usuario::factory()->create(['app_authentication_secret' => 'secreto-totp']);

    $codigo = rmmCodigoDeRescate($usuario, ['--conservar-metodos' => true]);
    rmmEntrarTrasElRescate($usuario);

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('con metodo_minimo, una sesión anterior al rescate tampoco puede usar el código', function (): void {
    config()->set('muni-mfa.metodo_minimo', 'totp');
    $usuario = Usuario::factory()->create(['app_authentication_secret' => 'secreto-totp']);

    $codigo = rmmCodigoDeRescate($usuario);

    $this->actingAs($usuario->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->subMinute()->getPreciseTimestamp(6));

    livewire(VerificarMfa::class)->set('code', $codigo)->call('verificar')->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('sin metodo_minimo, tras el rescate entra y también se le ofrece el respaldo', function (): void {
    $usuario = Usuario::factory()->create(['app_authentication_secret' => 'secreto-totp']);

    $codigo = rmmCodigoDeRescate($usuario);
    rmmEntrarTrasElRescate($usuario);

    livewire(VerificarMfa::class)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.respaldo'));
});
```

Rojo (fallan el primero —dos casos— porque hoy la política rechaza el correo; el último ya pasa con la Tarea 1):

```bash
bash "$S/verificar.sh" rescate-quita-metodos 2 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaRescateConMetodoMinimoTest.php'
```

### Implementación

`src/Livewire/VerificarMfa.php`, en `verificar()` (`:306-316`): el `catch` deja pasar SOLO el rescate de una cuenta
sin ningún método que cumpla la política.

```php
        try {
            $metodo = $selector->elegir($usuario, $this->metodo);
        } catch (AuthorizationException) {
            if (! $this->esRescateSinMetodoQueCumpla($usuario, $selector)) {
                // El intento no llega a verificarse: si el método pedido tenía un
                // desafío pendiente (passkey), se gasta igual.
                $selector->descartarDesafioDe($this->metodo);
                $this->addError('code', 'El método MFA seleccionado no está permitido.');
                $this->dispatch('mfa-fallido');

                return;
            }

            // Sigue por el camino del correo, con todos sus topes y la
            // exigencia de una sesión posterior al rescate.
            $metodo = app(Email::class);
        }
```

y el método privado nuevo:

```php
    /**
     * El rescate quita los métodos de la cuenta; con `metodo_minimo` la
     * política deja fuera al correo y nadie podría volver a entrar. El código
     * de rescate (lo emite quien administra el servidor y solo vale junto con
     * la contraseña temporal) entra igual, pero SOLO si la cuenta no tiene
     * ningún método que cumpla la política: si conserva uno, se usa ese.
     */
    private function esRescateSinMetodoQueCumpla(Model $usuario, SelectorDeMetodos $selector): bool
    {
        return $this->metodo === 'email'
            && CodigoPendiente::esDeRescate($usuario)
            && $selector->disponibles($usuario) === [];
    }
```

Import: `Muni\Mfa\Metodos\Email`. No se toca `SelectorDeMetodos`, `PoliticaMfa` ni la vista.

Verde y regresión:

```bash
bash "$S/verificar.sh" rescate-quita-metodos 2 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaRescateConMetodoMinimoTest.php'
bash "$S/verificar.sh" rescate-quita-metodos 2 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaRescateQuitaMetodosTest.php'
bash "$S/verificar.sh" rescate-quita-metodos 2 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `fix(rescate): el código de rescate entra con metodo_minimo si la cuenta quedó sin métodos`

## Tarea 3

**Documentación de la 1.26.0: CHANGELOG con «Atención al subir», README y `DocumentacionTest`.**

Archivos:

- Modificar `tests/Feature/DocumentacionTest.php`
- Modificar `CHANGELOG.md`
- Modificar `README.md`
- Modificar `config/muni-mfa.php` (solo el comentario del bloque `rescate`, sin cambiar valores)

### Test (escribirlo primero)

En `tests/Feature/DocumentacionTest.php`:

1. En el test `'el CHANGELOG de 1.25.2 dice que el corte de sesiones no confunde un token con una sesión revocada'`
   quitar la aserción de que «Sin publicar» queda vacío (la versión más nueva pasa a ser la 1.26.0). Queda:

```php
    // (Que «Sin publicar» quede vacío lo comprueba la prueba de la versión más nueva.)
    expect($nueva)->not->toBeFalse()
        ->and($nueva)->toBeGreaterThan($sinPublicar)
        ->and($nueva)->toBeLessThan($anterior);
```

2. Agregar al final:

```php
it('el CHANGELOG de 1.26.0 anuncia que el rescate quita los métodos de verificación y cómo subir', function () {
    $changelog = (string) file_get_contents(__DIR__.'/../../CHANGELOG.md');

    $sinPublicar = (int) strpos($changelog, '## [Sin publicar]');
    $nueva = strpos($changelog, '## [1.26.0] - 2026-11-17');
    $anterior = (int) strpos($changelog, '## [1.25.2]');

    // La versión más nueva: justo debajo de «Sin publicar», que queda vacío.
    expect($nueva)->not->toBeFalse()
        ->and($nueva)->toBeGreaterThan($sinPublicar)
        ->and($nueva)->toBeLessThan($anterior)
        ->and(trim(substr($changelog, $sinPublicar + strlen('## [Sin publicar]'), (int) $nueva - $sinPublicar - strlen('## [Sin publicar]'))))->toBe('');

    $seccion = substr($changelog, (int) $nueva, $anterior - (int) $nueva);

    expect($seccion)
        ->toContain('### Cambiado')
        ->toContain('### Agregado')
        ->toContain('### Atención al subir')
        ->toContain('panel:codigo-de-rescate')
        ->toContain('--conservar-metodos')
        ->toContain('passkeys')
        ->toContain('aplicación autenticadora')
        ->toContain('códigos de recuperación')
        ->toContain('mfa_respaldo_ofrecido_en')
        ->toContain('metodo_minimo')
        ->toContain('passkeys_quitadas')
        ->toContain('RescateDeCuenta::cortar()');
});

it('el README explica que el rescate quita los métodos y cuándo usar --conservar-metodos', function () {
    $readme = (string) file_get_contents(__DIR__.'/../../README.md');
    $rescate = substr($readme, (int) strpos($readme, '## Rescate'));
    $rescate = substr($rescate, 0, (int) strpos($rescate, "\n## ", 5));

    expect($rescate)
        ->toContain('--conservar-metodos')
        ->toContain('passkeys')
        ->toContain('aplicación autenticadora')
        ->toContain('códigos de recuperación')
        ->toContain('mfa.respaldo')
        ->toContain('metodo_minimo')
        ->toContain('passkeys_quitadas')
        ->toContain('totp_quitado')
        ->toContain('codigos_invalidados');
});
```

La fecha `2026-11-17` es la del día en que se escribió el plan: si la versión se fecha otro día, cambiarla en el
CHANGELOG y en este test en el mismo commit.

Rojo:

```bash
bash "$S/verificar.sh" rescate-quita-metodos 3 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/DocumentacionTest.php'
```

### Implementación

**`CHANGELOG.md`** — entre `## [Sin publicar]` (que queda vacío) y `## [1.25.2]`:

```markdown
## [1.26.0] - 2026-11-17

El rescate es la respuesta a «sospecho que me robaron la cuenta», pero dejaba
vivos los métodos que el intruso pudo registrar o copiar.

### Cambiado

- **`panel:codigo-de-rescate` ahora quita los métodos de verificación de la
  cuenta**: borra sus passkeys, anula la aplicación autenticadora e invalida los
  códigos de recuperación sin usar, en la misma transacción que rota la
  contraseña y corta las sesiones (si algo falla, no cambia nada). El comando
  dice cuántos quitó y la auditoría `mfa.rescate_emitido` agrega `metodos`
  (`quitados` / `conservados`), `passkeys_quitadas`, `totp_quitado` y
  `codigos_invalidados`: solo conteos, nunca nombres, credenciales, secretos ni
  códigos. La cuenta vuelve a tener `mfa_respaldo_ofrecido_en` en nulo: al
  entrar con el código de rescate pasa por «Agrega un método de respaldo».
- **Con `metodo_minimo`, el código de rescate entra aunque la política deje
  fuera al correo**, solo si la cuenta no tiene ningún método que cumpla la
  política (si conserva uno, se usa ese). Antes, una cuenta sin método fuerte
  bajo `metodo_minimo` no podía entrar ni con el rescate.

### Agregado

- Opción `--conservar-metodos`, para quien olvidó la contraseña pero tiene sus
  dispositivos en su poder: rota la contraseña y corta las sesiones sin quitar
  los métodos. En una terminal pide una segunda confirmación.
- `Muni\Mfa\Support\MetodosRegistrados` (conteo y baja de los métodos de una
  cuenta), `RescateDeCuenta::cortarQuitandoMetodos()` y
  `OfertaDeRespaldo::reiniciar()`.

### Atención al subir

- **Cambia lo que hace un comando que ya existe.** Quien rescate una cuenta con
  passkey o aplicación autenticadora la deja sin ellas: la persona entra con la
  contraseña temporal y el código de rescate, y las registra de nuevo. Si solo
  olvidó la contraseña, usar `--conservar-metodos`. Actualizar el runbook de
  soporte de cada sistema.
- No hay migraciones nuevas ni configuración que cambiar. Un sistema que no
  adoptó passkey, autenticador ni códigos (el `User` no implementa las
  interfaces, las tablas no existen) no nota ningún cambio.
- La pregunta de confirmación del comando no cambió de texto.
  `RescateDeCuenta::cortar()` sin argumentos sigue sin tocar los métodos: quien
  lo llame directo y quiera el rescate completo usa `cortarQuitandoMetodos()`.
- Las tres tablas (`users`, `passkeys`, `mfa_recovery_codes`) tienen que estar
  en la misma conexión para que la operación sea atómica (es lo normal).
- Si hay otro cambio de métodos de esa cuenta en curso, el comando no cambia
  nada y pide repetirlo.
```

**`README.md`**, sección `## Rescate` (`:140-156`): reescribir el primer párrafo tras el bloque `bash` para decir
que, además, el rescate **quita las passkeys, la aplicación autenticadora y los códigos de recuperación** de la
cuenta, en la misma transacción; que la salida dice cuántos y la auditoría agrega `metodos`, `passkeys_quitadas`,
`totp_quitado` y `codigos_invalidados` (solo conteos); que la persona entra con la contraseña temporal y el código y
pasa por `route('mfa.respaldo')` para registrar un método de nuevo (necesita la columna
`mfa_respaldo_ofrecido_en` y `ofrecer_respaldo`); un bloque

```bash
php artisan panel:codigo-de-rescate persona@municipalidadgraneros.cl --conservar-metodos
```

con cuándo usarlo («olvidó la contraseña y tiene sus dispositivos; ante cualquier sospecha de intrusión, sin la
opción») y que en terminal pide una segunda confirmación; y un párrafo sobre `metodo_minimo`: el código de rescate
entra aunque la política excluya el correo solo si la cuenta no tiene ningún método que cumpla, y **la persona debe
registrar un método en esa misma sesión**: si no lo hace, bajo `metodo_minimo` no podrá volver a entrar sin otro
rescate. Mantener intactas las cadenas que ya exigen los demás tests del archivo (`panel:codigo-de-rescate`,
`mfa.rescate_emitido`, etc.). En `## Seguridad` no se cambia nada.

**`config/muni-mfa.php`**: en el comentario del bloque `rescate` (`:102-107`) agregar una línea: el rescate quita los
métodos de verificación de la cuenta salvo `--conservar-metodos`. Sin llaves nuevas.

Verde:

```bash
bash "$S/verificar.sh" rescate-quita-metodos 3 'XDEBUG_MODE=off ./vendor/bin/pest tests/Feature/DocumentacionTest.php'
```

Commit: `docs(rescate): documenta la 1.26.0 y la opción --conservar-metodos`

### Verificación final

```bash
bash "$S/verificar.sh" rescate-quita-metodos final 'make check'
bash "$S/verificar.sh" rescate-quita-metodos final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" rescate-quita-metodos final 'universal-pattern-detector --with-semgrep --base origin/develop .'
bash "$S/verificar.sh" rescate-quita-metodos final 'git diff --stat origin/develop -- composer.json composer.lock .githooks | wc -l | grep -qx 0'
```

Zona sensible (autenticación y recuperación de cuenta): la aprobación de Copilot queda provisional y la confirma
otra casa.

## Fuera de alcance

- Publicar: push, PR, tag `v1.26.0` y subir la versión en los sistemas (web, paginaweb, discapacidad, dispositivos,
  rrhh, control-acceso). Los hace César; el tag, solo tras el merge verificado.
- `seguridad-graneros`: tiene su propio `app/Console/Commands/CodigoDeRescate.php` y `RescateDelSegundoFactor`; recibe
  este cambio cuando adopte el paquete (o con un plan propio si se quiere antes).
- La «primera vez» de una cuenta NUEVA sin método fuerte bajo `metodo_minimo` (hoy no puede entrar sin rescate) y
  obligar a registrar un método antes de salir de la pantalla de respaldo. Es un hueco anterior a este plan.
- Carrera residual: un alta de método (passkey/TOTP) de una sesión del intruso que ya pasó el middleware y toma el
  cerrojo justo DESPUÉS del rescate. Cerrarla exige que las altas, bajo el cerrojo, comprueben que la sesión es
  posterior al corte (`MetodosDeVerificacion::confirmarTotp()`, `PasskeyMfaController::registrar()`,
  `regenerarCodigos()`): plan aparte.
- Rescate desde el panel (botón para un administrador), aviso por correo a la persona de que su cuenta fue rescatada,
  y obligar a cambiar la contraseña temporal al entrar.
- Borrar las filas de `mfa_recovery_codes` (se invalidan con `used_at`, como hace hoy el paquete) y los códigos de
  recuperación propios de Filament (`HasAppAuthenticationRecovery`), que el paquete no usa.
- Cortar WebSockets (Reverb) y revocar tokens personales de Sanctum en el rescate.
- Cambiar `SelectorDeMetodos`, `PoliticaMfa`, las vistas o cualquier migración.
- `composer install` / `composer update`, `.githooks/` y el arnés de revisión.

PLAN_LISTO
