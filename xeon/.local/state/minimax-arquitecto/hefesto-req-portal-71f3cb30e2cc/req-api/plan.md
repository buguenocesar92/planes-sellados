# Plan req-api — API REST del portal de jefaturas (carril R6, sin UI)

Rama `feature/req-api`, worktree `/home/cesar/ai-worktrees/hefesto-req-api`, base `feature/req-integracion` (d351fcd).
Solo trabajo local: no hacer push, no abrir PR y no lanzar CI.

## Diagnóstico

- El módulo vive en `presets/modulos/requerimientos/`, con namespace `Hefesto\Modulos\Requerimientos\` y autoload registrado por
  `tests/Generador/Modulos/Requerimientos/Arranque.php:26-35`. Hasta ahora solo tiene la ruta del webhook
  (`routes/webhooks.php:10-12`), cargada en `RequerimientosServiceProvider.php:57`. El portal no tiene API.
- Autenticación: el scaffold **no** trae Sanctum ni spatie/laravel-data (`composer.json`; sí trae `barryvdh/laravel-dompdf` ^3.1,
  línea 17). La API headless (`schemas/openapi/headless-v1.json`, `tests/Feature/HeadlessApiAutoEndpointsTest.php:58-80`)
  usa un token de máquina propio (`HeadlessApiToken`, `read:ssg`), que sirve para el SSG y no para personas. El portal de
  jefaturas lo usan personas que ya tienen sesión en la app: **se elige sesión de Laravel (grupo `web`, con
  CSRF/XSRF) + `auth`**. El portal Astro se sirve en el mismo origen, detrás del proxy. Sin Sanctum no hay tokens
  personales que filtrar.
- Respuestas: como no hay laravel-data, se usan **API Resources** (`JsonResource`). Ningún modelo Eloquent se serializa directo.
- Servicios del núcleo:
  - `Transiciones/RequerimientoTransiciones.php:64-84`: `ejecutar($r, $accion, $actor, $motivo, $ip)` revisa tenant, roles
    (spatie `getRoleNames`) y el gate `step-up-mfa`. Lanza `TransicionRechazada` con `codigo` ∈ {`tenant_denied`,
    `unknown_transition`, `invalid_from`, `role_denied`, `step_up_required`, `reason_required`, `guard_failed`}
    (`TransicionRechazada.php:14-18`).
  - `Probanza/ProbanzaRequerimientoService.php:29-75,110-130`: `snapshot`, `canonico`, `huella` y `verificar`. Las
    transiciones `aprobar`, `regularizar` y `regularizar_tardio` sellan solas (`RequerimientoTransiciones.php:26,120-122`).
  - Máquina (`resources/statemachine/requerimiento.machine.json`):
    - `analizar`/`aprobar`: roles `solicitante` o `jefatura`; `aprobar` exige `clarificaciones_pendientes eq 0`.
    - `activar_emergencia`: roles `super_admin`, `administrador` o `devsecops`, con step-up MFA y motivo.
  - Policy (`Policies/RequerimientoPolicy.php:22-45`):
    - `view` exige el mismo tenant y ser el solicitante o tener `view_any_requerimiento`;
    - `update` exige `view` + `update_requerimiento` + no sellado;
    - `create` exige `create_requerimiento`.
  - `Requerimiento` (`Models/Requerimiento.php:79-131`): `descripcion_original` está cifrada con `EncryptedSeguro`. El
    tenant y el código se asignan al crear. Hay `TenantScope` global y la fila nunca se borra.
  - Al aprobar, `AbrirRamaAlAprobar` (provider:50) encola el job de GitHub, así que los tests usan `Queue::fake()`.
- data-py (R3, `feature/req-datapy`, `data-py/src/hefesto_requerimientos/esquemas.py:55-75` y `api.py:120-128`): expone
  `POST /requerimientos/v1/analizar` con `Authorization: Bearer <token>`. El cuerpo `{descripcion≤8000,
  sistema_destino(^[a-z0-9][a-z0-9-]{0,62}$), departamento≤80, es_emergencia, contexto_sistema?}` responde
  `{descripcion_anonimizada, entidades_pii, preguntas[≤5]{eje,pregunta≤300,tipo:opcion|texto,opciones,bloqueante}, origen}`.
  Una `opcion` lleva entre 2 y 6 opciones de ≤120 caracteres; un `texto` no lleva ninguna. Los errores vienen como
  `{"error": codigo}` con 401, 422, 413 o 503. Laravel no tiene cliente para este servicio.
- Duplicación: el bloque «evento de sistema» (estado sin cambio, sin actor, rol `sistema`) está copiado igual en tres
  lugares: `GitHub/SincronizadorDeTrazas.php:154-163`, `GitHub/GitHubBridgeService.php:136-145` y
  `GitHub/AbrirRamaRequerimiento.php:42-51`. El de `RequerimientoTransiciones.php:131-141` es otra cosa (transición con
  actor y estados distintos) y se queda donde está.
- APIs de Laravel 13.42 verificadas en `vendor/`:
  - `PendingRequest::withoutRedirecting()` (`Http/Client/PendingRequest.php:605`), `connectTimeout()` (:656) y `throw()` (:782);
  - `Barryvdh\DomPDF\Facade\Pdf`, con `loadView()` (`PDF.php:140`) y `download()` (:212);
  - `JsonResource::collection()` (`JsonResource.php:88`).

Comandos (desde la raíz del worktree):
- Pest: `bash .superpowers/minimax/req-api/pest.sh <ruta>`, con contenedores propios `req-api-*` en los puertos 33617 y 54617.
  La línea base en HEAD es `bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos` → 158 pasan y 4 se
  saltan.
- PHPStan: `vendor/bin/phpstan analyse -c .superpowers/minimax/req-api/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
  → `[OK] No errors`.
- Pint: `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → `passed`.
- Al terminar cada corrida: `bash .superpowers/minimax/req-api/limpiar.sh`.
- Cada verificación se registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-api <N|final> [--rojo] '<comando>'`.
- No se tocan los planes anteriores (`.superpowers/minimax/req-*`) ni `pest.sh`, `limpiar.sh` y `phpstan-modulo.neon` de este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Se agrega un cliente HTTP más detrás de una interfaz, igual que el
  `Anonimizador` existente, controladores delgados y un método de fábrica estático para el evento de sistema. Los tres
  bloques repetidos se resuelven con *Extract Method* (un refactor, no un patrón), y la interfaz del gatekeeper sigue el
  contrato que ya existe en el módulo.

## Tarea 1 — Evento de sistema en un solo punto

Archivos:
- `presets/modulos/requerimientos/src/Models/RequerimientoEvento.php`: agregar el método estático
  ```php
  public static function deSistema(Requerimiento $r, string $transicion, string $motivo): self
  ```
  que hace `static::query()->create([...])` con:
  - `requerimiento_id` = `$r->id`;
  - `transicion` = `$transicion`;
  - `estado_desde` y `estado_hasta` = `$r->estado->value`;
  - `actor_id` = `null`;
  - `roles` = `['sistema']`;
  - `motivo` = `$motivo`;
  - `ocurrido_en` = `now()`.
  Devuelve el modelo creado.
- `GitHub/SincronizadorDeTrazas.php`, `GitHub/GitHubBridgeService.php` y `GitHub/AbrirRamaRequerimiento.php`: reemplazar cada
  bloque por `RequerimientoEvento::deSistema(...)` con los mismos valores. En el sincronizador, el motivo sigue siendo
  `'Lote '.$lote` o `mb_substr("{$anterior} → {$lote}: {$motivo}", 0, 500)`. El comportamiento no cambia.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/EventoDeSistemaTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Illuminate\Support\Carbon;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    app()->instance(ResolutorDeTenant::class, new class implements ResolutorDeTenant
    {
        public function tenantActual(): ?string
        {
            return 'muni-a';
        }
    });
    $this->req = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => User::factory()->create()->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'x', 'descripcion_anonimizada' => 'x',
    ]);
});

afterEach(fn () => Carbon::setTestNow());

