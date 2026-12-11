# mejora-rendimiento-nucleo-r2: retoma de mejora-rendimiento-nucleo con evidencia desde cero

## Por qué existe este r2 (léelo primero)

- El plan sellado de `mejora-rendimiento-nucleo` se editó en el estado después de sellar, y eso lo invalida (coordinación, dev-8a, 2-dic). Este r2 es el mismo plan con las enmiendas dentro, sellado por la vía normal.
- La ronda anterior se bloqueó en el rojo de la Tarea 1: los tests Feature no corren en SQLite (`REGEXP_REPLACE` en las migraciones). Con la regla «sin carga» de abajo, esos tests se escriben literales y los verifica el CI del PR.
- Ese carril no dejó commits propios. Su test sin commit (`tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php`, copia literal del plan) se apartó a la papelera: escríbelo de nuevo desde el plan.
- El `verificacion.txt` de `mejora-rendimiento-nucleo` no se toca. Este r2 escribe el suyo desde cero.
- Base del r2: HEAD al momento de sellar.
- Mismo worktree que otras mejoras: no toques archivos de otros slugs. Si estorban, va a bloqueo.md.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Crítica del plan: es el mismo plan, con la crítica Opus de solo lectura anotada abajo (ARQ_CRITICA_PLAN=0).

# Plan: rendimiento del núcleo (escrituras por petición de la API, poda del outbox, candados Octane)

Spec: `docs/superpowers/specs/2026-12-01-mejora-rendimiento-nucleo-design.md` (hallazgos H1–H9).
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/mejoras-nucleo-specs`, worktree `~/ai-worktrees/hefesto-mejoras`.

**Rojo sin confirmar.** El arquitecto no pudo correr Pest: el worktree no tenía `vendor/` y César pidió no correr nada
pesado mientras seguridad-graneros tenía prioridad (1-dic, hasta ~22:15). Los rojos esperados están razonados contra el
código y contra el `vendor/` de la misma base (`~/ai-worktrees/hefesto-calidad-rend/vendor`, Laravel 13.42.0). El paso
«Rojo» de cada tarea es obligatorio y su salida es la confirmación. Si un test marcado como rojo sale verde antes del
código, o falla por otro motivo que el descrito, se para y se documenta en `bloqueo.md` con la salida exacta.
En particular, el rojo de la Tarea 1 depende de `composer install`: si con el `vendor/` instalado sale distinto de lo
descrito (p. ej. verde), va a `bloqueo.md` y no se sigue.

## Diagnóstico

- **H1, una escritura por lectura en la API.** `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:107` hace
  `$token->forceFill(['last_used_at' => now()])->saveQuietly()` en cada petición autorizada. `HeadlessApiToken::findValid`
  (`app/Models/HeadlessApiToken.php:99-119`) relee el token en cada petición, así que `last_used_at` llega fresco de la base.
  Un build de Astro hace cientos de GET con un mismo token: todos escriben la misma fila (bloqueo de fila por lectura).
  Hoy tres GET seguidos producen tres `UPDATE headless_api_tokens`.
- **H2, el outbox no se poda.** `app/Models/HeadlessRebuildOutbox.php:12` no es `Prunable`, y `routes/console.php`
  poda `failed_jobs` (`:69`), `activity_log` (`:75`) y respaldos, pero no el outbox. El relevo
  (`routes/console.php:82-85`, cada minuto) corre `scopeDue` (`HeadlessRebuildOutbox.php:146-165`) sobre una tabla en
  la que las filas `delivered` se acumulan sin plazo; además su `payload` (json) conserva datos del contenido sin plazo
  (Ley 21.719, mismo criterio que `tests/Feature/RetencionDeDatosTest.php`).
  - Laravel 13.42 trae `Illuminate\Database\Eloquent\MassPrunable` (un `DELETE` por lote, sin eventos por fila) y
    `model:prune --model=…`.
  - La configuración del relevo vive en `config/headless.php:66-83` (`rebuild.*`, leída con `$leerEntorno`);
    `tests/Feature/EnvExampleCompletoTest.php` exige que toda variable leída esté en `.env.example`, donde las del
    relevo van comentadas (`.env.example:170-175`).
- **H3, estado estático bajo Octane.** En `app/` solo hay tres clases con estado `static` mutable, las tres deliberadas
  y documentadas en su docblock: `app/Support/Observability/Metrics.php:17,20` (métricas de proceso),
  `app/Support/AssetVersionado.php:28` (huella de estáticos por proceso) y `app/Support/Sitio/Sitemap.php:16` (registro
  de arranque). Ninguna guarda datos de un usuario. No hay candado que impida que la próxima propiedad `static` cachee
  algo por petición y lo filtre entre usuarios en Octane (`config/octane.php:138-144` solo vacía `PermissionRegistrar`).
- **H4, listado de usuarios con rol delegado.** El carril `calidad-rendimiento` midió los listados solo con
  super_admin, que corta en `Gate::before` y no ejecuta `UserPolicy::update/delete` (`app/Policies/UserPolicy.php:34-71`)
  por fila. Leyendo el código no hay N+1: `hasRole()` de spatie hace `loadMissing('roles')` y la columna `roles.name`
  (`app/Filament/Resources/UserResource.php:138`) hace que Filament cargue `roles` por adelantado. Falta la prueba.
- **H5, sesiones en la base.** `.env.example:102` fija `SESSION_DRIVER=database`: cada petición autenticada lee y
  escribe la tabla `sessions` de la base principal. César decidió (1-dic) pasar las sesiones a Redis **con
  persistencia** en producción, dejando `database` en local y en tests.
  - `config/database.php:24-28` no define `redis`, y el framework solo fusiona `connections` en `database`
    (`LoadConfiguration::mergeableOptions`): una clave `redis` propia **reemplaza entera** la de fábrica. Por eso la
    Tarea 4 declara el bloque completo (`client`, `options`, `default`, `cache`, `sessions`), copiando `default` y
    `cache` del `config/database.php` del framework instalado.
  - `config/session.php:76` ya lee `SESSION_CONNECTION`; el driver redis de sesión usa esa conexión.
  - Las guardas de producción viven en `app/Support/Seguridad/ArranqueDeProduccion.php` (`problemas()` /
    `comprobar()`, llamado desde `AppServiceProvider::boot()` línea 100; test: `tests/Feature/ArranqueDeProduccionTest.php`).
    La nueva guarda se suma ahí, no en un mecanismo aparte.
  - La persistencia (AOF) del Redis se configura en `infra-contabo`, no en este repo.
- Lo que **no** se toca porque ya lo cubre el carril `calidad-rendimiento` (`~/ai-worktrees/hefesto-calidad-rend`):
  índice `activity_log.created_at`, N+1 de los listados con super_admin, presupuesto con 10 mil filas.
- Base de datos de tests: `phpunit.xml` fuerza `DB_DATABASE=sistema_test`; en local se verifica con SQLite en memoria
  (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`, que gana sobre lo forzado). No hay migraciones en este plan.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son una guarda de tiempo (un `if`), un `prunable()` que Laravel ya define y dos pruebas.
