# Plan `req-integracion`: unir R4 y R5 sobre el núcleo y cerrar los pendientes de R4

Rama `feature/req-integracion` (sale de `feature/req-nucleo`, 4d0730e). Worktree
`/home/cesar/ai-worktrees/hefesto-req-integracion`. Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md`.
Todo es local: **sin push, sin PR, sin lanzar CI**.

## Diagnóstico

- R4 (`feature/req-github`, aprobado) y R5 (`feature/req-filament`, aprobado) salen los dos de `feature/req-nucleo`.
  `git merge-tree` entre ambas da conflicto solo en `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php`
  y en `presets/modulos/requerimientos/README.md`. En el provider, R4 agrega a `boot()` el listener
  `TransicionEjecutada → AbrirRamaAlAprobar`, el `RateLimiter` del webhook, `loadRoutesFrom(routes/webhooks.php)`,
  el comando `SincronizarTrazas` y su programación cada 15 min. R5 agrega solo
  `$this->loadViewsFrom(dirname(__DIR__).'/resources/views', 'requerimientos');`.
- **Fuga posible a GitHub (Ley 21.719).** `GitHubBridgeService::documento()` (`feature/req-github:presets/modulos/requerimientos/src/GitHub/GitHubBridgeService.php:48`)
  protege `descripcion_original` usando solo `descripcion_anonimizada` (`:54`). Pero `especificacion_json` entra
  tal cual al documento, y `borrador_tsp` se sube sin filtro (`:115`). Ambos son texto que redacta el solicitante
  y pueden traer RUT, correos, teléfonos o nombres. Las preguntas y respuestas de clarificación (`req_clarificaciones`)
  hoy no salen; al sumarlas al documento también tienen que pasar por el anonimizador.
- En el núcleo **no existe cliente de anonimizador**. Solo hay campos ya anonimizados (`descripcion_anonimizada`).
  El servicio real es `hefesto-anonimizador`. Su contrato está en el cliente Python de R3
  (`feature/req-datapy:data-py/src/hefesto_requerimientos/anonimizador.py`):
  - Llamada: `POST <base>/anonimizar` con el cuerpo `{"texto": ...}` y `Authorization: Bearer <token>` (token de 32 caracteres o más).
  - Respuesta: 200 con `{"texto": str, "entidades": {tipo: int}}`.
  - Tope de 500 caracteres por pedido. El texto se parte por oraciones y nunca se corta dentro de una.
  - Después de anonimizar pasa una guardia de PII residual (RUT, correo, teléfono).
- `SincronizadorDeTrazas::sincronizar()` (`feature/req-github:.../GitHub/SincronizadorDeTrazas.php:34`) elige el PR por número (`:60`).
  Despliega (`:90`) con cualquier PR mergeado y **no mira `base.ref`**, así que un PR mergeado a `main` o a otra rama también despliega.
  `ClienteGitHub::prsDeRama()` no devuelve la base. La rama base está en `GitHubBridgeService::ramaBase()` (`:135`, privada).
- `--lote`: `trazasPendientes()` (`:98`) excluye los requerimientos desplegados, así que un lote que llega
  después del despliegue no se guarda. Además, el lote se guarda junto con el PR (`:66`), sin idempotencia ni control de reemplazo.
- `AbrirRamaRequerimiento` (`feature/req-github:.../GitHub/AbrirRamaRequerimiento.php:23,37`) tiene `tries = 3`.
  Una `RamaOcupada` (`GitHub/RamaOcupada.php`) se reintenta 3 veces sin sentido, porque es un conflicto permanente, no transitorio.
- Bitácora: `req_eventos` (`transicion` string 40, `estado_desde`, `estado_hasta`, `actor_id` nullable, `roles` json,
  `motivo` 500, `ocurrido_en`), append-only (`Models/RequerimientoEvento.php`). Los eventos que no son transición
  se registran con `estado_desde = estado_hasta = estado actual`, `actor_id = null` y `roles = ['sistema']`. La línea
  de tiempo de R5 (`Presentacion/LineaDeTiempo.php`) muestra cualquier `transicion`, así que no hace falta tocarla.
- Entorno verificado antes de sellar:
  - `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → `Tests: 38 passed` sobre la base.
  - PHPStan del módulo → `[OK] No errors`.
  - Pint → `passed`.
  - `pest.sh` corre Pest en la imagen `hefesto-scaffold-app:release-20261122` con MariaDB `req-integracion-mariadb-test`
    (127.0.0.1:33615) y PostgreSQL `req-integracion-pgsql-test` (127.0.0.1:54615).
