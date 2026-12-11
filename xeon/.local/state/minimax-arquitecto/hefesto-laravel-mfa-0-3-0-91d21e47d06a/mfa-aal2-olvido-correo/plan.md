# Plan `mfa-aal2-olvido-correo`: enrolamiento forzado por rol, olvido del dueño con seudónimo y correo solo como recuperación

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`. Origen: decisiones de César del 1-dic
(noche), transmitidas por el coordinador:
1. **AAL2 por rol (aprobado):** las cuentas de dueño, administrador y facturación quedan obligadas a activar TOTP o
   passkey en su próximo ingreso. Al resto se le ofrece, sin obligar. Incluye las cuentas **existentes** que no
   tienen factor.
2. **Olvido de cuenta:** se seudonimiza con un HMAC estable y se conserva la auditoría. El paquete gana un método
   para olvidar al dueño: borra sus datos personales y deja el seudónimo.
3. **Correo solo como recuperación (aprobado, comportamiento fijo):** con TOTP o passkey, el correo deja de ser
   factor de ingreso y queda solo como recuperación, con 24 horas de espera y avisos. **No es una opción de
   configuración.**

Es un anexo sellado aparte, el **último** de la 0.3.0. Orden: `mfa-canales` → `mfa-recuperacion-64bits` →
`mfa-totp-passkeys` → `mfa-dueno-polimorfico` → `mfa-valores-cesar` → `mfa-canales-debiles` → `mfa-ui-metodos` →
**`mfa-aal2-olvido-correo`**. Mismo worktree y misma rama (`feature/mfa-0-3-0`).

Zona sensible (auth y datos personales). Crítica previa al sello: Copilot (ver «Crítica» al final).

## Reglas para el constructor

`$S` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (igual que en `mfa-canales`).

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md` («Reglas para el constructor»):
- **prohibido subir o exportar `CARGA_MAX_*`**;
- todo lo pesado por `~/bin/carga-segura mfa-aal2-olvido-correo -- …`;
- commits en español con `git -c core.fsmonitor=false commit --only`, sin atribución a IA;
- sin `stash`, sin leer `.env`, sin tocar planes ni tests de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea y los adaptados que nombra el plan.
- MiniMax no construye este slug (zona MFA): solo Claude.
- Todo comando Pest de verificación lleva `--fail-on-incomplete --fail-on-skipped` (dev-86, 3-dic). Este plan no declara saltos esperados. Un bloque verde con «(0 assertions)» no cuenta como verde.

**Adaptación autorizada:** los tests ya existentes que hacen **ingresar** por correo (código en
`two_factor_code` + `VerificarMfa` con `metodo = 'email'`) a una cuenta que **también** tiene TOTP o passkey
pueden quitarle el factor fuerte a esa cuenta o usar una recuperación por correo habilitada (Tarea 3). Ninguna
aserción de seguridad se debilita. Los tests que solo marcan la sesión con `MarcaDeVerificacion::marcar('email')`
no cambian.

## Diagnóstico

1. **Sin enrolamiento forzado.** `mfa-valores-cesar` (T1) hace que el Gate `hefesto-mfa.obligatorio` exija el
   segundo factor aunque `enabled` esté apagado. Pero una cuenta obligatoria sin TOTP ni passkey cumple con el
   código por correo, porque `Metodos\Email::registrado()` es verdadero para toda cuenta. Las cuentas existentes de
   dueño, administrador y facturación quedan para siempre en AAL1 de hecho.
2. **Olvido.** El paquete guarda datos personales del dueño en:
   - `passkeys` (nombre de la llave, credencial);
   - `mfa_recovery_codes` y `mfa_dispositivos_confiables`;
   - `mfa_canales_confirmados` (huella del destino, consentimiento);
   - columnas de la fila del dueño (`app_authentication_secret`, `telegram_chat_id`, `two_factor_code`,
     `two_factor_expires_at`, `mfa_respaldo_ofrecido_en`);
   - `activity_log`, que identifica al dueño por `causer_type`/`causer_id` y `subject_type`/`subject_id`
     (`Auditoria::registrar` usa `causedBy($usuario)->performedOn($usuario)`, muni
     `src/Support/Auditoria.php:57-58`).

   No existe forma de olvidar al dueño conservando la auditoría.
3. **Correo como factor de ingreso con factor fuerte.** `SelectorDeMetodos::disponibles` (muni
   `src/Support/SelectorDeMetodos.php:47-79`) ofrece el correo a toda cuenta permitida. Quien controle el buzón entra
   sin el TOTP ni la passkey: el factor fuerte no sube el nivel real de la cuenta. Hoy no hay recuperación por correo
   con espera: el rescate (`RescateDeCuenta`) es por consola.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres reglas sobre clases existentes: una comprobación más
  en `ExigirSegundoFactor`, una condición más en `SelectorDeMetodos::puedeUsarse` y un servicio de olvido con un
  solo algoritmo. No hay variantes intercambiables en tiempo de ejecución ni una jerarquía que simplificar.

## Tarea 1: enrolamiento forzado de TOTP o passkey para las cuentas obligatorias

**Archivos:** `src/Http/Middleware/ExigirSegundoFactor.php`, la vista de métodos (la que dejó `mfa-ui-metodos`),
README.

- En `ExigirSegundoFactor` (alias `hefesto-mfa`, el que protege las rutas del anfitrión), **después** de comprobar
  que la sesión ya está verificada: si `Gate::forUser($u)->allows('hefesto-mfa.obligatorio')` y
  `! RefuerzoDeSesion::cuentaConFactorFuerte($u)`:
  - petición web: redirige a `route('hefesto-mfa.metodos')` y deja en la sesión el aviso
    `hefesto-mfa.enrolamiento_obligatorio = true`;
  - petición que espera JSON: 403 con `{"motivo":"enrolamiento"}`.
- Las rutas del paquete (`/mfa/*`, con `hefesto-mfa.verificado`) **no** pasan por esta comprobación, así que la
  cuenta puede registrar su TOTP o passkey. Las rutas `exentas` siguen exentas.
- Una cuenta **no** obligatoria sin factor fuerte sigue como hoy: entra, y la oferta existente
  (`ofrecer_respaldo`) no cambia.
- La vista de métodos muestra, si está el aviso, un `x-hefesto::alert` (variante `warn`) con el texto de la
  constante nueva `ExigirSegundoFactor::AVISO_ENROLAMIENTO` = «Tu rol exige una aplicación autenticadora o una
  passkey. Registra una para continuar.» Sin colores ni fuentes propias.
- README: el enrolamiento forzado alcanza a las cuentas existentes en su próximo ingreso. No hace falta una
  migración de datos.