- **Proxy**, revisada con `claude-arquitecto.sh patron proxy` para memorizar `FilamentResourceInspector::discover()`
  (H7). La regla de conveniencia dice: «Aplica Proxy sólo si se cumple alguna de las 6 condiciones de aplicabilidad del
  sitio; si el caso es único o trivial, una función o una rama condicional basta (introducir el patrón sin casos reales
  es sobreingeniería)». El costo por lectura (leído, no medido) es un `glob` de 4 archivos y algo de reflexión: no llega al umbral y H7 queda fuera de
  alcance.

## Global

- Tests nuevos en `tests/Feature/Rendimiento/` (ya cubiertos por `pest()->extend(TestCase::class)->in('Feature', …)` de
  `tests/Pest.php`). Las funciones globales de los tests llevan el prefijo `rendimiento` para no chocar con las del
  carril hermano al integrar (`sembrarCuentasConRol`, `consultasDelListado` ya existen allá).
- Los tests de aceptación se copian **literales** desde este plan; no se cambia una línea ni un umbral.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`. Pint en los archivos tocados.
- Commits en español, `git -c core.fsmonitor=false commit --only -- <rutas>`, sin atribución a IA. Nunca `git stash`,
  `git add -A` ni push.
- Carga: todo lo pesado (composer, pest, phpstan) por `~/bin/carga-segura <nombre> -- <cmd>`. **Prohibido** exportar,
  pasar o modificar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`. Nunca `pkill -f`/`pgrep -f`.
  Nada de docker.
- No leer ni crear `.env`. No tocar `.githooks`, `.github/`, `composer.*`, `phpstan.neon`, `phpunit.xml`
  (`config/database.php`, `.env.example` y `CHANGELOG.md` sí, solo en la Tarea 4 y como ahí se indica).
- Otros carriles escriben en este mismo worktree (`mejora-brecha-erp`, `mejora-phpstan-baseline`, `mejora-i18n-nucleo`,
  `mejora-primer-uso`): no tocar sus archivos y commitear solo las rutas propias con `--only`.
- Si falta `vendor/`: comprobar con `ps -eo pid,args | grep '[c]omposer'` que nadie esté instalando en este worktree y
  luego `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress` (no cuenta como tarea).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. `export PATH="$HOME/.local/bin:$HOME/bin:$PATH"`.

## Tarea 1 — La API anota el último uso del token como mucho una vez por minuto (H1)

**Archivos:**
- `config/headless.php`: clave de primer nivel, junto a `'enabled'`:
  `'token_touch_seconds' => (int) $leerEntorno('HEFESTO_HEADLESS_TOKEN_TOUCH_SECONDS', 60),` con un comentario corto:
  cada cuántos segundos como mucho se reescribe `last_used_at`; `0` = en cada uso.
- `.env.example`: debajo de `# HEFESTO_HEADLESS_CONTRACT_VERSION=1.0.0`, una línea de comentario explicativa y
  `# HEFESTO_HEADLESS_TOKEN_TOUCH_SECONDS=60`.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:107`: reemplazar la escritura incondicional por

```php
        $intervalo = max(0, (int) config('headless.token_touch_seconds', 60));

        // Un build de Astro hace cientos de lecturas con el mismo token: anotar
        // cada una era una escritura con bloqueo de fila por lectura. Para saber
        // si un token sigue en uso alcanza con el minuto.
        if ($intervalo === 0
            || $token->last_used_at === null
            || $token->last_used_at->lte(now()->subSeconds($intervalo))) {
            $token->forceFill(['last_used_at' => now()])->saveQuietly();
        }
