# Plan md-sync-pull-fix — correcciones de la auditoría de la descarga (M-1, B-1, B-2, B-3)

Repo `hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-md-sync-pull`, rama `feature/md-sync-pull`
(base de este plan: `32c8bac`, carril `md-sync-pull` ya aprobado). `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Todos los `verificar.sh` se corren desde la raíz del worktree. Un commit local por tarea con
`git commit --only -- <rutas>` (mensaje en español). Sin push, sin PR, sin CI. Los tests de cada tarea se escriben
PRIMERO, tal cual están acá, y se corre el rojo antes de implementar. Reproductor de la auditoría (solo lectura, no se
copia): `/home/cesar/ai-worktrees/papelera/md-sync-pull-audit/repo/packages/hefesto-php/tests/Declarativo/Sync/AuditoriaPullTest.php`.

## Diagnóstico

> **Re-plan v2 (bloqueo del constructor, aceptado):** declarar `ext-sodium` rompe dos tests existentes que fijan las claves exactas de
> `require`: `packages/hefesto-php/tests/Declarativo/Sync/SyncEntityRegistryTest.php:126` y `packages/hefesto-php/tests/EsqueletoTest.php:16`.
> Ambos quedan **autorizados y obligatorios** de cambiar: la lista esperada pasa a
> `['php', 'ext-hash', 'ext-mbstring', 'ext-sodium', 'illuminate/contracts', 'illuminate/support']` (orden real del `composer.json`).
> Son la única excepción al criterio «ningún otro test existente cambia» (Tareas 1 y 4). La aserción de `EsqueletoTest.php:19`
> (sin `ext-bcmath`, `ext-gmp`, `ext-ffi`) no cambia. El árbol tiene la Tarea 1 implementada sin commit: verificar y commitear.

Servidor (`packages/hefesto-php`):

- **M-1** `src/Declarativo/Sync/PullCursor.php:21-29`: `encode()` arma `base64url(json{v,e,s,u,i}) . "." . HMAC`. El
  cuerpo viaja en claro: firmado, no cifrado. `:31-57` `decode()` solo verifica la firma (`hash_equals`, `:38`).
- **M-1** `src/Declarativo/Sync/SyncPullController.php:93-110`: pide `limit + 1` filas; las que `view` niega se omiten
  (`:99-104`) pero el cursor se ancla a la última fila LEÍDA (`:106-110`), no a la última entregada, y `has_more`
  (`:95`) cuenta filas negadas. Con `shared` y `limit=1`, decodificar en base64 `next_cursor` muestra `i`/`u` de una
  fila que `view` niega (enumeración de UUID ajenos), y `has_more=true` con `records=[]` delata que existe.
  Reproducido por la auditoría (test citado arriba, verde sobre `32c8bac`).
- `SyncPullController.php:58-67`: la clave sale solo de `app.key`; rotar `APP_KEY` invalida todos los cursores.
  Laravel 13 ya expone `app.previous_keys` (`vendor/laravel/framework/config/app.php:131`, de `APP_PREVIOUS_KEYS`).
- **B-3** `SyncPullController.php:81-93`: filtra y ordena por `(updated_at, id)` con keyset; el README
  (`README.md:271-303`) no dice que hace falta un índice compuesto. El paquete publica migraciones propias
  (`src/Core/NucleoServiceProvider.php:60-62`, `database/migrations/`), pero la tabla a indexar es la del modelo de la
  app (nombre desconocido para el paquete): un stub publicable no tiene dónde ir. Se documenta en el README con la
  línea exacta de migración y un test del README.
- `ext-sodium` está disponible en el runtime (PHP 8.4.28, `sodium_crypto_aead_xchacha20poly1305_ietf_encrypt`
  existe); `composer.json:12-18` no lo declara. El paquete no tiene `composer.lock` propio (el CI hace
  `composer install` en `packages/hefesto-php`), así que declarar `ext-sodium` no desincroniza ningún lock.
- Tests que dependen del formato o del comportamiento viejo y se reescriben: `tests/Declarativo/Sync/PullCursorTest.php`
  (entero), `SyncPullHttpTest.php:80-105` (forja con HMAC) y `:119-128` (espera `records=[]` + `has_more=true`),
  `ReadmeSyncTest.php:47` (exige `HMAC`).
- Prototipo de tamaño (`~/ai-worktrees/papelera/md-sync-pull-fix/proto.php`): peor caso `u`/`i` de 128 bytes = token
  de 415 caracteres (≤ `MAX_LENGTH` 512 del servidor y ≤ `MAX_PULL_CURSOR_LENGTH` 1024 del cliente); caso típico 147.

Cliente (`packages/hefesto-mobile-ui`):

- **B-1** `src/outbox/engine.ts:282`: `held` se calcula UNA vez por página con `listOutbox()`; `:297-332`
  `applyPulled` escribe (`putRecord`/`deleteRecord` + `putServerVersion`, `:312-313`, `:329-330`) sin volver a mirar.
  Un `save()`/`remove()` (`:201-231`, `:233-241`) que termina mientras se aplica la página queda pisado por los datos
  y la versión del servidor (pierde la edición local en la copia y la mutación sale después con una versión que
  ya no corresponde a lo que el usuario vio).
- **B-2** `engine.ts:317-329`: los campos del manifiesto se copian del payload del servidor sin pasar por el
  `Validator` inyectado (`:38`, `src/types.ts:22`). `parsePullPage` (`:131-159`) solo valida la forma, no el contenido.
- `engine.ts:36` `PullReport` no tiene dónde informar descartes. `tests/outbox-pull.test.ts:113` compara el reporte
  con `toEqual` (hay que sumar `invalid: []`); `:87-103` `setup()` no deja inyectar el validador.
- `README.md:93-100` describe la descarga; no hay test del README en este paquete.
- `node_modules` ya existe en `packages/hefesto-mobile-ui` (no hace falta `npm ci`).

**Decisiones (las fija este plan):**

1. Cursor v2 = `base64url(nonce(24) ‖ XChaCha20-Poly1305(json{u,i}))`, clave `hash_hmac('sha256',
   'hefesto-sync-pull-cursor:v2', <clave>, true)` (32 bytes), datos asociados
   `json_encode(['hefesto-sync-pull-cursor:v2', $entity, $subject])`. Entidad y sujeto quedan atados por el AD (no
   viajan); la versión por el contexto. El tag lo verifica libsodium en tiempo constante (reemplaza al `hash_equals`).
   Nonce aleatorio: dos codificaciones de la misma posición dan tokens distintos. Un cursor v1 (con `.`) es 400 y el
   cliente ya olvida el cursor ante un 400 (`engine.ts:345-348`): migración sin acción.
2. `decode()` prueba `app.key` y después cada clave de `app.previous_keys` (variádico, compatible con las llamadas de
   4 argumentos). Las claves anteriores inutilizables se ignoran; la principal sin usar sigue fallando cerrado.
3. Recorrido: se leen trozos de `max(limit + 1, 100)` filas en orden `(updated_at, id)`; se juntan las visibles hasta
   tener `limit + 1` o hasta examinar `MAX_EXAMINED = 1000` filas. `records` = primeras `limit` visibles;
   `has_more` = hubo una visible más **o** se topó el máximo; el cursor se ancla a la última fila **entregada**; sin
   entregas devuelve el cursor recibido tal cual (o `null`), igual que «no hay nada nuevo». Solo al topar el máximo el
   cursor avanza a la última fila examinada (va cifrado: no se ve cuál). Fuga residual documentada: con ≥ 1000 filas
   negadas seguidas, `has_more=true` con menos registros de los pedidos.
4. Cliente B-1: candado por entidad dentro de la instancia del motor (`exclusive`), que envuelve la lectura+escritura
   de `save()`/`remove()` y la escritura de cada registro descargado; un contador por entidad (`writeEpochs`) que
   `save`/`remove` suben al escribir; dentro del candado, si el contador cambió desde que se leyó el outbox, se vuelve
   a leer. `getServerVersion` y `getRecord` de `applyPulled` quedan FUERA del candado (si quedan dentro, el test B-1
   se cuelga: es intencional).
5. Cliente B-2: se valida lo que se guardaría (`data`: campos no `encrypt` del servidor + `encrypt` locales) con
   `validator(manifest.raw, data, new Date(now()).toISOString(), false)`. Se ignoran los errores cuyo `field` es un
   campo `encrypt` (el servidor nunca los manda) y los de regla `future_date` (depende del reloj; el servidor la
   validó al escribir y un registro vencido es historia legítima). `valid:false` sin errores, o un validador que
   lanza, descarta (falla cerrado). Un descarte no toca lo local ni su versión y va a `report.invalid`; el cursor
   avanza igual (se reintenta cuando el servidor lo cambie o tras un `conflict`, que olvida el cursor).

## Patrones de diseño (Refactoring Guru)

**No.** M-1 cambia la representación de un objeto valor que ya existe (`PullCursor`) y el bucle de un controlador;
B-1 es un candado de promesas de diez líneas y un contador dentro del motor; B-2 es una llamada más al `Validator`
que ya se inyecta. Un Strategy para el cifrado (una sola implementación) o un Decorator sobre `StorageAdapter` para
el candado agregarían clases sin segundo consumidor; el Adapter de almacenamiento existente no cambia de interfaz.

## Tarea 1: cursor cifrado (AEAD) con claves anteriores

**Modelo constructor sugerido: sonnet.**

Archivos:

- Reemplazar `packages/hefesto-php/src/Declarativo/Sync/PullCursor.php` (completo, abajo).
- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncPullController.php:58-67` (solo el bloque de clave/cursor).
- Modificar `packages/hefesto-php/composer.json` (una línea en `require`).
- Reemplazar `packages/hefesto-php/tests/Declarativo/Sync/PullCursorTest.php` (completo, abajo).
- Modificar `packages/hefesto-php/tests/Declarativo/Sync/SyncPullHttpTest.php`: reemplazar el test
  `'responde 400 invalid_cursor a un cursor adulterado, forjado, ajeno o mal formado'` (`:80-105`) y agregar uno al final.