it('deSistema deja un evento de sistema sin cambiar el estado', function () {
    Carbon::setTestNow('2026-11-27 10:00:00');

    $e = RequerimientoEvento::deSistema($this->req, 'github_rama_ocupada', 'rama_ocupada');

    $guardado = RequerimientoEvento::query()->withoutGlobalScopes()->findOrFail($e->id);
    expect($guardado->requerimiento_id)->toBe($this->req->id)
        ->and($guardado->transicion)->toBe('github_rama_ocupada')
        ->and($guardado->estado_desde)->toBe('borrador')
        ->and($guardado->estado_hasta)->toBe('borrador')
        ->and($guardado->actor_id)->toBeNull()
        ->and($guardado->roles)->toBe(['sistema'])
        ->and($guardado->motivo)->toBe('rama_ocupada')
        ->and($guardado->ocurrido_en->toDateTimeString())->toBe('2026-11-27 10:00:00');
});

it('el alta directa de eventos queda solo en las transiciones', function () {
    $src = base_path(Arranque::RUTA_MODULO.'/src');
    $con = [];
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($src, FilesystemIterator::SKIP_DOTS)) as $f) {
        if ($f->getExtension() === 'php' && str_contains((string) file_get_contents($f->getPathname()), 'RequerimientoEvento::create(')) {
            $con[] = substr($f->getPathname(), strlen($src) + 1);
        }
    }
    sort($con);

    expect($con)->toBe(['Transiciones/RequerimientoTransiciones.php']);
});
```

Verificación:
- Rojo antes del código: `verificar.sh req-api 1 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/EventoDeSistemaTest.php'`.
- Verde: `verificar.sh req-api 1 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos'` → 0 fallos.
  Siguen en verde `SincronizarLoteTest`, `AnonimizacionGitHubTest` y `RamaOcupadaJobTest`, que cubren los tres sitios.

Criterios de aceptación: los dos tests pasan, toda la suite del módulo sigue verde, y el diff de las tres clases solo cambia el bloque.

## Tarea 2 — Cliente del gatekeeper (data-py)

Archivos nuevos en `presets/modulos/requerimientos/src/Gatekeeper/`:
- `ClienteGatekeeper.php`: interfaz `public function analizar(Requerimiento $r): ResultadoAnalisis;`.
- `GatekeeperNoDisponible.php`: `final class GatekeeperNoDisponible extends \RuntimeException`, con
  `public function __construct(public readonly string $codigo)`. Los códigos son `gatekeeper_no_configurado`,
  `gatekeeper_no_disponible`, `gatekeeper_no_autorizado`, `gatekeeper_entrada_rechazada` y `gatekeeper_respuesta_invalida`.
- `GatekeeperNoConfigurado.php`: implementa la interfaz y siempre lanza `GatekeeperNoDisponible('gatekeeper_no_configurado')`
  sin hacer HTTP.
- `PreguntaAnalisis.php`: `final readonly`, con `EjeTecnico $eje`, `string $pregunta`, `TipoPregunta $tipo`,
  `list<string> $opciones` y `bool $bloqueante`.
- `ResultadoAnalisis.php`: `final readonly`, con `string $descripcionAnonimizada`, `list<PreguntaAnalisis> $preguntas` y
  `string $origen`. Tiene `public static function desdeRespuesta(mixed $json): self`, que valida estricto y, ante cualquier
  desvío, lanza `GatekeeperNoDisponible('gatekeeper_respuesta_invalida')`. Las reglas:
  - `descripcion_anonimizada` es string;
  - `preguntas` es una lista de 0 a 5 elementos;
  - cada pregunta tiene `eje` en `EjeTecnico`, `pregunta` como string de 1 a 300 caracteres, `tipo` en `TipoPregunta`
    y `bloqueante` bool;
  - una `opcion` trae 2 a 6 opciones string de 1 a 120 caracteres, y un `texto` trae `opciones === []`;
  - `origen` está en {`determinista`, `llm`}.
- `GatekeeperHttp.php`:
  - `final`, con `public static function desdeConfig(): ?self`. Lee `requerimientos.gatekeeper.url`, `token` y `timeout`, y
    devuelve `null` si la URL o el token están vacíos o si la URL no cumple `^https?://[a-z0-9.-]+(:\d{1,5})?/?$` (sin
    userinfo, sin ruta ni query, en minúsculas).
  - `analizar()` hace un POST a `rtrim(url,'/').'/requerimientos/v1/analizar'` con `withToken($token)`, `acceptJson()`,
    `asJson()`, `timeout($timeout)`, `connectTimeout(5)` y `withoutRedirecting()`. El cuerpo es **exactamente**
    `{descripcion: $r->descripcion_original, sistema_destino, departamento, es_emergencia: (bool)}`.
  - Mapeo de respuestas:
    - `ConnectionException` → `gatekeeper_no_disponible`;
    - 401 → `gatekeeper_no_autorizado`;
    - 422 o 413 → `gatekeeper_entrada_rechazada`;
    - cualquier otra respuesta que no sea 2xx (incluido 3xx) → `gatekeeper_no_disponible`;
    - 200 → `ResultadoAnalisis::desdeRespuesta($resp->json())`.
  - El host sale solo de la config. El cliente HTTP del navegador nunca aporta URL ni host.
- `config/requerimientos.php`: agregar
  `'gatekeeper' => ['url' => env('REQUERIMIENTOS_GATEKEEPER_URL'), 'token' => env('REQUERIMIENTOS_GATEKEEPER_TOKEN'), 'timeout' => 15],`.
- `RequerimientosServiceProvider::register`: agregar
  `$this->app->bindIf(ClienteGatekeeper::class, fn () => GatekeeperHttp::desdeConfig() ?? new GatekeeperNoConfigurado);`.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Enums\EjeTecnico;
use Hefesto\Modulos\Requerimientos\Enums\TipoPregunta;
use Hefesto\Modulos\Requerimientos\Gatekeeper\ClienteGatekeeper;
use Hefesto\Modulos\Requerimientos\Gatekeeper\GatekeeperHttp;
use Hefesto\Modulos\Requerimientos\Gatekeeper\GatekeeperNoConfigurado;
use Hefesto\Modulos\Requerimientos\Gatekeeper\GatekeeperNoDisponible;
use Hefesto\Modulos\Requerimientos\Gatekeeper\ResultadoAnalisis;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;

const GK_URL = 'http://gatekeeper.interno:8090';

function gkRespuestaValida(array $cambios = []): array
{
    return array_merge([
        'descripcion_anonimizada' => 'Bloquear 8 puestos de [PERSONA_1] [RUT_1]',
        'entidades_pii' => ['PERSONA' => 1, 'RUT' => 1],
        'preguntas' => [
            ['eje' => 'colision_datos', 'pregunta' => '¿Qué pasa con las ventas activas?', 'tipo' => 'opcion', 'opciones' => ['Omitir', 'Bloquear igual'], 'bloqueante' => true],
            ['eje' => 'criterio_aceptacion', 'pregunta' => '¿Cómo se verifica?', 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => true],
        ],
        'origen' => 'determinista',
    ], $cambios);
}

function gkCodigo(callable $fn): ?string
{
    try {
        $fn();
    } catch (GatekeeperNoDisponible $e) {
        return $e->codigo;
    }

    return null;
}

beforeEach(function () {
    Arranque::preparar();
    app()->instance(ResolutorDeTenant::class, new class implements ResolutorDeTenant
    {
        public function tenantActual(): ?string
        {
            return 'muni-a';
        }
    });
    config()->set('requerimientos.gatekeeper.url', GK_URL);
    config()->set('requerimientos.gatekeeper.token', 'tok-'.str_repeat('a', 32));
    $this->req = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => User::factory()->create()->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'Bloquear 8 puestos de Juan Pérez 12.345.678-5',
    ]);
});

it('sin url o sin token el contenedor entrega GatekeeperNoConfigurado y no sale nada', function (?string $url, ?string $token) {
    config()->set('requerimientos.gatekeeper.url', $url);
    config()->set('requerimientos.gatekeeper.token', $token);
    Http::fake();

    $cliente = app(ClienteGatekeeper::class);

    expect($cliente)->toBeInstanceOf(GatekeeperNoConfigurado::class)
        ->and(gkCodigo(fn () => $cliente->analizar($this->req)))->toBe('gatekeeper_no_configurado');
    Http::assertNothingSent();
})->with([
    'sin url' => [null, 'tok-'.str_repeat('a', 32)],
    'sin token' => [GK_URL, null],
    'token vacío' => [GK_URL, ''],
]);