```

  La validación del token, la IP y el scope no cambian ni de orden.

### Test de aceptación — `tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

/**
 * Anotar el último uso de un token no puede costar una escritura por lectura.
 *
 * Un build de Astro pide cientos de páginas con el mismo token, y cada una
 * reescribía la misma fila de headless_api_tokens. Para saber si un token
 * sigue vivo alcanza con el minuto.
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
    config()->set('headless.allowed_resources', ['onboarding-tours']);
    config()->set('headless.publication_filters', []);
    config()->set('headless.token_touch_seconds', 60);

    $this->emitido = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
});

/** Cuántos UPDATE a headless_api_tokens hace la acción. */
function rendimientoEscriturasDelToken(Closure $accion): int
{
    $escrituras = 0;

    DB::listen(function (QueryExecuted $consulta) use (&$escrituras): void {
        if (preg_match('/^\s*update\s+["`]?headless_api_tokens["`]?\s/i', $consulta->sql) === 1) {
            $escrituras++;
        }
    });

    $accion();

    return $escrituras;
}

function rendimientoLeerListado(string $token): void
{
    test()->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($token)
        ->getJson('/api/v1/resources/onboarding-tours')
        ->assertOk();
}

it('el primer uso del token queda anotado', function (): void {
    $escrituras = rendimientoEscriturasDelToken(fn () => rendimientoLeerListado($this->emitido['plainTextToken']));

    expect($escrituras)->toBe(1)
        ->and($this->emitido['token']->fresh()->last_used_at)->not->toBeNull();
});

it('tres lecturas seguidas escriben el último uso una sola vez', function (): void {
    $escrituras = rendimientoEscriturasDelToken(function (): void {
        foreach (range(1, 3) as $vez) {
            rendimientoLeerListado($this->emitido['plainTextToken']);
        }
    });

    expect($escrituras)->toBe(1, "Se escribió {$escrituras} veces el último uso en tres lecturas seguidas");
});

it('pasado el intervalo lo vuelve a anotar', function (): void {
    rendimientoLeerListado($this->emitido['plainTextToken']);
    $primero = $this->emitido['token']->fresh()->last_used_at;

    $this->travel(61)->seconds();

    $escrituras = rendimientoEscriturasDelToken(fn () => rendimientoLeerListado($this->emitido['plainTextToken']));

    expect($escrituras)->toBe(1)
        ->and($this->emitido['token']->fresh()->last_used_at->greaterThan($primero))->toBeTrue();
});

it('con intervalo cero anota cada uso, como antes', function (): void {
    config()->set('headless.token_touch_seconds', 0);

    $escrituras = rendimientoEscriturasDelToken(function (): void {
        foreach (range(1, 3) as $vez) {
            rendimientoLeerListado($this->emitido['plainTextToken']);
        }
    });

    expect($escrituras)->toBe(3);
});
```

Rojo esperado: solo «tres lecturas seguidas…» falla (`3` en vez de `1`). Las otras tres entran en verde y protegen
que el cambio no deje de anotar.

### Pasos

1. Rojo: `bash $S/verificar.sh mejora-rendimiento-nucleo 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t1 -- ./vendor/bin/pest tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php'`
2. Implementar los tres archivos.
3. Verde: `bash $S/verificar.sh mejora-rendimiento-nucleo 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t1 -- ./vendor/bin/pest tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/EnvExampleCompletoTest.php'`
4. PHPStan completo: `bash $S/verificar.sh mejora-rendimiento-nucleo 1 '~/bin/carga-segura rn-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash $S/verificar.sh mejora-rendimiento-nucleo 1 './vendor/bin/pint --test app/Http/Middleware/EnsureVpnOrTunnelAccess.php config/headless.php tests/Feature/Rendimiento'`
6. Commit: `perf(headless): el último uso del token se anota como mucho una vez por minuto, no en cada lectura`.

## Tarea 2 — El outbox entregado se poda solo (H2)

**Archivos:**
- `config/headless.php`, dentro de `'rebuild'`, tras `stale_after_seconds`:
  `'retention_days' => (int) $leerEntorno('HEFESTO_REBUILD_RETENTION_DAYS', 30),` con comentario: cuántos días se
  conserva una fila ya entregada.
- `.env.example`: `# HEFESTO_REBUILD_RETENTION_DAYS=30` debajo de `# HEFESTO_REBUILD_STALE_AFTER_SECONDS=300`.
- `app/Models/HeadlessRebuildOutbox.php`:
  - `use Illuminate\Database\Eloquent\MassPrunable;` y `use MassPrunable;` en la clase;
  - `public static function retentionDays(): int { return max(1, (int) config('headless.rebuild.retention_days', 30)); }`
    con docblock al estilo de `staleAfterSeconds()`;
  - `prunable()` con docblock `@return Builder<HeadlessRebuildOutbox>`:

```php
    public function prunable(): Builder
    {
        return static::query()
            ->where('status', self::STATUS_DELIVERED)
            ->whereNotNull('delivered_at')
            ->where('delivered_at', '<=', now()->subDays(self::retentionDays()));
    }
```

  `failed`, `pending` y `processing` no se podan nunca, **aunque lleven `delivered_at` viejo** (`markFailed` no lo
  limpia): son las filas que alguien tiene que mirar o que el relevo todavía tiene que entregar. El `where('status', …)`
  del `prunable()` es lo que lo garantiza y el test lo fija con una fila `failed` y otra `processing` de 60 días.