**Test de aceptación** `tests/Feature/EnrolamientoForzadoPorRolTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Gate;
use PragmaRX\Google2FA\Google2FA;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    Gate::define('hefesto-mfa.obligatorio', fn ($cuenta) => $cuenta->email === 'admin@ejemplo.test');
    // Cuenta EXISTENTE: creada antes de la regla, sin ningún factor fuerte.
    $this->admin = Usuario::factory()->create(['email' => 'admin@ejemplo.test', 'created_at' => now()->subYear()]);
    $this->otro = Usuario::factory()->create(['email' => 'otro@ejemplo.test']);
});

function efrConTotp(Usuario $cuenta): void
{
    $g2fa = new Google2FA;
    $secreto = app(Totp::class)->nuevoSecreto();
    app(Totp::class)->registrar($cuenta, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);
}

it('una cuenta obligatoria existente sin factor fuerte, ya verificada por correo, va a registrar uno', function (): void {
    $this->actingAs($this->admin);
    MarcaDeVerificacion::marcar('email');

    $respuesta = $this->get('/admin');

    expect($respuesta->isRedirect())->toBeTrue()
        ->and((string) $respuesta->headers->get('Location'))->toBe(route('hefesto-mfa.metodos'));

    $this->get(route('hefesto-mfa.metodos'))->assertOk()->assertSee(ExigirSegundoFactor::AVISO_ENROLAMIENTO);
});

it('por JSON responde 403 con motivo enrolamiento', function (): void {
    $this->actingAs($this->admin);
    MarcaDeVerificacion::marcar('email');

    $this->getJson('/admin')->assertForbidden()->assertJsonPath('motivo', 'enrolamiento');
});

it('con un TOTP registrado ya no la desvía', function (): void {
    efrConTotp($this->admin);
    $this->actingAs($this->admin->fresh());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertOk();
});

it('a una cuenta no obligatoria se le ofrece pero no se la obliga', function (): void {
    $this->actingAs($this->otro);
    MarcaDeVerificacion::marcar('email');

    $this->get('/admin')->assertOk();
});

it('con MFA apagado, la cuenta obligatoria sin factor fuerte igual va a registrar uno', function (): void {
    config()->set('hefesto-mfa.enabled', false);
    $this->actingAs($this->admin);
    MarcaDeVerificacion::marcar('email');

    $respuesta = $this->get('/admin');

    expect($respuesta->isRedirect())->toBeTrue()
        ->and((string) $respuesta->headers->get('Location'))->toBe(route('hefesto-mfa.metodos'));
});
```

`/admin` del arnés devuelve 200 a una cuenta verificada. Si devuelve otra cosa, vale lo dicho en la T2b del slug
`mfa-canales`: la ruta se ajusta en `tests/Fixtures`, nunca la aserción.

**Verificación:** `bash $S/verificar.sh mfa-aal2-olvido-correo 1 '~/bin/carga-segura mfa-aal2-olvido-correo -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/EnrolamientoForzadoPorRolTest.php'`.
Primero `--rojo`.

## Tarea 2: olvidar al dueño con un seudónimo estable

**Archivos:** `src/Support/OlvidoDeDueno.php` (nuevo), `src/Support/Auditoria.php` (evento nuevo), README.

- `public static function seudonimo(Authenticatable $u): string` =
  `hash_hmac('sha256', DuenoDeCredencial::clave($u), $llave)`, con
  `$llave = hash_hkdf('sha256', <APP_KEY decodificada>, 32, 'hefesto-mfa:seudonimo')` (APP_KEY con prefijo
  `base64:` decodificada; el arnés usa ese formato). Es estable mientras no
  cambie la APP_KEY, y distinto para staff y cliente con el mismo id.
- `public static function olvidar(Authenticatable&Model $u): string`, en **una transacción**:
  1. borra las filas del dueño (tipo **e** id) en `passkeys`, `mfa_recovery_codes`,
     `mfa_dispositivos_confiables` y `mfa_canales_confirmados`, cada tabla solo si `Schema::hasTable`;
  2. pone en `null` las columnas del paquete en la fila del dueño (`app_authentication_secret`,
     `telegram_chat_id`, `two_factor_code`, `two_factor_expires_at`, `mfa_respaldo_ofrecido_en`), cada una solo si
     `Schema::hasColumn` en la tabla del modelo, con `forceFill` + `saveQuietly` (no dispara avisos ni
     observadores del anfitrión);
  3. **solo si** `Auditoria::disponible()` y `Schema::hasTable('activity_log')`: en `activity_log`, las filas con
     `event` que empieza por `mfa.` y que apuntan al dueño como causante o como
     sujeto se **conservan**: `causer_type`/`causer_id` y `subject_type`/`subject_id` del dueño pasan a `null`, y
     `properties` gana `seudonimo` (actualización por lotes de 500 filas; el resto de `properties` no cambia: ya es una lista blanca sin datos
     personales). Las filas de otros dueños o de otros eventos no se tocan;
  4. corre **dentro** del cerrojo de la cuenta (`CerrojoDeCuenta`, llave `hefesto-mfa:cuenta:{clave}`), el mismo
     que serializa las bajas de métodos: si hay otra operación en curso, espera lo que espera hoy el cerrojo y, si
     no lo obtiene, lanza la excepción del cerrojo sin haber cambiado nada. **No** borra cerrojos. Después de
     soltarlo, olvida solo los contadores de topes del dueño (`hefesto-mfa:minuto:`, `:hora:`, `:dia:`,
     `:recuperacion:` y `:canal:{canal}:` con su `DuenoDeCredencial::clave`), con `Cache::forget`;
  5. registra `mfa.dueno_olvidado` con un método **nuevo** `Auditoria::registrarSinDueno(string $evento,
     array $propiedades)`: sin causante ni sujeto (`causedByAnonymous()`, sin `performedOn`), con la misma lista
     blanca de propiedades y **sin** las propiedades extra de `registrarDesdeConsola`. `causedByAnonymous()` existe
     en el activitylog instalado: muni ya lo usa (`src/Support/Auditoria.php:85`); el constructor lo confirma en
     `vendor/spatie/laravel-activitylog`. Si activitylog no está
     disponible (`Auditoria::disponible()` falso), no registra nada y no falla, igual que `registrar`;
  6. devuelve el seudónimo.

  Si la llamada no encontró nada que borrar, anular ni seudonimizar (un dueño ya olvidado), no registra un segundo
  `mfa.dueno_olvidado`. Borra también las filas del dueño en `mfa_recuperaciones_por_correo` (Tarea 3).
- No borra la fila del dueño: eso es del anfitrión. README: llamar a `OlvidoDeDueno::olvidar($u)` **antes** de
  borrar o anonimizar la cuenta, y nota de que rotar la APP_KEY cambia los seudónimos futuros (los ya escritos no
  cambian).
- La lista blanca de propiedades de la auditoría admite `seudonimo`.

