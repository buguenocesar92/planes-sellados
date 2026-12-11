# Plan req-github — puente GitHub del módulo de requerimientos (carril R4)

Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md` (carril R4). Rama `feature/req-github`,
que sale de `feature/req-nucleo` (R2, aprobado). Todo local: sin push, sin PR, sin CI.

## Diagnóstico

- El núcleo R2 ya trae lo que el puente necesita:
  - `presets/modulos/requerimientos/src/Models/RequerimientoTraza.php:27` (`req_trazas`: `github_repo`,
    `github_branch`, `github_pr_number`, `commit_sha` char 40, `audit_lote_id` (64), `estado_ci` (30), `sincronizado_en`;
    migración `database/migrations/0005_create_req_trazas_table.php:14-24`). Su scope `tenant` es un `whereHas`
    sobre el requerimiento (`RequerimientoTraza.php:43`): sin tenant no devuelve nada, así que el código sin
    usuario (jobs, comando, webhook) usa `withoutGlobalScope('tenant')`.
  - `src/Transiciones/RequerimientoTransiciones.php:62-77`: `payload()` calcula `pr_mergeado` como «existe una traza
    con `github_pr_number` no nulo y `estado_ci = 'mergeado'`». **El sincronizador debe escribir exactamente
    `'mergeado'`** antes de disparar `desplegar`.
  - `RequerimientoTransiciones::ejecutarComoSistema()` (`:93`) aplica una transición con rol `sistema` y sin
    control de tenant; `desplegar` (`resources/statemachine/requerimiento.machine.json`) va de `en_construccion` a
    `desplegado_auditado`, roles `sistema|devsecops`, guarda `pr_mergeado eq true`.
  - `src/Transiciones/TransicionEjecutada.php:10` se emite después del commit (`RequerimientoTransiciones.php:153`)
    con `requerimientoId`, `transicion`, `desde`, `hasta`.
  - `src/RequerimientosServiceProvider.php:25-46` registra config, policy, el comando `requerimientos:vencer-emergencias`
    y su programación. Ahí se registran ahora el listener, el comando nuevo, la ruta y el limitador.
  - `config/requerimientos.php:5` es un arreglo plano; se le agrega la clave `github`.
- `Requerimiento::descripcion_original` está cifrada (`EncryptedSeguro`) y puede traer RUT y nombres: **nunca sale a
  GitHub**. Solo sale `descripcion_anonimizada`.
- Tests: `tests/Generador/Modulos/Requerimientos/Arranque.php:37` registra el provider después del arranque, migra
  el módulo y abre una transacción. `phpunit.xml:41` usa `QUEUE_CONNECTION=sync` y `phpunit.xml:34` `CACHE_STORE=array`.
  Las funciones globales de `TransicionesTest.php` (`usuarioConRol`, `rechazoDe`) **no se pueden redeclarar**: los tests
  nuevos usan la clase de soporte `Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub`.
- Entorno: el PHP del host no tiene `pdo_pgsql` y la imagen `hefesto-scaffold-app:release-20261122` es Alpine **sin
  bash** (solo `sh` y grep de BusyBox). `.superpowers/minimax/req-github/pest.sh` corre Pest en esa imagen contra un
  MariaDB desechable (`req-github-mariadb-test`, 127.0.0.1:33613). Línea base verificada antes de sellar:
  `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos` → `Tests: 38 passed`;
  PHPStan del módulo → `[OK] No errors`; Pint → `passed`.
- API real de GitHub (docs REST, context7): `GET /repos/{o}/{r}/git/ref/heads/{rama}` (404 si no existe),
  `POST /repos/{o}/{r}/git/refs` `{ref: "refs/heads/x", sha}` (201; 422 «Reference already exists»),
  `GET|PUT /repos/{o}/{r}/contents/{ruta}` (`?ref=`; PUT con `message`, `content` base64, `branch` y `sha` si existe),
  `GET /repos/{o}/{r}/pulls?state=all&head={owner}:{rama}`, `GET /repos/{o}/{r}/commits/{sha}/status` (`state`).
  Cabeceras: `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, `Authorization: Bearer`.
  El webhook firma con `X-Hub-Signature-256: sha256=<hex HMAC-SHA256 del cuerpo crudo>` y manda `X-GitHub-Event`.

### Vectores (por qué cada control)

- **SSRF:** el host es una constante (`https://api.github.com`), no hay clave de config para cambiarlo, las redirecciones
  no se siguen y owner/repo salen solo de la lista blanca `REQUERIMIENTOS_GITHUB_REPOS`, indexada por `sistema_destino`.
- **IDOR por webhook:** el payload solo aporta identificadores (`repository.full_name`, `pull_request.head.ref`); la traza
  se busca por el par repo **de la lista blanca** + rama, y el estado real (mergeado, sha, CI) se vuelve a pedir a la API
  en el job. Un payload firmado no puede tocar la traza de otro repo ni decidir el despliegue.
- **Fuga del token:** solo por `.env`; las excepciones del cliente no incluyen el cuerpo de la respuesta ni la excepción
  previa; la salida del comando no lo muestra.
- **Path traversal / ramas inválidas:** el slug se calcula con una regla propia (`[a-z0-9-]`), el código se valida contra
  `^REQ-\d{4}-\d{4}$` y la rama base contra una lista de caracteres sin `..`.
- **Inyección en el workflow de ejemplo:** el título y el cuerpo del PR entran por `env`, nunca interpolados en `run`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Hay un solo proveedor (GitHub) y un solo flujo: un cliente HTTP
  delgado, un servicio y dos jobs bastan. Un Adapter o una Strategy de proveedores sería anticipación prematura sin
  un segundo proveedor concreto.

## Contratos (todas las clases en `presets/modulos/requerimientos/src/GitHub/`, namespace `Hefesto\Modulos\Requerimientos\GitHub`, salvo lo indicado)

