# Plan md-sync — servidor de sincronización por lotes en `hefesto/php`

Carril **md-sync** de `hefesto-scaffold` (entidad Hefesto). Worktree: `/home/cesar/ai-worktrees/hefesto-md-sync`, rama
`feature/md-sync`, base `08c48fe`. Todo el trabajo ocurre dentro de `packages/hefesto-php/`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

**Este plan trae el código y los tests ya escritos y ejecutados.** El arquitecto los corrió en una copia desechable del
paquete (mismo `vendor` que el carril `md-seguridad`: Laravel 13.44.1, testbench 11.3.0 / testbench-core 11.6.1, Pest
4.7.8, PHPStan 2.3.7, Pint 1.32.3, PHP 8.4.28): suite completa **1110 passed** (938 que ya existían + 172 nuevos),
PHPStan nivel 8 `[OK] No errors`, Pint `passed`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` con
salida 0, y 24 mutantes del código de referencia muertos por los tests (0 vivos). El constructor **transcribe**: los
tests se copian tal cual y no se editan para hacerlos pasar; si un test falla, lo que está mal es la implementación o
el entorno, y si de verdad el test es incorrecto se escribe `bloqueo.md` en vez de tocarlo.

## Diagnóstico

- **El contrato existe, el servidor no.** La spec fija el contrato en
  `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md:146-147` y declara en la línea `148` que «el servidor
  de sync queda fuera de este trabajo». No hay ninguna clase, ruta, config ni migración de sync en
  `packages/hefesto-php/` (no existen `src/Declarativo/Sync/`, `config/hefesto-sync.php` ni `database/`).
- **El cliente ya envía a una ruta fija.** `packages/hefesto-mobile-ui/src/outbox/engine.ts:52`
  (`SYNC_PATH = '/api/v1/sync/batch'`), con `credentials: 'same-origin'` (`engine.ts:283`) y lotes de 50 por omisión
  (`engine.ts:108`). La entidad que envía es el `entity` del manifiesto (`engine.ts:209-217`), p. ej. `RemateCierre`,
  no la tabla ni la clase.
- **Cómo trata el cliente cada estado (condiciona el diseño):**
  - HTTP no 2xx → fallo transitorio, backoff y reintento (`engine.ts:287-289`). Por eso «sin usuario» es **401 del
    lote entero**: un `rejected` por mutación dejaría la escritura marcada como rechazada cuando solo expiró la sesión.
  - `duplicate` → la mutación se **retira del outbox como si se hubiera aplicado** (`engine.ts:310-311`). Por eso el
    servidor solo puede responder `duplicate` para una mutación que de verdad se aplicó: devolver `duplicate` sobre un
    rechazo guardado haría que el cliente descarte en silencio una escritura que nunca entró.
  - `rejected` → queda en el outbox con sus errores (`engine.ts:312-314`); `conflict` con `server_wins` → se descarta
    (`engine.ts:317-319`).
  - Los errores son pares `{field, rule}`; los que no son de un campo usan `field: ''`
    (`engine.ts:50`, `step_up_required`).
- **Dónde va el servidor.** En `packages/hefesto-php`, porque la app raíz no puede depender de `hefesto/php`
  (`tests/Generador/PaqueteDelNucleoNoViajaTest.php:24-28`). El provider es
  `packages/hefesto-php/src/Core/NucleoServiceProvider.php:16-34` (hoy: config `nucleo`, `KeyRing`, `BlindIndex` y
  `singletonIf(StepUpMfaGate, DenyAllStepUpMfaGate)` en la línea `24`).
- **Piezas que se reutilizan sin tocar:**
  - `Manifest::fromFile` (`src/Declarativo/Manifest.php:31`) verifica el candado; `Manifest::field` (`:116`).
  - `Validator::validate(Manifest, mixed, string $now, bool $partial)` (`src/Declarativo/Validator.php:43`); ya emite
    `unknown_field` para claves fuera del manifiesto (`Validator.php:111`), que es la defensa de asignación masiva.
  - `Contracts\StepUpMfaGate::passes(?Authenticatable, string $ability, Manifest)`
    (`src/Declarativo/Contracts/StepUpMfaGate.php:14`) y `DenyAllStepUpMfaGate` (`src/Declarativo/DenyAllStepUpMfaGate.php:13`).
  - En tests: `Sello::ruta()` y `Sello::resellar()` (`tests/Declarativo/Sello.php:9` y `:20`) y el autoload PSR-4 de
    `tests/Pest.php:10-30`, que ya cubre `Hefesto\Declarativo\Sync\` (cae bajo `src/Declarativo`) y
    `Hefesto\Php\Tests\`.
- **Manifiestos reales disponibles** (`schemas/modulos/*.ui.schema.json`, líneas 7-19 de cada uno):
  - `RemateCierre`: `stepUpMfa: true`, `publicWritable: false`, `sync: bidirectional`, `conflictStrategy: server_wins`.
  - `FichaComercio`: `stepUpMfa: false`, `publicWritable: true`, `sync: push_only`, `conflictStrategy: append_only`;
    su campo `contacto_nombre` es `encrypt: true` (línea 247).
  - `OnboardingHogar`: `offline.enabled: false` (sirve para probar `unknown_entity`).
  - Ningún manifiesto real declara `last_write_wins`, `pull_only` ni «`server_wins` sin step-up»: los tests arman
    variantes **re-selladas** de los reales con `Sello::resellar()` (nunca manifiestos inventados).
- **Dependencias.** `packages/hefesto-php/composer.json:12-17` solo requiere `illuminate/contracts` e
  `illuminate/support`; `laravel/framework ^13.0` y `orchestra/testbench ^11.3` están en `require-dev` (`:19-24`).
  Sync usa rutas, Eloquent y Gate: `laravel/framework` se agrega a `suggest` (`:27-30`), igual que se hizo con Filament.
  El paquete **no** tiene Larastan: PHPStan nivel 8 (`phpstan.neon:1-7`) analiza `src` y `config` sin conocer la magia
  de Eloquent, y el código de referencia ya pasa así (por eso `lockForUpdate()` va en una sentencia aparte y la versión
  se lee con `getAttribute`).
- **El worktree no tiene `vendor/`** y `composer.lock` está ignorado (`packages/hefesto-php/.gitignore:1-2`).

### Decisiones de diseño (cerradas; el constructor no las reabre)

1. **Opt-in con `SyncRoutes::register()`, no con un macro `Route::hefestoSync()`.** Un macro habría que registrarlo en
   el provider para todas las aplicaciones (también las que no usan sync), PHPStan nivel 8 sin Larastan no lo ve, y un
   método estático es explícito y se encuentra con `grep`. El provider solo deja enlaces perezosos.
2. **URI fija `api/v1/sync/batch`**: es la que el cliente tiene cableada; no es configurable.
3. **Sin usuario → 401 del lote** si alguna mutación no es un `create` sobre una entidad registrada y `publicWritable`
   (incluye entidades desconocidas: un anónimo no descubre qué entidades existen). Un lote anónimo hecho solo de
   `create` públicos se procesa. El procesador repite la regla por mutación (`unauthenticated`) como defensa en
   profundidad.
4. **Solo `applied` es terminal en el libro.** Reintento de una aplicada → `duplicate` con la versión guardada.
   Rechazos y conflictos se guardan (trazabilidad) pero se reevalúan al reintentar. El mismo `mutation_id` aplicado y
   reenviado por otro usuario, o para otro registro u operación → `rejected` `mutation_id_reused` (no revela la versión).
5. **`require_policy: true` por omisión (falla cerrado contra IDOR).** Si el modelo tiene policy, decide la policy
   (`create`/`update`/`delete`). Si no la tiene, solo pasa el `create` de una entidad `publicWritable`; lo demás es
   `forbidden` salvo que la aplicación ponga `require_policy => false`.
6. **Conflictos.** `server_wins`: `base_version !== versión actual` (también `null`) → `conflict` con la versión actual,
   sin aplicar. `last_write_wins`: aplica siempre. `append_only`: solo `create`. Versión: `create` → 1, `update` →
   actual + 1, `delete` → `server_version: null`.
7. **`create` sobre un id existente → `rejected` `record_exists`** (no `conflict`: con `last_write_wins` el cliente
   reintentaría para siempre). `update`/`delete` de un id inexistente → `record_not_found`.
8. **El libro vive en la conexión del modelo** y se escribe dentro de la misma transacción que el registro: aplicado y
   anotado son atómicos. La carrera de dos peticiones con el mismo `mutation_id` la corta el índice único.
9. **Logs:** de una excepción se registra solo la clase. El mensaje de una `QueryException` incluye los valores
   enlazados (PII y campos `encrypt`).
10. **Errores de sobre y de política con `field: ''`** y estas reglas: `invalid_mutation_id`, `unknown_entity`,
    `invalid_op`, `invalid_record_id`, `invalid_base_version`, `mutation_id_reused`, `unauthenticated`, `sync_disabled`,
    `append_only`, `step_up_required`, `record_exists`, `record_not_found`, `forbidden`, `internal_error`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No**: la única variación con tres casos es `conflictStrategy`
(`server_wins` / `last_write_wins` / `append_only`), y cada caso es un predicado de una línea sobre datos que ya están
en la mano, dentro de un conjunto cerrado que fija el compilador de manifiestos; extraer tres clases Strategy para tres
comparaciones agrega indirección sin quitar ninguna rama.

Razón: se consultó `claude-arquitecto.sh patron strategy` (umbral «3 o más ramas», https://refactoring.guru/es/design-patterns/strategy):
el umbral se alcanza en número de ramas pero no en contenido (no hay algoritmos intercambiables, hay tres condiciones).
También `chain-of-responsibility` (más de 10 ramas de complejidad ciclomática) y `command` (métodos de más de 50
líneas): el código de referencia no los alcanza porque el procesador ya está partido en métodos privados cortos
(`policyRejection`, `applyGuarded`, `apply`, `write`, `authorized`). `universal-pattern-detector` marca dos hallazgos
**BAJO** que se aceptan a propósito y no cambian su código de salida: el `match` de `policyRejection` (5 ramas, cada
una una regla de rechazo de una línea) y el constructor de 6 parámetros de `Mutation`, que **es** el objeto de
parámetros del sobre. Quien construye el plan no debe «arreglarlos» introduciendo clases nuevas.

## Tarea 1: sobre, resultado, migración y libro de idempotencia

**Preparación del entorno (una vez, antes del rojo).** El worktree no tiene `vendor/`. Para instalar exactamente las
versiones con las que se validó el plan, copiar el `composer.lock` del carril vecino (archivo ignorado por git, no
entra en ningún commit) e instalar:

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync/packages/hefesto-php
cp /home/cesar/ai-worktrees/hefesto-md-seguridad/packages/hefesto-php/composer.lock composer.lock
composer install --no-interaction --no-progress
php -d zend.assertions=1 vendor/bin/pest 2>&1 | tail -3     # línea base: «Tests: 938 passed»
```

Si ese `composer.lock` ya no existe, `composer install --no-interaction --no-progress` a secas. No copiar `vendor/` de
otro worktree. Si la línea base no da 938 en verde, parar y escribir `bloqueo.md` (no es un problema de este plan).

**Archivos nuevos** (ninguno existente se modifica en esta tarea):

- `packages/hefesto-php/src/Declarativo/Sync/Mutation.php`
- `packages/hefesto-php/src/Declarativo/Sync/MutationResult.php`
- `packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php`
- `packages/hefesto-php/database/migrations/2026_11_27_000000_create_hefesto_sync_mutations_table.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncTestCase.php`
- `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RemateCierre.php`, `FichaComercio.php`, `RematePolicy.php`, `GateFalso.php`
- `packages/hefesto-php/tests/Declarativo/Sync/MutationTest.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncLedgerTest.php`

**Firmas exactas:**

```php
namespace Hefesto\Declarativo\Sync;

final readonly class Mutation {
    public const string UUID_V7 = '/\A[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}\z/D';
    public const array OPS = ['create', 'update', 'delete'];
    public function __construct(public string $mutationId, public string $entity, public string $op,
        public string $recordId, public mixed $payload, public ?int $baseVersion);
    public static function isUuidV7(mixed $value): bool;
    /** @param array<array-key, mixed> $raw  @return self|string la mutación, o la regla del sobre que falló */
    public static function fromArray(string $mutationId, string $entity, array $raw): self|string;
}

final readonly class MutationResult {
    public const string APPLIED = 'applied'; DUPLICATE = 'duplicate'; CONFLICT = 'conflict'; REJECTED = 'rejected';
    /** @param list<array{field: string, rule: string}> $errors */
    public function __construct(public string $mutationId, public string $status, public ?int $serverVersion, public array $errors);
    public static function applied(string $mutationId, ?int $serverVersion): self;
    public static function duplicate(string $mutationId, ?int $serverVersion): self;
    public static function conflict(string $mutationId, int $serverVersion): self;
    public static function rejected(string $mutationId, string $rule): self;      // errors = [['field' => '', 'rule' => $rule]]
    public static function invalid(string $mutationId, array $errors): self;       // errores del Validator
    public function toArray(): array;   // claves en este orden: mutation_id, status, server_version, errors
}

final class SyncLedger {
    public const string TABLE = 'hefesto_sync_mutations';
    public function __construct(private readonly \Illuminate\Database\ConnectionInterface $connection);
    /** duplicate si ya se aplicó con el mismo sobre y usuario; false si se aplicó con otro; null si no hay aplicada. */
    public function applied(Mutation $mutation, ?\Illuminate\Contracts\Auth\Authenticatable $user): MutationResult|false|null;
    public function record(Mutation $mutation, MutationResult $result, ?\Illuminate\Contracts\Auth\Authenticatable $user): void;
}
```

**Paso 1 — tests primero (copiar tal cual).**

**`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RemateCierre.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Database\Eloquent\Model;

/** Modelo de prueba sobre `remate_cierre`. Sin `$fillable`: la sincronización no depende de la asignación masiva. */
final class RemateCierre extends Model
{
    public $incrementing = false;

    public $timestamps = false;

    protected $table = 'remate_cierre';

    protected $keyType = 'string';

