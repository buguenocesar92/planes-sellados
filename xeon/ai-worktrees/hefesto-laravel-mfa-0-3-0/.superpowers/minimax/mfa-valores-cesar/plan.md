# Plan `mfa-valores-cesar`: MFA obligatorio por rol, refuerzo al cambiar métodos y auditoría con IP truncada

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md` (corrección 4.18 y decisión 5
revisada). Origen: decisiones **definitivas** de César del 1-dic:
- MFA obligatorio en dueño, admin y facturación;
- step-up al exportar PII, al cambiar MFA o passkeys, al gestionar tokens y al cambiar datos de pago;
- auditoría con la IP truncada o con hash.

De eso, la 0.3.0 cubre lo que está en su alcance: lo obligatorio por rol, el refuerzo al **cambiar MFA o
passkeys** y la IP truncada. El step-up de exportar PII, de tokens y de pago, y los plazos AAL y de «sudo», van
en el carril `mfa-aal-reautenticacion`, no aquí.

Es un anexo sellado aparte. Orden: `mfa-canales` → `mfa-recuperacion-64bits` → `mfa-totp-passkeys` →
`mfa-dueno-polimorfico` → **`mfa-valores-cesar`** → `mfa-canales-debiles` → `mfa-ui-metodos`. Mismo worktree y
misma rama.

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md` («Reglas para el constructor»):
- **prohibido subir o exportar `CARGA_MAX_*`**;
- todo lo pesado por `~/bin/carga-segura mfa-valores-cesar -- …`;
- commits en español con `git -c core.fsmonitor=false commit --only`, sin atribución a IA;
- sin `stash`, sin leer `.env`, sin tocar planes ni tests de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea y los adaptados que nombra el plan.
- MiniMax no construye este slug (zona MFA): solo Claude.
- Todo comando Pest de verificación lleva `--fail-on-incomplete --fail-on-skipped` (dev-86, 3-dic). Este plan no declara saltos esperados. Un bloque verde con «(0 assertions)» no cuenta como verde.

**Adaptación autorizada:** los tests portados que afirman la **ausencia total** de IP en la auditoría pasan a
afirmar que no hay IP completa ni `ip_hash`, y que, si hay IP, es `ip_truncada`. Los tests portados de
`MetodosDeVerificacion` que quitan o regeneran métodos con una sesión marcada solo por correo, en una cuenta que
ya tiene un factor fuerte, marcan la sesión con el factor fuerte (`MarcaDeVerificacion::marcar('totp')`) o
cumplen el refuerzo antes de la acción.

v2 (1-dic): incorpora la crítica de Opus (agy sin sesión), objeciones 15-17.

## Diagnóstico

1. **Sin obligación por rol.** El paquete exige el segundo factor a toda cuenta que pase por
   `ExigirSegundoFactor`, pero:
   - `enabled=false` (config o ajustes en caliente, `AjustesMfa`) lo apaga para todos, incluidos dueño, admin y
     facturación;
   - `eximir_tokens_personales` con `abilities_exentas` exime tokens de esas cuentas.

   El paquete no conoce los roles del anfitrión, así que la obligación tiene que llegarle por un contrato o un
   Gate.
2. **Cambiar métodos sin refuerzo.** En muni, `/mfa/metodos` exige solo la marca de verificación
   (`routes/web.php:67-81`, alias `mfa.verificado`). Una sesión verificada por correo puede quitar el TOTP,
   regenerar los códigos o registrar una passkey nueva, aunque la cuenta tenga un factor fuerte. El refuerzo
   (`Support/RefuerzoDeSesion.php`: `cumple()` exige un factor fuerte, o dos factores con step-up) solo se usa
   para `/mfa/ajustes` (`Http/Middleware/ReforzarSesionParaAjustes.php`).
3. **Auditoría.** La 0.2.0 de Hefesto no guardaba IP (`src/Support/Auditoria.php:16-20` en 5f23d43); muni guarda
   `ip_hash` = HMAC de la IP con APP_KEY (`src/Support/Auditoria.php:60-64`), que para IPv4 se revierte por
   fuerza bruta (2^32). César decidió IP truncada o con hash: se elige **truncada** (IPv4 /24, IPv6 /48), que
   sirve para ver de qué red vienen los intentos sin identificar el equipo y no es reversible a la IP completa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres reglas en clases existentes (un Gate consultado
  por el middleware, una guarda en las acciones de cambio y un campo más en la auditoría). No hay variantes
  intercambiables en tiempo de ejecución ni una jerarquía que simplificar.

