# Plan `auth-auditoria-arcop` (acceso): eventos de autenticación, rastro con IP truncada, retención 12/24 y ARCOP (acceso 0.4.0)

Spec: `docs/superpowers/specs/2026-12-01-auth-auditoria-arcop-design.md` (la misma copia está en el worktree de mfa).
Origen: carril 15 de `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` (ACC-W02, ACC-W19 y los
eventos de ACC-W01). Worktree `~/ai-worktrees/hefesto-auth-auditoria-arcop`, rama `feature/auth-auditoria-arcop`.
El plan gemelo de mfa vive en `~/ai-worktrees/hefesto-auth-auditoria-arcop-mfa` con el mismo slug.

## Prerrequisitos (NO sellar ni construir antes)

1. acceso 0.3.0 (`acceso-022`, y antes la 0.2.1) fusionada en `origin/develop`.
2. Pausa de carga terminada (PR #407 de seguridad-graneros).
3. Coordinar con el carril 11 `acceso-eventos-csp-a11y`: **este carril absorbe los eventos de ACC-W01**; el carril 11
   queda con W09, W10, W11 y W17. Si el 11 ya se construyó con eventos, este plan se ajusta a sus nombres antes de sellar.
4. Rebase sobre `origin/develop` y revalidar: `Filament\Ingresar::authenticate()` y `reservarIntento()`,
   `CierraLaSesion::cerrar()`, `Livewire\VerificarMfa::verificar()`, `Support\PrefijoDeRed`, `TestCase`.

## Valores (definitivos, decisión de César del 1-dic)

Rastro completo 12 meses; agregado y seudonimizado hasta 24; después, borrado. IP siempre truncada (/24 IPv4, /48 IPv6)
o HMAC con sal; nunca completa. Olvido de cuenta = **seudonimizar** (decisión de César, 1-dic): se borran los datos
personales (nombre, correo, teléfono, red y agente ya truncados) y queda un seudónimo estable
`hash_hmac('sha256', cuenta_tipo.'|'.cuenta_id, config('app.key'))`, nunca el id crudo; la cuenta no se borra, para
que las facturas y la auditoría que la ley obliga a guardar sigan enlazadas.

## Restricciones del constructor

- **Prohibido docker** y toda inspección de contenedores o procesos ajenos.
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores; prohibido leer `.env`.
- **Prohibido editar `verificacion.txt` a mano.**
- **Motor de pruebas fijo:** Pest 4 sobre Testbench con SQLite en memoria (`./vendor/bin/pest`).
- Todo lo pesado por `~/bin/carga-segura auth-auditoria-arcop -- …`; prohibido subir o exportar `CARGA_MAX_*`.
- Commits en español con `git -c core.fsmonitor=false commit --only -- <rutas>`, sin atribución a IA. Sin `stash`,
  sin push. No tocar este plan, la spec ni los tests de aceptación. No tocar `~/.claude/skills/**`.
- **No reflotar** `src/Auditoria/RegistroDeAccesos.php` de la rama `plan/hefesto-laravel-acceso` (guarda la IP completa).

## Diagnóstico

1. acceso no emite eventos: ni `Lockout` (`Ingresar.php:166-176` en 0.2.0; `reservarIntento` en 0.3.0), ni ingreso, ni
   cierre (`CierraLaSesion.php:19-26`), ni segundo factor (`VerificarMfa.php:93-182` solo dispara `mfa-fallido` al
   navegador).
2. No hay rastro ni retención (`grep activity|activitylog src composer.json` sin resultados en develop).
3. `PrefijoDeRed::de()` (`Support/PrefijoDeRed.php:23-36`) devuelve `v4:a.b.c`, pensado para comparar, no para
   mostrar ni guardar con la notación `/24`.
4. Datos personales de autenticación sin export ni supresión: cookie `correo_recordado` 90 días
   (`config/acceso.php:62-65`), `two_factor_code`/`expires_at`, prefijo de red en sesión.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Eventos de Laravel con un suscriptor es el mecanismo del framework
  (Observer ya provisto por `Illuminate\Events`), no un patrón nuevo; el resto son una tabla, un comando y un servicio.

## Tarea 1: IP truncada y eventos de dominio

**Archivos:** `src/Support/IpTruncada.php`, `src/Eventos/{IngresoExitoso,IngresoFallido,CuentaBloqueada,SesionCerrada,SegundoFactorSuperado,SegundoFactorFallido}.php`,
`src/Support/ContextoDeAcceso.php` (arma `red` y `agente` desde el request), `src/Filament/Ingresar.php`,
`src/Http/Middleware/CierraLaSesion.php`, `src/Livewire/VerificarMfa.php`, `src/Listeners/SalidaDeLaCuenta.php`
(escucha `Illuminate\Auth\Events\Logout` → `SesionCerrada(motivo: 'salida')`), provider,
`tests/Eventos/EventosDeAccesoTest.php`, `tests/Support/IpTruncadaTest.php`.

**Contratos exactos:**
```php
final class IpTruncada {
    public static function de(?string $ip): string; // '190.22.141.0/24', '2800:150:a01::/48', 'sin-red' si null o inválida
}
// Todos los eventos: final readonly class, use Dispatchable;
// IngresoExitoso(?Authenticatable $cuenta, string $red, string $agente, ?string $panel = null)
// IngresoFallido(string $cuentaHuella, string $red, string $agente)   // cuentaHuella = hash_hmac('sha256', mb_strtolower(trim($correo)), config('app.key'))
// CuentaBloqueada(string $cuentaHuella, string $red, string $agente, string $llave) // llave: 'cuenta'|'origen'
// SesionCerrada(?Authenticatable $cuenta, string $motivo, string $red, string $agente) // motivo ∈ salida|tope|inactividad|red|recordada|revocada
// SegundoFactorSuperado(Authenticatable $cuenta, string $metodo, string $red, string $agente)
// SegundoFactorFallido(Authenticatable $cuenta, string $metodo, string $red, string $agente)
```
`agente` = familia del navegador si existe `Support\FamiliaDeAgente` (carril de sesiones); en este carril, una versión
mínima propia: primer token conocido de `['Edg','Firefox','Chrome','Safari']` + `' en '` + SO, máx 48 caracteres.
`CuentaBloqueada` además dispara `new Illuminate\Auth\Events\Lockout(request())`. `CierraLaSesion::cerrar()` recibe un
tercer parámetro opcional `string $motivo = 'revocada'`; los llamadores existentes pasan el suyo (`tope`, `red`, `recordada`).

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Eventos\{CuentaBloqueada, IngresoExitoso, IngresoFallido, SesionCerrada};
use Hefesto\Acceso\Filament\Ingresar;
use Hefesto\Acceso\Support\IpTruncada;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Auth\Events\Lockout;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Hash;
use function Pest\Livewire\livewire;

it('trunca IPv4 a /24 e IPv6 a /48', function () {
    expect(IpTruncada::de('190.22.141.77'))->toBe('190.22.141.0/24')
        ->and(IpTruncada::de('2800:150:a01:7:1::9'))->toBe('2800:150:a01::/48')
        ->and(IpTruncada::de(null))->toBe('sin-red')
        ->and(IpTruncada::de('no-es-ip'))->toBe('sin-red');
});

it('emite IngresoExitoso con la red truncada', function () {
    Event::fake([IngresoExitoso::class]);
    config(['acceso.mfa.activa' => false]);
    $u = Usuario::factory()->create(['password' => Hash::make('clave-larga-de-prueba')]);
    $this->withServerVariables(['REMOTE_ADDR' => '190.22.141.77']);
    livewire(Ingresar::class)->fillForm(['email' => $u->email, 'password' => 'clave-larga-de-prueba'])->call('authenticate');
    Event::assertDispatched(IngresoExitoso::class, fn ($e) => $e->cuenta->is($u) && $e->red === '190.22.141.0/24');
});

it('emite IngresoFallido con huella y nunca el correo', function () {
    Event::fake([IngresoFallido::class]);
    livewire(Ingresar::class)->fillForm(['email' => 'Alguien@Ejemplo.cl', 'password' => 'mala'])->call('authenticate');
    Event::assertDispatched(IngresoFallido::class, function ($e) {
        return $e->cuentaHuella === hash_hmac('sha256', 'alguien@ejemplo.cl', config('app.key'))
            && ! str_contains(serialize($e), 'jemplo');
    });
});

it('al bloquear emite CuentaBloqueada y el Lockout de Laravel', function () {
    Event::fake([CuentaBloqueada::class, Lockout::class]);
    config(['acceso.intentos.limitar' => true, 'acceso.intentos.por_cuenta' => 2]);
    foreach (range(1, 3) as $i) {
        livewire(Ingresar::class)->fillForm(['email' => 'x@ejemplo.cl', 'password' => 'mala'])->call('authenticate');
    }
    Event::assertDispatched(CuentaBloqueada::class);
    Event::assertDispatched(Lockout::class);
});

it('salir emite SesionCerrada con motivo salida', function () {
    Event::fake([SesionCerrada::class]);
    $u = Usuario::factory()->create();
    $this->actingAs($u);
    auth()->logout();
    Event::assertDispatched(SesionCerrada::class, fn ($e) => $e->motivo === 'salida');
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 1 '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/pest tests/Eventos/EventosDeAccesoTest.php tests/Support/IpTruncadaTest.php'` → 5 passed (el de IP puede ir en cualquiera de los dos).

## Tarea 2: rastro persistente con lista blanca

**Archivos:** migración `crear_acceso_rastro` (`id`, `cuenta_tipo` string nullable, `cuenta_id` string nullable,
`cuenta_seudonimo` char(64) nullable, `evento` string(48), `red` string(64), `agente` string(48), `contexto` json
nullable, `ocurrido_en` timestamp indexado; índice `(cuenta_tipo, cuenta_id)`), `src/Models/EntradaDeRastro.php`,
`src/Listeners/RegistrarEnRastro.php` (suscriptor de los seis eventos y de los del carril de sesiones si existen las
clases), `src/Support/RedParaRastro.php` (aplica `rastro.ip`), config `rastro => ['activo' => true, 'ip' =>
env('ACCESO_RASTRO_IP', 'truncada'), 'sal' => env('ACCESO_RASTRO_SAL'), 'meses_completo' => 12, 'meses_agregado' => 24,
'programar' => true]` (sin llave de olvido: el comportamiento es fijo), provider (si `ip = hash` y la sal está vacía →
`RuntimeException('ACCESO_RASTRO_SAL es obligatoria con acceso.rastro.ip=hash')` al arrancar),
`tests/Rastro/RastroTest.php`.

**Reglas:** `contexto` solo admite las llaves `motivo`, `metodo`, `panel`, `intentos`, `llave`; cualquier otra se
descarta. `ip = hash` → `red = hash_hmac('sha256', IpTruncada::de($ip), $sal)` (se trunca antes del HMAC para que el
hash tampoco identifique un equipo). `cuenta_id` se guarda como string (`getAuthIdentifier()`), `cuenta_tipo` con
`getMorphClass()` si es un `Model`.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Eventos\{IngresoExitoso, IngresoFallido};
use Hefesto\Acceso\Models\EntradaDeRastro;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;

it('guarda un ingreso con red truncada y sin la IP completa', function () {
    $u = Usuario::factory()->create();
    event(new IngresoExitoso($u, '190.22.141.0/24', 'Chrome en Linux', 'admin'));
    $fila = EntradaDeRastro::sole();
    expect($fila->evento)->toBe('ingreso_exitoso')->and($fila->red)->toBe('190.22.141.0/24')
        ->and($fila->cuenta_id)->toBe((string) $u->getAuthIdentifier());
    expect(json_encode(DB::table('acceso_rastro')->get()))->not->toContain('190.22.141.77');
});

it('un fallido guarda la huella como seudónimo y nada del correo', function () {
    event(new IngresoFallido(hash_hmac('sha256', 'a@b.cl', config('app.key')), '200.104.7.0/24', 'Firefox en Windows'));
    $fila = EntradaDeRastro::sole();
    expect($fila->cuenta_id)->toBeNull()->and($fila->cuenta_seudonimo)->toHaveLength(64)
        ->and(json_encode($fila->toArray()))->not->toContain('a@b.cl');
});

it('en modo hash guarda un HMAC distinto por red', function () {
    config(['acceso.rastro.ip' => 'hash', 'acceso.rastro.sal' => str_repeat('s', 32)]);
    $u = Usuario::factory()->create();
    event(new IngresoExitoso($u, '190.22.141.0/24', 'Chrome en Linux'));
    event(new IngresoExitoso($u, '190.22.142.0/24', 'Chrome en Linux'));
    $redes = EntradaDeRastro::pluck('red')->all();
    expect($redes[0])->toMatch('/^[0-9a-f]{64}$/')->and($redes[0])->not->toBe($redes[1]);
});

it('descarta llaves fuera de la lista blanca', function () {
    $u = Usuario::factory()->create();
    app(\Hefesto\Acceso\Listeners\RegistrarEnRastro::class)->registrar('prueba', $u, '1.2.3.0/24', 'x', ['motivo' => 'tope', 'password' => 'secreto', 'token' => 't']);
    expect(EntradaDeRastro::sole()->contexto)->toBe(['motivo' => 'tope']);
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 2 '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/pest tests/Rastro/RastroTest.php'` → 4 passed.

## Tarea 3: retención 12/24 con agregación y borrado programados

**Archivos:** migración `crear_acceso_rastro_agregado` (`id`, `mes` char(7) `AAAA-MM`, `evento` string(48),
`cuenta_seudonimo` char(64) nullable, `cantidad` unsignedInteger; único `(mes, evento, cuenta_seudonimo)`),
`src/Console/DepurarRastro.php` (firma `acceso:rastro-depurar {--simular}`), provider (registra el comando y, si
`rastro.programar`, `callAfterResolving(Schedule::class, fn ($s) => $s->command('acceso:rastro-depurar')->dailyAt('03:20')->onOneServer()->withoutOverlapping())`),
`tests/Rastro/DepurarRastroTest.php`.

**Reglas:** filas con `ocurrido_en < now()->subMonths(12)` → agrupar por mes/evento/seudónimo
(`cuenta_seudonimo` = el existente o `Seudonimo::de(tipo, id)` = `hash_hmac('sha256', tipo.'|'.id, config('app.key'))`), sumar con `upsert` incrementando
`cantidad`, y borrar las filas, en lotes de 1000 dentro de una transacción por lote. Agregados con `mes <` el mes de hace
24 → borrar. `--simular` imprime cuántas filas tocaría y no cambia nada. Ni `red` ni `agente` pasan al agregado.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Models\EntradaDeRastro;
use Illuminate\Support\Facades\DB;

function entrada(string $evento, \Carbon\CarbonInterface $cuando, ?string $id = '7'): void {
    EntradaDeRastro::create(['cuenta_tipo' => 'usuario', 'cuenta_id' => $id, 'evento' => $evento, 'red' => '1.2.3.0/24', 'agente' => 'x', 'ocurrido_en' => $cuando]);
}

it('agrega y borra lo de más de 12 meses y conserva lo reciente', function () {
    $this->freezeTime();
    entrada('ingreso_exitoso', now()->subMonths(13));
    entrada('ingreso_exitoso', now()->subMonths(13)->addDay());
    entrada('ingreso_exitoso', now()->subMonths(2));
    $this->artisan('acceso:rastro-depurar')->assertSuccessful();
    expect(EntradaDeRastro::count())->toBe(1);
    $ag = DB::table('acceso_rastro_agregado')->sole();
    expect($ag->cantidad)->toBe(2)->and($ag->cuenta_seudonimo)->toHaveLength(64)
        ->and(property_exists($ag, 'red'))->toBeFalse();
});

it('borra los agregados de más de 24 meses', function () {
    $this->freezeTime();
    DB::table('acceso_rastro_agregado')->insert(['mes' => now()->subMonths(25)->format('Y-m'), 'evento' => 'ingreso_exitoso', 'cuenta_seudonimo' => str_repeat('a', 64), 'cantidad' => 3]);
    DB::table('acceso_rastro_agregado')->insert(['mes' => now()->subMonths(23)->format('Y-m'), 'evento' => 'ingreso_exitoso', 'cuenta_seudonimo' => str_repeat('b', 64), 'cantidad' => 1]);
    $this->artisan('acceso:rastro-depurar')->assertSuccessful();
    expect(DB::table('acceso_rastro_agregado')->count())->toBe(1);
});

it('es idempotente y simular no cambia nada', function () {
    $this->freezeTime();
    entrada('ingreso_fallido', now()->subMonths(14), null);
    $this->artisan('acceso:rastro-depurar --simular')->assertSuccessful();
    expect(EntradaDeRastro::count())->toBe(1);
    $this->artisan('acceso:rastro-depurar')->assertSuccessful();
    $this->artisan('acceso:rastro-depurar')->assertSuccessful();
    expect(DB::table('acceso_rastro_agregado')->sum('cantidad'))->toBe(1);
});

it('queda programado a diario', function () {
    $eventos = collect(app(\Illuminate\Console\Scheduling\Schedule::class)->events())->map->command->implode(' ');
    expect($eventos)->toContain('acceso:rastro-depurar');
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 3 '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/pest tests/Rastro/DepurarRastroTest.php'` → 4 passed.

## Tarea 4: exportar y olvidar (ARCOP); olvidar = seudonimizar (decisión de César, 1-dic)

**Archivos:** `src/Contratos/ExportaDatosPersonales.php`, `src/Contratos/SeAnonimiza.php`, `src/Support/Seudonimo.php`,
`src/Support/DatosDeAcceso.php` (enlazado al contrato), `src/Console/ExportarDatos.php` (`acceso:exportar {modelo} {id}`),
`src/Console/OlvidarDatos.php` (`acceso:olvidar {modelo} {id} {--confirmar}`), eventos `DatosExportados`,
`DatosSuprimidos` (van al rastro con el seudónimo), `tests/Fixtures/migrations/*_crear_facturas_de_prueba.php`
(tabla `facturas` con `user_id` FK a `users` y `total`, solo para tests), `tests/Arcop/DatosDeAccesoTest.php`.

**Contratos exactos:**
```php
interface ExportaDatosPersonales {
    /** @return array{rastro: list<array<string,mixed>>, sesiones: list<array<string,mixed>>, dispositivos: list<array<string,mixed>>, cookies: list<array<string,mixed>>} */
    public function exportar(Authenticatable $cuenta): array;
    public function suprimir(Authenticatable $cuenta): string; // devuelve el seudónimo
}
interface SeAnonimiza { public function anonimizarDatosPersonales(string $seudonimo): void; }
final class Seudonimo { public static function de(string $tipo, string|int $id): string; public static function deCuenta(Authenticatable $c): string; }
```
**`suprimir` (en una transacción):**
1. `$s = Seudonimo::deCuenta($cuenta)` (`cuenta_tipo` = `getMorphClass()` si es `Model`, si no la clase).
2. Rastro de la cuenta: `cuenta_tipo = null`, `cuenta_id = null`, `cuenta_seudonimo = $s`, `red = ''`, `agente = ''`;
   `contexto` sin cambios (su lista blanca no admite datos personales). Los agregados ya usan el mismo seudónimo.
3. Borra las filas de `sessions` (con `user_id`) y de `acceso_dispositivos_conocidos` de la cuenta si existen las tablas,
   y la cookie `correo_recordado` en la respuesta si hay request.
4. Datos personales de la cuenta: si el modelo implementa `SeAnonimiza`, llama a `anonimizarDatosPersonales($s)`; si no,
   sobre las columnas que existan: `name` → `'Cuenta anonimizada'`, `email` → `substr($s, 0, 24).'@anonimo.invalid'`,
   `phone`/`telefono` → null, `password` → `Hash::make(Str::random(64))`, `remember_token`, `two_factor_code`,
   `two_factor_expires_at` → null. **La fila de la cuenta no se borra**, para que las facturas y otras FK sigan enlazadas.
5. Emite `DatosSuprimidos($s)`, que deja una fila en el rastro solo con el seudónimo.

`exportar`: `sesiones` y `dispositivos` solo si existen las tablas; nunca `payload`, ids de sesión, huellas ni tokens.
`{modelo}` debe existir e implementar `Authenticatable`; si no, error sin ejecutar nada.

**Test (escrito primero):**
```php
<?php
use Hefesto\Acceso\Contratos\ExportaDatosPersonales;
use Hefesto\Acceso\Eventos\{IngresoExitoso, SesionCerrada};
use Hefesto\Acceso\Models\EntradaDeRastro;
use Hefesto\Acceso\Support\Seudonimo;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

function conHistoria(): Usuario {
    $u = Usuario::factory()->create(['name' => 'Rosa Fuentes Pérez', 'email' => 'rosa.fuentes@ejemplo.cl']);
    event(new IngresoExitoso($u, '190.22.141.0/24', 'Chrome en Linux'));
    event(new SesionCerrada($u, 'salida', '190.22.141.0/24', 'Chrome en Linux'));
    if (! Schema::hasTable('sessions')) {
        Schema::create('sessions', function ($t) { $t->string('id')->primary(); $t->foreignId('user_id')->nullable()->index(); $t->string('ip_address', 45)->nullable(); $t->text('user_agent')->nullable(); $t->longText('payload'); $t->integer('last_activity')->index(); });
    }
    DB::table('sessions')->insert(['id' => 's-rosa', 'user_id' => $u->id, 'ip_address' => '190.22.141.0/24', 'user_agent' => 'Chrome en Linux', 'payload' => 'rosa.fuentes@ejemplo.cl', 'last_activity' => now()->getTimestamp()]);
    return $u;
}

it('exporta solo el rastro de la cuenta pedida', function () {
    $a = Usuario::factory()->create();
    $b = Usuario::factory()->create();
    event(new IngresoExitoso($a, '1.2.3.0/24', 'Chrome en Linux'));
    event(new IngresoExitoso($b, '4.5.6.0/24', 'Firefox en Windows'));
    $datos = app(ExportaDatosPersonales::class)->exportar($a);
    expect($datos['rastro'])->toHaveCount(1)->and(json_encode($datos))->not->toContain('4.5.6.0');
});

it('olvidar sin confirmar no toca nada', function () {
    $u = conHistoria();
    $this->artisan('acceso:olvidar', ['modelo' => Usuario::class, 'id' => $u->id])->assertFailed();
    expect(EntradaDeRastro::whereNotNull('cuenta_id')->count())->toBe(2)->and($u->fresh()->email)->toBe('rosa.fuentes@ejemplo.cl');
});

it('tras olvidar, ninguna fila de auditoría ni de sesión contiene el correo ni el nombre', function () {
    $u = conHistoria();
    $this->artisan('acceso:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    $volcado = json_encode([DB::table('acceso_rastro')->get(), DB::table('acceso_rastro_agregado')->get(), DB::table('sessions')->get()]);
    expect($volcado)->not->toContain('rosa.fuentes@ejemplo.cl')->not->toContain('Rosa Fuentes')->not->toContain('190.22.141')
        ->and(DB::table('sessions')->where('user_id', $u->id)->count())->toBe(0)
        ->and($u->fresh()->email)->toEndWith('@anonimo.invalid')
        ->and($u->fresh()->name)->toBe('Cuenta anonimizada');
});

it('los eventos de la cuenta siguen agrupados bajo el mismo seudónimo, que no es el id crudo', function () {
    $u = conHistoria();
    $esperado = Seudonimo::deCuenta($u);
    $this->artisan('acceso:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    $seudonimos = EntradaDeRastro::whereIn('evento', ['ingreso_exitoso', 'sesion_cerrada'])->pluck('cuenta_seudonimo')->unique()->values()->all();
    expect($seudonimos)->toBe([$esperado])
        ->and($esperado)->toMatch('/^[0-9a-f]{64}$/')
        ->and($esperado)->not->toContain((string) $u->id)
        ->and(EntradaDeRastro::whereNotNull('cuenta_id')->count())->toBe(0);
});

it('las facturas siguen enlazadas a la cuenta', function () {
    $u = conHistoria();
    DB::table('facturas')->insert(['user_id' => $u->id, 'total' => 11900]);
    $this->artisan('acceso:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    expect(DB::table('facturas')->where('user_id', $u->id)->count())->toBe(1)
        ->and(Usuario::find($u->id))->not->toBeNull();
});

it('rechaza un modelo que no es Authenticatable', function () {
    $this->artisan('acceso:exportar', ['modelo' => \stdClass::class, 'id' => 1])->assertFailed();
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 4 '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/pest tests/Arcop/DatosDeAccesoTest.php'` → 6 passed.

## Tarea 5: documentación y cierre

**Archivos:** `README.md` (sección «Rastro de autenticación y ARCOP»: eventos, qué se guarda y qué no, retención 12/24
decidida por César, modo `hash` y su sal, comandos; «hoy rige la Ley 19.628; la 21.719 entra en vigencia el 15-oct-2027»),
`CHANGELOG.md` (0.4.0; `CierraLaSesion::cerrar()` con tercer parámetro opcional, compatible).
**Verificación final:**
- `bash $S/verificar.sh auth-auditoria-arcop final '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/pest'` → verde.
- `bash $S/verificar.sh auth-auditoria-arcop final '~/bin/carga-segura auth-auditoria-arcop -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh auth-auditoria-arcop final './vendor/bin/pint --test'` → ok.
- `bash $S/verificar.sh auth-auditoria-arcop final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh auth-auditoria-arcop final '! grep -rnE "request\(\)->ip\(\)|->ip\(\)" src | grep -v IpTruncada | grep -v PrefijoDeRed | grep -v ContextoDeAcceso'` → sin coincidencias (ninguna IP cruda fuera de los truncadores).
- `bash $S/verificar.sh auth-auditoria-arcop final '! grep -rniE "21\.719[^\n]*(ya rige|vigente)" README.md CHANGELOG.md src'` → sin coincidencias.

## Al sellar, construir y revisar (reglas de César, 1-dic noche: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`)

- **Zona sensible (auth y datos personales): la crítica previa al sellado la hace Copilot**, con
  `COPILOT_CUENTA=buguenocesar92` y `copilot-worker` sobre una copia de este plan y de los archivos que cita en un
  directorio temporal (comando exacto en el archivo de reglas). La crítica y su veredicto (`CRITICA: SIN_OBJECIONES` u
  `OBJECIONES`) se anotan aquí abajo; con objeciones se corrige y se vuelve a criticar. Opus de solo lectura solo si
  Copilot falla.
- **Construcción:** primero `bash $S/minimax-construye.sh auth-auditoria-arcop` (envuelto en el envoltorio de carga de la sesión
  que construya). Si falla, se reporta el mensaje exacto al coordinador y solo entonces sonnet o haiku headless. Nunca fable.
- **Revisión:** `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar auth-auditoria-arcop`.
- Un solo trabajo pesado a la vez; nada nuevo con carga de 1 min > 40; sin `nice`/`ionice`.
- PR a develop de a uno, sin tags, sin `--delete-branch`; las pantallas paran antes de main.

### Crítica de Copilot

(pendiente: se corre al sellar)

## Antes de `revisar` (arquitecto)

`grep -nE 'docker|inspect|_PASSWORD'` sobre el diff contra la base, los logs del constructor y `verificacion.txt`. Si
aparece algo, no se revisa: se reporta al coordinador.

## Fuera de alcance

Streaming a SIEM, panel ARCOP (lo da cada sistema con el contrato), alertas por patrones, la parte de mfa (plan gemelo),
sesiones, sudo y avisos (carril `acceso-sesiones-sudo-avisos`).

PLAN_LISTO
