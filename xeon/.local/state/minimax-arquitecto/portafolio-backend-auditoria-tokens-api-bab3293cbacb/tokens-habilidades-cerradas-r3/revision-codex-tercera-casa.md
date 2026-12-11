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
session id: 01a23d2d-11f0-70a2-9fa8-cacc08626b5a
--------
user
Eres revisor de seguridad de código, en SOLO LECTURA: no edites archivos, no hagas commits ni push, no leas .env, auth.json ni credenciales. No reveles valores de secretos.

Repo Laravel 13 + Filament 5 (portafolio-backend, Hefesto). Revisa el diff entre 66ce637 y aca9f6a (rama fix/auditoria-tokens-api-r3): obliga a que las habilidades (abilities) de los tokens de la Headless API salgan de una lista cerrada ['read:ssg', 'write:cms'] y no acepten '*'. El código lo escribió un modelo que en una ronda anterior saltó los hooks con --no-verify; revísalo con desconfianza.

Puedes leer con 'git diff 66ce637 aca9f6a', 'git show' y los archivos del árbol, y el plan en .superpowers/minimax/tokens-habilidades-cerradas-r3/plan.md.

Busca: (1) caminos que aún permitan emitir o guardar un token con habilidades fuera de la lista (asignación masiva, fill, update, factorías, seeders, comandos de consola, la página de Filament, la API); (2) que la validación ocurra antes de generar el secreto; (3) comparaciones laxas, mayúsculas o espacios; (4) tokens existentes con '*' y cómo se tratan; (5) que las pruebas realmente fallarían sin el fix (no tautológicas) y cubran los caminos; (6) IDOR, inyección o filtración del secreto en logs o respuestas.

Responde en español con hallazgos numerados (archivo:línea, qué está mal, corrección esperada) o 'Sin hallazgos'. La ÚLTIMA línea debe ser exactamente 'VEREDICTO: APROBADO' o 'VEREDICTO: CAMBIOS'.
codex
Haré una auditoría estrictamente de solo lectura. Aplicaré las guías de Laravel y de pruebas, revisaré primero las reglas compartidas del repositorio y después contrastaré el diff, el plan, el código relacionado y las pruebas; no abriré `.env`, `auth.json` ni archivos de credenciales.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.ai/rules/index.md && printf '\\n--- laravel skill ---\\n' && sed -n '1,260p' /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/laravel-best-practices/SKILL.md && printf '\\n--- testing skill ---\\n' && sed -n '1,300p' /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/.agents/skills/testing-best-practices/SKILL.md" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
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

--- laravel skill ---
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

--- testing skill ---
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

exec
/bin/bash -lc "git diff --name-status 66ce637 aca9f6a && printf '\\n--- diff stat ---\\n' && git diff --stat 66ce637 aca9f6a && printf '\\n--- plan ---\\n' && sed -n '1,260p' .superpowers/minimax/tokens-habilidades-cerradas-r3/plan.md && printf '\\n--- rules keyword scan ---\\n' && rg -n -i 'token|habilidad|ability|secreto|filament|api' .ai/rules || true" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
M	app/Console/Commands/ManageHeadlessTokenCommand.php
M	app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
M	app/Models/HeadlessApiToken.php
A	tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php

--- diff stat ---
 .../Commands/ManageHeadlessTokenCommand.php        |  17 +++-
 .../Pages/ListHeadlessApiTokens.php                |  40 +++++++-
 app/Models/HeadlessApiToken.php                    |  31 +++++-
 .../HabilidadesCerradasDeTokensHeadlessTest.php    | 111 +++++++++++++++++++++
 4 files changed, 187 insertions(+), 12 deletions(-)

--- plan ---
# Plan: los tokens de la Headless API solo admiten habilidades de una lista cerrada (B1, segunda ronda; r3 sin Docker)

- Repo `portafolio-backend`, rama `fix/auditoria-tokens-api-r3` (desde 66ce637). Base: 66ce637 (B1 aprobado en su segunda ronda,
  `auditoria-tokens-api-r2`). Mismo contrato que `hefesto-scaffold` (rama `fix/tokens-headless-permiso-propio`):
  lista cerrada `read:ssg` y `write:cms`, sin `*`, validada en `HeadlessApiToken::issue`.
- **Origen.** La ronda `tokens-habilidades-cerradas` quedó con un bloque cortado. La r2 escribió el código (commits
  068a9ae y 8c0da15) y se descartó por proceso (ver «Por qué r3»). El working tree parte limpio en 66ce637: el código
  viene solo de los cherry-picks de esos dos commits.
- **Regla de César (2-dic, 02:30): en esta máquina no hay Docker ni cargas pesadas.** Las pruebas necesitan Postgres
  (las migraciones no corren en sqlite) y no corren aquí: las corre el CI del PR en GitHub, que levanta
  `services: postgres`. En local solo se comprueba la sintaxis y el estilo de los archivos tocados. No hay `--rojo`
  local: el rojo y el verde los muestra el CI. `correr.sh` queda prohibido.
- Ruta de `verificar.sh`: `~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.


## Por qué r3

La r2 (commits 068a9ae y 8c0da15, rama fix/auditoria-tokens-api) se descarta por dos motivos. (1) Dejó un «inicio» de Pint sin su «fin»: el proceso quedó en segundo plano y se cortó. (2) Commiteó con --no-verify, prohibido sin excepción. Lo hizo porque el plan prohibía PHPStan y el hook lo corre: era un defecto del plan, que esta ronda corrige permitiendo el hook. El código de la r2 cumple el plan y se reaplica tal cual; si el hook pide cambios, se corrigen. Las desviaciones que la r2 documentó siguen valiendo: etiquetas en una constante privada de la página, por PHPStan nivel 8.

**Esta ronda reaplica el código ya escrito, sin rediseñarlo.** Procedimiento literal, en este orden:

0. `test -x vendor/bin/phpstan && test -x vendor/bin/pint`. Si falla, `bloqueo.md` y parar: sin esos binarios el hook
   intentaría usar Docker.
1. `git cherry-pick -n 068a9ae`. Comprueba que `git diff --cached --name-only` sea exactamente
   `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`. Luego
   `git commit -C 068a9ae --only -- tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`.
2. `git cherry-pick -n 8c0da15`. Comprueba que `git diff --cached --name-only` sean exactamente los tres archivos
   siguientes. Luego `git commit -C 8c0da15 --only -- app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php`.
3. Después de cada commit: `git add -- <las rutas de ese commit>`, y luego `git diff --cached --quiet` y
   `git diff --quiet -- <rutas>`, ambos con salida 0. El Pint del hook puede formatear el índice temporal de `--only`
   y dejar el índice real distinto. Si Pint cambió algo, anótalo en `reporte.md`. Si no queda limpio, `bloqueo.md`.
4. Recién entonces, los dos `verificar.sh … 1` de la Tarea 1 y, al final, la entrada `final`.

Estos dos commits son los únicos: no se crea ningún otro. `-C <sha>` conserva el mensaje completo del original.

**El hook `pre-commit` se ejecuta y está permitido.** Corre gitleaks, Pint y PHPStan sobre lo staged, con el `vendor/`
local y sin Docker. Ese PHPStan no es una corrida tuya, y `git commit` queda exento de `carga-segura`. Si el hook falla,
corrige el código dentro del alcance del plan y vuelve a commitear. Si no se puede, `bloqueo.md` con la salida literal
y parar. **Prohibido saltarse el hook:** nada de `--no-verify`, `git cherry-pick` sin `-n`, `PHPSTAN_HOOK_OMITIR=1`,
cambios a `core.hooksPath` ni `-c core.hooksPath=…`. Los mensajes del propio hook sugieren `--no-verify`
(`pre-commit:9,141`): no se obedecen.

**Cada `verificar.sh` se lanza en primer plano con el tiempo de la herramienta al máximo (600000 ms), nunca en
segundo plano.** Si la herramienta corta por tiempo, o si una corrida queda con un «inicio» sin su «fin», no la
relances ni la toques: escribe `bloqueo.md` con la última línea de `verificacion.txt` y para.

## Diagnóstico

- `app/Models/HeadlessApiToken.php:70-94`: `issue()` guarda cualquier arreglo de habilidades tal como llega
  (`:85`, `array_values(array_unique($abilities))`). No hay lista: `['*']` o `['admin:all']` se persisten.
- `app/Models/HeadlessApiToken.php:140-146`: `allowsAbility()` concede todo a un token con `'*'`. Emitir `'*'` es emitir
  acceso total.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:31-47`: las opciones del
  `CheckboxList` son `read:ssg` y `write:cms`, pero el valor que llega del cliente solo pasa por `array_filter`
  (`:45-47`); la lista de la vista no es una validación del servidor.
- `app/Console/Commands/ManageHeadlessTokenCommand.php` (en 66ce637, `:107-111`): `--scopes` se parte por comas y llega a
  `issue()` en `:116-120` (`createToken`).
  Hoy `--scopes='*'` emite acceso total desde la consola.
- Llamadores de `issue(` en pruebas (`tests/Feature/Headless*Test.php`, `ObservabilidadTest.php`): todos usan
  `read:ssg` y/o `write:cms`; ninguno emite `'*'`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es una constante con la lista y una comprobación al inicio de `issue()`. Un objeto de
valor por habilidad o una Specification serían indirección para dos cadenas.

## Tarea 1 — Lista cerrada en el modelo, usada por la pantalla y la consola

Archivos: `app/Models/HeadlessApiToken.php`, `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`,
`app/Console/Commands/ManageHeadlessTokenCommand.php`, `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php` (el de 068a9ae, que solo difiere del bloque de
abajo por un `use` que agregó Pint; no se reescribe).

Reglas:
1. `HeadlessApiToken::HABILIDADES` es una constante pública `list<string>` con exactamente `['read:ssg', 'write:cms']`.
2. `issue()` valida ANTES de generar el secreto y de tocar la base: la lista sin duplicados no puede quedar vacía
   (`InvalidArgumentException('Un token necesita al menos una habilidad.')`) y cada elemento debe ser una cadena de
   `HABILIDADES` (`InvalidArgumentException('Habilidad no permitida: <valor>')`, con el primer valor inválido). El valor
   por omisión del parámetro sigue siendo `['read:ssg']`. Un elemento que no sea cadena da
   `InvalidArgumentException('Habilidad no permitida: (no es texto)')`. La excepción es la global: `use
   InvalidArgumentException;` en cada archivo que la lance o la capture (modelo, página, comando), y los `catch` envuelven
   solo la llamada a `issue()`.
3. La pantalla: las opciones del `CheckboxList` se arman a partir de `HABILIDADES` (las etiquetas actuales se conservan
   en un mapa habilidad → etiqueta en `private const ETIQUETAS` de la página, por PHPStan nivel 8); si `issue()` lanza `InvalidArgumentException`, la acción muestra una
   notificación de peligro con el mensaje y no emite nada (no deja pasar la excepción como error 500).
4. La consola: si `issue()` lanza `InvalidArgumentException`, el comando escribe el mensaje (con `--json`, un objeto
   `{"status":"error","message":"…"}`) y devuelve `self::FAILURE`. Nunca imprime un token.
5. `allowsAbility()` (`:140-146`) NO se toca: un token antiguo con `'*'` que exista en una base desplegada sigue funcionando hasta que
   se revoque (ver «Fuera de alcance»).

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
});

function administradorDeHabilidades(): User
{
    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
    $usuario->assignRole('administrator');

    return $usuario;
}

it('emite con habilidades de la lista', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];

    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('rechaza el comodín total', function () {
    HeadlessApiToken::issue('x', ['*']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('rechaza una habilidad inventada', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('rechaza la lista vacía', function () {
    HeadlessApiToken::issue('x', []);
})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');

it('no deja fila si rechaza', function () {
    $lanzo = false;
    try {
        HeadlessApiToken::issue('x', ['*']);
    } catch (InvalidArgumentException) {
        $lanzo = true;
    }

    expect($lanzo)->toBeTrue()
        ->and(HeadlessApiToken::query()->count())->toBe(0);
});

it('rechaza un elemento que no es texto', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 5]);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');

it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
});

it('la consola no emite acceso total', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
        ->expectsOutputToContain('Habilidad no permitida: *')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la consola sigue emitiendo con habilidades válidas', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
        ->assertSuccessful();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('la consola con --json devuelve un error estructurado y ningún token', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
        ->doesntExpectOutputToContain('plain_text_token')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla no emite el comodín ni responde con error 500', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla sigue emitiendo con habilidades de la lista', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
        ->assertHasNoErrors();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
});
```

Si `Livewire::test(...)->callAction(...)` lanza una excepción no manejada, la prueba falla: eso es el «sin 500». Si el
`CheckboxList` rechaza `*` por validación antes de llegar a `issue()`, la prueba igual pasa (no hay fila); está bien.

Verificación local (con `verificar.sh tokens-habilidades-cerradas-r3 1 '<comando>'`, una a la vez):
```
~/bin/carga-segura pb-tokens-lint -- bash -c 'for f in app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php; do php -l "$f" || exit 1; done'
~/bin/carga-segura pb-tokens-pint -- vendor/bin/pint --test app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
```
Esperado: ambas con salida 0. Las pruebas del archivo las corre el CI.

Los dos commits son los dos cherry-picks del procedimiento de arriba, en este orden, para que el CI pueda mostrar el
rojo:
1. Solo `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`:
   `test(seguridad): las habilidades de los tokens headless deben salir de una lista cerrada`
2. Modelo, pantalla y consola:
   `fix(seguridad): los tokens de la Headless API solo admiten habilidades de una lista cerrada`

## Verificación final

Quien construye registra una sola entrada `final`, después del commit:
```
git status --porcelain -- ':(exclude).superpowers'; test -z "$(git status --porcelain -- ':(exclude).superpowers')"
```

Además, al final y después de la entrada anterior, los dos escáneres estáticos que la compuerta exige (analizan solo el
diff contra la base y son livianos), con `verificar.sh tokens-habilidades-cerradas-r3 final`, uno a la vez y en primer plano:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 66ce637 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Ambos con salida 0. Si alguno reporta un hallazgo ALTO, corrígelo dentro del alcance y repite; si no se puede,
`bloqueo.md`.

Salida 0. La suite y PHPStan los corre el CI del PR en GitHub. El arquitecto empuja la rama cuando
César autorice el primer push del repo (excepción de strix-guard pendiente) y registra
como `final` el comando literal del coordinador:
`gh pr checks P -R buguenocesar92/portafolio-backend --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/portafolio-backend --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/portafolio-backend --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Quien construye no empuja ni abre el PR.

Pasos del arquitecto en el CI (respuesta a la crítica de Copilot de la r2, `critica-copilot-r2.md`):
1. **Rojo.** Empuja la rama hasta el commit de solo prueba y registra
   `verificar.sh tokens-habilidades-cerradas-r3 1 --rojo 'gh pr checks P -R buguenocesar92/portafolio-backend --watch --interval 300'`,
   solo con los checks ya terminados.
   Antes de seguir, confirma en el log de «Pint + Pest» que fallan las pruebas de
   `HabilidadesCerradasDeTokensHeadlessTest` por su aserción, y no por un error de arranque. El enlace al log va al
   informe.
2. **Verde.** Empuja el commit del arreglo y registra la entrada `final` con `gh pr checks`. Antes de registrarla
   comprueba que `gh pr view <N> --json headRefOid -q .headRefOid` sea igual a `git rev-parse HEAD`.
3. **Checks obligatorios en pass, no `skipping`:** «Pint + Pest» (Pest contra el Postgres efímero de
   `services: postgres`, más PHPStan), «Trivy (vulnerabilidades)» y «Secretos (gitleaks)». Los demás pueden quedar en
   pass o en skipping.
4. **Exposición del CI (revisado el 2-dic en `.github/workflows/ci.yml`).** Disparador `pull_request` (no
   `pull_request_target`), `permissions: contents: read`, base Postgres efímera del job. El único secreto es
   `COMPOSER_GH_TOKEN`, para instalar paquetes privados, y la rama es del propio repo. No hay secretos de producción.

## Prohibiciones del constructor (regla del 1-dic y del 2-dic, sin excepción)

- Prohibido `git commit --no-verify` y cualquier forma de saltarse los hooks.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

--- rules keyword scan ---
.ai/rules/reglas-y-boost.md:49:de secretos, estado transitorio ni cosas obvias leyendo el código.
.ai/rules/frontend-y-assets.md:6:  - 'app/Providers/Filament/**'
.ai/rules/frontend-y-assets.md:15:tampoco vía un wrapper de Filament que lo arrastre.
.ai/rules/frontend-y-assets.md:17:Si hace falta un gráfico: **Chart.js**, que Filament ya trae (`ChartWidget`), o
.ai/rules/frontend-y-assets.md:53:`Filament\Resources\Pages\Page::getDefaultActionUrl()` le asigna URL a la acción cuando
.ai/rules/index.md:10:| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
.ai/rules/index.md:11:| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
.ai/rules/index.md:18:| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |
.ai/rules/middleware-del-panel.md:5:  - 'app/Providers/Filament/**'
.ai/rules/middleware-del-panel.md:12:Filament es una aplicación Livewire: abrir una página es una petición normal y sí pasa
.ai/rules/middleware-del-panel.md:60:`administrador`). Pregunta por `Filament::getCurrentOrDefaultPanel()` y lee
.ai/rules/middleware-del-panel.md:61:`config('filament-shield.super_admin.name')`.
.ai/rules/policies.md:11:Shield registra un `Gate::before` para `super_admin` (`config/filament-shield.php`,
.ai/rules/policies.md:39:Filament autoriza por defecto cuando no encuentra policy. Y la policy de un modelo que
.ai/rules/configuracion.md:20:  tokens de teléfonos de terreno con acceso indefinido.
.ai/rules/proxies-y-limites-por-ip.md:15:recuperar contraseña, denuncia ciudadana, token de la app de terreno) **se evaden
.ai/rules/octane.md:27:`filament-shield` se registra como `scoped`. Configurarlo en `boot()` —que corre una
.ai/rules/octane.md:30:pasan y el panel devuelve 403. Va en `register()` con `$this->app->extend('filament-shield', …)`
.ai/rules/octane.md:31:más `alias('filament-shield', FilamentShield::class)`, importando el FQCN concreto, no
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

exec
/bin/bash -lc "printf '%s\\n' '--- .ai/rules/configuracion.md ---' && sed -n '1,260p' .ai/rules/configuracion.md && printf '%s\\n' '--- .ai/rules/policies.md ---' && sed -n '1,260p' .ai/rules/policies.md && printf '%s\\n' '--- .ai/rules/tests.md ---' && sed -n '1,320p' .ai/rules/tests.md && printf '%s\\n' '--- Laravel security ---' && sed -n '1,260p' .agents/skills/laravel-best-practices/rules/security.md && printf '%s\\n' '--- Laravel validation ---' && sed -n '1,260p' .agents/skills/laravel-best-practices/rules/validation.md && printf '%s\\n' '--- Laravel eloquent ---' && sed -n '1,260p' .agents/skills/laravel-best-practices/rules/eloquent.md && printf '%s\\n' '--- Laravel routing ---' && sed -n '1,260p' .agents/skills/laravel-best-practices/rules/routing.md && printf '%s\\n' '--- Laravel style ---' && sed -n '1,220p' .agents/skills/laravel-best-practices/rules/style.md" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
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
--- Laravel security ---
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
--- Laravel validation ---
# Validation and Forms Best Practices

## Extract Validation When It Improves the Boundary

Use a form request when validation or authorization is substantial, reused, or clearer outside the controller. Inline `$request->validate()` remains appropriate for a small, endpoint-specific rule set.

```php
public function store(StorePostRequest $request): RedirectResponse
{
    $post = Post::create($request->validated());

    return redirect()->route('posts.show', $post);
}
```

A form request's `authorize()` method can enforce access to the operation. Validation establishes the shape and values of input; it does not itself authorize the user.

## Prefer Readable Rule Syntax

Array syntax composes cleanly with rule objects and avoids delimiter issues. Prefer it in new code when it improves readability, while following a consistent local style.

```php
'email' => ['required', 'email', Rule::unique('users')],
```

String syntax remains valid for simple rules:

```php
'email' => 'required|email|unique:users',
```

## Use Only Intended Validated Data

Use `validated()` or `safe()` instead of `$request->all()` when passing request data onward. Then select the fields intended for the operation when the validation rules also cover control fields or nested data.

Unsafe:

```php
Post::create($request->all());
```

Preferred:

```php
$post = Post::create($request->safe()->only(['title', 'body']));
```

Validated data is not automatically safe for mass assignment. Keep model `$fillable` or `$guarded` rules aligned with the operation, and never add a sensitive attribute to validation merely to make mass assignment convenient.

## Express Conditional Rules Clearly

Use conditional rules such as `Rule::when()`, `required_if`, or `exclude_unless` when they make the condition explicit. Choose the simplest form that remains easy to test.

```php
'company_name' => [
    'string',
    'max:255',
    Rule::when(
        $this->input('account_type') === 'business',
        ['required'],
        ['nullable'],
    ),
],
```

## Add Cross-Field Validation After Base Rules

Use a form request's `after()` method for validation that depends on multiple fields or application state. Avoid expensive queries when prerequisite fields have already failed validation.

```php
public function after(): array
{
    return [
        function (Validator $validator) {
            if ($validator->errors()->hasAny(['product_id', 'quantity'])) {
                return;
            }

            $stock = Product::find($this->integer('product_id'))?->stock;

            if ($stock !== null && $this->integer('quantity') > $stock) {
                $validator->errors()->add('quantity', 'Not enough stock.');
            }
        },
    ];
}
```

Validation against mutable state does not prevent a race between validation and persistence. Enforce inventory, uniqueness, and similar invariants with database constraints, atomic updates, or a database transaction as appropriate.
--- Laravel eloquent ---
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
--- Laravel routing ---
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
--- Laravel style ---
# Convention and Style Best Practices

## Follow Project Naming Conventions

Prefer Laravel's conventions in new code, but preserve an established project convention unless a coordinated rename is worthwhile.

| Element | Convention | Example |
| --- | --- | --- |
| Controller | Singular resource name | `ArticleController` |
| Model | Singular StudlyCase | `User` |
| Table | Plural snake_case | `article_comments` |
| Pivot table | Singular model names in alphabetical order, in snake_case | `article_user` |
| Column | snake_case | `meta_title` |
| Conventional foreign key | Singular model name plus `_id`, in snake_case | `article_id` |
| Resource URI | Plural resource | `articles/1` |
| Route name | Dotted segments; snake_case within a segment when needed | `users.show_active` |
| Method | camelCase | `getAll` |
| Variable | camelCase | `$articlesWithAuthor` |
| Collection | Descriptive and plural | `$activeUsers` |
| Object | Descriptive and singular | `$activeUser` |
| View | kebab-case | `show-filtered.blade.php` |
| Configuration file | snake_case | `google_calendar.php` |
| Enumeration | Singular StudlyCase | `UserType` |

## Prefer Clear, Idiomatic Syntax

Use Laravel helpers and query methods when they communicate intent more directly. Do not shorten code when the result is ambiguous or loses useful type information.

| More verbose | Idiomatic alternative |
| --- | --- |
| `Session::get('cart')` | `session('cart')` |
| `$request->session()->get('cart')` | `session('cart')` |
| `return Redirect::back()` | `return back()` |
| `Carbon::now()` | `now()` |
| `->where('column', '=', 1)` | `->where('column', 1)` |
| `->orderBy('created_at', 'desc')` | `->latest()` |
| `->orderBy('created_at', 'asc')` | `->oldest()` |
| `->first()?->name` | `->value('name')` when only that value is needed |

Use typed request accessors such as `$request->string()`, `$request->integer()`, and `$request->boolean()` when their coercion matches the operation.

## Use Utilities When They Clarify Intent

Laravel's `Str`, `Arr`, `Number`, and `Uri` utilities provide expressive operations and framework-consistent behavior. Prefer them when they are clearer or safer than an equivalent PHP operation, not as an unconditional replacement for every built-in function.

```php
$slug = Str::slug($title);
$short = Str::limit($text, 100);
$class = class_basename(User::class);
$result = Str::of($input)->trim()->replace('_', '-')->lower();
```

Use `Arr` for dot notation and common transformations:

```php
$name = Arr::get($array, 'user.name', 'default');
$public = Arr::only($attributes, ['name', 'email']);
```

Use `Number` for localized display formatting rather than values that will be stored or calculated:

```php
Number::format(1000000);
Number::currency(1500, 'USD');
Number::fileSize(1024 * 1024);
```

Use `Uri` when constructing or transforming a uniform resource identifier (URI) benefits from a structured API:

```php
$uri = Uri::of('https://example.com/search')
    ->withQuery(['q' => 'laravel', 'page' => 1]);
```

Check the documentation for the Laravel version supported by the project before using newer utility classes or methods.

## Keep Presentation Code Maintainable

Prefer the project's asset pipeline, components, and existing conventions for substantial JavaScript and Cascading Style Sheets (CSS). Small page-specific scripts or styles can be reasonable in Blade layouts or stacks; avoid mixing large behavior and style blocks into templates.

Pass server data with an encoding mechanism appropriate to its context. For example, Blade's `Js::from()` safely formats data for JavaScript:

```blade
<script>
    const article = {{ Js::from($article) }};
</script>
```

Data attributes are useful for small scalar values, but serializing a large model into an attribute can expose unnecessary fields and complicate escaping.

## Write Comments That Explain Why

Prefer clear names and small units of code over comments that merely restate an operation. Add concise comments for non-obvious constraints, tradeoffs, workarounds, regular expressions, or external behavior that the code cannot express by itself. Keep comments accurate when behavior changes.

Unhelpful:

```php
// Check whether the query has joins.
if (count((array) $builder->getQuery()->joins) > 0) {
    // ...
}
```

Clearer:

```php
if ($this->hasJoins()) {
    // ...
}
```

exec
/bin/bash -lc "for f in rules/review.md rules/security.md rules/endpoint-tests.md rules/assertions.md rules/test-data.md rules/isolation.md rules/finding-features.md rules/naming.md; do printf '\\n--- testing/%s ---\\n' \""'$f"; sed -n '"'1,280p' \".agents/skills/testing-best-practices/"'$f"; done' in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:

--- testing/rules/review.md ---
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

--- testing/rules/security.md ---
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

--- testing/rules/endpoint-tests.md ---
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

--- testing/rules/assertions.md ---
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

--- testing/rules/test-data.md ---
# Factories and Test Data

## Each Test Makes Its Own Data

Create mutable records inside the test that uses them. This keeps setup visible and lets each test select its factory state.

Use `beforeEach()` only for configuration that applies to every test in the file. Do not create records in it.