it('una url con userinfo, ruta o esquema ajeno no se acepta', function (string $url) {
    config()->set('requerimientos.gatekeeper.url', $url);

    expect(GatekeeperHttp::desdeConfig())->toBeNull()
        ->and(app(ClienteGatekeeper::class))->toBeInstanceOf(GatekeeperNoConfigurado::class);
})->with([
    'ftp' => ['ftp://gatekeeper.interno/'],
    'archivo' => ['file:///etc/passwd'],
    'sin esquema' => ['gatekeeper.interno:8090'],
    'userinfo' => ['http://usuario@gatekeeper.interno:8090'],
    'con ruta' => ['http://gatekeeper.interno:8090/otra/cosa'],
    'con query' => ['http://gatekeeper.interno:8090?x=1'],
]);

it('envía al host configurado, con token, solo los cuatro campos del contrato', function () {
    Http::fake([GK_URL.'/requerimientos/v1/analizar' => Http::response(gkRespuestaValida(), 200)]);

    $r = app(ClienteGatekeeper::class)->analizar($this->req);

    expect($r)->toBeInstanceOf(ResultadoAnalisis::class)
        ->and($r->descripcionAnonimizada)->toBe('Bloquear 8 puestos de [PERSONA_1] [RUT_1]')
        ->and($r->origen)->toBe('determinista')
        ->and($r->preguntas)->toHaveCount(2)
        ->and($r->preguntas[0]->eje)->toBe(EjeTecnico::ColisionDatos)
        ->and($r->preguntas[0]->tipo)->toBe(TipoPregunta::Opcion)
        ->and($r->preguntas[0]->opciones)->toBe(['Omitir', 'Bloquear igual'])
        ->and($r->preguntas[0]->bloqueante)->toBeTrue()
        ->and($r->preguntas[1]->tipo)->toBe(TipoPregunta::Texto);

    Http::assertSentCount(1);
    Http::assertSent(function (Request $req): bool {
        $claves = array_keys($req->data());
        sort($claves);

        return $req->method() === 'POST'
            && $req->url() === GK_URL.'/requerimientos/v1/analizar'
            && $req->hasHeader('Authorization', 'Bearer tok-'.str_repeat('a', 32))
            && $claves === ['departamento', 'descripcion', 'es_emergencia', 'sistema_destino']
            && $req['descripcion'] === 'Bloquear 8 puestos de Juan Pérez 12.345.678-5'
            && $req['sistema_destino'] === 'venta-puestos'
            && $req['departamento'] === 'Rentas'
            && $req['es_emergencia'] === false;
    });
});

it('mapea los fallos del servicio a códigos propios y no sigue redirecciones', function (string $caso, string $codigo) {
    Http::fake(['*' => match ($caso) {
        '503' => Http::response(['error' => 'anonimizacion_fallida'], 503),
        '401' => Http::response(['error' => 'no_autorizado'], 401),
        '422' => Http::response(['error' => 'entrada_invalida'], 422),
        '413' => Http::response(['error' => 'cuerpo_demasiado_grande'], 413),
        '302' => Http::response('', 302, ['Location' => 'http://169.254.169.254/latest/meta-data']),
        'caida' => fn () => throw new ConnectionException('caído'),
    }]);

    expect(gkCodigo(fn () => app(ClienteGatekeeper::class)->analizar($this->req)))->toBe($codigo);
    // Un stub que lanza ConnectionException no queda registrado por el fake (PendingRequest.php:1792-1810, 2132-2147):
    // para la caída solo se comprueba el código; en el resto, que hubo una sola petición (sin seguir la redirección).
    if ($caso !== 'caida') {
        Http::assertSentCount(1);
    }
})->with([
    ['503', 'gatekeeper_no_disponible'],
    ['401', 'gatekeeper_no_autorizado'],
    ['422', 'gatekeeper_entrada_rechazada'],
    ['413', 'gatekeeper_entrada_rechazada'],
    ['302', 'gatekeeper_no_disponible'],
    ['caida', 'gatekeeper_no_disponible'],
]);

