# Plan req-api-cierre — pendientes de la revisión de req-api

Rama `feature/req-api`, worktree `/home/cesar/ai-worktrees/hefesto-req-api`, base `01e6e8a` (req-api aprobado).
Solo trabajo local: nada de push, PR ni CI.

## Diagnóstico

- **N+1 del listado.** `src/Http/Portal/Recursos/RequerimientoRecurso.php:41` llama a `RequerimientoTransiciones::payload($r)`
  por cada fila. Eso hace dos consultas por requerimiento: el conteo de pendientes y el `exists` de mergeado
  (`Transiciones/RequerimientoTransiciones.php:38-62`). `RequerimientosController::index` (`Http/Portal/RequerimientosController.php:23-34`)
  solo precarga `trazas`. Definición de «pendiente» en `payload()`: `bloqueante = true` y `respuesta` nula o `''`.
- **Traza «última».** `RequerimientoRecurso.php:26` usa `$r->trazas->whereNotNull('github_pr_number')->last()`. Hoy
  `Requerimiento::trazas()` ya ordena por id (`Models/Requerimiento.php:163-166`), así que el resultado es correcto, pero
  la elección depende de esa relación. Se deja explícita (`sortByDesc('id')->first()`), con un test de regresión. Ese test
  **no** se exige en rojo, porque el comportamiento actual ya es correcto.
- **Regex de URL.** `src/Gatekeeper/GatekeeperHttp.php:18` es `'~^https?://[a-z0-9.-]+(:\d{1,5})?/?$~'`. Sin el modificador
  `D`, el `$` acepta un `\n` final: `"http://gatekeeper.interno:8090\n"` pasa hoy.
- **Firma del comprobante.** `src/Http/Portal/ComprobanteController.php:90-95` firma con un HMAC cuya clave deriva de
  `app.key`. Eso tiene dos problemas: rotar `APP_KEY` invalida todo lo emitido, y la clave de cifrado de la app queda
  reutilizada para otro fin. No hay `kid` ni forma de verificar con claves anteriores.
- **CSRF.** En Laravel 13 el grupo `web` incluye `Illuminate\Foundation\Http\Middleware\PreventRequestForgery`
  (`vendor/laravel/framework/src/Illuminate/Foundation/Configuration/Middleware.php:552`). Su `handle()`
  (`PreventRequestForgery.php:95-111`) deja pasar la petición si `runningUnitTests()` (`:130-133`), si
  `Sec-Fetch-Site: same-origin` (`:143-160`) o si los tokens coinciden. Por eso la suite nunca ejercitó el 419. El
  constructor es `__construct(Application $app, Encrypter $encrypter)` (`:79`), y el pipeline resuelve el middleware desde
  el contenedor, así que un `bind` de una subclase con `runningUnitTests()` en `false` activa la protección real sin
  `withoutMiddleware`.
- **Concurrencia.** `RequerimientoTransiciones::aplicar` toma `lockForUpdate()` sobre la fila (`:102-106`). Se puede probar
  de forma determinista en MariaDB con dos conexiones, sin hilos:
  1. la conexión B toma `SELECT … FOR UPDATE` sobre la fila;
  2. la conexión principal fija `innodb_lock_wait_timeout = 1` y ejecuta `aprobar`;
  3. si el servicio bloquea la fila, espera y falla con el error 1205 (lock wait timeout);
  4. si no la bloqueara, aprobaría al instante.
  Para que B vea la fila, los datos tienen que estar **commiteados**: el test hace `DB::commit()` de la transacción de
  `Arranque` y limpia después lo que dejó. Usa un tenant propio (`bloqueo-test`) para no mover los correlativos de los
  demás tests: `ModelosYTenantTest` fija códigos `REQ-…-0001`.