**Test de aceptación** `tests/Feature/OlvidoDeDuenoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\Auditoria;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\OlvidoDeDueno;
use Hefesto\Mfa\Tests\Fixtures\ClienteDePrueba;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;

function oddPasskeyDe($dueno, string $credencial): void
{
    DB::table('passkeys')->insert([
        'authenticatable_type' => $dueno->getMorphClass(), 'authenticatable_id' => $dueno->getKey(),
        'name' => 'llave de prueba', 'credential_id' => $credencial, 'data' => '{}',
        'created_at' => now(), 'updated_at' => now(),
    ]);
}

/** Fila mínima; si la tabla real exige otra columna, solo este helper cambia. */
function oddCanalConfirmado($dueno): void
{
    DB::table('mfa_canales_confirmados')->insert([
        'authenticatable_type' => $dueno->getMorphClass(), 'authenticatable_id' => $dueno->getKey(),
        'canal' => 'telegram', 'huella_destino' => str_repeat('b', 64), 'base_licitud' => 'consentimiento',
        'version_consentimiento' => '2026-12-01', 'created_at' => now(), 'updated_at' => now(),
    ]);
}

function oddCuentaDe(string $tabla, $dueno): int
{
    return DB::table($tabla)->where('authenticatable_type', $dueno->getMorphClass())
        ->where('authenticatable_id', $dueno->getKey())->count();
}

beforeEach(function (): void {
    $this->cuenta = Usuario::factory()->create(['email' => 'persona@ejemplo.test']);
    $this->cliente = ClienteDePrueba::factory()->create(['id' => $this->cuenta->getKey()]);
    $this->otra = Usuario::factory()->create();
});

it('el seudónimo es estable, no revela id ni correo y distingue staff de cliente con el mismo id', function (): void {
    $s = OlvidoDeDueno::seudonimo($this->cuenta);

    expect($s)->toMatch('/^[0-9a-f]{64}$/')
        ->and(OlvidoDeDueno::seudonimo($this->cuenta->fresh()))->toBe($s)
        ->and(OlvidoDeDueno::seudonimo($this->cliente))->not->toBe($s)
        ->and($s)->toBe(hash_hmac('sha256', \Hefesto\Mfa\Support\DuenoDeCredencial::clave($this->cuenta), hash_hkdf('sha256', base64_decode(substr((string) config('app.key'), 7)), 32, 'hefesto-mfa:seudonimo')))
        ->and($s)->not->toBe(hash('sha256', (string) $this->cuenta->getKey()))
        ->and($s)->not->toBe(hash('sha256', 'persona@ejemplo.test'));
});

it('olvidar borra las credenciales del dueño, conserva la auditoría seudonimizada y no toca a nadie más', function (): void {
    oddPasskeyDe($this->cuenta, 'cred-a');
    oddPasskeyDe($this->cliente, 'cred-c');
    oddPasskeyDe($this->otra, 'cred-o');
    oddCanalConfirmado($this->cuenta);
    oddCanalConfirmado($this->otra);
    $this->actingAs($this->cuenta);
    confiarDispositivoDePrueba('Navegador de la persona');
    auth()->logout();
    app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    app(CodigosDeRecuperacion::class)->generar($this->otra);
    foreach ([$this->cuenta, $this->otra] as $dueno) {
        DB::table('mfa_recuperaciones_por_correo')->insert([
            'authenticatable_type' => $dueno->getMorphClass(), 'authenticatable_id' => $dueno->getKey(),
            'disponible_desde' => now()->addDay(), 'huella_correo' => str_repeat('c', 64), 'pendiente' => true,
            'created_at' => now(), 'updated_at' => now(),
        ]);
    }
    $this->cuenta->forceFill(['app_authentication_secret' => 'secreto-totp', 'two_factor_code' => str_repeat('a', 64)])->saveQuietly();
    Auditoria::registrar('mfa.verificado', $this->cuenta, ['metodo' => 'totp']);
    Auditoria::registrar('mfa.verificado', $this->otra, ['metodo' => 'totp']);
    $filasMfaAntes = DB::table('activity_log')->where('event', 'like', 'mfa.%')->count();

    $seudonimo = OlvidoDeDueno::olvidar($this->cuenta);

    $tipo = $this->cuenta->getMorphClass();
    $id = $this->cuenta->getKey();
    expect(DB::table('passkeys')->pluck('credential_id')->sort()->values()->all())->toBe(['cred-c', 'cred-o'])
        ->and(DB::table('mfa_recovery_codes')->where('authenticatable_type', $tipo)->where('authenticatable_id', $id)->count())->toBe(0)
        ->and(DB::table('mfa_recovery_codes')->where('authenticatable_id', $this->otra->getKey())->count())->toBeGreaterThan(0)
        ->and(oddCuentaDe('mfa_dispositivos_confiables', $this->cuenta))->toBe(0)
        ->and(oddCuentaDe('mfa_canales_confirmados', $this->cuenta))->toBe(0)
        ->and(oddCuentaDe('mfa_canales_confirmados', $this->otra))->toBe(1)
        ->and(oddCuentaDe('mfa_recuperaciones_por_correo', $this->cuenta))->toBe(0)
        ->and(oddCuentaDe('mfa_recuperaciones_por_correo', $this->otra))->toBe(1)
        ->and($this->cuenta->fresh()->getAttribute('app_authentication_secret'))->toBeNull()
        ->and($this->cuenta->fresh()->getAttribute('two_factor_code'))->toBeNull();

    // La auditoría se conserva (más el evento de olvido) y ya no apunta al dueño.
    expect(DB::table('activity_log')->where('event', 'like', 'mfa.%')->count())->toBe($filasMfaAntes + 1)
        ->and(DB::table('activity_log')->where('causer_type', $tipo)->where('causer_id', $id)->count())->toBe(0)
        ->and(DB::table('activity_log')->where('subject_type', $tipo)->where('subject_id', $id)->count())->toBe(0)
        ->and(DB::table('activity_log')->where('causer_id', $this->otra->getKey())->where('causer_type', $tipo)->count())->toBe(1);

    $propiedades = DB::table('activity_log')->where('event', 'mfa.verificado')->whereNull('causer_id')
        ->pluck('properties')->map(fn ($p) => json_decode((string) $p, true))->all();
    expect($propiedades)->toHaveCount(1)
        ->and($propiedades[0]['seudonimo'])->toBe($seudonimo)
        ->and($propiedades[0]['metodo'])->toBe('totp');

    expect(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('persona@ejemplo.test');

    $olvido = DB::table('activity_log')->where('event', 'mfa.dueno_olvidado')->first();
    expect($olvido)->not->toBeNull()
        ->and($olvido->causer_id)->toBeNull()
        ->and($olvido->subject_id)->toBeNull()
        ->and(json_decode((string) $olvido->properties, true))->toBe(['seudonimo' => $seudonimo]);
});

it('olvidar es idempotente: la segunda llamada no cambia nada ni duplica la auditoría', function (): void {
    oddPasskeyDe($this->cuenta, 'cred-a');
    $s1 = OlvidoDeDueno::olvidar($this->cuenta);
    $antes = DB::table('activity_log')->count();

    $s2 = OlvidoDeDueno::olvidar($this->cuenta->fresh());

    expect($s2)->toBe($s1)
        ->and(DB::table('activity_log')->count())->toBe($antes)
        ->and(DB::table('activity_log')->where('event', 'mfa.dueno_olvidado')->count())->toBe(1);
});

it('sin activitylog disponible igual olvida las credenciales y no falla', function (): void {
    oddPasskeyDe($this->cuenta, 'cred-a');
    Auditoria::forzarDisponibilidad(false);

    try {
        OlvidoDeDueno::olvidar($this->cuenta);
    } finally {
        Auditoria::forzarDisponibilidad(null);
    }

    expect(oddCuentaDe('passkeys', $this->cuenta))->toBe(0);
});
```