- Las APIs de Laravel 13.42 están verificadas en `vendor`:
  - `InteractsWithQueue::withFakeQueueInteractions()`, `assertFailed()` y `assertNotFailed()`;
  - `PendingRequest::withoutRedirecting()`;
  - `Http::failedConnection()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El anonimizador es una interfaz con dos implementaciones: el
  adaptador HTTP y la que falla cerrado cuando no hay configuración. Es inyección de dependencias corriente del
  contenedor de Laravel, no un patrón nuevo. El resto son arreglos de causa en el código existente.

## Reglas comunes

- Namespace del módulo `Hefesto\Modulos\Requerimientos\` (`presets/modulos/requerimientos/src/`). El soporte de tests
  va en `Tests\Generador\Modulos\Requerimientos\Soporte\`.
- Cada tarea termina con su verificación registrada con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-integracion <N> '<comando>'` y con
  un commit local que incluye solo sus rutas (`git commit --only -- <rutas>`), en Conventional Commits y en español.
- PHPStan: `vendor/bin/phpstan analyse -c .superpowers/minimax/req-integracion/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
  → `[OK] No errors`.
- Pint: `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → `passed`.
- Una sola suite pesada a la vez. Al terminar: `docker stop req-integracion-mariadb-test req-integracion-pgsql-test`.
- Ningún mensaje de excepción ni del log cita el texto del usuario ni el token: solo códigos fijos.
- No se tocan `.superpowers/minimax/req-integracion/{plan.md,pest.sh,phpstan-modulo.neon}` ni nada de `~/.claude/skills`.
  Tampoco se modifican los tests de aceptación de este plan.

## Tarea 1: integrar R4 y R5

1. `git merge --no-ff --no-edit feature/req-github`, sin conflictos.
2. `git merge --no-ff feature/req-filament`, que da conflicto en dos archivos:
   - `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php`: queda la versión de R4 completa más la línea de R5
     `$this->loadViewsFrom(dirname(__DIR__).'/resources/views', 'requerimientos');` justo después de
     `Gate::policy(Requerimiento::class, RequerimientoPolicy::class);`. No se pierde ningún `use`.
   - `presets/modulos/requerimientos/README.md`: unión de las dos secciones, primero la de R4 y después la de R5,
     sin marcas de conflicto.
   - Mensaje del merge: `merge: integra el puente GitHub (R4) y el panel Filament (R5) sobre el núcleo`.
3. No se cambia nada más. Si aparece otro conflicto, resolverlo conservando ambos lados y anotarlo en el commit.

Verificación (las tres en verde):
- `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos.
  Se esperan 125 tests: 38 del núcleo, 62 de R4 y 25 de R5.
- `bash .superpowers/minimax/req-integracion/pest.sh tests/Feature/EscritorioTest.php` → 0 fallos.
- PHPStan y Pint según las reglas comunes.

Criterio: `grep -rn '<<<<<<<\|>>>>>>>' presets tests` no devuelve nada, y el provider registra todo lo de R4 y R5.

## Tarea 2: anonimizar todo el texto libre antes de GitHub (Ley 21.719)

Archivos nuevos:
- `src/Anonimizacion/Anonimizador.php`: `interface Anonimizador { /** @throws AnonimizacionFallida */ public function anonimizar(string $texto): string; }`
- `src/Anonimizacion/AnonimizacionFallida.php`: `final class AnonimizacionFallida extends \RuntimeException`, con
  `public function __construct(public readonly string $codigo)`. Su mensaje es `'No se pudo anonimizar el texto ('.$codigo.').'`.
  Los códigos posibles son `anonimizador_no_configurado`, `anonimizador_no_disponible`, `respuesta_invalida`,
  `oracion_sobre_tope` y `pii_residual`.
- `src/Anonimizacion/AnonimizadorNoConfigurado.php`: implementa la interfaz y siempre lanza
  `new AnonimizacionFallida('anonimizador_no_configurado')`.
- `src/Anonimizacion/AnonimizadorHttp.php`, `final`:
  - `public static function desdeConfig(): ?self` lee `requerimientos.anonimizador.{url,token,max_caracteres,timeout}`.
    Devuelve `null` en estos casos:
    - la URL no es string;
    - el esquema no es `http` ni `https`;
    - no hay host;
    - la URL trae usuario o clave;
    - el token no es string o tiene menos de 32 caracteres.
  - `anonimizar(string $texto): string`:
    - Un texto `''` devuelve `''` sin llamar al servicio.
    - Parte el texto con `preg_split('/(?<=[.!?]\s)|(?<=\n)/u', $texto, -1, PREG_SPLIT_NO_EMPTY)` y junta las
      oraciones en bloques de `max_caracteres` como máximo, medidos con `mb_strlen`. Si una sola oración supera el tope,
      lanza `oracion_sobre_tope` sin llamar al servicio.
    - Por cada bloque: `Http::withToken($token)->acceptJson()->timeout($timeout)->withoutRedirecting()->post(rtrim($url,'/').'/anonimizar', ['texto' => $bloque])`.
    - Una `ConnectionException` o un estado distinto de 200 lanzan `anonimizador_no_disponible`.
    - La respuesta debe ser un array con `texto` string y `entidades` array de `string => int`. Si no, lanza `respuesta_invalida`.
    - Concatena los textos en orden. Después aplica la guardia: si el resultado calza con
      `/(?<![\w.])\d{1,2}\.?\d{3}\.?\d{3}-[\dkK](?!\w)/u` (RUT), con `/[\w.+-]+@[\w-]+\.[\w.-]+/u` (correo) o con
      `/(?<!\d)(?:\+?56[\s-]?)?9[\s-]?\d{4}[\s-]?\d{4}(?!\d)/` (teléfono), lanza `pii_residual`.
- `config/requerimientos.php` agrega:
  `'anonimizador' => ['url' => env('REQUERIMIENTOS_ANONIMIZADOR_URL'), 'token' => env('REQUERIMIENTOS_ANONIMIZADOR_TOKEN'), 'max_caracteres' => 500, 'timeout' => 10],`.
- `RequerimientosServiceProvider::register()` agrega
  `$this->app->bindIf(Anonimizador::class, fn () => AnonimizadorHttp::desdeConfig() ?? new AnonimizadorNoConfigurado);`.
  Es `bind` y no singleton: la configuración se lee al resolver.

Cambios en `GitHubBridgeService`:
- El constructor pasa a `__construct(private readonly ClienteGitHub $cliente, private readonly Anonimizador $anonimizador)`.
- `documento(Requerimiento $r): string` sigue siendo pública.
  - Pasan por el anonimizador: la descripción anonimizada (defensa en profundidad), el JSON de `especificacion_json`
    ya codificado (como un solo texto), y cada `pregunta` y `respuesta` de las clarificaciones.
  - Las clarificaciones se leen con `RequerimientoClarificacion::query()->withoutGlobalScopes()->where('requerimiento_id', $r->id)->orderBy('id')`.
  - Después de `## Especificación` agrega una sección `## Clarificaciones`:
    - por cada clarificación, `- Pregunta: <pregunta>` y en la línea siguiente `  Respuesta: <respuesta>`, o `(sin respuesta)`;
    - sin clarificaciones, `(sin clarificaciones)`.
  - Los encabezados (código, departamento, sistema, estado, versión y sello) **no** pasan por el anonimizador.