- Los comandos y runners de req-api se reutilizan: `bash .superpowers/minimax/req-api/pest.sh <ruta>`, el `phpstan-modulo.neon`
  y `limpiar.sh` de ese directorio. Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-api-cierre <N|final> [--rojo] '<comando>'`.
- No se tocan los planes ni los scripts de `.superpowers/minimax/req-*`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son arreglos de causa: una consulta agregada (`withCount`), un ancla
  de regex, una clase de firma con su configuración y dos tests. Un arreglo de causa no es un patrón.

## Tarea 1 — Listado sin N+1 y traza última determinista

- `RequerimientosController::index`: agregar
  `->withCount(['clarificaciones as clarificaciones_pendientes' => fn ($q) => $q->where('bloqueante', true)->where(fn ($w) => $w->whereNull('respuesta')->orWhere('respuesta', ''))])`
  y conservar `->with('trazas')`.
- `RequerimientoRecurso`:
  - `clarificaciones_pendientes`: si el atributo `clarificaciones_pendientes` viene cargado (no es nulo en `getAttributes()`),
    se usa como `(int)`. Si no viene, por ejemplo en `show` o `store`, se cae a `payload()` como hoy.
  - `pr`: `$r->trazas->whereNotNull('github_pr_number')->sortByDesc('id')->first()`.
- El detalle (`RequerimientoDetalleRecurso`) no cambia de comportamiento.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`
```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

function consultasDelListado(object $test, User $u): int
{
    DB::flushQueryLog();
    DB::enableQueryLog();
    $test->actingAs($u)->getJson(ArranquePortal::URL)->assertOk();
    $n = count(DB::getQueryLog());
    DB::disableQueryLog();

    return $n;
}

function listadoConDatos(User $u, int $cuantos): void
{
    for ($i = 0; $i < $cuantos; $i++) {
        $r = ArranquePortal::requerimientoDe($u);
        RequerimientoClarificacion::query()->create(['requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true]);
        RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/x', 'github_pr_number' => 10 + $i, 'estado_ci' => 'verde']);
    }
}

it('el listado hace las mismas consultas con 2 que con 8 requerimientos', function () {
    $u = ArranquePortal::solicitante();
    listadoConDatos($u, 2);
    consultasDelListado($this, $u); // calienta cachés de permisos y de configuración

    $con2 = consultasDelListado($this, $u);
    listadoConDatos($u, 6);
    $con8 = consultasDelListado($this, $u);

    expect($con8)->toBe($con2);
    $datos = $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk()->json('data');
    expect($datos)->toHaveCount(8)
        ->and(collect($datos)->pluck('clarificaciones_pendientes')->unique()->values()->all())->toBe([1]);
});

it('el conteo del listado usa la misma regla que la máquina: vacía cuenta, respondida no, no bloqueante no', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $base = ['requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => []];
    RequerimientoClarificacion::query()->create([...$base, 'bloqueante' => true]);
    RequerimientoClarificacion::query()->create([...$base, 'bloqueante' => true, 'respuesta' => '']);
    RequerimientoClarificacion::query()->create([...$base, 'bloqueante' => true, 'respuesta' => 'listo']);
    RequerimientoClarificacion::query()->create([...$base, 'bloqueante' => false]);

    $lista = $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk()->json('data.0.clarificaciones_pendientes');
    $detalle = $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo)->assertOk()->json('data.clarificaciones_pendientes');

    expect($lista)->toBe(2)->and($detalle)->toBe(2);
});

it('el PR mostrado es el de la traza con PR más reciente por id', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/x', 'github_pr_number' => 1, 'estado_ci' => 'verde']);
    RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/y', 'github_pr_number' => 2, 'estado_ci' => 'pendiente']);
    RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/z', 'github_pr_number' => null, 'estado_ci' => null]);

    $esperado = ['repo' => 'acme/y', 'numero' => 2, 'estado_ci' => 'pendiente'];
    expect($this->actingAs($u)->getJson(ArranquePortal::URL)->json('data.0.pr'))->toBe($esperado)
        ->and($this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo)->json('data.pr'))->toBe($esperado);
});
```

Verificación:
- Rojo: `verificar.sh req-api-cierre 1 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php --filter="mismas consultas"'`.
- Verde: `verificar.sh req-api-cierre 1 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'`.