```php
// config/requerimientos.php: se conserva lo existente y se agrega:
'github' => [
    'token' => env('REQUERIMIENTOS_GITHUB_TOKEN'),
    'webhook_secret' => env('REQUERIMIENTOS_GITHUB_WEBHOOK_SECRET'),
    'repos' => env('REQUERIMIENTOS_GITHUB_REPOS', ''),           // "sistema=owner/repo,sistema2=owner/repo2"
    'rama_base' => env('REQUERIMIENTOS_GITHUB_RAMA_BASE', 'develop'),
    'webhook_max_kb' => 256,
    'webhook_por_minuto' => 60,
],

final readonly class RepoGitHub {
    public function __construct(public string $owner, public string $nombre) {}
    // null si no calza: owner ^[A-Za-z0-9](?:[A-Za-z0-9-]{0,38})$ ; nombre ^[A-Za-z0-9._-]{1,100}$ y distinto de "." y "..";
    // exactamente una "/" separando ambos. Nada más (sin esquema, host, espacios ni "?#%").
    public static function desde(string $valor): ?self;
    public function fullName(): string;   // "owner/nombre"
    public function ruta(): string;       // "repos/".rawurlencode(owner)."/".rawurlencode(nombre)
}

final class ReposPermitidos {
    public static function desdeConfig(): self;                 // lee config('requerimientos.github.repos') (string; otro tipo = vacío)
    public function para(string $sistemaDestino): ?RepoGitHub;  // sistema ^[a-z0-9][a-z0-9_-]{0,63}$ ; entradas inválidas se descartan
    public function contiene(string $fullName): ?RepoGitHub;    // comparación sin distinguir mayúsculas; devuelve el configurado
}

final class GitHubNoDisponible extends \RuntimeException {
    public function __construct(public readonly string $operacion, public readonly int $status)
    { parent::__construct("GitHub no disponible en {$operacion} (HTTP {$status})."); }   // sin previous, sin cuerpo
}

final class ClienteGitHub {
    public const API = 'https://api.github.com';
    public function configurado(): bool;   // token de config es string no vacío
    // Todas: Http::baseUrl(self::API)->withToken($token)->accept('application/vnd.github+json')
    //   ->withHeaders(['X-GitHub-Api-Version' => '2022-11-28'])->withOptions(['allow_redirects' => false])
    //   ->connectTimeout(5)->timeout(15). Sin token: throw new GitHubNoDisponible('configuracion', 0) SIN enviar nada.
    // ConnectionException -> GitHubNoDisponible($op, 0). Cualquier status no esperado (incluido 3xx) -> GitHubNoDisponible($op, $status).
    // Las ramas y rutas van por segmentos: implode('/', array_map('rawurlencode', explode('/', $x))).
    public function shaDeRama(RepoGitHub $repo, string $rama): ?string;                // 200 -> object.sha (^[0-9a-f]{40}$ o excepción); 404 -> null
    public function crearRama(RepoGitHub $repo, string $rama, string $sha): bool;      // 201 -> true; 422 con "Reference already exists" -> false
    /** @return array{sha: string, contenido: string}|null */
    public function archivo(RepoGitHub $repo, string $ruta, string $rama): ?array;     // GET contents ?ref=rama; base64 sin saltos de línea; 404 -> null
    public function subirArchivo(RepoGitHub $repo, string $ruta, string $rama, string $contenido, string $mensaje, ?string $sha): void; // 200|201
    /** @return list<array{number: int, texto: string, merged: bool, merge_commit_sha: ?string, head_sha: ?string}> */
    public function prsDeRama(RepoGitHub $repo, string $rama): array;                  // pulls ?state=all&head=owner:rama&per_page=30; texto = title\nbody\nhead.ref
    public function estadoCombinado(RepoGitHub $repo, string $sha): ?string;           // success|failure|pending|error, otro valor o 404 -> null
}

final class GitHubBridgeService {
    public function __construct(private readonly ClienteGitHub $cliente) {}
    public function configuradoPara(Requerimiento $r): ?RepoGitHub;   // null si !configurado() o sistema fuera de la lista blanca
    public static function slug(string $sistemaDestino): string;
    //   Str::ascii -> strtolower -> preg_replace('/[^a-z0-9]+/', '-') -> trim('-') -> substr(0, 40) -> rtrim('-'); vacío -> 'requerimiento'
    public static function rama(Requerimiento $r): string;            // 'feat/'.strtolower(codigo).'-'.slug(sistema_destino); codigo !~ ^REQ-\d{4}-\d{4}$ -> InvalidArgumentException
    public function documento(Requerimiento $r): string;              // markdown; NUNCA descripcion_original
    public function abrir(Requerimiento $r): ?RequerimientoTraza;     // null si no configurado; idempotente
}
// abrir(): traza = RequerimientoTraza::withoutGlobalScope('tenant')->firstOrCreate(
//   ['requerimiento_id' => $r->id, 'github_repo' => $repo->fullName()], ['github_branch' => $rama]);
// base = config rama_base si calza ^[A-Za-z0-9._/-]{1,100}$ y no contiene '..'; si no, 'develop'.
// si shaDeRama(rama) === null: crearRama(rama, shaDeRama(base) ?? throw new GitHubNoDisponible('rama base', 404)).
// Sube "docs/requerimientos/{codigo}.md" (documento) y, si borrador_tsp no está vacío, "schemas/modulos/{slug}.tsp".
// Antes de cada PUT pide archivo(): si el contenido es idéntico no sube; si existe, manda su sha.
// Mensaje de commit: "docs(requerimientos): {codigo}". Al final traza->update(['github_branch' => $rama, 'sincronizado_en' => now()]).
// documento(): "# {codigo}", líneas "- Departamento: …", "- Sistema destino: …", "- Estado: {estado->value}",
// "- Versión: {version_actual ?? '—'}", "- Sello SHA-256: {hash ?? 'sin sellar'}", sección "## Descripción (anonimizada)"
// con descripcion_anonimizada o "(sin descripción anonimizada)", y "## Especificación" con el JSON de especificacion_json.

final class AbrirRamaAlAprobar {                // listener de TransicionEjecutada
    public function __construct(private readonly GitHubBridgeService $puente) {}
    public function handle(TransicionEjecutada $e): void;
    // solo si $e->hasta ∈ ['aprobado_solicitante','emergencia_fast_track'] y configuradoPara($r) !== null:
    // AbrirRamaRequerimiento::dispatch($r->id). Carga con Requerimiento::query()->withoutGlobalScopes()->find().
}
final class AbrirRamaRequerimiento implements ShouldQueue {   // Dispatchable, InteractsWithQueue, Queueable
    public int $tries = 3; /** @var list<int> */ public array $backoff = [60, 300, 900];
    public function __construct(public readonly int $requerimientoId) {}
    public function handle(GitHubBridgeService $puente): void;   // requerimiento sin scopes; si no existe, termina
}

final class SincronizadorDeTrazas {
    public function __construct(private readonly ClienteGitHub $cliente, private readonly RequerimientoTransiciones $transiciones) {}
    /** @return 'sin_repo'|'sin_pr'|'abierto'|'mergeado'|'desplegado' */
    public function sincronizar(RequerimientoTraza $t, ?string $lote = null): string;
    // lote no nulo debe calzar ^[A-Za-z0-9._:-]{1,64}$ o InvalidArgumentException ANTES de cualquier llamada o escritura.
    // repo = ReposPermitidos::desdeConfig()->contiene($t->github_repo) ?? 'sin_repo' (sin llamadas).
    // github_branch nulo -> 'sin_pr'. PRs de la rama cuyo texto contiene el código (sin distinguir mayúsculas); el de mayor número.
    // Sin PR: guarda el lote si vino y devuelve 'sin_pr'.
    // Con PR: github_pr_number, commit_sha (merge_commit_sha si merged, si no head_sha; solo si calza ^[0-9a-f]{40}$),
    // estado_ci = 'mergeado' si merged, si no estadoCombinado(head_sha) ?? 'pendiente'; sincronizado_en; audit_lote_id si vino.
    // Merged y requerimiento en en_construccion -> ejecutarComoSistema($r, 'desplegar') -> 'desplegado'.
    /** @return LazyCollection<int, RequerimientoTraza> */
    public function trazasPendientes(?int $requerimientoId = null): LazyCollection;
    // withoutGlobalScope('tenant'), github_branch no nulo, requerimiento_id en (Requerimiento sin scopes con estado != desplegado_auditado), lazyById.
}
final class SincronizarTraza implements ShouldQueue {        // mismo esqueleto que AbrirRamaRequerimiento
    public function __construct(public readonly int $trazaId) {}
    public function handle(SincronizadorDeTrazas $sincronizador): void;
}

// src/Consola/SincronizarTrazas.php (namespace ...\Consola)
// signature: 'requerimientos:sincronizar-trazas {--requerimiento= : ID del requerimiento} {--lote= : lote_id de auditoría de producción (exige --requerimiento)}'
// --lote sin --requerimiento -> error y FAILURE. Lote inválido -> error y FAILURE sin escribir.
// GitHubNoDisponible -> warn("{codigo}: {mensaje}") y al final FAILURE. Si no, SUCCESS. Línea final:
// "Sincronizadas: N, desplegadas: M, con error: K".
// Programado everyFifteenMinutes()->withoutOverlapping().

// src/Http/WebhookGitHubController.php (namespace ...\Http), invocable. Orden estricto:
// 1. secreto (config webhook_secret) no string o < 16 caracteres -> 503 {"error":"webhook_no_configurado"}
// 2. strlen(getContent()) > webhook_max_kb*1024 -> 413 {"error":"payload_demasiado_grande"}
// 3. X-Hub-Signature-256 ausente, sin prefijo "sha256=" o !hash_equals('sha256='.hash_hmac('sha256', $cuerpo, $secreto), $firma) -> 401 {"error":"firma_invalida"}
// 4. X-GitHub-Event: 'ping' -> 200 {"ok":true}; distinto de 'pull_request' -> 202 {"ignorado":true}
// 5. json_decode(depth 32) no arreglo -> 400 {"error":"json_invalido"}
// 6. repository.full_name y pull_request.head.ref deben ser string; repo = ReposPermitidos::contiene(full_name); traza por
//    github_repo = repo->fullName() y github_branch = head.ref (sin scope tenant); sin repo o sin traza -> 202 {"ignorado":true}
// 7. SincronizarTraza::dispatch(traza->id) -> 202 {"encolado":true}
// routes/webhooks.php (en presets/modulos/requerimientos/routes/):
//   Route::post('requerimientos/webhooks/github', WebhookGitHubController::class)
//       ->middleware('throttle:requerimientos-webhook')->name('requerimientos.webhooks.github');
// Sin grupo 'web' (sin sesión ni CSRF). Provider boot: loadRoutesFrom, RateLimiter::for('requerimientos-webhook',
//   fn (Request $r) => Limit::perMinute(max(1, (int) config('requerimientos.github.webhook_por_minuto', 60)))->by((string) $r->ip())),
//   Event::listen(TransicionEjecutada::class, AbrirRamaAlAprobar::class), comando y programación.
```

