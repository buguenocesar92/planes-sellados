Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/portafolio-backend-fixture
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23fae-4f14-7433-8058-ca1dd25cd4ff
--------
user
Eres crítico de planes de implementación, en SOLO LECTURA: no edites archivos, no hagas commits ni push, no leas .env, auth.json, allowlists de strix-guard ni credenciales, y no reveles valores de secretos.

Lee el plan en .superpowers/minimax/fixture-clave-generada/plan.md y los archivos que cita (archivo:línea) en este repo. Busca: tests de aceptación que no prueban lo que dicen o que pasarían sin el cambio; archivo:línea que no coinciden con el código; tareas sin comando de verificación o con un comando que da 0 aunque falle; dependencias rotas entre tareas; huecos que dejan al constructor cumplir la letra y no la intención; riesgos de seguridad sin cubrir. No objetes estilo.

Responde en español con objeciones numeradas (concretas, con la corrección esperada) o 'Sin objeciones'. La ÚLTIMA línea debe ser exactamente 'CRITICA: OK' o 'CRITICA: OBJECIONES'.
codex
Voy a revisar el plan, sus referencias y las reglas aplicables del proyecto en modo estrictamente solo lectura. También aplicaré las guías de Laravel y testing para evaluar si las verificaciones realmente prueban la intención.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/ai-worktrees/portafolio-backend-fixture/.agents/skills/laravel-best-practices/SKILL.md && printf '\\n---TESTING---\\n' && sed -n '1,260p' /home/cesar/ai-worktrees/portafolio-backend-fixture/.agents/skills/testing-best-practices/SKILL.md && printf '\\n---RULES INDEX---\\n' && if [ -f .ai/rules/index.md ]; then sed -n '1,240p' .ai/rules/index.md; else echo 'NO_RULES_DIR'; fi" in /home/cesar/ai-worktrees/portafolio-backend-fixture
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

---TESTING---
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

---RULES INDEX---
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

exec
/bin/bash -lc "sed -n '1,320p' .superpowers/minimax/fixture-clave-generada/plan.md" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
# Plan: los tests del scaffold generan sus contraseñas de fixture en vez de llevarlas escritas

Repo `portafolio-backend` (Hefesto). Worktree `~/ai-worktrees/portafolio-backend-fixture`, rama
`bugfix/claude-fixture-clave-generada`, desde `develop` (6ea8958; el remoto está vacío). `vendor/` instalado con
`composer install` dentro del worktree. Mismo cambio que `hefesto-scaffold` PR #209.

## Diagnóstico

- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
  (regla `generic-api-key`) lo marca como secreto. Este repo lo heredó del scaffold. Como el valor
  sigue en la historia, el primer push lo cubre una excepción de strix-guard aprobada por César (carril
  `allowlist-portafolio-backend` en `scripts`); este carril evita que vuelva a aparecer en commits nuevos.
- `:202` (`'otra-contrasena-larga-42'`) tiene la misma forma. Hoy no lo marca, pero una variación lo haría.
- La política (`app/Providers/AppServiceProvider.php:332-337`) exige al menos 12 caracteres con letras y números.
  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
- No se tocan `:164` (`'Corta12345'`, que prueba el rechazo por corta) ni `:173` (`'caballo-correcto-42'`, que prueba
  la aceptación de una frase): su literal es el dato de la prueba.

## Datos de cliente: no

Solo un fixture de test del portafolio propio de César.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es reemplazar dos literales.

## Tarea 1 — Contraseñas generadas en EscaladaDeRolesTest

1. Agrega `use Illuminate\Support\Str;` en el bloque de `use` (orden alfabético; queda después de
   `use Illuminate\Support\Facades\Gate;`).
2. `:120`: `'password' => Str::password(20),`
3. `:202`: `'password' => Str::password(20),`

Nada más cambia en el archivo.

Verificación, con `verificar.sh fixture-clave-generada 1 '<comando>'`, una a la vez, cada una sola y en primer plano:
```
~/bin/carga-segura pb-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura pb-fix-pint -- vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
~/bin/carga-segura pb-fix-leaks -- gitleaks dir --redact --no-banner tests/Feature/EscaladaDeRolesTest.php
test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
```
Las cuatro con salida 0. Las pruebas las corre el CI del PR en GitHub.