- En `abrir()`, después de la comprobación de `RamaOcupada` y **antes** de crear la traza o de cualquier llamada a GitHub:
  - Arma el documento y el `.tsp` anonimizados: `borrador_tsp` también pasa por el anonimizador.
  - Si se lanza `AnonimizacionFallida`, registra un `RequerimientoEvento` con estos campos y relanza la excepción:
    - `transicion = 'github_anonimizacion_fallida'`;
    - `estado_desde = estado_hasta = $r->estado->value`;
    - `actor_id = null`, `roles = ['sistema']`;
    - `motivo = $e->codigo`, `ocurrido_en = now()`.
  - Al relanzar, el job reintenta, porque el fallo puede ser transitorio.
  - La traza solo se crea después de anonimizar con éxito.
  - Se sube exactamente el texto anonimizado.
- Soporte de tests:
  - archivo nuevo `tests/Generador/Modulos/Requerimientos/Soporte/AnonimizadorDePrueba.php`, con el contenido de abajo;
  - en `EscenarioGitHub::configurar()`, al final del método, la línea
    `app()->instance(\Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador::class, new AnonimizadorDePrueba);`.
    Así los tests de R4 siguen igual, porque el anonimizador de prueba no altera un texto sin PII.

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Soporte;

use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;

/**
 * Anonimizador determinista para tests: reemplaza RUT, correos, teléfonos y los nombres conocidos
 * por marcadores, y deja intacto un texto sin PII. Guarda lo que recibió.
 */
final class AnonimizadorDePrueba implements Anonimizador
{
    /** @var list<string> */
    public array $recibidos = [];

    /**
     * @param  list<string>  $nombres
     */
    public function __construct(private readonly array $nombres = ['Juana Pérez', 'Pedro Soto']) {}

    public function anonimizar(string $texto): string
    {
        $this->recibidos[] = $texto;
        $texto = (string) preg_replace('/\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]/u', '<RUT>', $texto);
        $texto = (string) preg_replace('/[\w.+-]+@[\w-]+\.[\w.-]+/u', '<EMAIL>', $texto);
        $texto = (string) preg_replace('/(?:\+?56[\s-]?)?9[\s-]?\d{4}[\s-]?\d{4}/', '<FONO>', $texto);

        return str_replace($this->nombres, '<PERSONA>', $texto);
    }
}
```

Test de aceptación 1: `tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizacionFallida;
use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Hefesto\Modulos\Requerimientos\GitHub\GitHubBridgeService;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\AnonimizadorDePrueba;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    $req = EscenarioGitHub::requerimiento([
        'solicitante_id' => $this->jefatura->id,
        'especificacion_json' => [
            'contacto' => 'Escribir a juana.perez@graneros.cl o al +56 9 8765 4321',
            'rut_jefatura' => '9.876.543-2',
        ],
        'borrador_tsp' => "// Pedido por Juana Pérez, RUT 12.345.678-5\nnamespace Hefesto.Modulos.VentaPuestos;\n",
    ]);
    RequerimientoClarificacion::query()->withoutGlobalScopes()->create([
        'requerimiento_id' => $req->id,
        'eje_tecnico' => 'rbac',
        'pregunta' => '¿Quién revierte el bloqueo? Hoy lo pide Pedro Soto al 9 1234 5678',
        'tipo' => 'texto',
        'bloqueante' => true,
        'respuesta' => 'Solo la jefatura; avisar a pedro@ejemplo.cl',
        'respondido_por' => $this->jefatura->id,
        'respondido_en' => now(),
    ]);
    // Se aprueba ANTES de configurar el puente: así no se encola nada en el arranque.
    $this->req = EscenarioGitHub::aprobado($req, $this->jefatura);
    EscenarioGitHub::configurar();
    Http::preventStrayRequests();
    $this->pii = [
        'Juana Pérez', 'Pedro Soto', '12.345.678-5', '9.876.543-2',
        'juana.perez@graneros.cl', 'pedro@ejemplo.cl', '+56 9 8765 4321', '9 1234 5678',
    ];
});

