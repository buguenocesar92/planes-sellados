# Plan: cms-webhook-dedup-contenido (pedido por el coordinador el 2026-12-01, después de cms-webhook-firma-inequivoca)

Repo `hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-cms-webhook-dedup-contenido`, rama
`feature/cms-webhook-dedup-contenido`, creada desde `feature/cms-webhook-firma-inequivoca`. Antes de construir se
rebasa sobre esa rama ya construida y aprobada; se sella recién entonces. Entidad: Hefesto. Zona sensible
(autenticación del webhook, migración): crítica de Copilot antes de sellar.

Objetivo: el outbox deja de tratar como duplicado un `event_id` repetido con otro cuerpo. Se guarda el hash del
cuerpo firmado junto al `event_id`; mismo `event_id` y mismo cuerpo → 200 idempotente; mismo `event_id` y cuerpo
distinto → 409, sin encolar y con un aviso en el log (solo hashes). Además, el contrato OpenAPI del webhook pasa a
describir las respuestas reales.

## Requisito previo (comprobar antes de la Tarea 1)

La rama ya rebasada sobre `feature/cms-webhook-firma-inequivoca` aprobada debe traer la firma v2:
`grep -q 'function signV2' app/Services/HeadlessApi/CmsWebhookSignature.php && grep -q "'v2='" app/Services/HeadlessApi/CmsWebhookSignature.php`.
Si falla, el constructor escribe `bloqueo.md` y no sigue.

Dependencias (el worktree no trae `vendor/`): `test -f vendor/autoload.php || ~/bin/carga-segura cwdc-composer -- composer install --no-interaction --no-scripts`,
y `composer dump-autoload --no-scripts` si `vendor/` queda a medias. Si falla, `bloqueo.md` y parar; nunca `docker`.
`generate-api-client.mjs` solo importa módulos `node:` y no necesita `node_modules`.

## Diagnóstico

1. `app/Services/HeadlessApi/CloudflareGitRebuilder.php:155-178` (`storeOutbox`) hace `firstOrCreate(['event_id' =>
   $eventId], …)`; si la fila existe la devuelve tal cual. En Laravel v13.42.0 `firstOrCreate` hace un SELECT y luego
   `createOrFirst` (`vendor/.../Eloquent/Builder.php:753-778`): el INSERT va en un savepoint y, si choca con el índice
   único, el propio `createOrFirst` atrapa `UniqueConstraintViolationException` y devuelve la fila ajena con
   `wasRecentlyCreated = false`. El `catch (QueryException)` de `:172-176` solo se alcanza si `createOrFirst` relanza.
   `enqueueWebhook` (`:50-68`) marca `duplicate = ! wasRecentlyCreated` sin comparar contenido: un `event_id` reusado
   con otro cuerpo responde 200 «duplicate» y el evento nuevo se pierde en silencio.
2. El controlador (`app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:53-55`) responde 200 si `duplicate`,
   202 si no. Guarda un payload normalizado (`resource`, `action`, `key`, `source`), no el cuerpo crudo.
3. Tabla `headless_rebuild_outbox` (`database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php`):
   `event_id` único, sin columna de hash. El modelo `app/Models/HeadlessRebuildOutbox.php:24-28` (`$fillable`).
   `storeOutbox` también lo usa el encolado interno con `Str::uuid()` (`CloudflareGitRebuilder.php:26`): ahí no hay
   cuerpo firmado.
