# Plan: la sesión de una cuenta recién borrada recibe 410 `account_deleted` en `/me`

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-api-410`, rama `feature/claude-account-deleted-410`, base `origin/develop` 6ea5f7e.

**Zona sensible: sí** (borrado de cuenta, autenticación, datos de salud en el dispositivo; Ley 21.719). No lo construye MiniMax: lo construye Codex o sonnet, y la construcción la confirma Gemini o Claude (la crítica del plan es de Copilot, que es GPT: Codex no puede confirmar).

**Para qué:** es la dependencia de `pr10-copilot-cambios` (PWA `calify-fit`, decisión de dev-8e del 9-dic). Ahí, el teléfono solo borra sus datos cifrados con confirmación explícita del servidor: un 2xx del `DELETE /api/v1/me`, o un 404/410 `account_deleted`. Si se pierde la respuesta del `DELETE`, el reintento hoy recibe 401, igual que una sesión vencida, y la PWA no puede distinguirlos. Este plan le da a **esa sesión, y solo a esa**, una respuesta inequívoca durante 30 días.

## Diagnóstico

- La PWA se autentica con la cookie de sesión de Laravel (`config/session.php:21`, driver `database`; en pruebas `array`, `phpunit.xml:37`). No hay tokens Bearer de paciente: los únicos son los de servicio Headless (`app/Models/HeadlessApiToken.php`).
- `AccountController::destroy` (`app/Http/Controllers/Api/V1/AccountController.php:136-220`) cierra la sesión (`:154-163`: `logout`, `invalidate`, `regenerateToken`), borra la cuenta y sus sesiones (`:182`) y responde `ApiResponse::ok(null)` (`:219`). Si esa respuesta no llega, el navegador nunca recibe la cookie nueva y vuelve con el **id de sesión anterior**. Ese id ya no tiene datos en el almacén: Laravel lo conserva como id, pero con una sesión vacía y un token CSRF nuevo.
- Por eso, hoy:
  - `GET /me` (`routes/api.php:143`, nombre `calify.me`) falla en `auth:sanctum` y responde 401, igual que una sesión vencida de una cuenta viva;
  - `DELETE /me` (`:146`, nombre `calify.me.destroy`) ni siquiera llega a la autenticación: `statefulApi()` (`bootstrap/app.php:150`) corre antes la validación CSRF de Sanctum, que es `VerifyPwaCsrfToken` (`config/sanctum.php:52`), y su `abort(419)` (`app/Http/Middleware/VerifyPwaCsrfToken.php:36-39`) salta porque el `X-XSRF-TOKEN` que manda la PWA ya no coincide con el de la sesión vaciada.
- Los nombres de ruta llevan el prefijo `calify.` del grupo (`routes/api.php:120`).
- **El gateway limita el alcance del 410 en `/me`.** En producción la PWA llega por el gateway, que para `/me` exige la clave de sesión v2 del navegador. Esa clave dura `calify.gateway.session_ttl` (900 s por omisión, máximo 24 h, `app/Support/Seguridad/SesionDelGateway.php:34,61-66`) y emitir otra exige estar autenticado (`app/Http/Controllers/Api/V1/GatewaySessionController.php`), cosa que una cuenta borrada ya no puede. Pasado ese plazo, el gateway rechaza `/me` antes de que llegue a la API. Solo las rutas de `HEFESTO_GW_UNSIGNED_ROUTES` (`docker-compose.endurecido.yml:215`) pasan sin esa clave, y siguen exigiendo la firma del gateway hacia la API. Esa lista está fijada por `tests/Feature/GatewayDeCalifyEnElComposeTest.php:76-87`, `tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php:91-97` (`rutasCalifySinSesion()`, `:31-51`) y `tests/Feature/DocumentacionDelGatewayDeCalifyTest.php:38-46` (cada ruta nombrada en `README-despliegue.md:557-570`).
- `bootstrap/app.php:180-188` (`withExceptions`) solo engancha Sentry: no hay ningún `render` propio para `AuthenticationException`.
- `ApiResponse::error($code, $message, $status)` (`app/Support/ApiResponse.php:27-35`) arma `{success:false, data:null, message, code}`.
- Huellas HMAC con `app.key`: es el patrón del repo (`app/Support/Seguridad/LimiteDeAccesoDePacientes.php:112-116`).
- Tareas programadas: `routes/console.php` (`Schedule::command(...)->dailyAt(...)`, `:23-28`).
- En pruebas, `getJson`/`deleteJson` solo mandan cookies con `withCredentials()` (`vendor/laravel/framework/src/Illuminate/Foundation/Testing/Concerns/MakesHttpRequests.php:749`). `TestResponse::getCookie()` descifra la cookie y le quita el prefijo (`vendor/laravel/framework/src/Illuminate/Testing/TestResponse.php:609-631`).

## Decisiones del arquitecto

- **Lápidas de ids de sesión, no de la cuenta.** Al borrar, se guarda `hash_hmac('sha256', 'lapida-de-cuenta|'.<id de sesión>, app.key)` por **cada sesión activa de la cuenta** (decisión de César del 9-dic, Tarea 2: los otros dispositivos también se limpian), no solo por la que pidió el borrado. Nunca se guarda el id de la cuenta ni el correo.
- **Sin enumeración.** El id de sesión es un valor aleatorio de 40 caracteres que solo tenía ese navegador: nadie puede preguntar por un correo o un id cualquiera. El inicio de sesión de una cuenta borrada sigue respondiendo lo mismo que el de un correo que nunca existió (prueba).
- **Es un dato pseudonimizado (Ley 21.719), no un dato anónimo.** La huella identifica una sesión que fue de una persona.
  - Finalidad única: responder 410 a esa sesión.
  - Nadie la lee fuera de `LapidaDeCuenta`; no sale en exportaciones, logs ni Sentry.
  - Retención **en la base activa**: 30 días, y una purga física diaria (`calify:purgar-lapidas`, programada) la borra a más tardar un día después del vencimiento. Además, cada borrado de cuenta purga las vencidas.
  - **Respaldos: la tabla NO entra.** `account_deletion_tombstones` se excluye del volcado de `backup:run` (`exclude_tables` del volcado de cada conexión de `backup.backup.source.databases`, `config/backup.php:66-94`), así que ninguna huella vive en un respaldo y la retención total es la de la base activa (≤ 31 días). Perderlas en una restauración falla del lado seguro: esa sesión recibe 401 en vez de 410 y la PWA no borra nada (regla de dev-8e); el dispositivo conserva la marca y la persona puede borrar los datos a mano.
  - **Restauración:** como la tabla no está en el respaldo, una restauración no trae huellas viejas; si la base se recrea, la tabla queda vacía (falla del lado seguro, como arriba).
- **Dónde responde 410: solo en `calify.me` y `calify.me.destroy`, y solo para una sesión sin usuario autenticado que tenga lápida vigente.**
  - `GET /me`: un `render` de `AuthenticationException` en `bootstrap/app.php`.
  - `DELETE /me`: en `VerifyPwaCsrfToken`, justo antes del `abort(419)`. Ahí la petición no tiene usuario (la sesión se vació) y el 410 no cambia nada en el servidor, así que saltarse el CSRF en ese único caso no abre ningún vector: cualquier borrado autenticado sigue exigiendo el token.
  - Las demás rutas, y cualquier otra sesión, siguen respondiendo el 401 o el 419 de hoy.
- **Ruta propia para los 30 días: `GET /api/v1/account/deletion-status`** (nombre `calify.account.deletion-status`), pública en el gateway (`public GET /api/v1/account/deletion-status` en `HEFESTO_GW_UNSIGNED_ROUTES`), sin `auth:sanctum` ni `calify.gateway-session`, con `throttle:20,1,calify-deletion-status` y `sin-cache`. Responde 410 `account_deleted` si la cookie de sesión tiene lápida vigente; en cualquier otro caso, 401 `{success:false,data:null,message:'No autenticado.',code:'unauthenticated'}`. No revela nada de nadie más: solo mira la cookie del propio navegador. Es GET: sin CSRF ni efectos.
- `GET /me` y `DELETE /me` también responden 410, pero en producción solo mientras la clave de sesión del gateway del navegador siga vigente (≤ `session_ttl`). **La promesa de 30 días es de `/account/deletion-status`**; la PWA confirma ahí (el plan `pr10-copilot-cambios` lo usa antes del login).
- Respuesta: `ApiResponse::error('account_deleted', 'La cuenta fue eliminada.', 410)`.
- **Ventana de `max(30 días, session.lifetime)`** (`LapidaDeCuenta::DIAS = 30`, `LapidaDeCuenta::vence()`, Tarea 2): ninguna sesión activa al borrar sobrevive a su lápida. Pasado ese plazo, 401.
- **Rotación de `app.key`:** la consulta prueba la clave actual y las de `app.previous_keys`. Quien rote la clave tiene que dejar la anterior en `APP_PREVIOUS_KEYS` al menos 30 días (la misma condición que ya exige la cookie de sesión cifrada); se anota en el docblock y en `docs/CAMBIOS-DE-CONTRATO-PWA.md`.
- La lápida se escribe **dentro** de la transacción del borrado: si el borrado se deshace, no queda lápida (prueba con un fallo provocado después del registro).
- Tabla `account_deletion_tombstones`, fuera del prefijo `calify_`: no tiene columna de titular con la que aplicarle la RLS por titular. Su acceso se limita a `LapidaDeCuenta`.

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos: solo valores de prueba inventados.

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree: lo enlazó el arquitecto desde `calify-hc-api`, con `composer.lock` idéntico. No se instala ni se cambia nada en `vendor/`. Antes del código, leer `.ai/rules/index.md` y las reglas que cubran `bootstrap/`, `database/migrations/`, `app/Http/Controllers/` y `tests/**` (al menos `.ai/rules/tests.md` y `.ai/rules/configuracion.md`). Octane: nada de estado en propiedades estáticas mutables.

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez. Cada línea es una llamada aparte con el mismo `<N>`:

- **Rojos:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh account-deleted-410 <N> --rojo '<la línea>'`.
- **Verificaciones:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh account-deleted-410 <N> '<la línea>'`.
- **Verificación final:** la registra el arquitecto.

`carga-segura` va dentro de `verificar.sh`, nunca en su lugar.

Reglas:
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Orden: (a) crear la prueba; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Los archivos nuevos se agregan con `git add -- <rutas nuevas>` antes del commit.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`: mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: es una tabla, una clase con cinco métodos estáticos, un comando de purga, un `render` de excepción y una guarda en el middleware CSRF, como los demás del repo.

## Tarea 1: lápida de 30 días para la sesión con que se borró la cuenta

**Prueba de aceptación** (crear `tests/Feature/Calify/CuentaBorradaResponde410Test.php`, literal):

```php
<?php

use App\Models\User;
use App\Support\Calify\LapidaDeCuenta;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Schema;

uses(RefreshDatabase::class);

const CUERPO_CUENTA_BORRADA_410 = ['success' => false, 'data' => null, 'message' => 'La cuenta fue eliminada.', 'code' => 'account_deleted'];

function cookieDeLaSesion410(): string
{
    return (string) config('session.cookie');
}

/** Petición de la PWA con la cookie de sesión `$id` y el token CSRF `$token`, sin usuario precargado en el guard. */
function navegador410(mixed $test, string $id, string $token): mixed
{
    auth()->forgetGuards();

    return $test->withCredentials()
        ->withCookie(cookieDeLaSesion410(), $id)
        ->withHeaders(array_merge(pwa(), ['X-XSRF-TOKEN' => $token]));
}