## Tarea 1 — Config, lista blanca y cliente HTTP con host fijo

Archivos: `config/requerimientos.php`, `src/GitHub/{RepoGitHub,ReposPermitidos,GitHubNoDisponible,ClienteGitHub}.php`
(bajo `presets/modulos/requerimientos/`), `tests/Generador/Modulos/Requerimientos/Soporte/EscenarioGitHub.php`,
`tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php`.

Soporte de tests (completo, se crea tal cual):

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Soporte;

use App\Models\User;
use ArrayObject;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Spatie\Permission\Models\Role;

/**
 * Escenario común de los tests del puente GitHub: configuración, tenant, usuarios,
 * requerimientos y un GitHub falso en memoria (refs, archivos, PRs y estados).
 */
final class EscenarioGitHub
{
    public const TOKEN = 'ghp_PRUEBAtokenSECRETO0123456789abcdef';

    public const SECRETO = 'secreto-del-webhook-de-prueba-0123456789';

    public const REPO = 'muni-org/venta-puestos';

    /**
     * @param  array<string, mixed>  $extra
     */
    public static function configurar(array $extra = []): void
    {
        config(['requerimientos.github' => array_merge([
            'token' => self::TOKEN,
            'webhook_secret' => self::SECRETO,
            'repos' => 'venta-puestos=muni-org/venta-puestos,nuevo_modulo=hefesto-org/hefesto-scaffold',
            'rama_base' => 'develop',
            'webhook_max_kb' => 256,
            'webhook_por_minuto' => 60,
        ], $extra)]);
    }

    public static function tenant(object $test): void
    {
        app()->instance(ResolutorDeTenant::class, new class($test) implements ResolutorDeTenant
        {
            public function __construct(private object $test) {}

            public function tenantActual(): ?string
            {
                return $this->test->tenant;
            }
        });
    }

    public static function usuario(string $rol): User
    {
        Role::findOrCreate($rol, 'web');
        $u = User::factory()->create();
        $u->assignRole($rol);

        return $u;
    }

    /**
     * @param  array<string, mixed>  $attrs
     */
    public static function requerimiento(array $attrs): Requerimiento
    {
        return Requerimiento::create(array_merge([
            'departamento' => 'Rentas',
            'sistema_destino' => 'venta-puestos',
            'canal_origen' => 'portal_web',
            'descripcion_original' => 'Bloquear puestos del RUT 12.345.678-5 de Juana Pérez',
            'descripcion_anonimizada' => 'Bloquear puestos del RUT [RUT_1] de [PERSONA_1]',
            'borrador_tsp' => "import \"@hefesto/statemachine\";\n\nnamespace Hefesto.Modulos.VentaPuestos;\n",
        ], $attrs));
    }

    public static function aprobado(Requerimiento $r, User $jefatura): Requerimiento
    {
        $t = app(RequerimientoTransiciones::class);
        $t->ejecutar($r, 'analizar', $jefatura);

        return $t->ejecutar($r->fresh(), 'aprobar', $jefatura);
    }

    public static function rama(Requerimiento $r): string
    {
        return 'feat/'.strtolower($r->codigo).'-venta-puestos';
    }