it('una respuesta 200 que no respeta el contrato es respuesta_invalida', function (array $cuerpo) {
    Http::fake(['*' => Http::response($cuerpo, 200)]);

    expect(gkCodigo(fn () => app(ClienteGatekeeper::class)->analizar($this->req)))->toBe('gatekeeper_respuesta_invalida');
})->with([
    'seis preguntas' => [gkRespuestaValida(['preguntas' => array_fill(0, 6, ['eje' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => true])])],
    'eje desconocido' => [gkRespuestaValida(['preguntas' => [['eje' => 'magia', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => true]]])],
    'opcion con una opción' => [gkRespuestaValida(['preguntas' => [['eje' => 'rbac', 'pregunta' => 'p', 'tipo' => 'opcion', 'opciones' => ['única'], 'bloqueante' => true]]])],
    'texto con opciones' => [gkRespuestaValida(['preguntas' => [['eje' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones' => ['a', 'b'], 'bloqueante' => true]]])],
    'pregunta larga' => [gkRespuestaValida(['preguntas' => [['eje' => 'rbac', 'pregunta' => str_repeat('x', 301), 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => true]]])],
    'bloqueante no bool' => [gkRespuestaValida(['preguntas' => [['eje' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => 'sí']]])],
    'sin descripción' => [array_diff_key(gkRespuestaValida(), ['descripcion_anonimizada' => true])],
    'descripción no string' => [gkRespuestaValida(['descripcion_anonimizada' => ['x']])],
    'origen ajeno' => [gkRespuestaValida(['origen' => 'oraculo'])],
    'no es objeto' => [['a', 'b']],
]);
```

Verificación:
- Rojo: `verificar.sh req-api 2 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php'`.
- Verde: `verificar.sh req-api 2 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php'`.
- `verificar.sh req-api 2 'vendor/bin/phpstan analyse -c .superpowers/minimax/req-api/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos'`
  → `[OK] No errors`.

Criterios de aceptación: el test pasa completo. Ninguna ruta del módulo llama a un host que no venga de la config. Sin
config, nada sale por HTTP.

## Tarea 3 — Rutas del portal: crear, listar y ver

Archivos:
- `presets/modulos/requerimientos/routes/portal.php`: grupo con
  `Route::prefix('api/requerimientos/v1')->middleware(['web', 'auth', 'throttle:requerimientos-portal'])->name('requerimientos.portal.')`.
  Las rutas están en la tabla de abajo (nombre ⇒ operationId de la Tarea 6). El parámetro `{codigo}` va con
  `->where('codigo', 'REQ-[0-9]{4}-[0-9]{4}')` y `{clarificacion}` con `->whereNumber('clarificacion')`.

  | Método | URI (tras el prefijo) | Nombre |
  |---|---|---|
  | GET | `requerimientos` | `index` |
  | POST | `requerimientos` | `store` |
  | GET | `requerimientos/{codigo}` | `show` |
  | POST | `requerimientos/{codigo}/analizar` | `analizar` (también `throttle:requerimientos-analizar`) |
  | PUT | `requerimientos/{codigo}/clarificaciones/{clarificacion}` | `clarificaciones.update` |
  | GET | `requerimientos/{codigo}/vista-previa` | `vista-previa` |
  | POST | `requerimientos/{codigo}/aprobar` | `aprobar` |
  | POST | `requerimientos/{codigo}/emergencia` | `emergencia` |
  | GET | `requerimientos/{codigo}/comprobante` | `comprobante` |
  | GET | `requerimientos/{codigo}/comprobante.pdf` | `comprobante.pdf` |

  Las rutas de las Tareas 4 y 5 se declaran en esta tarea. Mientras su controlador no exista, apuntan a un método que
  responde 501; así la Tarea 6 y el test de middleware de esta tarea ya ven la tabla completa.
- `RequerimientosServiceProvider::boot`: `loadRoutesFrom(.../routes/portal.php)`. Además se registran dos limitadores:
  - `requerimientos-portal`: `Limit::perMinute(config('requerimientos.portal.por_minuto', 60))->by(user id ?: ip)`;
  - `requerimientos-analizar`: `perMinute(config('requerimientos.portal.analizar_por_minuto', 10))` por usuario.
  La config se lee **dentro** del closure. En `config/requerimientos.php` se agrega
  `'portal' => ['por_minuto' => 60, 'analizar_por_minuto' => 10]`.
- `src/Http/Portal/` contiene los controladores; la división entre clases la decide el constructor. Van delgados: resuelven
  el requerimiento, autorizan con la policy y delegan.
  - Para resolver `{codigo}` se usa `Requerimiento::query()->where('codigo', $codigo)->first()`, que pasa por el
    `TenantScope`. Si no existe o es de otro tenant, responde **404**. Después `Gate::authorize(...)`, que da **403**
    dentro del mismo tenant.
- `src/Http/Portal/Recursos/RequerimientoRecurso.php`: `JsonResource`. Las claves son exactamente, en este orden:
  `codigo`, `estado`, `departamento`, `sistema_destino`, `canal_origen`, `descripcion_anonimizada`, `es_emergencia`,
  `fecha_limite_regularizacion`, `hash_integridad_sha256`, `version_actual`, `aprobado_en`, `creado_en`,
  `clarificaciones_pendientes`, `pr`.
  - Las fechas van en ISO 8601 o `null`.
  - `clarificaciones_pendientes` es el entero de bloqueantes sin responder: se calcula con
    `RequerimientoTransiciones::payload($r)['clarificaciones_pendientes']`.
  - `pr` es `null` o `{repo, numero, estado_ci}`, tomado de la última traza con `github_pr_number` no nulo.
  - **Nunca** incluye `id`, `tenant_id`, `solicitante_id`, `descripcion_original`, `especificacion_json` ni `borrador_tsp`.
- `src/Http/Portal/Recursos/RequerimientoDetalleRecurso.php`: las mismas claves más `clarificaciones`, una lista de
  `ClarificacionRecurso`.
- `src/Http/Portal/Recursos/ClarificacionRecurso.php`: claves `id`, `eje_tecnico`, `pregunta`, `tipo`, `opciones`,
  `bloqueante`, `respuesta`, `respondido_en`.
- Endpoints:
  - `index`: policy `viewAny`. Solo trae los requerimientos del usuario (`solicitante_id = auth id`) dentro del tenant,
    ordenados por `id` descendente y con `paginate(20)` → `RequerimientoRecurso::collection(...)`.
  - `store`: policy `create`. Validación:
    - `departamento`: required, string, max:80;
    - `sistema_destino`: required, `regex:/^[a-z0-9][a-z0-9-]{0,62}$/`;
    - `descripcion`: required, string, min:20, max:8000.
    Crea con `solicitante_id = auth id`, `canal_origen = portal_web`, `descripcion_original = descripcion` y
    `descripcion_anonimizada = null`. Responde **201** con `RequerimientoRecurso`.
  - `show`: policy `view` → `RequerimientoDetalleRecurso`.

Soporte de tests nuevo, escrito primero:

`tests/Generador/Modulos/Requerimientos/Soporte/GatekeeperDePrueba.php`
```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Soporte;

use Hefesto\Modulos\Requerimientos\Gatekeeper\ClienteGatekeeper;
use Hefesto\Modulos\Requerimientos\Gatekeeper\GatekeeperNoDisponible;
use Hefesto\Modulos\Requerimientos\Gatekeeper\ResultadoAnalisis;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;

final class GatekeeperDePrueba implements ClienteGatekeeper
{
    public int $llamadas = 0;

    public ?string $falla = null;

    /** @var list<array<string, mixed>> */
    public array $preguntas = [
        ['eje' => 'colision_datos', 'pregunta' => '¿Qué pasa con las ventas activas?', 'tipo' => 'opcion', 'opciones' => ['Omitir', 'Bloquear igual'], 'bloqueante' => true],
        ['eje' => 'criterio_aceptacion', 'pregunta' => '¿Cómo se verifica?', 'tipo' => 'texto', 'opciones' => [], 'bloqueante' => true],
    ];

    public function analizar(Requerimiento $r): ResultadoAnalisis
    {
        $this->llamadas++;
        if ($this->falla !== null) {
            throw new GatekeeperNoDisponible($this->falla);
        }

        return ResultadoAnalisis::desdeRespuesta([
            'descripcion_anonimizada' => 'Bloquear 8 puestos de [PERSONA_1]',
            'entidades_pii' => ['PERSONA' => 1],
            'preguntas' => $this->preguntas,
            'origen' => 'determinista',
        ]);
    }
}
```

`tests/Generador/Modulos/Requerimientos/Portal/ArranquePortal.php`
```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Portal;

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Gatekeeper\ClienteGatekeeper;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Queue;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\GatekeeperDePrueba;

final class ArranquePortal
{
    public const URL = '/api/requerimientos/v1/requerimientos';

    public static function preparar(object $test): void
    {
        Arranque::preparar();
        Queue::fake();
        $test->tenant = 'muni-a';
        app()->instance(ResolutorDeTenant::class, new class($test) implements ResolutorDeTenant
        {
            public function __construct(private object $test) {}

            public function tenantActual(): ?string
            {
                return $this->test->tenant;
            }
        });
        foreach (['view_any_requerimiento', 'create_requerimiento', 'update_requerimiento'] as $p) {
            Permission::findOrCreate($p, 'web');
        }
        Gate::define('step-up-mfa', fn () => false);
        $test->gatekeeper = new GatekeeperDePrueba;
        app()->instance(ClienteGatekeeper::class, $test->gatekeeper);
    }

    /**
     * @param  list<string>  $permisos
     */
    public static function usuario(?string $rol, array $permisos): User
    {
        $u = User::factory()->create();
        if ($permisos !== []) {
            $u->givePermissionTo($permisos);
        }
        if ($rol !== null) {
            Role::findOrCreate($rol, 'web');
            $u->assignRole($rol);
        }

        return $u;
    }

    public static function solicitante(): User
    {
        return self::usuario('solicitante', ['create_requerimiento', 'update_requerimiento']);
    }

    public static function requerimientoDe(User $u, array $extra = []): Requerimiento
    {
        return Requerimiento::create(array_merge([
            'departamento' => 'Rentas', 'solicitante_id' => $u->id, 'sistema_destino' => 'venta-puestos',
            'canal_origen' => 'portal_web', 'descripcion_original' => 'Bloquear 8 puestos de Juan Pérez por conteo',
        ], $extra));
    }
}
```

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

const CLAVES_REQ = ['codigo', 'estado', 'departamento', 'sistema_destino', 'canal_origen', 'descripcion_anonimizada', 'es_emergencia',
    'fecha_limite_regularizacion', 'hash_integridad_sha256', 'version_actual', 'aprobado_en', 'creado_en', 'clarificaciones_pendientes', 'pr'];

it('sin sesión responde 401 y todas las rutas del portal van por web, auth y throttle', function () {
    $this->getJson(ArranquePortal::URL)->assertUnauthorized();
    $this->postJson(ArranquePortal::URL, [])->assertUnauthorized();

    $rutas = collect(Route::getRoutes()->getRoutes())->filter(fn ($r) => str_starts_with($r->uri(), 'api/requerimientos/v1'));
    expect($rutas)->toHaveCount(10);
    foreach ($rutas as $r) {
        expect($r->gatherMiddleware())->toContain('web', 'auth', 'throttle:requerimientos-portal');
    }
    expect(Route::getRoutes()->getByName('requerimientos.portal.analizar')->gatherMiddleware())->toContain('throttle:requerimientos-analizar');
});

it('crea un borrador propio, cifra la descripción y no la expone', function () {
    $u = ArranquePortal::solicitante();
    $texto = 'Bloquear 8 puestos de Juan Pérez por error de conteo';

    $resp = $this->actingAs($u)->postJson(ArranquePortal::URL, [
        'departamento' => 'Rentas', 'sistema_destino' => 'venta-puestos', 'descripcion' => $texto,
    ])->assertCreated();

    expect(array_keys($resp->json('data')))->toBe(CLAVES_REQ)
        ->and($resp->json('data.codigo'))->toMatch('/^REQ-\d{4}-\d{4}$/')
        ->and($resp->json('data.estado'))->toBe('borrador')
        ->and($resp->json('data.canal_origen'))->toBe('portal_web')
        ->and($resp->json('data.clarificaciones_pendientes'))->toBe(0)
        ->and($resp->json('data.pr'))->toBeNull();
    $json = (string) $resp->getContent();
    foreach (['Juan Pérez', 'descripcion_original', 'tenant_id', 'solicitante_id', 'muni-a'] as $prohibido) {
        expect($json)->not->toContain($prohibido);
    }

    $r = Requerimiento::query()->where('codigo', $resp->json('data.codigo'))->firstOrFail();
    expect($r->solicitante_id)->toBe($u->id)
        ->and($r->tenant_id)->toBe('muni-a')
        ->and($r->descripcion_original)->toBe($texto);
    expect((string) DB::table('req_requerimientos')->where('id', $r->id)->value('descripcion_original'))->not->toContain('Juan');
});

it('valida la entrada del borrador', function (array $cuerpo, string $campo) {
    $this->actingAs(ArranquePortal::solicitante())
        ->postJson(ArranquePortal::URL, $cuerpo)
        ->assertUnprocessable()
        ->assertJsonValidationErrors($campo);
})->with([
    'sistema con mayúsculas' => [['departamento' => 'Rentas', 'sistema_destino' => 'Venta Puestos', 'descripcion' => str_repeat('a', 30)], 'sistema_destino'],
    'sistema con ruta' => [['departamento' => 'Rentas', 'sistema_destino' => '../etc', 'descripcion' => str_repeat('a', 30)], 'sistema_destino'],
    'descripción corta' => [['departamento' => 'Rentas', 'sistema_destino' => 'venta-puestos', 'descripcion' => 'corta'], 'descripcion'],
    'descripción larga' => [['departamento' => 'Rentas', 'sistema_destino' => 'venta-puestos', 'descripcion' => str_repeat('a', 8001)], 'descripcion'],
    'sin departamento' => [['sistema_destino' => 'venta-puestos', 'descripcion' => str_repeat('a', 30)], 'departamento'],
    'departamento largo' => [['departamento' => str_repeat('d', 81), 'sistema_destino' => 'venta-puestos', 'descripcion' => str_repeat('a', 30)], 'departamento'],
]);

it('sin permiso de crear responde 403 y no crea', function () {
    $u = ArranquePortal::usuario('solicitante', []);

    $this->actingAs($u)->postJson(ArranquePortal::URL, [
        'departamento' => 'Rentas', 'sistema_destino' => 'venta-puestos', 'descripcion' => str_repeat('a', 30),
    ])->assertForbidden();
    expect(Requerimiento::query()->count())->toBe(0);
});

it('lista solo los propios del tenant, con el PR asociado', function () {
    $u = ArranquePortal::solicitante();
    $otro = ArranquePortal::solicitante();
    $a = ArranquePortal::requerimientoDe($u);
    $b = ArranquePortal::requerimientoDe($u);
    ArranquePortal::requerimientoDe($otro);
    $this->tenant = 'cliente-b';
    ArranquePortal::requerimientoDe($u);
    $this->tenant = 'muni-a';
    RequerimientoTraza::query()->create(['requerimiento_id' => $a->id, 'github_repo' => 'acme/venta-puestos', 'github_pr_number' => 42, 'estado_ci' => 'verde']);

    $resp = $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk();

    expect(collect($resp->json('data'))->pluck('codigo')->all())->toBe([$b->codigo, $a->codigo])
        ->and($resp->json('data.1.pr'))->toBe(['repo' => 'acme/venta-puestos', 'numero' => 42, 'estado_ci' => 'verde'])
        ->and($resp->json('data.0.pr'))->toBeNull()
        ->and($resp->json('meta.per_page'))->toBe(20);
});

it('ver: otro tenant da 404, otro solicitante da 403, triage ve y un código mal formado da 404', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $url = ArranquePortal::URL.'/'.$r->codigo;

    $this->actingAs(ArranquePortal::solicitante())->getJson($url)->assertForbidden();
    $this->actingAs(ArranquePortal::usuario(null, ['view_any_requerimiento']))->getJson($url)->assertOk();
    $this->actingAs($u)->getJson(ArranquePortal::URL.'/REQ-20-1')->assertNotFound();
    $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->id)->assertNotFound();

    $this->tenant = 'cliente-b';
    $this->actingAs($u)->getJson($url)->assertNotFound();
});

it('el detalle trae las clarificaciones y nunca la descripción original', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u, ['descripcion_anonimizada' => 'Bloquear 8 puestos de [PERSONA_1]']);
    RequerimientoClarificacion::query()->create([
        'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => '¿Quién revierte?', 'tipo' => 'texto',
        'opciones_json' => [], 'bloqueante' => true,
    ]);

    $resp = $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo)->assertOk();

    expect(array_keys($resp->json('data')))->toBe([...CLAVES_REQ, 'clarificaciones'])
        ->and($resp->json('data.clarificaciones_pendientes'))->toBe(1)
        ->and(array_keys($resp->json('data.clarificaciones.0')))->toBe(['id', 'eje_tecnico', 'pregunta', 'tipo', 'opciones', 'bloqueante', 'respuesta', 'respondido_en'])
        ->and($resp->json('data.clarificaciones.0.opciones'))->toBe([])
        ->and((string) $resp->getContent())->not->toContain('Juan Pérez');
});
```

Verificación:
- Rojo: `verificar.sh req-api 3 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php'`.
- Verde, el mismo comando sin `--rojo`, y además la suite completa del módulo: `verificar.sh req-api 3 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos'`.

