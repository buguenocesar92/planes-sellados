# Plan md-sync-fix: correcciones de la auditoría de seguridad del servidor de sync

Repo: `hefesto-scaffold` (entidad Hefesto). Worktree `/home/cesar/ai-worktrees/hefesto-md-sync`, rama `feature/md-sync`,
base `6cc7f26`. Paquetes: `packages/hefesto-php` (PHP ^8.4, `laravel/framework` ^13, Pest ^4.7, PHPStan ^2.1 nivel 8,
Pint ^1.13, Testbench ^11.3) y `packages/hefesto-mobile-ui` (TypeScript 5.9.3, Vitest 5.1.2).

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos de verificación se corren desde la raíz
del worktree con `bash $S/verificar.sh md-sync-fix <N|final> [--rojo] '<comando>'`.

**Este plan fue ejecutado por el arquitecto en una copia de prototipo fuera del repo** antes de sellarlo: los tests y
los diffs de abajo son los que dejaron la suite del paquete en `1175 passed`, PHPStan `[OK] No errors`, Pint `passed`,
Vitest `123 passed` y `tsc --noEmit` sin salida. Si al aplicarlos algo no coincide, el error está en la transcripción:
no cambies un test para que pase.

Reglas para el constructor:

- TDD por tarea: primero los tests (rojo con `--rojo`), después el código (verde), después el commit local de esa
  tarea con `git commit --only -- <rutas de la tarea>`. Mensaje en español, sin `Co-Authored-By` ni mención a IA.
- Los diffs de este plan son el cambio exacto. Las rutas `a/…` y `b/…` son relativas a la raíz del repo.
- Los reproductores de `.superpowers/minimax/md-sync-fix/reproductores/` **no se copian ni se commitean**: prueban el
  defecto. Sus escenarios, invertidos, son los tests de este plan.
- No tocar nada fuera de los archivos que nombra cada tarea. No tocar `~/.claude/skills/**` ni `.superpowers/**`
  (salvo lo que escribe `verificar.sh`).
- El código nuevo no usa `proc_open(`, `exec(`, `shell_exec(`, `system(` ni `passthru(`.
- No hacer push, PR ni tocar el CI remoto.

## Diagnóstico

Reproductores (hoy PASAN, es decir, demuestran el defecto): `AuditoriaHttpTest.php` (A1, A2, A3, A3b),
`AuditoriaProcesadorTest.php` (A5, A6) y `AuditoriaThrottleTest.php` (A4). Comprobado el 2026-11-27: `8 passed`.

| Id | Dónde | Qué pasa hoy |
|---|---|---|
| M-1 | `packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php:31` | `ThrottleRequests::with($max, $decay, 'hefesto-sync')` arma la llave con `$request->user()`, que mira el guard **por omisión**. Con `hefesto-sync.guard` distinto (`SyncBatchController.php:41-42`), el usuario autenticado no existe para el throttle: cuenta por IP y comparte cupo con los anónimos de esa IP (A4: dos 401 anónimos dejan al usuario en 429). |
| M-2 | `SyncBatchProcessor.php:89-93`, `:95-98`, `:152-154`; `SyncLedger.php:55-59` | `applied()` se consulta **antes** de la transacción y del `lockForUpdate`. Si otra petición aplica el mismo `mutation_id` mientras esta espera el candado, esta sigue: con `server_wins` devuelve `conflict` y `record()` (`UPDATE` sin condición) pisa la fila `applied` con `conflict`. El cliente no retira un `conflict`, y el libro deja de proteger esa mutación (A5). |
| M-3 | `SyncBatchController.php:36-38`, `:43`; `SyncBatchProcessor.php:96-98`; `config/hefesto-sync.php:33,36` | Un anónimo manda 500 `create` por petición sobre una entidad `publicWritable` (A3: 500 filas en la tabla y 500 en el libro), el throttle cuenta peticiones y no mutaciones (60 × 500 por minuto), los **rechazos** anónimos también se guardan en el libro (A3b: 500 filas sin crear nada) y no hay forma de podar `hefesto_sync_mutations`. |
| M-4 | `SyncBatchController.php:30` | `json_decode($request->getContent())` no mira el `Content-Type`. Un `<form enctype="text/plain">` de otro sitio arma un cuerpo JSON válido y viaja con la cookie de sesión (A1: `applied`). El cliente (`packages/hefesto-mobile-ui/src/outbox/engine.ts:284`) ya envía `content-type: application/json`, pero no envía `X-XSRF-TOKEN`, así que la ruta no puede ir detrás del middleware CSRF. |
| M-5 | `SyncBatchProcessor.php:123` | Un `update` se valida solo en modo `partial`: `after_field` y `required_if` se evalúan contra el payload, no contra el registro. `{"cierra_en": <antes de abre_en>}` o `{"despacho": true}` dejan un estado que `create` rechaza (A6). |
| B-1 | `SyncBatchProcessor.php:156-164` | La existencia se responde **antes** de la policy: sin permiso, `create` sobre un id ajeno dice `record_exists` y `delete` sobre un id libre dice `record_not_found` (A2). |
| B-2 | `SyncEntityRegistry.php:44-46`; `SyncBatchProcessor.php:188-195` | El registro solo impide que `version_column` sea un campo del manifiesto. Un manifiesto con un campo `id`, `created_at`, `updated_at` o `deleted_at` dejaría al cliente escribir esas columnas con `setAttribute`. Y no está escrito en ninguna parte que `create` no asigna dueño. |
| CI | `packages/hefesto-php/README.md:239`; `.github/workflows/motor-declarativo.yml:90-169` | El workflow instala el paquete solo para la paridad; nadie corre `vendor/bin/pest` ni PHPStan de `packages/hefesto-php`. `tests/Generador/CiDelNucleoTest.php:302-325` enumera los jobs `paquetes-ts` y `paridad`. |

Decisiones de diseño (ya probadas en el prototipo):

1. **M-1**: limitador con nombre `hefesto-sync` (`ThrottleRequests::using('hefesto-sync')`), definido de forma perezosa
   por `NucleoServiceProvider` con `callAfterResolving(RateLimiter::class, …)` (existe aunque las rutas vengan de la
   caché de rutas, y no instancia el caché en apps que no usan sync). La lógica vive en la clase nueva `SyncThrottle`,
   que lee la configuración **en cada petición**: llave `user:<id>` del guard de `hefesto-sync.guard`, o `ip:<ip>` con
   un cupo anónimo aparte y más bajo.
2. **M-2**: `apply()` repite `SyncLedger::applied()` después del `lockForUpdate`; `record()` filtra
   `status != 'applied'` en el mismo `UPDATE`.
3. **M-3**: tope de lote anónimo (`max_mutations_anonymous`, 20) → 413; cupo anónimo **por mutación** por IP
   (`throttle.anonymous_max_mutations`, 60) → 429 sin descontar el lote que no cabe; `processOne` no guarda rechazos
   si no hay usuario; comando `hefesto:sync-prune --days=90`. Consecuencia en el cliente: `batchSize` por omisión baja de
   50 a 20 (si no, un cliente sin sesión con más de 20 pendientes recibiría 413 para siempre).
4. **M-4**: 415 `unsupported_media_type` si el tipo no es exactamente `application/json` (no se usa
   `Request::isJson()`: acepta cualquier valor que contenga `/json`, p. ej. `text/plain; x=/json`).
5. **M-5**: dentro del candado, validar en modo completo el registro fusionado con el payload y quedarse **solo** con
   `after_field` y `required_if`. Repetir todas las reglas rechazaría editar un registro con `expira_en` ya vencido
   (`future_date`). Los valores guardados se normalizan al tipo del contrato (`0/1` → bool, `DateTimeInterface` →
   ISO 8601, numérico en texto → número).
6. **B-1**: policy antes que existencia. En `update`/`delete` sin registro, la policy se evalúa contra una instancia
   vacía del modelo (solo con la clave); si niega o lanza → `forbidden`. Con permiso se sigue informando
   `record_exists` / `record_not_found` (los tests existentes de `SyncBatchProcessorTest.php:88-104` siguen en verde).
7. **B-2**: el registro le pregunta al modelo (`getKeyName()`, `getCreatedAtColumn()`, `getUpdatedAtColumn()`,
   `getDeletedAtColumn()` si existe, si no `deleted_at`) y lanza `SyncMisconfigured`.

## Patrones de diseño (Refactoring Guru)

**No.** Razón: los ocho hallazgos se corrigen con guardas, un reordenamiento y dos clases pequeñas sin jerarquía
(`SyncThrottle`, `SyncPruneCommand`) dentro del diseño que ya existe (controlador → procesador → libro). No hay una
familia de algoritmos intercambiables, ni estados, ni construcción compleja: introducir Strategy o Chain of
Responsibility para cinco condiciones fijas agregaría indirección sin quitar ninguna rama. Se revisó
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron strategy`: su aplicabilidad
pide «un switch o match con 3 o más ramas por tipo o estado» que cambie con frecuencia, y acá no lo hay.

## Tarea 1: Procesador y libro (M-2, M-5, B-1 y rechazos anónimos de M-3)

**Archivos**

- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php`
- Crear `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/FichaSinCasts.php`
- Crear `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/PolicyQueLanza.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php`

**Firmas exactas** (todas en `Hefesto\Declarativo\Sync\SyncBatchProcessor`, salvo la última)

```php
private const array CROSS_FIELD_RULES = ['after_field', 'required_if'];
private function applyGuarded(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger, string $now): MutationResult
private function apply(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger, string $now): MutationResult
/** @return list<array{field: string, rule: string}> */
private static function crossFieldErrors(Mutation $mutation, SyncEntity $entity, Model $record, string $now): array
private static function contractValue(DataType $type, mixed $value): mixed
private function authorized(Mutation $mutation, SyncEntity $entity, ?Model $record, ?Authenticatable $user): bool
// SyncLedger: misma firma, nuevo comportamiento (nunca degrada una fila applied)
public function record(Mutation $mutation, MutationResult $result, ?Authenticatable $user): void
```

**Paso 1 — tests primero.** Crear los tres archivos con este contenido exacto.

`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/FichaSinCasts.php`

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Database\Eloquent\Model;

/**
 * `ficha_comercio` leída como la devuelve un modelo descuidado: `despacho` sin cast (el driver entrega 0/1)
 * y `abre_en` como fecha (Carbon). El servidor tiene que llevar ambos al tipo del contrato antes de validar.
 */
final class FichaSinCasts extends Model
{
    public $incrementing = false;

    public $timestamps = false;

    protected $table = 'ficha_comercio';

    protected $keyType = 'string';

    protected $guarded = ['*'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['abre_en' => 'datetime', 'version' => 'integer'];
    }
}
```

`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/PolicyQueLanza.php`

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Contracts\Auth\Authenticatable;
use LogicException;

/** Policy de prueba que revienta si el registro no trae título: así es una policy real que da por hecho un registro cargado. */
final class PolicyQueLanza
{
    public function update(Authenticatable $user, RemateCierre $remate): bool
    {
        return $remate->getAttribute('titulo') !== null ? true : throw new LogicException('registro sin título');
    }

    public function delete(Authenticatable $user, RemateCierre $remate): bool
    {
        return $this->update($user, $remate);
    }
}
```

`packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\Mutation;
use Hefesto\Declarativo\Sync\MutationResult;
use Hefesto\Declarativo\Sync\SyncBatchProcessor;
use Hefesto\Declarativo\Sync\SyncLedger;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\FichaComercio;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\FichaSinCasts;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\PolicyQueLanza;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;

uses(SyncTestCase::class);

/**
 * @param  list<mixed>  $mutaciones
 * @return list<array{mutation_id: string, status: string, server_version: int|null, errors: list<array{field: string, rule: string}>}>
 */
function auditar(array $mutaciones, ?Authenticatable $usuario): array
{
    return array_map(static fn (MutationResult $r): array => $r->toArray(),
        app(SyncBatchProcessor::class)->process($mutaciones, $usuario, '2026-11-27T12:00:00Z'));
}

/**
 * Registra una variante privada de `ficha_comercio` con otra estrategia (la real es append_only: no admite update).
 *
 * @param  class-string  $modelo
 */
function registrarFicha(string $manifiesto, string $modelo = FichaComercio::class): void
{
    config(['hefesto-sync.require_policy' => false, 'hefesto-sync.entities' => array_merge(config('hefesto-sync.entities'), [
        ['manifest' => $manifiesto, 'model' => $modelo],
    ])]);
}

/** @return array<string, string> */
function fichaCon(string $estrategia): array
{
    return ['"publicWritable": true' => '"publicWritable": false', '"conflictStrategy": "append_only"' => '"conflictStrategy": "'.$estrategia.'"'];
}

// ---------------------------------------------------------------- M-2 idempotencia dentro del candado

it('M-2 carrera: si otra petición aplica el mismo mutation_id mientras se espera el candado, la segunda es duplicate y el libro sigue en applied', function () {
    $this->sembrarRemate(1, 4);
    $m = self::mutacion(1, 'RemateAbierto', 'update', 1, ['titulo' => 'Título nuevo'], 4);
    $usuario = $this->usuario();

    // La petición «ganadora» corre justo cuando la primera va a leer el registro con candado.
    $hecho = false;
    DB::connection()->beforeExecuting(function (string $sql) use (&$hecho, $m, $usuario): void {
        if (! $hecho && str_contains($sql, 'from "remate_cierre"')) {
            $hecho = true;
            expect(auditar([$m], $usuario)[0]['status'])->toBe('applied');
        }
    });

    $segunda = auditar([$m], $usuario)[0];

    expect($hecho)->toBeTrue()
        ->and($segunda)->toBe(['mutation_id' => self::uuid(1), 'status' => 'duplicate', 'server_version' => 5, 'errors' => []])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Título nuevo')
        ->and(DB::table('remate_cierre')->value('version'))->toBe(5)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe('applied')
        ->and((int) DB::table('hefesto_sync_mutations')->value('server_version'))->toBe(5)
        ->and(auditar([$m], $usuario)[0]['status'])->toBe('duplicate');
});

it('M-2 carrera con otro usuario: el mutation_id que aplicó otro mientras se esperaba el candado es mutation_id_reused y no pisa el libro', function () {
    $this->sembrarRemate(1, 4);
    $m = self::mutacion(2, 'RemateLww', 'update', 1, ['titulo' => 'Título del primero']);
    $primero = $this->usuario();
    Gate::before(static fn (): bool => true); // la policy de prueba solo deja al 7: acá importa la carrera, no el permiso

    $hecho = false;
    DB::connection()->beforeExecuting(function (string $sql) use (&$hecho, $m, $primero): void {
        if (! $hecho && str_contains($sql, 'from "remate_cierre"')) {
            $hecho = true;
            expect(auditar([$m], $primero)[0]['status'])->toBe('applied');
        }
    });

    $segunda = auditar([['payload' => ['titulo' => 'Título del intruso']] + $m], $this->usuario(8))[0];

    expect($hecho)->toBeTrue()
        ->and($segunda['status'])->toBe('rejected')
        ->and($segunda['errors'])->toBe([['field' => '', 'rule' => 'mutation_id_reused']])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Título del primero')
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe('applied')
        ->and(DB::table('hefesto_sync_mutations')->value('user_id'))->toBe('7');
});

it('M-2 record() nunca degrada una fila applied', function (MutationResult $posterior) {
    $m = Mutation::fromArray(self::uuid(3), 'RemateCierre', ['op' => 'update', 'record_id' => self::uuid(1001), 'payload' => []]);
    assert($m instanceof Mutation);
    $libro = new SyncLedger(DB::connection());
    $libro->record($m, MutationResult::applied(self::uuid(3), 5), $this->usuario());

    $libro->record($m, $posterior, $this->usuario(8));

    $fila = DB::table('hefesto_sync_mutations')->first();
    expect(DB::table('hefesto_sync_mutations')->count())->toBe(1)
        ->and($fila->status)->toBe('applied')
        ->and((int) $fila->server_version)->toBe(5)
        ->and($fila->errors)->toBe('[]')
        ->and($fila->user_id)->toBe('7');
})->with([
    'conflict' => [fn () => MutationResult::conflict('019ac1f0-0000-7000-8000-000000000003', 9)],
    'rejected' => [fn () => MutationResult::rejected('019ac1f0-0000-7000-8000-000000000003', 'forbidden')],
    'applied con otra versión' => [fn () => MutationResult::applied('019ac1f0-0000-7000-8000-000000000003', 9)],
]);

// ---------------------------------------------------------------- B-1 sin oráculo de existencia

it('B-1 sin permiso la respuesta es forbidden exista o no el registro', function () {
    $this->sembrarRemate(1, 3, 'Ajeno: no tocar');
    $intruso = $this->usuario(8); // la policy le niega todo

    $r = auditar([
        self::mutacion(10, 'RemateAbierto', 'create', 1, self::remate()),
        self::mutacion(11, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(12, 'RemateAbierto', 'delete', 1),
        self::mutacion(13, 'RemateAbierto', 'delete', 2),
        self::mutacion(14, 'RemateAbierto', 'update', 1, ['descuento_pct' => 70], 3),
        self::mutacion(15, 'RemateAbierto', 'update', 2, ['descuento_pct' => 70], 3),
    ], $intruso);

    expect(array_column($r, 'status'))->toBe(array_fill(0, 6, 'rejected'))
        ->and(array_column($r, 'errors'))->toBe(array_fill(0, 6, [['field' => '', 'rule' => 'forbidden']]))
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Ajeno: no tocar');
});

it('B-1 con permiso, la existencia se sigue informando: record_exists y record_not_found', function () {
    $this->sembrarRemate(1, 3);

    $r = auditar([
        self::mutacion(16, 'RemateAbierto', 'create', 1, self::remate()),
        self::mutacion(17, 'RemateAbierto', 'update', 2, ['descuento_pct' => 70], 3),
        self::mutacion(18, 'RemateAbierto', 'delete', 2, null, 3),
    ], $this->usuario());

    expect(array_column($r, 'errors'))->toBe([
        [['field' => '', 'rule' => 'record_exists']],
        [['field' => '', 'rule' => 'record_not_found']],
        [['field' => '', 'rule' => 'record_not_found']],
    ]);
});

it('B-1 una policy que lanza al evaluar un registro inexistente falla cerrado: forbidden, no internal_error', function () {
    Gate::policy(RemateCierre::class, PolicyQueLanza::class);

    $r = auditar([
        self::mutacion(19, 'RemateAbierto', 'update', 2, ['descuento_pct' => 70], 3),
        self::mutacion(20, 'RemateAbierto', 'delete', 2, null, 3),
    ], $this->usuario());

    expect(array_column($r, 'errors'))->toBe([[['field' => '', 'rule' => 'forbidden']], [['field' => '', 'rule' => 'forbidden']]]);
});

// ---------------------------------------------------------------- M-5 reglas entre campos en un update parcial

it('M-5 un update parcial no puede dejar el registro en un estado que create rechaza', function () {
    registrarFicha(self::variante('ficha_comercio', 'FichaLww', fichaCon('last_write_wins')));
    $u = $this->usuario();

    expect(auditar([self::mutacion(21, 'FichaLww', 'create', 1, self::ficha())], $u)[0]['status'])->toBe('applied');

    $r = auditar([
        self::mutacion(22, 'FichaLww', 'update', 1, ['cierra_en' => '2026-11-26T06:00:00-03:00']),
        self::mutacion(23, 'FichaLww', 'update', 1, ['despacho' => true]),
        self::mutacion(24, 'FichaLww', 'update', 1, ['abre_en' => '2026-11-26T21:00:00-03:00']),
    ], $u);

    expect(array_column($r, 'status'))->toBe(['rejected', 'rejected', 'rejected'])
        ->and($r[0]['errors'])->toBe([['field' => 'cierra_en', 'rule' => 'after_field']])
        ->and($r[1]['errors'])->toBe([['field' => 'radio_km', 'rule' => 'required_if']])
        ->and($r[2]['errors'])->toBe([['field' => 'cierra_en', 'rule' => 'after_field']]);

    $fila = DB::table('ficha_comercio')->first();
    expect($fila->abre_en)->toBe('2026-11-26T08:00:00-03:00')
        ->and($fila->cierra_en)->toBe('2026-11-26T20:00:00-03:00')
        ->and((bool) $fila->despacho)->toBeFalse()
        ->and($fila->radio_km)->toBeNull()
        ->and($fila->version)->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->where('status', 'rejected')->count())->toBe(3);
});

it('M-5 el update parcial que deja el registro coherente se aplica', function () {
    registrarFicha(self::variante('ficha_comercio', 'FichaLww', fichaCon('last_write_wins')));
    $u = $this->usuario();
    auditar([self::mutacion(25, 'FichaLww', 'create', 1, self::ficha())], $u);

    $r = auditar([
        self::mutacion(26, 'FichaLww', 'update', 1, ['despacho' => true, 'radio_km' => 5]),
        self::mutacion(27, 'FichaLww', 'update', 1, ['abre_en' => '2026-11-26T07:00:00-03:00', 'cierra_en' => '2026-11-26T07:30:00-03:00']),
        self::mutacion(28, 'FichaLww', 'update', 1, ['categoria' => 'panaderia']),
    ], $u);

    expect(array_column($r, 'status'))->toBe(['applied', 'applied', 'applied'])
        ->and(DB::table('ficha_comercio')->value('version'))->toBe(4);
});

it('M-5 solo repite las reglas entre campos: un registro con expira_en ya vencido se puede seguir editando', function () {
    DB::table('remate_cierre')->insert(['id' => self::uuid(1001), 'titulo' => 'Remate vencido', 'descuento_pct' => 20,
        'ticket_estimado_clp' => 1000, 'coordenadas' => '{"lat":-34.07,"lng":-70.73}', 'expira_en' => '2020-01-01T00:00:00Z', 'version' => 1]);

    $r = auditar([self::mutacion(29, 'RemateLww', 'update', 1, ['titulo' => 'Remate vencido y corregido'])], $this->usuario());

    expect($r[0]['status'])->toBe('applied')->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate vencido y corregido');
});

it('M-5 lleva los valores guardados al tipo del contrato: un booleano 0/1 y una fecha Carbon no saltan la regla', function () {
    registrarFicha(self::variante('ficha_comercio', 'FichaSinCasts', fichaCon('last_write_wins')), FichaSinCasts::class);
    DB::table('ficha_comercio')->insert(['id' => self::uuid(1001), 'rut' => '12.345.678-5', 'sku' => 'ABC-1234', 'categoria' => 'almacen',
        'abre_en' => '2026-11-26T08:00:00-03:00', 'cierra_en' => '2026-11-26T20:00:00-03:00', 'despacho' => 1, 'radio_km' => 5, 'version' => 1]);

    $r = auditar([
        self::mutacion(30, 'FichaSinCasts', 'update', 1, ['radio_km' => null]),
        self::mutacion(31, 'FichaSinCasts', 'update', 1, ['cierra_en' => '2026-11-26T06:00:00-03:00']),
    ], $this->usuario());

    expect($r[0]['errors'])->toBe([['field' => 'radio_km', 'rule' => 'required_if']])
        ->and($r[1]['errors'])->toBe([['field' => 'cierra_en', 'rule' => 'after_field']])
        ->and(DB::table('ficha_comercio')->value('version'))->toBe(1);
});

it('M-5 con server_wins el conflicto de versión se informa antes que la validación fusionada', function () {
    registrarFicha(self::variante('ficha_comercio', 'FichaSw', fichaCon('server_wins')));
    $u = $this->usuario();
    auditar([self::mutacion(32, 'FichaSw', 'create', 1, self::ficha())], $u);

    $r = auditar([
        self::mutacion(33, 'FichaSw', 'update', 1, ['despacho' => true], 9),
        self::mutacion(34, 'FichaSw', 'update', 1, ['despacho' => true], 1),
    ], $u);

    expect($r[0])->toBe(['mutation_id' => self::uuid(33), 'status' => 'conflict', 'server_version' => 1, 'errors' => []])
        ->and($r[1]['errors'])->toBe([['field' => 'radio_km', 'rule' => 'required_if']]);
});

// ---------------------------------------------------------------- M-3 el libro no guarda rechazos anónimos

it('M-3 un rechazo anónimo no deja fila en el libro; el de un usuario sí', function () {
    $r = auditar([
        self::mutacion(40, 'FichaComercio', 'create', 1, ['rut' => 'x']),
        self::mutacion(41, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(42, 'FichaComercio', 'create', 3, self::ficha()),
    ], null);

    expect(array_column($r, 'status'))->toBe(['rejected', 'rejected', 'applied'])
        ->and(DB::table('hefesto_sync_mutations')->pluck('mutation_id')->all())->toBe([self::uuid(42)]);

    auditar([self::mutacion(43, 'FichaComercio', 'create', 4, ['rut' => 'x'])], $this->usuario());

    expect(DB::table('hefesto_sync_mutations')->orderBy('mutation_id')->pluck('status', 'mutation_id')->all())
        ->toBe([self::uuid(42) => 'applied', self::uuid(43) => 'rejected']);
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync-fix 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php'
```

Salida esperada: Pest termina con fallos (`Tests: 11 failed, 3 passed`; pasan solo los controles «B-1 con permiso…»,
«M-5 el update parcial que deja el registro coherente…» y «M-5 solo repite las reglas entre campos…»);
`verificar.sh --rojo` devuelve 0.

**Paso 3 — implementación.** Aplicar estos dos diffs tal cual.

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php
@@ -4,7 +4,9 @@
 
 namespace Hefesto\Declarativo\Sync;
 
+use DateTimeInterface;
 use Hefesto\Declarativo\Contracts\StepUpMfaGate;
+use Hefesto\Declarativo\DataType;
 use Hefesto\Declarativo\Validator;
 use Illuminate\Contracts\Auth\Access\Gate;
 use Illuminate\Contracts\Auth\Authenticatable;
@@ -22,6 +24,9 @@
 
     private const array STRATEGIES = ['server_wins', 'last_write_wins', 'append_only'];
 
+    /** Reglas que miran otro campo: un update parcial las tiene que evaluar contra el registro fusionado. */
+    private const array CROSS_FIELD_RULES = ['after_field', 'required_if'];
+
     public function __construct(
         private readonly SyncEntityRegistry $registry,
         private readonly StepUpMfaGate $stepUp,
@@ -92,8 +97,9 @@
             return $previous === false ? MutationResult::rejected($mutationId, 'mutation_id_reused') : $previous;
         }
 
-        $result = $this->policyRejection($mutation, $entity, $user, $now) ?? $this->applyGuarded($mutation, $entity, $user, $ledger);
-        if ($result->status !== MutationResult::APPLIED && $result->status !== MutationResult::DUPLICATE) {
+        $result = $this->policyRejection($mutation, $entity, $user, $now) ?? $this->applyGuarded($mutation, $entity, $user, $ledger, $now);
+        // Un rechazo anónimo no se guarda: no es terminal y cualquiera podría inflar el libro con ellos.
+        if ($user !== null && $result->status !== MutationResult::APPLIED && $result->status !== MutationResult::DUPLICATE) {
             $ledger->record($mutation, $result, $user);
         }
 
@@ -125,11 +131,11 @@
         return $outcome->valid ? null : MutationResult::invalid($mutation->mutationId, $outcome->errors);
     }
 
-    private function applyGuarded(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger): MutationResult
+    private function applyGuarded(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger, string $now): MutationResult
     {
         try {
             return $entity->newModel()->getConnection()->transaction(
-                fn (): MutationResult => $this->apply($mutation, $entity, $user, $ledger),
+                fn (): MutationResult => $this->apply($mutation, $entity, $user, $ledger, $now),
             );
         } catch (Throwable $e) {
             // Solo la clase: el mensaje de una QueryException trae los valores enlazados (PII, campos encrypt).
@@ -147,20 +153,27 @@
         }
     }
 