### Tests primero

`tests/Declarativo/Sync/PullCursorTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\PullCursor;
use Hefesto\Declarativo\Sync\SyncMisconfigured;

/** Sella como documenta PullCursor (v2) con una clave de cifrado YA derivada: fija el formato como contrato. */
function sellarCursorDePrueba(string $plain, string $derivada, string $entity = 'E', string $subject = 's'): string
{
    $nonce = random_bytes(SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES);
    $ad = json_encode(['hefesto-sync-pull-cursor:v2', $entity, $subject], JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);

    return rtrim(strtr(base64_encode($nonce.sodium_crypto_aead_xchacha20poly1305_ietf_encrypt($plain, $ad, $nonce, $derivada)), '+/', '-_'), '=');
}

function derivadaDePrueba(string $clave): string
{
    return hash_hmac('sha256', 'hefesto-sync-pull-cursor:v2', $clave, true);
}

it('codifica y decodifica la posición atada a entidad, sujeto y clave', function () {
    $c = new PullCursor('2026-11-27 10:00:00', '019ac1f0-0000-7000-8000-0000000007d1');
    $token = $c->encode('RemateSync', 'user:7', 'clave-secreta');

    expect($token)->toMatch('/\A[A-Za-z0-9_-]+\z/')
        ->and(strlen($token))->toBeLessThanOrEqual(PullCursor::MAX_LENGTH)
        ->and(PullCursor::decode($token, 'RemateSync', 'user:7', 'clave-secreta'))->toEqual($c)
        ->and(PullCursor::decode($token, 'RemateSecreto', 'user:7', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'user:8', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'anon', 'clave-secreta'))->toBeNull()
        ->and(PullCursor::decode($token, 'RemateSync', 'user:7', 'otra-clave'))->toBeNull();
});

it('cifra: ni el token ni sus bytes dejan ver la posición, la entidad, el sujeto ni la clave', function () {
    $id = '019ac1f0-0000-7000-8000-0000000007d1';
    $a = (new PullCursor('2026-11-27 10:00:00', $id))->encode('RemateSync', 'user:7', 'clave-secreta');
    $b = (new PullCursor('2026-11-27 10:00:00', $id))->encode('RemateSync', 'user:7', 'clave-secreta');
    $crudo = (string) base64_decode(strtr($a, '-_', '+/'), true);

    foreach ([$id, '019ac1f0', '2026-11-27', '10:00:00', 'RemateSync', 'user:7', 'clave-secreta'] as $secreto) {
        expect($a)->not->toContain($secreto)->and($crudo)->not->toContain($secreto);
    }
    // Nonce aleatorio: la misma posición da tokens distintos y los dos abren.
    expect($a)->not->toBe($b)
        ->and(PullCursor::decode($b, 'RemateSync', 'user:7', 'clave-secreta'))->toEqual(new PullCursor('2026-11-27 10:00:00', $id));
});

it('el peor caso (u e i de 128 bytes) cabe en MAX_LENGTH', function () {
    $c = new PullCursor(str_repeat('u', 128), str_repeat('i', 128));
    $token = $c->encode('RemateSync', 'user:7', 'k');

    expect(strlen($token))->toBeLessThanOrEqual(PullCursor::MAX_LENGTH)
        ->and(PullCursor::decode($token, 'RemateSync', 'user:7', 'k'))->toEqual($c);
});

it('rechaza tokens adulterados, mal formados, del formato v1 o bien sellados con contenido inválido', function () {
    $clave = str_repeat('c', 32);
    $token = (new PullCursor('2026-11-27 10:00:00', 'abc'))->encode('E', 's', $clave);
    $voltear = static fn (string $t, int $i): string => substr_replace($t, $t[$i] === 'A' ? 'B' : 'A', $i, 1);
    $b64 = static fn (string $s): string => rtrim(strtr(base64_encode($s), '+/', '-_'), '=');
    $v1Cuerpo = $b64((string) json_encode(['v' => 1, 'e' => 'E', 's' => 's', 'u' => 'x', 'i' => 'y']));
    $v1 = $v1Cuerpo.'.'.$b64(hash_hmac('sha256', $v1Cuerpo, hash_hmac('sha256', 'hefesto-sync-pull-cursor:v1', $clave, true), true));
    $k = derivadaDePrueba($clave);

    $malos = [
        $voltear($token, 0), $voltear($token, intdiv(strlen($token), 2)), substr($token, 0, -4), $token.'.x', 'a+b', '', 'AAAA',
        str_repeat('A', PullCursor::MAX_LENGTH + 1), $v1,
        sellarCursorDePrueba('{"u":"x","i":"y"}', $k, 'Otra'),
        sellarCursorDePrueba('{"u":"x","i":"y"}', $k, 'E', 'otro'),
        // Con la clave directa (sin derivar) no abre.
        sellarCursorDePrueba('{"u":"x","i":"y"}', $clave),
        sellarCursorDePrueba('no es json', $k),
        sellarCursorDePrueba('[]', $k),
        sellarCursorDePrueba('{"u":"","i":"y"}', $k),
        sellarCursorDePrueba('{"u":"x","i":7}', $k),
        sellarCursorDePrueba('{"u":"x"}', $k),
        sellarCursorDePrueba('{"u":{"a":1},"i":"y"}', $k),
        sellarCursorDePrueba((string) json_encode(['u' => str_repeat('x', 129), 'i' => 'y']), $k),
    ];
    foreach ($malos as $malo) {
        expect(PullCursor::decode($malo, 'E', 's', $clave))->toBeNull();
    }

    expect(PullCursor::decode(sellarCursorDePrueba('{"u":"x","i":"y"}', $k), 'E', 's', $clave))->toEqual(new PullCursor('x', 'y'));
});

it('abre con una clave anterior (app.previous_keys) y no con una ajena', function () {
    $token = (new PullCursor('u', 'i'))->encode('E', 's', 'vieja');

    expect(PullCursor::decode($token, 'E', 's', 'nueva'))->toBeNull()
        ->and(PullCursor::decode($token, 'E', 's', 'nueva', 'otra', 'vieja'))->toEqual(new PullCursor('u', 'i'))
        ->and(PullCursor::decode($token, 'E', 's', 'nueva', 'otra'))->toBeNull();
});

it('saca la clave de app.key (también base64:) y falla cerrado sin ella', function () {
    expect(PullCursor::keyFrom('base64:'.base64_encode('abc')))->toBe('abc')
        ->and(PullCursor::keyFrom('texto-plano'))->toBe('texto-plano');

    foreach ([null, '', 'base64:', 'base64:@@@', 42] as $mala) {
        expect(fn () => PullCursor::keyFrom($mala))->toThrow(SyncMisconfigured::class);
    }
});

it('saca las claves anteriores de app.previous_keys e ignora las inutilizables', function () {
    expect(PullCursor::previousKeysFrom(['base64:'.base64_encode('abc'), 'plana', '', null, 42, 'base64:@@@']))->toBe(['abc', 'plana'])
        ->and(PullCursor::previousKeysFrom([]))->toBe([])
        ->and(PullCursor::previousKeysFrom(null))->toBe([])
        ->and(PullCursor::previousKeysFrom('base64:'.base64_encode('abc')))->toBe([]);
});
```