    protected $guarded = ['*'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['coordenadas' => 'array', 'version' => 'integer', 'descuento_pct' => 'integer', 'es_admin' => 'boolean'];
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/FichaComercio.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Database\Eloquent\Model;
use RuntimeException;

/** Modelo de prueba sobre `ficha_comercio`. Un SKU centinela hace fallar el guardado DESPUÉS de escribir la fila. */
final class FichaComercio extends Model
{
    public const string SKU_QUE_FALLA = 'ZZZ-0000';

    public $incrementing = false;

    public $timestamps = false;

    protected $table = 'ficha_comercio';

    protected $keyType = 'string';

    protected $guarded = ['*'];

    protected static function booted(): void
    {
        self::saved(static function (self $ficha): void {
            if ($ficha->getAttribute('sku') === self::SKU_QUE_FALLA) {
                throw new RuntimeException('falló al guardar a '.$ficha->getAttribute('contacto_nombre'));
            }
        });
    }

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['despacho' => 'boolean', 'version' => 'integer'];
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RematePolicy.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Contracts\Auth\Authenticatable;

/** Policy de prueba: el usuario 7 puede todo; cualquier otro, nada. Los títulos «Ajeno…» no se tocan. */
final class RematePolicy
{
    public const int PERMITIDO = 7;

    public function create(Authenticatable $user): bool
    {
        return $user->getAuthIdentifier() === self::PERMITIDO;
    }

    public function update(Authenticatable $user, RemateCierre $remate): bool
    {
        return $user->getAuthIdentifier() === self::PERMITIDO && ! str_starts_with((string) $remate->getAttribute('titulo'), 'Ajeno');
    }

    public function delete(Authenticatable $user, RemateCierre $remate): bool
    {
        return $this->update($user, $remate);
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/Fixtures/GateFalso.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Hefesto\Declarativo\Contracts\StepUpMfaGate;
use Hefesto\Declarativo\Manifest;
use Illuminate\Contracts\Auth\Authenticatable;

/** Gate de step-up de prueba: responde lo que se le configure y anota cada consulta. */
final class GateFalso implements StepUpMfaGate
{
    /** @var list<array{user: mixed, ability: string, entity: string}> */
    public array $consultas = [];

    public function __construct(private readonly bool $respuesta) {}

    public function passes(?Authenticatable $user, string $ability, Manifest $manifest): bool
    {
        $this->consultas[] = ['user' => $user?->getAuthIdentifier(), 'ability' => $ability, 'entity' => $manifest->entity];

        return $this->respuesta;
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/SyncTestCase.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync;

use Hefesto\Core\NucleoServiceProvider;
use Hefesto\Php\Tests\Declarativo\Sello;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\FichaComercio;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePolicy;
use Illuminate\Auth\GenericUser;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Schema;
use Orchestra\Testbench\TestCase;
use RuntimeException;

/**
 * Aplicación de prueba del servidor de sync: SQLite en memoria, los manifiestos REALES de
 * `schemas/modulos/` y variantes re-selladas de `remate_cierre` para las políticas que ningún
 * manifiesto real declara todavía (last_write_wins, pull_only, sin step-up).
 */
abstract class SyncTestCase extends TestCase
{
    /** @return list<class-string> */
    protected function getPackageProviders($app): array
    {
        return [NucleoServiceProvider::class];
    }

    protected function defineEnvironment($app): void
    {
        $app['config']->set('database.default', 'testing');
        $app['config']->set('database.connections.testing', ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true]);
        $app['config']->set('hefesto-sync.entities', [
            ['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class, 'version_column' => 'version'],
            ['manifest' => Sello::ruta('ficha_comercio'), 'model' => FichaComercio::class],
            ['manifest' => Sello::ruta('onboarding_hogar'), 'model' => RemateCierre::class],
            ['manifest' => self::variante('remate_cierre', 'RemateAbierto', ['"stepUpMfa": true' => '"stepUpMfa": false']),
                'model' => RemateCierre::class],
            ['manifest' => self::variante('remate_cierre', 'RemateLww', ['"stepUpMfa": true' => '"stepUpMfa": false',
                '"conflictStrategy": "server_wins"' => '"conflictStrategy": "last_write_wins"']), 'model' => RemateCierre::class],
            ['manifest' => self::variante('remate_cierre', 'RemateLectura', ['"stepUpMfa": true' => '"stepUpMfa": false',
                '"sync": "bidirectional"' => '"sync": "pull_only"']), 'model' => RemateCierre::class],
            // Privada y sobre un modelo SIN policy: prueba `require_policy`.
            ['manifest' => self::variante('ficha_comercio', 'FichaPrivada', ['"publicWritable": true' => '"publicWritable": false']),
                'model' => FichaComercio::class],
        ]);
    }

    protected function setUp(): void
    {
        parent::setUp();

        $migracion = require dirname(__DIR__, 3).'/database/migrations/2026_11_27_000000_create_hefesto_sync_mutations_table.php';
        $migracion->up();

        Schema::create('remate_cierre', static function (Blueprint $t): void {
            $t->uuid('id')->primary();
            $t->string('titulo');
            $t->integer('descuento_pct');
            $t->integer('ticket_estimado_clp');
            $t->json('coordenadas');
            $t->string('expira_en');
            $t->boolean('es_admin')->default(false);
            $t->unsignedInteger('version')->default(0);
        });
        Schema::create('ficha_comercio', static function (Blueprint $t): void {
            $t->uuid('id')->primary();
            $t->string('rut');
            $t->string('codigo_barras')->nullable();
            $t->string('sku');
            $t->string('categoria');
            $t->string('abre_en');
            $t->string('cierra_en');
            $t->boolean('despacho');
            $t->float('radio_km')->nullable();
            $t->string('contacto_nombre')->nullable();
            $t->text('foto_boleta')->nullable();
            $t->unsignedInteger('version')->default(0);
        });

        Gate::policy(RemateCierre::class, RematePolicy::class);
    }

    /**
     * Copia re-sellada de un manifiesto real, con otro nombre de entidad y los reemplazos pedidos.
     *
     * @param  array<string, string>  $reemplazos
     */
    protected static function variante(string $slug, string $entidad, array $reemplazos): string
    {
        $texto = (string) preg_replace('/"entity": "[A-Za-z]+"/', '"entity": "'.$entidad.'"', Sello::texto($slug), 1);
        foreach ($reemplazos as $de => $a) {
            if (! str_contains($texto, $de)) {
                throw new RuntimeException("El manifiesto {$slug} ya no contiene {$de}");
            }
            $texto = str_replace($de, $a, $texto);
        }

        $ruta = sys_get_temp_dir().'/hefesto-sync-'.getmypid().'-'.$entidad.'.ui.schema.json';
        file_put_contents($ruta, Sello::resellar($texto));

        return $ruta;
    }

    protected function usuario(int $id = RematePolicy::PERMITIDO): GenericUser
    {
        return new GenericUser(['id' => $id]);
    }

    /** UUIDv7 determinista: mismo `$n`, mismo id. */
    protected static function uuid(int $n): string
    {
        return sprintf('019ac1f0-0000-7000-8000-%012x', $n);
    }

    /**
     * @param  array<string, mixed>|null  $payload
     * @return array<string, mixed>
     */
    protected static function mutacion(int $n, string $entity, string $op, int $registro, ?array $payload = null, ?int $base = null): array
    {
        return ['mutation_id' => self::uuid($n), 'entity' => $entity, 'op' => $op, 'record_id' => self::uuid(1000 + $registro),
            'payload' => $payload ?? [], 'base_version' => $base];
    }

    /**
     * @param  array<string, mixed>  $cambios
     * @return array<string, mixed>
     */
    protected static function remate(array $cambios = []): array
    {
        return $cambios + ['titulo' => 'Panadería cierre 50% dcto', 'descuento_pct' => 50, 'ticket_estimado_clp' => 3500,
            'coordenadas' => ['lat' => -34.07, 'lng' => -70.73], 'expira_en' => '2099-01-01T00:00:00Z'];
    }

    /**
     * @param  array<string, mixed>  $cambios
     * @return array<string, mixed>
     */
    protected static function ficha(array $cambios = []): array
    {
        return $cambios + ['rut' => '12.345.678-5', 'sku' => 'ABC-1234', 'categoria' => 'almacen',
            'abre_en' => '2026-11-26T08:00:00-03:00', 'cierra_en' => '2026-11-26T20:00:00-03:00', 'despacho' => false];
    }

    /** Fila de `remate_cierre` insertada directo en la base (sin pasar por el endpoint). */
    protected function sembrarRemate(int $registro, int $version, string $titulo = 'Remate sembrado'): void
    {
        DB::table('remate_cierre')->insert(['id' => self::uuid(1000 + $registro), 'titulo' => $titulo, 'descuento_pct' => 20,
            'ticket_estimado_clp' => 1000, 'coordenadas' => '{"lat":-34.07,"lng":-70.73}', 'expira_en' => '2099-01-01T00:00:00Z',
            'version' => $version]);
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/MutationTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\Mutation;
use Hefesto\Declarativo\Sync\MutationResult;

const ID_MUTACION = '019ac1f0-0000-7000-8000-000000000001';
const ID_REGISTRO = '019ac1f0-0000-7000-8000-0000000003e9';

it('reconoce solo UUIDv7 en su forma canónica en minúsculas', function (mixed $valor, bool $esperado) {
    expect(Mutation::isUuidV7($valor))->toBe($esperado);
})->with([
    'v7 válido' => [ID_MUTACION, true],
    'v7 con variante b' => ['019ac1f0-0000-7abc-b000-000000000001', true],
    'v4' => ['3f2b8c1e-9d4a-4e6f-8a1b-2c3d4e5f6a7b', false],
    'v7 en mayúsculas' => ['019AC1F0-0000-7000-8000-000000000001', false],
    'variante inválida' => ['019ac1f0-0000-7000-c000-000000000001', false],
    'con salto de línea al final' => [ID_MUTACION."\n", false],
    'con espacios' => [' '.ID_MUTACION, false],
    'sin guiones' => ['019ac1f000007000800000000000001', false],
    'vacío' => ['', false],
    'null' => [null, false],
    'entero' => [7, false],
    'arreglo' => [[ID_MUTACION], false],
]);

it('arma la mutación desde un sobre válido', function () {
    $m = Mutation::fromArray(ID_MUTACION, 'RemateCierre', ['op' => 'update', 'record_id' => ID_REGISTRO,
        'payload' => ['titulo' => 'Nuevo título'], 'base_version' => 3, 'entity' => 'OtraCosa', 'extra' => 1]);

    expect($m)->toBeInstanceOf(Mutation::class)
        ->and($m->mutationId)->toBe(ID_MUTACION)
        ->and($m->entity)->toBe('RemateCierre')
        ->and($m->op)->toBe('update')
        ->and($m->recordId)->toBe(ID_REGISTRO)
        ->and($m->payload)->toBe(['titulo' => 'Nuevo título'])
        ->and($m->baseVersion)->toBe(3);
});

it('sin payload ni base_version quedan en null', function () {
    $m = Mutation::fromArray(ID_MUTACION, 'RemateCierre', ['op' => 'delete', 'record_id' => ID_REGISTRO]);

    expect($m)->toBeInstanceOf(Mutation::class)
        ->and($m->payload)->toBeNull()
        ->and($m->baseVersion)->toBeNull();
});

it('devuelve la regla del sobre que falla, en orden op → record_id → base_version', function (array $sobre, string $regla) {
    expect(Mutation::fromArray(ID_MUTACION, 'RemateCierre', $sobre))->toBe($regla);
})->with([
    'sin op' => [['record_id' => ID_REGISTRO], 'invalid_op'],
    'op desconocida' => [['op' => 'upsert', 'record_id' => ID_REGISTRO], 'invalid_op'],
    'op en mayúsculas' => [['op' => 'CREATE', 'record_id' => ID_REGISTRO], 'invalid_op'],
    'op no cadena' => [['op' => ['create'], 'record_id' => ID_REGISTRO], 'invalid_op'],
    'op y record_id malos: gana op' => [['op' => 'x', 'record_id' => 'x'], 'invalid_op'],
    'sin record_id' => [['op' => 'create'], 'invalid_record_id'],
    'record_id entero' => [['op' => 'create', 'record_id' => 15], 'invalid_record_id'],
    'record_id v4' => [['op' => 'create', 'record_id' => '3f2b8c1e-9d4a-4e6f-8a1b-2c3d4e5f6a7b'], 'invalid_record_id'],
    'record_id con inyección' => [['op' => 'create', 'record_id' => "1' OR '1'='1"], 'invalid_record_id'],
    'base_version negativa' => [['op' => 'update', 'record_id' => ID_REGISTRO, 'base_version' => -1], 'invalid_base_version'],
    'base_version cadena' => [['op' => 'update', 'record_id' => ID_REGISTRO, 'base_version' => '1'], 'invalid_base_version'],
    'base_version decimal' => [['op' => 'update', 'record_id' => ID_REGISTRO, 'base_version' => 1.5], 'invalid_base_version'],
    'base_version booleana' => [['op' => 'update', 'record_id' => ID_REGISTRO, 'base_version' => true], 'invalid_base_version'],
]);

it('los resultados salen con la forma exacta del contrato', function () {
    expect(MutationResult::applied(ID_MUTACION, 4)->toArray())
        ->toBe(['mutation_id' => ID_MUTACION, 'status' => 'applied', 'server_version' => 4, 'errors' => []])
        ->and(MutationResult::applied(ID_MUTACION, null)->toArray()['server_version'])->toBeNull()
        ->and(MutationResult::duplicate(ID_MUTACION, 4)->toArray())
        ->toBe(['mutation_id' => ID_MUTACION, 'status' => 'duplicate', 'server_version' => 4, 'errors' => []])
        ->and(MutationResult::conflict(ID_MUTACION, 9)->toArray())
        ->toBe(['mutation_id' => ID_MUTACION, 'status' => 'conflict', 'server_version' => 9, 'errors' => []])
        ->and(MutationResult::rejected(ID_MUTACION, 'unknown_entity')->toArray())
        ->toBe(['mutation_id' => ID_MUTACION, 'status' => 'rejected', 'server_version' => null,
            'errors' => [['field' => '', 'rule' => 'unknown_entity']]])
        ->and(MutationResult::invalid(ID_MUTACION, [['field' => 'titulo', 'rule' => 'min_length']])->toArray())
        ->toBe(['mutation_id' => ID_MUTACION, 'status' => 'rejected', 'server_version' => null,
            'errors' => [['field' => 'titulo', 'rule' => 'min_length']]]);
});
```

**`packages/hefesto-php/tests/Declarativo/Sync/SyncLedgerTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\Mutation;
use Hefesto\Declarativo\Sync\MutationResult;
use Hefesto\Declarativo\Sync\SyncLedger;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

uses(SyncTestCase::class);

function mutacionDeLibro(int $n = 1, string $op = 'update', int $registro = 1): Mutation
{
    $m = Mutation::fromArray(sprintf('019ac1f0-0000-7000-8000-%012x', $n), 'RemateCierre',
        ['op' => $op, 'record_id' => sprintf('019ac1f0-0000-7000-8000-%012x', 1000 + $registro), 'payload' => ['titulo' => 'Secreto del payload']]);
    assert($m instanceof Mutation);

    return $m;
}

it('la migración crea la tabla con las columnas del contrato y mutation_id único', function () {
    expect(Schema::getColumnListing('hefesto_sync_mutations'))->toBe(['id', 'mutation_id', 'entity', 'record_id', 'op',
        'status', 'server_version', 'errors', 'user_id', 'created_at', 'updated_at']);

    $fila = ['mutation_id' => '019ac1f0-0000-7000-8000-000000000001', 'entity' => 'X', 'record_id' => '019ac1f0-0000-7000-8000-0000000003e9',
        'op' => 'create', 'status' => 'applied', 'errors' => '[]'];
    DB::table('hefesto_sync_mutations')->insert($fila);

    expect(fn () => DB::table('hefesto_sync_mutations')->insert($fila))->toThrow(UniqueConstraintViolationException::class);
});

it('la migración se deshace', function () {
    $migracion = require dirname(__DIR__, 3).'/database/migrations/2026_11_27_000000_create_hefesto_sync_mutations_table.php';
    $migracion->down();

    expect(Schema::hasTable('hefesto_sync_mutations'))->toBeFalse();
});

it('sin registro previo no hay resultado aplicado', function () {
    expect((new SyncLedger(DB::connection()))->applied(mutacionDeLibro(), $this->usuario()))->toBeNull();
});

it('guarda el sobre y el resultado, nunca el payload', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), MutationResult::applied('019ac1f0-0000-7000-8000-000000000001', 5), $this->usuario());

    $filas = DB::table('hefesto_sync_mutations')->get();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]->mutation_id)->toBe('019ac1f0-0000-7000-8000-000000000001')
        ->and($filas[0]->entity)->toBe('RemateCierre')
        ->and($filas[0]->record_id)->toBe('019ac1f0-0000-7000-8000-0000000003e9')
        ->and($filas[0]->op)->toBe('update')
        ->and($filas[0]->status)->toBe('applied')
        ->and((int) $filas[0]->server_version)->toBe(5)
        ->and($filas[0]->errors)->toBe('[]')
        ->and($filas[0]->user_id)->toBe('7')
        ->and($filas[0]->created_at)->not->toBeNull()
        ->and(json_encode($filas))->not->toContain('Secreto del payload');
});

it('una mutación ya aplicada vuelve como duplicate con su versión guardada', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), MutationResult::applied('019ac1f0-0000-7000-8000-000000000001', 5), $this->usuario());

    $previo = $libro->applied(mutacionDeLibro(), $this->usuario());

    expect($previo)->toBeInstanceOf(MutationResult::class)
        ->and($previo->toArray())->toBe(['mutation_id' => '019ac1f0-0000-7000-8000-000000000001', 'status' => 'duplicate',
            'server_version' => 5, 'errors' => []]);
});

it('un borrado aplicado vuelve como duplicate con versión null', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(op: 'delete'), MutationResult::applied('019ac1f0-0000-7000-8000-000000000001', null), null);

    $previo = $libro->applied(mutacionDeLibro(op: 'delete'), null);

    expect($previo)->toBeInstanceOf(MutationResult::class)->and($previo->serverVersion)->toBeNull();
});

it('el mismo mutation_id con otro usuario, otro registro u otra operación no es un duplicado: devuelve false', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), MutationResult::applied('019ac1f0-0000-7000-8000-000000000001', 5), $this->usuario());

    expect($libro->applied(mutacionDeLibro(), $this->usuario(8)))->toBeFalse()
        ->and($libro->applied(mutacionDeLibro(), null))->toBeFalse()
        ->and($libro->applied(mutacionDeLibro(registro: 2), $this->usuario()))->toBeFalse()
        ->and($libro->applied(mutacionDeLibro(op: 'delete'), $this->usuario()))->toBeFalse();
});

it('un rechazo o un conflicto guardados no son terminales', function (MutationResult $guardado) {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), $guardado, $this->usuario());

    expect($libro->applied(mutacionDeLibro(), $this->usuario()))->toBeNull()
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe($guardado->status);
})->with([
    'rejected' => [fn () => MutationResult::rejected('019ac1f0-0000-7000-8000-000000000001', 'step_up_required')],
    'conflict' => [fn () => MutationResult::conflict('019ac1f0-0000-7000-8000-000000000001', 3)],
]);