- `routes/console.php`, después del bloque del relevo (`:82-85`), con `use App\Models\HeadlessRebuildOutbox;` arriba y un
  comentario del porqué (la tabla del relevo de cada minuto no puede crecer sin plazo y su payload es contenido):

```php
Schedule::command('model:prune', ['--model' => [HeadlessRebuildOutbox::class]])
    ->daily()
    ->withoutOverlapping();
```

  Sin `->when(...)`: aunque el rebuild se apague, lo que quedó entregado se tiene que podar igual.

### Test de aceptación — `tests/Feature/Rendimiento/PodaDelOutboxTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessRebuildOutbox;
use Carbon\CarbonInterface;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * El outbox de rebuilds no guarda para siempre lo que ya entregó.
 *
 * El relevo lo recorre cada minuto, y una tabla que solo crece encarece cada
 * pasada. Además el payload es contenido del sistema: conservarlo sin plazo es
 * lo mismo que la Ley 21.719 llama guardar más de lo necesario.
 */
uses(RefreshDatabase::class);

function rendimientoFilaDeOutbox(string $evento, string $estado, ?CarbonInterface $entregada): void
{
    HeadlessRebuildOutbox::query()->create([
        'event_id' => $evento,
        'resource' => 'onboarding-tours',
        'action' => 'updated',
        'record_key' => '1',
        'payload' => ['resource' => 'onboarding-tours'],
        'status' => $estado,
        'attempts' => 1,
        'delivered_at' => $entregada,
    ]);
}

it('la poda del outbox está programada', function (): void {
    $comandos = collect(app(Schedule::class)->events())
        ->map(fn ($evento): string => (string) $evento->command);

    expect($comandos->filter(fn (string $c): bool => str_contains($c, 'model:prune') && str_contains($c, 'HeadlessRebuildOutbox')))
        ->toHaveCount(1, 'Sin poda, el outbox crece sin plazo');
});

it('poda solo lo entregado hace más que la retención', function (): void {
    config()->set('headless.rebuild.retention_days', 30);

    rendimientoFilaDeOutbox('entregado-viejo', HeadlessRebuildOutbox::STATUS_DELIVERED, now()->subDays(31));
    rendimientoFilaDeOutbox('entregado-reciente', HeadlessRebuildOutbox::STATUS_DELIVERED, now()->subDays(5));
    rendimientoFilaDeOutbox('fallido-viejo', HeadlessRebuildOutbox::STATUS_FAILED, null);
    rendimientoFilaDeOutbox('pendiente', HeadlessRebuildOutbox::STATUS_PENDING, null);
    HeadlessRebuildOutbox::query()->where('event_id', 'fallido-viejo')->update(['updated_at' => now()->subDays(90)]);

    // `markFailed` no limpia `delivered_at`: una fila fallida o en proceso puede
    // llevar una fecha de entrega vieja y aun así no se poda (alguien la tiene
    // que mirar, o el relevo todavía la tiene que entregar).
    rendimientoFilaDeOutbox('fallido-con-entrega-vieja', HeadlessRebuildOutbox::STATUS_FAILED, now()->subDays(60));
    rendimientoFilaDeOutbox('procesando-con-entrega-vieja', HeadlessRebuildOutbox::STATUS_PROCESSING, now()->subDays(60));

    $this->artisan('model:prune', ['--model' => [HeadlessRebuildOutbox::class]])->assertSuccessful();

    expect(HeadlessRebuildOutbox::query()->orderBy('event_id')->pluck('event_id')->all())
        ->toBe([
            'entregado-reciente',
            'fallido-con-entrega-vieja',
            'fallido-viejo',
            'pendiente',
            'procesando-con-entrega-vieja',
        ]);
});

it('la retención nunca baja de un día', function (): void {
    config()->set('headless.rebuild.retention_days', 0);

    expect(HeadlessRebuildOutbox::retentionDays())->toBe(1);
});
```

Rojo esperado: las tres fallan (no hay evento programado; `model:prune` no encuentra el modelo como podable y
`entregado-viejo` sigue; `retentionDays()` no existe).

### Pasos

1. Rojo: `bash $S/verificar.sh mejora-rendimiento-nucleo 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t2 -- ./vendor/bin/pest tests/Feature/Rendimiento/PodaDelOutboxTest.php'`
2. Implementar los cuatro archivos.
3. Verde: `bash $S/verificar.sh mejora-rendimiento-nucleo 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t2 -- ./vendor/bin/pest tests/Feature/Rendimiento/PodaDelOutboxTest.php tests/Feature/RetencionDeDatosTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildOutboxReintentosTest.php tests/Feature/HeadlessRebuildOutboxComandoTest.php tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php tests/Feature/ConsoleCommandsTest.php'`
4. PHPStan completo y Pint (`app/Models/HeadlessRebuildOutbox.php config/headless.php routes/console.php tests/Feature/Rendimiento`), como en la Tarea 1 pero con tarea `2`.
5. Commit: `perf(headless): el outbox entregado se poda a los 30 días para que el relevo no recorra una tabla que solo crece`.

