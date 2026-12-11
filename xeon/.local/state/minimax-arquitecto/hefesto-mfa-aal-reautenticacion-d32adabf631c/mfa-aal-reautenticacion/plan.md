# Plan `mfa-aal-reautenticacion`: marca con fecha y nivel, reingreso por inactividad, step-up por acción, nivel por rol y correo restringido (mfa 0.3.1)

Spec: `docs/superpowers/specs/2026-12-01-mfa-aal-reautenticacion-design.md`. Origen: carril 14 de
`~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` (MFA-W02, MFA-W03, MFA-W04).
Worktree `~/ai-worktrees/hefesto-mfa-aal-reautenticacion`, rama `feature/mfa-aal-reautenticacion`.

## Prerrequisitos (NO sellar ni construir antes)

1. La 0.3.0 de hefesto-laravel-mfa (`mfa-canales` → `mfa-recuperacion-64bits` → `mfa-totp-passkeys` →
   `mfa-dueno-polimorfico` → `mfa-canales-debiles` → `mfa-ui-metodos`) está fusionada en `origin/develop`.
2. La pausa de carga terminó (PR #407 de seguridad-graneros fusionado).
3. El arquitecto rebasa esta rama sobre `origin/develop` y **revalida cada nombre** citado abajo contra el código
   publicado: `Support\MarcaDeVerificacion` (`CLAVE`, `CLAVE_METODO`, `marcar`, `estaVerificada`, `metodo`),
   `Http\Middleware\ExigirSegundoFactor`, `Livewire\VerificarMfa`, `Support\SelectorDeMetodos`
   (`disponibles`, `tieneMetodoFuerte`, `FUERTES`), `Contratos\PoliticaDeMfa`, `Support\PoliticaMfa`,
   `Support\DuenoDeCredencial::clave`, ruta `hefesto-mfa.verify`, config `canales.email`. Si alguno cambió, se
   corrige el plan antes de sellar (no durante la construcción).

## Valores (definitivos, decisión de César del 1-dic, salvo los marcados)

`reautenticacion.inactividad_minutos` 60 · `reautenticacion.total_horas` 12 · `reautenticacion.factores_de_reingreso`
`['contrasena','passkey']` · `step_up.acciones` = `exportar_pii`, `cambiar_mfa` (incluye passkeys), `gestionar_tokens`,
`cambiar_pago`, 900 s cada una · `obligatorio.roles` `['dueno','administrador','facturacion']`.
`obligatorio.nivel_minimo` `aal2` también es definitivo (César aprobó AAL2 por rol). Correo restringido, **definitivo
(César, 1-dic)**: con TOTP o passkey el correo deja de ser factor de ingreso y queda solo como recuperación y avisos.
Es comportamiento fijo, sin opción de config.

## Restricciones del constructor

- **Prohibido docker** y toda inspección de contenedores o procesos ajenos (`docker`, `docker inspect`, `ps e`,
  `/proc/<pid>/environ`).
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores, y prohibido leer `.env`.
- **Prohibido editar `verificacion.txt` a mano**: solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** Pest 4 sobre Testbench con SQLite en memoria (`./vendor/bin/pest`). Ni PHPUnit directo ni
  otro motor, ni MariaDB.
- Todo lo pesado por `~/bin/carga-segura mfa-aal-reautenticacion -- …`; prohibido subir o exportar `CARGA_MAX_*`.
- Commits en español con `git -c core.fsmonitor=false commit --only -- <rutas>`, sin atribución a IA. Sin `stash`,
  sin push. No tocar este plan, la spec ni los tests de aceptación escritos aquí (si uno es imposible, `bloqueo.md`).
- No tocar `~/.claude/skills/**` ni scripts del arnés.

## Diagnóstico

1. `MarcaDeVerificacion` (0.3.0, en el worktree de canales `src/Support/MarcaDeVerificacion.php:20-43`) guarda la cuenta y
   `['cuenta','metodo']`, **sin fecha**; la spec 0.3.0 lo reconoce (línea 82) y lo difiere a 0.3.1.
2. `StepUp` (`src/Support/StepUp.php:27-36`) solo cubre el ingreso con dos canales; no hay step-up por acción ni
   middleware con antigüedad.
3. `Contratos\PoliticaDeMfa` (`metodosPermitidos`, `metodoMinimo`) no tiene noción de nivel ni de rol; `fuerza()` vale
   3/2/1/0 (`Metodos/Passkey.php:45`, `Totp.php:26`, `Email.php:21`, `Recuperacion.php:49`).
4. `SelectorDeMetodos::disponibles()` ofrece `email` aunque `tieneMetodoFuerte()` sea true (`FUERTES =
   ['passkey','totp']`, `SelectorDeMetodos.php:19`). NIST 800-63B-4 §3.1.3: el correo no es fuera de banda válido.
5. `VerificarMfa` usa `session()->regenerate()` sin `true` (`VerificarMfa.php:729`); la 0.3.0 lo corrige (4.1). Este
   plan exige `regenerate(true)` en el reingreso y el step-up.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** `PoliticaPorRol` es una implementación más de un contrato que ya
  existe (Strategy ya presente en 0.3.0, no se introduce); el resto es estado con fecha y dos middleware. No hay tres
  variantes nuevas ni acoplamiento probado que lo justifique.

## Tarea 1: nivel de garantía y marca con fechas

**Archivos:** `src/Support/Nivel.php` (nuevo), `src/Support/MarcaDeVerificacion.php`, `config/hefesto-mfa.php`,
`tests/Unit/MarcaConFechaTest.php` (nuevo).

**Contratos exactos:**
```php
enum Nivel: string {
    case Basico = 'basico'; case Aal2 = 'aal2'; case ResistentePhishing = 'resistente_phishing';
    public static function deMetodo(string $metodo): self; // passkey→ResistentePhishing, totp→Aal2, resto→Basico
    public function alcanza(self $minimo): bool;            // orden Basico < Aal2 < ResistentePhishing
}
// MarcaDeVerificacion (se conservan CLAVE, CLAVE_METODO, marcar, estaVerificada, metodo):
public static function marcar(?string $metodo): void;   // guarda además nivel, verificado_en, actividad_en (now()->getTimestamp())
public static function nivel(): ?Nivel;
public static function verificadoEn(): ?int;
public static function actividadEn(): ?int;
public static function tocar(): void;                   // actualiza actividad_en solo si pasaron ≥60 s
public static function sesion(Authenticatable $u, string $metodo, int $verificadoEn, ?int $actividadEn = null): array; // para withSession() en tests
```
La cuenta se guarda con `DuenoDeCredencial::clave($u)` y cada lectura comprueba que coincide con la cuenta autenticada
(si no, la marca no vale). Config nueva: `reautenticacion => ['inactividad_minutos' => (int) env('MFA_INACTIVIDAD_MINUTOS', 60), 'total_horas' => (int) env('MFA_TOTAL_HORAS', 12), 'factores_de_reingreso' => ['contrasena', 'passkey']]`.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\Nivel;
use Hefesto\Mfa\Tests\Fixtures\Usuario;

it('ordena los niveles', function () {
    expect(Nivel::deMetodo('passkey'))->toBe(Nivel::ResistentePhishing)
        ->and(Nivel::deMetodo('totp'))->toBe(Nivel::Aal2)
        ->and(Nivel::deMetodo('email'))->toBe(Nivel::Basico)
        ->and(Nivel::deMetodo('whatsapp'))->toBe(Nivel::Basico)
        ->and(Nivel::Aal2->alcanza(Nivel::Basico))->toBeTrue()
        ->and(Nivel::Aal2->alcanza(Nivel::ResistentePhishing))->toBeFalse();
});

it('guarda nivel y fechas del servidor al marcar', function () {
    $this->freezeTime();
    $this->actingAs(Usuario::factory()->create());
    MarcaDeVerificacion::marcar('totp');
    expect(MarcaDeVerificacion::nivel())->toBe(Nivel::Aal2)
        ->and(MarcaDeVerificacion::verificadoEn())->toBe(now()->getTimestamp())
        ->and(MarcaDeVerificacion::actividadEn())->toBe(now()->getTimestamp());
});

it('tocar no reescribe antes de 60 segundos', function () {
    $this->freezeTime();
    $this->actingAs(Usuario::factory()->create());
    MarcaDeVerificacion::marcar('email');
    $inicio = now()->getTimestamp();
    $this->travel(30)->seconds();
    MarcaDeVerificacion::tocar();
    expect(MarcaDeVerificacion::actividadEn())->toBe($inicio);
    $this->travel(31)->seconds();
    MarcaDeVerificacion::tocar();
    expect(MarcaDeVerificacion::actividadEn())->toBe($inicio + 61);
});

it('la marca de otra cuenta no vale', function () {
    $a = Usuario::factory()->create();
    $b = Usuario::factory()->create();
    session(MarcaDeVerificacion::sesion($a, 'totp', now()->getTimestamp()));
    $this->actingAs($b);
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(MarcaDeVerificacion::nivel())->toBeNull();
});
```
**Verificación:** `bash $S/verificar.sh mfa-aal-reautenticacion 1 '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest tests/Unit/MarcaConFechaTest.php'` → 4 passed.
**Aceptación:** la suite completa sigue verde (los tests de 0.3.0 que leen la marca se adaptan solo en la forma del
valor, sin debilitar aserciones).

## Tarea 2: reingreso con un factor por inactividad y tope total

**Archivos:** `src/Http/Middleware/ExigirSegundoFactor.php`, `src/Livewire/VerificarMfa.php`,
`resources/views/verificar-mfa.blade.php`, `src/Support/PoliticaMfa.php` (método `esObligatorio`),
`tests/Feature/ReingresoPorInactividadTest.php` (nuevo).

**Comportamiento:**
- `ExigirSegundoFactor`, con la marca válida: si `obligatorio` para la cuenta (Tarea 4 lo amplía; en esta tarea, si
  `PoliticaDeMfa::metodoMinimo($u) !== null` o la cuenta tiene un rol de `obligatorio.roles`) y
  `now - actividadEn > inactividad_minutos*60` → `session()->put('hefesto-mfa.reingreso', true)` y
  `redirect()->guest(route('hefesto-mfa.verify', ['reingreso' => 1]))`. Si `now - verificadoEn > total_horas*3600`
  (cualquier cuenta con marca) → `session()->forget([MarcaDeVerificacion::CLAVE, MarcaDeVerificacion::CLAVE_METODO])` y
  redirect a verificar sin `reingreso` (segundo factor completo). Si nada vence, `MarcaDeVerificacion::tocar()`.
- `VerificarMfa` en modo reingreso (solo si la sesión tiene `hefesto-mfa.reingreso`; el query string solo no basta)
  muestra «Confirma que eres tú» con campo `contrasena` (`autocomplete="current-password"`) y, si la cuenta tiene
  passkey, el botón de passkey existente. Método `reingresar(string $contrasena)`: limitador
  `hefesto-mfa.reingreso:{DuenoDeCredencial::clave}` 5 por 900 s; comprobar con
  `Hash::check($contrasena, $u->getAuthPassword())` (no con `Auth::guard()->validate`, que asume la columna `email`); éxito →
  `session()->regenerate(true)`, `forget('hefesto-mfa.reingreso')`, `MarcaDeVerificacion::marcar(MarcaDeVerificacion::metodo())`
  (reinicia los dos plazos), redirect a `url.intended`. Error → `addError('contrasena', 'La contraseña no coincide.')`.
- Vista solo con `x-hefesto::*` y `var(--hf-*)`, sin hex ni `<style>` propio.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\UsuarioConRoles;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Route;
use function Pest\Livewire\livewire;

beforeEach(function () {
    Route::middleware(['web', 'auth', 'hefesto-mfa'])->get('/panel-prueba', fn () => 'ok');
});

function admin(): UsuarioConRoles {
    return UsuarioConRoles::factory()->create(['password' => Hash::make('correcta-larga-123'), 'roles_mfa' => ['administrador']]);
}

it('pide reingreso tras 61 minutos sin actividad a un administrador', function () {
    $this->freezeTime();
    $u = admin();
    $hace = now()->subMinutes(61)->getTimestamp();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', $hace, $hace))
        ->get('/panel-prueba')->assertRedirect(route('hefesto-mfa.verify', ['reingreso' => 1]));
});

it('no pide reingreso a los 59 minutos', function () {
    $this->freezeTime();
    $u = admin();
    $hace = now()->subMinutes(59)->getTimestamp();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', $hace, $hace))
        ->get('/panel-prueba')->assertOk();
});

it('una cuenta sin MFA obligatorio no tiene reingreso por inactividad', function () {
    $this->freezeTime();
    $u = UsuarioConRoles::factory()->create(['roles_mfa' => []]);
    $hace = now()->subMinutes(200)->getTimestamp();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'email', $hace, $hace))
        ->get('/panel-prueba')->assertOk();
});

it('pasadas 12 horas exige el segundo factor completo', function () {
    $this->freezeTime();
    $u = admin();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->subHours(12)->subSecond()->getTimestamp(), now()->getTimestamp()))
        ->get('/panel-prueba')->assertRedirect(route('hefesto-mfa.verify'));
    expect(session()->has(MarcaDeVerificacion::CLAVE))->toBeFalse();
});

it('la contraseña correcta reinicia los plazos y regenera la sesión', function () {
    $this->freezeTime();
    $u = admin();
    $hace = now()->subMinutes(61)->getTimestamp();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', $hace, $hace) + ['hefesto-mfa.reingreso' => true]);
    $antes = session()->getId();
    livewire(VerificarMfa::class)->call('reingresar', 'correcta-larga-123')->assertHasNoErrors();
    expect(session()->getId())->not->toBe($antes)
        ->and(MarcaDeVerificacion::verificadoEn())->toBe(now()->getTimestamp())
        ->and(session()->has('hefesto-mfa.reingreso'))->toBeFalse();
});

it('la contraseña errada marca el campo y no reinicia', function () {
    $this->freezeTime();
    $u = admin();
    $hace = now()->subMinutes(61)->getTimestamp();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', $hace, $hace) + ['hefesto-mfa.reingreso' => true]);
    livewire(VerificarMfa::class)->call('reingresar', 'otra')->assertHasErrors(['contrasena']);
    expect(MarcaDeVerificacion::verificadoEn())->toBe($hace);
});

it('sin la bandera de sesión el modo reingreso no se activa por query string', function () {
    $u = admin();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->getTimestamp()));
    livewire(VerificarMfa::class, ['reingreso' => 1])->call('reingresar', 'correcta-larga-123')->assertForbidden();
});
```
Fixture nueva `tests/Fixtures/UsuarioConRoles.php`: extiende `Usuario`, columna `roles_mfa` (json, cast `array`) en una
migración de fixtures, implementa `Contratos\TieneRolesMfa` (Tarea 4 crea el contrato; en esta tarea el constructor puede
crearlo ya con `rolesMfa(): array`).
**Verificación:** `bash $S/verificar.sh mfa-aal-reautenticacion 2 '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest tests/Feature/ReingresoPorInactividadTest.php'` → 7 passed.

## Tarea 3: step-up por acción sensible

**Archivos:** `src/Http/Middleware/ExigirMfaReciente.php` (nuevo, alias `hefesto-mfa.reciente`),
`src/Support/MfaReciente.php` (nuevo), `src/HefestoMfaServiceProvider.php` (alias), `config/hefesto-mfa.php`,
`tests/Feature/StepUpPorAccionTest.php` (nuevo).

**Contratos exactos:**
```php
// config: 'step_up' => [... lo de 0.3.0 ..., 'acciones' => ['exportar_pii' => 900, 'cambiar_mfa' => 900, 'gestionar_tokens' => 900, 'cambiar_pago' => 900]]
final class MfaReciente {
    public static function segundosPara(string $accionOSegundos): int; // nombre de acción → config; número → int; acción desconocida → InvalidArgumentException
    public static function vigente(string $accionOSegundos): bool;    // marca válida, now - verificadoEn ≤ segundos, y nivel ≥ Aal2 si SelectorDeMetodos::tieneMetodoFuerte
    public static function exigir(string $accion): void;              // si !vigente: guarda url.intended = url()->previous() del mismo host, session('hefesto-mfa.step-up-accion', $accion), y lanza HttpResponseException con redirect a hefesto-mfa.verify
}
```
El middleware usa `redirect()->guest(route('hefesto-mfa.verify', ['motivo' => 'accion']))`. Al verificar en ese modo,
`VerificarMfa` no ofrece `email` si la cuenta tiene factor fuerte y regenera con `regenerate(true)`.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\MfaReciente;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Route;

beforeEach(function () {
    Route::middleware(['web', 'auth', 'hefesto-mfa', 'hefesto-mfa.reciente:exportar_pii'])->get('/exportar', fn () => 'ok');
});

it('deja pasar una verificación de hace 14 minutos', function () {
    $this->freezeTime();
    $u = Usuario::factory()->create();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->subMinutes(14)->getTimestamp(), now()->getTimestamp()))
        ->get('/exportar')->assertOk();
});