`tests/Declarativo/Sync/SyncPullHttpTest.php`: reemplazar el test de `:80-105` por:

```php
it('responde 400 invalid_cursor a un cursor adulterado, forjado, ajeno o mal formado', function () {
    foreach ([1, 2, 3] as $n) {
        $this->sembrar($n, 7, "2026-11-27 10:00:0{$n}");
    }
    $cursor = (string) $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1])->json('next_cursor');
    $voltear = static fn (string $t, int $i): string => substr_replace($t, $t[$i] === 'A' ? 'B' : 'A', $i, 1);
    $b64 = static fn (string $s): string => rtrim(strtr(base64_encode($s), '+/', '-_'), '=');
    // Un cursor del formato v1 (firmado, sin cifrar) bien firmado con la clave de la app: ya no vale.
    $v1Cuerpo = $b64((string) json_encode(['v' => 1, 'e' => 'RemateSync', 's' => 'user:7', 'u' => '2000-01-01 00:00:00', 'i' => '0']));
    $clave = PullCursor::keyFrom(config('app.key'));
    $v1 = $v1Cuerpo.'.'.$b64(hash_hmac('sha256', $v1Cuerpo, hash_hmac('sha256', 'hefesto-sync-pull-cursor:v1', $clave, true), true));

    foreach ([
        $voltear($cursor, 0), $voltear($cursor, intdiv(strlen($cursor), 2)), substr($cursor, 0, -4), $cursor.'.x',
        $v1, 'abc', '0', str_repeat('A', 600),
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
```

Agregar `use Hefesto\Declarativo\Sync\PullCursor;` a los `use` del archivo y, al final del archivo:

```php
it('un cursor cifrado con la clave anterior vale mientras esté en app.previous_keys (APP_PREVIOUS_KEYS)', function () {
    foreach ([1, 2, 3] as $n) {
        $this->sembrar($n, 7, "2026-11-27 10:00:0{$n}");
    }
    $vieja = config('app.key');
    $cursor = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1])->json('next_cursor');

    config(['app.key' => 'base64:'.base64_encode(str_repeat('n', 32)), 'app.previous_keys' => [$vieja]]);
    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1, 'cursor' => $cursor])->assertOk();
    expect(self::ids($r))->toBe([self::id(2)]);
    $nuevo = $r->json('next_cursor');

    // Sacada la clave vieja de la lista, su cursor es 400; el emitido con la clave nueva sigue.
    config(['app.previous_keys' => []]);
    $this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $cursor])->assertStatus(400);
    expect(self::ids($this->actingAs($this->usuario())->descargar('RemateSync', ['cursor' => $nuevo])->assertOk()))->toBe([self::id(3)]);
});
```

### Implementación

`src/Declarativo/Sync/PullCursor.php` (completo):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Declarativo\Sync;

use JsonException;

/**
 * Posición de la descarga: la última fila entregada, por (updated_at, id). Viaja cifrada y autenticada
 * (XChaCha20-Poly1305 de libsodium, nonce aleatorio) con una clave derivada de `app.key`; la entidad y el sujeto
 * (`user:<id>` o `anon`) van como datos asociados. El cliente no la puede leer, mover ni reutilizar en otra entidad o
 * usuario. Libsodium verifica el tag en tiempo constante.
 */
