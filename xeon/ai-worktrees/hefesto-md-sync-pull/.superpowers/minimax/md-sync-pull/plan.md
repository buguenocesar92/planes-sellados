# Plan md-sync-pull — descarga de cambios (pull) del servidor de sync

Repo `hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-md-sync-pull`, rama `feature/md-sync-pull` (base
`f26ceb4`). `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los `verificar.sh` se corren desde la
raíz del worktree. Un commit local por tarea con `git commit --only -- <rutas>` (mensaje en español). Sin push, sin
PR, sin CI. Los tests de cada tarea se escriben PRIMERO, tal cual están acá, y se corre el rojo antes de implementar.

## Diagnóstico

Servidor (`packages/hefesto-php`):

- `src/Declarativo/Sync/SyncRoutes.php:22-33`: `register()` solo registra `POST api/v1/sync/batch` con el
  middleware de `hefesto-sync.middleware` y el limitador `hefesto-sync` (`ThrottleRequests::using(SyncThrottle::NAME)`).
  No hay ruta de descarga.
- `src/Declarativo/Sync/SyncEntityRegistry.php:20-56`: `fromConfig()` lee `manifest`, `model`, `version_column`; no
  hay forma de declarar si una entidad se puede descargar ni cómo se acota por dueño. `:68-73` `find()` es lo único.
- `src/Declarativo/Sync/SyncEntity.php:13-18`: `manifest`, `model`, `versionColumn`. Nada de pull.
- `src/Declarativo/Sync/SyncBatchProcessor.php:221-230`: `contractValue()` (modelo → tipo del contrato) es
  `private static`; la descarga lo necesita igual. `:233-239`: un `delete` hace `$record->delete()`: con `SoftDeletes`
  en el modelo queda `deleted_at` y Laravel sube `updated_at` (tombstone posible); sin `SoftDeletes` la fila
  desaparece y no hay nada que descargar.
- `src/Declarativo/Sync/SyncBatchController.php:48-49`: patrón para resolver el usuario con `hefesto-sync.guard`.
- `src/Core/NucleoServiceProvider.php:34-48`: el registro, el procesador y el limitador ya están enlazados; un
  controlador nuevo se resuelve por autowiring (como `SyncBatchController`).
- `config/hefesto-sync.php:7-23`: documenta solo la subida.
- `README.md:146-150` dice «la descarga de cambios del servidor al cliente no está implementada»;
  `tests/Declarativo/Sync/ReadmeSyncTest.php:13` exige ese texto.
- `tests/Declarativo/Sync/SyncTestCase.php:60-85`: las tablas de prueba no tienen `updated_at` ni dueño; `:93-107`
  `variante()` re-sella manifiestos; `:40-49` registra las variantes. `SyncHttpTestCase.php:13-27` registra la ruta.

Cliente (`packages/hefesto-mobile-ui`):

- `src/outbox/engine.ts:246-255` `writable()` rechaza `pull_only`; no hay método de lectura del servidor.
- `src/outbox/engine.ts:356-360` y `:394-406`: tras un `conflict` el cliente NO adopta la versión del servidor
  (correcto: no vio esos datos) y, con `server_wins`, retira la mutación (`return true`). Hoy nada vuelve a traer
  ese registro: queda con datos locales viejos y versión vieja para siempre (riesgo que dejó `md-cliente-version`).
- `src/outbox/engine.ts:57` `SYNC_PATH`; `src/manifest.ts:13` `SAFE_PATH = /^\/[A-Za-z0-9/_-]*$/` no admite `?`: la
  URL de descarga se arma con `new URL(resolveSameOrigin(PULL_PATH, origin))` y `searchParams`.
- `src/storage/types.ts:26-55` `StorageAdapter` (patrón Adapter ya existente) con `getServerVersion` /
  `putServerVersion`; no guarda cursores. Los registros leídos nunca siembran versión porque no hay lectura.
- `src/storage/indexeddb.ts:7` `DB_VERSION = 3`, `:11` `VERSIONS`, `:18` AAD por fila, `:139-171` versión sellada,
  `:183-190` creación de almacenes. `src/storage/schema-sync.ts:14-16,70-72` tablas internas de SQLite;
  `src/storage/tauri-sql.ts:13,133-165` versión sellada en SQLite.
- `tests/indexeddb.test.ts:58` fija la lista exacta de almacenes. `tests/exports.test.ts:6-12` fija la API pública.
- `README.md:82-93` y `:146-147` dicen que la descarga no es parte del paquete.
- `packages/hefesto-mobile-ui/node_modules` no existe en este worktree: antes de la Tarea 4 correr
  `cd packages/hefesto-mobile-ui && npm ci` (no instala nada nuevo: usa el lock existente).

**Decisiones de contrato (las fija este plan):**

1. Opt-in doble: `SyncRoutes::register(pull: true)` registra `GET api/v1/sync/pull` (nombre `hefesto.sync.pull`,
   mismo middleware y mismo limitador `hefesto-sync`, mismo cupo que el batch); y cada entidad descargable declara
   `'pull' => 'owned'|'shared'|'public'` en `hefesto-sync.entities`. Sin `pull`, la entidad responde `unknown_entity`.
   - `owned`: el modelo implementa `Hefesto\Declarativo\Contracts\SyncPullScope::applySyncPullScope(Builder, Authenticatable)`,
     que se aplica SIEMPRE antes del cursor. Más policy `viewAny` + `view` por fila.
   - `shared`: todo lo que la policy (`viewAny` + `view`) deja ver.
   - `public`: sin usuario y sin policy; el registro rechaza (al arrancar) un manifiesto con `security.pii` o algún
     campo `pii`.
   - Validación al arrancar (`SyncMisconfigured`): modo válido, `offline.sync` ∈ {pull_only, bidirectional}, modelo
     con timestamps, sin `security.encrypt` a nivel de entidad, `owned` ⇒ implementa `SyncPullScope`, `public` ⇒ sin pii.
2. Orden de decisión del endpoint: usuario (401 `unauthenticated` si no hay usuario y la entidad no es `public`,
   también para entidades desconocidas) → entidad (422 `unknown_entity`) → `limit` (422 `invalid_limit`; por omisión
   100, `^[1-9][0-9]{0,2}$` y ≤ 200) → policy `viewAny` (403 `forbidden`; sin policy y `require_policy` ≠ false
   también 403) → cursor (400 `invalid_cursor`).
3. Cursor: `base64url(json{v:1,e:entity,s:sujeto,u:updated_at,i:id}) . "." . base64url(HMAC-SHA256)` con clave
   derivada `hash_hmac('sha256', 'hefesto-sync-pull-cursor:v1', <app.key>, true)`; sujeto `user:<id>` o `anon`. Un
   cursor de otra entidad, otro usuario u otra clave es 400. Máximo 512 caracteres; `u`/`i` no vacíos y ≤ 128.
4. Orden `(updated_at, id)` ascendente, `limit + 1` filas para `has_more`. **Horizonte:** solo filas con
   `updated_at < inicio del segundo en curso`; lo escrito en el segundo en curso espera a la descarga siguiente (así
   una fila nueva con el mismo `updated_at` que el cursor y un id menor no queda saltada para siempre). Filas que la
   policy `view` niega se omiten, pero el cursor avanza sobre ellas. Sin filas, `next_cursor` devuelve el cursor
   recibido (o `null`).
5. Payload: solo campos del manifiesto, nunca los `encrypt`, con `ContractValue::of`. Tombstone si el modelo usa
   `SoftDeletes` (`withoutGlobalScope(SoftDeletingScope::class)`, `trashed()`): `payload: null, deleted: true`, con su
   versión. Sin `SoftDeletes` los borrados no se propagan (se documenta). Respuesta con `Cache-Control: no-store, private`.
6. Cliente: `engine.pull(entity)` para `pull_only`/`bidirectional`; pagina hasta `has_more=false` (máx. 50 páginas
   por llamada); por registro: si el registro tiene CUALQUIER mutación en el outbox (pending, rejected o conflict) no
   se toca ni su versión (va a `held`); si la versión guardada es mayor, no retrocede (`stale`); tombstone borra y
   olvida la versión; si no, escribe el registro (conservando los campos `encrypt` locales e ignorando claves fuera
   del manifiesto) y DESPUÉS `putServerVersion` (una caída entre ambos deja la versión vieja: la edición siguiente es
   `conflict`, falla cerrado). El cursor se persiste sellado por entidad al terminar cada página. Una página mal
   formada se descarta entera. Un 400 olvida el cursor.
7. Reconciliación tras `conflict`: el `case 'conflict'` de `apply()` olvida el cursor de esa entidad
   (`putPullCursor(entity, null)`); la descarga siguiente parte de cero, trae el registro del servidor y siembra su
   versión. Con `server_wins` (la mutación ya se retiró) el registro queda con los datos y la versión del servidor y la
   edición siguiente se aplica.

## Patrones de diseño (Refactoring Guru)

**No.** La descarga agrega un endpoint con el mismo esqueleto que `SyncBatchController`, un objeto valor
(`PullCursor`) y dos métodos más al Adapter que ya existe (`StorageAdapter`, `src/storage/types.ts:22-25`). Los tres
modos (`owned`/`shared`/`public`) son dos condiciones en un solo método: un Strategy agregaría tres clases para dos
`if`. La paginación es un bucle dentro de `runPull`: un Iterator no le da nada a un único consumidor.

## Tarea 1: contrato de descarga en el registro, cursor firmado y ContractValue

**Modelo constructor sugerido: sonnet.**

Archivos:

- Crear `packages/hefesto-php/src/Declarativo/Contracts/SyncPullScope.php`
- Crear `packages/hefesto-php/src/Declarativo/Sync/PullCursor.php`
- Crear `packages/hefesto-php/src/Declarativo/Sync/ContractValue.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncEntity.php`, `SyncEntityRegistry.php`,
  `SyncBatchProcessor.php`, `packages/hefesto-php/config/hefesto-sync.php`
- Crear fixtures `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RematePull.php`, `RematePullCompartido.php`,
  `RematePullPolicy.php`
- Crear tests `packages/hefesto-php/tests/Declarativo/Sync/PullCursorTest.php`, `SyncPullConfigTest.php`

Firmas y fragmentos exactos:

```php
// src/Declarativo/Contracts/SyncPullScope.php
namespace Hefesto\Declarativo\Contracts;

use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

/** Modelo descargable con `'pull' => 'owned'`: acota la consulta a lo que es de `$user`. Se aplica antes del cursor. */
interface SyncPullScope
{
    /** @param Builder<Model> $query */
    public function applySyncPullScope(Builder $query, Authenticatable $user): void;
}
```

```php
// src/Declarativo/Sync/SyncEntity.php (reemplaza la clase; el 4º parámetro tiene default: nada más cambia de firma)
final readonly class SyncEntity
{
    public const string PULL_OWNED = 'owned';
    public const string PULL_SHARED = 'shared';
    public const string PULL_PUBLIC = 'public';
    public const array PULL_MODES = [self::PULL_OWNED, self::PULL_SHARED, self::PULL_PUBLIC];

    /** @param class-string<Model> $model */
    public function __construct(
        public Manifest $manifest,
        public string $model,
        public string $versionColumn,
        public ?string $pull = null,
    ) {}
    // newModel() igual que hoy
}
```

En `SyncEntityRegistry::fromConfig()`: leer `$pull = is_array($entry) ? ($entry['pull'] ?? null) : null;`, y DESPUÉS
del chequeo de columnas reservadas (`:46-51`) llamar `$mode = self::pullMode($i, $pull, $manifest, $instance);` y
construir `new SyncEntity($manifest, $model, $versionColumn, $mode)`. Método nuevo (mensajes exactos, en este orden):

```php
    /** @return 'owned'|'shared'|'public'|null */
    private static function pullMode(int|string $i, mixed $pull, Manifest $manifest, Model $instance): ?string
    {
        if ($pull === null) {
            return null;
        }
        $at = "hefesto-sync.entities[{$i}].pull";
        if (! is_string($pull) || ! in_array($pull, SyncEntity::PULL_MODES, true)) {
            throw new SyncMisconfigured("{$at} debe ser owned, shared o public");
        }
        if (! in_array($manifest->offline->sync, ['pull_only', 'bidirectional'], true)) {
            throw new SyncMisconfigured("{$at} requiere offline.sync pull_only o bidirectional");
        }
        if (! $instance->usesTimestamps()) {
            throw new SyncMisconfigured("{$at} requiere que el modelo use timestamps (updated_at)");
        }
        if ($manifest->security->encrypt) {
            throw new SyncMisconfigured("{$at} no admite una entidad con security.encrypt");
        }
        if ($pull === SyncEntity::PULL_OWNED && ! $instance instanceof SyncPullScope) {
            throw new SyncMisconfigured("{$at} owned requiere que el modelo implemente SyncPullScope");
        }
        if ($pull === SyncEntity::PULL_PUBLIC
            && ($manifest->security->pii || array_filter($manifest->fields, static fn (Field $f): bool => $f->pii) !== [])) {
            throw new SyncMisconfigured("{$at} public no admite campos pii");
        }

        return $pull;
    }

    /** null si no está registrada, no es offline o no declara `pull`: para el cliente, `unknown_entity`. */
    public function findPullable(string $entity): ?SyncEntity
    {
        $found = $this->find($entity);

        return $found?->pull !== null ? $found : null;
    }