Criterios de aceptación: los tests pasan. El IDOR entre tenants da 404 y el de solicitantes del mismo tenant da 403.
El JSON no expone ni la descripción original ni identificadores internos.

## Tarea 4 — Analizar, responder clarificaciones y vista previa

- `analizar` (POST): policy `update`.
  - Si `estado !== borrador`, responde **409** `{"error":"estado_invalido"}` **sin** llamar al gatekeeper.
  - Llama a `ClienteGatekeeper::analizar($r)` **fuera** de la transacción. Si lanza `GatekeeperNoDisponible`, responde
    **503** `{"error": $e->codigo}` y no cambia nada.
  - Con resultado, en **una** `DB::transaction`:
    1. guarda `descripcion_anonimizada`;
    2. crea una `RequerimientoClarificacion` por pregunta (`eje_tecnico`, `pregunta`, `tipo`, `opciones_json`, `bloqueante`);
    3. ejecuta `RequerimientoTransiciones::ejecutar($r, 'analizar', $user, null, $request->ip())`.
  - Si la transición se rechaza, la transacción se revierte entera (no quedan clarificaciones ni descripción anonimizada)
    y se responde con el mapeo de la Tarea 5.
  - Responde 200 con `RequerimientoDetalleRecurso`.
- `clarificaciones.update` (PUT): policy `update`.
  - Si `estado !== en_clarificacion`, responde **409** `estado_invalido`.
  - La clarificación se busca con `$r->clarificaciones()->whereKey($id)->first()`. Si no es de ese requerimiento, responde **404**.
  - Validación: `respuesta` required, string, max:500. Si `tipo = opcion`, además `Rule::in($opciones)`.
  - Guarda `respuesta`, `respondido_por = auth id` y `respondido_en = now()`. Responde 200 con `ClarificacionRecurso`.
- `vista-previa` (GET): policy `view`. Responde `{"data": {...}}` con claves exactas:
  - `codigo`, `departamento`, `sistema_destino`, `descripcion_anonimizada`;
  - `clarificaciones`: lista de `{eje_tecnico, pregunta, respuesta}`;
  - `clarificaciones_pendientes`, `sellado` (bool) y `huella`.
  `huella` es `hash_integridad_sha256` si está sellado; si no, es
  `ProbanzaRequerimientoService::huella($probanza->snapshot($r))`, la huella que quedaría al aprobar ahora mismo.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

function analizarUrl(Requerimiento $r): string
{
    return ArranquePortal::URL.'/'.$r->codigo.'/analizar';
}

it('analizar guarda lo anonimizado, crea las clarificaciones y pasa a en_clarificacion', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);

    $resp = $this->actingAs($u)->postJson(analizarUrl($r))->assertOk();

    expect($this->gatekeeper->llamadas)->toBe(1)
        ->and($resp->json('data.estado'))->toBe('en_clarificacion')
        ->and($resp->json('data.descripcion_anonimizada'))->toBe('Bloquear 8 puestos de [PERSONA_1]')
        ->and($resp->json('data.clarificaciones_pendientes'))->toBe(2)
        ->and($resp->json('data.clarificaciones'))->toHaveCount(2)
        ->and($resp->json('data.clarificaciones.0.opciones'))->toBe(['Omitir', 'Bloquear igual'])
        ->and((string) $resp->getContent())->not->toContain('Juan Pérez');
    expect($r->fresh()->estado->value)->toBe('en_clarificacion');
});