afterEach(fn () => Carbon::setTestNow());

it('todo el texto libre pasa por el anonimizador antes de llegar a GitHub', function () {
    $anonimizador = new AnonimizadorDePrueba;
    app()->instance(Anonimizador::class, $anonimizador);
    $gh = EscenarioGitHub::github();

    app(GitHubBridgeService::class)->abrir($this->req->fresh());

    $rama = EscenarioGitHub::rama($this->req);
    $doc = $gh['archivos'][$rama.':docs/requerimientos/'.$this->req->codigo.'.md'];
    $tsp = $gh['archivos'][$rama.':schemas/modulos/venta-puestos.tsp'];
    expect($doc)->toContain('## Clarificaciones')
        ->and($doc)->toContain('Pregunta: ')
        ->and($doc)->toContain('Respuesta: ')
        ->and($doc)->toContain('<PERSONA>')
        ->and($doc)->toContain('<RUT>')
        ->and($doc)->toContain('<EMAIL>')
        ->and($doc)->toContain('<FONO>')
        ->and($doc)->toContain('# '.$this->req->codigo)
        ->and($doc)->toContain((string) $this->req->fresh()->hash_integridad_sha256)
        ->and($tsp)->toContain('<PERSONA>')
        ->and($tsp)->toContain('<RUT>')
        ->and($anonimizador->recibidos)->not->toBeEmpty();

    expect(Http::recorded(fn (Request $r) => $r->method() === 'PUT'))->toHaveCount(2);
    foreach (Http::recorded() as [$request]) {
        $datos = $request->data();
        $contenido = is_string($datos['content'] ?? null) ? (string) base64_decode($datos['content'], true) : '';
        foreach ([$request->body(), $contenido] as $texto) {
            foreach ($this->pii as $dato) {
                expect($texto)->not->toContain($dato);
            }
        }
    }
    foreach ($gh['archivos'] as $archivo) {
        foreach ($this->pii as $dato) {
            expect($archivo)->not->toContain($dato);
        }
    }
});

it('sin clarificaciones el documento lo dice', function () {
    $sinClarificaciones = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]);

    $doc = app(GitHubBridgeService::class)->documento($sinClarificaciones);

    expect($doc)->toContain('## Clarificaciones')->and($doc)->toContain('(sin clarificaciones)');
});

it('si el anonimizador falla no se sube nada, no se crea traza y queda en la bitácora', function () {
    app()->instance(Anonimizador::class, new class implements Anonimizador
    {
        public function anonimizar(string $texto): string
        {
            throw new AnonimizacionFallida('anonimizador_no_disponible');
        }
    });
    EscenarioGitHub::github();

    expect(fn () => app(GitHubBridgeService::class)->abrir($this->req->fresh()))
        ->toThrow(AnonimizacionFallida::class);

    expect(Http::recorded())->toHaveCount(0)
        ->and(RequerimientoTraza::query()->withoutGlobalScopes()->where('requerimiento_id', $this->req->id)->count())->toBe(0);
    $evento = RequerimientoEvento::query()->withoutGlobalScopes()
        ->where('requerimiento_id', $this->req->id)
        ->where('transicion', 'github_anonimizacion_fallida')
        ->sole();
    expect($evento->motivo)->toBe('anonimizador_no_disponible')
        ->and($evento->roles)->toBe(['sistema'])
        ->and($evento->actor_id)->toBeNull()
        ->and($evento->estado_desde)->toBe('aprobado_solicitante')
        ->and($evento->estado_hasta)->toBe('aprobado_solicitante');
});

it('sin anonimizador configurado tampoco sale nada a GitHub', function () {
    app()->instance(Anonimizador::class, new Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizadorNoConfigurado);
    EscenarioGitHub::github();

    expect(fn () => app(GitHubBridgeService::class)->abrir($this->req->fresh()))
        ->toThrow(AnonimizacionFallida::class, 'anonimizador_no_configurado');

    expect(Http::recorded())->toHaveCount(0);
});
```

Test de aceptación 2: `tests/Generador/Modulos/Requerimientos/AnonimizadorHttpTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizacionFallida;
use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizadorHttp;
use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizadorNoConfigurado;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->token = str_repeat('t', 40);
    config(['requerimientos.anonimizador' => [
        'url' => 'https://anon.test',
        'token' => $this->token,
        'max_caracteres' => 500,
        'timeout' => 10,
    ]]);
    Http::preventStrayRequests();
});