    /**
     * GitHub falso: solo responde en https://api.github.com y solo para self::REPO (o el repo de $inicial).
     *
     * @param  array<string, mixed>  $inicial
     * @return ArrayObject<string, mixed>
     */
    public static function github(array $inicial = []): ArrayObject
    {
        $gh = new ArrayObject(array_merge([
            'repo' => self::REPO,
            'refs' => ['develop' => str_repeat('b', 40)],
            'archivos' => [],
            'pulls' => [],
            'status' => [],
        ], $inicial));

        Http::fake(function (Request $request) use ($gh) {
            $partes = parse_url($request->url());
            if (($partes['scheme'] ?? '') !== 'https' || ($partes['host'] ?? '') !== 'api.github.com') {
                return Http::response(['message' => 'host inesperado'], 599);
            }
            $ruta = rawurldecode($partes['path'] ?? '');
            parse_str($partes['query'] ?? '', $query);
            $prefijo = '/repos/'.$gh['repo'].'/';
            if (! str_starts_with(strtolower($ruta), strtolower($prefijo))) {
                return Http::response(['message' => 'Not Found'], 404);
            }
            $resto = substr($ruta, strlen($prefijo));
            $metodo = $request->method();
            $datos = $request->data();

            if ($metodo === 'GET' && str_starts_with($resto, 'git/ref/heads/')) {
                $rama = substr($resto, strlen('git/ref/heads/'));

                return isset($gh['refs'][$rama])
                    ? Http::response(['ref' => 'refs/heads/'.$rama, 'object' => ['type' => 'commit', 'sha' => $gh['refs'][$rama]]], 200)
                    : Http::response(['message' => 'Not Found'], 404);
            }
            if ($metodo === 'POST' && $resto === 'git/refs') {
                $rama = substr((string) $datos['ref'], strlen('refs/heads/'));
                if (isset($gh['refs'][$rama])) {
                    return Http::response(['message' => 'Reference already exists'], 422);
                }
                $refs = $gh['refs'];
                $refs[$rama] = $datos['sha'];
                $gh['refs'] = $refs;

                return Http::response(['ref' => 'refs/heads/'.$rama, 'object' => ['sha' => $datos['sha']]], 201);
            }
            if (str_starts_with($resto, 'contents/')) {
                $archivo = substr($resto, strlen('contents/'));
                $rama = $metodo === 'GET' ? (string) ($query['ref'] ?? '') : (string) ($datos['branch'] ?? '');
                $clave = $rama.':'.$archivo;
                $actual = $gh['archivos'][$clave] ?? null;
                if ($metodo === 'GET') {
                    return $actual === null
                        ? Http::response(['message' => 'Not Found'], 404)
                        : Http::response(['sha' => sha1($actual), 'encoding' => 'base64', 'content' => chunk_split(base64_encode($actual), 60, "\n")], 200);
                }
                if ($metodo === 'PUT') {
                    if (! isset($gh['refs'][$rama])) {
                        return Http::response(['message' => 'Branch not found'], 404);
                    }
                    if ($actual !== null && ($datos['sha'] ?? null) !== sha1($actual)) {
                        return Http::response(['message' => 'sha mismatch'], 409);
                    }
                    $archivos = $gh['archivos'];
                    $archivos[$clave] = (string) base64_decode((string) $datos['content'], true);
                    $gh['archivos'] = $archivos;

                    return Http::response(['content' => ['sha' => sha1($archivos[$clave])]], $actual === null ? 201 : 200);
                }
            }
            if ($metodo === 'GET' && $resto === 'pulls') {
                $owner = explode('/', (string) $gh['repo'])[0];
                $lista = array_values(array_filter(
                    $gh['pulls'],
                    fn (array $p) => ($query['head'] ?? '') === $owner.':'.$p['head_ref'],
                ));

                return Http::response(array_map(fn (array $p) => [
                    'number' => $p['number'],
                    'title' => $p['title'],
                    'body' => $p['body'] ?? null,
                    'head' => ['ref' => $p['head_ref'], 'sha' => $p['head_sha']],
                    'merged_at' => $p['merged_at'] ?? null,
                    'merge_commit_sha' => $p['merge_commit_sha'] ?? null,
                    'state' => ($p['merged_at'] ?? null) !== null ? 'closed' : 'open',
                ], $lista), 200);
            }
            if ($metodo === 'GET' && preg_match('#^commits/([0-9a-f]{40})/status$#', $resto, $m) === 1) {
                return isset($gh['status'][$m[1]])
                    ? Http::response(['state' => $gh['status'][$m[1]]], 200)
                    : Http::response(['message' => 'Not Found'], 404);
            }

            return Http::response(['message' => 'Not Found'], 404);
        });

        return $gh;
    }
}
```

Test (completo, primero, en rojo):

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\ClienteGitHub;
use Hefesto\Modulos\Requerimientos\GitHub\GitHubNoDisponible;
use Hefesto\Modulos\Requerimientos\GitHub\RepoGitHub;
use Hefesto\Modulos\Requerimientos\GitHub\ReposPermitidos;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    EscenarioGitHub::configurar();
    Http::preventStrayRequests();
});

it('la lista blanca solo acepta entradas sistema=owner/repo válidas', function () {
    EscenarioGitHub::configurar(['repos' => 'venta-puestos=muni-org/venta-puestos, malo=../../etc, otro=http://169.254.169.254/x,'
        .' raro=muni-org/repo/extra, Mayus=org/r, vacio=, sinigual, nuevo_modulo=hefesto-org/hefesto-scaffold']);
    $p = ReposPermitidos::desdeConfig();

    expect($p->para('venta-puestos')?->fullName())->toBe('muni-org/venta-puestos')
        ->and($p->para('nuevo_modulo')?->fullName())->toBe('hefesto-org/hefesto-scaffold')
        ->and($p->para('malo'))->toBeNull()
        ->and($p->para('otro'))->toBeNull()
        ->and($p->para('raro'))->toBeNull()
        ->and($p->para('Mayus'))->toBeNull()
        ->and($p->para('vacio'))->toBeNull()
        ->and($p->para('sinigual'))->toBeNull()
        ->and($p->para('inexistente'))->toBeNull()
        ->and($p->contiene('MUNI-ORG/Venta-Puestos')?->fullName())->toBe('muni-org/venta-puestos')
        ->and($p->contiene('otra-org/venta-puestos'))->toBeNull();

    config(['requerimientos.github.repos' => ['venta-puestos' => 'muni-org/venta-puestos']]);
    expect(ReposPermitidos::desdeConfig()->para('venta-puestos'))->toBeNull();
});

it('RepoGitHub rechaza nombres que podrían cambiar el destino', function (string $valor) {
    expect(RepoGitHub::desde($valor))->toBeNull();
})->with(['../x', 'a/..', 'a/.', 'a/b/c', 'a b/c', '-a/b', 'a/b?c', 'a/b#c', 'a/b%2e', 'https://evil/a', 'a', '', 'a/']);

it('RepoGitHub acepta un repo válido y arma su ruta', function () {
    $repo = RepoGitHub::desde('Muni-Org/venta.puestos_2');

    expect($repo)->not->toBeNull()
        ->and($repo?->fullName())->toBe('Muni-Org/venta.puestos_2')
        ->and($repo?->ruta())->toBe('repos/Muni-Org/venta.puestos_2');
});

it('habla solo con api.github.com, con el token y la versión de API, aunque la config intente otro host', function () {
    EscenarioGitHub::github();
    config(['requerimientos.github.base_url' => 'http://169.254.169.254', 'requerimientos.github.api' => 'http://evil.test']);

    $sha = app(ClienteGitHub::class)->shaDeRama(RepoGitHub::desde('muni-org/venta-puestos'), 'develop');

    expect($sha)->toBe(str_repeat('b', 40));
    Http::assertSent(fn (Request $r) => str_starts_with($r->url(), 'https://api.github.com/repos/muni-org/venta-puestos/git/ref/heads/develop')
        && $r->hasHeader('Authorization', 'Bearer '.EscenarioGitHub::TOKEN)
        && $r->hasHeader('X-GitHub-Api-Version', '2022-11-28')
        && $r->hasHeader('Accept', 'application/vnd.github+json'));
    Http::assertNotSent(fn (Request $r) => ! str_starts_with($r->url(), 'https://api.github.com/'));
});

it('una rama inexistente devuelve null', function () {
    EscenarioGitHub::github();

    expect(app(ClienteGitHub::class)->shaDeRama(RepoGitHub::desde(EscenarioGitHub::REPO), 'no-existe'))->toBeNull();
});

// Los Http::fake se apilan y gana el primero que responde (Factory.php:351, PendingRequest.php:1823):
// este test registra SOLO el fake 401, sin EscenarioGitHub::github().
it('un error de GitHub no filtra el token ni el cuerpo', function () {
    Http::fake(['api.github.com/*' => Http::response(['message' => 'Bad credentials '.EscenarioGitHub::TOKEN], 401)]);
    $error = null;
    try {
        app(ClienteGitHub::class)->shaDeRama(RepoGitHub::desde(EscenarioGitHub::REPO), 'develop');
    } catch (GitHubNoDisponible $e) {
        $error = $e;
    }

    expect($error)->not->toBeNull()
        ->and($error->status)->toBe(401)
        ->and($error->getMessage())->toContain('401')
        ->and($error->getMessage())->not->toContain(EscenarioGitHub::TOKEN)
        ->and($error->getMessage())->not->toContain('Bad credentials')
        ->and($error->getPrevious())->toBeNull();
});

it('una redirección se trata como error y no se sigue', function () {
    Http::fake(['api.github.com/*' => Http::response('', 302, ['Location' => 'http://169.254.169.254/latest/meta-data'])]);

    expect(fn () => app(ClienteGitHub::class)->shaDeRama(RepoGitHub::desde(EscenarioGitHub::REPO), 'develop'))
        ->toThrow(GitHubNoDisponible::class);
    Http::assertSentCount(1);
    Http::assertNotSent(fn (Request $r) => str_contains($r->url(), '169.254.169.254'));
});

it('sin token no está configurado y no envía nada', function () {
    Http::fake();
    EscenarioGitHub::configurar(['token' => '']);
    $cliente = app(ClienteGitHub::class);

    expect($cliente->configurado())->toBeFalse()
        ->and(fn () => $cliente->shaDeRama(RepoGitHub::desde(EscenarioGitHub::REPO), 'develop'))->toThrow(GitHubNoDisponible::class);
    Http::assertNothingSent();
});

it('la config del módulo declara la sección github con defaults seguros', function () {
    $config = require base_path('presets/modulos/requerimientos/config/requerimientos.php');

    expect($config)->toHaveKeys(['emergencia_horas', 'motivo_minimo', 'vencer_lote', 'github'])
        ->and(array_keys($config['github']))->toBe(['token', 'webhook_secret', 'repos', 'rama_base', 'webhook_max_kb', 'webhook_por_minuto'])
        ->and($config['github']['webhook_max_kb'])->toBe(256)
        ->and($config['github']['webhook_por_minuto'])->toBe(60)
        ->and($config['github'])->not->toHaveKey('base_url')
        ->and($config['github'])->not->toHaveKey('api');
});
```