## Tarea 3 — Candados de regresión: estado estático bajo Octane y listado con rol delegado (H3, H4)

Las dos pruebas son de **regresión**: se espera que entren en verde con el código actual (por eso no hay paso
`--rojo`). Si alguna sale roja:
- `EstadoEstaticoBajoOctaneTest` en rojo = hay estado estático que el diagnóstico no vio: documentarlo en `bloqueo.md`
  con la salida; no ampliar la lista permitida por cuenta propia.
- `ListadoDeUsuariosConRolDelegadoTest` en rojo = N+1 real en las policies por fila: corregirlo en
  `app/Filament/Resources/UserResource.php` con `->modifyQueryUsing(fn (Builder $q) => $q->with('roles'))` u otra carga
  anticipada, sin tocar el test, y explicarlo en el commit.

**Archivos:** solo los dos tests.

### Test — `tests/Feature/Rendimiento/EstadoEstaticoBajoOctaneTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;

/**
 * Con Octane el proceso sobrevive a la petición: una propiedad static que
 * guarde algo de un usuario se lo muestra al siguiente. Octane solo vacía lo
 * que se le declara (config/octane.php → flush), y una caché estática no se
 * declara nunca porque nadie la ve como estado.
 *
 * Este candado deja pasar únicamente el estado estático que ya se revisó y es
 * del proceso, no de la petición. Uno nuevo hace fallar la suite: o se mueve a
 * un objeto con vida de petición (scoped), o se justifica y se agrega acá.
 *
 * QUÉ NO CUBRE: los singletons del contenedor con estado de la petición (un
 * `$this->app->singleton(...)` cuyo objeto guarda al usuario actual). Eso no es
 * una propiedad static y Octane tampoco lo vacía: `config/octane.php:138-144`
 * solo vacía `PermissionRegistrar`. Se revisa a mano al registrar el singleton.
 */

/**
 * Propiedades static declaradas por la propia clase (no heredadas), con el
 * formato `Clase::$propiedad`. Reflexión, no regex: ve cualquier tipo
 * (`?User`, `array`, sin tipo), cualquier visibilidad y varias clases por archivo.
 *
 * @param  ReflectionClass<object>  $clase
 * @return list<string>
 */
function rendimientoEstaticasPropias(ReflectionClass $clase): array
{
    $encontradas = [];

    foreach ($clase->getProperties(ReflectionProperty::IS_STATIC) as $propiedad) {
        if ($propiedad->getDeclaringClass()->getName() !== $clase->getName()) {
            continue;
        }

        if (rendimientoEsConfiguracionDeFilament($clase->getName(), $propiedad->getName())) {
            continue;
        }

        $encontradas[] = $clase->getName().'::$'.$propiedad->getName();
    }

    return $encontradas;
}

/**
 * Filament configura recursos, páginas y widgets con propiedades static que se
 * escriben una vez en la clase (`$navigationIcon`, `$model`…) y nunca cambian.
 * Solo se excusan por nombre dentro de `App\Filament\`: la misma propiedad en
 * cualquier otra parte sí cuenta.
 */
function rendimientoEsConfiguracionDeFilament(string $clase, string $propiedad): bool
{
    $configuracion = [
        'model', 'resource', 'relationship', 'slug', 'cluster', 'view',
        'navigationIcon', 'activeNavigationIcon', 'navigationGroup', 'navigationLabel', 'navigationSort',
        'recordTitleAttribute', 'modelLabel', 'pluralModelLabel', 'title', 'isLazy',
        'shouldRegisterNavigation', 'isScopedToTenant',
    ];

    return str_starts_with($clase, 'App\\Filament\\') && in_array($propiedad, $configuracion, true);
}

it('el candado detecta una propiedad static tipada con un usuario', function (): void {
    // Ejemplo mínimo del error que el candado existe para atrapar: ni es array
    // ni es de Filament, y es privada, justo lo que una regex no veía.
    $ejemplo = new class
    {
        private static ?User $actual = null;
    };

    $encontradas = rendimientoEstaticasPropias(new ReflectionClass($ejemplo));

    expect($encontradas)->toHaveCount(1)
        ->and($encontradas[0])->toEndWith('::$actual');
});

it('el candado no acusa la configuración de Filament ni lo heredado', function (): void {
    expect(rendimientoEsConfiguracionDeFilament('App\Filament\Resources\UserResource', 'navigationIcon'))->toBeTrue()
        ->and(rendimientoEsConfiguracionDeFilament('App\Support\Cualquiera', 'navigationIcon'))->toBeFalse()
        ->and(rendimientoEsConfiguracionDeFilament('App\Filament\Resources\UserResource', 'actual'))->toBeFalse();
});