```

`ContractValue` (mueve el `match` de `SyncBatchProcessor::contractValue`, `:221-230`, sin cambiarlo):

```php
namespace Hefesto\Declarativo\Sync;

/** Lleva un valor leído del modelo al tipo del contrato: Eloquent y el driver no siempre devuelven el tipo JSON. */
final class ContractValue
{
    public static function of(DataType $type, mixed $value): mixed { /* el mismo match de hoy */ }
}
```

En `SyncBatchProcessor`: `:211` pasa a `ContractValue::of($field->dataType, $record->getAttribute($field->name))`, se
borra el método privado `contractValue` y el `use DateTimeInterface;` si queda sin uso.

`PullCursor` (completo; es la pieza de seguridad):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use JsonException;

/**
 * Posición de la descarga: la última fila entregada, por (updated_at, id). Viaja firmada con HMAC-SHA256 y atada a la
 * entidad y al sujeto (`user:<id>` o `anon`): el cliente no la puede mover ni reutilizar en otra entidad o usuario.
 */
final readonly class PullCursor
{
    public const int MAX_LENGTH = 512;

    private const int MAX_PART = 128;

    public function __construct(public string $updatedAt, public string $id) {}

    public function encode(string $entity, string $subject, string $key): string
    {
        $body = self::b64((string) json_encode(
            ['v' => 1, 'e' => $entity, 's' => $subject, 'u' => $this->updatedAt, 'i' => $this->id],
            JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE,
        ));

        return $body.'.'.self::b64(self::mac($body, $key));
    }

    public static function decode(string $token, string $entity, string $subject, string $key): ?self
    {
        if (strlen($token) > self::MAX_LENGTH || preg_match('/\A[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\z/D', $token) !== 1) {
            return null;
        }
        [$body, $mac] = explode('.', $token, 2);
        $given = self::unb64($mac);
        if ($given === null || ! hash_equals(self::mac($body, $key), $given)) {
            return null;
        }
        $json = self::unb64($body);
        try {
            $data = $json === null ? null : json_decode($json, true, 4, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            return null;
        }
        if (! is_array($data) || ($data['v'] ?? null) !== 1 || ($data['e'] ?? null) !== $entity || ($data['s'] ?? null) !== $subject) {
            return null;
        }
        $u = $data['u'] ?? null;
        $i = $data['i'] ?? null;
        if (! is_string($u) || ! is_string($i) || $u === '' || $i === '' || strlen($u) > self::MAX_PART || strlen($i) > self::MAX_PART) {
            return null;
        }

        return new self($u, $i);
    }

    /** Clave de firma desde `app.key` (acepta `base64:`). Sin clave usable, falla cerrado. */
    public static function keyFrom(mixed $appKey): string
    {
        if (is_string($appKey) && str_starts_with($appKey, 'base64:')) {
            $appKey = base64_decode(substr($appKey, 7), true);
        }
        if (! is_string($appKey) || $appKey === '') {
            throw new SyncMisconfigured('la descarga de sync necesita app.key');
        }

        return $appKey;
    }

    private static function mac(string $body, string $key): string
    {
        // Clave derivada: la APP_KEY nunca firma directo algo que viaja al cliente.
        return hash_hmac('sha256', $body, hash_hmac('sha256', 'hefesto-sync-pull-cursor:v1', $key, true), true);
    }

    private static function b64(string $raw): string
    {
        return rtrim(strtr(base64_encode($raw), '+/', '-_'), '=');
    }

    private static function unb64(string $text): ?string
    {
        $raw = base64_decode(strtr($text, '-_', '+/'), true);

        return $raw === false ? null : $raw;
    }
}
```

`config/hefesto-sync.php`: agregar al bloque de comentario de `entities` (después del ejemplo, antes de «El modelo usa
clave primaria UUID…»):

```
    | Descarga (opt-in con SyncRoutes::register(pull: true)): la entrada suma
    | 'pull' => 'owned' | 'shared' | 'public'. owned = el modelo implementa
    | Hefesto\Declarativo\Contracts\SyncPullScope (solo lo del usuario);
    | shared = todo lo que la policy (viewAny/view) deja ver; public = sin
    | usuario ni policy, solo manifiestos sin campos pii. Sin 'pull' la
    | entidad no se descarga. Requiere timestamps (updated_at) y
    | offline.sync pull_only o bidirectional.
```

Fixtures (completos):

```php
<?php
// tests/Declarativo/Sync/Fixtures/RematePull.php
declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Hefesto\Declarativo\Contracts\SyncPullScope;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

/** Modelo de prueba de la descarga: timestamps, soft deletes y dueño en `owner_id`. */
final class RematePull extends Model implements SyncPullScope
{
    use SoftDeletes;

    public $incrementing = false;

    protected $table = 'remate_pull';

    protected $keyType = 'string';

    protected $guarded = ['*'];

    public function applySyncPullScope(Builder $query, Authenticatable $user): void
    {
        $query->where('owner_id', $user->getAuthIdentifier());
    }

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['coordenadas' => 'array', 'version' => 'integer', 'descuento_pct' => 'integer', 'ticket_estimado_clp' => 'integer',
            'es_admin' => 'boolean', 'owner_id' => 'integer'];
    }
}
```

```php
<?php
// tests/Declarativo/Sync/Fixtures/RematePullCompartido.php
declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Database\Eloquent\Model;

/** La misma tabla que RematePull, sin dueño, sin soft deletes y SIN policy registrada. */
final class RematePullCompartido extends Model
{
    public $incrementing = false;

    protected $table = 'remate_pull';

    protected $keyType = 'string';

    protected $guarded = ['*'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return ['coordenadas' => 'array', 'version' => 'integer', 'descuento_pct' => 'integer', 'ticket_estimado_clp' => 'integer',
            'es_admin' => 'boolean', 'owner_id' => 'integer'];
    }
}
```

```php
<?php
// tests/Declarativo/Sync/Fixtures/RematePullPolicy.php
declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Contracts\Auth\Authenticatable;

/** Lectura: los usuarios 7 y 8 listan; ningún título «Oculto…» se ve. */
final class RematePullPolicy
{
    public const array LECTORES = [7, 8];

    public function viewAny(Authenticatable $user): bool
    {
        return in_array($user->getAuthIdentifier(), self::LECTORES, true);
    }

    public function view(Authenticatable $user, RematePull $remate): bool
    {
        return $this->viewAny($user) && ! str_starts_with((string) $remate->getAttribute('titulo'), 'Oculto');
    }
}
```

Tests (escribir primero, completos):

```php
<?php
// tests/Declarativo/Sync/PullCursorTest.php
declare(strict_types=1);

use Hefesto\Declarativo\Sync\PullCursor;
use Hefesto\Declarativo\Sync\SyncMisconfigured;

it('codifica y decodifica la posición atada a entidad, sujeto y clave', function () {
    $c = new PullCursor('2026-11-27 10:00:00', '019ac1f0-0000-7000-8000-0000000007d1');
    $token = $c->encode('RemateSync', 'user:7', 'clave-secreta');

    expect($token)->toMatch('/\A[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+\z/')
        ->and(strlen($token))->toBeLessThanOrEqual(PullCursor::MAX_LENGTH)
        ->and(PullCursor::decode($token, 'RemateSync', 'user:7', 'clave-secreta'))->toEqual($c)
        ->and(PullCursor::decode($token, 'RemateSecreto', 'user:7', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'user:8', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'anon', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'user:7', 'otra-clave'))->toBeNull();
});

it('firma con una clave derivada, nunca con la clave directa, y no la deja en el token', function () {
    $token = (new PullCursor('u', 'i'))->encode('E', 's', 'clave');
    [$cuerpo, $firma] = explode('.', $token);
    $directa = rtrim(strtr(base64_encode(hash_hmac('sha256', $cuerpo, 'clave', true)), '+/', '-_'), '=');

    expect($firma)->not->toBe($directa)->and($token)->not->toContain('clave');
});

it('rechaza tokens adulterados, mal formados o bien firmados con contenido inválido', function () {
    $token = (new PullCursor('2026-11-27 10:00:00', 'abc'))->encode('E', 's', 'k');
    [$cuerpo, $firma] = explode('.', $token);
    $b64 = static fn (string $s): string => rtrim(strtr(base64_encode($s), '+/', '-_'), '=');
    $firmar = static fn (string $c): string => $b64(hash_hmac('sha256', $c, hash_hmac('sha256', 'hefesto-sync-pull-cursor:v1', 'k', true), true));
    $forjar = static function (array $d) use ($b64, $firmar): string {
        $c = $b64((string) json_encode($d));

        return $c.'.'.$firmar($c);
    };

    $malos = [
        ($cuerpo[0] === 'A' ? 'B' : 'A').substr($cuerpo, 1).'.'.$firma,
        $cuerpo.'.'.($firma[0] === 'A' ? 'B' : 'A').substr($firma, 1),
        $cuerpo, $cuerpo.'.', '.'.$firma, $cuerpo.'.'.$firma.'.x', 'a+b.c/d', '',
        str_repeat('A', PullCursor::MAX_LENGTH).'.'.$firma,
        $forjar(['v' => 2, 'e' => 'E', 's' => 's', 'u' => 'x', 'i' => 'y']),
        $forjar(['v' => 1, 'e' => 'E', 's' => 's', 'u' => '', 'i' => 'y']),
        $forjar(['v' => 1, 'e' => 'E', 's' => 's', 'u' => 'x', 'i' => 7]),
        $forjar(['v' => 1, 'e' => 'E', 's' => 's', 'u' => str_repeat('x', 129), 'i' => 'y']),
        $forjar(['v' => 1, 'e' => 'Otra', 's' => 's', 'u' => 'x', 'i' => 'y']),
        $b64('no es json').'.'.$firmar($b64('no es json')),
    ];
    foreach ($malos as $malo) {
        expect(PullCursor::decode($malo, 'E', 's', 'k'))->toBeNull();
    }

    expect(PullCursor::decode($forjar(['v' => 1, 'e' => 'E', 's' => 's', 'u' => 'x', 'i' => 'y']), 'E', 's', 'k'))
        ->toEqual(new PullCursor('x', 'y'));
});

it('saca la clave de app.key (también base64:) y falla cerrado sin ella', function () {
    expect(PullCursor::keyFrom('base64:'.base64_encode('abc')))->toBe('abc')
        ->and(PullCursor::keyFrom('texto-plano'))->toBe('texto-plano');

    foreach ([null, '', 'base64:', 'base64:@@@', 42] as $mala) {
        expect(fn () => PullCursor::keyFrom($mala))->toThrow(SyncMisconfigured::class);
    }
});
```