Si el arnés no tiene `activity_log` con `event`, vale la migración de activitylog que ya cargan los tests de
`mfa-canales` (`activity_log` con `event`); no se cambia la aserción.

**Verificación:** `bash $S/verificar.sh mfa-aal2-olvido-correo 2 '~/bin/carga-segura mfa-aal2-olvido-correo -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/OlvidoDeDuenoTest.php'`.
Primero `--rojo`.

## Tarea 3: con TOTP o passkey, el correo no es factor de ingreso; queda como recuperación con 24 h de espera

**Archivos:** `src/Support/SelectorDeMetodos.php`, `src/Support/RecuperacionPorCorreo.php` (nuevo), stub de
migración `database/migrations/crear_recuperaciones_mfa_por_correo.php.stub` (registrado en el proveedor como los
demás stubs) y su fixture `tests/Fixtures/migrations/0003_01_01_000000_crear_recuperaciones_mfa_por_correo.php`
(o el siguiente número libre de esa carpeta) (tabla nueva, con `authenticatable_type` +
`authenticatable_id`, sin FK, igual que B1) y su migración de fixture en `tests/Fixtures/migrations`,
`src/Livewire/VerificarMfa.php`, `src/Livewire/MetodosDeVerificacion.php`, `src/Support/OlvidoDeDueno.php`
(borra también esta tabla), dos notificaciones nuevas, la vista de verificación y README.

**Regla fija (no hay clave de config que la apague):**
- `SelectorDeMetodos::puedeUsarse`: el método `email` **no** se puede usar si
  `$this->tieneMetodoFuerte($u)`, salvo que `RecuperacionPorCorreo::habilitada($u)`. Como `disponibles`,
  `primero` y `elegir` pasan por ahí, el correo deja de ofrecerse, de **enviarse** (`reenviar` y el envío
  automático del `mount` usan el método elegido) y de **verificarse** (`verificar` usa `elegir`). El constructor
  comprueba que **ningún** camino de `VerificarMfa` envía o verifica el código del correo sin pasar por
  `elegir`/`disponibles`. Si hay uno, lo hace pasar.
- Afecta también al segundo factor del step-up (usa el mismo selector). README: una cuenta con TOTP y correo no
  puede hacer step-up con el correo; el step-up viene apagado por omisión.

**Tabla `mfa_recuperaciones_por_correo`:** `id`, `authenticatable_type` (string), `authenticatable_id`
(unsignedBigInteger), `disponible_desde` (timestamp), `usada_en`, `cancelada_en` (timestamps nullable),
`huella_correo` (string 64), `pendiente` (boolean nullable: `true` mientras no se usa ni se cancela, `null` después), `timestamps`. Índice
**único** `(authenticatable_type, authenticatable_id, pendiente)`: como los `NULL` no chocan en un único, hay como
mucho **una** pendiente por dueño, en MariaDB, Postgres y SQLite. Índice `(authenticatable_type,
authenticatable_id, disponible_desde)`.

**Recuperación por correo** (`RecuperacionPorCorreo`):
- `solicitar(Authenticatable&Model $u): void`: solo para una cuenta con factor fuerte. Crea una fila con
  `disponible_desde = now() + horas` (`hefesto-mfa.recuperacion_por_correo.horas_de_espera`, por omisión **24**;
  un valor menor que 24 se trata como 24). Si ya hay una pendiente, **no** crea otra ni reinicia el reloj: el
  `insert` choca con el único, se atrapa **solo** `Illuminate\Database\UniqueConstraintViolationException` y se
  trata como «ya pedida» (sin aviso nuevo); cualquier otra excepción se propaga. La respuesta de la pantalla es la
  misma haya o no una pendiente, y también para una cuenta sin factor fuerte (no filtra si la cuenta puede
  recuperar). Manda
  `RecuperacionPorCorreoSolicitada` (`ShouldQueue` + `ShouldBeEncrypted`), que avisa que alguien pidió entrar sin
  el factor fuerte y que basta entrar con la passkey o el TOTP para cancelarlo. Registra
  `mfa.recuperacion_correo_solicitada`.
- `consumir(Authenticatable $u, int $id): bool`: el `UPDATE` condicional de abajo; verdadero solo si afectó una
  fila del dueño (tipo **e** id en el `WHERE`).
- `habilitada(Authenticatable $u): bool`: hay una fila del dueño sin usar ni cancelar con
  `disponible_desde <= now()`.
- Al verificar con éxito por correo con una recuperación habilitada, el consumo es **atómico**:
  con el query builder, `->where('id', $id)->where('authenticatable_type', $tipo)->where('authenticatable_id', $id)
  ->where('pendiente', true)->where('disponible_desde', '<=', now())->update(['usada_en' => now(), 'pendiente' =>
  null])` (el booleano viaja como parámetro: vale en MariaDB, Postgres y SQLite; nada de `pendiente = 1` en SQL
  crudo);
  solo si afecta **una** fila se da la sesión por verificada (si afecta cero, otro intento ya la usó: la
  verificación falla como un código malo). Un solo uso, se marca la sesión con `hefesto-mfa.recuperado_por_correo = true`, se manda
  `RecuperacionPorCorreoUsada` (cola cifrada) y se registra `mfa.recuperacion_correo_usada`.
- Toda verificación con éxito por **otro** método (passkey, TOTP, códigos) cancela las pendientes del dueño
  (`cancelada_en = now()`, `pendiente = NULL`) y registra `mfa.recuperacion_correo_cancelada`.
- **Topes, dentro de `solicitar`** (el punto compartido, no la pantalla), sobre `RateLimiter`: por cuenta
  `hefesto-mfa:recuperacion-correo:{DuenoDeCredencial::clave}` 3 por hora, y por origen
  `hefesto-mfa:recuperacion-correo-ip:{hash_hmac de request()->ip() con la llave HKDF 'hefesto-mfa:ip'}` 10 por
  hora. Agotado cualquiera, `solicitar` lanza `Hefesto\Mfa\Support\TopeDeEnviosAgotado` (ya existe) sin crear ni
  avisar nada.
