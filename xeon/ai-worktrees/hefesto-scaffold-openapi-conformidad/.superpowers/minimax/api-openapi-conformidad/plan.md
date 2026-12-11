# Plan: las respuestas de la API headless se validan contra su contrato OpenAPI (pruebas faltantes §3b, carril 13)

Repo: `hefesto-scaffold` (el núcleo; **no** `hefesto-portal`: en el portal `routes/api.php:19` tiene el grupo vacío y no
hay contrato) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-openapi-conformidad` · rama
`feature/api-openapi-conformidad`, creada desde `origin/develop` (a62d497a). Viene de la spec
`docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md` (worktree `hefesto-spec-pruebas-faltantes`),
riesgo #10, §2.2 punto 2 y §2.3: «cada respuesta de `/schema`, `/resources` y del CRUD de un recurso semilla se valida
contra `headless-v1.json`», «cada ruta de `api.php` bajo el prefijo tiene su `operationId` en el documento, y
viceversa» y «romper a mano un campo de `headless-v1.json` pone rojo al menos un test de conformidad».

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git -c core.fsmonitor=false commit --only -- <rutas>`. Nada de push, PR ni merge. Nunca `git stash`.
- No leer `.env` ni `.env.*`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- Los tests corren con `~/.local/state/scaffold-openapi/pest.sh [args de pest]`. No uses `make test`.
- Antes de la Tarea 1, si no hay `vendor/`:
  `~/bin/carga-segura scaffold-openapi-composer -- composer install --no-interaction --no-progress`.
- **Única dependencia permitida**: `opis/json-schema` como dependencia de desarrollo (Tarea 1). Ninguna otra
  dependencia se agrega, sube ni baja. Si `composer require` intenta actualizar otro paquete, detente y escribe
  `bloqueo.md`.
- Los tests de aceptación se copian tal cual. Solo se permite pasarles `./vendor/bin/pint <archivo>` (formato, sin
  tocar aserciones).
- No tocar `app/Http/Middleware/EnsureVpnOrTunnelAccess.php` ni `routes/api.php`: el carril
  `api-headless-matriz-token` (matriz del token y `throttle`) trabaja ahí.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.

## Diagnóstico

- El contrato es `schemas/openapi/headless-v1.json` (OpenAPI 3.1.0, `info.version` 1.0.0). Lo sirve
  `AutoFilamentApiController::openapi()` (`app/Http/Controllers/Api/V1/AutoFilamentApiController.php:94-116`) y lo
  copia byte a byte el preset Astro (`presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`; la
  igualdad ya la vigila `tests/Generador/FrontendAstroReactTest.php:174-201`).
- Rutas bajo `api/v1` (`routes/api.php:34-38` el webhook; `:44-56` el grupo con token): `GET openapi.json`,
  `GET schema`, `GET|POST resources/{resource}`, `GET|PUT|PATCH|DELETE resources/{resource}/{slugOrId}` y
  `POST webhooks/cms`. Son las mismas nueve operaciones del documento.
- Hoy ningún test valida un cuerpo contra el documento: `HeadlessApiAutoEndpointsTest.php:58-80` solo mira algunos
  `operationId` y claves sueltas.
- No hay validador de JSON Schema en `composer.lock`: solo `nette/schema`, `filament/schemas`, `guzzlehttp/psr7` y
  `nyholm/psr7`.
- Las respuestas reales que **no** cumplen el documento (leídas en el código; la Tarea 2 las deja en rojo primero):
  1. `POST /resources/{resource}` con un recurso inexistente responde 404 (`AutoFilamentApiController.php:200-204`,
     `:326-332`), pero `createResource` declara solo 201, 401, 403 y 422 (`headless-v1.json:94-102`).
  2. El webhook desde una IP fuera de la VPN responde `403 network_restricted` (middleware en modo `webhook`,
     `EnsureVpnOrTunnelAccess.php:31-35` y `:113-125`), pero `receiveCmsRebuildWebhook` no declara 403
     (`headless-v1.json:44-50`).
  3. Los errores del webhook no traen `message`, y `ErrorResponse` lo exige (`headless-v1.json:191`):
     `{"error":"rebuild_disabled"}` 404 (`CmsRebuildWebhookController.php:23-25`), `{"error":<motivo>}` 401
     (`:27-31`) y `{"error":"invalid_payload","messages":{…}}` 422 (`:41-43`).