it('si el gatekeeper falla responde 503 y no cambia nada', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->gatekeeper->falla = 'gatekeeper_no_disponible';

    $this->actingAs($u)->postJson(analizarUrl($r))->assertStatus(503)->assertExactJson(['error' => 'gatekeeper_no_disponible']);

    $fresco = $r->fresh();
    expect($fresco->estado->value)->toBe('borrador')
        ->and($fresco->descripcion_anonimizada)->toBeNull()
        ->and(RequerimientoClarificacion::query()->count())->toBe(0);
});

it('analizar dos veces da 409 sin volver a llamar al gatekeeper', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(analizarUrl($r))->assertOk();

    $this->actingAs($u)->postJson(analizarUrl($r))->assertStatus(409)->assertExactJson(['error' => 'estado_invalido']);
    expect($this->gatekeeper->llamadas)->toBe(1);
});

it('el requerimiento ajeno da 403 y no llega al gatekeeper', function () {
    $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());

    $this->actingAs(ArranquePortal::solicitante())->postJson(analizarUrl($r))->assertForbidden();
    expect($this->gatekeeper->llamadas)->toBe(0);
});

it('sin el rol de la máquina responde 403 role_denied y revierte todo', function () {
    $u = ArranquePortal::usuario(null, ['create_requerimiento', 'update_requerimiento']);
    $r = ArranquePortal::requerimientoDe($u);

    $this->actingAs($u)->postJson(analizarUrl($r))->assertForbidden()->assertExactJson(['error' => 'role_denied']);

    expect($r->fresh()->estado->value)->toBe('borrador')
        ->and($r->fresh()->descripcion_anonimizada)->toBeNull()
        ->and(RequerimientoClarificacion::query()->count())->toBe(0);
});

it('el límite de analizar corta con 429', function () {
    config()->set('requerimientos.portal.analizar_por_minuto', 2);
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);

    $this->actingAs($u)->postJson(analizarUrl($r))->assertOk();
    $this->actingAs($u)->postJson(analizarUrl($r))->assertStatus(409);
    $this->actingAs($u)->postJson(analizarUrl($r))->assertStatus(429);
});

it('responde clarificaciones: valida opción y largo, exige que sean del requerimiento', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(analizarUrl($r))->assertOk();
    [$opcion, $texto] = $r->clarificaciones()->get()->all();
    $base = ArranquePortal::URL.'/'.$r->codigo.'/clarificaciones/';

    $this->actingAs($u)->putJson($base.$opcion->id, ['respuesta' => 'Quizás'])->assertUnprocessable()->assertJsonValidationErrors('respuesta');
    $this->actingAs($u)->putJson($base.$texto->id, ['respuesta' => str_repeat('x', 501)])->assertUnprocessable()->assertJsonValidationErrors('respuesta');

    $ok = $this->actingAs($u)->putJson($base.$opcion->id, ['respuesta' => 'Omitir'])->assertOk();
    expect($ok->json('data.respuesta'))->toBe('Omitir')
        ->and($opcion->fresh()->respondido_por)->toBe($u->id)
        ->and($opcion->fresh()->respondido_en)->not->toBeNull();

    $otro = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(analizarUrl($otro))->assertOk();
    $ajena = $otro->clarificaciones()->firstOrFail();
    $this->actingAs($u)->putJson($base.$ajena->id, ['respuesta' => 'Omitir'])->assertNotFound();
});

it('responder fuera de en_clarificacion da 409', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $c = RequerimientoClarificacion::query()->create([
        'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
    ]);

    $this->actingAs($u)->putJson(ArranquePortal::URL.'/'.$r->codigo.'/clarificaciones/'.$c->id, ['respuesta' => 'x'])
        ->assertStatus(409)->assertExactJson(['error' => 'estado_invalido']);
});

it('la vista previa resume y entrega la huella que quedaría al aprobar', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(analizarUrl($r))->assertOk();

    $resp = $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo.'/vista-previa')->assertOk();

    $probanza = app(ProbanzaRequerimientoService::class);
    expect(array_keys($resp->json('data')))->toBe(['codigo', 'departamento', 'sistema_destino', 'descripcion_anonimizada', 'clarificaciones', 'clarificaciones_pendientes', 'sellado', 'huella'])
        ->and($resp->json('data.sellado'))->toBeFalse()
        ->and($resp->json('data.clarificaciones_pendientes'))->toBe(2)
        ->and($resp->json('data.clarificaciones.0'))->toBe(['eje_tecnico' => 'colision_datos', 'pregunta' => '¿Qué pasa con las ventas activas?', 'respuesta' => null])
        ->and($resp->json('data.huella'))->toBe(ProbanzaRequerimientoService::huella($probanza->snapshot($r->fresh())))
        ->and((string) $resp->getContent())->not->toContain('Juan Pérez');
});
```

Verificación:
- Rojo: `verificar.sh req-api 4 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php'`.
- Verde: el mismo comando sin `--rojo`.

Criterios de aceptación: el test pasa. Un fallo del gatekeeper o de la máquina no deja estado a medias.

## Tarea 5 — Aprobar, emergencia y comprobante

- Mapeo de `TransicionRechazada` en todas las rutas, en un solo helper (`src/Http/Portal/RespuestaDeRechazo.php`).
  El cuerpo siempre es `{"error": $e->codigo}`:
  - `tenant_denied`, `role_denied` y `step_up_required` → **403**;
  - `reason_required` → **422**;
  - `invalid_from`, `guard_failed` y `unknown_transition` → **409**.
- `aprobar` (POST): policy `update`. Ejecuta `aprobar` y responde 200 con `RequerimientoRecurso` (ya sellado por el núcleo).
- `emergencia` (POST): policy `view`. Valida `motivo` como required, string, `min:config('requerimientos.motivo_minimo')`
  y max:500. Ejecuta `activar_emergencia` con ese motivo y la IP, y responde 200 con `RequerimientoRecurso`.
- `comprobante` (GET): policy `view`. Si `estado !== desplegado_auditado`, responde **409** `{"error":"no_desplegado"}`.
  - Si está desplegado, responde con `Content-Disposition: attachment; filename="<codigo>.json"` y el cuerpo
    `{"comprobante": {...}, "firma": "<hex>"}`.
  - `comprobante` lleva las claves `codigo`, `estado`, `version_actual`, `hash_integridad_sha256`, `aprobado_en` (ISO),
    `verificado` (`ProbanzaRequerimientoService::verificar`), `trazas` (lista de `{repo, rama, pr, commit_sha,
    audit_lote_id, estado_ci}`) y `emitido_en` (ISO).
  - La firma se calcula como
    `hash_hmac('sha256', ProbanzaRequerimientoService::canonico($comprobante), 'requerimientos-comprobante:'.config('app.key'))`.
- `comprobante.pdf` (GET): las mismas reglas.
  - Genera `Pdf::loadView('requerimientos::comprobante-pdf', [...])->download("<codigo>.pdf")`.
  - La vista `resources/views/comprobante-pdf.blade.php` va con CSS en línea, sin recursos remotos y sin la descripción
    original. Muestra la marca `config('requerimientos.comprobante.marca')`, el código, la versión, el hash, la fecha de
    aprobación, el estado, los PR y la firma.
  - En `config/requerimientos.php` se agrega `'comprobante' => ['marca' => env('REQUERIMIENTOS_MARCA', 'Hefesto')]`.
    La marca es neutra por defecto; la entidad la cambia por `.env`.
  - Las variables de la vista: `codigo`, `estado`, `version`, `hash`, `aprobadoEn`, `trazas`, `firma` y `marca`.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php`
```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => ArranquePortal::preparar($this));

function listoParaAprobar(object $test, User $u): Requerimiento
{
    $r = ArranquePortal::requerimientoDe($u);
    $test->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/analizar')->assertOk();
    foreach ($r->clarificaciones()->get() as $c) {
        $test->actingAs($u)->putJson(ArranquePortal::URL.'/'.$r->codigo.'/clarificaciones/'.$c->id, ['respuesta' => $c->tipo->value === 'opcion' ? 'Omitir' : 'Se ve el puesto bloqueado'])->assertOk();
    }

    return $r->fresh();
}