- **Destino verificado obligatorio:** solo se puede pedir si el modelo implementa
  `Illuminate\Contracts\Auth\MustVerifyEmail`, `hasVerifiedEmail()` es verdadero **y** el destinatario efectivo
  (`routeNotificationFor('mail')`) es exactamente `getEmailForVerification()` (comparación sin mayúsculas ni
  espacios). Si el anfitrión no puede
  acreditarlo, la recuperación por correo no existe para esa cuenta: `solicitar` no crea nada y la pantalla da la
  misma respuesta genérica (le quedan los códigos de recuperación y el rescate). README: el anfitrión que quiera
  esta recuperación implementa `MustVerifyEmail`.
- **Destino:** el aviso va a `routeNotificationFor('mail')` del dueño, y `huella_correo` (string 64) es el HMAC de
  **ese mismo valor** (el destinatario efectivo, no la columna `email`) en ese momento con la llave HKDF `'hefesto-mfa:correo'`. Al consumir, si la huella del destinatario **actual** no
  coincide (cambió después de pedirla), la recuperación
  se cancela y la verificación falla.
- En `VerificarMfa`, la acción pública nueva `solicitarRecuperacionPorCorreo()` llama a `solicitar` (si se agota
  un tope, muestra el texto del tope de recuperación), y muestra «Te enviamos un aviso. Podrás entrar con tu correo en
  24 horas si no entras antes con tu passkey o tu aplicación.» (constante
  `RecuperacionPorCorreo::AVISO_SOLICITUD`). Botón en la vista de verificación con `x-hefesto::button`.
- **Marca de sesión recuperada:** `hefesto-mfa.recuperado_por_correo` guarda
  `['clave' => DuenoDeCredencial::clave($u), 'recuperacion' => <id de la fila>, 'hasta' => now()+15 min]`.
  `sesionRecuperada()` es verdadero solo si la clave es la de `Auth::user()`, `hasta` no pasó y la fila tiene
  `usada_en`. Se borra al cerrar la sesión (la sesión entera se invalida) y en cuanto se registra un factor
  fuerte nuevo.
- Sesión recuperada por correo: la regla de cambio de métodos de `mfa-valores-cesar` pasa a
  `RefuerzoDeSesion::cumple() || ! RefuerzoDeSesion::cuentaConFactorFuerte($u) || RecuperacionPorCorreo::sesionRecuperada()`,
  para poder quitar el factor perdido y registrar otro. **No** vale para `/mfa/ajustes`.
- **Avisos por los demás canales:** además del correo, `solicitar` y el consumo avisan por **Telegram** si la
  cuenta tiene ese canal confirmado (fila en `mfa_canales_confirmados` con `canal = 'telegram'` y
  `telegram_chat_id`): método nuevo `Canales\Telegram::avisar(Authenticatable $u, string $texto): bool`, que usa
  el mismo cliente HTTP del canal (host fijo `api.telegram.org`, nunca uno que venga del cliente), el chat
  descifrado con `TelegramChatIdCipher` y `#[\SensitiveParameter]`. Un fallo de Telegram no impide la solicitud
  (se audita `mfa.aviso_fallido` con `canal` y `motivo`, donde `motivo` es **solo** uno de `http_<código>`,
  `sin_respuesta` o `sin_chat`: nunca el mensaje de la excepción, la URL ni el cuerpo, porque la URL de la API
  lleva el token del bot). WhatsApp **no** avisa: Meta exige una plantilla
  aprobada para mensajes fuera de la ventana de 24 h; queda en README y en `siguientes.md`. Al siguiente ingreso
  con el factor fuerte, la vista de verificación muestra que había una solicitud y que se canceló.
- Las notificaciones (`ShouldQueue` + `ShouldBeEncrypted`) solo dicen qué pasó y cuándo: sin códigos, sin IP,
  sin enlaces con token.