/**
 * Abre una sesión real por la pila stateful de la PWA (GET /csrf, POST /auth/login, GET /csrf)
 * y devuelve [id de sesión, token CSRF vigente]. Comprueba que esa cookie autentica GET /me.
 *
 * @return array{0: string, 1: string}
 */
function entrarPorLaPwa410(mixed $test, string $email, string $password): array
{
    auth()->forgetGuards();
    $inicio = $test->withCredentials()->withHeaders(pwa())->getJson('/api/v1/csrf')->assertOk();
    $id = (string) $inicio->getCookie(cookieDeLaSesion410())?->getValue();
    $token = (string) $inicio->json('data.token');
    expect($id)->not->toBe('')->and($token)->not->toBe('');

    $login = navegador410($test, $id, $token)->postJson('/api/v1/auth/login', ['email' => $email, 'password' => $password])->assertOk();
    $id = (string) ($login->getCookie(cookieDeLaSesion410())?->getValue() ?? $id);

    $token = (string) navegador410($test, $id, $token)->getJson('/api/v1/csrf')->assertOk()->json('data.token');
    navegador410($test, $id, $token)->getJson('/api/v1/me')->assertOk();

    return [$id, $token];
}

/** Borra la cuenta con la sesión real y devuelve [id de sesión, token CSRF] tal como los tenía el navegador ANTES del borrado. */
function borrarPorLaPwa410(mixed $test, string $email, string $password): array
{
    [$id, $token] = entrarPorLaPwa410($test, $email, $password);
    navegador410($test, $id, $token)->deleteJson('/api/v1/me', ['password' => $password])->assertOk();

    return [$id, $token];
}