```php
<?php
// tests/Declarativo/Sync/SyncPullConfigTest.php
declare(strict_types=1);

use Hefesto\Declarativo\Sync\SyncEntityRegistry;
use Hefesto\Declarativo\Sync\SyncMisconfigured;
use Hefesto\Php\Tests\Declarativo\Sello;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RemateCierre;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePull;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePullCompartido;
use Hefesto\Php\Tests\Declarativo\Sync\SyncTestCase;

uses(SyncTestCase::class);

it('acepta pull owned, shared y public y solo esas se descargan', function () {
    $registro = SyncEntityRegistry::fromConfig([
        ['manifest' => Sello::ruta('remate_cierre'), 'model' => RematePull::class, 'pull' => 'owned'],
        ['manifest' => self::variante('remate_cierre', 'RemateComun', []), 'model' => RematePullCompartido::class, 'pull' => 'shared'],
        ['manifest' => self::variante('remate_cierre', 'RemateVitrina', []), 'model' => RematePullCompartido::class, 'pull' => 'public'],
        ['manifest' => self::variante('remate_cierre', 'RemateSoloSube', []), 'model' => RemateCierre::class],
        ['manifest' => self::variante('remate_cierre', 'RemateNulo', []), 'model' => RemateCierre::class, 'pull' => null],
    ]);

    expect($registro->findPullable('RemateCierre')?->pull)->toBe('owned')
        ->and($registro->findPullable('RemateComun')?->pull)->toBe('shared')
        ->and($registro->findPullable('RemateVitrina')?->pull)->toBe('public')
        ->and($registro->findPullable('RemateSoloSube'))->toBeNull()
        ->and($registro->find('RemateSoloSube')?->pull)->toBeNull()
        ->and($registro->findPullable('RemateNulo'))->toBeNull()
        ->and($registro->findPullable('NoExiste'))->toBeNull();
});

it('rechaza al arrancar una configuración de pull inválida, con el motivo', function () {
    $casos = [
        'debe ser owned, shared o public' => ['manifest' => Sello::ruta('remate_cierre'), 'model' => RematePull::class, 'pull' => 'todos'],
        'debe ser owned, shared o public ' => ['manifest' => Sello::ruta('remate_cierre'), 'model' => RematePull::class, 'pull' => 1],
        'requiere offline.sync pull_only o bidirectional' => ['manifest' => Sello::ruta('ficha_comercio'), 'model' => RematePullCompartido::class, 'pull' => 'shared'],
        'requiere que el modelo use timestamps' => ['manifest' => Sello::ruta('remate_cierre'), 'model' => RemateCierre::class, 'pull' => 'shared'],
        'no admite una entidad con security.encrypt' => ['manifest' => self::variante('remate_cierre', 'RemateCifrado', ['"encrypt": false,' => '"encrypt": true,']),
            'model' => RematePull::class, 'pull' => 'owned'],
        'owned requiere que el modelo implemente SyncPullScope' => ['manifest' => Sello::ruta('remate_cierre'), 'model' => RematePullCompartido::class, 'pull' => 'owned'],
        'public no admite campos pii' => ['manifest' => self::variante('ficha_comercio', 'FichaVitrina', ['"sync": "push_only"' => '"sync": "pull_only"']),
            'model' => RematePullCompartido::class, 'pull' => 'public'],
    ];

    foreach ($casos as $mensaje => $entrada) {
        expect(fn () => SyncEntityRegistry::fromConfig([$entrada]))->toThrow(SyncMisconfigured::class, trim($mensaje));
    }
});
```

Verificación:

```bash
bash $S/verificar.sh md-sync-pull 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/PullCursorTest.php tests/Declarativo/Sync/SyncPullConfigTest.php'
```
Esperado: Pest falla (clases `PullCursor`/fixtures inexistentes, `findPullable` indefinido); `verificar.sh --rojo` sale 0.

```bash
bash $S/verificar.sh md-sync-pull 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'
```
Esperado: toda la carpeta `tests/Declarativo/Sync` en verde (las existentes del batch siguen pasando: prueba que
`ContractValue` no cambió el comportamiento), PHPStan `[OK] No errors`, Pint `passed`; salida 0.

Criterios: `SyncEntity` acepta 3 o 4 argumentos; ninguna entrada existente cambia de comportamiento; `contractValue`
ya no existe en `SyncBatchProcessor`; `grep -n "hefesto-sync-pull-cursor:v1" src/Declarativo/Sync/PullCursor.php` da
una línea.

## Tarea 2: `GET /api/v1/sync/pull` (controlador y ruta opt-in)

**Modelo constructor sugerido: sonnet.**

Archivos:

- Crear `packages/hefesto-php/src/Declarativo/Sync/SyncPullController.php`
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncRoutes.php`
- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncPullTestCase.php`, `SyncPullThrottleTestCase.php`,
  `SyncPullHttpTest.php`, `SyncPullThrottleTest.php`
- Modificar `packages/hefesto-php/tests/Declarativo/Sync/SyncHttpTest.php` (agregar UN test al final)

`SyncRoutes` (la ruta del batch y su retorno no cambian):

```php
    public const string PULL_URI = 'api/v1/sync/pull';

    public const string PULL_NAME = 'hefesto.sync.pull';

    /** `$pull`: registra además la descarga, con el mismo middleware y el mismo limitador (cupo compartido). */
    public static function register(bool $pull = false): Route
    {
        // ... $middleware igual que hoy ...
        if ($pull) {
            Router::get(self::PULL_URI, SyncPullController::class)->middleware($middleware)->name(self::PULL_NAME);
        }

        return Router::post(self::URI, SyncBatchController::class)->middleware($middleware)->name(self::NAME);
    }
```

`SyncPullController` (el flujo es exacto; el constructor puede ajustar anotaciones genéricas para PHPStan, no la lógica):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use Hefesto\Declarativo\Contracts\SyncPullScope;
use Illuminate\Contracts\Auth\Access\Gate;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Contracts\Auth\Factory as AuthFactory;
use Illuminate\Contracts\Config\Repository;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletingScope;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Date;
use stdClass;
use Throwable;

/** `GET /api/v1/sync/pull`: descarga paginada por (updated_at, id) con cursor firmado. Falla cerrado en cada paso. */
final class SyncPullController
{
    public const int DEFAULT_LIMIT = 100;

    public const int MAX_LIMIT = 200;

    public function __construct(
        private readonly SyncEntityRegistry $registry,
        private readonly Gate $gate,
        private readonly Repository $config,
        private readonly AuthFactory $auth,
    ) {}

    public function __invoke(Request $request): JsonResponse
    {
        $guard = $this->config->get('hefesto-sync.guard');
        $user = $this->auth->guard(is_string($guard) ? $guard : null)->user();
        $name = $request->query('entity');
        $entity = is_string($name) ? $this->registry->findPullable($name) : null;

        // Sin usuario solo se lee una entidad `public`; a un anónimo no se le dice si las demás existen.
        if ($user === null && $entity?->pull !== SyncEntity::PULL_PUBLIC) {
            return self::error('unauthenticated', 401);
        }
        if ($entity === null) {
            return self::error('unknown_entity', 422);
        }
        $limit = self::limit($request->query('limit'));
        if ($limit === null) {
            return self::error('invalid_limit', 422);
        }
        $public = $entity->pull === SyncEntity::PULL_PUBLIC;
        if (! $public && ! $this->allows($user, 'viewAny', $entity->model)) {
            return self::error('forbidden', 403);
        }

        $key = PullCursor::keyFrom($this->config->get('app.key'));
        $subject = $user === null ? 'anon' : 'user:'.self::scalar($user->getAuthIdentifier());
        $rawCursor = $request->query('cursor');
        $cursor = null;
        if ($rawCursor !== null) {
            $cursor = is_string($rawCursor) ? PullCursor::decode($rawCursor, $entity->manifest->entity, $subject, $key) : null;
            if ($cursor === null) {
                return self::error('invalid_cursor', 400);
            }
        }

        $model = $entity->newModel();
        $updatedAt = (string) $model->getUpdatedAtColumn();
        $keyName = $model->getKeyName();
        $query = $model->newQuery()->withoutGlobalScope(SoftDeletingScope::class);
        // El dueño va SIEMPRE antes del cursor: ningún cursor abre filas de otro.
        if ($entity->pull === SyncEntity::PULL_OWNED) {
            if (! $model instanceof SyncPullScope || $user === null) {
                return self::error('forbidden', 403);
            }
            $model->applySyncPullScope($query, $user);
        }
        // Horizonte: lo escrito en el segundo en curso espera a la descarga siguiente (README, «segundo en curso»).
        $query->whereNotNull($updatedAt)->where($updatedAt, '<', $model->fromDateTime(Date::now()->startOfSecond()));
        if ($cursor !== null) {
            $query->where(static function (Builder $q) use ($updatedAt, $keyName, $cursor): void {
                $q->where($updatedAt, '>', $cursor->updatedAt)
                    ->orWhere(static function (Builder $q) use ($updatedAt, $keyName, $cursor): void {
                        $q->where($updatedAt, '=', $cursor->updatedAt)->where($keyName, '>', $cursor->id);
                    });
            });
        }
        $rows = $query->orderBy($updatedAt)->orderBy($keyName)->limit($limit + 1)->get();
        $hasMore = $rows->count() > $limit;
        $rows = $rows->take($limit);

        $records = [];
        foreach ($rows as $row) {
            // Lo que `view` niega se omite, pero el cursor avanza sobre él.
            if ($public || $this->allows($user, 'view', $row)) {
                $records[] = self::record($entity, $row);
            }
        }

        $last = $rows->last();
        $next = $last instanceof Model
            ? (new PullCursor(self::scalar($last->getRawOriginal($updatedAt)), self::scalar($last->getKey())))
                ->encode($entity->manifest->entity, $subject, $key)
            : (is_string($rawCursor) ? $rawCursor : null);

        $response = new JsonResponse(['records' => $records, 'next_cursor' => $next, 'has_more' => $hasMore]);
        $response->headers->set('Cache-Control', 'no-store, private');

        return $response;
    }

    /** Sin policy: solo pasa si `require_policy` está apagado a propósito. Una policy que lanza, niega. */
    private function allows(?Authenticatable $user, string $ability, Model|string $target): bool
    {
        if ($this->gate->getPolicyFor($target) === null) {
            return $this->config->get('hefesto-sync.require_policy') === false;
        }

        try {
            return $this->gate->forUser($user)->allows($ability, $target);
        } catch (Throwable) {
            return false;
        }
    }

    /** @return array{record_id: string, version: int, payload: array<string, mixed>|stdClass|null, deleted: bool} */
    private static function record(SyncEntity $entity, Model $row): array
    {
        $deleted = method_exists($row, 'trashed') && $row->trashed() === true;
        $payload = null;
        if (! $deleted) {
            $payload = [];
            foreach ($entity->manifest->fields as $field) {
                // Los campos encrypt nunca salen (spec §6).
                if (! $field->encrypt) {
                    $payload[$field->name] = ContractValue::of($field->dataType, $row->getAttribute($field->name));
                }
            }
        }
        $version = $row->getAttribute($entity->versionColumn);

        return [
            'record_id' => self::scalar($row->getKey()),
            'version' => is_numeric($version) ? (int) $version : 0,
            'payload' => $payload === [] ? new stdClass : $payload,
            'deleted' => $deleted,
        ];
    }

    private static function limit(mixed $raw): ?int
    {
        if ($raw === null) {
            return self::DEFAULT_LIMIT;
        }
        if (! is_string($raw) || preg_match('/\A[1-9][0-9]{0,2}\z/D', $raw) !== 1) {
            return null;
        }

        return (int) $raw <= self::MAX_LIMIT ? (int) $raw : null;
    }

    private static function scalar(mixed $value): string
    {
        return is_scalar($value) ? (string) $value : '';
    }

    private static function error(string $message, int $status): JsonResponse
    {
        return new JsonResponse(['message' => $message], $status);
    }
}
```

Tests (escribir primero, completos):

```php
<?php
// tests/Declarativo/Sync/SyncPullTestCase.php
declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync;

use Hefesto\Declarativo\Sync\SyncRoutes;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePull;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePullCompartido;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePullPolicy;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Schema;
use Illuminate\Testing\TestResponse;

/** Servidor de sync con la descarga registrada (pull: true), la tabla `remate_pull` y el reloj fijo en 12:00:00. */
abstract class SyncPullTestCase extends SyncHttpTestCase
{
    private const string TICKET_PLANO = "\"max\": 200000\n        }\n      ],\n      \"security\": {\n        \"pii\": false,\n        \"encrypt\": false";

    private const string TICKET_CIFRADO = "\"max\": 200000\n        }\n      ],\n      \"security\": {\n        \"pii\": false,\n        \"encrypt\": true";

    protected function defineEnvironment($app): void
    {
        parent::defineEnvironment($app);

        $app['config']->set('app.key', 'base64:'.base64_encode(str_repeat('k', 32)));
        $sinStepUp = ['"stepUpMfa": true' => '"stepUpMfa": false'];
        $app['config']->set('hefesto-sync.entities', [
            ...$app['config']->get('hefesto-sync.entities'),
            ['manifest' => self::variante('remate_cierre', 'RemateSync', $sinStepUp), 'model' => RematePull::class, 'pull' => 'owned'],
            ['manifest' => self::variante('remate_cierre', 'RemateSecreto', $sinStepUp + [self::TICKET_PLANO => self::TICKET_CIFRADO]),
                'model' => RematePull::class, 'pull' => 'owned'],
            ['manifest' => self::variante('remate_cierre', 'RematePublico', $sinStepUp + ['"sync": "bidirectional"' => '"sync": "pull_only"']),
                'model' => RematePullCompartido::class, 'pull' => 'public'],
            ['manifest' => self::variante('remate_cierre', 'RemateCompartido', $sinStepUp), 'model' => RematePullCompartido::class, 'pull' => 'shared'],
        ]);
    }