- Elección del validador (§2.2 pide decidir con evidencia):
  - **`opis/json-schema` `^2.6.3`**. Versión verificada el 1-dic con `composer show --available opis/json-schema`:
    la más nueva estable es 2.6.3. Requiere `php ^7.4 || ^8.0`, `ext-json`, `opis/uri ^1.0` y `opis/string ^2.1`.
    Licencia Apache-2.0. Implementa JSON Schema 2020-12, que es el dialecto de los esquemas de OpenAPI 3.1 (`type`
    en lista, `const`), y resuelve `$ref` dentro de un documento registrado sin salir a la red.
  - Descartado: `league/openapi-psr7-validator`. Depende de `cebe/php-openapi`, que está orientado a OpenAPI 3.0, y
    el contrato usa construcciones de 3.1 (`"type": ["string", "integer"]`, `const`). Esto no se verificó corriendo
    el paquete: por eso no se instala.
  - Antes de escribir el helper, confirma la API de opis 2.x con context7 (`/opis/json-schema`):
    `new Validator`, `$validator->resolver()->registerRaw($json, $id)`, `$validator->validate($datos, $esquema)`,
    `$resultado->isValid()`, `$resultado->error()` y `(new ErrorFormatter)->format($error)`. Si alguna firma
    difiere, ajusta **solo** `tests/Support/ContratoOpenApi.php`, nunca los tests.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Basta una clase de apoyo de pruebas, que carga el documento y
  valida una respuesta, y unos tests que la usan. Un patrón no agregaría nada.

## Tarea 1: validador de contrato y conformidad de lo que hoy responde bien

### Archivo de apoyo (nuevo `tests/Support/ContratoOpenApi.php`, crearlo tal cual salvo lo dicho sobre la API de opis)

```php
<?php

declare(strict_types=1);

namespace Tests\Support;

use Illuminate\Testing\TestResponse;
use Opis\JsonSchema\Errors\ErrorFormatter;
use Opis\JsonSchema\Validator;
use RuntimeException;
use stdClass;

/**
 * Valida respuestas reales de la API headless contra el contrato OpenAPI 3.1
 * (`schemas/openapi/headless-v1.json`). Los esquemas de OpenAPI 3.1 son JSON
 * Schema 2020-12: el documento se registra con un id local y las referencias
 * `#/components/...` se resuelven ahí, sin red.
 */
final class ContratoOpenApi
{
    private const string ID = 'https://contrato.hefesto.invalid/headless-v1.json';

    private const array METODOS = ['get', 'post', 'put', 'patch', 'delete'];

    private stdClass $documento;

    private Validator $validador;

    public function __construct(?string $ruta = null)
    {
        $crudo = (string) file_get_contents($ruta ?? base_path('schemas/openapi/headless-v1.json'));
        $documento = json_decode($crudo, false, 512, JSON_THROW_ON_ERROR);

        if (! $documento instanceof stdClass || ! ($documento->paths ?? null) instanceof stdClass) {
            throw new RuntimeException('El contrato OpenAPI no trae «paths».');
        }

        $this->documento = $documento;
        $this->validador = new Validator;
        $this->validador->setMaxErrors(20);
        $this->validador->resolver()->registerRaw($crudo, self::ID);
    }

    /** @return list<string> «MÉTODO /ruta» de cada operación declarada, ordenadas. */
    public function operaciones(): array
    {
        $operaciones = [];

        foreach (get_object_vars($this->documento->paths) as $ruta => $item) {
            foreach (self::METODOS as $metodo) {
                if ($item instanceof stdClass && isset($item->{$metodo})) {
                    $operaciones[] = strtoupper($metodo).' '.$ruta;
                }
            }
        }

        sort($operaciones);

        return $operaciones;
    }

