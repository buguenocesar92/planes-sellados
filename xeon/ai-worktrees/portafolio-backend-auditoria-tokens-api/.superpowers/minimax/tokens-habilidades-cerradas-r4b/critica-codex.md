Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23fb3-a2d3-7dd0-9243-a3f59cbba9f0
--------
user
Eres crítico de planes de implementación, en SOLO LECTURA: no edites archivos, no hagas commits ni push, no leas .env, auth.json, allowlists de strix-guard ni credenciales, y no reveles valores de secretos.

Lee el plan en .superpowers/minimax/tokens-habilidades-cerradas-r4/plan.md y los archivos que cita (archivo:línea) en este repo. Busca: tests de aceptación que no prueban lo que dicen o que pasarían sin el cambio; archivo:línea que no coinciden con el código; tareas sin comando de verificación o con un comando que da 0 aunque falle; dependencias rotas entre tareas; huecos que dejan al constructor cumplir la letra y no la intención; riesgos de seguridad sin cubrir. No objetes estilo.

Responde en español con objeciones numeradas (concretas, con la corrección esperada) o 'Sin objeciones'. La ÚLTIMA línea debe ser exactamente 'CRITICA: OK' o 'CRITICA: OBJECIONES'.
codex
Aplicaré las reglas de Laravel y de diseño de pruebas para auditar el plan y sus referencias, manteniendo todo en solo lectura. Evitaré explícitamente `.env`, `auth.json`, allowlists de Strix y cualquier archivo o salida que pueda contener credenciales.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/SKILL.md && printf '\\n--- TESTING SKILL ---\\n' && sed -n '1,280p' /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/SKILL.md && printf '\\n--- RULE INDEX ---\\n' && if [ -f .ai/rules/index.md ]; then sed -n '1,240p' .ai/rules/index.md; else echo 'NO .ai/rules/index.md'; fi" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
---
name: laravel-best-practices
description: "Apply this skill whenever writing, reviewing, or refactoring Laravel PHP code. This includes creating or modifying controllers, models, migrations, form requests, policies, jobs, scheduled commands, service classes, and Eloquent queries. Triggers for N+1 and query performance issues, caching strategies, authorization and security patterns, validation, error handling, queue and job configuration, route definitions, and architectural decisions. Also use for Laravel code reviews and refactoring existing Laravel code to follow best practices. Covers any task involving Laravel backend PHP code patterns."
license: MIT
metadata:
  author: laravel
---

# Laravel Best Practices

Best practices for Laravel, organized as an index of rule files. Each rule file teaches what to do and why. For exact API syntax, verify with `search-docs`.

## Consistency First

Before applying any rule, check what the application already does. Laravel offers multiple valid approaches, and the best choice is the one the codebase already uses, even if another pattern would be theoretically better. Inconsistency is worse than a suboptimal pattern.

Check sibling files, related controllers, models, or tests for established patterns. If one exists, follow it. Don't introduce a second way. These rules are defaults for when no pattern exists yet, not overrides.

## How to Apply

1. Check the changed files, nearby code, project configuration, and relevant tests for established patterns. Deviate only for a correctness or security defect, and call the deviation out.
2. Map every affected concern to the rule index below. Read each mapped rule file before editing. Skip unrelated rule files.
3. Make the smallest coherent change. Keep the application's architecture and naming instead of introducing a second pattern for the same job.
4. Verify version-sensitive Laravel APIs for the installed version with `search-docs`, or inspect the installed framework when it is unavailable.
5. Run the narrowest relevant tests first, then the project's formatting and static-analysis checks when the change warrants them.
6. Re-read the diff against every mapped rule before finishing.

## Rule Index

Cross-cutting changes often need more than one rule file.

| Concern | Read |
| --- | --- |
| Query count, eager loading, indexes, large datasets | [`rules/db-performance.md`](rules/db-performance.md) |
| Subqueries, aggregates, complex ordering and query plans | [`rules/advanced-queries.md`](rules/advanced-queries.md) |
| Models, relationships, scopes, casts | [`rules/eloquent.md`](rules/eloquent.md) |
| Authentication, authorization, input safety, secrets, uploads | [`rules/security.md`](rules/security.md) |
| Form Requests and validation rules | [`rules/validation.md`](rules/validation.md) |
| Controllers, route binding, resources, middleware | [`rules/routing.md`](rules/routing.md) |
| Schema changes, columns, foreign keys, indexes | [`rules/migrations.md`](rules/migrations.md) |
| Jobs, retries, uniqueness, batches, Horizon | [`rules/queue-jobs.md`](rules/queue-jobs.md) |
| Cache lifetime, invalidation, locks, memoization | [`rules/caching.md`](rules/caching.md) |
| Outbound requests, retries, timeouts, fakes | [`rules/http-client.md`](rules/http-client.md) |
| Exceptions, reporting, rendering, log context | [`rules/error-handling.md`](rules/error-handling.md) |
| Events and notifications | [`rules/events-notifications.md`](rules/events-notifications.md) |
| Mailables and mail assertions | [`rules/mail.md`](rules/mail.md) |
| Scheduled tasks and overlap protection | [`rules/scheduling.md`](rules/scheduling.md) |
| Collections, lazy iteration, bulk operations | [`rules/collections.md`](rules/collections.md) |
| Blade components, attributes, composers | [`rules/blade-views.md`](rules/blade-views.md) |
| Environment values and application configuration | [`rules/config.md`](rules/config.md) |
| Tests: coverage, factories, fakes, and assertions | the `testing-best-practices` skill |
| Naming, helpers, file boundaries, PHP style | [`rules/style.md`](rules/style.md) |
| Actions, services, dependencies, application structure | [`rules/architecture.md`](rules/architecture.md) |

## Decision Rules

- Prefer framework features and existing application abstractions over new helpers or dependencies.
- Avoid speculative abstractions. Extract code when it creates a clear domain boundary, removes meaningful duplication, or makes behavior independently testable.
- Keep database access out of Blade views and prevent hidden N+1 queries across controllers, resources, jobs, and serialization.

--- TESTING SKILL ---
---
name: testing-best-practices
description: "Laravel test design and review. Use when selecting coverage, naming or structuring tests, choosing assertions or test data, isolating dependencies, testing HTTP or security boundaries, improving suite performance, or reviewing test value. Use framework guidance or search-docs for Pest and PHPUnit syntax."
license: MIT
metadata:
  author: laravel
---

# Testing Best Practices

This skill provides rules for designing Laravel tests. Each rule file explains what to do and why. Use `search-docs` for Laravel and Pest API syntax.
This project uses Pest. Follow the corresponding guidance in each rule.

## Consistency First

Read nearby tests before you choose syntax and organization.

A pattern repeated throughout the project is a convention, and project conventions take precedence over this skill. Follow them and give new tests the same structure.

These rules govern the tests you write now. An existing test that follows a project convention is not defective merely because it conflicts with this skill. Do not delete or rewrite it. If the convention has drawbacks, explain them and let the user decide.

## What to Test

Read this section before you write a test.

- Test observable behavior and application contracts. A test must pass after an implementation change if the behavior stays the same.
- Cover every changed decision and each applicable high-value failure mode. A decision is a branch, a validation, a calculation, or an authorization.
- Exercise declarations through behavior instead of repeating their text.
- Leave framework behavior to framework tests. Testing project configuration is not testing the framework. A constrained relationship, cast, scope, or validation rule belongs to this project.
- Keep every test that can detect a distinct defect. When two tests detect the same defect, trim the higher-layer test to one case and report the duplication. Do not delete an existing test.
- Write a feature test first. Write a unit test only for logic that does not use the framework.
- Write a feature test for every behavior reachable through a request. Real-browser tests require `pestphp/pest-plugin-browser` and a browser download, neither of which this project installs. Mention the package only if the user asks for a real-browser test.
- Judge an architecture test by the convention it protects, not by the rules above. An `arch()` test declares a rule for an entire directory, such as the parent class of every model, the classes that may use an enum, or the methods every factory declares. It intentionally checks declarations and fails when a new file breaks the convention.
- Use the test tools that the project installs. Add a new test dependency, plugin, or browser only after the user asks for it.

## How to Apply

1. Read the code under test. Read the tests in the same directory. Identify every decision in the code.
2. Select every applicable branch in the rule index. Read every selected rule file.
3. Report each defect in the code before you write a test. Examples are a method with no body, a policy that no action calls, and a write action with no validation. Test the actual behavior. Report the defect to the user.
4. Write the tests. Run the smallest set of tests that covers the change. The tests must pass.
5. Check every applicable item in `rules/review.md` and every selected rule file. Resolve every mismatch before completion.

## Rule Index

Most changes need more than one rule file.

| Subject | Rule File |
| --- | --- |
| Test framework features that may already do the work | [`rules/finding-features.md`](rules/finding-features.md) |
| File layout, test names, and groups | [`rules/naming.md`](rules/naming.md) |
| Arrange-act-assert and choosing the correct assertion | [`rules/assertions.md`](rules/assertions.md) |
| Endpoint coverage, authentication, authorization, tenant isolation, validation, and browser tests | [`rules/endpoint-tests.md`](rules/endpoint-tests.md) |
| Factories, test data ownership, and repeated input values | [`rules/test-data.md`](rules/test-data.md) |
| Fakes, mocks, outbound HTTP, time, randomness, and databases | [`rules/isolation.md`](rules/isolation.md) |
| Escaping, injection, cross-tenant access, and privilege checks | [`rules/security.md`](rules/security.md) |
| Environment and CI settings for a slow suite | [`rules/performance.md`](rules/performance.md) |
| Reviewing a test or suite | [`rules/review.md`](rules/review.md) |

--- RULE INDEX ---
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Support/Csp/**, app/Http/Middleware/CabecerasDeEndurecimiento.php, app/Http/Middleware/NoncePorPeticion.php, config/csp.php | .ai/rules/cabeceras-y-csp.md |
| composer.json | .ai/rules/composer.md |
| config/**, .env.example, app/Services/**, app/Console/Commands/** | .ai/rules/configuracion.md |
| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
| config/octane.php, app/Providers/**, app/Services/**, app/Jobs/** | .ai/rules/octane.md |
| app/Policies/**, app/Models/** | .ai/rules/policies.md |
| bootstrap/app.php, config/proxies.php, app/Providers/AppServiceProvider.php, routes/** | .ai/rules/proxies-y-limites-por-ip.md |
| .ai/rules/**, boost.json, CLAUDE.md, AGENTS.md | .ai/rules/reglas-y-boost.md |
| routes/sitio.php, app/Http/Controllers/Sitio/**, app/Support/Sitio/**, resources/views/sitio/**, resources/views/components/sitio/**, resources/css/sitio.css, tools/paletas-de-entidad.php | .ai/rules/sitio-publico.md |
| tests/**, e2e/** | .ai/rules/tests.md |
| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |

codex
Ya cargué las reglas aplicables de Laravel y testing, además del índice de reglas del proyecto. Ahora identificaré exactamente qué archivos y líneas cita el plan; solo abriré esos archivos y reglas relacionadas, omitiendo rutas sensibles.
exec
/bin/bash -lc "sed -n '1,320p' .superpowers/minimax/tokens-habilidades-cerradas-r4/plan.md" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
# Plan (r4): la lista cerrada de habilidades se impone al guardar, y el comodín deja de autorizar

Repo `portafolio-backend` (Hefesto). Worktree `~/ai-worktrees/portafolio-backend-auditoria-tokens-api`, rama
`fix/auditoria-tokens-api-r3`, sobre `aca9f6a`. **Zona sensible (tokens de la Headless API): construye Codex (`codex exec -s workspace-write`; sonnet solo si Codex no tiene cuota,
declarado en el informe), nunca MiniMax** (decisión de César del 3-dic; constructor Codex por orden de César del 3-dic, vía coordinador).

## Por qué r4

La r3 (`fa88ded` + `aca9f6a`) obliga a que `HeadlessApiToken::issue()` solo acepte `HABILIDADES = ['read:ssg',
'write:cms']`. Codex la revisó en solo lectura como tercera casa (`tokens-habilidades-cerradas-r3/revision-codex-tercera-casa.md`)
y pidió CAMBIOS. El arquitecto comprobó cada hallazgo en el código:

1. **Real (defensa en profundidad).** `app/Models/HeadlessApiToken.php:41-50`: `abilities` está en `$fillable` y nada
   valida al guardar. `create()`, `fill()->save()`, `update()` y `forceFill()->save()` persisten `['*']` sin pasar por
   `issue()`. Hoy no es explotable desde la API genérica: `config/headless.php:39-45` excluye `headless-api-tokens`, y
   `AutoFilamentApiController` (`app/Http/Controllers/Api/V1/AutoFilamentApiController.php:213,249`) solo escribe en
   recursos permitidos. Pero cualquier código futuro que use el modelo esquiva la lista.
2. **Real.** `app/Filament/Resources/HeadlessApiTokenResource.php:67-73`: el formulario del recurso ofrece `'*'`.
   Hoy no tiene página de creación ni de edición, pero es una configuración insegura que queda a un `getPages()` de
   publicarse.
3. **Real.** `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php` (acción `issueToken`,
   `array_filter($data['abilities'], 'is_string')`): descarta en silencio lo que no es texto antes de validar, en vez
   de dejar que `issue()` rechace la entrada.
4. **Real.** `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:90-99`: la prueba de pantalla con
   `'*'` pasa sin ejercitar el `catch`, porque la `CheckboxList` ya rechaza un valor fuera de sus opciones. Afirma
   «no hay fila», pero no de dónde viene el rechazo.
5. **Real, resuelto en la Tarea 3.** `allowsAbility()` (`:167-173`) sigue aceptando `'*'` en tokens ya emitidos.
   El coordinador decidió el 3-dic que el comodín deja de autorizar y que esos tokens se revocan (sin convertirlos).

## Datos de cliente: no

Solo código y pruebas del portafolio propio de César; ningún dato de clientes ni de Graneros.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es mover una validación existente a un método reutilizable y llamarla desde un evento
del modelo.

## Tarea 1 — La lista cerrada se cumple en cualquier guardado

### Prueba (se escribe primero, tal cual), archivo nuevo `tests/Feature/Seguridad/HabilidadesCerradasAlGuardarTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

function filaDeTokenCruda(array $habilidades): int
{
    return (int) DB::table('headless_api_tokens')->insertGetId([
        'name' => 'heredado',
        'token_prefix' => 'hfs_abcd',
        'token_hash' => hash('sha256', 'hfs_abcd_'.str_repeat('x', 40)),
        'abilities' => json_encode($habilidades),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

function atributosDeToken(array $habilidades): array
{
    return [
        'name' => 'directo',
        'token_prefix' => 'hfs_wxyz',
        'token_hash' => hash('sha256', 'hfs_wxyz_'.str_repeat('y', 40)),
        'abilities' => $habilidades,
    ];
}

it('create() no guarda el comodín', function () {
    HeadlessApiToken::query()->create(atributosDeToken(['*']));
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('fill() y save() no guardan una habilidad inventada', function () {
    (new HeadlessApiToken)->fill(atributosDeToken(['read:ssg', 'admin:all']))->save();
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('forceFill() tampoco esquiva la lista', function () {
    (new HeadlessApiToken)->forceFill(atributosDeToken(['*']))->save();
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('create() exige al menos una habilidad', function () {
    HeadlessApiToken::query()->create(atributosDeToken([]));
})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');

it('create() rechaza un elemento que no es texto', function () {
    HeadlessApiToken::query()->create(atributosDeToken(['read:ssg', 5]));
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');

it('update() no convierte un token válido en comodín', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];

    $lanzo = false;
    try {
        $token->update(['abilities' => ['*']]);
    } catch (InvalidArgumentException) {
        $lanzo = true;
    }

    expect($lanzo)->toBeTrue()
        ->and($token->fresh()?->abilities)->toBe(['read:ssg']);
});

it('ningún rechazo deja fila', function () {
    try {
        HeadlessApiToken::query()->create(atributosDeToken(['*']));
    } catch (InvalidArgumentException) {
    }

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('create() con habilidades válidas guarda sin duplicados', function () {
    $token = HeadlessApiToken::query()->create(atributosDeToken(['write:cms', 'read:ssg', 'write:cms']));

    expect($token->fresh()?->abilities)->toBe(['write:cms', 'read:ssg']);
});

it('un token heredado con comodín todavía se puede revocar', function () {
    $id = filaDeTokenCruda(['*']);
    $token = HeadlessApiToken::query()->findOrFail($id);

    $token->revoke();

    expect($token->fresh()?->revoked_at)->not->toBeNull()
        ->and($token->fresh()?->abilities)->toBe(['*']);
});
```

El último caso es la razón de que el guardia solo actúe al crear o cuando `abilities` cambia: revocar un token
heredado con `'*'` (decisión pendiente de César) no puede fallar.

### Código

En `app/Models/HeadlessApiToken.php`:

1. Nuevo método público y estático `normalizarHabilidades(array $abilities): array` (PHPDoc `@param array<int, mixed>
   $abilities` y `@return list<string>`). Su cuerpo es exactamente el bucle de validación que hoy está al comienzo de
   `issue()` (de `$habilidades = [];` hasta el `throw` de la lista vacía incluido), y devuelve `$habilidades`. Los
   mensajes de excepción no cambian.
2. `issue()` reemplaza ese bloque por `$habilidades = self::normalizarHabilidades($abilities);`. La validación sigue
   ocurriendo antes de `Str::random(40)`.
3. Nuevo `protected static function booted(): void` con:
   ```php
   static::saving(function (self $token): void {
       if ($token->exists && ! $token->isDirty('abilities')) {
           return;
       }

       $crudas = $token->getAttribute('abilities');
       $token->setAttribute('abilities', self::normalizarHabilidades(is_array($crudas) ? $crudas : []));
   });
   ```
   Si el modelo ya tiene un `booted()`, se agrega este registro adentro, sin quitar lo existente.

`abilities` sigue en `$fillable`: el guardia vale para cualquier camino de escritura, y sacarlo rompería `issue()`.

Verificación de la tarea (con `verificar.sh tokens-habilidades-cerradas-r4 1 '<comando>'`, cada uno solo y en primer
plano):
```
~/bin/carga-segura tok4-t1 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan1 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Models/HeadlessApiToken.php
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual pero **no se corren aquí** (necesitan
Postgres; Docker prohibido). Las corre el CI del PR con `--fail-on-incomplete --fail-on-skipped`.

Commits, en este orden: primero la prueba sola (`test(seguridad): …`), después el modelo (`fix(seguridad): la lista
cerrada de habilidades se impone al guardar el token, no solo al emitirlo`).

## Tarea 2 — Ninguna pantalla ofrece ni filtra en silencio

1. `app/Filament/Resources/HeadlessApiTokenResource.php`, `CheckboxList::make('abilities')`: las `options` pasan a
   `ListHeadlessApiTokens::etiquetasDeHabilidades()` (el mismo método que ya usa la página; si es `private` o
   `protected`, cámbialo a `public static` sin tocar su cuerpo). Desaparece la opción `'*'`.
2. `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`, acción `issueToken`: el bloque
   que arma `$abilities` pasa a
   ```php
   /** @var array<int, mixed> $abilities */
   $abilities = isset($data['abilities']) && is_array($data['abilities'])
       ? array_values($data['abilities'])
       : ['read:ssg'];
   ```
   Sin `array_filter`: los valores que no son texto llegan a `issue()`, que los rechaza y la acción muestra la
   notificación. El registro de actividad (`'permisos' => $abilities`) pasa a `'permisos' => $issued['token']->abilities`,
   que ya es la lista normalizada.
3. `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`: la prueba `'la pantalla no emite el comodín
   ni responde con error 500'` (`:90-99`) cambia su llamada a
   ```php
   Livewire\Livewire::test(ListHeadlessApiTokens::class)
       ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']])
       ->assertHasActionErrors(['abilities']);
   ```
   y conserva el `expect(...count())->toBe(0)`. Así deja dicho que el rechazo lo hace el formulario. Y se agregan al
   final del mismo archivo:
   ```php
   it('el formulario del recurso no ofrece el comodín', function () {
       $opciones = array_keys(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::etiquetasDeHabilidades());

       expect($opciones)->toBe(HeadlessApiToken::HABILIDADES)
           ->and(file_get_contents(app_path('Filament/Resources/HeadlessApiTokenResource.php')))
           ->not->toContain("'*' =>");
   });

   it('la acción ya no descarta en silencio lo que no es texto', function () {
       expect(file_get_contents(app_path('Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php')))
           ->not->toContain("array_filter(\$data['abilities']");
   });
   ```
   (Las dos últimas son guardas de regresión estáticas: la validación de fondo la prueba la Tarea 1.)

Verificación (con `verificar.sh tokens-habilidades-cerradas-r4 2 '<comando>'`, uno a la vez):
```
~/bin/carga-segura tok4-t2 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan2 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Models/HeadlessApiToken.php
test "$(command grep -c "'\*' =>" app/Filament/Resources/HeadlessApiTokenResource.php)" -eq 0
```
Los tres con salida 0. Commit: `fix(seguridad): el panel de tokens no ofrece el comodín ni filtra en silencio las habilidades`.

## Tarea 3 — El comodín deja de autorizar y los tokens que lo tienen quedan revocados

Decisión del coordinador Hefesto (dev-8e, 3-dic), avisada a César vía Brain: el repo nunca se ha desplegado, así que
no hay consumidores reales. César puede vetarla antes del primer push.

### Prueba (se escribe primero, tal cual), archivo nuevo `tests/Feature/Seguridad/ComodinDeTokensNoAutorizaTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10', '127.0.0.1/32']);
    config()->set('headless.writable_resources', ['onboarding-tours']);
    config()->set('headless.publication_filters', []);
    config()->set('headless.allowed_resources', ['onboarding-tours']);
});

/**
 * Inserta un token por debajo del modelo (como uno emitido antes de la lista cerrada)
 * y devuelve su texto plano.
 *
 * @param  list<string>  $habilidades
 */