it('con configuración válida resuelve el adaptador HTTP y manda el texto con token Bearer', function () {
    Http::fake(['https://anon.test/anonimizar' => Http::response(['texto' => 'Hola <PERSONA_1>.', 'entidades' => ['PERSONA' => 1]], 200)]);

    $anonimizador = app(Anonimizador::class);

    expect($anonimizador)->toBeInstanceOf(AnonimizadorHttp::class)
        ->and($anonimizador->anonimizar('Hola Juana Pérez.'))->toBe('Hola <PERSONA_1>.');
    Http::assertSent(fn (Request $r) => $r->url() === 'https://anon.test/anonimizar'
        && $r->method() === 'POST'
        && $r->hasHeader('Authorization', 'Bearer '.$this->token)
        && $r->data() === ['texto' => 'Hola Juana Pérez.']);
});

it('parte el texto por oraciones respetando el tope y une las respuestas en orden', function () {
    config(['requerimientos.anonimizador.max_caracteres' => 40]);
    $vistos = [];
    Http::fake(function (Request $r) use (&$vistos) {
        $vistos[] = (string) $r->data()['texto'];

        return Http::response(['texto' => (string) $r->data()['texto'], 'entidades' => []], 200);
    });
    $texto = "Primera oracion bastante larga aqui. Segunda oracion tambien larga.\nTercera.";

    expect(app(Anonimizador::class)->anonimizar($texto))->toBe($texto)
        ->and(count($vistos))->toBe(2)
        ->and(implode('', $vistos))->toBe($texto);
    foreach ($vistos as $parte) {
        expect(mb_strlen($parte))->toBeLessThanOrEqual(40);
    }
});

it('una oración más larga que el tope falla cerrado sin llamar al servicio', function () {
    config(['requerimientos.anonimizador.max_caracteres' => 10]);
    Http::fake();
    $codigo = null;

    try {
        app(Anonimizador::class)->anonimizar('Una oracion que supera el tope');
    } catch (AnonimizacionFallida $e) {
        $codigo = $e->codigo;
    }

    expect($codigo)->toBe('oracion_sobre_tope');
    Http::assertNothingSent();
});

it('falla cerrado ante error HTTP, redirección, respuesta inválida o PII residual, sin citar texto ni token', function () {
    $casos = [
        ['anonimizador_no_disponible', fn () => Http::response('error', 500)],
        ['anonimizador_no_disponible', fn () => Http::response('', 302, ['Location' => 'https://otro.test/anonimizar'])],
        ['respuesta_invalida', fn () => Http::response('no es json', 200)],
        ['respuesta_invalida', fn () => Http::response(['texto' => 1, 'entidades' => []], 200)],
        ['respuesta_invalida', fn () => Http::response(['texto' => 'ok'], 200)],
        ['respuesta_invalida', fn () => Http::response(['texto' => 'ok', 'entidades' => ['PERSONA' => 'uno']], 200)],
        ['pii_residual', fn () => Http::response(['texto' => 'Quedó el RUT 12.345.678-5', 'entidades' => []], 200)],
        ['pii_residual', fn () => Http::response(['texto' => 'Quedó el correo a@b.cl', 'entidades' => []], 200)],
        ['pii_residual', fn () => Http::response(['texto' => 'Quedó el +56 9 8765 4321', 'entidades' => []], 200)],
    ];
    $actual = null;
    Http::fake(function () use (&$actual) {
        return ($actual)();
    });

    foreach ($casos as [$esperado, $respuesta]) {
        $actual = $respuesta;
        $codigo = null;
        try {
            app(Anonimizador::class)->anonimizar('Texto con Juana Pérez.');
        } catch (AnonimizacionFallida $e) {
            $codigo = $e->codigo;
            expect($e->getMessage())->not->toContain('Juana')->not->toContain($this->token);
        }
        expect($codigo)->toBe($esperado);
    }
    expect(Http::recorded())->toHaveCount(count($casos));
});

it('una conexión caída falla cerrado', function () {
    Http::fake(['https://anon.test/*' => Http::failedConnection()]);
    $codigo = null;

    try {
        app(Anonimizador::class)->anonimizar('Texto con Juana Pérez.');
    } catch (AnonimizacionFallida $e) {
        $codigo = $e->codigo;
    }

    expect($codigo)->toBe('anonimizador_no_disponible');
});