beforeEach(function () {
    Notification::fake();
    $this->travelTo(Carbon::parse('2026-12-10 12:00:00', config('app.timezone')));
    $this->ana = User::factory()->create(['email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);
    $this->beto = User::factory()->create(['email' => 'beto@example.com', 'password' => Hash::make('contraseña-larga-2')]);
});

it('tras borrar la cuenta, esa misma sesión recibe 410 account_deleted en GET /me y en DELETE /me con el token CSRF viejo', function () {
    [$id, $tokenViejo] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    expect(DB::table('account_deletion_tombstones')->pluck('token_hash')->all())->toBe([LapidaDeCuenta::huella($id)]);

    navegador410($this, $id, $tokenViejo)->getJson('/api/v1/me')
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
    navegador410($this, $id, $tokenViejo)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
});

it('una sesión vencida de una cuenta viva sigue recibiendo 401 en GET /me, y su DELETE el 419 de hoy', function () {
    borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    [$idBeto, $tokenBeto] = entrarPorLaPwa410($this, 'beto@example.com', 'contraseña-larga-2');

    // Vence la sesión de Beto en el servidor: el navegador conserva su cookie y su token.
    app('session')->driver()->getHandler()->destroy($idBeto);

    navegador410($this, $idBeto, $tokenBeto)->getJson('/api/v1/me')->assertStatus(401);
    navegador410($this, $idBeto, $tokenBeto)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-2'])->assertStatus(419);
    expect(User::query()->whereKey($this->beto->id)->exists())->toBeTrue();
});

it('una sesión desconocida recibe 401 en GET /me y 419 en DELETE /me', function () {
    borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    $desconocida = 'NadieSesion00000000000000000000000000003';

    navegador410($this, $desconocida, 'token-cualquiera')->getJson('/api/v1/me')->assertStatus(401);
    navegador410($this, $desconocida, 'token-cualquiera')->deleteJson('/api/v1/me', ['password' => 'x'])->assertStatus(419);
});

it('el 410 dura 30 días: un minuto antes todavía responde, pasado el plazo vuelve el 401', function () {
    [$id, $token] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    $this->travelTo(now()->addDays(30)->subMinute());
    navegador410($this, $id, $token)->getJson('/api/v1/me')->assertStatus(410);

    $this->travelTo(now()->addMinutes(2));
    navegador410($this, $id, $token)->getJson('/api/v1/me')->assertStatus(401);
    navegador410($this, $id, $token)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])->assertStatus(419);
});

it('calify:purgar-lapidas borra físicamente las vencidas, corre a diario y cada borrado también purga', function () {
    DB::table('account_deletion_tombstones')->insert([
        ['token_hash' => str_repeat('a', 64), 'expires_at' => now()->subSecond(), 'created_at' => now(), 'updated_at' => now()],
        ['token_hash' => str_repeat('b', 64), 'expires_at' => now()->addDay(), 'created_at' => now(), 'updated_at' => now()],
    ]);

    $this->artisan('calify:purgar-lapidas')->assertSuccessful();
    expect(DB::table('account_deletion_tombstones')->pluck('token_hash')->all())->toBe([str_repeat('b', 64)]);

    $diaria = collect(app(Schedule::class)->events())
        ->filter(fn ($evento) => str_contains((string) $evento->command, 'calify:purgar-lapidas'));
    expect($diaria)->toHaveCount(1)
        ->and($diaria->first()->expression)->toBe('15 3 * * *');

    $this->travelTo(now()->addDays(2));
    [$id] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    expect(DB::table('account_deletion_tombstones')->pluck('token_hash')->all())->toBe([LapidaDeCuenta::huella($id)]);
});

it('solo GET /me y DELETE /me dicen 410: las demás rutas siguen con 401 o 419', function () {
    [$id, $token] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    navegador410($this, $id, $token)->getJson('/api/v1/health/dashboard')->assertStatus(401);
    navegador410($this, $id, $token)->getJson('/api/v1/me/export')->assertStatus(401);
    navegador410($this, $id, $token)->postJson('/api/v1/weight', ['weight_kg' => 80])->assertStatus(419);
});