    protected function defineRoutes($router): void
    {
        SyncRoutes::register(pull: true);
    }

    protected function setUp(): void
    {
        parent::setUp();

        Schema::create('remate_pull', static function (Blueprint $t): void {
            $t->uuid('id')->primary();
            $t->unsignedInteger('owner_id')->nullable();
            $t->string('titulo');
            $t->integer('descuento_pct');
            $t->integer('ticket_estimado_clp');
            $t->json('coordenadas');
            $t->string('expira_en');
            $t->boolean('es_admin')->default(false);
            $t->unsignedInteger('version')->default(0);
            $t->timestamps();
            $t->softDeletes();
        });
        Gate::policy(RematePull::class, RematePullPolicy::class);
        $this->travelTo(Carbon::parse('2026-11-27 12:00:00'));
    }

    /** @param array<string, mixed> $cambios */
    protected function sembrar(int $registro, int $dueno, string $actualizado, int $version = 1, array $cambios = []): void
    {
        DB::table('remate_pull')->insert($cambios + ['id' => self::id($registro), 'owner_id' => $dueno, 'titulo' => "Remate sembrado {$registro}",
            'descuento_pct' => 20, 'ticket_estimado_clp' => 4321, 'coordenadas' => '{"lat":-34.07,"lng":-70.73}',
            'expira_en' => '2099-01-01T00:00:00Z', 'es_admin' => false, 'version' => $version, 'created_at' => $actualizado,
            'updated_at' => $actualizado, 'deleted_at' => null]);
    }

    /** @return array<string, mixed> */
    protected static function payloadSembrado(int $registro): array
    {
        return ['titulo' => "Remate sembrado {$registro}", 'descuento_pct' => 20, 'ticket_estimado_clp' => 4321,
            'coordenadas' => ['lat' => -34.07, 'lng' => -70.73], 'expira_en' => '2099-01-01T00:00:00Z'];
    }

    protected static function id(int $registro): string
    {
        return self::uuid(2000 + $registro);
    }

    /** @return list<string> */
    protected static function ids(TestResponse $respuesta): array
    {
        return array_column((array) $respuesta->json('records'), 'record_id');
    }

    /** @param array<string, mixed> $query */
    protected function descargar(string $entity, array $query = []): TestResponse
    {
        return $this->getJson('/api/v1/sync/pull?'.http_build_query(['entity' => $entity] + $query));
    }
}
```

```php
<?php
// tests/Declarativo/Sync/SyncPullThrottleTestCase.php
declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync;

abstract class SyncPullThrottleTestCase extends SyncPullTestCase
{
    protected const ?array THROTTLE = ['max_attempts' => 2, 'decay_minutes' => 1, 'anonymous_max_attempts' => 1, 'anonymous_max_mutations' => 5];
}
```

```php
<?php
// tests/Declarativo/Sync/SyncPullHttpTest.php
declare(strict_types=1);

use Hefesto\Declarativo\Sync\SyncPullController;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePull;
use Hefesto\Php\Tests\Declarativo\Sync\SyncPullTestCase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;

uses(SyncPullTestCase::class);

it('la descarga es opt-in: register(pull: true) expone GET /api/v1/sync/pull', function () {
    $ruta = Route::getRoutes()->getByName('hefesto.sync.pull');

    expect($ruta)->not->toBeNull()
        ->and($ruta->uri())->toBe('api/v1/sync/pull')
        ->and($ruta->methods())->toContain('GET')
        ->and($ruta->getActionName())->toBe(SyncPullController::class);
});

it('descarga los registros del dueño con la forma exacta del contrato', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00', 3);
    $this->sembrar(2, 7, '2026-11-27 09:00:00', 1, ['es_admin' => true]);

    $r = $this->actingAs($this->usuario())->descargar('RemateSync')->assertOk();

    expect(array_keys($r->json()))->toBe(['records', 'next_cursor', 'has_more'])
        ->and($r->json('records'))->toBe([
            ['record_id' => self::id(2), 'version' => 1, 'payload' => self::payloadSembrado(2), 'deleted' => false],
            ['record_id' => self::id(1), 'version' => 3, 'payload' => self::payloadSembrado(1), 'deleted' => false],
        ])
        ->and($r->json('has_more'))->toBeFalse()
        ->and($r->json('next_cursor'))->toBeString()
        ->and((string) $r->headers->get('Cache-Control'))->toContain('no-store');
});

it('sin registros responde vacío y next_cursor null', function () {
    $this->actingAs($this->usuario())->descargar('RemateSync')->assertOk()
        ->assertExactJson(['records' => [], 'next_cursor' => null, 'has_more' => false]);
});

it('pagina por (updated_at, id) sin saltos ni repetidos, también con empates de updated_at', function () {
    foreach ([5 => '10:00:03', 3 => '10:00:01', 4 => '10:00:01', 1 => '10:00:02', 2 => '10:00:01'] as $n => $hora) {
        $this->sembrar($n, 7, "2026-11-27 {$hora}");
    }

    $paginas = [];
    $cursor = null;
    do {
        $r = $this->actingAs($this->usuario())
            ->descargar('RemateSync', ['limit' => 2] + ($cursor === null ? [] : ['cursor' => $cursor]))->assertOk();
        $paginas[] = self::ids($r);
        $cursor = $r->json('next_cursor');
    } while ($r->json('has_more') === true);

    expect($paginas)->toBe([[self::id(2), self::id(3)], [self::id(4), self::id(1)], [self::id(5)]]);

    // Un cambio posterior aparece después del último cursor, y solo él.
    DB::table('remate_pull')->where('id', self::id(3))->update(['updated_at' => '2026-11-27 11:00:00', 'version' => 2]);
    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $cursor])->assertOk();
    expect(self::ids($r))->toBe([self::id(3)])->and($r->json('records.0.version'))->toBe(2);

    // Sin nada nuevo: vacía y devuelve el mismo cursor.
    $siguiente = $r->json('next_cursor');
    $this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $siguiente])->assertOk()
        ->assertExactJson(['records' => [], 'next_cursor' => $siguiente, 'has_more' => false]);
});

it('lo escrito en el segundo en curso espera a la descarga siguiente', function () {
    $this->sembrar(1, 7, '2026-11-27 12:00:00');
    $this->sembrar(2, 7, '2026-11-27 11:59:59');

    expect(self::ids($this->actingAs($this->usuario())->descargar('RemateSync')))->toBe([self::id(2)]);

    $this->travel(1)->seconds();
    expect(self::ids($this->actingAs($this->usuario())->descargar('RemateSync')))->toBe([self::id(2), self::id(1)]);
});

it('responde 400 invalid_cursor a un cursor adulterado, forjado, ajeno o mal formado', function () {
    foreach ([1, 2, 3] as $n) {
        $this->sembrar($n, 7, "2026-11-27 10:00:0{$n}");
    }
    $cursor = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1])->json('next_cursor');
    [$cuerpo, $firma] = explode('.', $cursor);
    $saltado = rtrim(strtr(base64_encode((string) json_encode(['v' => 1, 'e' => 'RemateSync', 's' => 'user:7',
        'u' => '2000-01-01 00:00:00', 'i' => '0'])), '+/', '-_'), '=').'.'.$firma;

    foreach ([
        ($cuerpo[0] === 'A' ? 'B' : 'A').substr($cuerpo, 1).'.'.$firma,
        $cuerpo.'.'.($firma[0] === 'A' ? 'B' : 'A').substr($firma, 1),
        $saltado, 'abc', '0', str_repeat('A', 600).'.'.$firma,
    ] as $malo) {
        $this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $malo])
            ->assertStatus(400)->assertExactJson(['message' => 'invalid_cursor']);
    }

    // El mismo cursor en otra entidad, o en manos de otro usuario, tampoco vale; ni como lista.
    $this->actingAs($this->usuario())->descargar('RemateSecreto', ['cursor' => $cursor])->assertStatus(400);
    $this->actingAs($this->usuario(8))->descargar('RemateSync', ['cursor' => $cursor])->assertStatus(400);
    $this->actingAs($this->usuario())->getJson('/api/v1/sync/pull?entity=RemateSync&cursor[]='.urlencode($cursor))->assertStatus(400);

    // El cursor válido sigue funcionando.
    expect(self::ids($this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $cursor])))->toBe([self::id(2), self::id(3)]);
});

it('nunca entrega registros de otro dueño', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00');
    $this->sembrar(2, 8, '2026-11-27 10:00:01');
    $this->sembrar(3, 7, '2026-11-27 10:00:02');

    expect(self::ids($this->actingAs($this->usuario())->descargar('RemateSync')->assertOk()))->toBe([self::id(1), self::id(3)]);

    $ajenos = $this->actingAs($this->usuario(8))->descargar('RemateSync')->assertOk();
    expect(self::ids($ajenos))->toBe([self::id(2)])
        ->and(json_encode($ajenos->json('records')))->not->toContain(self::id(1))->not->toContain(self::id(3));
});

it('omite lo que la policy view niega, sin trabar la paginación', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00', 1, ['titulo' => 'Oculto por la policy']);
    $this->sembrar(2, 7, '2026-11-27 10:00:01');

    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1])->assertOk();
    expect($r->json('records'))->toBe([])->and($r->json('has_more'))->toBeTrue();

    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1, 'cursor' => $r->json('next_cursor')])->assertOk();
    expect(self::ids($r))->toBe([self::id(2)])->and($r->json('has_more'))->toBeFalse();
});

it('nunca devuelve campos encrypt', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00');

    $r = $this->actingAs($this->usuario())->descargar('RemateSecreto')->assertOk();

    expect(array_keys($r->json('records.0.payload')))->toBe(['titulo', 'descuento_pct', 'coordenadas', 'expira_en'])
        ->and(json_encode($r->json('records')))->not->toContain('4321')->not->toContain('ticket_estimado_clp');
});

it('sin policy para el modelo responde 403 forbidden (require_policy)', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00');

    $this->actingAs($this->usuario())->descargar('RemateCompartido')->assertStatus(403)->assertExactJson(['message' => 'forbidden']);
});

it('shared con require_policy apagado a propósito: cualquier usuario ve todo', function () {
    config(['hefesto-sync.require_policy' => false]);
    $this->sembrar(1, 7, '2026-11-27 10:00:00');
    $this->sembrar(2, 8, '2026-11-27 10:00:01');

    expect(self::ids($this->actingAs($this->usuario(9))->descargar('RemateCompartido')->assertOk()))->toBe([self::id(1), self::id(2)]);
});

it('con viewAny negado responde 403 antes de mirar el cursor', function () {
    $this->actingAs($this->usuario(9))->descargar('RemateSync', ['cursor' => 'basura'])
        ->assertStatus(403)->assertExactJson(['message' => 'forbidden']);
});

it('sin usuario responde 401, también para una entidad desconocida', function () {
    $this->descargar('RemateSync')->assertStatus(401)->assertExactJson(['message' => 'unauthenticated']);
    $this->descargar('NoExiste')->assertStatus(401)->assertExactJson(['message' => 'unauthenticated']);
});

it('una entidad sin pull o desconocida responde 422 unknown_entity', function () {
    foreach (['RemateCierre', 'FichaComercio', 'RemateLectura', 'NoExiste'] as $entidad) {
        $this->actingAs($this->usuario())->descargar($entidad)->assertStatus(422)->assertExactJson(['message' => 'unknown_entity']);
    }
    $this->actingAs($this->usuario())->getJson('/api/v1/sync/pull')->assertStatus(422)->assertExactJson(['message' => 'unknown_entity']);
});

it('una entidad public se descarga sin usuario, con un cursor que solo vale para anónimos', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00');
    $this->sembrar(2, 8, '2026-11-27 10:00:01');

    $anonimo = $this->descargar('RematePublico', ['limit' => 1])->assertOk();
    expect(self::ids($anonimo))->toBe([self::id(1)]);
    expect(self::ids($this->descargar('RematePublico', ['cursor' => $anonimo->json('next_cursor')])->assertOk()))->toBe([self::id(2)]);

    $this->actingAs($this->usuario())->descargar('RematePublico', ['cursor' => $anonimo->json('next_cursor')])->assertStatus(400);
});