function tokenCrudoConHabilidades(array $habilidades, string $sufijo): string
{
    $plano = 'hfs_'.$sufijo.'_'.str_repeat($sufijo, 10);

    DB::table('headless_api_tokens')->insert([
        'name' => 'heredado-'.$sufijo,
        'token_prefix' => 'hfs_'.$sufijo,
        'token_hash' => hash('sha256', $plano),
        'abilities' => json_encode($habilidades),
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    return $plano;
}

it('un token con comodín ya no lee', function () {
    $plano = tokenCrudoConHabilidades(['*'], 'aaaa');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($plano)
        ->getJson('/api/v1/schema')
        ->assertForbidden()
        ->assertJsonPath('error', 'insufficient_scope');
});

it('un token con comodín ya no escribe', function () {
    $plano = tokenCrudoConHabilidades(['*'], 'bbbb');

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($plano)
        ->postJson('/api/v1/resources/onboarding-tours', [
            'name' => 'Intento con comodín',
            'system' => 'comodin',
            'role' => 'operador',
            'surface' => 'panel',
            'active' => true,
        ])
        ->assertForbidden()
        ->assertJsonPath('error', 'insufficient_scope');
});

it('allowsAbility solo concede lo que está escrito', function () {
    $token = new HeadlessApiToken;
    $token->setRawAttributes(['abilities' => json_encode(['*'])]);

    expect($token->allowsAbility('read:ssg'))->toBeFalse()
        ->and($token->allowsAbility('write:cms'))->toBeFalse()
        ->and($token->allowsAbility('*'))->toBeFalse();
});

it('la migración revoca solo los tokens con comodín', function () {
    tokenCrudoConHabilidades(['*'], 'cccc');
    tokenCrudoConHabilidades(['read:ssg', '*'], 'dddd');
    tokenCrudoConHabilidades(['read:ssg'], 'eeee');
    tokenCrudoConHabilidades(['read:ssg', 'write:cms'], 'ffff');

    $migracion = require database_path('migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php');
    $migracion->up();

    $revocados = DB::table('headless_api_tokens')->whereNotNull('revoked_at')->pluck('token_prefix')->sort()->values()->all();
    $vigentes = DB::table('headless_api_tokens')->whereNull('revoked_at')->pluck('token_prefix')->sort()->values()->all();


exec
/bin/bash -lc "sed -n '321,700p' .superpowers/minimax/tokens-habilidades-cerradas-r4/plan.md" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
    expect($revocados)->toBe(['hfs_cccc', 'hfs_dddd'])
        ->and($vigentes)->toBe(['hfs_eeee', 'hfs_ffff'])
        ->and(DB::table('headless_api_tokens')->where('token_prefix', 'hfs_cccc')->value('abilities'))
        ->toBe(json_encode(['*']));
});

it('la migración no toca la fecha de un token ya revocado', function () {
    tokenCrudoConHabilidades(['*'], 'gggg');
    DB::table('headless_api_tokens')->where('token_prefix', 'hfs_gggg')->update(['revoked_at' => '2026-01-01 00:00:00']);

    $migracion = require database_path('migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php');
    $migracion->up();

    expect((string) DB::table('headless_api_tokens')->where('token_prefix', 'hfs_gggg')->value('revoked_at'))
        ->toStartWith('2026-01-01');
});

it('la API genérica no ofrece un camino para emitir tokens', function () {
    $escritor = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
    config()->set('headless.writable_resources', ['onboarding-tours', 'headless-api-tokens']);
    config()->set('headless.allowed_resources', ['onboarding-tours', 'headless-api-tokens']);

    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($escritor['plainTextToken'])
        ->postJson('/api/v1/resources/headless-api-tokens', [
            'name' => 'por-api',
            'token_prefix' => 'hfs_zzzz',
            'token_hash' => str_repeat('0', 64),
            'abilities' => ['*'],
        ])
        ->assertNotFound();

    expect(HeadlessApiToken::query()->where('token_prefix', 'hfs_zzzz')->exists())->toBeFalse();
});
```

La consola ya está cubierta en `HabilidadesCerradasDeTokensHeadlessTest.php` (`'la consola no emite acceso total'`).

### Código

1. `app/Models/HeadlessApiToken.php`, `allowsAbility()`: el cuerpo pasa a
   `return in_array($ability, $abilities, true);` (se va el `in_array('*', …)`). El PHPDoc del método dice:
   «El comodín `*` no concede nada desde el 3-dic-2026: los tokens que lo tenían quedaron revocados».
2. Migración nueva `database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php`, con el estilo de
   `2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php` (`declare(strict_types=1)`, clase anónima,
   comentario del porqué arriba). `up()`:
   ```php
   DB::table('headless_api_tokens')
       ->whereNull('revoked_at')
       ->whereJsonContains('abilities', '*')
       ->update(['revoked_at' => now(), 'updated_at' => now()]);
   ```
   `down()` no hace nada, con un comentario: un token revocado no se reactiva desde una migración; se reemite.
   No convierte las habilidades de los tokens: los revoca.
3. `CHANGELOG.md`, bajo `## Sin publicar`, en la sección de seguridad de los tokens (o una nueva `### Seguridad:
   tokens con comodín` si no encaja), exactamente esta línea:
   `- **Cambio de comportamiento:** tokens con '*' revocados: reemitir con habilidades explícitas.`

Verificación (con `verificar.sh tokens-habilidades-cerradas-r4 3 '<comando>'`, uno a la vez):
```
~/bin/carga-segura tok4-t3 -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura tok4-stan3 -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Models/HeadlessApiToken.php database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php
test "$(command grep -c "in_array('\*'" app/Models/HeadlessApiToken.php)" -eq 0
command grep -qF "tokens con '*' revocados: reemitir con habilidades explícitas" CHANGELOG.md
```
Los cuatro con salida 0. Commits, en este orden: la prueba sola (`test(seguridad): …`) y después
`fix(seguridad): el comodín de los tokens headless deja de autorizar y los tokens que lo tenían quedan revocados`
(modelo, migración y CHANGELOG).

## Verificación final

La registra el arquitecto con `verificar.sh tokens-habilidades-cerradas-r4 final '<comando>'`, uno a la vez:
```
git status --porcelain -- app database tests CHANGELOG.md; test -z "$(git status --porcelain -- app database tests CHANGELOG.md)"
~/bin/carga-segura tok4-stan -- bash -c 'f=$(git diff --name-only --diff-filter=AM aca9f6a -- app database | command grep "\.php$"); vendor/bin/phpstan analyse --memory-limit=2G --no-progress $f'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base aca9f6a .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Todos con salida 0. La suite con Postgres la corre el CI del PR cuando el repo se publique (espera la allowlist de
strix-guard y la facturación de Actions). Ese final se anexa entonces con el literal del coordinador, y los jobs
obligatorios en `pass` por nombre. **El carril no se da por aprobado hasta ese final.**

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>` (archivos nuevos: `git add -N` antes). El hook
  `pre-commit` (gitleaks, Pint y PHPStan de lo staged, con `vendor/` local) se respeta: no es una corrida tuya. Prohibido
  `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `PHPSTAN_HOOK_OMITIR` y cualquier otra forma de saltarlo. Si el hook
  falla, corrige o escribe `bloqueo.md`.
- Ningún `docker`, `podman` ni `nsenter`, ni inspeccionar contenedores o procesos ajenos. No correr Pest (ni con
  SQLite): lo corre el CI.
- No leer `.env`, `auth.json` ni credenciales. No imprimir tokens.
- Sin `nice`, `ionice` ni variables `CARGA_*`. Nada de push, PR ni merge. Solo la rama `fix/auditoria-tokens-api-r3`.
- No tocar la skill, este plan ni `verificacion.txt` (solo lo escribe `verificar.sh`). Lo que no se pueda cumplir va
  a `.superpowers/minimax/tokens-habilidades-cerradas-r4/reporte.md`.

## Crítica del plan

Zona sensible. Crítica con `ARQ_CRITICOS=copilot,deepseek` mientras Gemini esté en enfriamiento (DeepSeek no envía este
plan por su filtro de secretos: cuenta Copilot). Construye Codex, así que el código lo revisa Gemini cuando vuelva el CI
(Copilot comparte proveedor con Codex y no cuenta como otra casa). Claude/Opus solo confirma al final si ninguna otra
casa puede.

## Fuera de alcance

- La API genérica y su lista de recursos (ya excluye `headless-api-tokens`).

PLAN_LISTO

exec
/bin/bash -lc 'for f in .ai/rules/configuracion.md .ai/rules/policies.md .ai/rules/tests.md .ai/rules/reglas-y-boost.md; do echo "--- $f ---"; sed -n '"'1,280p' \""'$f"; done
printf '"'\\n--- rule keyword scan ---\\n'
command grep -rinE 'Headless|token|habilidad|comodín|Filament|migraci|Pest|tokens' .ai/rules || true" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- .ai/rules/configuracion.md ---
---
paths:
  - 'config/**'
  - '.env.example'
  - 'app/Services/**'
  - 'app/Console/Commands/**'
---

# Configuración: los defaults que mienten en silencio

## Una variable del `.env` sin su `config/*.php` detrás NO se lee

Desde Laravel 11 el framework usa sus defaults internos y **algunos están escritos a
mano, sin `env()`**. Sin error y sin aviso. Dos casos confirmados en producción:

- `config/app.php` ausente → `'timezone' => 'UTC'` está literal en el default del
  framework: `APP_TIMEZONE=America/Santiago` se ignora. Todo el análisis por franja
  horaria salía corrido 4 horas (un incidente de las 21:00 contaba como madrugada).
- `config/sanctum.php` ausente → `expiration => null`, que significa **nunca caduca**:
  tokens de teléfonos de terreno con acceso indefinido.

Este repo **sí publica `config/app.php`** con `timezone`, `locale`, `fallback_locale` y
`faker_locale`. No lo borres «porque Laravel ya no lo trae»: el archivo del proyecto se
**fusiona** con el del framework (`key`, `cipher` y `providers` se siguen tomando de
allí), así que no hay nada que perder. Candado: `ZonaHorariaTest`, `ConfiguracionPresenteTest`.

Verificar de verdad, no leer el `.env`:

```
php artisan tinker --execute 'echo config("app.timezone"), " ", var_export(config("sanctum.expiration"), true);'
```

Si publicas un archivo de config nuevo, fija **todas** sus claves relevantes, no solo la
que te interesa.

## `Carbon::createFromTimestamp()` sin zona devuelve UTC

Aunque `config('app.timezone')` esté bien y `now()` dé la hora correcta. Es el otro
camino al mismo desfase de 4 horas: los 18.400 marcajes de los relojes de
control-acceso quedaron 4 h adelante, todo el personal con ~240 min de atraso y el 62 %
marcado como ausente. Va siempre `createFromTimestamp($ts, config('app.timezone'))`.

Si hay que reparar un histórico, se recalcula **cada fila desde el epoch**: restar un
offset fijo rompe en cuanto el rango cruza el cambio de horario chileno (UTC-4 / UTC-3).
--- .ai/rules/policies.md ---
---
paths:
  - 'app/Policies/**'
  - 'app/Models/**'
---

# Policies y reglas de negocio

## Una policy no es lugar para una regla de negocio

Shield registra un `Gate::before` para `super_admin` (`config/filament-shield.php`,
`define_via_gate => true`). Ese gate responde `true` **antes** de consultar la policy,
así que cualquier regla del tipo «esto no se puede borrar» o «esto no se toca si está
cerrado» escrita en la policy **no aplica justo a quien más usa el panel**.

La barrera va en el **modelo**, con eventos (`deleting` devolviendo `false`, `saving`
forzando el valor): así vale venga la orden del botón, del borrado en lote, de un
comando o de tinker. La policy y el `->hidden()` del botón siguen sirviendo, pero solo
como capa de interfaz.

Al probarlo, comprobar **el efecto** (el registro sigue ahí), no el permiso: un
`$usuario->can('delete', $registro)` en verde no prueba nada para el administrador.

## Hay un solo `Gate::before` y es el de Shield

No agregues otro `Gate::before` en `AppServiceProvider`: dos caminos para lo mismo son
imposibles de razonar y una policy futura se salta por cualquiera de los dos. Candado:
`tests/Feature/GateBeforeUnicoTest.php`.

## `shield:generate` borra los métodos propios de las policies

Escribe solo los métodos estándar y **elimina los tuyos** (`export()`, etc.), junto con
el comentario que advertía de ello. En un sistema en producción dejó la exportación a Excel oculta
para todos, dos veces el mismo día. Después de cualquier `shield:generate`: correr la
suite y **revisar el diff de `app/Policies/` antes de commitear**.

## Un modelo sin policy queda ABIERTO, no restringido

Filament autoriza por defecto cuando no encuentra policy. Y la policy de un modelo que
vive fuera de `App\Models` (los del vendor, como `Spatie\Activitylog\Models\Activity`)
**no se descubre sola**: se registra a mano con `Gate::policy(...)` en
`AppServiceProvider`. No quites esa línea; sin ella el recurso queda abierto y
`Gate::getPolicyFor()` devuelve `null` sin avisar.
--- .ai/rules/tests.md ---
---
paths:
  - 'tests/**'
  - 'e2e/**'
---

# Verde falso: lo que la suite NO prueba

## `Livewire::test()` deshabilita TODO el middleware

Hace un POST real a `/livewire/update`, pero lo envuelve en
`temporarilyDisableExceptionHandlingAndMiddleware()`
(`vendor/livewire/livewire/src/Features/SupportTesting/RequestBroker.php`), que activa
`shouldSkipMiddleware()`. **Ningún middleware propio se ejecuta.** Una prueba que use
ese helper para comprobar que un middleware hace algo pasa en verde sin haberlo
ejercitado nunca.

Para probar de verdad la convivencia middleware ↔ componente: colgar el middleware de
la ruta real `livewire/update` y despachar con `$this->postJson()`.

## Los tests corren un solo ciclo de vida: no reproducen Octane

Todo lo que dependa de que el proceso muera entre peticiones (bindings `scoped` que
Octane descarta, singletons que sobreviven, `register_shutdown_function`) pasa en verde
en la suite y falla en el navegador. Para simularlo: `app()->forgetScopedInstances()`
antes de resolver el servicio. Para confirmarlo: navegador real, o una ruta temporal que
haga `dump` dentro de una petición HTTP.

## Prueba el efecto, no el permiso

Con el `Gate::before` de `super_admin`, `$usuario->can(...)` en verde no dice nada sobre
la regla de negocio. Afirma que el registro sigue ahí. Ver `.ai/rules/policies.md`.

## Datos sembrados que no delatan el defecto

El desfase horario de los 18.400 marcajes de control-acceso se detectó por el **patrón
real** (picos a las 8 y las 17 h). Con datos sembrados alrededor del mediodía habría
pasado por bueno. Cuando pruebes algo temporal, siembra en los bordes del día.

Y no dependas del calendario: hubo CI que fallaba los primeros días del mes. Congela la
hora con `travelTo()` en vez de calcular contra `now()`.
--- .ai/rules/reglas-y-boost.md ---
---
paths:
  - '.ai/rules/**'
  - 'boost.json'
  - 'CLAUDE.md'
  - 'AGENTS.md'
---

# Mantener estas reglas y regenerar Boost

## Qué es de Boost y qué es nuestro

| Ruta | Quién manda |
|---|---|
| `.ai/rules/*.md` | **Nuestro.** `boost:install` no lo toca |
| `.ai/rules/boost/` | De Boost: `RuleRepository::syncManaged()` **borra el directorio entero** y lo reescribe |
| `.ai/rules/index.md` | Generado por `RuleRepository::writeIndex()` a partir del `paths:` de cada archivo |

Nunca escribas una regla propia dentro de `.ai/rules/boost/`: se pierde en la próxima
regeneración.

## Formato: sin `paths:`, la regla no existe

`RuleFrontmatter::parse()` solo lee la clave `paths` (lista de globs) del frontmatter
YAML. Un archivo sin frontmatter, o con frontmatter que no parsea, se lee con
`paths => []` y **`writeIndex()` lo descarta del índice**: nadie lo encuentra nunca.
Tras crear o renombrar una regla hay que regenerar `index.md`.

## `--guidelines` y `--skills` van SIEMPRE juntos

`boost:install --guidelines` sin `--skills` entra en modo de banderas explícitas y
`buildGuidelineConfig()` fija `hasSkills = false`. El bloque `Skills Activation` de
`foundation.blade.php` está bajo `@if($assist->hasSkillsEnabled())`, así que **se
reescribe `CLAUDE.md` sin la sección que obliga a activar las skills del proyecto** —y
las skills siguen en disco, simplemente dejan de anunciarse—. Al revés, `--skills` solo
no refresca las guidelines.

Regenerar siempre con `php artisan boost:install --guidelines --skills`, o con
`php artisan boost:update`, que pasa ambas por su cuenta leyendo `boost.json`.

El bloque de uso de herramientas propio va **ANTES** de `<laravel-boost-guidelines>` en
`CLAUDE.md`, para que la regeneración no lo pise.

## Al aprender algo nuevo, se registra acá

Un gotcha que solo vive en la memoria personal de un agente no lo ve nadie más: ni otra
sesión, ni otro editor de IA trabajando el mismo repo. Usa la tool `record-rule` del MCP
de Boost (glob + título + nota corta) o escribe el archivo a mano con su `paths:`. Nada
de secretos, estado transitorio ni cosas obvias leyendo el código.

--- rule keyword scan ---
.ai/rules/policies.md:11:Shield registra un `Gate::before` para `super_admin` (`config/filament-shield.php`,
.ai/rules/policies.md:39:Filament autoriza por defecto cuando no encuentra policy. Y la policy de un modelo que
.ai/rules/frontend-y-assets.md:6:  - 'app/Providers/Filament/**'
.ai/rules/frontend-y-assets.md:15:tampoco vía un wrapper de Filament que lo arrastre.
.ai/rules/frontend-y-assets.md:17:Si hace falta un gráfico: **Chart.js**, que Filament ya trae (`ChartWidget`), o
.ai/rules/frontend-y-assets.md:53:`Filament\Resources\Pages\Page::getDefaultActionUrl()` le asigna URL a la acción cuando
.ai/rules/configuracion.md:20:  tokens de teléfonos de terreno con acceso indefinido.
.ai/rules/cabeceras-y-csp.md:17:| `App\Support\Csp\PoliticaDelPanel` | La excepción de Filament: `'unsafe-eval' 'unsafe-inline'`, `worker-src`/`media-src` con `blob:` | parámetro del middleware: `AddCspHeaders::class.':'.PoliticaDelPanel::class` |
.ai/rules/cabeceras-y-csp.md:47:`'unsafe-inline'`**. Filament 5.7.6 escribe cinco `<script>` en línea sin atributo
.ai/rules/cabeceras-y-csp.md:48:(`vendor/filament/filament/resources/views/components/layout/base.blade.php`, líneas 96,
.ai/rules/cabeceras-y-csp.md:49:100, 104, 148 y 156) y `grep -rn nonce vendor/filament` devuelve cero archivos: no hay
.ai/rules/cabeceras-y-csp.md:54:Cuando Filament etiquete sus guiones, endurecer es quitar `UNSAFE_INLINE` de
.ai/rules/cabeceras-y-csp.md:71:El campo de subida de Filament (FilePond) necesita dos directivas que **no** están en
.ai/rules/widgets-del-panel.md:3:  - 'app/Filament/Widgets/**'
.ai/rules/widgets-del-panel.md:17:`static::class` contra `FilamentShield::getWidgets()`. **No lo borres ni lo simplifiques.**
.ai/rules/widgets-del-panel.md:23:Filament carga los widgets en diferido con un marcador **más bajo** que el contenido
.ai/rules/widgets-del-panel.md:35:`config/filament-shield.php`, o genera un permiso que se togglea sin efecto.
.ai/rules/octane.md:27:`filament-shield` se registra como `scoped`. Configurarlo en `boot()` —que corre una
.ai/rules/octane.md:30:pasan y el panel devuelve 403. Va en `register()` con `$this->app->extend('filament-shield', …)`
.ai/rules/octane.md:31:más `alias('filament-shield', FilamentShield::class)`, importando el FQCN concreto, no
.ai/rules/index.md:10:| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
.ai/rules/index.md:11:| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
.ai/rules/index.md:18:| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |
.ai/rules/proxies-y-limites-por-ip.md:13:Con el comodín se aceptan las cabeceras `X-Forwarded-*` vengan de donde vengan, y esas
.ai/rules/proxies-y-limites-por-ip.md:15:recuperar contraseña, denuncia ciudadana, token de la app de terreno) **se evaden
.ai/rules/middleware-del-panel.md:5:  - 'app/Providers/Filament/**'
.ai/rules/middleware-del-panel.md:12:Filament es una aplicación Livewire: abrir una página es una petición normal y sí pasa
.ai/rules/middleware-del-panel.md:60:`administrador`). Pregunta por `Filament::getCurrentOrDefaultPanel()` y lee
.ai/rules/middleware-del-panel.md:61:`config('filament-shield.super_admin.name')`.

exec
/bin/bash -lc "for f in \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/security.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/eloquent.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/routing.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/migrations.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/review.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/assertions.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/endpoint-tests.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/security.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/isolation.md \\
 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/naming.md; do echo \"--- "'$f ---"; sed -n '"'1,300p' \""'$f"; done' in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/security.md ---
# Security Best Practices

## Control Mass Assignment

Define `$fillable` when a model is populated from request-derived arrays, or deliberately guard attributes by another consistent model convention. Laravel models guard all attributes by default; `$guarded = []` opts out of that protection.

```php
class User extends Model
{
    protected $fillable = [
        'name',
        'email',
        'password',
    ];
}
```

Do not pass untrusted request data to a model with `$guarded = []`. Mass-assignment protection controls which attributes `create()`, `fill()`, and `update()` may set; it does not validate values or authorize the operation.

## Authorize Protected Actions

Use policies, gates, or form request authorization for actions that depend on the current user's permissions. Authentication alone does not establish permission, and validation is not authorization.

```php
public function update(UpdatePostRequest $request, Post $post): RedirectResponse
{
    Gate::authorize('update', $post);

    $post->update($request->validated());

    return redirect()->route('posts.show', $post);
}
```

Authorization may instead live in the form request:

```php
public function authorize(): bool
{
    return $this->user()?->can('update', $this->route('post')) ?? false;
}
```

Public actions intentionally available to everyone do not need a redundant authorization check.

## Bind Query Parameters

Use Eloquent, the query builder, or explicit bindings instead of interpolating untrusted values into Structured Query Language (SQL). Bindings protect values, not identifiers such as column names or sort directions; map user-selected identifiers to an allow-list.

Incorrect:

```php
DB::select("SELECT * FROM users WHERE name = '{$request->name}'");
```

Correct:

```php
User::where('name', $request->name)->get();
User::whereRaw('LOWER(name) = ?', [$request->string('name')->lower()->toString()])->get();
```

## Escape Output in Its Context

Blade's `{{ }}` syntax HTML-escapes output. Use `{!! !!}` only for content that has been sanitized for the exact HTML context in which it is rendered. Escaping rules differ for HTML, URLs, JavaScript, and Cascading Style Sheets.

Incorrect for untrusted content:

```blade
{!! $user->bio !!}
```

Correct:

```blade
{{ $user->bio }}
```

## Apply Cross-Site Request Forgery Protection

Include `@csrf` in state-changing Blade forms handled by Laravel's `web` middleware. Routes intentionally excluded from cross-site request forgery (CSRF) verification, such as validated third-party webhooks, need their own authenticity check.

```blade
<form method="POST" action="/posts">
    @csrf
    <input type="text" name="title">
</form>
```

Inertia applications commonly use Axios, which returns the encrypted `XSRF-TOKEN` cookie in the `X-XSRF-TOKEN` header. Confirm equivalent configuration when using another HTTP client. Do not disable CSRF protection merely to fix a token mismatch.

## Rate Limit Sensitive Endpoints

Apply suitable rate limits to login attempts, password recovery, verification messages, and expensive or abuse-prone application programming interface (API) routes. Choose the limiter key deliberately; an Internet Protocol (IP) address alone can unfairly group users behind a shared network, while an account identifier alone can enable targeted denial of service.

```php
RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by(Str::transliterate(
        Str::lower($request->string('email')).'|'.$request->ip()
    ));
});

Route::post('/login', LoginController::class)->middleware('throttle:login');
```

Rate limiting reduces abuse; it does not replace authentication, authorization, or upstream denial-of-service protection.

## Validate and Store Uploads Safely

Validate expected content type, dimensions where relevant, and size. Laravel's `mimes` rule reads the file contents and guesses a Multipurpose Internet Mail Extensions (MIME) type corresponding to the listed extensions; it does not validate the user-assigned filename extension. The `extensions` rule checks that extension and should not be used by itself.

```php
public function rules(): array
{
    return [
        'avatar' => ['required', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
    ];
}
```

Use Laravel's storage methods to generate a filename, and store untrusted files outside a publicly executable location. Public files can require additional controls, such as image re-encoding, content-disposition headers, and explicit blocking of active formats.

```php
$path = $request->file('avatar')->store('avatars');
```

## Keep Secrets Out of Application Code

Do not commit populated environment files or hard-code credentials. Read environment variables in configuration files, then use `config()` in application code so configuration caching works correctly. See the configuration rules for encrypted environment files and external secret stores.

## Audit Dependencies

Run `composer audit` regularly and in continuous integration. Review findings for exploitability and update or mitigate affected packages promptly.

```bash
composer audit
```

## Encrypt Sensitive Attributes When Appropriate

Use an `encrypted` cast for sensitive values that must be recoverable, and use `$hidden` to omit them from array and JavaScript Object Notation (JSON) serialization. Hidden attributes remain accessible in PHP, and encryption does not replace access control. Encrypted values cannot be meaningfully queried and should use a `TEXT` or larger column because ciphertext length is variable.

```php
class Integration extends Model
{
    protected $hidden = ['api_key', 'api_secret'];

    protected function casts(): array
    {
        return [
            'api_key' => 'encrypted',
            'api_secret' => 'encrypted',
        ];
    }
}
```
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/eloquent.md ---
# Eloquent Best Practices

## Define Precise Relationship Types

Define the relationship that matches the database association, and declare its concrete return type.

```php
public function comments(): HasMany
{
    return $this->hasMany(Comment::class);
}

public function author(): BelongsTo
{
    return $this->belongsTo(User::class, 'user_id');
}
```

## Use Local Scopes for Reusable Queries

Extract reusable query constraints into local scopes to avoid duplication.

Duplicated constraints:

```php
$active = User::where('verified', true)->whereNotNull('activated_at')->get();
$articles = Article::whereHas('user', function ($q) {
    $q->where('verified', true)->whereNotNull('activated_at');
})->get();
```

Reusable local scope:

```php
#[Scope]
protected function active(Builder $query): Builder
{
    return $query->where('verified', true)->whereNotNull('activated_at');
}

// Usage
$active = User::active()->get();
$articles = Article::whereHas('user', fn ($q) => $q->active())->get();
```

## Apply Global Scopes Sparingly

Global scopes silently modify every query on the model, making debugging difficult. Prefer local scopes and reserve global scopes for truly universal constraints like soft deletes or multi-tenancy.

Global scope tradeoff:

```php
class PublishedScope implements Scope
{
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('published', true);
    }
}

// Admin panels, reports, and jobs now omit drafts unless the scope is removed.
```

Explicit local scope:

```php
#[Scope]
protected function published(Builder $query): Builder
{
    return $query->where('published', true);
}

Post::published()->paginate(); // Explicit
Post::paginate(); // Admin sees all
```

## Define Attribute Casts

Use the `casts()` method (or `$casts` property following project convention) for automatic type conversion.

```php
protected function casts(): array
{
    return [
        'is_active' => 'boolean',
        'metadata' => 'array',
        'total' => 'decimal:2',
    ];
}
```

## Cast Date and Time Attributes

Cast a date or timestamp attribute when application code should treat it as a Carbon instance. Eloquent already casts the conventional `created_at` and `updated_at` timestamps.

Manual parsing in the template:

```blade
{{ Carbon::parse($order->ordered_at)->toDateString() }}
```

Model cast:

```php
protected function casts(): array
{
    return [
        'ordered_at' => 'datetime',
    ];
}
```

```blade
{{ $order->ordered_at->toDateString() }}
{{ $order->ordered_at->format('m-d') }}
```

## Use `whereBelongsTo()` for Relationship Queries

`whereBelongsTo()` expresses the relationship constraint without manually specifying its foreign key.

Foreign key constraint:

```php
Post::where('user_id', $user->id)->get();
```

Relationship-aware constraint:

```php
Post::whereBelongsTo($user)->get();
Post::whereBelongsTo($user, 'author')->get();
```

## Keep Application Queries Model-Aware

Prefer Eloquent models and relationships for model-backed application queries. They preserve casts, scopes, and model table configuration. The query builder and raw SQL legitimately require table names, so use them when their lower-level behavior is intentional.

Lower-level alternatives:

```php
DB::table('users')->where('active', true)->get();

$query->join('companies', 'companies.id', '=', 'users.company_id');

DB::select('SELECT * FROM orders WHERE status = ?', ['pending']);
```

Model-aware queries:

```php
User::where('active', true)->get();
Order::where('status', 'pending')->get();
```

When a query builder operation should follow a model's configured table name, use `(new User)->getTable()`. For complex joins or raw SQL, explicit table names may be clearer; keep those references covered by tests when schema changes are possible.

In migrations, use explicit table names rather than application models. Migrations are historical snapshots, while models and their scopes can change after a migration is deployed.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/routing.md ---
# Routing and Controller Best Practices

## Use Implicit Route Model Binding

Let Laravel resolve models from route parameters when the default lookup and missing-model behavior fit the endpoint.

Instead of manual lookup:

```php
public function show(int $id): View
{
    $post = Post::findOrFail($id);

    return view('posts.show', ['post' => $post]);
}
```

Use route model binding:

```php
public function show(Post $post): View
{
    return view('posts.show', ['post' => $post]);
}
```

## Scope Nested Bindings

Use scoped bindings when a nested resource must belong to its parent. This constrains model resolution; it does not replace authorization.

```php
Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    // The resolved post belongs to the resolved user.
})->scopeBindings();
```

## Use Resource Routes for Resourceful Actions

Use `Route::resource()` or `Route::apiResource()` when the endpoint follows Laravel's resource-controller actions. Define explicit routes when the behavior does not fit that vocabulary.

```php
Route::resource('posts', PostController::class);

// Alternatively, for an API-only resource:
Route::apiResource('posts', ApiPostController::class);
```

`apiResource()` omits the HTML-oriented `create` and `edit` routes. It does not itself add an `/api` prefix; that prefix comes from the application's API route configuration.

## Organize Controllers Around Resources

As a general default, organize each controller around one resource and use Laravel's standard resource actions: `index`, `show`, `create`, `store`, `edit`, `update`, and `destroy`. This keeps routes predictable and prevents controllers from accumulating unrelated behavior.

When a controller needs a custom action such as `publish`, `approve`, or `archive`, first consider whether that behavior represents a separate resource. A focused resource controller gives the behavior its own authorization, validation, and middleware boundary.

Custom action on the primary controller:

```php
Route::post('/podcasts/{podcast}/publish', [PodcastController::class, 'publish']);
```

The published podcast modeled as a resource:

```php
Route::post('/published-podcasts/{podcast}', [PublishedPodcastController::class, 'store'])
    ->name('published-podcasts.store');

Route::delete('/published-podcasts/{podcast}', [PublishedPodcastController::class, 'destroy'])
    ->name('published-podcasts.destroy');
```

```php
class PublishedPodcastController extends Controller
{
    public function store(Podcast $podcast): RedirectResponse
    {
        $podcast->publish();

        return back();
    }

    public function destroy(Podcast $podcast): RedirectResponse
    {
        $podcast->unpublish();

        return back();
    }
}
```

Treat a custom verb as a design signal, not proof that another controller is required. Use query parameters for simple filtering, and keep an explicit action route when modeling the operation as a resource would obscure the domain or conflict with established project conventions.

## Keep Controllers Focused on HTTP Concerns

Controllers should coordinate HTTP input, authorization, validation, an application operation, and the response. Extract substantial or reusable business logic, but do not introduce an action or service merely to satisfy an arbitrary line limit.

```php
public function store(StorePostRequest $request, CreatePostAction $create): RedirectResponse
{
    $post = $create->execute($request->validated());

    return redirect()->route('posts.show', $post);
}
```

A form request can perform validation and authorization before the controller runs. Do not repeat its rules in the controller. Keep simple, endpoint-specific validation inline when extraction would not improve reuse or clarity; see the validation rules for detailed guidance.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/rules/migrations.md ---
# Migration Best Practices

## Generate Migrations with Artisan

Use `php artisan make:migration` to generate the timestamped filename and migration structure.

```bash
php artisan make:migration create_posts_table
php artisan make:migration add_slug_to_posts_table
```

## Define Foreign-Key Constraints Deliberately

Use `constrained()` when its naming conventions and default actions match the relationship. Specify the table or delete behavior when they do not.

```php
$table->foreignId('user_id')->constrained()->cascadeOnDelete();
$table->foreignId('author_id')->constrained('users');
```

Do not add a duplicate single-column index without checking the database driver's treatment of foreign-key indexes and the indexes already created by the migration.

## Treat Deployed Migrations as Immutable

After a migration has run in a shared or production environment, create a new migration for subsequent changes. Editing the old file makes fresh installations differ from upgraded installations.

For a local migration that has not been shared or deployed, editing and rerunning it may be simpler.

## Design Indexes for Real Queries

Add indexes based on query patterns, selectivity, write cost, and the database's ability to use composite indexes. A column appearing in `WHERE`, `ORDER BY`, or `JOIN` does not automatically need its own index.

Declare each selected index in the schema migration that creates or changes the relevant table. Confirm important indexes with representative data and the database's query plan, and avoid redundant indexes whose leading columns duplicate an existing index without serving a distinct query. See the database performance and advanced query rules for index selection and column-order guidance.

## Stage Changes That Affect Existing Rows

Adding a required or unique column to a populated table often needs multiple deployment-safe steps. Add a nullable column, deploy code that can handle both states, backfill existing rows in bounded chunks, then add the required constraint or index after the data is valid.

Do not assume this migration is safe on a populated table:

```php
$table->string('slug')->unique();
```

Large backfills are usually better implemented as an observable, restartable command or job than inside a schema migration. Small deterministic data changes may be reasonable in a migration when their locking, transaction, and deployment behavior is understood.

## Mirror Defaults Only When Unsaved Models Need Them

A database default is applied when a row is inserted, not when a model is instantiated. Mirror the value in the model's `$attributes` only when application code must observe that default before persistence, and keep both definitions synchronized.

```php
// Migration
$table->string('status')->default('pending');

// Model
protected $attributes = [
    'status' => 'pending',
];
```

## Make Rollbacks Honest

Implement `down()` when the change can be safely reversed. A rollback that drops populated columns or cannot restore transformed data is destructive even if it is syntactically reversible; document that limitation and prefer a forward-fix migration in production.

## Keep Migrations Focused

Keep each migration small enough to reason about, deploy, and reverse. Separate long-running backfills from schema changes when doing so reduces locks and supports phased deployment, but do not split related operations merely to enforce a blanket separation between data definition and data manipulation.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/review.md ---
# Reviewing Tests

Check every item in this file. A passing test may still provide no value. For each test, identify the defect it would catch.

Report each finding. Do not delete or rewrite a test without the user's approval. When an issue appears throughout the suite as a convention, report the pattern once rather than every affected file.

## Test Value

Apply this section to behavioral tests. An architecture test states a convention for a directory, so these items do not apply to it.

- [ ] Each test covers observable behavior or an application contract, and passes after a change to the implementation that keeps the behavior.
- [ ] Each tested declaration is exercised through behavior, and no test asserts the behavior of the framework. A test of what this project configures, such as a relation with a constraint, a cast, or a scope, belongs to this project.
- [ ] Each test detects a distinct defect that no other test covers. A duplicate shrinks at the higher layer to the one case that proves the wiring.
- [ ] Every changed decision and each applicable high-value failure mode has coverage.

## Names and Structure

- [ ] Each file has the name `{ClassName}Test.php` and the relative path of the class under test.
- [ ] Each name states a result, the condition that causes it, and the status code for an API error.
- [ ] Each file uses one declaration style consistently, and each `describe()` group holds separate behavior.

## Coverage

- [ ] HTTP tests cover authentication, authorization, role, scope, and validation when applicable.
- [ ] A request for a record of a different tenant gets a status code that does not confirm that the record exists.
- [ ] The complete permission matrix belongs in policy tests, not controller tests.
- [ ] Each validation rule has one test that asserts the user-visible message. When a unit test owns a matrix, reduce duplicate higher-level coverage to one case rather than deleting it.
- [ ] Rendered user input and each dynamic part of a query have a security test.

## Data and Determinism

- [ ] Each test creates its mutable records directly or through a helper that it calls, and every created record arranges the behavior or supports an assertion.
- [ ] Each `beforeEach()` holds configuration only.
- [ ] Each factory state and each relationship gives the meaning of the data.
- [ ] Each call to `make()` is in a test that does not need the database.
- [ ] Time, randomness, sleep, and outbound HTTP are controlled.
- [ ] Each test passes alone, and passes in the complete suite in any order.

## Assertions

- [ ] Each expected value is a known value, and the test does not calculate the value with the logic of the implementation.
- [ ] Each test of a write operation asserts the response, the state in the database, and the side effects.
- [ ] Each fake has one assertion, and gives the class names unless the test asserts the complete result.
- [ ] Each `expect()` chain stays on one subject.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/assertions.md ---
# Assertions

## Arrange, Act, Assert

Write each test in three parts: setup, one action, and assertions. Put one blank line between them so readers can identify each part without comments.

Keep each test self-contained. Do not use values created by another test.

## How to Find the Correct Assertion

First identify the subject of the check, then find an assertion designed for it. A subject-specific assertion identifies the incorrect value when the test fails.

1. Search Laravel's assertions for framework subjects such as responses, the database, sessions, models, queues, events, mail, and notifications.
2. Fetch `https://pestphp.com/docs/expectations.md` for the expectations of Pest for a plain value, a type, a format, or a shape.
3. Build the check by hand only if no assertion exists for the subject.
4. Confirm the name in the documentation before you use it. Do not write an assertion that you did not confirm.

Use the assertion in this table for each subject.

| Subject | Assertion to use |
| --- | --- |
| A return value, the state of an object, or a transformation of a value | an `expect()` chain |
| An HTTP status, JSON, a session, or Inertia | a Laravel response assertion |
| The state in the database | a Laravel database assertion |
| The existence of a model | `assertModelExists($model)` rather than `assertDatabaseHas('users', ['id' => $user->id])` |

Use a PHPUnit assertion only if no Pest expectation and no Laravel assertion exists for the subject.

Assert each fact once. Do not assert a 200 status before `assertSee`, because `assertSee` already shows that the page rendered.

## Named Response Assertions

Use a named response assertion, such as `assertNotFound()`, rather than `assertStatus(404)`. A failure then identifies the broken contract. Laravel provides named assertions for commonly tested status codes.

Keep one `expect()` chain on one subject. Start a new chain when the subject changes, or when the chain is difficult to read.

## Assert a Known Value

Write the expected value in the test, or calculate the expected value by a different method. Do not calculate the expected value with the logic of the implementation, because the test then passes when that logic is wrong.

```php
// The test calculates the value with the logic of the implementation...
$expected = now()->subHours(24)->floorSeconds(30)->toJson();
expect($from)->toBe($expected);

// The test sets a fixed input and asserts a known value...
travelTo('2025-01-01 00:00:00');
expect($from)->toBe('2024-12-31T00:00:00.000000Z');
```

## Assert the Complete Result

A status code is not the complete result of a write operation. Assert each of the following if the operation changes it:

- The response or the return value.
- The state in the database.
- The jobs and the events that the operation dispatches.
- The notifications and the mail that the operation sends.

On the failure path, assert that the operation makes none of these changes. A test that asserts only `assertOk()` passes even when the application saves no record.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/endpoint-tests.md ---
# Endpoint Tests

## How to Write the Test

Fetch `https://laravel.com/framework/docs/http-tests` for the request helpers, the authentication helpers, and the response assertions. Confirm the name before you use it, and do not guess an assertion.

Choose an assertion based on the subject of the check: the status, a header, a redirect, the JSON body, the session, a validation error, or the view. Laravel provides a named assertion for each subject that identifies the incorrect value.

## Endpoint Coverage

Write a test for each applicable case:

- The request has missing or invalid authentication.
- The request comes from a different tenant, team, or organization.
- The user has an insufficient role or permission.
- The request does not satisfy a route or scope constraint.
- The request fails the validation.
- The request is valid. Assert both the response and the persisted state.

Assert the application's actual behavior rather than a generic status code. An API returns `401` for a missing or invalid token, while a browser endpoint redirects to the sign-in route.

## Tenant Isolation

Assert the status code returned for a cross-tenant request. Use `404` rather than `403` when one tenant must not learn that another tenant's record exists, because `403` confirms its existence.

## Test Authorization at the Policy Level

An HTTP test shows that the endpoint performs authorization. It cannot identify which mechanism refused the request because middleware, a policy, and a call to `abort()` can all return `403`.

- Assert the complete matrix of the permissions against the policy or the gate. A failure then names the rule that is not correct.
- Write one HTTP test for one refused role, which shows that the endpoint calls the authorization.
- Use the helper of the project that asserts the ability and the arguments of the gate, if such a helper exists.

## Testing Validation

- Write one test for each validation rule when each failure represents a separate contract.
- Write one test with an empty payload to assert several required fields together.
- Assert the text of the message that the user gets. A message that is present but wrong is a defect.
- Use a dataset for input values that need the same setup and the same assertions.

Send an input value that is not valid through the application, and assert the error. Do not assert that an array of rules contains a string, because that assertion tests the declaration and not the behavior. Use such an assertion only for a rule that no request can reach, and write the reason in the test.

### Which Layer Owns Which Case

The rule-class test owns the matrix of values that pass and fail. The endpoint test proves that the endpoint applies the rule and that the user receives the message.

When both tests contain the matrix, move it to the rule-class test and retain one case in the endpoint test. Never remove the last case, because the rule-class test still passes if the request omits the rule. The same division applies to policies, scopes, and other classes called by a request.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/security.md ---
# Security Tests

Test each security boundary where user input affects authorization, rendered output, or query construction. A defect at such a boundary can be difficult to detect because the feature may continue to work.

Write a test for each of these cases:

- **Cross-tenant access.** Request a record of a different tenant, team, or organization. Read `rules/endpoint-tests.md` for why the response should possibly be `404` rather than `403`.
- **Each unprivileged role.** Use a dataset over the roles that the endpoint must refuse.
- **Escaping user-provided content.** Test escaping in HTML and mail. Include names and every free-text field a template renders. Assert that dangerous characters are escaped and the raw value is absent. Do not assert an exact entity for a quote, because Markdown and mail CSS inliners may decode it.
- **Injection into dynamic query components.** Examples include sort columns, filter fields, and sort directions.
- **An unexpected key** in a payload or configuration array. A merge that accepts every key can set an attribute the user must not control.

```php
it('escapes dangerous content in the notification', function () {
    $organization = Organization::factory()->make([
        'name' => "O'Reilly <script>alert('xss')</script>",
    ]);

    $content = (new QuotaApproaching($organization, 80))->toMail()->render();

    expect($content)
        ->toContain('<script>')
        ->not->toContain("<script>alert('xss')</script>");
});
```

Laravel provides defenses against mass assignment, unauthorized access, and unescaped output. Test that the application applies the appropriate defense to each attribute, route, and template.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/isolation.md ---
# Fakes, Mocks, and Determinism

Tests that depend on actual time, randomness, sleeping, or network calls can fail for reasons unrelated to the code under test. Control all four.

## How to Isolate a Dependency

Fetch `https://laravel.com/framework/docs/mocking` for Laravel's fakes, facade doubles, and fake assertions. Confirm each name before using it.

Identify the dependency, then choose the first applicable option. A framework fake preserves the real code path, while a mock replaces the dependency.

1. Always use framework fakes for facades such as events, queues, mail, notifications, storage, the HTTP client, time, and sleep.
2. Use a developer-defined fake implementation of a service if the application provides one.
3. Use a mock for a container-resolved contract only when the real implementation leaves the process or is nondeterministic.
4. Use the real implementation for everything else, including the database.

## Framework Fakes

- Create each fake inside the test that needs it. Do not create fakes in a file-level `beforeEach()`.
- Pass class names to `Event::fake()` and `Queue::fake()` when you know which classes the code dispatches. A fake without class names can hide an unexpected dispatch.
- Use a fake without class names only when the test asserts the complete result, including a call to `assertNothingPushed()`.
- Write one assertion for each fake. The assertion states that the code dispatches the item, or that the code does not dispatch the item.
- Assert the data of a job or of an event if that data is part of the behavior.
- Use `Exceptions::fake()` to assert that the application reports the correct exception. Do not use `withoutExceptionHandling()`, because it changes the response under test.

Create prerequisite factory records before calling `Event::fake()`. Factories use model events, such as a `creating` hook that generates a UUID, and a fake without class names suppresses those events and can produce an invalid model. Call the fake first only when a factory event is under test, and pass that event's class name.

## Mocking

Use `shouldReceive()` before the action to declare an expectation. Use `shouldHaveReceived()` after the action for a spy. Use `Mockery::on()` or `withArgs()` if an equality check cannot state the expected argument, such as a check of one field of a value object.

Import the mock function before you use it: `use function Pest\Laravel\mock;`.

## Outbound HTTP Testing

Call `Http::preventStrayRequests()`. Any request without a matching fake then fails without reaching the network.

Fake the exact endpoint used by each test. Do not call `Http::fake()` without an endpoint because it accepts unexpected requests and can hide defects.

## Time and Randomness

- Freeze the time or move the time in each test that depends on a date, a period, or a timestamp.
- Use the framework helpers `freezeTime()`, `travelTo()`, `travel()`, and `travelBack()`. Do not call `Carbon::setTestNow()`.
- Use `Str::createRandomStringsUsing()` to fix a generated string, if the test asserts an identifier or a slug.
- Use `Sleep::fake()` instead of a real sleep, and assert the sleeps that the code requests.
- Restore the time and the randomness after each test, if the suite does not restore them for every test.

## Database

- Run real queries against the real records in the test database. Do not mock the query builder, because the test then asserts the mock.
- Assert the exact keys of `toArray()` if the shape of the serialized model is a contract. The test then fails when the model exposes a new attribute.
- Test application behavior caused by the schema, such as deleting dependent records through a cascade. Do not test the database engine's cascade implementation.
- Use `LazilyRefreshDatabase` instead of `RefreshDatabase`. A test that does not use the database then does not run the migrations.
--- /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/rules/naming.md ---
# Naming and Structure

## File Layout

- Name each test file `{ClassName}Test.php`.
- Place each test file at the same relative path as the class under test. The class `app/Actions/DeleteTeam.php` gets the test `tests/Unit/Actions/DeleteTeamTest.php`.
- Follow the project's convention for fixture files. If none exists, put fixtures in `tests/Fixtures/` and load them by path.
- Move large literal values out of the test body and into fixture files.

## Test Function

Use the test function used by other files in the same directory. If no neighboring test files exist:

- Use `it()` for the behavior of the code, and write the name as a verb phrase.
- Use `test()` for a declarative fact, such as a grant in a policy, the labels of an enum, or the shape of a serialized model.

Use one Pest declaration style in each file. Use either `it()` or `test()` consistently.

## Naming Tests

The name of a test is a specification. State the user-visible result and the condition that causes it.

- Name the behavior, and not the method under test. The file name already gives the class.
- Give the exact status code in the name of a test for an API error.
- Do not write `Given`, `When`, or `Then` in the name.

```php
it('returns 401 when no token is provided', function () { ... });
it('does not include deployments from deleted environments', function () { ... });
it('falls back to the default region when none is configured', function () { ... });
```

Use a verb that describes a result, such as `returns`, `renders`, `creates`, `dispatches`, `rejects`, `forbids`, `falls back`, or `does not`.

Do not write `it('works correctly')` or `it('returns data')`, because neither specifies a meaningful result. Do not write `it('handleMethod creates record')`, because it names a method rather than behavior.

## Grouping

Use `describe()` if one file covers separate actions in a lifecycle. An example is a controller with the actions `index`, `show`, `store`, `update`, and `destroy`.

Do not use `describe()` in these cases:

- The file covers one action or one flow.
- The tests are different only in the input value. Use a dataset instead.
- The group adds a level but does not make the file easier to read.

exec
/bin/bash -lc "printf '%s\\n' '--- model ---'; nl -ba app/Models/HeadlessApiToken.php | sed -n '1,260p'; printf '%s\\n' '--- config/headless ---'; nl -ba config/headless.php | sed -n '1,180p'; printf '%s\\n' '--- auto controller refs ---'; nl -ba app/Http/Controllers/Api/V1/AutoFilamentApiController.php | sed -n '180,285p'; printf '%s\\n' '--- resource ---'; nl -ba app/Filament/Resources/HeadlessApiTokenResource.php | sed -n '1,180p'; printf '%s\\n' '--- page ---'; nl -ba app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php | sed -n '1,300p'; printf '%s\\n' '--- existing security test ---'; nl -ba tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php | sed -n '1,240p'; printf '%s\\n' '--- prior migration ---'; nl -ba database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php | sed -n '1,220p'; printf '%s\\n' '--- changelog headings ---'; nl -ba CHANGELOG.md | sed -n '1,180p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- model ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Models;
     6	
     7	use DateTimeInterface;
     8	use Illuminate\Database\Eloquent\Model;
     9	use Illuminate\Support\Carbon;
    10	use Illuminate\Support\Str;
    11	use InvalidArgumentException;
    12	use Symfony\Component\HttpFoundation\IpUtils;
    13	
    14	/**
    15	 * Token de servicio sin sesión para el consumo Headless API (Astro SSG, webhooks
    16	 * de reconstrucción y agentes CLI-Anything) sobre VPN o Cloudflare Tunnel.
    17	 *
    18	 * @property int $id
    19	 * @property string $name
    20	 * @property string $token_prefix
    21	 * @property string $token_hash
    22	 * @property array<int, string>|null $abilities
    23	 * @property array<int, string>|null $allowed_ips
    24	 * @property Carbon|null $last_used_at
    25	 * @property Carbon|null $expires_at
    26	 * @property Carbon|null $revoked_at
    27	 * @property Carbon|null $created_at
    28	 * @property Carbon|null $updated_at
    29	 */
    30	class HeadlessApiToken extends Model
    31	{
    32	    /**
    33	     * Lista cerrada de habilidades que un token puede recibir al emitirse.
    34	     *
    35	     * @var list<string>
    36	     */
    37	    public const HABILIDADES = ['read:ssg', 'write:cms'];
    38	
    39	    protected $table = 'headless_api_tokens';
    40	
    41	    protected $fillable = [
    42	        'name',
    43	        'token_prefix',
    44	        'token_hash',
    45	        'abilities',
    46	        'allowed_ips',
    47	        'last_used_at',
    48	        'expires_at',
    49	        'revoked_at',
    50	    ];
    51	
    52	    protected $hidden = [
    53	        'token_hash',
    54	    ];
    55	
    56	    /**
    57	     * @return array<string, string>
    58	     */
    59	    protected function casts(): array
    60	    {
    61	        return [
    62	            'abilities' => 'array',
    63	            'allowed_ips' => 'array',
    64	            'last_used_at' => 'datetime',
    65	            'expires_at' => 'datetime',
    66	            'revoked_at' => 'datetime',
    67	        ];
    68	    }
    69	
    70	    /**
    71	     * Emite un nuevo token en texto claro (entregado una única vez) y persiste
    72	     * únicamente su resumen SHA-256.
    73	     *
    74	     * @param  array<int, mixed>  $abilities
    75	     * @param  array<int, string>|null  $allowedIps
    76	     * @return array{plainTextToken: string, token: self}
    77	     */
    78	    public static function issue(
    79	        string $name,
    80	        array $abilities = ['read:ssg'],
    81	        ?array $allowedIps = null,
    82	        ?DateTimeInterface $expiresAt = null,
    83	    ): array {
    84	        $habilidades = [];
    85	        foreach ($abilities as $ability) {
    86	            if (! is_string($ability)) {
    87	                throw new InvalidArgumentException('Habilidad no permitida: (no es texto)');
    88	            }
    89	
    90	            if (! in_array($ability, self::HABILIDADES, true)) {
    91	                throw new InvalidArgumentException("Habilidad no permitida: {$ability}");
    92	            }
    93	
    94	            $habilidades[] = $ability;
    95	        }
    96	
    97	        $habilidades = array_values(array_unique($habilidades));
    98	
    99	        if ($habilidades === []) {
   100	            throw new InvalidArgumentException('Un token necesita al menos una habilidad.');
   101	        }
   102	
   103	        $secret = Str::random(40);
   104	        $prefix = 'hfs_'.substr($secret, 0, 4);
   105	        $plainTextToken = $prefix.'_'.$secret;
   106	
   107	        /** @var self $token */
   108	        $token = static::query()->create([
   109	            'name' => $name,
   110	            'token_prefix' => $prefix,
   111	            'token_hash' => hash('sha256', $plainTextToken),
   112	            'abilities' => $habilidades,
   113	            'allowed_ips' => $allowedIps !== null && $allowedIps !== [] ? array_values($allowedIps) : null,
   114	            'expires_at' => $expiresAt,
   115	        ]);
   116	
   117	        return [
   118	            'plainTextToken' => $plainTextToken,
   119	            'token' => $token,
   120	        ];
   121	    }
   122	
   123	    /**
   124	     * Busca un token activo, no revocado y no expirado a partir del Bearer recibido.
   125	     */
   126	    public static function findValid(string $plainTextToken): ?self
   127	    {
   128	        $trimmed = trim($plainTextToken);
   129	
   130	        if ($trimmed === '') {
   131	            return null;
   132	        }
   133	
   134	        $hash = hash('sha256', $trimmed);
   135	
   136	        /** @var self|null $candidate */
   137	        $candidate = static::query()
   138	            ->where('token_hash', $hash)
   139	            ->first();
   140	
   141	        if ($candidate === null || ! $candidate->isValid()) {
   142	            return null;
   143	        }
   144	
   145	        return $candidate;
   146	    }
   147	
   148	    /**
   149	     * Determina si el token sigue vigente (ni revocado ni vencido).
   150	     */
   151	    public function isValid(): bool
   152	    {
   153	        if ($this->revoked_at !== null) {
   154	            return false;
   155	        }
   156	
   157	        if ($this->expires_at !== null && $this->expires_at->isPast()) {
   158	            return false;
   159	        }
   160	
   161	        return true;
   162	    }
   163	
   164	    /**
   165	     * Comprueba si el token concede la capacidad solicitada.
   166	     */
   167	    public function allowsAbility(string $ability): bool
   168	    {
   169	        /** @var array<int, string> $abilities */
   170	        $abilities = is_array($this->abilities) ? $this->abilities : [];
   171	
   172	        return in_array('*', $abilities, true) || in_array($ability, $abilities, true);
   173	    }
   174	
   175	    /**
   176	     * Comprueba si la IP de origen está dentro de las subredes permitidas del token.
   177	     */
   178	    public function allowsIp(string $ip): bool
   179	    {
   180	        /** @var list<string>|null $allowedIps */
   181	        $allowedIps = is_array($this->allowed_ips) ? array_values(array_filter($this->allowed_ips, 'is_string')) : null;
   182	
   183	        if ($allowedIps === null || $allowedIps === []) {
   184	            return true;
   185	        }
   186	
   187	        if ($ip === '') {
   188	            return false;
   189	        }
   190	
   191	        return IpUtils::checkIp($ip, $allowedIps);
   192	    }
   193	
   194	    /**
   195	     * Revoca inmediatamente el token.
   196	     */
   197	    public function revoke(): void
   198	    {
   199	        $this->forceFill(['revoked_at' => now()])->save();
   200	    }
   201	}
--- config/headless ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Support\Security\TrustedNetwork;
     6	
     7	/**
     8	 * Configuración del motor Headless API (SSG/Hybrid para Astro y Cloudflare Pages),
     9	 * aislamiento de red VPN/Tailscale y disparadores de reconstrucción automática.
    10	 *
    11	 * Se lee el entorno mediante un cierre tipado para no acoplar la firma literal
    12	 * de `env()` antes de que el proyecto active la variante headless en `.env`.
    13	 */
    14	$leerEntorno = static fn (string $clave, mixed $porDefecto = null): mixed => env($clave, $porDefecto);
    15	
    16	$cidrsPorDefecto = '100.64.0.0/10,fd7a:115c:a1e0::/48';
    17	$cidrsCrudos = $leerEntorno('HEFESTO_VPN_CIDRS', $cidrsPorDefecto);
    18	$cidrsTexto = is_string($cidrsCrudos) ? $cidrsCrudos : $cidrsPorDefecto;
    19	
    20	return [
    21	    'enabled' => (bool) $leerEntorno('HEFESTO_HEADLESS_API_ENABLED', true),
    22	
    23	    // El prefijo es parte del contrato público: subirlo exige publicar otra
    24	    // especificación (por ejemplo, headless-v2.json), no cambiar v1 en silencio.
    25	    'api_version' => (string) $leerEntorno('HEFESTO_HEADLESS_API_VERSION', 'v1'),
    26	    'contract_version' => (string) $leerEntorno('HEFESTO_HEADLESS_CONTRACT_VERSION', '1.0.0'),
    27	
    28	    // Fail closed: a missing variable must not publish /admin accidentally.
    29	    'vpn_only_admin' => (bool) env('HEFESTO_ADMIN_VPN_ONLY', true),
    30	
    31	    'require_tunnel_or_vpn_for_api' => (bool) env('HEFESTO_API_REQUIRE_TUNNEL_OR_VPN', true),
    32	
    33	    'vpn_cidrs' => TrustedNetwork::safeCidrs((string) env('HEFESTO_VPN_CIDRS', $cidrsPorDefecto)),
    34	
    35	    'cloudflare_access_client_id' => $leerEntorno('CF_ACCESS_CLIENT_ID'),
    36	
    37	    'cloudflare_access_client_secret' => $leerEntorno('CF_ACCESS_CLIENT_SECRET'),
    38	
    39	    'excluded_resources' => [
    40	        'users',
    41	        'usuarios',
    42	        'activities',
    43	        'auditoria',
    44	        'headless-api-tokens',
    45	    ],
    46	
    47	    // Fallo cerrado: solo se publica (schema, resources y rebuild) lo que esté
    48	    // acá por su slug canónico; vacío = nada publicado; excluded_resources resta
    49	    // aunque esté permitido; publicar es un cambio de código revisado, nunca una
    50	    // variable de entorno. El scaffold no trae recursos públicos.
    51	    'allowed_resources' => [],
    52	
    53	    // La escritura desde un token es fail-closed: un recurso nuevo es de solo
    54	    // lectura hasta que se autoriza explícitamente por su slug.
    55	    'writable_resources' => array_values(array_filter(array_map(
    56	        'trim',
    57	        explode(',', (string) $leerEntorno('HEFESTO_HEADLESS_WRITABLE_RESOURCES', '')),
    58	    ))),
    59	
    60	    // Los recursos con borradores deben declarar cómo se reconoce el estado
    61	    // publicado. Sin esta configuración no se inventa un filtro ambiguo.
    62	    'publication_filters' => [],
    63	
    64	    'extra_models' => [],
    65	
    66	    'rebuild' => [
    67	        'enabled' => (bool) $leerEntorno('HEFESTO_AUTO_REBUILD_ENABLED', false),
    68	        'webhook_secret' => $leerEntorno('HEFESTO_CMS_WEBHOOK_SECRET'),
    69	        'webhook_tolerance' => (int) $leerEntorno('HEFESTO_CMS_WEBHOOK_TOLERANCE', 300),
    70	        'queue' => (string) $leerEntorno('HEFESTO_REBUILD_QUEUE', 'rebuilds'),
    71	        'github_repo' => $leerEntorno('HEFESTO_GITHUB_FRONTEND_REPO'),
    72	        'github_token' => $leerEntorno('HEFESTO_GITHUB_DISPATCH_TOKEN'),
    73	        'event_type' => $leerEntorno('HEFESTO_GITHUB_DISPATCH_EVENT', 'hefesto-scaffolding-updated'),
    74	        'cloudflare_deploy_hook' => $leerEntorno('HEFESTO_CF_DEPLOY_HOOK_URL'),
    75	
    76	        // Relevo del outbox: tope de intentos, retroceso exponencial
    77	        // (base * 2^(intento-1), con techo) y cuánto tiempo una fila puede
    78	        // quedar «processing» antes de darla por abandonada por un worker muerto.
    79	        'max_attempts' => (int) $leerEntorno('HEFESTO_REBUILD_MAX_ATTEMPTS', 8),
    80	        'backoff_base_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_BACKOFF_BASE_SECONDS', 30),
    81	        'backoff_cap_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_BACKOFF_CAP_SECONDS', 3600),
    82	        'stale_after_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_STALE_AFTER_SECONDS', 300),
    83	    ],
    84	];