## Tarea 1: MFA obligatorio por rol (Gate `hefesto-mfa.obligatorio`)

**Archivos:** `src/Http/Middleware/ExigirSegundoFactor.php`, `src/Support/AjustesMfa.php`,
`src/HefestoMfaServiceProvider.php`, config y README.

- El paquete consulta `Gate::forUser($usuario)->allows('hefesto-mfa.obligatorio')`. Si el anfitrión no define
  el Gate, el paquete define uno por omisión que devuelve `false` (con `Gate::has` antes de definirlo, para no
  pisar el del anfitrión).
- Para una cuenta con el Gate en verdadero:
  - `ExigirSegundoFactor` exige el segundo factor **aunque** `enabled` esté en `false` (por config o por
    ajustes en caliente);
  - `eximir_tokens_personales` **no** la exime, cualesquiera sean las abilities del token;
  - las rutas `exentas` siguen exentas (son rutas como salir, no cuentas).
- README: el anfitrión define el Gate para dueño, admin y facturación (ejemplo con `hasRole`), y es una decisión
  de César que esos roles no se pueden eximir.

**Test de aceptación** `tests/Feature/MfaObligatorioPorRolTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Tests\Fixtures\UsuarioConTokens;
use Illuminate\Support\Facades\Gate;

function morDefinirGate(): void
{
    Gate::define('hefesto-mfa.obligatorio', fn ($cuenta) => $cuenta->email === 'admin@ejemplo.test');
}

beforeEach(function (): void {
    $this->admin = UsuarioConTokens::factory()->create(['email' => 'admin@ejemplo.test']);
    $this->otro = UsuarioConTokens::factory()->create(['email' => 'otro@ejemplo.test']);
});

function morExigeSegundoFactor(\Illuminate\Testing\TestResponse $r): bool
{
    return $r->isRedirect() && str_contains((string) $r->headers->get('Location'), '/mfa/verificar');
}

it('con MFA apagado, una cuenta obligatoria igual debe pasar el segundo factor; las demás no', function (): void {
    morDefinirGate();
    config()->set('hefesto-mfa.enabled', false);

    expect(morExigeSegundoFactor($this->actingAs($this->admin)->get('/admin')))->toBeTrue();

    auth()->logout();
    expect(morExigeSegundoFactor($this->actingAs($this->otro)->get('/admin')))->toBeFalse();
});

it('un token de una cuenta obligatoria no se exime aunque sus abilities estén en la lista', function (): void {
    morDefinirGate();
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.eximir_tokens_personales', true);
    config()->set('hefesto-mfa.abilities_exentas', ['reportes:leer']);

    $token = $this->admin->createToken('prueba', ['reportes:leer'])->plainTextToken;
    $respuesta = $this->withHeader('Authorization', 'Bearer '.$token)->get('/admin');

    expect(morExigeSegundoFactor($respuesta))->toBeTrue();
});

it('sin Gate del anfitrión, el paquete define uno por omisión que no obliga a nadie', function (): void {
    expect(Gate::has('hefesto-mfa.obligatorio'))->toBeTrue()
        ->and(Gate::forUser($this->otro)->allows('hefesto-mfa.obligatorio'))->toBeFalse()
        ->and(Gate::forUser($this->admin)->allows('hefesto-mfa.obligatorio'))->toBeFalse();
});
```

Si `/admin` no autentica por bearer en el arnés, vale lo dicho en la T2b del slug `mfa-canales` (la ruta o el
guard se agregan en `tests/Fixtures`).

**Verificación:** `bash $S/verificar.sh mfa-valores-cesar 1 '~/bin/carga-segura mfa-valores-cesar -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/MfaObligatorioPorRolTest.php'`.
Primero `--rojo`.

## Tarea 2: refuerzo para cambiar MFA o passkeys