it('un borrado (soft delete) llega como tombstone sin payload, con su versión, y no se filtra a otro dueño', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00', 4);
    $this->sembrar(2, 8, '2026-11-27 10:00:01');
    $cursor = $this->actingAs($this->usuario())->descargar('RemateSync')->json('next_cursor');

    RematePull::query()->whereKey(self::id(1))->firstOrFail()->delete();
    RematePull::query()->whereKey(self::id(2))->firstOrFail()->delete();
    $this->travel(1)->seconds();

    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $cursor])->assertOk();

    expect($r->json('records'))->toBe([['record_id' => self::id(1), 'version' => 4, 'payload' => null, 'deleted' => true]])
        ->and(DB::table('remate_pull')->whereNotNull('deleted_at')->count())->toBe(2);
});

it('valida limit: por omisión 100, tope 200 y 422 invalid_limit fuera de rango', function () {
    for ($n = 1; $n <= 201; $n++) {
        $this->sembrar($n, 7, '2026-11-27 10:00:00');
    }

    $r = $this->actingAs($this->usuario())->descargar('RemateSync')->assertOk();
    expect($r->json('records'))->toHaveCount(100)->and($r->json('has_more'))->toBeTrue();

    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => '200'])->assertOk();
    expect($r->json('records'))->toHaveCount(200)->and($r->json('has_more'))->toBeTrue();

    expect($this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => '7'])->json('records'))->toHaveCount(7);

    foreach (['0', '201', '-1', 'abc', '1e2', '1.5', '0100'] as $malo) {
        $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => $malo])
            ->assertStatus(422)->assertExactJson(['message' => 'invalid_limit']);
    }
});

it('sin app.key falla cerrado y no entrega nada', function () {
    config(['app.key' => null]);
    $this->sembrar(1, 7, '2026-11-27 10:00:00');

    $r = $this->actingAs($this->usuario())->descargar('RemateSync');

    expect($r->status())->toBe(500)->and((string) $r->getContent())->not->toContain(self::id(1));
});
```

```php
<?php
// tests/Declarativo/Sync/SyncPullThrottleTest.php
declare(strict_types=1);

use Hefesto\Php\Tests\Declarativo\Sync\SyncPullThrottleTestCase;

uses(SyncPullThrottleTestCase::class);

it('la descarga usa el limitador hefesto-sync por usuario', function () {
    $this->actingAs($this->usuario())->descargar('RemateSync')->assertOk();
    $this->actingAs($this->usuario())->descargar('RemateSync')->assertOk();
    $this->actingAs($this->usuario())->descargar('RemateSync')->assertStatus(429);
});

it('sin usuario el cupo es por IP y más chico', function () {
    $this->descargar('RematePublico')->assertOk();
    $this->descargar('RematePublico')->assertStatus(429);
});
```

Agregar al final de `tests/Declarativo/Sync/SyncHttpTest.php` (ese archivo registra la ruta SIN pull):

```php
it('register() sin pull no expone la descarga', function () {
    expect(Route::has('hefesto.sync.pull'))->toBeFalse();

    $this->actingAs($this->usuario())->getJson('/api/v1/sync/pull?entity=RemateCierre')->assertNotFound();
});
```

Verificación:

```bash
bash $S/verificar.sh md-sync-pull 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncPullHttpTest.php tests/Declarativo/Sync/SyncPullThrottleTest.php'
```
Esperado: Pest falla (`register(pull: true)` desconocido / 404); `verificar.sh --rojo` sale 0.

```bash
bash $S/verificar.sh md-sync-pull 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'
```
Esperado: carpeta `tests/Declarativo/Sync` en verde (incluidas las del batch y el test nuevo de `SyncHttpTest.php`),
PHPStan `[OK] No errors`, Pint `passed`; salida 0.

Criterios: ningún test existente se modifica salvo el agregado a `SyncHttpTest.php`; `SyncRoutes::register()` sin
argumento se comporta igual que antes; el controlador no usa `$request->user()` (usa `hefesto-sync.guard`).

## Tarea 3: documentar la descarga en el README del paquete PHP

**Modelo constructor sugerido: haiku.**

Archivos: `packages/hefesto-php/README.md`, `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php`.

Test (escribir primero). En el primer `it` de `ReadmeSyncTest.php` reemplazar el elemento `'no está implementada'` de
la lista por `'GET /api/v1/sync/pull'`. Agregar al final:

```php
it('el README documenta la descarga de cambios', function () {
    $readme = (string) file_get_contents(dirname(__DIR__, 3).'/README.md');

    expect(substr_count($readme, "\n### Descarga (`GET /api/v1/sync/pull`)\n"))->toBe(1);

    foreach (['SyncRoutes::register(pull: true)', 'SyncPullScope', 'applySyncPullScope', "'pull' => 'owned'", '`shared`', '`public`',
        'viewAny', 'invalid_cursor', 'invalid_limit', 'unauthenticated', 'next_cursor', 'has_more', 'tombstone', 'SoftDeletes',
        'app.key', 'HMAC', 'no-store', 'segundo en curso', '200', 'updated_at', 'sin `SoftDeletes`'] as $esperado) {
        expect(str_contains($readme, $esperado))->toBeTrue("El README no menciona {$esperado}");
    }

    expect($readme)->not->toContain('no está implementada');
});
```

README: en `:148-150` reemplazar «Solo cubre la subida (push); la descarga de cambios del servidor al cliente no está
implementada.» por «Cubre la subida (push) y, opt-in, la descarga (`GET /api/v1/sync/pull`, ver «Descarga»).». Y
agregar, al final de la sección `## Sync` (justo antes de `## Pruebas`), este bloque tal cual:

~~~markdown
### Descarga (`GET /api/v1/sync/pull`)

Opt-in doble: la ruta existe solo con `SyncRoutes::register(pull: true)` (mismo middleware y mismo limitador
`hefesto-sync`: comparte el cupo del batch), y cada entidad descargable lo declara en `config/hefesto-sync.php`:

```php
['manifest' => base_path('schemas/modulos/remate_cierre.ui.schema.json'),
 'model' => App\Models\RemateCierre::class, 'pull' => 'owned'],
```

- `'pull' => 'owned'`: el modelo implementa `Hefesto\Declarativo\Contracts\SyncPullScope`; `applySyncPullScope($query, $user)`
  acota la consulta a lo del usuario y se aplica siempre antes del cursor. Además, policy `viewAny` y `view` por fila.
- `shared`: todo lo que la policy (`viewAny` y `view`) deja ver.
- `public`: sin usuario ni policy; el registro rechaza al arrancar un manifiesto con `security.pii` o campos `pii`.
- Al arrancar (`SyncMisconfigured`): `offline.sync` `pull_only` o `bidirectional`, modelo con timestamps
  (`updated_at`), sin `security.encrypt` de entidad.

`GET /api/v1/sync/pull?entity=<E>&cursor=<opaco>&limit=<n>` responde
`{"records":[{"record_id","version","payload","deleted"}],"next_cursor","has_more"}`, en orden `(updated_at, id)`,
con `Cache-Control: no-store, private`. Orden de decisión: 401 `unauthenticated` (sin usuario y la entidad no es
`public`, también si no existe) → 422 `unknown_entity` (sin `pull`) → 422 `invalid_limit` (por omisión 100, máximo
200) → 403 `forbidden` (`viewAny` negado o sin policy con `require_policy`) → 400 `invalid_cursor`.

- El cursor es opaco: posición `(updated_at, id)` firmada con HMAC-SHA256 con una clave derivada de `app.key`, atada
  a la entidad y al usuario (o anónimo). Un cursor adulterado, de otra entidad o de otro usuario es 400; sin
  `app.key` la descarga falla cerrado.
- Lo escrito en el segundo en curso no sale todavía: espera a la descarga siguiente. Así una fila con el mismo
  `updated_at` que el cursor y un id menor no queda saltada. Riesgo residual: una transacción que tarde más de un
  segundo en confirmar puede quedar detrás del cursor.
- Lo que `view` niega se omite, pero el cursor avanza: si un usuario pierde el permiso, su copia local no se borra.
- Los campos `encrypt` nunca van en `payload`.
- Borrados: con `SoftDeletes` en el modelo, un borrado llega como tombstone (`deleted: true`, `payload: null`, con su
  versión); sin `SoftDeletes` los borrados no se propagan (limitación conocida).
~~~

(La valla exterior `~~~` es solo del plan: en el README el bloque `php` interno va con su valla normal de tres
comillas invertidas.)

Verificación:

```bash
bash $S/verificar.sh md-sync-pull 3 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php'
```
Esperado: falla el test nuevo (no hay sección «Descarga»); salida de `verificar.sh` 0.

```bash
bash $S/verificar.sh md-sync-pull 3 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php'
```
Esperado: 3 tests en verde; salida 0.

## Tarea 4: cursor de descarga sellado en los adaptadores del cliente

**Modelo constructor sugerido: haiku** (calca `getServerVersion`/`putServerVersion`).

Antes: `cd packages/hefesto-mobile-ui && npm ci`.

Archivos: `packages/hefesto-mobile-ui/src/storage/types.ts`, `src/storage/indexeddb.ts`, `src/storage/schema-sync.ts`,
`src/storage/tauri-sql.ts`; tests `tests/storage-contract.ts`, `tests/indexeddb.test.ts`, `tests/tauri-sql.test.ts`,
`tests/schema-sync.test.ts`, `tests/exports.test.ts`.

Contrato (`src/storage/types.ts`):

```ts
export const MAX_PULL_CURSOR_LENGTH = 1024;

/** Un cursor de descarga utilizable (texto no vacío de hasta `MAX_PULL_CURSOR_LENGTH`), o `null`. */
export function validPullCursor(value: unknown): string | null {
  return typeof value === 'string' && value.length > 0 && value.length <= MAX_PULL_CURSOR_LENGTH ? value : null;
}

// en StorageAdapter:
  /** Cursor opaco de la descarga de `entity`, o `null`. Una fila que no abre se lee como `null` (se descarga de nuevo desde cero). */
  getPullCursor(entity: string): Promise<string | null>;
  /** Guarda el cursor (uno que no pasa `validPullCursor` lanza `RangeError`); `null` lo olvida. */
  putPullCursor(entity: string, cursor: string | null): Promise<void>;
```

IndexedDB: `DB_VERSION = 4`; `const PULL_CURSORS = '_hefesto_pull_cursors';` almacén con `keyPath: 'entity'` creado en
`onupgradeneeded` con el mismo `if (!contains)`; fila `{ entity, sealed }`; AAD `` `${PULL_CURSORS}:${entity}` ``;
contenido sellado `{ cursor }`; al leer, `validPullCursor(stored?.cursor)`; solo `CryptoIntegrityError` → `null`,
cualquier otro error se propaga (igual que `getServerVersion`, `:139-157`).

SQLite: `export const PULL_CURSORS_TABLE = '_hefesto_pull_cursors';` en `schema-sync.ts` y, tras la de versiones,
`CREATE TABLE IF NOT EXISTS "${PULL_CURSORS_TABLE}" ("entity" TEXT PRIMARY KEY, "sealed" TEXT NOT NULL)`. En
`tauri-sql.ts`: AAD `` `${PULL_CURSORS_TABLE}:${entity}` ``, `SELECT "sealed" ... WHERE "entity" = $1`,
`INSERT ... VALUES ($1, $2) ON CONFLICT("entity") DO UPDATE SET "sealed" = excluded."sealed"`,
`DELETE ... WHERE "entity" = $1`. Valores siempre como parámetros; solo la constante se interpola.

Tests (escribir primero):

`tests/storage-contract.ts`, dentro de `runStorageContract`, después del último `it.each` de versiones:

```ts
    it('el cursor de descarga parte desconocido, se guarda, reemplaza y olvida por entidad', async () => {
      expect(await s.getPullCursor('RemateCierre')).toBeNull();
      await s.putPullCursor('RemateCierre', 'c1.firma');
      await s.putPullCursor('FichaComercio', 'otro');
      expect(await s.getPullCursor('RemateCierre')).toBe('c1.firma');
      await s.putPullCursor('RemateCierre', 'c2.firma');
      expect(await s.getPullCursor('RemateCierre')).toBe('c2.firma');
      expect(await s.getPullCursor('FichaComercio')).toBe('otro');
      await s.putPullCursor('RemateCierre', null);
      expect(await s.getPullCursor('RemateCierre')).toBeNull();
      expect(await s.getPullCursor('FichaComercio')).toBe('otro');
      await expect(s.putPullCursor('RemateCierre', null)).resolves.toBeUndefined();
    });

    it.each(['', 'x'.repeat(1025)])('rechaza un cursor vacío o demasiado largo (%#)', async (malo) => {
      await expect(s.putPullCursor('RemateCierre', malo)).rejects.toBeInstanceOf(RangeError);
      expect(await s.getPullCursor('RemateCierre')).toBeNull();
    });
```