Criterios de aceptación: el número de consultas del listado no depende del número de filas, y el conteo coincide con la regla de `payload()`.

## Tarea 2 — Regex de URL anclada con `\z`

- `GatekeeperHttp::URL_VALIDA` pasa a `'~^https?://[a-z0-9.-]+(:\d{1,5})?/?\z~'`.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/GatekeeperUrlTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Gatekeeper\GatekeeperHttp;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    config()->set('requerimientos.gatekeeper.token', 'tok-'.str_repeat('a', 32));
});

it('rechaza una url con salto de línea al final o con otro host después', function (string $url) {
    config()->set('requerimientos.gatekeeper.url', $url);

    expect(GatekeeperHttp::desdeConfig())->toBeNull();
})->with([
    'salto final' => ["http://gatekeeper.interno:8090\n"],
    'retorno y salto final' => ["http://gatekeeper.interno:8090\r\n"],
    'otro host tras el salto' => ["http://gatekeeper.interno:8090\nhttp://169.254.169.254"],
    'barra y salto' => ["http://gatekeeper.interno:8090/\n"],
]);

it('las urls válidas se siguen aceptando', function (string $url) {
    config()->set('requerimientos.gatekeeper.url', $url);

    expect(GatekeeperHttp::desdeConfig())->toBeInstanceOf(GatekeeperHttp::class);
})->with([['http://gatekeeper.interno:8090'], ['https://gatekeeper.interno/'], ['http://10.0.0.5:8090']]);
```

Verificación:
- Rojo: `verificar.sh req-api-cierre 2 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/GatekeeperUrlTest.php'`.
- Verde: el mismo comando sin `--rojo`, y además `GatekeeperHttpTest.php`.

Criterios de aceptación: los dos tests pasan y `GatekeeperHttpTest` sigue verde.

## Tarea 3 — Firma del comprobante con clave propia, `kid` y rotación

- `config/requerimientos.php`, dentro de `comprobante`, se agrega:
  ```php
  'clave' => env('REQUERIMIENTOS_COMPROBANTE_KEY'),
  'kid' => env('REQUERIMIENTOS_COMPROBANTE_KID'),
  // Claves anteriores aceptadas al verificar: "kid1=clave1,kid2=clave2".
  'claves_previas' => env('REQUERIMIENTOS_COMPROBANTE_KEYS_PREVIAS', ''),
  ```
- `src/Comprobante/ComprobanteSinClave.php`: `final class … extends \RuntimeException`.
- `src/Comprobante/FirmaDeComprobante.php`:
  - `final`, con `public static function desdeConfig(): self`.
  - Una clave es válida si es un string de 32 caracteres o más. Un kid es válido si cumple `~^[A-Za-z0-9._-]{1,40}\z~`.
    Una entrada de `claves_previas` que no cumpla cualquiera de las dos reglas se ignora.
  - `firmar(array $comprobante): array{kid: string, firma: string}` lanza `ComprobanteSinClave` si la clave o el kid activos
    no son válidos. La firma es `hash_hmac('sha256', ProbanzaRequerimientoService::canonico($comprobante), $clave)`.
  - `verificar(array $comprobante, string $kid, string $firma): bool` busca el kid entre el activo y los previos y compara
    con `hash_equals`. Un kid desconocido da `false`.
  - **Nunca** lee `app.key`.
- `ComprobanteController`:
  - JSON: responde `{"comprobante": …, "kid": …, "firma": …}`, en ese orden.
  - PDF: la vista recibe además `kid`.
  - Si `firmar` lanza `ComprobanteSinClave`, los dos responden **503** `{"error":"comprobante_sin_clave"}`. Va después de
    la autorización y del 409 `no_desplegado`.
  - Se elimina el método `firmar` que usaba `app.key`.
- `resources/views/comprobante-pdf.blade.php`: muestra el `kid` junto a la firma.
- Comando `requerimientos:verificar-comprobante {archivo}` (`src/Consola/VerificarComprobante.php`), registrado en el
  provider. Lee el JSON; si falta `comprobante`, `kid` o `firma`, o el archivo no se puede leer, sale 1 con un mensaje.
  Si `FirmaDeComprobante::desdeConfig()->verificar(...)` da verdadero, imprime `Comprobante válido (kid <kid>)` y sale 0.
  Si no, imprime `Comprobante inválido` y sale 1.