    /**
     * Exige que el estado esté declarado para la operación, que el Content-Type
     * sea uno de los declarados y que el cuerpo cumpla el esquema. Devuelve el estado.
     */
    public function exigir(string $metodo, string $ruta, TestResponse $respuesta): int
    {
        $operacion = $this->documento->paths->{$ruta}->{strtolower($metodo)} ?? null;

        if (! $operacion instanceof stdClass) {
            throw new RuntimeException("El contrato no declara {$metodo} {$ruta}.");
        }

        $estado = $respuesta->getStatusCode();
        $declarada = $operacion->responses->{(string) $estado} ?? null;

        if (! $declarada instanceof stdClass) {
            throw new RuntimeException("{$metodo} {$ruta} respondió {$estado}, que el contrato no declara.");
        }

        if (is_string($declarada->{'$ref'} ?? null)) {
            $declarada = $this->puntero($declarada->{'$ref'});
        }

        $tipo = (string) $respuesta->headers->get('Content-Type');
        $esquema = $declarada->content->{$tipo}->schema ?? null;

        if (! $esquema instanceof stdClass) {
            throw new RuntimeException("{$metodo} {$ruta} {$estado}: el contrato no declara el Content-Type «{$tipo}».");
        }

        $datos = json_decode((string) $respuesta->getContent(), false, 512, JSON_THROW_ON_ERROR);
        $resultado = $this->validador->validate($datos, $this->anclar($esquema));

        if (! $resultado->isValid()) {
            $error = $resultado->error();
            $detalle = $error === null ? [] : (new ErrorFormatter)->format($error);

            throw new RuntimeException("{$metodo} {$ruta} {$estado} no cumple el contrato: "
                .json_encode($detalle, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
        }

        return $estado;
    }

    private function puntero(string $referencia): stdClass
    {
        $nodo = $this->documento;

        foreach (explode('/', ltrim(substr($referencia, 1), '/')) as $parte) {
            $clave = str_replace(['~1', '~0'], ['/', '~'], $parte);

            if (! $nodo instanceof stdClass || ! property_exists($nodo, $clave)) {
                throw new RuntimeException("Referencia rota en el contrato: {$referencia}.");
            }

            $nodo = $nodo->{$clave};
        }

        if (! $nodo instanceof stdClass) {
            throw new RuntimeException("La referencia {$referencia} no apunta a un objeto.");
        }

        return $nodo;
    }

    /** Copia el esquema con cada `$ref` interno («#/…») anclado al documento registrado. */
    private function anclar(mixed $nodo): mixed
    {
        if ($nodo instanceof stdClass) {
            $copia = new stdClass;

            foreach (get_object_vars($nodo) as $clave => $valor) {
                $copia->{$clave} = $clave === '$ref' && is_string($valor) && str_starts_with($valor, '#')
                    ? self::ID.$valor
                    : $this->anclar($valor);
            }

            return $copia;
        }

        if (is_array($nodo)) {
            return array_map(fn (mixed $valor): mixed => $this->anclar($valor), $nodo);
        }

        return $nodo;
    }
}
```

### Test de aceptación (archivo nuevo `tests/Feature/HeadlessApiConformidadOpenApiTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\OnboardingTour;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Route;
use Illuminate\Testing\TestResponse;
use Tests\Support\ContratoOpenApi;

/*
 * Conformidad de la API headless con su contrato OpenAPI (pruebas faltantes §2.2-2):
 * cada respuesta real (éxito y error) tiene que estar declarada en
 * schemas/openapi/headless-v1.json y cumplir su esquema; cada ruta bajo /api/v1
 * tiene su operación en el documento, y viceversa.
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10', '127.0.0.1/32']);
    config()->set('headless.writable_resources', ['onboarding-tours']);
    config()->set('headless.publication_filters', []);
    config()->set('headless.allowed_resources', ['onboarding-tours']);
    config()->set('headless.rebuild.enabled', true);
    config()->set('headless.rebuild.webhook_secret', 'secret-for-cms-webhook-32-bytes-long');
    config()->set('headless.rebuild.github_repo', 'organizacion/frontend-astro');
    config()->set('headless.rebuild.github_token', 'gh-token');
    config()->set('headless.rebuild.cloudflare_deploy_hook', null);
    Http::fake(['api.github.com/*' => Http::response([], 204)]);

    $this->contrato = new ContratoOpenApi;
    $this->lector = HeadlessApiToken::issue('conformidad-lector', ['read:ssg'])['plainTextToken'];
    $this->escritor = HeadlessApiToken::issue('conformidad-escritor', ['read:ssg', 'write:cms'])['plainTextToken'];

    $this->tour = OnboardingTour::query()->create([
        'name' => 'Recorrido Vecinal',
        'system' => 'recorrido-vecinal',
        'role' => 'vecino',
        'surface' => 'app',
        'active' => true,
    ]);
});

/**
 * @param  array<string, mixed>  $datos
 * @param  array<string, string>  $cabeceras
 */
function pedidoDeConformidad(string $metodo, string $uri, ?string $token, array $datos = [], string $ip = '100.64.0.15', array $cabeceras = []): TestResponse
{
    $prueba = test()->withServerVariables(['REMOTE_ADDR' => $ip]);
    $prueba = $token === null ? $prueba->withoutToken() : $prueba->withToken($token);

    return $prueba->json($metodo, $uri, $datos, $cabeceras);
}

/**
 * @param  array<string, mixed>  $payload
 * @return array<string, string>
 */
function firmaCmsDeConformidad(array $payload, string $eventId): array
{
    $timestamp = (string) now()->timestamp;
    $cuerpo = json_encode($payload, JSON_THROW_ON_ERROR);

    return [
        'X-Hefesto-Event-Id' => $eventId,
        'X-Hefesto-Timestamp' => $timestamp,
        'X-Hefesto-Signature' => 'sha256='.hash_hmac('sha256', $timestamp.'.'.$eventId.'.'.$cuerpo, 'secret-for-cms-webhook-32-bytes-long'),
    ];
}

/** Escribe una copia alterada del contrato y devuelve su ruta (el test la borra). */
function contratoAlterado(callable $alterar): string
{
    $documento = json_decode((string) file_get_contents(base_path('schemas/openapi/headless-v1.json')), false, 512, JSON_THROW_ON_ERROR);
    $alterar($documento);
    $ruta = (string) tempnam(sys_get_temp_dir(), 'contrato-');
    file_put_contents($ruta, json_encode($documento, JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));

    return $ruta;
}

it('cada ruta bajo /api/v1 tiene su operación en el contrato, y cada operación del contrato tiene su ruta', function (): void {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn (Illuminate\Routing\Route $ruta): bool => str_starts_with($ruta->uri(), 'api/v1/'))
        ->flatMap(fn (Illuminate\Routing\Route $ruta): array => collect($ruta->methods())
            ->reject(fn (string $metodo): bool => $metodo === 'HEAD')
            ->map(fn (string $metodo): string => $metodo.' '.substr($ruta->uri(), strlen('api/v1')))
            ->all())
        ->sort()
        ->values()
        ->all();

    expect($rutas)->toBe($this->contrato->operaciones())
        ->and($rutas)->toHaveCount(9);
});

it('las lecturas cumplen el contrato', function (): void {
    expect($this->contrato->exigir('GET', '/openapi.json', pedidoDeConformidad('GET', '/api/v1/openapi.json', $this->lector)))->toBe(200)
        ->and($this->contrato->exigir('GET', '/schema', pedidoDeConformidad('GET', '/api/v1/schema', $this->lector)))->toBe(200)
        ->and($this->contrato->exigir('GET', '/resources/{resource}', pedidoDeConformidad('GET', '/api/v1/resources/onboarding-tours?limit=10&page=1', $this->lector)))->toBe(200)
        ->and($this->contrato->exigir('GET', '/resources/{resource}', pedidoDeConformidad('GET', '/api/v1/resources/onboarding-tours?filter[system]=recorrido-vecinal', $this->lector)))->toBe(200)
        ->and($this->contrato->exigir('GET', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('GET', '/api/v1/resources/onboarding-tours/recorrido-vecinal', $this->lector)))->toBe(200)
        ->and($this->contrato->exigir('GET', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('GET', '/api/v1/resources/onboarding-tours/'.$this->tour->id, $this->lector)))->toBe(200);
});

it('el CRUD de un recurso con write:cms cumple el contrato', function (): void {
    $nuevo = ['name' => 'Tour por API', 'system' => 'tour-api', 'role' => 'operador', 'surface' => 'panel', 'active' => true];

    expect($this->contrato->exigir('POST', '/resources/{resource}', pedidoDeConformidad('POST', '/api/v1/resources/onboarding-tours', $this->escritor, $nuevo)))->toBe(201)
        ->and($this->contrato->exigir('PUT', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('PUT', '/api/v1/resources/onboarding-tours/tour-api', $this->escritor, ['name' => 'Tour reemplazado'])))->toBe(200)
        ->and($this->contrato->exigir('PATCH', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('PATCH', '/api/v1/resources/onboarding-tours/tour-api', $this->escritor, ['name' => 'Tour parchado'])))->toBe(200)
        ->and($this->contrato->exigir('DELETE', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('DELETE', '/api/v1/resources/onboarding-tours/tour-api', $this->escritor)))->toBe(200);
});

it('los errores de la frontera y de los recursos cumplen el contrato', function (): void {
    $deOtraRed = HeadlessApiToken::issue('conformidad-otra-red', ['read:ssg'], ['10.0.0.0/8'])['plainTextToken'];

    expect($this->contrato->exigir('GET', '/schema', pedidoDeConformidad('GET', '/api/v1/schema', null)))->toBe(401)
        ->and($this->contrato->exigir('GET', '/schema', pedidoDeConformidad('GET', '/api/v1/schema', 'hfs_nada_token-que-no-existe')))->toBe(401)
        ->and($this->contrato->exigir('GET', '/schema', pedidoDeConformidad('GET', '/api/v1/schema', $this->lector, ip: '200.28.14.10')))->toBe(403)
        ->and($this->contrato->exigir('GET', '/schema', pedidoDeConformidad('GET', '/api/v1/schema', $deOtraRed)))->toBe(403)
        ->and($this->contrato->exigir('POST', '/resources/{resource}', pedidoDeConformidad('POST', '/api/v1/resources/onboarding-tours', $this->lector, ['name' => 'x'])))->toBe(403)
        ->and($this->contrato->exigir('GET', '/resources/{resource}', pedidoDeConformidad('GET', '/api/v1/resources/no-existe', $this->lector)))->toBe(404)
        ->and($this->contrato->exigir('GET', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('GET', '/api/v1/resources/onboarding-tours/no-existe', $this->lector)))->toBe(404)
        ->and($this->contrato->exigir('PATCH', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('PATCH', '/api/v1/resources/onboarding-tours/no-existe', $this->escritor, ['name' => 'x'])))->toBe(404)
        ->and($this->contrato->exigir('DELETE', '/resources/{resource}/{slugOrId}', pedidoDeConformidad('DELETE', '/api/v1/resources/onboarding-tours/no-existe', $this->escritor)))->toBe(404);

    config()->set('headless.writable_resources', []);

    expect($this->contrato->exigir('POST', '/resources/{resource}', pedidoDeConformidad('POST', '/api/v1/resources/onboarding-tours', $this->escritor, ['name' => 'x'])))->toBe(403);
});

it('el webhook CMS aceptado y el duplicado cumplen el contrato', function (): void {
    $payload = ['resource' => 'onboarding-tours', 'action' => 'published', 'key' => 'recorrido-vecinal'];
    $cabeceras = firmaCmsDeConformidad($payload, 'conformidad-evento-1');

    expect($this->contrato->exigir('POST', '/webhooks/cms', pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, cabeceras: $cabeceras)))->toBe(202)
        ->and($this->contrato->exigir('POST', '/webhooks/cms', pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, cabeceras: $cabeceras)))->toBe(200);
});