`tests/indexeddb.test.ts`: en `:58` la lista pasa a
`['_hefesto_outbox', '_hefesto_outbox_quarantine', '_hefesto_pull_cursors', '_hefesto_versions', 'records']`. Agregar al
final del `describe` que contiene el test de `'version-migra'` (mismo nivel, usa `rawDump`/`rawPut` del archivo):

```ts
  it('el cursor queda sellado en _hefesto_pull_cursors; uno movido o alterado se lee como desconocido', async () => {
    const idb = new IDBFactory();
    const a = new IndexedDbAdapter({ dbName: 'cursor-reposo', key: await generateStorageKey(), indexedDB: idb });
    await a.ensureSchema([]);
    await a.putPullCursor('RemateCierre', 'CURSOR-SECRETO');
    const filas = (await rawDump(idb, 'cursor-reposo'))._hefesto_pull_cursors as Array<{ entity: string; sealed: string }>;
    expect(filas).toHaveLength(1);
    expect(Object.keys(filas[0]!).sort()).toEqual(['entity', 'sealed']);
    expect(filas[0]!.sealed).toMatch(/^v1\./);
    expect(JSON.stringify(filas)).not.toContain('CURSOR-SECRETO');
    await rawPut(idb, 'cursor-reposo', '_hefesto_pull_cursors', { ...filas[0]!, entity: 'FichaComercio' });
    expect(await a.getPullCursor('FichaComercio')).toBeNull();
    await rawPut(idb, 'cursor-reposo', '_hefesto_pull_cursors', { entity: 'RemateCierre', sealed: 'v1.AAAAAAAAAAAAAAAA.AAAA' });
    expect(await a.getPullCursor('RemateCierre')).toBeNull();
  });

  it('una base de la versión 3 gana el almacén de cursores sin perder registros', async () => {
    const idb = new IDBFactory();
    const key = await generateStorageKey();
    const remate = await golden('remate_cierre');
    await new Promise<void>((resolve, reject) => {
      const req = idb.open('cursor-migra', 3);
      req.onupgradeneeded = () => {
        req.result.createObjectStore('records', { keyPath: ['entity', 'id'] });
        req.result.createObjectStore('_hefesto_outbox', { keyPath: 'mutationId' });
        req.result.createObjectStore('_hefesto_outbox_quarantine', { keyPath: 'mutationId' });
        req.result.createObjectStore('_hefesto_versions', { keyPath: ['entity', 'id'] });
      };
      req.onerror = () => reject(req.error);
      req.onsuccess = () => { req.result.close(); resolve(); };
    });
    const sealed = await sealJson(key, `records:RemateCierre:${mid(0xaa)}`, remateRecord());
    await rawPut(idb, 'cursor-migra', 'records', { entity: 'RemateCierre', id: mid(0xaa), sealed });
    const a = new IndexedDbAdapter({ dbName: 'cursor-migra', key, indexedDB: idb });
    await a.ensureSchema([remate]);
    expect(await a.getRecord(remate, mid(0xaa))).toEqual(remateRecord());
    expect(await a.getPullCursor('RemateCierre')).toBeNull();
    await a.putPullCursor('RemateCierre', 'c9');
    expect(await a.getPullCursor('RemateCierre')).toBe('c9');
  });
```

(`sealJson`, `golden`, `mid`, `remateRecord` ya se importan en ese archivo; si alguno no, agregarlo al import existente.)

`tests/tauri-sql.test.ts`, al final:

```ts
describe('TauriSqlAdapter: cursor de descarga', () => {
  it('queda sellado en _hefesto_pull_cursors y nunca se concatena en el SQL', async () => {
    const { db, driver, log } = memoryDriver();
    const a = new TauriSqlAdapter({ driver, key: await generateStorageKey() });
    await a.ensureSchema([]);
    await a.putPullCursor('RemateCierre', 'CURSOR-SECRETO');
    const filas = db.prepare('SELECT * FROM "_hefesto_pull_cursors"').all() as Array<Record<string, unknown>>;
    expect(filas).toHaveLength(1);
    expect(Object.keys(filas[0]!).sort()).toEqual(['entity', 'sealed']);
    expect(String(filas[0]!.sealed)).toMatch(/^v1\./);
    expect(JSON.stringify(filas)).not.toContain('CURSOR-SECRETO');
    for (const l of log.filter((x) => x.sql.includes('_hefesto_pull_cursors'))) {
      expect(l.sql).not.toContain('RemateCierre');
      expect(l.sql).not.toContain('v1.');
    }
    db.prepare('UPDATE "_hefesto_pull_cursors" SET "sealed" = ?').run('v1.AAAAAAAAAAAAAAAA.AAAA');
    expect(await a.getPullCursor('RemateCierre')).toBeNull();
  });
});
```

`tests/schema-sync.test.ts`, al final:

```ts
describe('SqliteSchemaSync: cursores de descarga', () => {
  it('crea _hefesto_pull_cursors con clave entity y es idempotente', async () => {
    const { db, driver } = memoryDriver();
    const sync = new SqliteSchemaSync(driver);
    await sync.sync([await golden('remate_cierre')]);
    await sync.sync([await golden('remate_cierre')]);
    expect(cols(db, '_hefesto_pull_cursors').map((x) => [x.name, x.type, x.pk])).toEqual([['entity', 'TEXT', 1], ['sealed', 'TEXT', 0]]);
  });
});
```

`tests/exports.test.ts`: agregar a la lista `'validPullCursor', 'MAX_PULL_CURSOR_LENGTH', 'PULL_CURSORS_TABLE'`.

Verificación:

```bash
bash $S/verificar.sh md-sync-pull 4 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/indexeddb.test.ts tests/tauri-sql.test.ts tests/schema-sync.test.ts tests/exports.test.ts'
```
Esperado: fallan los tests nuevos (`getPullCursor is not a function`, lista de almacenes, tabla inexistente,
exportaciones); salida de `verificar.sh` 0.

```bash
bash $S/verificar.sh md-sync-pull 4 'cd packages/hefesto-mobile-ui && npx vitest run tests/indexeddb.test.ts tests/tauri-sql.test.ts tests/schema-sync.test.ts tests/exports.test.ts && npx tsc --noEmit'
```
Esperado: todo en verde, `tsc` sin salida; salida 0.

## Tarea 5: `engine.pull(entity)` y reconciliación tras `conflict`

**Modelo constructor sugerido: sonnet.**

Archivos: `packages/hefesto-mobile-ui/src/outbox/engine.ts`, `packages/hefesto-mobile-ui/README.md`; tests
`tests/outbox-pull.test.ts` (nuevo), `tests/exports.test.ts` (agregar `'PULL_PATH'`).

Contrato y fragmentos exactos (`engine.ts`):

```ts
import { validPullCursor, validServerVersion, type OutboxEntry, type StorageAdapter } from '../storage/types';

export interface PullRecord { record_id: string; version: number; payload: Record<string, unknown> | null; deleted: boolean }
export interface PullPage { records: PullRecord[]; next_cursor: string | null; has_more: boolean }
/** `held`: ids con mutaciones en el outbox que no se tocaron; `stale`: registros con una versión guardada más nueva. */
export interface PullReport { pages: number; stored: number; deleted: number; held: string[]; stale: number; failed: boolean; complete: boolean }
// en OutboxEngineOptions:
  /** Registros por página de descarga: entero de 1 a 200 (el tope del servidor); por defecto 100. Otro valor lanza `RangeError`. */
  pullLimit?: number;

export const PULL_PATH = '/api/v1/sync/pull';
const DEFAULT_PULL_LIMIT = 100;
const MAX_PULL_LIMIT = 200;
const MAX_PULL_PAGES = 50;
const MAX_RECORD_ID_LENGTH = 64;
```

- Constructor: `this.pullLimit = opts.pullLimit ?? DEFAULT_PULL_LIMIT;` y si no es entero en `1..MAX_PULL_LIMIT`,
  `throw new RangeError(...)`. Campo `private readonly pulling = new Map<string, Promise<PullReport>>();`.
- `pull(entity: string): Promise<PullReport>`: si hay una en curso para esa entidad devuelve LA MISMA promesa; si no,
  `const started = (async () => this.runPull(this.readable(entity)))().finally(() => { if (this.pulling.get(entity) === started) this.pulling.delete(entity); });`
  (así `UnknownEntityError`/`OfflineDisabledError` llegan como promesa rechazada).
- `readable(entity)`: `UnknownEntityError` si no hay manifiesto; `OfflineDisabledError` si `!offline.enabled` o
  `offline.sync` no es `'pull_only'` ni `'bidirectional'`.
- `runPull(manifest)`: `report = { pages: 0, stored: 0, deleted: 0, held: [], stale: 0, failed: false, complete: false }`;
  hasta `MAX_PULL_PAGES` veces: `cursor = await storage.getPullCursor(entity)`; `page = await fetchPage(entity, cursor)`;
  `null` ⇒ `report.failed = true` y retorna; `report.pages += 1`; `held = Set` de `recordId` de TODAS las entradas de
  `storage.listOutbox()` de esa entidad (cualquier estado); aplica cada registro en orden; si `page.next_cursor !== null`,
  `putPullCursor(entity, page.next_cursor)`; si `!page.has_more`, `report.complete = true` y retorna. Al agotar las
  páginas retorna con `complete: false`.
- Por registro (orden exacto):
  1. `held.has(id)` ⇒ agrega `id` a `report.held` (sin repetir) y no toca nada (ni registro ni versión).
  2. `known = getServerVersion(entity, id)`; `known !== null && known > version` ⇒ `report.stale += 1`, no toca nada.
  3. `deleted` ⇒ `deleteRecord(manifest, id)`, luego `putServerVersion(entity, id, null)`, `report.deleted += 1`.
  4. Si no: `local = getRecord(manifest, id)`; `data` se arma recorriendo `manifest.fields`: campo `encrypt` ⇒ se
     conserva `local.data[name]` si existe (nunca se toma del servidor); otro campo ⇒ `payload[name]` si
     `Object.hasOwn(payload, name)`. Claves del payload fuera del manifiesto se ignoran. Luego
     `putRecord(manifest, { id, entity, version, updatedAt: new Date(this.now()).toISOString(), data })` y DESPUÉS
     `putServerVersion(entity, id, version)` (comentario: registro primero, versión después: una caída entre ambos
     deja la versión vieja y la próxima edición es `conflict`, nunca una escritura sobre datos no vistos);
     `report.stored += 1`.
- `fetchPage(entity, cursor)`:

```ts
  private async fetchPage(entity: string, cursor: string | null): Promise<PullPage | null> {
    // El host nunca lo decide el llamador: ruta fija resuelta contra el origen propio; la query va por URLSearchParams.
    const url = new URL(resolveSameOrigin(PULL_PATH, this.origin));
    url.searchParams.set('entity', entity);
    url.searchParams.set('limit', String(this.pullLimit));
    if (cursor !== null) {
      url.searchParams.set('cursor', cursor);
    }
    const doFetch = this.fetchFn;
    try {
      const response = await doFetch(url.href, { method: 'GET', credentials: 'same-origin', headers: { accept: 'application/json' } });
      if (response.status === 400) {
        // El servidor no reconoce el cursor (otra APP_KEY, otro usuario): se olvida y la próxima descarga parte de cero.
        await this.storage.putPullCursor(entity, null);
      }
      if (!response.ok) {
        return null;
      }
      return parsePullPage(await response.json());
    } catch {
      return null;
    }
  }
```

- `parsePullPage(raw: unknown): PullPage | null` (función de módulo, no exportada): `null` si `raw` no es objeto,
  `records` no es lista, `has_more` no es booleano, `next_cursor` no es `null` ni pasa `validPullCursor`, o
  `has_more && next_cursor === null`; y `null` (página entera) si CUALQUIER registro no tiene `record_id` texto no
  vacío de hasta `MAX_RECORD_ID_LENGTH`, `deleted` booleano, `version` que pase `validServerVersion`, y (si no es
  borrado) `payload` objeto que no sea lista. Para borrados `payload` queda `null`.
- `apply()`, `case 'conflict'`: primera línea `await this.storage.putPullCursor(entry.entity, null);` con el comentario
  «El servidor tiene una versión que este cliente no vio: la próxima descarga parte de cero y la trae.». El resto del
  `case` no cambia. Actualizar el docblock de `learnVersion` (`:356-360`): tras un `conflict` la versión la adopta la
  descarga siguiente (`pull`), no el batch.

Test nuevo completo `tests/outbox-pull.test.ts` (escribir primero):