it('el único estado estático mutable de app/ es el ya revisado', function (): void {
    $revisado = [
        'App\Support\AssetVersionado::$recordadas',       // huella de cada estático, igual para todos
        'App\Support\Observability\Metrics::$counters',   // métricas del proceso, a propósito
        'App\Support\Observability\Metrics::$histograms', // ídem
        'App\Support\Sitio\Sitemap::$fuentes',            // registro de arranque, se llena en boot()
    ];

    $encontrado = [];
    $revisadas = 0;
    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(app_path(), FilesystemIterator::SKIP_DOTS));

    foreach ($archivos as $archivo) {
        if (! $archivo instanceof SplFileInfo || $archivo->getExtension() !== 'php') {
            continue;
        }

        // PSR-4: app/Support/Sitio/Sitemap.php → App\Support\Sitio\Sitemap.
        $relativa = substr($archivo->getPathname(), strlen(app_path()) + 1, -4);
        $nombre = 'App\\'.str_replace('/', '\\', $relativa);

        if (! class_exists($nombre) && ! trait_exists($nombre) && ! enum_exists($nombre)) {
            continue;
        }

        $revisadas++;

        foreach (rendimientoEstaticasPropias(new ReflectionClass($nombre)) as $propiedad) {
            $encontrado[] = $propiedad;
        }
    }

    sort($encontrado);
    sort($revisado);

    expect($revisadas)->toBeGreaterThan(20, 'El candado no revisó casi nada de app/: ¿cambió la convención PSR-4?')
        ->and($encontrado)->toBe($revisado, 'Estado estático nuevo en app/: con Octane vive entre peticiones');
});
```

Nota para el constructor: la reflexión reemplaza a la regex a propósito (una regex no ve `private static ?User $actual`,
ni varias clases por archivo). El primer test del archivo es el que prueba que el candado muerde; no se borra.

### Test — `tests/Feature/Rendimiento/ListadoDeUsuariosConRolDelegadoTest.php`

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

use function Pest\Livewire\livewire;

/**
 * Con super_admin el listado no ejecuta las policies (Gate::before corta
 * antes). Con un rol delegado sí: UserPolicy::update y ::delete corren por
 * fila y preguntan los roles de cada cuenta. Eso no puede costar consultas por
 * fila: con 5 o con 40 cuentas, las mismas consultas.
 */
uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('mfa.enabled', false);

    $superAdmin = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($superAdmin, 'web');

    $permisos = ['view_any_user', 'view_user', 'update_user', 'delete_user', 'delete_any_user'];
    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $delegado = Role::findOrCreate('encargado_de_personal', 'web');
    $delegado->givePermissionTo($permisos);

    $encargado = User::factory()->create();
    $encargado->assignRole($delegado);

    // Una cuenta con el rol que lo puede todo, para que la policy recorra
    // también esa rama por fila.
    rendimientoSembrarCuentas(1, 'jefa', $superAdmin);

    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $this->actingAs($encargado->refresh());
});

/** Inserta cuentas con un rol sin pasar por los eventos del modelo (rápido y sin candados de asignación). */
function rendimientoSembrarCuentas(int $cantidad, string $prefijo, string $rol = 'operador_de_prueba'): void
{
    $clave = Hash::make('x');
    $rolId = Role::findOrCreate($rol, 'web')->getKey();

    foreach (range(1, $cantidad) as $i) {
        $id = DB::table('users')->insertGetId([
            'name' => "Cuenta {$prefijo} {$i}",
            'email' => "{$prefijo}{$i}@ejemplo.test",
            'password' => $clave,
            'created_at' => now(),
            'updated_at' => now(),
        ]);

        DB::table('model_has_roles')->insert([
            'role_id' => $rolId,
            'model_type' => (new User)->getMorphClass(),
            'model_id' => $id,
        ]);
    }
}

function rendimientoConsultasDe(Closure $accion): int
{
    DB::flushQueryLog();
    DB::enableQueryLog();
    $accion();
    $total = count(DB::getQueryLog());
    DB::disableQueryLog();
    DB::flushQueryLog();

    return $total;
}

it('el listado de usuarios con rol delegado hace las mismas consultas con 5 que con 40 cuentas', function (): void {
    rendimientoSembrarCuentas(5, 'pocas');

    // Calentamiento sin medir: cachés de permisos, de Shield y del arranque de Filament.
    livewire(ListUsers::class);
    $conPocas = rendimientoConsultasDe(fn () => livewire(ListUsers::class)->assertSuccessful());

    rendimientoSembrarCuentas(35, 'muchas');
    $conMuchas = rendimientoConsultasDe(fn () => livewire(ListUsers::class)->assertSuccessful());

    expect($conMuchas)->toBe($conPocas, "Consultas por fila: {$conPocas} con 5 cuentas, {$conMuchas} con 40");
});
```

### Pasos

1. `bash $S/verificar.sh mejora-rendimiento-nucleo 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t3 -- ./vendor/bin/pest tests/Feature/Rendimiento/EstadoEstaticoBajoOctaneTest.php tests/Feature/Rendimiento/ListadoDeUsuariosConRolDelegadoTest.php tests/Feature/UserResourceEliminacionTest.php'`
2. Si algo sale rojo, seguir lo dicho arriba y volver a correr el mismo comando.
3. PHPStan completo y Pint (`tests/Feature/Rendimiento`, más `app/Filament/Resources/UserResource.php` si se tocó), con tarea `3`.
4. Commit: `test(rendimiento): candados de estado estático bajo Octane y del listado de usuarios con rol delegado`.

## Tarea 4 — Sesiones en Redis con persistencia, con guarda de arranque (H5)

Decisión de César (1-dic). Local y tests siguen con `SESSION_DRIVER=database`; el driver `redis` se activa solo en el
`.env` de producción.