function desplegado(Requerimiento $r): void
{
    RequerimientoTraza::query()->create(['requerimiento_id' => $r->id, 'github_repo' => 'acme/venta-puestos', 'github_branch' => 'feat/req-x',
        'github_pr_number' => 7, 'commit_sha' => str_repeat('a', 40), 'estado_ci' => 'mergeado', 'audit_lote_id' => 'lote-1']);
    DB::table('req_requerimientos')->where('id', $r->id)->update(['estado' => 'desplegado_auditado']);
}

it('aprobar con preguntas pendientes da 409 guard_failed y no sella', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/analizar')->assertOk();

    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertStatus(409)->assertExactJson(['error' => 'guard_failed']);
    expect($r->fresh()->hash_integridad_sha256)->toBeNull();
});

it('aprobar sella SHA-256 y devuelve el código', function () {
    $u = ArranquePortal::solicitante();
    $r = listoParaAprobar($this, $u);

    $resp = $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertOk();

    $fresco = $r->fresh();
    expect($resp->json('data.estado'))->toBe('aprobado_solicitante')
        ->and($resp->json('data.codigo'))->toBe($r->codigo)
        ->and($resp->json('data.hash_integridad_sha256'))->toMatch('/^[0-9a-f]{64}$/')
        ->and($resp->json('data.hash_integridad_sha256'))->toBe($fresco->hash_integridad_sha256)
        ->and($resp->json('data.version_actual'))->toBe('1.0')
        ->and(app(ProbanzaRequerimientoService::class)->verificar($fresco))->toBeTrue();
});

it('aprobar el ajeno da 403', function () {
    $r = listoParaAprobar($this, ArranquePortal::solicitante());

    $this->actingAs(ArranquePortal::solicitante())->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertForbidden();
    expect($r->fresh()->hash_integridad_sha256)->toBeNull();
});

it('emergencia: rol, step-up MFA y motivo', function () {
    $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
    $url = ArranquePortal::URL.'/'.$r->codigo.'/emergencia';
    $motivo = 'Conteo erróneo en El Molino, se bloquea ya';
    $admin = ArranquePortal::usuario('administrador', ['view_any_requerimiento']);

    $this->actingAs(ArranquePortal::usuario('solicitante', ['view_any_requerimiento']))->postJson($url, ['motivo' => $motivo])
        ->assertForbidden()->assertExactJson(['error' => 'role_denied']);
    $this->actingAs($admin)->postJson($url, ['motivo' => $motivo])->assertForbidden()->assertExactJson(['error' => 'step_up_required']);
    $this->actingAs($admin)->postJson($url, ['motivo' => 'corto'])->assertUnprocessable()->assertJsonValidationErrors('motivo');
    expect($r->fresh()->estado->value)->toBe('borrador');

    Gate::define('step-up-mfa', fn () => true);
    $resp = $this->actingAs($admin)->postJson($url, ['motivo' => $motivo])->assertOk();

    $fresco = $r->fresh();
    expect($resp->json('data.estado'))->toBe('emergencia_fast_track')
        ->and($resp->json('data.es_emergencia'))->toBeTrue()
        ->and($fresco->fecha_limite_regularizacion->diffInMinutes(now()->addHours(24), true))->toBeLessThan(2)
        ->and(RequerimientoEvento::query()->withoutGlobalScopes()->where('requerimiento_id', $r->id)->where('transicion', 'activar_emergencia')->value('motivo'))->toBe($motivo);
});

it('comprobante: 409 antes de desplegar; después JSON firmado y verificable', function () {
    $u = ArranquePortal::solicitante();
    $r = listoParaAprobar($this, $u);
    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertOk();
    $url = ArranquePortal::URL.'/'.$r->codigo.'/comprobante';

    $this->actingAs($u)->getJson($url)->assertStatus(409)->assertExactJson(['error' => 'no_desplegado']);

    desplegado($r);
    $resp = $this->actingAs($u)->getJson($url)->assertOk();

    expect($resp->headers->get('Content-Disposition'))->toContain('attachment')->toContain($r->codigo.'.json');
    $c = $resp->json('comprobante');
    expect(array_keys($c))->toBe(['codigo', 'estado', 'version_actual', 'hash_integridad_sha256', 'aprobado_en', 'verificado', 'trazas', 'emitido_en'])
        ->and($c['codigo'])->toBe($r->codigo)
        ->and($c['estado'])->toBe('desplegado_auditado')
        ->and($c['hash_integridad_sha256'])->toBe($r->fresh()->hash_integridad_sha256)
        ->and($c['verificado'])->toBeTrue()
        ->and($c['trazas'][0])->toBe(['repo' => 'acme/venta-puestos', 'rama' => 'feat/req-x', 'pr' => 7, 'commit_sha' => str_repeat('a', 40), 'audit_lote_id' => 'lote-1', 'estado_ci' => 'mergeado'])
        ->and($resp->json('firma'))->toBe(hash_hmac('sha256', ProbanzaRequerimientoService::canonico($c), 'requerimientos-comprobante:'.config('app.key')))
        ->and((string) $resp->getContent())->not->toContain('Juan Pérez');

    $this->tenant = 'cliente-b';
    $this->actingAs($u)->getJson($url)->assertNotFound();
});

it('comprobante PDF: binario descargable y vista sin descripción original', function () {
    $u = ArranquePortal::solicitante();
    $r = listoParaAprobar($this, $u);
    $this->actingAs($u)->postJson(ArranquePortal::URL.'/'.$r->codigo.'/aprobar')->assertOk();
    $pdfUrl = ArranquePortal::URL.'/'.$r->codigo.'/comprobante.pdf';

    $this->actingAs($u)->get($pdfUrl, ['Accept' => 'application/json'])->assertStatus(409);

    desplegado($r);
    $resp = $this->actingAs($u)->get($pdfUrl)->assertOk();
    expect($resp->headers->get('Content-Type'))->toContain('application/pdf')
        ->and($resp->headers->get('Content-Disposition'))->toContain($r->codigo.'.pdf')
        ->and(str_starts_with((string) $resp->getContent(), '%PDF'))->toBeTrue();

    $html = view('requerimientos::comprobante-pdf', [
        'codigo' => $r->codigo, 'estado' => 'desplegado_auditado', 'version' => '1.0', 'hash' => $r->fresh()->hash_integridad_sha256,
        'aprobadoEn' => now()->toIso8601String(), 'trazas' => [], 'firma' => 'f', 'marca' => 'Hefesto',
    ])->render();
    expect($html)->toContain($r->codigo)->toContain($r->fresh()->hash_integridad_sha256)->toContain('Hefesto')
        ->not->toContain('Juan Pérez')->not->toContain('http://')->not->toContain('https://');
});
```

Verificación:
- Rojo: `verificar.sh req-api 5 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php'`.
- Verde: el mismo comando sin `--rojo`.

Criterios de aceptación: el test pasa. La firma se puede recalcular con el JSON entregado. Ningún comprobante sale antes
de `desplegado_auditado`.

## Tarea 6 — Contrato OpenAPI versionado y test de deriva