final readonly class PullCursor
{
    public const int MAX_LENGTH = 512;

    private const int MAX_PART = 128;

    private const string CONTEXT = 'hefesto-sync-pull-cursor:v2';

    public function __construct(public string $updatedAt, public string $id) {}

    public function encode(string $entity, string $subject, string $key): string
    {
        $plain = json_encode(['u' => $this->updatedAt, 'i' => $this->id], JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        $nonce = random_bytes(SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES);

        return self::b64($nonce.sodium_crypto_aead_xchacha20poly1305_ietf_encrypt($plain, self::ad($entity, $subject), $nonce, self::derive($key)));
    }

    /** Prueba `$key` y después cada clave anterior (`app.previous_keys`). Cualquier falla: `null`. */
    public static function decode(string $token, string $entity, string $subject, string $key, string ...$previousKeys): ?self
    {
        if (strlen($token) > self::MAX_LENGTH || preg_match('/\A[A-Za-z0-9_-]+\z/D', $token) !== 1) {
            return null;
        }
        $raw = self::unb64($token);
        $nonceLength = SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES;
        if ($raw === null || strlen($raw) < $nonceLength + SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_ABYTES) {
            return null;
        }
        $nonce = substr($raw, 0, $nonceLength);
        $sealed = substr($raw, $nonceLength);
        $ad = self::ad($entity, $subject);
        $plain = false;
        foreach ([$key, ...$previousKeys] as $candidate) {
            $plain = sodium_crypto_aead_xchacha20poly1305_ietf_decrypt($sealed, $ad, $nonce, self::derive($candidate));
            if ($plain !== false) {
                break;
            }
        }
        if ($plain === false) {
            return null;
        }
        try {
            $data = json_decode($plain, true, 2, JSON_THROW_ON_ERROR);
        } catch (JsonException) {
            return null;
        }
        $u = is_array($data) ? ($data['u'] ?? null) : null;
        $i = is_array($data) ? ($data['i'] ?? null) : null;
        if (! is_string($u) || ! is_string($i) || $u === '' || $i === '' || strlen($u) > self::MAX_PART || strlen($i) > self::MAX_PART) {
            return null;
        }

        return new self($u, $i);
    }

    /** Clave desde `app.key` (acepta `base64:`). Sin clave usable o sin ext-sodium, falla cerrado. */
    public static function keyFrom(mixed $appKey): string
    {
        if (! function_exists('sodium_crypto_aead_xchacha20poly1305_ietf_encrypt')) {
            throw new SyncMisconfigured('la descarga de sync necesita ext-sodium');
        }
        if (is_string($appKey) && str_starts_with($appKey, 'base64:')) {
            $appKey = base64_decode(substr($appKey, 7), true);
        }
        if (! is_string($appKey) || $appKey === '') {
            throw new SyncMisconfigured('la descarga de sync necesita app.key');
        }

        return $appKey;
    }

    /**
     * Claves anteriores desde `app.previous_keys` (APP_PREVIOUS_KEYS), en orden. Una entrada inutilizable se ignora:
     * no abre nada. Así rotar APP_KEY no invalida los cursores en circulación.
     *
     * @return list<string>
     */
    public static function previousKeysFrom(mixed $previous): array
    {
        if (! is_array($previous)) {
            return [];
        }
        $keys = [];
        foreach ($previous as $candidate) {
            try {
                $keys[] = self::keyFrom($candidate);
            } catch (SyncMisconfigured) {
                continue;
            }
        }

        return $keys;
    }

    /** Clave derivada (32 bytes): la APP_KEY nunca cifra directo algo que viaja al cliente. */
    private static function derive(string $key): string
    {
        return hash_hmac('sha256', self::CONTEXT, $key, true);
    }

    private static function ad(string $entity, string $subject): string
    {
        return json_encode([self::CONTEXT, $entity, $subject], JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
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

`SyncPullController.php`: en el bloque `:58-67`, después de `$key = PullCursor::keyFrom(...)` agregar
`$previousKeys = PullCursor::previousKeysFrom($this->config->get('app.previous_keys'));` y en la llamada a
`PullCursor::decode(...)` pasar `$key, ...$previousKeys` como últimos argumentos. Nada más cambia en esta tarea.

`composer.json`: en `require`, después de `"ext-mbstring": "*",` agregar `"ext-sodium": "*",`. No correr
`composer update` ni tocar `composer.lock` de la raíz.

### Verificación

```bash
bash $S/verificar.sh md-sync-pull-fix 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/PullCursorTest.php tests/Declarativo/Sync/SyncPullHttpTest.php'
```
Esperado: Pest falla (el token v1 tiene `.` y no calza `/\A[A-Za-z0-9_-]+\z/`; `previousKeysFrom` indefinido; el v1
bien firmado responde 200); `verificar.sh --rojo` sale 0.

```bash
bash $S/verificar.sh md-sync-pull-fix 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'
```
Esperado: carpeta `tests/Declarativo/Sync` en verde (incluido `ReadmeSyncTest`, que todavía no cambia), PHPStan
`[OK] No errors`, Pint `passed`; salida 0.

Criterios (también para la Tarea 2): si Pint marca estilo en archivos de este plan, se corre `vendor/bin/pint <archivo>`
sobre ellos (solo formato, sin cambiar aserciones). `grep -n "hash_equals\|hefesto-sync-pull-cursor:v1" src/Declarativo/Sync/PullCursor.php` no da nada;
`grep -c "ext-sodium" composer.json` da 1; ningún otro test existente cambia.

## Tarea 2: no delatar filas negadas (ancla en lo entregado, tope de examinadas) y README (M-1, B-3)

**Modelo constructor sugerido: sonnet.**

Archivos:

- Modificar `packages/hefesto-php/src/Declarativo/Sync/SyncPullController.php` (recorrido; código abajo).
- Crear `packages/hefesto-php/tests/Declarativo/Sync/Fixtures/RematePullPorDuenoPolicy.php`.
- Crear `packages/hefesto-php/tests/Declarativo/Sync/SyncPullPrivacidadTest.php`.
- Modificar `packages/hefesto-php/tests/Declarativo/Sync/SyncPullHttpTest.php`: reemplazar el test
  `'omite lo que la policy view niega, sin trabar la paginación'` (`:119-128`).
- Modificar `packages/hefesto-php/README.md` (sección «Descarga», `:294-300`) y
  `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php` (tercer test).

### Tests primero

`tests/Declarativo/Sync/Fixtures/RematePullPorDuenoPolicy.php` (completo):

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Sync\Fixtures;

use Illuminate\Contracts\Auth\Authenticatable;

/** `shared` donde cada usuario solo ve lo suyo: el caso del reproductor M-1 de la auditoría. */
final class RematePullPorDuenoPolicy
{
    public function viewAny(Authenticatable $user): bool
    {
        return true;
    }

    public function view(Authenticatable $user, RematePullCompartido $remate): bool
    {
        return (int) $remate->getAttribute('owner_id') === (int) $user->getAuthIdentifier();
    }
}
```

`tests/Declarativo/Sync/SyncPullPrivacidadTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Hefesto\Declarativo\Sync\SyncPullController;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePullCompartido;
use Hefesto\Php\Tests\Declarativo\Sync\Fixtures\RematePullPorDuenoPolicy;
use Hefesto\Php\Tests\Declarativo\Sync\SyncPullTestCase;
use Illuminate\Support\Facades\Gate;

uses(SyncPullTestCase::class);

beforeEach(function () {
    Gate::policy(RematePullCompartido::class, RematePullPorDuenoPolicy::class);
});

it('M-1 invertido: el cursor no deja leer id ni updated_at de ninguna fila, tampoco de las negadas', function () {
    $this->sembrar(1, 8, '2026-11-27 10:00:00');
    $this->sembrar(2, 7, '2026-11-27 11:00:00');
    $this->sembrar(3, 7, '2026-11-27 11:30:00');

    $r = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1])->assertOk();

    expect(self::ids($r))->toBe([self::id(2)])->and($r->json('has_more'))->toBeTrue();
    $cursor = (string) $r->json('next_cursor');
    $crudo = (string) base64_decode(strtr($cursor, '-_', '+/'));
    foreach ([self::id(1), self::id(2), '2026-11-27', '10:00:00', '11:00:00', 'RemateCompartido', 'user:7'] as $secreto) {
        expect($cursor)->not->toContain($secreto)->and($crudo)->not->toContain($secreto);
    }

    $r = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1, 'cursor' => $cursor])->assertOk();
    expect(self::ids($r))->toBe([self::id(3)])->and($r->json('has_more'))->toBeFalse();
});

it('una página solo de filas negadas responde igual que una tabla vacía', function () {
    $vacia = $this->actingAs($this->usuario(7))->descargar('RemateCompartido')->assertOk()->json();
    $this->sembrar(1, 8, '2026-11-27 10:00:00');
    $this->sembrar(2, 8, '2026-11-27 10:00:01');

    foreach ([1, 100] as $limite) {
        $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => $limite])->assertOk()
            ->assertExactJson(['records' => [], 'next_cursor' => null, 'has_more' => false]);
    }
    expect($vacia)->toBe(['records' => [], 'next_cursor' => null, 'has_more' => false]);
});