- `tests/Generador/Modulos/Requerimientos/Portal/ArranquePortal.php`: al final de `preparar()` se agrega
  ```php
  config()->set('requerimientos.comprobante.clave', str_repeat('k', 40));
  config()->set('requerimientos.comprobante.kid', 'k1');
  config()->set('requerimientos.comprobante.claves_previas', '');
  ```
- `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:106`: la línea
  `->and($resp->json('firma'))->toBe(hash_hmac('sha256', ProbanzaRequerimientoService::canonico($c), 'requerimientos-comprobante:'.config('app.key')))`
  se reemplaza por
  `->and($resp->json('kid'))->toBe('k1')->and($resp->json('firma'))->toBe(hash_hmac('sha256', ProbanzaRequerimientoService::canonico($c), str_repeat('k', 40)))`.
  En la línea 129, el arreglo de la vista agrega `'kid' => 'k1',`.
- Contrato `resources/openapi/requerimientos-v1.json`: el esquema `ComprobanteFirmado` declara `comprobante`, `kid` y
  `firma`, en ese orden. En `descargarComprobante` y `descargarComprobantePdf` se agrega la respuesta 503 con `Error`.
- README: documentar `REQUERIMIENTOS_COMPROBANTE_KEY`, `REQUERIMIENTOS_COMPROBANTE_KID`, `REQUERIMIENTOS_COMPROBANTE_KEYS_PREVIAS`,
  el procedimiento de rotación (el kid nuevo pasa a activo y el anterior entra a las previas) y el comando de verificación.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/ComprobanteFirmaTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Comprobante\FirmaDeComprobante;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(function () {
    ArranquePortal::preparar($this);
    $this->u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($this->u, ['descripcion_anonimizada' => 'Bloquear puestos']);
    app(ProbanzaRequerimientoService::class)->sellar($r, $this->u->id);
    RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/x', 'github_pr_number' => 3, 'estado_ci' => 'mergeado']);
    DB::table('req_requerimientos')->where('id', $r->id)->update(['estado' => 'desplegado_auditado']);
    $this->r = $r->fresh();
    $this->url = ArranquePortal::URL.'/'.$this->r->codigo.'/comprobante';
});

it('firma con la clave propia, declara el kid y no usa APP_KEY', function () {
    $resp = $this->actingAs($this->u)->getJson($this->url)->assertOk();

    expect(array_keys($resp->json()))->toBe(['comprobante', 'kid', 'firma'])
        ->and($resp->json('kid'))->toBe('k1');
    $canonico = ProbanzaRequerimientoService::canonico($resp->json('comprobante'));
    expect($resp->json('firma'))->toBe(hash_hmac('sha256', $canonico, str_repeat('k', 40)))
        ->and($resp->json('firma'))->not->toBe(hash_hmac('sha256', $canonico, 'requerimientos-comprobante:'.config('app.key')));
});

it('sin clave válida no emite: 503 en JSON y en PDF', function (?string $clave, ?string $kid) {
    config()->set('requerimientos.comprobante.clave', $clave);
    config()->set('requerimientos.comprobante.kid', $kid);

    $this->actingAs($this->u)->getJson($this->url)->assertStatus(503)->assertExactJson(['error' => 'comprobante_sin_clave']);
    $this->actingAs($this->u)->get($this->url.'.pdf', ['Accept' => 'application/json'])->assertStatus(503);
})->with([
    'sin clave' => [null, 'k1'],
    'clave corta' => [str_repeat('k', 31), 'k1'],
    'sin kid' => [str_repeat('k', 40), null],
    'kid inválido' => [str_repeat('k', 40), "k1\nmalo"],
]);