it('volver a registrar el mismo mutation_id actualiza la fila en vez de duplicarla', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), MutationResult::rejected('019ac1f0-0000-7000-8000-000000000001', 'step_up_required'), $this->usuario());
    $libro->record(mutacionDeLibro(), MutationResult::applied('019ac1f0-0000-7000-8000-000000000001', 2), $this->usuario());

    $filas = DB::table('hefesto_sync_mutations')->get();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]->status)->toBe('applied')
        ->and((int) $filas[0]->server_version)->toBe(2)
        ->and($filas[0]->errors)->toBe('[]');
});

it('guarda los errores como pares field/rule', function () {
    $libro = new SyncLedger(DB::connection());
    $libro->record(mutacionDeLibro(), MutationResult::invalid('019ac1f0-0000-7000-8000-000000000001',
        [['field' => 'titulo', 'rule' => 'min_length'], ['field' => 'es_admin', 'rule' => 'unknown_field']]), null);

    $fila = DB::table('hefesto_sync_mutations')->first();
    expect(json_decode($fila->errors, true))->toBe([['field' => 'titulo', 'rule' => 'min_length'], ['field' => 'es_admin', 'rule' => 'unknown_field']])
        ->and($fila->user_id)->toBeNull()
        ->and($fila->server_version)->toBeNull();
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/MutationTest.php tests/Declarativo/Sync/SyncLedgerTest.php'
```

Salida esperada: Pest falla (clases `Hefesto\Declarativo\Sync\Mutation` / `SyncLedger` inexistentes y migración
ausente); `verificar.sh --rojo` devuelve 0.

**Paso 3 — implementación de referencia (validada; transcribir).**

**`packages/hefesto-php/src/Declarativo/Sync/Mutation.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

/** Sobre de una mutación ya validado (ids UUIDv7, op conocida, base_version entera o null). */
final readonly class Mutation
{
    public const string UUID_V7 = '/\A[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}\z/D';

    public const array OPS = ['create', 'update', 'delete'];

    public function __construct(
        public string $mutationId,
        public string $entity,
        public string $op,
        public string $recordId,
        public mixed $payload,
        public ?int $baseVersion,
    ) {}

    /** Solo la forma canónica en minúsculas: dos grafías del mismo UUID no pueden ser dos mutaciones. */
    public static function isUuidV7(mixed $value): bool
    {
        return is_string($value) && preg_match(self::UUID_V7, $value) === 1;
    }

    /**
     * @param  array<array-key, mixed>  $raw
     * @return self|string la mutación, o la regla del sobre que falló
     */
    public static function fromArray(string $mutationId, string $entity, array $raw): self|string
    {
        $op = $raw['op'] ?? null;
        if (! is_string($op) || ! in_array($op, self::OPS, true)) {
            return 'invalid_op';
        }

        $recordId = $raw['record_id'] ?? null;
        if (! is_string($recordId) || ! self::isUuidV7($recordId)) {
            return 'invalid_record_id';
        }

        $baseVersion = $raw['base_version'] ?? null;
        if ($baseVersion !== null && (! is_int($baseVersion) || $baseVersion < 0)) {
            return 'invalid_base_version';
        }

        return new self($mutationId, $entity, $op, $recordId, $raw['payload'] ?? null, $baseVersion);
    }
}
```

**`packages/hefesto-php/src/Declarativo/Sync/MutationResult.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

/** Resultado de una mutación (spec §5). Solo lleva pares `(field, rule)`: nunca valores del payload. */
final readonly class MutationResult
{
    public const string APPLIED = 'applied';

    public const string DUPLICATE = 'duplicate';

    public const string CONFLICT = 'conflict';

    public const string REJECTED = 'rejected';

    /** @param list<array{field: string, rule: string}> $errors */
    public function __construct(
        public string $mutationId,
        public string $status,
        public ?int $serverVersion,
        public array $errors,
    ) {}

    public static function applied(string $mutationId, ?int $serverVersion): self
    {
        return new self($mutationId, self::APPLIED, $serverVersion, []);
    }

    public static function duplicate(string $mutationId, ?int $serverVersion): self
    {
        return new self($mutationId, self::DUPLICATE, $serverVersion, []);
    }

    public static function conflict(string $mutationId, int $serverVersion): self
    {
        return new self($mutationId, self::CONFLICT, $serverVersion, []);
    }

    /** Rechazo por una regla del sobre o de política: `field` vacío, como `step_up_required` en el cliente. */
    public static function rejected(string $mutationId, string $rule): self
    {
        return new self($mutationId, self::REJECTED, null, [['field' => '', 'rule' => $rule]]);
    }

    /** @param list<array{field: string, rule: string}> $errors */
    public static function invalid(string $mutationId, array $errors): self
    {
        return new self($mutationId, self::REJECTED, null, $errors);
    }

    /** @return array{mutation_id: string, status: string, server_version: int|null, errors: list<array{field: string, rule: string}>} */
    public function toArray(): array
    {
        return [
            'mutation_id' => $this->mutationId,
            'status' => $this->status,
            'server_version' => $this->serverVersion,
            'errors' => $this->errors,
        ];
    }
}
```

**`packages/hefesto-php/src/Declarativo/Sync/SyncLedger.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\ConnectionInterface;

/**
 * Libro de idempotencia `hefesto_sync_mutations`. Guarda el sobre y el resultado; nunca el payload.
 * Solo `applied` es terminal: un rechazo o un conflicto se reevalúan si el cliente reintenta.
 */
final class SyncLedger
{
    public const string TABLE = 'hefesto_sync_mutations';

    public function __construct(private readonly ConnectionInterface $connection) {}

    /** El resultado ya aplicado de esa mutación, `false` si el id lo aplicó otro usuario u otro sobre, o null si no hay. */
    public function applied(Mutation $mutation, ?Authenticatable $user): MutationResult|false|null
    {
        $row = $this->connection->table(self::TABLE)->where('mutation_id', $mutation->mutationId)->first();
        if (! is_object($row) || ($row->status ?? null) !== MutationResult::APPLIED) {
            return null;
        }

        $same = ($row->entity ?? null) === $mutation->entity
            && ($row->record_id ?? null) === $mutation->recordId
            && ($row->op ?? null) === $mutation->op
            && ($row->user_id ?? null) === self::userId($user);
        if (! $same) {
            return false;
        }

        $version = $row->server_version ?? null;

        return MutationResult::duplicate($mutation->mutationId, is_numeric($version) ? (int) $version : null);
    }

    public function record(Mutation $mutation, MutationResult $result, ?Authenticatable $user): void
    {
        $now = date('Y-m-d H:i:s');
        $values = [
            'entity' => $mutation->entity,
            'record_id' => $mutation->recordId,
            'op' => $mutation->op,
            'status' => $result->status,
            'server_version' => $result->serverVersion,
            'errors' => json_encode($result->errors, JSON_THROW_ON_ERROR),
            'user_id' => self::userId($user),
            'updated_at' => $now,
        ];

        $table = $this->connection->table(self::TABLE);
        if ($table->where('mutation_id', $mutation->mutationId)->exists()) {
            $this->connection->table(self::TABLE)->where('mutation_id', $mutation->mutationId)->update($values);

            return;
        }

        $this->connection->table(self::TABLE)->insert($values + ['mutation_id' => $mutation->mutationId, 'created_at' => $now]);
    }

    private static function userId(?Authenticatable $user): ?string
    {
        $id = $user?->getAuthIdentifier();

        return is_scalar($id) ? (string) $id : null;
    }
}
```

**`packages/hefesto-php/database/migrations/2026_11_27_000000_create_hefesto_sync_mutations_table.php`**

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('hefesto_sync_mutations', function (Blueprint $table): void {
            $table->id();
            $table->uuid('mutation_id')->unique();
            $table->string('entity', 100);
            $table->uuid('record_id');
            $table->string('op', 10);
            $table->string('status', 10);
            $table->unsignedBigInteger('server_version')->nullable();
            $table->json('errors');
            $table->string('user_id', 64)->nullable();
            $table->timestamps();

            $table->index(['entity', 'record_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('hefesto_sync_mutations');
    }
};
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/MutationTest.php tests/Declarativo/Sync/SyncLedgerTest.php'
```

Salida esperada: `Tests:    39 passed` (28 de `MutationTest` + 11 de `SyncLedgerTest`), código 0.

**Criterios de aceptación:** los 39 tests en verde sin editar los tests; el libro nunca guarda el payload; UUIDv7 solo
en forma canónica en minúsculas; la migración crea exactamente las columnas `id, mutation_id, entity, record_id, op,
status, server_version, errors, user_id, created_at, updated_at` con `mutation_id` único.

**Commit** (mensaje en español, sin atribución a IA; los archivos nuevos necesitan `git add` antes de `--only`):

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync
git add -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/database packages/hefesto-php/tests/Declarativo/Sync
git commit --only -m "feat(sync): sobre de mutación, resultado y libro de idempotencia" -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/database packages/hefesto-php/tests/Declarativo/Sync
```

## Tarea 2: registro de entidades, configuración publicable y provider

**Archivos nuevos:**

- `packages/hefesto-php/src/Declarativo/Sync/SyncEntity.php`
- `packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php`
- `packages/hefesto-php/src/Declarativo/Sync/SyncMisconfigured.php`
- `packages/hefesto-php/config/hefesto-sync.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php`

**Archivos que se modifican:**

- `packages/hefesto-php/src/Core/NucleoServiceProvider.php` (config, registro y publicables)
- `packages/hefesto-php/composer.json` (solo la clave `suggest`)
- `packages/hefesto-php/phpstan.neon` (agregar `database` a `paths`)

**Firmas exactas:**

```php
namespace Hefesto\Declarativo\Sync;

final readonly class SyncEntity {
    /** @param class-string<\Illuminate\Database\Eloquent\Model> $model */
    public function __construct(public \Hefesto\Declarativo\Manifest $manifest, public string $model, public string $versionColumn);
    public function newModel(): \Illuminate\Database\Eloquent\Model;
}

final class SyncEntityRegistry {
    /** @param mixed $entries valor crudo de config('hefesto-sync.entities') */
    public static function fromConfig(mixed $entries): self;      // lanza SyncMisconfigured, ManifestTampered o ManifestInvalid
    public function find(string $entity): ?SyncEntity;            // null si no está registrada o offline.enabled es false
}

final class SyncMisconfigured extends \RuntimeException {}
```

**Paso 1 — test primero (copiar tal cual).**

**`packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Core\NucleoServiceProvider;
use Hefesto\Declarativo\ManifestInvalid;
use Hefesto\Declarativo\ManifestTampered;
use Hefesto\Declarativo\Sync\SyncEntity;
use Hefesto\Declarativo\Sync\SyncEntityRegistry;
use Hefesto\Declarativo\Sync\SyncMisconfigured;
use Hefesto\Php\Tests\Declarativo\Sello;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\FichaComercio;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;
use Illuminate\Support\ServiceProvider;

uses(SyncTestCase::class);

it('registra por el entity del manifiesto real, con su modelo y su columna de versión', function () {
    $registro = SyncEntityRegistry::fromConfig([
        ['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class, 'version_column' => 'lock_version'],
        ['manifest' => Sello::ruta('ficha_comercio'), 'model' => FichaComercio::class],
    ]);

    $remate = $registro->find('RemateCierre');
    $ficha = $registro->find('FichaComercio');

    expect($remate)->toBeInstanceOf(SyncEntity::class)
        ->and($remate->manifest->dbTable)->toBe('remate_cierre')
        ->and($remate->manifest->offline->conflictStrategy)->toBe('server_wins')
        ->and($remate->model)->toBe(RemateCierre::class)
        ->and($remate->versionColumn)->toBe('lock_version')
        ->and($remate->newModel())->toBeInstanceOf(RemateCierre::class)
        ->and($ficha->versionColumn)->toBe('version')
        ->and($ficha->manifest->security->publicWritable)->toBeTrue();
});

it('no resuelve por nombre de clase, de tabla ni con otra capitalización', function (string $nombre) {
    $registro = SyncEntityRegistry::fromConfig([['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class]]);

    expect($registro->find($nombre))->toBeNull();
})->with(['remate_cierre', 'rematecierre', RemateCierre::class, 'FichaComercio', '', '../RemateCierre']);

it('una entidad registrada sin offline.enabled no se resuelve', function () {
    $registro = SyncEntityRegistry::fromConfig([['manifest' => Sello::ruta('onboarding_hogar'), 'model' => RemateCierre::class]]);

    expect($registro->find('OnboardingHogar'))->toBeNull();
});

it('rechaza una configuración mal formada', function (mixed $config, string $mensaje) {
    expect(fn () => SyncEntityRegistry::fromConfig($config))->toThrow(SyncMisconfigured::class, $mensaje);
})->with([
    'no es lista' => ['RemateCierre', 'debe ser una lista'],
    'entrada no arreglo' => [['RemateCierre'], 'entities[0]'],
    'sin manifest' => [[['model' => RemateCierre::class]], 'entities[0]'],
    'sin model' => [[['manifest' => Sello::ruta('remate_cierre')]], 'entities[0]'],
    'model no es Eloquent' => [[['manifest' => Sello::ruta('remate_cierre'), 'model' => stdClass::class]], 'no es un modelo Eloquent'],
    'model inexistente' => [[['manifest' => Sello::ruta('remate_cierre'), 'model' => 'App\\NoExiste']], 'no es un modelo Eloquent'],
    'columna de versión con inyección' => [[['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class,
        'version_column' => 'version; DROP TABLE x']], 'entities[0]'],
    'columna de versión que es un campo del manifiesto' => [[['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class,
        'version_column' => 'descuento_pct']], 'choca con un campo'],
    'entidad repetida' => [[['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class],
        ['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class]], 'dos veces la entidad RemateCierre'],
]);

it('un manifiesto adulterado o ilegible no se registra', function () {
    $adulterado = sys_get_temp_dir().'/hefesto-sync-adulterado-'.getmypid().'.json';
    file_put_contents($adulterado, str_replace('"stepUpMfa": true', '"stepUpMfa": false', Sello::texto('remate_cierre')));

    expect(fn () => SyncEntityRegistry::fromConfig([['manifest' => $adulterado, 'model' => RemateCierre::class]]))
        ->toThrow(ManifestTampered::class)
        ->and(fn () => SyncEntityRegistry::fromConfig([['manifest' => '/no/existe.json', 'model' => RemateCierre::class]]))
        ->toThrow(ManifestInvalid::class);
});

it('el provider enlaza un único registro armado desde la configuración', function () {
    $registro = app(SyncEntityRegistry::class);

    expect($registro)->toBe(app(SyncEntityRegistry::class))
        ->and($registro->find('RemateCierre'))->toBeInstanceOf(SyncEntity::class)
        ->and($registro->find('RemateLww')?->manifest->offline->conflictStrategy)->toBe('last_write_wins')
        ->and($registro->find('RemateLectura')?->manifest->offline->sync)->toBe('pull_only')
        ->and($registro->find('RemateAbierto')?->manifest->security->stepUpMfa)->toBeFalse()
        ->and($registro->find('FichaPrivada')?->manifest->security->publicWritable)->toBeFalse()
        ->and($registro->find('FichaComercio')?->manifest->security->publicWritable)->toBeTrue()
        ->and($registro->find('OnboardingHogar'))->toBeNull();
});

it('la configuración por omisión no registra entidades, falla cerrado y no lee el entorno', function () {
    $ruta = dirname(__DIR__, 3).'/config/hefesto-sync.php';
    $config = require $ruta;

    expect(array_keys($config))->toBe(['entities', 'guard', 'middleware', 'throttle', 'max_mutations', 'max_body_bytes', 'require_policy'])
        ->and($config['entities'])->toBe([])
        ->and($config['guard'])->toBeNull()
        ->and($config['middleware'])->toBe(['api'])
        ->and($config['throttle'])->toBe(['max_attempts' => 60, 'decay_minutes' => 1])
        ->and($config['max_mutations'])->toBe(500)
        ->and($config['max_body_bytes'])->toBe(2097152)
        ->and($config['require_policy'])->toBeTrue()
        ->and((string) file_get_contents($ruta))->not->toContain('env(');
});

it('el provider fusiona la configuración sin pisar la de la aplicación y publica config y migración', function () {
    expect(config('hefesto-sync.max_mutations'))->toBe(500)
        ->and(config('hefesto-sync.require_policy'))->toBeTrue()
        ->and(config('hefesto-sync.entities'))->toHaveCount(7);

    $config = ServiceProvider::pathsToPublish(NucleoServiceProvider::class, 'hefesto-sync-config');
    $migraciones = ServiceProvider::pathsToPublish(NucleoServiceProvider::class, 'hefesto-sync-migrations');

    expect($config)->toHaveCount(1)
        ->and(realpath((string) array_key_first($config)))->toBe(realpath(dirname(__DIR__, 3).'/config/hefesto-sync.php'))
        ->and((string) reset($config))->toEndWith('/config/hefesto-sync.php')
        ->and($migraciones)->toHaveCount(1)
        ->and(realpath((string) array_key_first($migraciones)))->toBe(realpath(dirname(__DIR__, 3).'/database/migrations'))
        ->and(ServiceProvider::pathsToPublish(NucleoServiceProvider::class, 'nucleo-config'))->toHaveCount(1);
});

it('composer.json sugiere laravel/framework para el servidor de sync sin volverlo requisito', function () {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 3).'/composer.json'), true);

    expect($composer['suggest']['laravel/framework'])->toContain('Hefesto\\Declarativo\\Sync')
        ->and(array_keys($composer['require']))->toBe(['php', 'ext-hash', 'ext-mbstring', 'illuminate/contracts', 'illuminate/support']);
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncEntityRegistryTest.php'
```

Salida esperada: falla (no existen `SyncEntityRegistry`, `config/hefesto-sync.php` ni los publicables); `--rojo` devuelve 0.

**Paso 3 — implementación de referencia (validada; transcribir).**

**`packages/hefesto-php/src/Declarativo/Sync/SyncEntity.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Hefesto\Declarativo\Manifest;
use Illuminate\Database\Eloquent\Model;

/** Una entidad sincronizable: su manifiesto sellado, su modelo Eloquent y su columna de versión. */
final readonly class SyncEntity
{
    /** @param class-string<Model> $model */
    public function __construct(
        public Manifest $manifest,
        public string $model,
        public string $versionColumn,
    ) {}

    public function newModel(): Model
    {
        return new ($this->model);
    }
}
```

**`packages/hefesto-php/src/Declarativo/Sync/SyncMisconfigured.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use RuntimeException;

/** Configuración `hefesto-sync.entities` inválida. El mensaje nunca vuelca el contenido del manifiesto. */
final class SyncMisconfigured extends RuntimeException {}
```

**`packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Hefesto\Declarativo\Manifest;
use Illuminate\Database\Eloquent\Model;

/**
 * Entidades que el servidor acepta sincronizar: solo las declaradas en `hefesto-sync.entities`.
 * La clave es `entity` del manifiesto (lo que envía el cliente), nunca un nombre de clase ni de tabla.
 */
final class SyncEntityRegistry
{
    /** @param array<string, SyncEntity> $entities */
    private function __construct(private readonly array $entities) {}

    /** @param mixed $entries valor crudo de `config('hefesto-sync.entities')` */
    public static function fromConfig(mixed $entries): self
    {
        if (! is_array($entries)) {
            throw new SyncMisconfigured('hefesto-sync.entities debe ser una lista');
        }

        $entities = [];
        foreach ($entries as $i => $entry) {
            $manifestPath = is_array($entry) ? ($entry['manifest'] ?? null) : null;
            $model = is_array($entry) ? ($entry['model'] ?? null) : null;
            $versionColumn = is_array($entry) ? ($entry['version_column'] ?? 'version') : null;

            if (! is_string($manifestPath) || ! is_string($model) || ! is_string($versionColumn)
                || preg_match('/\A[a-z_][a-z0-9_]*\z/D', $versionColumn) !== 1) {
                throw new SyncMisconfigured("hefesto-sync.entities[{$i}] debe traer manifest, model y version_column válidos");
            }
            if (! is_subclass_of($model, Model::class)) {
                throw new SyncMisconfigured("hefesto-sync.entities[{$i}].model no es un modelo Eloquent");
            }

            $manifest = Manifest::fromFile($manifestPath);
            if (isset($entities[$manifest->entity])) {
                throw new SyncMisconfigured("hefesto-sync.entities registra dos veces la entidad {$manifest->entity}");
            }
            if ($manifest->field($versionColumn) !== null) {
                throw new SyncMisconfigured("hefesto-sync.entities[{$i}].version_column choca con un campo del manifiesto");
            }

            $entities[$manifest->entity] = new SyncEntity($manifest, $model, $versionColumn);
        }

        return new self($entities);
    }

    /** null si no está registrada o si su manifiesto no habilita offline: para el cliente ambas son `unknown_entity`. */
    public function find(string $entity): ?SyncEntity
    {
        $found = $this->entities[$entity] ?? null;

        return $found !== null && $found->manifest->offline->enabled ? $found : null;
    }
}
```

**`packages/hefesto-php/config/hefesto-sync.php`**

```php
<?php

declare(strict_types=1);

return [
    /*
    |--------------------------------------------------------------------------
    | Entidades sincronizables
    |--------------------------------------------------------------------------
    |
    | Solo lo que se lista acá se puede escribir por POST /api/v1/sync/batch, y
    | solo si su manifiesto trae `offline.enabled`. La entidad se nombra por el
    | `entity` del manifiesto. Cada entrada:
    |
    |   ['manifest' => base_path('schemas/modulos/remate_cierre.ui.schema.json'),
    |    'model' => App\Models\RemateCierre::class,
    |    'version_column' => 'version']
    |
    | El modelo usa clave primaria UUID (string, no incremental) y una columna
    | entera de versión. La tabla hefesto_sync_mutations vive en la misma
    | conexión que el modelo.
    |
    */
    'entities' => [],

    // Guard con el que se resuelve el usuario; null = el guard por omisión.
    'guard' => null,

    // Middleware de la ruta. La autenticación la decide cada entidad (security.publicWritable).
    'middleware' => ['api'],

    // Peticiones por minuto por usuario o IP; null lo desactiva (solo si ya limita otra capa).
    'throttle' => ['max_attempts' => 60, 'decay_minutes' => 1],

    // Tope de mutaciones por lote: nunca más de 500 aunque acá se ponga más.
    'max_mutations' => 500,

    // Tope del cuerpo en bytes (2 MiB).
    'max_body_bytes' => 2097152,

    // Falla cerrado: sin policy para el modelo, un usuario autenticado no escribe.
    'require_policy' => true,
];
```

**`packages/hefesto-php/src/Core/NucleoServiceProvider.php`** queda así en esta tarea (el enlace del procesador llega
en la Tarea 3):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Core;

use Hefesto\Crypto\BlindIndex;
use Hefesto\Crypto\KeyRing;
use Hefesto\Declarativo\Contracts\StepUpMfaGate;
use Hefesto\Declarativo\DenyAllStepUpMfaGate;
use Hefesto\Declarativo\Sync\SyncEntityRegistry;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;

final class NucleoServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->mergeConfigFrom(__DIR__.'/../../config/nucleo.php', 'nucleo');

        $this->app->singleton(KeyRing::class, static fn (): KeyRing => KeyRing::fromConfig(config('nucleo.blind_index')));
        $this->app->singleton(BlindIndex::class, static fn (Application $app): BlindIndex => new BlindIndex($app->make(KeyRing::class)));

        // Falla cerrado: si el sistema ya enlazó su gate real, singletonIf lo respeta.
        $this->app->singletonIf(StepUpMfaGate::class, DenyAllStepUpMfaGate::class);

        // Sync: solo enlaces perezosos. La ruta NO se registra acá (opt-in con SyncRoutes::register()).
        $this->mergeConfigFrom(__DIR__.'/../../config/hefesto-sync.php', 'hefesto-sync');
        $this->app->singleton(SyncEntityRegistry::class, static fn (): SyncEntityRegistry => SyncEntityRegistry::fromConfig(config('hefesto-sync.entities')));
    }

    public function boot(): void
    {
        if ($this->app->runningInConsole()) {
            $this->publishes([
                __DIR__.'/../../config/nucleo.php' => $this->app->configPath('nucleo.php'),
            ], 'nucleo-config');
            $this->publishes([
                __DIR__.'/../../config/hefesto-sync.php' => $this->app->configPath('hefesto-sync.php'),
            ], 'hefesto-sync-config');
            $this->publishesMigrations([
                __DIR__.'/../../database/migrations' => $this->app->databasePath('migrations'),
            ], 'hefesto-sync-migrations');
        }
    }
}
```

**`packages/hefesto-php/composer.json`**: solo cambia `suggest`, que queda con tres entradas en orden alfabético (no
tocar `require`, `require-dev` ni nada más; mantener la indentación de 4 espacios):

```json
    "suggest": {
        "filament/filament": "^5.10.1 — requerido para Hefesto\\Declarativo\\Filament",
        "hefesto/laravel-shared": "cast EncryptedSeguro para campos encrypt",
        "laravel/framework": "^13.0 — requerido para Hefesto\\Declarativo\\Sync (rutas, Eloquent, Gate)"
    },
```

**`packages/hefesto-php/phpstan.neon`**: agregar `- database` debajo de `- config` en `paths` (la migración también se
analiza a nivel 8).

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncEntityRegistryTest.php tests/NucleoServiceProviderTest.php tests/Declarativo/StepUpMfaGateTest.php'
```

Salida esperada: `Tests:    33 passed` (22 de `SyncEntityRegistryTest` + 8 de `NucleoServiceProviderTest` + 3 de
`StepUpMfaGateTest`), código 0. Los dos archivos que ya existían se corren acá porque construyen el provider sobre un
`Application` desnudo y deben seguir en verde con la config nueva. Si el total difiere pero todo pasa y los 22 del
registro están, vale: lo que manda es el código de salida 0.

**Criterios de aceptación:** una entidad se resuelve solo por el `entity` de su manifiesto; registrada con
`offline.enabled: false` no se resuelve; un manifiesto adulterado no se registra; `config/hefesto-sync.php` no llama a
`env()` y sus valores por omisión fallan cerrado; el provider **no** registra ninguna ruta ni carga migraciones.

**Commit:**

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync
git add -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/config/hefesto-sync.php packages/hefesto-php/tests/Declarativo/Sync
git commit --only -m "feat(sync): registro de entidades sincronizables y configuración publicable" -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/config/hefesto-sync.php packages/hefesto-php/tests/Declarativo/Sync packages/hefesto-php/src/Core/NucleoServiceProvider.php packages/hefesto-php/composer.json packages/hefesto-php/phpstan.neon
```

## Tarea 3: procesador del lote (idempotencia, conflictos, seguridad, transacción por mutación)

**Archivos nuevos:**

- `packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncBatchProcessorTest.php`

**Archivo que se modifica:** `packages/hefesto-php/src/Core/NucleoServiceProvider.php` (enlace del procesador).

**Firmas exactas:**

```php
namespace Hefesto\Declarativo\Sync;

final class SyncBatchProcessor {
    public function __construct(
        private readonly SyncEntityRegistry $registry,
        private readonly \Hefesto\Declarativo\Contracts\StepUpMfaGate $stepUp,
        private readonly \Illuminate\Contracts\Auth\Access\Gate $gate,
        private readonly \Psr\Log\LoggerInterface $logger,
        private readonly bool $requirePolicy = true,
    );
    /** @param list<mixed> $mutations */
    public function requiresAuthentication(array $mutations): bool;
    /** @param list<mixed> $mutations  @return list<MutationResult> en el mismo orden */
    public function process(array $mutations, ?\Illuminate\Contracts\Auth\Authenticatable $user, string $now): array;
}
```

**Orden de decisión por mutación (el test lo fija; no reordenar):** `invalid_mutation_id` → `unknown_entity` → sobre
(`invalid_op`, `invalid_record_id`, `invalid_base_version`) → libro (`duplicate` / `mutation_id_reused`) →
`unauthenticated` → `sync_disabled` → `append_only` → `step_up_required` → validación del contrato → **transacción**:
`record_exists` / `record_not_found` → `forbidden` → `conflict` → escribir + anotar `applied`. Lo que no termina en
`applied` ni `duplicate` se anota en el libro **fuera** de la transacción; las mutaciones que no pasan el sobre
(`invalid_*`, `unknown_entity`) no se anotan.

**Paso 1 — test primero (copiar tal cual).**

**`packages/hefesto-php/tests/Declarativo/Sync/SyncBatchProcessorTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Contracts\StepUpMfaGate;
use Hefesto\Declarativo\Sync\MutationResult;
use Hefesto\Declarativo\Sync\SyncBatchProcessor;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\FichaComercio;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\GateFalso;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

uses(SyncTestCase::class);

const AHORA = '2026-11-27T12:00:00Z';

/**
 * @param  list<mixed>  $mutaciones
 * @return list<array{mutation_id: string, status: string, server_version: int|null, errors: list<array{field: string, rule: string}>}>
 */
function procesar(array $mutaciones, ?Authenticatable $usuario): array
{
    return array_map(static fn (MutationResult $r): array => $r->toArray(), app(SyncBatchProcessor::class)->process($mutaciones, $usuario, AHORA));
}

/** @return array{mutation_id: string, status: string, server_version: int|null, errors: list<array{field: string, rule: string}>} */
function rechazo(int $n, string $regla): array
{
    return ['mutation_id' => sprintf('019ac1f0-0000-7000-8000-%012x', $n), 'status' => 'rejected', 'server_version' => null,
        'errors' => [['field' => '', 'rule' => $regla]]];
}

/** @return array{mutation_id: string, status: string, server_version: int|null, errors: list<array{field: string, rule: string}>} */
function resultado(int $n, string $estado, ?int $version): array
{
    return ['mutation_id' => sprintf('019ac1f0-0000-7000-8000-%012x', $n), 'status' => $estado, 'server_version' => $version, 'errors' => []];
}

// ---------------------------------------------------------------- applied

it('create aplica: guarda los campos del manifiesto con versión 1 y deja el libro en applied', function () {
    $r = procesar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario());

    expect($r)->toBe([resultado(1, 'applied', 1)]);

    $fila = RemateCierre::query()->findOrFail(self::uuid(1001));
    expect($fila->getAttribute('titulo'))->toBe('Panadería cierre 50% dcto')
        ->and($fila->getAttribute('descuento_pct'))->toBe(50)
        ->and($fila->getAttribute('coordenadas'))->toBe(['lat' => -34.07, 'lng' => -70.73])
        ->and($fila->getAttribute('version'))->toBe(1)
        ->and($fila->getAttribute('es_admin'))->toBeFalse();

    $libro = DB::table('hefesto_sync_mutations')->get();
    expect($libro)->toHaveCount(1)
        ->and($libro[0]->status)->toBe('applied')
        ->and($libro[0]->entity)->toBe('RemateAbierto')
        ->and($libro[0]->record_id)->toBe(self::uuid(1001))
        ->and($libro[0]->op)->toBe('create')
        ->and((int) $libro[0]->server_version)->toBe(1)
        ->and($libro[0]->user_id)->toBe('7');
});

it('update parcial aplica solo los campos enviados y sube la versión', function () {
    $this->sembrarRemate(1, 3);

    $r = procesar([self::mutacion(2, 'RemateAbierto', 'update', 1, ['descuento_pct' => 70], 3)], $this->usuario());

    $fila = DB::table('remate_cierre')->first();
    expect($r)->toBe([resultado(2, 'applied', 4)])
        ->and($fila->descuento_pct)->toBe(70)
        ->and($fila->titulo)->toBe('Remate sembrado')
        ->and($fila->version)->toBe(4);
});

it('delete aplica: borra la fila y devuelve versión null', function () {
    $this->sembrarRemate(1, 3);

    $r = procesar([self::mutacion(3, 'RemateAbierto', 'delete', 1, null, 3)], $this->usuario());

    expect($r)->toBe([resultado(3, 'applied', null)])
        ->and(DB::table('remate_cierre')->count())->toBe(0);
});

it('create sobre un id que ya existe se rechaza sin tocar la fila', function () {
    $this->sembrarRemate(1, 3);

    $r = procesar([self::mutacion(4, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario());

    expect($r)->toBe([rechazo(4, 'record_exists')])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate sembrado');
});

it('update y delete de un registro inexistente se rechazan', function () {
    $r = procesar([
        self::mutacion(5, 'RemateAbierto', 'update', 9, ['descuento_pct' => 70], 1),
        self::mutacion(6, 'RemateAbierto', 'delete', 9, null, 1),
    ], $this->usuario());

    expect($r)->toBe([rechazo(5, 'record_not_found'), rechazo(6, 'record_not_found')]);
});

// ---------------------------------------------------------------- idempotencia

it('un mutation_id repetido devuelve duplicate con la versión guardada y NO reaplica', function () {
    $this->sembrarRemate(1, 1);
    $mutacion = self::mutacion(10, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1);

    expect(procesar([$mutacion], $this->usuario()))->toBe([resultado(10, 'applied', 2)]);

    // Otro actor cambia el registro después: si la mutación se reaplicara, pisaría este título.
    DB::table('remate_cierre')->update(['titulo' => 'Título posterior del servidor', 'version' => 5]);

    expect(procesar([$mutacion], $this->usuario()))->toBe([resultado(10, 'duplicate', 2)])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Título posterior del servidor')
        ->and(DB::table('remate_cierre')->value('version'))->toBe(5)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(1);
});

it('la misma mutación dos veces en un lote: la segunda es duplicate', function () {
    $mutacion = self::mutacion(11, 'RemateAbierto', 'create', 1, self::remate());

    expect(procesar([$mutacion, $mutacion], $this->usuario()))->toBe([resultado(11, 'applied', 1), resultado(11, 'duplicate', 1)])
        ->and(DB::table('remate_cierre')->count())->toBe(1);
});

it('un create ya aplicado sigue siendo duplicate aunque el registro se haya borrado después', function () {
    $mutacion = self::mutacion(12, 'RemateAbierto', 'create', 1, self::remate());
    procesar([$mutacion], $this->usuario());
    DB::table('remate_cierre')->delete();

    expect(procesar([$mutacion], $this->usuario()))->toBe([resultado(12, 'duplicate', 1)])
        ->and(DB::table('remate_cierre')->count())->toBe(0);
});

it('reusar un mutation_id aplicado con otro usuario u otro sobre se rechaza sin revelar la versión', function () {
    procesar([self::mutacion(13, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario());

    $otroUsuario = procesar([self::mutacion(13, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario(8));
    $otroRegistro = procesar([self::mutacion(13, 'RemateAbierto', 'create', 2, self::remate())], $this->usuario());
    $otraOperacion = procesar([self::mutacion(13, 'RemateAbierto', 'delete', 1, null, 1)], $this->usuario());

    expect($otroUsuario)->toBe([rechazo(13, 'mutation_id_reused')])
        ->and($otroRegistro)->toBe([rechazo(13, 'mutation_id_reused')])
        ->and($otraOperacion)->toBe([rechazo(13, 'mutation_id_reused')])
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe('applied');
});

it('un rechazo no es terminal: la misma mutación se aplica cuando deja de haber motivo', function () {
    $mutacion = self::mutacion(14, 'RemateCierre', 'create', 1, self::remate());

    expect(procesar([$mutacion], $this->usuario()))->toBe([rechazo(14, 'step_up_required')])
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe('rejected')
        ->and(json_decode((string) DB::table('hefesto_sync_mutations')->value('errors'), true))->toBe([['field' => '', 'rule' => 'step_up_required']]);

    app()->instance(StepUpMfaGate::class, new GateFalso(true));
    app()->forgetInstance(SyncBatchProcessor::class);

    expect(procesar([$mutacion], $this->usuario()))->toBe([resultado(14, 'applied', 1)])
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->value('status'))->toBe('applied');
});

// ---------------------------------------------------------------- conflictos

it('server_wins: base_version distinta de la actual es conflict y no aplica', function (?int $base) {
    $this->sembrarRemate(1, 4);

    $r = procesar([
        self::mutacion(20, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], $base),
        self::mutacion(21, 'RemateAbierto', 'delete', 1, null, $base),
    ], $this->usuario());

    expect($r)->toBe([resultado(20, 'conflict', 4), resultado(21, 'conflict', 4)])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate sembrado')
        ->and(DB::table('remate_cierre')->value('version'))->toBe(4)
        ->and(DB::table('hefesto_sync_mutations')->pluck('status')->all())->toBe(['conflict', 'conflict']);
})->with(['atrasada' => [3], 'adelantada' => [5], 'cero' => [0], 'null' => [null]]);

it('server_wins: con la base_version al día aplica', function () {
    $this->sembrarRemate(1, 4);

    expect(procesar([self::mutacion(22, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 4)], $this->usuario()))
        ->toBe([resultado(22, 'applied', 5)]);
});

it('last_write_wins: aplica aunque la base_version esté atrasada o falte', function (?int $base) {
    $this->sembrarRemate(1, 4);

    $r = procesar([self::mutacion(23, 'RemateLww', 'update', 1, ['titulo' => 'Título del cliente'], $base)], $this->usuario());

    expect($r)->toBe([resultado(23, 'applied', 5)])
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Título del cliente')
        ->and(DB::table('remate_cierre')->value('version'))->toBe(5);
})->with(['atrasada' => [1], 'null' => [null], 'al día' => [4]]);

it('last_write_wins: delete con base atrasada también aplica', function () {
    $this->sembrarRemate(1, 4);

    expect(procesar([self::mutacion(24, 'RemateLww', 'delete', 1, null, 1)], $this->usuario()))->toBe([resultado(24, 'applied', null)])
        ->and(DB::table('remate_cierre')->count())->toBe(0);
});

it('append_only: create aplica; update y delete se rechazan sin tocar la fila', function () {
    $r = procesar([
        self::mutacion(30, 'FichaComercio', 'create', 1, self::ficha()),
        self::mutacion(31, 'FichaComercio', 'update', 1, ['categoria' => 'panaderia'], 1),
        self::mutacion(32, 'FichaComercio', 'delete', 1, null, 1),
    ], $this->usuario());

    expect($r)->toBe([resultado(30, 'applied', 1), rechazo(31, 'append_only'), rechazo(32, 'append_only')])
        ->and(DB::table('ficha_comercio')->value('categoria'))->toBe('almacen')
        ->and(DB::table('ficha_comercio')->count())->toBe(1);
});

it('pull_only rechaza toda escritura', function () {
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(40, 'RemateLectura', 'create', 2, self::remate()),
        self::mutacion(41, 'RemateLectura', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(42, 'RemateLectura', 'delete', 1, null, 1),
    ], $this->usuario());

    expect($r)->toBe([rechazo(40, 'sync_disabled'), rechazo(41, 'sync_disabled'), rechazo(42, 'sync_disabled')])
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate sembrado');
});

// ---------------------------------------------------------------- entidad y sobre

it('entidad no registrada, sin offline o mal nombrada: unknown_entity y nada en el libro', function (mixed $entidad) {
    $mutacion = ['entity' => $entidad] + self::mutacion(50, 'X', 'create', 1, self::remate());

    expect(procesar([$mutacion], $this->usuario()))->toBe([rechazo(50, 'unknown_entity')])
        ->and(DB::table('remate_cierre')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
})->with([
    'no registrada' => ['Usuario'],
    'registrada sin offline.enabled' => ['OnboardingHogar'],
    'nombre de tabla' => ['remate_cierre'],
    'nombre de clase' => [RemateCierre::class],
    'no cadena' => [['RemateAbierto']],
    'null' => [null],
]);

it('mutation_id inválido: rejected invalid_mutation_id, sin aplicar ni registrar', function (mixed $id, string $devuelto) {
    $mutacion = ['mutation_id' => $id] + self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate());

    expect(procesar([$mutacion], $this->usuario()))->toBe([['mutation_id' => $devuelto, 'status' => 'rejected', 'server_version' => null,
        'errors' => [['field' => '', 'rule' => 'invalid_mutation_id']]]])
        ->and(DB::table('remate_cierre')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
})->with([
    'v4' => ['3f2b8c1e-9d4a-4e6f-8a1b-2c3d4e5f6a7b', '3f2b8c1e-9d4a-4e6f-8a1b-2c3d4e5f6a7b'],
    'mayúsculas' => ['019AC1F0-0000-7000-8000-000000000001', '019AC1F0-0000-7000-8000-000000000001'],
    'texto corto' => ['abc', 'abc'],
    'texto largo no se refleja' => [str_repeat('A', 65), ''],
    'entero' => [15, ''],
    'null' => [null, ''],
    'arreglo' => [['x'], ''],
]);

it('una mutación que no es un objeto se rechaza sin romper el lote', function () {
    $r = procesar(['texto', 15, null, self::mutacion(51, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario());

    $invalida = ['mutation_id' => '', 'status' => 'rejected', 'server_version' => null, 'errors' => [['field' => '', 'rule' => 'invalid_mutation_id']]];
    expect($r)->toBe([$invalida, $invalida, $invalida, resultado(51, 'applied', 1)]);
});

it('op, record_id y base_version inválidos se rechazan con su regla', function (array $cambio, string $regla) {
    $mutacion = $cambio + self::mutacion(52, 'RemateAbierto', 'create', 1, self::remate());

    expect(procesar([$mutacion], $this->usuario()))->toBe([rechazo(52, $regla)])
        ->and(DB::table('remate_cierre')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
})->with([
    'op desconocida' => [['op' => 'upsert'], 'invalid_op'],
    'record_id v4' => [['record_id' => '3f2b8c1e-9d4a-4e6f-8a1b-2c3d4e5f6a7b'], 'invalid_record_id'],
    'record_id entero' => [['record_id' => 1], 'invalid_record_id'],
    'base_version negativa' => [['base_version' => -1], 'invalid_base_version'],
    'base_version cadena' => [['base_version' => '3'], 'invalid_base_version'],
]);

// ---------------------------------------------------------------- validación del contrato

it('create valida el payload completo y devuelve los pares del contrato en orden', function () {
    $r = procesar([self::mutacion(60, 'RemateAbierto', 'create', 1,
        ['titulo' => 'Pan', 'descuento_pct' => 95, 'expira_en' => '2020-01-01T00:00:00Z'])], $this->usuario());

    expect($r)->toBe([['mutation_id' => self::uuid(60), 'status' => 'rejected', 'server_version' => null, 'errors' => [
        ['field' => 'titulo', 'rule' => 'min_length'],
        ['field' => 'descuento_pct', 'rule' => 'range'],
        ['field' => 'ticket_estimado_clp', 'rule' => 'required'],
        ['field' => 'coordenadas', 'rule' => 'required'],
        ['field' => 'expira_en', 'rule' => 'future_date'],
    ]]])
        ->and(DB::table('remate_cierre')->count())->toBe(0);
});

it('update valida en modo parcial: los ausentes no fallan, los presentes sí', function () {
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(61, 'RemateAbierto', 'update', 1, ['descuento_pct' => 5, 'titulo' => null], 1),
        self::mutacion(62, 'RemateAbierto', 'update', 1, ['descuento_pct' => 30], 1),
    ], $this->usuario());

    expect($r[0]['status'])->toBe('rejected')
        ->and($r[0]['errors'])->toBe([['field' => 'titulo', 'rule' => 'required'], ['field' => 'descuento_pct', 'rule' => 'range']])
        ->and($r[1])->toBe(resultado(62, 'applied', 2));
});

it('create o update sin payload, o con un payload que no es objeto, se rechaza con type', function (mixed $payload) {
    $mutacion = ['payload' => $payload] + self::mutacion(63, 'RemateAbierto', 'create', 1);

    expect(procesar([$mutacion], $this->usuario()))->toBe([['mutation_id' => self::uuid(63), 'status' => 'rejected',
        'server_version' => null, 'errors' => [['field' => '', 'rule' => 'type']]]]);
})->with(['null' => [null], 'lista' => [[1, 2]], 'cadena' => ['{"titulo":"x"}'], 'entero' => [7]]);

it('asignación masiva imposible: una clave fuera del manifiesto rechaza la mutación entera', function (string $clave, mixed $valor) {
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(64, 'RemateAbierto', 'create', 2, self::remate([$clave => $valor])),
        self::mutacion(65, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente', $clave => $valor], 1),
    ], $this->usuario());

    expect($r[0]['status'])->toBe('rejected')
        ->and($r[0]['errors'])->toBe([['field' => $clave, 'rule' => 'unknown_field']])
        ->and($r[1]['errors'])->toBe([['field' => $clave, 'rule' => 'unknown_field']])
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate sembrado')
        ->and(DB::table('remate_cierre')->value('es_admin'))->toBe(0)
        ->and(DB::table('remate_cierre')->value('version'))->toBe(1);
})->with([
    'columna privilegiada' => ['es_admin', true],
    'columna de versión' => ['version', 99],
    'clave primaria' => ['id', '019ac1f0-0000-7000-8000-00000000ffff'],
]);

it('delete ignora el payload', function () {
    $this->sembrarRemate(1, 1);

    expect(procesar([self::mutacion(66, 'RemateAbierto', 'delete', 1, ['es_admin' => true, 'titulo' => 'x'], 1)], $this->usuario()))
        ->toBe([resultado(66, 'applied', null)]);
});

// ---------------------------------------------------------------- seguridad

it('step-up: con el gate por defecto (deny-all) toda escritura queda en step_up_required', function () {
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(70, 'RemateCierre', 'create', 2, self::remate()),
        self::mutacion(71, 'RemateCierre', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(72, 'RemateCierre', 'delete', 1, null, 1),
    ], $this->usuario());

    expect($r)->toBe([rechazo(70, 'step_up_required'), rechazo(71, 'step_up_required'), rechazo(72, 'step_up_required')])
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('remate_cierre')->value('titulo'))->toBe('Remate sembrado');
});

it('step-up: con un gate que aprueba aplica, y el gate recibe usuario, operación y manifiesto', function () {
    $gate = new GateFalso(true);
    app()->instance(StepUpMfaGate::class, $gate);
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(73, 'RemateCierre', 'create', 2, self::remate()),
        self::mutacion(74, 'RemateCierre', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(75, 'RemateCierre', 'delete', 2, null, 1),
    ], $this->usuario());

    expect($r)->toBe([resultado(73, 'applied', 1), resultado(74, 'applied', 2), resultado(75, 'applied', null)])
        ->and($gate->consultas)->toBe([
            ['user' => 7, 'ability' => 'create', 'entity' => 'RemateCierre'],
            ['user' => 7, 'ability' => 'update', 'entity' => 'RemateCierre'],
            ['user' => 7, 'ability' => 'delete', 'entity' => 'RemateCierre'],
        ]);
});

it('step-up: una entidad sin stepUpMfa no consulta el gate', function () {
    $gate = new GateFalso(false);
    app()->instance(StepUpMfaGate::class, $gate);

    expect(procesar([self::mutacion(76, 'RemateAbierto', 'create', 1, self::remate())], $this->usuario()))->toBe([resultado(76, 'applied', 1)])
        ->and($gate->consultas)->toBe([]);
});

it('policy: lo que la policy del modelo niega queda en forbidden', function () {
    $this->sembrarRemate(1, 1);
    $this->sembrarRemate(2, 1, 'Ajeno: remate de otro local');

    $deOtro = procesar([
        self::mutacion(80, 'RemateAbierto', 'create', 3, self::remate()),
        self::mutacion(81, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(82, 'RemateAbierto', 'delete', 1, null, 1),
    ], $this->usuario(8));
    $delPermitido = procesar([
        self::mutacion(83, 'RemateAbierto', 'update', 2, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(84, 'RemateAbierto', 'delete', 2, null, 1),
        self::mutacion(85, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1),
    ], $this->usuario());

    expect($deOtro)->toBe([rechazo(80, 'forbidden'), rechazo(81, 'forbidden'), rechazo(82, 'forbidden')])
        ->and($delPermitido)->toBe([rechazo(83, 'forbidden'), rechazo(84, 'forbidden'), resultado(85, 'applied', 2)])
        ->and(DB::table('remate_cierre')->count())->toBe(2)
        ->and(DB::table('remate_cierre')->where('id', self::uuid(1002))->value('titulo'))->toBe('Ajeno: remate de otro local');
});

it('policy: un modelo sin policy falla cerrado salvo que la aplicación desactive require_policy', function () {
    $mutacion = self::mutacion(86, 'FichaPrivada', 'create', 1, self::ficha());

    expect(procesar([$mutacion], $this->usuario()))->toBe([rechazo(86, 'forbidden')])
        ->and(DB::table('ficha_comercio')->count())->toBe(0);

    config(['hefesto-sync.require_policy' => false]);
    app()->forgetInstance(SyncBatchProcessor::class);

    expect(procesar([$mutacion], $this->usuario()))->toBe([resultado(86, 'applied', 1)])
        ->and(app(SyncBatchProcessor::class))->toBe(app(SyncBatchProcessor::class));
});

it('policy: un valor de require_policy que no sea false estricto sigue fallando cerrado', function (mixed $valor) {
    config(['hefesto-sync.require_policy' => $valor]);
    app()->forgetInstance(SyncBatchProcessor::class);

    expect(procesar([self::mutacion(87, 'FichaPrivada', 'create', 1, self::ficha())], $this->usuario()))->toBe([rechazo(87, 'forbidden')]);
})->with(['null' => [null], 'cero' => [0], 'cadena' => ['false'], 'true' => [true]]);

it('policy: en una entidad publicWritable sin policy el create pasa aunque haya usuario', function () {
    expect(procesar([self::mutacion(88, 'FichaComercio', 'create', 1, self::ficha())], $this->usuario()))->toBe([resultado(88, 'applied', 1)]);
});

it('sin usuario solo pasa un create sobre una entidad publicWritable', function () {
    $this->sembrarRemate(1, 1);

    $r = procesar([
        self::mutacion(90, 'FichaComercio', 'create', 1, self::ficha()),
        self::mutacion(91, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(92, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(93, 'RemateLww', 'delete', 1, null, 1),
    ], null);

    expect($r)->toBe([resultado(90, 'applied', 1), rechazo(91, 'unauthenticated'), rechazo(92, 'unauthenticated'), rechazo(93, 'unauthenticated')])
        ->and(DB::table('remate_cierre')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->where('mutation_id', self::uuid(90))->value('user_id'))->toBeNull();
});

it('requiresAuthentication: solo un lote de creates sobre entidades publicWritable puede ir sin usuario', function (array $lote, bool $exige) {
    expect(app(SyncBatchProcessor::class)->requiresAuthentication($lote))->toBe($exige);
})->with([
    'vacío' => [[], false],
    'create público' => [[['entity' => 'FichaComercio', 'op' => 'create']], false],
    'update público' => [[['entity' => 'FichaComercio', 'op' => 'update']], true],
    'delete público' => [[['entity' => 'FichaComercio', 'op' => 'delete']], true],
    'op ausente' => [[['entity' => 'FichaComercio']], true],
    'entidad privada' => [[['entity' => 'RemateAbierto', 'op' => 'create']], true],
    'entidad desconocida' => [[['entity' => 'Usuario', 'op' => 'create']], true],
    'entidad sin offline' => [[['entity' => 'OnboardingHogar', 'op' => 'create']], true],
    'mezcla' => [[['entity' => 'FichaComercio', 'op' => 'create'], ['entity' => 'RemateAbierto', 'op' => 'create']], true],
    'mutación que no es objeto' => [['texto'], true],
    'entidad no cadena' => [[['entity' => ['FichaComercio'], 'op' => 'create']], true],
]);

// ---------------------------------------------------------------- orden, transacción y confidencialidad

it('devuelve un resultado por mutación en el mismo orden del lote', function () {
    $this->sembrarRemate(1, 4);

    $r = procesar([
        self::mutacion(105, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(101, 'Usuario', 'create', 3, self::remate()),
        self::mutacion(104, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(102, 'RemateAbierto', 'create', 4, ['titulo' => 'Pan']),
        self::mutacion(105, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(103, 'RemateCierre', 'create', 5, self::remate()),
    ], $this->usuario());

    expect(array_column($r, 'mutation_id'))->toBe([self::uuid(105), self::uuid(101), self::uuid(104), self::uuid(102), self::uuid(105), self::uuid(103)])
        ->and(array_column($r, 'status'))->toBe(['applied', 'rejected', 'conflict', 'rejected', 'duplicate', 'rejected'])
        ->and(array_column($r, 'server_version'))->toBe([1, null, 4, null, 1, null]);
});

it('cada mutación va en su transacción: la que falla se revierte entera y no tumba a las demás', function () {
    $mensajes = [];
    Log::listen(function (MessageLogged $evento) use (&$mensajes): void {
        $mensajes[] = json_encode([$evento->level, $evento->message, $evento->context]);
    });

    $r = procesar([
        self::mutacion(110, 'FichaComercio', 'create', 1, self::ficha()),
        self::mutacion(111, 'FichaComercio', 'create', 2, self::ficha(['sku' => FichaComercio::SKU_QUE_FALLA, 'contacto_nombre' => 'Juana Pérez Reservada'])),
        self::mutacion(112, 'FichaComercio', 'create', 3, self::ficha(['sku' => 'DEF-5678'])),
    ], $this->usuario());

    expect($r)->toBe([resultado(110, 'applied', 1), rechazo(111, 'internal_error'), resultado(112, 'applied', 1)])
        // El modelo lanza DESPUÉS de insertar: si la fila 2 no está, la transacción de esa mutación se revirtió.
        ->and(DB::table('ficha_comercio')->orderBy('id')->pluck('id')->all())->toBe([self::uuid(1001), self::uuid(1003)])
        ->and(DB::table('hefesto_sync_mutations')->orderBy('mutation_id')->pluck('status')->all())->toBe(['applied', 'rejected', 'applied'])
        ->and($mensajes)->toHaveCount(1)
        ->and($mensajes[0])->toContain('error')
        ->and($mensajes[0])->toContain(self::uuid(111))
        ->and($mensajes[0])->toContain('RuntimeException')
        ->and($mensajes[0])->not->toContain('Juana')
        ->and($mensajes[0])->not->toContain('falló al guardar');
});

it('un campo encrypt nunca sale en el resultado ni queda en el libro', function () {
    $secreto = 'Juana Pérez Reservada';
    $largo = str_repeat('Ñ', 81);

    $r = procesar([
        self::mutacion(120, 'FichaComercio', 'create', 1, self::ficha(['contacto_nombre' => $secreto])),
        self::mutacion(121, 'FichaComercio', 'create', 2, self::ficha(['contacto_nombre' => $largo])),
        self::mutacion(120, 'FichaComercio', 'create', 1, self::ficha(['contacto_nombre' => $secreto])),
    ], null);

    $salida = json_encode([$r, DB::table('hefesto_sync_mutations')->get()], JSON_UNESCAPED_UNICODE);

    expect(array_column($r, 'status'))->toBe(['applied', 'rejected', 'duplicate'])
        ->and($r[1]['errors'])->toBe([['field' => 'contacto_nombre', 'rule' => 'max_length']])
        ->and(DB::table('ficha_comercio')->value('contacto_nombre'))->toBe($secreto)
        ->and($salida)->not->toContain('Juana')
        ->and($salida)->not->toContain('ÑÑ');
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync 3 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncBatchProcessorTest.php'
```

Salida esperada: falla (`SyncBatchProcessor` no existe); `--rojo` devuelve 0.

**Paso 3 — implementación de referencia (validada; transcribir).**

**`packages/hefesto-php/src/Declarativo/Sync/SyncBatchProcessor.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Hefesto\Declarativo\Contracts\StepUpMfaGate;
use Hefesto\Declarativo\Validator;
use Illuminate\Contracts\Auth\Access\Gate;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Eloquent\Model;
use Psr\Log\LoggerInterface;
use Throwable;

/**
 * Aplica un lote del outbox (spec §5). Cada mutación se decide y se escribe sola, en su propia
 * transacción: una que falla no arrastra a las demás. Falla cerrado en cada paso.
 */
final class SyncBatchProcessor
{
    private const array WRITABLE_SYNC = ['bidirectional', 'push_only'];

    private const array STRATEGIES = ['server_wins', 'last_write_wins', 'append_only'];

    public function __construct(
        private readonly SyncEntityRegistry $registry,
        private readonly StepUpMfaGate $stepUp,
        private readonly Gate $gate,
        private readonly LoggerInterface $logger,
        private readonly bool $requirePolicy = true,
    ) {}

    /**
     * true si alguna mutación del lote no se puede aceptar sin usuario. Anónimo solo pasa un `create`
     * sobre una entidad registrada con `security.publicWritable`.
     *
     * @param  list<mixed>  $mutations
     */
    public function requiresAuthentication(array $mutations): bool
    {
        foreach ($mutations as $raw) {
            if (! is_array($raw)) {
                return true;
            }

            $name = $raw['entity'] ?? null;
            $entity = is_string($name) ? $this->registry->find($name) : null;
            if ($entity === null || ! self::anonymousAllowed($entity, $raw['op'] ?? null)) {
                return true;
            }
        }

        return false;
    }

    /**
     * @param  list<mixed>  $mutations
     * @return list<MutationResult> en el mismo orden que las mutaciones
     */
    public function process(array $mutations, ?Authenticatable $user, string $now): array
    {
        $results = [];
        foreach ($mutations as $raw) {
            $results[] = $this->processOne($raw, $user, $now);
        }

        return $results;
    }

    private function processOne(mixed $raw, ?Authenticatable $user, string $now): MutationResult
    {
        $mutationId = is_array($raw) ? ($raw['mutation_id'] ?? null) : null;
        if (! is_array($raw) || ! is_string($mutationId) || ! Mutation::isUuidV7($mutationId)) {
            // Se devuelve el id solo si es corto: nunca se refleja un cuerpo arbitrario.
            return MutationResult::rejected(is_string($mutationId) && strlen($mutationId) <= 64 ? $mutationId : '', 'invalid_mutation_id');
        }

        $name = $raw['entity'] ?? null;
        $entity = is_string($name) ? $this->registry->find($name) : null;
        if ($entity === null) {
            return MutationResult::rejected($mutationId, 'unknown_entity');
        }

        $mutation = Mutation::fromArray($mutationId, $entity->manifest->entity, $raw);
        if (is_string($mutation)) {
            return MutationResult::rejected($mutationId, $mutation);
        }

        $ledger = new SyncLedger($entity->newModel()->getConnection());
        $previous = $ledger->applied($mutation, $user);
        if ($previous !== null) {
            return $previous === false ? MutationResult::rejected($mutationId, 'mutation_id_reused') : $previous;
        }

        $result = $this->policyRejection($mutation, $entity, $user, $now) ?? $this->applyGuarded($mutation, $entity, $user, $ledger);
        if ($result->status !== MutationResult::APPLIED && $result->status !== MutationResult::DUPLICATE) {
            $ledger->record($mutation, $result, $user);
        }

        return $result;
    }

    /** Todo lo que se decide sin tocar el registro: autenticación, modo de sync, estrategia, step-up y contrato. */
    private function policyRejection(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, string $now): ?MutationResult
    {
        $manifest = $entity->manifest;
        $rule = match (true) {
            $user === null && ! self::anonymousAllowed($entity, $mutation->op) => 'unauthenticated',
            ! in_array($manifest->offline->sync, self::WRITABLE_SYNC, true),
            ! in_array($manifest->offline->conflictStrategy, self::STRATEGIES, true) => 'sync_disabled',
            $manifest->offline->conflictStrategy === 'append_only' && $mutation->op !== 'create' => 'append_only',
            $manifest->security->stepUpMfa && ! $this->stepUp->passes($user, $mutation->op, $manifest) => 'step_up_required',
            default => null,
        };
        if ($rule !== null) {
            return MutationResult::rejected($mutation->mutationId, $rule);
        }

        if ($mutation->op === 'delete') {
            return null;
        }

        $outcome = Validator::validate($manifest, $mutation->payload, $now, $mutation->op === 'update');

        return $outcome->valid ? null : MutationResult::invalid($mutation->mutationId, $outcome->errors);
    }

    private function applyGuarded(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger): MutationResult
    {
        try {
            return $entity->newModel()->getConnection()->transaction(
                fn (): MutationResult => $this->apply($mutation, $entity, $user, $ledger),
            );
        } catch (Throwable $e) {
            // Solo la clase: el mensaje de una QueryException trae los valores enlazados (PII, campos encrypt).
            $this->logger->error('hefesto-sync: la mutación falló y se revirtió', [
                'mutation_id' => $mutation->mutationId,
                'entity' => $mutation->entity,
                'op' => $mutation->op,
                'exception' => $e::class,
            ]);

            // Carrera: otra petición aplicó este mismo mutation_id y el índice único abortó esta.
            $winner = $ledger->applied($mutation, $user);

            return $winner instanceof MutationResult ? $winner : MutationResult::rejected($mutation->mutationId, 'internal_error');
        }
    }

    private function apply(Mutation $mutation, SyncEntity $entity, ?Authenticatable $user, SyncLedger $ledger): MutationResult
    {
        $query = $entity->newModel()->newQuery()->whereKey($mutation->recordId);
        $query->lockForUpdate();
        $record = $query->first();

        if ($mutation->op === 'create' && $record !== null) {
            return MutationResult::rejected($mutation->mutationId, 'record_exists');
        }
        if ($mutation->op !== 'create' && $record === null) {
            return MutationResult::rejected($mutation->mutationId, 'record_not_found');
        }
        if (! $this->authorized($mutation->op, $entity, $record, $user)) {
            return MutationResult::rejected($mutation->mutationId, 'forbidden');
        }

        $current = $record === null ? 0 : self::version($record, $entity);
        if ($record !== null && $entity->manifest->offline->conflictStrategy === 'server_wins' && $mutation->baseVersion !== $current) {
            return MutationResult::conflict($mutation->mutationId, $current);
        }

        $result = MutationResult::applied($mutation->mutationId, $this->write($mutation, $entity, $record, $current));
        $ledger->record($mutation, $result, $user);

        return $result;
    }

    /** Devuelve la versión nueva, o null si el registro se borró. Solo escribe campos del manifiesto. */
    private function write(Mutation $mutation, SyncEntity $entity, ?Model $record, int $current): ?int
    {
        if ($mutation->op === 'delete') {
            $record?->delete();

            return null;
        }

        $model = $record ?? $entity->newModel();
        $payload = is_array($mutation->payload) ? $mutation->payload : [];
        foreach ($entity->manifest->fields as $field) {
            if (array_key_exists($field->name, $payload)) {
                $model->setAttribute($field->name, $payload[$field->name]);
            }
        }
        if ($record === null) {
            $model->setAttribute($model->getKeyName(), $mutation->recordId);
        }
        $model->setAttribute($entity->versionColumn, $current + 1);
        $model->save();

        return $current + 1;
    }

    private function authorized(string $op, SyncEntity $entity, ?Model $record, ?Authenticatable $user): bool
    {
        if ($this->gate->getPolicyFor($entity->model) === null) {
            return self::anonymousAllowed($entity, $op) || ! $this->requirePolicy;
        }

        return $this->gate->forUser($user)->allows($op, $record ?? $entity->model);
    }

    private static function anonymousAllowed(SyncEntity $entity, mixed $op): bool
    {
        return $entity->manifest->security->publicWritable && $op === 'create';
    }

    private static function version(Model $record, SyncEntity $entity): int
    {
        $value = $record->getAttribute($entity->versionColumn);

        return is_numeric($value) ? (int) $value : 0;
    }
}
```

**`packages/hefesto-php/src/Core/NucleoServiceProvider.php`**, agregar:

```php
// imports nuevos (orden alfabético, Pint lo exige):
use Hefesto\Declarativo\Sync\SyncBatchProcessor;
use Illuminate\Contracts\Auth\Access\Gate;
use Psr\Log\LoggerInterface;

// al final de register(), después del singleton de SyncEntityRegistry:
        $this->app->singleton(SyncBatchProcessor::class, static fn (Application $app): SyncBatchProcessor => new SyncBatchProcessor(
            $app->make(SyncEntityRegistry::class),
            $app->make(StepUpMfaGate::class),
            $app->make(Gate::class),
            $app->make(LoggerInterface::class),
            config('hefesto-sync.require_policy') !== false,
        ));
```

`require_policy` solo se desactiva con `false` estricto: `null`, `0` o `'false'` siguen fallando cerrado (hay test).

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync 3 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncBatchProcessorTest.php'
```

Salida esperada: `Tests:    75 passed`, código 0.

**Criterios de aceptación:** los 75 tests en verde sin editar el test. En particular: el reintento de una mutación
aplicada no reescribe el registro; `server_wins` no aplica con base distinta; `pull_only` y `append_only` rechazan;
deny-all deja todo en `step_up_required`; una clave fuera del manifiesto (`es_admin`, `version`, `id`) rechaza la
mutación y no toca la fila; la mutación cuyo modelo lanza **después** de insertar no deja fila (rollback) y las otras
dos del lote se aplican; el log de ese fallo trae la clase de la excepción y no el mensaje ni el valor del campo
`encrypt`. Ningún método de `SyncBatchProcessor` supera 50 líneas.

**Commit:**

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync
git add -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/tests/Declarativo/Sync
git commit --only -m "feat(sync): procesador del lote con idempotencia, conflictos y transacción por mutación" -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/tests/Declarativo/Sync packages/hefesto-php/src/Core/NucleoServiceProvider.php
```

## Tarea 4: endpoint HTTP opt-in (controlador, ruta, topes, 401, throttle)

**Archivos nuevos:**

- `packages/hefesto-php/src/Declarativo/Sync/SyncBatchController.php`
- `packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTestCase.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTestCase.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php`
- `packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTest.php`

Ningún archivo existente se modifica: el provider **no** registra la ruta.

**Firmas exactas:**

```php
namespace Hefesto\Declarativo\Sync;

final class SyncBatchController {
    public const int HARD_MAX_MUTATIONS = 500;
    public function __construct(
        private readonly SyncBatchProcessor $processor,
        private readonly \Illuminate\Contracts\Config\Repository $config,
        private readonly \Illuminate\Contracts\Auth\Factory $auth,
    );
    public function __invoke(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse;
}

final class SyncRoutes {
    public const string URI = 'api/v1/sync/batch';
    public const string NAME = 'hefesto.sync.batch';
    public static function register(): \Illuminate\Routing\Route;
}
```

**Respuestas del endpoint:** 413 `{"message":"body_too_large"}` (cuerpo > `max_body_bytes`); 422
`{"message":"invalid_batch"}` (el cuerpo no es `{"mutations": [lista]}`); 413 `{"message":"batch_too_large"}` (más de
`min(500, max_mutations)`); 401 `{"message":"unauthenticated"}` (sin usuario y `requiresAuthentication`); 200
`{"results":[…]}` en el orden del lote. Los topes se evalúan en ese orden y **antes** de resolver el usuario o tocar
la base. `$now` es `gmdate('Y-m-d\TH:i:s\Z')`, una vez por lote.

**Paso 1 — tests primero (copiar tal cual).**

**`packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTestCase.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync;

use Hefesto\Declarativo\Sync\SyncRoutes;
use Illuminate\Testing\TestResponse;

/** Igual que SyncTestCase, con la ruta registrada como lo haría la aplicación (opt-in). */
abstract class SyncHttpTestCase extends SyncTestCase
{
    /** @var array{max_attempts: int, decay_minutes: int}|null */
    protected const ?array THROTTLE = null;

    protected function defineEnvironment($app): void
    {
        parent::defineEnvironment($app);

        $app['config']->set('hefesto-sync.middleware', []);
        $app['config']->set('hefesto-sync.throttle', static::THROTTLE);
    }

    protected function defineRoutes($router): void
    {
        SyncRoutes::register();
    }

    /** @param list<mixed> $mutaciones */
    protected function sincronizar(array $mutaciones): TestResponse
    {
        return $this->postJson('/api/v1/sync/batch', ['mutations' => $mutaciones]);
    }
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTestCase.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync;

abstract class SyncThrottleTestCase extends SyncHttpTestCase
{
    protected const ?array THROTTLE = ['max_attempts' => 2, 'decay_minutes' => 1];
}
```

**`packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Core\NucleoServiceProvider;
use Hefesto\Declarativo\Contracts\StepUpMfaGate;
use Hefesto\Declarativo\Sync\SyncBatchController;
use Hefesto\Declarativo\Sync\SyncRoutes;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\GateFalso;
use Hefesto\Php\Tests\Declarativo\Sync\SyncHttpTestCase;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;
use Orchestra\Testbench\Foundation\Application;

uses(SyncHttpTestCase::class);

it('aplica un lote y responde con la forma exacta del contrato', function () {
    $respuesta = $this->actingAs($this->usuario())->sincronizar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())]);

    $respuesta->assertOk()->assertExactJson(['results' => [
        ['mutation_id' => self::uuid(1), 'status' => 'applied', 'server_version' => 1, 'errors' => []],
    ]]);
    expect(DB::table('remate_cierre')->value('titulo'))->toBe('Panadería cierre 50% dcto');
});

it('el reintento del mismo lote responde duplicate y no reaplica', function () {
    $lote = [self::mutacion(2, 'RemateAbierto', 'create', 1, self::remate())];
    $this->actingAs($this->usuario())->sincronizar($lote)->assertOk();
    DB::table('remate_cierre')->update(['titulo' => 'Título posterior del servidor']);

    $this->actingAs($this->usuario())->sincronizar($lote)->assertOk()->assertExactJson(['results' => [
        ['mutation_id' => self::uuid(2), 'status' => 'duplicate', 'server_version' => 1, 'errors' => []],
    ]]);
    expect(DB::table('remate_cierre')->value('titulo'))->toBe('Título posterior del servidor');
});

it('preserva el orden del lote con resultados mezclados', function () {
    $this->sembrarRemate(1, 4);

    $respuesta = $this->actingAs($this->usuario())->sincronizar([
        self::mutacion(15, 'RemateAbierto', 'create', 2, self::remate()),
        self::mutacion(11, 'Usuario', 'create', 3, self::remate()),
        self::mutacion(14, 'RemateAbierto', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(12, 'RemateLww', 'update', 1, ['titulo' => 'Título del cliente'], 1),
        self::mutacion(13, 'RemateLectura', 'delete', 1, null, 5),
        self::mutacion(15, 'RemateAbierto', 'create', 2, self::remate()),
    ]);

    $respuesta->assertOk()->assertExactJson(['results' => [
        ['mutation_id' => self::uuid(15), 'status' => 'applied', 'server_version' => 1, 'errors' => []],
        ['mutation_id' => self::uuid(11), 'status' => 'rejected', 'server_version' => null, 'errors' => [['field' => '', 'rule' => 'unknown_entity']]],
        ['mutation_id' => self::uuid(14), 'status' => 'conflict', 'server_version' => 4, 'errors' => []],
        ['mutation_id' => self::uuid(12), 'status' => 'applied', 'server_version' => 5, 'errors' => []],
        ['mutation_id' => self::uuid(13), 'status' => 'rejected', 'server_version' => null, 'errors' => [['field' => '', 'rule' => 'sync_disabled']]],
        ['mutation_id' => self::uuid(15), 'status' => 'duplicate', 'server_version' => 1, 'errors' => []],
    ]]);
    expect(array_column($respuesta->json('results'), 'mutation_id'))
        ->toBe([self::uuid(15), self::uuid(11), self::uuid(14), self::uuid(12), self::uuid(13), self::uuid(15)]);
});

it('valida contra el reloj real del servidor: una fecha pasada falla future_date', function () {
    $this->actingAs($this->usuario())
        ->sincronizar([self::mutacion(20, 'RemateAbierto', 'create', 1, self::remate(['expira_en' => '2020-01-01T00:00:00Z']))])
        ->assertOk()
        ->assertExactJson(['results' => [['mutation_id' => self::uuid(20), 'status' => 'rejected', 'server_version' => null,
            'errors' => [['field' => 'expira_en', 'rule' => 'future_date']]]]]);
});

// ---------------------------------------------------------------- autenticación y step-up

it('sin usuario y con una entidad privada responde 401 y no aplica nada del lote', function () {
    $respuesta = $this->sincronizar([
        self::mutacion(30, 'FichaComercio', 'create', 1, self::ficha()),
        self::mutacion(31, 'RemateAbierto', 'create', 2, self::remate()),
    ]);

    $respuesta->assertStatus(401)->assertExactJson(['message' => 'unauthenticated']);
    expect(DB::table('ficha_comercio')->count())->toBe(0)
        ->and(DB::table('remate_cierre')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
});

it('sin usuario, un update o delete sobre una entidad publicWritable también es 401', function (string $op) {
    $this->sincronizar([self::mutacion(32, 'FichaComercio', $op, 1, [], 1)])->assertStatus(401);
})->with(['update', 'delete']);

it('sin usuario, una entidad desconocida es 401: no revela qué entidades existen', function () {
    $this->sincronizar([self::mutacion(33, 'Usuario', 'create', 1, [])])->assertStatus(401)->assertExactJson(['message' => 'unauthenticated']);
});

it('sin usuario, un create sobre una entidad publicWritable se aplica', function () {
    $this->sincronizar([self::mutacion(34, 'FichaComercio', 'create', 1, self::ficha())])
        ->assertOk()
        ->assertExactJson(['results' => [['mutation_id' => self::uuid(34), 'status' => 'applied', 'server_version' => 1, 'errors' => []]]]);

    expect(DB::table('ficha_comercio')->count())->toBe(1)
        ->and(DB::table('hefesto_sync_mutations')->value('user_id'))->toBeNull();
});

it('step-up con el gate por defecto: rejected step_up_required', function () {
    $this->actingAs($this->usuario())->sincronizar([self::mutacion(40, 'RemateCierre', 'create', 1, self::remate())])
        ->assertOk()
        ->assertExactJson(['results' => [['mutation_id' => self::uuid(40), 'status' => 'rejected', 'server_version' => null,
            'errors' => [['field' => '', 'rule' => 'step_up_required']]]]]);

    expect(DB::table('remate_cierre')->count())->toBe(0);
});

it('step-up con un gate que aprueba: applied', function () {
    app()->instance(StepUpMfaGate::class, new GateFalso(true));

    $this->actingAs($this->usuario())->sincronizar([self::mutacion(41, 'RemateCierre', 'create', 1, self::remate())])
        ->assertOk()
        ->assertExactJson(['results' => [['mutation_id' => self::uuid(41), 'status' => 'applied', 'server_version' => 1, 'errors' => []]]]);
});

it('resuelve el usuario con el guard configurado', function () {
    config(['hefesto-sync.guard' => 'otro', 'auth.guards.otro' => ['driver' => 'session', 'provider' => 'users']]);

    // Autenticado en el guard por omisión, pero el endpoint mira el guard `otro`: no hay usuario.
    $this->actingAs($this->usuario())->sincronizar([self::mutacion(42, 'RemateAbierto', 'create', 1, self::remate())])->assertStatus(401);

    $this->actingAs($this->usuario(), 'otro')->sincronizar([self::mutacion(42, 'RemateAbierto', 'create', 1, self::remate())])
        ->assertOk()->assertJsonPath('results.0.status', 'applied');
});

// ---------------------------------------------------------------- topes y forma del cuerpo

it('un lote de más de 500 mutaciones responde 413 y no procesa ninguna', function () {
    $lote = [];
    for ($i = 1; $i <= 501; $i++) {
        $lote[] = self::mutacion($i, 'FichaComercio', 'create', $i, self::ficha());
    }

    $this->actingAs($this->usuario())->sincronizar($lote)->assertStatus(413)->assertExactJson(['message' => 'batch_too_large']);

    expect(DB::table('ficha_comercio')->count())->toBe(0)
        ->and(DB::table('hefesto_sync_mutations')->count())->toBe(0);
});

it('un lote de exactamente 500 mutaciones se procesa', function () {
    $lote = [];
    for ($i = 1; $i <= 500; $i++) {
        $lote[] = self::mutacion($i, 'Usuario', 'create', $i, []);
    }

    $respuesta = $this->actingAs($this->usuario())->sincronizar($lote)->assertOk();

    expect($respuesta->json('results'))->toHaveCount(500)
        ->and($respuesta->json('results.499.mutation_id'))->toBe(self::uuid(500));
});

it('el tope configurable solo puede bajar el máximo, nunca subirlo sobre 500', function (mixed $configurado, int $enviadas, int $estado) {
    config(['hefesto-sync.max_mutations' => $configurado]);
    $lote = [];
    for ($i = 1; $i <= $enviadas; $i++) {
        $lote[] = self::mutacion($i, 'Usuario', 'create', $i, []);
    }

    $this->actingAs($this->usuario())->sincronizar($lote)->assertStatus($estado);
})->with([
    'tope 2, llegan 2' => [2, 2, 200],
    'tope 2, llegan 3' => [2, 3, 413],
    'tope 9999, llegan 501' => [9999, 501, 413],
    'tope 0 se ignora: vale 500' => [0, 501, 413],
    'tope no entero se ignora: vale 500' => ['muchas', 501, 413],
]);

it('un cuerpo más grande que max_body_bytes responde 413 sin procesar', function () {
    config(['hefesto-sync.max_body_bytes' => 300]);

    $this->actingAs($this->usuario())
        ->sincronizar([self::mutacion(50, 'RemateAbierto', 'create', 1, self::remate(['titulo' => str_repeat('a', 120)]))])
        ->assertStatus(413)->assertExactJson(['message' => 'body_too_large']);

    expect(DB::table('remate_cierre')->count())->toBe(0);
});

it('un cuerpo que no es {"mutations": [...]} responde 422', function (string $cuerpo) {
    $this->actingAs($this->usuario())
        ->call('POST', '/api/v1/sync/batch', [], [], [], ['CONTENT_TYPE' => 'application/json', 'HTTP_ACCEPT' => 'application/json'], $cuerpo)
        ->assertStatus(422)->assertExactJson(['message' => 'invalid_batch']);
})->with([
    'vacío' => [''],
    'no es JSON' => ['mutations=1'],
    'JSON truncado' => ['{"mutations":['],
    'sin la clave' => ['{"otra":[]}'],
    'mutations objeto' => ['{"mutations":{"a":{"mutation_id":"x"}}}'],
    'mutations cadena' => ['{"mutations":"todas"}'],
    'mutations null' => ['{"mutations":null}'],
    'raíz lista' => ['[{"mutation_id":"x"}]'],
    'raíz escalar' => ['7'],
]);

it('un lote vacío responde 200 con results vacío, aun sin usuario', function () {
    $this->sincronizar([])->assertOk()->assertExactJson(['results' => []]);
});

// ---------------------------------------------------------------- confidencialidad

it('un campo encrypt nunca vuelve en la respuesta, ni al aplicar ni al fallar la validación', function () {
    $respuesta = $this->sincronizar([
        self::mutacion(60, 'FichaComercio', 'create', 1, self::ficha(['contacto_nombre' => 'Juana Pérez Reservada'])),
        self::mutacion(61, 'FichaComercio', 'create', 2, self::ficha(['contacto_nombre' => str_repeat('Ñ', 81), 'rut' => '1-1'])),
    ]);

    $respuesta->assertOk()->assertExactJson(['results' => [
        ['mutation_id' => self::uuid(60), 'status' => 'applied', 'server_version' => 1, 'errors' => []],
        ['mutation_id' => self::uuid(61), 'status' => 'rejected', 'server_version' => null,
            'errors' => [['field' => 'rut', 'rule' => 'rut_mod11'], ['field' => 'contacto_nombre', 'rule' => 'max_length']]],
    ]]);
    expect($respuesta->getContent())->not->toContain('Juana')
        ->and($respuesta->getContent())->not->toContain('contacto_nombre":"')
        ->and(json_decode((string) $respuesta->getContent(), true)['results'][0])->toHaveKeys(['mutation_id', 'status', 'server_version', 'errors'])
        ->and(array_keys(json_decode((string) $respuesta->getContent(), true)['results'][0]))->toHaveCount(4);
});

// ---------------------------------------------------------------- registro de la ruta (opt-in)

it('registra una sola ruta POST fija, con nombre, sin throttle si la configuración lo apaga', function () {
    $ruta = Route::getRoutes()->getByName('hefesto.sync.batch');

    expect($ruta)->not->toBeNull()
        ->and($ruta->uri())->toBe('api/v1/sync/batch')
        ->and($ruta->methods())->toBe(['POST'])
        ->and($ruta->getActionName())->toBe(SyncBatchController::class)
        ->and($ruta->gatherMiddleware())->toBe([])
        ->and(SyncRoutes::URI)->toBe('api/v1/sync/batch');

    $this->getJson('/api/v1/sync/batch')->assertStatus(405);
});

it('register() arma el middleware desde la configuración: grupo de la app más throttle propio', function () {
    config(['hefesto-sync.middleware' => ['api', 'auth:sanctum', 15], 'hefesto-sync.throttle' => ['max_attempts' => 30, 'decay_minutes' => 2]]);

    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum', ThrottleRequests::class.':30,2,hefesto-sync']);

    config(['hefesto-sync.throttle' => ['max_attempts' => 'muchos']]);

    expect(SyncRoutes::register()->gatherMiddleware())->toBe(['api', 'auth:sanctum', ThrottleRequests::class.':60,1,hefesto-sync']);
});

it('el provider solo no registra la ruta: sin SyncRoutes::register() el endpoint no existe', function () {
    $app = Application::create(options: ['extra' => ['providers' => [NucleoServiceProvider::class]]]);

    expect($app->getProviders(NucleoServiceProvider::class))->toHaveCount(1)
        ->and($app->make('config')->get('hefesto-sync.max_mutations'))->toBe(500)
        ->and($app->make('router')->getRoutes()->getByName('hefesto.sync.batch'))->toBeNull()
        ->and(collect($app->make('router')->getRoutes()->getRoutes())->filter(fn ($r) => str_contains($r->uri(), 'sync'))->all())->toBe([]);
});
```

**`packages/hefesto-php/tests/Declarativo/Sync/SyncThrottleTest.php`**

```php
<?php

declare(strict_types=1);

use Hefesto\Php\Tests\Declarativo\Sync\SyncThrottleTestCase;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;

uses(SyncThrottleTestCase::class);

it('con throttle configurado la ruta lleva su limitador y la tercera petición del minuto es 429', function () {
    expect(Route::getRoutes()->getByName('hefesto.sync.batch')?->gatherMiddleware())->toBe([ThrottleRequests::class.':2,1,hefesto-sync']);

    $this->actingAs($this->usuario())->sincronizar([self::mutacion(1, 'RemateAbierto', 'create', 1, self::remate())])->assertOk();
    $this->actingAs($this->usuario())->sincronizar([self::mutacion(2, 'RemateAbierto', 'create', 2, self::remate())])->assertOk();
    $this->actingAs($this->usuario())->sincronizar([self::mutacion(3, 'RemateAbierto', 'create', 3, self::remate())])->assertStatus(429);

    expect(DB::table('remate_cierre')->count())->toBe(2);
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync 4 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncHttpTest.php tests/Declarativo/Sync/SyncThrottleTest.php'
```

Salida esperada: falla (`SyncRoutes` y `SyncBatchController` no existen); `--rojo` devuelve 0.

**Paso 3 — implementación de referencia (validada; transcribir).**

**`packages/hefesto-php/src/Declarativo/Sync/SyncBatchController.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Illuminate\Contracts\Auth\Factory as AuthFactory;
use Illuminate\Contracts\Config\Repository;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

/** `POST /api/v1/sync/batch` (spec §5). Los topes se aplican antes de mirar una sola mutación. */
final class SyncBatchController
{
    public const int HARD_MAX_MUTATIONS = 500;

    public function __construct(
        private readonly SyncBatchProcessor $processor,
        private readonly Repository $config,
        private readonly AuthFactory $auth,
    ) {}

    public function __invoke(Request $request): JsonResponse
    {
        $maxBytes = $this->config->get('hefesto-sync.max_body_bytes');
        if (strlen($request->getContent()) > (is_int($maxBytes) && $maxBytes > 0 ? $maxBytes : 2097152)) {
            return new JsonResponse(['message' => 'body_too_large'], 413);
        }

        $body = json_decode($request->getContent(), true);
        $mutations = is_array($body) ? ($body['mutations'] ?? null) : null;
        if (! is_array($mutations) || ! array_is_list($mutations)) {
            return new JsonResponse(['message' => 'invalid_batch'], 422);
        }

        $max = $this->config->get('hefesto-sync.max_mutations');
        if (count($mutations) > min(self::HARD_MAX_MUTATIONS, is_int($max) && $max > 0 ? $max : self::HARD_MAX_MUTATIONS)) {
            return new JsonResponse(['message' => 'batch_too_large'], 413);
        }

        $guard = $this->config->get('hefesto-sync.guard');
        $user = $this->auth->guard(is_string($guard) ? $guard : null)->user();
        if ($user === null && $this->processor->requiresAuthentication($mutations)) {
            return new JsonResponse(['message' => 'unauthenticated'], 401);
        }

        $results = $this->processor->process($mutations, $user, gmdate('Y-m-d\TH:i:s\Z'));

        return new JsonResponse(['results' => array_map(static fn (MutationResult $r): array => $r->toArray(), $results)]);
    }
}
```

**`packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php`**

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Routing\Route;
use Illuminate\Support\Facades\Route as Router;

/**
 * Registro explícito (opt-in) de la ruta de sincronización. El paquete nunca la registra solo:
 * la aplicación llama `SyncRoutes::register()` desde su provider o su archivo de rutas raíz.
 */
final class SyncRoutes
{
    /** Ruta fija: es la que el cliente (`SYNC_PATH` en hefesto-mobile-ui) resuelve contra su propio origen. */
    public const string URI = 'api/v1/sync/batch';

    public const string NAME = 'hefesto.sync.batch';

    public static function register(): Route
    {
        $middleware = config('hefesto-sync.middleware', ['api']);
        $middleware = is_array($middleware) ? array_values(array_filter($middleware, is_string(...))) : ['api'];

        $throttle = config('hefesto-sync.throttle');
        if (is_array($throttle)) {
            $max = $throttle['max_attempts'] ?? null;
            $decay = $throttle['decay_minutes'] ?? null;
            $middleware[] = ThrottleRequests::with(is_int($max) && $max > 0 ? $max : 60, is_int($decay) && $decay > 0 ? $decay : 1, 'hefesto-sync');
        }

        return Router::post(self::URI, SyncBatchController::class)->middleware($middleware)->name(self::NAME);
    }
}
```

**Paso 4 — verde.**

```bash
bash $S/verificar.sh md-sync 4 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncHttpTest.php tests/Declarativo/Sync/SyncThrottleTest.php'
```

Salida esperada: `Tests:    35 passed` (34 de `SyncHttpTest` + 1 de `SyncThrottleTest`), código 0.

**Criterios de aceptación:** los 35 tests en verde sin editarlos. En particular: sin `SyncRoutes::register()` la ruta
no existe aunque el provider esté cargado; 501 mutaciones → 413 y nada procesado, 500 → 200; `max_mutations` solo puede
bajar el tope; sin usuario un lote con una entidad privada, desconocida o con `update`/`delete` → 401 y **ninguna**
mutación aplicada (tampoco las públicas del mismo lote); la respuesta de cada resultado tiene exactamente las cuatro
claves del contrato y nunca el valor de un campo `encrypt`; la tercera petición del minuto con throttle 2 → 429.

**Commit:**

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync
git add -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/tests/Declarativo/Sync
git commit --only -m "feat(sync): endpoint POST api/v1/sync/batch opt-in con topes, 401 y throttle" -- packages/hefesto-php/src/Declarativo/Sync packages/hefesto-php/tests/Declarativo/Sync
```

## Tarea 5: README (sección Sync) y verificación final del paquete

**Archivo nuevo:** `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php`

**Archivo que se modifica:** `packages/hefesto-php/README.md` — insertar la sección `## Sync` **justo antes** de
`## Pruebas` (hoy en la línea 146), sin tocar el resto del archivo.

**Paso 1 — test primero (copiar tal cual).**

**`packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php`**

```php
<?php

declare(strict_types=1);

it('el README documenta el servidor de sync', function () {
    $readme = (string) file_get_contents(dirname(__DIR__, 3).'/README.md');

    expect(substr_count($readme, "\n## Sync (`Hefesto\\Declarativo\\Sync`)\n"))->toBe(1);

    foreach (['POST /api/v1/sync/batch', 'SyncRoutes::register()', 'opt-in', 'hefesto-sync-config', 'hefesto-sync-migrations',
        'config/hefesto-sync.php', 'hefesto_sync_mutations', 'version_column', 'unknown_entity', 'invalid_mutation_id',
        'duplicate', 'mutation_id_reused', 'server_wins', 'last_write_wins', 'append_only', 'pull_only', 'sync_disabled',
        'step_up_required', 'StepUpMfaGate', 'DenyAllStepUpMfaGate', 'publicWritable', '401', 'require_policy', 'forbidden',
        'IDOR', 'max_mutations', 'max_body_bytes', '413', '422', 'throttle', 'encrypt', 'QueryException', 'transacción',
        'record_not_found', 'record_exists', 'laravel/framework', 'no está implementada'] as $esperado) {
        expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona {$esperado}");
    }
});
```

**Paso 2 — rojo.**

```bash
bash $S/verificar.sh md-sync 5 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php'
```

Salida esperada: falla (el README no tiene la sección); `--rojo` devuelve 0.

**Paso 3 — texto de la sección.** Copiar tal cual, con dos salvedades: en la primera línea el marcador `<H2>` se
reemplaza por `##` (queda la línea exacta que exige `ReadmeSyncTest`: dos almohadillas, un espacio y
``Sync (`Hefesto\Declarativo\Sync`)``), y entre el final de la sección y `## Pruebas` queda una línea en blanco.

`````markdown
<H2> Sync (`Hefesto\Declarativo\Sync`)

Servidor del contrato de sincronización offline de la spec §5: recibe los lotes del outbox de
`packages/hefesto-mobile-ui` en `POST /api/v1/sync/batch`. Solo cubre la subida (push); la descarga de cambios del
servidor al cliente no está implementada.

**Es opt-in.** El provider solo deja enlaces perezosos; la ruta existe cuando la aplicación la registra:

```php
// AppServiceProvider::boot() o un archivo de rutas cargado SIN prefijo (la URI ya trae `api/v1`).
\Hefesto\Declarativo\Sync\SyncRoutes::register();
```

```bash
php artisan vendor:publish --tag=hefesto-sync-config
php artisan vendor:publish --tag=hefesto-sync-migrations && php artisan migrate
```

**Entidades.** `config/hefesto-sync.php` lista lo único que se puede escribir. La entidad se nombra por el `entity`
del manifiesto (lo que envía el cliente), nunca por clase ni tabla; una entidad sin registrar o con
`offline.enabled: false` responde `unknown_entity`.

```php
'entities' => [
    ['manifest' => base_path('schemas/modulos/remate_cierre.ui.schema.json'),
     'model' => App\Models\RemateCierre::class,
     'version_column' => 'version'],   // opcional; por omisión `version`
],
```

El modelo usa clave primaria UUID (`$incrementing = false`, `$keyType = 'string'`) y una columna entera de versión que
no es un campo del manifiesto. No necesita `$fillable`: el servidor escribe con `setAttribute` solo los campos del
manifiesto. La tabla `hefesto_sync_mutations` vive en la misma conexión que el modelo, y los global scopes del modelo
se respetan (un registro fuera del scope es `record_not_found`).

**Qué hace con cada mutación**, en este orden y cada una en su propia transacción (una que falla no tumba el lote):

| Paso | Resultado si falla |
|---|---|
| `mutation_id` UUIDv7 canónico en minúsculas | `rejected` `invalid_mutation_id` |
| entidad registrada y con `offline.enabled` | `rejected` `unknown_entity` |
| `op` ∈ create/update/delete, `record_id` UUIDv7, `base_version` entero ≥ 0 o null | `rejected` `invalid_op` / `invalid_record_id` / `invalid_base_version` |
| idempotencia: el `mutation_id` ya se aplicó | `duplicate` con la versión guardada, sin reaplicar (`mutation_id_reused` si es de otro usuario, registro u operación) |
| sin usuario solo pasa un `create` sobre una entidad `security.publicWritable` | `rejected` `unauthenticated` (el endpoint ya respondió 401 al lote) |
| `offline.sync` ∈ bidirectional/push_only | `rejected` `sync_disabled` (`pull_only`) |
| `conflictStrategy: append_only` solo admite `create` | `rejected` `append_only` |
| `security.stepUpMfa` → `StepUpMfaGate::passes($user, $op, $manifest)` | `rejected` `step_up_required` |
| `Validator` (create completo, update `partial`, delete sin payload) | `rejected` con los pares `(field, rule)` del contrato |
| el registro existe (update/delete) o no existe (create) | `rejected` `record_not_found` / `record_exists` |
| policy de Laravel del modelo (`create`, `update`, `delete`) | `rejected` `forbidden` |
| `server_wins` y `base_version` ≠ versión actual | `conflict` con la versión actual, sin aplicar |

`last_write_wins` aplica sin mirar `base_version`. Aplicada, la versión sube en 1 (`create` parte en 1; `delete`
devuelve `server_version: null`). Los errores que no son de un campo llevan `field: ""`, igual que `step_up_required`
en el cliente.

**Idempotencia.** Solo `applied` es terminal. El cliente retira del outbox una mutación `duplicate`, así que un rechazo
o un conflicto guardados **no** se devuelven como `duplicate`: se reevalúan cuando el cliente reintenta (por ejemplo,
después de completar el step-up). El libro guarda el sobre y el resultado, nunca el payload.

**Seguridad (falla cerrado).**

- Sin usuario, un lote con cualquier cosa que no sea un `create` público responde **401 entero** y no aplica nada: el
  cliente lo trata como fallo transitorio y reintenta tras iniciar sesión. El guard se elige con `hefesto-sync.guard`.
- `require_policy` (por omisión `true`): un modelo **sin policy** no se escribe (`forbidden`), salvo el `create` de una
  entidad `publicWritable`. Sin policy no hay control de propiedad del registro (IDOR); ponerlo en `false` es una
  decisión explícita de la aplicación.
- `stepUpMfa` usa el contrato `StepUpMfaGate`: con `DenyAllStepUpMfaGate` (el enlace por defecto) toda escritura de esa
  entidad queda en `step_up_required`.
- Topes antes de mirar una mutación: cuerpo ≤ `max_body_bytes` (2 MiB) → 413 `body_too_large`; lote ≤
  `max_mutations` (nunca más de 500) → 413 `batch_too_large`; cuerpo que no es `{"mutations": [...]}` → 422
  `invalid_batch`. `throttle` (60 por minuto) va como middleware de la ruta y cuenta por usuario o, sin usuario, por
  IP: detrás de un proxy o túnel hay que configurar `TrustProxies`, o todos los clientes comparten un solo cupo.
- La respuesta y el log solo llevan `mutation_id`, entidad, operación, estado, versión y pares `(field, rule)`. Los
  valores del payload —incluidos los campos `encrypt`— no vuelven ni se registran; de una excepción se anota la clase,
  nunca el mensaje (el de una `QueryException` trae los valores enlazados).

En `composer.json`, `laravel/framework` va en `suggest`: `Hefesto\Declarativo\Sync` necesita rutas, Eloquent y Gate, y
el resto del núcleo no.
`````

**Paso 4 — verde de la tarea.**

```bash
bash $S/verificar.sh md-sync 5 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php tests/Declarativo/ReadmeDeclarativoTest.php tests/ParidadCompletaTest.php'
```

Salida esperada: todo en verde, código 0 (el test nuevo más los dos archivos que ya leían el README).

**Commit:**

```bash
cd /home/cesar/ai-worktrees/hefesto-md-sync
git add -- packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php
git commit --only -m "docs(sync): sección Sync del README de hefesto/php" -- packages/hefesto-php/README.md packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php
```

**Paso 5 — verificación final (las cinco, cada una con su entrada `final`; todas deben salir 0).**

```bash
bash $S/verificar.sh md-sync final 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'
bash $S/verificar.sh md-sync final 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh md-sync final 'cd packages/hefesto-php && vendor/bin/pint --test'
bash $S/verificar.sh md-sync final 'red-team-fuzzer .'
bash $S/verificar.sh md-sync final 'universal-pattern-detector --with-semgrep .'
```

Salidas esperadas:

- Pest: `Tests:    1110 passed` (938 de la línea base + 172 nuevos), código 0. Si la línea base medida en la Tarea 1
  fue otra, el total esperado es esa línea base + 172.
- PHPStan (nivel 8, `phpstan.neon` del paquete: `src`, `config`, `database` y los fixtures de Filament):
  `[OK] No errors`, código 0. Prohibido `@phpstan-ignore`, baseline, `assert()` o `@var` en línea para callar un error.
- Pint: `{"tool":"pint","result":"passed"}`, código 0. Si marca un archivo, correr `vendor/bin/pint <archivo>` (solo
  formato) y volver a correr los tests de ese archivo.
- `red-team-fuzzer .`: código 0 (sin hallazgos ALTOS). Los avisos MEDIO `ENV_FUERA_DE_CONFIG` sobre `config/nucleo.php`
  y sobre la línea del test que busca la cadena `env(` ya existían o son falsos positivos, y no cambian el código.
- `universal-pattern-detector --with-semgrep .`: código 0. Los dos BAJO descritos en «Patrones de diseño» son esperados.

Si cualquiera sale distinto de 0, se corrige la causa en el código (nunca en los tests ni en la configuración de la
herramienta) y se repiten **las cinco**; el arreglo va en un commit propio con `git commit --only -- <rutas>`.

**Criterios de aceptación de cierre:** las cinco verificaciones `final` con `exit=0` en `verificacion.txt`; cinco
commits locales en `feature/md-sync` (uno por tarea), con mensajes en español y sin ninguna atribución a IA; `git
status --short` sin restos fuera de `packages/hefesto-php/` (el `composer.lock` y `vendor/` están ignorados); ningún
archivo de `~/.claude/skills/` tocado.

## Fuera de alcance

- **Pull / descarga de cambios del servidor al cliente** (deltas, cursores, `offline.ttlSeconds`, `cacheLimit`). Este
  plan solo cubre la subida del outbox.
- La app Tauri y cualquier cambio en `packages/hefesto-mobile-ui`, `packages/hefesto-astro-ui`, `core-rs/`, `data-py/`
  o los manifiestos de `schemas/modulos/`. En particular **no** se corrige en el cliente que una actualización hecha
  offline sobre un registro recién creado viaja con `base_version: null` (con `server_wins` el servidor la marca
  `conflict`): queda anotado como riesgo para el carril del cliente.
- `hefesto/laravel-mfa` real: el step-up se prueba con `DenyAllStepUpMfaGate` y un gate falso.
- Registrar la ruta, publicar la config o correr la migración en la app raíz del scaffold o en cualquier sistema
  (la app raíz no puede depender de `hefesto/php`).
- Cast de cifrado de los campos `encrypt` en el modelo (`EncryptedSeguro` vive en `hefesto/laravel-shared`): lo define
  el modelo de cada sistema.
- Prueba de concurrencia real sobre MariaDB (dos peticiones simultáneas con el mismo `mutation_id`, `lockForUpdate`):
  SQLite en memoria no la reproduce; el código la cubre con el índice único y el bloqueo, pero no hay test.
- Poda o retención de `hefesto_sync_mutations`.
- CI remoto, `push`, PR, merge y cualquier cambio en `.github/`.
- Agregar Larastan u otras dependencias al paquete; cambiar `require` o `require-dev` de `composer.json`.

PLAN_LISTO