it('la lápida no guarda nada que identifique a la persona: solo la huella del id de sesión y su vencimiento', function () {
    [$id] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    expect(Schema::getColumnListing('account_deletion_tombstones'))->toEqualCanonicalizing(['id', 'token_hash', 'expires_at', 'created_at', 'updated_at']);
    $fila = (string) json_encode(DB::table('account_deletion_tombstones')->get());
    expect($fila)->not->toContain('ana@example.com')
        ->and($fila)->not->toContain($id)
        ->and(DB::table('account_deletion_tombstones')->value('token_hash'))
        ->toBe(hash_hmac('sha256', 'lapida-de-cuenta|'.$id, (string) config('app.key')))
        ->and(Carbon::parse((string) DB::table('account_deletion_tombstones')->value('expires_at'))->equalTo(now()->addDays(30)))->toBeTrue();
});

it('la lápida sobrevive a una rotación de app.key mientras la clave anterior esté en app.previous_keys', function () {
    $anterior = (string) config('app.key');
    [$id, $token] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    config(['app.key' => 'base64:'.base64_encode(random_bytes(32)), 'app.previous_keys' => [$anterior]]);
    app()->forgetInstance('encrypter');

    navegador410($this, $id, $token)->getJson('/api/v1/me')->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
    navegador410($this, $id, $token)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])->assertStatus(410);

    // Sin la clave anterior, la huella ya no se puede reconstruir: vuelve el comportamiento de siempre.
    config(['app.previous_keys' => []]);
    navegador410($this, $id, $token)->getJson('/api/v1/me')->assertStatus(401);
});

it('GET /account/deletion-status responde 410 a la sesión con lápida y 401 a cualquier otra, sin sesión de cuenta ni CSRF', function () {
    [$id, $token] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    navegador410($this, $id, $token)->getJson('/api/v1/account/deletion-status')
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
    navegador410($this, 'NadieSesion00000000000000000000000000003', 'x')->getJson('/api/v1/account/deletion-status')
        ->assertStatus(401)->assertExactJson(['success' => false, 'data' => null, 'message' => 'No autenticado.', 'code' => 'unauthenticated']);

    [$idBeto, $tokenBeto] = entrarPorLaPwa410($this, 'beto@example.com', 'contraseña-larga-2');
    navegador410($this, $idBeto, $tokenBeto)->getJson('/api/v1/account/deletion-status')->assertStatus(401);

    $this->travelTo(now()->addDays(30)->addMinute());
    navegador410($this, $id, $token)->getJson('/api/v1/account/deletion-status')->assertStatus(401);
});

it('en el rol api, con la firma del gateway y SIN clave de sesión (vencida), la ruta de estado sigue respondiendo 410', function () {
    [$id, $token] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    \Tests\Support\FirmaDeGateway::configurar();

    navegador410($this, $id, $token)
        ->withHeaders(\Tests\Support\FirmaDeGateway::cabeceras('GET', '/api/v1/account/deletion-status'))
        ->getJson('/api/v1/account/deletion-status')
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
    // Sin la firma del gateway hacia la API, nada pasa (la ruta no se salta la puerta).
    navegador410($this, $id, $token)->getJson('/api/v1/account/deletion-status')->assertForbidden();
});

it('la ruta de estado no exige sesión de cuenta ni del gateway, tiene límite y el gateway la deja pasar sin clave; /me no', function () {
    $pila = app('router')->getRoutes()->getByName('calify.account.deletion-status')?->gatherMiddleware() ?? [];
    expect($pila)->not->toContain('auth:sanctum')
        ->and($pila)->not->toContain('calify.gateway-session')
        ->and($pila)->toContain('throttle:20,1,calify-deletion-status')
        ->and($pila)->toContain('sin-cache');

    $sinFirma = explode(',', (string) \Symfony\Component\Yaml\Yaml::parseFile(base_path('docker-compose.endurecido.yml'))['services']['gateway']['environment']['HEFESTO_GW_UNSIGNED_ROUTES']);
    expect($sinFirma)->toContain('public GET /api/v1/account/deletion-status')
        ->and(array_filter($sinFirma, fn (string $r): bool => str_ends_with($r, ' /api/v1/me')))->toBe([]);
});

it('sin enumeración: iniciar sesión con una cuenta borrada responde igual que con un correo que nunca existió', function () {
    borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    auth()->forgetGuards();
    $inicio = $this->withCredentials()->withHeaders(pwa())->getJson('/api/v1/csrf')->assertOk();
    $id = (string) $inicio->getCookie(cookieDeLaSesion410())?->getValue();
    $token = (string) $inicio->json('data.token');

    $borrada = navegador410($this, $id, $token)->postJson('/api/v1/auth/login', ['email' => 'ana@example.com', 'password' => 'contraseña-larga-1']);
    $inexistente = navegador410($this, $id, $token)->postJson('/api/v1/auth/login', ['email' => 'nadie@example.com', 'password' => 'contraseña-larga-1']);

    expect($borrada->status())->toBe(422)
        ->and($inexistente->status())->toBe(422)
        ->and($borrada->json())->toBe($inexistente->json());
});