PHPStan (replan v2, causa en `bloqueo-ronda1.md`): larastan marca los `env()` de
`presets/modulos/requerimientos/config/requerimientos.php` con `larastan.noEnvCallsOutsideOfConfig` porque ese archivo
no está en el `config/` de esta aplicación, igual que `presets/rust-wasm/archivos/config` (`phpstan.neon:76-88`). En esta
tarea se agrega a `phpstan.neon`, en `parameters.excludePaths.analyse`, justo debajo de `- presets/rust-wasm/archivos/config`
y **dentro** del mismo bloque `# >>> sólo-en-el-scaffold … # <<< sólo-en-el-scaffold`, exactamente:

```neon
            # La config del módulo de requerimientos (presets/modulos/requerimientos/config) usa env() porque en
            # el proyecto generado vive en config/; larastan la toma por código fuera de config/. Su contrato lo
            # cobra GitHubClienteTest («la config del módulo declara la sección github…»).
            - presets/modulos/requerimientos/config
```

Es el **único** cambio permitido en `phpstan.neon`. Nada más del archivo se toca.

Verificación: `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php`
→ `Tests: 21 passed` (8 tests más uno con 13 datasets). Antes del código, el mismo comando con `--rojo` falla.
Y `vendor/bin/phpstan analyse -c .superpowers/minimax/req-github/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
→ `[OK] No errors`.

Criterios: host constante sin clave de config; nada sale sin token; mensajes de error sin cuerpo ni token.

## Tarea 2 — Puente: rama, documento y `.tsp`, listener y job

Archivos: `src/GitHub/{GitHubBridgeService,AbrirRamaAlAprobar,AbrirRamaRequerimiento}.php`,
`src/RequerimientosServiceProvider.php` (listener), `tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php`.

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\AbrirRamaRequerimiento;
use Hefesto\Modulos\Requerimientos\GitHub\GitHubBridgeService;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Queue;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    // Se aprueba ANTES de configurar el puente: así no se encola nada en el arranque.
    $this->req = EscenarioGitHub::aprobado(
        EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]),
        $this->jefatura,
    );
    EscenarioGitHub::configurar();
    Http::preventStrayRequests();
    $this->puente = app(GitHubBridgeService::class);
});

afterEach(fn () => Carbon::setTestNow());

it('abre la rama desde develop y sube la especificación y el borrador .tsp', function () {
    $gh = EscenarioGitHub::github();
    $rama = EscenarioGitHub::rama($this->req);

    $traza = $this->puente->abrir($this->req);

    expect($traza)->toBeInstanceOf(RequerimientoTraza::class)
        ->and($traza->github_repo)->toBe(EscenarioGitHub::REPO)
        ->and($traza->github_branch)->toBe($rama)
        ->and($traza->sincronizado_en)->not->toBeNull()
        ->and($gh['refs'][$rama])->toBe(str_repeat('b', 40));

    $doc = $gh['archivos'][$rama.':docs/requerimientos/'.$this->req->codigo.'.md'];
    expect($doc)->toContain('# '.$this->req->codigo)
        ->and($doc)->toContain((string) $this->req->hash_integridad_sha256)
        ->and($doc)->toContain('[PERSONA_1]')
        ->and($gh['archivos'][$rama.':schemas/modulos/venta-puestos.tsp'])->toBe($this->req->borrador_tsp);
    Http::assertSent(fn (Request $r) => $r->method() === 'PUT' && $r['message'] === 'docs(requerimientos): '.$this->req->codigo);
});

it('nunca sube la descripción original con datos personales', function () {
    $gh = EscenarioGitHub::github();
    $this->puente->abrir($this->req);

    foreach ($gh['archivos'] as $contenido) {
        expect($contenido)->not->toContain('12.345.678-5')->not->toContain('Juana Pérez');
    }
    Http::assertNotSent(fn (Request $r) => str_contains(json_encode($r->data()) ?: '', base64_encode('Juana Pérez')));

    $sinAnonimizar = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id, 'descripcion_anonimizada' => null]);
    $doc = $this->puente->documento($sinAnonimizar);
    expect($doc)->toContain('(sin descripción anonimizada)')
        ->and($doc)->not->toContain('12.345.678-5')
        ->and($doc)->not->toContain('Juana Pérez');
});

it('es idempotente: la segunda vez no recrea la rama ni reescribe archivos iguales', function () {
    EscenarioGitHub::github();
    $this->puente->abrir($this->req);
    $this->puente->abrir($this->req);

    expect(Http::recorded(fn (Request $r) => $r->method() === 'POST' && str_ends_with($r->url(), '/git/refs'))->count())->toBe(1)
        ->and(Http::recorded(fn (Request $r) => $r->method() === 'PUT')->count())->toBe(2)
        ->and(RequerimientoTraza::query()->withoutGlobalScopes()->where('requerimiento_id', $this->req->id)->count())->toBe(1);
});

it('si la rama ya existe sigue sin fallar y actualiza un archivo distinto con su sha', function () {
    $rama = EscenarioGitHub::rama($this->req);
    $gh = EscenarioGitHub::github([
        'refs' => ['develop' => str_repeat('b', 40), $rama => str_repeat('e', 40)],
        'archivos' => [$rama.':docs/requerimientos/'.$this->req->codigo.'.md' => 'versión vieja'],
    ]);

    $this->puente->abrir($this->req);

    Http::assertNotSent(fn (Request $r) => $r->method() === 'POST');
    Http::assertSent(fn (Request $r) => $r->method() === 'PUT' && ($r['sha'] ?? null) === sha1('versión vieja'));
    expect($gh['archivos'][$rama.':docs/requerimientos/'.$this->req->codigo.'.md'])->toContain($this->req->codigo);
});

it('un sistema fuera de la lista blanca no genera ninguna llamada ni traza', function () {
    Http::fake();
    $otro = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id, 'sistema_destino' => 'otro-sistema']);

    expect($this->puente->configuradoPara($otro))->toBeNull()
        ->and($this->puente->abrir($otro))->toBeNull()
        ->and(RequerimientoTraza::query()->withoutGlobalScopes()->where('requerimiento_id', $otro->id)->count())->toBe(0);
    Http::assertNothingSent();
});

it('sanea el slug y valida el código de la rama', function () {
    expect(GitHubBridgeService::slug('../../etc/passwd'))->toBe('etc-passwd')
        ->and(GitHubBridgeService::slug('Nuevo_Módulo  de  Rentas!!'))->toBe('nuevo-modulo-de-rentas')
        ->and(GitHubBridgeService::slug('...'))->toBe('requerimiento')
        ->and(strlen(GitHubBridgeService::slug(str_repeat('a', 80))))->toBeLessThanOrEqual(40)
        ->and(GitHubBridgeService::rama(new Requerimiento(['codigo' => 'REQ-2026-0042', 'sistema_destino' => 'venta-puestos'])))
        ->toBe('feat/req-2026-0042-venta-puestos');

    expect(fn () => GitHubBridgeService::rama(new Requerimiento(['codigo' => 'REQ-2026-0001/../x', 'sistema_destino' => 'a'])))
        ->toThrow(InvalidArgumentException::class);
});

it('una rama base inválida cae a develop', function () {
    EscenarioGitHub::configurar(['rama_base' => '../main']);
    EscenarioGitHub::github();

    $this->puente->abrir($this->req);

    Http::assertSent(fn (Request $r) => str_ends_with($r->url(), '/git/ref/heads/develop'));
    Http::assertNotSent(fn (Request $r) => str_contains(rawurldecode($r->url()), '..'));
});

it('al aprobar o activar emergencia encola el job; otras transiciones y sistemas sin repo no', function () {
    Queue::fake();
    $t = app(RequerimientoTransiciones::class);
    $nuevo = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]);

    $t->ejecutar($nuevo, 'analizar', $this->jefatura);
    Queue::assertNothingPushed();
    $t->ejecutar($nuevo->fresh(), 'aprobar', $this->jefatura);
    Queue::assertPushed(AbrirRamaRequerimiento::class, fn (AbrirRamaRequerimiento $j) => $j->requerimientoId === $nuevo->id);

    Gate::define('step-up-mfa', fn () => true);
    $devsecops = EscenarioGitHub::usuario('devsecops');
    $urgente = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]);
    $t->ejecutar($urgente, 'activar_emergencia', $devsecops, 'Bloqueo urgente de puestos por conteo');
    Queue::assertPushed(AbrirRamaRequerimiento::class, fn (AbrirRamaRequerimiento $j) => $j->requerimientoId === $urgente->id);

    $sinRepo = EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id, 'sistema_destino' => 'otro-sistema']);
    $t->ejecutar($sinRepo, 'analizar', $this->jefatura);
    $t->ejecutar($sinRepo->fresh(), 'aprobar', $this->jefatura);
    Queue::assertNotPushed(AbrirRamaRequerimiento::class, fn (AbrirRamaRequerimiento $j) => $j->requerimientoId === $sinRepo->id);

    expect(new AbrirRamaRequerimiento(1))->toBeInstanceOf(ShouldQueue::class)
        ->and((new AbrirRamaRequerimiento(1))->tries)->toBe(3);
});

it('el job abre la rama del requerimiento', function () {
    $gh = EscenarioGitHub::github();

    app()->call([new AbrirRamaRequerimiento($this->req->id), 'handle']);

    expect($gh['refs'])->toHaveKey(EscenarioGitHub::rama($this->req))
        ->and(RequerimientoTraza::query()->withoutGlobalScopes()->where('requerimiento_id', $this->req->id)->count())->toBe(1);
});
```