```ts
import { describe, it, expect } from 'vitest';
import { IDBFactory } from 'fake-indexeddb';
import { IndexedDbAdapter } from '../src/storage/indexeddb';
import { TauriSqlAdapter } from '../src/storage/tauri-sql';
import { generateStorageKey } from '../src/crypto';
import { OfflineDisabledError, OfflineOutboxEngine, PULL_PATH, UnknownEntityError, type PullRecord, type SyncRequest, type SyncResult } from '../src/outbox/engine';
import type { StorageAdapter } from '../src/storage/types';
import type { LoadedManifest } from '../src/types';
import { memoryDriver } from './sqlite-driver';
import { golden, mid, recordingValidator } from './helpers';

const REMATE = {
  titulo: 'Panadería cierre 50% dcto', descuento_pct: 50, ticket_estimado_clp: 3500,
  coordenadas: { lat: -34.07, lng: -70.73 }, expira_en: '2026-11-26T23:00:00Z',
};

interface ServerRow { id: string; entity: string; version: number; payload: Record<string, unknown>; deleted: boolean; seq: number }
type Page = { records: Array<Record<string, unknown>>; next_cursor: unknown; has_more: unknown };

/**
 * Doble del servidor con descarga y batch. La descarga ordena por `seq` (el `(updated_at, id)` del servidor real) y su
 * cursor es `c<seq>`, opaco para el cliente; uno que el doble no emitió responde 400 (`invalid_cursor`). El batch
 * sigue a `SyncBatchProcessor`: server_wins por versión, un `delete` deja tombstone con la misma versión.
 */
function server() {
  const rows = new Map<string, ServerRow>();
  const issued = new Set<string>();
  const pulls: URL[] = [];
  const pullInits: RequestInit[] = [];
  const batches: SyncRequest[] = [];
  const state = { online: true, pullStatus: 200, pageOverride: null as null | ((page: unknown) => unknown) };
  let seq = 0;
  const put = (entity: string, id: string, version: number, payload: Record<string, unknown>, deleted = false): void => {
    rows.set(id, { id, entity, version, payload, deleted, seq: ++seq });
  };
  const page = (url: URL) => {
    const entity = url.searchParams.get('entity') ?? '';
    const limit = Number(url.searchParams.get('limit') ?? '100');
    const cursor = url.searchParams.get('cursor');
    if (cursor !== null && !issued.has(cursor)) return null;
    const after = cursor === null ? 0 : Number(cursor.slice(1));
    const all = [...rows.values()].filter((r) => r.entity === entity && r.seq > after).sort((a, b) => a.seq - b.seq);
    const slice = all.slice(0, limit);
    const last = slice.at(-1);
    const next = last === undefined ? cursor : `c${last.seq}`;
    if (next !== null) issued.add(next);
    const records: PullRecord[] = slice.map((r) => ({ record_id: r.id, version: r.version, payload: r.deleted ? null : r.payload, deleted: r.deleted }));
    return { records, next_cursor: next, has_more: all.length > limit };
  };
  const one = (m: SyncRequest['mutations'][number]): SyncResult => {
    const row = rows.get(m.record_id);
    const current = row === undefined || row.deleted ? undefined : row.version;
    const rejected = (rule: string): SyncResult => ({ mutation_id: m.mutation_id, status: 'rejected', server_version: null, errors: [{ field: '', rule }] });
    if (m.op === 'create' && current !== undefined) return rejected('record_exists');
    if (m.op !== 'create' && current === undefined) return rejected('record_not_found');
    if (current !== undefined && m.base_version !== current) {
      return { mutation_id: m.mutation_id, status: 'conflict', server_version: current, errors: [] };
    }
    if (m.op === 'delete') {
      put(m.entity, m.record_id, current ?? 0, row?.payload ?? {}, true);
      return { mutation_id: m.mutation_id, status: 'applied', server_version: null, errors: [] };
    }
    const next = (current ?? 0) + 1;
    put(m.entity, m.record_id, next, { ...(row?.payload ?? {}), ...m.payload });
    return { mutation_id: m.mutation_id, status: 'applied', server_version: next, errors: [] };
  };
  const json = (body: unknown, status = 200): Response => new Response(JSON.stringify(body), { status, headers: { 'content-type': 'application/json' } });
  const fetchFn = (async (input: RequestInfo | URL, init?: RequestInit) => {
    if (!state.online) throw new TypeError('Failed to fetch');
    const url = new URL(String(input));
    if (url.pathname === PULL_PATH) {
      pulls.push(url);
      pullInits.push(init ?? {});
      if (state.pullStatus !== 200) return json({ message: 'error' }, state.pullStatus);
      const body = page(url);
      if (body === null) return json({ message: 'invalid_cursor' }, 400);
      return json(state.pageOverride === null ? body : state.pageOverride(body));
    }
    const request = JSON.parse(String(init?.body)) as SyncRequest;
    batches.push(request);
    return json({ results: request.mutations.map(one) });
  }) as typeof fetch;
  return { fetchFn, rows, put, pulls, pullInits, batches, state };
}

let n = 0;
async function setup(opts: { storage?: StorageAdapter; srv?: ReturnType<typeof server>; pullLimit?: number } = {}) {
  const remate = await golden('remate_cierre');
  const secreto: LoadedManifest = {
    ...remate, entity: 'RemateSecreto', dbTable: 'remate_secreto',
    fields: remate.fields.map((f) => (f.name === 'ticket_estimado_clp' ? { ...f, security: { pii: false, encrypt: true } } : f)),
  };
  const ficha = await golden('ficha_comercio');
  const srv = opts.srv ?? server();
  const storage = opts.storage ?? new IndexedDbAdapter({ dbName: `pull-${++n}`, key: await generateStorageKey(), indexedDB: new IDBFactory() });
  const engine = new OfflineOutboxEngine({
    storage, manifests: [remate, secreto, ficha], validator: recordingValidator().validator, fetch: srv.fetchFn,
    origin: 'https://app.hefesto.cl', now: () => 1_000_000, stepUp: async () => true,
    ...(opts.pullLimit === undefined ? {} : { pullLimit: opts.pullLimit }),
  });
  await engine.init();
  return { engine, storage, srv, remate, secreto };
}

describe('descarga de cambios (md-sync-pull)', () => {
  it('pagina hasta has_more=false, guarda cada registro, siembra su versión y persiste el cursor', async () => {
    const { engine, storage, srv, remate } = await setup({ pullLimit: 2 });
    for (let i = 1; i <= 5; i++) srv.put('RemateCierre', mid(i), i, { ...REMATE, titulo: `Remate ${i}` });
    srv.put('RemateSecreto', mid(99), 1, REMATE);

    const report = await engine.pull('RemateCierre');

    expect(report).toEqual({ pages: 3, stored: 5, deleted: 0, held: [], stale: 0, failed: false, complete: true });
    expect(srv.pulls.map((u) => [u.origin + u.pathname, u.searchParams.get('entity'), u.searchParams.get('limit'), u.searchParams.get('cursor')])).toEqual([
      ['https://app.hefesto.cl/api/v1/sync/pull', 'RemateCierre', '2', null],
      ['https://app.hefesto.cl/api/v1/sync/pull', 'RemateCierre', '2', 'c2'],
      ['https://app.hefesto.cl/api/v1/sync/pull', 'RemateCierre', '2', 'c4'],
    ]);
    expect((await storage.listRecords(remate)).map((r) => [r.id, r.version, r.data.titulo])).toEqual([1, 2, 3, 4, 5].map((i) => [mid(i), i, `Remate ${i}`]));
    for (let i = 1; i <= 5; i++) expect(await storage.getServerVersion('RemateCierre', mid(i))).toBe(i);
    expect(await storage.getServerVersion('RemateCierre', mid(99))).toBeNull();
    expect(await storage.getPullCursor('RemateCierre')).toBe('c5');
  });

  it('pide GET al origen propio, con credenciales same-origin, sin cuerpo y limit 100 por omisión', async () => {
    const { engine, srv } = await setup();
    await engine.pull('RemateCierre');
    expect(srv.pullInits).toEqual([{ method: 'GET', credentials: 'same-origin', headers: { accept: 'application/json' } }]);
    expect(srv.pulls[0]!.searchParams.get('limit')).toBe('100');
  });

  it('un engine nuevo sobre el mismo almacenamiento sigue desde el cursor guardado (IndexedDB y SQLite)', async () => {
    const key = await generateStorageKey();
    const idb = new IDBFactory();
    const { driver } = memoryDriver();
    for (const nuevo of [
      (): StorageAdapter => new IndexedDbAdapter({ dbName: 'pull-persistente', key, indexedDB: idb }),
      (): StorageAdapter => new TauriSqlAdapter({ driver, key }),
    ]) {
      const srv = server();
      srv.put('RemateCierre', mid(1), 1, REMATE);
      await (await setup({ storage: nuevo(), srv })).engine.pull('RemateCierre');
      srv.put('RemateCierre', mid(2), 3, REMATE);

      const segundo = await setup({ storage: nuevo(), srv });
      const report = await segundo.engine.pull('RemateCierre');

      expect(srv.pulls.map((u) => u.searchParams.get('cursor'))).toEqual([null, 'c1']);
      expect(report.stored).toBe(1);
      expect(await segundo.storage.getServerVersion('RemateCierre', mid(2))).toBe(3);
    }
  });

  it('no pisa un registro con mutaciones en el outbox: no toca datos ni versión y lo informa en held', async () => {
    const { engine, storage, srv, remate } = await setup();
    srv.put('RemateCierre', mid(1), 1, REMATE);
    srv.put('RemateCierre', mid(2), 1, REMATE);
    await engine.pull('RemateCierre');
    await engine.save('RemateCierre', 'update', mid(1), { titulo: 'Edición local pendiente' });
    await engine.remove('RemateCierre', mid(2));
    srv.put('RemateCierre', mid(1), 2, { ...REMATE, titulo: 'Cambio del servidor' });
    srv.put('RemateCierre', mid(2), 2, { ...REMATE, titulo: 'Sigue vivo en el servidor' });

    const report = await engine.pull('RemateCierre');

    expect(report).toMatchObject({ stored: 0, held: [mid(1), mid(2)], failed: false, complete: true });
    expect((await storage.getRecord(remate, mid(1)))?.data.titulo).toBe('Edición local pendiente');
    expect(await storage.getRecord(remate, mid(2))).toBeNull();
    expect(await storage.getServerVersion('RemateCierre', mid(1))).toBe(1);
    expect(await storage.getServerVersion('RemateCierre', mid(2))).toBe(1);
    expect((await storage.listOutbox()).map((e) => e.op)).toEqual(['update', 'delete']);
  });

  it('tras un conflict del batch (server_wins) la descarga siguiente adopta datos y versión del servidor', async () => {
    const { engine, storage, srv, remate } = await setup();
    srv.put('RemateCierre', mid(1), 1, REMATE);
    await engine.pull('RemateCierre');
    // Otro cliente cambia el registro; la edición local sale con la versión 1 y choca.
    srv.put('RemateCierre', mid(1), 2, { ...REMATE, titulo: 'Cambio de otro cliente' });
    await engine.save('RemateCierre', 'update', mid(1), { titulo: 'Edición local' });

    expect(await engine.flush()).toMatchObject({ sent: 1, conflict: 1 });
    expect(srv.batches[0]!.mutations[0]!.base_version).toBe(1);
    expect(await storage.listOutbox()).toEqual([]);
    expect(await storage.getPullCursor('RemateCierre')).toBeNull();
    expect(await storage.getServerVersion('RemateCierre', mid(1))).toBe(1);

    expect(await engine.pull('RemateCierre')).toMatchObject({ stored: 1, held: [], complete: true });
    expect(srv.pulls.at(-1)!.searchParams.get('cursor')).toBeNull();
    expect(await storage.getRecord(remate, mid(1))).toMatchObject({ version: 2, data: { ...REMATE, titulo: 'Cambio de otro cliente' } });
    expect(await storage.getServerVersion('RemateCierre', mid(1))).toBe(2);

    // Reconciliado: la edición siguiente sale con la versión adoptada y se aplica.
    await engine.save('RemateCierre', 'update', mid(1), { titulo: 'Edición tras reconciliar' });
    expect(await engine.flush()).toMatchObject({ applied: 1, conflict: 0 });
    expect(srv.batches.at(-1)!.mutations[0]!.base_version).toBe(2);
    expect(srv.rows.get(mid(1))?.version).toBe(3);
  });

  it('los registros descargados siembran la versión: la primera edición sale con ella y se aplica', async () => {
    const { engine, srv } = await setup();
    srv.put('RemateCierre', mid(1), 7, REMATE);
    await engine.pull('RemateCierre');
    await engine.save('RemateCierre', 'update', mid(1), { titulo: 'Edición sobre lo descargado' });

    expect(await engine.flush()).toMatchObject({ applied: 1, conflict: 0 });
    expect(srv.batches[0]!.mutations[0]).toMatchObject({ op: 'update', base_version: 7 });
  });

  it('un tombstone borra el registro local y olvida su versión', async () => {
    const { engine, storage, srv, remate } = await setup();
    srv.put('RemateCierre', mid(1), 4, REMATE);
    srv.put('RemateCierre', mid(2), 1, REMATE);
    await engine.pull('RemateCierre');
    srv.put('RemateCierre', mid(1), 4, REMATE, true);

    expect(await engine.pull('RemateCierre')).toMatchObject({ stored: 0, deleted: 1, complete: true });
    expect(await storage.getRecord(remate, mid(1))).toBeNull();
    expect(await storage.getServerVersion('RemateCierre', mid(1))).toBeNull();
    expect(await storage.getRecord(remate, mid(2))).not.toBeNull();
  });

  it('nunca toma del servidor un campo encrypt ni claves fuera del manifiesto: conserva el valor local', async () => {
    const { engine, storage, srv, secreto } = await setup();
    await storage.putRecord(secreto, { id: mid(1), entity: 'RemateSecreto', version: 1, updatedAt: '2026-11-26T12:00:00.000Z', data: { ...REMATE, ticket_estimado_clp: 4321 } });
    srv.put('RemateSecreto', mid(1), 2, { titulo: 'Título nuevo', descuento_pct: 40, coordenadas: REMATE.coordenadas, expira_en: REMATE.expira_en, ticket_estimado_clp: 9999, es_admin: true });

    await engine.pull('RemateSecreto');

    const r = await storage.getRecord(secreto, mid(1));
    expect(r?.data).toEqual({ titulo: 'Título nuevo', descuento_pct: 40, ticket_estimado_clp: 4321, coordenadas: REMATE.coordenadas, expira_en: REMATE.expira_en });
    expect(r?.version).toBe(2);
  });

  it('nunca retrocede: un registro con una versión guardada más nueva no se pisa', async () => {
    const { engine, storage, srv, remate } = await setup();
    await storage.putRecord(remate, { id: mid(1), entity: 'RemateCierre', version: 5, updatedAt: '2026-11-26T12:00:00.000Z', data: { ...REMATE, titulo: 'Local v5' } });
    await storage.putServerVersion('RemateCierre', mid(1), 5);
    srv.put('RemateCierre', mid(1), 3, { ...REMATE, titulo: 'Servidor v3' });

    expect(await engine.pull('RemateCierre')).toMatchObject({ stored: 0, stale: 1, complete: true });
    expect((await storage.getRecord(remate, mid(1)))?.data.titulo).toBe('Local v5');
    expect(await storage.getServerVersion('RemateCierre', mid(1))).toBe(5);
  });

  it('sin red o con HTTP no 2xx falla sin mover el cursor; un 400 (cursor rechazado) lo olvida', async () => {
    const { engine, storage, srv } = await setup();
    srv.put('RemateCierre', mid(1), 1, REMATE);
    await engine.pull('RemateCierre');
    expect(await storage.getPullCursor('RemateCierre')).toBe('c1');

    srv.state.online = false;
    expect(await engine.pull('RemateCierre')).toMatchObject({ failed: true, complete: false, pages: 0 });
    srv.state.online = true;
    srv.state.pullStatus = 503;
    expect(await engine.pull('RemateCierre')).toMatchObject({ failed: true, complete: false });
    expect(await storage.getPullCursor('RemateCierre')).toBe('c1');

    srv.state.pullStatus = 400;
    expect(await engine.pull('RemateCierre')).toMatchObject({ failed: true });
    expect(await storage.getPullCursor('RemateCierre')).toBeNull();
  });

  it.each([
    ['una versión que no es entero ≥ 0', (p: Page): unknown => ({ ...p, records: [{ ...p.records[0], version: -1 }, p.records[1]] })],
    ['un record_id que no es texto', (p: Page): unknown => ({ ...p, records: [{ ...p.records[0], record_id: 5 }, p.records[1]] })],
    ['un payload que no es objeto', (p: Page): unknown => ({ ...p, records: [p.records[0], { ...p.records[1], payload: [1, 2] }] })],
    ['un deleted que no es booleano', (p: Page): unknown => ({ ...p, records: [{ ...p.records[0], deleted: 'no' }, p.records[1]] })],
    ['has_more sin next_cursor', (p: Page): unknown => ({ ...p, next_cursor: null, has_more: true })],
    ['un next_cursor vacío', (p: Page): unknown => ({ ...p, next_cursor: '' })],
    ['records que no es lista', (p: Page): unknown => ({ ...p, records: {} })],
  ])('una página con %s se descarta entera: falla sin guardar ni mover el cursor', async (_caso, romper) => {
    const { engine, storage, srv, remate } = await setup();
    srv.put('RemateCierre', mid(1), 1, REMATE);
    srv.put('RemateCierre', mid(2), 1, REMATE);
    srv.state.pageOverride = (p) => romper(p as Page);

    expect(await engine.pull('RemateCierre')).toMatchObject({ failed: true, stored: 0 });
    expect(await storage.listRecords(remate)).toEqual([]);
    expect(await storage.getPullCursor('RemateCierre')).toBeNull();
  });

  it('solo descarga entidades pull_only o bidirectional', async () => {
    const { engine, srv } = await setup();
    await expect(engine.pull('FichaComercio')).rejects.toBeInstanceOf(OfflineDisabledError);
    await expect(engine.pull('NoExiste')).rejects.toBeInstanceOf(UnknownEntityError);
    expect(srv.pulls).toEqual([]);
  });

  it('dos descargas simultáneas de la misma entidad comparten la misma petición', async () => {
    const { engine, srv } = await setup();
    srv.put('RemateCierre', mid(1), 1, REMATE);
    const [a, b] = await Promise.all([engine.pull('RemateCierre'), engine.pull('RemateCierre')]);
    expect(a).toBe(b);
    expect(srv.pulls).toHaveLength(1);
  });

  it('corta en 50 páginas por llamada y la siguiente sigue desde el cursor', async () => {
    const { engine, srv } = await setup({ pullLimit: 1 });
    for (let i = 1; i <= 51; i++) srv.put('RemateCierre', mid(i), 1, REMATE);
    expect(await engine.pull('RemateCierre')).toMatchObject({ pages: 50, stored: 50, complete: false, failed: false });
    expect(await engine.pull('RemateCierre')).toMatchObject({ pages: 1, stored: 1, complete: true });
  });

  it.each([0, 201, 1.5])('rechaza un pullLimit fuera de 1..200: %s', async (malo) => {
    await expect(setup({ pullLimit: malo })).rejects.toBeInstanceOf(RangeError);
  });
});
```