it('con cursor, filas negadas nuevas no cambian la respuesta ni cuentan en has_more', function () {
    $this->sembrar(1, 7, '2026-11-27 09:00:00');
    $cursor = $this->actingAs($this->usuario(7))->descargar('RemateCompartido')->json('next_cursor');
    $this->sembrar(2, 8, '2026-11-27 10:00:00');
    $this->sembrar(3, 8, '2026-11-27 10:00:01');

    // Igual que «no hay nada nuevo»: vacía, mismo cursor, has_more false.
    $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1, 'cursor' => $cursor])->assertOk()
        ->assertExactJson(['records' => [], 'next_cursor' => $cursor, 'has_more' => false]);

    // Una visible seguida de una negada: has_more no cuenta la negada.
    $this->sembrar(4, 7, '2026-11-27 10:00:02');
    $this->sembrar(5, 8, '2026-11-27 10:00:03');
    $r = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1, 'cursor' => $cursor])->assertOk();
    expect(self::ids($r))->toBe([self::id(4)])->and($r->json('has_more'))->toBeFalse();
});

it('cada respuesta trae un cursor distinto (nonce aleatorio) y los dos valen', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00');
    $this->sembrar(2, 7, '2026-11-27 10:00:01');

    $a = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1])->json('next_cursor');
    $b = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1])->json('next_cursor');

    expect($a)->not->toBe($b);
    foreach ([$a, $b] as $c) {
        expect(self::ids($this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['cursor' => $c])->assertOk()))->toBe([self::id(2)]);
    }
});

it('tras MAX_EXAMINED filas negadas seguidas corta la página y la siguiente avanza sin trabarse', function () {
    for ($n = 1; $n <= SyncPullController::MAX_EXAMINED + 1; $n++) {
        $this->sembrar($n, 8, '2026-11-27 10:00:00');
    }
    $this->sembrar(SyncPullController::MAX_EXAMINED + 2, 7, '2026-11-27 10:00:01');

    $r = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1])->assertOk();
    expect($r->json('records'))->toBe([])->and($r->json('has_more'))->toBeTrue();

    $r = $this->actingAs($this->usuario(7))->descargar('RemateCompartido', ['limit' => 1, 'cursor' => $r->json('next_cursor')])->assertOk();
    expect(self::ids($r))->toBe([self::id(SyncPullController::MAX_EXAMINED + 2)])->and($r->json('has_more'))->toBeFalse();
});
```

`SyncPullHttpTest.php`: reemplazar el test de `:119-128` por:

```php
it('omite lo que la policy view niega sin delatarlo: ni en records, ni en has_more, ni en el cursor', function () {
    $this->sembrar(1, 7, '2026-11-27 10:00:00', 1, ['titulo' => 'Oculto por la policy']);
    $this->sembrar(2, 7, '2026-11-27 10:00:01');
    $this->sembrar(3, 7, '2026-11-27 10:00:02', 1, ['titulo' => 'Oculto también']);

    $r = $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1])->assertOk();
    expect(self::ids($r))->toBe([self::id(2)])->and($r->json('has_more'))->toBeFalse();

    $cursor = $r->json('next_cursor');
    $this->actingAs($this->usuario())->descargar('RemateSync', ['limit' => 1, 'cursor' => $cursor])->assertOk()
        ->assertExactJson(['records' => [], 'next_cursor' => $cursor, 'has_more' => false]);
});
```

`ReadmeSyncTest.php`, tercer test (`'el README documenta la descarga de cambios'`): en la lista, reemplazar `'HMAC'`
por `'XChaCha20-Poly1305'` y agregar al final de la lista `'ext-sodium'`, `'APP_PREVIOUS_KEYS'`, `'app.previous_keys'`,
`'MAX_EXAMINED'`, `"\$table->index(['updated_at', 'id'])"`, `'última fila entregada'`. Cambiar el `expect` final por:

```php
    expect($readme)->not->toContain('no está implementada')->not->toContain('firmada con HMAC')
        ->not->toContain('pero el cursor avanza');
```

### Implementación

`SyncPullController.php`:

- Constantes nuevas después de `MAX_LIMIT`:

```php
    /** Filas examinadas (entregadas o negadas por `view`) como máximo por petición. */
    public const int MAX_EXAMINED = 1000;

    /** Filas por consulta al recorrer. */
    private const int SCAN_CHUNK = 100;