**Test de aceptación** `tests/Feature/CorreoSoloComoRecuperacionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Notifications\RecuperacionPorCorreoSolicitada;
use Hefesto\Mfa\Notifications\RecuperacionPorCorreoUsada;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\RecuperacionPorCorreo;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Hefesto\Mfa\Tests\Fixtures\UsuarioConCorreoVerificado;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    Notification::fake();
});

/** Cuenta con correo verificado (fixture con MustVerifyEmail): la única que puede pedir recuperación por correo. */
function csrCuenta(array $atributos = []): UsuarioConCorreoVerificado
{
    $base = Usuario::factory()->create($atributos + ['email_verified_at' => now()]);

    return UsuarioConCorreoVerificado::query()->findOrFail($base->getKey());
}

function csrConTotp(Usuario $cuenta): void
{
    $g2fa = new Google2FA;
    $secreto = app(Totp::class)->nuevoSecreto();
    app(Totp::class)->registrar($cuenta, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);
}

function csrPlantarCodigo(Usuario $cuenta): void
{
    $cuenta->forceFill([
        'two_factor_code' => huellaDe($cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->saveQuietly();
}

it('(a) con TOTP, el desafío de ingreso no ofrece el correo', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    $this->actingAs($cuenta->fresh());

    $ids = array_map(fn ($m) => $m->id(), app(\Hefesto\Mfa\Support\SelectorDeMetodos::class)->disponibles($cuenta->fresh()));

    expect($ids)->toContain('totp')->not->toContain('email');
    expect(livewire(VerificarMfa::class)->get('metodo'))->toBe('totp');
});

it('(c) la solicitud de recuperación avisa también por Telegram, sin códigos', function (): void {
    \Illuminate\Support\Facades\Http::fake(['https://api.telegram.org/*' => \Illuminate\Support\Facades\Http::response(['ok' => true])]);
    config()->set('hefesto-mfa.canales.telegram.enabled', true);
    config()->set('hefesto-mfa.canales.telegram.bot_username', 'bot_de_prueba');
    config()->set('hefesto-mfa.canales.telegram.bot_token', '123456:'.str_repeat('t', 35));
    config()->set('hefesto-mfa.canales.telegram.webhook_secret', secretoDelWebhookDePrueba());
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    $cuenta->forceFill(['telegram_chat_id' => app(\Hefesto\Mfa\Support\TelegramChatIdCipher::class)->cifrar('555001')])->saveQuietly();
    \Illuminate\Support\Facades\DB::table('mfa_canales_confirmados')->insert([
        'authenticatable_type' => $cuenta->getMorphClass(), 'authenticatable_id' => $cuenta->getKey(), 'canal' => 'telegram',
        'huella_destino' => \Hefesto\Mfa\Support\HuellaDeDestino::calcular('telegram', '555001'),
        'base_licitud' => 'consentimiento', 'version_consentimiento' => 'prueba',
        'consentido_en' => now(), 'created_at' => now(), 'updated_at' => now(),
    ]);

    RecuperacionPorCorreo::solicitar($cuenta->fresh());

    \Illuminate\Support\Facades\Http::assertSent(fn ($peticion) => str_contains($peticion->url(), 'api.telegram.org')
        && str_contains($peticion->url(), '/sendMessage')
        && (string) ($peticion['chat_id'] ?? '') === '555001'
        && preg_match('/\b\d{6}\b/', (string) ($peticion['text'] ?? '')) === 0);
    Notification::assertSentTo($cuenta, RecuperacionPorCorreoSolicitada::class);
});

function csrConTelegram(UsuarioConCorreoVerificado $cuenta): void
{
    config()->set('hefesto-mfa.canales.telegram.enabled', true);
    config()->set('hefesto-mfa.canales.telegram.bot_username', 'bot_de_prueba');
    config()->set('hefesto-mfa.canales.telegram.bot_token', '123456:'.str_repeat('t', 35));
    config()->set('hefesto-mfa.canales.telegram.webhook_secret', secretoDelWebhookDePrueba());
    $cuenta->forceFill(['telegram_chat_id' => app(\Hefesto\Mfa\Support\TelegramChatIdCipher::class)->cifrar('555001')])->saveQuietly();
    \Illuminate\Support\Facades\DB::table('mfa_canales_confirmados')->insert([
        'authenticatable_type' => $cuenta->getMorphClass(), 'authenticatable_id' => $cuenta->getKey(), 'canal' => 'telegram',
        'huella_destino' => \Hefesto\Mfa\Support\HuellaDeDestino::calcular('telegram', '555001'),
        'base_licitud' => 'consentimiento', 'version_consentimiento' => 'prueba',
        'consentido_en' => now(), 'created_at' => now(), 'updated_at' => now(),
    ]);
}

it('(c) consumir la recuperación avisa otra vez por Telegram, sin códigos', function (): void {
    \Illuminate\Support\Facades\Http::fake(['https://api.telegram.org/*' => \Illuminate\Support\Facades\Http::response(['ok' => true])]);
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    csrConTelegram($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();
    $this->actingAs($cuenta->fresh());
    csrPlantarCodigo($cuenta->fresh());

    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');

    $avisos = collect(\Illuminate\Support\Facades\Http::recorded())
        ->filter(fn ($par) => str_contains($par[0]->url(), '/sendMessage'));
    expect($avisos)->toHaveCount(2)
        ->and($avisos->every(fn ($par) => preg_match('/\b\d{6}\b|\d{1,3}(\.\d{1,3}){3}/', (string) ($par[0]['text'] ?? '')) === 0))->toBeTrue();
});

it('un fallo de Telegram no deja el token en la auditoría ni impide la solicitud', function (): void {
    \Illuminate\Support\Facades\Http::fake(['https://api.telegram.org/*' => \Illuminate\Support\Facades\Http::response(['ok' => false], 500)]);
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    csrConTelegram($cuenta);

    RecuperacionPorCorreo::solicitar($cuenta->fresh());

    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(1);
    $auditoria = (string) json_encode(\Illuminate\Support\Facades\DB::table('activity_log')->get()->all());
    expect($auditoria)->toContain('mfa.aviso_fallido')
        ->and($auditoria)->not->toContain(str_repeat('t', 35))
        ->and($auditoria)->not->toContain('api.telegram.org');
});

it('(b) con un factor fuerte no puede pedir un código por correo y no se envía ningún correo', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    $this->actingAs($cuenta->fresh());
    Notification::fake();

    $componente = livewire(VerificarMfa::class);
    $componente->set('metodo', 'email');
    $componente->call('reenviar');

    Notification::assertNothingSent();
    expect($componente->get('metodo'))->not->toBe('email');
});

it('(b) con un factor fuerte no puede ingresar con un código por correo aunque sea válido', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    csrPlantarCodigo($cuenta->fresh());
    $this->actingAs($cuenta->fresh());

    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('(d) contraprueba: una cuenta que solo tiene correo sí recibe e ingresa con el código', function (): void {
    $cuenta = Usuario::factory()->create();
    $this->actingAs($cuenta);

    livewire(VerificarMfa::class)->call('reenviar');
    Notification::assertSentTo($cuenta, fn ($aviso) => str_contains($aviso::class, 'Codigo'));

    csrPlantarCodigo($cuenta->fresh());
    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('la recuperación por correo avisa, espera 24 h, sirve una sola vez y avisa al usarse', function (): void {
    config()->set('hefesto-mfa.recuperacion_por_correo.horas_de_espera', 1); // menos de 24 se trata como 24
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    $this->actingAs($cuenta->fresh());

    livewire(VerificarMfa::class)->call('solicitarRecuperacionPorCorreo')
        ->assertSee(RecuperacionPorCorreo::AVISO_SOLICITUD);
    Notification::assertSentTo($cuenta, RecuperacionPorCorreoSolicitada::class, function ($aviso) use ($cuenta): bool {
        $correo = $aviso->toMail($cuenta);
        $todo = (string) json_encode([$correo->subject, $correo->introLines, $correo->outroLines, $correo->actionUrl]);

        return $aviso instanceof \Illuminate\Contracts\Queue\ShouldQueue
            && $aviso instanceof \Illuminate\Contracts\Queue\ShouldBeEncrypted
            && ! preg_match('/\b\d{6}\b|token|signature=|\d{1,3}(\.\d{1,3}){3}|[0-9a-f]{1,4}(:[0-9a-f]{0,4}){3,7}|\/[A-Za-z0-9_-]{32,}/i', $todo);
    });

    $this->travel(23)->hours();
    expect(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeFalse();

    $this->travel(2)->hours();
    expect(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeTrue();

    csrPlantarCodigo($cuenta->fresh());
    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeFalse()
        ->and(RecuperacionPorCorreo::sesionRecuperada())->toBeTrue();
    Notification::assertSentTo($cuenta, RecuperacionPorCorreoUsada::class, function ($aviso) use ($cuenta): bool {
        $correo = $aviso->toMail($cuenta);
        $todo = (string) json_encode([$correo->subject, $correo->introLines, $correo->outroLines, $correo->actionUrl]);

        return $aviso instanceof \Illuminate\Contracts\Queue\ShouldQueue
            && $aviso instanceof \Illuminate\Contracts\Queue\ShouldBeEncrypted
            && ! preg_match('/\b\d{6}\b|token|signature=|\d{1,3}(\.\d{1,3}){3}|[0-9a-f]{1,4}(:[0-9a-f]{0,4}){3,7}|\/[A-Za-z0-9_-]{32,}/i', $todo);
    });
});

it('el consumo es de un solo ganador aunque dos verificaciones lleguen a la vez', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();

    $id = \Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('id');
    // Simula al perdedor: otro intento ya consumió la fila entre la lectura y la escritura.
    expect(RecuperacionPorCorreo::consumir($cuenta->fresh(), (int) $id))->toBeTrue()
        ->and(RecuperacionPorCorreo::consumir($cuenta->fresh(), (int) $id))->toBeFalse();
});

it('la marca de sesión recuperada vence a los 15 minutos y no vale para otra cuenta', function (): void {
    $cuenta = csrCuenta();
    $otra = csrCuenta();
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();
    $this->actingAs($cuenta->fresh());
    csrPlantarCodigo($cuenta->fresh());
    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');
    expect(RecuperacionPorCorreo::sesionRecuperada())->toBeTrue();

    $this->actingAs($otra);
    expect(RecuperacionPorCorreo::sesionRecuperada())->toBeFalse();

    $this->actingAs($cuenta->fresh());
    $this->travel(16)->minutes();
    expect(RecuperacionPorCorreo::sesionRecuperada())->toBeFalse();
});

it('una cuenta sin factor fuerte que pide recuperación ve la misma respuesta y no se crea nada', function (): void {
    $cuenta = csrCuenta();
    $this->actingAs($cuenta);

    livewire(VerificarMfa::class)->call('solicitarRecuperacionPorCorreo')
        ->assertSee(RecuperacionPorCorreo::AVISO_SOLICITUD);

    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(0);
    Notification::assertNotSentTo($cuenta, RecuperacionPorCorreoSolicitada::class);
});

it('una solicitud que choca con una pendiente ya escrita (carrera) deja una sola y no mueve el plazo', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $plazo = \Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('disponible_desde');
    Notification::fake();

    $this->travel(3)->hours();
    RecuperacionPorCorreo::solicitar($cuenta->fresh());

    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(1)
        ->and(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('disponible_desde'))->toBe($plazo);
    Notification::assertNothingSent();
});

it('un dueño no puede consumir la recuperación de otro', function (): void {
    $cuenta = csrCuenta();
    $otra = csrCuenta();
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();
    $id = (int) \Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('id');

    expect(RecuperacionPorCorreo::consumir($otra, $id))->toBeFalse()
        ->and(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeTrue();
});

it('el tope por cuenta corta a la cuarta solicitud en la hora', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    foreach (range(1, 3) as $_) {
        RecuperacionPorCorreo::solicitar($cuenta->fresh());
    }

    expect(fn () => RecuperacionPorCorreo::solicitar($cuenta->fresh()))
        ->toThrow(\Hefesto\Mfa\Support\TopeDeEnviosAgotado::class);
});

it('el tope por origen corta a la undécima solicitud de la misma IP, sin fila ni aviso', function (): void {
    foreach (range(1, 10) as $_) {
        $c = csrCuenta();
        csrConTotp($c);
        RecuperacionPorCorreo::solicitar($c->fresh());
    }
    $undecima = csrCuenta();
    csrConTotp($undecima);
    Notification::fake();

    expect(fn () => RecuperacionPorCorreo::solicitar($undecima->fresh()))
        ->toThrow(\Hefesto\Mfa\Support\TopeDeEnviosAgotado::class);
    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')
        ->where('authenticatable_id', $undecima->getKey())->count())->toBe(0);
    Notification::assertNothingSent();
});

it('si el correo cambió después de pedirla, la recuperación no sirve', function (): void {
    $cuenta = csrCuenta(['email' => 'antes@ejemplo.test']);
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();
    $cuenta->forceFill(['email' => 'despues@ejemplo.test'])->saveQuietly();
    $id = (int) \Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('id');

    expect(RecuperacionPorCorreo::consumir($cuenta->fresh(), $id))->toBeFalse()
        ->and(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeFalse();
});

it('sin correo verificado no se puede pedir: misma respuesta, sin fila ni aviso', function (): void {
    $sinVerificar = UsuarioConCorreoVerificado::query()->findOrFail(Usuario::factory()->create(['email_verified_at' => null])->getKey());
    csrConTotp($sinVerificar);
    $comun = Usuario::factory()->create(); // modelo sin MustVerifyEmail
    csrConTotp($comun);

    RecuperacionPorCorreo::solicitar($sinVerificar->fresh());
    RecuperacionPorCorreo::solicitar($comun->fresh());

    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(0);
    Notification::assertNothingSent();
});

it('si el destinatario efectivo no es el correo verificado, no se puede pedir', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    UsuarioConCorreoVerificado::$destinoDeAvisos = 'avisos@ejemplo.test';

    try {
        RecuperacionPorCorreo::solicitar($cuenta->fresh());
    } finally {
        UsuarioConCorreoVerificado::$destinoDeAvisos = null;
    }

    expect(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(0);
    Notification::assertNothingSent();
});

it('la huella sigue al destinatario efectivo: si cambia después de pedirla, no sirve', function (): void {
    $cuenta = csrCuenta(['email' => 'persona@ejemplo.test']);
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(25)->hours();
    $id = (int) \Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->value('id');

    UsuarioConCorreoVerificado::$destinoDeAvisos = 'persona@ejemplo.test'; // igual al verificado: sigue sirviendo
    expect(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeTrue();

    UsuarioConCorreoVerificado::$destinoDeAvisos = 'tercero@ejemplo.test';
    try {
        expect(RecuperacionPorCorreo::consumir($cuenta->fresh(), $id))->toBeFalse();
    } finally {
        UsuarioConCorreoVerificado::$destinoDeAvisos = null;
    }
});

it('pedirla dos veces no reinicia el reloj ni crea otra solicitud', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);

    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(20)->hours();
    RecuperacionPorCorreo::solicitar($cuenta->fresh());
    $this->travel(5)->hours();

    expect(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeTrue()
        ->and(\Illuminate\Support\Facades\DB::table('mfa_recuperaciones_por_correo')->count())->toBe(1);
});

it('entrar con el factor fuerte cancela la recuperación pendiente', function (): void {
    $cuenta = csrCuenta();
    csrConTotp($cuenta);
    RecuperacionPorCorreo::solicitar($cuenta->fresh());

    $this->actingAs($cuenta->fresh());
    $g2fa = new Google2FA;
    $secreto = (string) $cuenta->fresh()->getAttribute('app_authentication_secret');
    $secretoEnClaro = method_exists($cuenta, 'getAppAuthenticationSecret') ? (string) $cuenta->fresh()->getAppAuthenticationSecret() : $secreto;
    livewire(VerificarMfa::class)->set('metodo', 'totp')->set('code', $g2fa->getCurrentOtp($secretoEnClaro))->call('verificar');

    $this->travel(25)->hours();
    expect(RecuperacionPorCorreo::habilitada($cuenta->fresh()))->toBeFalse();
});
```