it('si el borrado falla después de registrar la lápida, la transacción se deshace y no queda lápida', function () {
    [$id, $token] = entrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    // La purga de la bitácora va después de LapidaDeCuenta::registrar, dentro de la misma transacción.
    $lapidasAlFallar = null;
    Event::listen(QueryExecuted::class, function (QueryExecuted $consulta) use (&$lapidasAlFallar): void {
        if ($lapidasAlFallar === null && str_starts_with(strtolower($consulta->sql), 'delete from "activity_log"')) {
            // La lápida tiene que existir YA, dentro de la transacción, antes de este fallo.
            $lapidasAlFallar = DB::table('account_deletion_tombstones')->count();
            throw new RuntimeException('fallo provocado después de la lápida');
        }
    });

    navegador410($this, $id, $token)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])->assertStatus(500);

    expect($lapidasAlFallar)->toBe(1)
        ->and(DB::table('account_deletion_tombstones')->count())->toBe(0)
        ->and(User::query()->whereKey($this->ana->id)->exists())->toBeTrue();
});
```

Si `entrarPorLaPwa410` no logra una sesión real por la pila stateful (por ejemplo, porque `calify.gateway-session` o `POST /auth/login` exigen algo más en pruebas), el constructor ajusta **solo** `navegador410`, `entrarPorLaPwa410` y `borrarPorLaPwa410`. Tres condiciones no se tocan: la sesión se abre por HTTP (nada de `actingAs` ni `withSession`), `entrarPorLaPwa410` sigue comprobando que esa cookie autentica `GET /me`, y las aserciones de cada `it` quedan iguales. Lo explica en el commit. Si no lo consigue, escribe `bloqueo.md` y se detiene.

Prueba adicional, al final del mismo archivo (literal):

```php
it('las lápidas no entran al respaldo de la base: su tabla está excluida del volcado de cada conexión respaldada', function () {
    foreach ((array) config('backup.backup.source.databases') as $conexion) {
        expect(config("database.connections.{$conexion}.dump.exclude_tables"))->toContain('account_deletion_tombstones')
            ->and(config("database.connections.{$conexion}.driver"))->not->toBeNull();
    }
});
```

**Código:**
- `app/Providers/AppServiceProvider.php`, en `boot()`: para cada `$conexion` de `config('backup.backup.source.databases')`, `config(["database.connections.{$conexion}.dump.exclude_tables" => array_values(array_unique([...(array) config("database.connections.{$conexion}.dump.exclude_tables", []), 'account_deletion_tombstones']))])`, con un comentario de una línea (la huella es dato pseudonimizado con retención de 30 días: no puede vivir dos años en un respaldo). Se hace en el proveedor y no en `config/database.php` porque ese archivo solo fija `default` y redefinir `connections.<nombre>` reemplazaría la conexión entera del framework.
- Migración nueva `database/migrations/2026_12_10_000001_create_account_deletion_tombstones_table.php`: `id()`, `char('token_hash', 64)->unique()`, `timestamp('expires_at')->index()`, `timestamps()`. El `down()` borra la tabla.
- `app/Support/Calify/LapidaDeCuenta.php` (`final`), con docblock: qué es, por qué no permite enumerar, que la huella es un dato pseudonimizado con finalidad única y por qué dura 30 días. Contiene:
  - `public const DIAS = 30;`
  - `public static function huella(string $idDeSesion, ?string $clave = null): string` = `hash_hmac('sha256', 'lapida-de-cuenta|'.$idDeSesion, $clave ?? (string) config('app.key'))`; se registra siempre con la clave actual;
  - `private static function huellasPosibles(string $idDeSesion): array`: la huella con `app.key` más una por cada clave de `(array) config('app.previous_keys', [])` no vacía (Laravel ya usa `APP_PREVIOUS_KEYS` para descifrar cookies tras rotar la clave: misma ventana);
  - `public static function purgarVencidas(): int`: borra las filas con `expires_at <= now()` y devuelve cuántas;
  - `public static function registrar(string $idDeSesion): void`: llama a `purgarVencidas()` e inserta (`insertOrIgnore`) `token_hash`, `expires_at = now()->addDays(self::DIAS)`, `created_at` y `updated_at`;
  - `public static function borrada(Request $request): bool`: `$request->hasSession()`, id no vacío y una fila con `token_hash` en `huellasPosibles($id)` y `expires_at > now()`.
- Comando nuevo `app/Console/Commands/PurgarLapidasDeCuenta.php`, firma `calify:purgar-lapidas`: llama a `LapidaDeCuenta::purgarVencidas()`, escribe `Lápidas vencidas borradas: <n>` y sale 0. En `routes/console.php`, junto a las demás: `Schedule::command('calify:purgar-lapidas')->dailyAt('03:15');`.
- `AccountController::destroy`:
  - **antes** del bloque de cierre de sesión (`:151`): `$sesionDelBorrado = $request->hasSession() ? $request->session()->getId() : null;`;
  - dentro de la transacción, justo después de `DB::table('password_reset_tokens')…` (`:183`) y **antes** de la purga de `activity_log`: `if ($sesionDelBorrado !== null && $sesionDelBorrado !== '') { LapidaDeCuenta::registrar($sesionDelBorrado); }`;
  - un comentario de dos líneas: para qué (la PWA distingue «cuenta borrada» de «sesión vencida» si se pierde esta respuesta) y que no permite enumerar.
- Controlador nuevo `app/Http/Controllers/Api/V1/EstadoDeBorradoController.php` (`final`, invocable): `LapidaDeCuenta::borrada($request)` → `ApiResponse::error('account_deleted', 'La cuenta fue eliminada.', 410)`; si no, `ApiResponse::error('unauthenticated', 'No autenticado.', 401)`. Ruta en `routes/api.php`, junto a `gateway/session` (`:133-138`) y fuera del grupo con sesión: `Route::get('/account/deletion-status', EstadoDeBorradoController::class)->middleware(['throttle:20,1,calify-deletion-status', 'sin-cache'])->name('account.deletion-status');`, con un comentario de dos líneas (para qué y que el gateway la deja pasar sin clave de sesión).
- `docker-compose.endurecido.yml:215`: agregar `,public GET /api/v1/account/deletion-status` al final de `HEFESTO_GW_UNSIGNED_ROUTES`, y una línea en el comentario de arriba.
- `tests/Feature/Calify/AuthTest.php:106-109` («toda ruta calify exige sesión…»): agregar `'calify.account.deletion-status'` a `$publicas`, con un comentario de una línea (pública a propósito: solo responde por la cookie del propio navegador, 410 o 401), y «, salvo csrf, login, registro y el estado de una cuenta borrada» en el título. Las demás aserciones de esa prueba (sin caché, con límite) se cumplen: la ruta lleva `sin-cache` y `throttle`. El archivo se agrega a la lista del commit.
- Pruebas existentes que fijan esa lista (se actualizan, no se debilitan): en `tests/Feature/GatewayDeCalifyEnElComposeTest.php:76-87`, agregar `'public GET /api/v1/account/deletion-status'` al final del `toBe([...])` y «, el estado de una cuenta borrada» al título; `rutasCalifySinSesion()` la recoge sola. `README-despliegue.md`: «las ocho rutas» pasa a «las nueve rutas» (`:557`) y, en el párrafo de `:562-569`, una oración que nombre `` `public GET /api/v1/account/deletion-status` `` (solo dice si la sesión de este navegador borró su cuenta; 410 o 401).
- `app/Http/Middleware/VerifyPwaCsrfToken.php`, dentro del `if` que hoy hace `abort(419)` (`:36-39`), antes del `abort`:
  ```php
  // Reintento de borrado de una cuenta ya borrada: la sesión se vació y el token
  // viejo no coincide. Solo esa ruta y solo con lápida vigente (LapidaDeCuenta).
  if ($request->route()?->getName() === 'calify.me.destroy' && LapidaDeCuenta::borrada($request)) {
      return ApiResponse::error('account_deleted', 'La cuenta fue eliminada.', 410);
  }
  ```
  con los `use` de `App\Support\ApiResponse` y `App\Support\Calify\LapidaDeCuenta`.
- `bootstrap/app.php`, dentro de `withExceptions` (`:180`), **antes** del bloque de Sentry:
  ```php
  // Una cuenta recién borrada cuya respuesta se perdió: SOLO la sesión con que se
  // borró recibe 410 en /me (LapidaDeCuenta). Cualquier otra sesión o ruta, el 401 de siempre.
  $exceptions->render(function (AuthenticationException $e, Request $request) {
      // (GET /account/deletion-status no pasa por acá: no tiene auth:sanctum.)
      if (in_array($request->route()?->getName(), ['calify.me', 'calify.me.destroy'], true) && LapidaDeCuenta::borrada($request)) {
          return ApiResponse::error('account_deleted', 'La cuenta fue eliminada.', 410);
      }

      return null;
  });
  ```
  con los `use` de `Illuminate\Auth\AuthenticationException`, `Illuminate\Http\Request`, `App\Support\ApiResponse` y `App\Support\Calify\LapidaDeCuenta`.
- `docs/CAMBIOS-DE-CONTRATO-PWA.md`: entrada nueva justo antes de `## 2026-11-22 — Beta cerrada…` (`:6`), con el encabezado `## 2026-12-10 — Cuenta borrada: 410 account_deleted (30 días en /account/deletion-status)`. Debe decir:
  - qué responde (el JSON de `CUERPO_CUENTA_BORRADA_410`), a quién (solo a la sesión con que se borró), dónde (`GET /account/deletion-status` durante 30 días, sin clave de sesión del gateway; `GET /me` y `DELETE /me` solo mientras la clave de sesión del gateway siga vigente, el `DELETE` aunque el token CSRF ya no coincida);
  - un bloque **«Qué debe hacer la PWA:»** con tres puntos: tomar el 404/410 `account_deleted` como borrado confirmado y limpiar el dispositivo; nunca tomar un 401 ni un 419 como borrado; esta es la API que espera el plan `pr10-copilot-cambios`.