--- auto controller refs ---
   180	            return $this->resourceNotFoundResponse($resource);
   181	        }
   182	
   183	        $record = $this->findModelRecord($descriptor, $slugOrId, true);
   184	
   185	        if ($record === null) {
   186	            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
   187	        }
   188	
   189	        return response()->json([
   190	            'resource' => $descriptor['slug'],
   191	            'data' => $this->inspector->serializeRecord($record, $descriptor),
   192	        ]);
   193	    }
   194	
   195	    /**
   196	     * Crea un nuevo registro en el recurso Filament expuesto (requiere scope `write:cms`).
   197	     */
   198	    public function store(Request $request, string $resource): JsonResponse
   199	    {
   200	        $descriptor = $this->inspector->findResource($resource);
   201	
   202	        if ($descriptor === null) {
   203	            return $this->resourceNotFoundResponse($resource);
   204	        }
   205	
   206	        if (! $this->isWritable($descriptor)) {
   207	            return $this->writeForbiddenResponse($descriptor['slug']);
   208	        }
   209	
   210	        $modelClass = $descriptor['model_class'];
   211	        /** @var Model $instance */
   212	        $instance = new $modelClass;
   213	        $fillable = $instance->getFillable();
   214	
   215	        /** @var array<string, mixed> $payload */
   216	        $payload = $request->only($fillable);
   217	
   218	        /** @var Model $created */
   219	        $created = $modelClass::query()->create($payload);
   220	
   221	        return response()->json([
   222	            'resource' => $descriptor['slug'],
   223	            'data' => $this->inspector->serializeRecord($created, $descriptor),
   224	        ], 201);
   225	    }
   226	
   227	    /**
   228	     * Actualiza un registro existente en el recurso Filament expuesto (requiere scope `write:cms`).
   229	     */
   230	    public function update(Request $request, string $resource, string $slugOrId): JsonResponse
   231	    {
   232	        $descriptor = $this->inspector->findResource($resource);
   233	
   234	        if ($descriptor === null) {
   235	            return $this->resourceNotFoundResponse($resource);
   236	        }
   237	
   238	        if (! $this->isWritable($descriptor)) {
   239	            return $this->writeForbiddenResponse($descriptor['slug']);
   240	        }
   241	
   242	        $record = $this->findModelRecord($descriptor, $slugOrId);
   243	
   244	        if ($record === null) {
   245	            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
   246	        }
   247	
   248	        /** @var array<string, mixed> $payload */
   249	        $payload = $request->only($record->getFillable());
   250	        $record->fill($payload);
   251	        $record->save();
   252	
   253	        return response()->json([
   254	            'resource' => $descriptor['slug'],
   255	            'data' => $this->inspector->serializeRecord($record, $descriptor),
   256	        ]);
   257	    }
   258	
   259	    /**
   260	     * Elimina un registro existente del recurso Filament expuesto (requiere scope `write:cms`).
   261	     */
   262	    public function destroy(string $resource, string $slugOrId): JsonResponse
   263	    {
   264	        $descriptor = $this->inspector->findResource($resource);
   265	
   266	        if ($descriptor === null) {
   267	            return $this->resourceNotFoundResponse($resource);
   268	        }
   269	
   270	        if (! $this->isWritable($descriptor)) {
   271	            return $this->writeForbiddenResponse($descriptor['slug']);
   272	        }
   273	
   274	        $record = $this->findModelRecord($descriptor, $slugOrId);
   275	
   276	        if ($record === null) {
   277	            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
   278	        }
   279	
   280	        $record->delete();
   281	
   282	        return response()->json([
   283	            'resource' => $descriptor['slug'],
   284	            'deleted' => true,
   285	            'key' => $slugOrId,
--- resource ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Filament\Resources;
     6	
     7	use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
     8	use App\Models\HeadlessApiToken;
     9	use Filament\Actions\Action;
    10	use Filament\Forms\Components\CheckboxList;
    11	use Filament\Forms\Components\TagsInput;
    12	use Filament\Forms\Components\TextInput;
    13	use Filament\Notifications\Notification;
    14	use Filament\Resources\Resource;
    15	use Filament\Schemas\Schema;
    16	use Filament\Tables\Columns\IconColumn;
    17	use Filament\Tables\Columns\TextColumn;
    18	use Filament\Tables\Table;
    19	
    20	/**
    21	 * Gestión desde el panel Filament de los tokens de servicio Headless API
    22	 * para que Astro SSG, webhooks de reconstrucción y túneles privados consuman `/api/v1/*`.
    23	 */
    24	class HeadlessApiTokenResource extends Resource
    25	{
    26	    protected static ?string $model = HeadlessApiToken::class;
    27	
    28	    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-key';
    29	
    30	    protected static string|\UnitEnum|null $navigationGroup = 'Sistema';
    31	
    32	    protected static ?string $navigationLabel = 'Tokens Headless API';
    33	
    34	    protected static ?string $modelLabel = 'token de API';
    35	
    36	    protected static ?string $pluralModelLabel = 'Tokens Headless API';
    37	
    38	    protected static ?string $slug = 'headless-api-tokens';
    39	
    40	    protected static ?int $navigationSort = 95;
    41	
    42	    /**
    43	     * Permiso propio para ver, emitir y revocar tokens de la Headless API (auditoría B1).
    44	     * Lo tiene `administrator` (RolesSeeder y la migración de datos); super_admin pasa por el Gate::before.
    45	     */
    46	    public const PERMISO = 'manage_headless_api_token';
    47	
    48	    /** ¿El usuario actual puede ver, emitir y revocar tokens de la Headless API? */
    49	    public static function puedeGestionar(): bool
    50	    {
    51	        return auth()->user()?->can(self::PERMISO) ?? false;
    52	    }
    53	
    54	    public static function canViewAny(): bool
    55	    {
    56	        return self::puedeGestionar();
    57	    }
    58	
    59	    public static function form(Schema $schema): Schema
    60	    {
    61	        return $schema->columns(2)->components([
    62	            TextInput::make('name')
    63	                ->label('Nombre del consumidor (ej. Astro Cloudflare Pages)')
    64	                ->required()
    65	                ->maxLength(255)
    66	                ->columnSpanFull(),
    67	            CheckboxList::make('abilities')
    68	                ->label('Permisos (Scopes)')
    69	                ->options([
    70	                    'read:ssg' => 'Lectura SSG (Esquema y colecciones para Astro)',
    71	                    'write:cms' => 'Escritura CMS (Crear, actualizar y eliminar registros)',
    72	                    '*' => 'Acceso total Headless API',
    73	                ])
    74	                ->default(['read:ssg'])
    75	                ->required(),
    76	            TagsInput::make('allowed_ips')
    77	                ->label('IPs o subredes CIDR autorizadas (opcional)')
    78	                ->placeholder('100.64.0.0/10')
    79	                ->helperText('Vacío permite cualquier IP que ya haya cruzado la frontera VPN / Cloudflare Tunnel.'),
    80	        ]);
    81	    }
    82	
    83	    public static function table(Table $table): Table
    84	    {
    85	        return $table
    86	            ->defaultSort('id', 'desc')
    87	            ->columns([
    88	                TextColumn::make('name')->label('Nombre')->searchable()->sortable(),
    89	                TextColumn::make('token_prefix')->label('Prefijo')->badge()->color('gray'),
    90	                TextColumn::make('abilities')->label('Permisos')->badge()->color('info'),
    91	                IconColumn::make('activo')
    92	                    ->label('Vigente')
    93	                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
    94	                    ->boolean(),
    95	                TextColumn::make('last_used_at')->label('Último uso')->dateTime('d-m-Y H:i')->placeholder('Nunca'),
    96	                TextColumn::make('created_at')->label('Emitido')->dateTime('d-m-Y H:i'),
    97	            ])
    98	            ->recordActions([
    99	                Action::make('revoke')
   100	                    ->label('Revocar')
   101	                    ->icon('heroicon-o-no-symbol')
   102	                    ->color('danger')
   103	                    ->requiresConfirmation()
   104	                    ->authorize(fn (): bool => self::puedeGestionar())
   105	                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
   106	                    ->action(function (HeadlessApiToken $record): void {
   107	                        $record->revoke();
   108	
   109	                        activity()
   110	                            ->causedBy(auth()->user())
   111	                            ->performedOn($record)
   112	                            ->withProperties(['prefijo' => $record->token_prefix])
   113	                            ->log('revocación de token headless');
   114	
   115	                        Notification::make()
   116	                            ->title('Token revocado inmediatamente')
   117	                            ->success()
   118	                            ->send();
   119	                    }),
   120	            ]);
   121	    }
   122	
   123	    public static function getPages(): array
   124	    {
   125	        return [
   126	            'index' => ListHeadlessApiTokens::route('/'),
   127	        ];
   128	    }
   129	}
--- page ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
     6	
     7	use App\Filament\Resources\HeadlessApiTokenResource;
     8	use App\Models\HeadlessApiToken;
     9	use Filament\Actions\Action;
    10	use Filament\Forms\Components\CheckboxList;
    11	use Filament\Forms\Components\TagsInput;
    12	use Filament\Forms\Components\TextInput;
    13	use Filament\Notifications\Notification;
    14	use Filament\Resources\Pages\ListRecords;
    15	use InvalidArgumentException;
    16	
    17	class ListHeadlessApiTokens extends ListRecords
    18	{
    19	    protected static string $resource = HeadlessApiTokenResource::class;
    20	
    21	    /**
    22	     * Etiquetas de las habilidades de la lista cerrada del modelo.
    23	     *
    24	     * @var array<string, string>
    25	     */
    26	    private const ETIQUETAS = [
    27	        'read:ssg' => 'Lectura SSG (Astro Build)',
    28	        'write:cms' => 'Escritura CMS',
    29	    ];
    30	
    31	    /**
    32	     * @return array<string, string>
    33	     */
    34	    private static function etiquetasDeHabilidades(): array
    35	    {
    36	        $opciones = [];
    37	        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
    38	            $opciones[$habilidad] = self::ETIQUETAS[$habilidad];
    39	        }
    40	
    41	        return $opciones;
    42	    }
    43	
    44	    protected function getHeaderActions(): array
    45	    {
    46	        return [
    47	            Action::make('issueToken')
    48	                ->label('Emitir token Headless API')
    49	                ->icon('heroicon-o-plus')
    50	                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
    51	                ->schema([
    52	                    TextInput::make('name')
    53	                        ->label('Nombre del consumidor')
    54	                        ->required()
    55	                        ->maxLength(255),
    56	                    CheckboxList::make('abilities')
    57	                        ->label('Permisos')
    58	                        ->options(self::etiquetasDeHabilidades())
    59	                        ->default(['read:ssg'])
    60	                        ->required(),
    61	                    TagsInput::make('allowed_ips')
    62	                        ->label('CIDRs permitidos (opcional)'),
    63	                ])
    64	                ->action(function (array $data): void {
    65	                    $name = isset($data['name']) && is_string($data['name']) ? $data['name'] : 'astro-ssg';
    66	                    /** @var list<string> $abilities */
    67	                    $abilities = isset($data['abilities']) && is_array($data['abilities'])
    68	                        ? array_values(array_filter($data['abilities'], 'is_string'))
    69	                        : ['read:ssg'];
    70	                    /** @var list<string>|null $allowedIps */
    71	                    $allowedIps = isset($data['allowed_ips']) && is_array($data['allowed_ips'])
    72	                        ? array_values(array_filter($data['allowed_ips'], 'is_string'))
    73	                        : null;
    74	
    75	                    try {
    76	                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
    77	                    } catch (InvalidArgumentException $e) {
    78	                        Notification::make()
    79	                            ->title($e->getMessage())
    80	                            ->danger()
    81	                            ->send();
    82	
    83	                        return;
    84	                    }
    85	
    86	                    activity()
    87	                        ->causedBy(auth()->user())
    88	                        ->performedOn($issued['token'])
    89	                        ->withProperties([
    90	                            'nombre' => $name,
    91	                            'permisos' => $abilities,
    92	                            'prefijo' => $issued['token']->token_prefix,
    93	                        ])
    94	                        ->log('emisión de token headless');
    95	
    96	                    Notification::make()
    97	                        ->title('Token emitido (cópialo ahora)')
    98	                        ->body($issued['plainTextToken'])
    99	                        ->persistent()
   100	                        ->success()
   101	                        ->send();
   102	                }),
   103	        ];
   104	    }
   105	}
--- existing security test ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
     6	use App\Models\HeadlessApiToken;
     7	use App\Models\User;
     8	use Database\Seeders\RolesSeeder;
     9	use Illuminate\Foundation\Testing\RefreshDatabase;
    10	use Illuminate\Support\Facades\Artisan;
    11	use Spatie\Permission\PermissionRegistrar;
    12	
    13	uses(RefreshDatabase::class);
    14	
    15	beforeEach(function () {
    16	    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    17	    app(PermissionRegistrar::class)->forgetCachedPermissions();
    18	});
    19	
    20	function administradorDeHabilidades(): User
    21	{
    22	    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
    23	    $usuario->assignRole('administrator');
    24	
    25	    return $usuario;
    26	}
    27	
    28	it('emite con habilidades de la lista', function () {
    29	    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
    30	
    31	    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
    32	});
    33	
    34	it('rechaza el comodín total', function () {
    35	    HeadlessApiToken::issue('x', ['*']);
    36	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');
    37	
    38	it('rechaza una habilidad inventada', function () {
    39	    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
    40	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');
    41	
    42	it('rechaza la lista vacía', function () {
    43	    HeadlessApiToken::issue('x', []);
    44	})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');
    45	
    46	it('no deja fila si rechaza', function () {
    47	    $lanzo = false;
    48	    try {
    49	        HeadlessApiToken::issue('x', ['*']);
    50	    } catch (InvalidArgumentException) {
    51	        $lanzo = true;
    52	    }
    53	
    54	    expect($lanzo)->toBeTrue()
    55	        ->and(HeadlessApiToken::query()->count())->toBe(0);
    56	});
    57	
    58	it('rechaza un elemento que no es texto', function () {
    59	    HeadlessApiToken::issue('x', ['read:ssg', 5]);
    60	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');
    61	
    62	it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    63	    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
    64	});
    65	
    66	it('la consola no emite acceso total', function () {
    67	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
    68	        ->expectsOutputToContain('Habilidad no permitida: *')
    69	        ->assertFailed();
    70	
    71	    expect(HeadlessApiToken::query()->count())->toBe(0);
    72	});
    73	
    74	it('la consola sigue emitiendo con habilidades válidas', function () {
    75	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
    76	        ->assertSuccessful();
    77	
    78	    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
    79	});
    80	
    81	it('la consola con --json devuelve un error estructurado y ningún token', function () {
    82	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
    83	        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
    84	        ->doesntExpectOutputToContain('plain_text_token')
    85	        ->assertFailed();
    86	
    87	    expect(HeadlessApiToken::query()->count())->toBe(0);
    88	});
    89	
    90	it('la pantalla no emite el comodín ni responde con error 500', function () {
    91	    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    92	    session(['auth.two_factor_verified' => true]);
    93	    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
    94	
    95	    Livewire\Livewire::test(ListHeadlessApiTokens::class)
    96	        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
    97	
    98	    expect(HeadlessApiToken::query()->count())->toBe(0);
    99	});
   100	
   101	it('la pantalla sigue emitiendo con habilidades de la lista', function () {
   102	    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
   103	    session(['auth.two_factor_verified' => true]);
   104	    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
   105	
   106	    Livewire\Livewire::test(ListHeadlessApiTokens::class)
   107	        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
   108	        ->assertHasNoErrors();
   109	
   110	    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
   111	});
--- prior migration ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use Illuminate\Database\Migrations\Migration;
     6	use Spatie\Permission\Models\Permission;
     7	use Spatie\Permission\Models\Role;
     8	use Spatie\Permission\PermissionRegistrar;
     9	
    10	// Auditoría 2026-12-01, B1: emitir y revocar tokens de la Headless API exigía solo
    11	// `view_any_user`. El permiso propio se da al rol `administrator` de una base ya
    12	// desplegada: producción no siembra al arrancar (docker-entrypoint.prod.sh), así que
    13	// sin esta migración el administrador real perdería la pantalla de tokens.
    14	// El nombre va literal y no por la constante del recurso: una migración no debe
    15	// cambiar de efecto si mañana se renombra una clase de la aplicación.
    16	return new class extends Migration
    17	{
    18	    private const PERMISO = 'manage_headless_api_token';
    19	
    20	    public function up(): void
    21	    {
    22	        $permiso = Permission::findOrCreate(self::PERMISO, 'web');
    23	
    24	        Role::query()
    25	            ->where('name', 'administrator')
    26	            ->where('guard_name', 'web')
    27	            ->first()
    28	            ?->givePermissionTo($permiso);
    29	
    30	        app(PermissionRegistrar::class)->forgetCachedPermissions();
    31	    }
    32	
    33	    public function down(): void
    34	    {
    35	        Permission::query()
    36	            ->where('name', self::PERMISO)
    37	            ->where('guard_name', 'web')
    38	            ->delete();
    39	
    40	        app(PermissionRegistrar::class)->forgetCachedPermissions();
    41	    }
    42	};
--- changelog headings ---
     1	# Historial del scaffold Hefesto
     2	
     3	Qué cambió, cuándo y por qué. Sirve para saber qué versión del scaffold generó un
     4	sistema (`.scaffold-meta.json`) y decidir si conviene traerse algo a un sistema que ya nació.
     5	
     6	## Sin publicar
     7	
     8	### Seguridad: los tokens de la Headless API exigen el permiso `manage_headless_api_token`
     9	
    10	- Ver, emitir y revocar tokens pedía solo `view_any_user` (leer usuarios): un rol de consulta emitía un token
    11	  `write:cms` permanente o revocaba el del build del front. Ahora exige `manage_headless_api_token`, que por omisión
    12	  tiene solo `administrator` (seeder y migración `2026_12_01_200000_...`); super_admin pasa por el `Gate::before`.
    13	- **Cambio de comportamiento:** un rol que solo tenga `view_any_user` deja de ver la pantalla «Tokens Headless API».
    14	  Se le da el permiso desde Roles (casilla de permisos propios) si de verdad lo necesita.
    15	- La emisión y la revocación quedan en el registro de actividad con quién lo hizo y el prefijo del token, nunca el
    16	  secreto. Despliegue: aplicar la migración con el workflow «Migrar».
    17	
    18	### Seguridad: `SecretosDeArchivo` ya no lee rutas que pueda fijar el cliente
    19	
    20	- Las variables `HTTP_*_FILE` (cabeceras de la petición en `$_SERVER`) se ignoran: fuera del worker de Octane, una
    21	  cabecera `X-Algo-File: /run/secrets/app_key` dejaba el secreto en la cabecera `X-Algo` de la petición.
    22	- `SecretosDeArchivo` ignora también `REDIRECT_*` (Apache): con mod_rewrite la misma cabecera vuelve como
    23	  `REDIRECT_HTTP_*` (y `REDIRECT_REDIRECT_*` en cada salto interno), y también la escribía el cliente.
    24	- La ruta se resuelve con `realpath()` y el archivo real debe quedar dentro de `/run/secrets`: un enlace simbólico
    25	  hacia fuera aborta el arranque. Solo archivos regulares de hasta 64 KiB (`SecretosDeArchivo::TAMANO_MAXIMO`).
    26	- Cierra los tres hallazgos `php.lang.security.injection.tainted-filename` de `./scaffold security --sast`, sin
    27	  `nosemgrep`.
    28	
    29	### Corregido: `MigracionesPortablesTest` contaba tablas de otras bases en MariaDB
    30	
    31	- `tablasDe()` listaba sin esquema: en MariaDB eso trae las tablas de todas las bases que el usuario ve, y el test
    32	  acusaba a `migrate:reset` de dejar `users`, `sessions`… que eran de la base de la suite. Ahora pregunta solo por la
    33	  base de la conexión. Ninguna migración estaba mal.
    34	- El CI no lo veía porque solo probaba la portabilidad en PostgreSQL. `ci.yml` ahora la prueba también en MariaDB,
    35	  en `sistema_portabilidad_test`, que crea un paso nuevo. Un proyecto generado con `--db=postgres` queda igual.
    36	- En un sistema ya generado con MariaDB: traerse `tablasDe()` de `tests/Feature/MigracionesPortablesTest.php` y, si
    37	  se quiere el caso en su CI, las tres variables `PORTABILIDAD_MARIADB_*` y el paso «Crear la base de portabilidad
    38	  en MariaDB» de `.github/workflows/ci.yml`.
    39	
    40	### `hefesto/php`: `fake()` con datos chilenos
    41	
    42	- `Hefesto\Core\NucleoServiceProvider` suma `Hefesto\Testing\Faker\ChileProvider` a todo `Faker\Generator` que
    43	  resuelva el contenedor: `fake()->rut()`, `rutFormateado()`, `ean13Chile()`, `celularChile()`, `comunaCut()` y
    44	  `montoClp($min, $max)`, también en `$this->faker` de las factories. Nunca en producción ni sin `fakerphp/faker`.
    45	- El scaffold sigue sin requerir `hefesto/php` y `packages/` no viaja: las factories del scaffold (`PersonaFactory`)
    46	  no cambian. Un sistema que requiera el paquete lo obtiene sin escribir nada.
    47	
    48	## 2026-11-22 — release `develop` → `main`
    49	
    50	Trae a `main` el PR #124. Base de la release: `84da62e`. La imagen base y la de la app siguen con FrankenPHP 1.13.6,
    51	PHP 8.5.13 (CVE-2026-126714) y go-jose v3 parcheado (CVE-2026-116587); la imagen de la app no lleva
    52	`cap_net_bind_service`. El `hotfix/cve-2026-126714` (imagen oficial de dunglas sin el parche de go-jose) nunca llegó a
    53	`main` y queda reemplazado por esto.
    54	
    55	### Rompiente: la API headless solo publica la lista permitida (fallo cerrado)
    56	
    57	- Antes se publicaba todo Resource que no estuviera excluido y, cuando la lista permitida no estaba vacía, esa lista
    58	  ignoraba la exclusión. Ahora solo se publican los recursos nombrados por `headless.allowed_resources`, comparados por
    59	  slug canónico, y `excluded_resources` resta aunque el recurso esté permitido.
    60	- El observador de rebuild sigue la misma lista: solo se engancha a los modelos de recursos publicados.
    61	- Un proyecto generado nace con `allowed_resources` vacío, por lo que no trae recursos públicos.
    62	- En un sistema ya generado: (a) traerse `isExposed()`/`slugsDeConfig()` del inspector, `ObservadoresDeRebuild` y el
    63	  cambio de `AppServiceProvider`; (b) poner en `allowed_resources` los slugs canónicos que el frontend Astro consume
    64	  hoy (los de `frontend-astro`/`getStaticPaths()`), y nada más; (c) comprobar con `GET /api/v1/schema` que solo salen
    65	  esos; (d) los tests que dependían de la publicación implícita declaran la lista en su `beforeEach`; (e) un proyecto
    66	  que no actualice queda publicando todo lo no excluido.
    67	
    68	## Publicado en `main` con las releases del 2026-11-16 (#107) y del 2026-11-21 (#123)
    69	
    70	Estas entradas salieron sin sección propia en esas releases.
    71	
    72	### Un proyecto recién generado nace con la suite en verde en el stack propio
    73	
    74	- Dos tests de `HookPrePushTest` —los que llevan dataset— no declaraban la omisión por herramienta ausente que sí
    75	  declaraban los otros seis, y un proyecto recién generado nacía con 6 fallos `git: not found` en la imagen del stack
    76	  (`hefesto-php-runtime`, que es la base de producción y por lo tanto no trae git, bash, make ni node).
    77	- La omisión era además silenciosa en un sentido peligroso: si el CI corriera sin `git` o `make`, los tests del hook se
    78	  saltarían y el job quedaría verde con el hook sin probar. Ahora la regla es: **fuera de CI el test se omite con el
    79	  motivo escrito; en CI no se omite, falla nombrando la herramienta que falta**. Un candado nuevo obliga a que todo caso
    80	  de esos dos archivos declare su omisión.
    81	- El caso Node de `CmsAstroContractTest` sigue la misma regla: sin `node` se omite con motivo; en CI falla.
    82	- `tools/dev/integracion-nucleo.sh`, `tools/dev/integracion-nucleo/` y sus pruebas `.bats` ya no viajan al proyecto
    83	  generado: son la prueba del scaffold sobre lo que genera (invocan `bin/scaffold` y exigen los tres presets del núcleo
    84	  y su toolchain). Un sistema ya generado puede borrarlos.
    85	- Un proyecto generado con `--with-rust-wasm` nacía con `EnvExampleCompletoTest` en rojo: el preset copia
    86	  `config/hashing.php`, que lee `HASH_DRIVER`, `HASH_VERIFY`, `BCRYPT_ROUNDS`, `BCRYPT_LIMIT`, `ARGON_MEMORY`,
    87	  `ARGON_TIME` y `ARGON_THREADS` con `env()`, y la plantilla de entorno no nombraba ninguna de esas siete claves. El
    88	  scaffold no tiene ese config, así que su propio test no lo veía. Ahora la plantilla las nombra en un bloque de solo
    89	  comentarios (no hay que tocarlas: el framework usa bcrypt por omisión) y un candado nuevo exige que toda clave que
    90	  un config de un preset lea con `env()` esté nombrada en la plantilla. Un sistema ya generado con `rust-wasm` puede
    91	  copiar ese bloque a su `.env.example`.
    92	
    93	### El candado del CI del núcleo ya no viaja al proyecto generado
    94	
    95	- `CiDelNucleoTest` vivía en `tests/Feature/` y viajaba a cada proyecto generado, donde nacía con 20 fallos: exige
    96	  los workflows del scaffold (`core-rs`, `core-wasm`, `gateway-go`, `data-py`, `generador`, `integracion-nucleo`,
    97	  `base-images`) que el árbol base no copia. Pasa a `tests/Generador/`, que no viaja. Un sistema ya generado puede
    98	  borrar su `tests/Feature/CiDelNucleoTest.php`.
    99	- `LosTestsDelGeneradorNoViajanTest` rechaza ahora cualquier test de `tests/Feature` o `tests/Unit` que nombre un
   100	  workflow excluido del árbol base.
   101	
   102	### Paquete `hefesto/php` v0.1
   103	
   104	- Nace en `packages/hefesto-php/` el paquete `hefesto-php` (Composer `hefesto/php`) de la Especificación Maestra
   105	  v2026.11: el núcleo en PHP nativo, sin FFI. En `Hefesto\Chile`: `Rut`, `Iva`, `Sale` y la aritmética de caja
   106	  (`Checkout`: total de línea en milésimas, totales, cuadratura de pagos, vuelto y porción); en `Hefesto\Crypto`:
   107	  el índice ciego (`BlindIndex`, `KeyRing`). Aritmética entera y sin extensiones nuevas. Su suite ejecuta los mismos
   108	  vectores que el crate Rust (`core-rs/vectores/v1`, incluido `venta.json`) y falla si aparece un vector que no
   109	  reconoce.
   110	- El índice ciego recibe la clave por `config/nucleo.php` (`NUCLEO_BLIND_INDEX_KEY_V1`, nunca `APP_KEY`) y falla
   111	  cerrado sin ella.
   112	- El `composer.json` del scaffold todavía no lo requiere y `packages/` no viaja al proyecto generado ni a la imagen;
   113	  `Hefesto\Shared\RutHelper` no cambia.
   114	
   115	### Compose de producción endurecido (`docker-compose.endurecido.yml`)
   116	
   117	- Compose de producción endurecido (`docker-compose.endurecido.yml`): islas de red, raíz de solo lectura, cómputo sin estado y secretos como archivos; todavía no lo usan los workflows.
   118	
   119	### Vectores canónicos del núcleo
   120	
   121	- `core-rs/vectores/v1/` trae 781 casos en JSON (RUT, IVA, venta, cuadratura de DTE e índice ciego) generados por
   122	  un script de Python que no usa el crate. Los ejecutan `hefesto-chile`, `hefesto-crypto` y el binding Wasm: cambiar
   123	  el comportamiento del núcleo sin cambiar los vectores rompe la suite. Son el contrato del paquete PHP
   124	  `hefesto/laravel-nucleo`. No cambia ninguna línea de código de producción.
   125	
   126	### FrankenPHP 1.13.5 fijado por digest
   127	
   128	- La base del `Dockerfile` sube de 1.13.4 a 1.13.5 por CVE-2026-78661 (ALTO,
   129	  `golang.org/x/net` dentro del binario de FrankenPHP) y queda fijada con
   130	  `@sha256:` para que dos construcciones del mismo commit usen los mismos
   131	  bytes. El test candado de `HigieneDeDespliegueTest` exige digest y versión
   132	  mínima 1.13.5.
   133	
   134	### laravel/framework 13.42.0 por el aviso del 2026-11-13
   135	
   136	- `laravel/framework` sube de v13.30.1 a v13.42.0 para cerrar PKSA-yxbx-3c9s-cjt9
   137	  (CVE-2026-128083, GHSA-63hm-g96r-2m2q, «Task Output Injection - Concurrency
   138	  Process», severidad baja; afecta `>=13.0.0 <13.40.0`). Sin este cambio el paso
   139	  `composer audit` del CI fallaba en todos los PR.
   140	- Solo cambia `composer.lock`; el rango `^13.0` de `composer.json` ya lo admitía.
   141	  Arrastra parches y menores de dependencias del framework (guzzle, league/uri,
   142	  monolog, nesbot/carbon, symfony/polyfill-time nuevo, etc.).
   143	
   144	### soupsieve 4.1 en el preset python-fastapi por CVE-2026-126190
   145	
   146	- `soupsieve` (transitiva de `beautifulsoup4`) sube de 3.0.4 a 4.1 en `uv.lock`,
   147	  `requirements.txt` y `requirements-dev.txt` del cascarón B. La 3.0.4 tiene una
   148	  denegación de servicio de tiempo polinomial (CVE-2026-126190, HIGH) que hacía
   149	  fallar el job Trivy del CI en todos los PR; se corrige en 4.0.0. Un test candado
   150	  impide volver a fijar una versión anterior.
   151	
   152	### Filament 5.10.1 por los avisos de seguridad del 2026-10-08
   153	
   154	- `filament/*` sube de 5.7.6 a 5.10.1 y el piso en `composer.json` pasa a
   155	  `^5.10.1`. Las versiones `>=5.0.0 <5.10.0` están afectadas por cuatro avisos
   156	  (GHSA-6p72-cx74-63f5, GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx,
   157	  GHSA-9g92-9qj5-cqjc): acceso a registros tras cambiar el scope de un recurso,
   158	  bypass del MFA por correo en apps multipanel, y dos XSS en `FileUpload` y en
   159	  los bloques importados de `RichEditor`.
   160	- Assets de Filament republicados en `public/` (`filament:upgrade`); se borran
   161	  las siete fuentes Inter de 5.7.6 que `index.css` ya no referencia.
   162	- Notas de actualización de 5.10: `FileUpload` guarda con un nombre generado por
   163	  hash (no el del cliente), el estado de autenticación queda acotado por guard y
   164	  modelo, y las peticiones iniciales de widgets y relation managers pasan por la
   165	  autorización (`canView()` corre ya en el primer montaje). Arrastra Livewire
   166	  4.4.2 → 4.4.7 y parches menores de Symfony.
   167	
   168	### Defectos heredados corregidos (portados desde hefesto-portal, auditoría 2026-10-04)
   169	
   170	- **Proxies de confianza, falla cerrado.** `TRUSTED_PROXIES` vacío por omisión (antes,
   171	  todos los rangos privados: con el userland-proxy de Docker lo que entra por el puerto
   172	  publicado llega desde la puerta de enlace del bridge, 172.x.0.1, y cualquiera de
   173	  Internet declaraba su origen en `X-Forwarded-For`). Solo se aceptan
   174	  `X-Forwarded-For` y `X-Forwarded-Proto`: `X-Forwarded-Host`/`Port` ya no deciden el
   175	  host de la petición. Se cierra la caída de Laravel a «*» con la lista vacía (Host
   176	  `.on-forge.com`/`.on-vapor.com`, Laravel Cloud). En producción el arranque rechaza
   177	  `*`, `0.0.0.0/0`, `REMOTE_ADDR`, basura y rangos más anchos que /16 (IPv4) o /64
   178	  (IPv6): `App\Support\Seguridad\ProxiesDeConfianza`. **Sistema ya generado**: su
   179	  `.env` de la isla debe traer `TRUSTED_PROXIES=<ISLA_SUBRED>` (ya lo escribe el rol).
   180	- **Cuentas demo solo en `local` y `testing`** (`RolesSeeder`): excluir solo

exec
/bin/bash -lc "nl -ba app/Filament/Resources/HeadlessApiTokenResource.php | sed -n '55,180p'
printf '\\n--- page ---\\n'
nl -ba app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php | sed -n '1,280p'
printf '\\n--- existing test ---\\n'
nl -ba tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php | sed -n '1,180p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
    55	    {
    56	        return self::puedeGestionar();
    57	    }
    58	
    59	    public static function form(Schema $schema): Schema
    60	    {
    61	        return $schema->columns(2)->components([
    62	            TextInput::make('name')
    63	                ->label('Nombre del consumidor (ej. Astro Cloudflare Pages)')
    64	                ->required()
    65	                ->maxLength(255)
    66	                ->columnSpanFull(),
    67	            CheckboxList::make('abilities')
    68	                ->label('Permisos (Scopes)')
    69	                ->options([
    70	                    'read:ssg' => 'Lectura SSG (Esquema y colecciones para Astro)',
    71	                    'write:cms' => 'Escritura CMS (Crear, actualizar y eliminar registros)',
    72	                    '*' => 'Acceso total Headless API',
    73	                ])
    74	                ->default(['read:ssg'])
    75	                ->required(),
    76	            TagsInput::make('allowed_ips')
    77	                ->label('IPs o subredes CIDR autorizadas (opcional)')
    78	                ->placeholder('100.64.0.0/10')
    79	                ->helperText('Vacío permite cualquier IP que ya haya cruzado la frontera VPN / Cloudflare Tunnel.'),
    80	        ]);
    81	    }
    82	
    83	    public static function table(Table $table): Table
    84	    {
    85	        return $table
    86	            ->defaultSort('id', 'desc')
    87	            ->columns([
    88	                TextColumn::make('name')->label('Nombre')->searchable()->sortable(),
    89	                TextColumn::make('token_prefix')->label('Prefijo')->badge()->color('gray'),
    90	                TextColumn::make('abilities')->label('Permisos')->badge()->color('info'),
    91	                IconColumn::make('activo')
    92	                    ->label('Vigente')
    93	                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
    94	                    ->boolean(),
    95	                TextColumn::make('last_used_at')->label('Último uso')->dateTime('d-m-Y H:i')->placeholder('Nunca'),
    96	                TextColumn::make('created_at')->label('Emitido')->dateTime('d-m-Y H:i'),
    97	            ])
    98	            ->recordActions([
    99	                Action::make('revoke')
   100	                    ->label('Revocar')
   101	                    ->icon('heroicon-o-no-symbol')
   102	                    ->color('danger')
   103	                    ->requiresConfirmation()
   104	                    ->authorize(fn (): bool => self::puedeGestionar())
   105	                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
   106	                    ->action(function (HeadlessApiToken $record): void {
   107	                        $record->revoke();
   108	
   109	                        activity()
   110	                            ->causedBy(auth()->user())
   111	                            ->performedOn($record)
   112	                            ->withProperties(['prefijo' => $record->token_prefix])
   113	                            ->log('revocación de token headless');
   114	
   115	                        Notification::make()
   116	                            ->title('Token revocado inmediatamente')
   117	                            ->success()
   118	                            ->send();
   119	                    }),
   120	            ]);
   121	    }
   122	
   123	    public static function getPages(): array
   124	    {
   125	        return [
   126	            'index' => ListHeadlessApiTokens::route('/'),
   127	        ];
   128	    }
   129	}

--- page ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
     6	
     7	use App\Filament\Resources\HeadlessApiTokenResource;
     8	use App\Models\HeadlessApiToken;
     9	use Filament\Actions\Action;
    10	use Filament\Forms\Components\CheckboxList;
    11	use Filament\Forms\Components\TagsInput;
    12	use Filament\Forms\Components\TextInput;
    13	use Filament\Notifications\Notification;
    14	use Filament\Resources\Pages\ListRecords;
    15	use InvalidArgumentException;
    16	
    17	class ListHeadlessApiTokens extends ListRecords
    18	{
    19	    protected static string $resource = HeadlessApiTokenResource::class;
    20	
    21	    /**
    22	     * Etiquetas de las habilidades de la lista cerrada del modelo.
    23	     *
    24	     * @var array<string, string>
    25	     */
    26	    private const ETIQUETAS = [
    27	        'read:ssg' => 'Lectura SSG (Astro Build)',
    28	        'write:cms' => 'Escritura CMS',
    29	    ];
    30	
    31	    /**
    32	     * @return array<string, string>
    33	     */
    34	    private static function etiquetasDeHabilidades(): array
    35	    {
    36	        $opciones = [];
    37	        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
    38	            $opciones[$habilidad] = self::ETIQUETAS[$habilidad];
    39	        }
    40	
    41	        return $opciones;
    42	    }
    43	
    44	    protected function getHeaderActions(): array
    45	    {
    46	        return [
    47	            Action::make('issueToken')
    48	                ->label('Emitir token Headless API')
    49	                ->icon('heroicon-o-plus')
    50	                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
    51	                ->schema([
    52	                    TextInput::make('name')
    53	                        ->label('Nombre del consumidor')
    54	                        ->required()
    55	                        ->maxLength(255),
    56	                    CheckboxList::make('abilities')
    57	                        ->label('Permisos')
    58	                        ->options(self::etiquetasDeHabilidades())
    59	                        ->default(['read:ssg'])
    60	                        ->required(),
    61	                    TagsInput::make('allowed_ips')
    62	                        ->label('CIDRs permitidos (opcional)'),
    63	                ])
    64	                ->action(function (array $data): void {
    65	                    $name = isset($data['name']) && is_string($data['name']) ? $data['name'] : 'astro-ssg';
    66	                    /** @var list<string> $abilities */
    67	                    $abilities = isset($data['abilities']) && is_array($data['abilities'])
    68	                        ? array_values(array_filter($data['abilities'], 'is_string'))
    69	                        : ['read:ssg'];
    70	                    /** @var list<string>|null $allowedIps */
    71	                    $allowedIps = isset($data['allowed_ips']) && is_array($data['allowed_ips'])
    72	                        ? array_values(array_filter($data['allowed_ips'], 'is_string'))
    73	                        : null;
    74	
    75	                    try {
    76	                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
    77	                    } catch (InvalidArgumentException $e) {
    78	                        Notification::make()
    79	                            ->title($e->getMessage())
    80	                            ->danger()
    81	                            ->send();
    82	
    83	                        return;
    84	                    }
    85	
    86	                    activity()
    87	                        ->causedBy(auth()->user())
    88	                        ->performedOn($issued['token'])
    89	                        ->withProperties([
    90	                            'nombre' => $name,
    91	                            'permisos' => $abilities,
    92	                            'prefijo' => $issued['token']->token_prefix,
    93	                        ])
    94	                        ->log('emisión de token headless');
    95	
    96	                    Notification::make()
    97	                        ->title('Token emitido (cópialo ahora)')
    98	                        ->body($issued['plainTextToken'])
    99	                        ->persistent()
   100	                        ->success()
   101	                        ->send();
   102	                }),
   103	        ];
   104	    }
   105	}

--- existing test ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
     6	use App\Models\HeadlessApiToken;
     7	use App\Models\User;
     8	use Database\Seeders\RolesSeeder;
     9	use Illuminate\Foundation\Testing\RefreshDatabase;
    10	use Illuminate\Support\Facades\Artisan;
    11	use Spatie\Permission\PermissionRegistrar;
    12	
    13	uses(RefreshDatabase::class);
    14	
    15	beforeEach(function () {
    16	    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    17	    app(PermissionRegistrar::class)->forgetCachedPermissions();
    18	});
    19	
    20	function administradorDeHabilidades(): User
    21	{
    22	    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
    23	    $usuario->assignRole('administrator');
    24	
    25	    return $usuario;
    26	}
    27	
    28	it('emite con habilidades de la lista', function () {
    29	    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
    30	
    31	    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
    32	});
    33	
    34	it('rechaza el comodín total', function () {
    35	    HeadlessApiToken::issue('x', ['*']);
    36	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');
    37	
    38	it('rechaza una habilidad inventada', function () {
    39	    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
    40	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');
    41	
    42	it('rechaza la lista vacía', function () {
    43	    HeadlessApiToken::issue('x', []);
    44	})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');
    45	
    46	it('no deja fila si rechaza', function () {
    47	    $lanzo = false;
    48	    try {
    49	        HeadlessApiToken::issue('x', ['*']);
    50	    } catch (InvalidArgumentException) {
    51	        $lanzo = true;
    52	    }
    53	
    54	    expect($lanzo)->toBeTrue()
    55	        ->and(HeadlessApiToken::query()->count())->toBe(0);
    56	});
    57	
    58	it('rechaza un elemento que no es texto', function () {
    59	    HeadlessApiToken::issue('x', ['read:ssg', 5]);
    60	})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');
    61	
    62	it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    63	    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
    64	});
    65	
    66	it('la consola no emite acceso total', function () {
    67	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
    68	        ->expectsOutputToContain('Habilidad no permitida: *')
    69	        ->assertFailed();
    70	
    71	    expect(HeadlessApiToken::query()->count())->toBe(0);
    72	});
    73	
    74	it('la consola sigue emitiendo con habilidades válidas', function () {
    75	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
    76	        ->assertSuccessful();
    77	
    78	    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
    79	});
    80	
    81	it('la consola con --json devuelve un error estructurado y ningún token', function () {
    82	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
    83	        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
    84	        ->doesntExpectOutputToContain('plain_text_token')
    85	        ->assertFailed();
    86	
    87	    expect(HeadlessApiToken::query()->count())->toBe(0);
    88	});
    89	
    90	it('la pantalla no emite el comodín ni responde con error 500', function () {
    91	    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    92	    session(['auth.two_factor_verified' => true]);
    93	    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
    94	
    95	    Livewire\Livewire::test(ListHeadlessApiTokens::class)
    96	        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
    97	
    98	    expect(HeadlessApiToken::query()->count())->toBe(0);
    99	});
   100	
   101	it('la pantalla sigue emitiendo con habilidades de la lista', function () {
   102	    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
   103	    session(['auth.two_factor_verified' => true]);
   104	    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
   105	
   106	    Livewire\Livewire::test(ListHeadlessApiTokens::class)
   107	        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
   108	        ->assertHasNoErrors();
   109	
   110	    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
   111	});

exec
/bin/bash -lc "printf '%s\\n' '--- references ---'
rg -n --glob '"'!*.env'"' --glob '"'!auth.json'"' --glob '"'!**/allowlist*'"' --glob '"'!**/*secret*'"' \"allowsAbility|HeadlessApiToken::issue|findValid|insufficient_scope|withToken|issueToken|headless_api_tokens|HabilidadesCerradas|revoked_at|scope\" app routes tests database/migrations config | sed -n '1,360p'
printf '%s\\n' '--- migration/schema definitions ---'
rg -n \"create\\('headless_api_tokens'|headless_api_tokens|abilities\" database/migrations tests/Feature tests/Unit | sed -n '1,260p'
printf '%s\\n' '--- relevant routes ---'
rg -n -C 8 \"api/v1|AutoFilamentApiController|Headless\" routes app/Providers app/Http/Middleware app/Http | sed -n '1,420p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- references ---
app/Models/Persona.php:81:    public function scopePorDocumento(Builder $query, string $documento): Builder
app/Models/Persona.php:93:    public function scopePorCanal(Builder $query, string $canal): Builder
config/features.php:18:| Son interruptores del SISTEMA (scope global), no experimentos por usuario:
config/features.php:19:| FeaturesServiceProvider fija el scope nulo por defecto. Un sistema que quiera
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:16:        Schema::create('headless_api_tokens', function (Blueprint $table): void {
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:25:            $table->timestamp('revoked_at')->nullable();
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:35:        Schema::dropIfExists('headless_api_tokens');
database/migrations/2026_09_06_204847_create_features_table.php:17:            $table->string('scope');
database/migrations/2026_09_06_204847_create_features_table.php:21:            $table->unique(['name', 'scope']);
app/Models/HeadlessRebuildOutbox.php:146:    public function scopeDue(Builder $query, CarbonInterface $now): Builder
app/Models/HeadlessApiToken.php:26: * @property Carbon|null $revoked_at
app/Models/HeadlessApiToken.php:39:    protected $table = 'headless_api_tokens';
app/Models/HeadlessApiToken.php:49:        'revoked_at',
app/Models/HeadlessApiToken.php:66:            'revoked_at' => 'datetime',
app/Models/HeadlessApiToken.php:126:    public static function findValid(string $plainTextToken): ?self
app/Models/HeadlessApiToken.php:153:        if ($this->revoked_at !== null) {
app/Models/HeadlessApiToken.php:167:    public function allowsAbility(string $ability): bool
app/Models/HeadlessApiToken.php:199:        $this->forceFill(['revoked_at' => now()])->save();
app/Models/Concerns/EsContenidoBilingue.php:11: * slug que sirve de ruta y el scope de lo publicado.
app/Models/Concerns/EsContenidoBilingue.php:82:    public function scopePublicados(Builder $query): Builder
app/Providers/FeaturesServiceProvider.php:13: * - **Scope global por defecto.** Pennant usa al usuario autenticado como scope y
app/Providers/FeaturesServiceProvider.php:17: *   scope nulo hay UNA fila por feature y el comando la cambia para todos.
app/Privacidad/BuscadorDePersonas.php:49:            // único que identifica sin ambigüedad. El scope normaliza puntos y
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:100:        if (! $token->allowsAbility($requiredAbility)) {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:102:                'error' => 'insufficient_scope',
app/Http/Middleware/NoncePorPeticion.php:21: * 2. Olvidar el de la petición anterior. Spatie lo guarda como binding «scoped»:
app/Services/HeadlessApi/CloudflareGitRebuilder.php:73:     * está vencida según HeadlessRebuildOutbox::scopeDue) y markAttempt().
app/Services/HeadlessApi/CloudflareGitRebuilder.php:114:                $response = Http::withToken(trim($githubToken))
tests/Feature/NoncePorPeticionTest.php:15: * el nonce como binding «scoped» del contenedor: si alguien lo convierte en
tests/Feature/NoncePorPeticionTest.php:17: * el nonce. El proceso de tests no vacía los «scoped» solo, así que este caso
tests/Feature/NomenclaturaPermisosShieldTest.php:12: * Shield se registra como binding `scoped` y Octane descarta los scoped al terminar
app/Support/Csp/NonceParaVite.php:11: * spatie/laravel-csp guarda el resultado como binding «scoped» del contenedor
app/Console/Commands/ManageHeadlessTokenCommand.php:25:        {--scopes=read:ssg : Permisos separados por coma (ej. read:ssg,write:cms)}
app/Console/Commands/ManageHeadlessTokenCommand.php:108:        $scopesRaw = $this->opcionComoTexto('scopes');
app/Console/Commands/ManageHeadlessTokenCommand.php:109:        $abilities = array_values(array_filter(array_map('trim', explode(',', $scopesRaw))));
app/Console/Commands/ManageHeadlessTokenCommand.php:118:            $issued = HeadlessApiToken::issue(
app/Console/Commands/ManageHeadlessTokenCommand.php:166:                'revoked_at' => $t->revoked_at?->toIso8601String(),
tests/Feature/HeadlessBoundarySecurityTest.php:24:    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:27:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessBoundarySecurityTest.php:46:    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:49:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessListaPermitidaTest.php:45:    $emitido = HeadlessApiToken::issue('lista-permitida-esquema', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:49:        ->withToken($emitido['plainTextToken'])
tests/Feature/HeadlessListaPermitidaTest.php:59:    $emitido = HeadlessApiToken::issue('lista-permitida-recurso', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:62:        ->withToken($emitido['plainTextToken'])
app/Services/PersonaResolver/ApiPersonaResolver.php:17:        $resp = \Illuminate\Support\Facades\Http::withToken(config('services.personas_api.token'))
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:47:            Action::make('issueToken')
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:76:                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
tests/Feature/Contenido/ProyectoTest.php:72:it('deja guardar un borrador incompleto y el scope publicados lo deja fuera', function () {
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:196:     * Crea un nuevo registro en el recurso Filament expuesto (requiere scope `write:cms`).
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:228:     * Actualiza un registro existente en el recurso Filament expuesto (requiere scope `write:cms`).
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:260:     * Elimina un registro existente del recurso Filament expuesto (requiere scope `write:cms`).
tests/Feature/Contenido/CasoTest.php:48:it('el scope publicados deja fuera borradores y archivados', function () {
tests/Feature/ObservabilidadTest.php:52:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:55:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php:68:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:71:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php:81:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:84:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php:95:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:100:        ->withToken($issued['plainTextToken'])
tests/Feature/Contenido/EntradaTest.php:40:it('el scope publicados deja fuera borradores y archivados', function () {
tests/Feature/InterruptoresDeFeaturesTest.php:14: * `features` guarda lo que alguien encendió o apagó a mano. El scope por
tests/Feature/InterruptoresDeFeaturesTest.php:15: * defecto es el global: una fila por feature, no una por usuario. Con el scope
tests/Feature/InterruptoresDeFeaturesTest.php:44:        ->and(DB::table('features')->where('name', 'asistente-ia')->pluck('scope')->all())
app/Filament/Resources/HeadlessApiTokenResource.php:105:                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
tests/Feature/HeadlessApiAutoEndpointsTest.php:37:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:40:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:62:    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:65:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:94:    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:97:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:105:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:112:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:118:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:135:    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:138:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:148:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:156:    $issued = HeadlessApiToken::issue('cf-pages-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:166:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:177:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:183:it('exige el scope write:cms para mutaciones y permite CRUD completo cuando el token lo posee', function (): void {
tests/Feature/HeadlessApiAutoEndpointsTest.php:186:    $readOnly = HeadlessApiToken::issue('lector-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:187:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:191:        ->withToken($readOnly['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:200:        ->assertJsonPath('error', 'insufficient_scope');
tests/Feature/HeadlessApiAutoEndpointsTest.php:204:        ->withToken($writer['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:216:        ->withToken($writer['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:224:        ->withToken($writer['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:231:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:234:        ->withToken($writer['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:287:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:290:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:298:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:361:        '--scopes' => 'read:ssg,write:cms',
tests/Feature/HeadlessApiAutoEndpointsTest.php:369:        ->and($token?->allowsAbility('write:cms'))->toBeTrue()
tests/Feature/PersonaTest.php:72:    // este scope no los une. Emparejarlos exigiría comparar por sufijo, y un
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:62:    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:75:        'action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg', '--actor' => $emisor->email, '--json' => true,
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:29:    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:35:    HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:39:    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:43:    HeadlessApiToken::issue('x', []);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:49:        HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:59:    HeadlessApiToken::issue('x', ['read:ssg', 5]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:67:    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:75:    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:82:    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:96:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:107:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:67:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:89:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:95:    expect($token->fresh()?->revoked_at)->toBeNull();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:103:    expect($token->fresh()?->revoked_at)->not->toBeNull()
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:124:        ->assertActionVisible('issueToken')
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:125:        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
--- migration/schema definitions ---
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:16:        Schema::create('headless_api_tokens', function (Blueprint $table): void {
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:21:            $table->json('abilities');
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:35:        Schema::dropIfExists('headless_api_tokens');
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:67:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:72:        ->and($token->abilities)->toBe(['read:ssg'])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:89:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:31:    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:78:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:96:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:107:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:110:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
--- relevant routes ---
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-1-<?php
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-2-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-3-declare(strict_types=1);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-4-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-5-namespace App\Http\Middleware;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-6-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:7:use App\Models\HeadlessApiToken;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-8-use App\Support\Security\TrustedNetwork;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-9-use Closure;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-10-use Illuminate\Http\Request;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-11-use Symfony\Component\HttpFoundation\Response;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-12-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-13-/**
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-14- * Candado de frontera Cero-Exposición para el panel administrativo (`/admin`)
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:15: * y la Headless API (`/api/v1/*`).
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-16- *
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-17- * - En modo `admin`: si `headless.vpn_only_admin` está activo, exige que la IP
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-18- *   provenga de la VPN (Tailscale CGNAT `100.64.0.0/10` o CIDRs autorizados).
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-19- * - En modo API (`api`, `read:ssg`, `write:cms`): exige originarse en la VPN
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-20- *   o presentar cabeceras válidas de Cloudflare Access Service Token, además
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-22- */
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-23-class EnsureVpnOrTunnelAccess
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-24-{
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-25-    public function handle(Request $request, Closure $next, string $mode = 'api'): Response
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-26-    {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-27-        if ($mode === 'admin') {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-28-            return $this->handleAdminBoundary($request, $next);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-29-        }
--
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-68-            }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-69-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-70-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-71-        $bearer = $request->bearerToken();
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-72-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-73-        if (! is_string($bearer) || trim($bearer) === '') {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-74-            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-75-                'error' => 'unauthenticated',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:76:                'message' => 'Se requiere un Bearer token de servicio Headless API válido.',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-77-            ], 401);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-78-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-79-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-81-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-82-        if ($token === null) {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-83-            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-84-                'error' => 'invalid_token',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-85-                'message' => 'El token proporcionado es inválido, expiró o fue revocado.',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-86-            ], 401);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-87-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-88-
--
app/Http/Middleware/FronteraDeRol.php-7-use Closure;
app/Http/Middleware/FronteraDeRol.php-8-use Illuminate\Http\Request;
app/Http/Middleware/FronteraDeRol.php-9-use Symfony\Component\HttpFoundation\Response;
app/Http/Middleware/FronteraDeRol.php-10-
app/Http/Middleware/FronteraDeRol.php-11-/**
app/Http/Middleware/FronteraDeRol.php-12- * Un mismo proyecto, una misma imagen, dos servicios: cada contenedor sirve
app/Http/Middleware/FronteraDeRol.php-13- * SOLO su mitad según `HEFESTO_ROL` (config/despliegue.php).
app/Http/Middleware/FronteraDeRol.php-14- *
app/Http/Middleware/FronteraDeRol.php:15: * - `api`: lista BLANCA. Solo `/api/v1/*` y las sondas
app/Http/Middleware/FronteraDeRol.php-16- *   `/healthz`, `/readyz` y `/up`. Todo lo demás —el panel
app/Http/Middleware/FronteraDeRol.php-17- *   `/admin`, los endpoints de Livewire (`/livewire-<hash>/*`), la portada,
app/Http/Middleware/FronteraDeRol.php-18- *   cualquier ruta que registre un paquete mañana— responde 404.
app/Http/Middleware/FronteraDeRol.php:19: * - `backoffice`: sirve todo menos `/api/v1/*`.
app/Http/Middleware/FronteraDeRol.php-20- * - `completo` (omisión: desarrollo, tests, worker): sin frontera.
app/Http/Middleware/FronteraDeRol.php-21- * - Cualquier otro valor: 404 a todo (falla cerrado, también `/up`).
app/Http/Middleware/FronteraDeRol.php-22- *
app/Http/Middleware/FronteraDeRol.php-23- * Es middleware GLOBAL y no «rutas que no se registran»: las rutas siguen
app/Http/Middleware/FronteraDeRol.php-24- * existiendo en los dos roles, así que `route('filament.admin.…')` y la caché
app/Http/Middleware/FronteraDeRol.php-25- * de rutas funcionan igual; lo que cambia es qué se atiende.
app/Http/Middleware/FronteraDeRol.php-26- */
app/Http/Middleware/FronteraDeRol.php-27-final class FronteraDeRol
--
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-1-<?php
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-2-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-3-declare(strict_types=1);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-4-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-5-namespace App\Http\Middleware;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-6-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:7:use App\Models\HeadlessApiToken;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-8-use App\Support\Security\TrustedNetwork;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-9-use Closure;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-10-use Illuminate\Http\Request;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-11-use Symfony\Component\HttpFoundation\Response;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-12-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-13-/**
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-14- * Candado de frontera Cero-Exposición para el panel administrativo (`/admin`)
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:15: * y la Headless API (`/api/v1/*`).
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-16- *
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-17- * - En modo `admin`: si `headless.vpn_only_admin` está activo, exige que la IP
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-18- *   provenga de la VPN (Tailscale CGNAT `100.64.0.0/10` o CIDRs autorizados).
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-19- * - En modo API (`api`, `read:ssg`, `write:cms`): exige originarse en la VPN
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-20- *   o presentar cabeceras válidas de Cloudflare Access Service Token, además
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-22- */
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-23-class EnsureVpnOrTunnelAccess
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-24-{
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-25-    public function handle(Request $request, Closure $next, string $mode = 'api'): Response
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-26-    {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-27-        if ($mode === 'admin') {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-28-            return $this->handleAdminBoundary($request, $next);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-29-        }
--
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-68-            }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-69-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-70-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-71-        $bearer = $request->bearerToken();
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-72-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-73-        if (! is_string($bearer) || trim($bearer) === '') {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-74-            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-75-                'error' => 'unauthenticated',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:76:                'message' => 'Se requiere un Bearer token de servicio Headless API válido.',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-77-            ], 401);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-78-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-79-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-81-
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-82-        if ($token === null) {
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-83-            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-84-                'error' => 'invalid_token',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-85-                'message' => 'El token proporcionado es inválido, expiró o fue revocado.',
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-86-            ], 401);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-87-        }
app/Http/Middleware/EnsureVpnOrTunnelAccess.php-88-
--
app/Http/Middleware/FronteraDeRol.php-7-use Closure;
app/Http/Middleware/FronteraDeRol.php-8-use Illuminate\Http\Request;
app/Http/Middleware/FronteraDeRol.php-9-use Symfony\Component\HttpFoundation\Response;
app/Http/Middleware/FronteraDeRol.php-10-
app/Http/Middleware/FronteraDeRol.php-11-/**
app/Http/Middleware/FronteraDeRol.php-12- * Un mismo proyecto, una misma imagen, dos servicios: cada contenedor sirve
app/Http/Middleware/FronteraDeRol.php-13- * SOLO su mitad según `HEFESTO_ROL` (config/despliegue.php).
app/Http/Middleware/FronteraDeRol.php-14- *
app/Http/Middleware/FronteraDeRol.php:15: * - `api`: lista BLANCA. Solo `/api/v1/*` y las sondas
app/Http/Middleware/FronteraDeRol.php-16- *   `/healthz`, `/readyz` y `/up`. Todo lo demás —el panel
app/Http/Middleware/FronteraDeRol.php-17- *   `/admin`, los endpoints de Livewire (`/livewire-<hash>/*`), la portada,
app/Http/Middleware/FronteraDeRol.php-18- *   cualquier ruta que registre un paquete mañana— responde 404.
app/Http/Middleware/FronteraDeRol.php:19: * - `backoffice`: sirve todo menos `/api/v1/*`.
app/Http/Middleware/FronteraDeRol.php-20- * - `completo` (omisión: desarrollo, tests, worker): sin frontera.
app/Http/Middleware/FronteraDeRol.php-21- * - Cualquier otro valor: 404 a todo (falla cerrado, también `/up`).
app/Http/Middleware/FronteraDeRol.php-22- *
app/Http/Middleware/FronteraDeRol.php-23- * Es middleware GLOBAL y no «rutas que no se registran»: las rutas siguen
app/Http/Middleware/FronteraDeRol.php-24- * existiendo en los dos roles, así que `route('filament.admin.…')` y la caché
app/Http/Middleware/FronteraDeRol.php-25- * de rutas funcionan igual; lo que cambia es qué se atiende.
app/Http/Middleware/FronteraDeRol.php-26- */
app/Http/Middleware/FronteraDeRol.php-27-final class FronteraDeRol
--
routes/api.php-1-<?php
routes/api.php-2-
routes/api.php:3:use App\Http\Controllers\Api\V1\AutoFilamentApiController;
routes/api.php-4-use App\Http\Controllers\Api\V1\CmsRebuildWebhookController;
routes/api.php-5-use App\Http\Controllers\ObservabilityController;
routes/api.php-6-use App\Http\Controllers\OnboardingController;
routes/api.php-7-use App\Http\Middleware\RequestContextMiddleware;
routes/api.php-8-use Illuminate\Support\Facades\Route;
routes/api.php-9-
routes/api.php-10-/*
routes/api.php-11-|--------------------------------------------------------------------------
--
routes/api.php-34-Route::post('/v1/webhooks/cms', CmsRebuildWebhookController::class)
routes/api.php-35-    // La firma HMAC autentica el evento; esta frontera impide que el endpoint
routes/api.php-36-    // sea utilizable desde Internet aunque alguien conozca el secreto.
routes/api.php-37-    ->middleware(['throttle:60,1', 'headless.webhook:webhook', 'mfa'])
routes/api.php-38-    ->name('headless.v1.webhooks.cms');
routes/api.php-39-
routes/api.php-40-/*
routes/api.php-41-|--------------------------------------------------------------------------
routes/api.php:42:| Headless API v1 - Auto-descubrimiento de Recursos Filament para Astro SSG
routes/api.php-43-|--------------------------------------------------------------------------
routes/api.php-44-*/
routes/api.php-45-Route::middleware([RequestContextMiddleware::class, 'headless.token', 'mfa', 'sin-cache'])
routes/api.php-46-    ->prefix((string) config('headless.api_version', 'v1'))
routes/api.php-47-    ->name('headless.v1.')
routes/api.php-48-    ->group(function (): void {
routes/api.php:49:        Route::get('/openapi.json', [AutoFilamentApiController::class, 'openapi'])->name('openapi');
routes/api.php:50:        Route::get('/schema', [AutoFilamentApiController::class, 'schema'])->name('schema');
routes/api.php:51:        Route::get('/resources/{resource}', [AutoFilamentApiController::class, 'index'])->name('resources.index');
routes/api.php:52:        Route::get('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'show'])->name('resources.show');
routes/api.php:53:        Route::post('/resources/{resource}', [AutoFilamentApiController::class, 'store'])->name('resources.store');
routes/api.php:54:        Route::put('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'update'])->name('resources.update');
routes/api.php:55:        Route::patch('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'update'])->name('resources.patch');
routes/api.php:56:        Route::delete('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'destroy'])->name('resources.destroy');
routes/api.php-57-    });
routes/api.php-58-
routes/api.php-59-/*
routes/api.php-60- |--------------------------------------------------------------------------
routes/api.php-61- | Observabilidad operativa
routes/api.php-62- |--------------------------------------------------------------------------
routes/api.php-63- |
routes/api.php-64- | `live` no depende de la base de datos y sirve para comprobar que PHP
routes/api.php:65: | responde. Readiness y métricas heredan el candado de la Headless API: no
routes/api.php-66- | convierten el estado interno en una superficie pública.
routes/api.php-67- */
routes/api.php-68-Route::middleware([RequestContextMiddleware::class, 'mfa'])->group(function (): void {
routes/api.php-69-    Route::get('/health/live', [ObservabilityController::class, 'live'])
routes/api.php-70-        ->name('observability.health.live');
routes/api.php-71-
routes/api.php-72-    Route::middleware('headless.token')->group(function (): void {
routes/api.php-73-        Route::get('/health/ready', [ObservabilityController::class, 'ready'])
--
app/Providers/AppServiceProvider.php-6-use App\Contracts\PersonaResolverInterface;
app/Providers/AppServiceProvider.php-7-use App\Http\Middleware\AcotarVidaDeSesion;
app/Providers/AppServiceProvider.php-8-use App\Http\Middleware\SinCacheParaAutenticados;
app/Providers/AppServiceProvider.php-9-use App\Http\Middleware\TwoFactorAuthentication;
app/Providers/AppServiceProvider.php-10-use App\Listeners\RegistrarAcceso;
app/Providers/AppServiceProvider.php-11-use App\Models\OnboardingTour;
app/Providers/AppServiceProvider.php-12-use App\Notifications\Auth\RestablecerContrasenaNotification;
app/Providers/AppServiceProvider.php-13-use App\Privacidad\BuscadorDePersonas;
app/Providers/AppServiceProvider.php:14:use App\Services\HeadlessApi\ObservadoresDeRebuild;
app/Providers/AppServiceProvider.php-15-use App\Services\PersonaResolver\LocalPersonaResolver;
app/Providers/AppServiceProvider.php-16-use App\Support\Seguridad\ArranqueDeProduccion;
app/Providers/AppServiceProvider.php-17-use App\Support\Seguridad\ProxiesDeConfianza;
app/Providers/AppServiceProvider.php-18-use App\Support\Sitio\Sitemap;
app/Providers/AppServiceProvider.php-19-use App\Support\VerificadorDeFiltraciones;
app/Providers/AppServiceProvider.php-20-use Filament\Auth\Notifications\ResetPassword as ResetPasswordDelPanel;
app/Providers/AppServiceProvider.php-21-use Filament\Forms\Components\FileUpload;
app/Providers/AppServiceProvider.php-22-use Filament\Support\Facades\FilamentView;
--
app/Providers/AppServiceProvider.php-294-        // AdminPanelProvider): la del andamio se retiró y su ruta ya no existe.
app/Providers/AppServiceProvider.php-295-        if (class_exists(FilamentView::class)) {
app/Providers/AppServiceProvider.php-296-            FilamentView::registerRenderHook(
app/Providers/AppServiceProvider.php-297-                PanelsRenderHook::AUTH_LOGIN_FORM_AFTER,
app/Providers/AppServiceProvider.php-298-                fn (): string => '<div class="mt-3 text-center"><a href="'.route('filament.admin.auth.password-reset.request').'" class="text-sm font-medium text-primary-600 hover:underline dark:text-primary-400">¿Olvidaste tu contraseña?</a></div>',
app/Providers/AppServiceProvider.php-299-            );
app/Providers/AppServiceProvider.php-300-        }
app/Providers/AppServiceProvider.php-301-
app/Providers/AppServiceProvider.php:302:        $this->registrarObservadoresHeadless();
app/Providers/AppServiceProvider.php-303-    }
app/Providers/AppServiceProvider.php-304-
app/Providers/AppServiceProvider.php-305-    /**
app/Providers/AppServiceProvider.php-306-     * Registra el observador de reconstrucción automática solo sobre los modelos
app/Providers/AppServiceProvider.php-307-     * de recursos publicados por la lista permitida para que Astro SSG / Cloudflare
app/Providers/AppServiceProvider.php-308-     * Pages se actualice al crear, modificar o eliminar contenido en el panel.
app/Providers/AppServiceProvider.php-309-     */
app/Providers/AppServiceProvider.php:310:    private function registrarObservadoresHeadless(): void
app/Providers/AppServiceProvider.php-311-    {
app/Providers/AppServiceProvider.php-312-        $this->app->make(ObservadoresDeRebuild::class)->registrar();
app/Providers/AppServiceProvider.php-313-    }
app/Providers/AppServiceProvider.php-314-
app/Providers/AppServiceProvider.php-315-    /**
app/Providers/AppServiceProvider.php-316-     * Qué contraseña se acepta.
app/Providers/AppServiceProvider.php-317-     *
app/Providers/AppServiceProvider.php-318-     * Doce caracteres con letras y números: es lo que encarece adivinarla.
--
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-1-<?php
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-2-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-3-declare(strict_types=1);
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-4-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-5-namespace App\Http\Controllers\Api\V1;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-6-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-7-use App\Http\Controllers\Controller;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:8:use App\Services\HeadlessApi\FilamentResourceInspector;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-9-use Illuminate\Database\Eloquent\Builder;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-10-use Illuminate\Database\Eloquent\Model;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-11-use Illuminate\Http\JsonResponse;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-12-use Illuminate\Http\Request;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-13-use Illuminate\Support\Str;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-14-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-15-/**
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:16: * Controlador Headless API (`/api/v1/*`) que expone automáticamente los recursos
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-17- * de Filament y su esquema de rutas estáticas/dinámicas para Astro SSG.
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-18- *
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-19- * @phpstan-import-type ResourceDescriptor from FilamentResourceInspector
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-20- */
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:21:class AutoFilamentApiController extends Controller
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-22-{
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-23-    public function __construct(
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-24-        private readonly FilamentResourceInspector $inspector,
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-25-    ) {}
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-26-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-27-    /**
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-28-     * Devuelve el esquema completo de recursos Filament expuestos y sus claves
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-29-     * para que Astro (`getStaticPaths()`) genere páginas dinámicas automáticamente.
--
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-322-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-323-        return null;
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-324-    }
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-325-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-326-    private function resourceNotFoundResponse(string $resource): JsonResponse
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-327-    {
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-328-        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-329-            'error' => 'resource_not_found',
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:330:            'message' => "El recurso «{$resource}» no existe o no está expuesto en la Headless API.",
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-331-        ], 404);
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-332-    }
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-333-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-334-    private function recordNotFoundResponse(string $resource, string $slugOrId): JsonResponse
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-335-    {
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-336-        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-337-            'error' => 'record_not_found',
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-338-            'message' => "No se encontró el registro «{$slugOrId}» en el recurso «{$resource}».",
--
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-360-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-361-        return array_intersect($descriptor['aliases'], $allowed) !== [];
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-362-    }
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-363-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-364-    private function writeForbiddenResponse(string $resource): JsonResponse
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-365-    {
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-366-        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-367-            'error' => 'resource_write_forbidden',
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:368:            'message' => "El recurso «{$resource}» no está autorizado para escritura desde la Headless API.",
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-369-        ], 403);
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-370-    }
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-371-
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-372-    /**
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-373-     * @param  Builder<Model>  $query
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-374-     * @param  ResourceDescriptor  $descriptor
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-375-     */
app/Http/Controllers/Api/V1/AutoFilamentApiController.php-376-    private function applyPublicationFilter(Builder $query, array $descriptor): void
--
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-1-<?php
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-2-
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-3-declare(strict_types=1);
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-4-
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-5-namespace App\Http\Controllers\Api\V1;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-6-
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-7-use App\Http\Controllers\Controller;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:8:use App\Services\HeadlessApi\CloudflareGitRebuilder;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:9:use App\Services\HeadlessApi\CmsWebhookSignature;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-10-use Illuminate\Http\JsonResponse;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-11-use Illuminate\Http\Request;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-12-use Illuminate\Support\Facades\Validator;
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-13-
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-14-class CmsRebuildWebhookController extends Controller
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-15-{
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-16-    public function __construct(
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php-17-        private readonly CmsWebhookSignature $signature,
--
app/Providers/Filament/AdminPanelProvider.php-1-<?php
app/Providers/Filament/AdminPanelProvider.php-2-
app/Providers/Filament/AdminPanelProvider.php-3-namespace App\Providers\Filament;
app/Providers/Filament/AdminPanelProvider.php-4-
app/Providers/Filament/AdminPanelProvider.php-5-use App\Filament\AvatarProviders\AvatarLocalProvider;
app/Providers/Filament/AdminPanelProvider.php-6-use App\Filament\Pages\Auth\Ingresar;
app/Providers/Filament/AdminPanelProvider.php-7-use App\Filament\Pages\Escritorio;
app/Providers/Filament/AdminPanelProvider.php-8-use App\Filament\Resources\ActivityResource;
app/Providers/Filament/AdminPanelProvider.php:9:use App\Filament\Resources\HeadlessApiTokenResource;
app/Providers/Filament/AdminPanelProvider.php-10-use App\Filament\Resources\OnboardingTourResource;
app/Providers/Filament/AdminPanelProvider.php-11-use App\Filament\Resources\UserResource;
app/Providers/Filament/AdminPanelProvider.php-12-use App\Filament\Widgets\EstadoDelSistema;
app/Providers/Filament/AdminPanelProvider.php-13-use App\Filament\Widgets\MovimientoReciente;
app/Providers/Filament/AdminPanelProvider.php-14-use App\Filament\Widgets\RequiereTuAtencion;
app/Providers/Filament/AdminPanelProvider.php-15-use App\Http\Middleware\CabecerasDeEndurecimiento;
app/Providers/Filament/AdminPanelProvider.php-16-use App\Http\Middleware\EnsureVpnOrTunnelAccess;
app/Providers/Filament/AdminPanelProvider.php-17-use App\Http\Middleware\IgnorarCookieDeRecordar;
--
app/Providers/Filament/AdminPanelProvider.php-150-                PanelsRenderHook::BODY_END,
app/Providers/Filament/AdminPanelProvider.php-151-                fn (): string => Blade::render('@include(\'onboarding.scripts\', [\'system\' => \'admin\', \'surface\' => \'panel\'])'),
app/Providers/Filament/AdminPanelProvider.php-152-            )
app/Providers/Filament/AdminPanelProvider.php-153-            ->discoverResources(in: app_path('Filament/Resources'), for: 'App\\Filament\\Resources')
app/Providers/Filament/AdminPanelProvider.php-154-            ->resources([
app/Providers/Filament/AdminPanelProvider.php-155-                OnboardingTourResource::class,
app/Providers/Filament/AdminPanelProvider.php-156-                ActivityResource::class,
app/Providers/Filament/AdminPanelProvider.php-157-                UserResource::class,
app/Providers/Filament/AdminPanelProvider.php:158:                HeadlessApiTokenResource::class,
app/Providers/Filament/AdminPanelProvider.php-159-            ])
app/Providers/Filament/AdminPanelProvider.php-160-            ->discoverPages(in: app_path('Filament/Pages'), for: 'App\\Filament\\Pages')
app/Providers/Filament/AdminPanelProvider.php-161-            // El escritorio del paquete, no el de fábrica: seis columnas en vez
app/Providers/Filament/AdminPanelProvider.php-162-            // de dos, y con tarjetas que dicen qué hacer hoy.
app/Providers/Filament/AdminPanelProvider.php-163-            ->pages([
app/Providers/Filament/AdminPanelProvider.php-164-                Escritorio::class,
app/Providers/Filament/AdminPanelProvider.php-165-            ])
app/Providers/Filament/AdminPanelProvider.php-166-            ->discoverWidgets(in: app_path('Filament/Widgets'), for: 'App\\Filament\\Widgets')

exec
/bin/bash -lc "printf '%s\\n' '--- schema migration ---'; nl -ba database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php | sed -n '1,100p'; printf '%s\\n' '--- middleware ---'; nl -ba app/Http/Middleware/EnsureVpnOrTunnelAccess.php | sed -n '1,180p'; printf '%s\\n' '--- command token handling ---'; nl -ba app/Console/Commands/ManageHeadlessTokenCommand.php | sed -n '90,190p'; printf '%s\\n' '--- test helpers collision ---'; rg -n --glob 'tests/**/*.php' 'function (filaDeTokenCruda|atributosDeToken|tokenCrudoConHabilidades|administradorDeHabilidades)' tests || true; printf '%s\\n' '--- package versions ---'; command grep -nE '\"(laravel/framework|filament/|livewire/|pestphp/pest|phpstan|larastan)' composer.json; command grep -nE '\"(laravel/framework|filament/|livewire/|pestphp/pest|phpstan)' composer.lock | sed -n '1,80p'; printf '%s\\n' '--- git status ---'; git status --short" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- schema migration ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use Illuminate\Database\Migrations\Migration;
     6	use Illuminate\Database\Schema\Blueprint;
     7	use Illuminate\Support\Facades\Schema;
     8	
     9	return new class extends Migration
    10	{
    11	    /**
    12	     * Run the migrations.
    13	     */
    14	    public function up(): void
    15	    {
    16	        Schema::create('headless_api_tokens', function (Blueprint $table): void {
    17	            $table->id();
    18	            $table->string('name');
    19	            $table->string('token_prefix', 16)->index();
    20	            $table->string('token_hash', 64)->unique();
    21	            $table->json('abilities');
    22	            $table->json('allowed_ips')->nullable();
    23	            $table->timestamp('last_used_at')->nullable();
    24	            $table->timestamp('expires_at')->nullable();
    25	            $table->timestamp('revoked_at')->nullable();
    26	            $table->timestamps();
    27	        });
    28	    }
    29	
    30	    /**
    31	     * Reverse the migrations.
    32	     */
    33	    public function down(): void
    34	    {
    35	        Schema::dropIfExists('headless_api_tokens');
    36	    }
    37	};
--- middleware ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Http\Middleware;
     6	
     7	use App\Models\HeadlessApiToken;
     8	use App\Support\Security\TrustedNetwork;
     9	use Closure;
    10	use Illuminate\Http\Request;
    11	use Symfony\Component\HttpFoundation\Response;
    12	
    13	/**
    14	 * Candado de frontera Cero-Exposición para el panel administrativo (`/admin`)
    15	 * y la Headless API (`/api/v1/*`).
    16	 *
    17	 * - En modo `admin`: si `headless.vpn_only_admin` está activo, exige que la IP
    18	 *   provenga de la VPN (Tailscale CGNAT `100.64.0.0/10` o CIDRs autorizados).
    19	 * - En modo API (`api`, `read:ssg`, `write:cms`): exige originarse en la VPN
    20	 *   o presentar cabeceras válidas de Cloudflare Access Service Token, además
    21	 *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
    22	 */
    23	class EnsureVpnOrTunnelAccess
    24	{
    25	    public function handle(Request $request, Closure $next, string $mode = 'api'): Response
    26	    {
    27	        if ($mode === 'admin') {
    28	            return $this->handleAdminBoundary($request, $next);
    29	        }
    30	
    31	        if ($mode === 'webhook') {
    32	            $boundary = $this->networkBoundary($request);
    33	
    34	            return $boundary ?? $next($request);
    35	        }
    36	
    37	        return $this->handleApiBoundary($request, $next, $mode);
    38	    }
    39	
    40	    private function handleAdminBoundary(Request $request, Closure $next): Response
    41	    {
    42	        // Only an explicit false may disable the boundary. Missing/null config
    43	        // values therefore fail closed as well.
    44	        if (config('headless.vpn_only_admin') === false) {
    45	            return $next($request);
    46	        }
    47	
    48	        if (! $this->isTrustedVpnIp((string) $request->ip())) {
    49	            abort(403, 'El panel administrativo sólo es accesible a través de la red privada VPN (Tailscale).');
    50	        }
    51	
    52	        return $next($request);
    53	    }
    54	
    55	    private function handleApiBoundary(Request $request, Closure $next, string $mode): Response
    56	    {
    57	        if (config('headless.enabled') === false) {
    58	            abort(404);
    59	        }
    60	
    61	        $clientIp = (string) $request->ip();
    62	
    63	        if (config('headless.require_tunnel_or_vpn_for_api') !== false) {
    64	            $boundary = $this->networkBoundary($request);
    65	
    66	            if ($boundary !== null) {
    67	                return $boundary;
    68	            }
    69	        }
    70	
    71	        $bearer = $request->bearerToken();
    72	
    73	        if (! is_string($bearer) || trim($bearer) === '') {
    74	            return response()->json([
    75	                'error' => 'unauthenticated',
    76	                'message' => 'Se requiere un Bearer token de servicio Headless API válido.',
    77	            ], 401);
    78	        }
    79	
    80	        $token = HeadlessApiToken::findValid($bearer);
    81	
    82	        if ($token === null) {
    83	            return response()->json([
    84	                'error' => 'invalid_token',
    85	                'message' => 'El token proporcionado es inválido, expiró o fue revocado.',
    86	            ], 401);
    87	        }
    88	
    89	        if (! $token->allowsIp($clientIp)) {
    90	            return response()->json([
    91	                'error' => 'ip_not_allowed',
    92	                'message' => 'La dirección IP de origen no está autorizada para este token.',
    93	            ], 403);
    94	        }
    95	
    96	        $requiredAbility = $mode === 'api'
    97	            ? ($request->isMethodSafe() ? 'read:ssg' : 'write:cms')
    98	            : $mode;
    99	
   100	        if (! $token->allowsAbility($requiredAbility)) {
   101	            return response()->json([
   102	                'error' => 'insufficient_scope',
   103	                'message' => "El token no posee el permiso requerido ({$requiredAbility}).",
   104	            ], 403);
   105	        }
   106	
   107	        $token->forceFill(['last_used_at' => now()])->saveQuietly();
   108	        $request->attributes->set('headless_api_token', $token);
   109	
   110	        return $next($request);
   111	    }
   112	
   113	    private function networkBoundary(Request $request): ?Response
   114	    {
   115	        $clientIp = (string) $request->ip();
   116	
   117	        if ($this->isTrustedVpnIp($clientIp) || $this->hasValidCloudflareServiceToken($request)) {
   118	            return null;
   119	        }
   120	
   121	        return response()->json([
   122	            'error' => 'network_restricted',
   123	            'message' => 'Acceso permitido sólo por VPN (Tailscale) o Cloudflare Tunnel autenticado.',
   124	        ], 403);
   125	    }
   126	
   127	    private function isTrustedVpnIp(string $ip): bool
   128	    {
   129	        if ($ip === '') {
   130	            return false;
   131	        }
   132	
   133	        return TrustedNetwork::contains($ip, config('headless.vpn_cidrs', []));
   134	    }
   135	
   136	    private function hasValidCloudflareServiceToken(Request $request): bool
   137	    {
   138	        $expectedId = config('headless.cloudflare_access_client_id');
   139	        $expectedSecret = config('headless.cloudflare_access_client_secret');
   140	
   141	        if (! is_string($expectedId) || trim($expectedId) === '' || ! is_string($expectedSecret) || trim($expectedSecret) === '') {
   142	            return false;
   143	        }
   144	
   145	        $providedId = (string) $request->header('CF-Access-Client-Id', '');
   146	        $providedSecret = (string) $request->header('CF-Access-Client-Secret', '');
   147	
   148	        if ($providedId === '' || $providedSecret === '') {
   149	            return false;
   150	        }
   151	
   152	        return hash_equals($expectedId, $providedId)
   153	            && hash_equals($expectedSecret, $providedSecret);
   154	    }
   155	}
--- command token handling ---
    90	    {
    91	        activity()
    92	            ->causedBy($actor)
    93	            ->performedOn($token)
    94	            ->withProperties([
    95	                'nombre' => $token->name,
    96	                'permisos' => $token->abilities,
    97	                'prefijo' => $token->token_prefix,
    98	                'origen' => 'consola',
    99	            ])
   100	            ->log($descripcion);
   101	    }
   102	
   103	    private function createToken(bool $asJson, User $actor): int
   104	    {
   105	        $nameArg = $this->argument('name');
   106	        $name = is_string($nameArg) && trim($nameArg) !== '' ? trim($nameArg) : 'astro-ssg-builder';
   107	
   108	        $scopesRaw = $this->opcionComoTexto('scopes');
   109	        $abilities = array_values(array_filter(array_map('trim', explode(',', $scopesRaw))));
   110	        if ($abilities === []) {
   111	            $abilities = ['read:ssg'];
   112	        }
   113	
   114	        $ipsRaw = $this->opcionComoTexto('ips');
   115	        $allowedIps = array_values(array_filter(array_map('trim', explode(',', $ipsRaw))));
   116	
   117	        try {
   118	            $issued = HeadlessApiToken::issue(
   119	                name: $name,
   120	                abilities: $abilities,
   121	                allowedIps: $allowedIps !== [] ? $allowedIps : null,
   122	            );
   123	        } catch (InvalidArgumentException $e) {
   124	            $this->fallar($e->getMessage(), $asJson);
   125	
   126	            return self::FAILURE;
   127	        }
   128	
   129	        $token = $issued['token'];
   130	        $this->registrar($actor, $token, 'emisión de token headless');
   131	
   132	        if ($asJson) {
   133	            $this->line((string) json_encode([
   134	                'status' => 'created',
   135	                'id' => $token->id,
   136	                'name' => $token->name,
   137	                'token_prefix' => $token->token_prefix,
   138	                'plain_text_token' => $issued['plainTextToken'],
   139	                'abilities' => $token->abilities,
   140	                'allowed_ips' => $token->allowed_ips,
   141	            ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
   142	
   143	            return self::SUCCESS;
   144	        }
   145	
   146	        $this->info("Token Headless API creado exitosamente para «{$token->name}».");
   147	        $this->line('Guarda este valor ahora (no volverá a mostrarse):');
   148	        $this->line($issued['plainTextToken']);
   149	
   150	        return self::SUCCESS;
   151	    }
   152	
   153	    private function listTokens(bool $asJson): int
   154	    {
   155	        $tokens = HeadlessApiToken::query()
   156	            ->orderByDesc('id')
   157	            ->get()
   158	            ->map(static fn (HeadlessApiToken $t): array => [
   159	                'id' => $t->id,
   160	                'name' => $t->name,
   161	                'prefix' => $t->token_prefix,
   162	                'abilities' => $t->abilities ?? [],
   163	                'allowed_ips' => $t->allowed_ips ?? [],
   164	                'active' => $t->isValid(),
   165	                'last_used_at' => $t->last_used_at?->toIso8601String(),
   166	                'revoked_at' => $t->revoked_at?->toIso8601String(),
   167	            ])
   168	            ->values()
   169	            ->all();
   170	
   171	        if ($asJson) {
   172	            $this->line((string) json_encode([
   173	                'status' => 'ok',
   174	                'tokens' => $tokens,
   175	            ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
   176	
   177	            return self::SUCCESS;
   178	        }
   179	
   180	        if ($tokens === []) {
   181	            $this->info('No hay tokens Headless API registrados.');
   182	
   183	            return self::SUCCESS;
   184	        }
   185	
   186	        $this->table(
   187	            ['ID', 'Nombre', 'Prefijo', 'Permisos', 'Activo'],
   188	            array_map(static fn (array $row): array => [
   189	                (string) $row['id'],
   190	                $row['name'],
--- test helpers collision ---
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:20:function administradorDeHabilidades(): User
--- package versions ---
19:        "filament/filament": "^5.12.2",
22:        "laravel/framework": "^13.0",
34:        "filament/upgrade": "^5.0",
36:        "larastan/larastan": "^3.10",
43:        "pestphp/pest": "^4.7",
44:        "pestphp/pest-plugin-livewire": "^4.1",
87:            "pestphp/pest-plugin": true,
24:                "laravel/framework": "^8.0|^9.0|^10.0|^11.0|^12.0|^13.0",
31:                "phpstan/phpstan": "^2.0",
373:                "filament/filament": "^4.0|^5.0",
383:                "pestphp/pest": "^3.0|^4.0",
384:                "pestphp/pest-plugin-arch": "^3.0|^4.0",
385:                "pestphp/pest-plugin-laravel": "^3.0|^4.0",
386:                "pestphp/pest-plugin-type-coverage": "^3.5|^4.0",
387:                "phpstan/extension-installer": "^1.3|^2.0",
388:                "phpstan/phpstan-deprecation-rules": "^1.1|^2.0",
389:                "phpstan/phpstan-phpunit": "^1.3|^2.0",
452:                "filament/filament": "^4.0|^5.0",
464:                "pestphp/pest": "^3.8|^4.0",
465:                "pestphp/pest-plugin-laravel": "^3.2|^4.0",
466:                "pestphp/pest-plugin-livewire": "^3.0|^4.0",
467:                "pestphp/pest-plugin-type-coverage": "^3.6|^4.0",
468:                "phpstan/extension-installer": "^1.4",
469:                "phpstan/phpstan": "^2.1",
470:                "phpstan/phpstan-deprecation-rules": "^2.0",
471:                "phpstan/phpstan-phpunit": "^2.0",
701:                "phpstan/phpstan": "2.2.13",
702:                "phpstan/phpstan-phpunit": "2.0.18",
934:                "phpstan/phpstan": "^2.1.31",
935:                "phpstan/phpstan-deprecation-rules": "^2.0.3",
1003:                "phpstan/phpstan": "^1.12 || ^2",
1004:                "phpstan/phpstan-deprecation-rules": "^1 || ^2",
1005:                "phpstan/phpstan-phpunit": "^1 || ^2",
1006:                "phpstan/phpstan-strict-rules": "^1.1 || ^2",
1071:                "phpstan/phpstan": "<2.2.2"
1074:                "phpstan/phpstan": "^2",
1075:                "phpstan/phpstan-deprecation-rules": "^2",
1076:                "phpstan/phpstan-strict-rules": "^2",
1081:                "phpstan": {
1201:                "livewire/livewire": "^3.0|^4.0",
1202:                "livewire/volt": "^1.3",
1305:                "phpstan/phpstan": "^0.12.42",
1382:                "phpstan/phpstan": "^1.12 || ^2.0",
1383:                "phpstan/phpstan-phpunit": "^1.4 || ^2.0",
1384:                "phpstan/phpstan-strict-rules": "^1.6 || ^2.0",
1473:                "phpstan/phpstan": "^2",
1706:                "phpstan/extension-installer": "^1.4.3",
1707:                "phpstan/phpstan": "^2.1.31",
1819:            "name": "filament/actions",
1834:                "filament/forms": "self.version",
1835:                "filament/infolists": "self.version",
1836:                "filament/notifications": "self.version",
1837:                "filament/support": "self.version",
1869:            "name": "filament/filament",
1885:                "filament/actions": "self.version",
1886:                "filament/forms": "self.version",
1887:                "filament/infolists": "self.version",
1888:                "filament/notifications": "self.version",
1889:                "filament/schemas": "self.version",
1890:                "filament/support": "self.version",
1891:                "filament/tables": "self.version",
1892:                "filament/widgets": "self.version",
1928:            "name": "filament/forms",
1943:                "filament/actions": "self.version",
1944:                "filament/schemas": "self.version",
1945:                "filament/support": "self.version",
1982:            "name": "filament/infolists",
1996:                "filament/actions": "self.version",
1997:                "filament/schemas": "self.version",
1998:                "filament/support": "self.version",
2028:            "name": "filament/notifications",
2042:                "filament/actions": "self.version",
2043:                "filament/support": "self.version",
2076:            "name": "filament/query-builder",
2090:                "filament/actions": "self.version",
2091:                "filament/forms": "self.version",
2092:                "filament/schemas": "self.version",
2093:                "filament/support": "self.version",
2123:            "name": "filament/schemas",
2138:                "filament/actions": "self.version",
2139:                "filament/support": "self.version",
2169:            "name": "filament/support",
2192:                "livewire/livewire": "^4.4.9",
2231:            "name": "filament/tables",
2245:                "filament/actions": "self.version",
2246:                "filament/forms": "self.version",
2247:                "filament/query-builder": "self.version",
--- git status ---

codex
Encontré varias zonas que requieren comprobar el comportamiento real antes de emitir objeciones: eventos de modelo frente a actualizaciones masivas/silenciosas, el contrato de `Livewire::test()`, y la migración de revocación. Estoy contrastando esos puntos con las rutas, middleware, esquema y pruebas existentes para separar defectos reales de observaciones de estilo.
exec
/bin/bash -lc "printf '%s\\n' '--- migration ordering ---'; rg --files database/migrations | sort | tail -40; printf '%s\\n' '--- relevant endpoint tests ---'; nl -ba tests/Feature/HeadlessApiAutoEndpointsTest.php | sed -n '1,270p'; printf '%s\\n' '--- boundary tests ---'; nl -ba tests/Feature/HeadlessBoundarySecurityTest.php | sed -n '1,150p'; printf '%s\\n' '--- token permission tests ---'; nl -ba tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php | sed -n '1,180p'; printf '%s\\n' '--- test bootstrap/config ---'; nl -ba tests/Pest.php | sed -n '1,180p'; printf '%s\\n' '--- phpstan config ---'; if [ -f phpstan.neon ]; then sed -n '1,240p' phpstan.neon; fi" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- migration ordering ---
database/migrations/0001_01_01_000000_create_users_table.php
database/migrations/0001_01_01_000001_create_cache_table.php
database/migrations/0001_01_01_000002_create_jobs_table.php
database/migrations/2026_06_01_164859_create_permission_tables.php
database/migrations/2026_06_02_124830_create_activity_log_table.php
database/migrations/2026_06_07_000001_create_onboarding_system_tables.php
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php
database/migrations/2026_08_18_120000_create_personas_table.php
database/migrations/2026_09_02_120000_olvidar_los_testigos_de_recordarme.php
database/migrations/2026_09_06_204847_create_features_table.php
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php
database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php
database/migrations/2026_11_29_234934_create_casos_table.php
database/migrations/2026_11_30_000001_add_app_authentication_to_users_table.php
database/migrations/2026_12_01_131240_create_proyectos_table.php
database/migrations/2026_12_01_131630_create_entradas_table.php
database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php
--- relevant endpoint tests ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Models\HeadlessApiToken;
     6	use App\Models\OnboardingTour;
     7	use App\Models\User;
     8	use App\Services\HeadlessApi\FilamentResourceInspector;
     9	use App\Services\HeadlessApi\ObservadoresDeRebuild;
    10	use Database\Seeders\RolesSeeder;
    11	use Illuminate\Foundation\Testing\RefreshDatabase;
    12	use Illuminate\Http\Client\Request as HttpClientRequest;
    13	use Illuminate\Support\Facades\Http;
    14	use Illuminate\Support\Str;
    15	use Spatie\Permission\PermissionRegistrar;
    16	
    17	uses(RefreshDatabase::class);
    18	
    19	beforeEach(function (): void {
    20	    config()->set('headless.enabled', true);
    21	    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    22	    config()->set('headless.vpn_cidrs', ['100.64.0.0/10', '127.0.0.1/32']);
    23	    config()->set('headless.writable_resources', []);
    24	    config()->set('headless.publication_filters', []);
    25	    config()->set('headless.allowed_resources', ['onboarding-tours']);
    26	});
    27	
    28	it('expone automáticamente en /api/v1/schema los recursos de Filament y sus static_paths excluyendo recursos sensibles', function (): void {
    29	    OnboardingTour::query()->create([
    30	        'name' => 'Recorrido Vecinal',
    31	        'system' => 'portal-vecinal',
    32	        'role' => 'vecino',
    33	        'surface' => 'app',
    34	        'active' => true,
    35	    ]);
    36	
    37	    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
    38	
    39	    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
    40	        ->withToken($issued['plainTextToken'])
    41	        ->getJson('/api/v1/schema')
    42	        ->assertOk();
    43	
    44	    $resources = $response->json('resources');
    45	
    46	    expect($resources)->toBeArray();
    47	    $slugs = collect($resources)->pluck('slug')->all();
    48	    expect($slugs)->toContain('onboarding-tours')
    49	        ->not->toContain('usuarios')
    50	        ->not->toContain('users')
    51	        ->not->toContain('auditoria')
    52	        ->not->toContain('headless-api-tokens');
    53	
    54	    $onboarding = collect($resources)->firstWhere('slug', 'onboarding-tours');
    55	    expect($onboarding)->toBeArray()
    56	        ->and($onboarding['slug_key'])->toBe('system')
    57	        ->and($onboarding['static_paths'])->toContain('portal-vecinal')
    58	        ->and($onboarding['fields'])->toContain('name', 'system', 'role');
    59	});
    60	
    61	it('publica el contrato OpenAPI versionado y protegido en la misma superficie headless', function (): void {
    62	    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
    63	
    64	    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
    65	        ->withToken($issued['plainTextToken'])
    66	        ->getJson('/api/v1/openapi.json')
    67	        ->assertOk()
    68	        ->assertHeader('Content-Type', 'application/vnd.oai.openapi+json;version=3.1');
    69	
    70	    expect($response->json('openapi'))->toBe('3.1.0')
    71	        ->and($response->json('info.version'))->toBe('1.0.0')
    72	        ->and($response->json('x-hefesto.apiVersion'))->toBe('v1')
    73	        ->and($response->json('paths./schema.get.operationId'))->toBe('getHeadlessSchema')
    74	        ->and($response->json('paths./resources/{resource}/{slugOrId}.patch.operationId'))->toBe('patchResource')
    75	        ->and($response->json('paths./webhooks/cms.post.operationId'))->toBe('receiveCmsRebuildWebhook')
    76	        ->and($response->json('components.parameters.Filter.name'))->toBe('filter')
    77	        ->and($response->json('components.parameters.Page.name'))->toBe('page');
    78	
    79	    $document = json_decode((string) file_get_contents(base_path('schemas/openapi/headless-v1.json')), true);
    80	    expect($document)->toBeArray()
    81	        ->and($document['paths']['/schema']['get']['operationId'])->toBe('getHeadlessSchema')
    82	        ->and($document['paths']['/webhooks/cms']['post']['operationId'])->toBe('receiveCmsRebuildWebhook');
    83	});
    84	
    85	it('permite consultar listado y detalle por slug o id desde una IP de VPN Tailscale con token read:ssg', function (): void {
    86	    $tour = OnboardingTour::query()->create([
    87	        'name' => 'Atención Ciudadana',
    88	        'system' => 'atencion-ciudadana',
    89	        'role' => 'operador',
    90	        'surface' => 'panel',
    91	        'active' => true,
    92	    ]);
    93	
    94	    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
    95	
    96	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
    97	        ->withToken($issued['plainTextToken'])
    98	        ->getJson('/api/v1/resources/onboarding-tours')
    99	        ->assertOk()
   100	        ->assertJsonPath('resource', 'onboarding-tours')
   101	        ->assertJsonPath('total', 1)
   102	        ->assertJsonPath('data.0.system', 'atencion-ciudadana');
   103	
   104	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
   105	        ->withToken($issued['plainTextToken'])
   106	        ->getJson('/api/v1/resources/onboarding-tours?filter[system]=atencion-ciudadana')
   107	        ->assertOk()
   108	        ->assertJsonPath('total', 1)
   109	        ->assertJsonPath('data.0.system', 'atencion-ciudadana');
   110	
   111	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
   112	        ->withToken($issued['plainTextToken'])
   113	        ->getJson('/api/v1/resources/onboarding-tours/atencion-ciudadana')
   114	        ->assertOk()
   115	        ->assertJsonPath('data.name', 'Atención Ciudadana');
   116	
   117	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
   118	        ->withToken($issued['plainTextToken'])
   119	        ->getJson('/api/v1/resources/onboarding-tours/'.$tour->id)
   120	        ->assertOk()
   121	        ->assertJsonPath('data.id', $tour->id);
   122	});
   123	
   124	it('pagina listados completos y expone metadatos de paginación para Astro', function (): void {
   125	    foreach (range(1, 205) as $number) {
   126	        OnboardingTour::query()->create([
   127	            'name' => "Tour {$number}",
   128	            'system' => "tour-{$number}",
   129	            'role' => 'operador',
   130	            'surface' => 'panel',
   131	            'active' => true,
   132	        ]);
   133	    }
   134	
   135	    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
   136	
   137	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
   138	        ->withToken($issued['plainTextToken'])
   139	        ->getJson('/api/v1/resources/onboarding-tours?limit=200&page=1')
   140	        ->assertOk()
   141	        ->assertJsonPath('total', 205)
   142	        ->assertJsonPath('page', 1)
   143	        ->assertJsonPath('per_page', 200)
   144	        ->assertJsonPath('last_page', 2)
   145	        ->assertJsonCount(200, 'data');
   146	
   147	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
   148	        ->withToken($issued['plainTextToken'])
   149	        ->getJson('/api/v1/resources/onboarding-tours?limit=200&page=2')
   150	        ->assertOk()
   151	        ->assertJsonPath('page', 2)
   152	        ->assertJsonCount(5, 'data');
   153	});
   154	
   155	it('bloquea peticiones desde internet pública sin túnel y permite el paso con Cloudflare Access Service Token', function (): void {
   156	    $issued = HeadlessApiToken::issue('cf-pages-ssg', ['read:ssg']);
   157	
   158	    $cfClientId = 'cf-id-'.Str::random(12);
   159	    $cfClientSecret = 'cf-sec-'.Str::random(24);
   160	
   161	    config()->set('headless.cloudflare_access_client_id', $cfClientId);
   162	    config()->set('headless.cloudflare_access_client_secret', $cfClientSecret);
   163	
   164	    // Desde IP pública sin cabeceras de túnel -> 403 network_restricted
   165	    $this->withServerVariables(['REMOTE_ADDR' => '200.28.14.10'])
   166	        ->withToken($issued['plainTextToken'])
   167	        ->getJson('/api/v1/schema')
   168	        ->assertForbidden()
   169	        ->assertJsonPath('error', 'network_restricted');
   170	
   171	    // Desde IP pública pero atravesando Cloudflare Tunnel autenticado -> 200 OK
   172	    $this->withServerVariables(['REMOTE_ADDR' => '200.28.14.10'])
   173	        ->withHeaders([
   174	            'CF-Access-Client-Id' => $cfClientId,
   175	            'CF-Access-Client-Secret' => $cfClientSecret,
   176	        ])
   177	        ->withToken($issued['plainTextToken'])
   178	        ->getJson('/api/v1/schema')
   179	        ->assertOk()
   180	        ->assertJsonPath('version', '1.0');
   181	});
   182	
   183	it('exige el scope write:cms para mutaciones y permite CRUD completo cuando el token lo posee', function (): void {
   184	    config()->set('headless.writable_resources', ['onboarding-tours']);
   185	
   186	    $readOnly = HeadlessApiToken::issue('lector-ssg', ['read:ssg']);
   187	    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
   188	
   189	    // Con solo read:ssg no puede crear
   190	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
   191	        ->withToken($readOnly['plainTextToken'])
   192	        ->postJson('/api/v1/resources/onboarding-tours', [
   193	            'name' => 'Intento sin permiso',
   194	            'system' => 'bloqueado',
   195	            'role' => 'operador',
   196	            'surface' => 'panel',
   197	            'active' => true,
   198	        ])
   199	        ->assertForbidden()
   200	        ->assertJsonPath('error', 'insufficient_scope');
   201	
   202	    // Con write:cms crea, actualiza y elimina
   203	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
   204	        ->withToken($writer['plainTextToken'])
   205	        ->postJson('/api/v1/resources/onboarding-tours', [
   206	            'name' => 'Tour Creado por API',
   207	            'system' => 'tour-api',
   208	            'role' => 'operador',
   209	            'surface' => 'panel',
   210	            'active' => true,
   211	        ])
   212	        ->assertCreated()
   213	        ->assertJsonPath('data.system', 'tour-api');
   214	
   215	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
   216	        ->withToken($writer['plainTextToken'])
   217	        ->patchJson('/api/v1/resources/onboarding-tours/tour-api', [
   218	            'name' => 'Tour Actualizado por API',
   219	        ])
   220	        ->assertOk()
   221	        ->assertJsonPath('data.name', 'Tour Actualizado por API');
   222	
   223	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
   224	        ->withToken($writer['plainTextToken'])
   225	        ->deleteJson('/api/v1/resources/onboarding-tours/tour-api')
   226	        ->assertOk()
   227	        ->assertJsonPath('deleted', true);
   228	});
   229	
   230	it('no permite escribir recursos descubiertos automáticamente sin allowlist explícita', function (): void {
   231	    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
   232	
   233	    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
   234	        ->withToken($writer['plainTextToken'])
   235	        ->postJson('/api/v1/resources/onboarding-tours', [
   236	            'name' => 'No debe crearse',
   237	            'system' => 'no-autorizado',
   238	            'role' => 'operador',
   239	            'surface' => 'panel',
   240	            'active' => true,
   241	        ])
   242	        ->assertForbidden()
   243	        ->assertJsonPath('error', 'resource_write_forbidden');
   244	
   245	    expect(OnboardingTour::query()->where('system', 'no-autorizado')->exists())->toBeFalse();
   246	});
   247	
   248	it('serializa fail-closed y no devuelve atributos no declarados por el descriptor', function (): void {
   249	    $tour = OnboardingTour::query()->create([
   250	        'name' => 'Tour público',
   251	        'system' => 'tour-publico',
   252	        'role' => 'vecino',
   253	        'surface' => 'app',
   254	        'active' => true,
   255	    ]);
   256	    $tour->setAttribute('internal_secret', 'no-debe-salir');
   257	
   258	    $inspector = app(FilamentResourceInspector::class);
   259	    $descriptor = $inspector->findResource('onboarding-tours');
   260	    if ($descriptor === null) {
   261	        throw new RuntimeException('onboarding-tours debe estar expuesto para esta prueba.');
   262	    }
   263	    $serialized = $inspector->serializeRecord($tour, $descriptor);
   264	
   265	    expect($serialized['attributes'])->not->toHaveKey('internal_secret');
   266	});
   267	
   268	it('filtra borradores cuando el recurso declara su columna de publicación', function (): void {
   269	    OnboardingTour::query()->create([
   270	        'name' => 'Publicado',
--- boundary tests ---
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Models\HeadlessApiToken;
     6	use App\Support\Security\TrustedNetwork;
     7	use Illuminate\Foundation\Testing\RefreshDatabase;
     8	
     9	uses(RefreshDatabase::class);
    10	
    11	it('rechaza por defecto los CIDRs demasiado amplios y conserva Tailscale', function (): void {
    12	    expect(TrustedNetwork::isSafeCidr('0.0.0.0/0'))->toBeFalse()
    13	        ->and(TrustedNetwork::isSafeCidr('10.0.0.0/8'))->toBeFalse()
    14	        ->and(TrustedNetwork::isSafeCidr('192.168.0.0/16'))->toBeFalse()
    15	        ->and(TrustedNetwork::isSafeCidr('100.64.0.0/10'))->toBeTrue()
    16	        ->and(TrustedNetwork::isSafeCidr('fd7a:115c:a1e0::/48'))->toBeTrue()
    17	        ->and(TrustedNetwork::isSafeCidr('100.64.10.0/24'))->toBeTrue();
    18	});
    19	
    20	it('no permite usar 0/0 como atajo para cruzar la frontera API', function (): void {
    21	    config()->set('headless.enabled', true);
    22	    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    23	    config()->set('headless.vpn_cidrs', ['0.0.0.0/0']);
    24	    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
    25	
    26	    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
    27	        ->withToken($issued['plainTextToken'])
    28	        ->getJson('/api/v1/schema')
    29	        ->assertForbidden()
    30	        ->assertJsonPath('error', 'network_restricted');
    31	});
    32	
    33	it('mantiene admin cerrado si la configuración queda ausente o nula', function (): void {
    34	    config()->set('headless.vpn_only_admin', null);
    35	    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
    36	
    37	    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
    38	        ->get('/admin/login')
    39	        ->assertForbidden();
    40	});
    41	
    42	it('mantiene API cerrada si la configuración de red queda ausente o nula', function (): void {
    43	    config()->set('headless.enabled', true);
    44	    config()->set('headless.require_tunnel_or_vpn_for_api', null);
    45	    config()->set('headless.vpn_cidrs', []);
    46	    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
    47	
    48	    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
    49	        ->withToken($issued['plainTextToken'])
    50	        ->getJson('/api/v1/schema')
    51	        ->assertForbidden()
    52	        ->assertJsonPath('error', 'network_restricted');
    53	});
--- token permission tests ---
     1	<?php
     2	
     3	use App\Filament\Resources\HeadlessApiTokenResource;
     4	use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
     5	use App\Models\HeadlessApiToken;
     6	use App\Models\User;
     7	use Database\Seeders\RolesSeeder;
     8	use Filament\Actions\Testing\TestAction;
     9	use Illuminate\Foundation\Testing\RefreshDatabase;
    10	use Illuminate\Support\Facades\Artisan;
    11	use Livewire\Livewire;
    12	use Spatie\Activitylog\Models\Activity;
    13	use Spatie\Permission\Models\Permission;
    14	use Spatie\Permission\PermissionRegistrar;
    15	
    16	/**
    17	 * Auditoría 2026-12-01, B1: ver, emitir y revocar tokens de la Headless API exigía solo
    18	 * `view_any_user`. Un rol de consulta emitía un token `write:cms` sin caducidad o revocaba
    19	 * el del build del front, sin dejar rastro.
    20	 * Modelo: tests/Feature/Contenido/CasoResourceTest.php y tests/Feature/RespaldosTest.php.
    21	 */
    22	uses(RefreshDatabase::class);
    23	
    24	beforeEach(function () {
    25	    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    26	    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    27	    app(PermissionRegistrar::class)->forgetCachedPermissions();
    28	    session(['auth.two_factor_verified' => true]);
    29	});
    30	
    31	/** @param list<string> $permisos */
    32	function usuarioDeTokensCon(array $permisos): User
    33	{
    34	    $usuario = User::factory()->create();
    35	    foreach (['access_panel_admin', ...$permisos] as $permiso) {
    36	        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    37	    }
    38	
    39	    return conAppDeAutenticacion($usuario);
    40	}
    41	
    42	function administradorDeTokens(): User
    43	{
    44	    $usuario = User::factory()->create();
    45	    $usuario->assignRole('administrator');
    46	
    47	    return conAppDeAutenticacion($usuario);
    48	}
    49	
    50	it('quien solo puede ver usuarios no entra a la pantalla de tokens (403) ni la ve en el menú', function () {
    51	    $this->actingAs(usuarioDeTokensCon(['view_any_user']));
    52	
    53	    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertForbidden();
    54	    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
    55	    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
    56	
    57	    expect(HeadlessApiToken::count())->toBe(0);
    58	});
    59	
    60	it('el administrador entra, emite un token y queda registrado quién lo emitió, sin el secreto', function () {
    61	    $admin = administradorDeTokens();
    62	    $this->actingAs($admin);
    63	
    64	    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertOk();
    65	
    66	    Livewire::test(ListHeadlessApiTokens::class)
    67	        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
    68	        ->assertHasNoErrors();
    69	
    70	    $token = HeadlessApiToken::sole();
    71	    expect($token->name)->toBe('astro-build')
    72	        ->and($token->abilities)->toBe(['read:ssg'])
    73	        ->and($token->isValid())->toBeTrue();
    74	
    75	    $registro = Activity::query()->where('description', 'emisión de token headless')->latest('id')->first();
    76	    expect($registro)->not->toBeNull();
    77	    expect($registro->causer?->is($admin))->toBeTrue('el registro no dice quién emitió el token');
    78	    expect($registro->subject?->is($token))->toBeTrue('el registro no apunta al token emitido');
    79	    expect($registro->properties->keys()->sort()->values()->all())->toBe(['nombre', 'permisos', 'prefijo']);
    80	    expect($registro->properties['prefijo'])->toBe($token->token_prefix);
    81	    expect(json_encode($registro->properties))->not->toContain($token->token_hash);
    82	});
    83	
    84	it('sin el permiso no se revoca el token que emitió otro; con el permiso sí, aunque no lo haya emitido', function () {
    85	    // Un administrador emite el token que usa el build del front.
    86	    $emisor = administradorDeTokens();
    87	    $this->actingAs($emisor);
    88	    Livewire::test(ListHeadlessApiTokens::class)
    89	        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
    90	    $token = HeadlessApiToken::sole();
    91	
    92	    // Quien solo lee usuarios no llega a la acción de revocar.
    93	    $this->actingAs(usuarioDeTokensCon(['view_any_user']));
    94	    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
    95	    expect($token->fresh()?->revoked_at)->toBeNull();
    96	
    97	    // Otro usuario, sin el rol administrator pero con el permiso propio, sí lo revoca.
    98	    $revocador = usuarioDeTokensCon(['manage_headless_api_token']);
    99	    $this->actingAs($revocador);
   100	    Livewire::test(ListHeadlessApiTokens::class)
   101	        ->callAction(TestAction::make('revoke')->table($token));
   102	
   103	    expect($token->fresh()?->revoked_at)->not->toBeNull()
   104	        ->and($token->fresh()?->isValid())->toBeFalse();
   105	
   106	    $registro = Activity::query()->where('description', 'revocación de token headless')->latest('id')->first();
   107	    expect($registro)->not->toBeNull();
   108	    expect($registro->causer?->is($revocador))->toBeTrue('el registro no dice quién revocó el token');
   109	    expect($registro->subject?->is($token))->toBeTrue();
   110	    expect($registro->properties->keys()->all())->toBe(['prefijo']);
   111	});
   112	
   113	it('la acción de emitir no se ejecuta aunque alguien llame al componente sin el permiso', function () {
   114	    // Defensa en profundidad: aunque la pantalla ya da 403, la acción misma está autorizada.
   115	    $sinPermiso = usuarioDeTokensCon(['view_any_user']);
   116	    $this->actingAs($sinPermiso);
   117	
   118	    expect($sinPermiso->can(HeadlessApiTokenResource::PERMISO))->toBeFalse()
   119	        ->and(HeadlessApiTokenResource::puedeGestionar())->toBeFalse();
   120	
   121	    $this->actingAs(administradorDeTokens());
   122	    expect(HeadlessApiTokenResource::puedeGestionar())->toBeTrue();
   123	    Livewire::test(ListHeadlessApiTokens::class)
   124	        ->assertActionVisible('issueToken')
   125	        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
   126	});
--- test bootstrap/config ---
     1	<?php
     2	
     3	use App\Models\User;
     4	use Filament\Auth\MultiFactor\App\AppAuthentication;
     5	use Tests\TestCase;
     6	
     7	/*
     8	|--------------------------------------------------------------------------
     9	| Test Case
    10	|--------------------------------------------------------------------------
    11	|
    12	| The closure you provide to your test functions is always bound to a specific PHPUnit test
    13	| case class. By default, that class is "PHPUnit\Framework\TestCase". Of course, you may
    14	| need to change it using the "pest()" function to bind a different classes or traits.
    15	|
    16	*/
    17	
    18	pest()->extend(TestCase::class)
    19	 // ->use(Illuminate\Foundation\Testing\RefreshDatabase::class)
    20	    ->in('Feature', 'Generador');
    21	
    22	/*
    23	|--------------------------------------------------------------------------
    24	| Expectations
    25	|--------------------------------------------------------------------------
    26	|
    27	| When you're writing tests, you often need to check that values meet certain conditions. The
    28	| "expect()" function gives you access to a set of "expectations" methods that you can use
    29	| to assert different things. Of course, you may extend the Expectation API at any time.
    30	|
    31	*/
    32	
    33	expect()->extend('toBeOne', function () {
    34	    return $this->toBe(1);
    35	});
    36	
    37	/*
    38	|--------------------------------------------------------------------------
    39	| Functions
    40	|--------------------------------------------------------------------------
    41	|
    42	| While Pest is very powerful out-of-the-box, you may have some testing code specific to your
    43	| project that you don't want to repeat in every file. Here you can also expose helpers as
    44	| global functions to help you to reduce the number of lines of code in your test files.
    45	|
    46	*/
    47	
    48	function something()
    49	{
    50	    // ..
    51	}
    52	
    53	/**
    54	 * ¿Se omite un test que ejecuta una herramienta del host (git, bash, make, node)?
    55	 * - $falta === null: no falta nada, el test corre (false).
    56	 * - Falta y NO es CI: se omite (true); el motivo lo pone el ->skip() que llama.
    57	 * - Falta y es CI: lanza RuntimeException. En CI una omisión escondería un hook roto.
    58	 * $enCi null = lo decide la variable de entorno CI (filter_var(getenv('CI'), FILTER_VALIDATE_BOOLEAN)).
    59	 */
    60	function seOmitePorHerramientaAusente(?string $falta, ?bool $enCi = null): bool
    61	{
    62	    if ($falta === null) {
    63	        return false;
    64	    }
    65	
    66	    $enCi ??= (bool) filter_var(getenv('CI'), FILTER_VALIDATE_BOOLEAN);
    67	
    68	    if ($enCi) {
    69	        throw new RuntimeException("En CI falta «{$falta}»: este test no se omite, porque una omisión dejaría sin probar lo que vigila.");
    70	    }
    71	
    72	    return true;
    73	}
    74	
    75	/**
    76	 * Da al usuario un secreto de app de autenticación (TOTP).
    77	 *
    78	 * El panel exige TOTP a quien entra: sin un proveedor activo, Filament manda a
    79	 * configurarlo antes de mostrar nada. Las pruebas que solo quieren ver el panel
    80	 * (no el flujo de configuración) usan esto.
    81	 */
    82	function conAppDeAutenticacion(User $usuario): User
    83	{
    84	    $usuario->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    85	
    86	    return $usuario;
    87	}
--- phpstan config ---
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: 8

    # Qué se analiza y qué NO. Ver docs/FRONTEND-INERTIA-REACT.md §11.
    #
    # - `app`: el árbol Laravel del scaffold. Es lo que hereda cada proyecto.
    # - `tools`: los aplicadores del generador (`usar-paquete-compartido.php`,
    #   `aplicar-frontend-inertia-react.php`). Son PHP suelto sin framework
    #   detrás, así que se analizan sin depender de nada instalado. Estaban
    #   fuera de la cobertura y son justamente el código que reescribe archivos
    #   ajenos: un error ahí rompe la generación de un proyecto entero.
    #
    # Fuera de la cobertura, y sabido:
    # - `HandleInertiaRequests.php`: ver `excludePaths` más abajo.
    # - `tests/`: la suite del scaffold.
    paths:
        - app
        - tools


    ignoreErrors:
        # El runtime PHP del arnés de paridad carga `hefesto/php` desde
        # `packages/hefesto-php/vendor/autoload.php` en tiempo de ejecución. La
        # app raíz NO depende de ese paquete a propósito (ver
        # `PaqueteDelNucleoNoViajaTest`: el composer.json viaja y `packages/`
        # no), así que PHPStan no ve sus clases. El silencio se acota a
        # `Hefesto\Declarativo\*` y a este archivo; lo que hace lo cobra
        # `tools/motor-declarativo/test/paridad.test.mjs`.
        -
            identifier: class.notFound
            message: '#Hefesto\\Declarativo\\#'
            path: tools/motor-declarativo/runtime-php.php
        -
            # Un `isset()` defensivo sobre un mapa literal declarado en el mismo
            # archivo: PHPStan tiene razón en que la clave siempre existe, pero
            # la guarda protege de que alguien edite el mapa y no la lista. El
            # archivo es del aplicador del paquete compartido, no de esta rama.
            identifier: isset.offset
            path: tools/usar-paquete-compartido.php

exec
/bin/bash -lc "printf '%s\\n' '--- JSON query conventions ---'; rg -n \"whereJsonContains|jsonb|JSON_CONTAINS|json\\(\" app database tests | sed -n '1,240p'; printf '%s\\n' '--- CI/test commands ---'; rg -n -C 3 \"php artisan test|pest|fail-on-skipped|Postgres|postgres|verificar.sh|red-team-fuzzer|universal-pattern\" .github tools bin composer.json package.json 2>/dev/null | sed -n '1,360p'; printf '%s\\n' '--- all plan file refs and current existence ---'; command grep -oE '[A-Za-z0-9_./-]+\\.php(:[0-9]+(-[0-9]+)?)?' .superpowers/minimax/tokens-habilidades-cerradas-r4/plan.md | sort -u | while read -r f; do p="'${f%%:*}; if [ -e "$p" ]; then printf '"'EXISTS %s\\n' \""'$f"; else printf '"'MISSING %s\\n' \""'$f"; fi; done' in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- JSON query conventions ---
database/migrations/2026_06_02_124830_create_activity_log_table.php:18:            $table->json('properties')->nullable();
tests/Feature/HeadlessListaPermitidaTest.php:52:        ->json('resources');
tests/Feature/ObservabilidadTest.php:63:    expect($response->json('checks.database.detail'))->toBeNull();
tests/Feature/HeadlessApiAutoEndpointsTest.php:44:    $resources = $response->json('resources');
tests/Feature/HeadlessApiAutoEndpointsTest.php:70:    expect($response->json('openapi'))->toBe('3.1.0')
tests/Feature/HeadlessApiAutoEndpointsTest.php:71:        ->and($response->json('info.version'))->toBe('1.0.0')
tests/Feature/HeadlessApiAutoEndpointsTest.php:72:        ->and($response->json('x-hefesto.apiVersion'))->toBe('v1')
tests/Feature/HeadlessApiAutoEndpointsTest.php:73:        ->and($response->json('paths./schema.get.operationId'))->toBe('getHeadlessSchema')
tests/Feature/HeadlessApiAutoEndpointsTest.php:74:        ->and($response->json('paths./resources/{resource}/{slugOrId}.patch.operationId'))->toBe('patchResource')
tests/Feature/HeadlessApiAutoEndpointsTest.php:75:        ->and($response->json('paths./webhooks/cms.post.operationId'))->toBe('receiveCmsRebuildWebhook')
tests/Feature/HeadlessApiAutoEndpointsTest.php:76:        ->and($response->json('components.parameters.Filter.name'))->toBe('filter')
tests/Feature/HeadlessApiAutoEndpointsTest.php:77:        ->and($response->json('components.parameters.Page.name'))->toBe('page');
tests/Feature/HeadlessApiAutoEndpointsTest.php:294:    expect($response->json('total'))->toBe(1)
tests/Feature/HeadlessApiAutoEndpointsTest.php:295:        ->and($response->json('data.0.system'))->toBe('publicado');
database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php:19:            $table->json('payload');
database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php:25:            $table->json('delivered_channels')->nullable();
tests/Feature/OnboardingXssTest.php:63:    $paso = $respuesta->json('steps.0');
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:21:            $table->json('abilities');
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:22:            $table->json('allowed_ips')->nullable();
database/migrations/2026_11_29_234934_create_casos_table.php:19:            $table->json('titulo');
database/migrations/2026_11_29_234934_create_casos_table.php:20:            $table->json('resumen')->nullable();
database/migrations/2026_11_29_234934_create_casos_table.php:21:            $table->json('cuerpo');
database/migrations/2026_11_29_234934_create_casos_table.php:22:            $table->json('stack');
app/Support/Geocoder.php:162:        foreach ((array) $respuesta->json('features') as $f) {
app/Support/Geocoder.php:277:        $primero = $respuesta->json()[0] ?? null;
database/migrations/2026_12_01_131630_create_entradas_table.php:17:            $table->json('titulo');
database/migrations/2026_12_01_131630_create_entradas_table.php:18:            $table->json('resumen')->nullable();
database/migrations/2026_12_01_131630_create_entradas_table.php:19:            $table->json('cuerpo');
database/migrations/2026_12_01_131630_create_entradas_table.php:20:            $table->json('etiquetas');
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:74:            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:83:            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:90:            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:101:            return response()->json([
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:121:        return response()->json([
database/migrations/2026_12_01_131240_create_proyectos_table.php:17:            $table->json('nombre');
database/migrations/2026_12_01_131240_create_proyectos_table.php:18:            $table->json('resumen')->nullable();
database/migrations/2026_12_01_131240_create_proyectos_table.php:19:            $table->json('cuerpo')->nullable();
database/migrations/2026_12_01_131240_create_proyectos_table.php:20:            $table->json('stack');
database/migrations/2026_12_01_131240_create_proyectos_table.php:21:            $table->json('enlaces');
app/Console/Commands/RebuildOutboxCommand.php:67:            $this->line($this->json($datos));
app/Console/Commands/RebuildOutboxCommand.php:117:            $this->line($this->json($datos));
app/Console/Commands/RebuildOutboxCommand.php:136:            $this->line($this->json([
app/Console/Commands/RebuildOutboxCommand.php:163:                $this->line($this->json([
app/Console/Commands/RebuildOutboxCommand.php:186:            $this->line($this->json($datos));
app/Console/Commands/RebuildOutboxCommand.php:228:            $this->line($this->json(['action' => 'error', 'message' => $mensaje]));
app/Console/Commands/RebuildOutboxCommand.php:241:    private function json(array $datos): string
app/Services/PersonaResolver/ApiPersonaResolver.php:26:        return PersonaDTO::fromArray($resp->throw()->json());
app/Services/Contenido/ExportadorDeInstantanea.php:29:        $contenido = $this->json([
app/Services/Contenido/ExportadorDeInstantanea.php:38:        $manifiesto = $this->json([
app/Services/Contenido/ExportadorDeInstantanea.php:44:        $actual = $this->json([
app/Services/Contenido/ExportadorDeInstantanea.php:97:    private function json(array $datos): string
app/Http/Controllers/OnboardingController.php:61:            return response()->json(['tour' => null]);
app/Http/Controllers/OnboardingController.php:70:        return response()->json([
app/Http/Controllers/OnboardingController.php:114:        return response()->json(['ok' => true]);
app/Http/Controllers/OnboardingController.php:141:        return response()->json(['ok' => true]);
app/Http/Controllers/ObservabilityController.php:22:        return $this->json([
app/Http/Controllers/ObservabilityController.php:66:        return $this->json($payload, $ready ? 200 : 503);
app/Http/Controllers/ObservabilityController.php:72:        return $this->json(['status' => 'ok']);
app/Http/Controllers/ObservabilityController.php:80:        return $this->json(['status' => $listo ? 'ok' : 'failed'], $listo ? 200 : 503);
app/Http/Controllers/ObservabilityController.php:190:    private function json(array $payload, int $status = 200): JsonResponse
app/Http/Controllers/ObservabilityController.php:192:        return response()->json($payload, $status, [
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:24:            return response()->json(['error' => 'rebuild_disabled'], 404);
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:30:            return response()->json(['error' => $verification['error']], 401);
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:34:        $payload = $request->json()->all();
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:42:            return response()->json(['error' => 'invalid_payload', 'messages' => $validation->errors()->toArray()], 422);
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php:55:        return response()->json($result, $result['duplicate'] ? 200 : 202);
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:80:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:99:            return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:108:            return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:114:        return response()->json($document)
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:160:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:189:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:221:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:253:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:282:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:328:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:336:        return response()->json([
app/Http/Controllers/Api/V1/AutoFilamentApiController.php:366:        return response()->json([
--- CI/test commands ---
composer.json-40-        "laravel/sail": "^1.26",
composer.json-41-        "mockery/mockery": "^1.6",
composer.json-42-        "nunomaduro/collision": "^8.1",
composer.json:43:        "pestphp/pest": "^4.7",
composer.json:44:        "pestphp/pest-plugin-livewire": "^4.1",
composer.json-45-        "phpunit/phpunit": "^12.0"
composer.json-46-    },
composer.json-47-    "autoload": {
--
composer.json-84-        "preferred-install": "dist",
composer.json-85-        "sort-packages": true,
composer.json-86-        "allow-plugins": {
composer.json:87:            "pestphp/pest-plugin": true,
composer.json-88-            "php-http/discovery": true
composer.json-89-        },
composer.json-90-        "policy": {
--
tools/parametrizar-identidad.php-82- */
tools/parametrizar-identidad.php-83-$reemplazosGlobales = [
tools/parametrizar-identidad.php-84-    "mariadb_{$prefijo}_data" => "mariadb_{$slug}_data",
tools/parametrizar-identidad.php:85:    "postgres_{$prefijo}_data" => "postgres_{$slug}_data",
tools/parametrizar-identidad.php-86-    "{$prefijo}_storage" => "{$slug}_storage",
tools/parametrizar-identidad.php-87-    "{$prefijo}-app-" => "{$slug}-app-",
tools/parametrizar-identidad.php-88-];
--
.github/workflows/ci.yml-32-    # uno en su base sistema_portabilidad_test. En el motor del proyecto esa
.github/workflows/ci.yml-33-    # base la crea el paso «Crear la base de portabilidad en MariaDB»: el
.github/workflows/ci.yml-34-    # servicio solo crea la de la suite. tools/aplicar-motor-db.php intercambia
.github/workflows/ci.yml:35:    # los motores en un proyecto generado con --db=postgres.
.github/workflows/ci.yml-36-    services:
.github/workflows/ci.yml-37-      mariadb:
.github/workflows/ci.yml-38-        image: mariadb:11
--
.github/workflows/ci.yml-46-        options: >-
.github/workflows/ci.yml-47-          --health-cmd="healthcheck.sh --connect --innodb_initialized"
.github/workflows/ci.yml-48-          --health-interval=10s --health-timeout=5s --health-retries=10
.github/workflows/ci.yml:49:      postgres:
.github/workflows/ci.yml:50:        image: postgres:17-alpine
.github/workflows/ci.yml-51-        env:
.github/workflows/ci.yml-52-          POSTGRES_DB: sistema_test
.github/workflows/ci.yml-53-          POSTGRES_USER: sistema
--
.github/workflows/ci.yml-171-              # shellcheck disable=SC2155
.github/workflows/ci.yml-172-              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
.github/workflows/ci.yml-173-          fi
.github/workflows/ci.yml:174:          php -d memory_limit=1G ./vendor/bin/pest
.github/workflows/ci.yml-175-
.github/workflows/ci.yml-176-      # hefesto/php nace dentro del scaffold (packages/hefesto-php) y su suite no
.github/workflows/ci.yml-177-      # está en los testsuite de phpunit.xml: sin estos pasos no la corre nadie.
--
.github/workflows/ci.yml-186-      - name: Pest del paquete hefesto/php
.github/workflows/ci.yml-187-        if: hashFiles('packages/hefesto-php/composer.json') != ''
.github/workflows/ci.yml-188-        working-directory: packages/hefesto-php
.github/workflows/ci.yml:189:        run: php -d memory_limit=1G vendor/bin/pest
.github/workflows/ci.yml-190-
.github/workflows/ci.yml-191-      - name: PHPStan del paquete hefesto/php (nivel 8)
.github/workflows/ci.yml-192-        if: hashFiles('packages/hefesto-php/composer.json') != ''
--
.github/workflows/ci.yml-237-    # lo contrario de lo que promete el comentario de ese paso.
.github/workflows/ci.yml-238-
.github/workflows/ci.yml-239-    services:
.github/workflows/ci.yml:240:      postgres:
.github/workflows/ci.yml:241:        image: postgres:17-alpine
.github/workflows/ci.yml-242-        env:
.github/workflows/ci.yml-243-          POSTGRES_DB: sistema_test
.github/workflows/ci.yml-244-          POSTGRES_USER: sistema
--
tools/aplicar-motor-db.php-4- * Cambia el motor de base de datos de un proyecto recién generado de MariaDB
tools/aplicar-motor-db.php-5- * (lo que trae el árbol base) a PostgreSQL.
tools/aplicar-motor-db.php-6- *
tools/aplicar-motor-db.php:7: * Lo llama el preset `completo` con `scaffold new … --db=postgres`, después de
tools/aplicar-motor-db.php-8- * fijar identidad Docker y puertos. Cada reemplazo va anclado a un texto que
tools/aplicar-motor-db.php-9- * TIENE que existir: si el scaffold cambia de forma y un ancla desaparece, la
tools/aplicar-motor-db.php-10- * herramienta muere diciendo cuál, en vez de entregar un compose a medias que
--
tools/aplicar-motor-db.php-19- *     `db` endurecido (usuario 70:70, raíz de solo lectura, secreto por archivo).
tools/aplicar-motor-db.php-20- *   - .github/workflows/ci.yml: la suite corre contra PostgreSQL y la
tools/aplicar-motor-db.php-21- *     portabilidad (MigracionesPortablesTest) contra MariaDB.
tools/aplicar-motor-db.php:22: *   - docker/mariadb-init → docker/postgres-init (bases _test).
tools/aplicar-motor-db.php-23- *   - .env y .env.example: DB_CONNECTION y DB_PORT (sólo esas dos claves).
tools/aplicar-motor-db.php-24- *   - tools/dev/test-aislado.sh: el contenedor y el cliente de la base.
tools/aplicar-motor-db.php-25- *
tools/aplicar-motor-db.php:26: * Uso: php tools/aplicar-motor-db.php <destino> <mariadb|postgres>
tools/aplicar-motor-db.php-27- */
tools/aplicar-motor-db.php-28-function morir(string $mensaje): never
tools/aplicar-motor-db.php-29-{
--
tools/aplicar-motor-db.php-37-if ($dest === '' || ! is_file($dest.'/docker-compose.yml')) {
tools/aplicar-motor-db.php-38-    morir("Destino inválido (no tiene docker-compose.yml): {$dest}");
tools/aplicar-motor-db.php-39-}
tools/aplicar-motor-db.php:40:if (! in_array($motor, ['mariadb', 'postgres'], true)) {
tools/aplicar-motor-db.php:41:    morir("Motor desconocido: «{$motor}» (usa: mariadb, postgres)");
tools/aplicar-motor-db.php-42-}
tools/aplicar-motor-db.php-43-if ($motor === 'mariadb') {
tools/aplicar-motor-db.php-44-    echo "   motor: mariadb (el del árbol base, nada que cambiar)\n";
--
tools/aplicar-motor-db.php-101-
tools/aplicar-motor-db.php-102-$nuevoDb = <<<YAML
tools/aplicar-motor-db.php-103-  db:
tools/aplicar-motor-db.php:104:    container_name: {$prefijo}-app-postgres
tools/aplicar-motor-db.php-105-    mem_limit: 1g
tools/aplicar-motor-db.php-106-    mem_reservation: 400m
tools/aplicar-motor-db.php-107-    cpus: 1
tools/aplicar-motor-db.php-108-    restart: unless-stopped
tools/aplicar-motor-db.php:109:    image: postgres:17-alpine
tools/aplicar-motor-db.php-110-    environment:
tools/aplicar-motor-db.php-111-      POSTGRES_DB: sistema
tools/aplicar-motor-db.php-112-      POSTGRES_USER: sistema
--
tools/aplicar-motor-db.php-121-      # publica a la red del equipo. Los contenedores hablan por la red de compose.
tools/aplicar-motor-db.php-122-      - "127.0.0.1:{$puertoDb}:5432"
tools/aplicar-motor-db.php-123-    volumes:
tools/aplicar-motor-db.php:124:      - postgres_{$prefijo}_data:/var/lib/postgresql/data
tools/aplicar-motor-db.php-125-      # Bases sistema_test, sistema_cobertura_test, sistema_mutacion_test y
tools/aplicar-motor-db.php-126-      # sistema_portabilidad_test. PostgreSQL sólo corre estos scripts la
tools/aplicar-motor-db.php-127-      # PRIMERA vez que el directorio de datos está vacío: en un volumen ya
tools/aplicar-motor-db.php-128-      # inicializado hay que recrearlo (`docker compose down -v`).
tools/aplicar-motor-db.php:129:      - ./docker/postgres-init:/docker-entrypoint-initdb.d:ro
tools/aplicar-motor-db.php-130-    networks:
tools/aplicar-motor-db.php-131-
tools/aplicar-motor-db.php-132-YAML;
--
tools/aplicar-motor-db.php-142-    '      - DB_PORT=3306' => '      - DB_PORT=5432',
tools/aplicar-motor-db.php-143-], 2);
tools/aplicar-motor-db.php-144-$compose = reemplazarAnclado('docker-compose.yml', $compose, [
tools/aplicar-motor-db.php:145:    "  mariadb_{$prefijo}_data:\n    name: mariadb_{$prefijo}_data" => "  postgres_{$prefijo}_data:\n    name: postgres_{$prefijo}_data",
tools/aplicar-motor-db.php-146-]);
tools/aplicar-motor-db.php-147-file_put_contents($ruta, $compose);
tools/aplicar-motor-db.php-148-
--
tools/aplicar-motor-db.php-165-$prod = reemplazarBloque('docker-compose.prod.yml', $prod, '# BD-SERVICIO-INICIO', '# BD-SERVICIO-FIN', <<<'YAML'
tools/aplicar-motor-db.php-166-  # BD-SERVICIO-INICIO (PostgreSQL: lo escribió tools/aplicar-motor-db.php)
tools/aplicar-motor-db.php-167-  db:
tools/aplicar-motor-db.php:168:    image: postgres:17-alpine
tools/aplicar-motor-db.php-169-    # Nombre fijo: es el `contenedor` del dump que hace el host (respaldo.dumps
tools/aplicar-motor-db.php-170-    # de la isla, ver `scaffold provision`).
tools/aplicar-motor-db.php-171-    container_name: ${ISLA_SLUG}-db
--
tools/aplicar-motor-db.php-176-      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD sin definir}
tools/aplicar-motor-db.php-177-      # PGDATA en un subdirectorio: el punto de montaje puede traer lost+found
tools/aplicar-motor-db.php-178-      # u otros archivos y initdb se niega a usar un directorio no vacío.
tools/aplicar-motor-db.php:179:      PGDATA: /var/lib/postgresql/data/pgdata
tools/aplicar-motor-db.php-180-    volumes:
tools/aplicar-motor-db.php:181:      - ${ISLA_DATOS}/postgres:/var/lib/postgresql/data
tools/aplicar-motor-db.php-182-    healthcheck:
tools/aplicar-motor-db.php-183-      test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
tools/aplicar-motor-db.php-184-      interval: 10s
--
tools/aplicar-motor-db.php-197-// 2b) docker-compose.endurecido.yml (producción endurecida)
tools/aplicar-motor-db.php-198-// ---------------------------------------------------------------------------
tools/aplicar-motor-db.php-199-// Mismos marcadores que el de la isla. La imagen oficial alpine corre como
tools/aplicar-motor-db.php:200:// postgres (70:70) y escribe en /tmp y /run/postgresql además de su datadir
tools/aplicar-motor-db.php-201-// (comprobado con raíz de solo lectura y cap_drop ALL).
tools/aplicar-motor-db.php-202-$ruta = $dest.'/docker-compose.endurecido.yml';
tools/aplicar-motor-db.php-203-if (is_file($ruta)) {
--
tools/aplicar-motor-db.php-214-  # BD-SERVICIO-INICIO (PostgreSQL: lo escribió tools/aplicar-motor-db.php)
tools/aplicar-motor-db.php-215-  db:
tools/aplicar-motor-db.php-216-    <<: *endurecido
tools/aplicar-motor-db.php:217:    image: postgres:17-alpine@sha256:d3244e8ce3f165ee3c93d9c4a4b1d0fe48b3a89e2287b717fdcbbde92d405065
tools/aplicar-motor-db.php-218-    # Nombre fijo: es el `contenedor` del dump que hace el host (respaldo.dumps).
tools/aplicar-motor-db.php-219-    container_name: ${ISLA_SLUG}-db
tools/aplicar-motor-db.php:220:    # postgres de la imagen oficial alpine.
tools/aplicar-motor-db.php-221-    user: "70:70"
tools/aplicar-motor-db.php-222-    environment:
tools/aplicar-motor-db.php-223-      POSTGRES_DB: ${DB_DATABASE:-sistema}
--
tools/aplicar-motor-db.php-225-      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
tools/aplicar-motor-db.php-226-      # PGDATA en un subdirectorio: initdb se niega a usar un punto de montaje
tools/aplicar-motor-db.php-227-      # que no esté vacío.
tools/aplicar-motor-db.php:228:      PGDATA: /var/lib/postgresql/data/pgdata
tools/aplicar-motor-db.php-229-    secrets:
tools/aplicar-motor-db.php-230-      - source: db_db_password
tools/aplicar-motor-db.php-231-        target: db_password
tools/aplicar-motor-db.php-232-    tmpfs:
tools/aplicar-motor-db.php-233-      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=70,gid=70,mode=0700
tools/aplicar-motor-db.php-234-      # El socket de PostgreSQL.
tools/aplicar-motor-db.php:235:      - /run/postgresql:rw,noexec,nosuid,nodev,size=1m,uid=70,gid=70,mode=0755
tools/aplicar-motor-db.php-236-    volumes:
tools/aplicar-motor-db.php:237:      - ${ISLA_DATOS}/postgres:/var/lib/postgresql/data
tools/aplicar-motor-db.php-238-    networks:
tools/aplicar-motor-db.php-239-      - net-data-vault
tools/aplicar-motor-db.php-240-    healthcheck:
--
tools/aplicar-motor-db.php-267-    // Job de la suite: PostgreSQL pasa a ser la base de la suite y MariaDB la
tools/aplicar-motor-db.php-268-    // de portabilidad.
tools/aplicar-motor-db.php-269-    $ci = reemplazarAnclado('ci.yml', $ci, [
tools/aplicar-motor-db.php:270:        "          MARIADB_DATABASE: sistema_test\n          MARIADB_USER: sistema\n          MARIADB_PASSWORD: sistema_pass\n          MARIADB_ROOT_PASSWORD: root_pass\n        ports:\n          - 3306:3306\n        options: >-\n          --health-cmd=\"healthcheck.sh --connect --innodb_initialized\"\n          --health-interval=10s --health-timeout=5s --health-retries=10\n      postgres:" => "          MARIADB_DATABASE: sistema_portabilidad_test\n          MARIADB_USER: sistema\n          MARIADB_PASSWORD: sistema_pass\n          MARIADB_ROOT_PASSWORD: root_pass\n        ports:\n          - 3306:3306\n        options: >-\n          --health-cmd=\"healthcheck.sh --connect --innodb_initialized\"\n          --health-interval=10s --health-timeout=5s --health-retries=10\n      postgres:",
tools/aplicar-motor-db.php-271-        '          POSTGRES_DB: sistema_portabilidad_test' => '          POSTGRES_DB: sistema_test',
tools/aplicar-motor-db.php-272-        // El árbol base declara los dos motores; acá queda sólo MariaDB, que
tools/aplicar-motor-db.php-273-        // pasa a ser «el otro» y nace con su base de portabilidad ya creada
--
tools/aplicar-motor-db.php-282-    // El job E2E sólo tiene MariaDB: se cambia por PostgreSQL.
tools/aplicar-motor-db.php-283-    $e2e = "      mariadb:\n        image: mariadb:11\n        env:\n          MARIADB_DATABASE: sistema_test\n          MARIADB_USER: sistema\n          MARIADB_PASSWORD: sistema_pass\n          MARIADB_ROOT_PASSWORD: root_pass\n        ports:\n          - 3306:3306\n        options: >-\n          --health-cmd=\"healthcheck.sh --connect --innodb_initialized\"\n          --health-interval=10s --health-timeout=5s --health-retries=10\n      redis:";
tools/aplicar-motor-db.php-284-    $ci = reemplazarAnclado('ci.yml', $ci, [
tools/aplicar-motor-db.php:285:        $e2e => "      postgres:\n        image: postgres:17-alpine\n        env:\n          POSTGRES_DB: sistema_test\n          POSTGRES_USER: sistema\n          POSTGRES_PASSWORD: sistema_pass\n        ports:\n          - 5432:5432\n        options: >-\n          --health-cmd=\"pg_isready -U sistema\" --health-interval=10s\n          --health-timeout=5s --health-retries=10\n      redis:",
tools/aplicar-motor-db.php-286-    ]);
tools/aplicar-motor-db.php-287-    file_put_contents($ruta, $ci);
tools/aplicar-motor-db.php-288-}
--
tools/aplicar-motor-db.php-290-// ---------------------------------------------------------------------------
tools/aplicar-motor-db.php-291-// 4) Scripts de la base de pruebas
tools/aplicar-motor-db.php-292-// ---------------------------------------------------------------------------
tools/aplicar-motor-db.php:293:$plantilla = dirname(__DIR__).'/presets/completo/db/postgres/01-bd-de-pruebas.sql';
tools/aplicar-motor-db.php-294-if (! is_file($plantilla)) {
tools/aplicar-motor-db.php-295-    morir("Falta la plantilla {$plantilla}.");
tools/aplicar-motor-db.php-296-}
tools/aplicar-motor-db.php:297:@mkdir($dest.'/docker/postgres-init', 0o755, true);
tools/aplicar-motor-db.php:298:copy($plantilla, $dest.'/docker/postgres-init/01-bd-de-pruebas.sql');
tools/aplicar-motor-db.php-299-foreach (glob($dest.'/docker/mariadb-init/*') ?: [] as $viejo) {
tools/aplicar-motor-db.php-300-    unlink($viejo);
tools/aplicar-motor-db.php-301-}
--
tools/aplicar-motor-db.php-321-$ruta = $dest.'/tools/dev/test-aislado.sh';
tools/aplicar-motor-db.php-322-if (is_file($ruta)) {
tools/aplicar-motor-db.php-323-    $script = (string) file_get_contents($ruta);
tools/aplicar-motor-db.php:324:    $script = str_replace('MOTOR_DB="${TEST_AISLADO_MOTOR:-mariadb}"', 'MOTOR_DB="${TEST_AISLADO_MOTOR:-postgres}"', $script);
tools/aplicar-motor-db.php-325-    file_put_contents($ruta, $script);
tools/aplicar-motor-db.php-326-}
tools/aplicar-motor-db.php-327-
tools/aplicar-motor-db.php:328:echo "   motor: postgres (docker-compose.yml, docker-compose.prod.yml, docker-compose.endurecido.yml, ci.yml, docker/postgres-init, .env)\n";
--
tools/ci/probar-auth-composer.sh-191-    # generador en claro, porque viaja al proyecto generado.
tools/ci/probar-auth-composer.sh-192-    if (index(run_txt, m_scaffold " new") > 0 && index(run_txt, "inertia-react") > 0) flags = flags "S"
tools/ci/probar-auth-composer.sh-193-    # La suite Pest de la raíz: sondea los vcs privados con `composer show --all`.
tools/ci/probar-auth-composer.sh:194:    if (pest == 1 && index(run_txt, "./vendor/bin/pest") > 0) flags = flags "P"
tools/ci/probar-auth-composer.sh-195-    if (flags != "") printf "%d\t%s\t%s\t%s\n", paso_linea, flags, env_txt, run_txt
tools/ci/probar-auth-composer.sh-196-    paso_linea = 0
tools/ci/probar-auth-composer.sh-197-    run_txt = ""
--
tools/ci/probar-auth-composer.sh-267-
tools/ci/probar-auth-composer.sh-268-for w in "${workflows[@]}"; do
tools/ci/probar-auth-composer.sh-269-    # El Pest que importa es el de la raíz de ci.yml: el del paquete hefesto/php
tools/ci/probar-auth-composer.sh:270:    # va con «vendor/bin/pest» (sin «./») y no lo marca.
tools/ci/probar-auth-composer.sh-271-    if [[ "$w" == "ci.yml" ]]; then
tools/ci/probar-auth-composer.sh:272:        pest=1
tools/ci/probar-auth-composer.sh-273-    else
tools/ci/probar-auth-composer.sh:274:        pest=0
tools/ci/probar-auth-composer.sh-275-    fi
tools/ci/probar-auth-composer.sh-276-    while IFS=$'\t' read -r linea flags env run; do
tools/ci/probar-auth-composer.sh-277-        [[ -n "$linea" ]] || continue
--
tools/ci/probar-auth-composer.sh-287-        if [[ "$run" != *"$marca_export"* ]]; then
tools/ci/probar-auth-composer.sh-288-            fallar "${w}:${linea}: el paso que ${que} no arma su propio COMPOSER_AUTH («export COMPOSER_AUTH=…»)"
tools/ci/probar-auth-composer.sh-289-        fi
tools/ci/probar-auth-composer.sh:290:    done < <(awk -v pest="$pest" -v m_scaffold="$marca_scaffold" "$programa_pasos" "$raiz/.github/workflows/$w")
tools/ci/probar-auth-composer.sh-291-done
tools/ci/probar-auth-composer.sh-292-
tools/ci/probar-auth-composer.sh-293-if [[ "$fallos" -ne 0 ]]; then
--
tools/mcp-hefesto-context/test/diagnostics.test.mjs-10-const fake = mkdtempSync(join(tmpdir(), 'hefesto-mcp-diag-'));
tools/mcp-hefesto-context/test/diagnostics.test.mjs-11-after(() => rmSync(fake, { recursive: true, force: true }));
tools/mcp-hefesto-context/test/diagnostics.test.mjs-12-
tools/mcp-hefesto-context/test/diagnostics.test.mjs:13:test('extractFailures reconoce tsc, genérico (ruff/mypy), pest y la tabla de phpstan', () => {
tools/mcp-hefesto-context/test/diagnostics.test.mjs-14-  const text = [
tools/mcp-hefesto-context/test/diagnostics.test.mjs-15-    'resources/js/app.ts(3,5): error TS2322: Type string is not assignable',
tools/mcp-hefesto-context/test/diagnostics.test.mjs-16-    'data-py/src/x.py:10:1: F401 unused import',
--
tools/mcp-hefesto-context/test/diagnostics.test.mjs-56-});
tools/mcp-hefesto-context/test/diagnostics.test.mjs-57-
tools/mcp-hefesto-context/test/diagnostics.test.mjs-58-test('summarize: ok sin fallos y tope de 50', () => {
tools/mcp-hefesto-context/test/diagnostics.test.mjs:59:  assert.deepEqual(summarize('test', { code: 0, stdout: JSON.stringify({ ok: true, results: [{ name: 'pest', ok: true }] }), stderr: '' }), { target: 'test', ok: true, failures: [], omitted: 0 });
tools/mcp-hefesto-context/test/diagnostics.test.mjs-60-  const many = Array.from({ length: 80 }, (_, i) => `f${i}.py:${i + 1}:1: E${i}`).join('\n');
tools/mcp-hefesto-context/test/diagnostics.test.mjs-61-  const out = summarize('lint', { code: 1, stdout: JSON.stringify({ ok: false, results: [{ name: 'ruff', ok: false, stdout: many, stderr: '' }] }), stderr: '' });
tools/mcp-hefesto-context/test/diagnostics.test.mjs-62-  assert.equal(MAX_FAILURES, 50);
--
tools/mcp-hefesto-context/lib/diagnostics.mjs-26-//   phpstan:  tabla «Line   ruta» seguida de «  12   mensaje»
tools/mcp-hefesto-context/lib/diagnostics.mjs-27-//   tsc:      ruta(12,5): error TS2322: mensaje
tools/mcp-hefesto-context/lib/diagnostics.mjs-28-//   genérico: ruta:12[:5]: mensaje        (ruff, mypy, eslint compact, php -l)
tools/mcp-hefesto-context/lib/diagnostics.mjs:29://   pest:     at ruta:12                  (mensaje = última línea FAILED/⨯/✕ vista antes)
tools/mcp-hefesto-context/lib/diagnostics.mjs-30-const TSC_RE = /^\s*([\w@./-]+\.\w+)\((\d+),\d+\):\s*(.+)$/;
tools/mcp-hefesto-context/lib/diagnostics.mjs-31-const GENERIC_RE = /^\s*([\w@./-]+\.\w+):(\d+)(?::\d+)?:\s*(.+)$/;
tools/mcp-hefesto-context/lib/diagnostics.mjs-32-const PEST_AT_RE = /^\s*at\s+([\w@./-]+\.\w+):(\d+)\s*$/;
--
tools/mcp-hefesto-context/lib/diagnostics.mjs-86-
tools/mcp-hefesto-context/lib/diagnostics.mjs-87-// Ejecuta SOLO `./scaffold <lint|test> --json` con spawn (sin shell) desde la raíz. `detached` deja al hijo
tools/mcp-hefesto-context/lib/diagnostics.mjs-88-// como líder de su propio grupo de procesos: al vencer el tope (o al terminar el hijo) se mata el grupo
tools/mcp-hefesto-context/lib/diagnostics.mjs:89:// entero con kill(-pid), así no quedan php, pest, npm ni nietos huérfanos.
tools/mcp-hefesto-context/lib/diagnostics.mjs-90-export function runScaffold(root, target, { timeoutMs = DIAGNOSTICS_TIMEOUT_MS } = {}) {
tools/mcp-hefesto-context/lib/diagnostics.mjs-91-  return new Promise((resolvePromise, reject) => {
tools/mcp-hefesto-context/lib/diagnostics.mjs-92-    const child = spawn(join(root, 'scaffold'), [target, '--json'], {
--
tools/dev/test-aislado.sh-1-#!/usr/bin/env bash
tools/dev/test-aislado.sh-2-# Corre la suite de ESTE checkout (un worktree o el principal) sin tocar la de nadie más.
tools/dev/test-aislado.sh-3-#
tools/dev/test-aislado.sh:4:#   tools/dev/test-aislado.sh <nombre> [args de pest…]   Pest en un contenedor desechable
tools/dev/test-aislado.sh-5-#   tools/dev/test-aislado.sh <nombre> --pint            Pint sobre los archivos PHP sucios
tools/dev/test-aislado.sh-6-#   tools/dev/test-aislado.sh <nombre> --js              Vitest (npm run test:js) en el host
tools/dev/test-aislado.sh-7-#
--
tools/dev/test-aislado.sh-14-#   - `docker run --rm` con la imagen del stack, unido a la red del compose que ya
tools/dev/test-aislado.sh-15-#     corre (alcanza `db` y `redis`; no crea redes ni reinicia contenedores).
tools/dev/test-aislado.sh-16-#   - El contenedor de la base y la imagen se DEDUCEN del docker-compose.yml de este
tools/dev/test-aislado.sh:17:#     checkout (`container_name: <prefijo>-app-mariadb|postgres` y la imagen del contenedor
tools/dev/test-aislado.sh-18-#     `<prefijo>-app-frankenphp`), así que sirve igual en el scaffold que en un
tools/dev/test-aislado.sh-19-#     sistema generado, cuyo prefijo cambia con el slug. Se pueden forzar con
tools/dev/test-aislado.sh-20-#     TEST_AISLADO_DB y TEST_AISLADO_IMAGEN.
--
tools/dev/test-aislado.sh-23-#   - Base propia `sistema_def_<nombre>_test` (termina en `_test` porque
tools/dev/test-aislado.sh-24-#     tests/bootstrap.php aborta con cualquier otra), creada con el usuario
tools/dev/test-aislado.sh-25-#     administrador del contenedor de la base leído de SU propio entorno, sin
tools/dev/test-aislado.sh:26:#     imprimirlo. El motor (mariadb o postgres) lo fija MOTOR_DB, abajo.
tools/dev/test-aislado.sh-27-#   - phpunit.xml fuerza DB_DATABASE=sistema_test (force="true"), así que
tools/dev/test-aislado.sh-28-#     `-e DB_DATABASE` no aísla: se genera una copia en /tmp DENTRO del contenedor
tools/dev/test-aislado.sh-29-#     con rutas absolutas y la base propia, y se pasa con `-c`. Nada queda en el repo.
--
tools/dev/test-aislado.sh-69-fi
tools/dev/test-aislado.sh-70-
tools/dev/test-aislado.sh-71-# ── contenedores del stack (deducidos del compose de ESTE checkout) ────────────
tools/dev/test-aislado.sh:72:# Motor de la base: lo reescribe tools/aplicar-motor-db.php con --db=postgres.
tools/dev/test-aislado.sh:73:MOTOR_DB="${TEST_AISLADO_MOTOR:-postgres}"
tools/dev/test-aislado.sh-74-case "$MOTOR_DB" in
tools/dev/test-aislado.sh-75-    mariadb) sufijo_db=mariadb; conexion=mariadb; puerto_db=3306 ;;
tools/dev/test-aislado.sh:76:    postgres) sufijo_db=postgres; conexion=pgsql; puerto_db=5432 ;;
tools/dev/test-aislado.sh:77:    *) echo "TEST_AISLADO_MOTOR desconocido: $MOTOR_DB (mariadb|postgres)" >&2; exit 2 ;;
tools/dev/test-aislado.sh-78-esac
tools/dev/test-aislado.sh-79-prefijo="$(sed -n 's/^[[:space:]]*container_name:[[:space:]]*["'\'']\{0,1\}\([^"'\''[:space:]]*\)-app-[a-z]*["'\'']\{0,1\}[[:space:]]*$/\1/p' "$raiz/docker-compose.yml" | head -n1)"
tools/dev/test-aislado.sh-80-db_cont="${TEST_AISLADO_DB:-${prefijo}-app-${sufijo_db}}"
--
tools/dev/test-aislado.sh-82-# correr las pruebas contra la base de OTRO proyecto es peor que fallar.
tools/dev/test-aislado.sh-83-fallar_stack() {
tools/dev/test-aislado.sh-84-    local candidatos
tools/dev/test-aislado.sh:85:    candidatos="$(docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | grep -E -e '^[^ ]*(frankenphp|mariadb|postgres) ' | sed 's/^/  /' || true)"
tools/dev/test-aislado.sh-86-    {
tools/dev/test-aislado.sh-87-        echo "$1"
tools/dev/test-aislado.sh-88-        echo "Contenedores candidatos que SÍ corren (nombre imagen):"
--
tools/dev/test-aislado.sh-115-    && cmp -s "$principal/composer.lock" "$raiz/composer.lock"; then
tools/dev/test-aislado.sh-116-    # .temp: Pest escribe ahí su caché de resultados aunque se le pida que no;
tools/dev/test-aislado.sh-117-    # en un vendor de solo lectura va a un tmpfs del contenedor.
tools/dev/test-aislado.sh:118:    montaje_vendor=(-v "$principal/vendor:/app/vendor:ro" --tmpfs /app/vendor/pestphp/pest/.temp:uid="$(id -u)",gid="$(id -g)")
tools/dev/test-aislado.sh-119-else
tools/dev/test-aislado.sh-120-    echo "Sin vendor/ utilizable: el composer.lock difiere del checkout principal y este" >&2
tools/dev/test-aislado.sh-121-    echo "checkout no tiene vendor/ propio. Instálalo (composer install) antes." >&2
--
tools/dev/test-aislado.sh-168-
tools/dev/test-aislado.sh-169-# ── credenciales, sin imprimirlas ──────────────────────────────────────────────
tools/dev/test-aislado.sh-170-base="sistema_def_${nombre}_test"
tools/dev/test-aislado.sh:171:if [ "$MOTOR_DB" = postgres ]; then
tools/dev/test-aislado.sh-172-    DB_USERNAME="$(docker exec "$db_cont" printenv POSTGRES_USER)"
tools/dev/test-aislado.sh-173-    DB_PASSWORD="$(docker exec "$db_cont" printenv POSTGRES_PASSWORD)"
tools/dev/test-aislado.sh-174-else
--
tools/dev/test-aislado.sh-177-fi
tools/dev/test-aislado.sh-178-export DB_USERNAME DB_PASSWORD
tools/dev/test-aislado.sh-179-
tools/dev/test-aislado.sh:180:if [ "$MOTOR_DB" = postgres ]; then
tools/dev/test-aislado.sh-181-    # El usuario de la app es el dueño de la base (POSTGRES_USER es superusuario
tools/dev/test-aislado.sh-182-    # en la imagen oficial): no hace falta otra credencial.
tools/dev/test-aislado.sh-183-    docker exec -e BASE="$base" "$db_cont" sh -c '
tools/dev/test-aislado.sh:184:        psql -U "$POSTGRES_USER" -d postgres -tc "SELECT 1 FROM pg_database WHERE datname = '"'"'$BASE'"'"'" | grep -q 1 \
tools/dev/test-aislado.sh:185:            || psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE \"$BASE\" OWNER \"$POSTGRES_USER\""
tools/dev/test-aislado.sh-186-    '
tools/dev/test-aislado.sh-187-else
tools/dev/test-aislado.sh-188-    docker exec -e BASE="$base" "$db_cont" sh -c '
--
tools/dev/test-aislado.sh-202-
tools/dev/test-aislado.sh-203-# Cuerpo del `sh -c` en UNA sola línea (sin saltos): así cada llamada a docker ocupa una
tools/dev/test-aislado.sh-204-# línea en los registros y los argumentos de Pest quedan al final, legibles.
tools/dev/test-aislado.sh:205:cuerpo_pest='set -e; mkdir -p storage/framework/cache/data storage/framework/sessions storage/framework/views storage/logs; '
--- all plan file refs and current existence ---
MISSING 2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php
MISSING Filament/Resources/HeadlessApiTokenResource.php
MISSING Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
MISSING HabilidadesCerradasDeTokensHeadlessTest.php
EXISTS app/Filament/Resources/HeadlessApiTokenResource.php
EXISTS app/Filament/Resources/HeadlessApiTokenResource.php:67-73
EXISTS app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
EXISTS app/Http/Controllers/Api/V1/AutoFilamentApiController.php:213
EXISTS app/Models/HeadlessApiToken.php
EXISTS app/Models/HeadlessApiToken.php:41-50
EXISTS config/headless.php:39-45
MISSING database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php
MISSING migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php
MISSING tests/Feature/Seguridad/ComodinDeTokensNoAutorizaTest.php
MISSING tests/Feature/Seguridad/HabilidadesCerradasAlGuardarTest.php
EXISTS tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
EXISTS tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:90-99

exec
/bin/bash -lc "nl -ba .github/workflows/ci.yml | sed -n '120,190p'; printf '\\n--- test bootstrap safety ---\\n'; nl -ba tests/bootstrap.php | sed -n '1,220p'; printf '\\n--- verification helper presence/behavior ---\\n'; if [ -x \""'$HOME/bin/verificar.sh" ]; then sed -n '"'1,260p' \""'$HOME/bin/verificar.sh"; else echo '"'verificar.sh no está en HOME/bin o no es ejecutable'; fi" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
   120	          if [ -n "$COMPOSER_GH_TOKEN" ]; then
   121	              # shellcheck disable=SC2155
   122	              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
   123	          else
   124	              echo "::notice::Sin COMPOSER_GH_TOKEN: se usarán paquetes públicos."
   125	          fi
   126	          # La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
   127	          # posterior debe bloquear el merge y mostrar el paquete afectado.
   128	          composer config policy.advisories.block false
   129	          composer install --no-interaction --prefer-dist --no-progress
   130	          # La caché de `vendor` se guarda al terminar el job: si el token quedó dentro (p. ej. en el remoto
   131	          # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
   132	          # coincidencia en el log; -F no interpreta el token como regex.
   133	          if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
   134	              echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
   135	              exit 1
   136	          fi
   137	
   138	      - name: Instalar dependencias (PR sin secretos)
   139	        if: github.event_name == 'pull_request'
   140	        run: |
   141	          # La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
   142	          # posterior debe bloquear el merge y mostrar el paquete afectado.
   143	          composer config policy.advisories.block false
   144	          composer install --no-interaction --prefer-dist --no-progress
   145	
   146	      - name: Preparar entorno
   147	        run: |
   148	          cp .env.example .env
   149	          php artisan key:generate
   150	
   151	      - name: Verificar formato (Pint)
   152	        run: ./vendor/bin/pint --test
   153	
   154	      - name: Análisis estático (PHPStan nivel 8, sin baseline)
   155	        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
   156	
   157	      - name: Auditoría de dependencias (composer audit)
   158	        run: composer audit --no-dev --format=plain
   159	
   160	      - name: Migraciones
   161	        run: php artisan migrate --force
   162	
   163	      # El test que sondea los vcs privados (`composer show --all`) necesita
   164	      # credenciales: sin ellas se salta en silencio y `main` deja de probar la
   165	      # sincronización de locks. El token llega vacío en las PR.
   166	      - name: Pest
   167	        env:
   168	          COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}
   169	        run: |
   170	          if [ -n "$COMPOSER_GH_TOKEN" ]; then
   171	              # shellcheck disable=SC2155
   172	              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
   173	          fi
   174	          php -d memory_limit=1G ./vendor/bin/pest
   175	
   176	      # hefesto/php nace dentro del scaffold (packages/hefesto-php) y su suite no
   177	      # está en los testsuite de phpunit.xml: sin estos pasos no la corre nadie.
   178	      # Corre con el vendor del PAQUETE: sus dependencias de desarrollo (testbench,
   179	      # Filament) no entran al composer.json raíz, que viaja a cada proyecto generado.
   180	      # En un proyecto generado /packages no viaja y los pasos se omiten.
   181	      - name: Dependencias del paquete hefesto/php
   182	        if: hashFiles('packages/hefesto-php/composer.json') != ''
   183	        working-directory: packages/hefesto-php
   184	        run: composer install --no-interaction --no-progress --prefer-dist
   185	
   186	      - name: Pest del paquete hefesto/php
   187	        if: hashFiles('packages/hefesto-php/composer.json') != ''
   188	        working-directory: packages/hefesto-php
   189	        run: php -d memory_limit=1G vendor/bin/pest
   190	

--- test bootstrap safety ---
     1	<?php
     2	
     3	/**
     4	 * SALVAGUARDA: la suite usa RefreshDatabase — si por configuración del entorno
     5	 * la BD efectiva no es una BD de test, abortamos ANTES de borrar nada.
     6	 * (Los env del contenedor viven en $_SERVER y phpunit <env force> NO los pisa:
     7	 * sin esta guardia, RefreshDatabase puede borrar la BD de desarrollo.)
     8	 */
     9	require __DIR__.'/../vendor/autoload.php';
    10	
    11	// Una config CACHEADA ignora los env de phpunit y apunta a la BD real.
    12	if (file_exists(__DIR__.'/../bootstrap/cache/config.php')) {
    13	    fwrite(STDERR, '
    14	⛔ ABORTADO: existe bootstrap/cache/config.php — con config cacheada
    15	'.
    16	        'los tests ignorarían sistema_test. Ejecuta: php artisan config:clear
    17	
    18	');
    19	    exit(1);
    20	}
    21	
    22	$db = $_SERVER['DB_DATABASE'] ?? $_ENV['DB_DATABASE'] ?? getenv('DB_DATABASE') ?: '';
    23	if (! str_ends_with($db, '_test')) {
    24	    fwrite(STDERR, "\n⛔ ABORTADO: DB_DATABASE=«{$db}» no termina en _test.\n".
    25	        "Los tests solo corren contra una BD de test aislada (make test).\n\n");
    26	    exit(1);
    27	}

--- verification helper presence/behavior ---
verificar.sh no está en HOME/bin o no es ejecutable

exec
/bin/bash -lc "rg -n \"function assertHasActionErrors|assertHasActionErrors\" vendor/filament vendor/livewire vendor 2>/dev/null | sed -n '1,120p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 458ms:
vendor/filament/actions/src/Testing/TestsActions.php:618:    public function assertHasActionErrors(): Closure
vendor/filament/actions/src/Testing/TestsActions.php:618:    public function assertHasActionErrors(): Closure

exec
/bin/bash -lc "nl -ba vendor/filament/actions/src/Testing/TestsActions.php | sed -n '570,650p'; rg -n -C 5 \"function validate|validate\\(\" vendor/filament/actions/src/Testing vendor/filament/actions/src | sed -n '1,160p'; rg -n -C 4 \"assertHasActionErrors\" vendor/filament/actions/tests vendor/filament 2>/dev/null | sed -n '1,160p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
   570	            foreach (Arr::wrap($values) as $value) {
   571	                Assert::assertStringContainsString(
   572	                    $value,
   573	                    $html
   574	                );
   575	            }
   576	
   577	            return $this;
   578	        };
   579	    }
   580	
   581	    public function assertMountedActionModalDontSeeHtml(): Closure
   582	    {
   583	        return function (string | array $values) {
   584	            /**
   585	             * @var string $html
   586	             *
   587	             * @phpstan-ignore-next-line
   588	             */
   589	            $html = $this->getMountedActionModalHtml();
   590	
   591	            foreach (Arr::wrap($values) as $value) {
   592	                Assert::assertStringNotContainsString(
   593	                    $value,
   594	                    $html
   595	                );
   596	            }
   597	
   598	            return $this;
   599	        };
   600	    }
   601	
   602	    public function assertActionHalted(): Closure
   603	    {
   604	        return $this->assertActionMounted();
   605	    }
   606	
   607	    /**
   608	     * @deprecated Use `assertActionHalted()` instead.
   609	     */
   610	    public function assertActionHeld(): Closure
   611	    {
   612	        return $this->assertActionHalted();
   613	    }
   614	
   615	    /**
   616	     * @deprecated Use `assertHasFormErrors()` instead.
   617	     */
   618	    public function assertHasActionErrors(): Closure
   619	    {
   620	        return function (array $keys = []): static {
   621	            $this->assertHasFormErrors($keys);
   622	
   623	            return $this;
   624	        };
   625	    }
   626	
   627	    /**
   628	     * @deprecated Use `assertHasNoFormErrors()` instead.
   629	     */
   630	    public function assertHasNoActionErrors(): Closure
   631	    {
   632	        return function (array $keys = []): static {
   633	            $this->assertHasNoFormErrors($keys);
   634	
   635	            return $this;
   636	        };
   637	    }
   638	
   639	    public function assertActionListInOrder(): Closure
   640	    {
   641	        return function (array $names, array $actions, string $actionType, string $actionClass): self {
   642	            $livewireClass = $this->instance()::class;
   643	
   644	            /** @var array<string> $names */
   645	            $names = array_map(function (string $name): string {
   646	                if (! class_exists($name)) {
   647	                    return $name;
   648	                }
   649	
   650	                if ($actionClassNameAttributes = (new ReflectionClass($name))->getAttributes(ActionName::class)) {
vendor/filament/actions/src/Imports/Importer.php-149-
vendor/filament/actions/src/Imports/Importer.php-150-            if (! $column->isMappingRequiredForNewRecordsOnly()) {
vendor/filament/actions/src/Imports/Importer.php-151-                continue;
vendor/filament/actions/src/Imports/Importer.php-152-            }
vendor/filament/actions/src/Imports/Importer.php-153-
vendor/filament/actions/src/Imports/Importer.php:154:            Validator::validate(
vendor/filament/actions/src/Imports/Importer.php-155-                data: [$columnName => null],
vendor/filament/actions/src/Imports/Importer.php-156-                rules: [$columnName => ['required']],
vendor/filament/actions/src/Imports/Importer.php-157-                messages: ["{$columnName}.required" => __('filament-actions::import.failure_csv.column_mapping_required_for_new_record')],
vendor/filament/actions/src/Imports/Importer.php-158-                attributes: [$columnName => $column->getLabel()],
vendor/filament/actions/src/Imports/Importer.php-159-            );
--
vendor/filament/actions/src/Imports/Importer.php-185-    }
vendor/filament/actions/src/Imports/Importer.php-186-
vendor/filament/actions/src/Imports/Importer.php-187-    /**
vendor/filament/actions/src/Imports/Importer.php-188-     * @throws ValidationException
vendor/filament/actions/src/Imports/Importer.php-189-     */
vendor/filament/actions/src/Imports/Importer.php:190:    public function validateData(): void
vendor/filament/actions/src/Imports/Importer.php-191-    {
vendor/filament/actions/src/Imports/Importer.php:192:        Validator::validate(
vendor/filament/actions/src/Imports/Importer.php-193-            $this->data,
vendor/filament/actions/src/Imports/Importer.php-194-            $this->getValidationRules(),
vendor/filament/actions/src/Imports/Importer.php-195-            $this->getValidationMessages(),
vendor/filament/actions/src/Imports/Importer.php-196-            $this->getValidationAttributes(),
vendor/filament/actions/src/Imports/Importer.php-197-        );
--
vendor/filament/actions/src/Concerns/InteractsWithActions.php-348-                return null;
vendor/filament/actions/src/Concerns/InteractsWithActions.php-349-            }
vendor/filament/actions/src/Concerns/InteractsWithActions.php-350-
vendor/filament/actions/src/Concerns/InteractsWithActions.php-351-            if (($actionComponent = $action->getSchemaComponent()) instanceof ExposesStateToActionData) {
vendor/filament/actions/src/Concerns/InteractsWithActions.php-352-                foreach ($actionComponent->getChildSchemas() as $actionComponentChildSchema) {
vendor/filament/actions/src/Concerns/InteractsWithActions.php:353:                    $actionComponentChildSchema->validate();
vendor/filament/actions/src/Concerns/InteractsWithActions.php-354-                }
vendor/filament/actions/src/Concerns/InteractsWithActions.php-355-            }
vendor/filament/actions/src/Concerns/InteractsWithActions.php-356-
vendor/filament/actions/src/Concerns/InteractsWithActions.php-357-            // Keep a reference to this entry since the action's mount lifecycle may replace it.
vendor/filament/actions/src/Concerns/InteractsWithActions.php-358-            $mountedActionState = &$this->mountedActions[$action->getNestingIndex()];
vendor/filament/actions/src/Testing/TestsActions.php-614-
vendor/filament/actions/src/Testing/TestsActions.php-615-    /**
vendor/filament/actions/src/Testing/TestsActions.php-616-     * @deprecated Use `assertHasFormErrors()` instead.
vendor/filament/actions/src/Testing/TestsActions.php-617-     */
vendor/filament/actions/src/Testing/TestsActions.php:618:    public function assertHasActionErrors(): Closure
vendor/filament/actions/src/Testing/TestsActions.php-619-    {
vendor/filament/actions/src/Testing/TestsActions.php-620-        return function (array $keys = []): static {
vendor/filament/actions/src/Testing/TestsActions.php-621-            $this->assertHasFormErrors($keys);
vendor/filament/actions/src/Testing/TestsActions.php-622-

exec
/bin/bash -lc "nl -ba app/Services/HeadlessApi/FilamentResourceInspector.php | sed -n '1,180p'; nl -ba app/Services/HeadlessApi/FilamentResourceInspector.php | sed -n '180,320p'; printf '\\n--- API test tail ---\\n'; nl -ba tests/Feature/HeadlessApiAutoEndpointsTest.php | sed -n '340,390p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	namespace App\Services\HeadlessApi;
     6	
     7	use App\Contracts\HeadlessApiExposeable;
     8	use Filament\Resources\Resource;
     9	use Illuminate\Database\Eloquent\Model;
    10	use Illuminate\Support\Str;
    11	use ReflectionClass;
    12	
    13	/**
    14	 * Descubre automáticamente los recursos de Filament (`app/Filament/Resources`)
    15	 * y construye sus descriptores de esquema para que la Headless API y Astro SSG
    16	 * generen rutas estáticas y dinámicas (`getStaticPaths()`) publicando solo los
    17	 * recursos de `headless.allowed_resources` (fallo cerrado).
    18	 *
    19	 * @phpstan-type ResourceDescriptor array{
    20	 *     slug: string,
    21	 *     aliases: list<string>,
    22	 *     resource_class: class-string<Resource>|null,
    23	 *     model_class: class-string<Model>,
    24	 *     model_name: string,
    25	 *     label: string,
    26	 *     plural_label: string,
    27	 *     slug_key: string,
    28	 *     fields: list<string>
    29	 * }
    30	 */
    31	class FilamentResourceInspector
    32	{
    33	    /**
    34	     * Atributos que jamás se exponen por la API Headless bajo ninguna circunstancia.
    35	     *
    36	     * @var list<string>
    37	     */
    38	    private const SENSITIVE_ATTRIBUTES = [
    39	        'password',
    40	        'remember_token',
    41	        'two_factor_secret',
    42	        'two_factor_recovery_codes',
    43	        'two_factor_code',
    44	        'two_factor_expires_at',
    45	        'token_hash',
    46	    ];
    47	
    48	    /**
    49	     * Descubre todos los recursos Filament y modelos adicionales expuestos por la API.
    50	     *
    51	     * @return array<string, ResourceDescriptor>
    52	     */
    53	    public function discover(): array
    54	    {
    55	        /** @var array<string, ResourceDescriptor> $discovered */
    56	        $discovered = [];
    57	
    58	        foreach ($this->scanFilamentResourceClasses() as $resourceClass) {
    59	            $modelClass = $resourceClass::getModel();
    60	
    61	            if (! class_exists($modelClass) || ! is_subclass_of($modelClass, Model::class)) {
    62	                continue;
    63	            }
    64	
    65	            $descriptor = $this->buildDescriptor($modelClass, $resourceClass);
    66	
    67	            if (! $this->isExposed($descriptor)) {
    68	                continue;
    69	            }
    70	
    71	            $discovered[$descriptor['slug']] = $descriptor;
    72	        }
    73	
    74	        /** @var mixed $extraModels */
    75	        $extraModels = config('headless.extra_models', []);
    76	
    77	        if (is_array($extraModels)) {
    78	            foreach ($extraModels as $key => $modelCandidate) {
    79	                $modelClass = is_string($modelCandidate) ? $modelCandidate : null;
    80	
    81	                if ($modelClass === null || ! class_exists($modelClass) || ! is_subclass_of($modelClass, Model::class)) {
    82	                    continue;
    83	                }
    84	
    85	                $customSlug = is_string($key) && $key !== '' ? Str::kebab($key) : null;
    86	                $descriptor = $this->buildDescriptor($modelClass, null, $customSlug);
    87	
    88	                if (! $this->isExposed($descriptor)) {
    89	                    continue;
    90	                }
    91	
    92	                $discovered[$descriptor['slug']] = $descriptor;
    93	            }
    94	        }
    95	
    96	        ksort($discovered);
    97	
    98	        return $discovered;
    99	    }
   100	
   101	    /**
   102	     * Busca un descriptor de recurso por su slug canónico o cualquiera de sus alias.
   103	     *
   104	     * @return ResourceDescriptor|null
   105	     */
   106	    public function findResource(string $slug): ?array
   107	    {
   108	        $normalized = Str::kebab(trim($slug));
   109	        $resources = $this->discover();
   110	
   111	        if (isset($resources[$normalized])) {
   112	            return $resources[$normalized];
   113	        }
   114	
   115	        foreach ($resources as $descriptor) {
   116	            if (in_array($normalized, $descriptor['aliases'], true)) {
   117	                return $descriptor;
   118	            }
   119	        }
   120	
   121	        return null;
   122	    }
   123	
   124	    /**
   125	     * Busca el descriptor asociado a una clase de modelo Eloquent.
   126	     *
   127	     * @param  class-string<Model>  $modelClass
   128	     * @return ResourceDescriptor|null
   129	     */
   130	    public function findByModelClass(string $modelClass): ?array
   131	    {
   132	        foreach ($this->discover() as $descriptor) {
   133	            if ($descriptor['model_class'] === $modelClass) {
   134	                return $descriptor;
   135	            }
   136	        }
   137	
   138	        return null;
   139	    }
   140	
   141	    /**
   142	     * Serializa un registro de un recurso filtrando estrictamente los atributos ocultos o sensibles.
   143	     *
   144	     * @param  ResourceDescriptor  $descriptor
   145	     * @return array<string, mixed>
   146	     */
   147	    public function serializeRecord(Model $record, array $descriptor): array
   148	    {
   149	        $raw = $record->attributesToArray();
   150	        $hidden = array_merge($record->getHidden(), self::SENSITIVE_ATTRIBUTES);
   151	        $allowedFields = $descriptor['fields'];
   152	
   153	        $output = [];
   154	
   155	        foreach ($allowedFields as $field) {
   156	            if (in_array($field, $hidden, true)) {
   157	                continue;
   158	            }
   159	
   160	            if (array_key_exists($field, $raw)) {
   161	                $output[$field] = $raw[$field];
   162	            }
   163	        }
   164	
   165	        $primaryKey = $record->getKeyName();
   166	        $slugValue = $output[$descriptor['slug_key']] ?? $record->getKey();
   167	        $titleValue = $output['title']
   168	            ?? $output['name']
   169	            ?? $output['label']
   170	            ?? $output['nombre']
   171	            ?? $output['titulo']
   172	            ?? $slugValue;
   173	
   174	        return array_merge($output, [
   175	            'id' => $output[$primaryKey] ?? $record->getKey(),
   176	            'slug' => is_scalar($slugValue) ? (string) $slugValue : (string) $record->getKey(),
   177	            'title' => is_scalar($titleValue) ? (string) $titleValue : (string) $record->getKey(),
   178	            'attributes' => $output,
   179	        ]);
   180	    }
   180	    }
   181	
   182	    /**
   183	     * @param  class-string<Model>  $modelClass
   184	     * @param  class-string<resource>|null  $resourceClass
   185	     * @return ResourceDescriptor
   186	     */
   187	    private function buildDescriptor(
   188	        string $modelClass,
   189	        ?string $resourceClass = null,
   190	        ?string $customSlug = null,
   191	    ): array {
   192	        /** @var Model $instance */
   193	        $instance = new $modelClass;
   194	        $modelShortName = class_basename($modelClass);
   195	        $defaultModelSlug = Str::kebab(Str::pluralStudly($modelShortName));
   196	
   197	        $resourceSlug = null;
   198	        if ($resourceClass !== null) {
   199	            $reflection = new ReflectionClass($resourceClass);
   200	            if ($reflection->hasProperty('slug')) {
   201	                $prop = $reflection->getProperty('slug');
   202	                $prop->setAccessible(true);
   203	                $val = $prop->getValue();
   204	                if (is_string($val) && trim($val) !== '') {
   205	                    $resourceSlug = trim($val, '/');
   206	                }
   207	            }
   208	        }
   209	
   210	        $canonicalSlug = $customSlug
   211	            ?? ($resourceSlug !== null && $resourceSlug !== '' ? $resourceSlug : $defaultModelSlug);
   212	
   213	        $aliases = array_values(array_unique(array_filter([
   214	            $canonicalSlug,
   215	            $defaultModelSlug,
   216	            $resourceSlug,
   217	            Str::kebab($modelShortName),
   218	        ], static fn (?string $item): bool => is_string($item) && $item !== '')));
   219	
   220	        $fields = $this->resolveFields($instance, $modelClass);
   221	        $slugKey = $this->resolveSlugKey($instance, $modelClass, $fields);
   222	
   223	        return [
   224	            'slug' => $canonicalSlug,
   225	            'aliases' => $aliases,
   226	            'resource_class' => $resourceClass,
   227	            'model_class' => $modelClass,
   228	            'model_name' => $modelShortName,
   229	            'label' => $resourceClass !== null ? (string) $resourceClass::getModelLabel() : Str::headline($modelShortName),
   230	            'plural_label' => $resourceClass !== null ? (string) $resourceClass::getPluralModelLabel() : Str::plural(Str::headline($modelShortName)),
   231	            'slug_key' => $slugKey,
   232	            'fields' => $fields,
   233	        ];
   234	    }
   235	
   236	    /**
   237	     * @param  class-string<Model>  $modelClass
   238	     * @return list<string>
   239	     */
   240	    private function resolveFields(Model $instance, string $modelClass): array
   241	    {
   242	        $hidden = array_merge($instance->getHidden(), self::SENSITIVE_ATTRIBUTES);
   243	
   244	        if (is_subclass_of($modelClass, HeadlessApiExposeable::class)) {
   245	            $customFields = $modelClass::headlessFields();
   246	
   247	            return array_values(array_diff($customFields, $hidden));
   248	        }
   249	
   250	        $merged = array_merge(
   251	            [$instance->getKeyName()],
   252	            $instance->getFillable(),
   253	            ['created_at', 'updated_at'],
   254	        );
   255	
   256	        $filtered = array_values(array_unique(array_diff($merged, $hidden)));
   257	
   258	        return array_values(array_filter($filtered, static fn (string $f): bool => $f !== ''));
   259	    }
   260	
   261	    /**
   262	     * @param  class-string<Model>  $modelClass
   263	     * @param  list<string>  $fields
   264	     */
   265	    private function resolveSlugKey(Model $instance, string $modelClass, array $fields): string
   266	    {
   267	        if (is_subclass_of($modelClass, HeadlessApiExposeable::class)) {
   268	            return $modelClass::headlessSlugKey();
   269	        }
   270	
   271	        foreach (['slug', 'code', 'codigo', 'system'] as $candidate) {
   272	            if (in_array($candidate, $fields, true)) {
   273	                return $candidate;
   274	            }
   275	        }
   276	
   277	        return $instance->getKeyName();
   278	    }
   279	
   280	    /**
   281	     * @param  ResourceDescriptor  $descriptor
   282	     */
   283	    private function isExposed(array $descriptor): bool
   284	    {
   285	        if (! in_array($descriptor['slug'], $this->slugsDeConfig('headless.allowed_resources'), true)) {
   286	            return false;
   287	        }
   288	
   289	        return array_intersect($descriptor['aliases'], $this->slugsDeConfig('headless.excluded_resources')) === [];
   290	    }
   291	
   292	    /** @return list<string> */
   293	    private function slugsDeConfig(string $clave): array
   294	    {
   295	        /** @var mixed $crudo */
   296	        $crudo = config($clave, []);
   297	
   298	        if (! is_array($crudo)) {
   299	            return [];
   300	        }
   301	
   302	        return array_values(array_filter(array_map(
   303	            static fn (mixed $valor): string => is_string($valor) ? Str::kebab(trim($valor)) : '',
   304	            $crudo,
   305	        )));
   306	    }
   307	
   308	    /**
   309	     * @return list<class-string<resource>>
   310	     */
   311	    private function scanFilamentResourceClasses(): array
   312	    {
   313	        $directory = app_path('Filament/Resources');
   314	
   315	        if (! is_dir($directory)) {
   316	            return [];
   317	        }
   318	
   319	        $files = glob($directory.'/*Resource.php');
   320	

--- API test tail ---
   340	            && $request['event_type'] === 'hefesto-scaffolding-updated'
   341	            && ($request['client_payload']['resource'] ?? null) === 'onboarding-tours'
   342	            && ($request['client_payload']['action'] ?? null) === 'created'
   343	            && ($request['client_payload']['key'] ?? null) === 'tramite-publico';
   344	    });
   345	
   346	    Http::assertSent(function (HttpClientRequest $request): bool {
   347	        return str_contains($request->url(), 'api.cloudflare.com/client/v4/pages/webhooks/deploy_hooks/hook-test')
   348	            && ($request['resource'] ?? null) === 'onboarding-tours';
   349	    });
   350	});
   351	
   352	it('gestiona el ciclo de vida de tokens mediante el comando hefesto:api-token con salida JSON', function (): void {
   353	    $this->seed(RolesSeeder::class);
   354	    app(PermissionRegistrar::class)->forgetCachedPermissions();
   355	    $usuario = User::factory()->create();
   356	    $usuario->assignRole('administrator');
   357	
   358	    $this->artisan('hefesto:api-token', [
   359	        'action' => 'create',
   360	        'name' => 'cli-agent-token',
   361	        '--scopes' => 'read:ssg,write:cms',
   362	        '--ips' => '100.64.0.0/10',
   363	        '--actor' => $usuario->email,
   364	        '--json' => true,
   365	    ])->assertSuccessful();
   366	
   367	    $token = HeadlessApiToken::query()->where('name', 'cli-agent-token')->first();
   368	    expect($token)->not->toBeNull()
   369	        ->and($token?->allowsAbility('write:cms'))->toBeTrue()
   370	        ->and($token?->allowsIp('100.64.0.99'))->toBeTrue()
   371	        ->and($token?->allowsIp('200.28.14.10'))->toBeFalse();
   372	
   373	    $this->artisan('hefesto:api-token', [
   374	        'action' => 'revoke',
   375	        'name' => 'cli-agent-token',
   376	        '--actor' => $usuario->email,
   377	        '--json' => true,
   378	    ])->assertSuccessful();
   379	
   380	    expect($token?->fresh()?->isValid())->toBeFalse();
   381	});

codex
1. En Tarea 3, el código propuesto para `allowsAbility()` es incorrecto: con `abilities = ['*']`, `in_array('*', $abilities, true)` devuelve `true`, pero la prueba exige `false`. Debe rechazarse explícitamente el comodín solicitado y cualquier comodín almacenado antes de comprobar la habilidad.

2. La prueba modificada de la pantalla pasa con el código actual: `ListHeadlessApiTokens` ya no ofrece `'*'` en sus opciones (`ListHeadlessApiTokens.php:56-60`), por lo que la validación ocurre antes del callback. No prueba la eliminación de `array_filter` ni el cambio de `HeadlessApiTokenResource`. Debe añadirse una prueba que alcance el callback con datos malformados, o retirar esa afirmación de comportamiento y dejar la validación al modelo.

3. La prueba «la API genérica no ofrece un camino» pasa sin ningún cambio de este plan. `headless-api-tokens` ya está excluido en `config/headless.php:39-45`, y `FilamentResourceInspector::isExposed()` aplica esa exclusión (`FilamentResourceInspector.php:283-290`). Debe marcarse como regresión de la allowlist, no como evidencia de la migración o del nuevo guardado.

4. Las verificaciones de Tareas 1–3 no ejecutan las pruebas Pest nuevas; solo ejecutan sintaxis, Pint, PHPStan y búsquedas textuales. Además, el plan afirma que CI usa `--fail-on-incomplete --fail-on-skipped`, pero `.github/workflows/ci.yml:166-174` ejecuta Pest sin esas opciones. Debe incorporarse una ejecución real de las pruebas al flujo de verificación y actualizar el job de CI, o declarar las tareas no verificadas hasta que CI las ejecute.

5. El evento `saving` no protege todos los caminos que el plan describe como «cualquier guardado»: `DB::table(...)->update()`, actualizaciones mediante `query()->update()`, `saveQuietly()` y `Model::withoutEvents()` pueden persistir un comodín sin ejecutar el evento. Debe limitarse explícitamente el alcance a guardados Eloquent con eventos, o añadirse una barrera que cubra esos bypasses, idealmente con pruebas de cada camino permitido.

6. La verificación `grep -c "in_array('\*'"` puede devolver cero aunque el código siga autorizando el comodín usando comillas dobles o una condición equivalente. No es una comprobación semántica de seguridad; debe sustituirse por una prueba ejecutable que confirme que ningún token heredado con `'*'` autoriza lectura, escritura ni la habilidad `'*'`.

CRITICA: OBJECIONES
tokens used
131.247
1. En Tarea 3, el código propuesto para `allowsAbility()` es incorrecto: con `abilities = ['*']`, `in_array('*', $abilities, true)` devuelve `true`, pero la prueba exige `false`. Debe rechazarse explícitamente el comodín solicitado y cualquier comodín almacenado antes de comprobar la habilidad.

2. La prueba modificada de la pantalla pasa con el código actual: `ListHeadlessApiTokens` ya no ofrece `'*'` en sus opciones (`ListHeadlessApiTokens.php:56-60`), por lo que la validación ocurre antes del callback. No prueba la eliminación de `array_filter` ni el cambio de `HeadlessApiTokenResource`. Debe añadirse una prueba que alcance el callback con datos malformados, o retirar esa afirmación de comportamiento y dejar la validación al modelo.

3. La prueba «la API genérica no ofrece un camino» pasa sin ningún cambio de este plan. `headless-api-tokens` ya está excluido en `config/headless.php:39-45`, y `FilamentResourceInspector::isExposed()` aplica esa exclusión (`FilamentResourceInspector.php:283-290`). Debe marcarse como regresión de la allowlist, no como evidencia de la migración o del nuevo guardado.

4. Las verificaciones de Tareas 1–3 no ejecutan las pruebas Pest nuevas; solo ejecutan sintaxis, Pint, PHPStan y búsquedas textuales. Además, el plan afirma que CI usa `--fail-on-incomplete --fail-on-skipped`, pero `.github/workflows/ci.yml:166-174` ejecuta Pest sin esas opciones. Debe incorporarse una ejecución real de las pruebas al flujo de verificación y actualizar el job de CI, o declarar las tareas no verificadas hasta que CI las ejecute.

5. El evento `saving` no protege todos los caminos que el plan describe como «cualquier guardado»: `DB::table(...)->update()`, actualizaciones mediante `query()->update()`, `saveQuietly()` y `Model::withoutEvents()` pueden persistir un comodín sin ejecutar el evento. Debe limitarse explícitamente el alcance a guardados Eloquent con eventos, o añadirse una barrera que cubra esos bypasses, idealmente con pruebas de cada camino permitido.

6. La verificación `grep -c "in_array('\*'"` puede devolver cero aunque el código siga autorizando el comodín usando comillas dobles o una condición equivalente. No es una comprobación semántica de seguridad; debe sustituirse por una prueba ejecutable que confirme que ningún token heredado con `'*'` autoriza lectura, escritura ni la habilidad `'*'`.

CRITICA: OBJECIONES