**Archivos:** `src/Livewire/MetodosDeVerificacion.php`, `src/Http/Controllers/PasskeyMfaController.php`,
`src/Support/RefuerzoDeSesion.php` y la vista mínima (el slug `mfa-ui-metodos` la rehace).

- **Regla.** Toda acción que **cambie** los métodos de la cuenta exige
  `RefuerzoDeSesion::cumple() || ! RefuerzoDeSesion::cuentaConFactorFuerte($usuario)`:
  - dar de alta un método (`iniciarTotp`/`confirmarTotp`, registrar passkey por la ruta, `vincularTelegram`,
    `iniciarWhatsApp`/`confirmarWhatsApp`);
  - quitar o desvincular (`quitarTotp`, `quitarPasskey`, `desvincularTelegram`, `quitarWhatsApp`);
  - `regenerarCodigos`.

  `cuentaConFactorFuerte` es nuevo y público: verdadero si la cuenta tiene registrado un método con
  `StepUp::esFuerte`. Una cuenta sin factor fuerte puede dar de alta el primero solo con la sesión verificada
  (si no, nunca podría salir del correo). Una cuenta que ya tiene uno debe confirmar con un factor fuerte (o con
  dos, si el step-up está encendido) antes de cambiar nada.
- **Si no cumple:** la acción no cambia nada, agrega el error `refuerzo` con el texto de la constante nueva
  `RefuerzoDeSesion::AVISO_CAMBIO_DE_METODOS` = «Para cambiar tus métodos de verificación, confirma que eres
  tú con otro método.» y deja el enlace al refuerzo
  (`RefuerzoDeSesion::iniciar` con regreso a `hefesto-mfa.metodos`, no solo a ajustes).
- **Ruta de registro de passkey** (`POST hefesto-mfa.passkey.register` y sus opciones): misma regla. Si no
  cumple, responde 403 con un JSON `{"motivo":"refuerzo"}`.
- La regla vive en la capa de pantalla y de rutas. Los servicios (`Metodos\*`, `SelectorDeMetodos`) no cambian.
  Los usan la consola y los tests de los canales.

**Test de aceptación** `tests/Feature/CambiarMetodosExigeRefuerzoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\MetodosDeVerificacion;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    Notification::fake();
    config()->set('hefesto-mfa.enabled', true);
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
});

function cmerConTotp(Usuario $cuenta): void
{
    $g2fa = new Google2FA;
    $secreto = app(Totp::class)->nuevoSecreto();
    app(Totp::class)->registrar($cuenta, ['secret' => $secreto, 'code' => $g2fa->oathTotp($secreto, $g2fa->getTimestamp() - 1)]);
}

function cmerHuellasDeCodigos(Usuario $cuenta): array
{
    return DB::table('mfa_recovery_codes')->whereNull('used_at')->orderBy('id')->pluck('code_hash')->all();
}

it('con un factor fuerte registrado, una sesión verificada solo por correo no puede regenerar los códigos', function (): void {
    cmerConTotp($this->cuenta);
    app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    $antes = cmerHuellasDeCodigos($this->cuenta);
    MarcaDeVerificacion::marcar('email');

    livewire(MetodosDeVerificacion::class)->call('regenerarCodigos')
        ->assertHasErrors('refuerzo')
        ->assertSee(\Hefesto\Mfa\Support\RefuerzoDeSesion::AVISO_CAMBIO_DE_METODOS);

    expect(cmerHuellasDeCodigos($this->cuenta))->toBe($antes);
});

it('con un factor fuerte registrado, una sesión verificada solo por correo no puede quitar el TOTP', function (): void {
    cmerConTotp($this->cuenta);
    MarcaDeVerificacion::marcar('email');

    livewire(MetodosDeVerificacion::class)->call('quitarTotp')->assertHasErrors('refuerzo');

    expect(app(Totp::class)->registrado($this->cuenta->fresh()))->toBeTrue();
});

it('verificada con el factor fuerte, sí puede regenerar los códigos', function (): void {
    cmerConTotp($this->cuenta);
    app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    $antes = cmerHuellasDeCodigos($this->cuenta);
    MarcaDeVerificacion::marcar('totp');

    livewire(MetodosDeVerificacion::class)->call('regenerarCodigos')->assertHasNoErrors('refuerzo');

    expect(cmerHuellasDeCodigos($this->cuenta))->not->toBe($antes);
});

it('una cuenta sin factor fuerte puede dar de alta el primero con la sesión verificada por correo', function (): void {
    MarcaDeVerificacion::marcar('email');

    livewire(MetodosDeVerificacion::class)->call('iniciarTotp')->assertHasNoErrors('refuerzo');
});

it('registrar una passkey nueva con un factor fuerte ya registrado y sesión por correo responde 403 por refuerzo', function (): void {
    cmerConTotp($this->cuenta);
    MarcaDeVerificacion::marcar('email');

    $this->postJson(route('hefesto-mfa.passkey.register'), ['credential' => '{}', 'name' => 'otra'])
        ->assertForbidden()
        ->assertJsonPath('motivo', 'refuerzo');
});
```