- `CHANGELOG.md`, en `## Sin publicar` (`:6`), al final de la primera lista: `- Cuenta borrada: la sesión con que se borró recibe 410 \`account_deleted\` en \`GET /api/v1/account/deletion-status\` durante 30 días (y en \`/me\` solo mientras siga vigente la clave de sesión del gateway), sin permitir enumerar cuentas; las lápidas vencidas se purgan a diario.`

**Rojo:**
```
~/bin/carga-segura a410-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_410 tests/Feature/Calify/CuentaBorradaResponde410Test.php
```

**Verificación:**
```
~/bin/carga-segura a410-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Support/Calify/LapidaDeCuenta.php app/Console/Commands/PurgarLapidasDeCuenta.php app/Http/Middleware/VerifyPwaCsrfToken.php app/Http/Controllers/Api/V1/EstadoDeBorradoController.php app/Http/Controllers/Api/V1/AccountController.php bootstrap/app.php routes/console.php database/migrations/2026_12_10_000001_create_account_deletion_tombstones_table.php tests/Feature/Calify/CuentaBorradaResponde410Test.php
~/bin/carga-segura a410 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_410 tests/Feature/Calify/CuentaBorradaResponde410Test.php tests/Feature/Calify/AccountPrivacyTest.php tests/Feature/Calify/AuthTest.php tests/Feature/Calify/IsolationTest.php tests/Feature/MigracionesPortablesTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php tests/Feature/DocumentacionDelGatewayDeCalifyTest.php tests/Feature/Legal/LegalEnElRolApiTest.php
~/bin/carga-segura a410-pint-test -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test app/Support/Calify/LapidaDeCuenta.php app/Console/Commands/PurgarLapidasDeCuenta.php app/Http/Middleware/VerifyPwaCsrfToken.php app/Http/Controllers/Api/V1/EstadoDeBorradoController.php app/Http/Controllers/Api/V1/AccountController.php bootstrap/app.php routes/console.php database/migrations/2026_12_10_000001_create_account_deletion_tombstones_table.php tests/Feature/Calify/CuentaBorradaResponde410Test.php
~/bin/carga-segura a410-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Calify/LapidaDeCuenta.php app/Console/Commands/PurgarLapidasDeCuenta.php app/Http/Middleware/VerifyPwaCsrfToken.php app/Http/Controllers/Api/V1/EstadoDeBorradoController.php app/Http/Controllers/Api/V1/AccountController.php bootstrap/app.php
```