it('sin URL válida o con token corto queda el anonimizador no configurado, que siempre falla cerrado', function () {
    Http::fake();
    $configuraciones = [
        ['url' => null, 'token' => $this->token],
        ['url' => 'https://usuario:clave@anon.test', 'token' => $this->token],
        ['url' => 'ftp://anon.test', 'token' => $this->token],
        ['url' => 'https://anon.test', 'token' => 'corto'],
        ['url' => 'https://anon.test', 'token' => null],
    ];

    foreach ($configuraciones as $configuracion) {
        config([
            'requerimientos.anonimizador.url' => $configuracion['url'],
            'requerimientos.anonimizador.token' => $configuracion['token'],
        ]);
        $anonimizador = app(Anonimizador::class);
        expect($anonimizador)->toBeInstanceOf(AnonimizadorNoConfigurado::class);
        $codigo = null;
        try {
            $anonimizador->anonimizar('Juana Pérez');
        } catch (AnonimizacionFallida $e) {
            $codigo = $e->codigo;
        }
        expect($codigo)->toBe('anonimizador_no_configurado');
    }
    Http::assertNothingSent();
});

it('un texto vacío no llama al servicio', function () {
    Http::fake();

    expect(app(Anonimizador::class)->anonimizar(''))->toBe('');
    Http::assertNothingSent();
});
```

La resolución desde la configuración (provider → `AnonimizadorHttp` o `AnonimizadorNoConfigurado`) se prueba en el
archivo 2; el archivo 1 inyecta la implementación directamente.

Verificación:
- `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos. Incluye los
  dos archivos nuevos y todos los de R4, que quedan verdes gracias al anonimizador de prueba.
- PHPStan y Pint según las reglas comunes.

## Tarea 3: desplegar solo con un PR mergeado contra la rama base configurada

- Archivo nuevo `src/GitHub/RamaBase.php`: `final class RamaBase { public static function configurada(): string }`. Lleva
  la lógica actual de `GitHubBridgeService::ramaBase()`: patrón `#^[A-Za-z0-9._/-]{1,100}\z#`, sin `..` y con
  `develop` como valor por defecto. `GitHubBridgeService` pasa a usar `RamaBase::configurada()` y se borra su método privado.
- `ClienteGitHub::prsDeRama()` agrega a cada PR `'base_ref' => is_string($base['ref'] ?? null) ? $base['ref'] : null`,
  con `$base = is_array($pr['base'] ?? null) ? $pr['base'] : [];`. El phpdoc del tipo de retorno se actualiza.
- `SincronizadorDeTrazas::sincronizar()` solo considera candidatos con `base_ref === RamaBase::configurada()`. Entre
  ellos elige, como hoy, el de mayor número que cite el código. Un PR contra otra base no se vincula ni despliega, y
  si no queda ningún candidato válido el resultado es `'sin_pr'`.
- El GitHub falso de `tests/.../Soporte/EscenarioGitHub.php`, en la respuesta de `GET pulls`, agrega
  `'base' => ['ref' => $p['base_ref'] ?? 'develop'],` junto a `'head'`.

Test de aceptación: `tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\GitHub\RamaBase;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    $this->techLead = EscenarioGitHub::usuario('tech_lead');
    $this->req = EscenarioGitHub::aprobado(
        EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]),
        $this->jefatura,
    );
    EscenarioGitHub::configurar();
    Http::preventStrayRequests();
    $this->rama = EscenarioGitHub::rama($this->req);
    $this->traza = RequerimientoTraza::query()->withoutGlobalScopes()->create([
        'requerimiento_id' => $this->req->id, 'github_repo' => EscenarioGitHub::REPO, 'github_branch' => $this->rama,
    ]);
    $this->req = app(RequerimientoTransiciones::class)->ejecutar($this->req->fresh(), 'construir', $this->techLead);
    $this->prMergeado = [
        'number' => 41, 'title' => "feat: bloqueo de puestos ({$this->req->codigo})", 'body' => '',
        'head_ref' => $this->rama, 'head_sha' => str_repeat('c', 40),
        'merged_at' => '2026-11-26T12:00:00Z', 'merge_commit_sha' => str_repeat('d', 40),
    ];
});

afterEach(fn () => Carbon::setTestNow());

it('un PR mergeado contra otra rama que la base configurada no se vincula ni despliega', function () {
    EscenarioGitHub::github(['pulls' => [[...$this->prMergeado, 'base_ref' => 'main']]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    expect($this->traza->fresh()->github_pr_number)->toBeNull()
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::EnConstruccion)
        ->and(RequerimientoEvento::query()->where('requerimiento_id', $this->req->id)->where('transicion', 'desplegar')->exists())
        ->toBeFalse();
});

it('entre un PR a otra base y uno a la base configurada, vincula y despliega el de la base', function () {
    EscenarioGitHub::github(['pulls' => [
        [...$this->prMergeado, 'number' => 42, 'base_ref' => 'main', 'merge_commit_sha' => str_repeat('e', 40)],
        [...$this->prMergeado, 'number' => 41, 'base_ref' => 'develop'],
    ]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    $t = $this->traza->fresh();
    expect($t->github_pr_number)->toBe(41)
        ->and($t->commit_sha)->toBe(str_repeat('d', 40))
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado);
});

it('respeta la rama base configurada y la expone validada', function () {
    EscenarioGitHub::configurar(['rama_base' => 'main']);
    EscenarioGitHub::github(['pulls' => [[...$this->prMergeado, 'base_ref' => 'main']]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado)
        ->and(RamaBase::configurada())->toBe('main');
    EscenarioGitHub::configurar(['rama_base' => '../../main']);
    expect(RamaBase::configurada())->toBe('develop');
});
```