-    private function apply(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger): MutationResult
+    private function apply(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger, string $now): MutationResult
     {
         $query = $entity->newModel()->newQuery()->whereKey($mutation->recordId);
         $query->lockForUpdate();
         $record = $query->first();
 
+        // Idempotencia DENTRO del candado: otra petición pudo aplicar este mutation_id mientras se esperaba.
+        $previous = $ledger->applied($mutation, $user);
+        if ($previous !== null) {
+            return $previous === false ? MutationResult::rejected($mutation->mutationId, 'mutation_id_reused') : $previous;
+        }
+
+        // La policy va ANTES de decir si el registro existe: sin permiso la respuesta es siempre `forbidden`.
+        if (! $this->authorized($mutation, $entity, $record, $user)) {
+            return MutationResult::rejected($mutation->mutationId, 'forbidden');
+        }
         if ($mutation->op === 'create' && $record !== null) {
             return MutationResult::rejected($mutation->mutationId, 'record_exists');
         }
         if ($mutation->op !== 'create' && $record === null) {
             return MutationResult::rejected($mutation->mutationId, 'record_not_found');
-        }
-        if (! $this->authorized($mutation->op, $entity, $record, $user)) {
-            return MutationResult::rejected($mutation->mutationId, 'forbidden');
         }
 
         $current = $record === null ? 0 : self::version($record, $entity);
@@ -168,10 +181,52 @@
             return MutationResult::conflict($mutation->mutationId, $current);
         }
 
+        if ($mutation->op === 'update' && $record !== null) {
+            $errors = self::crossFieldErrors($mutation, $entity, $record, $now);
+            if ($errors !== []) {
+                return MutationResult::invalid($mutation->mutationId, $errors);
+            }
+        }
+
         $result = MutationResult::applied($mutation->mutationId, $this->write($mutation, $entity, $record, $current));
         $ledger->record($mutation, $result, $user);
 
         return $result;
+    }
+
+    /**
+     * Valida en modo completo el registro actual fusionado con el payload y se queda con las reglas entre
+     * campos. Las demás no se repiten: los campos que no vienen ya se validaron al escribirse, y `future_date`
+     * sobre un valor guardado rechazaría cualquier edición de un registro ya vencido.
+     *
+     * @return list<array{field: string, rule: string}>
+     */
+    private static function crossFieldErrors(Mutation $mutation, SyncEntity $entity, Model $record, string $now): array
+    {
+        $payload = is_array($mutation->payload) ? $mutation->payload : [];
+        $merged = [];
+        foreach ($entity->manifest->fields as $field) {
+            $merged[$field->name] = array_key_exists($field->name, $payload)
+                ? $payload[$field->name]
+                : self::contractValue($field->dataType, $record->getAttribute($field->name));
+        }
+
+        return array_values(array_filter(
+            Validator::validate($entity->manifest, $merged, $now)->errors,
+            static fn (array $error): bool => in_array($error['rule'], self::CROSS_FIELD_RULES, true),
+        ));
+    }
+
+    /** Lleva un valor leído del modelo al tipo del contrato: Eloquent y el driver no siempre devuelven el tipo JSON. */
+    private static function contractValue(DataType $type, mixed $value): mixed
+    {
+        return match (true) {
+            $type === DataType::Datetime && $value instanceof DateTimeInterface => $value->format('Y-m-d\TH:i:sP'),
+            $type === DataType::Boolean && in_array($value, [0, 1, '0', '1'], true) => (bool) $value,
+            in_array($type, [DataType::Int16, DataType::Int32], true) && is_string($value) && preg_match('/\A-?[0-9]+\z/D', $value) === 1 => (int) $value,
+            in_array($type, [DataType::Float32, DataType::Float64], true) && is_string($value) && is_numeric($value) => (float) $value,
+            default => $value,
+        };
     }
 
     /** Devuelve la versión nueva, o null si el registro se borró. Solo escribe campos del manifiesto. */
@@ -199,13 +254,30 @@
         return $current + 1;
     }
 
-    private function authorized(string $op, SyncEntity $entity, ?Model $record, ?Authenticatable $user): bool
+    private function authorized(Mutation $mutation, SyncEntity $entity, ?Model $record, ?Authenticatable $user): bool
     {
         if ($this->gate->getPolicyFor($entity->model) === null) {
-            return self::anonymousAllowed($entity, $op) || ! $this->requirePolicy;
-        }
-
-        return $this->gate->forUser($user)->allows($op, $record ?? $entity->model);
+            return self::anonymousAllowed($entity, $mutation->op) || ! $this->requirePolicy;
+        }
+
+        $gate = $this->gate->forUser($user);
+        if ($mutation->op === 'create') {
+            return $gate->allows('create', $entity->model);
+        }
+        if ($record !== null) {
+            return $gate->allows($mutation->op, $record);
+        }
+
+        // Sin registro, la policy se evalúa contra una instancia que solo trae la clave: si la niega (o lanza),
+        // la respuesta es `forbidden`, la misma que daría un registro ajeno que sí existe.
+        $blank = $entity->newModel();
+        $blank->setAttribute($blank->getKeyName(), $mutation->recordId);
+
+        try {
+            return $gate->allows($mutation->op, $blank);
+        } catch (Throwable) {
+            return false;
+        }
     }
 
     private static function anonymousAllowed(SyncEntity $entity, mixed $op): bool
```

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php
@@ -52,10 +52,10 @@
             'updated_at' => $now,
         ];
 
-        $table = $this->connection->table(self::TABLE);
-        if ($table->where('mutation_id', $mutation->mutationId)->exists()) {
-            $this->connection->table(self::TABLE)->where('mutation_id', $mutation->mutationId)->update($values);
-
+        // Nunca degrada una fila `applied`: el filtro va en el mismo UPDATE, no en una lectura previa.
+        $updated = $this->connection->table(self::TABLE)->where('mutation_id', $mutation->mutationId)
+            ->where('status', '!=', MutationResult::APPLIED)->update($values);
+        if ($updated > 0 || $this->connection->table(self::TABLE)->where('mutation_id', $mutation->mutationId)->exists()) {
             return;
         }
 
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync-fix 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync'
bash $S/verificar.sh md-sync-fix 1 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Salida esperada: `Tests: 186 passed` (los 172 de antes más 14) y `[OK] No errors`. Ambos con `exit=0`.

**Criterios de aceptación**

- A5 invertido: la segunda petición del mismo `mutation_id` es `duplicate` con `server_version: 5`, el libro tiene una
  sola fila y sigue en `applied`.
- `SyncLedger::record()` no cambia `status`, `server_version`, `errors` ni `user_id` de una fila `applied`.
- A2 invertido: sin permiso, las seis combinaciones (create/update/delete × existe/no existe) responden `forbidden`.
- A6 invertido: los dos `update` parciales se rechazan con `(cierra_en, after_field)` y `(radio_km, required_if)` y
  la fila no cambia.
- Un rechazo de una petición sin usuario no deja fila en `hefesto_sync_mutations`.
- Ningún test existente de `tests/Declarativo/Sync/` se modifica en esta tarea.

**Commit:** `git commit --only -- packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php packages/hefesto-php/tests/Declarativo/Sync/Fixtures/FichaSinCasts.php packages/hefesto-php/tests/Declarativo/Sync/Fixtures/PolicyQueLanza.php`

## Tarea 2: Borde HTTP (M-4, M-1 y topes anónimos de M-3)

**Archivos**

- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaHttpTest.php`
- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaThrottleTest.php`
- Crear `packages/hefesto-php/src/Declarativo/Sync/SyncThrottle.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncBatchController.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php`
- Modificar `packages/hefesto-php/src/Core/NucleoServiceProvider.php`
- Modificar `packages/hefesto-php/config/hefesto-sync.php`
- Modificar (tests existentes que fijan el contrato viejo) `packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTest.php`,
  `packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php`, `packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php`

**Firmas exactas**

```php
namespace Hefesto\Declarativo\Sync;

final class SyncThrottle
{
    public const string NAME = 'hefesto-sync';
    public static function limit(\Illuminate\Http\Request $request): \Illuminate\Cache\RateLimiting\Limit;
    public static function takeAnonymousMutations(\Illuminate\Http\Request $request, int $count): bool;
}

// SyncBatchController
public const int ANONYMOUS_MAX_MUTATIONS = 20;
private static function isJson(Request $request): bool
private static function positive(mixed $value, int $default): int
```

Respuestas nuevas del endpoint: `415 {"message":"unsupported_media_type"}`, `429 {"message":"too_many_requests"}`,
y `413 {"message":"batch_too_large"}` también para un lote anónimo de más de `max_mutations_anonymous`.
Orden en el controlador: 415 → 413 cuerpo → 422 → 413 lote → usuario → (sin usuario) 401 → 413 anónimo → 429.

**Paso 1 — tests primero.**

`packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaHttpTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Php\Tests\Declarativo\Sync\SyncHttpTestCase;
use Illuminate\Support\Facades\DB;

uses(SyncHttpTestCase::class);

// ---------------------------------------------------------------- M-4 CSRF por Content-Type

it('M-4 un lote que no declara application/json responde 415 y no aplica nada, aun con la sesión del usuario', function (?string $tipo) {
    // Cuerpo que produce <form enctype="text/plain"><input name='{"mutations":[...],"x":"' value='"}'>
    $cuerpo = (string) json_encode(['mutations' => [self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())]]);
    $cuerpo = substr($cuerpo, 0, -1).',"x":"="}';
    $servidor = $tipo === null ? [] : ['CONTENT_TYPE' => $tipo];

    $r = $this->actingAs($this->usuario())->call('POST', '/api/v1/sync/batch', [], [], [], $servidor, $cuerpo);

    $r->assertStatus(415)->assertExactJson(['message' => 'unsupported_media_type']);
    expect(DB::table('remate_cierre')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
})->with([
    'text/plain' => ['text/plain'],
    'text/plain con charset' => ['text/plain;charset=UTF-8'],
    'text/plain con un parámetro que contiene /json' => ['text/plain; x=/json'],
    'urlencoded' => ['application/x-www-form-urlencoded'],
    'multipart' => ['multipart/form-data; boundary=x'],
    'sufijo +json' => ['application/problem+json'],
    'sin cabecera' => [null],
]);

it('M-4 application/json se acepta con parámetros y en cualquier capitalización', function (string $tipo) {
    $cuerpo = (string) json_encode(['mutations' => [self::mutacion(2, 'RemateAbierto', 'create', 1, self::remate())]]);

    $this->actingAs($this->usuario())->call('POST', '/api/v1/sync/batch', [], [], [], ['CONTENT_TYPE' => $tipo], $cuerpo)
        ->assertOk()->assertJsonPath('results.0.status', 'applied');
})->with(['application/json', 'application/json; charset=utf-8', 'Application/JSON']);

// ---------------------------------------------------------------- M-3 tope de lote anónimo

it('M-3 un anónimo no pasa de 20 mutaciones por lote: 413 y nada creado ni anotado', function (int $enviadas) {
    $lote = [];
    for ($i = 1; $i <= $enviadas; $i++) {
        $lote[] = self::mutacion($i, 'FichaComercio', 'create', $i, self::ficha());
    }

    $this->sincronizar($lote)->assertStatus(413)->assertExactJson(['message' => 'batch_too_large']);

    expect(DB::table('ficha_comercio')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
})->with([21, 500]);

it('M-3 un anónimo con exactamente 20 creates públicos pasa; un usuario no tiene ese tope', function () {
    $lote = [];
    for ($i = 1; $i <= 21; $i++) {
        $lote[] = self::mutacion($i, 'FichaComercio', 'create', $i, self::ficha());
    }

    $this->sincronizar(array_slice($lote, 0, 20))->assertOk();
    expect(DB::table('ficha_comercio')->count())->toBe(20);

    DB::table('ficha_comercio')->delete();
    DB::table('hefesto_sync_mutations')->delete();
    $this->actingAs($this->usuario())->sincronizar($lote)->assertOk();
    expect(DB::table('ficha_comercio')->count())->toBe(21);
});

it('M-3 el tope anónimo es configurable y nunca supera a max_mutations', function (mixed $anonimo, int $general, int $enviadas, int $estado) {
    config(['hefesto-sync.max_mutations_anonymous' => $anonimo, 'hefesto-sync.max_mutations' => $general]);
    $lote = [];
    for ($i = 1; $i <= $enviadas; $i++) {
        $lote[] = self::mutacion($i, 'FichaComercio', 'create', $i, self::ficha());
    }

    $this->sincronizar($lote)->assertStatus($estado);
})->with([
    'tope 3, llegan 3' => [3, 500, 3, 200],
    'tope 3, llegan 4' => [3, 500, 4, 413],
    'tope 50 pero max_mutations 5, llegan 6' => [50, 5, 6, 413],
    'tope 0 se ignora: vale 20' => [0, 500, 21, 413],
    'tope no entero se ignora: vale 20' => ['muchas', 500, 21, 413],
    'tope null se ignora: vale 20' => [null, 500, 21, 413],
]);

it('M-3 un lote anónimo de rechazos no deja filas en el libro', function () {
    $lote = [];
    for ($i = 1; $i <= 20; $i++) {
        $lote[] = self::mutacion($i, 'FichaComercio', 'create', $i, ['rut' => 'x']);
    }

    $r = $this->sincronizar($lote)->assertOk();

    expect($r->json('results.*.status'))->toBe(array_fill(0, 20, 'rejected'))
        ->and(DB::table('ficha_comercio')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
});

it('M-3 sin usuario, el 401 de una entidad privada gana al tope anónimo', function () {
    $lote = [];
    for ($i = 1; $i <= 30; $i++) {
        $lote[] = self::mutacion($i, 'RemateAbierto', 'create', $i, self::remate());
    }

    $this->sincronizar($lote)->assertStatus(401);
});
```

`packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaThrottleTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\SyncRoutes;
use Hefesto\Declarativo\Sync\SyncThrottle;
use Hefesto\Php\Tests\Declarativo\Sync\SyncThrottleTestCase;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Http\Request;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;

uses(SyncThrottleTestCase::class);

/** Deja autenticado al usuario SOLO en el guard `otro`; el guard por omisión sigue siendo el de la app, como en producción. */
function entrarPorGuardPropio(SyncThrottleTestCase $test, Authenticatable $usuario): void
{
    $defecto = config('auth.defaults.guard');
    $test->actingAs($usuario, 'otro');
    auth()->shouldUse($defecto);
}

beforeEach(function () {
    config(['hefesto-sync.guard' => 'otro', 'auth.guards.otro' => ['driver' => 'session', 'provider' => 'users']]);
});

it('M-1 la ruta usa el limitador con nombre hefesto-sync y el provider lo define', function () {
    expect(Route::getRoutes()->getByName('hefesto.sync.batch')?->gatherMiddleware())->toBe([ThrottleRequests::class.':hefesto-sync'])
        ->and(SyncThrottle::NAME)->toBe('hefesto-sync')
        ->and(RateLimiter::limiter('hefesto-sync'))->toBeInstanceOf(Closure::class);
});

it('M-1 con guard propio, los anónimos de la misma IP no agotan el cupo del usuario autenticado', function () {
    // THROTTLE del caso de prueba: 2 peticiones por minuto.
    $this->sincronizar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())])->assertStatus(401);
    $this->sincronizar([self::mutacion(2, 'RemateAbierto', 'create', 2, self::remate())])->assertStatus(401);
    $this->sincronizar([self::mutacion(3, 'RemateAbierto', 'create', 3, self::remate())])->assertStatus(429);

    entrarPorGuardPropio($this, $this->usuario());
    $this->sincronizar([self::mutacion(4, 'RemateAbierto', 'create', 4, self::remate())])->assertOk()->assertJsonPath('results.0.status', 'applied');
    $this->sincronizar([self::mutacion(5, 'RemateAbierto', 'create', 5, self::remate())])->assertOk();
    $this->sincronizar([self::mutacion(6, 'RemateAbierto', 'create', 6, self::remate())])->assertStatus(429);

    expect(DB::table('remate_cierre')->count())->toBe(2);
});