**Archivos:**
- `config/database.php`: `use Illuminate\Support\Str;` y la clave `'redis'` **completa** (ver el aviso en H5: reemplaza
  a la de fábrica). Antes de escribirla, abrir `vendor/laravel/framework/config/database.php` y copiar `client`,
  `options`, `default` y `cache` tal cual están (host, port, username, password, max_retries, backoff_*, etc.); añadir:

```php
        'sessions' => [
            'url' => env('REDIS_URL'),
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'username' => env('REDIS_USERNAME'),
            'password' => env('REDIS_PASSWORD'),
            'port' => env('REDIS_PORT', '6379'),
            // Base propia: un FLUSHDB de la caché (o de la cola) no cierra las sesiones.
            'database' => env('REDIS_SESSION_DB', '2'),
            // Prefijo propio, por si alguien apunta dos conexiones a la misma base.
            'options' => [
                'prefix' => env('REDIS_SESSION_PREFIX', Str::snake((string) env('APP_NAME', 'laravel')).'_ses:'),
            ],
            // más los mismos max_retries, backoff_* y command_retries de 'default'
        ],
```

  El `options.prefix` por conexión debe ganar al de `redis.options` (`PhpRedisConnector` mezcla las opciones de la
  conexión sobre las globales): comprobarlo leyendo el conector en `vendor/`; si no fuera así, parar y anotarlo en
  `bloqueo.md`.
- `app/Support/Seguridad/ArranqueDeProduccion.php`: nuevo `problemasDeRedisDeSesion()` (privado, `@return list<string>`)
  sumado a `problemas()` junto a `problemasDeLaSesion()`, y una línea más en el docblock de la clase:

```php
    /** @return list<string> */
    private static function problemasDeRedisDeSesion(): array
    {
        if ((string) config('session.driver') !== 'redis') {
            return [];
        }

        $clave = config('database.redis.sessions.password');
        $texto = is_string($clave) ? strtolower(trim($clave)) : '';

        if ($texto === '' || $texto === 'null') {
            return ['REDIS_PASSWORD está vacía o es null con SESSION_DRIVER=redis en producción: las sesiones (la identidad de cada funcionario) quedarían en un Redis sin clave.'];
        }

        return [];
    }
```

  `problemas(false)` sigue devolviendo `[]` sin mirar nada: la guarda no aplica fuera de producción.
- `.env.example` (todo comentado, para no romper local ni tests): dentro del bloque de sesión, tras `SESSION_DRIVER=database`,
  un comentario («Producción: sesiones en Redis con persistencia AOF, que se configura en infra-contabo, no acá») y

```
# SESSION_DRIVER=redis
# SESSION_CONNECTION=sessions
# REDIS_SESSION_DB=2
# REDIS_SESSION_PREFIX=sistema_boilerplate_ses:
```

  Nota deliberada: `SESSION_CONNECTION=sessions` **no** va activa. Con `SESSION_DRIVER=database` (local y tests) esa
  variable apunta a una conexión SQL llamada `sessions` que no existe y rompería el login. Va junto al driver redis,
  en las notas de producción. Corregir la línea de `SESSION_CONNECTION` de la lista de variables (hoy dice «conexión de
  base de datos») para que diga «conexión SQL o de Redis, según el driver», y en el bloque `# Redis` añadir que
  `REDIS_PASSWORD` **debe** tener valor en producción si las sesiones van a Redis.
- `CHANGELOG.md`, en `## Sin publicar`, al principio:

```
### Rendimiento: sesiones en Redis con persistencia (opcional, solo producción)

- Nueva conexión `sessions` en `config/database.php` (base `REDIS_SESSION_DB`, por omisión 2; prefijo
  `REDIS_SESSION_PREFIX`, por omisión `<app>_ses:`), distinta de la cola y de la caché.
- `ArranqueDeProduccion` no arranca en producción con `SESSION_DRIVER=redis` y `REDIS_PASSWORD` vacía o `null`.
- Nota de despliegue: la persistencia (AOF: `appendonly yes`, `appendfsync everysec`) se configura en `infra-contabo`, no
  en este repo; comprobarla ANTES de cambiar el driver. El primer despliegue con `SESSION_DRIVER=redis` cierra todas
  las sesiones vivas (hoy están en la tabla `sessions` y no se copian a Redis): avisar a quien esté trabajando.
  Local y tests siguen con `SESSION_DRIVER=database`.
```

### Test de aceptación — `tests/Feature/Rendimiento/SesionesEnRedisTest.php`

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\ArranqueDeProduccion;

/**
 * Las sesiones en Redis no pueden compartir base ni prefijo con la cola o la
 * caché (un FLUSHDB de la caché cerraría todas las sesiones), y no pueden
 * arrancar en producción contra un Redis sin clave.
 */
function rendimientoProduccionConSesionesEnRedis(?string $clave): void
{
    config()->set('mfa.enabled', true);
    config()->set('mfa.show_code', false);
    config()->set('session.secure', true);
    config()->set('session.cookie', '__Host-sistema_session');
    config()->set('session.path', '/');
    config()->set('session.domain', null);
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('session.driver', 'redis');
    config()->set('database.redis.sessions.password', $clave);
}