Verificación: `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php`
→ `Tests: 9 passed`. Además `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/TransicionesTest.php`
sigue en verde (sin config de GitHub el listener no encola nada).

## Tarea 3 — Sincronizador de trazas y comando `requerimientos:sincronizar-trazas`

Archivos: `src/GitHub/{SincronizadorDeTrazas,SincronizarTraza}.php`, `src/Consola/SincronizarTrazas.php`,
provider (comando y programación), `tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php`.

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\GitHub\SincronizarTraza;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Http\Client\Request;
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

it('un PR mergeado que cita el código deja la traza y despliega el requerimiento como sistema', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    $t = $this->traza->fresh();
    expect($t->github_pr_number)->toBe(41)
        ->and($t->commit_sha)->toBe(str_repeat('d', 40))
        ->and($t->estado_ci)->toBe('mergeado')
        ->and($t->sincronizado_en)->not->toBeNull()
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado);
    $evento = RequerimientoEvento::query()->where('requerimiento_id', $this->req->id)->where('transicion', 'desplegar')->sole();
    expect($evento->roles)->toBe(['sistema'])->and($evento->actor_id)->toBeNull();
    Http::assertSent(fn (Request $r) => str_contains(rawurldecode($r->url()), 'head=muni-org:'.$this->rama));
});

it('un PR abierto guarda el estado de CI y no despliega', function () {
    EscenarioGitHub::github([
        'pulls' => [array_merge($this->prMergeado, ['merged_at' => null, 'merge_commit_sha' => null])],
        'status' => [str_repeat('c', 40) => 'pending'],
    ]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    expect($this->traza->fresh()->estado_ci)->toBe('pending')
        ->and($this->traza->fresh()->commit_sha)->toBe(str_repeat('c', 40))
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::EnConstruccion);
});

it('elige el PR más reciente de la rama y no cuenta los de otras ramas', function () {
    EscenarioGitHub::github(['pulls' => [
        array_merge($this->prMergeado, ['number' => 40, 'merged_at' => null, 'merge_commit_sha' => null]),
        $this->prMergeado,
        array_merge($this->prMergeado, ['number' => 99, 'head_ref' => 'feat/otra-rama']),
    ]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    expect($this->traza->fresh()->github_pr_number)->toBe(41);
});

it('un PR de la rama que no cita el código no se vincula', function () {
    $this->traza->update(['github_branch' => 'feat/sin-codigo']);
    EscenarioGitHub::github(['pulls' => [array_merge($this->prMergeado, ['title' => 'otra cosa', 'head_ref' => 'feat/sin-codigo'])]]);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    expect($this->traza->fresh()->github_pr_number)->toBeNull()
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::EnConstruccion);
});

it('guarda el lote de auditoría cuando se entrega para un requerimiento', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);

    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => 'LOTE-2026-11-26:001'])
        ->assertExitCode(0);

    expect($this->traza->fresh()->audit_lote_id)->toBe('LOTE-2026-11-26:001')
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado);
});