**Commit:** `feat(cuenta): la sesión con que se borró la cuenta recibe 410 account_deleted durante 30 días en /account/deletion-status` -- `database/migrations/2026_12_10_000001_create_account_deletion_tombstones_table.php app/Support/Calify/LapidaDeCuenta.php app/Console/Commands/PurgarLapidasDeCuenta.php app/Http/Middleware/VerifyPwaCsrfToken.php app/Http/Controllers/Api/V1/EstadoDeBorradoController.php app/Http/Controllers/Api/V1/AccountController.php bootstrap/app.php routes/console.php tests/Feature/Calify/CuentaBorradaResponde410Test.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/AuthTest.php app/Providers/AppServiceProvider.php docker-compose.endurecido.yml README-despliegue.md routes/api.php docs/CAMBIOS-DE-CONTRATO-PWA.md CHANGELOG.md` (los nuevos con `git add -- <ruta>` antes)

## Tarea 2: al borrar, la lápida cubre TODAS las sesiones activas de la cuenta (decisión de César, 9-dic)

**Por qué.** César decidió que los otros dispositivos de la persona se limpien solos: cualquier dispositivo con una sesión activa de la cuenta recibe 410 `account_deleted` en su próxima conexión. En producción las sesiones viven en Redis (`SESSION_DRIVER: redis`, `docker-compose.endurecido.yml:105`), que no permite listar las de una persona (`DB::table('sessions')`, `AccountController.php:182`, no ve nada en producción). Por eso se lleva un índice propio de huellas de sesión por cuenta, y al borrar se copian todas a lápidas.

**Ventana.** Una sesión vive a lo más `session.lifetime` minutos desde su última petición (la cookie vence a la vez, `config/session.php:35`). La lápida vence en `max(30 días, session.lifetime)`: ninguna sesión activa al momento del borrado sobrevive a su lápida.

**Límite (se declara, no se resuelve acá).** Un dispositivo cuya cookie ya venció (más de `session.lifetime` sin usarse; 120 min en `.env.example:103`, el valor de producción no lo leí) no manda ninguna credencial: no se le puede avisar. El texto de la pantalla de borrado lo dice (plan `pr10-copilot-cambios`).

**Prueba de aceptación** (agregar al final de `tests/Feature/Calify/CuentaBorradaResponde410Test.php`, literal):

```php
it('dispositivo B con su sesión, A borra la cuenta, B se conecta y recibe 410 account_deleted', function () {
    [$idB, $tokenB] = entrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    [$idA] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    expect($idA)->not->toBe($idB);

    navegador410($this, $idB, $tokenB)->getJson('/api/v1/account/deletion-status')
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
    navegador410($this, $idB, $tokenB)->getJson('/api/v1/me')
        ->assertStatus(410)->assertExactJson(CUERPO_CUENTA_BORRADA_410);
});

it('la sesión de otra cuenta no recibe lápida cuando Ana borra la suya', function () {
    [$idBeto, $tokenBeto] = entrarPorLaPwa410($this, 'beto@example.com', 'contraseña-larga-2');
    borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    navegador410($this, $idBeto, $tokenBeto)->getJson('/api/v1/account/deletion-status')->assertStatus(401);
    navegador410($this, $idBeto, $tokenBeto)->getJson('/api/v1/me')->assertOk();
});

it('el índice guarda solo la huella de cada sesión y se va con la cuenta', function () {
    [$idB] = entrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    $filas = DB::table('account_session_fingerprints')->where('user_id', $this->ana->id)->get();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]->token_hash)->toBe(LapidaDeCuenta::huella($idB))
        ->and(json_encode($filas))->not->toContain($idB);

    borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    expect(DB::table('account_session_fingerprints')->where('user_id', $this->ana->id)->count())->toBe(0)
        ->and(DB::table('account_deletion_tombstones')->count())->toBe(2);
});

it('la lápida dura al menos lo que puede vivir una sesión', function () {
    config(['session.lifetime' => 60 * 24 * 45]);
    [$idA] = borrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');

    $vence = Carbon::parse((string) DB::table('account_deletion_tombstones')->where('token_hash', LapidaDeCuenta::huella($idA))->value('expires_at'));
    expect($vence->greaterThanOrEqualTo(now()->addDays(45)))->toBeTrue();
});

it('la purga diaria borra las huellas de sesiones que ya no pueden estar vivas y conserva las recientes', function () {
    entrarPorLaPwa410($this, 'ana@example.com', 'contraseña-larga-1');
    $this->travel((int) config('session.lifetime') + 121)->minutes();
    entrarPorLaPwa410($this, 'beto@example.com', 'contraseña-larga-2');

    $this->artisan('calify:purgar-lapidas')->assertSuccessful();

    expect(DB::table('account_session_fingerprints')->where('user_id', $this->ana->id)->count())->toBe(0)
        ->and(DB::table('account_session_fingerprints')->where('user_id', $this->beto->id)->count())->toBe(1);
});
```

La prueba de respaldo de la Tarea 1 (`las lápidas no entran al respaldo…`) agrega `->and(config("database.connections.{$conexion}.dump.exclude_tables"))->toContain('account_session_fingerprints')` dentro del `foreach`.