Commit (`git -c core.fsmonitor=false commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
`test(seguridad): las contraseñas de fixture se generan en el test y no quedan como literal que el escáner de secretos marca`.
El hook `pre-commit` (gitleaks, Pint y PHPStan de lo staged con el `vendor/` local) se respeta. Si falla, corrige o
escribe `bloqueo.md` con la salida y para.

## Verificación final

Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
```
git status --porcelain -- tests; test -z "$(git status --porcelain -- tests)"
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6ea8958 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Las tres con salida 0. El push lo hace el arquitecto junto con el primer push del repo; el final remoto (CI con Postgres, `--fail-on-skipped`)
se anexa cuando Actions vuelva.

## Prohibiciones del constructor (reglas del 1-dic y del 2-dic)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- Prohibido `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `PHPSTAN_HOOK_OMITIR` y cualquier forma de saltarse los hooks.
- Ningún `docker`; no correr Pest, PHPStan ni builds; no leer `.env` ni credenciales ajenas.
- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.

## Crítica del plan

No es zona sensible: es un fixture de test, sin datos reales ni docker, gh ni red. Constructor: Codex (`codex exec -s workspace-write`), por la regla de Brain del 4-dic: MiniMax no construye planes
cuya verificación pasa por carga-segura. Revisa Gemini.
Crítica con `ARQ_CRITICOS=gemini,copilot,deepseek` (criticos.sh toma el candado de Gemini solo; nunca envolverlo en flock).

## Fuera de alcance

- `.claude/skills/**` y `.agents/skills/**`: el ejemplo de Boost es documentación de terceros que reinstala
  `boost:install` (lo cubre la allowlist).
- Otros tests y repos. La allowlist de strix-guard.

PLAN_LISTO

exec
/bin/bash -lc "printf '%s\\n' '---TEST 1-240---'; nl -ba tests/Feature/EscaladaDeRolesTest.php | sed -n '1,240p'; printf '%s\\n' '---PROVIDER 300-360---'; nl -ba app/Providers/AppServiceProvider.php | sed -n '300,360p'; printf '%s\\n' '---RULES---'; for f in .ai/rules/tests.md .ai/rules/configuracion.md .ai/rules/middleware-del-panel.md .ai/rules/octane.md .ai/rules/proxies-y-limites-por-ip.md .ai/rules/reglas-y-boost.md; do if [ -f \""'$f" ]; then echo "### $f"; sed -n '"'1,260p' \""'$f"; fi; done' in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
---TEST 1-240---
     1	<?php
     2	
     3	use App\Filament\Resources\UserResource\Pages\CreateUser;
     4	use App\Filament\Resources\UserResource\Pages\EditUser;
     5	use App\Models\User;
     6	use Illuminate\Foundation\Testing\RefreshDatabase;
     7	use Illuminate\Support\Facades\Gate;
     8	use Spatie\Activitylog\Models\Activity;
     9	use Spatie\Permission\Models\Permission;
    10	use Spatie\Permission\Models\Role;
    11	
    12	use function Pest\Livewire\livewire;
    13	
    14	/**
    15	 * Quién puede repartir el rol que lo puede todo.
    16	 *
    17	 * La pantalla de usuarios ofrecía la lista completa de roles a cualquiera con
    18	 * permiso para editar cuentas: un encargado al que se le delegó el alta de
    19	 * personal se marcaba «super_admin» a sí mismo y pasaba a ver —y a borrar— todo
    20	 * el sistema. No quedaba rastro de ello en ninguna parte, porque el registro de
    21	 * actividad solo anotaba los ingresos.
    22	 *
    23	 * Lo mismo con la contraseña: el formulario aceptaba «1» aunque la política del
    24	 * sistema exija doce caracteres con letras y números. La política regía en el
    25	 * restablecimiento por correo y no acá, que es justo por donde se crean todas
    26	 * las cuentas del sistema.
    27	 */
    28	uses(RefreshDatabase::class);
    29	
    30	/** El nombre del rol que lo puede todo cambia entre sistemas del ecosistema. */
    31	function rolQuePuedeTodo(): string
    32	{
    33	    return (string) config('filament-shield.super_admin.name', 'super_admin');
    34	}
    35	
    36	beforeEach(function () {
    37	    // El segundo factor no es lo que se prueba acá y su middleware no interviene
    38	    // en las pruebas de componente Livewire.
    39	    config()->set('mfa.enabled', false);
    40	
    41	    Role::findOrCreate(rolQuePuedeTodo(), 'web');
    42	
    43	    $permisos = ['view_any_user', 'view_user', 'create_user', 'update_user'];
    44	
    45	    foreach ($permisos as $permiso) {
    46	        Permission::findOrCreate($permiso, 'web');
    47	    }
    48	
    49	    // Un encargado de personal: puede dar de alta y editar cuentas, y nada más.
    50	    // Es exactamente el perfil al que se delega esto en una organización.
    51	    $encargado = Role::findOrCreate('encargado_de_personal', 'web');
    52	    $encargado->givePermissionTo($permisos);
    53	
    54	    $this->delegado = User::factory()->create();
    55	    $this->delegado->assignRole($encargado);
    56	
    57	    $this->jefatura = User::factory()->create();
    58	    $this->jefatura->assignRole(rolQuePuedeTodo());
    59	
    60	    $this->cuenta = User::factory()->create();
    61	    $this->cuenta->assignRole($encargado);
    62	});
    63	
    64	it('un administrador delegado no puede darle super_admin a otra cuenta', function () {
    65	    // «roles.0» y no «roles»: Filament valida los desplegables de selección
    66	    // múltiple elemento por elemento, así que el error cuelga de cada valor
    67	    // enviado. Con la clave equivocada el test falla aunque el candado funcione.
    68	    $this->actingAs($this->delegado);
    69	
    70	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
    71	        ->fillForm(['roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()]])
    72	        ->call('save')
    73	        ->assertHasFormErrors(['roles.0']);
    74	
    75	    expect($this->cuenta->fresh()?->hasRole(rolQuePuedeTodo()))
    76	        ->toBeFalse('el delegado repartió el rol que lo puede todo');
    77	});
    78	
    79	it('el rechazo se explica en vez de decir que el campo no es válido', function () {
    80	    // El mensaje de fábrica —«el campo roles seleccionado no es válido»— hace
    81	    // pensar que el formulario está roto. Aparece también al editar una cuenta
    82	    // que YA tiene el rol, y ahí es donde más falta hace la explicación.
    83	    $this->actingAs($this->delegado);
    84	
    85	    $componente = livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
    86	        ->fillForm(['roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()]])
    87	        ->call('save');
    88	
    89	    expect($componente->errors()->first('data.roles.0'))
    90	        ->toContain('solo lo puede asignar quien ya lo tiene');
    91	});
    92	
    93	it('un administrador delegado ni siquiera puede abrir su propia cuenta', function () {
    94	    // El camino corto de la escalada era editarse a sí mismo y marcar la casilla.
    95	    // Desde que «UserPolicy» mira al usuario objetivo, el formulario ya no llega
    96	    // a abrirse: el delegado no pasa la autorización sobre su propia ficha. Sus
    97	    // datos personales los cambia por la página de perfil del panel
    98	    // («->profile()» en AdminPanelProvider), que no pasa por esta policy.
    99	    $this->actingAs($this->delegado);
   100	
   101	    expect(Gate::forUser($this->delegado)->allows('update', $this->delegado))
   102	        ->toBeFalse('el delegado puede editar su propia cuenta desde la pantalla de usuarios');
   103	
   104	    livewire(EditUser::class, ['record' => $this->delegado->getKey()])
   105	        ->assertForbidden();
   106	
   107	    expect($this->delegado->fresh()?->hasRole(rolQuePuedeTodo()))
   108	        ->toBeFalse('el delegado se ascendió a sí mismo');
   109	});
   110	
   111	it('un administrador delegado tampoco lo cuela al crear una cuenta nueva', function () {
   112	    // Si solo se tapa la edición, queda abierto crear una cuenta con el rol y
   113	    // entrar con ella.
   114	    $this->actingAs($this->delegado);
   115	
   116	    livewire(CreateUser::class)
   117	        ->fillForm([
   118	            'name' => 'Cuenta de prueba',
   119	            'email' => 'cuenta-nueva@ejemplo.test',
   120	            'password' => 'una-contrasena-larga-42',
   121	            'roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()],
   122	        ])
   123	        ->call('create')
   124	        ->assertHasFormErrors(['roles.0']);
   125	
   126	    expect(User::query()->where('email', 'cuenta-nueva@ejemplo.test')->exists())
   127	        ->toBeFalse('se creó la cuenta con el rol que lo puede todo');
   128	});
   129	
   130	it('quien ya tiene el rol sí lo puede repartir', function () {
   131	    // Si el candado fuera indiscriminado, nadie podría nombrar a un segundo
   132	    // administrador y el arreglo sería peor que el problema.
   133	    $this->actingAs($this->jefatura);
   134	
   135	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
   136	        ->fillForm(['roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()]])
   137	        ->call('save')
   138	        ->assertHasNoFormErrors();
   139	
   140	    expect($this->cuenta->fresh()?->hasRole(rolQuePuedeTodo()))->toBeTrue();
   141	});
   142	
   143	it('un administrador delegado sigue pudiendo repartir los demás roles', function () {
   144	    $otro = Role::findOrCreate('inspector', 'web');
   145	
   146	    $this->actingAs($this->delegado);
   147	
   148	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
   149	        ->fillForm(['roles' => [$otro->getKey()]])
   150	        ->call('save')
   151	        ->assertHasNoFormErrors();
   152	
   153	    expect($this->cuenta->fresh()?->hasRole('inspector'))->toBeTrue();
   154	});
   155	
   156	it('la contraseña que fija un administrador cumple la política del sistema', function () {
   157	    // «Corta12345» son diez caracteres con letras y números: pasa el mínimo de
   158	    // fábrica de Laravel —ocho— y la política del sistema —doce— la rechaza. Si
   159	    // este test se escribiera con una contraseña de tres letras, pasaría con
   160	    // cualquier regla y no comprobaría nada.
   161	    $this->actingAs($this->jefatura);
   162	
   163	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
   164	        ->fillForm(['password' => 'Corta12345'])
   165	        ->call('save')
   166	        ->assertHasFormErrors(['password']);
   167	});
   168	
   169	it('la contraseña larga y con números sí se acepta', function () {
   170	    $this->actingAs($this->jefatura);
   171	
   172	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
   173	        ->fillForm(['password' => 'caballo-correcto-42'])
   174	        ->call('save')
   175	        ->assertHasNoFormErrors();
   176	});
   177	
   178	it('queda constancia de quién cambió los roles de quién', function () {
   179	    // Sin esto, tras un incidente no se puede saber quién repartió qué: el
   180	    // registro de actividad solo anotaba los ingresos.
   181	    $this->actingAs($this->jefatura);
   182	
   183	    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
   184	        ->fillForm(['roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()]])
   185	        ->call('save')
   186	        ->assertHasNoFormErrors();
   187	
   188	    $registro = Activity::query()->where('description', 'cambio de roles')->latest('id')->first();
   189	
   190	    expect($registro)->not->toBeNull('el cambio de roles no dejó rastro');
   191	    expect($registro?->causer_id)->toBe($this->jefatura->getKey());
   192	    expect($registro?->subject_id)->toBe($this->cuenta->getKey());
   193	    expect($registro?->properties->get('despues'))->toContain(rolQuePuedeTodo());
   194	    expect($registro?->properties->get('antes'))->toContain('encargado_de_personal');
   195	});
   196	
   197	it('el historial guarda el cambio de nombre y de correo, nunca la contraseña', function () {
   198	    // La contraseña se guarda cifrada, pero su resumen tampoco tiene por qué
   199	    // quedar copiado en una tabla que lee más gente que la de usuarios.
   200	    $this->cuenta->update([
   201	        'name' => 'Nombre corregido',
   202	        'password' => 'otra-contrasena-larga-42',
   203	    ]);
   204	
   205	    $registro = Activity::query()
   206	        ->where('subject_type', User::class)
   207	        ->where('description', '!=', 'cambio de roles')
   208	        ->latest('id')
   209	        ->first();
   210	
   211	    expect($registro)->not->toBeNull('el cambio de datos de la cuenta no dejó rastro');
   212	    expect(json_encode($registro?->properties))->not->toContain('password');
   213	});
---PROVIDER 300-360---
   300	        }
   301	
   302	        $this->registrarObservadoresHeadless();
   303	    }
   304	
   305	    /**
   306	     * Registra el observador de reconstrucción automática solo sobre los modelos
   307	     * de recursos publicados por la lista permitida para que Astro SSG / Cloudflare
   308	     * Pages se actualice al crear, modificar o eliminar contenido en el panel.
   309	     */
   310	    private function registrarObservadoresHeadless(): void
   311	    {
   312	        $this->app->make(ObservadoresDeRebuild::class)->registrar();
   313	    }
   314	
   315	    /**
   316	     * Qué contraseña se acepta.
   317	     *
   318	     * Doce caracteres con letras y números: es lo que encarece adivinarla.
   319	     *
   320	     * La comprobación contra listas de contraseñas ya filtradas se añade —o no—
   321	     * según «seguridad.filtraciones.modo». En 'apagado' la regla ni se aplica, y
   322	     * eso es deliberado: si en este servidor no se va a comprobar nada, la
   323	     * política no lo promete. Fingir la garantía es peor que no tenerla, porque
   324	     * nadie va a buscar lo que cree que ya está resuelto.
   325	     *
   326	     * Qué pasa cuando la comprobación no se puede hacer lo decide
   327	     * App\Support\VerificadorDeFiltraciones; el porqué de cada modo está en
   328	     * config/seguridad.php.
   329	     */
   330	    private function fijarPoliticaDeContrasenas(): void
   331	    {
   332	        Password::defaults(function (): Password {
   333	            $regla = Password::min(12)->letters()->numbers();
   334	
   335	            return config('seguridad.filtraciones.modo') === VerificadorDeFiltraciones::APAGADO
   336	                ? $regla
   337	                : $regla->uncompromised();
   338	        });
   339	    }
   340	}
---RULES---
### .ai/rules/tests.md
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
### .ai/rules/configuracion.md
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
### .ai/rules/middleware-del-panel.md
---
paths:
  - 'app/Http/Middleware/**'
  - 'app/Providers/AppServiceProvider.php'
  - 'app/Providers/Filament/**'
---

# Middleware del panel: dónde se cuelga para que valga

## `authMiddleware` solo cubre la primera carga

Filament es una aplicación Livewire: abrir una página es una petición normal y sí pasa
por el middleware del panel, pero **borrar, editar o cambiar un estado viajan por el
punto de llamada de Livewire**, que Livewire monta con su propio grupo de middleware.

Un middleware declarado solo en `authMiddleware` deja el panel *pareciendo* protegido:
quien tenga la contraseña no ve el panel pero puede operarlo. Todo middleware propio de
seguridad va también en `Livewire::addPersistentMiddleware([...])` de
`AppServiceProvider`. Lo destapó `RedDeSeguridadTest` en un sistema hermano.

## Dos puntos que ese mecanismo NO alcanza

La subida temporal de archivos y la previsualización no llevan snapshot que verificar,
así que Livewire no les reaplica nada y quedan con `web` a secas. Se arreglan por su
cuenta y ya están puestos: `livewire.temporary_file_upload.middleware` y
`FilePreviewController::$middleware`. No los quites al tocar subidas.

## La cookie de «Recordarme» no vuelve

Duraba 14 meses contra 2 horas de sesión: al vencer la sesión reautenticaba sola, y como
la marca del segundo factor vive en la sesión perdida, el panel saltaba directo a la
pantalla del código **con el MFA como único factor** y filtrando el correo del último que
entró. Por eso `AcotarVidaDeSesion` rechaza `Auth::viaRemember()` y existe
`IgnorarCookieDeRecordar`. La casilla recuerda solo el correo (cifrado, 90 días).

Al añadir una ruta **exenta** del control de MFA (`mfa.verify` es el caso), verifica que
igual rechace la sesión recordada: si no, queda accesible a mano. Candados:
`RecordarmeNoSaltaLaContrasenaTest`, `RecordarElCorreoNoLaSesionTest`.

## `AcotarVidaDeSesion`: doce horas, y ya no mira la red

Techo de **doce** horas (2026-09-09: eran ocho, y cortaban a quien seguía trabajando a
media tarde). **Ya no se ata al prefijo de red**: la comprobación anterior (`PrefijoDeRed`,
ya borrada) cerraba la sesión de quien pasaba del wifi de la oficina a datos móviles, a
media pantalla, porque el middleware es persistente en Livewire. El riesgo aceptado queda
escrito en el docblock de la clase. No la reintroduzcas. Candado: `VidaDeSesionTest`.

## `VerificarMfa::reenviar()`: pedir otro código sin esperar

Mientras el código de MFA de diez minutos siguiera vigente, `mount()` no mandaba uno
nuevo: la única salida era esperar (o recargar, topado por `mfa-envio`). `reenviar()`
invalida el código anterior y manda uno nuevo, con tope de 3 cada 5 minutos por cuenta,
gateado por el mismo `seguridad.limitar_intentos` que el resto de los topes de esta
pantalla. Candado: `MfaReenvioDeCodigoTest`.

## No escribas nombres de panel ni de rol a mano

El panel no se llama `admin` en todos los sistemas (feria usa `feria`, discapacidad usa
`discapacidad`) y el rol de administración no siempre es `super_admin` (feria:
`administrador`). Pregunta por `Filament::getCurrentOrDefaultPanel()` y lee
`config('filament-shield.super_admin.name')`.
### .ai/rules/octane.md
---
paths:
  - 'config/octane.php'
  - 'app/Providers/**'
  - 'app/Services/**'
  - 'app/Jobs/**'
---

# Estado de larga vida bajo Octane

El proceso no muere entre peticiones. Todo lo que dependa de eso se rompe **solo en
producción** y pasa cualquier revisión de código.

## `register_shutdown_function()` no corre por petición

`vendor/laravel/octane/bin/frankenphp-worker.php` es UN script de larga vida en bucle
sobre `frankenphp_handle_request()`: PHP ejecuta las funciones de apagado únicamente
cuando ese script termina (reciclado del worker, `MAX_REQUESTS`). La liberación «al
terminar el request» no ocurre —en un sistema en producción el cupo del semáforo de
cámaras solo lo soltaba el TTL de 330 s— y cada petición deja una clausura acumulada.

Usa `app()->terminating(fn () => …)`, que Octane sí ejecuta por petición. Mantén el
shutdown solo como respaldo para PHP-FPM y solo si la operación es idempotente.

## Los bindings `scoped` se descartan; los `singleton` sobreviven

`filament-shield` se registra como `scoped`. Configurarlo en `boot()` —que corre una
vez al arrancar el worker— hace que desde la **segunda** petición se reconstruya sin tu
configuración: CLI y web calculan permisos distintos, los tests (un solo ciclo de vida)
pasan y el panel devuelve 403. Va en `register()` con `$this->app->extend('filament-shield', …)`
más `alias('filament-shield', FilamentShield::class)`, importando el FQCN concreto, no
el Facade.

Al revés: `Spatie\Permission\PermissionRegistrar` es singleton y se queda vivo, así que
tocar un rol no se reflejaba hasta reiniciar. Por eso está en `config/octane.php` →
`'flush'`. **No lo saques de ahí.**

## `octane:reload` necesita `OCTANE_SERVER`

El default de `config/octane.php` es `roadrunner`, pero los contenedores arrancan con
`--server=frankenphp`. Sin la variable, el reload muere con `Undefined array key
"rpcPort"` y el síntoma engaña: la ruta existe en `route:list` y los tests pasan, pero
en vivo responde el código viejo. La variable vive en `environment:` de
`docker-compose.prod.yml` (versionado), no solo en el `.env`. Candado:
`tests/Unit/OctaneServerConfigTest.php`.
### .ai/rules/proxies-y-limites-por-ip.md
---
paths:
  - 'bootstrap/app.php'
  - 'config/proxies.php'
  - 'app/Providers/AppServiceProvider.php'
  - 'routes/**'
---

# Proxies de confianza y límites por IP

## Nunca `trustProxies(at: '*')`

Con el comodín se aceptan las cabeceras `X-Forwarded-*` vengan de donde vengan, y esas
las escribe cualquiera. Medido en producción: los `throttle:` por IP (ingreso,
recuperar contraseña, denuncia ciudadana, token de la app de terreno) **se evaden
mandando una cabecera distinta en cada petición**, y el `ip_hash` con el que se traza
quién hizo una denuncia guarda lo que diga el atacante — trazabilidad que exige la
Ley 21.719.

El extremo contrario también rompe: sin confiar en nadie detrás del proxy,
`request->ip()` es `127.0.0.1` para todo el mundo y todos los límites caen en una sola
cubeta, bloqueándose los usuarios entre sí.

## Dónde va, y por qué ahí

`TrustProxies::at(config('proxies.confiables'))` en `AppServiceProvider::boot()`, con
`config/proxies.php` (rangos privados por omisión, acotable con `TRUSTED_PROXIES`).

**No lo muevas a `bootstrap/app.php`**: allí la configuración todavía no está cargada y
`config()` lanza excepción. Ese es el motivo de que el scaffold lo tenga en el provider
y no donde lo pondría la documentación de Laravel.

Detección en cualquier repo hermano: `grep -rn "trustProxies(at: '\*')" */bootstrap/app.php`.
### .ai/rules/reglas-y-boost.md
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

exec
/bin/bash -lc "composer show --direct --format=json | sed -n '1,240p'; printf '%s\\n' '---STR PASSWORD SOURCE---'; rg -n -C 12 \"function password|static function password|password\\(\" vendor/laravel/framework/src/Illuminate/Support/Str.php vendor/laravel/framework/src/Illuminate/Validation/Rules/Password.php 2>/dev/null | sed -n '1,260p'; printf '%s\\n' '---TEST CONFIG/HELPERS---'; rg -n \"EscaladaDeRolesTest|Password:[REDACTED_SECRET]" tests app composer.json .github scripts .superpowers 2>/dev/null | sed -n '1,320p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 203ms:
PHP temp directory (/tmp) does not exist or is not writable to Composer. Set sys_temp_dir in your php.ini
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
            "version": "v5.11.0",
            "description": "A collection of full-stack components for accelerated Laravel app development.",
            "abandoned": false
        },
        {
            "name": "filament/upgrade",
            "direct-dependency": true,
            "homepage": "https://github.com/filamentphp/filament",
            "source": "https://github.com/filamentphp/filament",
            "version": "v5.10.1",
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
            "version": "v13.42.0",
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
            "direct-dependency": true,
            "homepage": "https://sentry.io",
            "source": "https://github.com/getsentry/sentry-laravel/tree/4.27.0",
            "version": "4.27.0",
            "description": "Laravel SDK for Sentry (https://sentry.io)",
            "abandoned": false
        },
        {
            "name": "spatie/laravel-activitylog",
            "direct-dependency": true,
            "homepage": "https://github.com/spatie/activitylog",
            "source": "https://github.com/spatie/laravel-activitylog/tree/4.12.3",
            "version": "4.12.3",
            "description": "A very simple activity logger to monitor the users of your website or application",
            "abandoned": false
        },
        {
            "name": "spatie/laravel-backup",
            "direct-dependency": true,
            "homepage": "https://github.com/spatie/laravel-backup",
---STR PASSWORD SOURCE---
vendor/laravel/framework/src/Illuminate/Support/Str.php-1085-    }
vendor/laravel/framework/src/Illuminate/Support/Str.php-1086-
vendor/laravel/framework/src/Illuminate/Support/Str.php-1087-    /**
vendor/laravel/framework/src/Illuminate/Support/Str.php-1088-     * Generate a random, secure password.
vendor/laravel/framework/src/Illuminate/Support/Str.php-1089-     *
vendor/laravel/framework/src/Illuminate/Support/Str.php-1090-     * @param  int  $length
vendor/laravel/framework/src/Illuminate/Support/Str.php-1091-     * @param  bool  $letters
vendor/laravel/framework/src/Illuminate/Support/Str.php-1092-     * @param  bool  $numbers
vendor/laravel/framework/src/Illuminate/Support/Str.php-1093-     * @param  bool  $symbols
vendor/laravel/framework/src/Illuminate/Support/Str.php-1094-     * @param  bool  $spaces
vendor/laravel/framework/src/Illuminate/Support/Str.php-1095-     * @return ($letters is false ? ($numbers is true ? ($symbols is false ? ($spaces is false ? numeric-string : string) : string) : string) : string)
vendor/laravel/framework/src/Illuminate/Support/Str.php-1096-     */
vendor/laravel/framework/src/Illuminate/Support/Str.php:1097:    public static function password($length = 32, $letters = true, $numbers = true, $symbols = true, $spaces = false)
vendor/laravel/framework/src/Illuminate/Support/Str.php-1098-    {
vendor/laravel/framework/src/Illuminate/Support/Str.php-1099-        $password = new Collection();
vendor/laravel/framework/src/Illuminate/Support/Str.php-1100-
vendor/laravel/framework/src/Illuminate/Support/Str.php-1101-        $options = (new Collection([
vendor/laravel/framework/src/Illuminate/Support/Str.php-1102-            'letters' => $letters === true ? [
vendor/laravel/framework/src/Illuminate/Support/Str.php-1103-                'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k',
vendor/laravel/framework/src/Illuminate/Support/Str.php-1104-                'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v',
vendor/laravel/framework/src/Illuminate/Support/Str.php-1105-                'w', 'x', 'y', 'z', 'A', 'B', 'C', 'D', 'E', 'F', 'G',
vendor/laravel/framework/src/Illuminate/Support/Str.php-1106-                'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
vendor/laravel/framework/src/Illuminate/Support/Str.php-1107-                'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
vendor/laravel/framework/src/Illuminate/Support/Str.php-1108-            ] : null,
vendor/laravel/framework/src/Illuminate/Support/Str.php-1109-            'numbers' => $numbers === true ? [
---TEST CONFIG/HELPERS---
.superpowers/minimax/fixture-clave-generada/critica-codex.md:175:- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
.superpowers/minimax/fixture-clave-generada/critica-codex.md:181:  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
.superpowers/minimax/fixture-clave-generada/critica-codex.md:193:## Tarea 1 — Contraseñas generadas en EscaladaDeRolesTest
.superpowers/minimax/fixture-clave-generada/critica-codex.md:197:2. `:120`: `'password' => Str::password(20),`
.superpowers/minimax/fixture-clave-generada/critica-codex.md:198:3. `:202`: `'password' => Str::password(20),`
.superpowers/minimax/fixture-clave-generada/critica-codex.md:202:Verificación, con `verificar.sh fixture-clave-generada 1 '<comando>'`, una a la vez, cada una sola y en primer plano:
.superpowers/minimax/fixture-clave-generada/critica-codex.md:204:~/bin/carga-segura pb-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/critica-codex.md:205:~/bin/carga-segura pb-fix-pint -- vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/critica-codex.md:206:~/bin/carga-segura pb-fix-leaks -- gitleaks dir --redact --no-banner tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/critica-codex.md:207:test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
.superpowers/minimax/fixture-clave-generada/critica-codex.md:211:Commit (`git -c core.fsmonitor=false commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
.superpowers/minimax/fixture-clave-generada/critica-codex.md:213:El hook `pre-commit` (gitleaks, Pint y PHPStan de lo staged con el `vendor/` local) se respeta. Si falla, corrige o
.superpowers/minimax/fixture-clave-generada/critica-codex.md:218:Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
.superpowers/minimax/fixture-clave-generada/critica-codex.md:221:~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6ea8958 .
.superpowers/minimax/fixture-clave-generada/critica-codex.md:222:~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/fixture-clave-generada/critica-codex.md:224:Las tres con salida 0. El push lo hace el arquitecto junto con el primer push del repo; el final remoto (CI con Postgres, `--fail-on-skipped`)
.superpowers/minimax/fixture-clave-generada/critica-codex.md:230:- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
.superpowers/minimax/fixture-clave-generada/critica-codex.md:233:- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.
.superpowers/minimax/fixture-clave-generada/critica-codex.md:238:cuya verificación pasa por carga-segura. Revisa Gemini.
.superpowers/minimax/fixture-clave-generada/critica-codex.md:250:/bin/bash -lc "printf '%s\\n' '---TEST 1-240---'; nl -ba tests/Feature/EscaladaDeRolesTest.php | sed -n '1,240p'; printf '%s\\n' '---PROVIDER 300-360---'; nl -ba app/Providers/AppServiceProvider.php | sed -n '300,360p'; printf '%s\\n' '---RULES---'; for f in .ai/rules/tests.md .ai/rules/configuracion.md .ai/rules/middleware-del-panel.md .ai/rules/octane.md .ai/rules/proxies-y-limites-por-ip.md .ai/rules/reglas-y-boost.md; do if [ -f \""'$f" ]; then echo "### $f"; sed -n '"'1,260p' \""'$f"; fi; done' in /home/cesar/ai-worktrees/portafolio-backend-fixture
.superpowers/minimax/fixture-clave-generada/critica-codex.md:497:   330	    private function fijarPoliticaDeContrasenas(): void
.superpowers/minimax/fixture-clave-generada/critica-codex.md:499:   332	        Password::defaults(function (): Password {
.superpowers/minimax/fixture-clave-generada/critica-codex.md:790:/bin/bash -lc "composer show --direct --format=json | sed -n '1,240p'; printf '%s\\n' '---STR PASSWORD SOURCE---'; rg -n -C 12 \"function password|static function password|password\\(\" vendor/laravel/framework/src/Illuminate/Support/Str.php vendor/laravel/framework/src/Illuminate/Validation/Rules/Password.php 2>/dev/null | sed -n '1,260p'; printf '%s\\n' '---TEST CONFIG/HELPERS---'; rg -n \"EscaladaDeRolesTest|Password:[REDACTED_SECRET]" tests app composer.json .github scripts .superpowers 2>/dev/null | sed -n '1,320p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
.superpowers/minimax/fixture-clave-generada/plan.md:9:- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
.superpowers/minimax/fixture-clave-generada/plan.md:15:  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
.superpowers/minimax/fixture-clave-generada/plan.md:27:## Tarea 1 — Contraseñas generadas en EscaladaDeRolesTest
.superpowers/minimax/fixture-clave-generada/plan.md:31:2. `:120`: `'password' => Str::password(20),`
.superpowers/minimax/fixture-clave-generada/plan.md:32:3. `:202`: `'password' => Str::password(20),`
.superpowers/minimax/fixture-clave-generada/plan.md:36:Verificación, con `verificar.sh fixture-clave-generada 1 '<comando>'`, una a la vez, cada una sola y en primer plano:
.superpowers/minimax/fixture-clave-generada/plan.md:38:~/bin/carga-segura pb-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/plan.md:39:~/bin/carga-segura pb-fix-pint -- vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/plan.md:40:~/bin/carga-segura pb-fix-leaks -- gitleaks dir --redact --no-banner tests/Feature/EscaladaDeRolesTest.php
.superpowers/minimax/fixture-clave-generada/plan.md:41:test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
.superpowers/minimax/fixture-clave-generada/plan.md:45:Commit (`git -c core.fsmonitor=false commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
.superpowers/minimax/fixture-clave-generada/plan.md:47:El hook `pre-commit` (gitleaks, Pint y PHPStan de lo staged con el `vendor/` local) se respeta. Si falla, corrige o
.superpowers/minimax/fixture-clave-generada/plan.md:52:Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
.superpowers/minimax/fixture-clave-generada/plan.md:55:~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6ea8958 .
.superpowers/minimax/fixture-clave-generada/plan.md:56:~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
.superpowers/minimax/fixture-clave-generada/plan.md:58:Las tres con salida 0. El push lo hace el arquitecto junto con el primer push del repo; el final remoto (CI con Postgres, `--fail-on-skipped`)
.superpowers/minimax/fixture-clave-generada/plan.md:64:- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
.superpowers/minimax/fixture-clave-generada/plan.md:67:- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.
.superpowers/minimax/fixture-clave-generada/plan.md:72:cuya verificación pasa por carga-segura. Revisa Gemini.
.github/workflows/ci.yml:431:    name: Secretos (gitleaks)
.github/workflows/ci.yml:439:          fetch-depth: 0   # sin el historial completo, `gitleaks git` no ve nada
.github/workflows/ci.yml:441:      # Binario oficial en vez del action: el action de gitleaks pide licencia
.github/workflows/ci.yml:443:      - name: Instalar gitleaks
.github/workflows/ci.yml:448:          curl -sL "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz" \
.github/workflows/ci.yml:449:            | tar -xz -C /usr/local/bin gitleaks
.github/workflows/ci.yml:450:          gitleaks version
.github/workflows/ci.yml:453:        run: gitleaks dir . --no-banner --redact --config .gitleaks.toml
.github/workflows/ci.yml:456:        run: gitleaks git . --no-banner --redact --config .gitleaks.toml
app/Providers/AppServiceProvider.php:208:        $this->fijarPoliticaDeContrasenas();
app/Providers/AppServiceProvider.php:330:    private function fijarPoliticaDeContrasenas(): void
app/Providers/AppServiceProvider.php:332:        Password::defaults(function (): Password {
app/Providers/Filament/AdminPanelProvider.php:61:            // tampoco validaba nada propio: solo `Password::defaults()`, que este
tests/Feature/ComprobacionDeFiltracionesTest.php:164:    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeFalse();
tests/Feature/ComprobacionDeFiltracionesTest.php:170:    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeTrue();
tests/Feature/PoliticaContrasenaTest.php:24:        ['clave' => ['required', Password::defaults()]],
tests/Feature/PoliticaContrasenaTest.php:33:        ['clave' => ['required', Password::defaults()]],
tests/Feature/PoliticaContrasenaTest.php:42:        ['clave' => ['required', Password::defaults()]],
tests/Feature/PoliticaContrasenaTest.php:55:    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeTrue();
app/Filament/Resources/UserResource.php:73:                // «AppServiceProvider::fijarPoliticaDeContrasenas()»): cada alta
app/Filament/Resources/UserResource.php:92:                            $password = Str::password(16, symbols: true);

exec
/bin/bash -lc "nl -ba vendor/laravel/framework/src/Illuminate/Support/Str.php | sed -n '1080,1165p'; printf '%s\\n' '---USER RESOURCE---'; nl -ba app/Filament/Resources/UserResource.php | sed -n '50,115p'; printf '%s\\n' '---TEST RULE DETAIL---'; for f in .agents/skills/testing-best-practices/rules/review.md .agents/skills/testing-best-practices/rules/assertions.md .agents/skills/testing-best-practices/rules/endpoint-tests.md .agents/skills/testing-best-practices/rules/security.md .agents/skills/laravel-best-practices/rules/security.md; do echo \"### "'$f"; sed -n '"'1,280p' \""'$f"; done' in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
  1080	     * @return string
  1081	     */
  1082	    public static function pluralPascal($value, $count = 2)
  1083	    {
  1084	        return static::pluralStudly($value, $count);
  1085	    }
  1086	
  1087	    /**
  1088	     * Generate a random, secure password.
  1089	     *
  1090	     * @param  int  $length
  1091	     * @param  bool  $letters
  1092	     * @param  bool  $numbers
  1093	     * @param  bool  $symbols
  1094	     * @param  bool  $spaces
  1095	     * @return ($letters is false ? ($numbers is true ? ($symbols is false ? ($spaces is false ? numeric-string : string) : string) : string) : string)
  1096	     */
  1097	    public static function password($length = 32, $letters = true, $numbers = true, $symbols = true, $spaces = false)
  1098	    {
  1099	        $password = new Collection();
  1100	
  1101	        $options = (new Collection([
  1102	            'letters' => $letters === true ? [
  1103	                'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k',
  1104	                'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v',
  1105	                'w', 'x', 'y', 'z', 'A', 'B', 'C', 'D', 'E', 'F', 'G',
  1106	                'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
  1107	                'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
  1108	            ] : null,
  1109	            'numbers' => $numbers === true ? [
  1110	                '0', '1', '2', '3', '4', '5', '6', '7', '8', '9',
  1111	            ] : null,
  1112	            'symbols' => $symbols === true ? [
  1113	                '~', '!', '#', '$', '%', '^', '&', '*', '(', ')', '-',
  1114	                '_', '.', ',', '<', '>', '?', '/', '\\', '{', '}', '[',
  1115	                ']', '|', ':', ';',
  1116	            ] : null,
  1117	            'spaces' => $spaces === true ? [' '] : null,
  1118	        ]))
  1119	            ->filter();
  1120	
  1121	        if ($options->isEmpty()) {
  1122	            throw new InvalidArgumentException('At least one character pool must be enabled.');
  1123	        }
  1124	
  1125	        $allCharacters = $options->flatten();
  1126	
  1127	        $options->shuffle()
  1128	            ->take(max(0, $length))
  1129	            ->each(fn ($c) => $password->push($c[random_int(0, count($c) - 1)]));
  1130	
  1131	        $length = max(0, $length - $password->count());
  1132	
  1133	        return $password->merge($allCharacters->pipe(
  1134	            fn ($c) => Collection::times($length, fn () => $c[random_int(0, $c->count() - 1)])
  1135	        ))->shuffle()->implode('');
  1136	    }
  1137	
  1138	    /**
  1139	     * Find the multi-byte safe position of the first occurrence of a given substring in a string.
  1140	     *
  1141	     * @param  string  $haystack
  1142	     * @param  string  $needle
  1143	     * @param  int  $offset
  1144	     * @param  string|null  $encoding
  1145	     * @return ($haystack is '' ? false : ($needle is '' ? false : int|false))
  1146	     */
  1147	    public static function position($haystack, $needle, $offset = 0, $encoding = null)
  1148	    {
  1149	        return mb_strpos($haystack, (string) $needle, $offset, $encoding);
  1150	    }
  1151	
  1152	    /**
  1153	     * Generate a more truly "random" alpha-numeric string.
  1154	     *
  1155	     * @param  int  $length
  1156	     * @return string
  1157	     */
  1158	    public static function random($length = 16)
  1159	    {
  1160	        return (static::$randomStringFactory ?? function ($length) {
  1161	            $string = '';
  1162	
  1163	            while (($len = strlen($string)) < $length) {
  1164	                $size = $length - $len;
  1165	
---USER RESOURCE---
    50	    {
    51	        return auth()->user()?->can('view_any_user') ?? false;
    52	    }
    53	
    54	    public static function form(Schema $schema): Schema
    55	    {
    56	        return $schema->columns(2)->components([
    57	            TextInput::make('name')->label('Nombre')->required()->maxLength(255),
    58	            TextInput::make('email')->label('Correo')->email()->required()
    59	                ->unique(ignoreRecord: true)->maxLength(255),
    60	            TextInput::make('password')->label('Contraseña')->password()->revealable()
    61	                ->required(fn (string $operation): bool => $operation === 'create')
    62	                ->dehydrated(fn (?string $state): bool => filled($state))
    63	                ->helperText('En edición, dejar en blanco para mantener la actual.')
    64	                ->maxLength(255)
    65	                // La política del sistema —doce caracteres con letras y
    66	                // números— regía en el restablecimiento por correo y no acá,
    67	                // que es por donde se crean todas las cuentas: un administrador
    68	                // podía dejar «1». La condición evita que salte al editar sin
    69	                // tocar la contraseña, que es el caso normal y llega en blanco.
    70	                //
    71	                // «Password::default()» agrega «uncompromised()» salvo que
    72	                // «seguridad.filtraciones.modo» esté en 'apagado' (ver
    73	                // «AppServiceProvider::fijarPoliticaDeContrasenas()»): cada alta
    74	                // o cambio de contraseña desde ESTE formulario hace una llamada
    75	                // de red saliente a la API de Have I Been Pwned —solo manda un
    76	                // fragmento del resumen k-anonymity de la contraseña, nunca la
    77	                // contraseña en sí— para comprobar que no esté en una filtración
    78	                // conocida.
    79	                //
    80	                // Sin salida a internet desde el servidor, lo que pasa lo decide
    81	                // ese modo y NO se decide solo: en 'cerrado' el alta se bloquea
    82	                // y queda escrito por qué; en 'apagado' no se comprueba nada y
    83	                // la política tampoco lo promete. Lo que ya no puede pasar es lo
    84	                // que hacía el verificador de fábrica, que daba la contraseña
    85	                // por limpia sin haberla comprobado.
    86	                ->rule(Password::default(), fn (?string $state): bool => filled($state))
    87	                ->suffixAction(
    88	                    Action::make('generatePassword')
    89	                        ->icon('heroicon-m-key')
    90	                        ->tooltip('Generar contraseña segura')
    91	                        ->action(function (Set $set) {
    92	                            $password = Str::password(16, symbols: true);
    93	                            $set('password', $password);
    94	
    95	                            Notification::make()
    96	                                ->title('Contraseña segura generada')
    97	                                ->body('Haz clic en el icono del ojo para verla.')
    98	                                ->success()
    99	                                ->send();
   100	                        })
   101	                ),
   102	            Select::make('roles')->label('Roles')
   103	                ->relationship('roles', 'name')
   104	                ->multiple()->preload()->required()
   105	                // Nadie reparte el rol que lo puede todo si no lo tiene. Sin
   106	                // esto, a quien se le delegaba el alta de personal —solo
   107	                // «update_user»— se marcaba la casilla y pasaba a mandar en el
   108	                // sistema entero.
   109	                //
   110	                // No es solo cosmético: Filament vacía la regla «in» del campo
   111	                // cuando el valor enviado corresponde a una opción
   112	                // deshabilitada, así que reenviar la petición a mano tampoco
   113	                // sirve. Se compara la etiqueta porque el valor de la opción es
   114	                // la clave del rol, no su nombre.
   115	                ->disableOptionWhen(fn (mixed $label): bool => $label === static::rolQueLoPuedeTodo()
---TEST RULE DETAIL---
### .agents/skills/testing-best-practices/rules/review.md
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
### .agents/skills/testing-best-practices/rules/assertions.md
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
### .agents/skills/testing-best-practices/rules/endpoint-tests.md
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
### .agents/skills/testing-best-practices/rules/security.md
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
### .agents/skills/laravel-best-practices/rules/security.md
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

codex
Ya confirmé que las referencias principales del plan apuntan a las líneas actuales. Estoy contrastando ahora el comportamiento real de `Str::password`, la configuración del formulario y el flujo de CI/verificación para separar riesgos reales de simples diferencias de estilo.
exec
/bin/bash -lc "printf '%s\\n' '---TRACKING/STATUS (sin contenido sensible)---'; git status --short; git ls-files -- .superpowers/minimax/fixture-clave-generada/plan.md .superpowers/minimax/fixture-clave-generada/critica-codex.md tests/Feature/EscaladaDeRolesTest.php app/Providers/AppServiceProvider.php; printf '%s\\n' '---TEST COMMANDS/CI---'; rg -n -C 5 \"php artisan test|vendor/bin/pest|fail-on-skipped|EscaladaDeRolesTest|gitleaks dir|gitleaks git\" .github/workflows/ci.yml composer.json phpunit.xml* 2>/dev/null | sed -n '1,360p'; printf '%s\\n' '---FILES REFERENCED BY PLAN THAT EXIST---'; for p in verificar.sh scripts/str* scripts; do if [ -e \""'$p" ]; then stat -c '"'%F %n' \""'$p" 2>/dev/null; fi; done; printf '"'%s\\n' '---NEARBY TESTS FOR PASSWORD---'; nl -ba tests/Feature/PoliticaContrasenaTest.php | sed -n '1,130p'; nl -ba tests/Feature/ComprobacionDeFiltracionesTest.php | sed -n '145,185p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 29ms:
---TRACKING/STATUS (sin contenido sensible)---
app/Providers/AppServiceProvider.php
tests/Feature/EscaladaDeRolesTest.php
---TEST COMMANDS/CI---
.github/workflows/ci.yml-168-        run: |
.github/workflows/ci.yml-169-          if [ -n "$COMPOSER_GH_TOKEN" ]; then
.github/workflows/ci.yml-170-              # shellcheck disable=SC2155
.github/workflows/ci.yml-171-              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
.github/workflows/ci.yml-172-          fi
.github/workflows/ci.yml:173:          php -d memory_limit=1G ./vendor/bin/pest
.github/workflows/ci.yml-174-
.github/workflows/ci.yml-175-      # hefesto/php nace dentro del scaffold (packages/hefesto-php) y su suite no
.github/workflows/ci.yml-176-      # está en los testsuite de phpunit.xml: sin estos pasos no la corre nadie.
.github/workflows/ci.yml-177-      # Corre con el vendor del PAQUETE: sus dependencias de desarrollo (testbench,
.github/workflows/ci.yml-178-      # Filament) no entran al composer.json raíz, que viaja a cada proyecto generado.
--
.github/workflows/ci.yml-183-        run: composer install --no-interaction --no-progress --prefer-dist
.github/workflows/ci.yml-184-
.github/workflows/ci.yml-185-      - name: Pest del paquete hefesto/php
.github/workflows/ci.yml-186-        if: hashFiles('packages/hefesto-php/composer.json') != ''
.github/workflows/ci.yml-187-        working-directory: packages/hefesto-php
.github/workflows/ci.yml:188:        run: php -d memory_limit=1G vendor/bin/pest
.github/workflows/ci.yml-189-
.github/workflows/ci.yml-190-      - name: PHPStan del paquete hefesto/php (nivel 8)
.github/workflows/ci.yml-191-        if: hashFiles('packages/hefesto-php/composer.json') != ''
.github/workflows/ci.yml-192-        working-directory: packages/hefesto-php
.github/workflows/ci.yml-193-        run: vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress
--
.github/workflows/ci.yml-434-    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
.github/workflows/ci.yml-435-    timeout-minutes: 30
.github/workflows/ci.yml-436-    steps:
.github/workflows/ci.yml-437-      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
.github/workflows/ci.yml-438-        with:
.github/workflows/ci.yml:439:          fetch-depth: 0   # sin el historial completo, `gitleaks git` no ve nada
.github/workflows/ci.yml-440-
.github/workflows/ci.yml-441-      # Binario oficial en vez del action: el action de gitleaks pide licencia
.github/workflows/ci.yml-442-      # para organizaciones, y así la versión queda fijada y a la vista.
.github/workflows/ci.yml-443-      - name: Instalar gitleaks
.github/workflows/ci.yml-444-        env:
--
.github/workflows/ci.yml-448-          curl -sL "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz" \
.github/workflows/ci.yml-449-            | tar -xz -C /usr/local/bin gitleaks
.github/workflows/ci.yml-450-          gitleaks version
.github/workflows/ci.yml-451-
.github/workflows/ci.yml-452-      - name: Buscar credenciales en el árbol de trabajo
.github/workflows/ci.yml:453:        run: gitleaks dir . --no-banner --redact --config .gitleaks.toml
.github/workflows/ci.yml-454-
.github/workflows/ci.yml-455-      - name: Buscar credenciales en el historial
.github/workflows/ci.yml:456:        run: gitleaks git . --no-banner --redact --config .gitleaks.toml
---FILES REFERENCED BY PLAN THAT EXIST---
---NEARBY TESTS FOR PASSWORD---
     1	<?php
     2	
     3	use App\Support\VerificadorDeFiltraciones;
     4	use Illuminate\Support\Facades\Validator;
     5	use Illuminate\Validation\Rules\Password;
     6	
     7	/**
     8	 * Qué contraseña se acepta.
     9	 *
    10	 * Sin política, el mínimo de Laravel son ocho caracteres y cualquier cosa entra.
    11	 * Doce con letras y números es lo que encarece adivinarla; la comprobación
    12	 * contra listas de contraseñas filtradas no se hace en las pruebas, porque
    13	 * depende de la red y un rojo por ahí no significaría nada.
    14	 *
    15	 * Qué pasa con esa comprobación cuando la red no está —que es el caso que de
    16	 * verdad importa— se prueba aparte, en «ComprobacionDeFiltracionesTest».
    17	 */
    18	it('rechaza una contraseña de diez caracteres, que el mínimo de fábrica aceptaría', function () {
    19	    // Diez con letras y números pasa el mínimo de Laravel (ocho). Si este test
    20	    // se escribiera con siete caracteres, pasaría sin política ninguna y no
    21	    // comprobaría nada.
    22	    $falla = Validator::make(
    23	        ['clave' => 'Corta12345'],
    24	        ['clave' => ['required', Password::defaults()]],
    25	    )->fails();
    26	
    27	    expect($falla)->toBeTrue();
    28	});
    29	
    30	it('rechaza una contraseña larga sin números', function () {
    31	    $falla = Validator::make(
    32	        ['clave' => 'solamenteletras'],
    33	        ['clave' => ['required', Password::defaults()]],
    34	    )->fails();
    35	
    36	    expect($falla)->toBeTrue();
    37	});
    38	
    39	it('acepta una contraseña larga con letras y números', function () {
    40	    $falla = Validator::make(
    41	        ['clave' => 'caballo-correcto-42'],
    42	        ['clave' => ['required', Password::defaults()]],
    43	    )->fails();
    44	
    45	    expect($falla)->toBeFalse();
    46	});
    47	
    48	it('fuera de las pruebas se comprueba contra listas de contraseñas filtradas', function () {
    49	    // La comprobación manda solo un fragmento del resumen criptográfico, nunca
    50	    // la contraseña. Acá se comprueba de verdad —no leyendo el archivo—: con el
    51	    // modo puesto en cualquier cosa que no sea 'apagado', la política tiene que
    52	    // llevar la regla.
    53	    config()->set('seguridad.filtraciones.modo', VerificadorDeFiltraciones::CERRADO);
    54	
    55	    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeTrue();
    56	});
   145	            && ! str_contains($url, $clave)
   146	            && ! str_contains($url, substr($resumen, 5));
   147	    });
   148	});
   149	
   150	it('la espera es corta: una isla sin salida no cuelga el alta treinta segundos', function () {
   151	    // El verificador de fábrica espera 30 s por defecto. Multiplicado por cada
   152	    // alta o cambio de contraseña, en una isla sin salida es media pantalla
   153	    // colgada por nada.
   154	    expect((int) config('seguridad.filtraciones.espera_segundos'))
   155	        ->toBeLessThanOrEqual(5)
   156	        ->toBeGreaterThan(0);
   157	});
   158	
   159	it('en modo apagado la política ni siquiera promete comprobar filtraciones', function () {
   160	    // Es la diferencia entre no tener la garantía y fingir que se tiene: si no
   161	    // se va a comprobar, la regla no lo dice.
   162	    config()->set('seguridad.filtraciones.modo', VerificadorDeFiltraciones::APAGADO);
   163	
   164	    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeFalse();
   165	});
   166	
   167	it('en cualquier otro modo la política sí comprueba filtraciones', function () {
   168	    config()->set('seguridad.filtraciones.modo', VerificadorDeFiltraciones::CERRADO);
   169	
   170	    expect(Password::defaults()->appliedRules()['uncompromised'])->toBeTrue();
   171	});
   172	
   173	it('el verificador que usa el sistema es el propio, no el de fábrica', function () {
   174	    expect(app(UncompromisedVerifier::class))
   175	        ->toBeInstanceOf(VerificadorDeFiltraciones::class);
   176	});
   177	
   178	it('el mensaje al usuario no afirma que la contraseña esté filtrada cuando no se pudo comprobar', function () {
   179	    $mensaje = (string) trans('validation.password.uncompromised');
   180	
   181	    expect(str_contains($mensaje, 'no se pudo comprobar'))
   182	        ->toBeTrue('El rechazo por falta de comprobación no puede leerse como «tu contraseña está filtrada».');
   183	});

exec
/bin/bash -lc "printf '%s\\n' '---TEST BOOTSTRAP/ENVIRONMENT REFERENCES---'; rg -n \"filtraciones\\.modo|RefreshDatabase|DB_CONNECTION|withoutExceptionHandling|Http::fake|uncompromised|Password:[REDACTED_SECRET]" tests/Feature/EscaladaDeRolesTest.php tests/Pest.php tests/bootstrap.php phpunit.xml* config/seguridad.php app/Support/VerificadorDeFiltraciones.php app/Filament/Resources/UserResource.php 2>/dev/null | sed -n '1,280p'; printf '%s\\n' '---CONFIG SECURITY (selected keys only)---'; rg -n \"filtraciones|modo|espera|env\\(\" config/seguridad.php 2>/dev/null | sed -n '1,180p'; printf '%s\\n' '---CI TEST JOB CONTEXT---'; nl -ba .github/workflows/ci.yml | sed -n '130,180p'; printf '%s\\n' '---COMPOSER SCRIPTS---'; rg -n -C 3 '\"scripts\"|test|pint|phpstan' composer.json | sed -n '1,220p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
---TEST BOOTSTRAP/ENVIRONMENT REFERENCES---
app/Filament/Resources/UserResource.php:71:                // «Password::default()» agrega «uncompromised()» salvo que
app/Filament/Resources/UserResource.php:72:                // «seguridad.filtraciones.modo» esté en 'apagado' (ver
app/Filament/Resources/UserResource.php:86:                ->rule(Password::default(), fn (?string $state): bool => filled($state))
app/Support/VerificadorDeFiltraciones.php:66:            (string) config('seguridad.filtraciones.modo', self::CERRADO),
tests/bootstrap.php:4: * SALVAGUARDA: la suite usa RefreshDatabase — si por configuración del entorno
tests/bootstrap.php:7: * sin esta guardia, RefreshDatabase puede borrar la BD de desarrollo.)
tests/Pest.php:17: // ->use(Illuminate\Foundation\Testing\RefreshDatabase::class)
tests/Feature/EscaladaDeRolesTest.php:6:use Illuminate\Foundation\Testing\RefreshDatabase;
tests/Feature/EscaladaDeRolesTest.php:28:uses(RefreshDatabase::class);
config/seguridad.php:162:    |              promete: la regla «uncompromised» ni se aplica. Es lo que
---CONFIG SECURITY (selected keys only)---
21:    'limitar_intentos' => env(
23:        ! in_array(env('APP_ENV', 'production'), ['local', 'testing'], true),
114:    'codigos_por_ventana' => (int) env('SEGURIDAD_CODIGOS_POR_VENTANA', 5),
116:    'ventana_de_codigos_en_minutos' => (int) env('SEGURIDAD_VENTANA_CODIGOS_MINUTOS', 30),
118:    'ancho_maximo_de_imagen' => (int) env('SEGURIDAD_ANCHO_MAXIMO_IMAGEN', 2000),
132:    'subida_maxima_kb' => (int) env('SEGURIDAD_SUBIDA_MAXIMA_KB', 20480),
134:    'intentos_por_cuenta' => (int) env('SEGURIDAD_INTENTOS_POR_CUENTA', 5),
136:    'intentos_por_origen' => (int) env('SEGURIDAD_INTENTOS_POR_ORIGEN', 20),
171:    | además deja ESCRITO que en ese servidor no hay comprobación de filtraciones.
179:    'filtraciones' => [
181:        'modo' => env(
183:            in_array(env('APP_ENV', 'production'), ['local', 'testing'], true) ? 'apagado' : 'cerrado',
190:        'espera_segundos' => (int) env('SEGURIDAD_FILTRACIONES_ESPERA', 3),
---CI TEST JOB CONTEXT---
   130	          # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
   131	          # coincidencia en el log; -F no interpreta el token como regex.
   132	          if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
   133	              echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
   134	              exit 1
   135	          fi
   136	
   137	      - name: Instalar dependencias (PR sin secretos)
   138	        if: github.event_name == 'pull_request'
   139	        run: |
   140	          # La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
   141	          # posterior debe bloquear el merge y mostrar el paquete afectado.
   142	          composer config policy.advisories.block false
   143	          composer install --no-interaction --prefer-dist --no-progress
   144	
   145	      - name: Preparar entorno
   146	        run: |
   147	          cp .env.example .env
   148	          php artisan key:generate
   149	
   150	      - name: Verificar formato (Pint)
   151	        run: ./vendor/bin/pint --test
   152	
   153	      - name: Análisis estático (PHPStan nivel 8, sin baseline)
   154	        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
   155	
   156	      - name: Auditoría de dependencias (composer audit)
   157	        run: composer audit --no-dev --format=plain
   158	
   159	      - name: Migraciones
   160	        run: php artisan migrate --force
   161	
   162	      # El test que sondea los vcs privados (`composer show --all`) necesita
   163	      # credenciales: sin ellas se salta en silencio y `main` deja de probar la
   164	      # sincronización de locks. El token llega vacío en las PR.
   165	      - name: Pest
   166	        env:
   167	          COMPOSER_GH_TOKEN: ${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}
   168	        run: |
   169	          if [ -n "$COMPOSER_GH_TOKEN" ]; then
   170	              # shellcheck disable=SC2155
   171	              export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
   172	          fi
   173	          php -d memory_limit=1G ./vendor/bin/pest
   174	
   175	      # hefesto/php nace dentro del scaffold (packages/hefesto-php) y su suite no
   176	      # está en los testsuite de phpunit.xml: sin estos pasos no la corre nadie.
   177	      # Corre con el vendor del PAQUETE: sus dependencias de desarrollo (testbench,
   178	      # Filament) no entran al composer.json raíz, que viaja a cada proyecto generado.
   179	      # En un proyecto generado /packages no viaja y los pasos se omiten.
   180	      - name: Dependencias del paquete hefesto/php
---COMPOSER SCRIPTS---
36-        "larastan/larastan": "^3.10",
37-        "laravel/boost": "^2.4",
38-        "laravel/pail": "^1.1",
39:        "laravel/pint": "^1.13",
40-        "laravel/sail": "^1.26",
41-        "mockery/mockery": "^1.6",
42-        "nunomaduro/collision": "^8.1",
--
53-    },
54-    "autoload-dev": {
55-        "psr-4": {
56:            "Tests\\": "tests/"
57-        }
58-    },
59:    "scripts": {
60-        "post-autoload-dump": [
61-            "Illuminate\\Foundation\\ComposerScripts::postAutoloadDump",
62-            "@php artisan package:discover --ansi",

exec
/bin/bash -lc "printf '%s\\n' '---ACTIVITY IMPLEMENTATION---'; rg -n -C 10 \"cambio de datos|Activity::|properties|registrar.*actividad|activity\" app/Filament app/Models app/Observers app/Providers app/Support tests/Feature/EscaladaDeRolesTest.php 2>/dev/null | sed -n '1,420p'; printf '%s\\n' '---RELATED TEST NAMES/ASSERTIONS---'; rg -n -C 4 \"historial guarda|nunca la contraseña|despues|antes|description.*cambio\" tests app | sed -n '1,320p'; printf '%s\\n' '---TEST FILE METADATA---'; stat -c '%s bytes %y %n' tests/Feature/EscaladaDeRolesTest.php app/Providers/AppServiceProvider.php" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
---ACTIVITY IMPLEMENTATION---
tests/Feature/EscaladaDeRolesTest.php-178-it('queda constancia de quién cambió los roles de quién', function () {
tests/Feature/EscaladaDeRolesTest.php-179-    // Sin esto, tras un incidente no se puede saber quién repartió qué: el
tests/Feature/EscaladaDeRolesTest.php-180-    // registro de actividad solo anotaba los ingresos.
tests/Feature/EscaladaDeRolesTest.php-181-    $this->actingAs($this->jefatura);
tests/Feature/EscaladaDeRolesTest.php-182-
tests/Feature/EscaladaDeRolesTest.php-183-    livewire(EditUser::class, ['record' => $this->cuenta->getKey()])
tests/Feature/EscaladaDeRolesTest.php-184-        ->fillForm(['roles' => [Role::findByName(rolQuePuedeTodo(), 'web')->getKey()]])
tests/Feature/EscaladaDeRolesTest.php-185-        ->call('save')
tests/Feature/EscaladaDeRolesTest.php-186-        ->assertHasNoFormErrors();
tests/Feature/EscaladaDeRolesTest.php-187-
tests/Feature/EscaladaDeRolesTest.php:188:    $registro = Activity::query()->where('description', 'cambio de roles')->latest('id')->first();
tests/Feature/EscaladaDeRolesTest.php-189-
tests/Feature/EscaladaDeRolesTest.php-190-    expect($registro)->not->toBeNull('el cambio de roles no dejó rastro');
tests/Feature/EscaladaDeRolesTest.php-191-    expect($registro?->causer_id)->toBe($this->jefatura->getKey());
tests/Feature/EscaladaDeRolesTest.php-192-    expect($registro?->subject_id)->toBe($this->cuenta->getKey());
tests/Feature/EscaladaDeRolesTest.php:193:    expect($registro?->properties->get('despues'))->toContain(rolQuePuedeTodo());
tests/Feature/EscaladaDeRolesTest.php:194:    expect($registro?->properties->get('antes'))->toContain('encargado_de_personal');
tests/Feature/EscaladaDeRolesTest.php-195-});
tests/Feature/EscaladaDeRolesTest.php-196-
tests/Feature/EscaladaDeRolesTest.php-197-it('el historial guarda el cambio de nombre y de correo, nunca la contraseña', function () {
tests/Feature/EscaladaDeRolesTest.php-198-    // La contraseña se guarda cifrada, pero su resumen tampoco tiene por qué
tests/Feature/EscaladaDeRolesTest.php-199-    // quedar copiado en una tabla que lee más gente que la de usuarios.
tests/Feature/EscaladaDeRolesTest.php-200-    $this->cuenta->update([
tests/Feature/EscaladaDeRolesTest.php-201-        'name' => 'Nombre corregido',
tests/Feature/EscaladaDeRolesTest.php-202-        'password' => 'otra-contrasena-larga-42',
tests/Feature/EscaladaDeRolesTest.php-203-    ]);
tests/Feature/EscaladaDeRolesTest.php-204-
tests/Feature/EscaladaDeRolesTest.php:205:    $registro = Activity::query()
tests/Feature/EscaladaDeRolesTest.php-206-        ->where('subject_type', User::class)
tests/Feature/EscaladaDeRolesTest.php-207-        ->where('description', '!=', 'cambio de roles')
tests/Feature/EscaladaDeRolesTest.php-208-        ->latest('id')
tests/Feature/EscaladaDeRolesTest.php-209-        ->first();
tests/Feature/EscaladaDeRolesTest.php-210-
tests/Feature/EscaladaDeRolesTest.php:211:    expect($registro)->not->toBeNull('el cambio de datos de la cuenta no dejó rastro');
tests/Feature/EscaladaDeRolesTest.php:212:    expect(json_encode($registro?->properties))->not->toContain('password');
tests/Feature/EscaladaDeRolesTest.php-213-});
--
app/Support/Geocoder.php-153-            return [];
app/Support/Geocoder.php-154-        }
app/Support/Geocoder.php-155-
app/Support/Geocoder.php-156-        if (! $respuesta->ok()) {
app/Support/Geocoder.php-157-            return [];
app/Support/Geocoder.php-158-        }
app/Support/Geocoder.php-159-
app/Support/Geocoder.php-160-        $items = [];
app/Support/Geocoder.php-161-
app/Support/Geocoder.php-162-        foreach ((array) $respuesta->json('features') as $f) {
app/Support/Geocoder.php:163:            $p = $f['properties'] ?? [];
app/Support/Geocoder.php-164-            $coords = $f['geometry']['coordinates'] ?? null; // [lon, lat]
app/Support/Geocoder.php-165-
app/Support/Geocoder.php-166-            if (($p['countrycode'] ?? null) !== 'CL' || ! is_array($coords)) {
app/Support/Geocoder.php-167-                continue;
app/Support/Geocoder.php-168-            }
app/Support/Geocoder.php-169-
app/Support/Geocoder.php-170-            $calle = trim(($p['street'] ?? $p['name'] ?? '').' '.($p['housenumber'] ?? ''));
app/Support/Geocoder.php-171-            if ($calle === '') {
app/Support/Geocoder.php-172-                continue;
app/Support/Geocoder.php-173-            }
--
app/Providers/AppServiceProvider.php-265-        ]);
app/Providers/AppServiceProvider.php-266-        FilePreviewController::$middleware = ['web', 'auth', 'mfa'];
app/Providers/AppServiceProvider.php-267-
app/Providers/AppServiceProvider.php-268-        // La policy de un modelo que vive FUERA de App\Models hay que registrarla a mano:
app/Providers/AppServiceProvider.php-269-        // el descubrimiento automático de Laravel busca la policy en el namespace del
app/Providers/AppServiceProvider.php-270-        // modelo, así que App\Policies\ActivityPolicy —escrita para el modelo de Spatie—
app/Providers/AppServiceProvider.php-271-        // no se encontraba nunca. Comprobado con Gate::getPolicyFor(), que devolvía null.
app/Providers/AppServiceProvider.php-272-        //
app/Providers/AppServiceProvider.php-273-        // Y un modelo sin policy no queda «sin restricciones»: queda ABIERTO, porque
app/Providers/AppServiceProvider.php-274-        // Filament autoriza por defecto cuando no encuentra una.
app/Providers/AppServiceProvider.php:275:        Gate::policy(Activity::class, ActivityPolicy::class);
app/Providers/AppServiceProvider.php-276-
app/Providers/AppServiceProvider.php-277-        // Mismo motivo para OnboardingTour: es un modelo LOCAL de este sistema,
app/Providers/AppServiceProvider.php-278-        // así que el auto-discovery de Laravel SÍ probaría
app/Providers/AppServiceProvider.php-279-        // App\Policies\OnboardingTourPolicy por convención — pero esa clase se
app/Providers/AppServiceProvider.php-280-        // borró al adoptar Hefesto\Shared\Onboarding\OnboardingTourPolicy, y sin
app/Providers/AppServiceProvider.php-281-        // este registro explícito el modelo queda sin policy y abierto.
app/Providers/AppServiceProvider.php-282-        Gate::policy(OnboardingTour::class, OnboardingTourPolicy::class);
app/Providers/AppServiceProvider.php-283-
app/Providers/AppServiceProvider.php-284-        // Forzar esquema HTTPS en producción para prevenir alertas de contenido mixto
app/Providers/AppServiceProvider.php-285-        if ($this->app->environment('production')) {
--
app/Filament/Resources/UserResource.php-240-        sort($antes);
app/Filament/Resources/UserResource.php-241-        sort($despues);
app/Filament/Resources/UserResource.php-242-
app/Filament/Resources/UserResource.php-243-        // Guardar el formulario sin tocar los roles es lo normal: sin esto, cada
app/Filament/Resources/UserResource.php-244-        // corrección de un correo dejaría una anotación que no dice nada y el
app/Filament/Resources/UserResource.php-245-        // registro se vuelve ilegible justo cuando hace falta leerlo.
app/Filament/Resources/UserResource.php-246-        if ($antes === $despues) {
app/Filament/Resources/UserResource.php-247-            return;
app/Filament/Resources/UserResource.php-248-        }
app/Filament/Resources/UserResource.php-249-
app/Filament/Resources/UserResource.php:250:        activity()
app/Filament/Resources/UserResource.php-251-            ->causedBy(static::quienEdita())
app/Filament/Resources/UserResource.php-252-            ->performedOn($cuenta)
app/Filament/Resources/UserResource.php-253-            ->withProperties(['antes' => $antes, 'despues' => $despues])
app/Filament/Resources/UserResource.php-254-            ->log('cambio de roles');
app/Filament/Resources/UserResource.php-255-    }
app/Filament/Resources/UserResource.php-256-
app/Filament/Resources/UserResource.php-257-    public static function getPages(): array
app/Filament/Resources/UserResource.php-258-    {
app/Filament/Resources/UserResource.php-259-        return [
app/Filament/Resources/UserResource.php-260-            'index' => ListUsers::route('/'),
--
app/Filament/Resources/ActivityResource.php-3-namespace App\Filament\Resources;
app/Filament/Resources/ActivityResource.php-4-
app/Filament/Resources/ActivityResource.php-5-use App\Filament\Resources\ActivityResource\Pages\ListActivities;
app/Filament/Resources/ActivityResource.php-6-use Filament\Resources\Resource;
app/Filament/Resources/ActivityResource.php-7-use Filament\Tables\Columns\TextColumn;
app/Filament/Resources/ActivityResource.php-8-use Filament\Tables\Filters\SelectFilter;
app/Filament/Resources/ActivityResource.php-9-use Filament\Tables\Table;
app/Filament/Resources/ActivityResource.php-10-use Spatie\Activitylog\Models\Activity;
app/Filament/Resources/ActivityResource.php-11-
app/Filament/Resources/ActivityResource.php-12-/**
app/Filament/Resources/ActivityResource.php:13: * Visor de auditoría (solo lectura) sobre spatie/laravel-activitylog.
app/Filament/Resources/ActivityResource.php-14- */
app/Filament/Resources/ActivityResource.php-15-class ActivityResource extends Resource
app/Filament/Resources/ActivityResource.php-16-{
app/Filament/Resources/ActivityResource.php:17:    protected static ?string $model = Activity::class;
app/Filament/Resources/ActivityResource.php-18-
app/Filament/Resources/ActivityResource.php-19-    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-clipboard-document-list';
app/Filament/Resources/ActivityResource.php-20-
app/Filament/Resources/ActivityResource.php-21-    protected static string|\UnitEnum|null $navigationGroup = 'Administración';
app/Filament/Resources/ActivityResource.php-22-
app/Filament/Resources/ActivityResource.php-23-    protected static ?string $navigationLabel = 'Auditoría';
app/Filament/Resources/ActivityResource.php-24-
app/Filament/Resources/ActivityResource.php-25-    protected static ?string $modelLabel = 'registro de auditoría';
app/Filament/Resources/ActivityResource.php-26-
app/Filament/Resources/ActivityResource.php-27-    protected static ?string $pluralModelLabel = 'Auditoría';
app/Filament/Resources/ActivityResource.php-28-
app/Filament/Resources/ActivityResource.php-29-    protected static ?string $slug = 'auditoria';
app/Filament/Resources/ActivityResource.php-30-
app/Filament/Resources/ActivityResource.php-31-    protected static ?int $navigationSort = 90;
app/Filament/Resources/ActivityResource.php-32-
app/Filament/Resources/ActivityResource.php-33-    public static function canViewAny(): bool
app/Filament/Resources/ActivityResource.php-34-    {
app/Filament/Resources/ActivityResource.php:35:        // `view_any_activity` es el permiso que Shield genera para este recurso y el
app/Filament/Resources/ActivityResource.php-36-        // único que aparece tildable en la pantalla de Roles. `view_any_auditoria`
app/Filament/Resources/ActivityResource.php-37-        // —derivado del slug— NO existe como permiso: dejaba la trazabilidad invisible
app/Filament/Resources/ActivityResource.php-38-        // para cualquiera que no fuese super_admin.
app/Filament/Resources/ActivityResource.php:39:        return auth()->user()?->can('view_any_activity') ?? false;
app/Filament/Resources/ActivityResource.php-40-    }
app/Filament/Resources/ActivityResource.php-41-
app/Filament/Resources/ActivityResource.php-42-    public static function canCreate(): bool
app/Filament/Resources/ActivityResource.php-43-    {
app/Filament/Resources/ActivityResource.php-44-        return false;
app/Filament/Resources/ActivityResource.php-45-    }
app/Filament/Resources/ActivityResource.php-46-
app/Filament/Resources/ActivityResource.php-47-    public static function table(Table $table): Table
app/Filament/Resources/ActivityResource.php-48-    {
app/Filament/Resources/ActivityResource.php-49-        return $table
--
app/Filament/Resources/ActivityResource.php-52-                TextColumn::make('created_at')->label('Fecha')->dateTime('d-m-Y H:i')->sortable(),
app/Filament/Resources/ActivityResource.php-53-                TextColumn::make('causer.name')->label('Usuario')->default('Sistema')->searchable(),
app/Filament/Resources/ActivityResource.php-54-                TextColumn::make('description')->label('Acción')->badge()->color('info'),
app/Filament/Resources/ActivityResource.php-55-                TextColumn::make('subject_type')->label('Entidad')
app/Filament/Resources/ActivityResource.php-56-                    ->formatStateUsing(fn (?string $state): string => $state ? class_basename($state) : '—'),
app/Filament/Resources/ActivityResource.php-57-                TextColumn::make('subject_id')->label('ID registro')->toggleable(),
app/Filament/Resources/ActivityResource.php-58-                TextColumn::make('event')->label('Evento')->badge()
app/Filament/Resources/ActivityResource.php-59-                    ->color(fn (?string $state): string => match ($state) {
app/Filament/Resources/ActivityResource.php-60-                        'created' => 'success', 'updated' => 'warning', 'deleted' => 'danger', default => 'gray',
app/Filament/Resources/ActivityResource.php-61-                    })->toggleable(),
app/Filament/Resources/ActivityResource.php:62:                TextColumn::make('properties')->label('Cambios')
app/Filament/Resources/ActivityResource.php-63-                    ->formatStateUsing(fn ($state): string => filled($state) ? (json_encode($state, JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT) ?: '—') : '—')
app/Filament/Resources/ActivityResource.php-64-                    ->limit(80)->wrap()->toggleable(isToggledHiddenByDefault: true),
app/Filament/Resources/ActivityResource.php-65-                TextColumn::make('log_name')->label('Log')->toggleable(isToggledHiddenByDefault: true),
app/Filament/Resources/ActivityResource.php-66-            ])
app/Filament/Resources/ActivityResource.php-67-            ->filters([
app/Filament/Resources/ActivityResource.php-68-                SelectFilter::make('event')->label('Evento')->options([
app/Filament/Resources/ActivityResource.php-69-                    'created' => 'Creado', 'updated' => 'Actualizado', 'deleted' => 'Eliminado',
app/Filament/Resources/ActivityResource.php-70-                ]),
app/Filament/Resources/ActivityResource.php-71-            ])
app/Filament/Resources/ActivityResource.php-72-            ->toolbarActions([]);
--
app/Filament/Widgets/ActividadReciente.php-49-    #[Computed]
app/Filament/Widgets/ActividadReciente.php-50-    public function dias(): Collection
app/Filament/Widgets/ActividadReciente.php-51-    {
app/Filament/Widgets/ActividadReciente.php-52-        try {
app/Filament/Widgets/ActividadReciente.php-53-            $desde = Carbon::today()->subDays(self::DIAS - 1);
app/Filament/Widgets/ActividadReciente.php-54-
app/Filament/Widgets/ActividadReciente.php-55-            /** @var array<string, int> $conteos */
app/Filament/Widgets/ActividadReciente.php-56-            $conteos = Cache::remember(
app/Filament/Widgets/ActividadReciente.php-57-                'escritorio:actividad:'.$desde->toDateString(),
app/Filament/Widgets/ActividadReciente.php-58-                now()->addMinutes(10),
app/Filament/Widgets/ActividadReciente.php:59:                fn (): array => DB::table('activity_log')
app/Filament/Widgets/ActividadReciente.php-60-                    ->selectRaw('DATE(created_at) as dia, COUNT(*) as total')
app/Filament/Widgets/ActividadReciente.php-61-                    ->where('created_at', '>=', $desde)
app/Filament/Widgets/ActividadReciente.php-62-                    ->groupBy('dia')
app/Filament/Widgets/ActividadReciente.php-63-                    ->pluck('total', 'dia')
app/Filament/Widgets/ActividadReciente.php-64-                    ->all()
app/Filament/Widgets/ActividadReciente.php-65-            );
app/Filament/Widgets/ActividadReciente.php-66-        } catch (Throwable) {
app/Filament/Widgets/ActividadReciente.php-67-            // La tarjeta lo dice y ofrece reintentar; el resto del escritorio
app/Filament/Widgets/ActividadReciente.php-68-            // sigue funcionando.
app/Filament/Widgets/ActividadReciente.php-69-            $this->huboError = true;
--
app/Filament/Widgets/MovimientoReciente.php-42-    public function cambios(): Collection
app/Filament/Widgets/MovimientoReciente.php-43-    {
app/Filament/Widgets/MovimientoReciente.php-44-        try {
app/Filament/Widgets/MovimientoReciente.php-45-            $mios = $this->modelosQuePuedeVer();
app/Filament/Widgets/MovimientoReciente.php-46-
app/Filament/Widgets/MovimientoReciente.php-47-            if ($mios->isEmpty()) {
app/Filament/Widgets/MovimientoReciente.php-48-                return collect();
app/Filament/Widgets/MovimientoReciente.php-49-            }
app/Filament/Widgets/MovimientoReciente.php-50-
app/Filament/Widgets/MovimientoReciente.php-51-            /** @var Collection<int, Activity> $registros */
app/Filament/Widgets/MovimientoReciente.php:52:            $registros = Activity::query()
app/Filament/Widgets/MovimientoReciente.php-53-                // Eager: sin esto son dos consultas por fila para pintar diez.
app/Filament/Widgets/MovimientoReciente.php-54-                ->with(['causer', 'subject'])
app/Filament/Widgets/MovimientoReciente.php-55-                // Lo que no tiene sujeto —un inicio de sesión, una tarea del
app/Filament/Widgets/MovimientoReciente.php-56-                // sistema— queda fuera: sin sujeto no hay forma de saber si esta
app/Filament/Widgets/MovimientoReciente.php-57-                // persona tenía por qué verlo.
app/Filament/Widgets/MovimientoReciente.php-58-                ->whereIn('subject_type', $mios->all())
app/Filament/Widgets/MovimientoReciente.php-59-                ->latest('id')
app/Filament/Widgets/MovimientoReciente.php-60-                ->limit(self::CAMBIOS)
app/Filament/Widgets/MovimientoReciente.php-61-                ->get();
app/Filament/Widgets/MovimientoReciente.php-62-
--
app/Filament/Pages/Respaldos.php-84-        }
app/Filament/Pages/Respaldos.php-85-
app/Filament/Pages/Respaldos.php-86-        $disco = Storage::disk(config('backup.backup.destination.disks')[0] ?? 'local');
app/Filament/Pages/Respaldos.php-87-        $carpeta = config('backup.backup.name', config('app.name'));
app/Filament/Pages/Respaldos.php-88-
app/Filament/Pages/Respaldos.php-89-        // Después de las dos comprobaciones y antes de entregar nada: anotar
app/Filament/Pages/Respaldos.php-90-        // una descarga que se va a rechazar llenaría el registro de cosas que
app/Filament/Pages/Respaldos.php-91-        // no pasaron. El permiso dice quién PUEDE llevarse la base entera; esto
app/Filament/Pages/Respaldos.php-92-        // dice quién se la llevó y cuándo, que es lo primero que se pregunta
app/Filament/Pages/Respaldos.php-93-        // tras una filtración (Ley 21.719, trazabilidad de accesos).
app/Filament/Pages/Respaldos.php:94:        activity()
app/Filament/Pages/Respaldos.php-95-            ->causedBy(auth()->user())
app/Filament/Pages/Respaldos.php-96-            ->withProperties(['archivo' => $nombre])
app/Filament/Pages/Respaldos.php-97-            ->log('descarga de respaldo');
app/Filament/Pages/Respaldos.php-98-
app/Filament/Pages/Respaldos.php-99-        // Se manda por trozos y no cargándolo en memoria: un respaldo de varios
app/Filament/Pages/Respaldos.php-100-        // cientos de megas agotaría la memoria del proceso al leerlo entero.
app/Filament/Pages/Respaldos.php-101-        return $disco->download($carpeta.'/'.$nombre);
app/Filament/Pages/Respaldos.php-102-    }
app/Filament/Pages/Respaldos.php-103-
app/Filament/Pages/Respaldos.php-104-    private function enPalabras(int $bytes): string
---RELATED TEST NAMES/ASSERTIONS---
app/Models/HeadlessRebuildOutbox.php-112-        return max(1, (int) config('headless.rebuild.max_attempts', 8));
app/Models/HeadlessRebuildOutbox.php-113-    }
app/Models/HeadlessRebuildOutbox.php-114-
app/Models/HeadlessRebuildOutbox.php-115-    /**
app/Models/HeadlessRebuildOutbox.php:116:     * Cuánto tiempo puede una fila quedar «processing» antes de darla por
app/Models/HeadlessRebuildOutbox.php-117-     * abandonada. El mínimo de 60 s evita declarar muerto a un worker sano que
app/Models/HeadlessRebuildOutbox.php-118-     * tardó un poco más de la cuenta.
app/Models/HeadlessRebuildOutbox.php-119-     */
app/Models/HeadlessRebuildOutbox.php-120-    public static function staleAfterSeconds(): int
--
app/Models/Pivots/AsignacionDeRol.php-24-{
app/Models/Pivots/AsignacionDeRol.php-25-    protected static function booted(): void
app/Models/Pivots/AsignacionDeRol.php-26-    {
app/Models/Pivots/AsignacionDeRol.php-27-        static::creating(function (self $asignacion): void {
app/Models/Pivots/AsignacionDeRol.php:28:            GuardaDeRolAdministrador::antesDeAsignar(
app/Models/Pivots/AsignacionDeRol.php-29-                (int) $asignacion->getAttribute(GuardaDeRolAdministrador::columnaDelModelo()),
app/Models/Pivots/AsignacionDeRol.php-30-                (int) $asignacion->getAttribute(GuardaDeRolAdministrador::columnaDelRol()),
app/Models/Pivots/AsignacionDeRol.php-31-            );
app/Models/Pivots/AsignacionDeRol.php-32-        });
app/Models/Pivots/AsignacionDeRol.php-33-
app/Models/Pivots/AsignacionDeRol.php-34-        static::deleting(function (self $asignacion): void {
app/Models/Pivots/AsignacionDeRol.php:35:            GuardaDeRolAdministrador::antesDeQuitar(
app/Models/Pivots/AsignacionDeRol.php-36-                (int) $asignacion->getAttribute(GuardaDeRolAdministrador::columnaDelModelo()),
app/Models/Pivots/AsignacionDeRol.php-37-                (int) $asignacion->getAttribute(GuardaDeRolAdministrador::columnaDelRol()),
app/Models/Pivots/AsignacionDeRol.php-38-            );
app/Models/Pivots/AsignacionDeRol.php-39-        });
--
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-18-    if (! is_readable($envPath)) {
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-19-        // Al ejecutar tests desde un worktree o sesión sin acceso, skip explícito:
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-20-        // el operador debe correr el test desde una sesión donde `.env.example`
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-21-        // sea legible. El scaffold nuevo (>=2026-10-19) ya no versiona ese
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php:22:        // literal, pero los proyectos generados antes pueden haberlo copiado.
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-23-        $this->markTestSkipped(
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-24-            '.env.example no es legible desde esta sesión. '.
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-25-            'Para regenerarlo: '.
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php-26-            'php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example',
--
tests/Unit/CoordenadasTest.php-70-    'antimeridiano este' => ['0, 180', 0.0, 180.0],
tests/Unit/CoordenadasTest.php-71-    'antimeridiano oeste' => ['0, -180', 0.0, -180.0],
tests/Unit/CoordenadasTest.php-72-]);
tests/Unit/CoordenadasTest.php-73-
tests/Unit/CoordenadasTest.php:74:it('prefiere la coordenada de la URL antes que cualquier número suelto del texto', function () {
tests/Unit/CoordenadasTest.php-75-    // Una URL de Maps trae varios números (el zoom, identificadores). El orden
tests/Unit/CoordenadasTest.php-76-    // de los patrones importa: si ganara otro, el punto quedaría en otra parte.
tests/Unit/CoordenadasTest.php-77-    $url = 'https://www.google.com/maps/@-33.4372,-70.6506,17z/data=!3m1!1e3';
tests/Unit/CoordenadasTest.php-78-
--
app/Providers/AppServiceProvider.php-125-        // incidente: diez intentos fallidos seguidos contra la misma cuenta no
app/Providers/AppServiceProvider.php-126-        // se ven en ninguna otra parte.
app/Providers/AppServiceProvider.php-127-        //
app/Providers/AppServiceProvider.php-128-        // La guarda de que las credenciales del ejemplo no lleguen a producción
app/Providers/AppServiceProvider.php:129:        // (antes App\Support\CredencialesDePlantilla::comprobar() aquí mismo) la
app/Providers/AppServiceProvider.php-130-        // aporta ahora Hefesto\Shared\Seguridad\CredencialesDePlantilla, enganchada
app/Providers/AppServiceProvider.php-131-        // sola en HefestoSharedServiceProvider::boot(): adoptar el paquete alcanza,
app/Providers/AppServiceProvider.php-132-        // sin llamarla desde acá.
app/Providers/AppServiceProvider.php-133-
--
app/Providers/AppServiceProvider.php-179-                ->maxSize((int) config('seguridad.subida_maxima_kb'))
app/Providers/AppServiceProvider.php-180-                // Lista de lo que SE acepta, no de lo que se prohíbe: una lista
app/Providers/AppServiceProvider.php-181-                // de prohibidos siempre se queda corta —.phtml, .phar, .pht—.
app/Providers/AppServiceProvider.php-182-                //
app/Providers/AppServiceProvider.php:183:                // Comprobado en local antes de poner esto: un archivo .php
app/Providers/AppServiceProvider.php-184-                // dejado en storage/app/public SE EJECUTA al pedirlo por
app/Providers/AppServiceProvider.php-185-                // /storage. Es decir, quien pudiera subir un archivo podía
app/Providers/AppServiceProvider.php-186-                // ejecutar código en el servidor. Hay una segunda capa en el
app/Providers/AppServiceProvider.php-187-                // servidor (docker/caddy/estaticos.caddyfile) porque un campo
--
app/Providers/AppServiceProvider.php-285-        if ($this->app->environment('production')) {
app/Providers/AppServiceProvider.php-286-            URL::forceScheme('https');
app/Providers/AppServiceProvider.php-287-        }
app/Providers/AppServiceProvider.php-288-
app/Providers/AppServiceProvider.php:289:        // Prevenir Lazy Loading en entornos locales o de pruebas para detectar problemas N+1 antes de producción
app/Providers/AppServiceProvider.php-290-        Model::preventLazyLoading(! $this->app->isProduction());
app/Providers/AppServiceProvider.php-291-
app/Providers/AppServiceProvider.php-292-        // Inyección del enlace "¿Olvidaste tu contraseña?" debajo del login de
app/Providers/AppServiceProvider.php-293-        // Filament. Apunta a la recuperación DEL PANEL (->passwordReset() en
--
tests/Unit/DockerComposeDesarrolloTest.php-40-                continue;
tests/Unit/DockerComposeDesarrolloTest.php-41-            }
tests/Unit/DockerComposeDesarrolloTest.php-42-
tests/Unit/DockerComposeDesarrolloTest.php-43-            // Sintaxis corta: [DIRECCION:]PUERTO_HOST:PUERTO_CONTENEDOR. Lo que va
tests/Unit/DockerComposeDesarrolloTest.php:44:            // antes de los dos últimos segmentos es la dirección (puede traer `:`
tests/Unit/DockerComposeDesarrolloTest.php-45-            // propios, como `${BIND_HOST:-127.0.0.1}`).
tests/Unit/DockerComposeDesarrolloTest.php-46-            $segmentos = explode(':', (string) $regla);
tests/Unit/DockerComposeDesarrolloTest.php-47-            $publicados[] = [
tests/Unit/DockerComposeDesarrolloTest.php-48-                'servicio' => (string) $servicio,
--
app/Livewire/VerificarMfa.php-189-
app/Livewire/VerificarMfa.php-190-        if ($limitar && RateLimiter::tooManyAttempts($clave, maxAttempts: 3)) {
app/Livewire/VerificarMfa.php-191-            $minutos = max(1, (int) ceil(RateLimiter::availableIn($clave) / 60));
app/Livewire/VerificarMfa.php-192-            $this->avisoDeReenvio = "Se pidieron demasiados códigos seguidos. Espera {$minutos} "
app/Livewire/VerificarMfa.php:193:                .Str::plural('minuto', $minutos).' antes de pedir otro.';
app/Livewire/VerificarMfa.php-194-
app/Livewire/VerificarMfa.php-195-            return;
app/Livewire/VerificarMfa.php-196-        }
app/Livewire/VerificarMfa.php-197-
--
app/Livewire/VerificarMfa.php-233-        $clave = 'mfa:'.($user?->getAuthIdentifier() ?? 'anonimo');
app/Livewire/VerificarMfa.php-234-
app/Livewire/VerificarMfa.php-235-        if (RateLimiter::tooManyAttempts($clave, maxAttempts: 5)) {
app/Livewire/VerificarMfa.php-236-            $segundos = RateLimiter::availableIn($clave);
app/Livewire/VerificarMfa.php:237:            $this->addError('code', "Demasiados intentos. Esperá {$segundos} segundos antes de volver a probar.");
app/Livewire/VerificarMfa.php-238-
app/Livewire/VerificarMfa.php-239-            return;
app/Livewire/VerificarMfa.php-240-        }
app/Livewire/VerificarMfa.php-241-
--
app/Providers/Filament/AdminPanelProvider.php-86-            ->spa()
app/Providers/Filament/AdminPanelProvider.php-87-            // Buscar sin levantar la mano del teclado, como en las herramientas
app/Providers/Filament/AdminPanelProvider.php-88-            // que la gente ya usa.
app/Providers/Filament/AdminPanelProvider.php-89-            ->globalSearchKeyBindings(['command+k', 'ctrl+k'])
app/Providers/Filament/AdminPanelProvider.php:90:            // Avisa antes de abandonar un formulario a medio llenar. Con
app/Providers/Filament/AdminPanelProvider.php:91:            // navegación instantánea hace más falta que antes: un clic en el
app/Providers/Filament/AdminPanelProvider.php-92-            // menú lateral ya no da el respiro que daba una recarga.
app/Providers/Filament/AdminPanelProvider.php-93-            ->unsavedChangesAlerts()
app/Providers/Filament/AdminPanelProvider.php-94-            // Sin ->font(): ese `->font('Inter')` que había acá activaba el
app/Providers/Filament/AdminPanelProvider.php-95-            // BunnyFontProvider de Filament (HasFont::getFontProvider() cae a
--
app/Providers/Filament/AdminPanelProvider.php-169-                RequiereTuAtencion::class,
app/Providers/Filament/AdminPanelProvider.php-170-                EstadoDelSistema::class,
app/Providers/Filament/AdminPanelProvider.php-171-                MovimientoReciente::class,
app/Providers/Filament/AdminPanelProvider.php-172-            ])
app/Providers/Filament/AdminPanelProvider.php:173:            // El estilo del panel, que antes venía de un paquete aparte.
app/Providers/Filament/AdminPanelProvider.php-174-            ->renderHook(
app/Providers/Filament/AdminPanelProvider.php-175-                PanelsRenderHook::STYLES_AFTER,
app/Providers/Filament/AdminPanelProvider.php-176-                fn (): string => '<link rel="stylesheet" href="'.AssetVersionado::url('css/panel.css').'">',
app/Providers/Filament/AdminPanelProvider.php-177-            )
--
app/Providers/Filament/AdminPanelProvider.php-209-            )
app/Providers/Filament/AdminPanelProvider.php-210-            ->plugin(FilamentShieldPlugin::make())
app/Providers/Filament/AdminPanelProvider.php-211-            ->middleware([
app/Providers/Filament/AdminPanelProvider.php-212-                EnsureVpnOrTunnelAccess::class.':admin',
app/Providers/Filament/AdminPanelProvider.php:213:                // Primero de todos, antes incluso de descifrar las cookies: el
app/Providers/Filament/AdminPanelProvider.php-214-                // panel no pasa por el grupo «web», así que lo que se quita
app/Providers/Filament/AdminPanelProvider.php-215-                // allí no se quita acá. Ver el docblock del middleware.
app/Providers/Filament/AdminPanelProvider.php-216-                IgnorarCookieDeRecordar::class,
app/Providers/Filament/AdminPanelProvider.php-217-                EncryptCookies::class,
--
app/Support/Sitio/Sitemap.php-38-     * Vuelve al registro de arranque: solo la portada. Lo llama
app/Support/Sitio/Sitemap.php-39-     * `AppServiceProvider` en `boot()` (una vez, al levantar el worker de
app/Support/Sitio/Sitemap.php-40-     * Octane) y los tests en `beforeEach` (para no arrastrar URLs que
app/Support/Sitio/Sitemap.php-41-     * registró un módulo en la prueba anterior). No es «olvidar» sin más: es
app/Support/Sitio/Sitemap.php:42:     * el registro de producción antes de que cualquier módulo agregue nada.
app/Support/Sitio/Sitemap.php-43-     */
app/Support/Sitio/Sitemap.php-44-    public static function reiniciar(): void
app/Support/Sitio/Sitemap.php-45-    {
app/Support/Sitio/Sitemap.php-46-        self::$fuentes = [];
--
app/Support/Sitio/Direccion.php-11- *
app/Support/Sitio/Direccion.php-12- * `url()->current()` y `$request->getHost()` reflejan cómo LLEGÓ la petición:
app/Support/Sitio/Direccion.php-13- * detrás de un proxy o de una caché, eso puede ser una IP interna o un dominio
app/Support/Sitio/Direccion.php-14- * de pruebas, y lo que se escriba en un canonical o en un sitemap se queda ahí
app/Support/Sitio/Direccion.php:15: * para todos los visitantes siguientes. `app.url` es la dirección que la
app/Support/Sitio/Direccion.php-16- * institución decidió publicar; es la única que un buscador debe ver.
app/Support/Sitio/Direccion.php-17- */
app/Support/Sitio/Direccion.php-18-final class Direccion
app/Support/Sitio/Direccion.php-19-{
--
app/Http/Middleware/NoncePorPeticion.php-11- * Un nonce nuevo para ESTA petición, listo ANTES de que nada se dibuje.
app/Http/Middleware/NoncePorPeticion.php-12- *
app/Http/Middleware/NoncePorPeticion.php-13- * Dos cosas que spatie/laravel-csp no hace solo y que acá importan:
app/Http/Middleware/NoncePorPeticion.php-14- *
app/Http/Middleware/NoncePorPeticion.php:15: * 1. Resolverlo antes de la vista. Spatie arma la cabecera DESPUÉS de `$next()`,
app/Http/Middleware/NoncePorPeticion.php-16- *    y `Vite::cspNonce()` —de donde Livewire toma el suyo— es un getter: si nadie
app/Http/Middleware/NoncePorPeticion.php:17: *    resolvió `csp-nonce` antes de renderizar, Livewire sale sin etiquetar y la
app/Http/Middleware/NoncePorPeticion.php-18- *    política estricta del sitio lo bloquea. Resolverlo acá hace que
app/Http/Middleware/NoncePorPeticion.php-19- *    NonceParaVite lo deje en Vite a tiempo.
app/Http/Middleware/NoncePorPeticion.php-20- *
app/Http/Middleware/NoncePorPeticion.php-21- * 2. Olvidar el de la petición anterior. Spatie lo guarda como binding «scoped»:
--
app/Http/Middleware/IgnorarCookieDeRecordar.php-21- * contraseña y deja el segundo factor de único factor.
app/Http/Middleware/IgnorarCookieDeRecordar.php-22- *
app/Http/Middleware/IgnorarCookieDeRecordar.php-23- * El rechazo de «Auth::viaRemember()» que corre en el panel llega tarde para
app/Http/Middleware/IgnorarCookieDeRecordar.php-24- * las demás rutas: cuando le toca, la sesión ya se escribió en la petición
app/Http/Middleware/IgnorarCookieDeRecordar.php:25: * anterior. Acá se corta antes de todo. La cookie se quita de la petición
app/Http/Middleware/IgnorarCookieDeRecordar.php:26: * antes de que nadie resuelva al usuario, y se vence en el navegador para que
app/Http/Middleware/IgnorarCookieDeRecordar.php-27- * no vuelva mañana. Sin cookie no hay recuerdo que seguir, y sin recuerdo no
app/Http/Middleware/IgnorarCookieDeRecordar.php-28- * hay sesión fantasma.
app/Http/Middleware/IgnorarCookieDeRecordar.php-29- *
app/Http/Middleware/IgnorarCookieDeRecordar.php-30- * Va PRIMERO en el grupo «web» y PRIMERO en la lista del panel de Filament,
--
app/Console/Commands/Doctor.php-13- *
app/Console/Commands/Doctor.php-14- *   php artisan app:doctor
app/Console/Commands/Doctor.php-15- *
app/Console/Commands/Doctor.php-16- * Devuelve código de salida 1 si hay alguna verificación crítica fallida,
app/Console/Commands/Doctor.php:17: * útil para usarlo en pipelines o antes de arrancar.
app/Console/Commands/Doctor.php-18- */
app/Console/Commands/Doctor.php-19-class Doctor extends Command
app/Console/Commands/Doctor.php-20-{
app/Console/Commands/Doctor.php-21-    protected $signature = 'app:doctor';
--
app/Filament/Widgets/MovimientoReciente.php-14-
app/Filament/Widgets/MovimientoReciente.php-15-/**
app/Filament/Widgets/MovimientoReciente.php-16- * Qué se tocó en el panel, y quién.
app/Filament/Widgets/MovimientoReciente.php-17- *
app/Filament/Widgets/MovimientoReciente.php:18: * La actividad se filtra por lo que cada persona administra. El historial guarda
app/Filament/Widgets/MovimientoReciente.php-19- * todo lo que pasa en el panel, y sin filtro alguien de una oficina veía los
app/Filament/Widgets/MovimientoReciente.php-20- * títulos de lo que tocaron las demás —que a veces son nombres de personas—.
app/Filament/Widgets/MovimientoReciente.php-21- *
app/Filament/Widgets/MovimientoReciente.php-22- * @property-read Collection<int, array<string, mixed>> $cambios
--
app/Filament/Widgets/ActividadReciente.php-16- *
app/Filament/Widgets/ActividadReciente.php-17- * No está para adornar el escritorio: un sistema interno que deja de usarse
app/Filament/Widgets/ActividadReciente.php-18- * de un día para otro casi siempre está roto para alguien —un rol que perdió
app/Filament/Widgets/ActividadReciente.php-19- * permisos, un trámite que dejó de llegar— y sin esto nadie lo nota hasta que
app/Filament/Widgets/ActividadReciente.php:20: * llega el reclamo. La caída se ve antes que el reclamo.
app/Filament/Widgets/ActividadReciente.php-21- *
app/Filament/Widgets/ActividadReciente.php-22- * El gráfico se dibuja en SVG, sin librería. No es purismo: una de gráficos son
app/Filament/Widgets/ActividadReciente.php-23- * decenas de kilobytes para catorce barras, y además dibuja sobre un lienzo, que
app/Filament/Widgets/ActividadReciente.php-24- * es opaco para un lector de pantalla. Acá cada barra lleva su fecha y su
--
app/Http/Middleware/SinCacheParaAutenticados.php-13- * pantallas donde hay sesión y datos.
app/Http/Middleware/SinCacheParaAutenticados.php-14- *
app/Http/Middleware/SinCacheParaAutenticados.php-15- * Sin esto, la cabecera que sale es la que pone Symfony por omisión:
app/Http/Middleware/SinCacheParaAutenticados.php-16- * «no-cache, private». Suena a que no se guarda y no es lo que dice: obliga a
app/Http/Middleware/SinCacheParaAutenticados.php:17: * revalidar antes de reutilizar la copia, pero PERMITE almacenarla, y no
app/Http/Middleware/SinCacheParaAutenticados.php-18- * desactiva la caché de ida y vuelta (bfcache), que restaura la página tal cual
app/Http/Middleware/SinCacheParaAutenticados.php-19- * estaba sin preguntarle nada al servidor. En un mesón de atención compartido eso
app/Http/Middleware/SinCacheParaAutenticados.php-20- * es que, después de cerrar sesión, pulsar «Atrás» repinta el listado de vecinos
app/Http/Middleware/SinCacheParaAutenticados.php-21- * o la ficha que quedó abierta. Solo «no-store» apaga las dos cosas.
--
tests/Feature/ProxiesDeConfianzaTest.php-82-    expect(fn () => ProxiesDeConfianza::comprobar())->toThrow(RuntimeException::class, 'TRUSTED_PROXIES');
tests/Feature/ProxiesDeConfianzaTest.php-83-})->with([
tests/Feature/ProxiesDeConfianzaTest.php-84-    '*', '**', '0.0.0.0/0', '::/0', 'REMOTE_ADDR', '10.0.0.0/8', '172.16.0.0/12',
tests/Feature/ProxiesDeConfianzaTest.php-85-    'fd00::/8', 'no-es-una-ip', '10.0.0.1/x', '172.31.251.1,0.0.0.0/0',
tests/Feature/ProxiesDeConfianzaTest.php:86:    // El valor por omisión de antes: ningún rango privado entero pasa.
tests/Feature/ProxiesDeConfianzaTest.php-87-    '127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16',
tests/Feature/ProxiesDeConfianzaTest.php-88-]);
tests/Feature/ProxiesDeConfianzaTest.php-89-
tests/Feature/ProxiesDeConfianzaTest.php-90-it('en producción acepta IPs exactas o subredes acotadas, como ISLA_SUBRED', function () {
--
app/Support/GuardaDeRolAdministrador.php-36-     * bloquearlo ahí impediría desplegar cualquier sistema nacido de este
app/Support/GuardaDeRolAdministrador.php-37-     * scaffold—. Un job en cola o una API autenticada por token que no dejan
app/Support/GuardaDeRolAdministrador.php-38-     * al guard por defecto con un usuario resuelto pasan por el mismo hueco.
app/Support/GuardaDeRolAdministrador.php-39-     */
app/Support/GuardaDeRolAdministrador.php:40:    public static function antesDeAsignar(int $usuarioId, int $rolId): void
app/Support/GuardaDeRolAdministrador.php-41-    {
app/Support/GuardaDeRolAdministrador.php-42-        if (! self::esElRolQueLoPuedeTodo($rolId)) {
app/Support/GuardaDeRolAdministrador.php-43-            return;
app/Support/GuardaDeRolAdministrador.php-44-        }
--
app/Support/GuardaDeRolAdministrador.php-60-
app/Support/GuardaDeRolAdministrador.php-61-    /**
app/Support/GuardaDeRolAdministrador.php-62-     * Nadie deja al sistema sin un solo super_admin.
app/Support/GuardaDeRolAdministrador.php-63-     *
app/Support/GuardaDeRolAdministrador.php:64:     * A diferencia de «antesDeAsignar()», esto NO depende de quién actúa: es
app/Support/GuardaDeRolAdministrador.php-65-     * un invariante del sistema, no una barrera contra un atacante concreto.
app/Support/GuardaDeRolAdministrador.php-66-     * Si de verdad hace falta reemplazar al único super_admin, el orden
app/Support/GuardaDeRolAdministrador.php-67-     * correcto —asignarlo primero a la cuenta nueva y quitarlo después— nunca
app/Support/GuardaDeRolAdministrador.php-68-     * choca con este candado.
app/Support/GuardaDeRolAdministrador.php-69-     */
app/Support/GuardaDeRolAdministrador.php:70:    public static function antesDeQuitar(int $usuarioId, int $rolId): void
app/Support/GuardaDeRolAdministrador.php-71-    {
app/Support/GuardaDeRolAdministrador.php-72-        if (! self::esElRolQueLoPuedeTodo($rolId)) {
app/Support/GuardaDeRolAdministrador.php-73-            return;
app/Support/GuardaDeRolAdministrador.php-74-        }
--
app/Avisos/Aviso.php-13- * fila: cada línea se gana su espacio con lo que permite hacer.
app/Avisos/Aviso.php-14- *
app/Avisos/Aviso.php-15- * «id» es estable y viaja al navegador: es lo que vuelve al servidor cuando
app/Avisos/Aviso.php-16- * alguien resuelve el aviso desde la propia fila, y lo que se comprueba contra
app/Avisos/Aviso.php:17: * los avisos vigentes de esa persona antes de escribir nada.
app/Avisos/Aviso.php-18- */
app/Avisos/Aviso.php-19-final readonly class Aviso
app/Avisos/Aviso.php-20-{
app/Avisos/Aviso.php-21-    public function __construct(
--
app/Support/Observability/RequestContext.php-11-
app/Support/Observability/RequestContext.php-12-/**
app/Support/Observability/RequestContext.php-13- * Identidad trazable y segura para una petición HTTP.
app/Support/Observability/RequestContext.php-14- *
app/Support/Observability/RequestContext.php:15: * Los valores entrantes se validan antes de volver a salir en una cabecera o
app/Support/Observability/RequestContext.php-16- * llegar a un log. Esto evita inyección de cabeceras y mantiene acotado el
app/Support/Observability/RequestContext.php-17- * cardinality de las etiquetas de observabilidad.
app/Support/Observability/RequestContext.php-18- */
app/Support/Observability/RequestContext.php-19-final class RequestContext
--
app/Http/Middleware/SinCacheCompartidaConCookies.php-18- *
app/Http/Middleware/SinCacheCompartidaConCookies.php-19- * Este middleware es el único punto del grupo «sitio» que puede ver si la
app/Http/Middleware/SinCacheCompartidaConCookies.php-20- * respuesta lleva cookies (va primero, así que es el más externo: envuelve a
app/Http/Middleware/SinCacheCompartidaConCookies.php-21- * `AddQueuedCookiesToResponse`, que las adjunta camino de vuelta). Si las hay,
app/Http/Middleware/SinCacheCompartidaConCookies.php:22: * fuerza `no-store` y retira el ETag antes de que `cache.headers` escriba su
app/Http/Middleware/SinCacheCompartidaConCookies.php-23- * propio `Cache-Control` — visitas normales, sin cookie, siguen públicas y
app/Http/Middleware/SinCacheCompartidaConCookies.php-24- * cacheables.
app/Http/Middleware/SinCacheCompartidaConCookies.php-25- */
app/Http/Middleware/SinCacheCompartidaConCookies.php-26-class SinCacheCompartidaConCookies
--
tests/Feature/CarpetasDeCacheEnElBuildTest.php-11- * corrido; en el checkout limpio del CI sólo existe si git la versiona. El
tests/Feature/CarpetasDeCacheEnElBuildTest.php-12- * generador la excluía entera y la recreaba vacía, así que git nunca la vio.
tests/Feature/CarpetasDeCacheEnElBuildTest.php-13- *
tests/Feature/CarpetasDeCacheEnElBuildTest.php-14- * Dos cerraduras, porque cada una cubre un agujero distinto:
tests/Feature/CarpetasDeCacheEnElBuildTest.php:15: *  - el Dockerfile crea las carpetas él mismo antes de `dump-autoload`, y de
tests/Feature/CarpetasDeCacheEnElBuildTest.php-16- *    nuevo en la etapa final: la imagen no depende de lo que traiga el checkout
tests/Feature/CarpetasDeCacheEnElBuildTest.php-17- *    ni de lo que deje pasar el .dockerignore (que excluye su contenido);
tests/Feature/CarpetasDeCacheEnElBuildTest.php-18- *  - cada carpeta viaja en git con su `.gitkeep`, que es lo que el .gitignore
tests/Feature/CarpetasDeCacheEnElBuildTest.php-19- *    versiona (`!/storage/framework/views/.gitkeep`), para que el checkout del
--
tests/Feature/CarpetasDeCacheEnElBuildTest.php-47-
tests/Feature/CarpetasDeCacheEnElBuildTest.php-48-    return $posicion === 1 ? $coincidencia[0][1] : null;
tests/Feature/CarpetasDeCacheEnElBuildTest.php-49-}
tests/Feature/CarpetasDeCacheEnElBuildTest.php-50-
tests/Feature/CarpetasDeCacheEnElBuildTest.php:51:it('la etapa vendor crea las carpetas de caché de Laravel antes de dump-autoload', function () {
tests/Feature/CarpetasDeCacheEnElBuildTest.php-52-    $vendor = array_values(array_filter(etapasDelDockerfile(), fn (string $etapa): bool => str_contains($etapa, ' AS vendor')));
tests/Feature/CarpetasDeCacheEnElBuildTest.php-53-    expect($vendor)->toHaveCount(1, 'el Dockerfile tiene que tener una etapa «AS vendor»');
tests/Feature/CarpetasDeCacheEnElBuildTest.php-54-
tests/Feature/CarpetasDeCacheEnElBuildTest.php-55-    $mkdir = posicionDelMkdirDeCache($vendor[0]);
--
tests/Feature/AssetsDelPanelPublicadosTest.php-19-    $html = $this->get('/admin/login')->getContent();
tests/Feature/AssetsDelPanelPublicadosTest.php-20-
tests/Feature/AssetsDelPanelPublicadosTest.php-21-    preg_match_all('#(?:src|href)="([^"]*/vendor/[^"]+\.(?:css|js))(?:\?[^"]*)?"#', $html, $coincidencias);
tests/Feature/AssetsDelPanelPublicadosTest.php-22-
tests/Feature/AssetsDelPanelPublicadosTest.php:23:    $faltantes = collect($coincidencias[1])
tests/Feature/AssetsDelPanelPublicadosTest.php-24-        ->map(fn (string $url): string => parse_url($url, PHP_URL_PATH) ?: $url)
tests/Feature/AssetsDelPanelPublicadosTest.php-25-        ->unique()
tests/Feature/AssetsDelPanelPublicadosTest.php-26-        ->reject(fn (string $ruta): bool => file_exists(public_path(ltrim($ruta, '/'))))
tests/Feature/AssetsDelPanelPublicadosTest.php-27-        ->values()
tests/Feature/AssetsDelPanelPublicadosTest.php-28-        ->all();
tests/Feature/AssetsDelPanelPublicadosTest.php-29-
tests/Feature/AssetsDelPanelPublicadosTest.php:30:    expect($faltantes)->toBe([], 'el panel los pide y responden 404');
tests/Feature/AssetsDelPanelPublicadosTest.php-31-});
---TEST FILE METADATA---
8986 bytes 2026-12-03 16:05:06.745363097 -0300 tests/Feature/EscaladaDeRolesTest.php
17896 bytes 2026-12-03 16:05:06.640500639 -0300 app/Providers/AppServiceProvider.php

exec
/bin/bash -lc "nl -ba app/Models/User.php | sed -n '1,220p'; printf '%s\\n' '---RESOURCE UPDATE/CREATE HOOKS---'; nl -ba app/Filament/Resources/UserResource.php | sed -n '115,260p'; printf '%s\\n' '---ACTIVITY OPTIONS/OBSERVERS---'; rg -n -C 8 \"getActivitylogOptions|logOnly|dontLog|password|Activity\" app/Models app/Providers app/Observers app/Filament/Resources/UserResource.php | sed -n '1,360p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
     1	<?php
     2	
     3	namespace App\Models;
     4	
     5	use App\Models\Pivots\AsignacionDeRol;
     6	use App\Notifications\Auth\RestablecerContrasenaNotification;
     7	use Database\Factories\UserFactory;
     8	use Filament\Models\Contracts\FilamentUser;
     9	use Filament\Panel;
    10	use Illuminate\Database\Eloquent\Factories\HasFactory;
    11	use Illuminate\Database\Eloquent\Model;
    12	use Illuminate\Database\Eloquent\Relations\BelongsToMany;
    13	use Illuminate\Foundation\Auth\User as Authenticatable;
    14	use Illuminate\Notifications\Notifiable;
    15	use SensitiveParameter;
    16	use Spatie\Activitylog\LogOptions;
    17	use Spatie\Activitylog\Traits\LogsActivity;
    18	use Spatie\Permission\Traits\HasRoles;
    19	
    20	class User extends Authenticatable implements FilamentUser
    21	{
    22	    /** @use HasFactory<UserFactory> */
    23	    use HasFactory, HasRoles, LogsActivity, Notifiable {
    24	        // La clase redefine «roles()» más abajo para añadirle un pivote
    25	        // propio (ver ese método): sin este alias no habría forma de invocar
    26	        // la implementación original del paquete, que es la que arma la
    27	        // relación de verdad.
    28	        HasRoles::roles as rolesDelPaquete;
    29	    }
    30	
    31	    /**
    32	     * Qué se anota del historial de una cuenta.
    33	     *
    34	     * Solo el nombre y el correo. La contraseña queda fuera a propósito:
    35	     * aunque se guarde cifrada, su resumen no tiene por qué quedar copiado en
    36	     * una tabla que lee más gente que la de usuarios. El código del segundo
    37	     * factor y la dirección tampoco: son datos personales sin valor para una
    38	     * auditoría de cambios (Ley 21.719, minimización).
    39	     *
    40	     * Los roles NO viajan por acá —son una relación, no una columna— y se
    41	     * anotan aparte, al guardarse el formulario.
    42	     */
    43	    public function getActivitylogOptions(): LogOptions
    44	    {
    45	        return LogOptions::defaults()
    46	            ->logOnly(['name', 'email'])
    47	            ->logOnlyDirty()
    48	            ->dontSubmitEmptyLogs();
    49	    }
    50	
    51	    /**
    52	     * Usa el correo de restablecimiento con la identidad visual del sistema en
    53	     * lugar del genérico de Laravel.
    54	     */
    55	    public function sendPasswordResetNotification(#[SensitiveParameter] $token): void
    56	    {
    57	        $this->notify(new RestablecerContrasenaNotification($token));
    58	    }
    59	
    60	    /**
    61	     * Acceso a los paneles de Filament por rol o permiso.
    62	     */
    63	    public function canAccessPanel(Panel $panel): bool
    64	    {
    65	        if ($this->hasRole('super_admin')) {
    66	            return true;
    67	        }
    68	
    69	        return $this->can('access_panel_'.$panel->getId());
    70	    }
    71	
    72	    /**
    73	     * Redirección dinámica según roles o permisos tras el inicio de sesión.
    74	     */
    75	    public function homePath(): string
    76	    {
    77	        if ($this->hasRole('super_admin')) {
    78	            return '/admin';
    79	        }
    80	
    81	        return '/admin';
    82	    }
    83	
    84	    /**
    85	     * La relación de roles, con un pivote propio.
    86	     *
    87	     * «HasRoles::roles()» (vendor) ya arma la relación; acá se le añade
    88	     * «->using()» para que «attach()», «detach()» y «sync()» —el camino que
    89	     * usan por igual «assignRole()»/«syncRoles()» del paquete y
    90	     * «saveStateToRelationship()» de Filament— pasen por
    91	     * «save()»/«delete()» de verdad, en vez de una consulta directa que no
    92	     * dispara nada. Es lo único que hace posible el candado contra la
    93	     * escalada a super_admin fuera del formulario: ver
    94	     * «App\Models\Pivots\AsignacionDeRol» y «App\Support\GuardaDeRolAdministrador».
    95	     *
    96	     * @return BelongsToMany<Model, Model, AsignacionDeRol, 'pivot'>
    97	     */
    98	    public function roles(): BelongsToMany
    99	    {
   100	        return $this->rolesDelPaquete()->using(AsignacionDeRol::class);
   101	    }
   102	
   103	    protected $fillable = [
   104	        'name',
   105	        'email',
   106	        'password',
   107	        'two_factor_code',
   108	        'two_factor_expires_at',
   109	        'direccion',
   110	    ];
   111	
   112	    protected $hidden = [
   113	        'password',
   114	        'remember_token',
   115	        'two_factor_code',
   116	    ];
   117	
   118	    protected function casts(): array
   119	    {
   120	        return [
   121	            'email_verified_at' => 'datetime',
   122	            'password' => 'hashed',
   123	            'two_factor_expires_at' => 'datetime',
   124	        ];
   125	    }
   126	}
---RESOURCE UPDATE/CREATE HOOKS---
   115	                ->disableOptionWhen(fn (mixed $label): bool => $label === static::rolQueLoPuedeTodo()
   116	                    && ! static::quienEdita()?->hasRole(static::rolQueLoPuedeTodo()))
   117	                // Sin esto el rechazo se ve como «el campo roles seleccionado
   118	                // no es válido», que no dice nada: quien lo lea va a pensar que
   119	                // el formulario está roto en vez de entender que le falta el
   120	                // rol. Aparece también al editar una cuenta que YA lo tiene, y
   121	                // ahí es donde más falta hace la explicación.
   122	                // La clave lleva «*.» porque Filament valida los desplegables
   123	                // múltiples elemento por elemento: el mensaje cuelga de
   124	                // «roles.*.in», y con «in» a secas no se aplica ninguno.
   125	                ->validationMessages([
   126	                    '*.in' => 'Ese rol solo lo puede asignar quien ya lo tiene. Pídeselo a un administrador.',
   127	                ])
   128	                ->columnSpanFull(),
   129	        ]);
   130	    }
   131	
   132	    public static function table(Table $table): Table
   133	    {
   134	        return $table
   135	            ->columns([
   136	                TextColumn::make('name')->label('Nombre')->searchable()->sortable(),
   137	                TextColumn::make('email')->label('Correo')->searchable()->sortable(),
   138	                TextColumn::make('roles.name')->label('Roles')->badge()->color('info'),
   139	                TextColumn::make('created_at')->label('Creado')->dateTime('d-m-Y')->toggleable(),
   140	            ])
   141	            ->recordActions([EditAction::make(), self::deleteAction()])
   142	            ->toolbarActions([BulkActionGroup::make([self::deleteBulkAction()])]);
   143	    }
   144	
   145	    /**
   146	     * Borrar UNA cuenta, sin dejar el candado de «GuardaDeRolAdministrador»
   147	     * en silencio.
   148	     *
   149	     * «HasRoles::bootHasRoles()» (spatie/laravel-permission) ya desata los
   150	     * roles antes de borrar —es lo que hace que el candado se entere—, así
   151	     * que la única cuenta con el rol que lo puede todo NO se llega a borrar.
   152	     * Pero de fábrica esa «ValidationException» solo llega al log
   153	     * (`report($exception)` dentro de las acciones de Filament): quien hizo
   154	     * clic ve que «no pasó nada» sin ninguna explicación. Acá se atrapa y se
   155	     * muestra el motivo real.
   156	     */
   157	    private static function deleteAction(): DeleteAction
   158	    {
   159	        return DeleteAction::make()
   160	            ->action(function (User $record): void {
   161	                try {
   162	                    DB::transaction(fn () => $record->delete());
   163	
   164	                    Notification::make()->title('Usuario eliminado')->success()->send();
   165	                } catch (ValidationException $excepcion) {
   166	                    self::notificarFalloDeEliminacion($excepcion);
   167	                }
   168	            });
   169	    }
   170	
   171	    /**
   172	     * Borrar VARIAS cuentas a la vez, con el mismo candado.
   173	     *
   174	     * Envuelta en transacción a propósito: el «DeleteBulkAction» de fábrica
   175	     * borra registro por registro y sigue con el resto si uno falla —bien
   176	     * para un error de datos suelto, mal acá, porque dejaría borrados a
   177	     * algunos administradores y al último con el rol intacto, un estado a
   178	     * medias que nadie pidió—. Si el candado corta a cualquiera del lote,
   179	     * no se borra ninguno.
   180	     */
   181	    private static function deleteBulkAction(): DeleteBulkAction
   182	    {
   183	        return DeleteBulkAction::make()
   184	            ->action(function (EloquentCollection $records): void {
   185	                try {
   186	                    DB::transaction(function () use ($records): void {
   187	                        $records->each->delete();
   188	                    });
   189	
   190	                    Notification::make()->title('Usuarios eliminados')->success()->send();
   191	                } catch (ValidationException $excepcion) {
   192	                    self::notificarFalloDeEliminacion($excepcion);
   193	                }
   194	            });
   195	    }
   196	
   197	    private static function notificarFalloDeEliminacion(ValidationException $excepcion): void
   198	    {
   199	        Notification::make()
   200	            ->title('No se pudo eliminar')
   201	            ->body(collect($excepcion->errors())->flatten()->implode(' '))
   202	            ->danger()
   203	            ->send();
   204	    }
   205	
   206	    /**
   207	     * El nombre del rol que lo puede todo.
   208	     *
   209	     * No se escribe a mano: en varios sistemas del ecosistema el rol de
   210	     * administración se llama «administrador», y un nombre equivocado acá deja
   211	     * el candado sin efecto en silencio.
   212	     */
   213	    public static function rolQueLoPuedeTodo(): string
   214	    {
   215	        return (string) config('filament-shield.super_admin.name', 'super_admin');
   216	    }
   217	
   218	    /** La cuenta que está usando el formulario, o null fuera de una sesión. */
   219	    public static function quienEdita(): ?User
   220	    {
   221	        $usuario = auth()->user();
   222	
   223	        return $usuario instanceof User ? $usuario : null;
   224	    }
   225	
   226	    /**
   227	     * Deja constancia de un cambio de roles.
   228	     *
   229	     * Va acá y no en «syncRoles» del modelo porque el formulario de Filament no
   230	     * pasa por ahí: guarda la relación con «sync()» sobre la tabla intermedia,
   231	     * que no dispara ningún evento del modelo. Un registro colgado de syncRoles
   232	     * no se habría escrito nunca por el camino que de verdad se usa.
   233	     *
   234	     * @param  list<string>  $antes  Los roles que tenía la cuenta antes de guardar.
   235	     */
   236	    public static function anotarCambioDeRoles(User $cuenta, array $antes): void
   237	    {
   238	        $despues = $cuenta->roles()->pluck('name')->all();
   239	
   240	        sort($antes);
   241	        sort($despues);
   242	
   243	        // Guardar el formulario sin tocar los roles es lo normal: sin esto, cada
   244	        // corrección de un correo dejaría una anotación que no dice nada y el
   245	        // registro se vuelve ilegible justo cuando hace falta leerlo.
   246	        if ($antes === $despues) {
   247	            return;
   248	        }
   249	
   250	        activity()
   251	            ->causedBy(static::quienEdita())
   252	            ->performedOn($cuenta)
   253	            ->withProperties(['antes' => $antes, 'despues' => $despues])
   254	            ->log('cambio de roles');
   255	    }
   256	
   257	    public static function getPages(): array
   258	    {
   259	        return [
   260	            'index' => ListUsers::route('/'),
---ACTIVITY OPTIONS/OBSERVERS---
app/Filament/Resources/UserResource.php-52-    }
app/Filament/Resources/UserResource.php-53-
app/Filament/Resources/UserResource.php-54-    public static function form(Schema $schema): Schema
app/Filament/Resources/UserResource.php-55-    {
app/Filament/Resources/UserResource.php-56-        return $schema->columns(2)->components([
app/Filament/Resources/UserResource.php-57-            TextInput::make('name')->label('Nombre')->required()->maxLength(255),
app/Filament/Resources/UserResource.php-58-            TextInput::make('email')->label('Correo')->email()->required()
app/Filament/Resources/UserResource.php-59-                ->unique(ignoreRecord: true)->maxLength(255),
app/Filament/Resources/UserResource.php:60:            TextInput::make('password')->label('Contraseña')->password()->revealable()
app/Filament/Resources/UserResource.php-61-                ->required(fn (string $operation): bool => $operation === 'create')
app/Filament/Resources/UserResource.php-62-                ->dehydrated(fn (?string $state): bool => filled($state))
app/Filament/Resources/UserResource.php-63-                ->helperText('En edición, dejar en blanco para mantener la actual.')
app/Filament/Resources/UserResource.php-64-                ->maxLength(255)
app/Filament/Resources/UserResource.php-65-                // La política del sistema —doce caracteres con letras y
app/Filament/Resources/UserResource.php-66-                // números— regía en el restablecimiento por correo y no acá,
app/Filament/Resources/UserResource.php-67-                // que es por donde se crean todas las cuentas: un administrador
app/Filament/Resources/UserResource.php-68-                // podía dejar «1». La condición evita que salte al editar sin
--
app/Filament/Resources/UserResource.php-84-                // que hacía el verificador de fábrica, que daba la contraseña
app/Filament/Resources/UserResource.php-85-                // por limpia sin haberla comprobado.
app/Filament/Resources/UserResource.php-86-                ->rule(Password::default(), fn (?string $state): bool => filled($state))
app/Filament/Resources/UserResource.php-87-                ->suffixAction(
app/Filament/Resources/UserResource.php-88-                    Action::make('generatePassword')
app/Filament/Resources/UserResource.php-89-                        ->icon('heroicon-m-key')
app/Filament/Resources/UserResource.php-90-                        ->tooltip('Generar contraseña segura')
app/Filament/Resources/UserResource.php-91-                        ->action(function (Set $set) {
app/Filament/Resources/UserResource.php:92:                            $password = Str::password(16, symbols: true);
app/Filament/Resources/UserResource.php:93:                            $set('password', $password);
app/Filament/Resources/UserResource.php-94-
app/Filament/Resources/UserResource.php-95-                            Notification::make()
app/Filament/Resources/UserResource.php-96-                                ->title('Contraseña segura generada')
app/Filament/Resources/UserResource.php-97-                                ->body('Haz clic en el icono del ojo para verla.')
app/Filament/Resources/UserResource.php-98-                                ->success()
app/Filament/Resources/UserResource.php-99-                                ->send();
app/Filament/Resources/UserResource.php-100-                        })
app/Filament/Resources/UserResource.php-101-                ),
--
app/Providers/AppServiceProvider.php-17-use App\Support\Seguridad\ProxiesDeConfianza;
app/Providers/AppServiceProvider.php-18-use App\Support\Sitio\Sitemap;
app/Providers/AppServiceProvider.php-19-use App\Support\VerificadorDeFiltraciones;
app/Providers/AppServiceProvider.php-20-use Filament\Auth\Notifications\ResetPassword as ResetPasswordDelPanel;
app/Providers/AppServiceProvider.php-21-use Filament\Forms\Components\FileUpload;
app/Providers/AppServiceProvider.php-22-use Filament\Support\Facades\FilamentView;
app/Providers/AppServiceProvider.php-23-use Filament\Tables\Table;
app/Providers/AppServiceProvider.php-24-use Filament\View\PanelsRenderHook;
app/Providers/AppServiceProvider.php:25:use Hefesto\Shared\Auditoria\ActivityPolicy;
app/Providers/AppServiceProvider.php-26-use Hefesto\Shared\Onboarding\OnboardingTourPolicy;
app/Providers/AppServiceProvider.php-27-use Hefesto\Shared\Privacidad\Contratos\BuscaTitulares;
app/Providers/AppServiceProvider.php-28-use Illuminate\Auth\Events\Failed;
app/Providers/AppServiceProvider.php-29-use Illuminate\Auth\Events\Login;
app/Providers/AppServiceProvider.php-30-use Illuminate\Auth\Events\Logout;
app/Providers/AppServiceProvider.php-31-use Illuminate\Contracts\Validation\UncompromisedVerifier;
app/Providers/AppServiceProvider.php-32-use Illuminate\Database\Eloquent\Model;
app/Providers/AppServiceProvider.php-33-use Illuminate\Http\Middleware\TrustProxies;
app/Providers/AppServiceProvider.php-34-use Illuminate\Support\Facades\Event;
app/Providers/AppServiceProvider.php-35-use Illuminate\Support\Facades\Gate;
app/Providers/AppServiceProvider.php-36-use Illuminate\Support\Facades\URL;
app/Providers/AppServiceProvider.php-37-use Illuminate\Support\Facades\Vite;
app/Providers/AppServiceProvider.php-38-use Illuminate\Support\ServiceProvider;
app/Providers/AppServiceProvider.php-39-use Illuminate\Validation\Rules\Password;
app/Providers/AppServiceProvider.php-40-use Livewire\Features\SupportFileUploads\FilePreviewController;
app/Providers/AppServiceProvider.php-41-use Livewire\Livewire;
app/Providers/AppServiceProvider.php:42:use Spatie\Activitylog\Models\Activity;
app/Providers/AppServiceProvider.php-43-
app/Providers/AppServiceProvider.php-44-class AppServiceProvider extends ServiceProvider
app/Providers/AppServiceProvider.php-45-{
app/Providers/AppServiceProvider.php-46-    /**
app/Providers/AppServiceProvider.php-47-     * Register any application services.
app/Providers/AppServiceProvider.php-48-     */
app/Providers/AppServiceProvider.php-49-    public function register(): void
app/Providers/AppServiceProvider.php-50-    {
--
app/Providers/AppServiceProvider.php-262-            'throttle:60,1',
app/Providers/AppServiceProvider.php-263-            'auth',
app/Providers/AppServiceProvider.php-264-            'mfa',
app/Providers/AppServiceProvider.php-265-        ]);
app/Providers/AppServiceProvider.php-266-        FilePreviewController::$middleware = ['web', 'auth', 'mfa'];
app/Providers/AppServiceProvider.php-267-
app/Providers/AppServiceProvider.php-268-        // La policy de un modelo que vive FUERA de App\Models hay que registrarla a mano:
app/Providers/AppServiceProvider.php-269-        // el descubrimiento automático de Laravel busca la policy en el namespace del
app/Providers/AppServiceProvider.php:270:        // modelo, así que App\Policies\ActivityPolicy —escrita para el modelo de Spatie—
app/Providers/AppServiceProvider.php-271-        // no se encontraba nunca. Comprobado con Gate::getPolicyFor(), que devolvía null.
app/Providers/AppServiceProvider.php-272-        //
app/Providers/AppServiceProvider.php-273-        // Y un modelo sin policy no queda «sin restricciones»: queda ABIERTO, porque
app/Providers/AppServiceProvider.php-274-        // Filament autoriza por defecto cuando no encuentra una.
app/Providers/AppServiceProvider.php:275:        Gate::policy(Activity::class, ActivityPolicy::class);
app/Providers/AppServiceProvider.php-276-
app/Providers/AppServiceProvider.php-277-        // Mismo motivo para OnboardingTour: es un modelo LOCAL de este sistema,
app/Providers/AppServiceProvider.php-278-        // así que el auto-discovery de Laravel SÍ probaría
app/Providers/AppServiceProvider.php-279-        // App\Policies\OnboardingTourPolicy por convención — pero esa clase se
app/Providers/AppServiceProvider.php-280-        // borró al adoptar Hefesto\Shared\Onboarding\OnboardingTourPolicy, y sin
app/Providers/AppServiceProvider.php-281-        // este registro explícito el modelo queda sin policy y abierto.
app/Providers/AppServiceProvider.php-282-        Gate::policy(OnboardingTour::class, OnboardingTourPolicy::class);
app/Providers/AppServiceProvider.php-283-
--
app/Providers/AppServiceProvider.php-285-        if ($this->app->environment('production')) {
app/Providers/AppServiceProvider.php-286-            URL::forceScheme('https');
app/Providers/AppServiceProvider.php-287-        }
app/Providers/AppServiceProvider.php-288-
app/Providers/AppServiceProvider.php-289-        // Prevenir Lazy Loading en entornos locales o de pruebas para detectar problemas N+1 antes de producción
app/Providers/AppServiceProvider.php-290-        Model::preventLazyLoading(! $this->app->isProduction());
app/Providers/AppServiceProvider.php-291-
app/Providers/AppServiceProvider.php-292-        // Inyección del enlace "¿Olvidaste tu contraseña?" debajo del login de
app/Providers/AppServiceProvider.php:293:        // Filament. Apunta a la recuperación DEL PANEL (->passwordReset() en
app/Providers/AppServiceProvider.php-294-        // AdminPanelProvider): la del andamio se retiró y su ruta ya no existe.
app/Providers/AppServiceProvider.php-295-        if (class_exists(FilamentView::class)) {
app/Providers/AppServiceProvider.php-296-            FilamentView::registerRenderHook(
app/Providers/AppServiceProvider.php-297-                PanelsRenderHook::AUTH_LOGIN_FORM_AFTER,
app/Providers/AppServiceProvider.php:298:                fn (): string => '<div class="mt-3 text-center"><a href="'.route('filament.admin.auth.password-reset.request').'" class="text-sm font-medium text-primary-600 hover:underline dark:text-primary-400">¿Olvidaste tu contraseña?</a></div>',
app/Providers/AppServiceProvider.php-299-            );
app/Providers/AppServiceProvider.php-300-        }
app/Providers/AppServiceProvider.php-301-
app/Providers/AppServiceProvider.php-302-        $this->registrarObservadoresHeadless();
app/Providers/AppServiceProvider.php-303-    }
app/Providers/AppServiceProvider.php-304-
app/Providers/AppServiceProvider.php-305-    /**
app/Providers/AppServiceProvider.php-306-     * Registra el observador de reconstrucción automática solo sobre los modelos
--
app/Models/User.php-8-use Filament\Models\Contracts\FilamentUser;
app/Models/User.php-9-use Filament\Panel;
app/Models/User.php-10-use Illuminate\Database\Eloquent\Factories\HasFactory;
app/Models/User.php-11-use Illuminate\Database\Eloquent\Model;
app/Models/User.php-12-use Illuminate\Database\Eloquent\Relations\BelongsToMany;
app/Models/User.php-13-use Illuminate\Foundation\Auth\User as Authenticatable;
app/Models/User.php-14-use Illuminate\Notifications\Notifiable;
app/Models/User.php-15-use SensitiveParameter;
app/Models/User.php:16:use Spatie\Activitylog\LogOptions;
app/Models/User.php:17:use Spatie\Activitylog\Traits\LogsActivity;
app/Models/User.php-18-use Spatie\Permission\Traits\HasRoles;
app/Models/User.php-19-
app/Models/User.php-20-class User extends Authenticatable implements FilamentUser
app/Models/User.php-21-{
app/Models/User.php-22-    /** @use HasFactory<UserFactory> */
app/Models/User.php:23:    use HasFactory, HasRoles, LogsActivity, Notifiable {
app/Models/User.php-24-        // La clase redefine «roles()» más abajo para añadirle un pivote
app/Models/User.php-25-        // propio (ver ese método): sin este alias no habría forma de invocar
app/Models/User.php-26-        // la implementación original del paquete, que es la que arma la
app/Models/User.php-27-        // relación de verdad.
app/Models/User.php-28-        HasRoles::roles as rolesDelPaquete;
app/Models/User.php-29-    }
app/Models/User.php-30-
app/Models/User.php-31-    /**
--
app/Models/User.php-35-     * aunque se guarde cifrada, su resumen no tiene por qué quedar copiado en
app/Models/User.php-36-     * una tabla que lee más gente que la de usuarios. El código del segundo
app/Models/User.php-37-     * factor y la dirección tampoco: son datos personales sin valor para una
app/Models/User.php-38-     * auditoría de cambios (Ley 21.719, minimización).
app/Models/User.php-39-     *
app/Models/User.php-40-     * Los roles NO viajan por acá —son una relación, no una columna— y se
app/Models/User.php-41-     * anotan aparte, al guardarse el formulario.
app/Models/User.php-42-     */
app/Models/User.php:43:    public function getActivitylogOptions(): LogOptions
app/Models/User.php-44-    {
app/Models/User.php-45-        return LogOptions::defaults()
app/Models/User.php:46:            ->logOnly(['name', 'email'])
app/Models/User.php:47:            ->logOnlyDirty()
app/Models/User.php-48-            ->dontSubmitEmptyLogs();
app/Models/User.php-49-    }
app/Models/User.php-50-
app/Models/User.php-51-    /**
app/Models/User.php-52-     * Usa el correo de restablecimiento con la identidad visual del sistema en
app/Models/User.php-53-     * lugar del genérico de Laravel.
app/Models/User.php-54-     */
app/Models/User.php-55-    public function sendPasswordResetNotification(#[SensitiveParameter] $token): void
--
app/Models/User.php-98-    public function roles(): BelongsToMany
app/Models/User.php-99-    {
app/Models/User.php-100-        return $this->rolesDelPaquete()->using(AsignacionDeRol::class);
app/Models/User.php-101-    }
app/Models/User.php-102-
app/Models/User.php-103-    protected $fillable = [
app/Models/User.php-104-        'name',
app/Models/User.php-105-        'email',
app/Models/User.php:106:        'password',
app/Models/User.php-107-        'two_factor_code',
app/Models/User.php-108-        'two_factor_expires_at',
app/Models/User.php-109-        'direccion',
app/Models/User.php-110-    ];
app/Models/User.php-111-
app/Models/User.php-112-    protected $hidden = [
app/Models/User.php:113:        'password',
app/Models/User.php-114-        'remember_token',
app/Models/User.php-115-        'two_factor_code',
app/Models/User.php-116-    ];
app/Models/User.php-117-
app/Models/User.php-118-    protected function casts(): array
app/Models/User.php-119-    {
app/Models/User.php-120-        return [
app/Models/User.php-121-            'email_verified_at' => 'datetime',
app/Models/User.php:122:            'password' => 'hashed',
app/Models/User.php-123-            'two_factor_expires_at' => 'datetime',
app/Models/User.php-124-        ];
app/Models/User.php-125-    }
app/Models/User.php-126-}
--
app/Providers/Filament/AdminPanelProvider.php-1-<?php
app/Providers/Filament/AdminPanelProvider.php-2-
app/Providers/Filament/AdminPanelProvider.php-3-namespace App\Providers\Filament;
app/Providers/Filament/AdminPanelProvider.php-4-
app/Providers/Filament/AdminPanelProvider.php-5-use App\Filament\AvatarProviders\AvatarLocalProvider;
app/Providers/Filament/AdminPanelProvider.php-6-use App\Filament\Pages\Auth\Ingresar;
app/Providers/Filament/AdminPanelProvider.php-7-use App\Filament\Pages\Escritorio;
app/Providers/Filament/AdminPanelProvider.php:8:use App\Filament\Resources\ActivityResource;
app/Providers/Filament/AdminPanelProvider.php-9-use App\Filament\Resources\HeadlessApiTokenResource;
app/Providers/Filament/AdminPanelProvider.php-10-use App\Filament\Resources\OnboardingTourResource;
app/Providers/Filament/AdminPanelProvider.php-11-use App\Filament\Resources\UserResource;
app/Providers/Filament/AdminPanelProvider.php-12-use App\Filament\Widgets\EstadoDelSistema;
app/Providers/Filament/AdminPanelProvider.php-13-use App\Filament\Widgets\MovimientoReciente;
app/Providers/Filament/AdminPanelProvider.php-14-use App\Filament\Widgets\RequiereTuAtencion;
app/Providers/Filament/AdminPanelProvider.php-15-use App\Http\Middleware\CabecerasDeEndurecimiento;
app/Providers/Filament/AdminPanelProvider.php-16-use App\Http\Middleware\EnsureVpnOrTunnelAccess;
--
app/Providers/Filament/AdminPanelProvider.php-62-            // proyecto configura en AppServiceProvider y que Filament respeta
app/Providers/Filament/AdminPanelProvider.php-63-            // igual. Si un sistema añade una regla propia (por ejemplo,
app/Providers/Filament/AdminPanelProvider.php-64-            // rechazar el nombre de la organización seguido del año, que pasa
app/Providers/Filament/AdminPanelProvider.php-65-            // cualquier verificador global), va en una subclase de ResetPassword
app/Providers/Filament/AdminPanelProvider.php-66-            // pasada como `resetAction:`.
app/Providers/Filament/AdminPanelProvider.php-67-            //
app/Providers/Filament/AdminPanelProvider.php-68-            // El correo que sale NO es el de fábrica de Filament: AppServiceProvider
app/Providers/Filament/AdminPanelProvider.php-69-            // lo reemplaza en el contenedor por el institucional.
app/Providers/Filament/AdminPanelProvider.php:70:            ->passwordReset()
app/Providers/Filament/AdminPanelProvider.php-71-            ->profile(isSimple: false)
app/Providers/Filament/AdminPanelProvider.php-72-            ->brandName('Administración')
app/Providers/Filament/AdminPanelProvider.php-73-            // Sin ->favicon(): apuntaba a public/favicon.ico, que este scaffold
app/Providers/Filament/AdminPanelProvider.php-74-            // nunca trajo. Cada 404 de un asset que no existe es ruido en los
app/Providers/Filament/AdminPanelProvider.php-75-            // logs y una petición de más en cada carga del panel; sin la
app/Providers/Filament/AdminPanelProvider.php-76-            // llamada, Filament sirve el suyo propio.
app/Providers/Filament/AdminPanelProvider.php-77-            // El panel se comporta como una sola aplicación: al cambiar de
app/Providers/Filament/AdminPanelProvider.php-78-            // sección se reemplaza el contenido en vez de recargar la página
--
app/Providers/Filament/AdminPanelProvider.php-147-            )
app/Providers/Filament/AdminPanelProvider.php-148-            ->renderHook(
app/Providers/Filament/AdminPanelProvider.php-149-                PanelsRenderHook::BODY_END,
app/Providers/Filament/AdminPanelProvider.php-150-                fn (): string => Blade::render('@include(\'onboarding.scripts\', [\'system\' => \'admin\', \'surface\' => \'panel\'])'),
app/Providers/Filament/AdminPanelProvider.php-151-            )
app/Providers/Filament/AdminPanelProvider.php-152-            ->discoverResources(in: app_path('Filament/Resources'), for: 'App\\Filament\\Resources')
app/Providers/Filament/AdminPanelProvider.php-153-            ->resources([
app/Providers/Filament/AdminPanelProvider.php-154-                OnboardingTourResource::class,
app/Providers/Filament/AdminPanelProvider.php:155:                ActivityResource::class,
app/Providers/Filament/AdminPanelProvider.php-156-                UserResource::class,
app/Providers/Filament/AdminPanelProvider.php-157-                HeadlessApiTokenResource::class,
app/Providers/Filament/AdminPanelProvider.php-158-            ])
app/Providers/Filament/AdminPanelProvider.php-159-            ->discoverPages(in: app_path('Filament/Pages'), for: 'App\\Filament\\Pages')
app/Providers/Filament/AdminPanelProvider.php-160-            // El escritorio del paquete, no el de fábrica: seis columnas en vez
app/Providers/Filament/AdminPanelProvider.php-161-            // de dos, y con tarjetas que dicen qué hacer hoy.
app/Providers/Filament/AdminPanelProvider.php-162-            ->pages([
app/Providers/Filament/AdminPanelProvider.php-163-                Escritorio::class,

codex
La implementación propuesta de `Str::password(20)` sí es compatible con la versión instalada y garantiza los grupos de caracteres requeridos. Los problemas que quedan están en la fuerza de las verificaciones, el alcance de los escaneos y una prueba de auditoría que afirma más de lo que comprueba.
exec
/bin/bash -lc "nl -ba .superpowers/minimax/fixture-clave-generada/plan.md | sed -n '1,120p'; printf '%s\\n' '---CI SECRET SCAN LINES---'; nl -ba .github/workflows/ci.yml | sed -n '430,460p'" in /home/cesar/ai-worktrees/portafolio-backend-fixture
 succeeded in 0ms:
     1	# Plan: los tests del scaffold generan sus contraseñas de fixture en vez de llevarlas escritas
     2	
     3	Repo `portafolio-backend` (Hefesto). Worktree `~/ai-worktrees/portafolio-backend-fixture`, rama
     4	`bugfix/claude-fixture-clave-generada`, desde `develop` (6ea8958; el remoto está vacío). `vendor/` instalado con
     5	`composer install` dentro del worktree. Mismo cambio que `hefesto-scaffold` PR #209.
     6	
     7	## Diagnóstico
     8	
     9	- `tests/Feature/EscaladaDeRolesTest.php:120` lleva el literal `'password' => 'una-contrasena-larga-42'`. Gitleaks
    10	  (regla `generic-api-key`) lo marca como secreto. Este repo lo heredó del scaffold. Como el valor
    11	  sigue en la historia, el primer push lo cubre una excepción de strix-guard aprobada por César (carril
    12	  `allowlist-portafolio-backend` en `scripts`); este carril evita que vuelva a aparecer en commits nuevos.
    13	- `:202` (`'otra-contrasena-larga-42'`) tiene la misma forma. Hoy no lo marca, pero una variación lo haría.
    14	- La política (`app/Providers/AppServiceProvider.php:332-337`) exige al menos 12 caracteres con letras y números.
    15	  `Str::password(20)` siempre incluye letras, números y símbolos, así que la cumple.
    16	- No se tocan `:164` (`'Corta12345'`, que prueba el rechazo por corta) ni `:173` (`'caballo-correcto-42'`, que prueba
    17	  la aceptación de una frase): su literal es el dato de la prueba.
    18	
    19	## Datos de cliente: no
    20	
    21	Solo un fixture de test del portafolio propio de César.
    22	
    23	## Patrones de diseño (Refactoring Guru)
    24	
    25	No. No amerita ningún patrón: es reemplazar dos literales.
    26	
    27	## Tarea 1 — Contraseñas generadas en EscaladaDeRolesTest
    28	
    29	1. Agrega `use Illuminate\Support\Str;` en el bloque de `use` (orden alfabético; queda después de
    30	   `use Illuminate\Support\Facades\Gate;`).
    31	2. `:120`: `'password' => Str::password(20),`
    32	3. `:202`: `'password' => Str::password(20),`
    33	
    34	Nada más cambia en el archivo.
    35	
    36	Verificación, con `verificar.sh fixture-clave-generada 1 '<comando>'`, una a la vez, cada una sola y en primer plano:
    37	```
    38	~/bin/carga-segura pb-fix-lint -- php -l tests/Feature/EscaladaDeRolesTest.php
    39	~/bin/carga-segura pb-fix-pint -- vendor/bin/pint --test tests/Feature/EscaladaDeRolesTest.php
    40	~/bin/carga-segura pb-fix-leaks -- gitleaks dir --redact --no-banner tests/Feature/EscaladaDeRolesTest.php
    41	test "$(grep -c "contrasena-larga-42" tests/Feature/EscaladaDeRolesTest.php)" -eq 0
    42	```
    43	Las cuatro con salida 0. Las pruebas las corre el CI del PR en GitHub.
    44	
    45	Commit (`git -c core.fsmonitor=false commit --only -- tests/Feature/EscaladaDeRolesTest.php`, en español, sin atribución a IA):
    46	`test(seguridad): las contraseñas de fixture se generan en el test y no quedan como literal que el escáner de secretos marca`.
    47	El hook `pre-commit` (gitleaks, Pint y PHPStan de lo staged con el `vendor/` local) se respeta. Si falla, corrige o
    48	escribe `bloqueo.md` con la salida y para.
    49	
    50	## Verificación final
    51	
    52	Con `verificar.sh fixture-clave-generada final '<comando>'`, una a la vez:
    53	```
    54	git status --porcelain -- tests; test -z "$(git status --porcelain -- tests)"
    55	~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 6ea8958 .
    56	~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
    57	```
    58	Las tres con salida 0. El push lo hace el arquitecto junto con el primer push del repo; el final remoto (CI con Postgres, `--fail-on-skipped`)
    59	se anexa cuando Actions vuelva.
    60	
    61	## Prohibiciones del constructor (reglas del 1-dic y del 2-dic)
    62	
    63	- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
    64	- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
    65	- Prohibido `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `PHPSTAN_HOOK_OMITIR` y cualquier forma de saltarse los hooks.
    66	- Ningún `docker`; no correr Pest, PHPStan ni builds; no leer `.env` ni credenciales ajenas.
    67	- Todo por `~/bin/carga-segura`, sin `nice`, `ionice` ni `CARGA_*`. Nada de push, PR ni merge.
    68	
    69	## Crítica del plan
    70	
    71	No es zona sensible: es un fixture de test, sin datos reales ni docker, gh ni red. Constructor: Codex (`codex exec -s workspace-write`), por la regla de Brain del 4-dic: MiniMax no construye planes
    72	cuya verificación pasa por carga-segura. Revisa Gemini.
    73	Crítica con `ARQ_CRITICOS=gemini,copilot,deepseek` (criticos.sh toma el candado de Gemini solo; nunca envolverlo en flock).
    74	
    75	## Fuera de alcance
    76	
    77	- `.claude/skills/**` y `.agents/skills/**`: el ejemplo de Boost es documentación de terceros que reinstala
    78	  `boost:install` (lo cubre la allowlist).
    79	- Otros tests y repos. La allowlist de strix-guard.
    80	
    81	PLAN_LISTO
---CI SECRET SCAN LINES---
   430	  secretos:
   431	    name: Secretos (gitleaks)
   432	    # Sin la variable RUNNER_CI corre en GitHub. Con RUNNER_CI=xeon (cuota de GitHub agotada) va a
   433	    # una VM efímera del Xeon, con internet y sin LAN. Las PR desde forks van SIEMPRE a GitHub.
   434	    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
   435	    timeout-minutes: 30
   436	    steps:
   437	      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
   438	        with:
   439	          fetch-depth: 0   # sin el historial completo, `gitleaks git` no ve nada
   440	
   441	      # Binario oficial en vez del action: el action de gitleaks pide licencia
   442	      # para organizaciones, y así la versión queda fijada y a la vista.
   443	      - name: Instalar gitleaks
   444	        env:
   445	          VERSION: 8.30.1
   446	        run: |
   447	          set -euo pipefail
   448	          curl -sL "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz" \
   449	            | tar -xz -C /usr/local/bin gitleaks
   450	          gitleaks version
   451	
   452	      - name: Buscar credenciales en el árbol de trabajo
   453	        run: gitleaks dir . --no-banner --redact --config .gitleaks.toml
   454	
   455	      - name: Buscar credenciales en el historial
   456	        run: gitleaks git . --no-banner --redact --config .gitleaks.toml

codex
1. La Tarea 1 no ejecuta `EscaladaDeRolesTest`. Sintaxis, Pint, Gitleaks y `grep` pueden pasar aunque el flujo funcional falle o se reemplacen los valores por otros literales. Corrección: añadir la ejecución focalizada de Pest o hacer que el CI sea un requisito bloqueante.

2. La comprobación de la línea 41 solo verifica que desaparezca una cadena concreta; no verifica que existan exactamente dos usos de `Str::password(20)`. Corrección: validar ambos sitios explícitamente y ejecutar el test funcional.

3. La orden de Gitleaks de la línea 40 no usa `--config .gitleaks.toml` ni cubre el mismo alcance que el CI (`.github/workflows/ci.yml:453-456`). Puede dar un resultado distinto. Corrección: alinear configuración y alcance, incluyendo historial cuando sea parte del criterio.

4. `EscaladaDeRolesTest.php:197-212` afirma que el historial guarda nombre y correo, pero solo comprueba que exista algún registro y que no aparezca la clave `password`. Podría pasar sin guardar nombre/correo o guardando el secreto bajo otra clave. Corrección: comprobar las propiedades y valores esperados, con una lista permitida de campos auditables; si se pretende probar el formulario, usar el flujo Livewire en vez de `update()` directo.

5. Las verificaciones finales de las líneas 55-56 escanean `.` completo, pese a que el propio plan prohíbe leer `.env` y credenciales. Corrección: limitar el alcance a archivos versionados y relevantes, excluyendo explícitamente archivos sensibles, o demostrar que las herramientas los excluyen sin abrirlos.

6. `git commit --only -- tests/Feature/EscaladaDeRolesTest.php` puede incluir cambios previos no relacionados en ese mismo archivo. La comprobación posterior de `git status` no detecta eso después del commit. Corrección: exigir antes un árbol limpio o comparar el diff exacto esperado antes de permitir el commit.

7. El resultado del CI remoto queda “para cuando Actions vuelva” (líneas 58-59), por lo que el plan puede declararse listo sin evidencia de la suite completa ni `--fail-on-skipped`. Corrección: hacerlo criterio de cierre explícito o marcar el trabajo como pendiente.

CRITICA: OBJECIONES
tokens used
80.126
1. La Tarea 1 no ejecuta `EscaladaDeRolesTest`. Sintaxis, Pint, Gitleaks y `grep` pueden pasar aunque el flujo funcional falle o se reemplacen los valores por otros literales. Corrección: añadir la ejecución focalizada de Pest o hacer que el CI sea un requisito bloqueante.

2. La comprobación de la línea 41 solo verifica que desaparezca una cadena concreta; no verifica que existan exactamente dos usos de `Str::password(20)`. Corrección: validar ambos sitios explícitamente y ejecutar el test funcional.

3. La orden de Gitleaks de la línea 40 no usa `--config .gitleaks.toml` ni cubre el mismo alcance que el CI (`.github/workflows/ci.yml:453-456`). Puede dar un resultado distinto. Corrección: alinear configuración y alcance, incluyendo historial cuando sea parte del criterio.

4. `EscaladaDeRolesTest.php:197-212` afirma que el historial guarda nombre y correo, pero solo comprueba que exista algún registro y que no aparezca la clave `password`. Podría pasar sin guardar nombre/correo o guardando el secreto bajo otra clave. Corrección: comprobar las propiedades y valores esperados, con una lista permitida de campos auditables; si se pretende probar el formulario, usar el flujo Livewire en vez de `update()` directo.

5. Las verificaciones finales de las líneas 55-56 escanean `.` completo, pese a que el propio plan prohíbe leer `.env` y credenciales. Corrección: limitar el alcance a archivos versionados y relevantes, excluyendo explícitamente archivos sensibles, o demostrar que las herramientas los excluyen sin abrirlos.

6. `git commit --only -- tests/Feature/EscaladaDeRolesTest.php` puede incluir cambios previos no relacionados en ese mismo archivo. La comprobación posterior de `git status` no detecta eso después del commit. Corrección: exigir antes un árbol limpio o comparar el diff exacto esperado antes de permitir el commit.

7. El resultado del CI remoto queda “para cuando Actions vuelva” (líneas 58-59), por lo que el plan puede declararse listo sin evidencia de la suite completa ni `--fail-on-skipped`. Corrección: hacerlo criterio de cierre explícito o marcar el trabajo como pendiente.

CRITICA: OBJECIONES