it('M-1 con guard propio, cada usuario tiene su cupo por id', function () {
    entrarPorGuardPropio($this, $this->usuario());
    $this->sincronizar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())])->assertOk();
    $this->sincronizar([self::mutacion(2, 'RemateAbierto', 'create', 2, self::remate())])->assertOk();
    $this->sincronizar([self::mutacion(3, 'RemateAbierto', 'create', 3, self::remate())])->assertStatus(429);

    entrarPorGuardPropio($this, $this->usuario(8));
    $this->sincronizar([self::mutacion(4, 'RemateAbierto', 'create', 4, self::remate())])->assertOk();
});

it('M-1 SyncThrottle::limit: llave por usuario del guard configurado o por IP, con cupo anónimo más bajo', function () {
    config(['hefesto-sync.throttle' => ['max_attempts' => 30, 'decay_minutes' => 2, 'anonymous_max_attempts' => 5]]);
    $peticion = Request::create('/api/v1/sync/batch', 'POST', server: ['REMOTE_ADDR' => '203.0.113.9']);

    $anonimo = SyncThrottle::limit($peticion);
    entrarPorGuardPropio($this, $this->usuario());
    $usuario = SyncThrottle::limit($peticion);

    expect([$anonimo->key, $anonimo->maxAttempts, $anonimo->decaySeconds])->toBe(['ip:203.0.113.9', 5, 120])
        ->and([$usuario->key, $usuario->maxAttempts, $usuario->decaySeconds])->toBe(['user:7', 30, 120]);
});

it('M-1 SyncThrottle::limit: valores inválidos caen a los de fábrica y el cupo anónimo nunca supera al de un usuario', function (array $throttle, int $usuario, int $anonimo, int $segundos) {
    config(['hefesto-sync.throttle' => $throttle]);
    $peticion = Request::create('/api/v1/sync/batch', 'POST');

    $limiteAnonimo = SyncThrottle::limit($peticion);
    entrarPorGuardPropio($this, $this->usuario());
    $limiteUsuario = SyncThrottle::limit($peticion);

    expect([$limiteUsuario->maxAttempts, $limiteAnonimo->maxAttempts, $limiteUsuario->decaySeconds, $limiteAnonimo->decaySeconds])
        ->toBe([$usuario, $anonimo, $segundos, $segundos])
        ->and($limiteAnonimo)->toBeInstanceOf(Limit::class);
})->with([
    'vacío' => [[], 60, 20, 60],
    'no enteros' => [['max_attempts' => 'muchos', 'decay_minutes' => 0, 'anonymous_max_attempts' => -1], 60, 20, 60],
    'anónimo mayor que usuario' => [['max_attempts' => 10, 'decay_minutes' => 1, 'anonymous_max_attempts' => 50], 10, 10, 60],
    'usuario bajo sin anónimo declarado' => [['max_attempts' => 2, 'decay_minutes' => 1], 2, 2, 60],
]);

it('M-1 register() agrega el limitador con nombre al middleware de la configuración', function () {
    config(['hefesto-sync.middleware' => ['api', 'auth:sanctum', 15]]);

    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum', ThrottleRequests::class.':hefesto-sync']);

    config(['hefesto-sync.throttle' => null]);

    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum']);
});

// ---------------------------------------------------------------- M-3 cupo anónimo por mutación

it('M-3 el cupo anónimo cuenta mutaciones, no peticiones: al agotarse responde 429 sin procesar', function () {
    config(['hefesto-sync.throttle' => ['max_attempts' => 100, 'decay_minutes' => 1, 'anonymous_max_attempts' => 100, 'anonymous_max_mutations' => 5]]);
    $lote = static fn (int $desde, int $cuantas): array => array_map(
        static fn (int $n): array => self::mutacion($n, 'FichaComercio', 'create', $n, self::ficha()), range($desde, $desde + $cuantas - 1));

    $this->sincronizar($lote(1, 3))->assertOk();
    $this->sincronizar($lote(4, 3))->assertStatus(429)->assertExactJson(['message' => 'too_many_requests']);
    expect(DB::table('ficha_comercio')->count())->toBe(3);

    // El lote rechazado no descontó nada: quedan 2 y caben justo.
    $this->sincronizar($lote(7, 2))->assertOk();
    $this->sincronizar($lote(9, 1))->assertStatus(429);
    expect(DB::table('ficha_comercio')->count())->toBe(5);
});

it('M-3 el cupo por mutación no aplica a un usuario autenticado', function () {
    config(['hefesto-sync.throttle' => ['max_attempts' => 100, 'decay_minutes' => 1, 'anonymous_max_mutations' => 1]]);
    entrarPorGuardPropio($this, $this->usuario());

    $this->sincronizar([
        self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate()),
        self::mutacion(2, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(3, 'RemateAbierto', 'create', 3, self::remate()),
    ])->assertOk();

    expect(DB::table('remate_cierre')->count())->toBe(3);
});
```

Y actualizar los tres tests existentes que describen el comportamiento viejo (el test de `register()` se muda a
`SyncAuditoriaThrottleTest.php`, por eso se borra de `SyncHttpTest.php` junto con su `use`):

```diff
--- a/packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTest.php
+++ b/packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTest.php
@@ -10,7 +10,7 @@
 uses(SyncThrottleTestCase::class);
 
 it('con throttle configurado la ruta lleva su limitador y la tercera petición del minuto es 429', function () {
-    expect(Route::getRoutes()->getByName('hefesto.sync.batch')?->gatherMiddleware())->toBe([ThrottleRequests::class.':2,1,hefesto-sync']);
+    expect(Route::getRoutes()->getByName('hefesto.sync.batch')?->gatherMiddleware())->toBe([ThrottleRequests::class.':hefesto-sync']);
 
     $this->actingAs($this->usuario())->sincronizar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())])->assertOk();
     $this->actingAs($this->usuario())->sincronizar([self::mutacion(2, 'RemateAbierto', 'create', 2, self::remate())])->assertOk();
```

```diff
--- a/packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php
+++ b/packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php
@@ -8,7 +8,6 @@
 use Hefesto\Declarativo\Sync\SyncRoutes;
 use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\GateFalso;
 use Hefesto\Php\Tests\Declarativo\Sync\SyncHttpTestCase;
-use Illuminate\Routing\Middleware\ThrottleRequests;
 use Illuminate\Support\Facades\DB;
 use Illuminate\Support\Facades\Route;
 use Orchestra\Testbench\Foundation\Application;
@@ -231,16 +230,6 @@
     $this->getJson('/api/v1/sync/batch')->assertStatus(405);
 });
 