it('rechaza un lote sin requerimiento o con caracteres inválidos, sin escribir', function () {
    Http::fake();
    $this->artisan('requerimientos:sincronizar-trazas', ['--lote' => 'LOTE-1'])->assertExitCode(1);
    $this->artisan('requerimientos:sincronizar-trazas', ['--requerimiento' => $this->req->id, '--lote' => "x'; DROP TABLE req_trazas; --"])
        ->assertExitCode(1);

    expect($this->traza->fresh()->audit_lote_id)->toBeNull();
    Http::assertNothingSent();
});

it('una traza de un repo que salió de la lista blanca no se consulta', function () {
    Http::fake();
    EscenarioGitHub::configurar(['repos' => 'nuevo_modulo=hefesto-org/hefesto-scaffold']);

    $this->artisan('requerimientos:sincronizar-trazas')->assertExitCode(0);

    Http::assertNothingSent();
});

it('si GitHub falla, sale con error sin mostrar el token', function () {
    Http::fake(['api.github.com/*' => Http::response(['message' => 'boom '.EscenarioGitHub::TOKEN], 500)]);

    $this->artisan('requerimientos:sincronizar-trazas')
        ->doesntExpectOutputToContain(EscenarioGitHub::TOKEN)
        ->assertExitCode(1);
});

it('el job sincroniza una traza', function () {
    EscenarioGitHub::github(['pulls' => [$this->prMergeado]]);

    app()->call([new SincronizarTraza($this->traza->id), 'handle']);

    expect($this->req->fresh()->estado)->toBe(EstadoRequerimiento::DesplegadoAuditado);
});

it('el comando queda programado cada 15 minutos', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($e) => str_contains((string) $e->command, 'requerimientos:sincronizar-trazas'));

    expect($evento)->not->toBeNull()->and($evento->expression)->toBe('*/15 * * * *');
});
```

Verificación: `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php`
→ `Tests: 10 passed`.

## Tarea 4 — Webhook firmado `POST /requerimientos/webhooks/github`

Archivos: `src/Http/WebhookGitHubController.php`, `routes/webhooks.php` (bajo el módulo), provider (rutas y limitador),
`tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php`.

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\GitHub\SincronizarTraza;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoTraza;
use Illuminate\Support\Facades\Queue;
use Illuminate\Testing\TestResponse;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

function enviarWebhookGitHub(object $test, array|string $payload, ?string $firma = 'auto', string $evento = 'pull_request'): TestResponse
{
    $cuerpo = is_string($payload) ? $payload : (string) json_encode($payload);
    $server = ['HTTP_X_GITHUB_EVENT' => $evento, 'CONTENT_TYPE' => 'application/json'];
    if ($firma === 'auto') {
        $firma = 'sha256='.hash_hmac('sha256', $cuerpo, EscenarioGitHub::SECRETO);
    }
    if ($firma !== null) {
        $server['HTTP_X_HUB_SIGNATURE_256'] = $firma;
    }

    return $test->call('POST', '/requerimientos/webhooks/github', [], [], [], $server, $cuerpo);
}

beforeEach(function () {
    Arranque::preparar();
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    $this->req = EscenarioGitHub::aprobado(
        EscenarioGitHub::requerimiento(['solicitante_id' => $this->jefatura->id]),
        $this->jefatura,
    );
    EscenarioGitHub::configurar();
    Queue::fake();
    $this->rama = EscenarioGitHub::rama($this->req);
    $this->traza = RequerimientoTraza::query()->withoutGlobalScopes()->create([
        'requerimiento_id' => $this->req->id, 'github_repo' => EscenarioGitHub::REPO, 'github_branch' => $this->rama,
    ]);
    $this->payload = [
        'action' => 'closed',
        'repository' => ['full_name' => EscenarioGitHub::REPO],
        'pull_request' => ['number' => 41, 'merged' => true, 'head' => ['ref' => $this->rama]],
    ];
});

it('una firma válida encola la sincronización de esa traza', function () {
    enviarWebhookGitHub($this, $this->payload)->assertStatus(202)->assertJson(['encolado' => true]);

    Queue::assertPushed(SincronizarTraza::class, fn (SincronizarTraza $j) => $j->trazaId === $this->traza->id);
});

it('sin firma o con firma inválida responde 401 y no encola', function (?string $firma) {
    enviarWebhookGitHub($this, $this->payload, $firma)->assertStatus(401);

    Queue::assertNothingPushed();
})->with([
    'sin firma' => [null],
    'basura' => ['sha256=deadbeef'],
    'otro secreto' => ['sha256='.hash_hmac('sha256', 'x', 'otro')],
    'sha1' => ['sha1=0000000000000000000000000000000000000000'],
]);

it('sin secreto configurado rechaza todo con 503', function () {
    EscenarioGitHub::configurar(['webhook_secret' => '']);
    $cuerpo = (string) json_encode($this->payload);

    enviarWebhookGitHub($this, $cuerpo, 'sha256='.hash_hmac('sha256', $cuerpo, ''))->assertStatus(503);
    Queue::assertNothingPushed();
});

it('un payload sobre el límite responde 413 antes de verificar la firma', function () {
    EscenarioGitHub::configurar(['webhook_max_kb' => 1]);

    enviarWebhookGitHub($this, str_repeat('a', 2048), null)->assertStatus(413);
    Queue::assertNothingPushed();
});

it('un repo fuera de la lista blanca o una rama de otro repo se ignora sin encolar', function () {
    $otroRepo = RequerimientoTraza::query()->withoutGlobalScopes()->create([
        'requerimiento_id' => $this->req->id, 'github_repo' => 'hefesto-org/hefesto-scaffold', 'github_branch' => 'feat/req-ajena',
    ]);

    enviarWebhookGitHub($this, array_replace_recursive($this->payload, ['repository' => ['full_name' => 'atacante/venta-puestos']]))
        ->assertStatus(202)->assertJson(['ignorado' => true]);
    enviarWebhookGitHub($this, array_replace_recursive($this->payload, ['pull_request' => ['head' => ['ref' => 'feat/req-ajena']]]))
        ->assertStatus(202)->assertJson(['ignorado' => true]);

    Queue::assertNothingPushed();
    expect($otroRepo->fresh()->github_pr_number)->toBeNull();
});

it('ping responde 200 y otros eventos se ignoran', function () {
    enviarWebhookGitHub($this, ['zen' => 'hola'], 'auto', 'ping')->assertStatus(200)->assertJson(['ok' => true]);
    enviarWebhookGitHub($this, $this->payload, 'auto', 'push')->assertStatus(202)->assertJson(['ignorado' => true]);

    Queue::assertNothingPushed();
});

it('un JSON inválido con firma válida responde 400', function () {
    enviarWebhookGitHub($this, '{no-es-json')->assertStatus(400);

    Queue::assertNothingPushed();
});

it('la ruta no usa el grupo web (sin sesión ni CSRF) y tiene throttle', function () {
    app('router')->getRoutes()->refreshNameLookups();
    $ruta = app('router')->getRoutes()->getByName('requerimientos.webhooks.github');

    expect($ruta)->not->toBeNull()
        ->and($ruta->methods())->toContain('POST')
        ->and($ruta->gatherMiddleware())->toContain('throttle:requerimientos-webhook')
        ->and($ruta->gatherMiddleware())->not->toContain('web');

    EscenarioGitHub::configurar(['webhook_por_minuto' => 2]);
    enviarWebhookGitHub($this, $this->payload)->assertStatus(202);
    enviarWebhookGitHub($this, $this->payload)->assertStatus(202);
    enviarWebhookGitHub($this, $this->payload)->assertStatus(429);
});
```