it('la conexión de sesiones no es la de la cola ni la de la caché', function (): void {
    $redis = config('database.redis');
    $sesiones = $redis['sessions'];

    $colaConexion = (string) config('queue.connections.redis.connection');
    $cacheConexion = (string) config('cache.stores.redis.connection');

    expect($sesiones)->toBeArray()
        ->and($colaConexion)->not->toBe('sessions')
        ->and($cacheConexion)->not->toBe('sessions');

    foreach ([$colaConexion, $cacheConexion] as $otra) {
        expect((string) $sesiones['database'])->not->toBe((string) $redis[$otra]['database'])
            ->and($sesiones['options']['prefix'])->not->toBe($redis['options']['prefix']);
    }
});

it('el prefijo de sesión por omisión termina en _ses:', function (): void {
    expect(config('database.redis.sessions.options.prefix'))->toEndWith('_ses:');
});

it('en producción con sesiones en Redis y sin clave no arranca', function (?string $clave): void {
    rendimientoProduccionConSesionesEnRedis($clave);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('REDIS_PASSWORD');
})->with([
    'null' => [null],
    'vacía' => [''],
    'en blanco' => ['   '],
    'el texto null' => ['null'],
]);

it('en producción con sesiones en Redis y con clave arranca', function (): void {
    rendimientoProduccionConSesionesEnRedis('una-clave-larga-de-prueba');

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});

it('comprobar() aborta el arranque en producción sin clave de Redis', function (): void {
    rendimientoProduccionConSesionesEnRedis(null);
    app()->detectEnvironment(fn (): string => 'production');

    try {
        expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class, 'REDIS_PASSWORD');
    } finally {
        app()->detectEnvironment(fn (): string => 'testing');
    }
});

it('fuera de producción la guarda no aplica', function (): void {
    rendimientoProduccionConSesionesEnRedis(null);

    expect(ArranqueDeProduccion::problemas(false))->toBe([]);
});

it('con el driver de base de datos la clave de Redis no importa', function (): void {
    rendimientoProduccionConSesionesEnRedis(null);
    config()->set('session.driver', 'database');

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});
```

Rojo esperado: «la conexión de sesiones…», «el prefijo…», las cuatro filas de «sin clave no arranca» y «comprobar()»
fallan (no existe `database.redis.sessions` ni la guarda). Las otras tres (con clave, fuera de producción, driver de
base de datos) entran en verde y fijan que la guarda no sobre-dispare.

### Pasos

1. Rojo: `bash $S/verificar.sh mejora-rendimiento-nucleo 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t4 -- ./vendor/bin/pest tests/Feature/Rendimiento/SesionesEnRedisTest.php'`
2. Implementar los cuatro archivos (más `.env.example`).
3. Verde: `bash $S/verificar.sh mejora-rendimiento-nucleo 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-t4 -- ./vendor/bin/pest tests/Feature/Rendimiento/SesionesEnRedisTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConsoleCommandsTest.php'`
4. PHPStan completo y Pint (`config/database.php app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/Rendimiento`), con tarea `4`.
5. Commit: `perf(sesiones): conexión Redis propia para las sesiones y guarda de arranque sin clave de Redis`.

## Verificación final

- `bash $S/verificar.sh mejora-rendimiento-nucleo final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rn-final -- ./vendor/bin/pest tests/Feature/Rendimiento tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/RetencionDeDatosTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConsoleCommandsTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/ObservabilidadTest.php tests/Feature/Sitio tests/Feature/ArranqueDeProduccionTest.php'`
- `bash $S/verificar.sh mejora-rendimiento-nucleo final '~/bin/carga-segura rn-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-rendimiento-nucleo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mejora-rendimiento-nucleo final 'universal-pattern-detector --with-semgrep .'`

La suite completa con MariaDB la corre el CI del PR (runner del Xeon); en local no hay docker.

## Fuera de alcance

- Índice `activity_log.created_at`, N+1 de los listados con super_admin y presupuesto con 10 mil filas: carril
  `calidad-rendimiento` (`~/ai-worktrees/hefesto-calidad-rend`).
- Configurar la persistencia AOF del Redis y cambiar el `SESSION_DRIVER` real de producción: es de `infra-contabo`
  y del `.env` de producción, no de este repo. Aquí solo queda la conexión, la guarda y la nota del CHANGELOG.
- Cambiar `config/session.php` o el driver por omisión de local y tests (siguen en `database`).
- Buscador ARCOP `BuscadorDePersonas` (H6): cambiar el `LIKE '%…%'` cambia qué encuentra; decisión de producto.
- Memorizar `FilamentResourceInspector::discover()` (H7) y cachear el `COUNT(*)` de la API (H8): costo bajo, no compensa.
- Poda de filas `failed` del outbox; índices compuestos del outbox (con la poda la tabla queda chica).
- LCP/INP en navegador, cambios de UI, migraciones, push, PR, otros repos, subir el cupo de carga-segura, `pkill -f`.
- Singletons del contenedor con estado de la petición: el candado de la Tarea 3 no los cubre (ver su docblock).

## Crítica Opus (solo lectura)

1-dic, subagente Opus de solo lectura: CAMBIOS (H5 contra decisión de César, candado estático débil, poda sin filas no entregadas); aplicados en Tareas 2, 3 y nueva Tarea 4.

> Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0, 1-dic): la skill solo critica con DeepSeek, sin saldo, y Gemini aún no está integrado como crítico (dev-86 lo agrega). La revisión de código sí pasa por Codex y Gemini.


## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final` con el comando literal acordado por coordinación: `gh pr checks <N> -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks <N> -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