it('romper a mano un campo del contrato pone rojo al validador', function (): void {
    $respuesta = pedidoDeConformidad('GET', '/api/v1/schema', $this->lector);

    $campoNuevo = contratoAlterado(function (stdClass $documento): void {
        $documento->components->schemas->SchemaResponse->required[] = 'campo_que_no_existe';
    });
    $tipoCambiado = contratoAlterado(function (stdClass $documento): void {
        $documento->components->schemas->SchemaResponse->properties->version->type = 'integer';
    });
    $estadoQuitado = contratoAlterado(function (stdClass $documento): void {
        unset($documento->paths->{'/schema'}->get->responses->{'200'});
    });

    try {
        expect(fn () => (new ContratoOpenApi($campoNuevo))->exigir('GET', '/schema', $respuesta))
            ->toThrow(RuntimeException::class, 'no cumple el contrato')
            ->and(fn () => (new ContratoOpenApi($tipoCambiado))->exigir('GET', '/schema', $respuesta))
            ->toThrow(RuntimeException::class, 'no cumple el contrato')
            ->and(fn () => (new ContratoOpenApi($estadoQuitado))->exigir('GET', '/schema', $respuesta))
            ->toThrow(RuntimeException::class, 'que el contrato no declara');
    } finally {
        @unlink($campoNuevo);
        @unlink($tipoCambiado);
        @unlink($estadoQuitado);
    }

    expect((new ContratoOpenApi)->exigir('GET', '/schema', $respuesta))->toBe(200);
});
```

Rojo (antes de crear `tests/Support/ContratoOpenApi.php` y de instalar opis: la clase no existe):
`bash $S/verificar.sh api-openapi-conformidad 1 --rojo '~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiConformidadOpenApiTest.php'`

### Cambio

1. Crear primero el test y correr el rojo.
2. `~/bin/carga-segura scaffold-openapi-composer -- composer require --dev "opis/json-schema:^2.6.3" --no-interaction --no-progress`.
   En el diff de `composer.json` solo puede aparecer esa línea en `require-dev`. En `composer.lock` solo pueden
   aparecer `opis/json-schema`, `opis/uri` y `opis/string`, más el `content-hash`. Si cambia cualquier otro paquete,
   detente y escribe `bloqueo.md`.
3. Crear `tests/Support/ContratoOpenApi.php` con el contenido de arriba (ver la nota sobre la API de opis en el
   Diagnóstico).
4. **Ningún cambio en `app/` ni en `schemas/`** en esta tarea. Si alguno de estos tests falla porque la API no cumple
   el contrato, no lo corrijas acá ni toques el test: anota el caso en `bloqueo.md` y detente. Los incumplimientos
   conocidos están todos en la Tarea 2.
5. Si `pedidoDeConformidad`, `firmaCmsDeConformidad` o `contratoAlterado` chocan con otra función global de la suite
   («Cannot redeclare»), renómbralas en este archivo y en ningún otro lado.

Verificación (cada una por `verificar.sh api-openapi-conformidad 1 '<comando>'`):
- `~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiConformidadOpenApiTest.php` → 0.
- `~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/ApiExigeSegundoFactorTest.php` → 0.

## Tarea 2: los errores que hoy no cumplen el contrato

### Test de aceptación (agregar al **final** de `tests/Feature/HeadlessApiConformidadOpenApiTest.php`, tal cual y sin cambiarle ninguna aserción)

```php
it('crear en un recurso que no existe responde un 404 declarado en el contrato', function (): void {
    $respuesta = pedidoDeConformidad('POST', '/api/v1/resources/no-existe', $this->escritor, ['name' => 'x']);

    expect($this->contrato->exigir('POST', '/resources/{resource}', $respuesta))->toBe(404);
    $respuesta->assertJsonPath('error', 'resource_not_found');
});