it('exige verificar de nuevo pasados 15 minutos', function () {
    $this->freezeTime();
    $u = Usuario::factory()->create();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->subMinutes(16)->getTimestamp(), now()->getTimestamp()))
        ->get('/exportar')->assertRedirect(route('hefesto-mfa.verify', ['motivo' => 'accion']));
    expect(session('url.intended'))->toEndWith('/exportar');
});

it('conoce las cuatro acciones de César', function () {
    foreach (['exportar_pii', 'cambiar_mfa', 'gestionar_tokens', 'cambiar_pago'] as $accion) {
        expect(MfaReciente::segundosPara($accion))->toBe(900);
    }
    expect(fn () => MfaReciente::segundosPara('inventada'))->toThrow(InvalidArgumentException::class);
});

it('exigir lanza la redirección dentro de una acción', function () {
    $this->freezeTime();
    $u = Usuario::factory()->create();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->subHour()->getTimestamp(), now()->getTimestamp()));
    expect(fn () => MfaReciente::exigir('cambiar_mfa'))->toThrow(Illuminate\Http\Exceptions\HttpResponseException::class);
});
```
**Verificación:** `bash $S/verificar.sh mfa-aal-reautenticacion 3 '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest tests/Feature/StepUpPorAccionTest.php'` → 4 passed.

## Tarea 4: AAL2 obligatorio por rol (decisión de César, 1-dic) y nivel por ruta

**Decisión:** dueño, administrador y facturación quedan **obligados a activar el segundo factor (TOTP o passkey) en su
próximo ingreso**: sin uno de esos dos registrado no entran a nada más que a la pantalla de enrolamiento
(`hefesto-mfa.metodos`, la de 0.3.0). Al resto se le **ofrece** sin obligar.

**Archivos:** `src/Contratos/TieneRolesMfa.php` (si no lo creó la Tarea 2), `src/Support/PoliticaPorRol.php` (nuevo,
`implements PoliticaDeMfa`, envuelve la política por omisión), `src/Http/Middleware/ExigirSegundoFactor.php`
(rama de enrolamiento obligatorio y oferta), `src/Http/Middleware/ExigirNivelMfa.php` (nuevo, alias
`hefesto-mfa.nivel`), provider (enlaza `PoliticaPorRol` como `PoliticaDeMfa` cuando `obligatorio.roles` no está vacío),
`config/hefesto-mfa.php` (`obligatorio => ['roles' => ['dueno','administrador','facturacion'], 'nivel_minimo' => 'aal2',
'ruta_enrolamiento' => 'hefesto-mfa.metodos']`), `tests/Feature/PoliticaPorRolTest.php` (nuevo).

**Reglas:**
- Roles de la cuenta = `TieneRolesMfa::rolesMfa()` si lo implementa; si no, `hasAnyRole($roles)` si existe el método
  (spatie); si no, ninguno.
- Con rol obligatorio: `PoliticaPorRol::esObligatorio($u)` true, `metodoMinimo()` = `totp`, `metodosPermitidos()` sin
  `email`, `telegram` ni `whatsapp` (sí `recuperacion`).
- `ExigirSegundoFactor`, **antes** de exigir la verificación: si `esObligatorio($u)` y la cuenta no tiene `totp` ni
  `passkey` registrado (`SelectorDeMetodos::tieneMetodoFuerte`), toda petición que no sea a la ruta de enrolamiento,
  a sus subrutas (`hefesto-mfa.metodos*`, `hefesto-mfa.passkey.register*`) ni a la salida responde: GET/HEAD no-JSON →
  `302` a `route('hefesto-mfa.metodos')` con `session('hefesto-mfa.enrolamiento-obligatorio', true)`; cualquier otra
  (POST, PUT, DELETE, JSON, Livewire) → `403`. La pantalla de enrolamiento muestra el aviso «Tu rol exige activar un
  segundo factor (app autenticadora o llave de acceso) para continuar» con `x-hefesto::alert`.
- Rol no obligatorio sin factor fuerte: pasa normal y, si la oferta no se descartó, `session()->flash('hefesto-mfa.oferta',
  true)` (si 0.3.0 ya tiene un mecanismo de oferta con `ofrecer_respaldo`/`mfa_respaldo_ofrecido_en`, se reutiliza y se
  expone con esa misma bandera de sesión; el test no cambia).
- `hefesto-mfa.nivel:{nivel}` → 403 si `MarcaDeVerificacion::nivel()` no alcanza el nivel.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Contratos\PoliticaDeMfa;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\UsuarioConRoles;
use Illuminate\Support\Facades\Route;

beforeEach(function () {
    Route::middleware(['web', 'auth', 'hefesto-mfa'])->group(function () {
        Route::get('/panel-prueba', fn () => 'ok');
        Route::get('/reportes-prueba', fn () => 'ok');
        Route::post('/accion-prueba', fn () => 'ok');
        Route::get('/api-prueba', fn () => response()->json(['ok' => true]));
    });
});

dataset('roles obligados', ['dueno', 'administrador', 'facturacion']);

it('la política exige aal2 al rol obligado', function (string $rol) {
    $u = UsuarioConRoles::factory()->create(['roles_mfa' => [$rol]]);
    $politica = app(PoliticaDeMfa::class);
    expect($politica->metodoMinimo($u))->toBe('totp')
        ->and($politica->metodosPermitidos($u))->not->toContain('email');
})->with('roles obligados');

it('el rol obligado sin TOTP ni passkey va al enrolamiento', function (string $rol) {
    $u = UsuarioConRoles::factory()->create(['roles_mfa' => [$rol]]);
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'email', now()->getTimestamp()))
        ->get('/panel-prueba')->assertRedirect(route('hefesto-mfa.metodos'));
})->with('roles obligados');

it('el rol obligado no llega a ninguna otra ruta', function (string $rol) {
    $u = UsuarioConRoles::factory()->create(['roles_mfa' => [$rol]]);
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'email', now()->getTimestamp()));
    $this->get('/reportes-prueba')->assertStatus(302);
    $this->post('/accion-prueba')->assertStatus(403);
    $this->getJson('/api-prueba')->assertStatus(403);
    $this->get(route('hefesto-mfa.metodos'))->assertOk()->assertSee('Tu rol exige activar un segundo factor');
})->with('roles obligados');

it('el rol obligado con TOTP entra normal', function (string $rol) {
    $u = UsuarioConRoles::factory()->conTotp()->create(['roles_mfa' => [$rol]]);
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->getTimestamp()))
        ->get('/panel-prueba')->assertOk();
})->with('roles obligados');

it('un rol no obligado entra normal y ve la oferta', function () {
    $u = UsuarioConRoles::factory()->create(['roles_mfa' => ['vendedor']]);
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'email', now()->getTimestamp()))
        ->get('/panel-prueba')->assertOk()->assertSessionHas('hefesto-mfa.oferta', true);
    expect(app(PoliticaDeMfa::class)->metodoMinimo($u))->toBe(config('hefesto-mfa.metodo_minimo'));
});

it('la ruta resistente a phishing rechaza TOTP y acepta passkey', function () {
    Route::middleware(['web', 'auth', 'hefesto-mfa', 'hefesto-mfa.nivel:resistente_phishing'])->get('/critico', fn () => 'ok');
    $u = UsuarioConRoles::factory()->conTotp()->conPasskey()->create(['roles_mfa' => []]);
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'totp', now()->getTimestamp()))->get('/critico')->assertForbidden();
    $this->actingAs($u)->withSession(MarcaDeVerificacion::sesion($u, 'passkey', now()->getTimestamp()))->get('/critico')->assertOk();
});
```
Estados de factory `conTotp()` y `conPasskey()`: si 0.3.0 no los trae, el constructor los agrega a la factory de
fixtures sin cambiar estos tests.
**Verificación:** `bash $S/verificar.sh mfa-aal-reautenticacion 4 '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest tests/Feature/PoliticaPorRolTest.php'` → 14 passed.