-it('register() arma el middleware desde la configuración: grupo de la app más throttle propio', function () {
-    config(['hefesto-sync.middleware' => ['api', 'auth:sanctum', 15], 'hefesto-sync.throttle' => ['max_attempts' => 30, 'decay_minutes' => 2]]);
-
-    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum', ThrottleRequests::class.':30,2,hefesto-sync']);
-
-    config(['hefesto-sync.throttle' => ['max_attempts' => 'muchos']]);
-
-    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum', ThrottleRequests::class.':60,1,hefesto-sync']);
-});
-
 it('el provider solo no registra la ruta: sin SyncRoutes::register() el endpoint no existe', function () {
     $app = Application::create(options: ['extra' => ['providers' => [NucleoServiceProvider::class]]]);
 
```

```diff
--- a/packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php
+++ b/packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php
@@ -91,12 +91,13 @@
     $ruta = dirname(__DIR__, 3).'/config/hefesto-sync.php';
     $config = require $ruta;
 
-    expect(array_keys($config))->toBe(['entities', 'guard', 'middleware', 'throttle', 'max_mutations', 'max_body_bytes', 'require_policy'])
+    expect(array_keys($config))->toBe(['entities', 'guard', 'middleware', 'throttle', 'max_mutations', 'max_mutations_anonymous', 'max_body_bytes', 'require_policy'])
         ->and($config['entities'])->toBe([])
         ->and($config['guard'])->toBeNull()
         ->and($config['middleware'])->toBe(['api'])
-        ->and($config['throttle'])->toBe(['max_attempts' => 60, 'decay_minutes' => 1])
+        ->and($config['throttle'])->toBe(['max_attempts' => 60, 'decay_minutes' => 1, 'anonymous_max_attempts' => 20, 'anonymous_max_mutations' => 60])
         ->and($config['max_mutations'])->toBe(500)
+        ->and($config['max_mutations_anonymous'])->toBe(20)
         ->and($config['max_body_bytes'])->toBe(2097152)
         ->and($config['require_policy'])->toBeTrue()
         ->and((string) file_get_contents($ruta))->not->toContain('env(');
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync-fix 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncAuditoriaHttpTest.php tests/Declarativo/Sync/SyncAuditoriaThrottleTest.php tests/Declarativo/Sync/SyncThrottleTest.php tests/Declarativo/Sync/SyncEntityRegistryTest.php'
```

Salida esperada: fallos (415 esperado y llega 200; 413 esperado y llega 200; `Class "Hefesto\Declarativo\Sync\SyncThrottle" not found`;
middleware `…ThrottleRequests:2,1,hefesto-sync` en vez de `…:hefesto-sync`; claves de configuración). `--rojo` devuelve 0.

**Paso 3 — implementación.**

Archivo nuevo `packages/hefesto-php/src/Declarativo/Sync/SyncThrottle.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Cupos de la ruta de sync. La llave sale del guard de `hefesto-sync.guard`, no de `$request->user()`
 * (que mira el guard por omisión): con un guard propio, un usuario autenticado tiene su cupo por id y
 * no lo comparte con los anónimos de su misma IP. La configuración se lee en cada petición.
 */
final class SyncThrottle
{
    public const string NAME = 'hefesto-sync';

    private const int MAX_ATTEMPTS = 60;

    private const int ANONYMOUS_MAX_ATTEMPTS = 20;

    private const int ANONYMOUS_MAX_MUTATIONS = 60;

    /** Límite de peticiones del limitador con nombre `hefesto-sync`. */
    public static function limit(Request $request): Limit
    {
        $throttle = config('hefesto-sync.throttle');
        if (! is_array($throttle)) {
            return Limit::none();
        }

        $max = self::positive($throttle['max_attempts'] ?? null, self::MAX_ATTEMPTS);
        $decay = self::positive($throttle['decay_minutes'] ?? null, 1);
        $userId = self::userId();
        if ($userId !== null) {
            return Limit::perMinutes($decay, $max)->by('user:'.$userId);
        }

        // El cupo anónimo nunca supera al de un usuario.
        $anonymous = min($max, self::positive($throttle['anonymous_max_attempts'] ?? null, self::ANONYMOUS_MAX_ATTEMPTS));

        return Limit::perMinutes($decay, $anonymous)->by('ip:'.$request->ip());
    }

    /**
     * Descuenta `$count` mutaciones del cupo anónimo de la IP. false = no caben (y no se descuenta nada).
     * Sin `hefesto-sync.throttle` no hay cupo: se asume que limita otra capa.
     */
    public static function takeAnonymousMutations(Request $request, int $count): bool
    {
        $throttle = config('hefesto-sync.throttle');
        if (! is_array($throttle) || $count < 1) {
            return true;
        }

        $max = self::positive($throttle['anonymous_max_mutations'] ?? null, self::ANONYMOUS_MAX_MUTATIONS);
        $key = self::NAME.':mutations:ip:'.$request->ip();
        if (RateLimiter::remaining($key, $max) < $count) {
            return false;
        }

        RateLimiter::increment($key, self::positive($throttle['decay_minutes'] ?? null, 1) * 60, $count);

        return true;
    }

    private static function userId(): ?string
    {
        $guard = config('hefesto-sync.guard');
        $id = Auth::guard(is_string($guard) ? $guard : null)->user()?->getAuthIdentifier();

        return is_scalar($id) ? (string) $id : null;
    }

    private static function positive(mixed $value, int $default): int
    {
        return is_int($value) && $value > 0 ? $value : $default;
    }
}
```

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncBatchController.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncBatchController.php
@@ -14,6 +14,8 @@
 {
     public const int HARD_MAX_MUTATIONS = 500;
 
+    public const int ANONYMOUS_MAX_MUTATIONS = 20;
+
     public function __construct(
         private readonly SyncBatchProcessor $processor,
         private readonly Repository $config,
@@ -22,6 +24,11 @@
 
     public function __invoke(Request $request): JsonResponse
     {
+        // Un formulario de otro sitio solo puede enviar text/plain, urlencoded o multipart: sin JSON declarado no se lee el cuerpo.
+        if (! self::isJson($request)) {
+            return new JsonResponse(['message' => 'unsupported_media_type'], 415);
+        }
+
         $maxBytes = $this->config->get('hefesto-sync.max_body_bytes');
         if (strlen($request->getContent()) > (is_int($maxBytes) && $maxBytes > 0 ? $maxBytes : 2097152)) {
             return new JsonResponse(['message' => 'body_too_large'], 413);
@@ -33,19 +40,42 @@
             return new JsonResponse(['message' => 'invalid_batch'], 422);
         }
 
-        $max = $this->config->get('hefesto-sync.max_mutations');
-        if (count($mutations) > min(self::HARD_MAX_MUTATIONS, is_int($max) && $max > 0 ? $max : self::HARD_MAX_MUTATIONS)) {
+        $max = min(self::HARD_MAX_MUTATIONS, self::positive($this->config->get('hefesto-sync.max_mutations'), self::HARD_MAX_MUTATIONS));
+        if (count($mutations) > $max) {
             return new JsonResponse(['message' => 'batch_too_large'], 413);
         }
 
         $guard = $this->config->get('hefesto-sync.guard');
         $user = $this->auth->guard(is_string($guard) ? $guard : null)->user();
-        if ($user === null && $this->processor->requiresAuthentication($mutations)) {
-            return new JsonResponse(['message' => 'unauthenticated'], 401);
+        if ($user === null) {
+            if ($this->processor->requiresAuthentication($mutations)) {
+                return new JsonResponse(['message' => 'unauthenticated'], 401);
+            }
+            // Anónimo: lote más chico y cupo por mutación (no por petición), antes de procesar una sola.
+            $anonymousMax = self::positive($this->config->get('hefesto-sync.max_mutations_anonymous'), self::ANONYMOUS_MAX_MUTATIONS);
+            if (count($mutations) > min($max, $anonymousMax)) {
+                return new JsonResponse(['message' => 'batch_too_large'], 413);
+            }
+            if (! SyncThrottle::takeAnonymousMutations($request, count($mutations))) {
+                return new JsonResponse(['message' => 'too_many_requests'], 429);
+            }
         }
 
         $results = $this->processor->process($mutations, $user, gmdate('Y-m-d\TH:i:s\Z'));
 
         return new JsonResponse(['results' => array_map(static fn (MutationResult $r): array => $r->toArray(), $results)]);
     }
+
+    /** Solo `application/json` exacto (con o sin parámetros): `Request::isJson()` acepta cualquier valor que contenga `/json`. */
+    private static function isJson(Request $request): bool
+    {
+        $type = $request->headers->get('CONTENT_TYPE');
+
+        return is_string($type) && strtolower(trim(explode(';', $type, 2)[0])) === 'application/json';
+    }
+
+    private static function positive(mixed $value, int $default): int
+    {
+        return is_int($value) && $value > 0 ? $value : $default;
+    }
 }
```

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php
@@ -24,11 +24,9 @@
         $middleware = config('hefesto-sync.middleware', ['api']);
         $middleware = is_array($middleware) ? array_values(array_filter($middleware, is_string(...))) : ['api'];
 
-        $throttle = config('hefesto-sync.throttle');
-        if (is_array($throttle)) {
-            $max = $throttle['max_attempts'] ?? null;
-            $decay = $throttle['decay_minutes'] ?? null;
-            $middleware[] = ThrottleRequests::with(is_int($max) && $max > 0 ? $max : 60, is_int($decay) && $decay > 0 ? $decay : 1, 'hefesto-sync');
+        // Limitador con nombre (lo define NucleoServiceProvider): los cupos y su llave están en SyncThrottle.
+        if (is_array(config('hefesto-sync.throttle'))) {
+            $middleware[] = ThrottleRequests::using(SyncThrottle::NAME);
         }
 
         return Router::post(self::URI, SyncBatchController::class)->middleware($middleware)->name(self::NAME);
```

```diff
--- a/packages/hefesto-php/src/Core/NucleoServiceProvider.php
+++ b/packages/hefesto-php/src/Core/NucleoServiceProvider.php
@@ -10,6 +10,8 @@
 use Hefesto\Declarativo\DenyAllStepUpMfaGate;
 use Hefesto\Declarativo\Sync\SyncBatchProcessor;
 use Hefesto\Declarativo\Sync\SyncEntityRegistry;
+use Hefesto\Declarativo\Sync\SyncThrottle;
+use Illuminate\Cache\RateLimiter;
 use Illuminate\Contracts\Auth\Access\Gate;
 use Illuminate\Contracts\Foundation\Application;
 use Illuminate\Support\ServiceProvider;
@@ -37,6 +39,11 @@
             $app->make(LoggerInterface::class),
             config('hefesto-sync.require_policy') !== false,
         ));
+        // Perezoso: el limitador se define cuando alguien resuelve el RateLimiter (el middleware throttle),
+        // así existe aunque las rutas vengan de la caché de rutas.
+        $this->callAfterResolving(RateLimiter::class, static function (RateLimiter $limiter): void {
+            $limiter->for(SyncThrottle::NAME, SyncThrottle::limit(...));
+        });
     }
 
     public function boot(): void
```

```diff
--- a/packages/hefesto-php/config/hefesto-sync.php
+++ b/packages/hefesto-php/config/hefesto-sync.php
@@ -29,11 +29,16 @@
     // Middleware de la ruta. La autenticación la decide cada entidad (security.publicWritable).
     'middleware' => ['api'],
 
-    // Peticiones por minuto por usuario o IP; null lo desactiva (solo si ya limita otra capa).
-    'throttle' => ['max_attempts' => 60, 'decay_minutes' => 1],
+    // Cupos por ventana de `decay_minutes`; null los desactiva (solo si ya limita otra capa).
+    // Con usuario: `max_attempts` peticiones por id de usuario del guard de arriba. Sin usuario, por IP:
+    // `anonymous_max_attempts` peticiones (nunca más que `max_attempts`) y `anonymous_max_mutations` mutaciones.
+    'throttle' => ['max_attempts' => 60, 'decay_minutes' => 1, 'anonymous_max_attempts' => 20, 'anonymous_max_mutations' => 60],
 
     // Tope de mutaciones por lote: nunca más de 500 aunque acá se ponga más.
     'max_mutations' => 500,
+
+    // Tope por lote sin usuario (entidades publicWritable): nunca más que max_mutations.
+    'max_mutations_anonymous' => 20,
 
     // Tope del cuerpo en bytes (2 MiB).
     'max_body_bytes' => 2097152,
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync-fix 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync tests/NucleoServiceProviderTest.php'
bash $S/verificar.sh md-sync-fix 2 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Salida esperada: `Tests: 225 passed` (ningún `failed`) y `[OK] No errors`, con `exit=0`.

**Criterios de aceptación**

- A1 invertido: `text/plain`, urlencoded, multipart, `application/problem+json`, `text/plain; x=/json` y sin cabecera
  → 415 y cero filas; `application/json` (con parámetros o en mayúsculas) sigue funcionando.
- A3 invertido: un anónimo con 21 o 500 `create` públicos → 413 y cero filas en `ficha_comercio` y en el libro; con
  20 pasa; un usuario autenticado no tiene ese tope. A3b invertido: 20 rechazos anónimos → cero filas en el libro.
- A4 invertido: con `hefesto-sync.guard = otro`, tres peticiones anónimas (la tercera 429) no impiden las dos del
  usuario autenticado; cada usuario tiene su cupo.
- El cupo anónimo por mutación responde 429 `too_many_requests` sin procesar y sin descontar el lote rechazado.
- `SyncRoutes::register()` agrega exactamente `Illuminate\Routing\Middleware\ThrottleRequests:hefesto-sync`
  cuando `hefesto-sync.throttle` es un arreglo, y nada cuando es `null`.
- El limitador se define en `register()` del provider con `callAfterResolving`, no en `boot()`.

**Commit:** `git commit --only --` con los diez archivos de esta tarea.

## Tarea 3: Poda del libro (M-3) y columnas reservadas del registro (B-2)

**Archivos**

- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaPodaTest.php`
- Crear `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RemateConTimestamps.php`
- Crear `packages/hefesto-php/src/Declarativo/Sync/SyncPruneCommand.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php`
- Modificar `packages/hefesto-php/src/Core/NucleoServiceProvider.php`

**Firmas exactas**

```php
// SyncLedger
/** Borra las filas que nadie toca desde antes de `$before` (`Y-m-d H:i:s`). Devuelve cuántas borró. */
public function prune(string $before): int

// SyncEntityRegistry
/** @return list<SyncEntity> todas las registradas, tengan o no `offline.enabled` */
public function all(): array

// Comando artisan
final class SyncPruneCommand extends \Illuminate\Console\Command   // hefesto:sync-prune {--days=90}
public function handle(SyncEntityRegistry $registry): int           // 0 = podó; 1 = --days inválido (no borra nada)
```

Mensaje de la excepción de B-2 (los tests lo comparan):
`hefesto-sync.entities[{$i}]: el campo {$reserved} del manifiesto es una columna reservada del modelo`.

**Paso 1 — tests primero.**

`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RemateConTimestamps.php`

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

/** Modelo con clave, timestamps y borrado lógico renombrados: el registro tiene que preguntarle al modelo, no asumir nombres. */
final class RemateConTimestamps extends Model
{
    use SoftDeletes;

    public const CREATED_AT = 'creado_en';

    public const UPDATED_AT = 'modificado_en';

    public const DELETED_AT = 'borrado_en';

    public $incrementing = false;

    protected $table = 'remate_cierre';

    protected $primaryKey = 'codigo';

    protected $keyType = 'string';

    protected $guarded = ['*'];
}
```

`packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaPodaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\SyncEntityRegistry;
use Hefesto\Declarativo\Sync\SyncLedger;
use Hefesto\Declarativo\Sync\SyncMisconfigured;
use Hefesto\Php\Tests\Declarativo\Sello;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateConTimestamps;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;

uses(SyncTestCase::class);

/** Fila del libro con `updated_at` hace `$dias` días. */
function filaDelLibro(int $n, string $estado, int $dias): void
{
    $fecha = date('Y-m-d H:i:s', time() - $dias * 86400);
    DB::table('hefesto_sync_mutations')->insert(['mutation_id' => sprintf('019ac1f0-0000-7000-8000-%012x', $n), 'entity' => 'RemateAbierto',
        'record_id' => sprintf('019ac1f0-0000-7000-8000-%012x', 1000 + $n), 'op' => 'create', 'status' => $estado, 'errors' => '[]',
        'created_at' => $fecha, 'updated_at' => $fecha]);
}

// ---------------------------------------------------------------- M-3 poda del libro

it('M-3 SyncLedger::prune borra solo las filas anteriores a la fecha y dice cuántas', function () {
    filaDelLibro(1, 'applied', 40);
    filaDelLibro(2, 'rejected', 31);
    filaDelLibro(3, 'applied', 29);
    filaDelLibro(4, 'conflict', 0);

    $borradas = (new SyncLedger(DB::connection()))->prune(date('Y-m-d H:i:s', time() - 30 * 86400));

    expect($borradas)->toBe(2)
        ->and(DB::table('hefesto_sync_mutations')->orderBy('mutation_id')->pluck('status')->all())->toBe(['applied', 'conflict']);
});

it('M-3 hefesto:sync-prune --days poda el libro de las conexiones de las entidades registradas', function () {
    filaDelLibro(1, 'applied', 40);
    filaDelLibro(2, 'rejected', 31);
    filaDelLibro(3, 'applied', 29);

    $this->artisan('hefesto:sync-prune', ['--days' => 30])->expectsOutputToContain('2 filas podadas')->assertExitCode(0);

    expect(DB::table('hefesto_sync_mutations')->pluck('mutation_id')->all())->toBe(['019ac1f0-0000-7000-8000-000000000003']);
});

it('M-3 hefesto:sync-prune sin --days conserva 90 días', function () {
    filaDelLibro(1, 'applied', 91);
    filaDelLibro(2, 'applied', 89);

    $this->artisan('hefesto:sync-prune')->assertExitCode(0);

    expect(DB::table('hefesto_sync_mutations')->pluck('mutation_id')->all())->toBe(['019ac1f0-0000-7000-8000-000000000002']);
});

it('M-3 hefesto:sync-prune rechaza un --days que no sea un entero positivo y no borra nada', function (mixed $dias) {
    filaDelLibro(1, 'applied', 4000);

    $this->artisan('hefesto:sync-prune', ['--days' => $dias])->expectsOutputToContain('--days')->assertExitCode(1);

    expect(DB::table('hefesto_sync_mutations')->count())->toBe(1);
})->with(['cero' => [0], 'negativo' => ['-5'], 'texto' => ['todos'], 'decimal' => ['1.5'], 'inyección' => ['1 OR 1=1'], 'vacío' => [''], 'enorme' => ['99999']]);

it('M-3 el comando queda registrado por el provider', function () {
    expect(array_keys(Artisan::all()))->toContain('hefesto:sync-prune');
});

// ---------------------------------------------------------------- B-2 campos del manifiesto sobre columnas reservadas

it('B-2 no registra una entidad cuyo manifiesto trae un campo que es clave primaria, timestamp o deleted_at del modelo', function (string $columna, string $modelo) {
    $manifiesto = self::variante('remate_cierre', 'RemateReservado', ['"name": "titulo"' => '"name": "'.$columna.'"']);

    expect(fn () => SyncEntityRegistry::fromConfig([['manifest' => $manifiesto, 'model' => $modelo]]))
        ->toThrow(SyncMisconfigured::class, "el campo {$columna} del manifiesto es una columna reservada del modelo");
})->with([
    'clave primaria' => ['id', RemateCierre::class],
    'created_at' => ['created_at', RemateCierre::class],
    'updated_at' => ['updated_at', RemateCierre::class],
    'deleted_at' => ['deleted_at', RemateCierre::class],
    'clave primaria propia' => ['codigo', RemateConTimestamps::class],
    'timestamp renombrado' => ['creado_en', RemateConTimestamps::class],
    'borrado renombrado' => ['borrado_en', RemateConTimestamps::class],
]);

it('B-2 un campo con otro nombre se registra, y all() devuelve todas las entidades', function () {
    $registro = SyncEntityRegistry::fromConfig([
        ['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateConTimestamps::class],
        ['manifest' => Sello::ruta('onboarding_hogar'), 'model' => RemateCierre::class],
    ]);

    expect(array_map(static fn ($e): string => $e->manifest->entity, $registro->all()))->toBe(['RemateCierre', 'OnboardingHogar']);
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync-fix 3 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncAuditoriaPodaTest.php'
```