it('el webhook desde Internet responde un 403 declarado en el contrato', function (): void {
    $payload = ['resource' => 'onboarding-tours', 'action' => 'published', 'key' => 'recorrido-vecinal'];
    $respuesta = pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, '203.0.113.10', firmaCmsDeConformidad($payload, 'conformidad-evento-red'));

    expect($this->contrato->exigir('POST', '/webhooks/cms', $respuesta))->toBe(403);
    $respuesta->assertJsonPath('error', 'network_restricted');
});

it('el webhook con firma inválida responde un ErrorResponse completo', function (): void {
    $payload = ['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'recorrido-vecinal'];
    $respuesta = pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, cabeceras: [
        'X-Hefesto-Event-Id' => 'conformidad-firma-mala',
        'X-Hefesto-Timestamp' => (string) now()->timestamp,
        'X-Hefesto-Signature' => 'sha256='.str_repeat('0', 64),
    ]);

    expect($this->contrato->exigir('POST', '/webhooks/cms', $respuesta))->toBe(401);
    $respuesta->assertJsonPath('error', 'invalid_signature')
        ->assertJsonPath('message', 'La firma del evento CMS es inválida, expiró o el webhook no está configurado.');
});

it('el webhook con un evento mal formado responde un ErrorResponse completo y conserva el detalle', function (): void {
    $payload = ['resource' => 'onboarding-tours', 'action' => 'borrado'];
    $respuesta = pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, cabeceras: firmaCmsDeConformidad($payload, 'conformidad-evento-malo'));

    expect($this->contrato->exigir('POST', '/webhooks/cms', $respuesta))->toBe(422);
    $respuesta->assertJsonPath('error', 'invalid_payload')
        ->assertJsonPath('message', 'El evento CMS no tiene el formato esperado.')
        ->assertJsonStructure(['messages' => ['action']]);
});