```

- Docblock de la clase: `GET /api/v1/sync/pull`: descarga paginada por (updated_at, id) con cursor cifrado. Falla
  cerrado en cada paso. Lo que `view` niega no se delata: el cursor queda en la última fila entregada.
- Desde `$model = $entity->newModel();` (`:69`) hasta antes de `$response = new JsonResponse(` (`:112`), reemplazar por:

```php
        $model = $entity->newModel();
        // El dueño va SIEMPRE antes del cursor: ningún cursor abre filas de otro.
        if ($entity->pull === SyncEntity::PULL_OWNED && (! $model instanceof SyncPullScope || $user === null)) {
            return self::error('forbidden', 403);
        }
        // Horizonte fijo para toda la petición: lo escrito en el segundo en curso espera (README, «segundo en curso»).
        $horizon = $model->fromDateTime(Date::now()->startOfSecond());
        $chunk = max($limit + 1, self::SCAN_CHUNK);

        /** @var list<Model> $visible */
        $visible = [];
        $examined = 0;
        $position = $cursor;
        $capped = false;
        do {
            $rows = $this->scan($entity, $model, $user, $horizon, $position, $chunk);
            foreach ($rows as $row) {
                $examined++;
                $position = self::positionOf($model, $row);
                if ($public || $this->allows($user, 'view', $row)) {
                    $visible[] = $row;
                    if (count($visible) > $limit) {
                        break 2;
                    }
                }
                if ($examined >= self::MAX_EXAMINED) {
                    $capped = true;
                    break 2;
                }
            }
        } while ($rows->count() === $chunk);

        $delivered = array_slice($visible, 0, $limit);
        $records = array_map(static fn (Model $row): array => self::record($entity, $row), $delivered);
        $hasMore = count($visible) > $limit || $capped;

        // Ancla: la última fila ENTREGADA, así ni el cursor ni has_more delatan filas negadas. Solo al topar
        // MAX_EXAMINED avanza sobre las negadas para no trabarse (va cifrado: no se ve sobre cuál).
        $anchor = $delivered === [] ? null : self::positionOf($model, $delivered[count($delivered) - 1]);
        if ($capped) {
            $anchor = $position;
        }
        $next = $anchor?->encode($entity->manifest->entity, $subject, $key) ?? (is_string($rawCursor) ? $rawCursor : null);
```

  (`$updatedAt`/`$keyName` dejan de usarse en `__invoke`: borrarlos de ahí.)

- Métodos privados nuevos (antes de `allows`):

```php
    /**
     * Un trozo de filas después de `$after`, en orden (updated_at, id), con el dueño (owned) y el horizonte aplicados.
     *
     * @return Collection<int, Model>
     */
    private function scan(SyncEntity $entity, Model $model, ?Authenticatable $user, ?string $horizon, ?PullCursor $after, int $size): Collection
    {
        $updatedAt = (string) $model->getUpdatedAtColumn();
        $keyName = $model->getKeyName();
        $query = $model->newQuery()->withoutGlobalScope(SoftDeletingScope::class);
        if ($entity->pull === SyncEntity::PULL_OWNED) {
            if (! $model instanceof SyncPullScope || $user === null) {
                // Inalcanzable: __invoke ya respondió 403. Falla cerrado si alguien cambia el orden.
                throw new SyncMisconfigured('owned requiere SyncPullScope y usuario');
            }
            $model->applySyncPullScope($query, $user);
        }
        $query->whereNotNull($updatedAt)->where($updatedAt, '<', $horizon);
        if ($after !== null) {
            $query->where(static function (Builder $q) use ($updatedAt, $keyName, $after): void {
                $q->where($updatedAt, '>', $after->updatedAt)
                    ->orWhere(static function (Builder $q) use ($updatedAt, $keyName, $after): void {
                        $q->where($updatedAt, '=', $after->updatedAt)->where($keyName, '>', $after->id);
                    });
            });
        }
        // En sentencias sueltas: encadenadas, `get()` se tipa como el del query builder base (stdClass).
        $query->orderBy($updatedAt);
        $query->orderBy($keyName);
        $query->limit($size);

        return $query->get();
    }

    private static function positionOf(Model $model, Model $row): PullCursor
    {
        return new PullCursor(self::scalar($row->getRawOriginal((string) $model->getUpdatedAtColumn())), self::scalar($row->getKey()));
    }
```

  Agregar `use Illuminate\Database\Eloquent\Collection;`. Si PHPStan tipa distinto el retorno de `fromDateTime` o de
  `get()`, ajustar SOLO las anotaciones/tipos de `scan` (no la lógica ni el orden de las condiciones).

`README.md`, sección «Descarga»: reemplazar el bullet `:294-296` («El cursor es opaco: …») y el `:300` («Lo que `view`
niega se omite, pero el cursor avanza…») por estos tres, tal cual:

```markdown
- El cursor es opaco: posición `(updated_at, id)` cifrada y autenticada (XChaCha20-Poly1305 de `ext-sodium`, nonce
  aleatorio) con una clave derivada de `app.key`; la entidad y el usuario (o anónimo) van como datos asociados. El
  cliente no puede leerlo ni moverlo. Un cursor adulterado, de otra entidad, de otro usuario o del formato anterior
  (firmado sin cifrar) es 400 y el cliente parte de cero. Vale también uno cifrado con una clave de
  `app.previous_keys` (`APP_PREVIOUS_KEYS`): rotar `APP_KEY` no invalida los cursores en circulación; sacar la clave
  de la lista sí (los clientes vuelven a descargar desde cero). Sin `app.key` o sin `ext-sodium` falla cerrado.
- Lo que `view` niega se omite sin delatarse: el cursor queda en la última fila entregada y la lectura sigue sobre
  las filas negadas hasta `SyncPullController::MAX_EXAMINED` (1000) filas examinadas por petición. Una página solo de
  filas negadas responde igual que «no hay nada nuevo». Solo al topar ese máximo `has_more` es `true` con menos
  registros de los pedidos (fuga acotada: dice que hay al menos 1000 filas seguidas que el usuario no ve). Si un
  usuario pierde el permiso, su copia local no se borra.
- Índice requerido: la descarga filtra y ordena por `(updated_at, id)` con keyset; sin índice compuesto cada página
  recorre la tabla. En la migración de la tabla del modelo: `$table->index(['updated_at', 'id']);` (con `owned`,
  mejor uno que empiece por la columna del dueño, p. ej. `$table->index(['owner_id', 'updated_at', 'id']);`). El
  paquete no lo crea: la tabla es de la app.
```

### Verificación

```bash
bash $S/verificar.sh md-sync-pull-fix 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncPullPrivacidadTest.php tests/Declarativo/Sync/SyncPullHttpTest.php tests/Declarativo/Sync/ReadmeSyncTest.php'
```
Esperado: Pest falla (`MAX_EXAMINED` indefinido; página con `has_more=true` sin registros; README sin
`XChaCha20-Poly1305`); `verificar.sh --rojo` sale 0.

```bash
bash $S/verificar.sh md-sync-pull-fix 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'
```
Esperado: toda `tests/Declarativo/Sync` en verde (paginación con empates, horizonte, tombstones, `public`, límites y
throttle siguen igual), PHPStan `[OK] No errors`, Pint `passed`; salida 0.

Criterios: el reproductor de la auditoría, corrido a mano contra este árbol, falla en su `expect($body['i'])` (no es
JSON legible): opcional, no se copia al repo. Ningún test de `SyncPullHttpTest` cambia salvo los dos nombrados en las
tareas 1 y 2.

## Tarea 3: cliente — `save()` concurrente no se pisa (B-1) y lo descargado se valida (B-2)

**Modelo constructor sugerido: sonnet.**

Archivos:

- Modificar `packages/hefesto-mobile-ui/src/outbox/engine.ts`.
- Modificar `packages/hefesto-mobile-ui/tests/outbox-pull.test.ts`.
- Modificar `packages/hefesto-mobile-ui/README.md` (sección «Descarga», `:93-100`).

### Tests primero

`tests/outbox-pull.test.ts`:

- Imports: agregar `type Validator` al import de `'../src/types'` (queda `import type { LoadedManifest, Validator } from '../src/types';`).
- `setup()` (`:87-103`): agregar `validator?: Validator` a `opts` y usar `validator: opts.validator ?? recordingValidator().validator`.
- `:113`: el `toEqual` pasa a `{ pages: 3, stored: 5, deleted: 0, held: [], stale: 0, invalid: [], failed: false, complete: true }`.
- Agregar al final del `describe('descarga de cambios (md-sync-pull)', …)` (antes de su `});`):

```ts
  it('un save() concurrente a mitad de página no se pisa: el outbox se vuelve a mirar antes de escribir', async () => {
    const srv = server();
    const base = new IndexedDbAdapter({ dbName: `pull-${++n}`, key: await generateStorageKey(), indexedDB: new IDBFactory() });
    let during: (() => Promise<void>) | null = null;
    // Doble de almacenamiento: al pedir la versión de mid(1) —ya calculado el held de la página— corre `during`.
    const storage = new Proxy(base, {
      get(target, prop) {
        if (prop === 'getServerVersion') {
          return async (entity: string, id: string): Promise<number | null> => {
            const hook = during;
            if (hook !== null && id === mid(1)) {
              during = null;
              await hook();
            }
            return target.getServerVersion(entity, id);
          };
        }
        const value: unknown = Reflect.get(target, prop, target);
        return typeof value === 'function' ? (value as (...args: unknown[]) => unknown).bind(target) : value;
      },
    }) as StorageAdapter;
    const { engine, remate } = await setup({ storage, srv });
    srv.put('RemateCierre', mid(1), 1, REMATE);
    srv.put('RemateCierre', mid(2), 1, REMATE);
    await engine.pull('RemateCierre');
    srv.put('RemateCierre', mid(1), 2, { ...REMATE, titulo: 'Servidor 1 v2' });
    srv.put('RemateCierre', mid(2), 2, { ...REMATE, titulo: 'Servidor 2 v2' });
    let saved: unknown = null;
    during = async () => {
      saved = await engine.save('RemateCierre', 'update', mid(2), { titulo: 'Edición concurrente' });
    };

    const report = await engine.pull('RemateCierre');

    expect(saved).toMatchObject({ ok: true });
    expect(report).toMatchObject({ stored: 1, held: [mid(2)], failed: false, complete: true });
    expect((await storage.getRecord(remate, mid(1)))?.data.titulo).toBe('Servidor 1 v2');
    expect((await storage.getRecord(remate, mid(2)))?.data.titulo).toBe('Edición concurrente');
    expect(await storage.getServerVersion('RemateCierre', mid(2))).toBe(1);
    expect((await storage.listOutbox()).map((e) => [e.op, e.recordId])).toEqual([['update', mid(2)]]);
  });

  it('valida cada registro descargado (modo completo, now del motor) y descarta lo inválido sin tocar lo local', async () => {
    const calls: Array<{ manifest: string; payload: unknown; now: string; partial: boolean }> = [];
    const validator: Validator = (manifest, payload, now, partial) => {
      calls.push({ manifest, payload, now, partial });
      return (payload as Record<string, unknown>).titulo === 'Inválido'
        ? { valid: false, errors: [{ field: 'titulo', rule: 'min_length' }] }
        : { valid: true, errors: [] };
    };
    const { engine, storage, srv, remate } = await setup({ validator });
    await storage.putRecord(remate, { id: mid(3), entity: 'RemateCierre', version: 1, updatedAt: '2026-11-26T12:00:00.000Z', data: { ...REMATE, titulo: 'Local v1' } });
    await storage.putServerVersion('RemateCierre', mid(3), 1);
    srv.put('RemateCierre', mid(1), 1, REMATE);
    srv.put('RemateCierre', mid(2), 1, { ...REMATE, titulo: 'Inválido', es_admin: true });
    srv.put('RemateCierre', mid(3), 2, { ...REMATE, titulo: 'Inválido' });

    const report = await engine.pull('RemateCierre');

    expect(report).toMatchObject({ stored: 1, invalid: [mid(2), mid(3)], failed: false, complete: true });
    expect((await storage.listRecords(remate)).map((r) => [r.id, r.version, r.data.titulo])).toEqual([[mid(1), 1, REMATE.titulo], [mid(3), 1, 'Local v1']]);
    expect(await storage.getServerVersion('RemateCierre', mid(2))).toBeNull();
    expect(await storage.getServerVersion('RemateCierre', mid(3))).toBe(1);
    expect(calls).toHaveLength(3);
    // Se valida lo que se guardaría (sin claves fuera del manifiesto), completo y con el reloj del motor.
    expect(calls[1]).toEqual({ manifest: remate.raw, payload: { ...REMATE, titulo: 'Inválido' }, now: new Date(1_000_000).toISOString(), partial: false });
  });

  it('no descarta por errores que lo descargado no puede corregir (encrypt, reglas de reloj); sí ante otros, sin errores o si el validador lanza', async () => {
    const validator: Validator = (_manifest, payload) => {
      const titulo = (payload as Record<string, unknown>).titulo;
      if (titulo === 'Sin cifrado local') return { valid: false, errors: [{ field: 'ticket_estimado_clp', rule: 'required' }] };
      if (titulo === 'Vencido') return { valid: false, errors: [{ field: 'expira_en', rule: 'future_date' }] };
      if (titulo === 'Mixto') return { valid: false, errors: [{ field: 'expira_en', rule: 'future_date' }, { field: 'descuento_pct', rule: 'range' }] };
      if (titulo === 'Sin errores') return { valid: false, errors: [] };
      if (titulo === 'Lanza') throw new Error('validador roto');
      return { valid: true, errors: [] };
    };
    const { engine, storage, srv, secreto } = await setup({ validator });
    const sinTicket: Record<string, unknown> = { ...REMATE };
    delete sinTicket.ticket_estimado_clp;
    ['Sin cifrado local', 'Vencido', 'Mixto', 'Sin errores', 'Lanza'].forEach((titulo, i) => srv.put('RemateSecreto', mid(i + 1), 1, { ...sinTicket, titulo }));

    const report = await engine.pull('RemateSecreto');

    expect(report).toMatchObject({ stored: 2, invalid: [mid(3), mid(4), mid(5)], failed: false, complete: true });
    expect((await storage.listRecords(secreto)).map((r) => r.id)).toEqual([mid(1), mid(2)]);
    expect(await storage.getServerVersion('RemateSecreto', mid(3))).toBeNull();
  });