Si `RefuerzoDeSesion::cumple()` exige además el step-up cuando está encendido, estos tests corren con
`step_up.enabled=false` (el valor por omisión). No hay que tocarlos.

**Verificación:** `bash $S/verificar.sh mfa-valores-cesar 2 '~/bin/carga-segura mfa-valores-cesar -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/CambiarMetodosExigeRefuerzoTest.php'`.
Primero `--rojo`, luego verde y la suite completa (con la adaptación autorizada de los tests portados).

## Tarea 3: auditoría con la IP truncada

**Archivos:** `src/Support/Auditoria.php`, config, README y la lista de propiedades permitidas.

- `Auditoria::registrar` agrega `ip_truncada`: IPv4 con el último octeto en 0 (`203.0.113.0/24`), IPv6 con los
  primeros 48 bits y el resto en cero (`2001:db8:abcd::/48`). Se calcula con `inet_pton`/`inet_ntop`; una IP
  inválida o ausente no agrega la propiedad.
- Config `auditoria.ip` = `env('MFA_AUDITORIA_IP', 'truncada')`, con valores `truncada` (por omisión), `hash` o
  `ninguna`. Un valor desconocido se trata como `ninguna` (minimización). La opción vive **en el paquete**, no en un
  observador del núcleo (enmienda del coordinador, 1-dic).
- Con `hash`: propiedad `ip_hash` = `hash_hmac('sha256', <IP completa normalizada con inet_ntop>, $llave)`, donde
  `$llave = hash_hkdf('sha256', <APP_KEY decodificada>, 32, 'hefesto-mfa.auditoria.ip')` (sal de la app con
  dominio propio, no la APP_KEY directa). Sin APP_KEY no se guarda IP (falla cerrado a «ninguna»). README: un
  hash de IPv4 se revierte por fuerza bruta si se filtra la llave; por eso el valor por omisión es `truncada`.
- **Nunca** la IP en claro, ni el user-agent ni el tipo de dispositivo; con `truncada` tampoco `ip_hash`.
- `registrarDesdeConsola` no agrega IP.
- `ip_truncada` e `ip_hash` entran en la lista blanca de propiedades (solo se escribe la de la opción elegida).