4. Contrato `schemas/openapi/headless-v1.json`, operación `/webhooks/cms` (`receiveCmsRebuildWebhook`): declara
   200/202/401/404/422 y usa `components.responses.Unauthorized` (descripción «Bearer Token», esquema `ErrorResponse`
   con `error` y `message` obligatorios). La realidad:
   - 401 del controlador: `{"error": "<código>"}` sin `message` (`CmsRebuildWebhookController.php:29-31`);
   - 404 `{"error": "rebuild_disabled"}` sin `message` (`:23-25`);
   - 422 `{"error": "invalid_payload", "messages": {...}}` (`:41-43`);
   - 403 `network_restricted` con `error` y `message` (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:31-35,113-125`),
     no declarado;
   - 429 de `throttle:60,1` (`routes/api.php:34-37`), no declarado; su cuerpo es el de Laravel,
     `{"message": "Too Many Attempts."}` (sin `error`), así que no cabe en `WebhookError`;
   - 409 nuevo (este plan).
   La copia `presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json` debe quedar idéntica, y el cliente
   generado se regenera con su script (`package.json` → `api:generate` / `api:check`; ver `docs/HEADLESS-API-OPENAPI.md:76-79`).

## Diseño

- Columna nueva `body_sha256` `char(64)` nullable (migración nueva; no se edita la de octubre). `null` en filas
  antiguas y en el encolado interno.
- `enqueueWebhook(string $eventId, array $payload, string $bodySha256)`: el controlador le pasa
  `hash('sha256', $request->getContent())` (los mismos bytes que verificó la firma).
- Si la fila ya existe: `body_sha256` igual → duplicado (200, como hoy); `body_sha256` distinto → conflicto; fila
  antigua con `body_sha256 = null` → duplicado (no hay con qué comparar; se documenta).
- El conflicto no despacha nada y el controlador responde 409 `{"error": "event_id_conflict"}`. Aviso con huellas
  CON CLAVE (un SHA-256 sin clave de un valor predecible se revierte probando candidatos):
  `$huella = fn (string $v): string => substr(hash_hmac('sha256', $v, (string) config('app.key')), 0, 16);`
  `Log::warning('cms_webhook_event_id_conflicto', ['event_id' => $huella($eventId), 'cuerpo_guardado' =>
  $huella($guardado), 'cuerpo_recibido' => $huella($recibido)])`, con `$guardado`/`$recibido` los `body_sha256`.
  Nunca el `event_id`, el cuerpo ni la firma en claro. La columna `body_sha256` sí es SHA-256 sin clave: no sale del
  servidor y la base ya guarda el payload normalizado.
- La carrera la resuelve `createOrFirst` (devuelve la fila ajena con `wasRecentlyCreated = false`): la comparación vive
  en `enqueueWebhook` sobre toda fila no nueva, sin depender del `catch`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una columna y una comparación en un método existente.

## Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **Prohibido `docker`** en cualquier forma, y prohibido inspeccionar contenedores o procesos ajenos.
- **Prohibido leer el entorno o las credenciales de otros** (`.env`, `.env.host`, `~/.config/*`, `~/.ssh`, tokens).
- **Prohibido editar `verificacion.txt` a mano**: solo lo escribe `verificar.sh`.
- **El motor de pruebas queda fijo**: no se tocan `phpunit.xml`, `tests/Pest.php`, `tests/bootstrap.php`, la
  configuración de Pest/PHPStan/Pint, el arnés `.superpowers/` ni `~/.claude/skills/`, ni versiones.
- **Lo que necesita contenedor lo corre el ARQUITECTO.** Los tests con base de datos (`tools/dev/test-aislado.sh`) los
  lanza el arquitecto por `carga-segura` con `verificar.sh`; los pasos marcados **[ARQUITECTO]** el constructor no los
  ejecuta. El constructor commitea primero los tests y se detiene para que el arquitecto corra el rojo; si el verde del
  arquitecto falla, la tarea vuelve al constructor con el log.
- Antes de cada `revisar`, el arquitecto busca `docker`, `inspect` y `_PASSWORD` en el diff, los logs y
  `verificacion.txt`.

## Reglas para el constructor

- Preámbulo de cada Bash: `export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH";
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;`.
- Lo pesado por `~/bin/carga-segura <nombre> -- <comando>`; prohibido fijar `CARGA_*`.
- Commits en español, sin atribución a IA, `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca `git stash`.
  No leer `.env`. Nunca `HUMAN_OVERRIDE`.

## Tarea 1: hash del cuerpo, 409 y 200 idempotente

Archivos: migración nueva `database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php`,
`app/Models/HeadlessRebuildOutbox.php`, `app/Services/HeadlessApi/CloudflareGitRebuilder.php`,
`app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php`, `tests/Feature/HeadlessRebuildWebhookTest.php`.

### 1.1 Tests primero (al final de `tests/Feature/HeadlessRebuildWebhookTest.php`; agregar `use Illuminate\Database\Events\QueryExecuted;` y `use Illuminate\Support\Facades\DB;`; `Log` ya está importado en la línea 12)

```php
function webhookV2(string $cuerpo, string $eventId): array
{
    $timestamp = (string) now()->timestamp;

    return [
        'HTTP_X_HEFESTO_EVENT_ID' => $eventId,
        'HTTP_X_HEFESTO_TIMESTAMP' => $timestamp,
        'HTTP_X_HEFESTO_SIGNATURE' => (new App\Services\HeadlessApi\CmsWebhookSignature)
            ->signV2($cuerpo, $timestamp, $eventId, 'secret-for-cms-webhook-32-bytes-long'),
        'CONTENT_TYPE' => 'application/json',
        'HTTP_ACCEPT' => 'application/json',
        'REMOTE_ADDR' => '100.64.0.10',
    ];
}

it('el mismo event_id con el mismo cuerpo responde 200 idempotente y no encola de nuevo', function (): void {
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
    $cuerpo = json_encode(['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'], JSON_THROW_ON_ERROR);

    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($cuerpo, 'evt-dedup-igual'), content: $cuerpo)
        ->assertAccepted()->assertJsonPath('duplicate', false);
    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($cuerpo, 'evt-dedup-igual'), content: $cuerpo)
        ->assertOk()->assertJsonPath('duplicate', true);

    expect(HeadlessRebuildOutbox::query()->where('event_id', 'evt-dedup-igual')->count())->toBe(1)
        ->and(HeadlessRebuildOutbox::query()->where('event_id', 'evt-dedup-igual')->value('body_sha256'))->toBe(hash('sha256', $cuerpo));
    Http::assertSentCount(1);
});

it('el mismo event_id con otro cuerpo responde 409, no encola y avisa solo con hashes', function (): void {
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
    Log::spy();
    $primero = json_encode(['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'], JSON_THROW_ON_ERROR);
    $segundo = json_encode(['resource' => 'onboarding-tours', 'action' => 'deleted', 'key' => 'tour'], JSON_THROW_ON_ERROR);

    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($primero, 'evt-dedup-distinto'), content: $primero)
        ->assertAccepted();
    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($segundo, 'evt-dedup-distinto'), content: $segundo)
        ->assertStatus(409)->assertExactJson(['error' => 'event_id_conflict']);

    $fila = HeadlessRebuildOutbox::query()->where('event_id', 'evt-dedup-distinto')->sole();
    expect($fila->action)->toBe('updated')
        ->and($fila->body_sha256)->toBe(hash('sha256', $primero));
    Http::assertSentCount(1);
    $huella = fn (string $v): string => substr(hash_hmac('sha256', $v, (string) config('app.key')), 0, 16);
    Log::shouldHaveReceived('warning')->once()->with('cms_webhook_event_id_conflicto', [
        'event_id' => $huella('evt-dedup-distinto'),
        'cuerpo_guardado' => $huella(hash('sha256', $primero)),
        'cuerpo_recibido' => $huella(hash('sha256', $segundo)),
    ]);
});

it('si otro proceso gana la carrera con otro cuerpo, también responde 409', function (): void {
    Http::fake();
    Log::spy();
    $ajeno = json_encode(['resource' => 'onboarding-tours', 'action' => 'deleted', 'key' => 'tour'], JSON_THROW_ON_ERROR);
    $propio = json_encode(['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'], JSON_THROW_ON_ERROR);
    // Simula la carrera de forma determinista: justo después del primer SELECT de firstOrCreate y antes del savepoint
    // de createOrFirst, otro proceso inserta la fila (un listener `creating` la metería dentro del savepoint y el
    // rollback del INSERT propio se la llevaría).
    $insertada = false;
    DB::listen(function (QueryExecuted $q) use (&$insertada, $ajeno): void {
        if (! $insertada && str_starts_with(strtolower($q->sql), 'select') && str_contains($q->sql, 'headless_rebuild_outbox') && in_array('evt-carrera', $q->bindings, true)) {
            $insertada = true;
            DB::table('headless_rebuild_outbox')->insert([
                'event_id' => 'evt-carrera', 'resource' => 'onboarding-tours', 'action' => 'deleted', 'record_key' => 'tour',
                'payload' => json_encode(['resource' => 'onboarding-tours', 'action' => 'deleted', 'key' => 'tour']),
                'body_sha256' => hash('sha256', $ajeno), 'status' => 'pending', 'attempts' => 0,
                'available_at' => now(), 'created_at' => now(), 'updated_at' => now(),
            ]);
        }
    });

    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($propio, 'evt-carrera'), content: $propio)
        ->assertStatus(409)->assertExactJson(['error' => 'event_id_conflict']);

    expect(HeadlessRebuildOutbox::query()->where('event_id', 'evt-carrera')->sole()->action)->toBe('deleted');
    Http::assertNothingSent();
    Log::shouldHaveReceived('warning')->once()->withArgs(fn (string $mensaje): bool => $mensaje === 'cms_webhook_event_id_conflicto');
});

it('pasado el límite de la ruta, el webhook responde 429 en JSON con Retry-After', function (): void {
    Http::fake(['api.github.com/*' => Http::response([], 204)]);
    $cuerpo = json_encode(['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'], JSON_THROW_ON_ERROR);

    for ($i = 1; $i <= 60; $i++) {
        $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($cuerpo, "evt-limite-{$i}"), content: $cuerpo)
            ->assertStatus(202);
    }

    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($cuerpo, 'evt-limite-61'), content: $cuerpo)
        ->assertStatus(429)->assertHeader('Retry-After')->assertJsonStructure(['message']);
});

it('una fila antigua sin hash se trata como duplicado (no hay con qué comparar)', function (): void {
    Http::fake();
    HeadlessRebuildOutbox::query()->create([
        'event_id' => 'evt-legado', 'resource' => 'onboarding-tours', 'action' => 'updated', 'record_key' => 'tour',
        'payload' => ['resource' => 'onboarding-tours', 'action' => 'updated', 'key' => 'tour'],
        'status' => HeadlessRebuildOutbox::STATUS_DELIVERED, 'available_at' => now(),
    ]);
    $cuerpo = json_encode(['resource' => 'onboarding-tours', 'action' => 'deleted', 'key' => 'tour'], JSON_THROW_ON_ERROR);

    $this->call('POST', '/api/v1/webhooks/cms', server: webhookV2($cuerpo, 'evt-legado'), content: $cuerpo)
        ->assertOk()->assertJsonPath('duplicate', true);

    expect(HeadlessRebuildOutbox::query()->where('event_id', 'evt-legado')->value('body_sha256'))->toBeNull();
    Http::assertNothingSent();
});
```

**[ARQUITECTO]** rojo (el constructor commitea solo estos tests y se detiene):

```
bash $S/verificar.sh cms-webhook-dedup-contenido 1 --rojo '~/bin/carga-segura cwdc-rojo -- tools/dev/test-aislado.sh cwdc tests/Feature/HeadlessRebuildWebhookTest.php'
```

Salida esperada: el segundo test falla (200 en vez de 409) y el primero falla por la columna `body_sha256`.

### 1.2 Código

- Migración: `Schema::table('headless_rebuild_outbox', fn (Blueprint $t) => $t->char('body_sha256', 64)->nullable()->after('payload'))`,
  `down()` la quita.
- Modelo: `body_sha256` en `$fillable`; docblock `@property string|null $body_sha256`.
- `CloudflareGitRebuilder::enqueueWebhook(string $eventId, array $payload, string $bodySha256): array`:
  `storeOutbox($eventId, $payload, $bodySha256)`; si la fila no es nueva y `$event->body_sha256 !== null` y
  `! hash_equals($event->body_sha256, $bodySha256)`, registra el aviso del Diseño y devuelve
  `['accepted' => false, 'conflict' => true, 'event_id' => $eventId]` sin despachar. Si no, el comportamiento actual.
  `storeOutbox(string $eventId, array $payload, ?string $bodySha256 = null)` agrega `'body_sha256' => $bodySha256` a
  los atributos de creación. La llamada interna (`:26`) no cambia.
- Controlador: `enqueueWebhook((string) $verification['event_id'], $eventPayload, hash('sha256', $request->getContent()))`;
  si `($result['conflict'] ?? false) === true` responde `response()->json(['error' => 'event_id_conflict'], 409)`.
  PHPStan nivel 8: el tipo de retorno de `enqueueWebhook` se documenta con un array shape que incluya ambas formas.

**[ARQUITECTO]** verde:

```
bash $S/verificar.sh cms-webhook-dedup-contenido 1 '~/bin/carga-segura cwdc-feature -- tools/dev/test-aislado.sh cwdc tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessRebuildOutboxComandoTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildOutboxSkipLockedTest.php'
```

Verificación del constructor (sin base de datos):

```
bash $S/verificar.sh cms-webhook-dedup-contenido 1 '~/bin/carga-segura cwdc-pint -- ./vendor/bin/pint --test app/Services/HeadlessApi/CloudflareGitRebuilder.php app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php app/Models/HeadlessRebuildOutbox.php database/migrations/2026_12_01_000001_add_body_sha256_to_headless_rebuild_outbox.php tests/Feature/HeadlessRebuildWebhookTest.php'
bash $S/verificar.sh cms-webhook-dedup-contenido 1 '~/bin/carga-segura cwdc-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

## Tarea 2: el contrato OpenAPI describe las respuestas reales del webhook

Archivos: `schemas/openapi/headless-v1.json`, su copia en `presets/astro-react/archivos/frontend-astro/openapi/`,
el cliente generado (`presets/astro-react/archivos/frontend-astro/src/lib/hefesto-api.generated.ts`, solo con su
script), `tests/Generador/FrontendAstroReactTest.php`, `docs/HEADLESS-API-OPENAPI.md`, `CHANGELOG.md`.

- Esquema nuevo `components.schemas.WebhookError`: `required: ["error"]`, propiedades `error` (string), `message`
  (string) y `messages` (object, `additionalProperties` arreglo de strings).
- Respuestas nuevas `WebhookUnauthorized` (401), `WebhookNotFound` (404), `WebhookValidationError` (422),
  `WebhookConflict` (409, «event_id ya registrado con otro cuerpo»), todas con `WebhookError`, y `TooManyRequests`
  (429) con un esquema propio `RateLimitError` (`required: ["message"]`, el cuerpo real del limitador de Laravel).
  La descripción de `TooManyRequests` dice que el cuerpo es JSON cuando la petición manda `Accept: application/json`
  (los emisores del scaffold lo mandan; `acceptJson()` en `CloudflareGitRebuilder`), y que trae `Retry-After`. La operación `/webhooks/cms` usa esas y agrega `403` → `Forbidden` (existente) y `409`, `429`.
  `Unauthorized`, `NotFound` y `ValidationError` siguen como están para el resto de la API.
- `WebhookDuplicate` (200) aclara «mismo event_id y mismo cuerpo»; la descripción del webhook dice que el hash es
  del cuerpo crudo firmado.

Test primero, al final de `tests/Generador/FrontendAstroReactTest.php`:

```php
it('el contrato del webhook CMS declara las respuestas que la ruta devuelve de verdad', function (): void {
    $documento = json_decode((string) file_get_contents(base_path('schemas/openapi/headless-v1.json')), true, 512, JSON_THROW_ON_ERROR);
    $respuestas = $documento['paths']['/webhooks/cms']['post']['responses'];

    expect(array_keys($respuestas))->toEqualCanonicalizing(['200', '202', '401', '403', '404', '409', '422', '429'])
        ->and($respuestas['401']['$ref'])->toBe('#/components/responses/WebhookUnauthorized')
        ->and($respuestas['404']['$ref'])->toBe('#/components/responses/WebhookNotFound')
        ->and($respuestas['409']['$ref'])->toBe('#/components/responses/WebhookConflict')
        ->and($respuestas['422']['$ref'])->toBe('#/components/responses/WebhookValidationError')
        ->and($respuestas['403']['$ref'])->toBe('#/components/responses/Forbidden')
        ->and($respuestas['429']['$ref'])->toBe('#/components/responses/TooManyRequests')
        ->and($respuestas['200']['$ref'])->toBe('#/components/responses/WebhookDuplicate')
        ->and($respuestas['202']['$ref'])->toBe('#/components/responses/WebhookAccepted')
        ->and($documento['components']['responses']['TooManyRequests']['content']['application/json']['schema']['$ref'])
        ->toBe('#/components/schemas/RateLimitError')
        ->and($documento['components']['schemas']['RateLimitError']['required'])->toBe(['message'])
        ->and($documento['components']['schemas']['RateLimitError']['properties']['message']['type'])->toBe('string')
        ->and($documento['components']['schemas']['WebhookError']['properties']['error']['type'])->toBe('string')
        ->and($documento['components']['schemas']['WebhookError']['properties']['message']['type'])->toBe('string')
        ->and($documento['components']['schemas']['WebhookError']['properties']['messages']['type'])->toBe('object')
        ->and($documento['components']['schemas']['WebhookError']['properties']['messages']['additionalProperties'])
        ->toBe(['type' => 'array', 'items' => ['type' => 'string']])
        ->and($documento['components']['schemas']['WebhookError']['required'])->toBe(['error']);

    foreach (['WebhookUnauthorized', 'WebhookNotFound', 'WebhookConflict', 'WebhookValidationError'] as $nombre) {
        expect($documento['components']['responses'][$nombre]['content']['application/json']['schema']['$ref'])
            ->toBe('#/components/schemas/WebhookError', $nombre);
    }
});
```

Verificación:

```
bash $S/verificar.sh cms-webhook-dedup-contenido 2 --rojo '~/bin/carga-segura cwdc-rojo-openapi -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'
bash $S/verificar.sh cms-webhook-dedup-contenido 2 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json'
bash $S/verificar.sh cms-webhook-dedup-contenido 2 'bash -c "cd presets/astro-react/archivos/frontend-astro && node scripts/generate-api-client.mjs && node scripts/generate-api-client.mjs --check"'
bash $S/verificar.sh cms-webhook-dedup-contenido 2 '~/bin/carga-segura cwdc-openapi -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php'
```

**[ARQUITECTO]**:

```
bash $S/verificar.sh cms-webhook-dedup-contenido 2 '~/bin/carga-segura cwdc-openapi-app -- tools/dev/test-aislado.sh cwdc tests/Feature/HeadlessApiAutoEndpointsTest.php'
```

Docs: `HEADLESS-API-OPENAPI.md` explica la deduplicación (200 igual, 409 distinto, filas antiguas sin hash) y el
aviso; `CHANGELOG.md` en «Sin publicar».

## Verificación final

```
bash $S/verificar.sh cms-webhook-dedup-contenido final 'red-team-fuzzer .'
bash $S/verificar.sh cms-webhook-dedup-contenido final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- Rellenar `body_sha256` en filas antiguas (no hay cuerpo crudo guardado).
- Cambiar el encolado interno con `Str::uuid()` o el payload normalizado que se guarda.
- Cambiar los cuerpos de error del controlador para que traigan `message` (se corrige el contrato, no la respuesta).
- La firma v2 (carril `cms-webhook-firma-inequivoca`).
- Exportar o fijar `CARGA_*`: prohibido.

## Crítica antes de sellar

Copilot, ronda 2: CRITICA: OBJECIONES (3), incorporadas: huellas con clave (`hash_hmac` con `app.key`) en el
aviso; el contrato fija las propiedades de `WebhookError` y `RateLimitError`; el 429 documenta la negociación por
`Accept` y un test de integración supera el límite (60 + 1) y comprueba estado, `Retry-After` y cuerpo JSON.

Copilot, ronda 1: CRITICA: OBJECIONES (5), incorporadas: requisito previo verificable de la firma v2; el 429 se
documenta con su cuerpo real (`RateLimitError`, `message`); el test del contrato fija también 429/200/202; el cliente
se regenera y luego se comprueba; test determinista de la carrera (`DB::listen` inserta la fila ajena tras el primer SELECT, antes del savepoint).

Crítica ronda 3 (dev-8c, 2-dic, tras rebasar sobre firma-inequivoca construida, `9ee97709..121f09b2`; requisito previo
comprobado: `signV2` en `CmsWebhookSignature.php:39`, `'v2='` en `:43`). Copilot sin cuota → Opus de solo lectura:
CRITICA: OBJECIONES (5), incorporadas: (1) el test de la carrera usa `DB::listen` tras el primer SELECT (con
`creating`, el savepoint de `createOrFirst` se llevaba la fila ajena y daba 404/500); comprobado en
`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:753-778` (v13.42.0); (2) diagnóstico, diseño y
título del test describen la carrera real; (3) paso de `composer install`; (4) referencia a `api:generate`;
(5) `HeadlessRebuildOutboxSkipLockedTest` en el verde de la Tarea 1. Sin objeciones de seguridad.

Crítica ronda 4 (Opus, confirmación): las 5 correcciones de la ronda 3 quedaron bien y cuadran con el código y el vendor.
Una objeción nueva, incorporada: `Log` ya estaba importado en `HeadlessRebuildWebhookTest.php:12` (un `use` repetido
daría error fatal). Tope de rondas del coordinador alcanzado: se sella con `ARQ_CRITICA_PLAN=0` porque la única objeción
restante quedó corregida literalmente y no toca seguridad.

Nota de dependencia: `cms-webhook-firma-inequivoca` está construida y revisada sin hallazgos de fondo; le falta solo el
PHPStan completo, que debe dar el CI del scaffold (hoy roto en todos los PR por composer audit y gitleaks de la historia).

PLAN_LISTO