**Fixture nuevo** `tests/Fixtures/UsuarioConCorreoVerificado.php`: extiende `Usuario`, implementa
`Illuminate\Contracts\Auth\MustVerifyEmail` con el trait `Illuminate\Auth\MustVerifyEmail`, `$table = 'users'`,
`getMorphClass()` igual al de `Usuario` (es la misma cuenta) y
`public static ?string $destinoDeAvisos = null;` con
`routeNotificationForMail(): string` = `static::$destinoDeAvisos ?? $this->email`. Si la tabla `users` del arnés
no tiene `email_verified_at`, la migración de fixture la agrega.

En el último test, si el fixture guarda el secreto TOTP cifrado y expone otro accesor, el **helper** que obtiene el
secreto en claro es lo único que puede cambiar (usar el accesor real de `HasAppAuthentication`), no la aserción.
Si el código del TOTP ya se usó en `registrar` (anti-reuso de Filament), se avanza `travel(31)->seconds()` antes de
verificar.

**Verificación:** `bash $S/verificar.sh mfa-aal2-olvido-correo 3 '~/bin/carga-segura mfa-aal2-olvido-correo -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/CorreoSoloComoRecuperacionTest.php'`.
Primero `--rojo`, luego verde y la suite completa (con la adaptación autorizada).