`tests/exports.test.ts`: agregar `'PULL_PATH'`.

README de `hefesto-mobile-ui`:
- En `### Versión por registro` (`:89-93`), reemplazar desde «Tras un `conflict` real el cliente no adopta…» hasta el
  final del párrafo por: «Tras un `conflict` el cliente no adopta la versión que trae la respuesta: olvida el cursor
  de descarga de esa entidad y la siguiente `engine.pull(entity)` trae el registro del servidor, lo guarda y siembra
  su versión (con `server_wins` la mutación ya se retiró, así que el registro queda reconciliado).»
- Agregar después de ese párrafo:

```markdown
### Descarga (`engine.pull(entity)`)

Para entidades `pull_only` o `bidirectional`: `GET /api/v1/sync/pull` del origen propio, página a página (`pullLimit`,
1 a 200, por omisión 100; máximo 50 páginas por llamada) hasta `has_more=false`. Por registro: si tiene cualquier
mutación en el outbox no se toca (va a `held`); si la versión guardada es más nueva no retrocede (`stale`); un
tombstone borra el registro y olvida su versión; si no, se guarda (los campos `encrypt` locales se conservan: el
servidor nunca los envía) y después se guarda su versión. El cursor se guarda sellado por entidad
(`_hefesto_pull_cursors`) al terminar cada página; una página mal formada se descarta entera y un 400 olvida el cursor.
```

- En `## Qué queda fuera` (`:146-147`), el ítem pasa a: «La expiración por `ttlSeconds` / `cacheLimit` y la resolución
  manual de mutaciones en `conflict`/`rejected`.»

Verificación:

```bash
bash $S/verificar.sh md-sync-pull 5 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/outbox-pull.test.ts'
```
Esperado: falla (`engine.pull` no existe, `PULL_PATH` indefinido); salida de `verificar.sh` 0.

```bash
bash $S/verificar.sh md-sync-pull 5 'cd packages/hefesto-mobile-ui && npx vitest run && npx tsc --noEmit && grep -q "### Descarga (\`engine.pull(entity)\`)" README.md'
```
Esperado: toda la suite de Vitest en verde (incluidas `outbox-engine` y `outbox-version` sin modificarse), `tsc` sin
salida, el grep encuentra la sección; salida 0.

Criterios: `git diff f26ceb4 -- packages/hefesto-mobile-ui/tests/outbox-engine.test.ts packages/hefesto-mobile-ui/tests/outbox-version.test.ts`
vacío; `engine.ts` no arma URLs concatenando texto (solo `resolveSameOrigin` + `searchParams`).

## Tarea 6: verificación final

**Modelo constructor sugerido: haiku.**

Sin cambios de código. Correr en serie, primero con la etiqueta `6` y luego los mismos con `final` (la compuerta
exige un verde con el número de tarea Y la verificación de cierre):

```bash
bash $S/verificar.sh md-sync-pull 6 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'
bash $S/verificar.sh md-sync-pull 6 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh md-sync-pull 6 'cd packages/hefesto-php && vendor/bin/pint --test'
bash $S/verificar.sh md-sync-pull 6 'cd packages/hefesto-mobile-ui && npm test'
bash $S/verificar.sh md-sync-pull 6 'cd packages/hefesto-mobile-ui && npx tsc --noEmit'
bash $S/verificar.sh md-sync-pull 6 '! grep -rn "proc_open(\|shell_exec(\|passthru(\| exec(" packages/hefesto-php/src'
bash $S/verificar.sh md-sync-pull 6 'red-team-fuzzer .'
bash $S/verificar.sh md-sync-pull 6 'universal-pattern-detector --with-semgrep .'
```

y los ocho idénticos con `final` en lugar de `6`.

Esperado: Pest del paquete completo en verde (0 failed), PHPStan `[OK] No errors`, Pint `passed`, Vitest todo en
verde, `tsc` sin salida, el grep sin resultados (salida 0 por el `!`), `red-team-fuzzer` sin hallazgos ALTO,
`universal-pattern-detector` salida 0. Si un escáner sale 1 por un hallazgo alto en código de este plan, se corrige
en la tarea que lo introdujo y se repite su verificación.

Criterios: `git status --short` limpio (nada de `vendor/`, `node_modules/` ni archivos temporales); `git diff f26ceb4 --stat`
solo toca archivos nombrados en las tareas 1 a 5; ningún enlace simbólico nuevo (`git diff f26ceb4 --summary | grep -c "mode 120000"`
da 0). El constructor queda autorizado a escribir `.superpowers/minimax/md-sync-pull/reporte.md` con commits, rojos,
verdes y observaciones.

## Fuera de alcance

- La app Tauri (`app-tauri/`), sus comandos y plugins; la persistencia de la `CryptoKey` en Tauri.
- Push, PR, merge, CI y workflows (incluido `motor-declarativo.yml`).
- `ttlSeconds`/`cacheLimit`, poda de `_hefesto_versions`/`_hefesto_pull_cursors`, resolución manual de mutaciones en
  `conflict`/`rejected`, descarga automática desde `HefestoMobileForm`/`HefestoMobileList`.
- Step-up para lectura; un `create` del batch sobre un registro soft-deleted (hoy `internal_error`, se deja igual).
- Cambiar el TOCTOU de `SyncThrottle::takeAnonymousMutations` (observación de `md-sync-fix`).
- `CHANGELOG.md`, dependencias nuevas, `composer.json`/`package.json`/locks, `~/.claude/skills/**`, `.superpowers/**`
  salvo `verificacion.txt` (vía `verificar.sh`) y `reporte.md`.
- Enlaces simbólicos fuera del repo, `data-py/.venv` en el worktree, prototipos en `/tmp` (si hacen falta, bajo
  `~/ai-worktrees/papelera/`).

PLAN_LISTO