Verificación: `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php`
→ `Tests: 11 passed`.

## Tarea 5 — Workflow de CI de ejemplo del módulo y documentación

Archivos: `presets/modulos/requerimientos/stubs/github/workflows/requerimiento-en-pr.yml` (no en `.github/` del
scaffold), sección «Puente GitHub» del `presets/modulos/requerimientos/README.md` (variables de entorno por nombre, sin
valores; lista blanca; webhook con su secreto; que el token debe ser de grano fino con `contents:write` y
`pull_requests:read` solo sobre los repos de la lista; un despliegue por entidad), y
`tests/Generador/Modulos/Requerimientos/WorkflowRequerimientoEnPrTest.php`.

Contenido exacto del workflow:

```yaml
name: Requerimiento en el PR

on:
  pull_request:
    branches: [develop, main]
    types: [opened, edited, synchronize, reopened, labeled, unlabeled]

permissions:
  contents: read

jobs:
  requerimiento:
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    steps:
      - name: Exige un código REQ-YYYY-NNNN o la etiqueta chore/hotfix-infra
        if: ${{ !contains(github.event.pull_request.labels.*.name, 'chore/hotfix-infra') }}
        env:
          PR_TITULO: ${{ github.event.pull_request.title }}
          PR_CUERPO: ${{ github.event.pull_request.body }}
          PR_RAMA: ${{ github.event.pull_request.head.ref }}
        run: |
          if printf '%s\n%s\n%s\n' "$PR_TITULO" "$PR_CUERPO" "$PR_RAMA" | grep -Eiq 'REQ-[0-9]{4}-[0-9]{4}'; then
            echo "Requerimiento referenciado."
          else
            echo "::error::El PR debe citar un código REQ-YYYY-NNNN o llevar la etiqueta chore/hotfix-infra."
            exit 1
          fi
```

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Process;
use Symfony\Component\Yaml\Yaml;

function workflowRequerimiento(): array
{
    return Yaml::parseFile(base_path('presets/modulos/requerimientos/stubs/github/workflows/requerimiento-en-pr.yml'));
}

function pasoRequerimiento(): array
{
    return workflowRequerimiento()['jobs']['requerimiento']['steps'][0];
}

it('corre en los PR a develop y main con permisos de solo lectura', function () {
    $w = workflowRequerimiento();

    expect($w['on']['pull_request']['branches'])->toBe(['develop', 'main'])
        ->and($w['permissions'])->toBe(['contents' => 'read'])
        ->and(pasoRequerimiento()['if'])->toContain("'chore/hotfix-infra'");
});

it('el título, el cuerpo y la rama entran por env, nunca interpolados en run', function () {
    $paso = pasoRequerimiento();

    expect($paso['run'])->not->toContain('${{')
        ->and($paso['env'])->toBe([
            'PR_TITULO' => '${{ github.event.pull_request.title }}',
            'PR_CUERPO' => '${{ github.event.pull_request.body }}',
            'PR_RAMA' => '${{ github.event.pull_request.head.ref }}',
        ]);
});

it('el script acepta un código en título, cuerpo o rama y rechaza lo demás sin ejecutar lo inyectado', function (array $env, int $salida) {
    $marca = sys_get_temp_dir().'/req-workflow-pwn-'.getmypid();
    @unlink($marca);
    $env = array_map(fn (string $v) => str_replace('MARCA', $marca, $v), $env);

    $r = Process::env(array_merge(['PR_TITULO' => '', 'PR_CUERPO' => '', 'PR_RAMA' => ''], $env))
        ->run(['sh', '-c', pasoRequerimiento()['run']]);

    expect($r->exitCode())->toBe($salida)
        ->and(file_exists($marca))->toBeFalse();
})->with([
    'título' => [['PR_TITULO' => 'feat: bloqueo (REQ-2026-0001)'], 0],
    'cuerpo' => [['PR_CUERPO' => "Detalle\nCierra REQ-2026-0007"], 0],
    'rama' => [['PR_RAMA' => 'feat/req-2026-0003-venta-puestos'], 0],
    'sin código' => [['PR_TITULO' => 'chore: limpieza'], 1],
    'código mal formado' => [['PR_TITULO' => 'REQ-26-1'], 1],
    'inyección' => [['PR_TITULO' => '"; touch MARCA; echo "', 'PR_CUERPO' => '$(touch MARCA)'], 1],
]);
```

Verificación: `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos/WorkflowRequerimientoEnPrTest.php`
→ `Tests: 8 passed`.

## Verificación final (`verificar.sh req-github final`)

1. `bash .superpowers/minimax/req-github/pest.sh tests/Generador/Modulos/Requerimientos` → `Tests: 97 passed`
   (38 previos + 21 + 9 + 10 + 11 + 8). Si el total difiere solo por cómo Pest cuenta datasets, anotar el número real
   en `reporte.md`; ningún test previo puede fallar.
2. `bash .superpowers/minimax/req-github/pest.sh tests/Generador/LosTestsDelGeneradorNoViajanTest.php` → verde.
3. `vendor/bin/phpstan analyse -c .superpowers/minimax/req-github/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
   → `[OK] No errors`, sin `@phpstan-ignore` ni baseline nuevo.
4. `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → `passed` (correr
   `vendor/bin/pint <rutas>` antes).
5. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0 (un hallazgo alto se corrige).
6. Al terminar: `docker rm -f req-github-mariadb-test req-github-pgsql-test`.

Cada comando va por `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-github <N|final> '<comando>'`,
y el rojo de cada tarea con `--rojo`. Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español con
Conventional Commits (`feat(requerimientos): …`), sin atribución a la IA.

## Fuera de alcance

- Push, PR, CI real y cualquier llamada a GitHub de verdad.
- Migraciones nuevas o cambios a las existentes (el puente usa `req_trazas` tal cual).
- Filament (R5), portal (R6), `hefesto_schema_map` (R7).
- Instalar el workflow de ejemplo en `.github/` del scaffold o en un repo destino.
- GitHub App (el token de grano fino por `.env` basta para esta fase).
- No tocar `composer.json`, `phpunit.xml`, `phpstan.neon` (salvo la única línea de exclusión de la Tarea 1), `tests/Pest.php`, `.superpowers/minimax/req-github/pest.sh`,
  `phpstan-modulo.neon` ni nada de `~/.claude/skills`. No tocar código de R2 fuera de `RequerimientosServiceProvider.php`,
  `config/requerimientos.php` y `README.md` del módulo.

PLAN_LISTO