Salida esperada: fallos (`Call to undefined method …SyncLedger::prune()`, el comando `hefesto:sync-prune` no existe,
`SyncMisconfigured` no se lanza, `all()` no existe). `--rojo` devuelve 0.

**Paso 3 — implementación.**

Archivo nuevo `packages/hefesto-php/src/Declarativo/Sync/SyncPruneCommand.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Illuminate\Console\Command;

/**
 * Poda del libro de idempotencia. Una fila `applied` podada deja de proteger contra el reenvío de esa
 * mutación: `--days` tiene que ser mayor que el tiempo máximo que un cliente pasa sin sincronizar.
 */
final class SyncPruneCommand extends Command
{
    /** @var string */
    protected $signature = 'hefesto:sync-prune {--days=90 : Días de antigüedad (updated_at) desde los que se borra}';

    /** @var string */
    protected $description = 'Borra del libro hefesto_sync_mutations las filas más antiguas que --days';

    public function handle(SyncEntityRegistry $registry): int
    {
        $days = $this->option('days');
        if (! is_scalar($days) || preg_match('/\A[1-9][0-9]{0,3}\z/D', (string) $days) !== 1) {
            $this->error('--days debe ser un entero entre 1 y 9999');

            return self::FAILURE;
        }

        $before = date('Y-m-d H:i:s', time() - ((int) $days) * 86400);
        $deleted = 0;
        $seen = [];
        foreach ($registry->all() as $entity) {
            // El libro vive en la conexión de cada modelo: se poda una vez por conexión.
            $connection = $entity->newModel()->getConnection();
            $name = (string) $connection->getName();
            if (! isset($seen[$name])) {
                $seen[$name] = true;
                $deleted += (new SyncLedger($connection))->prune($before);
            }
        }

        $this->info("hefesto-sync: {$deleted} filas podadas (anteriores a {$before})");

        return self::SUCCESS;
    }
}
```

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php
@@ -62,6 +62,12 @@
         $this->connection->table(self::TABLE)->insert($values + ['mutation_id' => $mutation->mutationId, 'created_at' => $now]);
     }
 
+    /** Borra las filas que nadie toca desde antes de `$before` (`Y-m-d H:i:s`). Devuelve cuántas borró. */
+    public function prune(string $before): int
+    {
+        return $this->connection->table(self::TABLE)->where('updated_at', '<', $before)->delete();
+    }
+
     private static function userId(?Authenticatable $user): ?string
     {
         $id = $user?->getAuthIdentifier();
```

```diff
--- a/packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php
+++ b/packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php
@@ -45,10 +45,24 @@
                 throw new SyncMisconfigured("hefesto-sync.entities[{$i}].version_column choca con un campo del manifiesto");
             }
 
+            $instance = new $model;
+            $deletedAt = method_exists($instance, 'getDeletedAtColumn') ? $instance->getDeletedAtColumn() : 'deleted_at';
+            foreach ([$instance->getKeyName(), $instance->getCreatedAtColumn(), $instance->getUpdatedAtColumn(), $deletedAt] as $reserved) {
+                if (is_string($reserved) && $manifest->field($reserved) !== null) {
+                    throw new SyncMisconfigured("hefesto-sync.entities[{$i}]: el campo {$reserved} del manifiesto es una columna reservada del modelo");
+                }
+            }
+
             $entities[$manifest->entity] = new SyncEntity($manifest, $model, $versionColumn);
         }
 
         return new self($entities);
+    }
+
+    /** @return list<SyncEntity> todas las registradas, tengan o no `offline.enabled` */
+    public function all(): array
+    {
+        return array_values($this->entities);
     }
 
     /** null si no está registrada o si su manifiesto no habilita offline: para el cliente ambas son `unknown_entity`. */
```

```diff
--- a/packages/hefesto-php/src/Core/NucleoServiceProvider.php
+++ b/packages/hefesto-php/src/Core/NucleoServiceProvider.php
@@ -10,8 +10,10 @@
 use Hefesto\Declarativo\DenyAllStepUpMfaGate;
 use Hefesto\Declarativo\Sync\SyncBatchProcessor;
 use Hefesto\Declarativo\Sync\SyncEntityRegistry;
+use Hefesto\Declarativo\Sync\SyncPruneCommand;
 use Hefesto\Declarativo\Sync\SyncThrottle;
 use Illuminate\Cache\RateLimiter;
+use Illuminate\Console\Command;
 use Illuminate\Contracts\Auth\Access\Gate;
 use Illuminate\Contracts\Foundation\Application;
 use Illuminate\Support\ServiceProvider;
@@ -58,6 +60,10 @@
             $this->publishesMigrations([
                 __DIR__.'/../../database/migrations' => $this->app->databasePath('migrations'),
             ], 'hefesto-sync-migrations');
+
+            if (class_exists(Command::class)) {
+                $this->commands([SyncPruneCommand::class]);
+            }
         }
     }
 }
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync-fix 3 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync tests/NucleoServiceProviderTest.php'
bash $S/verificar.sh md-sync-fix 3 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Salida esperada: `Tests: 244 passed` (los 19 casos de `SyncAuditoriaPodaTest` en verde, ningún `failed`) y `[OK] No errors`, con `exit=0`.

**Criterios de aceptación**

- `hefesto:sync-prune --days=30` borra solo las filas con `updated_at` anterior a 30 días, en la conexión de cada
  entidad registrada (una vez por conexión), y sale con 0; sin `--days` usa 90.
- `--days` que no calza con `/\A[1-9][0-9]{0,3}\z/D` (0, negativo, texto, decimal, `1 OR 1=1`, vacío, 99999) sale con
  1 y no borra nada. El valor nunca se interpola en SQL: solo se usa `(int) $days` para calcular una fecha.
- El comando se registra solo en consola y solo si existe `Illuminate\Console\Command`.
- Un manifiesto con un campo `id`, `created_at`, `updated_at`, `deleted_at` (o los nombres propios del modelo) hace
  fallar `SyncEntityRegistry::fromConfig()` con `SyncMisconfigured`.

**Commit:** `git commit --only --` con los seis archivos de esta tarea.

## Tarea 4: README del paquete y job de CI

**Archivos**

- Modificar `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php`
- Modificar `packages/hefesto-php/README.md`
- Modificar `tests/Generador/CiDelNucleoTest.php`
- Modificar `.github/workflows/motor-declarativo.yml`

**Paso 1 — tests primero.**

Agregar al final de `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php` (el test existente no se toca):

```diff
--- a/packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php
+++ b/packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php
@@ -16,3 +16,19 @@
         expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona {$esperado}");
     }
 });
+
+it('el README documenta las correcciones de la auditoría de seguridad del sync', function () {
+    $readme = (string) file_get_contents(dirname(__DIR__, 3).'/README.md');
+
+    foreach (['415', 'unsupported_media_type', 'X-XSRF-TOKEN', 'XSRF-TOKEN', 'PreventRequestForgery', 'statefulApi()', 'Bearer',
+        'preventRequestForgery(except', 'max_mutations_anonymous', 'anonymous_max_attempts', 'anonymous_max_mutations', '429',
+        'too_many_requests', 'SyncThrottle', 'hefesto-sync.guard', 'hefesto:sync-prune', '--days', 'lockForUpdate', 'after_field',
+        'required_if', 'future_date', 'antes** de decir si el registro existe', 'instancia vacía', 'no asigna dueño', 'creating',
+        'columna reservada', 'deleted_at', 'job `hefesto-php`', 'motor-declarativo.yml'] as $esperado) {
+        expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona {$esperado}");
+    }
+
+    expect($readme)->not->toContain('Hoy el CI no corre esta suite')
+        // La policy va antes que la existencia en la tabla de pasos.
+        ->and(strpos($readme, '| policy de Laravel del modelo'))->toBeLessThan(strpos($readme, '| el registro existe (update/delete)'));
+});
```

En `tests/Generador/CiDelNucleoTest.php`, reemplazar **entero** el último test del archivo
(`it('motor-declarativo prueba los paquetes TypeScript en matriz y la paridad entre runtimes', …)`, líneas 302-325) por:

```php
it('motor-declarativo prueba los paquetes TypeScript en matriz, la suite de hefesto-php y la paridad entre runtimes', function (): void {
    $workflow = workflowDeCi('motor-declarativo');
    $texto = (string) file_get_contents(base_path('.github/workflows/motor-declarativo.yml'));
    $matriz = $workflow['jobs']['paquetes-ts']['strategy']['matrix']['paquete'] ?? [];
    $ts = ordenesDe(pasosDe($workflow, 'paquetes-ts'));
    $paridad = ordenesDe(pasosDe($workflow, 'paridad'));
    $pasosPhp = pasosDe($workflow, 'hefesto-php');
    $php = ordenesDe($pasosPhp);

    expect($matriz)->toBe(['hefesto-astro-ui', 'hefesto-mobile-ui'])
        ->and($ts)->toContain('npm ci')->toContain('npm test')->toContain('npx tsc --noEmit')->toContain('npm audit --audit-level=high')
        ->and($texto)->toContain('paridad.test.mjs')
        ->and($paridad)->toContain('core-rs/npm/validator-wasm/scripts/build.sh')
        ->and($paridad)->toContain('node --test tools/motor-declarativo/test/paridad.test.mjs')
        ->and($texto)->toContain('wasm-bindgen-cli')->toContain('0.2.130')
        ->and($php)->toContain('composer install --no-interaction --no-progress --prefer-dist')
        ->and($php)->toContain('php -d zend.assertions=1 vendor/bin/pest')
        ->and($php)->toContain('vendor/bin/phpstan analyse --memory-limit=2G')
        ->and($workflow['permissions'] ?? null)->toBe(['contents' => 'read'])
        ->and(disparadoresDe($workflow))->toHaveKeys(['push', 'pull_request']);

    // La suite y PHPStan corren DENTRO del paquete, con su propio vendor y su phpstan.neon.
    $enElPaquete = array_values(array_filter($pasosPhp, fn (array $p): bool => ($p['working-directory'] ?? null) === 'packages/hefesto-php'));
    expect(ordenesDe($enElPaquete))->toContain('composer install')->toContain('vendor/bin/pest')->toContain('vendor/bin/phpstan');

    $setupPhp = array_values(array_filter($pasosPhp, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'shivammathur/setup-php@')));
    expect($setupPhp)->toHaveCount(1)
        ->and((string) $setupPhp[0]['with']['php-version'])->toBe('8.4')
        ->and((string) $setupPhp[0]['with']['extensions'])->toContain('pdo_sqlite');

    foreach (['paquetes-ts', 'hefesto-php', 'paridad'] as $job) {
        foreach (pasosDe($workflow, $job) as $paso) {
            if (isset($paso['uses'])) {
                expect($paso['uses'])->toMatch('/@[0-9a-f]{40}$/', "acción sin fijar por SHA: {$paso['uses']}");
            }
        }
    }
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync-fix 4 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php'
```

Salida esperada: `1 failed, 1 passed` («El README no menciona 415»). `--rojo` devuelve 0.

El candado de CI vive en la suite de la **raíz** del repo, que necesita el `vendor/` de la raíz (este worktree no lo
trae). Instalarlo una vez y correr el rojo:

```bash
bash $S/verificar.sh md-sync-fix 4 'test -x vendor/bin/pest || composer install --no-interaction --no-progress --prefer-dist'
bash $S/verificar.sh md-sync-fix 4 --rojo 'php vendor/bin/pest tests/Generador/CiDelNucleoTest.php'
```

Salida esperada del segundo: falla solo el test nuevo («falta el job «hefesto-php»»). Si el `composer install` de la
raíz no se puede completar (credenciales de los repos `vcs` privados), **no** se inventa la evidencia: se deja
registrado el fallo con `verificar.sh`, se sigue con el resto de la tarea y se reporta como pendiente.

**Paso 3 — implementación.**

`packages/hefesto-php/README.md`:

```diff
--- a/packages/hefesto-php/README.md
+++ b/packages/hefesto-php/README.md
@@ -185,23 +185,53 @@
 | `mutation_id` UUIDv7 canónico en minúsculas | `rejected` `invalid_mutation_id` |
 | entidad registrada y con `offline.enabled` | `rejected` `unknown_entity` |
 | `op` ∈ create/update/delete, `record_id` UUIDv7, `base_version` entero ≥ 0 o null | `rejected` `invalid_op` / `invalid_record_id` / `invalid_base_version` |
-| idempotencia: el `mutation_id` ya se aplicó | `duplicate` con la versión guardada, sin reaplicar (`mutation_id_reused` si es de otro usuario, registro u operación) |
+| idempotencia: el `mutation_id` ya se aplicó (se consulta al llegar y otra vez dentro del candado del registro) | `duplicate` con la versión guardada, sin reaplicar (`mutation_id_reused` si es de otro usuario, registro u operación) |
 | sin usuario solo pasa un `create` sobre una entidad `security.publicWritable` | `rejected` `unauthenticated` (el endpoint ya respondió 401 al lote) |
 | `offline.sync` ∈ bidirectional/push_only | `rejected` `sync_disabled` (`pull_only`) |
 | `conflictStrategy: append_only` solo admite `create` | `rejected` `append_only` |
 | `security.stepUpMfa` → `StepUpMfaGate::passes($user, $op, $manifest)` | `rejected` `step_up_required` |
 | `Validator` (create completo, update `partial`, delete sin payload) | `rejected` con los pares `(field, rule)` del contrato |
+| policy de Laravel del modelo (`create`, `update`, `delete`), **antes** de decir si el registro existe | `rejected` `forbidden` |
 | el registro existe (update/delete) o no existe (create) | `rejected` `record_not_found` / `record_exists` |
-| policy de Laravel del modelo (`create`, `update`, `delete`) | `rejected` `forbidden` |
 | `server_wins` y `base_version` ≠ versión actual | `conflict` con la versión actual, sin aplicar |
+| update: reglas entre campos (`after_field`, `required_if`) sobre el registro actual fusionado con el payload | `rejected` con los pares `(field, rule)` del contrato |
 
 `last_write_wins` aplica sin mirar `base_version`. Aplicada, la versión sube en 1 (`create` parte en 1; `delete`
 devuelve `server_version: null`). Los errores que no son de un campo llevan `field: ""`, igual que `step_up_required`
 en el cliente.
 
+**Update parcial.** El payload de un `update` se valida en modo `partial`, y además, ya con el registro bloqueado, se
+valida en modo completo el registro actual fusionado con el payload, quedándose con las reglas que miran otro campo
+(`after_field`, `required_if`): un update no puede dejar el registro en un estado que `create` rechazaría. Las demás
+reglas no se repiten sobre lo ya guardado (`future_date` impediría editar un registro vencido). Los valores guardados se
+llevan al tipo del contrato antes de comparar (un booleano que el driver entrega como `0`/`1`, una fecha con cast
+`datetime`, un número que llega como texto); un cast propio que devuelva otra cosa deja la regla sin evaluar, así que
+el modelo debe exponer cada campo del manifiesto con su tipo.
+
+**Sin oráculo de existencia.** La policy se evalúa antes de responder `record_exists` o `record_not_found`: quien no
+tiene permiso recibe `forbidden` exista o no el registro. En un `update` o `delete` sobre un id que no existe, la policy
+se evalúa contra una instancia vacía del modelo (solo con la clave); si la niega o lanza, la respuesta es `forbidden`.
+Queda un residuo aceptado: una policy que permite sobre la instancia vacía pero niega un registro concreto deja
+distinguir ese registro de uno inexistente, y un `create` permitido (también el anónimo de una entidad
+`publicWritable`) responde `record_exists` si el id ya está tomado. Los ids son UUIDv7: no se adivinan.
+
 **Idempotencia.** Solo `applied` es terminal. El cliente retira del outbox una mutación `duplicate`, así que un rechazo
 o un conflicto guardados **no** se devuelven como `duplicate`: se reevalúan cuando el cliente reintenta (por ejemplo,
-después de completar el step-up). El libro guarda el sobre y el resultado, nunca el payload.
+después de completar el step-up). El libro guarda el sobre y el resultado, nunca el payload. La consulta
+se repite dentro de la transacción, después del `lockForUpdate` del registro: si otra petición aplicó el mismo
+`mutation_id` mientras esta esperaba, responde `duplicate` (o `mutation_id_reused`) y no escribe. Una fila `applied`
+nunca se degrada a `conflict` ni a `rejected`. Los rechazos de una petición **sin usuario** no se guardan.
+
+**Poda del libro.** `php artisan hefesto:sync-prune --days=90` borra las filas sin tocar hace más de `--days` días
+(por omisión 90; entero entre 1 y 9999) en la conexión de cada entidad registrada. Una fila `applied` podada deja de
+proteger contra el reenvío de esa mutación: `--days` tiene que superar el tiempo máximo que un cliente pasa sin
+sincronizar. Agendarlo es decisión de la aplicación (`Schedule::command('hefesto:sync-prune --days=90')->daily()`).
+
+**Dueño del registro.** `create` escribe solo los campos del manifiesto y la clave: **no asigna dueño**. Si la policy
+de `update`/`delete` compara una columna de dueño (`user_id`, `comercio_id`), esa columna no puede ser un campo del
+manifiesto (el cliente la elegiría) y la aplicación la asigna en el evento `creating` del modelo desde el usuario
+autenticado. El registro rechaza al arrancar (`SyncMisconfigured`, «columna reservada») un manifiesto con un campo que
+coincida con la clave primaria, las columnas de timestamps o la de borrado lógico (`deleted_at`) del modelo.
 
 **Seguridad (falla cerrado).**
 
@@ -212,10 +242,25 @@
   decisión explícita de la aplicación.
 - `stepUpMfa` usa el contrato `StepUpMfaGate`: con `DenyAllStepUpMfaGate` (el enlace por defecto) toda escritura de esa
   entidad queda en `step_up_required`.
+- **CSRF.** El endpoint responde 415 `unsupported_media_type` a todo lo que no declare `Content-Type:
+  application/json` (un formulario de otro sitio solo puede enviar `text/plain`, urlencoded o multipart). Eso no
+  reemplaza al middleware. Combinaciones soportadas en `hefesto-sync.middleware`: (a) `['api', 'auth:sanctum']` con
+  token Bearer y sin cookies (app móvil o Tauri); (b) sesión por cookie con CSRF activo: `['web']`, que trae
+  `PreventRequestForgery`, o `['api', 'auth:sanctum']` con `statefulApi()` de Sanctum. En (b) el cliente
+  (`packages/hefesto-mobile-ui`) envía la cabecera `X-XSRF-TOKEN` con el valor de la cookie `XSRF-TOKEN`. **Nunca**
+  eximir `api/v1/sync/batch` de CSRF (`preventRequestForgery(except: …)`) ni montar la ruta con sesión por cookie y
+  sin ese middleware.
 - Topes antes de mirar una mutación: cuerpo ≤ `max_body_bytes` (2 MiB) → 413 `body_too_large`; lote ≤
   `max_mutations` (nunca más de 500) → 413 `batch_too_large`; cuerpo que no es `{"mutations": [...]}` → 422
-  `invalid_batch`. `throttle` (60 por minuto) va como middleware de la ruta y cuenta por usuario o, sin usuario, por
-  IP: detrás de un proxy o túnel hay que configurar `TrustProxies`, o todos los clientes comparten un solo cupo.
+  `invalid_batch`.
+- **Sin usuario** (entidades `publicWritable`): lote ≤ `max_mutations_anonymous` (20; nunca más que `max_mutations`)
+  → 413 `batch_too_large`, y un cupo de **mutaciones** por IP (`throttle.anonymous_max_mutations`, 60 por ventana) →
+  429 `too_many_requests` sin procesar ni descontar el lote que no cabe. El cliente envía lotes de 20 por omisión.
+- `throttle` va como middleware de la ruta, con el limitador con nombre `hefesto-sync` (`SyncThrottle`): 60 peticiones
+  por minuto por id de usuario **del guard de `hefesto-sync.guard`**, y sin usuario `anonymous_max_attempts` (20, nunca
+  más que `max_attempts`) por IP, en un cupo aparte: los anónimos de una IP no agotan el de un usuario autenticado.
+  Detrás de un proxy o túnel hay que configurar `TrustProxies`, o todos los anónimos comparten un solo cupo.
+  `throttle: null` apaga los tres cupos (solo si ya limita otra capa).
 - La respuesta y el log solo llevan `mutation_id`, entidad, operación, estado, versión y pares `(field, rule)`. Los
   valores del payload —incluidos los campos `encrypt`— no vuelven ni se registran; de una excepción se anota la clase,
   nunca el mensaje (el de una `QueryException` trae los valores enlazados).
@@ -236,8 +281,9 @@
 
 La suite lee `core-rs/vectores/v1/` por ruta relativa. **Un vector cuya función no tiene ejecutor en
 `tests/Vectores.php` ni una exclusión declarada hace fallar la suite**: agregar un caso en el núcleo obliga a este
-paquete. Hoy el CI no corre esta suite (los `testsuite` de `phpunit.xml` son los de la aplicación): lo agrega el plan
-`paridad-nucleo-ci`.
+paquete. El CI corre esta suite y el PHPStan del paquete en el job `hefesto-php` de
+`.github/workflows/motor-declarativo.yml` (`php -d zend.assertions=1 vendor/bin/pest` y `vendor/bin/phpstan analyse`
+desde `packages/hefesto-php`, con su propio `composer install`).
 
 ## Lo que no porta
 
```

`.github/workflows/motor-declarativo.yml`: insertar este job entre `paquetes-ts` y `paridad` (después de la línea 88,
`run: npm audit --audit-level=high`, dejando una línea en blanco antes y después). Mismo `runs-on` que los otros dos
jobs, mismas acciones y mismos SHA que ya usa el archivo:

```yaml
  hefesto-php:
    name: Paquete hefesto-php (Pest y PHPStan)
    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
    timeout-minutes: 20

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      # La suite lee schemas/modulos/ y core-rs/vectores/v1/ por ruta relativa; nada de eso viaja al
      # proyecto generado: se omite en vez de fallar.
      - name: ¿Hay paquete y vectores en este checkout?
        id: paquete
        run: |
          if [ -f packages/hefesto-php/composer.json ] && [ -d schemas/modulos ] && [ -d core-rs/vectores/v1 ]; then
            echo "presente=true" >> "$GITHUB_OUTPUT"
          else
            echo "presente=false" >> "$GITHUB_OUTPUT"
            echo "::notice::No hay packages/hefesto-php/ con sus vectores en este checkout: se omite."
          fi

      # pdo_sqlite: el servidor de sync se prueba contra SQLite en memoria.
      - name: Setup PHP
        if: steps.paquete.outputs.presente == 'true'
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.4'
          extensions: mbstring, pdo_sqlite
          coverage: none
          tools: composer:v2

      - name: Dependencias de hefesto/php (composer.lock)
        if: steps.paquete.outputs.presente == 'true'
        working-directory: packages/hefesto-php
        run: composer install --no-interaction --no-progress --prefer-dist

      # zend.assertions=1: los assert() de los tests no se compilan fuera.
      - name: Tests
        if: steps.paquete.outputs.presente == 'true'
        working-directory: packages/hefesto-php
        run: php -d zend.assertions=1 vendor/bin/pest

      - name: PHPStan nivel 8
        if: steps.paquete.outputs.presente == 'true'
        working-directory: packages/hefesto-php
        run: vendor/bin/phpstan analyse --memory-limit=2G --no-progress
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync-fix 4 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php tests/Declarativo/ReadmeDeclarativoTest.php tests/ParidadCompletaTest.php'
bash $S/verificar.sh md-sync-fix 4 'php vendor/bin/pest tests/Generador/CiDelNucleoTest.php'
```

Salida esperada: ningún `failed` en ambos, `exit=0`.

**Criterios de aceptación**

- El README documenta: 415 y combinaciones de middleware soportadas (token Bearer sin cookies; `web` o Sanctum
  `statefulApi()` con CSRF; nunca eximir la ruta), `X-XSRF-TOKEN`, topes y cupos anónimos, limitador por guard,
  idempotencia dentro del candado, poda, reglas entre campos en update, ausencia de oráculo con su residuo, columnas
  reservadas y asignación de dueño en `creating`. Ya no dice que el CI no corre la suite.
- En la tabla de pasos, la fila de la policy queda antes que la de existencia.
- El workflow tiene el job `hefesto-php` con `composer install`, `php -d zend.assertions=1 vendor/bin/pest` y
  `vendor/bin/phpstan analyse --memory-limit=2G --no-progress`, los tres con `working-directory: packages/hefesto-php`,
  `timeout-minutes`, el conmutador `RUNNER_CI` y acciones fijadas por SHA de 40 hexadecimales.
- `tests/Generador/CiDelNucleoTest.php` completo en verde (incluye «todo job hospedado usa el conmutador» y «todo
  job del núcleo declara un tope de minutos», que recorren el job nuevo).

**Commit:** `git commit --only -- packages/hefesto-php/README.md packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php tests/Generador/CiDelNucleoTest.php .github/workflows/motor-declarativo.yml`
(el `vendor/` de la raíz está ignorado por git: no se commitea).

## Tarea 5: Cliente del outbox (M-4: `X-XSRF-TOKEN`; M-3: lote de 20)

**Archivos**

- Modificar `packages/hefesto-mobile-ui/tests/outbox-engine.test.ts`
- Modificar `packages/hefesto-mobile-ui/src/outbox/engine.ts`
- Modificar `packages/hefesto-mobile-ui/README.md`

**Firmas exactas**

```ts
// OutboxEngineOptions (campos nuevos o cambiados)
batchSize?: number;            // por defecto 20 (antes 50)
readCookies?: () => string;    // por defecto document.cookie si hay documento; '' si no

/** Valor decodificado de la cookie `XSRF-TOKEN`, o `null` si no viene, viene vacía o no es un valor de cabecera válido. */
export function xsrfToken(cookies: string): string | null
```