```

### Implementación (`src/outbox/engine.ts`)

- Import: `import type { LoadedManifest, ValidationError, ValidationOutcome, Validator } from '../types';`.
- `PullReport` (`:35-36`): doc `/** held: ids con mutaciones en el outbox que no se tocaron; stale: registros con una
  versión guardada más nueva; invalid: ids descartados porque no validan. */` y tipo
  `{ pages: number; stored: number; deleted: number; held: string[]; stale: number; invalid: string[]; failed: boolean; complete: boolean }`.
- Constante nueva junto a `MAX_RECORD_ID_LENGTH`:

```ts
/** Reglas que no se re-evalúan sobre lo descargado: dependen del reloj y el servidor ya las validó al escribir. */
const PULL_SKIPPED_RULES: ReadonlySet<string> = new Set(['future_date']);

/** Ids con mutaciones en el outbox de una entidad, y el contador de escrituras locales con el que se leyeron. */
interface HeldView { ids: ReadonlySet<string>; epoch: number }
```

- Campos nuevos de la clase: `private readonly writeLocks = new Map<string, Promise<void>>();` y
  `private readonly writeEpochs = new Map<string, number>();`.
- `save()`: lo que hoy va desde `let id: string;` (`:213`) hasta el `return { ok: true, … }` (`:230`) pasa a ir dentro de
  `return this.exclusive(entity, async (): Promise<SaveResult> => { … })`, con `this.bumpEpoch(entity);` justo después
  del `await this.storage.writeWithOutbox(...)`. La validación y el step-up quedan antes, fuera del candado.
- `remove()`: `await this.exclusive(entity, async () => { await this.storage.writeWithOutbox(...); this.bumpEpoch(entity); });`
  (el `entry` se arma antes, igual que hoy).
- `runPull()` `:282`: reemplazar la línea de `held` por
  `const epoch = this.epoch(entity); const held: HeldView = { epoch, ids: await this.queuedIds(entity) };`
  (el contador se lee ANTES de `listOutbox`), y el `report` inicial suma `invalid: []`.
- `applyPulled()` (reemplazo completo; mantiene el orden held → stale → tombstone/registro):

```ts
  private async applyPulled(manifest: LoadedManifest, record: PullRecord, held: HeldView, report: PullReport): Promise<void> {
    const { entity } = manifest;
    const id = record.record_id;
    if (held.ids.has(id)) {
      OfflineOutboxEngine.markHeld(report, id);
      return;
    }
    // Fuera del candado: lecturas. Dentro, solo re-mirar el outbox y escribir.
    const known = await this.storage.getServerVersion(entity, id);
    if (known !== null && known > record.version) {
      report.stale += 1;
      return;
    }
    if (record.deleted) {
      await this.exclusive(entity, async () => {
        if (await this.stillHeld(entity, id, held)) {
          OfflineOutboxEngine.markHeld(report, id);
          return;
        }
        await this.storage.deleteRecord(manifest, id);
        await this.storage.putServerVersion(entity, id, null);
        report.deleted += 1;
      });
      return;
    }
    const local = await this.storage.getRecord(manifest, id);
    const payload = record.payload ?? {};
    const data: Record<string, unknown> = {};
    for (const { name, security } of manifest.fields) {
      // Un campo `encrypt` solo puede venir de lo local: nunca se toma del servidor.
      const source = security.encrypt ? local?.data ?? {} : payload;
      if (Object.hasOwn(source, name)) {
        data[name] = source[name];
      }
    }
    if (!this.pulledValid(manifest, data)) {
      if (!report.invalid.includes(id)) {
        report.invalid.push(id);
      }
      return;
    }
    await this.exclusive(entity, async () => {
      if (await this.stillHeld(entity, id, held)) {
        OfflineOutboxEngine.markHeld(report, id);
        return;
      }
      // Registro primero, versión después: una caída entre ambos deja la versión vieja y la próxima edición es
      // `conflict`, nunca una escritura sobre datos no vistos.
      await this.storage.putRecord(manifest, { id, entity, version: record.version, updatedAt: new Date(this.now()).toISOString(), data });
      await this.storage.putServerVersion(entity, id, record.version);
      report.stored += 1;
    });
  }

  private static markHeld(report: PullReport, id: string): void {
    if (!report.held.includes(id)) {
      report.held.push(id);
    }
  }

  /** Dentro del candado: si hubo una escritura local en la entidad desde que se leyó el outbox, se vuelve a leer. */
  private async stillHeld(entity: string, id: string, held: HeldView): Promise<boolean> {
    const epoch = this.epoch(entity);
    if (epoch !== held.epoch) {
      held.ids = await this.queuedIds(entity);
      held.epoch = epoch;
    }
    return held.ids.has(id);
  }

  private async queuedIds(entity: string): Promise<Set<string>> {
    return new Set((await this.storage.listOutbox()).filter((e) => e.entity === entity).map((e) => e.recordId));
  }

  /**
   * Lo descargado se valida completo con el reloj del motor. No cuentan los errores de campos `encrypt` (el servidor
   * nunca los envía) ni los de reglas de reloj. `valid: false` sin errores o un validador que lanza: no pasa.
   */
  private pulledValid(manifest: LoadedManifest, data: Record<string, unknown>): boolean {
    const encrypted = new Set(manifest.fields.filter((f) => f.security.encrypt).map((f) => f.name));
    let outcome: ValidationOutcome;
    try {
      outcome = this.validator(manifest.raw, data, new Date(this.now()).toISOString(), false);
    } catch {
      return false;
    }
    if (outcome.valid) {
      return true;
    }
    return outcome.errors.length > 0 && outcome.errors.every((e) => encrypted.has(e.field) || PULL_SKIPPED_RULES.has(e.rule));
  }

  /**
   * Serializa por entidad las escrituras locales de `save`/`remove` y las de la descarga. Solo dentro de esta
   * instancia: otra instancia (otra pestaña) no comparte el candado.
   */
  private async exclusive<T>(entity: string, fn: () => Promise<T>): Promise<T> {
    const previous = this.writeLocks.get(entity) ?? Promise.resolve();
    let release: () => void = () => {};
    const mine = new Promise<void>((resolve) => {
      release = resolve;
    });
    const tail = previous.then(() => mine);
    this.writeLocks.set(entity, tail);
    await previous;
    try {
      return await fn();
    } finally {
      release();
      if (this.writeLocks.get(entity) === tail) {
        this.writeLocks.delete(entity);
      }
    }
  }

  private bumpEpoch(entity: string): void {
    this.writeEpochs.set(entity, this.epoch(entity) + 1);
  }

  private epoch(entity: string): number {
    return this.writeEpochs.get(entity) ?? 0;
  }