it('el código de firma nunca lee la clave de la aplicación', function () {
    $base = base_path(Arranque::RUTA_MODULO.'/src');
    foreach ([$base.'/Comprobante/FirmaDeComprobante.php', $base.'/Http/Portal/ComprobanteController.php'] as $archivo) {
        expect((string) file_get_contents($archivo))->not->toContain('app.key');
    }
});

it('al rotar, lo firmado con la clave anterior sigue verificando si está en las previas', function () {
    $resp = $this->actingAs($this->u)->getJson($this->url)->assertOk();
    $c = $resp->json('comprobante');
    $firma = $resp->json('firma');

    config()->set('requerimientos.comprobante.clave', str_repeat('n', 40));
    config()->set('requerimientos.comprobante.kid', 'k2');
    config()->set('requerimientos.comprobante.claves_previas', 'k1='.str_repeat('k', 40).',roto=corta');
    $firmas = FirmaDeComprobante::desdeConfig();

    expect($firmas->verificar($c, 'k1', $firma))->toBeTrue()
        ->and($firmas->verificar($c, 'k2', $firma))->toBeFalse()
        ->and($firmas->verificar($c, 'roto', $firma))->toBeFalse()
        ->and($firmas->verificar($c, 'otro', $firma))->toBeFalse()
        ->and($firmas->verificar([...$c, 'estado' => 'borrador'], 'k1', $firma))->toBeFalse();

    config()->set('requerimientos.comprobante.claves_previas', '');
    expect(FirmaDeComprobante::desdeConfig()->verificar($c, 'k1', $firma))->toBeFalse();

    $nuevo = $this->actingAs($this->u)->getJson($this->url)->assertOk();
    expect($nuevo->json('kid'))->toBe('k2')
        ->and(FirmaDeComprobante::desdeConfig()->verificar($nuevo->json('comprobante'), 'k2', $nuevo->json('firma')))->toBeTrue();
});

it('el comando verifica un archivo descargado y rechaza uno alterado', function () {
    $json = $this->actingAs($this->u)->getJson($this->url)->assertOk()->json();
    $dir = sys_get_temp_dir().'/req-api-cierre-'.bin2hex(random_bytes(4));
    mkdir($dir);
    try {
        file_put_contents($dir.'/bueno.json', json_encode($json, JSON_THROW_ON_ERROR));
        $alterado = $json;
        $alterado['comprobante']['hash_integridad_sha256'] = str_repeat('0', 64);
        file_put_contents($dir.'/alterado.json', json_encode($alterado, JSON_THROW_ON_ERROR));

        expect(Artisan::call('requerimientos:verificar-comprobante', ['archivo' => $dir.'/bueno.json']))->toBe(0)
            ->and(Artisan::output())->toContain('Comprobante válido (kid k1)')
            ->and(Artisan::call('requerimientos:verificar-comprobante', ['archivo' => $dir.'/alterado.json']))->toBe(1)
            ->and(Artisan::call('requerimientos:verificar-comprobante', ['archivo' => $dir.'/no-existe.json']))->toBe(1);
    } finally {
        array_map('unlink', glob($dir.'/*') ?: []);
        rmdir($dir);
    }
});