- `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json` (OpenAPI **3.1.0**), siguiendo el patrón de
  `schemas/openapi/headless-v1.json`:
  - `info.title` es "Hefesto Requerimientos — API del portal", con `info.version` `1.0.0` y `x-hefesto.apiVersion` `v1`.
  - `servers: [{"url": "/api/requerimientos/v1"}]`.
  - `components.securitySchemes`:
    - `sessionCookie`: `{type: apiKey, in: cookie, name: <nombre de la cookie de sesión de Laravel; la descripción aclara que depende de SESSION_COOKIE>}`;
    - `xsrfHeader`: `{type: apiKey, in: header, name: X-XSRF-TOKEN}`.
  - `security` global: `[{"sessionCookie": [], "xsrfHeader": []}]`.
  - Un path por ruta de la Tarea 3, con estos `operationId`:
    - GET `/requerimientos` → `listarRequerimientos`;
    - POST `/requerimientos` → `crearRequerimiento`;
    - GET `/requerimientos/{codigo}` → `verRequerimiento`;
    - POST `/requerimientos/{codigo}/analizar` → `analizarRequerimiento`;
    - PUT `/requerimientos/{codigo}/clarificaciones/{clarificacion}` → `responderClarificacion`;
    - GET `/requerimientos/{codigo}/vista-previa` → `verVistaPrevia`;
    - POST `/requerimientos/{codigo}/aprobar` → `aprobarRequerimiento`;
    - POST `/requerimientos/{codigo}/emergencia` → `activarEmergencia`;
    - GET `/requerimientos/{codigo}/comprobante` → `descargarComprobante`;
    - GET `/requerimientos/{codigo}/comprobante.pdf` → `descargarComprobantePdf`.
  - Cada operación declara sus respuestas: 200/201, 401, 403, 404, 409, 422, 429 y 503 según corresponda, todas con el
    esquema `Error` `{error: string}` o el de validación de Laravel.
  - `components.schemas` define `Requerimiento` (las 14 claves de la Tarea 3), `RequerimientoDetalle` (las 14 más
    `clarificaciones`), `Clarificacion`, `VistaPrevia`, `Comprobante` y `Error`. Las propiedades llevan `type` y `enum`
    donde aplica: `estado` con los 7 valores y `eje_tecnico` con los 5.
- `presets/modulos/requerimientos/README.md`: sección «API del portal», que cubre la autenticación por sesión + XSRF, las
  variables `REQUERIMIENTOS_GATEKEEPER_URL`, `REQUERIMIENTOS_GATEKEEPER_TOKEN` y `REQUERIMIENTOS_MARCA`, la ruta del
  contrato `resources/openapi/requerimientos-v1.json`, y que el portal Astro se sirve en el mismo origen.

Test nuevo, escrito primero: `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php`
```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Illuminate\Support\Facades\Route;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(function () {
    ArranquePortal::preparar($this);
    $this->contrato = json_decode((string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/resources/openapi/requerimientos-v1.json')), true, flags: JSON_THROW_ON_ERROR);
});

const OPERACIONES = [
    'GET /requerimientos' => 'listarRequerimientos',
    'POST /requerimientos' => 'crearRequerimiento',
    'GET /requerimientos/{codigo}' => 'verRequerimiento',
    'POST /requerimientos/{codigo}/analizar' => 'analizarRequerimiento',
    'PUT /requerimientos/{codigo}/clarificaciones/{clarificacion}' => 'responderClarificacion',
    'GET /requerimientos/{codigo}/vista-previa' => 'verVistaPrevia',
    'POST /requerimientos/{codigo}/aprobar' => 'aprobarRequerimiento',
    'POST /requerimientos/{codigo}/emergencia' => 'activarEmergencia',
    'GET /requerimientos/{codigo}/comprobante' => 'descargarComprobante',
    'GET /requerimientos/{codigo}/comprobante.pdf' => 'descargarComprobantePdf',
];

it('declara versión, servidor y seguridad por sesión + XSRF', function () {
    $c = $this->contrato;
    expect($c['openapi'])->toBe('3.1.0')
        ->and($c['info']['version'])->toBe('1.0.0')
        ->and($c['x-hefesto']['apiVersion'])->toBe('v1')
        ->and($c['servers'][0]['url'])->toBe('/api/requerimientos/v1')
        ->and($c['components']['securitySchemes']['sessionCookie']['type'])->toBe('apiKey')
        ->and($c['components']['securitySchemes']['sessionCookie']['in'])->toBe('cookie')
        ->and($c['components']['securitySchemes']['xsrfHeader'])->toMatchArray(['type' => 'apiKey', 'in' => 'header', 'name' => 'X-XSRF-TOKEN'])
        ->and($c['security'])->toBe([['sessionCookie' => [], 'xsrfHeader' => []]]);
});

it('las rutas reales y el contrato coinciden, con los operationId fijados', function () {
    $reales = [];
    foreach (Route::getRoutes()->getRoutes() as $r) {
        if (! str_starts_with($r->uri(), 'api/requerimientos/v1/')) {
            continue;
        }
        foreach (array_diff($r->methods(), ['HEAD']) as $m) {
            $reales[] = $m.' '.substr($r->uri(), strlen('api/requerimientos/v1'));
        }
    }
    $contrato = [];
    foreach ($this->contrato['paths'] as $path => $ops) {
        foreach ($ops as $metodo => $op) {
            if (in_array($metodo, ['get', 'post', 'put', 'patch', 'delete'], true)) {
                $contrato[strtoupper($metodo).' '.$path] = $op['operationId'];
            }
        }
    }
    sort($reales);
    $esperado = array_keys(OPERACIONES);
    sort($esperado);
    ksort($contrato);
    $ops = OPERACIONES;
    ksort($ops);

    expect($reales)->toBe($esperado)
        ->and($contrato)->toBe($ops);
});

it('los esquemas calzan con lo que responde la API y no nombran datos internos', function () {
    $u = ArranquePortal::solicitante();
    $r = ArranquePortal::requerimientoDe($u);
    RequerimientoClarificacion::query()->create([
        'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
    ]);
    $s = $this->contrato['components']['schemas'];

    $lista = $this->actingAs($u)->getJson(ArranquePortal::URL)->assertOk()->json('data.0');
    $detalle = $this->actingAs($u)->getJson(ArranquePortal::URL.'/'.$r->codigo)->assertOk()->json('data');

    expect(array_keys($s['Requerimiento']['properties']))->toBe(array_keys($lista))
        ->and(array_keys($s['RequerimientoDetalle']['properties']))->toBe(array_keys($detalle))
        ->and(array_keys($s['Clarificacion']['properties']))->toBe(array_keys($detalle['clarificaciones'][0]))
        ->and($s['Requerimiento']['properties']['estado']['enum'])->toBe(['borrador', 'en_clarificacion', 'aprobado_solicitante', 'en_construccion', 'desplegado_auditado', 'emergencia_fast_track', 'regularizacion_vencida']);

    $texto = json_encode($this->contrato, JSON_THROW_ON_ERROR);
    foreach (['descripcion_original', 'tenant_id', 'solicitante_id', 'borrador_tsp', 'especificacion_json'] as $prohibido) {
        expect($texto)->not->toContain($prohibido);
    }
});

it('el README documenta la API del portal', function () {
    $readme = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/README.md'));

    expect($readme)->toContain('API del portal')
        ->toContain('REQUERIMIENTOS_GATEKEEPER_URL')
        ->toContain('REQUERIMIENTOS_GATEKEEPER_TOKEN')
        ->toContain('REQUERIMIENTOS_MARCA')
        ->toContain('resources/openapi/requerimientos-v1.json')
        ->toContain('X-XSRF-TOKEN');
});
```

Verificación:
- Rojo: `verificar.sh req-api 6 --rojo 'bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`.
- Verde: el mismo comando sin `--rojo`.

Criterios de aceptación: el test pasa. Agregar o quitar una ruta, o cambiar una clave de respuesta, rompe el test de deriva.

## Verificación final

Cada paso se registra con `verificar.sh req-api final '<comando>'`:
- `bash .superpowers/minimax/req-api/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos (los de humo se saltan).
- `bash .superpowers/minimax/req-api/pest.sh tests/Generador/LosTestsDelGeneradorNoViajanTest.php` → pasa. Si el archivo no
  existe, se omite y se deja dicho en `verificacion.txt`.
- `vendor/bin/phpstan analyse -c .superpowers/minimax/req-api/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos` → `[OK] No errors`.
- `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → passed.
- `red-team-fuzzer .` → salida 0.
- `universal-pattern-detector --with-semgrep .` → sin hallazgos ALTO.
- `bash .superpowers/minimax/req-api/limpiar.sh`.

Commits: uno por tarea, con `git commit --only -- <rutas>`, en español y sin atribución a la IA. Nada de push.

## Fuera de alcance

- La UI del portal (Astro + React y `<HefestoFlow />`), que se genera con v0 contra este contrato cuando César reconecte v0.
- La generación del cliente TypeScript desde `requerimientos-v1.json`, que va con la UI.
- Sanctum o tokens personales.
- Las transiciones `construir`, `regularizar` y `regularizar_tardio` desde el portal, que siguen en el panel Filament.
- El registro del módulo en `AdminPanelProvider` o en las rutas de la app (`module add`).
- Push, PR y CI.

PLAN_LISTO