**Test de aceptación** `tests/Feature/AuditoriaIpTruncadaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\Auditoria;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;

function aitUltimas(): array
{
    return (array) json_decode((string) DB::table('activity_log')->latest('id')->value('properties'), true);
}

it('guarda la IPv4 truncada a /24, nunca la completa ni su hash', function (): void {
    $cuenta = Usuario::factory()->create();
    request()->server->set('REMOTE_ADDR', '203.0.113.77');

    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email', 'motivo' => 'credencial_incorrecta']);

    $propiedades = aitUltimas();
    expect($propiedades['ip_truncada'] ?? null)->toBe('203.0.113.0/24')
        ->and(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('203.0.113.77')
        ->and($propiedades)->not->toHaveKey('ip_hash')
        ->and($propiedades)->not->toHaveKey('dispositivo');
});

it('guarda la IPv6 truncada a /48', function (): void {
    $cuenta = Usuario::factory()->create();
    request()->server->set('REMOTE_ADDR', '2001:db8:abcd:12:34::9');

    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);

    expect(aitUltimas()['ip_truncada'] ?? null)->toBe('2001:db8:abcd::/48');
});

it('con auditoria.ip = hash guarda un HMAC con sal de la app, estable por IP, y nunca la IP en claro', function (): void {
    config()->set('hefesto-mfa.auditoria.ip', 'hash');
    $cuenta = Usuario::factory()->create();

    request()->server->set('REMOTE_ADDR', '203.0.113.77');
    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);
    $primera = aitUltimas();
    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);
    $segunda = aitUltimas();
    request()->server->set('REMOTE_ADDR', '203.0.113.78');
    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);
    $otra = aitUltimas();

    expect($primera['ip_hash'] ?? '')->toMatch('/\A[0-9a-f]{64}\z/')
        ->and($primera['ip_hash'])->toBe($segunda['ip_hash'] ?? null)
        ->and($primera['ip_hash'])->not->toBe($otra['ip_hash'] ?? null)
        ->and($primera['ip_hash'])->not->toBe(hash('sha256', '203.0.113.77'))
        ->and($primera['ip_hash'])->not->toBe(hash_hmac('sha256', '203.0.113.77', (string) config('app.key')))
        ->and($primera)->not->toHaveKey('ip_truncada')
        ->and(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('203.0.113.7');
});

it('con auditoria.ip = truncada no guarda ip_hash ni la IP en claro (IPv6)', function (): void {
    $cuenta = Usuario::factory()->create();
    request()->server->set('REMOTE_ADDR', '2001:db8:abcd:12:34::9');

    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);

    expect(aitUltimas())->not->toHaveKey('ip_hash')
        ->and(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('2001:db8:abcd:12');
});

it('con auditoria.ip = ninguna no guarda IP', function (): void {
    config()->set('hefesto-mfa.auditoria.ip', 'ninguna');
    $cuenta = Usuario::factory()->create();
    request()->server->set('REMOTE_ADDR', '203.0.113.77');

    Auditoria::registrar('mfa.fallido', $cuenta, ['metodo' => 'email']);

    expect(aitUltimas())->not->toHaveKey('ip_truncada')->not->toHaveKey('ip_hash');
});
```

**Verificación:** `bash $S/verificar.sh mfa-valores-cesar 3 '~/bin/carga-segura mfa-valores-cesar -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/AuditoriaIpTruncadaTest.php'`.

## Tarea 4: documentación y verificación final del anexo

- README: detrás de un proxy, `request()->ip()` depende de configurar `TrustProxies`; sin eso se trunca o se
  huellea la IP del proxy.
- README: el Gate `hefesto-mfa.obligatorio`, el refuerzo para cambiar métodos y la IP truncada (con su base de
  licitud: interés legítimo en la seguridad de la cuenta, minimización por truncado, Ley 21.719).
- CHANGELOG `[Sin publicar]`: las entradas de este anexo y, además, la corrección de `CHANGELOG.md:22-24` (nota de
  la revisión de mfa-totp-passkeys-r2). El cast `encrypted` deja de figurar como «obligatorio»: se aceptan
  `encrypted`, `encrypted:*`, `Hefesto\Shared\Casts\EncryptedSeguro` y `Hefesto\Shared\Privacidad\CifradoCast`
  (se recomienda `CifradoCast`, porque falla cerrado), igual que dice el README.
- La Tarea 4 se verifica con
  `bash $S/verificar.sh mfa-valores-cesar 4 '~/bin/carga-segura mfa-valores-cesar -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionTest.php'`.
- Verificación final. PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota
  decidida por Brain/dev-1f y validada por dev-74. Los corre el job `pruebas` del PR #14
  (`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). El `final` lo registra el
  arquitecto.
  - Remoto, con el comando nuevo de dev-86, que falla cerrado sin checks:
    `bash $S/verificar.sh mfa-valores-cesar final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  - Local, liviano: Pint `--test`, `composer audit`, `red-team-fuzzer .` y
    `universal-pattern-detector --with-semgrep .` (salida distinta de 1), por `~/bin/carga-segura`.

## Fuera de alcance

- Step-up al exportar PII, al gestionar tokens y al cambiar datos de pago; plazos AAL y de «sudo»: carril
  `mfa-aal-reautenticacion`.
- Definir los roles: el Gate lo implementa el anfitrión (preset del scaffold).
- Portar a muni. PR, merge y etiqueta.
- **Subir `CARGA_MAX_*`**: prohibido.

PLAN_LISTO
