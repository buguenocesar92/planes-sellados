# Plan `acceso-sesiones-sudo-avisos`: topes de sesión, modo sudo, sesiones y dispositivos, aviso de ingreso nuevo y HIBP (acceso 0.4.0)

Spec: `docs/superpowers/specs/2026-12-01-acceso-sesiones-sudo-avisos-design.md`. Origen: carril 16 de
`~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` (ACC-W05, W06, W07 y el HIBP de W03).
Worktree `~/ai-worktrees/hefesto-acceso-sesiones-sudo-avisos`, rama `feature/acceso-sesiones-sudo-avisos`.
Diseño (pendiente de publicar en la cuenta personal): `~/Dev/reports/personal/hefesto-sesiones-sudo/diseno-pendiente-publicar/`
(copia publicada antes del cambio de cuenta: https://claude.ai/artifact/VqXky1TACP5K2mkmZojmdr).

## Prerrequisitos (NO sellar ni construir antes)

1. acceso 0.3.0 (plan `acceso-022`, y antes la 0.2.1 `acceso-sso-mfa`) fusionada en `origin/develop`.
2. El carril `auth-auditoria-arcop` de acceso aprobado y fusionado: este plan usa sus eventos
   (`Eventos\IngresoExitoso`, `SesionCerrada`) y `Support\IpTruncada`.
3. Pausa de carga terminada (PR #407 de seguridad-graneros).
4. **César vio y aprobó las tres pantallas** (parada obligatoria antes de construir la Tarea 3 y la 4; las Tareas 1, 2
   y 5 no tienen pantalla nueva salvo la página de sudo, que también va en el diseño).
5. Rebase sobre `origin/develop` y revalidar: `TwoFactorAuthentication::ALIAS` (`hefesto-acceso.mfa`),
   `AcotarVidaDeSesion::CLAVE_INICIO`/`CLAVE_RED`, `CierraLaSesion::cerrar(Request, string)`, `Ingresar`,
   `Acceso::urlDeAcceso()`, `tests/Fixtures/Usuario.php`, `TestCase` (sesión `array`), `PanelDePruebaProvider` (panel `admin`).

## Valores (definitivos, decisión de César del 1-dic)

`sesion.inactividad_minutos` 480 · `sesion.duracion_maxima_horas` 12 · `sesion.por_panel.agentes` 30 min / 12 h ·
`sudo.minutos` 15 · `contrasena.hibp` true (k-anonimato, aprobado) · `avisos.dispositivo_nuevo` true.

## Restricciones del constructor

- **Prohibido docker** y toda inspección de contenedores o procesos ajenos.
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores; prohibido leer `.env`.
- **Prohibido editar `verificacion.txt` a mano.**
- **Motor de pruebas fijo:** Pest 4 sobre Testbench con SQLite en memoria (`./vendor/bin/pest`). Sin MariaDB
  (`test:mariadb` no se usa), sin red real (HIBP con `Http::fake`).
- Todo lo pesado por `~/bin/carga-segura acceso-sesiones-sudo-avisos -- …`; prohibido subir o exportar `CARGA_MAX_*`.
- Commits en español con `git -c core.fsmonitor=false commit --only -- <rutas>`, sin atribución a IA. Sin `stash`,
  sin push. No tocar este plan, la spec ni los tests de aceptación. No tocar `~/.claude/skills/**`.
- Vistas solo con `x-hefesto::*` (`app-shell`, `auth-shell`, `card`, `badge`, `alert`, `button`, `input`, `field`,
  `error-summary`, `modal`) y `var(--hf-*)`: sin hex, `rgb()`, fuentes fijas ni `<style>` propio. Transiciones solo con
  `var(--hf-dur)`/`var(--hf-ease)`. Lo que falte del kit se anota en `bloqueo.md`, no se inventa.

## Diagnóstico

1. Sin inactividad: `AcotarVidaDeSesion.php:63-76` solo mide el tope absoluto (`sesion.iniciada_en`) y el default es
   0 = sin tope (`config/acceso.php:88-92`). César fijó 8 h / 12 h y 30 min / 12 h en Filament de agentes.
2. Sin sudo: no hay `password.confirm`, `RequirePassword` ni equivalente (grep en `src` sin resultados).
3. Sin lista de sesiones: `AuthenticateSession` solo aparece en comentarios (`HefestoAcceso.php:20`); nadie puede ver
   ni cerrar una sesión robada.
4. Sin aviso de ingreso nuevo: el único correo es el OTP (`Notificaciones/CodigoDeAcceso.php`), que no llega con
   TOTP/passkey.
5. Sin `Password::uncompromised()` ni política exportada.
6. Laravel guarda la IP completa en `sessions.ip_address` (`Illuminate\Session\DatabaseSessionHandler::ipAddress()`):
   contradice la regla de IP truncada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** `ConfirmaIdentidad` es un contrato con una implementación por
  omisión (punto de extensión para mfa), no tres variantes; el driver de sesión es una subclase del de Laravel. No hay
  tres casos ni acoplamiento probado que justifique un patrón nuevo.

## Tarea 1: inactividad, tope por panel y «sesiones válidas desde»

**Archivos:** `src/Http/Middleware/AcotarVidaDeSesion.php`, `config/acceso.php`,
`database/migrations/2026_12_02_000000_agregar_sesiones_validas_desde.php` (nuevo, `users.acceso_sesiones_validas_desde`
timestamp nullable, idempotente con `hasColumn`), `tests/Http/InactividadYTopeTest.php` (nuevo).

**Contratos exactos:**
```php
public const CLAVE_ACTIVIDAD = 'sesion.actividad_en';
public const CLAVE_EMITIDA = 'sesion.emitida_en'; // = CLAVE_INICIO si no existe
// config: 'sesion' => ['duracion_maxima_horas' => (int) env('SESION_DURACION_MAXIMA_HORAS', 12),
//   'inactividad_minutos' => (int) env('SESION_INACTIVIDAD_MINUTOS', 480),
//   'por_panel' => ['agentes' => ['inactividad_minutos' => 30, 'duracion_maxima_horas' => 12]], ...lo demás igual]
```
Orden en `handle`: (a) si `users.acceso_sesiones_validas_desde` > `emitida_en` → `cerrar($r, 'Cerraste esta sesión desde otro dispositivo.')`;
(b) tope absoluto (como hoy, con el valor del panel); (c) inactividad: `now - actividad_en > minutos*60` →
`cerrar($r, 'Tu sesión se cerró por inactividad.')`; (d) escribe `actividad_en` solo si pasaron ≥60 s. El panel sale de
`Filament\Facades\Filament::getCurrentPanel()?->getId()`. 0 en cualquiera = sin ese control.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Http\Middleware\AcotarVidaDeSesion;
use Hefesto\Acceso\Support\Acceso;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Spatie\Permission\Models\Role;

function cuenta(): Usuario {
    Role::findOrCreate(Acceso::rolAdministrador() ?? 'admin', 'web');
    return Usuario::factory()->create();
}

it('cierra tras 481 minutos sin actividad', function () {
    $this->freezeTime();
    $u = cuenta();
    $this->actingAs($u)->withSession([
        AcotarVidaDeSesion::CLAVE_INICIO => now()->subMinutes(500)->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_ACTIVIDAD => now()->subMinutes(481)->getTimestamp(),
    ])->get('/admin')->assertRedirect()->assertSessionHas('status', 'Tu sesión se cerró por inactividad.');
    $this->assertGuest();
});

it('no cierra a los 479 minutos', function () {
    $this->freezeTime();
    $u = cuenta();
    $this->actingAs($u)->withSession([
        AcotarVidaDeSesion::CLAVE_INICIO => now()->subMinutes(479)->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_ACTIVIDAD => now()->subMinutes(479)->getTimestamp(),
    ])->get('/admin');
    $this->assertAuthenticatedAs($u);
});

it('el panel agentes cierra a los 31 minutos', function () {
    config(['acceso.sesion.por_panel.admin' => ['inactividad_minutos' => 30, 'duracion_maxima_horas' => 12]]);
    $this->freezeTime();
    $u = cuenta();
    $this->actingAs($u)->withSession([
        AcotarVidaDeSesion::CLAVE_INICIO => now()->subMinutes(31)->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_ACTIVIDAD => now()->subMinutes(31)->getTimestamp(),
    ])->get('/admin');
    $this->assertGuest();
});

it('cierra a las 12 horas aunque haya actividad', function () {
    $this->freezeTime();
    $u = cuenta();
    $this->actingAs($u)->withSession([
        AcotarVidaDeSesion::CLAVE_INICIO => now()->subHours(12)->subSecond()->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_ACTIVIDAD => now()->getTimestamp(),
    ])->get('/admin');
    $this->assertGuest();
});

it('cierra una sesión emitida antes de sesiones_validas_desde', function () {
    $this->freezeTime();
    $u = cuenta();
    $u->forceFill(['acceso_sesiones_validas_desde' => now()])->save();
    $this->actingAs($u)->withSession([
        AcotarVidaDeSesion::CLAVE_INICIO => now()->subMinute()->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_EMITIDA => now()->subMinute()->getTimestamp(),
        AcotarVidaDeSesion::CLAVE_ACTIVIDAD => now()->getTimestamp(),
    ])->get('/admin');
    $this->assertGuest();
});

it('los defaults son los de César', function () {
    expect(config('acceso.sesion.inactividad_minutos'))->toBe(480)
        ->and(config('acceso.sesion.duracion_maxima_horas'))->toBe(12)
        ->and(config('acceso.sesion.por_panel.agentes'))->toBe(['inactividad_minutos' => 30, 'duracion_maxima_horas' => 12]);
});
```
Los tests existentes que dependían de «0 = sin tope» por omisión fijan `config(['acceso.sesion.duracion_maxima_horas' => 0])`
explícitamente; ninguna aserción de seguridad se debilita.
**Verificación:** `bash $S/verificar.sh acceso-sesiones-sudo-avisos 1 '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest tests/Http/InactividadYTopeTest.php'` → 6 passed.

## Tarea 2: modo sudo

**Archivos:** `src/Contratos/ConfirmaIdentidad.php`, `src/Support/ConfirmaConContrasena.php`, `src/Support/Sudo.php`,
`src/Http/Middleware/ExigirSudo.php` (alias `hefesto-acceso.sudo`), `src/Livewire/ConfirmarSudo.php` +
`resources/views/livewire/confirmar-sudo.blade.php` (ruta GET `{prefijo}/seguridad/confirmar`, nombre
`hefesto-acceso.sudo`, middleware `web`, `auth`, `hefesto-acceso.mfa`), `src/Filament/Concerns/RequiereSudo.php`,
`src/Eventos/SudoConfirmado.php`, `src/Eventos/SudoFallido.php`, provider, config (`sudo => ['minutos' => (int)
env('ACCESO_SUDO_MINUTOS', 15), 'intentos' => 5, 'ventana_segundos' => 900]`, `rutas => ['prefijo' => 'cuenta']`),
`tests/Http/SudoTest.php` (nuevo).

**Contratos exactos:**
```php
interface ConfirmaIdentidad {
    /** @return list<string> métodos que ofrece: 'contrasena', 'passkey' */
    public function metodos(Authenticatable $cuenta): array;
    public function confirmar(Authenticatable $cuenta, string $metodo, string $credencial): bool;
}
final class Sudo {
    public const CLAVE = 'hefesto-acceso.sudo';
    public static function vigente(?int $minutos = null): bool; // cuenta coincide, huella = hash('sha256', $cuenta->getAuthPassword()), now - en ≤ minutos*60
    public static function confirmar(Authenticatable $cuenta, string $metodo, string $credencial): bool; // limitador, contrato, regenerate(), guarda marca, eventos
    public static function exigir(?int $minutos = null): void; // lanza HttpResponseException → redirect()->guest(route('hefesto-acceso.sudo'))
    public static function sesion(Authenticatable $cuenta, int $en): array; // para withSession() en tests
}
```
`RequiereSudo` para acciones de Filament: `->requiereSudo()` agrega un paso de formulario modal con el campo
`contrasena` (`autocomplete="current-password"`) que llama a `Sudo::confirmar` antes de la acción si `!Sudo::vigente()`.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Eventos\SudoFallido;
use Hefesto\Acceso\Livewire\ConfirmarSudo;
use Hefesto\Acceso\Support\Sudo;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Hefesto\Acceso\Http\Middleware\TwoFactorAuthentication;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Route;
use function Pest\Livewire\livewire;

beforeEach(function () {
    config(['acceso.mfa.activa' => false]);
    Route::middleware(['web', 'auth', 'hefesto-acceso.sudo'])->get('/sensible', fn () => 'ok');
    $this->u = Usuario::factory()->create(['password' => Hash::make('una-clave-larga-1')]);
});

it('sin sudo redirige a confirmar', function () {
    $this->actingAs($this->u)->get('/sensible')->assertRedirect(route('hefesto-acceso.sudo'));
});

it('con sudo de hace 14 minutos pasa y a los 16 vuelve a pedir', function () {
    $this->freezeTime();
    $this->actingAs($this->u)->withSession(Sudo::sesion($this->u, now()->subMinutes(14)->getTimestamp()))->get('/sensible')->assertOk();
    $this->actingAs($this->u)->withSession(Sudo::sesion($this->u, now()->subMinutes(16)->getTimestamp()))->get('/sensible')->assertRedirect(route('hefesto-acceso.sudo'));
});

it('confirmar regenera la sesión y vuelve a la URL pedida', function () {
    $this->actingAs($this->u)->withSession(['url.intended' => url('/sensible')]);
    $antes = session()->getId();
    livewire(ConfirmarSudo::class)->set('contrasena', 'una-clave-larga-1')->call('confirmar')->assertRedirect(url('/sensible'));
    expect(session()->getId())->not->toBe($antes)->and(Sudo::vigente())->toBeTrue();
});

it('cambiar la contraseña invalida el sudo', function () {
    $this->actingAs($this->u)->withSession(Sudo::sesion($this->u, now()->getTimestamp()));
    $this->u->forceFill(['password' => Hash::make('otra-clave-larga-2')])->save();
    $this->actingAs($this->u->fresh())->get('/sensible')->assertRedirect(route('hefesto-acceso.sudo'));
});

it('limita a 5 intentos y emite SudoFallido', function () {
    Event::fake([SudoFallido::class]);
    $this->actingAs($this->u);
    foreach (range(1, 6) as $i) {
        livewire(ConfirmarSudo::class)->set('contrasena', 'mala')->call('confirmar')->assertHasErrors(['contrasena']);
    }
    Event::assertDispatchedTimes(SudoFallido::class, 5);
    livewire(ConfirmarSudo::class)->set('contrasena', 'una-clave-larga-1')->call('confirmar')->assertHasErrors(['contrasena']);
});
```
**Verificación:** `bash $S/verificar.sh acceso-sesiones-sudo-avisos 2 '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest tests/Http/SudoTest.php'` → 5 passed.

## Tarea 3: sesiones y dispositivos (pantalla 1 del diseño)

**Archivos:** `src/Session/HefestoDatabaseSessionHandler.php` (extiende `DatabaseSessionHandler`, sobreescribe
`ipAddress()` → `IpTruncada::de(...)` y `userAgent()` → `FamiliaDeAgente::de(...)`; el constructor confirma los nombres
en `vendor/laravel/framework/src/Illuminate/Session/DatabaseSessionHandler.php` antes de escribir), registro
`Session::extend('hefesto-database', ...)` en el provider, `src/Support/FamiliaDeAgente.php`,
`src/Livewire/SesionesActivas.php` + `resources/views/livewire/sesiones-activas.blade.php` (ruta GET
`{prefijo}/seguridad/sesiones`, nombre `hefesto-acceso.sesiones`), `src/Eventos/SesionesCerradas.php`,
`tests/Livewire/SesionesActivasTest.php` (nuevo), `tests/Support/FamiliaDeAgenteTest.php` (nuevo).

**Contratos exactos:**
```php
final class FamiliaDeAgente { public static function de(?string $ua): string; } // 'Chrome en Linux', 'Safari en iPhone', 'Firefox en Windows', 'Edge en Windows', 'Chrome en Android', 'Navegador desconocido'; máx 48 caracteres; nunca devuelve el UA completo
// SesionesActivas (Livewire):
public function sesiones(): array;            // [['ref' => string, 'dispositivo' => string, 'red' => string, 'actividad' => Carbon, 'actual' => bool]] solo de auth()->id()
public function cerrar(string $ref): void;    // Sudo::exigir(); busca la ref entre las sesiones de la cuenta; si no está → abort(404)
public function cerrarLasDemas(): void;       // Sudo::exigir(); borra filas de la cuenta salvo la actual (si driver database), fija acceso_sesiones_validas_desde = now(), re-sella CLAVE_EMITIDA de la sesión actual, emite SesionesCerradas
// ref = substr(hash_hmac('sha256', $sessionId, config('app.key')), 0, 32)
```
La vista sigue el artboard 1 del diseño (alerta de éxito con `role="status"`, aviso informativo si el driver no es
`database`, franja de estado a la izquierda de cada fila, botón «Cerrar esta sesión» con `aria-label` que nombra el
dispositivo, área táctil ≥44 px, enlace a «Dispositivos de confianza» solo si `Route::has('hefesto-mfa.metodos')`).

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Livewire\SesionesActivas;
use Hefesto\Acceso\Support\FamiliaDeAgente;
use Hefesto\Acceso\Support\Sudo;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use function Pest\Livewire\livewire;

beforeEach(function () {
    config(['acceso.mfa.activa' => false, 'session.driver' => 'database']);
    if (! Schema::hasTable('sessions')) {
        Schema::create('sessions', function ($t) { $t->string('id')->primary(); $t->foreignId('user_id')->nullable()->index(); $t->string('ip_address', 45)->nullable(); $t->text('user_agent')->nullable(); $t->longText('payload'); $t->integer('last_activity')->index(); });
    }
});

function fila(string $id, int $userId, string $ua = 'Mozilla/5.0 (Windows NT 10.0) Gecko/20100101 Firefox/133.0'): void {
    DB::table('sessions')->insert(['id' => $id, 'user_id' => $userId, 'ip_address' => '200.104.7.0/24', 'user_agent' => $ua, 'payload' => '', 'last_activity' => now()->getTimestamp()]);
}

it('reduce el agente a familia', function () {
    expect(FamiliaDeAgente::de('Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0 Safari/537.36'))->toBe('Chrome en Linux')
        ->and(FamiliaDeAgente::de('Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) AppleWebKit/605.1.15 Version/18.0 Mobile/15E148 Safari/604.1'))->toBe('Safari en iPhone')
        ->and(FamiliaDeAgente::de(null))->toBe('Navegador desconocido');
});

it('solo lista sesiones de la cuenta y nunca el id real', function () {
    $yo = Usuario::factory()->create();
    $otro = Usuario::factory()->create();
    fila('sesion-mia-1', $yo->id);
    fila('sesion-ajena-1', $otro->id);
    $this->actingAs($yo);
    $c = livewire(SesionesActivas::class);
    expect(collect($c->instance()->sesiones())->pluck('ref')->all())->toHaveCount(1);
    $c->assertDontSee('sesion-mia-1')->assertDontSee('sesion-ajena-1')->assertSee('Firefox en Windows');
});

it('una ref de sesión ajena da 404 y no borra nada', function () {
    $yo = Usuario::factory()->create();
    $otro = Usuario::factory()->create();
    fila('sesion-ajena-2', $otro->id);
    $ref = substr(hash_hmac('sha256', 'sesion-ajena-2', config('app.key')), 0, 32);
    $this->actingAs($yo)->withSession(Sudo::sesion($yo, now()->getTimestamp()));
    livewire(SesionesActivas::class)->call('cerrar', $ref)->assertStatus(404);
    expect(DB::table('sessions')->where('id', 'sesion-ajena-2')->exists())->toBeTrue();
});

it('cerrar las demás exige sudo', function () {
    $yo = Usuario::factory()->create();
    $this->actingAs($yo);
    livewire(SesionesActivas::class)->call('cerrarLasDemas')->assertRedirect(route('hefesto-acceso.sudo'));
});

it('cerrar las demás deja solo la actual y fija sesiones_validas_desde', function () {
    $this->freezeTime();
    $yo = Usuario::factory()->create();
    fila('sesion-mia-a', $yo->id);
    fila('sesion-mia-b', $yo->id);
    $this->actingAs($yo)->withSession(Sudo::sesion($yo, now()->getTimestamp()));
    livewire(SesionesActivas::class)->call('cerrarLasDemas')->assertHasNoErrors();
    expect(DB::table('sessions')->where('user_id', $yo->id)->whereIn('id', ['sesion-mia-a', 'sesion-mia-b'])->count())->toBe(0)
        ->and($yo->fresh()->acceso_sesiones_validas_desde?->getTimestamp())->toBe(now()->getTimestamp());
});
```
**Verificación:** `bash $S/verificar.sh acceso-sesiones-sudo-avisos 3 '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest tests/Livewire/SesionesActivasTest.php tests/Support/FamiliaDeAgenteTest.php'` → 5 passed (el test de familia puede vivir en cualquiera de los dos archivos).

## Tarea 4: aviso de ingreso desde un dispositivo nuevo y «No fui yo» (artboards 2 y 3)

**Archivos:** migración `crear_acceso_dispositivos_conocidos` (`id`, `cuenta_tipo`, `cuenta_id`, `huella` char(64),
`familia` string(48), `red` string(64), `visto_en`, `token_hash` char(64) nullable, `token_usado_en` nullable; único
`(cuenta_tipo, cuenta_id, huella)`), `src/Support/DispositivoConocido.php`, `src/Listeners/AvisarDispositivoNuevo.php`
(escucha `Eventos\IngresoExitoso`), `src/Notificaciones/IngresoDesdeDispositivoNuevo.php` (`ShouldQueue`,
`ShouldBeEncrypted`, canal `mail`), `src/Http/Controllers/NoFuiYoController.php` (GET `show`, POST `confirmar`; rutas
`hefesto-acceso.no-fui-yo` y `hefesto-acceso.no-fui-yo.confirmar`, middleware `web` + `signed`, sin `auth`),
vistas `no-fui-yo.blade.php` (con `x-hefesto::auth-shell`), `src/Eventos/IngresoDesconocidoDenunciado.php`, config
`avisos => ['dispositivo_nuevo' => true, 'cookie' => '__Host-hefesto_acceso_dispositivo', 'dias_cookie' => 400,
'horas_enlace' => 24, 'enviar_restablecimiento' => true]`, `tests/Http/DispositivoNuevoTest.php` (nuevo).

**Olvido (decisión de César, 1-dic):** `acceso:olvidar` (carril de auditoría) ya borra `acceso_dispositivos_conocidos`
de la cuenta porque comprueba la tabla con `Schema::hasTable`; este carril solo debe usar esas columnas
(`cuenta_tipo`, `cuenta_id`) para que la supresión las encuentre.

**Reglas:** cookie de 32 bytes aleatorios (`Secure`, `HttpOnly`, `SameSite=Lax`, ruta `/`, sin dominio); en BD solo
`sha256`. Primer dispositivo de la cuenta → se registra sin avisar. Notificación: fecha en `America/Santiago`, familia y
red truncada; sin ubicación. Enlace `URL::temporarySignedRoute('hefesto-acceso.no-fui-yo', now()->addHours(24),
['dispositivo' => id, 'token' => t])` con `t` = 32 bytes en base64url y `token_hash` = sha256. GET no cambia nada. POST
valida firma + token + `token_usado_en` null; si no → 410. Si vale: marca `token_usado_en`, fija
`acceso_sesiones_validas_desde`, borra filas de `sessions` de la cuenta, emite `IngresoDesconocidoDenunciado` y, con
`enviar_restablecimiento`, `Password::broker()->sendResetLink(['email' => ...])` dentro de `try` (si el sistema no
configuró restablecimiento, se omite sin error y se registra en el log sin datos personales).

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Eventos\IngresoExitoso;
use Hefesto\Acceso\Notificaciones\IngresoDesdeDispositivoNuevo;
use Hefesto\Acceso\Support\DispositivoConocido;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\URL;

function ingreso(Usuario $u, ?string $cookie): void {
    if ($cookie !== null) { request()->cookies->set(config('acceso.avisos.cookie'), $cookie); }
    event(new IngresoExitoso($u, '200.104.7.0/24', 'Firefox en Windows'));
}

it('el primer dispositivo no avisa y el segundo sí', function () {
    Notification::fake();
    $u = Usuario::factory()->create();
    ingreso($u, null);
    Notification::assertNothingSent();
    request()->cookies->remove(config('acceso.avisos.cookie'));
    ingreso($u, null);
    Notification::assertSentTo($u, IngresoDesdeDispositivoNuevo::class);
});

it('un dispositivo conocido no avisa', function () {
    Notification::fake();
    $u = Usuario::factory()->create();
    $cookie = DispositivoConocido::registrar($u, 'Chrome en Linux', '190.22.141.0/24');
    ingreso($u, $cookie);
    Notification::assertNothingSent();
});

it('la notificación no lleva la IP completa ni ubicación', function () {
    Notification::fake();
    $u = Usuario::factory()->create();
    DispositivoConocido::registrar($u, 'Chrome en Linux', '190.22.141.0/24');
    ingreso($u, null);
    Notification::assertSentTo($u, IngresoDesdeDispositivoNuevo::class, function ($n) use ($u) {
        $html = (string) $n->toMail($u)->render();
        return str_contains($html, '200.104.7.0/24') && ! preg_match('/\b\d{1,3}\.\d{1,3}\.\d{1,3}\.(?!0\/)\d{1,3}\b/', $html);
    });
});

it('GET no cambia nada, POST cierra todo y el token sirve una vez', function () {
    $u = Usuario::factory()->create();
    [$id, $token] = DispositivoConocido::emitirEnlace($u, 'Firefox en Windows', '200.104.7.0/24');
    $get = URL::temporarySignedRoute('hefesto-acceso.no-fui-yo', now()->addHours(24), ['dispositivo' => $id, 'token' => $token]);
    $post = URL::temporarySignedRoute('hefesto-acceso.no-fui-yo.confirmar', now()->addHours(24), ['dispositivo' => $id, 'token' => $token]);
    $this->get($get)->assertOk()->assertSee('Cerrar todas las sesiones');
    expect($u->fresh()->acceso_sesiones_validas_desde)->toBeNull();
    $this->post($post)->assertOk()->assertSee('Cerramos todas las sesiones');
    expect($u->fresh()->acceso_sesiones_validas_desde)->not->toBeNull();
    $this->post($post)->assertStatus(410);
});

it('sin firma válida responde 403', function () {
    $u = Usuario::factory()->create();
    [$id, $token] = DispositivoConocido::emitirEnlace($u, 'Firefox en Windows', '200.104.7.0/24');
    $this->post(route('hefesto-acceso.no-fui-yo.confirmar', ['dispositivo' => $id, 'token' => $token]))->assertForbidden();
});

it('olvidar la cuenta (seudonimizar, decisión de César) borra sus dispositivos y no deja la red ni el agente', function () {
    $u = Usuario::factory()->create();
    DispositivoConocido::registrar($u, 'Chrome en Linux', '190.22.141.0/24');
    DispositivoConocido::emitirEnlace($u, 'Firefox en Windows', '200.104.7.0/24');
    $this->artisan('acceso:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    expect(DB::table('acceso_dispositivos_conocidos')->count())->toBe(0)
        ->and(json_encode(DB::table('acceso_rastro')->get()))->not->toContain('190.22.141')->not->toContain('200.104.7');
});
```
`DispositivoConocido::registrar(Authenticatable, string $familia, string $red): string` devuelve la cookie en claro;
`emitirEnlace(...)` devuelve `[int $id, string $token]`.
**Verificación:** `bash $S/verificar.sh acceso-sesiones-sudo-avisos 4 '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest tests/Http/DispositivoNuevoTest.php'` → 6 passed.

## Tarea 5: política de contraseña con HIBP por rangos

**Archivos:** `src/Support/ReglaDeContrasena.php`, provider (`Password::defaults(fn () => ReglaDeContrasena::nist())`
si `contrasena.definir_por_omision`), config `contrasena => ['minimo' => 15, 'maximo' => 64, 'hibp' => (bool)
env('ACCESO_HIBP', true), 'umbral' => 1, 'definir_por_omision' => true]`, `tests/Support/ReglaDeContrasenaTest.php`.

**Contrato:** `ReglaDeContrasena::nist(): Illuminate\Validation\Rules\Password` =
`Password::min($minimo)->max($maximo)` y, con `hibp`, `->uncompromised($umbral)`. Sin reglas de composición. Ninguna
clave de config acepta una URL: el host es el de `NotPwnedVerifier` de Laravel.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Support\ReglaDeContrasena;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Validator;

function sufijo(string $clave): array { $h = strtoupper(sha1($clave)); return [substr($h, 0, 5), substr($h, 5)]; }

it('rechaza una contraseña filtrada consultando solo el prefijo', function () {
    [$prefijo, $resto] = sufijo('contrasena-filtrada-123');
    Http::fake(["api.pwnedpasswords.com/range/{$prefijo}" => Http::response("{$resto}:42\r\n0000000000000000000000000000000000A:1", 200)]);
    $v = Validator::make(['p' => 'contrasena-filtrada-123'], ['p' => [ReglaDeContrasena::nist()]]);
    expect($v->fails())->toBeTrue();
    Http::assertSent(fn ($r) => str_ends_with($r->url(), "/range/{$prefijo}") && ! str_contains($r->url(), $resto));
});

it('acepta una contraseña larga no filtrada', function () {
    Http::fake(['api.pwnedpasswords.com/*' => Http::response('', 200)]);
    expect(Validator::make(['p' => 'una frase larga que nadie uso'], ['p' => [ReglaDeContrasena::nist()]])->fails())->toBeFalse();
});

it('exige 15 caracteres y como máximo 64', function () {
    Http::fake(['api.pwnedpasswords.com/*' => Http::response('', 200)]);
    expect(Validator::make(['p' => str_repeat('a', 14)], ['p' => [ReglaDeContrasena::nist()]])->fails())->toBeTrue()
        ->and(Validator::make(['p' => str_repeat('a', 65)], ['p' => [ReglaDeContrasena::nist()]])->fails())->toBeTrue();
});

it('con hibp apagado no sale a la red', function () {
    config(['acceso.contrasena.hibp' => false]);
    Http::fake();
    Validator::make(['p' => 'contrasena-filtrada-123'], ['p' => [ReglaDeContrasena::nist()]])->fails();
    Http::assertNothingSent();
});
```
**Verificación:** `bash $S/verificar.sh acceso-sesiones-sudo-avisos 5 '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest tests/Support/ReglaDeContrasenaTest.php'` → 4 passed.

## Tarea 6: documentación, candado y cierre

**Archivos:** `README.md` (secciones «Topes de sesión», «Modo sudo», «Sesiones y dispositivos» con el driver
`hefesto-database` y la advertencia de que el driver `database` de Laravel guarda la IP completa, «Aviso de ingreso
nuevo», «Contraseñas y HIBP» con la declaración de tratamiento con proveedor externo bajo la Ley 19.628 vigente; la
21.719 entra el 15-oct-2027), `CHANGELOG.md` (0.4.0, cambio de default `duracion_maxima_horas` 0 → 12 marcado como
incompatible), `src/Candados/CandadosDeAcceso.php` (método nuevo `laVidaDeLaSesionCubreLaInactividad()`: falla si
`config('session.lifetime') < inactividad_minutos`).
**Verificación final:**
- `bash $S/verificar.sh acceso-sesiones-sudo-avisos final '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/pest'` → verde.
- `bash $S/verificar.sh acceso-sesiones-sudo-avisos final '~/bin/carga-segura acceso-sesiones-sudo-avisos -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh acceso-sesiones-sudo-avisos final './vendor/bin/pint --test'` → ok.
- `bash $S/verificar.sh acceso-sesiones-sudo-avisos final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh acceso-sesiones-sudo-avisos final '! grep -rnE "#[0-9a-fA-F]{3,8}\b|rgb\(|font-family:\s*[^v]" resources/views/livewire/sesiones-activas.blade.php resources/views/livewire/confirmar-sudo.blade.php resources/views/no-fui-yo.blade.php'` → sin coincidencias.
- UI: capturas escritorio y móvil, claro y oscuro, foco por teclado y `Esc` en el modal (chrome-devtools), adjuntas en `verificacion.txt` como rutas.

## Al sellar, construir y revisar (reglas de César, 1-dic noche: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`)

- **Zona sensible (auth y datos personales): la crítica previa al sellado la hace Copilot**, con
  `COPILOT_CUENTA=buguenocesar92` y `copilot-worker` sobre una copia de este plan y de los archivos que cita en un
  directorio temporal (comando exacto en el archivo de reglas). La crítica y su veredicto (`CRITICA: SIN_OBJECIONES` u
  `OBJECIONES`) se anotan aquí abajo; con objeciones se corrige y se vuelve a criticar. Opus de solo lectura solo si
  Copilot falla.
- **Construcción:** primero `bash $S/minimax-construye.sh acceso-sesiones-sudo-avisos` (envuelto en el envoltorio de carga de la sesión
  que construya). Si falla, se reporta el mensaje exacto al coordinador y solo entonces sonnet o haiku headless. Nunca fable.
- **Revisión:** `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar acceso-sesiones-sudo-avisos`.
- Un solo trabajo pesado a la vez; nada nuevo con carga de 1 min > 40; sin `nice`/`ionice`.
- PR a develop de a uno, sin tags, sin `--delete-branch`; las pantallas paran antes de main.

### Crítica de Copilot

(pendiente: se corre al sellar)

## Antes de `revisar` (arquitecto)

`grep -nE 'docker|inspect|_PASSWORD'` sobre el diff contra la base, los logs del constructor y `verificacion.txt`. Si
aparece algo, no se revisa: se reporta al coordinador.

## Fuera de alcance

Geolocalización por IP, riesgo adaptativo (ACC-W18), cookies de dispositivo contra el bloqueo dirigido (ACC-W08),
recuperación asistida (ACC-W04), passkey como factor primario, `ConfirmaIdentidad` con passkey (la trae mfa después),
el reingreso por inactividad de cuentas con MFA (carril `mfa-aal-reautenticacion`).

PLAN_LISTO