**Código:**
- Migración nueva `database/migrations/2026_12_10_000002_create_account_session_fingerprints_table.php`: `id()`, `foreignId('user_id')->constrained()->cascadeOnDelete()`, `char('token_hash', 64)->unique()`, `timestamp('last_seen_at')->index()`, `timestamps()`.
- `app/Http/Middleware/RegistrarHuellaDeSesion.php` (`final`), agregado al grupo `api` en `bootstrap/app.php` junto a `statefulApi()` (`:150`) con `$middleware->api(append: [RegistrarHuellaDeSesion::class])`. Actúa **después** de `$next($request)`, para ver la sesión ya regenerada del login: si `$request->hasSession()` y `Auth::guard('web')->check()`, toma `$id = $request->session()->getId()` y la marca `$request->session()->get('calify.huella_de_sesion')` (`[id, timestamp]`). Si la marca no es de este id o tiene más de 3600 s: `DB::table('account_session_fingerprints')->upsert([['user_id' => …, 'token_hash' => LapidaDeCuenta::huella($id), 'last_seen_at' => now(), 'created_at' => now(), 'updated_at' => now()]], ['token_hash'], ['last_seen_at', 'updated_at'])` y guarda la marca nueva. Una consulta por sesión y por hora, no por petición. Cualquier `Throwable` se reporta (`report()`) y no corta la respuesta.
- `LapidaDeCuenta`:
  - `public static function vence(): Carbon` = `now()->addMinutes(max(self::DIAS * 1440, (int) config('session.lifetime')))`.
  - `registrar(string $idDeSesion)` pasa a `registrarHuellas(array $huellas)`: `purgarVencidas()` y un solo `upsert` con todas las huellas (sin repetidas), `expires_at = self::vence()`.
  - `purgarVencidas()` borra además las filas de `account_session_fingerprints` con `last_seen_at < now()->subMinutes((int) config('session.lifetime') + 60)`.
- `AccountController::destroy`: dentro de la transacción, **antes** de `$user->delete()` (el índice cae en cascada), `$huellas = DB::table('account_session_fingerprints')->where('user_id', $userId)->pluck('token_hash')->all()`, se suma `LapidaDeCuenta::huella($sesionDelBorrado)` si existe, y donde la Tarea 1 llamaba `registrar` se llama `LapidaDeCuenta::registrarHuellas($huellas)`. La prueba de rollback de la Tarea 1 (`$lapidasAlFallar === 1`) sigue valiendo: es una sola sentencia.
- `AppServiceProvider::boot` (Tarea 1): `account_session_fingerprints` también va a `exclude_tables`.
- `docs/CAMBIOS-DE-CONTRATO-PWA.md` (entrada de la Tarea 1): «a quién» pasa a ser «a toda sesión de la cuenta activa al borrar, no solo a la que borró», con la ventana `max(30 días, vida de la sesión)` y el límite de la cookie vencida.

**Rojo:**
```
~/bin/carga-segura a410-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_410 tests/Feature/Calify/CuentaBorradaResponde410Test.php
```

**Verificación:**
```
~/bin/carga-segura a410-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_410 tests/Feature/Calify/CuentaBorradaResponde410Test.php tests/Feature/Calify/AccountPrivacyTest.php tests/Feature/Calify/AuthTest.php tests/Feature/Calify/CambioDeContrasenaTest.php tests/Feature/MigracionesPortablesTest.php
~/bin/carga-segura a410-2-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Middleware/RegistrarHuellaDeSesion.php app/Support/Calify/LapidaDeCuenta.php app/Http/Controllers/Api/V1/AccountController.php app/Providers/AppServiceProvider.php
~/bin/carga-segura a410-2-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test app/Http/Middleware/RegistrarHuellaDeSesion.php app/Support/Calify/LapidaDeCuenta.php app/Http/Controllers/Api/V1/AccountController.php app/Providers/AppServiceProvider.php bootstrap/app.php database/migrations/2026_12_10_000002_create_account_session_fingerprints_table.php tests/Feature/Calify/CuentaBorradaResponde410Test.php
```

**Commit:** `feat(cuenta): al borrar, toda sesión activa de la cuenta recibe 410 para que los otros dispositivos se limpien` -- `database/migrations/2026_12_10_000002_create_account_session_fingerprints_table.php app/Http/Middleware/RegistrarHuellaDeSesion.php bootstrap/app.php app/Support/Calify/LapidaDeCuenta.php app/Http/Controllers/Api/V1/AccountController.php app/Providers/AppServiceProvider.php docs/CAMBIOS-DE-CONTRATO-PWA.md tests/Feature/Calify/CuentaBorradaResponde410Test.php`

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura a410-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_410_final tests/Feature/Calify tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/MigracionesPortablesTest.php
~/bin/carga-segura a410-stan-todo -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura a410-rtf -- red-team-fuzzer --base 6ea5f7e .
~/bin/carga-segura a410-upd -- universal-pattern-detector --with-semgrep .
```

La suite completa corre en GitHub con `ci-github.sh` sobre el commit publicado; el PR a `develop` necesita «CI listo» en verde y la rama al día.

## Fuera de alcance

- La PWA: la consume `pr10-copilot-cambios` (`calify-fit`).
- Tokens Bearer de paciente: no existen (la PWA usa la cookie de sesión).
- Avisar del borrado en otras rutas: solo `/me` y `/account/deletion-status` (la PWA confirma ahí).
- Dispositivos cuya cookie de sesión ya venció al conectarse: no mandan credencial y no se les puede avisar (límite declarado en la Tarea 2; una llave de dispositivo persistente sería otro plan, si César lo pide).
- Cambiar el CSRF de cualquier otra ruta o de una sesión con usuario.
- Recuperar una cuenta borrada: el borrado sigue siendo definitivo.

PLAN_LISTO