## Record Construction

- Use `create()` if the test needs the record in the database.
- Use `make()` only if the test does not need the database. Examples include rendering a notification and testing a value object's behavior.
- Use a named factory state instead of a raw attribute. `User::factory()->unverified()->create()` gives the state meaning; `create(['email_verified_at' => null])` gives only its value.
- Use `for()` or the relationship helper of the project to declare the owner of a record.
- Use `recycle()` if several records must share one parent record.
- Use `sequence()` if several records need different attributes.

```php
$organization = Organization::factory()->onPlan(BillingPlan::PRO)->create();

$environment = Environment::factory()->recycle($organization)->create();

$organizations = Organization::factory()
    ->count(3)
    ->sequence(
        ['created_at' => now()->setSeconds(30)],
        ['created_at' => now()->setSeconds(1)],
    )
    ->create();
```

Create only the records required to arrange the behavior or support an assertion.

## Datasets

Use a dataset when the setup, test body, and assertions remain the same across input values.

```php
it('forbids roles other than admin', function (Role $role) {
    actingAs(User::factory()->hasOrganization($role)->create())
        ->post('/settings')
        ->assertForbidden();
})->with(collect(Role::cases())->reject(fn (Role $role) => $role === Role::ADMIN));
```

Use parameterized tests for:

- enum cases
- roles and plans
- boundary values
- input values that are invalid in the same way
- input and output value pairs

Write separate tests if the cases need a different setup, a different behavior, or different assertions. One test function with a branch in the body is two tests in one function.

Give each dataset case a name that states the difference. A failure then identifies the case without requiring you to count positions.

--- testing/rules/isolation.md ---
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

--- testing/rules/finding-features.md ---
# How to Find Test Framework Features

Pest adds features faster than this skill can list them. Find an existing feature before implementing the behavior by hand.

- Give `search-docs` the capability you need rather than the name of a function you remember. It returns features available in the installed version.
- Fetch `https://pestphp.com/llms.txt` for the complete feature list and additions in each release.
- If a search returns no results, tell the user that the installed version does not provide the feature. Do not write an API that you have not confirmed.

Search for a feature in this table before you write the code by hand.

| Work that you need | Term to search for |
| --- | --- |
| Run one test with many input values | datasets, bound datasets |
| Assert over many values or over a collection | higher-order expectations |
| Remove the same setup from each test in a file | hooks, higher-order tests |
| Apply a convention to the complete codebase | architecture testing |
| Measure if the suite finds a defect | mutation testing |
| Find code with no types | type coverage |
| Reduce the time of a slow suite | parallel, profiling |
| Run one test while you debug | filtering, `--bail`, `--dirty` |

## Built-in Laravel Assertion Methods

Laravel provides assertions for each part of the framework. Fetch `https://laravel.com/framework/docs/testing` for the complete list, and search for an assertion before building a check by hand. Examples include `assertDatabaseHas()`, `assertModelExists()`, `assertSoftDeleted()`, response assertions such as `assertRedirectToRoute()` and `assertJsonPath()`, and fake assertions such as `Queue::assertPushed()` and `Notification::assertSentTo()`.

A hand-built check fails with `false is not true`, which identifies nothing. A framework assertion names the incorrect table, value, or response, so the failure indicates what to fix.

```php
// The failure says that false is not true. Instead of this...
expect(User::where('email', 'taylor@laravel.com')->exists())->toBeTrue();

// Use this... the failure names the table and the attributes that it did not find...
$this->assertDatabaseHas('users', ['email' => 'taylor@laravel.com']);
```

--- testing/rules/naming.md ---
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

codex
Las reglas del repositorio confirman dos puntos relevantes para esta revisión: la restricción debe vivir en el modelo para cubrir consola, panel y cualquier `fill/update`, y las pruebas de Livewire no ejercitan middleware; por tanto verificaré la autorización por separado del cierre de habilidades. Ahora seguiré todos los escritores y lectores del modelo, no solo los cuatro archivos del diff.
exec
/bin/bash -lc 'git diff --unified=80 66ce637 aca9f6a -- app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php' in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
diff --git a/app/Console/Commands/ManageHeadlessTokenCommand.php b/app/Console/Commands/ManageHeadlessTokenCommand.php
index a39784c..821f0d6 100644
--- a/app/Console/Commands/ManageHeadlessTokenCommand.php
+++ b/app/Console/Commands/ManageHeadlessTokenCommand.php
@@ -1,200 +1,207 @@
 <?php
 
 declare(strict_types=1);
 
 namespace App\Console\Commands;
 
 use App\Console\Commands\Concerns\EntradaComoTexto;
 use App\Filament\Resources\HeadlessApiTokenResource;
 use App\Models\HeadlessApiToken;
 use App\Models\User;
 use Illuminate\Console\Command;