it('el webhook con la reconstrucción apagada responde un ErrorResponse completo', function (): void {
    config()->set('headless.rebuild.enabled', false);
    $payload = ['resource' => 'onboarding-tours', 'action' => 'published'];
    $respuesta = pedidoDeConformidad('POST', '/api/v1/webhooks/cms', null, $payload, cabeceras: firmaCmsDeConformidad($payload, 'conformidad-apagado'));

    expect($this->contrato->exigir('POST', '/webhooks/cms', $respuesta))->toBe(404);
    $respuesta->assertJsonPath('error', 'rebuild_disabled')
        ->assertJsonPath('message', 'La reconstrucción por webhook CMS está desactivada.');
});
```

Rojo:
`bash $S/verificar.sh api-openapi-conformidad 2 --rojo '~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiConformidadOpenApiTest.php'`

### Cambio

1. `app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php`: agrega `message` a los tres errores. Las claves y
   los estados que ya existen no cambian:
   - `:24` → `['error' => 'rebuild_disabled', 'message' => 'La reconstrucción por webhook CMS está desactivada.']`, 404.
   - `:30` → `['error' => $verification['error'], 'message' => 'La firma del evento CMS es inválida, expiró o el webhook no está configurado.']`, 401.
     El mensaje es uno solo a propósito: no le dice al que llama cuál comprobación falló.
   - `:42` → `['error' => 'invalid_payload', 'message' => 'El evento CMS no tiene el formato esperado.', 'messages' => $validation->errors()->toArray()]`, 422.
2. `schemas/openapi/headless-v1.json`:
   - En `paths./resources/{resource}.post.responses` agrega `"404": { "$ref": "#/components/responses/NotFound" }`.
   - En `paths./webhooks/cms.post.responses` agrega `"403": { "$ref": "#/components/responses/Forbidden" }`.
   - Nada más: `info.version` sigue en `1.0.0`, porque esto documenta respuestas que la API ya daba y no cambia ningún
     esquema. Respeta el formato del archivo: misma indentación y una sola línea por respuesta, como las vecinas.
3. Copia el archivo resultante, byte a byte, a `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json`
   (`cp`). `FrontendAstroReactTest` exige que sean iguales. El cliente TS generado no cambia: solo depende de
   `info.version` y de `x-hefesto.apiVersion` (`scripts/generate-api-client.mjs:27-31`).
4. Si `docs/HEADLESS-API-OPENAPI.md` lista los estados de esas dos operaciones, agrégalos ahí con una línea cada uno.
   Si no los lista, no lo toques.

Verificación (cada una por `verificar.sh api-openapi-conformidad 2 '<comando>'`):
- `~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiConformidadOpenApiTest.php` → 0.
- `~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Generador/FrontendAstroReactTest.php` → 0.
- `cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json` → 0.

## Verificación final

Por `verificar.sh api-openapi-conformidad final '<comando>'`:
- `~/bin/carga-segura scaffold-openapi-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura scaffold-openapi-pest -- ~/.local/state/scaffold-openapi/pest.sh tests/Feature/HeadlessApiConformidadOpenApiTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Generador/FrontendAstroReactTest.php` → 0.
- `~/bin/carga-segura scaffold-openapi-composer -- composer audit --no-interaction` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- La matriz HTTP del token, el `throttle` del grupo con token y su 429: es el carril `api-headless-matriz-token`.
  Cuando ese carril agregue el 429, tendrá que declararlo en el contrato, y este test lo va a exigir.
- `abort(404)` con la API apagada (`EnsureVpnOrTunnelAccess.php:57-59`) no devuelve un `ErrorResponse`. Corregirlo
  toca el middleware del carril de la matriz del token: queda para ese carril.
- Subir `info.version` o `contract_version`, regenerar el cliente TS, Sanctum o el 429 del webhook
  (`throttle:60,1`).
- Las rutas de observabilidad (`/api/health/*`, `/api/observability/metrics`): no están bajo `/api/v1` ni en el
  contrato.
- La rama vieja `feature/headless-api-openapi-contract` (55683873, 29-oct, sin fusionar; es el checkout principal
  de `~/Dev/personal/hefesto-scaffold`): no se toca ni se fusiona.

PLAN_LISTO