## Tarea 5: con factor fuerte, el correo deja de ser factor de ingreso (decisión de César, 1-dic; fijo)

**Decisión:** si la cuenta tiene `totp` o `passkey` registrado, el correo **no** es factor de ingreso ni de step-up:
queda solo para recuperación (el flujo con espera de 24 h y avisos es del carril `auth-recuperacion-asistida`) y para
avisos. **Sin opción de configuración**: no se agrega `canales.email.solo_sin_factor_fuerte` ni ninguna otra llave.

**Archivos:** `src/Support/SelectorDeMetodos.php` (`disponibles()` y `elegir()` excluyen `email` cuando
`tieneMetodoFuerte($u)`), `src/Metodos/Email.php` (defensa en profundidad: `verificar()` devuelve false y la emisión del
código no ocurre si la cuenta tiene factor fuerte, aunque alguien llame directo al método o mande el POST a mano),
`src/Livewire/VerificarMfa.php` (si se pide `email` con factor fuerte: `addError('metodo', 'Tu cuenta usa un factor más
seguro; el correo solo sirve para recuperar el acceso.')`, sin enviar nada), `tests/Feature/CorreoRestringidoTest.php` (nuevo).

**Test (escrito primero).** Los nombres de las llamadas Livewire (`elegir`, `enviarCodigo`, `verificar`, propiedad
`codigo`) son los previstos para 0.3.0; si la API publicada usa otros, el constructor **solo** cambia esos nombres de
llamada para que apunten a los equivalentes públicos, sin tocar ninguna aserción.
```php
<?php
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Email;
use Hefesto\Mfa\Notifications\CodigoDeAcceso;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\SelectorDeMetodos;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;
use function Pest\Livewire\livewire;

it('con TOTP el selector no ofrece correo', function () {
    $ids = collect(app(SelectorDeMetodos::class)->disponibles(Usuario::factory()->conTotp()->create()))->map->id()->all();
    expect($ids)->toContain('totp')->not->toContain('email');
});

it('una cuenta con factor fuerte que intenta el desafío por correo es rechazada y no recibe código', function () {
    Notification::fake();
    $u = Usuario::factory()->conTotp()->create();
    $this->actingAs($u);
    livewire(VerificarMfa::class)
        ->call('elegir', 'email')->assertHasErrors(['metodo'])
        ->call('enviarCodigo')->assertHasErrors(['metodo'])
        ->set('codigo', '123456')->call('verificar')->assertNoRedirect();
    Notification::assertNothingSent();
    Notification::assertNotSentTo($u, CodigoDeAcceso::class);
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('el método de correo no verifica ni emite para una cuenta con passkey aunque se llame directo', function () {
    Notification::fake();
    $u = Usuario::factory()->conPasskey()->create();
    expect(app(Email::class)->verificar($u, '123456'))->toBeFalse();
    Notification::assertNothingSent();
});

it('contraprueba: una cuenta solo con correo entra por correo', function () {
    Notification::fake();
    $u = Usuario::factory()->create();
    $this->actingAs($u);
    $c = livewire(VerificarMfa::class)->call('elegir', 'email')->assertHasNoErrors()->call('enviarCodigo')->assertHasNoErrors();
    $codigo = null;
    Notification::assertSentTo($u, CodigoDeAcceso::class, function ($n) use (&$codigo) { $codigo = $n->codigo; return true; });
    $c->set('codigo', $codigo)->call('verificar')->assertRedirect();
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});
```
Si la notificación de 0.3.0 no expone el código como `$codigo`, el constructor lee el código con el mecanismo de prueba
que use la suite de 0.3.0 (por ejemplo `show_code` en testing), sin debilitar la aserción de ingreso.
**Verificación:** `bash $S/verificar.sh mfa-aal-reautenticacion 5 '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest tests/Feature/CorreoRestringidoTest.php'` → 4 passed.
**Aceptación:** `grep -rn "solo_sin_factor_fuerte" src config` sin resultados.