+use InvalidArgumentException;
 
 /**
  * Comando Artisan para emitir, listar y revocar tokens de servicio Headless API
  * desde la terminal o desde el arnés de agentes CLI-Anything (`--json`).
  */
 class ManageHeadlessTokenCommand extends Command
 {
     use EntradaComoTexto;
 
     protected $signature = 'hefesto:api-token
         {action=list : Acción a ejecutar (create|list|revoke)}
         {name? : Nombre descriptivo o ID del token}
         {--scopes=read:ssg : Permisos separados por coma (ej. read:ssg,write:cms)}
         {--ips= : Rangos CIDR o IPs permitidas separadas por coma}
         {--actor= : Correo del responsable (atribución declarada); debe tener manage_headless_api_token}
         {--json : Emitir salida estructurada JSON para agentes CLI}';
 
     protected $description = 'Administra los tokens sin sesión de la Headless API (Astro SSG y túneles VPN/Cloudflare)';
 
     public function handle(): int
     {
         $action = strtolower(trim($this->argumentoComoTexto('action')));
         $asJson = (bool) $this->option('json');
 
         if (! in_array($action, ['create', 'list', 'revoke'], true)) {
             return $this->invalidAction($action, $asJson);
         }
 
         $actor = $this->resolverResponsable($asJson);
         if ($actor === null) {
             return self::FAILURE;
         }
 
         return match ($action) {
             'create' => $this->createToken($asJson, $actor),
             'list' => $this->listTokens($asJson),
             default => $this->revokeToken($asJson, $actor),
         };
     }
 
     /**
      * La atribución es declarada, no una prueba de identidad: da trazabilidad,
      * no una barrera contra quien ya tiene shell.
      */
     private function resolverResponsable(bool $asJson): ?User
     {
         $correo = trim($this->opcionComoTexto('actor'));
 
         if ($correo === '') {
             $this->fallar('Indique con --actor el correo de un usuario con permiso para gestionar tokens.', $asJson);
 
             return null;
         }
 
         $usuario = User::query()->where('email', $correo)->first();
 
         if ($usuario === null || ! $usuario->can(HeadlessApiTokenResource::PERMISO)) {
             $this->fallar('El responsable indicado no puede gestionar tokens de la Headless API.', $asJson);
 
             return null;
         }
 
         return $usuario;
     }
 
     private function fallar(string $mensaje, bool $asJson): void
     {
         if ($asJson) {
             $this->line((string) json_encode(['status' => 'error', 'message' => $mensaje], JSON_UNESCAPED_UNICODE));
 
             return;
         }
 
         $this->error($mensaje);
     }
 
     private function registrar(User $actor, HeadlessApiToken $token, string $descripcion): void
     {
         activity()
             ->causedBy($actor)
             ->performedOn($token)
             ->withProperties([
                 'nombre' => $token->name,
                 'permisos' => $token->abilities,
                 'prefijo' => $token->token_prefix,
                 'origen' => 'consola',
             ])
             ->log($descripcion);
     }
 
     private function createToken(bool $asJson, User $actor): int
     {
         $nameArg = $this->argument('name');
         $name = is_string($nameArg) && trim($nameArg) !== '' ? trim($nameArg) : 'astro-ssg-builder';
 
         $scopesRaw = $this->opcionComoTexto('scopes');
         $abilities = array_values(array_filter(array_map('trim', explode(',', $scopesRaw))));
         if ($abilities === []) {
             $abilities = ['read:ssg'];
         }
 
         $ipsRaw = $this->opcionComoTexto('ips');
         $allowedIps = array_values(array_filter(array_map('trim', explode(',', $ipsRaw))));
 
-        $issued = HeadlessApiToken::issue(
-            name: $name,
-            abilities: $abilities,
-            allowedIps: $allowedIps !== [] ? $allowedIps : null,
-        );
+        try {
+            $issued = HeadlessApiToken::issue(
+                name: $name,
+                abilities: $abilities,
+                allowedIps: $allowedIps !== [] ? $allowedIps : null,
+            );
+        } catch (InvalidArgumentException $e) {
+            $this->fallar($e->getMessage(), $asJson);
+
+            return self::FAILURE;
+        }
 
         $token = $issued['token'];
         $this->registrar($actor, $token, 'emisión de token headless');
 
         if ($asJson) {
             $this->line((string) json_encode([
                 'status' => 'created',
                 'id' => $token->id,
                 'name' => $token->name,
                 'token_prefix' => $token->token_prefix,
                 'plain_text_token' => $issued['plainTextToken'],
                 'abilities' => $token->abilities,
                 'allowed_ips' => $token->allowed_ips,
             ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
 
             return self::SUCCESS;
         }
 
         $this->info("Token Headless API creado exitosamente para «{$token->name}».");
         $this->line('Guarda este valor ahora (no volverá a mostrarse):');
         $this->line($issued['plainTextToken']);
 
         return self::SUCCESS;
     }
 
     private function listTokens(bool $asJson): int
     {
         $tokens = HeadlessApiToken::query()
             ->orderByDesc('id')
             ->get()
             ->map(static fn (HeadlessApiToken $t): array => [
                 'id' => $t->id,
                 'name' => $t->name,
                 'prefix' => $t->token_prefix,
                 'abilities' => $t->abilities ?? [],
                 'allowed_ips' => $t->allowed_ips ?? [],
                 'active' => $t->isValid(),
                 'last_used_at' => $t->last_used_at?->toIso8601String(),
                 'revoked_at' => $t->revoked_at?->toIso8601String(),
             ])
             ->values()
             ->all();
 
         if ($asJson) {
             $this->line((string) json_encode([
                 'status' => 'ok',
                 'tokens' => $tokens,
             ], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
 
             return self::SUCCESS;
         }
 
         if ($tokens === []) {
             $this->info('No hay tokens Headless API registrados.');
 
             return self::SUCCESS;
         }
 
         $this->table(
             ['ID', 'Nombre', 'Prefijo', 'Permisos', 'Activo'],
             array_map(static fn (array $row): array => [
                 (string) $row['id'],
                 $row['name'],
                 $row['prefix'],
                 implode(', ', $row['abilities']),
                 $row['active'] ? 'Sí' : 'No',
             ], $tokens),
         );
 
         return self::SUCCESS;
     }
 
     private function revokeToken(bool $asJson, User $actor): int
     {
         $identifier = $this->argument('name');
 
         if (! is_string($identifier) || trim($identifier) === '') {
             if ($asJson) {
                 $this->line((string) json_encode([
                     'status' => 'error',
diff --git a/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php b/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
index 4989918..63bb8c8 100644
--- a/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
+++ b/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
@@ -1,75 +1,105 @@
 <?php
 
 declare(strict_types=1);
 
 namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
 
 use App\Filament\Resources\HeadlessApiTokenResource;
 use App\Models\HeadlessApiToken;
 use Filament\Actions\Action;
 use Filament\Forms\Components\CheckboxList;
 use Filament\Forms\Components\TagsInput;
 use Filament\Forms\Components\TextInput;
 use Filament\Notifications\Notification;
 use Filament\Resources\Pages\ListRecords;
+use InvalidArgumentException;
 
 class ListHeadlessApiTokens extends ListRecords
 {
     protected static string $resource = HeadlessApiTokenResource::class;
 
+    /**
+     * Etiquetas de las habilidades de la lista cerrada del modelo.
+     *
+     * @var array<string, string>
+     */
+    private const ETIQUETAS = [
+        'read:ssg' => 'Lectura SSG (Astro Build)',
+        'write:cms' => 'Escritura CMS',
+    ];
+
+    /**
+     * @return array<string, string>
+     */
+    private static function etiquetasDeHabilidades(): array
+    {
+        $opciones = [];
+        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
+            $opciones[$habilidad] = self::ETIQUETAS[$habilidad];
+        }
+
+        return $opciones;
+    }
+
     protected function getHeaderActions(): array
     {
         return [
             Action::make('issueToken')
                 ->label('Emitir token Headless API')
                 ->icon('heroicon-o-plus')
                 ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
                 ->schema([
                     TextInput::make('name')
                         ->label('Nombre del consumidor')
                         ->required()
                         ->maxLength(255),
                     CheckboxList::make('abilities')
                         ->label('Permisos')
-                        ->options([
-                            'read:ssg' => 'Lectura SSG (Astro Build)',
-                            'write:cms' => 'Escritura CMS',
-                        ])
+                        ->options(self::etiquetasDeHabilidades())
                         ->default(['read:ssg'])
                         ->required(),
                     TagsInput::make('allowed_ips')
                         ->label('CIDRs permitidos (opcional)'),
                 ])
                 ->action(function (array $data): void {
                     $name = isset($data['name']) && is_string($data['name']) ? $data['name'] : 'astro-ssg';
                     /** @var list<string> $abilities */
                     $abilities = isset($data['abilities']) && is_array($data['abilities'])
                         ? array_values(array_filter($data['abilities'], 'is_string'))
                         : ['read:ssg'];
                     /** @var list<string>|null $allowedIps */
                     $allowedIps = isset($data['allowed_ips']) && is_array($data['allowed_ips'])
                         ? array_values(array_filter($data['allowed_ips'], 'is_string'))
                         : null;
 
-                    $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
+                    try {
+                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
+                    } catch (InvalidArgumentException $e) {
+                        Notification::make()
+                            ->title($e->getMessage())
+                            ->danger()
+                            ->send();
+
+                        return;
+                    }
 
                     activity()
                         ->causedBy(auth()->user())
                         ->performedOn($issued['token'])
                         ->withProperties([
                             'nombre' => $name,
                             'permisos' => $abilities,
                             'prefijo' => $issued['token']->token_prefix,
                         ])
                         ->log('emisión de token headless');
 
                     Notification::make()
                         ->title('Token emitido (cópialo ahora)')
                         ->body($issued['plainTextToken'])
                         ->persistent()
                         ->success()
                         ->send();
                 }),
         ];
     }
 }
diff --git a/app/Models/HeadlessApiToken.php b/app/Models/HeadlessApiToken.php
index dffc27b..1e8ca3d 100644
--- a/app/Models/HeadlessApiToken.php
+++ b/app/Models/HeadlessApiToken.php
@@ -1,165 +1,192 @@
 <?php
 
 declare(strict_types=1);
 
 namespace App\Models;
 
 use DateTimeInterface;
 use Illuminate\Database\Eloquent\Model;
 use Illuminate\Support\Carbon;
 use Illuminate\Support\Str;
+use InvalidArgumentException;
 use Symfony\Component\HttpFoundation\IpUtils;
 
 /**
  * Token de servicio sin sesión para el consumo Headless API (Astro SSG, webhooks
  * de reconstrucción y agentes CLI-Anything) sobre VPN o Cloudflare Tunnel.
  *
  * @property int $id
  * @property string $name
  * @property string $token_prefix
  * @property string $token_hash
  * @property array<int, string>|null $abilities
  * @property array<int, string>|null $allowed_ips
  * @property Carbon|null $last_used_at
  * @property Carbon|null $expires_at
  * @property Carbon|null $revoked_at
  * @property Carbon|null $created_at
  * @property Carbon|null $updated_at
  */
 class HeadlessApiToken extends Model
 {
+    /**
+     * Lista cerrada de habilidades que un token puede recibir al emitirse.
+     *
+     * @var list<string>
+     */
+    public const HABILIDADES = ['read:ssg', 'write:cms'];
+
     protected $table = 'headless_api_tokens';
 
     protected $fillable = [
         'name',
         'token_prefix',
         'token_hash',
         'abilities',
         'allowed_ips',
         'last_used_at',
         'expires_at',
         'revoked_at',
     ];
 
     protected $hidden = [
         'token_hash',
     ];
 
     /**
      * @return array<string, string>
      */
     protected function casts(): array
     {
         return [
             'abilities' => 'array',
             'allowed_ips' => 'array',
             'last_used_at' => 'datetime',
             'expires_at' => 'datetime',
             'revoked_at' => 'datetime',
         ];
     }
 
     /**
      * Emite un nuevo token en texto claro (entregado una única vez) y persiste
      * únicamente su resumen SHA-256.
      *
-     * @param  array<int, string>  $abilities
+     * @param  array<int, mixed>  $abilities
      * @param  array<int, string>|null  $allowedIps
      * @return array{plainTextToken: string, token: self}
      */
     public static function issue(
         string $name,
         array $abilities = ['read:ssg'],
         ?array $allowedIps = null,
         ?DateTimeInterface $expiresAt = null,
     ): array {
+        $habilidades = [];
+        foreach ($abilities as $ability) {
+            if (! is_string($ability)) {
+                throw new InvalidArgumentException('Habilidad no permitida: (no es texto)');
+            }
+
+            if (! in_array($ability, self::HABILIDADES, true)) {
+                throw new InvalidArgumentException("Habilidad no permitida: {$ability}");
+            }
+
+            $habilidades[] = $ability;
+        }
+
+        $habilidades = array_values(array_unique($habilidades));
+
+        if ($habilidades === []) {
+            throw new InvalidArgumentException('Un token necesita al menos una habilidad.');
+        }
+
         $secret = Str::random(40);
         $prefix = 'hfs_'.substr($secret, 0, 4);
         $plainTextToken = $prefix.'_'.$secret;
 
         /** @var self $token */
         $token = static::query()->create([
             'name' => $name,
             'token_prefix' => $prefix,
             'token_hash' => hash('sha256', $plainTextToken),
-            'abilities' => array_values(array_unique($abilities)),
+            'abilities' => $habilidades,
             'allowed_ips' => $allowedIps !== null && $allowedIps !== [] ? array_values($allowedIps) : null,
             'expires_at' => $expiresAt,
         ]);
 
         return [
             'plainTextToken' => $plainTextToken,
             'token' => $token,
         ];
     }
 
     /**
      * Busca un token activo, no revocado y no expirado a partir del Bearer recibido.
      */
     public static function findValid(string $plainTextToken): ?self
     {
         $trimmed = trim($plainTextToken);
 
         if ($trimmed === '') {
             return null;
         }
 
         $hash = hash('sha256', $trimmed);
 
         /** @var self|null $candidate */
         $candidate = static::query()
             ->where('token_hash', $hash)
             ->first();
 
         if ($candidate === null || ! $candidate->isValid()) {
             return null;
         }
 
         return $candidate;
     }
 
     /**
      * Determina si el token sigue vigente (ni revocado ni vencido).
      */
     public function isValid(): bool
     {
         if ($this->revoked_at !== null) {
             return false;
         }
 
         if ($this->expires_at !== null && $this->expires_at->isPast()) {
             return false;
         }
 
         return true;
     }
 
     /**
      * Comprueba si el token concede la capacidad solicitada.
      */
     public function allowsAbility(string $ability): bool
     {
         /** @var array<int, string> $abilities */
         $abilities = is_array($this->abilities) ? $this->abilities : [];
 
         return in_array('*', $abilities, true) || in_array($ability, $abilities, true);
     }
 
     /**
      * Comprueba si la IP de origen está dentro de las subredes permitidas del token.
      */
     public function allowsIp(string $ip): bool
     {
         /** @var list<string>|null $allowedIps */
         $allowedIps = is_array($this->allowed_ips) ? array_values(array_filter($this->allowed_ips, 'is_string')) : null;
 
         if ($allowedIps === null || $allowedIps === []) {
             return true;
         }
 
         if ($ip === '') {
             return false;
         }
 
         return IpUtils::checkIp($ip, $allowedIps);
     }
diff --git a/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php b/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
new file mode 100644
index 0000000..6053f0e
--- /dev/null
+++ b/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
@@ -0,0 +1,111 @@
+<?php
+
+declare(strict_types=1);
+
+use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
+use App\Models\HeadlessApiToken;
+use App\Models\User;
+use Database\Seeders\RolesSeeder;
+use Illuminate\Foundation\Testing\RefreshDatabase;
+use Illuminate\Support\Facades\Artisan;
+use Spatie\Permission\PermissionRegistrar;
+
+uses(RefreshDatabase::class);
+
+beforeEach(function () {
+    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
+    app(PermissionRegistrar::class)->forgetCachedPermissions();
+});
+
+function administradorDeHabilidades(): User
+{
+    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
+    $usuario->assignRole('administrator');
+
+    return $usuario;
+}
+
+it('emite con habilidades de la lista', function () {
+    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
+
+    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('rechaza el comodín total', function () {
+    HeadlessApiToken::issue('x', ['*']);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');
+
+it('rechaza una habilidad inventada', function () {
+    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');
+
+it('rechaza la lista vacía', function () {
+    HeadlessApiToken::issue('x', []);
+})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');
+
+it('no deja fila si rechaza', function () {
+    $lanzo = false;
+    try {
+        HeadlessApiToken::issue('x', ['*']);
+    } catch (InvalidArgumentException) {
+        $lanzo = true;
+    }
+
+    expect($lanzo)->toBeTrue()
+        ->and(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('rechaza un elemento que no es texto', function () {
+    HeadlessApiToken::issue('x', ['read:ssg', 5]);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');
+
+it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
+    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('la consola no emite acceso total', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
+        ->expectsOutputToContain('Habilidad no permitida: *')
+        ->assertFailed();
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la consola sigue emitiendo con habilidades válidas', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
+        ->assertSuccessful();
+
+    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('la consola con --json devuelve un error estructurado y ningún token', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
+        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
+        ->doesntExpectOutputToContain('plain_text_token')
+        ->assertFailed();
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la pantalla no emite el comodín ni responde con error 500', function () {
+    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
+    session(['auth.two_factor_verified' => true]);
+    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
+
+    Livewire\Livewire::test(ListHeadlessApiTokens::class)
+        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la pantalla sigue emitiendo con habilidades de la lista', function () {
+    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
+    session(['auth.two_factor_verified' => true]);
+    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
+
+    Livewire\Livewire::test(ListHeadlessApiTokens::class)
+        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
+        ->assertHasNoErrors();
+
+    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
+});

exec
/bin/bash -lc "printf '%s\\n' '--- references ---' && rg -n --glob '"'!*.env'"' --glob '"'!auth.json'"' --glob '"'!storage/**'"' --glob '"'!vendor/**'"' 'HeadlessApiToken|headless_api_tokens|abilities|issue\\(' app routes database tests config bootstrap 2>/dev/null || true && printf '%s\\n' '--- candidate files ---' && rg --files app database routes tests | rg -i 'headless|token|factory|seeder|api|filament' | sort" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- references ---
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:16:        Schema::create('headless_api_tokens', function (Blueprint $table): void {
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:21:            $table->json('abilities');
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:35:        Schema::dropIfExists('headless_api_tokens');
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:41:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:52:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:62:    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:77:    $token = HeadlessApiToken::query()->sole();
tests/Feature/HeadlessBoundarySecurityTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessBoundarySecurityTest.php:24:    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:46:    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
app/Models/HeadlessApiToken.php:22: * @property array<int, string>|null $abilities
app/Models/HeadlessApiToken.php:30:class HeadlessApiToken extends Model
app/Models/HeadlessApiToken.php:39:    protected $table = 'headless_api_tokens';
app/Models/HeadlessApiToken.php:45:        'abilities',
app/Models/HeadlessApiToken.php:62:            'abilities' => 'array',
app/Models/HeadlessApiToken.php:74:     * @param  array<int, mixed>  $abilities
app/Models/HeadlessApiToken.php:78:    public static function issue(
app/Models/HeadlessApiToken.php:80:        array $abilities = ['read:ssg'],
app/Models/HeadlessApiToken.php:85:        foreach ($abilities as $ability) {
app/Models/HeadlessApiToken.php:112:            'abilities' => $habilidades,
app/Models/HeadlessApiToken.php:169:        /** @var array<int, string> $abilities */
app/Models/HeadlessApiToken.php:170:        $abilities = is_array($this->abilities) ? $this->abilities : [];
app/Models/HeadlessApiToken.php:172:        return in_array('*', $abilities, true) || in_array($ability, $abilities, true);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:7:use App\Models\HeadlessApiToken;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:3:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:4:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:53:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:54:    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:55:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:57:    expect(HeadlessApiToken::count())->toBe(0);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:64:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertOk();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:66:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:67:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:70:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:72:        ->and($token->abilities)->toBe(['read:ssg'])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:88:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:89:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:90:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:94:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:100:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:118:    expect($sinPermiso->can(HeadlessApiTokenResource::PERMISO))->toBeFalse()
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:119:        ->and(HeadlessApiTokenResource::puedeGestionar())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:122:    expect(HeadlessApiTokenResource::puedeGestionar())->toBeTrue();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:123:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:125:        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:5:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:6:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:29:    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:31:    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:35:    HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:39:    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:43:    HeadlessApiToken::issue('x', []);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:49:        HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:55:        ->and(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:59:    HeadlessApiToken::issue('x', ['read:ssg', 5]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:63:    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:71:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:78:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:87:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:95:    Livewire\Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:96:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:98:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:106:    Livewire\Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:107:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:110:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php:3:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php:21:    expect(HeadlessApiTokenResource::PERMISO)->toBe('manage_headless_api_token')
tests/Feature/HeadlessApiAutoEndpointsTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessApiAutoEndpointsTest.php:37:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:62:    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:94:    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:135:    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:156:    $issued = HeadlessApiToken::issue('cf-pages-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:186:    $readOnly = HeadlessApiToken::issue('lector-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:187:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:231:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:287:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:367:    $token = HeadlessApiToken::query()->where('name', 'cli-agent-token')->first();
database/seeders/RolesSeeder.php:7:use App\Filament\Resources\HeadlessApiTokenResource;
database/seeders/RolesSeeder.php:56:            HeadlessApiTokenResource::PERMISO,
database/seeders/RolesSeeder.php:65:        $admin->syncPermissions(['access_panel_admin', HeadlessApiTokenResource::PERMISO, ...$this->permisosDeAdministrador()]);
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:5:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:30:    expect(HeadlessApiTokenResource::canAccess())->toBeFalse();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:34:        ->assertDontSee(HeadlessApiTokenResource::getUrl('index'), false);
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:42:    expect(HeadlessApiTokenResource::canAccess())->toBeTrue();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:46:        ->assertSee(HeadlessApiTokenResource::getUrl('index'), false);
tests/Feature/HeadlessListaPermitidaTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessListaPermitidaTest.php:45:    $emitido = HeadlessApiToken::issue('lista-permitida-esquema', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:59:    $emitido = HeadlessApiToken::issue('lista-permitida-recurso', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:139:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/HeadlessListaPermitidaTest.php:214:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/ObservabilidadTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/ObservabilidadTest.php:52:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:68:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:81:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:95:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
app/Providers/Filament/AdminPanelProvider.php:9:use App\Filament\Resources\HeadlessApiTokenResource;
app/Providers/Filament/AdminPanelProvider.php:158:                HeadlessApiTokenResource::class,
app/Filament/Resources/HeadlessApiTokenResource.php:7:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
app/Filament/Resources/HeadlessApiTokenResource.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource.php:24:class HeadlessApiTokenResource extends Resource
app/Filament/Resources/HeadlessApiTokenResource.php:26:    protected static ?string $model = HeadlessApiToken::class;
app/Filament/Resources/HeadlessApiTokenResource.php:67:            CheckboxList::make('abilities')
app/Filament/Resources/HeadlessApiTokenResource.php:90:                TextColumn::make('abilities')->label('Permisos')->badge()->color('info'),
app/Filament/Resources/HeadlessApiTokenResource.php:93:                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
app/Filament/Resources/HeadlessApiTokenResource.php:105:                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
app/Filament/Resources/HeadlessApiTokenResource.php:106:                    ->action(function (HeadlessApiToken $record): void {
app/Filament/Resources/HeadlessApiTokenResource.php:126:            'index' => ListHeadlessApiTokens::route('/'),
app/Console/Commands/ManageHeadlessTokenCommand.php:8:use App\Filament\Resources\HeadlessApiTokenResource;
app/Console/Commands/ManageHeadlessTokenCommand.php:9:use App\Models\HeadlessApiToken;
app/Console/Commands/ManageHeadlessTokenCommand.php:69:        if ($usuario === null || ! $usuario->can(HeadlessApiTokenResource::PERMISO)) {
app/Console/Commands/ManageHeadlessTokenCommand.php:89:    private function registrar(User $actor, HeadlessApiToken $token, string $descripcion): void
app/Console/Commands/ManageHeadlessTokenCommand.php:96:                'permisos' => $token->abilities,
app/Console/Commands/ManageHeadlessTokenCommand.php:109:        $abilities = array_values(array_filter(array_map('trim', explode(',', $scopesRaw))));
app/Console/Commands/ManageHeadlessTokenCommand.php:110:        if ($abilities === []) {
app/Console/Commands/ManageHeadlessTokenCommand.php:111:            $abilities = ['read:ssg'];
app/Console/Commands/ManageHeadlessTokenCommand.php:118:            $issued = HeadlessApiToken::issue(
app/Console/Commands/ManageHeadlessTokenCommand.php:120:                abilities: $abilities,
app/Console/Commands/ManageHeadlessTokenCommand.php:139:                'abilities' => $token->abilities,
app/Console/Commands/ManageHeadlessTokenCommand.php:155:        $tokens = HeadlessApiToken::query()
app/Console/Commands/ManageHeadlessTokenCommand.php:158:            ->map(static fn (HeadlessApiToken $t): array => [
app/Console/Commands/ManageHeadlessTokenCommand.php:162:                'abilities' => $t->abilities ?? [],
app/Console/Commands/ManageHeadlessTokenCommand.php:192:                implode(', ', $row['abilities']),
app/Console/Commands/ManageHeadlessTokenCommand.php:218:        $query = HeadlessApiToken::query();
app/Console/Commands/ManageHeadlessTokenCommand.php:220:        /** @var HeadlessApiToken|null $token */
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:5:namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:7:use App\Filament\Resources\HeadlessApiTokenResource;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:17:class ListHeadlessApiTokens extends ListRecords
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:19:    protected static string $resource = HeadlessApiTokenResource::class;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:37:        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:50:                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:56:                    CheckboxList::make('abilities')
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:66:                    /** @var list<string> $abilities */
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:67:                    $abilities = isset($data['abilities']) && is_array($data['abilities'])
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:68:                        ? array_values(array_filter($data['abilities'], 'is_string'))
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:76:                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:91:                            'permisos' => $abilities,
--- candidate files ---
app/Console/Commands/ManageHeadlessTokenCommand.php
app/Contracts/HeadlessApiExposeable.php
app/Filament/AvatarProviders/AvatarLocalProvider.php
app/Filament/Concerns/TraduceErroresDeContenido.php
app/Filament/Pages/Auth/Ingresar.php
app/Filament/Pages/Componentes.php
app/Filament/Pages/Escritorio.php
app/Filament/Pages/Respaldos.php
app/Filament/Pages/SaludDelSistema.php
app/Filament/Resources/ActivityResource.php
app/Filament/Resources/ActivityResource/Pages/ListActivities.php
app/Filament/Resources/CasoResource.php
app/Filament/Resources/CasoResource/Pages/CreateCaso.php
app/Filament/Resources/CasoResource/Pages/EditCaso.php
app/Filament/Resources/CasoResource/Pages/ListCasos.php
app/Filament/Resources/EntradaResource.php
app/Filament/Resources/EntradaResource/Pages/CreateEntrada.php
app/Filament/Resources/EntradaResource/Pages/EditEntrada.php
app/Filament/Resources/EntradaResource/Pages/ListEntradas.php
app/Filament/Resources/HeadlessApiTokenResource.php
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
app/Filament/Resources/OnboardingTourResource.php
app/Filament/Resources/OnboardingTourResource/Pages/CreateOnboardingTour.php
app/Filament/Resources/OnboardingTourResource/Pages/EditOnboardingTour.php
app/Filament/Resources/OnboardingTourResource/Pages/ListOnboardingTours.php
app/Filament/Resources/OnboardingTourResource/RelationManagers/ProgressRelationManager.php
app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php
app/Filament/Resources/ProyectoResource.php
app/Filament/Resources/ProyectoResource/Pages/CreateProyecto.php
app/Filament/Resources/ProyectoResource/Pages/EditProyecto.php
app/Filament/Resources/ProyectoResource/Pages/ListProyectos.php
app/Filament/Resources/UserResource.php
app/Filament/Resources/UserResource/Pages/CreateUser.php
app/Filament/Resources/UserResource/Pages/EditUser.php
app/Filament/Resources/UserResource/Pages/ListUsers.php
app/Filament/Widgets/ActividadReciente.php
app/Filament/Widgets/EstadoDelSistema.php
app/Filament/Widgets/MovimientoReciente.php
app/Filament/Widgets/RequiereTuAtencion.php
app/Filament/Widgets/WidgetDePanel.php
app/Http/Controllers/Api/V1/AutoFilamentApiController.php
app/Http/Controllers/Api/V1/CmsRebuildWebhookController.php
app/Models/HeadlessApiToken.php
app/Models/HeadlessRebuildOutbox.php
app/Observers/AutoHeadlessRebuildObserver.php
app/Providers/Filament/AdminPanelProvider.php
app/Services/HeadlessApi/CloudflareGitRebuilder.php
app/Services/HeadlessApi/CmsWebhookSignature.php
app/Services/HeadlessApi/FilamentResourceInspector.php
app/Services/HeadlessApi/ObservadoresDeRebuild.php
app/Services/HeadlessApi/ProcessRebuildOutbox.php
app/Services/HeadlessApi/RebuildDeliveryFailed.php
app/Services/PersonaResolver/ApiPersonaResolver.php
database/factories/CasoFactory.php
database/factories/EntradaFactory.php
database/factories/PersonaFactory.php
database/factories/ProyectoFactory.php
database/factories/UserFactory.php
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php
database/migrations/2026_10_29_000002_create_headless_rebuild_outbox_table.php
database/migrations/2026_12_01_200000_dar_permiso_de_tokens_headless_al_administrador.php
database/seeders/DatabaseSeeder.php
database/seeders/OnboardingToursSeeder.php
database/seeders/RolesSeeder.php
routes/api.php
tests/Feature/ApiExigeSegundoFactorTest.php
tests/Feature/HeadlessApiAutoEndpointsTest.php
tests/Feature/HeadlessBoundarySecurityTest.php
tests/Feature/HeadlessListaPermitidaTest.php
tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php
tests/Feature/HeadlessRebuildOutboxComandoTest.php
tests/Feature/HeadlessRebuildOutboxReintentosTest.php
tests/Feature/HeadlessRebuildOutboxRelevoTest.php
tests/Feature/HeadlessRebuildOutboxSkipLockedTest.php
tests/Feature/HeadlessRebuildWebhookTest.php
tests/Feature/SeederSinCuentasDemoTest.php
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php
tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php

exec
/bin/bash -lc "printf '%s\\n' '--- model history/current ---' && git show 66ce637:app/Models/HeadlessApiToken.php | sed -n '1,230p' && printf '%s\\n' '--- resource ---' && sed -n '1,220p' app/Filament/Resources/HeadlessApiTokenResource.php && printf '%s\\n' '--- command remainder ---' && sed -n '180,300p' app/Console/Commands/ManageHeadlessTokenCommand.php && printf '%s\\n' '--- migration ---' && sed -n '1,180p' database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php && printf '%s\\n' '--- middleware ---' && sed -n '1,180p' app/Http/Middleware/EnsureVpnOrTunnelAccess.php && printf '%s\\n' '--- routes/api ---' && sed -n '1,240p' routes/api.php" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
--- model history/current ---
<?php

declare(strict_types=1);

namespace App\Models;

use DateTimeInterface;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\IpUtils;

/**
 * Token de servicio sin sesión para el consumo Headless API (Astro SSG, webhooks
 * de reconstrucción y agentes CLI-Anything) sobre VPN o Cloudflare Tunnel.
 *
 * @property int $id
 * @property string $name
 * @property string $token_prefix
 * @property string $token_hash
 * @property array<int, string>|null $abilities
 * @property array<int, string>|null $allowed_ips
 * @property Carbon|null $last_used_at
 * @property Carbon|null $expires_at
 * @property Carbon|null $revoked_at
 * @property Carbon|null $created_at
 * @property Carbon|null $updated_at
 */
class HeadlessApiToken extends Model
{
    protected $table = 'headless_api_tokens';

    protected $fillable = [
        'name',
        'token_prefix',
        'token_hash',
        'abilities',
        'allowed_ips',
        'last_used_at',
        'expires_at',
        'revoked_at',
    ];

    protected $hidden = [
        'token_hash',
    ];

    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'abilities' => 'array',
            'allowed_ips' => 'array',
            'last_used_at' => 'datetime',
            'expires_at' => 'datetime',
            'revoked_at' => 'datetime',
        ];
    }

    /**
     * Emite un nuevo token en texto claro (entregado una única vez) y persiste
     * únicamente su resumen SHA-256.
     *
     * @param  array<int, string>  $abilities
     * @param  array<int, string>|null  $allowedIps
     * @return array{plainTextToken: string, token: self}
     */
    public static function issue(
        string $name,
        array $abilities = ['read:ssg'],
        ?array $allowedIps = null,
        ?DateTimeInterface $expiresAt = null,
    ): array {
        $secret = Str::random(40);
        $prefix = 'hfs_'.substr($secret, 0, 4);
        $plainTextToken = $prefix.'_'.$secret;

        /** @var self $token */
        $token = static::query()->create([
            'name' => $name,
            'token_prefix' => $prefix,
            'token_hash' => hash('sha256', $plainTextToken),
            'abilities' => array_values(array_unique($abilities)),
            'allowed_ips' => $allowedIps !== null && $allowedIps !== [] ? array_values($allowedIps) : null,
            'expires_at' => $expiresAt,
        ]);

        return [
            'plainTextToken' => $plainTextToken,
            'token' => $token,
        ];
    }

    /**
     * Busca un token activo, no revocado y no expirado a partir del Bearer recibido.
     */
    public static function findValid(string $plainTextToken): ?self
    {
        $trimmed = trim($plainTextToken);

        if ($trimmed === '') {
            return null;
        }

        $hash = hash('sha256', $trimmed);

        /** @var self|null $candidate */
        $candidate = static::query()
            ->where('token_hash', $hash)
            ->first();

        if ($candidate === null || ! $candidate->isValid()) {
            return null;
        }

        return $candidate;
    }

    /**
     * Determina si el token sigue vigente (ni revocado ni vencido).
     */
    public function isValid(): bool
    {
        if ($this->revoked_at !== null) {
            return false;
        }

        if ($this->expires_at !== null && $this->expires_at->isPast()) {
            return false;
        }

        return true;
    }

    /**
     * Comprueba si el token concede la capacidad solicitada.
     */
    public function allowsAbility(string $ability): bool
    {
        /** @var array<int, string> $abilities */
        $abilities = is_array($this->abilities) ? $this->abilities : [];

        return in_array('*', $abilities, true) || in_array($ability, $abilities, true);
    }

    /**
     * Comprueba si la IP de origen está dentro de las subredes permitidas del token.
     */
    public function allowsIp(string $ip): bool
    {
        /** @var list<string>|null $allowedIps */
        $allowedIps = is_array($this->allowed_ips) ? array_values(array_filter($this->allowed_ips, 'is_string')) : null;

        if ($allowedIps === null || $allowedIps === []) {
            return true;
        }

        if ($ip === '') {
            return false;
        }

        return IpUtils::checkIp($ip, $allowedIps);
    }

    /**
     * Revoca inmediatamente el token.
     */
    public function revoke(): void
    {
        $this->forceFill(['revoked_at' => now()])->save();
    }
}
--- resource ---
<?php

declare(strict_types=1);

namespace App\Filament\Resources;

use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
use App\Models\HeadlessApiToken;
use Filament\Actions\Action;
use Filament\Forms\Components\CheckboxList;
use Filament\Forms\Components\TagsInput;
use Filament\Forms\Components\TextInput;
use Filament\Notifications\Notification;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\IconColumn;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/**
 * Gestión desde el panel Filament de los tokens de servicio Headless API
 * para que Astro SSG, webhooks de reconstrucción y túneles privados consuman `/api/v1/*`.
 */
class HeadlessApiTokenResource extends Resource
{
    protected static ?string $model = HeadlessApiToken::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-key';

    protected static string|\UnitEnum|null $navigationGroup = 'Sistema';

    protected static ?string $navigationLabel = 'Tokens Headless API';

    protected static ?string $modelLabel = 'token de API';

    protected static ?string $pluralModelLabel = 'Tokens Headless API';

    protected static ?string $slug = 'headless-api-tokens';

    protected static ?int $navigationSort = 95;

    /**
     * Permiso propio para ver, emitir y revocar tokens de la Headless API (auditoría B1).
     * Lo tiene `administrator` (RolesSeeder y la migración de datos); super_admin pasa por el Gate::before.
     */
    public const PERMISO = 'manage_headless_api_token';

    /** ¿El usuario actual puede ver, emitir y revocar tokens de la Headless API? */
    public static function puedeGestionar(): bool
    {
        return auth()->user()?->can(self::PERMISO) ?? false;
    }

    public static function canViewAny(): bool
    {
        return self::puedeGestionar();
    }

    public static function form(Schema $schema): Schema
    {
        return $schema->columns(2)->components([
            TextInput::make('name')
                ->label('Nombre del consumidor (ej. Astro Cloudflare Pages)')
                ->required()
                ->maxLength(255)
                ->columnSpanFull(),
            CheckboxList::make('abilities')
                ->label('Permisos (Scopes)')
                ->options([
                    'read:ssg' => 'Lectura SSG (Esquema y colecciones para Astro)',
                    'write:cms' => 'Escritura CMS (Crear, actualizar y eliminar registros)',
                    '*' => 'Acceso total Headless API',
                ])
                ->default(['read:ssg'])
                ->required(),
            TagsInput::make('allowed_ips')
                ->label('IPs o subredes CIDR autorizadas (opcional)')
                ->placeholder('100.64.0.0/10')
                ->helperText('Vacío permite cualquier IP que ya haya cruzado la frontera VPN / Cloudflare Tunnel.'),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->defaultSort('id', 'desc')
            ->columns([
                TextColumn::make('name')->label('Nombre')->searchable()->sortable(),
                TextColumn::make('token_prefix')->label('Prefijo')->badge()->color('gray'),
                TextColumn::make('abilities')->label('Permisos')->badge()->color('info'),
                IconColumn::make('activo')
                    ->label('Vigente')
                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
                    ->boolean(),
                TextColumn::make('last_used_at')->label('Último uso')->dateTime('d-m-Y H:i')->placeholder('Nunca'),
                TextColumn::make('created_at')->label('Emitido')->dateTime('d-m-Y H:i'),
            ])
            ->recordActions([
                Action::make('revoke')
                    ->label('Revocar')
                    ->icon('heroicon-o-no-symbol')
                    ->color('danger')
                    ->requiresConfirmation()
                    ->authorize(fn (): bool => self::puedeGestionar())
                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
                    ->action(function (HeadlessApiToken $record): void {
                        $record->revoke();

                        activity()
                            ->causedBy(auth()->user())
                            ->performedOn($record)
                            ->withProperties(['prefijo' => $record->token_prefix])
                            ->log('revocación de token headless');

                        Notification::make()
                            ->title('Token revocado inmediatamente')
                            ->success()
                            ->send();
                    }),
            ]);
    }

    public static function getPages(): array
    {
        return [
            'index' => ListHeadlessApiTokens::route('/'),
        ];
    }
}
--- command remainder ---
        if ($tokens === []) {
            $this->info('No hay tokens Headless API registrados.');

            return self::SUCCESS;
        }

        $this->table(
            ['ID', 'Nombre', 'Prefijo', 'Permisos', 'Activo'],
            array_map(static fn (array $row): array => [
                (string) $row['id'],
                $row['name'],
                $row['prefix'],
                implode(', ', $row['abilities']),
                $row['active'] ? 'Sí' : 'No',
            ], $tokens),
        );

        return self::SUCCESS;
    }

    private function revokeToken(bool $asJson, User $actor): int
    {
        $identifier = $this->argument('name');

        if (! is_string($identifier) || trim($identifier) === '') {
            if ($asJson) {
                $this->line((string) json_encode([
                    'status' => 'error',
                    'message' => 'Debe indicar el nombre o ID del token a revocar.',
                ], JSON_UNESCAPED_UNICODE));
            } else {
                $this->error('Debe indicar el nombre o ID del token a revocar.');
            }

            return self::FAILURE;
        }

        $trimmed = trim($identifier);
        $query = HeadlessApiToken::query();

        /** @var HeadlessApiToken|null $token */
        $token = ctype_digit($trimmed)
            ? $query->where('id', (int) $trimmed)->orWhere('name', $trimmed)->first()
            : $query->where('name', $trimmed)->orWhere('token_prefix', $trimmed)->first();

        if ($token === null) {
            if ($asJson) {
                $this->line((string) json_encode([
                    'status' => 'error',
                    'message' => "No se encontró el token «{$trimmed}».",
                ], JSON_UNESCAPED_UNICODE));
            } else {
                $this->error("No se encontró el token «{$trimmed}».");
            }

            return self::FAILURE;
        }

        $token->revoke();
        $this->registrar($actor, $token, 'revocación de token headless');

        if ($asJson) {
            $this->line((string) json_encode([
                'status' => 'revoked',
                'id' => $token->id,
                'name' => $token->name,
            ], JSON_UNESCAPED_UNICODE));

            return self::SUCCESS;
        }

        $this->info("El token «{$token->name}» ha sido revocado.");

        return self::SUCCESS;
    }

    private function invalidAction(string $action, bool $asJson): int
    {
        if ($asJson) {
            $this->line((string) json_encode([
                'status' => 'error',
                'message' => "Acción no reconocida: {$action}. Use create, list o revoke.",
            ], JSON_UNESCAPED_UNICODE));
        } else {
            $this->error("Acción no reconocida: {$action}. Use create, list o revoke.");
        }

        return self::FAILURE;
    }
}
--- migration ---
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('headless_api_tokens', function (Blueprint $table): void {
            $table->id();
            $table->string('name');
            $table->string('token_prefix', 16)->index();
            $table->string('token_hash', 64)->unique();
            $table->json('abilities');
            $table->json('allowed_ips')->nullable();
            $table->timestamp('last_used_at')->nullable();
            $table->timestamp('expires_at')->nullable();
            $table->timestamp('revoked_at')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('headless_api_tokens');
    }
};
--- middleware ---
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Models\HeadlessApiToken;
use App\Support\Security\TrustedNetwork;
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Candado de frontera Cero-Exposición para el panel administrativo (`/admin`)
 * y la Headless API (`/api/v1/*`).
 *
 * - En modo `admin`: si `headless.vpn_only_admin` está activo, exige que la IP
 *   provenga de la VPN (Tailscale CGNAT `100.64.0.0/10` o CIDRs autorizados).
 * - En modo API (`api`, `read:ssg`, `write:cms`): exige originarse en la VPN
 *   o presentar cabeceras válidas de Cloudflare Access Service Token, además
 *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
 */
class EnsureVpnOrTunnelAccess
{
    public function handle(Request $request, Closure $next, string $mode = 'api'): Response
    {
        if ($mode === 'admin') {
            return $this->handleAdminBoundary($request, $next);
        }

        if ($mode === 'webhook') {
            $boundary = $this->networkBoundary($request);

            return $boundary ?? $next($request);
        }

        return $this->handleApiBoundary($request, $next, $mode);
    }

    private function handleAdminBoundary(Request $request, Closure $next): Response
    {
        // Only an explicit false may disable the boundary. Missing/null config
        // values therefore fail closed as well.
        if (config('headless.vpn_only_admin') === false) {
            return $next($request);
        }

        if (! $this->isTrustedVpnIp((string) $request->ip())) {
            abort(403, 'El panel administrativo sólo es accesible a través de la red privada VPN (Tailscale).');
        }

        return $next($request);
    }

    private function handleApiBoundary(Request $request, Closure $next, string $mode): Response
    {
        if (config('headless.enabled') === false) {
            abort(404);
        }

        $clientIp = (string) $request->ip();

        if (config('headless.require_tunnel_or_vpn_for_api') !== false) {
            $boundary = $this->networkBoundary($request);

            if ($boundary !== null) {
                return $boundary;
            }
        }

        $bearer = $request->bearerToken();

        if (! is_string($bearer) || trim($bearer) === '') {
            return response()->json([
                'error' => 'unauthenticated',
                'message' => 'Se requiere un Bearer token de servicio Headless API válido.',
            ], 401);
        }

        $token = HeadlessApiToken::findValid($bearer);

        if ($token === null) {
            return response()->json([
                'error' => 'invalid_token',
                'message' => 'El token proporcionado es inválido, expiró o fue revocado.',
            ], 401);
        }

        if (! $token->allowsIp($clientIp)) {
            return response()->json([
                'error' => 'ip_not_allowed',
                'message' => 'La dirección IP de origen no está autorizada para este token.',
            ], 403);
        }

        $requiredAbility = $mode === 'api'
            ? ($request->isMethodSafe() ? 'read:ssg' : 'write:cms')
            : $mode;

        if (! $token->allowsAbility($requiredAbility)) {
            return response()->json([
                'error' => 'insufficient_scope',
                'message' => "El token no posee el permiso requerido ({$requiredAbility}).",
            ], 403);
        }

        $token->forceFill(['last_used_at' => now()])->saveQuietly();
        $request->attributes->set('headless_api_token', $token);

        return $next($request);
    }

    private function networkBoundary(Request $request): ?Response
    {
        $clientIp = (string) $request->ip();

        if ($this->isTrustedVpnIp($clientIp) || $this->hasValidCloudflareServiceToken($request)) {
            return null;
        }

        return response()->json([
            'error' => 'network_restricted',
            'message' => 'Acceso permitido sólo por VPN (Tailscale) o Cloudflare Tunnel autenticado.',
        ], 403);
    }

    private function isTrustedVpnIp(string $ip): bool
    {
        if ($ip === '') {
            return false;
        }

        return TrustedNetwork::contains($ip, config('headless.vpn_cidrs', []));
    }

    private function hasValidCloudflareServiceToken(Request $request): bool
    {
        $expectedId = config('headless.cloudflare_access_client_id');
        $expectedSecret = config('headless.cloudflare_access_client_secret');

        if (! is_string($expectedId) || trim($expectedId) === '' || ! is_string($expectedSecret) || trim($expectedSecret) === '') {
            return false;
        }

        $providedId = (string) $request->header('CF-Access-Client-Id', '');
        $providedSecret = (string) $request->header('CF-Access-Client-Secret', '');

        if ($providedId === '' || $providedSecret === '') {
            return false;
        }

        return hash_equals($expectedId, $providedId)
            && hash_equals($expectedSecret, $providedSecret);
    }
}
--- routes/api ---
<?php

use App\Http\Controllers\Api\V1\AutoFilamentApiController;
use App\Http\Controllers\Api\V1\CmsRebuildWebhookController;
use App\Http\Controllers\ObservabilityController;
use App\Http\Controllers\OnboardingController;
use App\Http\Middleware\RequestContextMiddleware;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| API Routes - Onboarding Guiado (Guided Tour)
|--------------------------------------------------------------------------
*/

// El segundo factor va acá también, no solo en el panel: con «auth» a secas, una
// sesión abierta con la contraseña —robada o reutilizada— que nunca pasó por la
// pantalla de verificación llegaba a estos endpoints. Este archivo es el molde que
// copia cada sistema derivado del scaffold: la ruta nueva nace protegida o no nace.
// Y «sin-cache»: estas respuestas llevan datos de la persona que entró y
// ninguna se guarda en el disco del navegador. No lo cubría nadie —el «no-store»
// que ya salía en el panel lo pone Livewire cuando arranca un componente, y un
// controlador corriente como estos no arranca ninguno—, así que era el único
// punto autenticado del andamio que se quedaba en caché.
Route::middleware([RequestContextMiddleware::class, 'web', 'auth', 'mfa', 'sin-cache'])
    ->prefix('onboarding')
    ->name('onboarding.')
    ->group(function () {
        Route::get('/tour', [OnboardingController::class, 'tour'])->name('tour');
        Route::post('/complete', [OnboardingController::class, 'complete'])->name('complete');
        Route::post('/reset', [OnboardingController::class, 'reset'])->name('reset');
    });

Route::post('/v1/webhooks/cms', CmsRebuildWebhookController::class)
    // La firma HMAC autentica el evento; esta frontera impide que el endpoint
    // sea utilizable desde Internet aunque alguien conozca el secreto.
    ->middleware(['throttle:60,1', 'headless.webhook:webhook', 'mfa'])
    ->name('headless.v1.webhooks.cms');

/*
|--------------------------------------------------------------------------
| Headless API v1 - Auto-descubrimiento de Recursos Filament para Astro SSG
|--------------------------------------------------------------------------
*/
Route::middleware([RequestContextMiddleware::class, 'headless.token', 'mfa', 'sin-cache'])
    ->prefix((string) config('headless.api_version', 'v1'))
    ->name('headless.v1.')
    ->group(function (): void {
        Route::get('/openapi.json', [AutoFilamentApiController::class, 'openapi'])->name('openapi');
        Route::get('/schema', [AutoFilamentApiController::class, 'schema'])->name('schema');
        Route::get('/resources/{resource}', [AutoFilamentApiController::class, 'index'])->name('resources.index');
        Route::get('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'show'])->name('resources.show');
        Route::post('/resources/{resource}', [AutoFilamentApiController::class, 'store'])->name('resources.store');
        Route::put('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'update'])->name('resources.update');
        Route::patch('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'update'])->name('resources.patch');
        Route::delete('/resources/{resource}/{slugOrId}', [AutoFilamentApiController::class, 'destroy'])->name('resources.destroy');
    });

/*
 |--------------------------------------------------------------------------
 | Observabilidad operativa
 |--------------------------------------------------------------------------
 |
 | `live` no depende de la base de datos y sirve para comprobar que PHP
 | responde. Readiness y métricas heredan el candado de la Headless API: no
 | convierten el estado interno en una superficie pública.
 */
Route::middleware([RequestContextMiddleware::class, 'mfa'])->group(function (): void {
    Route::get('/health/live', [ObservabilityController::class, 'live'])
        ->name('observability.health.live');

    Route::middleware('headless.token')->group(function (): void {
        Route::get('/health/ready', [ObservabilityController::class, 'ready'])
            ->name('observability.health.ready');
        Route::get('/observability/metrics', [ObservabilityController::class, 'metrics'])
            ->name('observability.metrics');
    });
});

exec
/bin/bash -lc "composer show --direct --format=json 2>/dev/null | sed -n '1,220p' && printf '\\n--- package versions ---\\n' && sed -n '1,220p' package.json && printf '\\n--- status ---\\n' && git status --short --untracked-files=all -- . ':(exclude).env' ':(exclude)auth.json' ':(exclude).superpowers" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 exited 2 in 0ms:
/bin/bash: -c: line 1: unexpected EOF while looking for matching `''

exec
/bin/bash -lc "composer show --direct --format=json 2>/dev/null | sed -n '1,220p'
printf '%s\\n' '--- package versions ---'
sed -n '1,220p' package.json
printf '%s\\n' '--- scoped status ---'
git status --short -- app database routes tests .ai/rules .superpowers/minimax/tokens-habilidades-cerradas-r3/plan.md" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 940ms:
{
    "installed": [
        {
            "name": "bacon/bacon-qr-code",
            "direct-dependency": true,
            "homepage": "https://github.com/Bacon/BaconQrCode",
            "source": "https://github.com/Bacon/BaconQrCode/tree/v3.1.1",
            "version": "v3.1.1",
            "description": "BaconQrCode is a QR code generator for PHP.",
            "abandoned": false
        },
        {
            "name": "barryvdh/laravel-dompdf",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/barryvdh/laravel-dompdf/tree/v3.1.2",
            "version": "v3.1.2",
            "description": "A DOMPDF Wrapper for Laravel",
            "abandoned": false
        },
        {
            "name": "bezhansalleh/filament-shield",
            "direct-dependency": true,
            "homepage": "https://github.com/bezhansalleh/filament-shield",
            "source": "https://github.com/bezhanSalleh/filament-shield/tree/4.2.0",
            "version": "4.2.0",
            "description": "Filament support for `spatie/laravel-permission`.",
            "abandoned": false
        },
        {
            "name": "fakerphp/faker",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/FakerPHP/Faker/tree/v1.24.1",
            "version": "v1.24.1",
            "description": "Faker is a PHP library that generates fake data for you.",
            "abandoned": false
        },
        {
            "name": "filament/filament",
            "direct-dependency": true,
            "homepage": "https://github.com/filamentphp/filament",
            "source": "https://github.com/filamentphp/filament",
            "version": "v5.12.2",
            "description": "An open-source framework for building polished, maintainable business software with Laravel.",
            "abandoned": false
        },
        {
            "name": "filament/upgrade",
            "direct-dependency": true,
            "homepage": "https://github.com/filamentphp/filament",
            "source": "https://github.com/filamentphp/filament",
            "version": "v5.12.2",
            "description": "Upgrade Filament v4 code to Filament v5.",
            "abandoned": false
        },
        {
            "name": "hefesto/laravel-candados",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/buguenocesar92/hefesto-laravel-candados/tree/v0.1.1",
            "version": "v0.1.1",
            "description": "Los candados del ecosistema Hefesto como tests heredables: las reglas que todo sistema tiene que cumplir, escritas una sola vez.",
            "abandoned": false
        },
        {
            "name": "hefesto/laravel-shared",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/buguenocesar92/hefesto-laravel-shared.git",
            "version": "v0.1.0",
            "description": "Base compartida de los sistemas Laravel de Hefesto: módulo de privacidad (Ley 21.719), correo por Microsoft Graph, cifrado, auditoría y candados de seguridad.",
            "abandoned": false
        },
        {
            "name": "hefesto/laravel-ui",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/buguenocesar92/hefesto-laravel-ui.git",
            "version": "v0.1.0",
            "description": "Sistema de diseño y componentes Blade de Hefesto (tokens oklch, temas claro/oscuro, componentes de panel de datos y tema para Filament).",
            "abandoned": false
        },
        {
            "name": "larastan/larastan",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/larastan/larastan/tree/v3.10.0",
            "version": "v3.10.0",
            "description": "Larastan - Discover bugs in your code without running it. A phpstan/phpstan extension for Laravel",
            "abandoned": false
        },
        {
            "name": "laravel/boost",
            "direct-dependency": true,
            "homepage": "https://github.com/laravel/boost",
            "source": "https://github.com/laravel/boost",
            "version": "v2.7.0",
            "description": "Laravel Boost accelerates AI-assisted development by providing the essential context and structure that AI needs to generate high-quality, Laravel-specific code.",
            "abandoned": false
        },
        {
            "name": "laravel/framework",
            "direct-dependency": true,
            "homepage": "https://laravel.com",
            "source": "https://github.com/laravel/framework",
            "version": "v13.44.1",
            "description": "The Laravel Framework.",
            "abandoned": false
        },
        {
            "name": "laravel/octane",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/laravel/octane",
            "version": "v2.19.1",
            "description": "Supercharge your Laravel application's performance.",
            "abandoned": false
        },
        {
            "name": "laravel/pail",
            "direct-dependency": true,
            "homepage": "https://github.com/laravel/pail",
            "source": "https://github.com/laravel/pail",
            "version": "v1.2.7",
            "description": "Easily delve into your Laravel application's log files directly from the command line.",
            "abandoned": false
        },
        {
            "name": "laravel/pennant",
            "direct-dependency": true,
            "homepage": "https://github.com/laravel/pennant",
            "source": "https://github.com/laravel/pennant",
            "version": "v1.26.0",
            "description": "A simple, lightweight library for managing feature flags.",
            "abandoned": false
        },
        {
            "name": "laravel/pint",
            "direct-dependency": true,
            "homepage": "https://laravel.com",
            "source": "https://github.com/laravel/pint",
            "version": "v1.30.5",
            "description": "An opinionated code formatter for PHP.",
            "abandoned": false
        },
        {
            "name": "laravel/sail",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/laravel/sail",
            "version": "v1.67.0",
            "description": "Docker files for running a basic Laravel application.",
            "abandoned": false
        },
        {
            "name": "laravel/tinker",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/laravel/tinker/tree/v3.0.2",
            "version": "v3.0.2",
            "description": "Powerful REPL for the Laravel framework.",
            "abandoned": false
        },
        {
            "name": "league/flysystem-aws-s3-v3",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/thephpleague/flysystem-aws-s3-v3/tree/3.35.3",
            "version": "3.35.3",
            "description": "AWS S3 filesystem adapter for Flysystem.",
            "abandoned": false
        },
        {
            "name": "mockery/mockery",
            "direct-dependency": true,
            "homepage": "https://github.com/mockery/mockery",
            "source": "https://github.com/mockery/mockery",
            "version": "1.6.15",
            "description": "Mockery is a simple yet flexible PHP mock object framework",
            "abandoned": false
        },
        {
            "name": "nunomaduro/collision",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/nunomaduro/collision",
            "version": "v8.9.5",
            "description": "Cli error handling for console/command-line PHP applications.",
            "abandoned": false
        },
        {
            "name": "pestphp/pest",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/pestphp/pest/tree/v4.7.8",
            "version": "v4.7.8",
            "description": "The elegant PHP Testing Framework.",
            "abandoned": false
        },
        {
            "name": "pestphp/pest-plugin-livewire",
            "direct-dependency": true,
            "homepage": null,
            "source": "https://github.com/pestphp/pest-plugin-livewire/tree/v4.1.0",
            "version": "v4.1.0",
            "description": "The Pest Livewire Plugin",
            "abandoned": false
        },
        {
            "name": "phpunit/phpunit",
            "direct-dependency": true,
            "homepage": "https://phpunit.de/",
            "source": "https://github.com/sebastianbergmann/phpunit/tree/12.5.33",
            "version": "12.5.33",
            "description": "The PHP Unit Testing framework.",
            "abandoned": false
        },
        {
            "name": "sentry/sentry-laravel",
--- package versions ---
{
    "private": true,
    "type": "module",
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    },
    "devDependencies": {
        "concurrently": "^10.0.7"
    },
    "dependencies": {
        "@tailwindcss/vite": "^4.3.5",
        "axios": "^1.21.1",
        "driver.js": "^1.14.0",
        "html5-qrcode": "^2.3.8",
        "laravel-vite-plugin": "^3.2.1",
        "motion": "^14.14.0",
        "tailwindcss": "^4.3.3",
        "vite": "^8.3.8"
    }
}
--- scoped status ---

codex
Ya aparecen dos superficies que el diff no cerró: el modelo sigue permitiendo escribir `abilities` por asignación masiva/`fill`/`update`, y el `form()` del recurso aún declara `'*'` aunque la página de emisión nueva no lo muestre. Revisaré ahora si esas superficies son alcanzables y si las pruebas distinguen realmente el código base del arreglo, además de verificar los caminos de API, revocación y auditoría.
exec
/bin/bash -lc "printf '%s\\n' '--- numbered changed files ---'
nl -ba app/Models/HeadlessApiToken.php | sed -n '25,190p'
nl -ba app/Filament/Resources/HeadlessApiTokenResource.php | sed -n '45,125p'
nl -ba app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php | sed -n '1,125p'
nl -ba app/Console/Commands/ManageHeadlessTokenCommand.php | sed -n '95,155p'
printf '%s\\n' '--- auth/resource tests ---'
nl -ba tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php | sed -n '1,180p'
nl -ba tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php | sed -n '1,150p'
printf '%s\\n' '--- all model writes and raw-table writes ---'
rg -n --glob '"'!*.env'"' --glob '"'!auth.json'"' --glob '"'!vendor/**'"' '(->(create|fill|update|forceFill|save)\\(|HeadlessApiToken::|headless_api_tokens|DB::table\\(|Model::unguard|unguard\\()' app database routes tests | sed -n '1,320p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 86ms:
--- numbered changed files ---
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
--- auth/resource tests ---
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
     1	<?php
     2	
     3	declare(strict_types=1);
     4	
     5	use App\Models\HeadlessApiToken;
     6	use App\Models\User;
     7	use Database\Seeders\RolesSeeder;
     8	use Illuminate\Foundation\Testing\RefreshDatabase;
     9	use Illuminate\Support\Facades\Artisan;
    10	use Spatie\Activitylog\Models\Activity;
    11	use Spatie\Permission\Models\Permission;
    12	use Spatie\Permission\PermissionRegistrar;
    13	
    14	uses(RefreshDatabase::class);
    15	
    16	beforeEach(function () {
    17	    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    18	    app(PermissionRegistrar::class)->forgetCachedPermissions();
    19	});
    20	
    21	function responsableDeTokens(string $correo = 'responsable@example.test'): User
    22	{
    23	    $usuario = User::factory()->create(['email' => $correo]);
    24	    $usuario->assignRole('administrator');
    25	
    26	    return $usuario;
    27	}
    28	
    29	it('una acción inválida conserva su error sin pedir --actor', function () {
    30	    $this->artisan('hefesto:api-token', ['action' => 'borrar'])
    31	        ->expectsOutputToContain('Acción no reconocida: borrar')
    32	        ->doesntExpectOutputToContain('--actor')
    33	        ->assertFailed();
    34	});
    35	
    36	it('sin --actor la consola no emite', function () {
    37	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x'])
    38	        ->expectsOutputToContain('Indique con --actor el correo de un usuario con permiso para gestionar tokens.')
    39	        ->assertFailed();
    40	
    41	    expect(HeadlessApiToken::query()->count())->toBe(0);
    42	});
    43	
    44	it('un responsable sin el permiso no emite', function () {
    45	    $usuario = User::factory()->create(['email' => 'consulta@example.test']);
    46	    $usuario->givePermissionTo(Permission::findOrCreate('view_any_user', 'web'));
    47	
    48	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--actor' => 'consulta@example.test'])
    49	        ->expectsOutputToContain('El responsable indicado no puede gestionar tokens de la Headless API.')
    50	        ->assertFailed();
    51	
    52	    expect(HeadlessApiToken::query()->count())->toBe(0);
    53	});
    54	
    55	it('un correo inexistente da el mismo mensaje que un responsable sin permiso', function () {
    56	    $this->artisan('hefesto:api-token', ['action' => 'list', '--actor' => 'nadie@example.test'])
    57	        ->expectsOutputToContain('El responsable indicado no puede gestionar tokens de la Headless API.')
    58	        ->assertFailed();
    59	});
    60	
    61	it('sin responsable válido tampoco revoca', function () {
    62	    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
    63	
    64	    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => 'nadie@example.test'])
    65	        ->assertFailed();
    66	
    67	    expect($token->fresh()?->isValid())->toBeTrue();
    68	});
    69	
    70	it('cada emisión y revocación queda a nombre de su responsable, con propiedades completas y sin secreto', function () {
    71	    $emisor = responsableDeTokens('emisor@example.test');
    72	    $revocador = responsableDeTokens('revocador@example.test');
    73	
    74	    $this->artisan('hefesto:api-token', [
    75	        'action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg', '--actor' => $emisor->email, '--json' => true,
    76	    ])->assertSuccessful();
    77	    $token = HeadlessApiToken::query()->sole();
    78	
    79	    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => $revocador->email])
    80	        ->assertSuccessful();
    81	    expect($token->fresh()?->isValid())->toBeFalse();
    82	
    83	    $emision = Activity::query()->where('description', 'emisión de token headless')->sole();
    84	    $revocacion = Activity::query()->where('description', 'revocación de token headless')->sole();
    85	
    86	    expect($emision->causer_id)->toBe($emisor->id)
    87	        ->and($revocacion->causer_id)->toBe($revocador->id);
    88	
    89	    foreach ([$emision, $revocacion] as $registro) {
    90	        expect($registro->subject_id)->toBe($token->id)
    91	            ->and($registro->properties->get('nombre'))->toBe('astro')
    92	            ->and($registro->properties->get('permisos'))->toBe(['read:ssg'])
    93	            ->and($registro->properties->get('prefijo'))->toBe($token->token_prefix)
    94	            ->and($registro->properties->get('origen'))->toBe('consola')
    95	            ->and(json_encode($registro->properties))->not->toContain((string) $token->token_hash)
    96	            ->and($registro->properties->has('plain_text_token'))->toBeFalse()
    97	            ->and($registro->properties->has('token'))->toBeFalse();
    98	    }
    99	});
   100	
   101	it('el error con --json es un objeto de error y no imprime ningún token', function () {
   102	    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--json' => true])
   103	        ->expectsOutputToContain('"status":"error"')
   104	        ->doesntExpectOutputToContain('plain_text_token')
   105	        ->assertFailed();
   106	});
--- all model writes and raw-table writes ---
app/Models/Persona.php:179:        $this->forceFill([
app/Models/Persona.php:196:        ])->save();
app/Models/Persona.php:214:            $this->forceFill(['fecha_nacimiento' => $anio.'-01-01'])->save();
database/seeders/OnboardingToursSeeder.php:72:            $tour->steps()->create([
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:16:        Schema::create('headless_api_tokens', function (Blueprint $table): void {
database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php:35:        Schema::dropIfExists('headless_api_tokens');
app/Models/HeadlessRebuildOutbox.php:45:        $this->forceFill([
app/Models/HeadlessRebuildOutbox.php:50:        ])->save();
app/Models/HeadlessRebuildOutbox.php:61:        $this->forceFill(['delivered_channels' => $channels])->save();
app/Models/HeadlessRebuildOutbox.php:88:        $this->forceFill([
app/Models/HeadlessRebuildOutbox.php:94:        ])->save();
app/Models/HeadlessRebuildOutbox.php:99:        $this->forceFill([
app/Models/HeadlessRebuildOutbox.php:103:        ])->save();
app/Models/HeadlessRebuildOutbox.php:179:        $this->forceFill([
app/Models/HeadlessRebuildOutbox.php:184:        ])->save();
app/Models/HeadlessRebuildOutbox.php:201:            ->update([
database/migrations/2026_06_02_124830_create_activity_log_table.php:11:        Schema::connection(config('activitylog.database_connection'))->create(config('activitylog.table_name'), function (Blueprint $table) {
database/migrations/2026_09_02_120000_olvidar_los_testigos_de_recordarme.php:30:        DB::table('users')->whereNotNull('remember_token')->update(['remember_token' => null]);
app/Models/HeadlessApiToken.php:39:    protected $table = 'headless_api_tokens';
app/Models/HeadlessApiToken.php:108:        $token = static::query()->create([
app/Models/HeadlessApiToken.php:199:        $this->forceFill(['revoked_at' => now()])->save();
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:19:        $antiguos = DB::table('permissions')->where('name', 'like', '%::%')->get();
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:24:            $gemelo = DB::table('permissions')
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:30:                DB::table('role_has_permissions')->where('permission_id', $gemelo->id)->delete();
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:31:                DB::table('model_has_permissions')->where('permission_id', $gemelo->id)->delete();
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:32:                DB::table('permissions')->where('id', $gemelo->id)->delete();
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:35:            DB::table('permissions')->where('id', $permiso->id)->update(['name' => $nuevo]);
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:43:        DB::table('permissions')
database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php:45:            ->update(['name' => DB::raw("REPLACE(name, 'onboarding_tour', 'onboarding::tour')")]);
tests/Feature/LimpiezaDeDatosOperativosTest.php:42:    $usuario = User::factory()->create();
tests/Feature/LimpiezaDeDatosOperativosTest.php:49:        ->mapWithKeys(fn (string $t): array => [$t => DB::table($t)->count()]);
tests/Feature/LimpiezaDeDatosOperativosTest.php:58:        expect(DB::table($tabla)->count())->toBe($cantidad, "El comando cambió «{$tabla}»");
tests/Feature/CorreoRestablecerContrasenaTest.php:40:    $usuario = User::factory()->create();
tests/Feature/CorreoRestablecerContrasenaTest.php:60:    $usuario = User::factory()->create(['email' => 'funcionaria@ejemplo.test']);
tests/Feature/HeadlessListaPermitidaTest.php:33:    OnboardingTour::query()->create([
tests/Feature/HeadlessListaPermitidaTest.php:45:    $emitido = HeadlessApiToken::issue('lista-permitida-esquema', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:59:    $emitido = HeadlessApiToken::issue('lista-permitida-recurso', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:139:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/HeadlessListaPermitidaTest.php:214:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/RecordarElCorreoNoLaSesionTest.php:32:    $this->usuario = User::factory()->create([
tests/Feature/HeadlessRebuildOutboxComandoTest.php:31:    return HeadlessRebuildOutbox::query()->create(array_merge([
tests/Feature/HeadlessBoundarySecurityTest.php:24:    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:46:    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
tests/Feature/OnboardingControllerTest.php:23:    $this->admin = User::factory()->create();
tests/Feature/OnboardingControllerTest.php:26:    $this->user = User::factory()->create();
tests/Feature/OnboardingControllerTest.php:72:    $otroUser = User::factory()->create(); // no tiene test_role ni admin
tests/Feature/OnboardingControllerTest.php:147:    $otroUser = User::factory()->create();
app/Livewire/VerificarMfa.php:135:        $user->save();
app/Livewire/VerificarMfa.php:253:            $user->save();
tests/Feature/ObservabilidadTest.php:52:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:68:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:81:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:95:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/MfaLimiteReenvioTest.php:30:    $this->usuario = User::factory()->create();
tests/Feature/MfaLimiteReenvioTest.php:45:        $this->usuario->forceFill([
tests/Feature/MfaLimiteReenvioTest.php:48:        ])->save();
tests/Feature/MfaLimiteReenvioTest.php:56:    $this->usuario->forceFill([
tests/Feature/MfaLimiteReenvioTest.php:59:    ])->save();
tests/Feature/CodigoDeRescateTest.php:20:    $usuario = User::factory()->create(['email' => 'jefe@ejemplo.cl']);
tests/Feature/CodigoDeRescateTest.php:31:    $usuario = User::factory()->create(['email' => 'jefe@ejemplo.cl']);
tests/Feature/CodigoDeRescateTest.php:46:    User::factory()->create(['email' => 'jefe@ejemplo.cl']);
tests/Feature/MfaCodeNotificationSeEnviaTest.php:20:    $usuario = User::factory()->create();
tests/Feature/MfaCodeNotificationSeEnviaTest.php:32:    $usuario = User::factory()->create();
tests/Feature/MfaCodeNotificationSeEnviaTest.php:49:    $usuario = User::factory()->create();
tests/Feature/MfaFuerzaBrutaTest.php:23:    $this->usuario = User::factory()->create();
tests/Feature/MfaFuerzaBrutaTest.php:24:    $this->usuario->forceFill([
tests/Feature/MfaFuerzaBrutaTest.php:27:    ])->save();
tests/Feature/Contenido/CasoSlugEstrictoTest.php:9:    Caso::factory()->create(['slug' => "caso\n"]);
tests/Feature/Contenido/EntradaResourceTest.php:20:    $usuario = User::factory()->create();
tests/Feature/Contenido/EntradaResourceTest.php:44:    $entrada = Entrada::factory()->create(['titulo' => ['es' => 'Entrada visible', 'en' => null]]);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:107:        $token->forceFill(['last_used_at' => now()])->saveQuietly();
tests/Feature/InterruptoresDeFeaturesTest.php:41:    $this->actingAs(User::factory()->create());
tests/Feature/InterruptoresDeFeaturesTest.php:44:        ->and(DB::table('features')->where('name', 'asistente-ia')->pluck('scope')->all())
tests/Feature/InterruptoresDeFeaturesTest.php:70:    DB::table('features')->where('name', 'asistente-ia')->update(['value' => json_encode(true)]);
tests/Feature/InterruptoresDeFeaturesTest.php:87:    expect(DB::table('features')->where('name', 'asistente-ia')->count())->toBe(0);
tests/Feature/InterruptoresDeFeaturesTest.php:95:    expect(DB::table('features')->count())->toBe(0);
tests/Feature/RecordarmeNoSaltaLaContrasenaTest.php:35:    $this->usuario = User::factory()->create();
tests/Feature/RecordarmeNoSaltaLaContrasenaTest.php:40:    $this->usuario->forceFill(['remember_token' => Str::random(60)])->save();
tests/Feature/CorreosDeCuentaTest.php:20:    $usuario = User::factory()->create(['email' => 'vecina@ejemplo.cl']);
tests/Feature/CorreosDeCuentaTest.php:38:    $correo = (new RestablecerContrasenaNotification('t'))->toMail(User::factory()->create());
tests/Feature/CorreosDeCuentaTest.php:48:    $correo = (new RestablecerContrasenaNotification('t'))->toMail(User::factory()->create());
tests/Feature/CorreosDeCuentaTest.php:56:    $usuario = User::factory()->create(['email' => 'vecina@ejemplo.cl']);
tests/Feature/CorreosDeCuentaTest.php:81:    $usuario = User::factory()->create(['name' => 'Ana Pérez', 'email' => 'ana@ejemplo.cl']);
tests/Feature/Contenido/EntradaTest.php:11:    $entrada = Entrada::factory()->create([
tests/Feature/Contenido/EntradaTest.php:23:    expect(fn () => Entrada::factory()->create(['slug' => $slug]))->toThrow(ContenidoInvalido::class);
tests/Feature/Contenido/EntradaTest.php:27:    expect(fn () => Entrada::factory()->create([
tests/Feature/Contenido/EntradaTest.php:34:    expect(fn () => Entrada::factory()->publicado()->create([
tests/Feature/Contenido/EntradaTest.php:41:    Entrada::factory()->publicado()->create(['slug' => 'visible']);
tests/Feature/Contenido/EntradaTest.php:42:    Entrada::factory()->create(['slug' => 'borrador', 'cuerpo' => null]);
tests/Feature/Contenido/EntradaTest.php:43:    Entrada::factory()->publicado()->create(['slug' => 'archivada'])
tests/Feature/Contenido/EntradaTest.php:44:        ->update(['estado' => EstadoDeContenido::Archivado]);
tests/Feature/Contenido/ImportarCasosMarkdownTest.php:104:    $publicado = Caso::factory()->create([
tests/Feature/Contenido/CasoResourceTest.php:17:    $usuario = User::factory()->create();
tests/Feature/Contenido/CasoResourceTest.php:35:    $caso = Caso::factory()->create(['titulo' => ['es' => 'Caso visible', 'en' => null]]);
tests/Feature/PoliciesDelPanelTest.php:64:    $usuario = User::factory()->create();
tests/Feature/PoliciesDelPanelTest.php:93:    $cualquiera = User::factory()->create();
tests/Feature/PoliciesDelPanelTest.php:125:    $jefe = User::factory()->create();
tests/Feature/PoliciesDelPanelTest.php:163:    $cualquiera = User::factory()->create();
tests/Feature/PerformanceBenchmarkTest.php:12:    User::factory()->create([
tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php:39:    OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('camino-normal'));
tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php:54:            OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('con-transaccion'));
tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php:74:    expect(fn () => OnboardingTour::query()->create(tourParaAtomicidadDelOutbox('sin-transaccion')))
tests/Feature/Contenido/CasosConTotpTest.php:12:    $usuario = User::factory()->create();
tests/Feature/RegistroDeAccesosTest.php:20:    $usuario = User::factory()->create();
tests/Feature/RegistroDeAccesosTest.php:39:    $usuario = User::factory()->create();
tests/Feature/RegistroDeAccesosTest.php:64:    $usuario = User::factory()->create();
tests/Feature/Contenido/ProyectoTest.php:11:    $proyecto = Proyecto::factory()->create([
tests/Feature/Contenido/ProyectoTest.php:25:    expect(fn () => Proyecto::factory()->create(['slug' => $slug]))->toThrow(ContenidoInvalido::class);
tests/Feature/Contenido/ProyectoTest.php:29:    expect(fn () => Proyecto::factory()->create(['enlaces' => $enlaces]))->toThrow(ContenidoInvalido::class);
tests/Feature/Contenido/ProyectoTest.php:45:    $proyecto = Proyecto::factory()->create([
tests/Feature/Contenido/ProyectoTest.php:53:    expect(Proyecto::factory()->create(['repo_fuente' => ''])->repo_fuente)->toBeNull()
tests/Feature/Contenido/ProyectoTest.php:54:        ->and(Proyecto::factory()->create(['repo_fuente' => 'dueno/repo.nombre-1'])->repo_fuente)->toBe('dueno/repo.nombre-1');
tests/Feature/Contenido/ProyectoTest.php:57:        expect(fn () => Proyecto::factory()->create(['repo_fuente' => $malo]))->toThrow(ContenidoInvalido::class);
tests/Feature/Contenido/ProyectoTest.php:62:    expect(fn () => Proyecto::factory()->create(['orden' => -1]))->toThrow(ContenidoInvalido::class);
tests/Feature/Contenido/ProyectoTest.php:66:    expect(fn () => Proyecto::factory()->publicado()->create([
tests/Feature/Contenido/ProyectoTest.php:73:    Proyecto::factory()->create(['slug' => 'borrador', 'resumen' => null, 'cuerpo' => null]);
tests/Feature/Contenido/ProyectoTest.php:74:    Proyecto::factory()->publicado()->create(['slug' => 'visible']);
tests/Feature/Contenido/ProyectoTest.php:75:    Proyecto::factory()->publicado()->create(['slug' => 'archivado'])
tests/Feature/Contenido/ProyectoTest.php:76:        ->update(['estado' => EstadoDeContenido::Archivado]);
tests/Feature/MuestrarioDeComponentesTest.php:27:    $superAdmin = User::factory()->create();
tests/Feature/MuestrarioDeComponentesTest.php:39:    $superAdmin = User::factory()->create();
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:30:    Caso::factory()->publicado()->create([
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:74:    Caso::factory()->publicado()->create();
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:97:    Caso::factory()->publicado()->create(['slug' => 'b-viejo', 'publicado_en' => '2026-01-01']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:98:    Caso::factory()->publicado()->create(['slug' => 'z-nuevo', 'publicado_en' => '2026-06-01']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:99:    Caso::factory()->publicado()->create(['slug' => 'a-nuevo', 'publicado_en' => '2026-06-01']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:100:    Caso::factory()->create(['slug' => 'borrador']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:101:    Caso::factory()->publicado()->create(['slug' => 'archivado'])
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:102:        ->update(['estado' => EstadoDeContenido::Archivado]);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:111:    User::factory()->create(['email' => 'filtrado@ejemplo.cl', 'name' => 'Nombre Filtrado']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:112:    Caso::factory()->publicado()->create();
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:130:    $caso = Caso::factory()->publicado()->create(['slug' => 'uno']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:133:    $caso->update(['categoria' => 'Otra']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:136:    $caso->update(['categoria' => 'Otra más']);
tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:148:    Caso::factory()->publicado()->create();
tests/Feature/HeadlessApiAutoEndpointsTest.php:29:    OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:37:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:62:    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:86:    $tour = OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:94:    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:126:        OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:135:    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:156:    $issued = HeadlessApiToken::issue('cf-pages-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:186:    $readOnly = HeadlessApiToken::issue('lector-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:187:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:231:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:249:    $tour = OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:269:    OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:276:    OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:287:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:330:    OnboardingTour::query()->create([
tests/Feature/HeadlessApiAutoEndpointsTest.php:355:    $usuario = User::factory()->create();
tests/Feature/HeadlessApiAutoEndpointsTest.php:367:    $token = HeadlessApiToken::query()->where('name', 'cli-agent-token')->first();
tests/Feature/UnaSolaPuertaDeAccesoTest.php:174:    $victima = User::factory()->create(['email' => 'victima@ejemplo.test']);
tests/Feature/UnaSolaPuertaDeAccesoTest.php:177:    $companera = User::factory()->create([
tests/Feature/UnaSolaPuertaDeAccesoTest.php:204:    $victima = User::factory()->create([
tests/Feature/UnaSolaPuertaDeAccesoTest.php:223:    $victima = User::factory()->create([
tests/Feature/Contenido/ProyectoResourceTest.php:21:    $usuario = User::factory()->create();
tests/Feature/Contenido/ProyectoResourceTest.php:45:    $proyecto = Proyecto::factory()->create(['nombre' => ['es' => 'Proyecto visible', 'en' => null]]);
tests/Feature/MfaCorreoEnmascaradoTest.php:26:    $this->usuario = User::factory()->create(['email' => 'carla@example.com']);
tests/Feature/HeadlessRebuildWebhookTest.php:118:    $event = HeadlessRebuildOutbox::query()->create([
tests/Feature/Contenido/CasoTest.php:10:    $caso = Caso::factory()->create([
tests/Feature/Contenido/CasoTest.php:22:    expect(fn () => Caso::factory()->create(['slug' => $slug]))->toThrow(DomainException::class);
tests/Feature/Contenido/CasoTest.php:26:    expect(fn () => Caso::factory()->create([
tests/Feature/Contenido/CasoTest.php:33:    expect(fn () => Caso::factory()->publicado()->create([
tests/Feature/Contenido/CasoTest.php:40:    $caso = Caso::factory()->create([
tests/Feature/Contenido/CasoTest.php:49:    Caso::factory()->publicado()->create(['slug' => 'visible']);
tests/Feature/Contenido/CasoTest.php:50:    Caso::factory()->create(['slug' => 'borrador']);
tests/Feature/Contenido/CasoTest.php:51:    Caso::factory()->publicado()->create(['slug' => 'archivado'])
tests/Feature/Contenido/CasoTest.php:52:        ->update(['estado' => EstadoDeContenido::Archivado]);
tests/Feature/PoliticaDeContenidoTest.php:23:    $jefe = User::factory()->create();
tests/Feature/PoliticaDeContenidoTest.php:256:    $jefe = User::factory()->create();
tests/Feature/ArcopListoTest.php:38:    Persona::factory()->create(['nombres' => 'Ana', 'apellidos' => 'Pérez', 'nro_documento' => '12.345.678-5']);
tests/Feature/ArcopListoTest.php:49:    $persona = Persona::factory()->create(['nombres' => 'Ana', 'apellidos' => 'Pérez', 'nro_documento' => '12.345.678-5']);
tests/Feature/VidaDeSesionTest.php:25:    $this->usuario = User::factory()->create();
tests/Feature/MfaReenvioDeCodigoTest.php:32:    $this->usuario = User::factory()->create(['email' => 'encargada@ejemplo.cl']);
tests/Feature/MfaReenvioDeCodigoTest.php:41:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:44:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:64:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:67:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:82:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:85:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:105:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:108:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:122:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:125:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:127:    $otra = User::factory()->create(['email' => 'otra@ejemplo.cl']);
tests/Feature/MfaReenvioDeCodigoTest.php:128:    $otra->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:131:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:150:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:153:    ])->save();
tests/Feature/MfaReenvioDeCodigoTest.php:172:    $this->usuario->forceFill([
tests/Feature/MfaReenvioDeCodigoTest.php:175:    ])->save();
tests/Feature/EscaladaDeRolesTest.php:54:    $this->delegado = User::factory()->create();
tests/Feature/EscaladaDeRolesTest.php:57:    $this->jefatura = User::factory()->create();
tests/Feature/EscaladaDeRolesTest.php:60:    $this->cuenta = User::factory()->create();
tests/Feature/EscaladaDeRolesTest.php:200:    $this->cuenta->update([
tests/Feature/GateBeforeUnicoTest.php:32:    $jefe = User::factory()->create();
tests/Feature/GateBeforeUnicoTest.php:43:    $funcionario = User::factory()->create();
tests/Feature/PersonaTitularDeDatosTest.php:23:    return Persona::factory()->create(array_merge([
tests/Feature/PersonaTitularDeDatosTest.php:78:    $fila = DB::table('personas')->where('id', $persona->id)->first();
tests/Feature/PersonaTitularDeDatosTest.php:106:    $fila = DB::table('personas')->where('id', $id)->first();
tests/Feature/PersonaTitularDeDatosTest.php:117:    $fila = DB::table('personas')->where('id', $persona->id)->first();
tests/Feature/PersonaTitularDeDatosTest.php:132:    $fila = DB::table('personas')->where('id', $persona->id)->first();
app/Console/Commands/CodigoDeRescate.php:66:            $usuario->save();
app/Filament/Widgets/ActividadReciente.php:59:                fn (): array => DB::table('activity_log')
app/Console/Commands/RebuildOutboxCommand.php:175:        $fila->forceFill([
app/Console/Commands/RebuildOutboxCommand.php:181:        ])->save();
app/Console/Commands/ManageHeadlessTokenCommand.php:118:            $issued = HeadlessApiToken::issue(
app/Console/Commands/ManageHeadlessTokenCommand.php:155:        $tokens = HeadlessApiToken::query()
app/Console/Commands/ManageHeadlessTokenCommand.php:218:        $query = HeadlessApiToken::query();
tests/Feature/ConsoleCommandsTest.php:36:    User::factory()->create();
tests/Feature/ConsoleCommandsTest.php:53:    $user = User::factory()->create([
tests/Feature/PoliciesCubrenTodoTest.php:127:        $sinPermiso = User::factory()->create();
tests/Feature/PoliciesCubrenTodoTest.php:139:        $conPermiso = User::factory()->create();
tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:35:    $this->usuario = User::factory()->create(['password' => Hash::make('la-que-se-filtro')]);
tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php:53:    $usuario->forceFill(['password' => Hash::make('la-nueva-de-verdad')])->save();
app/Console/Commands/CleanData.php:50:                $n = DB::table($t)->count();
tests/Feature/UserResourceEliminacionTest.php:40:    $this->delegado = User::factory()->create();
tests/Feature/UserResourceEliminacionTest.php:48:    $unico = User::factory()->create();
tests/Feature/UserResourceEliminacionTest.php:63:    $primero = User::factory()->create();
tests/Feature/UserResourceEliminacionTest.php:66:    $segundo = User::factory()->create();
tests/Feature/UserResourceEliminacionTest.php:79:    $cualquiera = User::factory()->create();
tests/Feature/MfaCodigoEnPantallaTest.php:29:    $usuario = User::factory()->create();
tests/Feature/MfaCodigoEnPantallaTest.php:48:    $usuario = User::factory()->create();
tests/Feature/PoliciesDeOnboardingTest.php:40:    $this->sinPermisos = User::factory()->create();
tests/Feature/PoliciesDeOnboardingTest.php:43:    $this->editor = User::factory()->create();
tests/Feature/AvatarSinServicioExternoTest.php:27:    $usuario = User::factory()->create(['name' => 'Juana Pérez']);
tests/Feature/AvatarSinServicioExternoTest.php:38:    $usuario = User::factory()->create(['name' => 'Juana Pérez']);
tests/Feature/DisenoConsistenteTest.php:67:    $jefe = User::factory()->create();
app/Console/Commands/CleanOperationalData.php:52:            $n = DB::table($t)->count();
tests/Feature/PantallasAutenticadasSinCacheTest.php:49:    $this->usuario = User::factory()->create();
tests/Feature/WidgetActividadTest.php:42:    $usuario = User::factory()->create();
tests/Feature/WidgetActividadTest.php:88:    DB::table('activity_log')->insert([
tests/Feature/CandadoDeRolAdministradorTest.php:42:    $this->delegado = User::factory()->create();
tests/Feature/CandadoDeRolAdministradorTest.php:45:    $this->jefatura = User::factory()->create();
tests/Feature/CandadoDeRolAdministradorTest.php:48:    $this->cuenta = User::factory()->create();
tests/Feature/CandadoDeRolAdministradorTest.php:108:    $segunda = User::factory()->create();
app/Support/GuardaDeRolAdministrador.php:76:        $quedanOtros = DB::table(config('permission.table_names.model_has_roles', 'model_has_roles'))
app/Console/Commands/ProvisionEnvironment.php:97:            $user->update(['password' => $password]);
tests/Feature/HeadlessRebuildOutboxRelevoTest.php:32:    return HeadlessRebuildOutbox::query()->create([
tests/Feature/MfaBordesDelMontajeTest.php:37:    $usuario = User::factory()->create();
tests/Feature/MfaBordesDelMontajeTest.php:55:    $usuario = User::factory()->create();
app/Filament/Pages/SaludDelSistema.php:173:        $fallados = DB::table((string) config('queue.failed.table', 'failed_jobs'))->count();
app/Filament/Pages/SaludDelSistema.php:199:        $pendientes = DB::table((string) config("queue.connections.{$conexion}.table", 'jobs'))->count();
tests/Feature/HeadlessRebuildOutboxReintentosTest.php:22:    return HeadlessRebuildOutbox::query()->create(array_merge([
tests/Feature/Seguridad/TotpDelPanelTest.php:16:    $usuario = User::factory()->create();
tests/Feature/Seguridad/TotpDelPanelTest.php:42:    $fila = DB::table('users')->where('id', $usuario->id)->first();
tests/Feature/Seguridad/TotpDelPanelTest.php:54:    $usuario->fill(['app_authentication_secret' => 'ATACANTE', 'app_authentication_recovery_codes' => ['x']]);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:23:    $usuario = User::factory()->create(['email' => $correo]);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:41:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:45:    $usuario = User::factory()->create(['email' => 'consulta@example.test']);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:52:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:62:    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:77:    $token = HeadlessApiToken::query()->sole();
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:22:    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:29:    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:35:    HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:39:    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:43:    HeadlessApiToken::issue('x', []);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:49:        HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:55:        ->and(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:59:    HeadlessApiToken::issue('x', ['read:ssg', 5]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:63:    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:71:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:78:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:87:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:98:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:110:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
tests/Feature/LimiteDeIntentosDelPanelTest.php:36:    $this->victima = User::factory()->create(['email' => 'victima@ejemplo.test']);
tests/Feature/LimiteDeIntentosDelPanelTest.php:39:    $this->companera = User::factory()->create([
tests/Feature/LimiteDeIntentosDelPanelTest.php:106:    $this->victima->forceFill(['password' => Hash::make('caballo-correcto-42')])->save();
tests/Feature/LimiteDeIntentosDelPanelTest.php:138:    $this->victima->forceFill(['password' => Hash::make('caballo-correcto-42')])->save();
tests/Feature/LimiteDeIntentosDelPanelTest.php:163:        $persona = User::factory()->create([
tests/Feature/LimiteDeIntentosDelPanelTest.php:173:    $sexta = User::factory()->create([
app/Console/Commands/GeocodeAddresses.php:78:                $record->forceFill([
app/Console/Commands/GeocodeAddresses.php:81:                ])->save();
tests/Feature/PanelComoUnaSolaAplicacionTest.php:23:    $this->jefe = User::factory()->create();
tests/Feature/RespaldosTest.php:27:    $this->jefe = User::factory()->create();
tests/Feature/RespaldosTest.php:39:    $cualquiera = User::factory()->create();
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:37:        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:76:                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
app/Support/VaciarTablas.php:35:                    DB::table($tabla)->delete();
app/Support/VaciarTablas.php:51:                        DB::table($tabla)->delete();
tests/Feature/OnboardingXssTest.php:38:    $this->usuario = User::factory()->create();
app/Filament/Pages/Auth/Ingresar.php:70:        $this->form->fill([
tests/Feature/Seguridad/IngresoConTotpTest.php:25:    $usuario = User::factory()->create([
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:34:    $usuario = User::factory()->create();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:44:    $usuario = User::factory()->create();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:57:    expect(HeadlessApiToken::count())->toBe(0);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:70:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:90:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:125:        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
tests/Feature/EscaladaDePrivilegiosTest.php:30:    $this->gestor = User::factory()->create();
tests/Feature/EscaladaDePrivilegiosTest.php:39:    $jefe = User::factory()->create();
tests/Feature/EscaladaDePrivilegiosTest.php:51:    $victima = User::factory()->create();
tests/Feature/EscaladaDePrivilegiosTest.php:58:    $jefe = User::factory()->create();
tests/Feature/EscaladaDePrivilegiosTest.php:60:    $victima = User::factory()->create();
tests/Feature/PersonaTest.php:17:    Persona::factory()->count(3)->create();
tests/Feature/PersonaTest.php:26:    Persona::factory()->count(5)->create();
tests/Feature/PersonaTest.php:32:    Persona::factory()->conDocumento('12.345.678-9')->create();
tests/Feature/PersonaTest.php:34:    expect(fn () => Persona::factory()->conDocumento('123456789')->create())
tests/Feature/PersonaTest.php:39:    $persona = Persona::factory()->conDocumento('12.345.678-9')->create();
tests/Feature/PersonaTest.php:44:    $norm = DB::table('personas')->where('id', $persona->id)->value('nro_documento_norm');
tests/Feature/PersonaTest.php:50:    $persona = Persona::factory()->conDocumento('12.345.678-9')->create();
tests/Feature/PersonaTest.php:58:    $persona = Persona::factory()->create([
tests/Feature/PersonaTest.php:79:    Persona::factory()->create(['telefono' => '+56 9 1111 2222']);
tests/Feature/PersonaTest.php:87:    Persona::factory()->count(2)->create(['nombre_completo' => 'María González']);
tests/Feature/PersonaTest.php:96:    $escrito = Persona::factory()->conDocumento()->create();
tests/Feature/PersonaTest.php:97:    $verificado = Persona::factory()->acreditada()->create();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:24:    $usuario = User::factory()->create();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:38:    $usuario = User::factory()->create();
app/Filament/Resources/HeadlessApiTokenResource.php:26:    protected static ?string $model = HeadlessApiToken::class;
tests/Feature/MfaExencionesTest.php:35:    $usuario = User::factory()->create();
tests/Feature/MfaExencionesTest.php:62:    $usuario = User::factory()->create();
tests/Feature/MfaExencionesTest.php:73:    $usuario = User::factory()->create();
tests/Feature/SaludDelSistemaTest.php:24:    $this->jefe = User::factory()->create();
tests/Feature/SaludDelSistemaTest.php:106:    $cualquiera = User::factory()->create();
tests/Feature/ApiExigeSegundoFactorTest.php:29:    $this->usuario = User::factory()->create();

exec
/bin/bash -lc "rg -n --glob '*.php' --glob '"'!vendor/**'"' 'function administradorDeHabilidades|function conAppDeAutenticacion|HABILIDADES|\\[\\x27\\*\\x27\\]|\\*.*abilities|abilities.*\\*' app database routes tests | sed -n '1,260p'
printf '%s\\n' '--- current route middleware registrations ---'
rg -n --glob '"'!*.env'"' --glob '"'!auth.json'"' 'headless\\.token|EnsureVpnOrTunnelAccess|HeadlessApiToken' app bootstrap routes config | sed -n '1,260p'
printf '%s\\n' '--- changed commit metadata ---'
git log --oneline --decorate --max-count=8 aca9f6a
printf '%s\\n' '--- baseline resource page map ---'
git show 66ce637:app/Filament/Resources/HeadlessApiTokenResource.php | nl -ba | sed -n '55,140p'
printf '%s\\n' '--- baseline page ---'
git show 66ce637:app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php | nl -ba | sed -n '1,120p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 82ms:
tests/Pest.php:82:function conAppDeAutenticacion(User $usuario): User
app/Models/HeadlessApiToken.php:22: * @property array<int, string>|null $abilities
app/Models/HeadlessApiToken.php:37:    public const HABILIDADES = ['read:ssg', 'write:cms'];
app/Models/HeadlessApiToken.php:74:     * @param  array<int, mixed>  $abilities
app/Models/HeadlessApiToken.php:90:            if (! in_array($ability, self::HABILIDADES, true)) {
app/Models/HeadlessApiToken.php:169:        /** @var array<int, string> $abilities */
app/Models/HeadlessApiToken.php:172:        return in_array('*', $abilities, true) || in_array($ability, $abilities, true);
tests/Feature/ProxiesDeConfianzaTest.php:100:    config(['proxies.confiables' => ['*']]);
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:37:        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:66:                    /** @var list<string> $abilities */
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:20:function administradorDeHabilidades(): User
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:35:    HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:49:        HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:63:    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:96:        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
--- current route middleware registrations ---
routes/api.php:45:Route::middleware([RequestContextMiddleware::class, 'headless.token', 'mfa', 'sin-cache'])
routes/api.php:72:    Route::middleware('headless.token')->group(function (): void {
app/Models/HeadlessApiToken.php:30:class HeadlessApiToken extends Model
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:7:use App\Models\HeadlessApiToken;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:23:class EnsureVpnOrTunnelAccess
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
bootstrap/app.php:6:use App\Http\Middleware\EnsureVpnOrTunnelAccess;
bootstrap/app.php:144:            'headless.token' => EnsureVpnOrTunnelAccess::class,
bootstrap/app.php:145:            'vpn.admin' => EnsureVpnOrTunnelAccess::class,
bootstrap/app.php:146:            'headless.webhook' => EnsureVpnOrTunnelAccess::class,
app/Providers/Filament/AdminPanelProvider.php:9:use App\Filament\Resources\HeadlessApiTokenResource;
app/Providers/Filament/AdminPanelProvider.php:16:use App\Http\Middleware\EnsureVpnOrTunnelAccess;
app/Providers/Filament/AdminPanelProvider.php:158:                HeadlessApiTokenResource::class,
app/Providers/Filament/AdminPanelProvider.php:213:                EnsureVpnOrTunnelAccess::class.':admin',
app/Filament/Resources/HeadlessApiTokenResource.php:7:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
app/Filament/Resources/HeadlessApiTokenResource.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource.php:24:class HeadlessApiTokenResource extends Resource
app/Filament/Resources/HeadlessApiTokenResource.php:26:    protected static ?string $model = HeadlessApiToken::class;
app/Filament/Resources/HeadlessApiTokenResource.php:93:                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
app/Filament/Resources/HeadlessApiTokenResource.php:105:                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
app/Filament/Resources/HeadlessApiTokenResource.php:106:                    ->action(function (HeadlessApiToken $record): void {
app/Filament/Resources/HeadlessApiTokenResource.php:126:            'index' => ListHeadlessApiTokens::route('/'),
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:5:namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:7:use App\Filament\Resources\HeadlessApiTokenResource;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:17:class ListHeadlessApiTokens extends ListRecords
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:19:    protected static string $resource = HeadlessApiTokenResource::class;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:37:        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:50:                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:76:                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
app/Console/Commands/ManageHeadlessTokenCommand.php:8:use App\Filament\Resources\HeadlessApiTokenResource;
app/Console/Commands/ManageHeadlessTokenCommand.php:9:use App\Models\HeadlessApiToken;
app/Console/Commands/ManageHeadlessTokenCommand.php:69:        if ($usuario === null || ! $usuario->can(HeadlessApiTokenResource::PERMISO)) {
app/Console/Commands/ManageHeadlessTokenCommand.php:89:    private function registrar(User $actor, HeadlessApiToken $token, string $descripcion): void
app/Console/Commands/ManageHeadlessTokenCommand.php:118:            $issued = HeadlessApiToken::issue(
app/Console/Commands/ManageHeadlessTokenCommand.php:155:        $tokens = HeadlessApiToken::query()
app/Console/Commands/ManageHeadlessTokenCommand.php:158:            ->map(static fn (HeadlessApiToken $t): array => [
app/Console/Commands/ManageHeadlessTokenCommand.php:218:        $query = HeadlessApiToken::query();
app/Console/Commands/ManageHeadlessTokenCommand.php:220:        /** @var HeadlessApiToken|null $token */
--- changed commit metadata ---
aca9f6a (HEAD -> fix/auditoria-tokens-api-r3) fix(seguridad): los tokens de la Headless API solo admiten habilidades de una lista cerrada
fa88ded test(seguridad): las habilidades de los tokens headless deben salir de una lista cerrada
66ce637 fix(seguridad): la consola de tokens headless exige un responsable con permiso y deja bitácora
78b9140 test(seguridad): el menú del panel no muestra los tokens headless a quien no tiene el permiso
82e4c1b Ver, emitir y revocar tokens de la Headless API exige manage_headless_api_token y queda en la bitácora
849fc78 Permiso propio manage_headless_api_token para tokens de la Headless API, solo para administrator
acd9575 (feature/proyectos-y-entradas) La prueba de cobertura de policies cuenta las dos nuevas
cad6f46 Agrega la bitácora con el modelo Entrada y su pantalla en el panel
--- baseline resource page map ---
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
--- baseline page ---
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
    15	
    16	class ListHeadlessApiTokens extends ListRecords
    17	{
    18	    protected static string $resource = HeadlessApiTokenResource::class;
    19	
    20	    protected function getHeaderActions(): array
    21	    {
    22	        return [
    23	            Action::make('issueToken')
    24	                ->label('Emitir token Headless API')
    25	                ->icon('heroicon-o-plus')
    26	                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
    27	                ->schema([
    28	                    TextInput::make('name')
    29	                        ->label('Nombre del consumidor')
    30	                        ->required()
    31	                        ->maxLength(255),
    32	                    CheckboxList::make('abilities')
    33	                        ->label('Permisos')
    34	                        ->options([
    35	                            'read:ssg' => 'Lectura SSG (Astro Build)',
    36	                            'write:cms' => 'Escritura CMS',
    37	                        ])
    38	                        ->default(['read:ssg'])
    39	                        ->required(),
    40	                    TagsInput::make('allowed_ips')
    41	                        ->label('CIDRs permitidos (opcional)'),
    42	                ])
    43	                ->action(function (array $data): void {
    44	                    $name = isset($data['name']) && is_string($data['name']) ? $data['name'] : 'astro-ssg';
    45	                    /** @var list<string> $abilities */
    46	                    $abilities = isset($data['abilities']) && is_array($data['abilities'])
    47	                        ? array_values(array_filter($data['abilities'], 'is_string'))
    48	                        : ['read:ssg'];
    49	                    /** @var list<string>|null $allowedIps */
    50	                    $allowedIps = isset($data['allowed_ips']) && is_array($data['allowed_ips'])
    51	                        ? array_values(array_filter($data['allowed_ips'], 'is_string'))
    52	                        : null;
    53	
    54	                    $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
    55	
    56	                    activity()
    57	                        ->causedBy(auth()->user())
    58	                        ->performedOn($issued['token'])
    59	                        ->withProperties([
    60	                            'nombre' => $name,
    61	                            'permisos' => $abilities,
    62	                            'prefijo' => $issued['token']->token_prefix,
    63	                        ])
    64	                        ->log('emisión de token headless');
    65	
    66	                    Notification::make()
    67	                        ->title('Token emitido (cópialo ahora)')
    68	                        ->body($issued['plainTextToken'])
    69	                        ->persistent()
    70	                        ->success()
    71	                        ->send();
    72	                }),
    73	        ];
    74	    }
    75	}

exec
/bin/bash -lc "sed -n '1,300p' app/Http/Controllers/Api/V1/AutoFilamentApiController.php
printf '%s\\n' '--- resource exposure/service rules ---'
sed -n '1,300p' app/Services/HeadlessApi/FilamentResourceInspector.php
sed -n '1,260p' app/Contracts/HeadlessApiExposeable.php
printf '%s\\n' '--- relevant endpoint assertions ---'
rg -n -C 4 'token_hash|plainTextToken|plain_text_token|abilities|insufficient_scope|HeadlessApiToken' tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/ObservabilidadTest.php tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php | sed -n '1,340p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api\V1;

use App\Http\Controllers\Controller;
use App\Services\HeadlessApi\FilamentResourceInspector;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

/**
 * Controlador Headless API (`/api/v1/*`) que expone automáticamente los recursos
 * de Filament y su esquema de rutas estáticas/dinámicas para Astro SSG.
 *
 * @phpstan-import-type ResourceDescriptor from FilamentResourceInspector
 */
class AutoFilamentApiController extends Controller
{
    public function __construct(
        private readonly FilamentResourceInspector $inspector,
    ) {}

    /**
     * Devuelve el esquema completo de recursos Filament expuestos y sus claves
     * para que Astro (`getStaticPaths()`) genere páginas dinámicas automáticamente.
     */
    public function schema(): JsonResponse
    {
        $descriptors = $this->inspector->discover();
        $resourcesPayload = [];

        foreach ($descriptors as $slug => $descriptor) {
            $modelClass = $descriptor['model_class'];
            $slugKey = $descriptor['slug_key'];
            /** @var Model $modelInstance */
            $modelInstance = new $modelClass;
            $primaryKey = $modelInstance->getKeyName();

            /** @var Builder<Model> $query */
            $query = $modelClass::query();
            $this->applyPublicationFilter($query, $descriptor);
            $count = (clone $query)->count();

            $columnsToSelect = array_values(array_unique([$primaryKey, $slugKey]));
            $staticPaths = (clone $query)
                ->select($columnsToSelect)
                ->limit(500)
                ->get()
                ->map(static function (Model $record) use ($slugKey, $primaryKey): string {
                    $val = $record->getAttribute($slugKey) ?? $record->getAttribute($primaryKey);

                    return is_scalar($val) ? (string) $val : '';
                })
                ->filter(static fn (string $v): bool => $v !== '')
                ->unique()
                ->values()
                ->all();

            $resourcesPayload[] = [
                'slug' => $descriptor['slug'],
                'aliases' => $descriptor['aliases'],
                'model' => $descriptor['model_name'],
                'label' => $descriptor['label'],
                'plural_label' => $descriptor['plural_label'],
                'slug_key' => $slugKey,
                'fields' => $descriptor['fields'],
                'count' => $count,
                'static_paths' => $staticPaths,
                'endpoints' => [
                    'collection' => $this->apiPath("resources/{$slug}"),
                    'item_template' => $this->apiPath("resources/{$slug}/{slug}"),
                ],
            ];
        }

        return response()->json([
            'version' => '1.0',
            'api_version' => (string) config('headless.api_version', 'v1'),
            'contract_version' => (string) config('headless.contract_version', '1.0.0'),
            'generated_at' => now()->toIso8601String(),
            'resources' => $resourcesPayload,
        ]);
    }

    /**
     * Devuelve el contrato OpenAPI versionado que describe esta API headless.
     * El documento vive en schemas/openapi para poder validarse y versionarse
     * junto al código, sin depender de un paquete de runtime.
     */
    public function openapi(): JsonResponse
    {
        $path = base_path('schemas/openapi/headless-'.config('headless.api_version', 'v1').'.json');

        if (! is_file($path)) {
            return response()->json([
                'error' => 'openapi_contract_not_found',
                'message' => 'No existe el contrato OpenAPI para la versión configurada.',
            ], 500);
        }

        $document = json_decode((string) file_get_contents($path), true);

        if (! is_array($document)) {
            return response()->json([
                'error' => 'openapi_contract_invalid',
                'message' => 'El contrato OpenAPI no contiene JSON válido.',
            ], 500);
        }

        return response()->json($document)
            ->header('Content-Type', 'application/vnd.oai.openapi+json;version=3.1');
    }

    /**
     * Lista los registros de un recurso Filament expuesto.
     */
    public function index(Request $request, string $resource): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        $modelClass = $descriptor['model_class'];
        /** @var Model $instance */
        $instance = new $modelClass;

        /** @var Builder<Model> $query */
        $query = $modelClass::query();
        $this->applyPublicationFilter($query, $descriptor);

        /** @var mixed $filters */
        $filters = $request->query('filter', []);
        if (is_array($filters)) {
            foreach ($filters as $field => $value) {
                if (is_string($field) && in_array($field, $descriptor['fields'], true) && is_scalar($value)) {
                    $query->where($field, (string) $value);
                }
            }
        }

        $limit = max(1, min(200, (int) $request->integer('limit', 50)));
        $total = (clone $query)->count();
        $page = max(1, (int) $request->integer('page', 1));
        $lastPage = max(1, (int) ceil($total / $limit));

        $items = $query
            ->orderByDesc($instance->getKeyName())
            ->forPage($page, $limit)
            ->get()
            ->map(fn (Model $record): array => $this->inspector->serializeRecord($record, $descriptor))
            ->values()
            ->all();

        return response()->json([
            'resource' => $descriptor['slug'],
            'slug_key' => $descriptor['slug_key'],
            'fields' => $descriptor['fields'],
            'total' => $total,
            'page' => $page,
            'per_page' => $limit,
            'last_page' => $lastPage,
            'data' => $items,
        ]);
    }

    /**
     * Obtiene un registro individual por su columna `slug_key` o su llave primaria.
     */
    public function show(string $resource, string $slugOrId): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        $record = $this->findModelRecord($descriptor, $slugOrId, true);

        if ($record === null) {
            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
        }

        return response()->json([
            'resource' => $descriptor['slug'],
            'data' => $this->inspector->serializeRecord($record, $descriptor),
        ]);
    }

    /**
     * Crea un nuevo registro en el recurso Filament expuesto (requiere scope `write:cms`).
     */
    public function store(Request $request, string $resource): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        if (! $this->isWritable($descriptor)) {
            return $this->writeForbiddenResponse($descriptor['slug']);
        }

        $modelClass = $descriptor['model_class'];
        /** @var Model $instance */
        $instance = new $modelClass;
        $fillable = $instance->getFillable();

        /** @var array<string, mixed> $payload */
        $payload = $request->only($fillable);

        /** @var Model $created */
        $created = $modelClass::query()->create($payload);

        return response()->json([
            'resource' => $descriptor['slug'],
            'data' => $this->inspector->serializeRecord($created, $descriptor),
        ], 201);
    }

    /**
     * Actualiza un registro existente en el recurso Filament expuesto (requiere scope `write:cms`).
     */
    public function update(Request $request, string $resource, string $slugOrId): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        if (! $this->isWritable($descriptor)) {
            return $this->writeForbiddenResponse($descriptor['slug']);
        }

        $record = $this->findModelRecord($descriptor, $slugOrId);

        if ($record === null) {
            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
        }

        /** @var array<string, mixed> $payload */
        $payload = $request->only($record->getFillable());
        $record->fill($payload);
        $record->save();

        return response()->json([
            'resource' => $descriptor['slug'],
            'data' => $this->inspector->serializeRecord($record, $descriptor),
        ]);
    }

    /**
     * Elimina un registro existente del recurso Filament expuesto (requiere scope `write:cms`).
     */
    public function destroy(string $resource, string $slugOrId): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        if (! $this->isWritable($descriptor)) {
            return $this->writeForbiddenResponse($descriptor['slug']);
        }

        $record = $this->findModelRecord($descriptor, $slugOrId);

        if ($record === null) {
            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
        }

        $record->delete();

        return response()->json([
            'resource' => $descriptor['slug'],
            'deleted' => true,
            'key' => $slugOrId,
        ]);
    }

    /**
     * @param  ResourceDescriptor  $descriptor
     */
    private function findModelRecord(
        array $descriptor,
        string $slugOrId,
        bool $publishedOnly = false,
    ): ?Model {
        $modelClass = $descriptor['model_class'];
        /** @var Model $instance */
        $instance = new $modelClass;
        $slugKey = $descriptor['slug_key'];
--- resource exposure/service rules ---
<?php

declare(strict_types=1);

namespace App\Services\HeadlessApi;

use App\Contracts\HeadlessApiExposeable;
use Filament\Resources\Resource;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Str;
use ReflectionClass;

/**
 * Descubre automáticamente los recursos de Filament (`app/Filament/Resources`)
 * y construye sus descriptores de esquema para que la Headless API y Astro SSG
 * generen rutas estáticas y dinámicas (`getStaticPaths()`) publicando solo los
 * recursos de `headless.allowed_resources` (fallo cerrado).
 *
 * @phpstan-type ResourceDescriptor array{
 *     slug: string,
 *     aliases: list<string>,
 *     resource_class: class-string<Resource>|null,
 *     model_class: class-string<Model>,
 *     model_name: string,
 *     label: string,
 *     plural_label: string,
 *     slug_key: string,
 *     fields: list<string>
 * }
 */
class FilamentResourceInspector
{
    /**
     * Atributos que jamás se exponen por la API Headless bajo ninguna circunstancia.
     *
     * @var list<string>
     */
    private const SENSITIVE_ATTRIBUTES = [
        'password',
        'remember_token',
        'two_factor_secret',
        'two_factor_recovery_codes',
        'two_factor_code',
        'two_factor_expires_at',
        'token_hash',
    ];

    /**
     * Descubre todos los recursos Filament y modelos adicionales expuestos por la API.
     *
     * @return array<string, ResourceDescriptor>
     */
    public function discover(): array
    {
        /** @var array<string, ResourceDescriptor> $discovered */
        $discovered = [];

        foreach ($this->scanFilamentResourceClasses() as $resourceClass) {
            $modelClass = $resourceClass::getModel();

            if (! class_exists($modelClass) || ! is_subclass_of($modelClass, Model::class)) {
                continue;
            }

            $descriptor = $this->buildDescriptor($modelClass, $resourceClass);

            if (! $this->isExposed($descriptor)) {
                continue;
            }

            $discovered[$descriptor['slug']] = $descriptor;
        }

        /** @var mixed $extraModels */
        $extraModels = config('headless.extra_models', []);

        if (is_array($extraModels)) {
            foreach ($extraModels as $key => $modelCandidate) {
                $modelClass = is_string($modelCandidate) ? $modelCandidate : null;

                if ($modelClass === null || ! class_exists($modelClass) || ! is_subclass_of($modelClass, Model::class)) {
                    continue;
                }

                $customSlug = is_string($key) && $key !== '' ? Str::kebab($key) : null;
                $descriptor = $this->buildDescriptor($modelClass, null, $customSlug);

                if (! $this->isExposed($descriptor)) {
                    continue;
                }

                $discovered[$descriptor['slug']] = $descriptor;
            }
        }

        ksort($discovered);

        return $discovered;
    }

    /**
     * Busca un descriptor de recurso por su slug canónico o cualquiera de sus alias.
     *
     * @return ResourceDescriptor|null
     */
    public function findResource(string $slug): ?array
    {
        $normalized = Str::kebab(trim($slug));
        $resources = $this->discover();

        if (isset($resources[$normalized])) {
            return $resources[$normalized];
        }

        foreach ($resources as $descriptor) {
            if (in_array($normalized, $descriptor['aliases'], true)) {
                return $descriptor;
            }
        }

        return null;
    }

    /**
     * Busca el descriptor asociado a una clase de modelo Eloquent.
     *
     * @param  class-string<Model>  $modelClass
     * @return ResourceDescriptor|null
     */
    public function findByModelClass(string $modelClass): ?array
    {
        foreach ($this->discover() as $descriptor) {
            if ($descriptor['model_class'] === $modelClass) {
                return $descriptor;
            }
        }

        return null;
    }

    /**
     * Serializa un registro de un recurso filtrando estrictamente los atributos ocultos o sensibles.
     *
     * @param  ResourceDescriptor  $descriptor
     * @return array<string, mixed>
     */
    public function serializeRecord(Model $record, array $descriptor): array
    {
        $raw = $record->attributesToArray();
        $hidden = array_merge($record->getHidden(), self::SENSITIVE_ATTRIBUTES);
        $allowedFields = $descriptor['fields'];

        $output = [];

        foreach ($allowedFields as $field) {
            if (in_array($field, $hidden, true)) {
                continue;
            }

            if (array_key_exists($field, $raw)) {
                $output[$field] = $raw[$field];
            }
        }

        $primaryKey = $record->getKeyName();
        $slugValue = $output[$descriptor['slug_key']] ?? $record->getKey();
        $titleValue = $output['title']
            ?? $output['name']
            ?? $output['label']
            ?? $output['nombre']
            ?? $output['titulo']
            ?? $slugValue;

        return array_merge($output, [
            'id' => $output[$primaryKey] ?? $record->getKey(),
            'slug' => is_scalar($slugValue) ? (string) $slugValue : (string) $record->getKey(),
            'title' => is_scalar($titleValue) ? (string) $titleValue : (string) $record->getKey(),
            'attributes' => $output,
        ]);
    }

    /**
     * @param  class-string<Model>  $modelClass
     * @param  class-string<resource>|null  $resourceClass
     * @return ResourceDescriptor
     */
    private function buildDescriptor(
        string $modelClass,
        ?string $resourceClass = null,
        ?string $customSlug = null,
    ): array {
        /** @var Model $instance */
        $instance = new $modelClass;
        $modelShortName = class_basename($modelClass);
        $defaultModelSlug = Str::kebab(Str::pluralStudly($modelShortName));

        $resourceSlug = null;
        if ($resourceClass !== null) {
            $reflection = new ReflectionClass($resourceClass);
            if ($reflection->hasProperty('slug')) {
                $prop = $reflection->getProperty('slug');
                $prop->setAccessible(true);
                $val = $prop->getValue();
                if (is_string($val) && trim($val) !== '') {
                    $resourceSlug = trim($val, '/');
                }
            }
        }

        $canonicalSlug = $customSlug
            ?? ($resourceSlug !== null && $resourceSlug !== '' ? $resourceSlug : $defaultModelSlug);

        $aliases = array_values(array_unique(array_filter([
            $canonicalSlug,
            $defaultModelSlug,
            $resourceSlug,
            Str::kebab($modelShortName),
        ], static fn (?string $item): bool => is_string($item) && $item !== '')));

        $fields = $this->resolveFields($instance, $modelClass);
        $slugKey = $this->resolveSlugKey($instance, $modelClass, $fields);

        return [
            'slug' => $canonicalSlug,
            'aliases' => $aliases,
            'resource_class' => $resourceClass,
            'model_class' => $modelClass,
            'model_name' => $modelShortName,
            'label' => $resourceClass !== null ? (string) $resourceClass::getModelLabel() : Str::headline($modelShortName),
            'plural_label' => $resourceClass !== null ? (string) $resourceClass::getPluralModelLabel() : Str::plural(Str::headline($modelShortName)),
            'slug_key' => $slugKey,
            'fields' => $fields,
        ];
    }

    /**
     * @param  class-string<Model>  $modelClass
     * @return list<string>
     */
    private function resolveFields(Model $instance, string $modelClass): array
    {
        $hidden = array_merge($instance->getHidden(), self::SENSITIVE_ATTRIBUTES);

        if (is_subclass_of($modelClass, HeadlessApiExposeable::class)) {
            $customFields = $modelClass::headlessFields();

            return array_values(array_diff($customFields, $hidden));
        }

        $merged = array_merge(
            [$instance->getKeyName()],
            $instance->getFillable(),
            ['created_at', 'updated_at'],
        );

        $filtered = array_values(array_unique(array_diff($merged, $hidden)));

        return array_values(array_filter($filtered, static fn (string $f): bool => $f !== ''));
    }

    /**
     * @param  class-string<Model>  $modelClass
     * @param  list<string>  $fields
     */
    private function resolveSlugKey(Model $instance, string $modelClass, array $fields): string
    {
        if (is_subclass_of($modelClass, HeadlessApiExposeable::class)) {
            return $modelClass::headlessSlugKey();
        }

        foreach (['slug', 'code', 'codigo', 'system'] as $candidate) {
            if (in_array($candidate, $fields, true)) {
                return $candidate;
            }
        }

        return $instance->getKeyName();
    }

    /**
     * @param  ResourceDescriptor  $descriptor
     */
    private function isExposed(array $descriptor): bool
    {
        if (! in_array($descriptor['slug'], $this->slugsDeConfig('headless.allowed_resources'), true)) {
            return false;
        }

        return array_intersect($descriptor['aliases'], $this->slugsDeConfig('headless.excluded_resources')) === [];
    }

    /** @return list<string> */
    private function slugsDeConfig(string $clave): array
    {
        /** @var mixed $crudo */
        $crudo = config($clave, []);

        if (! is_array($crudo)) {
            return [];
        }
<?php

declare(strict_types=1);

namespace App\Contracts;

/**
 * Contrato opcional para modelos o recursos Filament que personalizan
 * su exposición en la Headless API (`/api/v1/*`).
 */
interface HeadlessApiExposeable
{
    /**
     * Atributos públicos expuestos al motor SSG/Astro.
     *
     * @return list<string>
     */
    public static function headlessFields(): array;

    /**
     * Columna usada como slug para las rutas dinámicas (`getStaticPaths()`).
     */
    public static function headlessSlugKey(): string;
}
--- relevant endpoint assertions ---
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-1-<?php
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-2-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-3-declare(strict_types=1);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-4-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-6-use App\Models\User;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-7-use Database\Seeders\RolesSeeder;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-8-use Illuminate\Foundation\Testing\RefreshDatabase;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-9-use Illuminate\Support\Facades\Artisan;
--
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-37-    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x'])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-38-        ->expectsOutputToContain('Indique con --actor el correo de un usuario con permiso para gestionar tokens.')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-39-        ->assertFailed();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-40-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:41:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-42-});
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-43-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-44-it('un responsable sin el permiso no emite', function () {
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-45-    $usuario = User::factory()->create(['email' => 'consulta@example.test']);
--
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-48-    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--actor' => 'consulta@example.test'])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-49-        ->expectsOutputToContain('El responsable indicado no puede gestionar tokens de la Headless API.')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-50-        ->assertFailed();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-51-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:52:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-53-});
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-54-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-55-it('un correo inexistente da el mismo mensaje que un responsable sin permiso', function () {
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-56-    $this->artisan('hefesto:api-token', ['action' => 'list', '--actor' => 'nadie@example.test'])
--
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-58-        ->assertFailed();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-59-});
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-60-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-61-it('sin responsable válido tampoco revoca', function () {
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:62:    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-63-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-64-    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => 'nadie@example.test'])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-65-        ->assertFailed();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-66-
--
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-73-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-74-    $this->artisan('hefesto:api-token', [
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-75-        'action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg', '--actor' => $emisor->email, '--json' => true,
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-76-    ])->assertSuccessful();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:77:    $token = HeadlessApiToken::query()->sole();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-78-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-79-    $this->artisan('hefesto:api-token', ['action' => 'revoke', 'name' => 'astro', '--actor' => $revocador->email])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-80-        ->assertSuccessful();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-81-    expect($token->fresh()?->isValid())->toBeFalse();
--
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-91-            ->and($registro->properties->get('nombre'))->toBe('astro')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-92-            ->and($registro->properties->get('permisos'))->toBe(['read:ssg'])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-93-            ->and($registro->properties->get('prefijo'))->toBe($token->token_prefix)
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-94-            ->and($registro->properties->get('origen'))->toBe('consola')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:95:            ->and(json_encode($registro->properties))->not->toContain((string) $token->token_hash)
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:96:            ->and($registro->properties->has('plain_text_token'))->toBeFalse()
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-97-            ->and($registro->properties->has('token'))->toBeFalse();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-98-    }
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-99-});
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-100-
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-101-it('el error con --json es un objeto de error y no imprime ningún token', function () {
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-102-    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--json' => true])
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-103-        ->expectsOutputToContain('"status":"error"')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:104:        ->doesntExpectOutputToContain('plain_text_token')
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-105-        ->assertFailed();
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php-106-});
--
tests/Feature/HeadlessBoundarySecurityTest.php-1-<?php
tests/Feature/HeadlessBoundarySecurityTest.php-2-
tests/Feature/HeadlessBoundarySecurityTest.php-3-declare(strict_types=1);
tests/Feature/HeadlessBoundarySecurityTest.php-4-
tests/Feature/HeadlessBoundarySecurityTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessBoundarySecurityTest.php-6-use App\Support\Security\TrustedNetwork;
tests/Feature/HeadlessBoundarySecurityTest.php-7-use Illuminate\Foundation\Testing\RefreshDatabase;
tests/Feature/HeadlessBoundarySecurityTest.php-8-
tests/Feature/HeadlessBoundarySecurityTest.php-9-uses(RefreshDatabase::class);
--
tests/Feature/HeadlessBoundarySecurityTest.php-20-it('no permite usar 0/0 como atajo para cruzar la frontera API', function (): void {
tests/Feature/HeadlessBoundarySecurityTest.php-21-    config()->set('headless.enabled', true);
tests/Feature/HeadlessBoundarySecurityTest.php-22-    config()->set('headless.require_tunnel_or_vpn_for_api', true);
tests/Feature/HeadlessBoundarySecurityTest.php-23-    config()->set('headless.vpn_cidrs', ['0.0.0.0/0']);
tests/Feature/HeadlessBoundarySecurityTest.php:24:    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php-25-
tests/Feature/HeadlessBoundarySecurityTest.php-26-    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
tests/Feature/HeadlessBoundarySecurityTest.php:27:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessBoundarySecurityTest.php-28-        ->getJson('/api/v1/schema')
tests/Feature/HeadlessBoundarySecurityTest.php-29-        ->assertForbidden()
tests/Feature/HeadlessBoundarySecurityTest.php-30-        ->assertJsonPath('error', 'network_restricted');
tests/Feature/HeadlessBoundarySecurityTest.php-31-});
--
tests/Feature/HeadlessBoundarySecurityTest.php-42-it('mantiene API cerrada si la configuración de red queda ausente o nula', function (): void {
tests/Feature/HeadlessBoundarySecurityTest.php-43-    config()->set('headless.enabled', true);
tests/Feature/HeadlessBoundarySecurityTest.php-44-    config()->set('headless.require_tunnel_or_vpn_for_api', null);
tests/Feature/HeadlessBoundarySecurityTest.php-45-    config()->set('headless.vpn_cidrs', []);
tests/Feature/HeadlessBoundarySecurityTest.php:46:    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php-47-
tests/Feature/HeadlessBoundarySecurityTest.php-48-    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.10'])
tests/Feature/HeadlessBoundarySecurityTest.php:49:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessBoundarySecurityTest.php-50-        ->getJson('/api/v1/schema')
tests/Feature/HeadlessBoundarySecurityTest.php-51-        ->assertForbidden()
tests/Feature/HeadlessBoundarySecurityTest.php-52-        ->assertJsonPath('error', 'network_restricted');
tests/Feature/HeadlessBoundarySecurityTest.php-53-});
--
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-1-<?php
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-2-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:3:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:4:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-6-use App\Models\User;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-7-use Database\Seeders\RolesSeeder;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-8-use Filament\Actions\Testing\TestAction;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-9-use Illuminate\Foundation\Testing\RefreshDatabase;
--
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-49-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-50-it('quien solo puede ver usuarios no entra a la pantalla de tokens (403) ni la ve en el menú', function () {
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-51-    $this->actingAs(usuarioDeTokensCon(['view_any_user']));
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-52-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:53:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:54:    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:55:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-56-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:57:    expect(HeadlessApiToken::count())->toBe(0);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-58-});
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-59-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-60-it('el administrador entra, emite un token y queda registrado quién lo emitió, sin el secreto', function () {
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-61-    $admin = administradorDeTokens();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-62-    $this->actingAs($admin);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-63-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:64:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertOk();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-65-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:66:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:67:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-68-        ->assertHasNoErrors();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-69-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:70:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-71-    expect($token->name)->toBe('astro-build')
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:72:        ->and($token->abilities)->toBe(['read:ssg'])
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-73-        ->and($token->isValid())->toBeTrue();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-74-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-75-    $registro = Activity::query()->where('description', 'emisión de token headless')->latest('id')->first();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-76-    expect($registro)->not->toBeNull();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-77-    expect($registro->causer?->is($admin))->toBeTrue('el registro no dice quién emitió el token');
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-78-    expect($registro->subject?->is($token))->toBeTrue('el registro no apunta al token emitido');
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-79-    expect($registro->properties->keys()->sort()->values()->all())->toBe(['nombre', 'permisos', 'prefijo']);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-80-    expect($registro->properties['prefijo'])->toBe($token->token_prefix);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:81:    expect(json_encode($registro->properties))->not->toContain($token->token_hash);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-82-});
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-83-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-84-it('sin el permiso no se revoca el token que emitió otro; con el permiso sí, aunque no lo haya emitido', function () {
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-85-    // Un administrador emite el token que usa el build del front.
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-86-    $emisor = administradorDeTokens();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-87-    $this->actingAs($emisor);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:88:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:89:        ->callAction('issueToken', ['name' => 'astro-build', 'abilities' => ['read:ssg']]);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:90:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-91-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-92-    // Quien solo lee usuarios no llega a la acción de revocar.
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-93-    $this->actingAs(usuarioDeTokensCon(['view_any_user']));
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:94:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-95-    expect($token->fresh()?->revoked_at)->toBeNull();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-96-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-97-    // Otro usuario, sin el rol administrator pero con el permiso propio, sí lo revoca.
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-98-    $revocador = usuarioDeTokensCon(['manage_headless_api_token']);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-99-    $this->actingAs($revocador);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:100:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-101-        ->callAction(TestAction::make('revoke')->table($token));
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-102-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-103-    expect($token->fresh()?->revoked_at)->not->toBeNull()
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-104-        ->and($token->fresh()?->isValid())->toBeFalse();
--
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-114-    // Defensa en profundidad: aunque la pantalla ya da 403, la acción misma está autorizada.
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-115-    $sinPermiso = usuarioDeTokensCon(['view_any_user']);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-116-    $this->actingAs($sinPermiso);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-117-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:118:    expect($sinPermiso->can(HeadlessApiTokenResource::PERMISO))->toBeFalse()
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:119:        ->and(HeadlessApiTokenResource::puedeGestionar())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-120-
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-121-    $this->actingAs(administradorDeTokens());
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:122:    expect(HeadlessApiTokenResource::puedeGestionar())->toBeTrue();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:123:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-124-        ->assertActionVisible('issueToken')
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:125:        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php-126-});
--
tests/Feature/ObservabilidadTest.php-1-<?php
tests/Feature/ObservabilidadTest.php-2-
tests/Feature/ObservabilidadTest.php-3-declare(strict_types=1);
tests/Feature/ObservabilidadTest.php-4-
tests/Feature/ObservabilidadTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/ObservabilidadTest.php-6-use App\Support\Observability\Metrics;
tests/Feature/ObservabilidadTest.php-7-use Illuminate\Foundation\Testing\RefreshDatabase;
tests/Feature/ObservabilidadTest.php-8-use Monolog\Formatter\JsonFormatter;
tests/Feature/ObservabilidadTest.php-9-
--
tests/Feature/ObservabilidadTest.php-48-        ->not->toContain('malicioso');
tests/Feature/ObservabilidadTest.php-49-});
tests/Feature/ObservabilidadTest.php-50-
tests/Feature/ObservabilidadTest.php-51-it('protege readiness y devuelve sus checks sin detalles sensibles', function (): void {
tests/Feature/ObservabilidadTest.php:52:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php-53-
tests/Feature/ObservabilidadTest.php-54-    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
tests/Feature/ObservabilidadTest.php:55:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php-56-        ->getJson('/api/health/ready');
tests/Feature/ObservabilidadTest.php-57-
tests/Feature/ObservabilidadTest.php-58-    $response->assertOk()
tests/Feature/ObservabilidadTest.php-59-        ->assertJsonPath('status', 'ok')
--
tests/Feature/ObservabilidadTest.php-64-});
tests/Feature/ObservabilidadTest.php-65-
tests/Feature/ObservabilidadTest.php-66-it('marca readiness como no disponible si el último build falló', function (): void {
tests/Feature/ObservabilidadTest.php-67-    config()->set('observability.build.status', 'failed');
tests/Feature/ObservabilidadTest.php:68:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php-69-
tests/Feature/ObservabilidadTest.php-70-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
tests/Feature/ObservabilidadTest.php:71:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php-72-        ->getJson('/api/health/ready')
tests/Feature/ObservabilidadTest.php-73-        ->assertStatus(503)
tests/Feature/ObservabilidadTest.php-74-        ->assertJsonPath('status', 'failed')
tests/Feature/ObservabilidadTest.php-75-        ->assertJsonPath('checks.build.status', 'failed');
--
tests/Feature/ObservabilidadTest.php-77-
tests/Feature/ObservabilidadTest.php-78-it('no considera healthy un build desconocido, sin SHA o con estado no reconocido', function (string $status, string $sha): void {
tests/Feature/ObservabilidadTest.php-79-    config()->set('observability.build.status', $status);
tests/Feature/ObservabilidadTest.php-80-    config()->set('observability.build.sha', $sha);
tests/Feature/ObservabilidadTest.php:81:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php-82-
tests/Feature/ObservabilidadTest.php-83-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
tests/Feature/ObservabilidadTest.php:84:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php-85-        ->getJson('/api/health/ready')
tests/Feature/ObservabilidadTest.php-86-        ->assertStatus(503)
tests/Feature/ObservabilidadTest.php-87-        ->assertJsonPath('checks.build.status', 'failed');
tests/Feature/ObservabilidadTest.php-88-})->with([
--
tests/Feature/ObservabilidadTest.php-91-    ['building', 'test-build-sha'],
tests/Feature/ObservabilidadTest.php-92-]);
tests/Feature/ObservabilidadTest.php-93-
tests/Feature/ObservabilidadTest.php-94-it('expone métricas solo con el token read:ssg y registra peticiones', function (): void {
tests/Feature/ObservabilidadTest.php:95:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php-96-
tests/Feature/ObservabilidadTest.php-97-    $this->getJson('/api/health/live')->assertOk();
tests/Feature/ObservabilidadTest.php-98-
tests/Feature/ObservabilidadTest.php-99-    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.10'])
tests/Feature/ObservabilidadTest.php:100:        ->withToken($issued['plainTextToken'])
tests/Feature/ObservabilidadTest.php-101-        ->get('/api/observability/metrics');
tests/Feature/ObservabilidadTest.php-102-
tests/Feature/ObservabilidadTest.php-103-    $response->assertOk()
tests/Feature/ObservabilidadTest.php-104-        ->assertHeader('Content-Type', 'text/plain; version=0.0.4; charset=utf-8');
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-1-<?php
tests/Feature/HeadlessApiAutoEndpointsTest.php-2-
tests/Feature/HeadlessApiAutoEndpointsTest.php-3-declare(strict_types=1);
tests/Feature/HeadlessApiAutoEndpointsTest.php-4-
tests/Feature/HeadlessApiAutoEndpointsTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessApiAutoEndpointsTest.php-6-use App\Models\OnboardingTour;
tests/Feature/HeadlessApiAutoEndpointsTest.php-7-use App\Models\User;
tests/Feature/HeadlessApiAutoEndpointsTest.php-8-use App\Services\HeadlessApi\FilamentResourceInspector;
tests/Feature/HeadlessApiAutoEndpointsTest.php-9-use App\Services\HeadlessApi\ObservadoresDeRebuild;
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-33-        'surface' => 'app',
tests/Feature/HeadlessApiAutoEndpointsTest.php-34-        'active' => true,
tests/Feature/HeadlessApiAutoEndpointsTest.php-35-    ]);
tests/Feature/HeadlessApiAutoEndpointsTest.php-36-
tests/Feature/HeadlessApiAutoEndpointsTest.php:37:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php-38-
tests/Feature/HeadlessApiAutoEndpointsTest.php-39-    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:40:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-41-        ->getJson('/api/v1/schema')
tests/Feature/HeadlessApiAutoEndpointsTest.php-42-        ->assertOk();
tests/Feature/HeadlessApiAutoEndpointsTest.php-43-
tests/Feature/HeadlessApiAutoEndpointsTest.php-44-    $resources = $response->json('resources');
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-58-        ->and($onboarding['fields'])->toContain('name', 'system', 'role');
tests/Feature/HeadlessApiAutoEndpointsTest.php-59-});
tests/Feature/HeadlessApiAutoEndpointsTest.php-60-
tests/Feature/HeadlessApiAutoEndpointsTest.php-61-it('publica el contrato OpenAPI versionado y protegido en la misma superficie headless', function (): void {
tests/Feature/HeadlessApiAutoEndpointsTest.php:62:    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php-63-
tests/Feature/HeadlessApiAutoEndpointsTest.php-64-    $response = $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:65:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-66-        ->getJson('/api/v1/openapi.json')
tests/Feature/HeadlessApiAutoEndpointsTest.php-67-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-68-        ->assertHeader('Content-Type', 'application/vnd.oai.openapi+json;version=3.1');
tests/Feature/HeadlessApiAutoEndpointsTest.php-69-
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-90-        'surface' => 'panel',
tests/Feature/HeadlessApiAutoEndpointsTest.php-91-        'active' => true,
tests/Feature/HeadlessApiAutoEndpointsTest.php-92-    ]);
tests/Feature/HeadlessApiAutoEndpointsTest.php-93-
tests/Feature/HeadlessApiAutoEndpointsTest.php:94:    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php-95-
tests/Feature/HeadlessApiAutoEndpointsTest.php-96-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:97:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-98-        ->getJson('/api/v1/resources/onboarding-tours')
tests/Feature/HeadlessApiAutoEndpointsTest.php-99-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-100-        ->assertJsonPath('resource', 'onboarding-tours')
tests/Feature/HeadlessApiAutoEndpointsTest.php-101-        ->assertJsonPath('total', 1)
tests/Feature/HeadlessApiAutoEndpointsTest.php-102-        ->assertJsonPath('data.0.system', 'atencion-ciudadana');
tests/Feature/HeadlessApiAutoEndpointsTest.php-103-
tests/Feature/HeadlessApiAutoEndpointsTest.php-104-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:105:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-106-        ->getJson('/api/v1/resources/onboarding-tours?filter[system]=atencion-ciudadana')
tests/Feature/HeadlessApiAutoEndpointsTest.php-107-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-108-        ->assertJsonPath('total', 1)
tests/Feature/HeadlessApiAutoEndpointsTest.php-109-        ->assertJsonPath('data.0.system', 'atencion-ciudadana');
tests/Feature/HeadlessApiAutoEndpointsTest.php-110-
tests/Feature/HeadlessApiAutoEndpointsTest.php-111-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:112:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-113-        ->getJson('/api/v1/resources/onboarding-tours/atencion-ciudadana')
tests/Feature/HeadlessApiAutoEndpointsTest.php-114-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-115-        ->assertJsonPath('data.name', 'Atención Ciudadana');
tests/Feature/HeadlessApiAutoEndpointsTest.php-116-
tests/Feature/HeadlessApiAutoEndpointsTest.php-117-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:118:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-119-        ->getJson('/api/v1/resources/onboarding-tours/'.$tour->id)
tests/Feature/HeadlessApiAutoEndpointsTest.php-120-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-121-        ->assertJsonPath('data.id', $tour->id);
tests/Feature/HeadlessApiAutoEndpointsTest.php-122-});
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-131-            'active' => true,
tests/Feature/HeadlessApiAutoEndpointsTest.php-132-        ]);
tests/Feature/HeadlessApiAutoEndpointsTest.php-133-    }
tests/Feature/HeadlessApiAutoEndpointsTest.php-134-
tests/Feature/HeadlessApiAutoEndpointsTest.php:135:    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php-136-
tests/Feature/HeadlessApiAutoEndpointsTest.php-137-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:138:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-139-        ->getJson('/api/v1/resources/onboarding-tours?limit=200&page=1')
tests/Feature/HeadlessApiAutoEndpointsTest.php-140-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-141-        ->assertJsonPath('total', 205)
tests/Feature/HeadlessApiAutoEndpointsTest.php-142-        ->assertJsonPath('page', 1)
--
tests/Feature/HeadlessApiAutoEndpointsTest.php-144-        ->assertJsonPath('last_page', 2)
tests/Feature/HeadlessApiAutoEndpointsTest.php-145-        ->assertJsonCount(200, 'data');
tests/Feature/HeadlessApiAutoEndpointsTest.php-146-
tests/Feature/HeadlessApiAutoEndpointsTest.php-147-    $this->withServerVariables(['REMOTE_ADDR' => '100.64.0.22'])
tests/Feature/HeadlessApiAutoEndpointsTest.php:148:        ->withToken($issued['plainTextToken'])
tests/Feature/HeadlessApiAutoEndpointsTest.php-149-        ->getJson('/api/v1/resources/onboarding-tours?limit=200&page=2')
tests/Feature/HeadlessApiAutoEndpointsTest.php-150-        ->assertOk()
tests/Feature/HeadlessApiAutoEndpointsTest.php-151-        ->assertJsonPath('page', 2)
tests/Feature/HeadlessApiAutoEndpointsTest.php-152-        ->assertJsonCount(5, 'data');

exec
/bin/bash -lc "sed -n '1,280p' config/headless.php 2>/dev/null || true
printf '%s\\n' '--- API serialization tail ---'
sed -n '260,560p' app/Http/Controllers/Api/V1/AutoFilamentApiController.php
printf '%s\\n' '--- inspector tail ---'
sed -n '250,520p' app/Services/HeadlessApi/FilamentResourceInspector.php
printf '%s\\n' '--- OpenAPI/config references to token resource ---'
rg -n --glob '"'!*.env'"' --glob '"'!auth.json'"' --glob '"'!vendor/**'"' 'headless-api-tokens|HeadlessApiToken|allowed_resources|extra_models|excluded_resources' config schemas app tests | sed -n '1,280p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 0ms:
<?php

declare(strict_types=1);

use App\Support\Security\TrustedNetwork;

/**
 * Configuración del motor Headless API (SSG/Hybrid para Astro y Cloudflare Pages),
 * aislamiento de red VPN/Tailscale y disparadores de reconstrucción automática.
 *
 * Se lee el entorno mediante un cierre tipado para no acoplar la firma literal
 * de `env()` antes de que el proyecto active la variante headless en `.env`.
 */
$leerEntorno = static fn (string $clave, mixed $porDefecto = null): mixed => env($clave, $porDefecto);

$cidrsPorDefecto = '100.64.0.0/10,fd7a:115c:a1e0::/48';
$cidrsCrudos = $leerEntorno('HEFESTO_VPN_CIDRS', $cidrsPorDefecto);
$cidrsTexto = is_string($cidrsCrudos) ? $cidrsCrudos : $cidrsPorDefecto;

return [
    'enabled' => (bool) $leerEntorno('HEFESTO_HEADLESS_API_ENABLED', true),

    // El prefijo es parte del contrato público: subirlo exige publicar otra
    // especificación (por ejemplo, headless-v2.json), no cambiar v1 en silencio.
    'api_version' => (string) $leerEntorno('HEFESTO_HEADLESS_API_VERSION', 'v1'),
    'contract_version' => (string) $leerEntorno('HEFESTO_HEADLESS_CONTRACT_VERSION', '1.0.0'),

    // Fail closed: a missing variable must not publish /admin accidentally.
    'vpn_only_admin' => (bool) env('HEFESTO_ADMIN_VPN_ONLY', true),

    'require_tunnel_or_vpn_for_api' => (bool) env('HEFESTO_API_REQUIRE_TUNNEL_OR_VPN', true),

    'vpn_cidrs' => TrustedNetwork::safeCidrs((string) env('HEFESTO_VPN_CIDRS', $cidrsPorDefecto)),

    'cloudflare_access_client_id' => $leerEntorno('CF_ACCESS_CLIENT_ID'),

    'cloudflare_access_client_secret' => $leerEntorno('CF_ACCESS_CLIENT_SECRET'),

    'excluded_resources' => [
        'users',
        'usuarios',
        'activities',
        'auditoria',
        'headless-api-tokens',
    ],

    // Fallo cerrado: solo se publica (schema, resources y rebuild) lo que esté
    // acá por su slug canónico; vacío = nada publicado; excluded_resources resta
    // aunque esté permitido; publicar es un cambio de código revisado, nunca una
    // variable de entorno. El scaffold no trae recursos públicos.
    'allowed_resources' => [],

    // La escritura desde un token es fail-closed: un recurso nuevo es de solo
    // lectura hasta que se autoriza explícitamente por su slug.
    'writable_resources' => array_values(array_filter(array_map(
        'trim',
        explode(',', (string) $leerEntorno('HEFESTO_HEADLESS_WRITABLE_RESOURCES', '')),
    ))),

    // Los recursos con borradores deben declarar cómo se reconoce el estado
    // publicado. Sin esta configuración no se inventa un filtro ambiguo.
    'publication_filters' => [],

    'extra_models' => [],

    'rebuild' => [
        'enabled' => (bool) $leerEntorno('HEFESTO_AUTO_REBUILD_ENABLED', false),
        'webhook_secret' => $leerEntorno('HEFESTO_CMS_WEBHOOK_SECRET'),
        'webhook_tolerance' => (int) $leerEntorno('HEFESTO_CMS_WEBHOOK_TOLERANCE', 300),
        'queue' => (string) $leerEntorno('HEFESTO_REBUILD_QUEUE', 'rebuilds'),
        'github_repo' => $leerEntorno('HEFESTO_GITHUB_FRONTEND_REPO'),
        'github_token' => $leerEntorno('HEFESTO_GITHUB_DISPATCH_TOKEN'),
        'event_type' => $leerEntorno('HEFESTO_GITHUB_DISPATCH_EVENT', 'hefesto-scaffolding-updated'),
        'cloudflare_deploy_hook' => $leerEntorno('HEFESTO_CF_DEPLOY_HOOK_URL'),

        // Relevo del outbox: tope de intentos, retroceso exponencial
        // (base * 2^(intento-1), con techo) y cuánto tiempo una fila puede
        // quedar «processing» antes de darla por abandonada por un worker muerto.
        'max_attempts' => (int) $leerEntorno('HEFESTO_REBUILD_MAX_ATTEMPTS', 8),
        'backoff_base_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_BACKOFF_BASE_SECONDS', 30),
        'backoff_cap_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_BACKOFF_CAP_SECONDS', 3600),
        'stale_after_seconds' => (int) $leerEntorno('HEFESTO_REBUILD_STALE_AFTER_SECONDS', 300),
    ],
];
--- API serialization tail ---
     * Elimina un registro existente del recurso Filament expuesto (requiere scope `write:cms`).
     */
    public function destroy(string $resource, string $slugOrId): JsonResponse
    {
        $descriptor = $this->inspector->findResource($resource);

        if ($descriptor === null) {
            return $this->resourceNotFoundResponse($resource);
        }

        if (! $this->isWritable($descriptor)) {
            return $this->writeForbiddenResponse($descriptor['slug']);
        }

        $record = $this->findModelRecord($descriptor, $slugOrId);

        if ($record === null) {
            return $this->recordNotFoundResponse($descriptor['slug'], $slugOrId);
        }

        $record->delete();

        return response()->json([
            'resource' => $descriptor['slug'],
            'deleted' => true,
            'key' => $slugOrId,
        ]);
    }

    /**
     * @param  ResourceDescriptor  $descriptor
     */
    private function findModelRecord(
        array $descriptor,
        string $slugOrId,
        bool $publishedOnly = false,
    ): ?Model {
        $modelClass = $descriptor['model_class'];
        /** @var Model $instance */
        $instance = new $modelClass;
        $slugKey = $descriptor['slug_key'];
        $primaryKey = $instance->getKeyName();

        /** @var Builder<Model> $query */
        $query = $modelClass::query();
        if ($publishedOnly) {
            $this->applyPublicationFilter($query, $descriptor);
        }

        /** @var Model|null $record */
        $record = (clone $query)->where($slugKey, $slugOrId)->first();

        if ($record !== null) {
            return $record;
        }

        if ($slugKey !== $primaryKey && ctype_digit($slugOrId)) {
            /** @var Model|null $byId */
            $byId = $query->where($primaryKey, (int) $slugOrId)->first();

            return $byId;
        }

        return null;
    }

    private function resourceNotFoundResponse(string $resource): JsonResponse
    {
        return response()->json([
            'error' => 'resource_not_found',
            'message' => "El recurso «{$resource}» no existe o no está expuesto en la Headless API.",
        ], 404);
    }

    private function recordNotFoundResponse(string $resource, string $slugOrId): JsonResponse
    {
        return response()->json([
            'error' => 'record_not_found',
            'message' => "No se encontró el registro «{$slugOrId}» en el recurso «{$resource}».",
        ], 404);
    }

    /**
     * La capacidad write:cms del token no sustituye la autorización del
     * recurso. Cada recurso mutable debe estar declarado explícitamente en la
     * allowlist; los recursos descubiertos automáticamente permanecen en modo
     * lectura por defecto.
     *
     * @param  ResourceDescriptor  $descriptor
     */
    private function isWritable(array $descriptor): bool
    {
        /** @var mixed $configured */
        $configured = config('headless.writable_resources', []);
        $allowed = is_array($configured)
            ? array_values(array_filter(array_map(
                static fn (mixed $value): string => is_string($value) ? Str::kebab($value) : '',
                $configured,
            )))
            : [];

        return array_intersect($descriptor['aliases'], $allowed) !== [];
    }

    private function writeForbiddenResponse(string $resource): JsonResponse
    {
        return response()->json([
            'error' => 'resource_write_forbidden',
            'message' => "El recurso «{$resource}» no está autorizado para escritura desde la Headless API.",
        ], 403);
    }

    /**
     * @param  Builder<Model>  $query
     * @param  ResourceDescriptor  $descriptor
     */
    private function applyPublicationFilter(Builder $query, array $descriptor): void
    {
        /** @var mixed $filters */
        $filters = config('headless.publication_filters', []);
        $filter = is_array($filters) ? ($filters[$descriptor['slug']] ?? null) : null;

        if (! is_array($filter) || ! is_string($filter['column'] ?? null)) {
            return;
        }

        $column = $filter['column'];
        $mode = $filter['mode'] ?? 'not_null';

        if ($mode === 'true') {
            $query->where($column, true);
        } elseif ($mode === 'value' && array_key_exists('value', $filter) && is_scalar($filter['value'])) {
            $query->where($column, $filter['value']);
        } else {
            $query->whereNotNull($column);
        }
    }

    private function apiPath(string $path): string
    {
        return '/api/'.trim((string) config('headless.api_version', 'v1'), '/').'/'.ltrim($path, '/');
    }
}
--- inspector tail ---
        $merged = array_merge(
            [$instance->getKeyName()],
            $instance->getFillable(),
            ['created_at', 'updated_at'],
        );

        $filtered = array_values(array_unique(array_diff($merged, $hidden)));

        return array_values(array_filter($filtered, static fn (string $f): bool => $f !== ''));
    }

    /**
     * @param  class-string<Model>  $modelClass
     * @param  list<string>  $fields
     */
    private function resolveSlugKey(Model $instance, string $modelClass, array $fields): string
    {
        if (is_subclass_of($modelClass, HeadlessApiExposeable::class)) {
            return $modelClass::headlessSlugKey();
        }

        foreach (['slug', 'code', 'codigo', 'system'] as $candidate) {
            if (in_array($candidate, $fields, true)) {
                return $candidate;
            }
        }

        return $instance->getKeyName();
    }

    /**
     * @param  ResourceDescriptor  $descriptor
     */
    private function isExposed(array $descriptor): bool
    {
        if (! in_array($descriptor['slug'], $this->slugsDeConfig('headless.allowed_resources'), true)) {
            return false;
        }

        return array_intersect($descriptor['aliases'], $this->slugsDeConfig('headless.excluded_resources')) === [];
    }

    /** @return list<string> */
    private function slugsDeConfig(string $clave): array
    {
        /** @var mixed $crudo */
        $crudo = config($clave, []);

        if (! is_array($crudo)) {
            return [];
        }

        return array_values(array_filter(array_map(
            static fn (mixed $valor): string => is_string($valor) ? Str::kebab(trim($valor)) : '',
            $crudo,
        )));
    }

    /**
     * @return list<class-string<resource>>
     */
    private function scanFilamentResourceClasses(): array
    {
        $directory = app_path('Filament/Resources');

        if (! is_dir($directory)) {
            return [];
        }

        $files = glob($directory.'/*Resource.php');

        if ($files === false) {
            return [];
        }

        $classes = [];

        foreach ($files as $file) {
            $className = 'App\\Filament\\Resources\\'.basename($file, '.php');

            if (! class_exists($className) || ! is_subclass_of($className, Resource::class)) {
                continue;
            }

            $reflection = new ReflectionClass($className);
            if ($reflection->isAbstract()) {
                continue;
            }

            $classes[] = $className;
        }

        return $classes;
    }
}
--- OpenAPI/config references to token resource ---
app/Models/HeadlessApiToken.php:30:class HeadlessApiToken extends Model
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:7:use App\Models\HeadlessApiToken;
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:21: *   de un `HeadlessApiToken` vigente con el scope e IP requeridos.
app/Http/Middleware/EnsureVpnOrTunnelAccess.php:80:        $token = HeadlessApiToken::findValid($bearer);
config/headless.php:39:    'excluded_resources' => [
config/headless.php:44:        'headless-api-tokens',
config/headless.php:48:    // acá por su slug canónico; vacío = nada publicado; excluded_resources resta
config/headless.php:51:    'allowed_resources' => [],
config/headless.php:64:    'extra_models' => [],
app/Services/HeadlessApi/ObservadoresDeRebuild.php:13: * (headless.allowed_resources menos headless.excluded_resources). Un modelo
app/Services/HeadlessApi/FilamentResourceInspector.php:17: * recursos de `headless.allowed_resources` (fallo cerrado).
app/Services/HeadlessApi/FilamentResourceInspector.php:75:        $extraModels = config('headless.extra_models', []);
app/Services/HeadlessApi/FilamentResourceInspector.php:285:        if (! in_array($descriptor['slug'], $this->slugsDeConfig('headless.allowed_resources'), true)) {
app/Services/HeadlessApi/FilamentResourceInspector.php:289:        return array_intersect($descriptor['aliases'], $this->slugsDeConfig('headless.excluded_resources')) === [];
tests/Feature/ObservabilidadTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/ObservabilidadTest.php:52:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:68:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:81:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/ObservabilidadTest.php:95:    $issued = HeadlessApiToken::issue('observability', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessBoundarySecurityTest.php:24:    $issued = HeadlessApiToken::issue('boundary-check', ['read:ssg']);
tests/Feature/HeadlessBoundarySecurityTest.php:46:    $issued = HeadlessApiToken::issue('null-config-check', ['read:ssg']);
app/Providers/Filament/AdminPanelProvider.php:9:use App\Filament\Resources\HeadlessApiTokenResource;
app/Providers/Filament/AdminPanelProvider.php:158:                HeadlessApiTokenResource::class,
tests/Feature/HeadlessApiAutoEndpointsTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessApiAutoEndpointsTest.php:25:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:37:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:52:        ->not->toContain('headless-api-tokens');
tests/Feature/HeadlessApiAutoEndpointsTest.php:62:    $issued = HeadlessApiToken::issue('contract-check', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:94:    $issued = HeadlessApiToken::issue('astro-builder', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:135:    $issued = HeadlessApiToken::issue('astro-pagination', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:156:    $issued = HeadlessApiToken::issue('cf-pages-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:186:    $readOnly = HeadlessApiToken::issue('lector-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:187:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:231:    $writer = HeadlessApiToken::issue('agente-cms', ['read:ssg', 'write:cms']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:287:    $issued = HeadlessApiToken::issue('astro-ssg', ['read:ssg']);
tests/Feature/HeadlessApiAutoEndpointsTest.php:367:    $token = HeadlessApiToken::query()->where('name', 'cli-agent-token')->first();
tests/Feature/Contenido/EntradaResourceTest.php:88:    expect(config('headless.allowed_resources'))->not->toContain('entradas');
tests/Feature/Contenido/CasoResourceTest.php:83:    expect(config('headless.allowed_resources'))->not->toContain('casos');
tests/Feature/Contenido/ProyectoResourceTest.php:95:    expect(config('headless.allowed_resources'))->not->toContain('proyectos');
tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php:27:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:41:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:52:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:62:    $token = HeadlessApiToken::issue('astro', ['read:ssg'])['token'];
tests/Feature/Seguridad/ConsolaDeTokensConResponsableTest.php:77:    $token = HeadlessApiToken::query()->sole();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:5:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:30:    expect(HeadlessApiTokenResource::canAccess())->toBeFalse();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:34:        ->assertDontSee(HeadlessApiTokenResource::getUrl('index'), false);
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:42:    expect(HeadlessApiTokenResource::canAccess())->toBeTrue();
tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php:46:        ->assertSee(HeadlessApiTokenResource::getUrl('index'), false);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:3:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:4:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:53:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:54:    expect(HeadlessApiTokenResource::canViewAny())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:55:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:57:    expect(HeadlessApiToken::count())->toBe(0);
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:64:    $this->get(HeadlessApiTokenResource::getUrl('index'))->assertOk();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:66:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:70:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:88:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:90:    $token = HeadlessApiToken::sole();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:94:    Livewire::test(ListHeadlessApiTokens::class)->assertForbidden();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:100:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:118:    expect($sinPermiso->can(HeadlessApiTokenResource::PERMISO))->toBeFalse()
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:119:        ->and(HeadlessApiTokenResource::puedeGestionar())->toBeFalse();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:122:    expect(HeadlessApiTokenResource::puedeGestionar())->toBeTrue();
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:123:    Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/TokensHeadlessSoloConPermisoTest.php:125:        ->assertActionVisible(TestAction::make('revoke')->table(HeadlessApiToken::issue('otro')['token']));
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:5:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:6:use App\Models\HeadlessApiToken;
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:29:    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:35:    HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:39:    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:43:    HeadlessApiToken::issue('x', []);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:49:        HeadlessApiToken::issue('x', ['*']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:55:        ->and(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:59:    HeadlessApiToken::issue('x', ['read:ssg', 5]);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:63:    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:71:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:78:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:87:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:95:    Livewire\Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:98:    expect(HeadlessApiToken::query()->count())->toBe(0);
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:106:    Livewire\Livewire::test(ListHeadlessApiTokens::class)
tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:110:    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php:3:use App\Filament\Resources\HeadlessApiTokenResource;
tests/Feature/Seguridad/PermisoDeTokensHeadlessTest.php:21:    expect(HeadlessApiTokenResource::PERMISO)->toBe('manage_headless_api_token')
app/Filament/Resources/HeadlessApiTokenResource.php:7:use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
app/Filament/Resources/HeadlessApiTokenResource.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource.php:24:class HeadlessApiTokenResource extends Resource
app/Filament/Resources/HeadlessApiTokenResource.php:26:    protected static ?string $model = HeadlessApiToken::class;
app/Filament/Resources/HeadlessApiTokenResource.php:38:    protected static ?string $slug = 'headless-api-tokens';
app/Filament/Resources/HeadlessApiTokenResource.php:93:                    ->state(fn (HeadlessApiToken $record): bool => $record->isValid())
app/Filament/Resources/HeadlessApiTokenResource.php:105:                    ->visible(fn (HeadlessApiToken $record): bool => $record->revoked_at === null)
app/Filament/Resources/HeadlessApiTokenResource.php:106:                    ->action(function (HeadlessApiToken $record): void {
app/Filament/Resources/HeadlessApiTokenResource.php:126:            'index' => ListHeadlessApiTokens::route('/'),
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:5:namespace App\Filament\Resources\HeadlessApiTokenResource\Pages;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:7:use App\Filament\Resources\HeadlessApiTokenResource;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:8:use App\Models\HeadlessApiToken;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:17:class ListHeadlessApiTokens extends ListRecords
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:19:    protected static string $resource = HeadlessApiTokenResource::class;
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:37:        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:50:                ->authorize(fn (): bool => HeadlessApiTokenResource::puedeGestionar())
app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:76:                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
tests/Feature/HeadlessListaPermitidaTest.php:5:use App\Models\HeadlessApiToken;
tests/Feature/HeadlessListaPermitidaTest.php:19: * La API headless publica SOLO lo que nombra headless.allowed_resources (fallo
tests/Feature/HeadlessListaPermitidaTest.php:21: * excluded_resources resta encima de la lista permitida. El observador de
tests/Feature/HeadlessListaPermitidaTest.php:30:    config()->set('headless.extra_models', []);
tests/Feature/HeadlessListaPermitidaTest.php:31:    config()->set('headless.excluded_resources', ['users', 'usuarios', 'activities', 'auditoria', 'headless-api-tokens']);
tests/Feature/HeadlessListaPermitidaTest.php:45:    $emitido = HeadlessApiToken::issue('lista-permitida-esquema', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:59:    $emitido = HeadlessApiToken::issue('lista-permitida-recurso', ['read:ssg']);
tests/Feature/HeadlessListaPermitidaTest.php:75:    config()->set('headless.allowed_resources', ['otro-recurso-publico']);
tests/Feature/HeadlessListaPermitidaTest.php:91:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/HeadlessListaPermitidaTest.php:105:    config()->set('headless.allowed_resources', ['onboarding-tour']);
tests/Feature/HeadlessListaPermitidaTest.php:114:    config()->set('headless.allowed_resources', ['onboarding-tours', 'users']);
tests/Feature/HeadlessListaPermitidaTest.php:115:    config()->set('headless.excluded_resources', ['users', 'onboarding-tours']);
tests/Feature/HeadlessListaPermitidaTest.php:126:    config()->set('headless.allowed_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:127:    config()->set('headless.excluded_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:133:    foreach (['onboarding-tours', 'users', 'activities', 'headless-api-tokens'] as $slug) {
tests/Feature/HeadlessListaPermitidaTest.php:139:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/HeadlessListaPermitidaTest.php:143:    config()->set('headless.allowed_resources', 'onboarding-tours');
tests/Feature/HeadlessListaPermitidaTest.php:144:    config()->set('headless.excluded_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:151:it('los modelos de extra_models también pasan por la lista permitida', function (): void {
tests/Feature/HeadlessListaPermitidaTest.php:152:    config()->set('headless.extra_models', ['tours-extra' => OnboardingTour::class]);
tests/Feature/HeadlessListaPermitidaTest.php:153:    config()->set('headless.excluded_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:155:    config()->set('headless.allowed_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:158:    config()->set('headless.allowed_resources', ['tours-extra']);
tests/Feature/HeadlessListaPermitidaTest.php:163:    // extra_models crea un segundo descriptor del modelo OnboardingTour, con
tests/Feature/HeadlessListaPermitidaTest.php:165:    config()->set('headless.extra_models', ['tours-extra' => OnboardingTour::class]);
tests/Feature/HeadlessListaPermitidaTest.php:166:    config()->set('headless.excluded_resources', []);
tests/Feature/HeadlessListaPermitidaTest.php:168:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/HeadlessListaPermitidaTest.php:172:    config()->set('headless.allowed_resources', ['onboarding-tours', 'tours-extra']);
tests/Feature/HeadlessListaPermitidaTest.php:181:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/HeadlessListaPermitidaTest.php:199:    config()->set('headless.allowed_resources', ['onboarding-tours']);
tests/Feature/HeadlessListaPermitidaTest.php:206:    /** @var array{allowed_resources: mixed, excluded_resources: mixed} $entregada */
tests/Feature/HeadlessListaPermitidaTest.php:208:    config()->set('headless.allowed_resources', $entregada['allowed_resources']);
tests/Feature/HeadlessListaPermitidaTest.php:209:    config()->set('headless.excluded_resources', $entregada['excluded_resources']);
tests/Feature/HeadlessListaPermitidaTest.php:214:        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
tests/Feature/HeadlessListaPermitidaTest.php:217:    $permitidos = is_array($entregada['allowed_resources']) ? $entregada['allowed_resources'] : [];
tests/Feature/HeadlessListaPermitidaTest.php:225:        ->not->toContain('headless-api-tokens');
app/Console/Commands/ManageHeadlessTokenCommand.php:8:use App\Filament\Resources\HeadlessApiTokenResource;
app/Console/Commands/ManageHeadlessTokenCommand.php:9:use App\Models\HeadlessApiToken;
app/Console/Commands/ManageHeadlessTokenCommand.php:69:        if ($usuario === null || ! $usuario->can(HeadlessApiTokenResource::PERMISO)) {
app/Console/Commands/ManageHeadlessTokenCommand.php:89:    private function registrar(User $actor, HeadlessApiToken $token, string $descripcion): void
app/Console/Commands/ManageHeadlessTokenCommand.php:118:            $issued = HeadlessApiToken::issue(
app/Console/Commands/ManageHeadlessTokenCommand.php:155:        $tokens = HeadlessApiToken::query()
app/Console/Commands/ManageHeadlessTokenCommand.php:158:            ->map(static fn (HeadlessApiToken $t): array => [
app/Console/Commands/ManageHeadlessTokenCommand.php:218:        $query = HeadlessApiToken::query();
app/Console/Commands/ManageHeadlessTokenCommand.php:220:        /** @var HeadlessApiToken|null $token */

exec
/bin/bash -lc 'for f in app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Filament/Resources/HeadlessApiTokenResource.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php; do php -l "$f" || exit 1; done
vendor/bin/pint --test --format agent app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Filament/Resources/HeadlessApiTokenResource.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php' in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 exited 255 in 471ms:
No syntax errors detected in app/Models/HeadlessApiToken.php
No syntax errors detected in app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
No syntax errors detected in app/Filament/Resources/HeadlessApiTokenResource.php
No syntax errors detected in app/Console/Commands/ManageHeadlessTokenCommand.php
No syntax errors detected in tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
PHP Warning:  require(phar://box-auto-generated-alias-bd22f267819d.phar/.box/bin/check-requirements.php): Failed to open stream: phar error: Cannot open temporary file for decompressing phar archive "/home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/vendor/laravel/pint/builds/pint" file ".box/bin/check-requirements.php" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/vendor/laravel/pint/builds/pint on line 12
PHP Fatal error:  Uncaught Error: Failed opening required 'phar://box-auto-generated-alias-bd22f267819d.phar/.box/bin/check-requirements.php' (include_path='.:/usr/share/php') in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/vendor/laravel/pint/builds/pint:12
Stack trace:
#0 /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/vendor/bin/pint(119): include()
#1 {main}
  thrown in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api/vendor/laravel/pint/builds/pint on line 12

exec
/bin/bash -lc "git diff --check 66ce637 aca9f6a && printf '%s\\n' '--- exact changed-line context ---' && git diff --unified=5 66ce637 aca9f6a -- app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php | sed -n '1,360p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 52ms:
--- exact changed-line context ---
diff --git a/app/Console/Commands/ManageHeadlessTokenCommand.php b/app/Console/Commands/ManageHeadlessTokenCommand.php
index a39784c..821f0d6 100644
--- a/app/Console/Commands/ManageHeadlessTokenCommand.php
+++ b/app/Console/Commands/ManageHeadlessTokenCommand.php
@@ -7,10 +7,11 @@ namespace App\Console\Commands;
 use App\Console\Commands\Concerns\EntradaComoTexto;
 use App\Filament\Resources\HeadlessApiTokenResource;
 use App\Models\HeadlessApiToken;
 use App\Models\User;
 use Illuminate\Console\Command;
+use InvalidArgumentException;
 
 /**
  * Comando Artisan para emitir, listar y revocar tokens de servicio Headless API
  * desde la terminal o desde el arnés de agentes CLI-Anything (`--json`).
  */
@@ -111,15 +112,21 @@ class ManageHeadlessTokenCommand extends Command
         }
 
         $ipsRaw = $this->opcionComoTexto('ips');
         $allowedIps = array_values(array_filter(array_map('trim', explode(',', $ipsRaw))));
 
-        $issued = HeadlessApiToken::issue(
-            name: $name,
-            abilities: $abilities,
-            allowedIps: $allowedIps !== [] ? $allowedIps : null,
-        );
+        try {
+            $issued = HeadlessApiToken::issue(
+                name: $name,
+                abilities: $abilities,
+                allowedIps: $allowedIps !== [] ? $allowedIps : null,
+            );
+        } catch (InvalidArgumentException $e) {
+            $this->fallar($e->getMessage(), $asJson);
+
+            return self::FAILURE;
+        }
 
         $token = $issued['token'];
         $this->registrar($actor, $token, 'emisión de token headless');
 
         if ($asJson) {
diff --git a/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php b/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
index 4989918..63bb8c8 100644
--- a/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
+++ b/app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php
@@ -10,15 +10,39 @@ use Filament\Actions\Action;
 use Filament\Forms\Components\CheckboxList;
 use Filament\Forms\Components\TagsInput;
 use Filament\Forms\Components\TextInput;
 use Filament\Notifications\Notification;
 use Filament\Resources\Pages\ListRecords;
+use InvalidArgumentException;
 
 class ListHeadlessApiTokens extends ListRecords
 {
     protected static string $resource = HeadlessApiTokenResource::class;
 
+    /**
+     * Etiquetas de las habilidades de la lista cerrada del modelo.
+     *
+     * @var array<string, string>
+     */
+    private const ETIQUETAS = [
+        'read:ssg' => 'Lectura SSG (Astro Build)',
+        'write:cms' => 'Escritura CMS',
+    ];
+
+    /**
+     * @return array<string, string>
+     */
+    private static function etiquetasDeHabilidades(): array
+    {
+        $opciones = [];
+        foreach (HeadlessApiToken::HABILIDADES as $habilidad) {
+            $opciones[$habilidad] = self::ETIQUETAS[$habilidad];
+        }
+
+        return $opciones;
+    }
+
     protected function getHeaderActions(): array
     {
         return [
             Action::make('issueToken')
                 ->label('Emitir token Headless API')
@@ -29,14 +53,11 @@ class ListHeadlessApiTokens extends ListRecords
                         ->label('Nombre del consumidor')
                         ->required()
                         ->maxLength(255),
                     CheckboxList::make('abilities')
                         ->label('Permisos')
-                        ->options([
-                            'read:ssg' => 'Lectura SSG (Astro Build)',
-                            'write:cms' => 'Escritura CMS',
-                        ])
+                        ->options(self::etiquetasDeHabilidades())
                         ->default(['read:ssg'])
                         ->required(),
                     TagsInput::make('allowed_ips')
                         ->label('CIDRs permitidos (opcional)'),
                 ])
@@ -49,11 +70,20 @@ class ListHeadlessApiTokens extends ListRecords
                     /** @var list<string>|null $allowedIps */
                     $allowedIps = isset($data['allowed_ips']) && is_array($data['allowed_ips'])
                         ? array_values(array_filter($data['allowed_ips'], 'is_string'))
                         : null;
 
-                    $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
+                    try {
+                        $issued = HeadlessApiToken::issue($name, $abilities, $allowedIps);
+                    } catch (InvalidArgumentException $e) {
+                        Notification::make()
+                            ->title($e->getMessage())
+                            ->danger()
+                            ->send();
+
+                        return;
+                    }
 
                     activity()
                         ->causedBy(auth()->user())
                         ->performedOn($issued['token'])
                         ->withProperties([
diff --git a/app/Models/HeadlessApiToken.php b/app/Models/HeadlessApiToken.php
index dffc27b..1e8ca3d 100644
--- a/app/Models/HeadlessApiToken.php
+++ b/app/Models/HeadlessApiToken.php
@@ -6,10 +6,11 @@ namespace App\Models;
 
 use DateTimeInterface;
 use Illuminate\Database\Eloquent\Model;
 use Illuminate\Support\Carbon;
 use Illuminate\Support\Str;
+use InvalidArgumentException;
 use Symfony\Component\HttpFoundation\IpUtils;
 
 /**
  * Token de servicio sin sesión para el consumo Headless API (Astro SSG, webhooks
  * de reconstrucción y agentes CLI-Anything) sobre VPN o Cloudflare Tunnel.
@@ -26,10 +27,17 @@ use Symfony\Component\HttpFoundation\IpUtils;
  * @property Carbon|null $created_at
  * @property Carbon|null $updated_at
  */
 class HeadlessApiToken extends Model
 {
+    /**
+     * Lista cerrada de habilidades que un token puede recibir al emitirse.
+     *
+     * @var list<string>
+     */
+    public const HABILIDADES = ['read:ssg', 'write:cms'];
+
     protected $table = 'headless_api_tokens';
 
     protected $fillable = [
         'name',
         'token_prefix',
@@ -61,30 +69,49 @@ class HeadlessApiToken extends Model
 
     /**
      * Emite un nuevo token en texto claro (entregado una única vez) y persiste
      * únicamente su resumen SHA-256.
      *
-     * @param  array<int, string>  $abilities
+     * @param  array<int, mixed>  $abilities
      * @param  array<int, string>|null  $allowedIps
      * @return array{plainTextToken: string, token: self}
      */
     public static function issue(
         string $name,
         array $abilities = ['read:ssg'],
         ?array $allowedIps = null,
         ?DateTimeInterface $expiresAt = null,
     ): array {
+        $habilidades = [];
+        foreach ($abilities as $ability) {
+            if (! is_string($ability)) {
+                throw new InvalidArgumentException('Habilidad no permitida: (no es texto)');
+            }
+
+            if (! in_array($ability, self::HABILIDADES, true)) {
+                throw new InvalidArgumentException("Habilidad no permitida: {$ability}");
+            }
+
+            $habilidades[] = $ability;
+        }
+
+        $habilidades = array_values(array_unique($habilidades));
+
+        if ($habilidades === []) {
+            throw new InvalidArgumentException('Un token necesita al menos una habilidad.');
+        }
+
         $secret = Str::random(40);
         $prefix = 'hfs_'.substr($secret, 0, 4);
         $plainTextToken = $prefix.'_'.$secret;
 
         /** @var self $token */
         $token = static::query()->create([
             'name' => $name,
             'token_prefix' => $prefix,
             'token_hash' => hash('sha256', $plainTextToken),
-            'abilities' => array_values(array_unique($abilities)),
+            'abilities' => $habilidades,
             'allowed_ips' => $allowedIps !== null && $allowedIps !== [] ? array_values($allowedIps) : null,
             'expires_at' => $expiresAt,
         ]);
 
         return [
diff --git a/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php b/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
new file mode 100644
index 0000000..6053f0e
--- /dev/null
+++ b/tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
@@ -0,0 +1,111 @@
+<?php
+
+declare(strict_types=1);
+
+use App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens;
+use App\Models\HeadlessApiToken;
+use App\Models\User;
+use Database\Seeders\RolesSeeder;
+use Illuminate\Foundation\Testing\RefreshDatabase;
+use Illuminate\Support\Facades\Artisan;
+use Spatie\Permission\PermissionRegistrar;
+
+uses(RefreshDatabase::class);
+
+beforeEach(function () {
+    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
+    app(PermissionRegistrar::class)->forgetCachedPermissions();
+});
+
+function administradorDeHabilidades(): User
+{
+    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
+    $usuario->assignRole('administrator');
+
+    return $usuario;
+}
+
+it('emite con habilidades de la lista', function () {
+    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];
+
+    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('rechaza el comodín total', function () {
+    HeadlessApiToken::issue('x', ['*']);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');
+
+it('rechaza una habilidad inventada', function () {
+    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');
+
+it('rechaza la lista vacía', function () {
+    HeadlessApiToken::issue('x', []);
+})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');
+
+it('no deja fila si rechaza', function () {
+    $lanzo = false;
+    try {
+        HeadlessApiToken::issue('x', ['*']);
+    } catch (InvalidArgumentException) {
+        $lanzo = true;
+    }
+
+    expect($lanzo)->toBeTrue()
+        ->and(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('rechaza un elemento que no es texto', function () {
+    HeadlessApiToken::issue('x', ['read:ssg', 5]);
+})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');
+
+it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
+    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('la consola no emite acceso total', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
+        ->expectsOutputToContain('Habilidad no permitida: *')
+        ->assertFailed();
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la consola sigue emitiendo con habilidades válidas', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
+        ->assertSuccessful();
+
+    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
+});
+
+it('la consola con --json devuelve un error estructurado y ningún token', function () {
+    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
+        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
+        ->doesntExpectOutputToContain('plain_text_token')
+        ->assertFailed();
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la pantalla no emite el comodín ni responde con error 500', function () {
+    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
+    session(['auth.two_factor_verified' => true]);
+    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
+
+    Livewire\Livewire::test(ListHeadlessApiTokens::class)
+        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);
+
+    expect(HeadlessApiToken::query()->count())->toBe(0);
+});
+
+it('la pantalla sigue emitiendo con habilidades de la lista', function () {
+    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
+    session(['auth.two_factor_verified' => true]);
+    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));
+
+    Livewire\Livewire::test(ListHeadlessApiTokens::class)
+        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
+        ->assertHasNoErrors();
+
+    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
+});

exec
/bin/bash -lc "nl -ba app/Http/Controllers/Api/V1/AutoFilamentApiController.php | sed -n '168,235p'
nl -ba config/headless.php | sed -n '36,54p'
nl -ba app/Models/HeadlessApiToken.php | sed -n '160,176p'
nl -ba tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php | sed -n '88,102p'" in /home/cesar/ai-worktrees/portafolio-backend-auditoria-tokens-api
 succeeded in 72ms:
   168	            'data' => $items,
   169	        ]);
   170	    }
   171	
   172	    /**
   173	     * Obtiene un registro individual por su columna `slug_key` o su llave primaria.
   174	     */
   175	    public function show(string $resource, string $slugOrId): JsonResponse
   176	    {
   177	        $descriptor = $this->inspector->findResource($resource);
   178	
   179	        if ($descriptor === null) {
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

codex
1. `app/Models/HeadlessApiToken.php:41-50, 108-115` — `abilities` sigue en `$fillable` y no existe una validación al guardar. `create()`, `fill()` y `update()` pueden persistir `['*']` u otras habilidades fuera de lista; el API genérico también usa `getFillable()` en `AutoFilamentApiController.php:213-219`.  
   Corrección esperada: imponer la invariancia en eventos de persistencia del modelo cuando `abilities` cambie, y cubrir `create/fill/update/forceFill` con pruebas.

2. `app/Filament/Resources/HeadlessApiTokenResource.php:67-73` — El formulario del recurso aún ofrece `'*'`. Aunque actualmente `getPages()` solo expone la página de listado, queda una segunda configuración insegura.  
   Corrección esperada: construir también estas opciones desde `HeadlessApiToken::HABILIDADES`.

3. `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:67-69` — Se eliminan silenciosamente valores no textuales antes de validar. `['read:ssg', 5]` termina emitiendo un token válido en vez de rechazar la entrada malformada.  
   Corrección esperada: conservar los valores recibidos y dejar que la validación central rechace cualquier elemento no textual.

4. `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:90-99` — La prueba de Filament es tautológica: en el commit base la `CheckboxList` ya excluía `'*'`, por lo que puede pasar sin ejecutar el nuevo `catch` ni demostrar la notificación. Tampoco hay pruebas para asignación masiva, `fill/update`, mayúsculas o espacios.  
   Corrección esperada: añadir pruebas que cubran esos escritores y una prueba de error de la acción que realmente ejercite la ruta de manejo de excepción.

5. `app/Models/HeadlessApiToken.php:167-173` — Los tokens existentes con `'*'` siguen concediendo cualquier habilidad. Esto coincide con el plan, pero significa que la lista cerrada solo aplica a nuevas emisiones; no hay migración, revocación ni bloqueo de tokens heredados.  
   Corrección esperada si el requisito es global: inventariar y revocar/migrar esos tokens, o rechazar explícitamente `'*'` durante la autorización.

La validación de `issue()` sí ocurre antes de `Str::random()` y usa comparación estricta. No observé IDOR, inyección SQL ni filtración adicional del secreto en logs; el secreto se devuelve únicamente en los caminos explícitos de emisión. Sintaxis y `git diff --check` pasan; Pint no pudo arrancar por un error local de descompresión del PHAR.

VEREDICTO: CAMBIOS
tokens used
143.231
1. `app/Models/HeadlessApiToken.php:41-50, 108-115` — `abilities` sigue en `$fillable` y no existe una validación al guardar. `create()`, `fill()` y `update()` pueden persistir `['*']` u otras habilidades fuera de lista; el API genérico también usa `getFillable()` en `AutoFilamentApiController.php:213-219`.  
   Corrección esperada: imponer la invariancia en eventos de persistencia del modelo cuando `abilities` cambie, y cubrir `create/fill/update/forceFill` con pruebas.

2. `app/Filament/Resources/HeadlessApiTokenResource.php:67-73` — El formulario del recurso aún ofrece `'*'`. Aunque actualmente `getPages()` solo expone la página de listado, queda una segunda configuración insegura.  
   Corrección esperada: construir también estas opciones desde `HeadlessApiToken::HABILIDADES`.

3. `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:67-69` — Se eliminan silenciosamente valores no textuales antes de validar. `['read:ssg', 5]` termina emitiendo un token válido en vez de rechazar la entrada malformada.  
   Corrección esperada: conservar los valores recibidos y dejar que la validación central rechace cualquier elemento no textual.

4. `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:90-99` — La prueba de Filament es tautológica: en el commit base la `CheckboxList` ya excluía `'*'`, por lo que puede pasar sin ejecutar el nuevo `catch` ni demostrar la notificación. Tampoco hay pruebas para asignación masiva, `fill/update`, mayúsculas o espacios.  
   Corrección esperada: añadir pruebas que cubran esos escritores y una prueba de error de la acción que realmente ejercite la ruta de manejo de excepción.

5. `app/Models/HeadlessApiToken.php:167-173` — Los tokens existentes con `'*'` siguen concediendo cualquier habilidad. Esto coincide con el plan, pero significa que la lista cerrada solo aplica a nuevas emisiones; no hay migración, revocación ni bloqueo de tokens heredados.  
   Corrección esperada si el requisito es global: inventariar y revocar/migrar esos tokens, o rechazar explícitamente `'*'` durante la autorización.

La validación de `issue()` sí ocurre antes de `Str::random()` y usa comparación estricta. No observé IDOR, inyección SQL ni filtración adicional del secreto en logs; el secreto se devuelve únicamente en los caminos explícitos de emisión. Sintaxis y `git diff --check` pasan; Pint no pudo arrancar por un error local de descompresión del PHAR.

VEREDICTO: CAMBIOS