Verificación: `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos,
más PHPStan y Pint.

## Tarea 4: `--lote` también después del despliegue, idempotente y con reemplazo justificado

- Comando `requerimientos:sincronizar-trazas`: agrega la opción `{--motivo-lote= : motivo para reemplazar un lote ya fijado (exige --lote)}`.
  - `--motivo-lote` sin `--lote` → error y `FAILURE`.
  - Un motivo de menos de `config('requerimientos.motivo_minimo')` caracteres (10), medidos con `mb_strlen` tras `trim`,
    → error y `FAILURE`, sin escribir nada.
  - Con `--lote`, las trazas salen de `SincronizadorDeTrazas::trazasDe(int $requerimientoId)`, un método nuevo que
    devuelve todas las trazas con `github_branch` de ese requerimiento, desplegado o no, con `lazyById()` y sin el scope `tenant`.
  - Sin `--lote`, todo sigue igual con `trazasPendientes()`.
- `SincronizadorDeTrazas::sincronizar(RequerimientoTraza $t, ?string $lote = null, ?string $motivoLote = null): string`:
  - Valida el lote como hoy. **Antes** de mirar el repo o llamar a GitHub, aplica el lote:
    - Si el actual es `null`: lo fija y registra el evento `lote_fijado` con motivo `'Lote '.$lote`.
    - Si es igual: no hace nada (idempotente, sin evento).
    - Si es distinto y no hay motivo: lanza la excepción nueva `src/GitHub/LoteYaFijado.php`
      (`final class LoteYaFijado extends \RuntimeException`) sin escribir nada.
    - Si es distinto y hay motivo: lo reemplaza y registra `lote_reemplazado` con
      `motivo = mb_substr("{$anterior} → {$lote}: {$motivo}", 0, 500)`.
  - Los eventos usan `estado_desde = estado_hasta` = estado actual del requerimiento, `actor_id = null`,
    `roles = ['sistema']` y `ocurrido_en = now()`.
  - El lote deja de ir en `$cambios` junto con el PR. El resto del flujo no cambia.
- El comando atrapa `LoteYaFijado` y muestra `"{$codigo}: ya tiene el lote {$anterior}; para cambiarlo usa --motivo-lote"`.
  Cuenta como error y sale con `FAILURE`.
- El test existente `guarda el lote de auditoría cuando se entrega para un requerimiento` sigue verde.

Test de aceptación: `tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php` (mismo `beforeEach` y
`afterEach` que `SincronizarBaseTest.php`, copiados tal cual, con los mismos `use` más los de abajo)

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

// beforeEach y afterEach: idénticos a SincronizarBaseTest.php.

function eventosDeLote(int $requerimientoId, string $transicion): int
{
    return RequerimientoEvento::query()->withoutGlobalScopes()
        ->where('requerimiento_id', $requerimientoId)->where('transicion', $transicion)->count();
}

it('guarda el lote aunque el requerimiento ya esté desplegado y lo deja en la bitácora', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);
    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);
    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado)
        ->and($this->traza->fresh()->audit_lote_id)->toBeNull();

    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-1'])
        ->assertExitCode(0);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-1');
    $evento = RequerimientoEvento::query()->withoutGlobalScopes()
        ->where('requerimiento_id', $this->req->id)->where('transicion', 'lote_fijado')->sole();
    expect($evento->motivo)->toContain('LOTE-1')
        ->and($evento->roles)->toBe(['sistema'])
        ->and($evento->actor_id)->toBeNull()
        ->and($evento->estado_hasta)->toBe('desplegado_auditado');
});

it('repetir el mismo lote es idempotente', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);
    $args = ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-1'];

    $this->artisan('requerimientos:sincronizar-trazas', $args)->assertExitCode(0);
    $this->artisan('requerimientos:sincronizar-trazas', $args)->assertExitCode(0);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-1')
        ->and(eventosDeLote($this->req->id, 'lote_fijado'))->toBe(1)
        ->and(eventosDeLote($this->req->id, 'lote_reemplazado'))->toBe(0);
});

it('un lote distinto sin motivo se rechaza y no cambia nada', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);
    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-1'])
        ->assertExitCode(0);

    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-2'])
        ->expectsOutputToContain('ya tiene el lote LOTE-1')
        ->assertExitCode(1);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-1')
        ->and(eventosDeLote($this->req->id, 'lote_reemplazado'))->toBe(0);
});

it('un lote distinto con motivo suficiente reemplaza al anterior y lo registra', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);
    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-1'])
        ->assertExitCode(0);

    $this->artisan('requerimientos:sincronizar-trazas', [
        '--requerimiento' => $this->req->id,
        '--lote' => 'LOTE-2',
        '--motivo-lote' => 'Corrección del lote informado por auditoría',
    ])->assertExitCode(0);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-2');
    $evento = RequerimientoEvento::query()->withoutGlobalScopes()
        ->where('requerimiento_id', $this->req->id)->where('transicion', 'lote_reemplazado')->sole();
    expect($evento->motivo)->toContain('LOTE-1')
        ->and($evento->motivo)->toContain('LOTE-2')
        ->and($evento->motivo)->toContain('Corrección del lote informado por auditoría');
});

it('rechaza un motivo corto o un motivo sin lote', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);
    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-1'])
        ->assertExitCode(0);

    $this->artisan('requerimientos:sincronizar-trazas', [
        '--requerimiento' => $this->req->id, '--lote' => 'LOTE-2', '--motivo-lote' => 'corto',
    ])->assertExitCode(1);
    $this->artisan('requerimientos:sincronizar-trazas', [
        '--requerimiento' => $this->req->id, '--motivo-lote' => 'Corrección suficientemente larga',
    ])->assertExitCode(1);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-1')
        ->and(eventosDeLote($this->req->id, 'lote_reemplazado'))->toBe(0);
});
```