Comprobado: `engine.ts:284` **ya** envía `content-type: application/json`; no se cambia, se vuelve a afirmar en los
tests. El token solo viaja a la ruta fija del origen propio (`resolveSameOrigin(SYNC_PATH, this.origin)`), nunca a
una URL que elija el llamador.

**Paso 1 — tests primero.** Preparar el paquete (el worktree no trae `node_modules`):

```bash
bash $S/verificar.sh md-sync-fix 5 'cd packages/hefesto-mobile-ui && npm ci --no-audit --no-fund'
```

En `packages/hefesto-mobile-ui/tests/outbox-engine.test.ts`, cambiar las dos líneas de importación:

```ts
import { describe, it, expect, vi, afterEach } from 'vitest';
```

```ts
  OfflineDisabledError, OfflineOutboxEngine, RecordNotFoundError, UnknownEntityError, xsrfToken,
```

y agregar al **final** del archivo:

```ts
describe('CSRF y tamaño de lote (auditoría md-sync-fix)', () => {
  afterEach(() => {
    vi.unstubAllGlobals();
  });

  it('envía X-XSRF-TOKEN con el valor decodificado de la cookie XSRF-TOKEN, junto al Content-Type JSON', async () => {
    const { engine, server } = await setup({ options: { readCookies: () => 'laravel_session=abc; XSRF-TOKEN=eyJpdiI6IkFCQyJ9%3D%3D; otra=1' } });
    await created(engine);
    await engine.flush();
    const headers = new Headers(server.requests[0]!.init.headers);
    expect(headers.get('x-xsrf-token')).toBe('eyJpdiI6IkFCQyJ9==');
    expect(headers.get('content-type')).toBe('application/json');
    expect(server.requests[0]!.init.credentials).toBe('same-origin');
  });

  it.each([
    ['sin cookies', ''],
    ['solo otras cookies', 'laravel_session=abc; tema=oscuro'],
    ['nombre parecido', 'XXSRF-TOKEN=1; XSRF-TOKEN2=2; xsrf-token=3'],
    ['valor vacío', 'XSRF-TOKEN='],
    ['porcentaje mal formado', 'XSRF-TOKEN=%E0%A4%A'],
    ['salto de línea codificado', 'XSRF-TOKEN=a%0D%0Ab'],
  ])('no envía X-XSRF-TOKEN: %s', async (_caso, cookies) => {
    const { engine, server } = await setup({ options: { readCookies: () => cookies } });
    await created(engine);
    expect(await engine.flush()).toMatchObject({ sent: 1, applied: 1, failed: false });
    const headers = new Headers(server.requests[0]!.init.headers);
    expect(headers.has('x-xsrf-token')).toBe(false);
    expect(headers.get('content-type')).toBe('application/json');
  });

  it('por defecto lee document.cookie, y sin documento no envía la cabecera', async () => {
    const sinDocumento = await setup();
    await created(sinDocumento.engine);
    await sinDocumento.engine.flush();
    expect(new Headers(sinDocumento.server.requests[0]!.init.headers).has('x-xsrf-token')).toBe(false);

    vi.stubGlobal('document', { cookie: 'XSRF-TOKEN=token-del-documento' });
    const conDocumento = await setup();
    await created(conDocumento.engine);
    await conDocumento.engine.flush();
    expect(new Headers(conDocumento.server.requests[0]!.init.headers).get('x-xsrf-token')).toBe('token-del-documento');
  });

  it('xsrfToken toma la cookie exacta y devuelve null si no sirve como cabecera', () => {
    expect(xsrfToken('a=1; XSRF-TOKEN=abc%2Fdef; b=2')).toBe('abc/def');
    expect(xsrfToken('XSRF-TOKEN=abc=def')).toBe('abc=def');
    expect(xsrfToken('a=1')).toBeNull();
    expect(xsrfToken('XSRF-TOKEN=con%20espacio')).toBeNull();
  });

  it('el lote por defecto es de 20 mutaciones: el tope del servidor para un cliente sin usuario', async () => {
    const { engine, server } = await setup();
    for (let i = 0; i < 21; i++) await created(engine, 'FichaComercio', FICHA);
    expect(await engine.flush()).toMatchObject({ sent: 21, applied: 21 });
    expect(server.requests.map((r) => r.body.mutations.length)).toEqual([20, 1]);
  });
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync-fix 5 --rojo 'cd packages/hefesto-mobile-ui && npm test'
```

Salida esperada: fallan los tests del bloque nuevo (`xsrfToken is not a function`, falta la cabecera, lotes `[21]` en
vez de `[20, 1]`). `--rojo` devuelve 0.

**Paso 3 — implementación.**

```diff
--- a/packages/hefesto-mobile-ui/src/outbox/engine.ts
+++ b/packages/hefesto-mobile-ui/src/outbox/engine.ts
@@ -37,8 +37,13 @@
   now?: () => number;
   /** Por defecto `uuidv7`. */
   uuid?: () => string;
-  /** Por defecto 50. */
+  /** Por defecto 20: el tope del servidor para un lote sin usuario (`hefesto-sync.max_mutations_anonymous`). */
   batchSize?: number;
+  /**
+   * Cadena de cookies de donde sale el token CSRF; por defecto `document.cookie` si hay documento. Si trae la cookie
+   * `XSRF-TOKEN` (la que emite Laravel con sesión o Sanctum stateful), su valor viaja en la cabecera `X-XSRF-TOKEN`.
+   */
+  readCookies?: () => string;
   /**
    * Step-up (p. ej. biometría) para entidades con `security.stepUpMfa`. Ausente, si devuelve algo distinto de `true`
    * o si lanza, la escritura se rechaza con `step_up_required` sin tocar el almacenamiento. Es UX: el control real
@@ -50,6 +55,36 @@
 const STEP_UP_REQUIRED: SaveResult = { ok: false, errors: [{ field: '', rule: 'step_up_required' }] };
 
 export const SYNC_PATH = '/api/v1/sync/batch';
+
+const DEFAULT_BATCH_SIZE = 20;
+const XSRF_COOKIE = 'XSRF-TOKEN';
+// Caracteres visibles de ASCII: un valor con saltos de línea no es un token y haría fallar `fetch` al armar la cabecera.
+const HEADER_SAFE = /^[\x21-\x7e]+$/;
+
+/** Valor decodificado de la cookie `XSRF-TOKEN`, o `null` si no viene, viene vacía o no es un valor de cabecera válido. */
+export function xsrfToken(cookies: string): string | null {
+  for (const part of cookies.split(';')) {
+    const eq = part.indexOf('=');
+    if (eq === -1 || part.slice(0, eq).trim() !== XSRF_COOKIE) {
+      continue;
+    }
+    try {
+      const value = decodeURIComponent(part.slice(eq + 1).trim());
+      return HEADER_SAFE.test(value) ? value : null;
+    } catch {
+      return null;
+    }
+  }
+  return null;
+}
+
+function documentCookies(): string {
+  try {
+    return typeof document === 'undefined' ? '' : document.cookie;
+  } catch {
+    return '';
+  }
+}
 
 const MAX_BATCHES = 20;
 const BACKOFF_BASE_MS = 1000;
@@ -95,6 +130,7 @@
   private readonly uuid: () => string;
   private readonly batchSize: number;
   private readonly stepUp: OutboxEngineOptions['stepUp'];
+  private readonly readCookies: () => string;
   private flushing: Promise<FlushReport> | null = null;
 
   constructor(opts: OutboxEngineOptions) {
@@ -105,7 +141,8 @@
     this.origin = opts.origin;
     this.now = opts.now ?? (() => Date.now());
     this.uuid = opts.uuid ?? uuidv7;
-    this.batchSize = opts.batchSize ?? 50;
+    this.batchSize = opts.batchSize ?? DEFAULT_BATCH_SIZE;
+    this.readCookies = opts.readCookies ?? documentCookies;
     this.stepUp = opts.stepUp;
   }
 
@@ -277,11 +314,17 @@
     // El host nunca lo decide el llamador: ruta fija resuelta contra el origen propio.
     const url = resolveSameOrigin(SYNC_PATH, this.origin);
     const doFetch = this.fetchFn;
+    // El servidor responde 415 a todo lo que no declare JSON; con sesión, además exige el token CSRF.
+    const headers: Record<string, string> = { 'content-type': 'application/json' };
+    const token = xsrfToken(this.readCookies());
+    if (token !== null) {
+      headers['x-xsrf-token'] = token;
+    }
     try {
       const response = await doFetch(url, {
         method: 'POST',
         credentials: 'same-origin',
-        headers: { 'content-type': 'application/json' },
+        headers,
         body: JSON.stringify(body),
       });
       if (!response.ok) {
```

En `packages/hefesto-mobile-ui/README.md`, sección «Contrato de sincronización», agregar este párrafo justo después
del primero (el que termina en «el llamador solo entrega su `origin`, nunca una URL.»):

```markdown
El envío declara `Content-Type: application/json` (el servidor responde 415 a cualquier otro tipo) y, si existe la
cookie `XSRF-TOKEN` —la que emite Laravel con sesión o con Sanctum stateful—, agrega la cabecera `X-XSRF-TOKEN` con su
valor decodificado; `readCookies` permite inyectar de dónde se leen las cookies (por defecto `document.cookie`). Los
lotes son de 20 mutaciones por omisión (`batchSize`): es el tope del servidor para una petición sin usuario
(`hefesto-sync.max_mutations_anonymous`), así que no conviene subirlo si la app sincroniza entidades `publicWritable`
sin sesión.
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync-fix 5 'cd packages/hefesto-mobile-ui && npm test'
bash $S/verificar.sh md-sync-fix 5 'cd packages/hefesto-mobile-ui && npx tsc --noEmit'
```

Salida esperada: `Test Files 11 passed (11)`, `Tests 123 passed (123)`; `tsc` sin salida. Ambos `exit=0`.

**Criterios de aceptación**

- Con la cookie `XSRF-TOKEN`, la petición lleva `x-xsrf-token` con el valor decodificado (`%3D%3D` → `==`) además de
  `content-type: application/json` y `credentials: 'same-origin'`.
- Sin cookie, con valor vacío, con `%` mal formado o con un salto de línea codificado, **no** se envía la cabecera y
  el `flush` igual se completa (no queda trabado).
- Sin `document` (Node, Tauri sin DOM) no se lee nada y no falla.
- 21 mutaciones pendientes salen en lotes `[20, 1]`.
- No se agregan dependencias: `package.json` y `package-lock.json` no cambian.

**Commit:** `git commit --only -- packages/hefesto-mobile-ui/src/outbox/engine.ts packages/hefesto-mobile-ui/tests/outbox-engine.test.ts packages/hefesto-mobile-ui/README.md`

## Tarea 6: Verificación final

Sin cambios de código. Correr, en este orden, desde la raíz del worktree:

```bash
bash $S/verificar.sh md-sync-fix final 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'
bash $S/verificar.sh md-sync-fix final 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh md-sync-fix final 'cd packages/hefesto-php && vendor/bin/pint --test'
bash $S/verificar.sh md-sync-fix final 'cd packages/hefesto-mobile-ui && npm test'
bash $S/verificar.sh md-sync-fix final 'cd packages/hefesto-mobile-ui && npx tsc --noEmit'
bash $S/verificar.sh md-sync-fix final 'php vendor/bin/pest tests/Generador/CiDelNucleoTest.php'
bash $S/verificar.sh md-sync-fix final 'php vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php'
bash $S/verificar.sh md-sync-fix final 'red-team-fuzzer .'
bash $S/verificar.sh md-sync-fix final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `Tests: 1175 passed` (1110 de la base, menos el test de `register()` que se mudó, más 66 nuevos; lo
que importa es **cero** `failed`); `[OK] No errors`; `{"tool":"pint","result":"passed"}`; `Tests 123 passed (123)`;
`tsc` sin salida; `CiDelNucleoTest` sin `failed` y con Pint `passed`; los dos escáneres con salida 0 (salida 1 = hallazgo alto: se
corrige el código, no se silencia el escáner). Todas las entradas con `exit=0`.

Además, comprobar a mano y dejar en el reporte:

- `git status --short` no muestra archivos de `.superpowers/minimax/md-sync-fix/reproductores/` ni `vendor/` ni
  `node_modules/` para commitear, y `git diff 6cc7f26 --stat` solo lista archivos nombrados en las tareas 1 a 5.
- La skill (`~/.claude/skills/**`) y `.superpowers/**` no se editaron a mano.
- `grep -rn "proc_open(\|shell_exec(\|passthru(\| exec(" packages/hefesto-php/src` no devuelve nada.

**Criterios de aceptación:** las nueve verificaciones `final` con `exit=0` en `verificacion.txt`; cinco commits
locales (uno por tarea 1 a 5), sin push.

## Fuera de alcance

- Concurrencia real en MariaDB (dos conexiones, `lockForUpdate` con candados de hueco, aislamiento): los tests usan
  SQLite en memoria y simulan la carrera con `beforeExecuting`. El índice único de `mutation_id` sigue siendo la
  última barrera y no se toca.
- Integración con una aplicación real (registrar la ruta en un proyecto generado, Sanctum, sesión, `TrustProxies`,
  agendar la poda).
- Push, PR y CI remoto: el job nuevo se valida solo con el candado `CiDelNucleoTest`; nadie lo corre en GitHub ni en
  el Xeon en este carril.
- La spec `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md` (§5 no cambia: mismos estados y forma).
- `Hefesto\Declarativo\Validator`, los manifiestos de `schemas/`, los vectores de `core-rs/` y los demás paquetes.
- La migración `hefesto_sync_mutations` (no se agrega índice por `updated_at`; la poda es un barrido diario).
- Cerrar el residuo de B-1 (policy que permite sobre la instancia vacía y niega un registro concreto; `record_exists`
  en un `create` permitido): queda documentado en el README.
- La descarga de cambios servidor → cliente (pull), que sigue sin implementarse.

PLAN_LISTO