it('el contrato declara el kid y el 503', function () {
    $c = json_decode((string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/resources/openapi/requerimientos-v1.json')), true, flags: JSON_THROW_ON_ERROR);

    expect(array_keys($c['components']['schemas']['ComprobanteFirmado']['properties']))->toBe(['comprobante', 'kid', 'firma'])
        ->and($c['paths']['/requerimientos/{codigo}/comprobante']['get']['responses'])->toHaveKey('503')
        ->and($c['paths']['/requerimientos/{codigo}/comprobante.pdf']['get']['responses'])->toHaveKey('503');
    $readme = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/README.md'));
    expect($readme)->toContain('REQUERIMIENTOS_COMPROBANTE_KEY')->toContain('REQUERIMIENTOS_COMPROBANTE_KID')
        ->toContain('REQUERIMIENTOS_COMPROBANTE_KEYS_PREVIAS')->toContain('requerimientos:verificar-comprobante');
});
```

Verificación:
- Rojo: `verificar.sh req-api-cierre 3 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/ComprobanteFirmaTest.php'`.
- Verde: `verificar.sh req-api-cierre 3 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal'`.
  Cubre también `PortalTransicionesTest` modificado y `ContratoOpenApiTest`.

Criterios de aceptación: la firma no depende de `APP_KEY`. Sin clave no se emite ningún comprobante. Una clave rotada
sigue verificando lo antiguo mientras esté en las previas.

## Tarea 4 — CSRF real del portal

Solo agrega un test: si pasa con el código actual, la tarea queda cerrada con su verde, sin rojo previo. Si falla,
se corrige la causa (por ejemplo, rutas sacadas del grupo `web`), nunca el test.

Test nuevo: `tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(function () {
    ArranquePortal::preparar($this);
    // La protección real: la misma clase del grupo web, sin la excepción de la suite de tests.
    app()->bind(PreventRequestForgery::class, fn ($app) => new class($app, $app['encrypter']) extends PreventRequestForgery
    {
        protected function runningUnitTests()
        {
            return false;
        }
    });
    $this->cuerpo = ['departamento' => 'Rentas', 'sistema_destino' => 'venta-puestos', 'descripcion' => str_repeat('a', 30)];
});

it('un POST con sesión y sin token CSRF responde 419 y no crea', function () {
    $this->actingAs(ArranquePortal::solicitante())->postJson(ArranquePortal::URL, $this->cuerpo)->assertStatus(419);
    expect(Requerimiento::query()->count())->toBe(0);
});

it('desde otro sitio, sin token, también 419', function () {
    $this->actingAs(ArranquePortal::solicitante())
        ->postJson(ArranquePortal::URL, $this->cuerpo, ['Sec-Fetch-Site' => 'cross-site'])
        ->assertStatus(419);
});

it('con un token que no es el de la sesión responde 419', function () {
    $this->actingAs(ArranquePortal::solicitante())->withSession(['_token' => 'token-de-la-sesion'])
        ->postJson(ArranquePortal::URL, $this->cuerpo, ['X-CSRF-TOKEN' => 'otro-token'])
        ->assertStatus(419);
});

it('con el token de la sesión pasa', function () {
    $this->actingAs(ArranquePortal::solicitante())->withSession(['_token' => 'token-de-la-sesion'])
        ->postJson(ArranquePortal::URL, $this->cuerpo, ['X-CSRF-TOKEN' => 'token-de-la-sesion'])
        ->assertCreated();
});

it('las rutas de escritura del portal también exigen el token', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);

    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/analizar')->assertStatus(419);
    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertStatus(419);
    $this->actingAs($u)->putJson(ArranquePortal::URL.'/'.$r->codigo.'/clarificaciones/1', ['respuesta' => 'x'])->assertStatus(419);
    expect($this->gatekeeper->llamadas)->toBe(0);
});
```

Verificación: `verificar.sh req-api-cierre 4 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php'`.

Criterios de aceptación: los 5 tests pasan sin `withoutMiddleware` ni cambios al middleware del framework.

## Tarea 5 — Bloqueo de fila al aprobar (MariaDB, dos conexiones)

Solo agrega un test. Es determinista porque no usa hilos ni tiempos de carrera: la conexión B sostiene el bloqueo y la
principal espera, con un tope de 1 s. Si el servicio no bloqueara la fila, `aprobar` pasaría al instante y el test
fallaría.

Test nuevo: `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php`
```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Spatie\Permission\Models\Role;
use Tests\Generador\Modulos\Requerimientos\Arranque;

const TENANT_BLOQUEO = 'bloqueo-test';

function limpiarBloqueo(?int $reqId, ?int $userId): void
{
    if ($reqId !== null) {
        foreach (['req_eventos', 'req_versiones', 'req_clarificaciones', 'req_trazas'] as $tabla) {
            DB::table($tabla)->where('requerimiento_id', $reqId)->delete();
        }
        DB::table('req_requerimientos')->where('id', $reqId)->delete();
    }
    DB::table('req_correlativos')->where('tenant_id', TENANT_BLOQUEO)->delete();
    if ($userId !== null) {
        DB::table('model_has_roles')->where('model_id', $userId)->delete();
        DB::table('users')->where('id', $userId)->delete();
    }
}

it('aprobar espera el bloqueo de la fila tomado por otra conexión', function () {
    Arranque::preparar();
    $driver = DB::connection()->getDriverName();
    if (! in_array($driver, ['mariadb', 'mysql'], true)) {
        $this->markTestSkipped("Necesita MariaDB/MySQL; la conexión es {$driver}.");
    }
    Queue::fake();
    app()->instance(ResolutorDeTenant::class, new class implements ResolutorDeTenant
    {
        public function tenantActual(): ?string
        {
            return TENANT_BLOQUEO;
        }
    });
    Role::findOrCreate('solicitante', 'web');
    $u = User::factory()->create();
    $u->assignRole('solicitante');
    $r = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => $u->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'x', 'descripcion_anonimizada' => 'x',
    ]);
    DB::table('req_requerimientos')->where('id', $r->id)->update(['estado' => 'en_clarificacion']);

    // La transacción de Arranque se confirma para que la segunda conexión vea la fila.
    while (DB::transactionLevel() > 0) {
        DB::commit();
    }
    $nombre = config('database.default');
    config()->set('database.connections.bloqueo_b', config("database.connections.{$nombre}"));
    $b = DB::connection('bloqueo_b');

    try {
        $b->beginTransaction();
        $b->select('select id from req_requerimientos where id = ? for update', [$r->id]);
        DB::statement('SET SESSION innodb_lock_wait_timeout = 1');

        $inicio = microtime(true);
        $error = null;
        try {
            app(RequerimientoTransiciones::class)->ejecutar($r->fresh(), 'aprobar', $u);
        } catch (QueryException $e) {
            $error = $e;
        }
        $espera = microtime(true) - $inicio;

        expect($error)->not->toBeNull()
            ->and($error->errorInfo[1] ?? null)->toBe(1205)
            ->and($espera)->toBeGreaterThan(0.9);
        expect(DB::table('req_requerimientos')->where('id', $r->id)->value('hash_integridad_sha256'))->toBeNull();

        $b->rollBack();
        $aprobado = app(RequerimientoTransiciones::class)->ejecutar($r->fresh(), 'aprobar', $u);
        expect($aprobado->estado->value)->toBe('aprobado_solicitante')
            ->and($aprobado->hash_integridad_sha256)->not->toBeNull();
    } finally {
        if ($b->transactionLevel() > 0) {
            $b->rollBack();
        }
        $b->disconnect();
        DB::statement('SET SESSION innodb_lock_wait_timeout = 50');
        limpiarBloqueo($r->id, $u->id);
    }
});
```

Verificación:
- `verificar.sh req-api-cierre 5 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php'`.
- Después, para probar que no deja basura: `verificar.sh req-api-cierre 5 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos'` → 0 fallos.
  La suite corre en orden de archivo; `ModelosYTenantTest` sigue verde con sus códigos fijos.

Criterios de aceptación: el test pasa en MariaDB, falla si se quita `lockForUpdate()` y no deja filas en las tablas `req_*`.
La prueba de que falla sin el bloqueo es mental o local y **no** se commitea.

## Verificación final

Cada paso se registra con `verificar.sh req-api-cierre final '<comando>'`:
- `bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos.
- `vendor/bin/phpstan analyse -c .superpowers/minimax/req-api/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos` → `[OK] No errors`.
- `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → passed.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → sin hallazgos ALTO.
- `bash .superpowers/minimax/req-api/limpiar.sh` (se registra igual, para dejar constancia).

Commits: uno por tarea, con `git commit --only -- <rutas>`, en español y sin atribución a la IA. Nada de push.

## Fuera de alcance

- Un endpoint público de verificación de comprobantes (por ahora es un comando).
- La UI, el cliente TypeScript, el push, el PR y el CI.
- Concurrencia en PostgreSQL. La regla es la misma, pero el test usa el error 1205 de MariaDB.

PLAN_LISTO