Verificación: `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos,
más PHPStan y Pint.

## Tarea 5: `RamaOcupada` falla el job de inmediato, sin reintentos

- `AbrirRamaRequerimiento::handle()` atrapa `RamaOcupada`. Registra un `RequerimientoEvento` con
  `transicion = 'github_rama_ocupada'`, `motivo = 'rama_ocupada'`, `estado_desde = estado_hasta` = estado actual,
  `actor_id = null`, `roles = ['sistema']` y `ocurrido_en = now()`. Después llama a `$this->fail($e)` y retorna.
- Cualquier otra excepción (`GitHubNoDisponible`, `AnonimizacionFallida`) se sigue propagando, para que la cola
  reintente con `tries = 3` y el mismo `backoff`.

Test de aceptación: `tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\AbrirRamaRequerimiento;
use Hefesto\Modulos\Requerimientos\GitHub\GitHubNoDisponible;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    $this->req = EscenarioGitHub::aprobado(
        EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]),
        $this->jefatura,
    );
    EscenarioGitHub::configurar();
    Http::preventStrayRequests();
});

afterEach(fn () => Carbon::setTestNow());

it('si la rama ya es de otro requerimiento, el job falla de inmediato y lo deja en la bitácora', function () {
    EscenarioGitHub::github();
    $otro = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]);
    RequerimientoTraza::query()->withoutGlobalScopes()->create([
        'requerimiento_id' => $otro->id,
        'github_repo' => EscenarioGitHub::REPO,
        'github_branch' => EscenarioGitHub::rama($this->req),
    ]);
    $job = (new AbrirRamaRequerimiento($this->req->id))->withFakeQueueInteractions();

    app()->call([$job, 'handle']);

    $job->assertFailed();
    expect(Http::recorded())->toHaveCount(0);
    $evento = RequerimientoEvento::query()->withoutGlobalScopes()
        ->where('requerimiento_id', $this->req->id)->where('transicion', 'github_rama_ocupada')->sole();
    expect($evento->motivo)->toBe('rama_ocupada')
        ->and($evento->roles)->toBe(['sistema'])
        ->and($evento->actor_id)->toBeNull();
});

it('un fallo transitorio de GitHub se propaga para que la cola reintente', function () {
    EscenarioGitHub::github(['refs' => []]);
    $job = (new AbrirRamaRequerimiento($this->req->id))->withFakeQueueInteractions();

    expect(fn () => app()->call([$job, 'handle']))->toThrow(GitHubNoDisponible::class);

    $job->assertNotFailed();
    expect($job->tries)->toBe(3)
        ->and(RequerimientoEvento::query()->withoutGlobalScopes()
            ->where('requerimiento_id', $this->req->id)->where('transicion', 'github_rama_ocupada')->exists())->toBeFalse();
});
```

Verificación de la tarea: `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos,
más PHPStan y Pint.

Verificación `final`, cada una con `verificar.sh req-integracion final '<comando>'`:
- `bash .superpowers/minimax/req-integracion/pest.sh tests/Generador/Modulos/Requerimientos`
- `bash .superpowers/minimax/req-integracion/pest.sh tests/Feature/EscritorioTest.php`
- PHPStan del módulo y Pint, según las reglas comunes.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
- `docker stop req-integracion-mariadb-test req-integracion-pgsql-test`

## Fuera de alcance

- Push, PR y CI. Se integra cuando dev-49 libere los slots y cuando `sm-contrato` y `#146` (dependencias) estén en develop.
- El adaptador Laravel hacia el gatekeeper de data-py (`/requerimientos/v1/analizar`). Este carril solo consume
  `hefesto-anonimizador`.
- La verificación de UI en navegador del panel de R5 (depende de `module add`, carril de otra sesión).
- `MigracionesPortablesTest::tablasDe()` (lo cubre el carril `req-mejoras`).
- Tocar el despachador del CI o la configuración de slots.

PLAN_LISTO