```

  `HeldView.ids` es `ReadonlySet` pero la propiedad es reasignable (sin `readonly`). Si `tsc` marca `release` como
  usado antes de asignar, mantener el inicializador `() => {}` (no usar `!`).

`README.md` (mobile-ui), sección «Descarga»: agregar al final del párrafo de `:95-100`, tal cual:

```markdown
Cada registro descargado se valida con el `Validator` inyectado (modo completo, `now` del motor) sobre lo que se
guardaría; si no valida va a `invalid` y no se toca lo local ni su versión. No cuentan los errores de campos
`encrypt` (el servidor nunca los envía) ni los de reglas de reloj (`future_date`: el servidor la validó al
escribir). Las escrituras de la descarga y las de `save()`/`remove()` se serializan por entidad dentro de la
instancia del motor, y el outbox se vuelve a leer si hubo una escritura local desde que se leyó: una edición
concurrente nunca se pisa. Otra instancia del motor (otra pestaña) no comparte ese candado.
```

### Verificación

```bash
bash $S/verificar.sh md-sync-pull-fix 3 --rojo 'cd packages/hefesto-mobile-ui && npx vitest run tests/outbox-pull.test.ts'
```
Esperado: fallan los tres tests nuevos (el `save` concurrente queda pisado: título «Servidor 2 v2» y versión 2; no
hay `invalid`; el validador no se llama) y el `toEqual` de `:113` (falta `invalid`); `verificar.sh --rojo` sale 0.

```bash
bash $S/verificar.sh md-sync-pull-fix 3 'cd packages/hefesto-mobile-ui && npx vitest run && npx tsc --noEmit'
```
Esperado: Vitest todo en verde (incluidos `outbox-engine`, `outbox-version` y `exports` sin cambios), `tsc` sin
salida; salida 0.

Criterios: `getServerVersion`/`getRecord` de `applyPulled` fuera de `exclusive` (si no, el test B-1 se cuelga);
`exports.test.ts` no cambia; `StorageAdapter` no cambia.

## Tarea 4: verificación final

**Modelo constructor sugerido: haiku.**

Sin cambios de código. Correr en serie, primero con la etiqueta `4` y luego los mismos con `final`:

```bash
bash $S/verificar.sh md-sync-pull-fix 4 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'
bash $S/verificar.sh md-sync-pull-fix 4 'cd packages/hefesto-php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh md-sync-pull-fix 4 'cd packages/hefesto-php && vendor/bin/pint --test'
bash $S/verificar.sh md-sync-pull-fix 4 'cd packages/hefesto-mobile-ui && npm test'
bash $S/verificar.sh md-sync-pull-fix 4 'cd packages/hefesto-mobile-ui && npx tsc --noEmit'
bash $S/verificar.sh md-sync-pull-fix 4 'red-team-fuzzer .'
bash $S/verificar.sh md-sync-pull-fix 4 'universal-pattern-detector --with-semgrep .'
```

y los siete idénticos con `final` en lugar de `4`.

Esperado: Pest del paquete completo en verde (0 failed), PHPStan `[OK] No errors`, Pint `passed`, Vitest en verde,
`tsc` sin salida, `red-team-fuzzer` sin hallazgos ALTO, `universal-pattern-detector` salida 0. Si un escáner sale 1
por un hallazgo alto en código de este plan, se corrige en la tarea que lo introdujo y se repite su verificación.

Criterios: `git status --short` limpio (nada de `vendor/`, `node_modules/` ni temporales); `git diff 32c8bac --stat`
solo toca archivos nombrados en las tareas 1 a 3 (más `verificacion.txt`/`reporte.md` de este carril); ningún enlace
simbólico nuevo (`git diff 32c8bac --summary | grep -c "mode 120000"` da 0); sin `data-py/.venv`. El constructor queda
autorizado a escribir `.superpowers/minimax/md-sync-pull-fix/reporte.md` con commits, rojos, verdes y observaciones.

## Fuera de alcance

- Pérdida de permisos o cambio de dueño en el cliente (la copia local de lo que ya no se ve no se borra; sigue
  documentado), dispositivo compartido entre usuarios (cursores, versiones y registros locales por usuario).
- Candado entre instancias del motor (otra pestaña, otro proceso) y la carrera de `learnVersion` del `flush` con la
  descarga: el candado de la Tarea 3 es por instancia.
- Canales laterales de tiempo (una página con filas negadas tarda más que una vacía) y el tope de
  `MAX_EXAMINED` como configuración.
- Stub de migración publicable para el índice (la tabla es de la app) y cualquier chequeo de índices al arrancar.
- Reevaluar `future_date`/otras reglas de reloj sobre lo descargado; reintentar automáticamente lo descartado.
- Push, PR, merge, CI y workflows (incluido `motor-declarativo.yml`); `CHANGELOG.md`; dependencias nuevas, locks y
  `package.json` (la única edición de manifiestos es `ext-sodium` en `packages/hefesto-php/composer.json`).
- `~/.claude/skills/**` y `.superpowers/**` salvo `verificacion.txt` (vía `verificar.sh`) y `reporte.md`.
- Enlaces simbólicos fuera del repo, `data-py/.venv` en el worktree, prototipos en `/tmp` (si hacen falta, bajo
  `~/ai-worktrees/papelera/`).

PLAN_LISTO