## Tarea 6: documentación y cierre

**Archivos:** `README.md` (sección «Reautenticación y step-up»: claves, valores de César, cómo proteger una acción de
Filament con `MfaReciente::exigir('exportar_pii')`, y que `session.lifetime` debe ser ≥ la inactividad), `CHANGELOG.md`
(0.3.1). Sin afirmar que la Ley 21.719 «ya rige»: hoy rige la 19.628.
**Verificación final:**
- `bash $S/verificar.sh mfa-aal-reautenticacion final '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/pest'` → todo verde.
- `bash $S/verificar.sh mfa-aal-reautenticacion final '~/bin/carga-segura mfa-aal-reautenticacion -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores (nivel 8).
- `bash $S/verificar.sh mfa-aal-reautenticacion final './vendor/bin/pint --test'` → ok.
- `bash $S/verificar.sh mfa-aal-reautenticacion final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'` → salida 0.
- `bash $S/verificar.sh mfa-aal-reautenticacion final '! grep -rnE "21\.719[^\n]*(ya rige|vigente)" README.md CHANGELOG.md src resources'` → sin coincidencias.

## Al sellar, construir y revisar (reglas de César, 1-dic noche: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`)

- **Zona sensible (auth y datos personales): la crítica previa al sellado la hace Copilot**, con
  `COPILOT_CUENTA=buguenocesar92` y `copilot-worker` sobre una copia de este plan y de los archivos que cita en un
  directorio temporal (comando exacto en el archivo de reglas). La crítica y su veredicto (`CRITICA: SIN_OBJECIONES` u
  `OBJECIONES`) se anotan aquí abajo; con objeciones se corrige y se vuelve a criticar. Opus de solo lectura solo si
  Copilot falla.
- **Construcción:** primero `bash $S/minimax-construye.sh mfa-aal-reautenticacion` (envuelto en el envoltorio de carga de la sesión
  que construya). Si falla, se reporta el mensaje exacto al coordinador y solo entonces sonnet o haiku headless. Nunca fable.
- **Revisión:** `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar mfa-aal-reautenticacion`.
- Un solo trabajo pesado a la vez; nada nuevo con carga de 1 min > 40; sin `nice`/`ionice`.
- PR a develop de a uno, sin tags, sin `--delete-branch`; las pantallas paran antes de main.

### Crítica de Copilot

(pendiente: se corre al sellar)

## Antes de `revisar` (arquitecto)

`grep -nE 'docker|inspect|_PASSWORD'` sobre el diff contra la base, los logs del constructor y `verificacion.txt`. Si
aparece algo, no se revisa: se reporta al coordinador.

## Fuera de alcance

AAL3 y attestation (MFA-W05), enrolamiento con gracia (MFA-W06), recuperación asistida (MFA-W07), el modo sudo y la
lista de sesiones (carril `acceso-sesiones-sudo-avisos`), política por organización, portar a muni.

PLAN_LISTO