## Tarea 4: documentación y verificación final del anexo

- README: enrolamiento forzado por rol, `OlvidoDeDueno`, correo solo como recuperación con su espera y avisos.
- CHANGELOG (0.3.0): las tres entradas, con la nota de que el correo deja de ser factor de ingreso con TOTP o
  passkey (cambio de comportamiento) y la tabla nueva.
- Spec: fila nueva en la tabla de compatibilidad con muni (`RecuperacionPorCorreo`, `OlvidoDeDueno`,
  `mfa_recuperaciones_por_correo`).

- La Tarea 4 se verifica con `bash $S/verificar.sh mfa-aal2-olvido-correo 4 '~/bin/carga-segura mfa-aal2-olvido-correo -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionTest.php'`.

**Verificación final.** PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota
decidida por Brain/dev-1f y validada por dev-74. Los corre el job `pruebas` del PR #14
(`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). El `final` lo registra el arquitecto.
- Remoto, con el comando nuevo de dev-86, que falla cerrado sin checks:
  `bash $S/verificar.sh mfa-aal2-olvido-correo final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
- Local, liviano: Pint `--test`, `composer audit`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
  (salida distinta de 1), por `~/bin/carga-segura`.

## Fuera de alcance

- Avisar por WhatsApp (necesita una plantilla aprobada por Meta).

- Borrar o anonimizar la fila del dueño en la tabla del anfitrión.
- Un enlace de cancelación por correo con token (se cancela entrando con el factor fuerte).
- El step-up de exportar datos personales, de tokens y de pago, y los plazos AAL y de «sudo»
  (`mfa-aal-reautenticacion`).
- Portar esto a muni (va en la propagación de la 0.3.0).

## Crítica

- Ronda 1, Copilot (`copilot-worker`, cuenta buguenocesar92, 1-dic): **CRITICA: OBJECIONES**, 7 puntos
  (concurrencia y consumo atómico, marca de sesión acotada, auditoría sin dueño con API nueva, cerrojos sin
  borrar, tests con falsos positivos y caso `enabled=false`, columnas e índices y limitador, escáneres por
  carga-segura). Todas incorporadas en la v2.
- Ronda 2, Copilot: **CRITICA: OBJECIONES**, 5 puntos (excepción de único acotada y dueño en el `WHERE` del
  consumo, tope por cuenta y origen dentro del servicio, destino de correo verificado y cambio de correo,
  seudonimizar la auditoría solo si existe, más aserciones de olvido e idempotencia y del aviso de solicitud,
  rutas del stub y del fixture y `$S`). Todas incorporadas en la v3.
- Ronda 3, Copilot: **CRITICA: OBJECIONES**, 5 puntos. Incorporados: prueba del tope por origen (2), filas de
  recuperación en la prueba de olvido (4), expresión de los avisos con IPv6 y rutas con token (5), y la huella
  ligada al destinatario efectivo (parte de 3). **Rechazados con motivo:**
  - (1) carrera con dos conexiones sincronizadas: el arnés usa SQLite en memoria con una conexión, donde no se
    puede sincronizar dos transacciones de verdad. La garantía es del índice único (una pendiente) y del `UPDATE`
    condicional (un ganador), que son atómicos en la base; las pruebas cubren el camino del perdedor (único que
    choca, `consumir` que afecta cero filas). Una prueba de carrera real va en la integración con MariaDB, fuera
    del alcance del paquete.
  - (3, resto) exigir destino verificado a modelos sin `MustVerifyEmail`: el paquete no tiene cómo saber si ese
    correo está verificado. Es el mismo destino en el que el paquete ya confía para el código por correo de las
    cuentas sin factor fuerte; el factor fuerte no cambia esa confianza, y la espera de 24 h con avisos es la
    mitigación aprobada por César. README: se recomienda `MustVerifyEmail` en el modelo.
- Ronda 4, Copilot: acepta el rechazo de la carrera real; **no** acepta el del destino sin verificar. Se
  incorpora: la recuperación por correo exige `MustVerifyEmail` + `hasVerifiedEmail()` (sin eso no existe, con
  respuesta genérica), y una prueba con destinatario efectivo distinto de la columna `email`.
- Ronda 5, Copilot: pide que el destinatario efectivo sea el verificado. Se incorpora: `solicitar` exige que
  `routeNotificationFor('mail')` sea `getEmailForVerification()`, con prueba de destino distinto (sin fila ni
  aviso). **Rechazado con motivo:** detectar un correo cambiado con `email_verified_at` todavía puesto. El
  paquete no conoce el correo anterior; mantener `email_verified_at` coherente es el contrato `MustVerifyEmail`
  del anfitrión. Lo que sí cubre el paquete es el cambio **después** de pedirla (la huella deja de coincidir y la
  recuperación no sirve), que está probado. README: al cambiar el correo, el anfitrión debe anular
  `email_verified_at`.
- Ronda 6, Copilot: resuelta la ronda 5 y aceptado el rechazo. Nueva: `pendiente = 1` no vale en Postgres. Se
  incorpora: el consumo usa el query builder con `where('pendiente', true)`. La prueba en Postgres queda fuera del
  arnés (SQLite); el parámetro enlazado es portable.
- Ronda 7 (última, por decisión del coordinador): un primer intento de Copilot venció a los 900 s sin salida; el
  reintento dio **OBJECIONES**: (1) el `motivo` de `mfa.aviso_fallido` podía filtrar el token del bot, ahora solo
  valores permitidos, con prueba; (2) faltaba probar el aviso por Telegram al consumir, agregado. Incorporadas y
  sellado sin otra ronda. Crítica cerrada.
- Pedido del carril del núcleo (1-dic): tests (a) desafío sin correo con TOTP, (b) acción de correo rechazada sin
  envío, (c) espera de 24 h y avisos por los demás canales (Telegram; WhatsApp fuera por plantilla), (d) cuenta sin
  factor fuerte con correo. Incorporados en la Tarea 3.

PLAN_LISTO
