Reading additional input from stdin...
OpenAI Codex v0.173.0
--------
workdir: /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
model: gpt-5.6-luna
provider: openai
approval: never
sandbox: read-only
reasoning effort: high
reasoning summaries: none
session id: 01a23cd6-9f65-77e3-8979-9295ed8f8452
--------
user
Eres revisor de especificaciones, en solo lectura. No edites nada, no ejecutes builds ni tests, no uses la red.

Lee estas cuatro specs de diseño en docs/superpowers/specs/ (repo hefesto-scaffold, Laravel 13 + Filament 5, producto multi-municipio con isla por municipio):
- 2026-12-01-muni-producto-paso0-aislamiento-design.md
- 2026-12-01-muni-producto-credenciales-qr-design.md
- 2026-12-01-muni-producto-atencion-vecino-design.md
- 2026-12-01-muni-producto-inventario-bienes-design.md

Para cada spec entrega, en español y en una lista numerada por severidad (alta, media, baja):
1. Huecos de seguridad: IDOR entre municipios o vecinos, falsificación o reutilización de credenciales QR, enumeración en la verificación pública, subida de archivos, SSRF, fuga de datos personales.
2. Ley 21.719 (entra en vigencia el 15 de octubre de 2027): base de licitud, minimización, plazos de conservación, derechos del titular.
3. Contradicciones entre specs o con el paso 0 (tenant, identidad como dato, aislamiento).
4. Requisitos que no se pueden probar (sin criterio de aceptación verificable).
Cita archivo y sección o línea en cada punto. Nada de elogios ni resúmenes. Si una spec no tiene problemas de una categoría, dilo en una línea.
Termina con una línea por spec: «SPEC <nombre>: LISTA» o «SPEC <nombre>: OBJECIONES».
codex
Aplicaré la revisión en solo lectura: primero cargaré las reglas del repositorio y la guía Laravel relevante, luego leeré las cuatro specs y contrastaré sus requisitos sin ejecutar builds, tests ni acceder a la red.
exec
/bin/bash -lc "sed -n '1,240p' /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/index.md && printf '\\n--- matching rule references ---\\n' && grep -rin 'spec\\|docs/superpowers\\|tenant\\|municip\\|seguridad\\|privacidad\\|Filament' /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules || true && printf '\\n--- laravel skill ---\\n' && sed -n '1,260p' /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.agents/skills/laravel-best-practices/SKILL.md" in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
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

--- matching rule references ---
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/policies.md:11:Shield registra un `Gate::before` para `super_admin` (`config/filament-shield.php`,
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/policies.md:39:Filament autoriza por defecto cuando no encuentra policy. Y la policy de un modelo que
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/frontend-y-assets.md:6:  - 'app/Providers/Filament/**'
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/frontend-y-assets.md:15:tampoco vía un wrapper de Filament que lo arrastre.
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/frontend-y-assets.md:17:Si hace falta un gráfico: **Chart.js**, que Filament ya trae (`ChartWidget`), o
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/frontend-y-assets.md:53:`Filament\Resources\Pages\Page::getDefaultActionUrl()` le asigna URL a la acción cuando
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/sitio-publico.md:47:  `:focus-visible` de 2 px, área táctil ≥ 44 px, sin animación. `e2e/tests/sitio.spec.ts`
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:9:# Cabeceras de seguridad y política de contenido
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:17:| `App\Support\Csp\PoliticaDelPanel` | La excepción de Filament: `'unsafe-eval' 'unsafe-inline'`, `worker-src`/`media-src` con `blob:` | parámetro del middleware: `AddCspHeaders::class.':'.PoliticaDelPanel::class` |
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:46:Por especificación, cuando la directiva declara un nonce el navegador **ignora
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:47:`'unsafe-inline'`**. Filament 5.7.6 escribe cinco `<script>` en línea sin atributo
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:48:(`vendor/filament/filament/resources/views/components/layout/base.blade.php`, líneas 96,
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:49:100, 104, 148 y 156) y `grep -rn nonce vendor/filament` devuelve cero archivos: no hay
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:54:Cuando Filament etiquete sus guiones, endurecer es quitar `UNSAFE_INLINE` de
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:71:El campo de subida de Filament (FilePond) necesita dos directivas que **no** están en
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/cabeceras-y-csp.md:98:`NonceNoSeRegalaTest`, `CabecerasDeEndurecimientoTest`, `CabecerasSeguridadPanelTest`.
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/composer.md:11:falsa sensación de que un arreglo de seguridad ya se propagó porque «el composer update
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/widgets-del-panel.md:3:  - 'app/Filament/Widgets/**'
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/widgets-del-panel.md:17:`static::class` contra `FilamentShield::getWidgets()`. **No lo borres ni lo simplifiques.**
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/widgets-del-panel.md:23:Filament carga los widgets en diferido con un marcador **más bajo** que el contenido
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/widgets-del-panel.md:35:`config/filament-shield.php`, o genera un permiso que se togglea sin efecto.
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/octane.md:27:`filament-shield` se registra como `scoped`. Configurarlo en `boot()` —que corre una
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/octane.md:30:pasan y el panel devuelve 403. Va en `register()` con `$this->app->extend('filament-shield', …)`
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/octane.md:31:más `alias('filament-shield', FilamentShield::class)`, importando el FQCN concreto, no
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/index.md:10:| package.json, vite.config.js, resources/js/**, app/Providers/Filament/** | .ai/rules/frontend-y-assets.md |
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/index.md:11:| app/Http/Middleware/**, app/Providers/AppServiceProvider.php, app/Providers/Filament/** | .ai/rules/middleware-del-panel.md |
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/index.md:18:| app/Filament/Widgets/** | .ai/rules/widgets-del-panel.md |
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:5:  - 'app/Providers/Filament/**'
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:12:Filament es una aplicación Livewire: abrir una página es una petición normal y sí pasa
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:18:seguridad va también en `Livewire::addPersistentMiddleware([...])` de
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:19:`AppServiceProvider`. Lo destapó `RedDeSeguridadTest` en un sistema hermano.
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:53:gateado por el mismo `seguridad.limitar_intentos` que el resto de los topes de esta
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:60:`administrador`). Pregunta por `Filament::getCurrentOrDefaultPanel()` y lee
/home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs/.ai/rules/middleware-del-panel.md:61:`config('filament-shield.super_admin.name')`.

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

codex
La revisión activó la guía de buenas prácticas Laravel porque las specs definen autorización, aislamiento multi-tenant, credenciales y cargas de archivos. Mantendré el alcance documental: no modificaré archivos ni consultaré documentación externa.
exec
/bin/bash -lc "printf '%s\\n' '--- skill rules ---' && sed -n '1,260p' .agents/skills/laravel-best-practices/rules/security.md && sed -n '1,240p' .agents/skills/laravel-best-practices/rules/routing.md && sed -n '1,220p' .agents/skills/laravel-best-practices/rules/validation.md && sed -n '1,220p' .agents/skills/laravel-best-practices/rules/http-client.md && printf '%s\\n' '--- specs ---' && find docs/superpowers/specs -maxdepth 1 -type f -name '2026-12-01-muni-producto-*-design.md' -print | sort && wc -l docs/superpowers/specs/2026-12-01-muni-producto-*-design.md" in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
 succeeded in 0ms:
--- skill rules ---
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
# HTTP Client Best Practices

## Set Explicit Timeouts

Laravel's HTTP client has a 30-second response timeout by default. Choose response and connection timeouts that fit the service and the calling request or job. Remember that retries can multiply the total elapsed time.

Less resilient:

```php
$response = Http::get('https://api.example.com/users');
```

Preferred:

```php
$response = Http::connectTimeout(3)
    ->timeout(5)
    ->get('https://api.example.com/users');
```

Define shared settings in a macro or a dedicated client:

```php
Http::macro('github', function () {
    return Http::baseUrl('https://api.github.com')
        ->connectTimeout(3)
        ->timeout(10)
        ->withToken(config('services.github.token'));
});

$response = Http::github()->get('/repos/laravel/framework');
```

## Retry Only Safe Operations

Retry transient connection failures, rate-limit responses, and server errors with an appropriate delay. Retry idempotent requests such as `GET` when the operation can safely run more than once. Retry a state-changing request only when the remote API supports an idempotency key or provides equivalent duplicate protection.

Unsafe without an idempotency guarantee:

```php
$response = Http::retry([100, 500, 1000])
    ->post('https://api.example.com/v1/charges', $data);
```

Safe for an idempotent request:

```php
$response = Http::connectTimeout(3)
    ->timeout(10)
    ->retry([100, 500, 1000], 0, function (Throwable $exception) {
        return $exception instanceof ConnectionException
            || ($exception instanceof RequestException
                && ($exception->response->serverError() || $exception->response->status() === 429));
    })
    ->get('https://api.example.com/data');
```

For a supported state-changing API, send a stable idempotency key for every attempt:

```php
$response = Http::withHeaders(['Idempotency-Key' => $paymentAttempt->uuid])
    ->connectTimeout(3)
    ->timeout(10)
    ->retry([100, 500, 1000], 0, function (Throwable $exception) {
        return $exception instanceof ConnectionException
            || ($exception instanceof RequestException
                && ($exception->response->serverError() || $exception->response->status() === 429));
    })
    ->post('https://api.example.com/v1/charges', $data);
```

## Handle Errors Explicitly

The HTTP client returns responses for `4xx` and `5xx` status codes instead of throwing by default. Inspect the expected statuses or call `throw()` before consuming a success payload.

Unsafe when a success payload is expected:

```php
$user = Http::get('https://api.example.com/users/1')->json();
```

Preferred:

```php
$user = Http::connectTimeout(3)
    ->timeout(5)
    ->get('https://api.example.com/users/1')
    ->throw()
    ->json();
```

Handle expected alternatives explicitly when graceful degradation is required:

```php
$response = Http::connectTimeout(3)
    ->timeout(5)
    ->get('https://api.example.com/users/1');

if ($response->successful()) {
    return $response->json();
}

if ($response->notFound()) {
    return null;
}

$response->throw();
```

## Pool Independent Requests

Use `Http::pool()` when several independent requests can run concurrently. Pooling changes execution time, not error handling; inspect or throw for each response as needed.

```php
use Illuminate\Http\Client\Pool;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->as('users')->connectTimeout(3)->timeout(5)
        ->get('https://api.example.com/users'),
    $pool->as('posts')->connectTimeout(3)->timeout(5)
        ->get('https://api.example.com/posts'),
]);

$users = $responses['users']->throw()->json();
$posts = $responses['posts']->throw()->json();
```

## Fake HTTP Requests in Tests

Use `Http::fake()` for external integrations, and use `Http::preventStrayRequests()` when an unexpected real request should fail the test. Also test timeouts, connection failures, and error responses that the application handles.

```php
it('syncs a user from the API', function () {
    Http::preventStrayRequests();

    Http::fake([
        'api.example.com/users/1' => Http::response([
            'name' => 'John Doe',
            'email' => 'john@example.com',
        ]),
    ]);

    (new UserSyncService)->sync(1);

    Http::assertSent(fn (Request $request) =>
        $request->url() === 'https://api.example.com/users/1'
    );
});
```

For example, fake a connection failure when testing the integration's failure path:

```php
Http::fake([
    'api.example.com/*' => Http::failedConnection(),
]);
```
--- specs ---
docs/superpowers/specs/2026-12-01-muni-producto-apoyo-discapacidad-design.md
docs/superpowers/specs/2026-12-01-muni-producto-atencion-vecino-design.md
docs/superpowers/specs/2026-12-01-muni-producto-credenciales-qr-design.md
docs/superpowers/specs/2026-12-01-muni-producto-inventario-bienes-design.md
docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md
  258 docs/superpowers/specs/2026-12-01-muni-producto-apoyo-discapacidad-design.md
  253 docs/superpowers/specs/2026-12-01-muni-producto-atencion-vecino-design.md
  214 docs/superpowers/specs/2026-12-01-muni-producto-credenciales-qr-design.md
  254 docs/superpowers/specs/2026-12-01-muni-producto-inventario-bienes-design.md
  215 docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md
 1194 total

exec
/bin/bash -lc "for f in \\
 docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md \\
 docs/superpowers/specs/2026-12-01-muni-producto-credenciales-qr-design.md \\
 docs/superpowers/specs/2026-12-01-muni-producto-atencion-vecino-design.md \\
 docs/superpowers/specs/2026-12-01-muni-producto-inventario-bienes-design.md; do
  echo \"===== "'$f ====="
  nl -ba "$f"
done' in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
 succeeded in 0ms:
===== docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md =====
     1	# Productos para municipalidades — Paso 0: aislamiento entre municipios e identidad del cliente
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Origen: orden de César del 1-dic (expansión Hefesto), frente «sistemas municipales como producto multi-municipio».
     5	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). **César
     6	  autorizó sellar y construir el paso 0** (1-dic, noche): no trata datos de vecinos, así que no espera la revisión
     7	  normativa externa. Zona sensible: crítica Copilot, constructor MiniMax, todo lo pesado por carga-segura. Las
     8	  otras cuatro specs sí esperan esa revisión.
     9	- **Marca (César, 1-dic):** marca blanca. La identidad visible es la del municipio cliente, con un «Hecho con
    10	  Hefesto» **discreto** en el pie.
    11	- **Decisiones de César (1-dic):** (1) isla por municipio con código preparado para tenant (enfoque C); (2)
    12	  PostgreSQL para esta línea; (3) revisión normativa externa antes de construir; (4) las pantallas públicas se
    13	  diseñan en la UI Hefesto (variante de marca, animaciones con `prefers-reduced-motion`) y se le muestran antes
    14	  de llegar a `main`.
    15	- **Dónde viven los datos (César, 1-dic):** cada municipio cliente tiene una **isla propia en la infraestructura
    16	  de Hefesto** (modelo SaaS), con el **país de alojamiento declarado** en el perfil de institución y en el registro
    17	  de tratamiento. Por ahora no hay instalación en el sitio del municipio.
    18	- **Sigue abierta:** titularidad. Nada comercial todavía.
    19	- Marcas: **[V]** verificado en archivos · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    20	- Specs que dependen de esta: `2026-12-01-muni-producto-credenciales-qr-design.md`, atención al vecino e
    21	  inventario de bienes (en redacción).
    22	
    23	> **Límite que no resuelve esta spec.** La titularidad de lo construido para la municipalidad empleadora
    24	> (Ley 17.336) y las reglas de probidad e inhabilidades están abiertas y las resuelve César con un abogado. Hasta
    25	> entonces **nada de esta línea de producto se publica, se demuestra ni se ofrece comercialmente**. Estas specs solo
    26	> dejan el diseño listo.
    27	
    28	## 0. Hallazgos que cambian el encargo
    29	
    30	1. **No hay multi-tenencia en `develop`** [V]: sin tenant ni RLS en `app/` ni `config/`; solo
    31	   `filament-shield.php` con `tenant_model => null`. «Multi-municipio» no existe hoy.
    32	2. **La regla ya está escrita, en ramas sin fusionar** [V]: `plataforma-unificada` (§5.3, C2, D2) fija «Central
    33	   multi-tenant, una isla por organización de pago»; `nucleo-piezas-comunes` (§1.0) fija `tenant_id` en cada tabla,
    34	   `TenantScope` que devuelve 0 filas sin tenant, `TenantFijo` por omisión y RLS como defensa adicional (V6, plan
    35	   aparte). Esta spec **las cita y decide encima; no las redefine**.
    36	3. **La entidad `muni` prevista no sirve para esto** [V]: `feature/a0-entidad-muni` define `muni` como la
    37	   municipalidad empleadora, con sus paquetes y su identidad. No existe «municipio genérico».
    38	4. **Motor de base contradictorio** [V]: `presets/esquema.json` trae MariaDB por omisión; las specs nuevas asumen
    39	   PostgreSQL (RLS solo ahí). `nucleo-v6.md:612` lo declara decisión pendiente del dueño.
    40	5. **Capacidad sin medir** [V]: nadie midió cuántas islas caben; el tope declarado de una isla tipo es ~3,5 CPU y
    41	   ~3 GiB; el alta es manual («hasta 1 día hábil») y no hay despliegue ni migración en lote.
    42	6. **El aislamiento entre islas del mismo host no está probado en vivo** [V]: la sonda isla A → isla B es un plan
    43	   en curso (`islas-aislamiento-vivo`) y la spec de plataforma la exige antes del segundo cliente de pago.
    44	
    45	## 1. Intención
    46	
    47	Que un mismo código de producto sirva a muchas municipalidades sin que una pueda ver, inferir ni afectar los datos
    48	de otra, y sin que en el código quede la identidad de ninguna. El cliente es un órgano del Estado: responde ante la
    49	Contraloría, el Consejo para la Transparencia y la Agencia de Protección de Datos, y va a exigir segregación,
    50	respaldo y borrado demostrables **por institución**.
    51	
    52	## 2. Objetivos, no-objetivos y anti-objetivos
    53	
    54	- **O1** Aislamiento demostrable entre municipios (prueba automatizada, no declaración).
    55	- **O2** Identidad del municipio (nombre, emblema, paleta, dominio, textos, contacto) como **dato del cliente**,
    56	  nunca en el repositorio.
    57	- **O3** Alta, actualización, respaldo, exportación y baja **por municipio**, con evidencia.
    58	- **O4** Un solo código y un solo esquema para los tres productos y los que sigan.
    59	- **O5** Costo de operación conocido antes de fijar precio (medición, no inferencia).
    60	- No-objetivos: precios, contrato tipo, razón social, proceso de compra pública, decisión de titularidad.
    61	- Anti-objetivos: una entidad del scaffold por municipio; un fork por cliente; datos, catálogos, plantillas o
    62	  textos de la municipalidad empleadora como semilla o ejemplo; reutilizar los paquetes `laravel-muni-*`.
    63	
    64	## 3. Restricciones
    65	
    66	- Ley 19.628 y su reforma por la Ley 21.719, que **entra en vigencia el 15 de octubre de 2027** (Ley 21.855,
    67	  confirmada en la BCN según César). Hasta entonces rige la 19.628; los productos se diseñan ya preparados para
    68	  la 21.719, sin afirmar en ningún texto que «ya rige». Bajo la reforma el municipio
    69	  es **responsable** y Hefesto **encargado**; contrato de encargo, medidas de seguridad, notificación de brechas,
    70	  devolución y supresión al término.
    71	- Decreto N°1/2015 SEGPRES: toda cara pública cumple accesibilidad W3C; se especifica WCAG 2.2 AA.
    72	- Ley 21.180 (transformación digital) y Ley 21.663 (marco de ciberseguridad) si alcanzan al cliente [verificar].
    73	- Reglas de la casa: frontera pública/privada (panel tras VPN o túnel), PII cifrada, sin credenciales en código.
    74	
    75	## 4. Enfoques
    76	
    77	| Criterio | A · Isla por municipio | B · Una base, scope + RLS | C · Código con tenant, isla por omisión |
    78	|---|---|---|---|
    79	| Fuga entre municipios | Un fallo de filtro no cruza; el riesgo pasa a host y red (sonda pendiente) | Depende de scope, RLS, caché, colas, archivos y Octane (nada construido) | Como A hoy; como B solo en islas compartidas, y solo cuando V6 exista |
    80	| Costo por municipio pequeño | ~3 GiB de tope, sin medir | Marginal | Como A; C permite agrupar más adelante |
    81	| Alta | Manual, ≤ 1 día hábil | Una fila | Como A |
    82	| Actualización | Despliegue y migración por isla | Una sola | Como A |
    83	| Respaldo y borrado por institución | Repositorio de respaldo propio; baja = retirar la isla | Borrado lógico por tenant en tablas y respaldos (no existe) | Como A |
    84	| Instalación en infraestructura del municipio | Natural (es un despliegue) | No aplica | Natural |
    85	| Qué falta construir | `aplicar`/`retirar`, lote, sonda en vivo, medición | Todo el aislamiento en la app | Lo de A + `comun` (ya especificado) |
    86	
    87	**[A] Se propone C.** Es la regla ya escrita en `plataforma-unificada` y `nucleo-piezas-comunes`, aplicada a
    88	municipios: cada municipio es una isla (base, Redis, llaves, respaldos y dominio propios) y, además, el código
    89	lleva `tenant_id` en cada tabla y pruebas de IDOR entre tenants. Razones: (1) es la segregación que un órgano
    90	público puede auditar y exigir por contrato; (2) el borrado y la devolución al término del encargo son retirar una
    91	isla, no una cirugía sobre una base compartida; (3) permitiría instalar en infraestructura del propio municipio si algún día se pide (hoy descartado: SaaS); (4)
    92	no cierra la puerta a agrupar municipios pequeños en una isla compartida cuando RLS (V6) y sus pruebas existan.
    93	El costo real de C no es la máquina sino operar N islas: por eso O5 y los requisitos P0-6 a P0-8.
    94	
    95	## 5. Diseño
    96	
    97	### 5.1 Identidad del cliente [A]
    98	
    99	- **No se agrega un caso al enum `Entidad`.** Los productos se generan con `entidad: hefesto` (paquetes
   100	  `hefesto-laravel-*`). La identidad del municipio entra como **perfil de institución** del despliegue.
   101	- Perfil de institución (dato del cliente, cargado en el alta, editable por su administrador): nombre oficial y
   102	  nombre corto, tipo de organización `gobierno`, emblema (mapa de bits, validado), paleta, dominio público,
   103	  contacto, textos legales propios (aviso de privacidad, canal de derechos), zona horaria, feriados locales,
   104	  vocabulario de la estructura («dirección», «departamento», «unidad», «oficina»).
   105	- Paleta: la base es la de la línea Hefesto; con marca blanca, los tokens de color del cliente se aceptan **solo si pasa el cálculo
   106	  de contraste AA** (4.5:1 texto, 3:1 componentes) en claro y oscuro; si no pasa, se ofrece la corrección más
   107	  cercana y se explica en texto.
   108	- **Línea de diseño** (orden de César del 1-dic, transmitida por el coordinador de Hefesto: «deben seguir todas
   109	  las plataformas la línea original de Hefesto»): todas las pantallas de esta línea de productos se diseñan con
   110	  el kit `hefesto-laravel-ui` y la línea visual original de Hefesto (referencias: el sitio de Hefesto Studio, su
   111	  captura del 1-dic en `~/Dev/` y el artifact de diseño que cita el coordinador). Estructura, componentes,
   112	  espaciado, tipografía y comportamiento son los de Hefesto. Si César elige marca blanca (pregunta 3), la línea
   113	  Hefesto queda igual como base y la marca del municipio entra **solo por tokens** (color, emblema, nombre),
   114	  nunca por componentes ni maquetas propias.
   115	- Cada cara pública dice de forma inequívoca **qué institución responde** y bajo qué dominio.
   116	- **Marca blanca con «Hecho con Hefesto» discreto en el pie** (decisión de César del 1-dic): texto pequeño, en
   117	  color atenuado del token y contraste AA, sin logo ni color propios de Hefesto que compitan con la marca del
   118	  municipio. No se puede quitar desde la configuración del cliente.
   119	
   120	### 5.2 Aislamiento
   121	
   122	- Cada tabla de producto lleva `tenant_id` y el scope de `comun`; sin tenant resuelto, 0 filas.
   123	- Archivos, caché, colas, sesiones, índices de búsqueda, respaldos y bitácora: separados por isla.
   124	- Identificadores públicos (enlaces de verificación o seguimiento) no enumerables y resueltos **solo dentro del
   125	  dominio del municipio**: el mismo identificador bajo otro dominio responde «no encontrado».
   126	- Personal de Hefesto: acceso de soporte a una isla solo con autorización registrada del municipio, por tiempo
   127	  acotado, con MFA y bitácora visible para el cliente.
   128	
   129	### 5.3 Ciclo de vida de un municipio
   130	
   131	Alta → configuración → operación → suspensión (mora o solicitud) → término. En el término: exportación completa en
   132	formato abierto entregada al municipio, supresión de datos y respaldos en el plazo del contrato, y **acta de
   133	supresión** con lo borrado y cuándo. Plazos: **[C?]** (contrato tipo; opción conservadora: 30 días de exportación,
   134	60 de supresión).
   135	
   136	### 5.4 Datos de ejemplo
   137	
   138	Municipio ficticio único para demos, pruebas y capturas («Municipalidad de Valle Claro»), con personas, RUT de
   139	prueba válidos por dígito verificador, direcciones y unidades inventadas. Prohibido cualquier dato, nombre, sigla,
   140	recinto o documento de una municipalidad real.
   141	
   142	## 6. Requisitos y criterios de aceptación
   143	
   144	| # | Requisito | Se acepta cuando |
   145	|---|---|---|
   146	| P0-1 | Ninguna consulta de producto devuelve filas sin tenant resuelto | Prueba: con el tenant sin fijar, toda lectura da 0 filas y toda escritura falla |
   147	| P0-2 | Un usuario del municipio A no accede a un recurso del B aunque conozca su identificador | Prueba de IDOR por cada recurso de cada producto (panel, API y cara pública): respuesta «no encontrado», nunca «prohibido» |
   148	| P0-3 | La identidad no está en el repositorio | Búsqueda automática en CI: cero nombres de comunas, emblemas o dominios de clientes en el árbol |
   149	| P0-4 | La paleta del cliente no rompe el contraste | Prueba que recalcula contraste para cada par de tokens, en claro y oscuro |
   150	| P0-5 | Un identificador público no resuelve bajo otro dominio | Prueba E2E con dos municipios ficticios |
   151	| P0-6 | Se conoce el costo de una isla de producto | Medición en reposo y bajo carga tipo (RAM, CPU, disco, imagen), publicada en el informe |
   152	| P0-7 | El alta de un municipio es reproducible | Alta de un municipio ficticio de punta a punta con el comando de despliegue, con tiempo medido |
   153	| P0-8 | Las N islas se actualizan sin trabajo manual por isla | Despliegue y migración en lote con parada ante el primer fallo e informe por isla |
   154	| P0-9 | El aislamiento entre islas del mismo host está probado | Sonda en vivo isla A → isla B (red, archivos, base, Redis) en verde; depende de `islas-aislamiento-vivo` |
   155	| P0-10 | Exportación y supresión por municipio | Ensayo completo sobre el municipio ficticio, con acta generada |
   156	| P0-11 | El acceso de soporte deja rastro visible al cliente | Prueba: sin autorización vigente, acceso denegado; con ella, entrada en la bitácora del cliente |
   157	
   158	## 7. Dependencias
   159	
   160	`nucleo-piezas-comunes` (tenant, cifrado, estados), `plataforma-unificada` (Central, planes), `hefesto-desplegar`
   161	(`aplicar`/`retirar` hoy no disponibles), `islas-aislamiento-vivo` (sonda), `hefesto-laravel-ui` (tokens),
   162	`modulo-cumplimiento` (ARCOP, registro de tratamiento). Ninguna está en `develop`: **este paso 0 no puede cerrarse
   163	antes que ellas.**
   164	
   165	## 8. Riesgos
   166	
   167	- Operar N islas sin lote ni medición: el costo real aparece tarde. Mitiga P0-6 a P0-8 antes de fijar precio.
   168	- Dos sitios para la marca (entidad del scaffold y perfil de institución): se documenta que la entidad decide
   169	  paquetes y el perfil decide lo visible.
   170	- Titularidad y probidad: fuera de alcance, bloquean la oferta, no el diseño.
   171	- Ubicación de los datos: resuelta como SaaS con país declarado. Si un municipio exige alojamiento en Chile y la
   172	  isla no está ahí, es una transferencia internacional que hay que declarar y justificar; se revisa en la
   173	  revisión normativa externa.
   174	
   175	## 9. Carriles (cuando se apruebe)
   176	
   177	P0-a perfil de institución y paleta validada · P0-b pruebas de IDOR y dominio por producto (plantilla reutilizable)
   178	· P0-c medición de la isla de producto · P0-d ciclo de vida (exportación, supresión, acta) · P0-e acceso de soporte
   179	con autorización. P0-a y P0-c son independientes; el resto espera a `comun`.
   180	
   181	## 10. Preguntas para César
   182	
   183	1. **[C?]** ¿Se aprueba C (isla por municipio + código con tenant)? Alternativa: B puro, más barato por cliente y
   184	   bastante más riesgoso y lento de construir.
   185	2. **[C?]** ¿PostgreSQL como motor único de esta línea (RLS disponible después) o portable a MariaDB como pide
   186	   `comun`? Propuesta: PostgreSQL, código portable.
   187	3. ~~¿Marca blanca total o «Hecho con Hefesto»?~~ Resuelta: marca blanca con atribución discreta.
   188	4. ~~¿Dónde viven los datos?~~ Resuelta: isla propia en la infraestructura de Hefesto, con el país declarado; sin
   189	   instalación en sitio por ahora.
   190	5. **[C?]** Plazos de exportación y supresión del contrato tipo.
   191	6. **[C?]** ¿Se confirma que la entidad `muni` del plan `adopcion-base-unica` queda solo para la municipalidad
   192	   empleadora y nunca se usa para clientes?
   193	
   194	## 11. Sala limpia
   195	
   196	Esta spec se escribió desde documentación y ramas de Hefesto y desde la norma pública. No se abrió ningún
   197	repositorio municipal para redactarla. No contiene nombres, textos, formatos ni datos de ninguna municipalidad.
   198	
   199	## 11b. Crítica externa y enmiendas (1-dic)
   200	
   201	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   202	veredicto CON_OBJECIONES.
   203	
   204	| Objeción | Respuesta |
   205	|---|---|
   206	| Isla + `tenant_id` contradictorio | **P0-1b**: en una isla el tenant es fijo: lo fija la configuración de arranque de la isla (`TenantFijo`), nunca la petición. El `tenant_id` es defensa en profundidad y permite migrar a base compartida sin reescribir. Alta, migración y soporte corren como comandos de consola de esa isla con el tenant fijo, y no existe ruta sin tenant |
   207	| P0-9 no probable aún | Aceptada: paso 0 no se cierra antes de que `islas-aislamiento-vivo` y las piezas comunes estén en `develop` |
   208	| Supresión incompleta | **P0-10b**: el acta de supresión de una isla enumera base, archivos, caché, colas, índices, llaves de cifrado (se destruyen: el borrado criptográfico cubre las copias) y respaldos (caducan por rotación, con plazo declarado). Las retenciones legales se listan aparte |
   209	| IDOR incompleto | **P0-2b**: la prueba de aislamiento cubre rutas, búsquedas, archivos, colas, exportaciones, métricas, bitácoras y soporte, cada uno con un caso entre dos tenants de prueba |
   210	| WCAG solo por tokens | **P0-4b**: el núcleo entrega una prueba de humo de accesibilidad (teclado, foco visible, reflujo a 320 px, zoom al 400 %, errores en texto) que cada producto hereda |
   211	
   212	## 12. Fuentes
   213	
   214	Informes de lectura del 1-dic (contrato de módulos del scaffold; evidencia isla vs multi-tenencia), con sus rutas
   215	archivo:línea; `~/Dev/reports/personal/muni-a-hefesto-inventario-20261201.md`.
===== docs/superpowers/specs/2026-12-01-muni-producto-credenciales-qr-design.md =====
     1	# Producto para municipalidades — Credenciales verificables por QR
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. T1–T3 autorizadas para **diseñarse**
     6	  en la UI Hefesto y mostrarse a César antes de `main`. Las propuestas [A] quedan como decisión; las [C?] de
     7	  detalle que no contestó expresamente se resuelven con la opción propuesta y se le muestran con el diseño.
     8	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md` (tenant, perfil de institución, ciclo de vida).
     9	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    10	- Tamaño estimado sobre el núcleo: S–M (el inventario lo da como S; las reglas R-C3, R-C9 y R-C14 lo acercan a M).
    11	
    12	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    13	
    14	## 0. Hallazgos que cambian el encargo
    15	
    16	1. **El valor del producto no es imprimir una tarjeta, es responder «¿esta persona está habilitada hoy?»** a un
    17	   tercero sin cuenta. Todo el diseño parte de la página de verificación.
    18	2. **Generalizar el titular es lo que lo vuelve producto**: funcionarios es un caso; inspectores, fiscalizadores,
    19	   comerciantes con permiso, voluntarios y contratistas son el mercado. Se especifica **tipo de credencial**
    20	   configurable desde el día uno.
    21	3. **La autenticidad «porque la página lo dice» es débil**: si el servicio cae no se verifica nada y un sitio
    22	   falso puede imitarla. Se especifica credencial firmada, verificable sin conexión [A], con la consulta en línea
    23	   como fuente del estado al día.
    24	4. **La credencial debe ser una fotografía fija de lo emitido**: lo impreso y lo verificado no pueden divergir.
    25	5. **Mostrar rostro y nombre de una credencial revocada es un problema de datos personales**, no un detalle.
    26	
    27	## 1. Intención
    28	
    29	Que cualquier persona pueda comprobar en segundos, sin cuenta ni aplicación, que quien se presenta en nombre de
    30	una municipalidad está habilitado hoy para lo que dice; y que la institución pueda dejar sin efecto una credencial
    31	al instante, con rastro de quién y por qué.
    32	
    33	## 2. Objetivos, no-objetivos y anti-objetivos
    34	
    35	- **O1** Verificación pública en menos de 2 s en un teléfono de gama baja con red móvil, accesible (WCAG 2.2 AA).
    36	- **O2** Tipos de credencial configurables: campos, qué se muestra al público, vigencia, causales, plantilla.
    37	- **O3** Emisión con reglas (persona habilitada, foto si el tipo la exige, aprobación opcional).
    38	- **O4** Revocación y suspensión inmediatas, con causal normalizada.
    39	- **O5** Credencial inmutable y firmada; verificable sin conexión; estado al día en línea.
    40	- **O6** Minimización por diseño: el público ve lo mínimo, y menos aún si la credencial no está vigente.
    41	- **O7** El titular participa: ve su credencial, recibe avisos, reporta pérdida.
    42	- **O8** Salida imprimible (tarjeta, frente y reverso) individual y por lote.
    43	- No-objetivos (v1): abrir puertas, registrar asistencia, biometría, billeteras de terceros, integración directa
    44	  con impresoras de tarjetas, valor de firma electrónica avanzada.
    45	- Anti-objetivos: directorio o buscador público de personas; identificadores correlativos; reconocimiento facial;
    46	  cualquier plantilla, tipografía o texto de una municipalidad real en el repositorio.
    47	
    48	## 3. Restricciones
    49	
    50	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    51	  21.855); se diseña preparado para ella: licitud, finalidad, proporcionalidad, plazo de conservación, seguridad,
    52	  derechos del titular. La fotografía del rostro es dato personal; **no** se trata como biométrico porque no se
    53	  extraen plantillas ni se compara automáticamente (regla R-C17 lo impide).
    54	- Decreto N°1/2015 SEGPRES: la página de verificación y el formulario público cumplen WCAG 2.2 AA.
    55	- Ley 19.799: la firma de la credencial es firma electrónica **simple** de la institución; no se promete valor de
    56	  firma avanzada [A]. **[C?]** si se quiere certificador acreditado.
    57	- Tres capas de la casa: verificación y solicitud = cara pública; emisión y gestión = panel tras VPN o túnel.
    58	
    59	## 4. Enfoques
    60	
    61	| | A · Estado solo en línea | B · Credencial firmada + estado en línea | C · Estándar de credenciales verificables (W3C VC) |
    62	|---|---|---|---|
    63	| Sin conexión | No verifica | Verifica autenticidad y datos; el estado queda «sin confirmar» | Igual que B |
    64	| Suplantación de la página | Vulnerable | La firma no se puede imitar | Igual que B |
    65	| Esfuerzo | Mínimo | Medio (`hefesto-crypto`, firma Ed25519) | Alto, ecosistema inmaduro en el país |
    66	| Interoperabilidad | Ninguna | Formato propio documentado | Alta en teoría |
    67	
    68	**[A] Se propone B**, con el contenido firmado descrito de forma que migrar a C sea agregar un envoltorio.
    69	
    70	## 5. Diseño
    71	
    72	### 5.1 Conceptos
    73	
    74	- **Titular**: persona natural (v1). Puestos, vehículos y locales quedan como extensión prevista, no construida.
    75	- **Tipo de credencial**: define campos, cuáles son públicos, vigencia, causales, si exige foto, si exige
    76	  aprobación, plantilla y texto «qué acredita».
    77	- **Credencial**: emisión concreta e inmutable de un tipo a un titular.
    78	- **Plantilla**: diseño de frente y reverso, por tipo y opcionalmente por unidad.
    79	- **Verificación**: consulta pública de una credencial.
    80	
    81	### 5.2 Estados
    82	
    83	- Titular: `pendiente` → `habilitado` → `inhabilitado`. Inhabilitar **suspende** sus credenciales vigentes.
    84	- Solicitud (si el tipo pide aprobación): `enviada` → `aprobada` | `rechazada` (con motivo).
    85	- Credencial: `vigente` → `suspendida` ⇄ `vigente`; `vigente`|`suspendida` → `revocada` (definitivo);
    86	  `vigente` → `vencida` (por fecha); `vigente` → `reemplazada` (por reemisión). Precedencia al mostrar:
    87	  revocada > reemplazada > suspendida > vencida > vigente.
    88	
    89	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
    90	
    91	| # | Regla |
    92	|---|---|
    93	| R-C1 | Un titular tiene a lo más una credencial vigente o suspendida **por tipo**; se garantiza también ante emisiones simultáneas |
    94	| R-C2 | No se emite a un titular que no esté `habilitado`, ni sin foto si el tipo la exige |
    95	| R-C3 | Al emitir se guarda una copia inmutable de los datos mostrados y de la plantilla usada; cambios posteriores de la ficha o del diseño no alteran credenciales ya emitidas |
    96	| R-C4 | Reemitir deja la anterior como `reemplazada`, no como revocada; el verificador ve «reemplazada por una más reciente» |
    97	| R-C5 | Revocar y suspender exigen causal de una lista por tipo (pérdida, robo, término de funciones, sanción, error de datos, otra con texto); la causal **nunca** se muestra al público |
    98	| R-C6 | Revocada es definitivo; suspendida se levanta con registro de quién y por qué |
    99	| R-C7 | La vigencia viene del tipo: plazo desde la emisión, fecha fija (temporada) o sin vencimiento; se puede acotar al emitir, nunca ampliar más allá del tipo |
   100	| R-C8 | El identificador público tiene al menos 128 bits de aleatoriedad, no es correlativo y solo resuelve bajo el dominio del municipio |
   101	| R-C9 | El QR contiene el enlace de verificación y un contenido firmado (institución, tipo, campos públicos, emisión, vencimiento) con la llave de la institución; la página permite comprobar la firma sin conexión una vez cargada |
   102	| R-C10 | Con credencial `vigente` el público ve: institución, tipo y qué acredita, campos públicos del tipo, foto si el tipo la publica, vencimiento, y fecha y hora de la consulta |
   103	| R-C11 | Con credencial no vigente el público ve **solo** el estado, la institución, el tipo y qué hacer; sin foto, sin nombre, sin causal |
   104	| R-C12 | Un identificador inexistente y uno de otro municipio responden lo mismo: «no encontrado» |
   105	| R-C13 | Eliminar un titular no borra el historial de credenciales: se suprimen sus datos personales y sus credenciales quedan como `revocada` con datos suprimidos; el QR impreso responde «no vigente», nunca «no encontrado» |
   106	| R-C14 | Cada verificación queda registrada sin datos del verificador más allá de fecha, hora y un resumen no reversible del origen de red, con retención corta (propuesta: 90 días [C?]) |
   107	| R-C15 | Los topes de frecuencia son independientes por cara pública (verificar, solicitar, reportar pérdida) |
   108	| R-C16 | El titular puede reportar pérdida desde su enlace personal; el efecto es **suspensión** inmediata y aviso al operador, que confirma la revocación |
   109	| R-C17 | La foto se usa solo como imagen; ningún proceso extrae rasgos ni la compara automáticamente |
   110	| R-C18 | Fotos y fondos: solo mapa de bits, tamaño y dimensiones acotados, reprocesados en el servidor, guardados en privado y servidos de forma que no puedan ejecutarse |
   111	| R-C19 | Fotos de solicitudes no aprobadas se suprimen a los 30 días; si el plazo está mal configurado, la tarea falla de forma visible y no borra nada |
   112	| R-C20 | Avisos al titular: emisión, suspensión, revocación y vencimiento próximo (30 y 7 días); avisos al operador: solicitudes pendientes y pérdidas reportadas |
   113	| R-C21 | Toda emisión, cambio de estado, cambio de plantilla y lectura de datos no públicos queda en bitácora con autor |
   114	
   115	### 5.4 Roles y permisos
   116	
   117	Permisos independientes, aplicados en el servidor: ver titulares · crear y editar titulares · aprobar solicitudes ·
   118	emitir · suspender · revocar · diseñar plantillas · configurar tipos · ver bitácora · administrar cuentas. Roles de
   119	fábrica: operador, aprobador, diseñador, administrador de la institución. Emitir y aprobar pueden exigirse a
   120	personas distintas por tipo (cuatro ojos).
   121	
   122	### 5.5 Pantallas
   123	
   124	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   125	entra solo por tokens (paso 0, §5.1).
   126	
   127	Caras públicas (**parada con César por cada una antes de integrar**):
   128	
   129	- **T1 Verificación** — Blade sin sesión ni JS obligatorio; estado en texto e icono además de color; idioma del
   130	  documento declarado; contraste AA con la paleta del cliente; funciona con lector de pantalla y a 320 px.
   131	- **T2 Solicitud del titular** — formulario con etiquetas, errores descritos en texto, sin CAPTCHA visual;
   132	  aviso de privacidad y base de licitud visibles antes de enviar.
   133	- **T3 Mi credencial** — enlace personal del titular: ver, descargar, reportar pérdida.
   134	
   135	Panel (Filament): titulares, solicitudes, credenciales, tipos, plantillas con vista previa que usa el mismo
   136	dibujo que la credencial real, cola de impresión por lote, tablero de vencimientos, bitácora.
   137	
   138	### 5.6 Datos personales (Ley 21.719)
   139	
   140	| Dato | Finalidad | Visible al público | Conservación |
   141	|---|---|---|---|
   142	| Nombre, cargo o rubro, unidad | Identificar ante terceros | Solo si el tipo lo publica y la credencial está vigente | Mientras dure la relación + plazo del tipo |
   143	| Fotografía del rostro | Reconocimiento visual por una persona | Igual | Igual; supresión al eliminar al titular |
   144	| RUT, correo, teléfono | Gestión interna y avisos | Nunca | Cifrados; índice ciego para unicidad |
   145	| Registro de verificaciones | Detectar uso anómalo | Nunca | 90 días [C?] |
   146	
   147	- Base de licitud por tipo, declarada por el municipio (función pública para funcionarios e inspectores;
   148	  ejecución de un permiso para comerciantes; consentimiento para voluntarios) **[C?] validar con abogado**.
   149	- Aviso de privacidad en T1, T2 y T3; canal de derechos del municipio; el producto aporta la fuente ARCOP.
   150	- Registro de tratamiento del módulo completo antes del primer cliente.
   151	
   152	### 5.7 Seguridad
   153	
   154	IDOR entre municipios y entre tipos (pruebas de paso 0) · enumeración (R-C8, R-C12, R-C15) · suplantación de la
   155	página (R-C9, dominio e institución visibles) · subida de archivos (R-C18) · llave de firma por institución,
   156	guardada fuera de la base, con rotación y lista de llaves anteriores para credenciales ya impresas · MFA
   157	obligatoria en el panel, con vía de rescate operada, nunca desactivación · el cliente no decide ninguna URL que el
   158	servidor visite.
   159	
   160	### 5.8 Accesibilidad y rendimiento
   161	
   162	WCAG 2.2 AA en las tres caras públicas, comprobada con pruebas automáticas y recorrido por teclado; T1 con LCP
   163	< 2,5 s en 3G rápida, sin desplazamiento de diseño (imagen de la credencial con dimensiones fijas); `prefers-
   164	reduced-motion`; la credencial tiene alternativa textual completa (no depende de leer la imagen).
   165	
   166	## 6. Datos de ejemplo
   167	
   168	Municipio ficticio de paso 0; tres tipos de ejemplo («funcionario», «inspector», «comerciante con permiso»); 20
   169	titulares inventados con fotos generadas o ilustraciones, nunca fotos de personas reales.
   170	
   171	## 7. Riesgos
   172	
   173	- Publicar rostro y nombre a quien tenga el enlace: acotado por R-C10/R-C11 y por tipo; decisión final del cliente.
   174	- Promesa de valor probatorio: se dice «firma simple de la institución», nada más.
   175	- Reportes de pérdida falsos: por eso suspenden y no revocan (R-C16).
   176	- Impresión física fuera del producto: la cola por lote entrega archivos listos; integrar impresoras es v2.
   177	
   178	## 8. Carriles (cuando se apruebe)
   179	
   180	C-1 tipos y titulares · C-2 emisión, copia inmutable y estados · C-3 firma y QR · C-4 verificación pública (T1) ·
   181	C-5 solicitud y mi credencial (T2, T3) · C-6 plantillas e impresión por lote · C-7 avisos y tablero · C-8 datos
   182	personales (registro, ARCOP, retención). C-1 a C-3 en serie; el resto en paralelo.
   183	
   184	## 9. Preguntas para César
   185	
   186	1. **[C?]** ¿Tipos de titular de la primera versión? Propuesta: funcionario, inspector, comerciante con permiso.
   187	2. **[C?]** ¿Se aprueba que una credencial no vigente no muestre rostro ni nombre (R-C11)?
   188	3. **[C?]** ¿Firma simple de la institución (propuesta) o certificador acreditado?
   189	4. **[C?]** ¿Se registran las verificaciones y por cuánto tiempo (R-C14)?
   190	5. **[C?]** ¿La solicitud pública queda abierta o exige invitación o nómina previa? Propuesta: invitación por
   191	   defecto, abierta solo si el tipo lo activa.
   192	6. **[C?]** ¿Aprobación por una segunda persona por defecto, o solo en los tipos que lo pidan?
   193	7. **[C?]** Tres pantallas públicas nuevas (T1–T3): ¿se diseñan ahora en código para mostrártelas?
   194	
   195	## 10b. Crítica externa y enmiendas (1-dic)
   196	
   197	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   198	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación.
   199	
   200	| Objeción | Respuesta |
   201	|---|---|
   202	| R-C9 confianza en la clave | **R-C9b**: cada isla publica su juego de llaves públicas en una ruta fija de su dominio, con identificador de llave en cada QR. Rotación anual con solapamiento; una llave revocada aparece en la lista de revocación, que el verificador sin conexión descarga al sincronizar. Prueba: una credencial firmada con llave revocada se rechaza en línea y, tras sincronizar, también sin conexión |
   203	| T3 enlace como credencial plena | **R-C16b**: el enlace solo muestra la credencial. Descargarla exige además un código enviado al contacto registrado, y suspenderla exige eso más confirmación. El enlace vence a los 12 meses o al reemplazar la credencial, y la persona puede revocarlo |
   204	| R-C10 publicación configurable | **R-C10b**: lo mínimo publicable es estado, tipo, vigencia e institución. El nombre aparece abreviado por omisión, y ampliar exige que el administrador registre la base de licitud. RUT, domicilio y fecha de nacimiento **no son publicables** nunca, y el esquema del tipo lo impide |
   205	| R-C14 reidentificación | **R-C14b**: el origen de red se guarda truncado (/24 en IPv4, /48 en IPv6), con hora redondeada a 15 minutos y sin agente de usuario. Se borra a los 30 días (antes 90) y solo se conserva el conteo diario por credencial |
   206	| Dependencia de paso 0 | Aceptada: el plan se sella después de P0-9 y P0-10 |
   207	
   208	## 10. Sala limpia
   209	
   210	Redactada desde una descripción funcional sin implementación
   211	(`~/Dev/reports/personal/muni-producto/funcional-credenciales-qr.md`), la norma pública y la práctica general de
   212	credenciales verificables. Quien redactó no abrió el repositorio municipal. Las reglas R-C3, R-C4, R-C9, R-C11,
   213	R-C13, R-C14 y R-C16, los tipos de credencial, la suspensión, las causales y el papel del titular **no existen en
   214	el sistema leído**: son diseño nuevo. No se usó ningún nombre, texto, plantilla, tipografía ni dato municipal.
===== docs/superpowers/specs/2026-12-01-muni-producto-atencion-vecino-design.md =====
     1	# Producto para municipalidades — Atención al vecino (mesa de entrada ciudadana)
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. T1–T5 autorizadas para **diseñarse**
     6	  en la UI Hefesto y mostrarse a César antes de `main`. Las propuestas [A] quedan como decisión; las [C?] de
     7	  detalle que no contestó expresamente se resuelven con la opción propuesta y se le muestran con el diseño.
     8	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md`; piezas comunes (personas con PII cifrada,
     9	  máquinas de estado); módulo de cumplimiento (derechos del titular, registro de tratamiento).
    10	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    11	- Tamaño estimado sobre el núcleo: M–L (el inventario lo da como M; plazos, conversación con el vecino y
    12	  configuración por institución lo empujan hacia L).
    13	
    14	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    15	
    16	## 0. Hallazgos que cambian el encargo
    17	
    18	1. **Lo que vende este producto es el plazo.** Una mesa de entrada sin fecha comprometida, semáforo ni
    19	   escalamiento es un buzón con historial. El producto se diseña alrededor del **compromiso de respuesta**: cada
    20	   caso tiene un vencimiento calculado, visible para el vecino y para la jefatura.
    21	2. **Hay tres regímenes con plazo distinto que no se pueden mezclar**: atención general (plazo que fija cada
    22	   municipio), solicitud de acceso a información pública (Ley 20.285: plazo legal propio y canal propio) y
    23	   derechos sobre datos personales (Ley 21.719). El producto **reconoce** los dos últimos y los encamina; no
    24	   pretende reemplazar el portal de transparencia [A].
    25	3. **El vecino no puede quedar mudo.** Sin conversación de vuelta no se puede pedir un antecedente faltante, y el
    26	   caso se cierra mal o no se cierra. Se especifica conversación bidireccional por el enlace del caso.
    27	4. **La denuncia necesita reserva de identidad** desde la primera versión; tratarla como un reclamo más expone al
    28	   denunciante ante la unidad denunciada.
    29	5. **Todo lo organizativo es configuración del municipio**: niveles del organigrama, roles, tipos y materias,
    30	   plazos, formato de folio, textos. Nada de eso va en el código.
    31	
    32	## 1. Intención
    33	
    34	Que ningún caso planteado por un vecino se pierda, que el vecino sepa siempre en qué va y cuándo le responden, y
    35	que la municipalidad pueda demostrar qué hizo, en cuánto tiempo y quién tocó qué dato.
    36	
    37	## 2. Objetivos, no-objetivos y anti-objetivos
    38	
    39	- **O1** Ingreso sin cuenta en menos de 3 minutos desde un teléfono, accesible (WCAG 2.2 AA).
    40	- **O2** Todo caso tiene responsable, plazo y vencimiento desde que se clasifica.
    41	- **O3** Derivación a una o varias unidades, cada una con su parte, su plazo y su hilo.
    42	- **O4** Semáforo, recordatorios y escalamiento automáticos.
    43	- **O5** Conversación con el vecino y avisos por el canal que eligió.
    44	- **O6** Una respuesta oficial única, con documento formal verificable.
    45	- **O7** Reapertura con trazabilidad y encuesta de satisfacción al cierre.
    46	- **O8** Indicadores de cumplimiento de plazo y tiempos por etapa.
    47	- **O9** Configuración completa por institución, sin tocar código.
    48	- **O10** Privacidad completa: minimización, reserva de identidad, retención automática, derechos del titular.
    49	- No-objetivos (v1): asistente por mensajería instantánea, aplicación móvil nativa, clasificación con IA, portal
    50	  con identidad digital del Estado, integración con central telefónica, rutas de terreno.
    51	- Anti-objetivos: búsqueda pública por RUT o folio; mostrar al vecino la gestión interna; cualquier organigrama,
    52	  catálogo, formato de folio o texto de una municipalidad real como valor de fábrica.
    53	
    54	## 3. Restricciones
    55	
    56	- Ley 18.695 (funciones municipales) como marco de la atención; Ley 19.880 como referencia de procedimiento y
    57	  cómputo en días hábiles administrativos [A: plazos configurables con ese cómputo por omisión; **[C?]** validar
    58	  con abogado si algún tipo queda sujeto a plazo legal].
    59	- Ley 20.285: las solicitudes de acceso a información tienen régimen propio; el producto las detecta y deriva.
    60	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    61	  21.855); se diseña preparado para ella. Decreto N°1/2015 SEGPRES (accesibilidad); Ley 19.799 (firma
    62	  electrónica **simple** de la institución en el documento de respuesta) [A].
    63	- Tres capas: ingreso y seguimiento = cara pública; gestión = panel tras VPN o túnel; uso en terreno por PWA.
    64	
    65	## 4. Enfoques
    66	
    67	| | A · Buzón con derivación | B · Gestión de casos con compromiso de respuesta | C · Plataforma omnicanal con IA |
    68	|---|---|---|---|
    69	| Plazos y escalamiento | No | Sí, configurables | Sí |
    70	| Conversación con el vecino | No | Por el enlace del caso y correo | Todos los canales |
    71	| Esfuerzo | M | M–L | L+ |
    72	| Riesgo | Producto indiferenciado | Acotado | Dependencia de proveedores y datos fuera del país |
    73	
    74	**[A] Se propone B**, con los canales definidos como adaptadores para que C sea agregar adaptadores, no rehacer.
    75	
    76	## 5. Diseño
    77	
    78	### 5.1 Conceptos
    79	
    80	- **Caso**: lo que plantea el vecino. Tiene **tipo** (naturaleza: consulta, solicitud, reclamo, sugerencia,
    81	  reconocimiento, denuncia — catálogo editable) y **materia** (tema: árbol configurable con unidad sugerida y plazo).
    82	- **Asignación**: la parte del caso que corresponde a una unidad, con responsable, plazo y hilo propios.
    83	- **Mesa de entrada**: la función que recibe, clasifica, deriva y responde. Es un **permiso**, no un cargo fijo.
    84	- **Estructura orgánica**: árbol de unidades de profundidad libre, con vocabulario del perfil de institución.
    85	- **Calendario**: días hábiles, feriados nacionales y locales, horario de atención.
    86	
    87	### 5.2 Estados
    88	
    89	- Caso: `ingresado` → `en gestión` ⇄ `esperando al vecino` → `respondido` → `cerrado`; `respondido` →
    90	  `reabierto` → `en gestión`; `ingresado`|`en gestión` → `no admitido` (con fundamento) o `anulado` (error de
    91	  ingreso). El vecino ve estos estados con nombres llanos; nunca ve los de las asignaciones.
    92	- Asignación: `pendiente` → `en trabajo` → `informada` | `no corresponde` | `detenida` (con causa y fecha de
    93	  revisión obligatoria).
    94	- Mientras el caso espera al vecino, el reloj se detiene; sin respuesta en el plazo configurado, se responde con
    95	  lo disponible y se deja constancia.
    96	
    97	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
    98	
    99	| # | Regla |
   100	|---|---|
   101	| R-A1 | Todo caso clasificado tiene vencimiento calculado con el calendario de la institución; cambiar la materia lo recalcula y deja registro |
   102	| R-A2 | Cada asignación tiene su propio vencimiento, anterior al del caso |
   103	| R-A3 | Semáforo por caso y por asignación (en plazo, por vencer, vencido) expresado con texto e icono además de color |
   104	| R-A4 | Recordatorio al responsable antes del vencimiento y escalamiento a su jefatura al vencer; umbrales configurables |
   105	| R-A5 | Una asignación `detenida` exige causa y fecha de revisión; al llegar la fecha vuelve a la bandeja con aviso |
   106	| R-A6 | Una unidad ve solo sus asignaciones y su hilo; no ve los hilos de otras unidades del mismo caso |
   107	| R-A7 | Solo quien tiene la función de mesa de entrada emite la respuesta oficial; es obligatoria para pasar a `respondido` |
   108	| R-A8 | La respuesta puede emitirse sin que todas las unidades hayan informado, con constancia de cuáles faltaron |
   109	| R-A9 | El vecino puede pedir reapertura dentro de un plazo configurable, con motivo; la mesa de entrada la acepta o la rechaza con fundamento; una reapertura aceptada abre un nuevo plazo |
   110	| R-A10 | El caso pasa a `cerrado` al vencer el plazo de reapertura o al confirmar el vecino; desde ahí es inmutable |
   111	| R-A11 | El enlace personal del caso es la única credencial del vecino: no adivinable (≥128 bits), solo válido en el dominio del municipio; el folio solo no abre nada |
   112	| R-A12 | Recuperar un enlace perdido: el vecino indica folio y el contacto que registró; el enlace se envía solo a ese contacto y la respuesta en pantalla es idéntica exista o no |
   113	| R-A13 | El formulario público nunca modifica los datos de contacto de una persona ya registrada |
   114	| R-A14 | Reenviar el mismo ingreso no crea un caso duplicado |
   115	| R-A15 | Al ingresar, el sistema advierte casos abiertos similares en la misma ubicación; la mesa de entrada puede vincularlos y responderlos juntos |
   116	| R-A16 | Denuncia con identidad reservada: la identidad queda visible solo para quien tiene ese permiso; las unidades ven el caso sin identidad ni contacto; ningún documento ni exportación la incluye |
   117	| R-A17 | Un ingreso que es solicitud de acceso a información pública o ejercicio de derechos sobre datos se marca como tal, se informa al vecino del canal y plazo propios y se deriva a esa función; no corre por el flujo general |
   118	| R-A18 | El vecino elige canal de avisos (correo o SMS en v1) y lo que consiente recibir; el consentimiento queda registrado con fecha y es revocable desde el enlace |
   119	| R-A19 | Avisos al vecino: ingreso, derivación, pedido de antecedentes, respuesta, resultado de reapertura. Sin canal registrado, el folio y el enlace se muestran en pantalla y en un comprobante descargable |
   120	| R-A20 | El vecino responde y aporta antecedentes desde su enlace; sus mensajes los ve la mesa de entrada, que decide qué pasa a cada unidad |
   121	| R-A21 | El documento de respuesta lleva folio, institución, respuesta, evidencia seleccionada y código de verificación; se firma con la llave de la institución y se verifica en una página pública |
   122	| R-A22 | Solo se entrega al vecino la evidencia marcada para la respuesta, y solo cuando el caso está respondido |
   123	| R-A23 | Adjuntos: tipos y tamaños acotados, sin metadatos, revisados por antivirus; si no se pueden revisar, se rechazan |
   124	| R-A24 | La ubicación fijada por una persona prevalece sobre la calculada; la calculada se muestra como aproximada |
   125	| R-A25 | El mapa interno nunca muestra identidad; tiene tabla equivalente accesible |
   126	| R-A26 | Anular un caso exige motivo y lo hace una persona; restaurarlo, otra distinta |
   127	| R-A27 | Folio legible, único y sin saltos por institución, con formato configurable y sin tope de volumen |
   128	| R-A28 | Encuesta breve al cierre, opcional y sin identidad en los reportes |
   129	| R-A29 | Cada lectura de datos personales de un vecino y cada exportación quedan registradas con autor |
   130	| R-A30 | Retención automática: al vencer el plazo configurado por tipo, los datos personales del caso se suprimen y queda el caso estadístico; la bitácora tiene plazo propio y no conserva datos personales en claro |
   131	| R-A31 | Registrar un caso por teléfono o en persona informa el aviso de privacidad y deja constancia de ello |
   132	
   133	### 5.4 Roles y permisos
   134	
   135	Permisos independientes, aplicados en el servidor: recibir y registrar · clasificar y derivar · responder
   136	oficialmente · trabajar asignaciones de la propia unidad · ver identidad reservada · ver indicadores (propios o
   137	globales) · anular · restaurar · configurar · ver bitácora · administrar cuentas. Roles de fábrica editables: mesa
   138	de entrada, responsable de unidad, jefatura, dirección, administrador de la institución. El alcance por unidad
   139	sigue el árbol orgánico. Ausencias y reemplazos: una asignación a una persona ausente pasa a su reemplazo.
   140	
   141	### 5.5 Pantallas
   142	
   143	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   144	entra solo por tokens (paso 0, §5.1).
   145	
   146	Caras públicas (**parada con César por cada una antes de integrar**):
   147	
   148	- **T1 Ingresar un caso** — pasos cortos, sin cuenta, mapa opcional con alternativa de texto, sin CAPTCHA visual.
   149	- **T2 Mi caso** — estado, vencimiento, conversación, reapertura, descarga de la respuesta, preferencias de aviso.
   150	- **T3 Recuperar mi enlace** · **T4 Verificar un documento** · **T5 Encuesta**.
   151	
   152	Panel (Filament): bandejas por semáforo, ficha del caso con línea de tiempo, asignaciones e hilos, mapa con tabla
   153	equivalente, respuesta con vista previa, indicadores, configuración (estructura, materias y plazos, calendario,
   154	plantillas de respuesta, textos), bitácora. Terreno (PWA): mis asignaciones, evidencia con foto, sin conexión.
   155	
   156	### 5.6 Indicadores
   157	
   158	Cumplimiento de plazo (caso y asignación) · tiempos por etapa (hasta clasificar, hasta primera respuesta de unidad,
   159	hasta respuesta oficial) en mediana y percentil 90 · casos vencidos por unidad · reaperturas · satisfacción ·
   160	materias más frecuentes · concentración territorial. La responsabilidad se mide por asignación, no por caso.
   161	Informe periódico descargable con la identidad del municipio. Datos abiertos anonimizados: **[C?]**.
   162	
   163	### 5.7 Datos personales (Ley 21.719)
   164	
   165	| Dato | Finalidad | Tratamiento |
   166	|---|---|---|
   167	| RUT y nombre | Identificar al solicitante y responderle | Cifrados; índice ciego para unicidad |
   168	| Contacto | Avisos y respuesta | Cifrado; uso sujeto a lo consentido (R-A18) |
   169	| Descripción libre y adjuntos | Atender el caso | Cifrados; pueden contener datos sensibles o de terceros |
   170	| Ubicación del problema | Atender y analizar territorio | Puede ser el domicilio: nunca junto a la identidad en mapas ni reportes |
   171	| Identidad de un denunciante | Dar curso a la denuncia | Reservada (R-A16) |
   172	| Origen de red | Topes de uso y trazabilidad | Resumen no reversible, retención corta |
   173	
   174	- Bases de licitud propuestas [A, **[C?]** validar con abogado]: función legal del municipio para atender el caso;
   175	  consentimiento para avisos por canales opcionales y encuesta.
   176	- Geocodificación: el servicio lo elige y contrata cada municipio; solo sale el texto de la dirección del
   177	  problema; si el proveedor está fuera del país, queda declarado como transferencia internacional. Sin proveedor,
   178	  el producto funciona con punto en el mapa o dirección sin coordenadas.
   179	- Derechos del titular por la pieza de cumplimiento, también por vía digital con verificación de identidad.
   180	- Registro de tratamiento y lista de encargados completos antes del primer cliente.
   181	
   182	### 5.8 Seguridad
   183	
   184	IDOR entre municipios, entre unidades y entre vecinos (pruebas por recurso) · enumeración de enlaces y folios
   185	(R-A11, R-A12) · secuestro de avisos (R-A13) · subida de archivos (R-A23) · SSRF: el cliente nunca decide a qué
   186	servicio se conecta el servidor; los proveedores se configuran por institución desde una lista cerrada · topes de
   187	uso por cara pública · trampa silenciosa contra envíos automatizados · MFA obligatoria en el panel · inyección en
   188	documentos generados (el texto del vecino se escapa siempre).
   189	
   190	### 5.9 Accesibilidad y rendimiento
   191	
   192	WCAG 2.2 AA en T1–T5 con pruebas automáticas, teclado completo y lector de pantalla; modo claro y oscuro; área
   193	táctil de 44 px en terreno; `prefers-reduced-motion`; LCP < 2,5 s e INP < 200 ms en T1 y T2 con red móvil; el mapa
   194	se carga solo si el vecino lo pide y tiene dimensiones reservadas.
   195	
   196	## 6. Datos de ejemplo
   197	
   198	Municipio ficticio de paso 0, con estructura orgánica inventada, 12 materias de ejemplo con plazos ilustrativos,
   199	calendario con feriados nacionales, y 60 casos sintéticos repartidos en todos los estados.
   200	
   201	## 7. Riesgos
   202	
   203	- Prometer plazos que la norma no fija: los plazos son del municipio; el producto solo los calcula y los muestra.
   204	- Confundirse con el portal de transparencia: R-A17 lo evita.
   205	- Reserva de identidad mal aplicada: prueba dedicada por cada salida (pantalla, documento, exportación, correo).
   206	- SMS con costo por mensaje: módulo opcional con tope por institución.
   207	- Volumen de configuración: se entrega una configuración inicial sensata para no partir de cero.
   208	
   209	## 8. Carriles (cuando se apruebe)
   210	
   211	A-1 estructura orgánica, calendario y materias · A-2 caso, asignaciones y estados · A-3 plazos, semáforo y
   212	escalamiento · A-4 cara pública T1–T3 · A-5 conversación y avisos · A-6 respuesta, documento firmado y T4 · A-7
   213	reapertura y encuesta · A-8 indicadores e informe · A-9 privacidad (reserva, retención, registro de lecturas) ·
   214	A-10 terreno. A-1 a A-3 en serie; el resto en paralelo.
   215	
   216	## 9. Preguntas para César
   217	
   218	1. **[C?]** ¿Plazos configurables por municipio con cómputo en días hábiles (propuesta), sin anclarlos a una norma?
   219	2. **[C?]** ¿Denuncia con identidad reservada en la primera versión (propuesta) o también anónima?
   220	3. **[C?]** ¿El vecino sigue sin cuenta, con el enlace como credencial (propuesta), y el portal con identidad
   221	   digital queda para después?
   222	4. **[C?]** ¿Canales de la primera versión: web, registro por funcionario, correo y SMS? ¿Mensajería instantánea
   223	   en una versión posterior?
   224	5. **[C?]** ¿Firma simple de la institución en la respuesta (propuesta) y firma de conformidad del vecino fuera
   225	   de la primera versión?
   226	6. **[C?]** ¿Se publican datos abiertos anonimizados?
   227	7. **[C?]** Cinco pantallas públicas nuevas (T1–T5): ¿se diseñan ahora en código para mostrártelas?
   228	8. **[C?]** ¿Los derechos sobre datos personales van en la pieza transversal de cumplimiento (propuesta) y no
   229	   dentro de este producto?
   230	
   231	## 10b. Crítica externa y enmiendas (1-dic)
   232	
   233	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   234	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación igual que las reglas de 5.x.
   235	
   236	| Objeción | Respuesta |
   237	|---|---|
   238	| R-A12 no prueba posesión del contacto | **Rebatida en parte**: el enlace solo llega al contacto registrado, y recibirlo es la prueba de posesión. Se agrega **R-A12b**: el enlace recuperado nunca se muestra en pantalla; emitir uno nuevo revoca el anterior; el tope es de 3 solicitudes por folio y día, y 10 por origen y hora |
   239	| R-A21 firma ambigua | **R-A21b**: firma la institución con su llave del producto (firma electrónica simple, Ley 19.799), y el documento nombra al funcionario que aprobó la respuesta. La llave se custodia por isla y se rota al menos cada año; la página de verificación acepta las llaves vigentes y las retiradas con fecha, y rechaza las revocadas. Si un trámite exige firma avanzada, queda como integración aparte **[C?]** |
   240	| R-A27 folio sin saltos no probable | **R-A27 enmendada**: único y correlativo **por año**, asignado al confirmar el ingreso dentro de la misma transacción (secuencia por institución con bloqueo). Si la transacción se revierte no se consume número. Prueba: 50 ingresos concurrentes producen 50 folios consecutivos sin repetidos |
   241	| R-A30 supresión no demostrable | **R-A30b**: la supresión abarca datos del caso, adjuntos, PDFs, copia de avisos enviados, coordenadas y enlaces (que quedan revocados). Los respaldos caducan por rotación en un plazo máximo declarado en el registro de tratamiento. Cada supresión deja un acta sin datos personales. Prueba: tras suprimir, ninguna tabla, bucket ni índice de búsqueda devuelve el RUT ni el correo |
   242	| §5.9 accesibilidad incompleta | **§5.9 ampliado**: reflujo a 320 px y zoom al 400 % sin pérdida; prueba con lector de pantalla del flujo completo (ingreso, conversación, recuperación y encuesta); el mapa de T1 es opcional y la dirección escrita basta |
   243	
   244	## 10. Sala limpia
   245	
   246	Redactada desde una descripción funcional sin implementación
   247	(`~/Dev/reports/personal/muni-producto/funcional-atencion-vecinos.md`), la norma pública y la práctica general de
   248	gestión de casos ciudadanos. Quien redactó no abrió el repositorio municipal. **Son diseño nuevo, inexistente en
   249	el sistema leído**: plazos, calendario, semáforo, recordatorios y escalamiento; materias; asignación a
   250	responsables y reemplazos; conversación con el vecino; reapertura; reserva de identidad; recuperación del enlace;
   251	detección de similares; consentimiento de avisos; encuesta; retención automática; configuración por institución;
   252	estados del caso y de la asignación. No se tomó el organigrama, los roles, la lista de tipos, el formato de folio,
   253	los textos ni ningún documento de la municipalidad de origen.
===== docs/superpowers/specs/2026-12-01-muni-producto-inventario-bienes-design.md =====
     1	# Producto para municipalidades — Inventario de bienes con toma de inventario en terreno
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. La PWA de terreno queda autorizada
     6	  para **diseñarse** en la UI Hefesto y mostrarse a César antes de `main`.
     7	- **Procedencia resuelta (César, 1-dic, vía coordinador de Hefesto):** la especificación y el «prompt maestro»
     8	  del inventario que están en la bóveda los redactó César **por su cuenta, fuera del encargo municipal**. Por eso
     9	  pueden usarse como fuente de esta sala limpia. La autorización cubre **solo esos dos documentos**: nunca el
    10	  código, las planillas, el brief del repo de origen ni datos municipales. Esta versión de la spec todavía no los
    11	  incorpora; se incorporan en una revisión posterior, citando cada aporte.
    12	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md`; piezas comunes (personas, máquinas de
    13	  estado, inventario genérico del núcleo §1.0 si llega a existir); preset `terreno` (PWA sin conexión).
    14	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    15	- Tamaño estimado sobre el núcleo: M sin contabilidad; L con depreciación y conciliación.
    16	
    17	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    18	
    19	## 0. Hallazgos que cambian el encargo
    20	
    21	1. **Procedencia a aclarar antes de construir** [V]: en la bóveda hay una especificación técnica y un «prompt
    22	   maestro» del inventario municipal (Markdown, sin autor en metadatos, con aspecto de descarga desde un asistente)
    23	   y dos planillas, una de ellas guardada por un funcionario municipal. **No se leyó ninguno para esta spec.** El
    24	   sistema de origen reproduce la planilla en sus listas de valores, en la forma del libro exportado y en listas de
    25	   normalización: esas partes se **quitaron** de la descripción funcional antes de redactar y aquí se rediseñan
    26	   desde la norma pública. Resuelto: la especificación y el «prompt maestro» son de César, fuera del encargo, y
    27	   pueden usarse (ver cabecera). Las planillas siguen vetadas.
    28	2. **El sistema de origen no está en producción ni tiene usuarios** [V]: varias de sus reglas son provisionales.
    29	   Sirve para entender el problema, no como referencia de práctica validada.
    30	3. **El producto es el ciclo de vida con respaldo documental**, no la lista de bienes: alta, cargo, traslado, toma
    31	   de inventario, baja y disposición final, cada paso con su acto, su responsable y su documento. Es lo que una
    32	   municipalidad debe poder mostrar a su unidad de control y a la Contraloría.
    33	4. **La toma de inventario debe terminar en un acta con faltantes y sobrantes.** Marcar una sala sin conciliar ni
    34	   firmar no deja nada exigible.
    35	5. **El responsable es una persona, no un texto**: sin eso no hay cargo, devolución ni cierre al dejar el puesto.
    36	6. **Cuidado con el nombre**: el núcleo ya planea una pieza «inventario» de existencias comerciales (stock). Esto es
    37	   **activo fijo / bienes de uso**: otro dominio. Se propone llamarlo «Bienes» para no confundirlos [A].
    38	
    39	## 1. Intención
    40	
    41	Que una municipalidad sepa en todo momento qué bienes tiene, dónde están, quién responde por cada uno y en qué
    42	condición, y pueda probarlo con documentos firmados y una toma de inventario periódica conciliada.
    43	
    44	## 2. Objetivos, no-objetivos y anti-objetivos
    45	
    46	- **O1** Identificación individual y única de cada bien, con etiqueta generada por el producto.
    47	- **O2** Cargo personal: cada bien tiene un responsable registrado, con actas de entrega y de devolución.
    48	- **O3** Historial inalterable de cada bien.
    49	- **O4** Toma de inventario planificada, en terreno, **sin conexión de verdad**, con conciliación y acta.
    50	- **O5** Baja formal con causal, autorización, acto que la respalda y destino del bien.
    51	- **O6** Traslados con solicitud, aprobación y constancia.
    52	- **O7** Importación asistida desde las planillas que cada municipio ya tiene, sin formato impuesto.
    53	- **O8** Datos contables listos para conciliar (v1 informativos y exportables; cálculo en v2 **[C?]**).
    54	- **O9** Configuración por institución: estructura, clases de bien, catálogos, formato de código, plantillas.
    55	- No-objetivos (v1): depreciación y valor libro calculados, integración con el sistema contable o con el portal de
    56	  compras públicas, mantenciones y seguros, inmuebles e intangibles, radiofrecuencia, agente de inventario
    57	  automático de computadores (módulo opcional posterior **[C?]**).
    58	- Anti-objetivos: listas de valores, formato de código, forma de libro, firmantes de acta o textos tomados de una
    59	  municipalidad real; lectura automática que sobrescriba lo anotado por una persona.
    60	
    61	## 3. Restricciones
    62	
    63	- Marco a verificar con un especialista antes de construir [**[C?]**]: normativa contable del sector municipal
    64	  dictada por la Contraloría General de la República (NICSP-CGR, bienes de uso), DL 1.263, DL 1.939 en lo
    65	  aplicable, Ley 18.695 (unidad de control, administración de bienes), Ley 18.883 (responsabilidad administrativa
    66	  por la custodia). **Las reglas R-B se escribieron desde el principio general; ninguna cita artículo.**
    67	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    68	  21.855): el nombre del responsable es dato personal de un funcionario.
    69	- Decreto N°1/2015 SEGPRES: aunque el producto no tiene cara ciudadana, es un sistema del Estado; WCAG 2.2 AA en
    70	  panel y terreno, y documentos PDF etiquetados.
    71	- Sin cara pública: todo tras VPN o túnel; terreno por PWA con MFA.
    72	
    73	## 4. Enfoques
    74	
    75	| | A · Catastro con historial | B · Ciclo de vida documental | C · Gestión patrimonial completa |
    76	|---|---|---|---|
    77	| Cargo, traslado y baja formales | No | Sí | Sí |
    78	| Toma de inventario con acta | No | Sí | Sí |
    79	| Depreciación y conciliación contable | No | Datos listos, sin cálculo | Sí |
    80	| Esfuerzo | S–M | M | L |
    81	
    82	**[A] Se propone B**, con el modelo contable preparado para que C sea agregar cálculo y conectores.
    83	
    84	## 5. Diseño
    85	
    86	### 5.1 Conceptos
    87	
    88	- **Bien**: objeto inventariable con código único. Pertenece a una **clase** (mobiliario, equipo, vehículo,
    89	  maquinaria… catálogo editable) que define sus campos propios y cuáles identificadores son únicos.
    90	- **Lugar**: árbol de sedes, edificios y recintos; cada recinto depende de una unidad de la estructura orgánica.
    91	- **Responsable**: persona registrada que tiene el bien a su cargo. **Custodio de recinto**: quien responde por
    92	  los bienes de uso común de un recinto.
    93	- **Condición** (estado material) y **situación** (en uso, en bodega, en reparación, en préstamo, de baja…): dos
    94	  catálogos independientes, **propios de cada institución**, con un conjunto inicial neutro redactado por Hefesto.
    95	- **Movimiento**: evento inalterable del historial. **Campaña**: toma de inventario planificada sobre un conjunto
    96	  de recintos. **Documento**: acta generada, con su estado de firma.
    97	
    98	### 5.2 Estados
    99	
   100	- Bien: `registrado` → `en servicio` ⇄ `fuera de servicio` → `en proceso de baja` → `dado de baja` →
   101	  `dispuesto` (destino final registrado). `dado de baja` no se revierte: un error se corrige con un acto de
   102	  reversión explícito y autorizado.
   103	- Traslado: `solicitado` → `aprobado` → `recibido` | `rechazado` (con motivo) | `vencido`.
   104	- Baja: `propuesta` → `autorizada` → `ejecutada` | `rechazada`.
   105	- Campaña: `planificada` → `en curso` → `en conciliación` → `cerrada` (inmutable).
   106	- Recinto en campaña: `pendiente` → `en revisión` → `revisado`.
   107	- Marca por bien: `sin revisar` · `presente` · `presente con daño` · `no encontrado` · `encontrado en otro
   108	  recinto` · `sobrante` (está en el recinto y no figuraba ahí) · `sin registro` (no existe en el inventario).
   109	- Acta: `emitida` → `firmada` | `anulada`.
   110	- Etiqueta: `reservada` → `asignada` | `anulada` (nunca se reutiliza).
   111	
   112	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
   113	
   114	| # | Regla |
   115	|---|---|
   116	| R-B1 | El código lo asigna el sistema, es único en la institución y nunca se reutiliza; dos altas simultáneas jamás reciben el mismo; el formato es configurable |
   117	| R-B2 | Los identificadores únicos de cada clase (serie, patente, chasis) se guardan normalizados y no se repiten |
   118	| R-B3 | El producto genera las etiquetas (QR y texto legible) en hojas imprimibles; las reservadas se consumen antes de crear nuevas |
   119	| R-B4 | Todo bien está en un recinto; su unidad es la del recinto; cambiar de recinto solo es posible mediante un traslado |
   120	| R-B5 | Todo bien en servicio tiene responsable o custodio de recinto; el tablero muestra los que no |
   121	| R-B6 | Cambiar de responsable genera acta de entrega al nuevo y de devolución del anterior; el bien no queda sin cargo entre ambas |
   122	| R-B7 | Al registrarse el término de funciones de una persona, sus bienes quedan pendientes de devolución y se avisa a la administración de bienes |
   123	| R-B8 | El acta de entrega agrupa bienes de un único responsable; una selección vacía, sin responsable o mixta se rechaza |
   124	| R-B9 | Las plantillas de acta y sus firmantes se configuran por institución; el producto registra si el acta fue firmada (firma electrónica simple en pantalla o carga del documento firmado) |
   125	| R-B10 | Un traslado dentro de la propia unidad lo ejecuta su encargado; hacia otra unidad requiere aprobación del destino o de la administración de bienes, según configuración; la solicitud tiene plazo y aviso |
   126	| R-B11 | La baja exige causal de un catálogo, antecedentes adjuntos, autorización de un rol distinto de quien la propone y referencia del acto administrativo que la respalda; luego se registra el destino final |
   127	| R-B12 | Nada se borra: un bien dado de baja permanece consultable con todo su historial |
   128	| R-B13 | El historial registra alta, cargo, traslado, verificación, cambio de condición o situación, baja y disposición, con autor, fecha y origen (escritorio, terreno, importación); una corrección es un evento nuevo |
   129	| R-B14 | Una campaña define recintos, responsables de la revisión y plazo; un recinto solo puede estar en una campaña en curso |
   130	| R-B15 | En terreno se puede abrir la aplicación, consultar los recintos asignados, marcar y dar altas **sin conexión**; al reconectar, cada operación se aplica una sola vez |
   131	| R-B16 | Si dos personas marcaron el mismo bien sin conexión, se conservan ambas marcas y la conciliación las muestra como conflicto; ninguna se pierde en silencio |
   132	| R-B17 | Marcar no mueve ni da de baja nada: produce diferencias que se resuelven en la conciliación |
   133	| R-B18 | La conciliación cruza las marcas de toda la campaña: un bien no encontrado en un recinto y sobrante en otro se propone como traslado a regularizar |
   134	| R-B19 | Cerrar la campaña genera el acta de toma de inventario con cobertura, faltantes, sobrantes, daños y regularizaciones; cerrada, es inmutable |
   135	| R-B20 | Lo que quedó sin revisar se informa como no revisado, nunca como faltante |
   136	| R-B21 | La importación acepta la planilla del municipio con un asistente que relaciona sus columnas con los campos; siempre con ensayo previo, todo o nada, informe de errores por fila y sin duplicar al repetirla |
   137	| R-B22 | Las exportaciones nunca contienen fórmulas y neutralizan textos que una hoja de cálculo interpretaría como fórmula; incluyen solo lo que la persona puede ver |
   138	| R-B23 | Una lectura automática (cámara u otra fuente) nunca reemplaza un dato puesto por una persona: completa vacíos o abre una diferencia que decide una persona |
   139	| R-B24 | Evidencia: varias fotos por evento, reducidas en el dispositivo, guardadas en privado; se rechaza lo que no es imagen; adjuntos documentales por bien y por acto |
   140	| R-B25 | Lo que una persona no puede ver se responde igual que lo que no existe |
   141	| R-B26 | El nombre del responsable solo lo ve quien lo necesita para su función; no viaja a terreno salvo que el rol lo requiera |
   142	| R-B27 | Los documentos generados se entregan solo a quien los pidió, con enlace que vence, y se conservan según el plazo de su tipo: las actas firmadas son parte del expediente y **no** se eliminan a corto plazo |
   143	| R-B28 | Datos contables por bien (fecha y valor de adquisición, vida útil, cuenta, orden de compra, proveedor con RUT validado): opcionales, exportables y nunca negativos ni con fecha futura |
   144	| R-B29 | Avisos: traslados pendientes, bajas por autorizar, actas sin firmar, campañas atrasadas, bienes sin responsable |
   145	
   146	### 5.4 Roles y permisos
   147	
   148	Permisos independientes, aplicados en el servidor: ver (todo o la propia unidad) · dar altas · editar · trasladar
   149	· aprobar traslados · proponer baja · autorizar baja · emitir actas · planificar campañas · revisar en terreno ·
   150	conciliar y cerrar campaña · importar · configurar · ver bitácora. Roles de fábrica editables: administración de
   151	bienes, encargado de unidad, revisor de terreno, autorizador, control (solo lectura con indicadores),
   152	administrador de la institución. «Mis bienes»: toda persona con cuenta ve lo que tiene a su cargo y puede
   153	confirmar o reportar una diferencia.
   154	
   155	### 5.5 Pantallas
   156	
   157	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   158	entra solo por tokens (paso 0, §5.1).
   159	
   160	Sin cara ciudadana. Panel (Filament): bienes con filtros y ficha con línea de tiempo, lugares y estructura,
   161	personas y cargos, traslados, bajas, campañas con avance en vivo y conciliación, actas, importación asistida,
   162	etiquetas, catálogos, tablero. Terreno (PWA, **pantallas nuevas: parada con César**): mis recintos, revisión por
   163	recinto con escáner, alta rápida y por lote, ficha, cola de sincronización visible. Claro y oscuro en ambas.
   164	
   165	### 5.6 Indicadores
   166	
   167	Cobertura de revisión por unidad y antigüedad de la última · faltantes y sobrantes por campaña · bienes sin
   168	responsable · traslados y bajas pendientes · actas sin firmar · distribución por condición y antigüedad.
   169	
   170	### 5.7 Datos personales (Ley 21.719)
   171	
   172	| Dato | Finalidad | Tratamiento |
   173	|---|---|---|
   174	| Nombre, RUT y unidad del responsable | Atribuir la custodia y emitir actas | Cifrados; visibles por función (R-B26); conservados mientras dure el cargo y el plazo del expediente |
   175	| Firma en pantalla | Constancia de entrega y devolución | Ligada al acta; no reutilizable |
   176	| Cuentas y bitácora | Acceso y trazabilidad | MFA obligatoria; bitácora con plazo propio |
   177	| Fotos (pueden captar personas o papeles) | Evidencia | Privadas; aviso al tomar la foto; retención por tipo |
   178	| RUT de proveedor (puede ser persona natural) | Trazabilidad de la compra | Solo en la ficha, por permiso |
   179	
   180	Base de licitud propuesta [A, **[C?]** validar]: función legal de administrar los bienes municipales. El
   181	historial conserva quién hizo cada acción: se define plazo y seudonimización al vencer. Los derechos del titular
   182	van por la pieza transversal de cumplimiento, no dentro de este producto.
   183	
   184	### 5.8 Seguridad
   185	
   186	IDOR entre municipios y entre unidades (R-B25, pruebas por recurso) · operaciones repetidas desde terreno
   187	(idempotencia por operación) · inyección de fórmulas (R-B22) y archivos de importación maliciosos (tipo, tamaño,
   188	filas) · subida de imágenes (R-B24) · MFA también en terreno · datos guardados en el dispositivo cifrados y
   189	borrados al cerrar sesión · límites por cuenta, no por dirección de red.
   190	
   191	### 5.9 Accesibilidad y rendimiento
   192	
   193	WCAG 2.2 AA en panel y terreno: información nunca solo por color, foco visible y no tapado por cabeceras fijas,
   194	menús que retienen el foco y cierran con `Esc`, área táctil de 44 px en terreno, alternativa al escáner (escribir
   195	el código), `prefers-reduced-motion`. Actas en PDF etiquetado y liviano. INP < 200 ms al marcar bienes en un
   196	teléfono de gama media con 500 bienes en el recinto.
   197	
   198	## 6. Datos de ejemplo
   199	
   200	Municipio ficticio de paso 0: 3 sedes, 40 recintos, 600 bienes sintéticos de 5 clases, 25 responsables inventados,
   201	una campaña cerrada con faltantes y sobrantes y una en curso. Catálogos iniciales redactados por Hefesto.
   202	
   203	## 7. Riesgos
   204	
   205	- **Procedencia** (hallazgo 1): la especificación y el «prompt maestro» quedan habilitados; las planillas y el
   206	  brief de arquitectura del repo de origen siguen vetados como fuente.
   207	- Reglas normativas sin verificar: R-B11 y R-B19 dependen de lo que exija la Contraloría; revisar con especialista.
   208	- Sin conexión real con conflictos: es lo más difícil de construir; va en un carril propio con pruebas dedicadas.
   209	- Confusión con el inventario de existencias del núcleo: nombres y prefijos distintos desde el inicio.
   210	- Importación libre: los datos de origen vienen sucios; el asistente debe mostrar el daño antes de guardar.
   211	
   212	## 8. Carriles (cuando se apruebe)
   213	
   214	B-1 estructura, lugares, clases y catálogos · B-2 bien, código, etiquetas e historial · B-3 personas, cargo y
   215	actas · B-4 traslados · B-5 bajas · B-6 campañas y conciliación · B-7 terreno sin conexión · B-8 importación
   216	asistida y exportación · B-9 tablero y avisos · B-10 privacidad y retención. B-1 y B-2 en serie; el resto en
   217	paralelo, B-7 con su propio plan.
   218	
   219	## 9. Preguntas para César
   220	
   221	1. ~~¿Quién redactó la especificación y el «prompt maestro» del inventario?~~ Resuelta: César, por su cuenta.
   222	2. **[C?]** ¿Clases de bien de la primera versión? Propuesta: mobiliario, equipo, vehículo y maquinaria.
   223	3. **[C?]** ¿Baja formal con autorización y acto administrativo desde la primera versión (propuesta)?
   224	4. **[C?]** ¿Contabilidad: campos informativos y exportables en v1 (propuesta) o depreciación desde el inicio?
   225	5. **[C?]** ¿Quién aprueba un traslado entre unidades por omisión: el destino o la administración de bienes?
   226	6. **[C?]** ¿El agente de inventario automático de computadores y la lectura de etiquetas con cámara son módulos
   227	   opcionales posteriores (propuesta) o parte del núcleo?
   228	7. **[C?]** ¿Nombre del producto «Bienes», para no confundirlo con el inventario de existencias del núcleo?
   229	8. **[C?]** ¿Se contrata la revisión normativa (Contraloría, contabilidad municipal) antes de construir?
   230	
   231	## 10b. Crítica externa y enmiendas (1-dic)
   232	
   233	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   234	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación.
   235	
   236	| Objeción | Respuesta |
   237	|---|---|
   238	| R-B6/R-B9 traspaso no atómico | **R-B6b**: el traspaso es un solo movimiento con estados `propuesto` → `aceptado` \| `rechazado`. Mientras está `propuesto`, el responsable sigue siendo el anterior, así que nunca hay intervalo sin custodio. Al aceptar, se cierran devolución y entrega en la misma transacción. Rechazar exige motivo, y un traspaso sin respuesta a los 10 días hábiles se escala |
   239	| R-B16 conflictos sin conexión | **R-B16b**: los campos de autoridad (responsable, recinto, situación) solo cambian en línea. Sin conexión solo se registran marcas de revisión, condición observada, fotos y altas provisionales. Si dos marcas difieren en condición, gana la más reciente y la otra queda visible en la conciliación |
   240	| R-B27 enlaces de actas | **R-B27b**: el enlace no es enumerable (≥128 bits) y vale 7 días. Va ligado al destinatario, y abrirlo exige sesión del funcionario o un código enviado a su correo institucional |
   241	| R-B24 fotos | **R-B24b**: al subir una foto se eliminan EXIF y GPS. Se avisa en pantalla que no se fotografíen personas ni documentos, y el administrador puede marcar una foto para borrarla con registro |
   242	| R-B9/R-B11 fuerza probatoria | **R-B11b**: el acta registra identidad (sesión con MFA), cargo vigente del firmante y huella del documento. Se guarda inmutable y verificable por código. Si la baja de ciertos bienes exige firma avanzada, queda para la revisión normativa externa **[C?]** |
   243	| Dependencias abiertas | Aceptada: «inventario genérico» y preset `terreno` pasan a ser requisitos previos explícitos del plan, que no se sella antes |
   244	
   245	## 10. Sala limpia
   246	
   247	Redactada desde una descripción funcional **depurada**
   248	(`~/Dev/reports/personal/muni-producto/funcional-inventario-depurado.md`), de la que otro lector quitó antes las
   249	listas de valores, el formato de código, la forma del libro, los encabezados y firmantes de acta y las listas de
   250	normalización heredadas de la planilla municipal. Quien redactó no abrió el repositorio municipal, la
   251	especificación de la bóveda ni las planillas. **Son diseño nuevo, inexistente en el sistema leído**: responsable
   252	como persona, actas de devolución y firma, flujo de traslados, baja formal y disposición, campañas, conciliación,
   253	sobrantes, acta de toma de inventario, operación sin conexión completa, generación de etiquetas, importación
   254	asistida, clases de bien configurables, «mis bienes», avisos y todos los estados de 5.2.

exec
/bin/bash -lc 'nl -ba docs/superpowers/specs/2026-12-01-muni-producto-credenciales-qr-design.md' in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
 succeeded in 0ms:
     1	# Producto para municipalidades — Credenciales verificables por QR
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. T1–T3 autorizadas para **diseñarse**
     6	  en la UI Hefesto y mostrarse a César antes de `main`. Las propuestas [A] quedan como decisión; las [C?] de
     7	  detalle que no contestó expresamente se resuelven con la opción propuesta y se le muestran con el diseño.
     8	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md` (tenant, perfil de institución, ciclo de vida).
     9	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    10	- Tamaño estimado sobre el núcleo: S–M (el inventario lo da como S; las reglas R-C3, R-C9 y R-C14 lo acercan a M).
    11	
    12	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    13	
    14	## 0. Hallazgos que cambian el encargo
    15	
    16	1. **El valor del producto no es imprimir una tarjeta, es responder «¿esta persona está habilitada hoy?»** a un
    17	   tercero sin cuenta. Todo el diseño parte de la página de verificación.
    18	2. **Generalizar el titular es lo que lo vuelve producto**: funcionarios es un caso; inspectores, fiscalizadores,
    19	   comerciantes con permiso, voluntarios y contratistas son el mercado. Se especifica **tipo de credencial**
    20	   configurable desde el día uno.
    21	3. **La autenticidad «porque la página lo dice» es débil**: si el servicio cae no se verifica nada y un sitio
    22	   falso puede imitarla. Se especifica credencial firmada, verificable sin conexión [A], con la consulta en línea
    23	   como fuente del estado al día.
    24	4. **La credencial debe ser una fotografía fija de lo emitido**: lo impreso y lo verificado no pueden divergir.
    25	5. **Mostrar rostro y nombre de una credencial revocada es un problema de datos personales**, no un detalle.
    26	
    27	## 1. Intención
    28	
    29	Que cualquier persona pueda comprobar en segundos, sin cuenta ni aplicación, que quien se presenta en nombre de
    30	una municipalidad está habilitado hoy para lo que dice; y que la institución pueda dejar sin efecto una credencial
    31	al instante, con rastro de quién y por qué.
    32	
    33	## 2. Objetivos, no-objetivos y anti-objetivos
    34	
    35	- **O1** Verificación pública en menos de 2 s en un teléfono de gama baja con red móvil, accesible (WCAG 2.2 AA).
    36	- **O2** Tipos de credencial configurables: campos, qué se muestra al público, vigencia, causales, plantilla.
    37	- **O3** Emisión con reglas (persona habilitada, foto si el tipo la exige, aprobación opcional).
    38	- **O4** Revocación y suspensión inmediatas, con causal normalizada.
    39	- **O5** Credencial inmutable y firmada; verificable sin conexión; estado al día en línea.
    40	- **O6** Minimización por diseño: el público ve lo mínimo, y menos aún si la credencial no está vigente.
    41	- **O7** El titular participa: ve su credencial, recibe avisos, reporta pérdida.
    42	- **O8** Salida imprimible (tarjeta, frente y reverso) individual y por lote.
    43	- No-objetivos (v1): abrir puertas, registrar asistencia, biometría, billeteras de terceros, integración directa
    44	  con impresoras de tarjetas, valor de firma electrónica avanzada.
    45	- Anti-objetivos: directorio o buscador público de personas; identificadores correlativos; reconocimiento facial;
    46	  cualquier plantilla, tipografía o texto de una municipalidad real en el repositorio.
    47	
    48	## 3. Restricciones
    49	
    50	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    51	  21.855); se diseña preparado para ella: licitud, finalidad, proporcionalidad, plazo de conservación, seguridad,
    52	  derechos del titular. La fotografía del rostro es dato personal; **no** se trata como biométrico porque no se
    53	  extraen plantillas ni se compara automáticamente (regla R-C17 lo impide).
    54	- Decreto N°1/2015 SEGPRES: la página de verificación y el formulario público cumplen WCAG 2.2 AA.
    55	- Ley 19.799: la firma de la credencial es firma electrónica **simple** de la institución; no se promete valor de
    56	  firma avanzada [A]. **[C?]** si se quiere certificador acreditado.
    57	- Tres capas de la casa: verificación y solicitud = cara pública; emisión y gestión = panel tras VPN o túnel.
    58	
    59	## 4. Enfoques
    60	
    61	| | A · Estado solo en línea | B · Credencial firmada + estado en línea | C · Estándar de credenciales verificables (W3C VC) |
    62	|---|---|---|---|
    63	| Sin conexión | No verifica | Verifica autenticidad y datos; el estado queda «sin confirmar» | Igual que B |
    64	| Suplantación de la página | Vulnerable | La firma no se puede imitar | Igual que B |
    65	| Esfuerzo | Mínimo | Medio (`hefesto-crypto`, firma Ed25519) | Alto, ecosistema inmaduro en el país |
    66	| Interoperabilidad | Ninguna | Formato propio documentado | Alta en teoría |
    67	
    68	**[A] Se propone B**, con el contenido firmado descrito de forma que migrar a C sea agregar un envoltorio.
    69	
    70	## 5. Diseño
    71	
    72	### 5.1 Conceptos
    73	
    74	- **Titular**: persona natural (v1). Puestos, vehículos y locales quedan como extensión prevista, no construida.
    75	- **Tipo de credencial**: define campos, cuáles son públicos, vigencia, causales, si exige foto, si exige
    76	  aprobación, plantilla y texto «qué acredita».
    77	- **Credencial**: emisión concreta e inmutable de un tipo a un titular.
    78	- **Plantilla**: diseño de frente y reverso, por tipo y opcionalmente por unidad.
    79	- **Verificación**: consulta pública de una credencial.
    80	
    81	### 5.2 Estados
    82	
    83	- Titular: `pendiente` → `habilitado` → `inhabilitado`. Inhabilitar **suspende** sus credenciales vigentes.
    84	- Solicitud (si el tipo pide aprobación): `enviada` → `aprobada` | `rechazada` (con motivo).
    85	- Credencial: `vigente` → `suspendida` ⇄ `vigente`; `vigente`|`suspendida` → `revocada` (definitivo);
    86	  `vigente` → `vencida` (por fecha); `vigente` → `reemplazada` (por reemisión). Precedencia al mostrar:
    87	  revocada > reemplazada > suspendida > vencida > vigente.
    88	
    89	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
    90	
    91	| # | Regla |
    92	|---|---|
    93	| R-C1 | Un titular tiene a lo más una credencial vigente o suspendida **por tipo**; se garantiza también ante emisiones simultáneas |
    94	| R-C2 | No se emite a un titular que no esté `habilitado`, ni sin foto si el tipo la exige |
    95	| R-C3 | Al emitir se guarda una copia inmutable de los datos mostrados y de la plantilla usada; cambios posteriores de la ficha o del diseño no alteran credenciales ya emitidas |
    96	| R-C4 | Reemitir deja la anterior como `reemplazada`, no como revocada; el verificador ve «reemplazada por una más reciente» |
    97	| R-C5 | Revocar y suspender exigen causal de una lista por tipo (pérdida, robo, término de funciones, sanción, error de datos, otra con texto); la causal **nunca** se muestra al público |
    98	| R-C6 | Revocada es definitivo; suspendida se levanta con registro de quién y por qué |
    99	| R-C7 | La vigencia viene del tipo: plazo desde la emisión, fecha fija (temporada) o sin vencimiento; se puede acotar al emitir, nunca ampliar más allá del tipo |
   100	| R-C8 | El identificador público tiene al menos 128 bits de aleatoriedad, no es correlativo y solo resuelve bajo el dominio del municipio |
   101	| R-C9 | El QR contiene el enlace de verificación y un contenido firmado (institución, tipo, campos públicos, emisión, vencimiento) con la llave de la institución; la página permite comprobar la firma sin conexión una vez cargada |
   102	| R-C10 | Con credencial `vigente` el público ve: institución, tipo y qué acredita, campos públicos del tipo, foto si el tipo la publica, vencimiento, y fecha y hora de la consulta |
   103	| R-C11 | Con credencial no vigente el público ve **solo** el estado, la institución, el tipo y qué hacer; sin foto, sin nombre, sin causal |
   104	| R-C12 | Un identificador inexistente y uno de otro municipio responden lo mismo: «no encontrado» |
   105	| R-C13 | Eliminar un titular no borra el historial de credenciales: se suprimen sus datos personales y sus credenciales quedan como `revocada` con datos suprimidos; el QR impreso responde «no vigente», nunca «no encontrado» |
   106	| R-C14 | Cada verificación queda registrada sin datos del verificador más allá de fecha, hora y un resumen no reversible del origen de red, con retención corta (propuesta: 90 días [C?]) |
   107	| R-C15 | Los topes de frecuencia son independientes por cara pública (verificar, solicitar, reportar pérdida) |
   108	| R-C16 | El titular puede reportar pérdida desde su enlace personal; el efecto es **suspensión** inmediata y aviso al operador, que confirma la revocación |
   109	| R-C17 | La foto se usa solo como imagen; ningún proceso extrae rasgos ni la compara automáticamente |
   110	| R-C18 | Fotos y fondos: solo mapa de bits, tamaño y dimensiones acotados, reprocesados en el servidor, guardados en privado y servidos de forma que no puedan ejecutarse |
   111	| R-C19 | Fotos de solicitudes no aprobadas se suprimen a los 30 días; si el plazo está mal configurado, la tarea falla de forma visible y no borra nada |
   112	| R-C20 | Avisos al titular: emisión, suspensión, revocación y vencimiento próximo (30 y 7 días); avisos al operador: solicitudes pendientes y pérdidas reportadas |
   113	| R-C21 | Toda emisión, cambio de estado, cambio de plantilla y lectura de datos no públicos queda en bitácora con autor |
   114	
   115	### 5.4 Roles y permisos
   116	
   117	Permisos independientes, aplicados en el servidor: ver titulares · crear y editar titulares · aprobar solicitudes ·
   118	emitir · suspender · revocar · diseñar plantillas · configurar tipos · ver bitácora · administrar cuentas. Roles de
   119	fábrica: operador, aprobador, diseñador, administrador de la institución. Emitir y aprobar pueden exigirse a
   120	personas distintas por tipo (cuatro ojos).
   121	
   122	### 5.5 Pantallas
   123	
   124	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   125	entra solo por tokens (paso 0, §5.1).
   126	
   127	Caras públicas (**parada con César por cada una antes de integrar**):
   128	
   129	- **T1 Verificación** — Blade sin sesión ni JS obligatorio; estado en texto e icono además de color; idioma del
   130	  documento declarado; contraste AA con la paleta del cliente; funciona con lector de pantalla y a 320 px.
   131	- **T2 Solicitud del titular** — formulario con etiquetas, errores descritos en texto, sin CAPTCHA visual;
   132	  aviso de privacidad y base de licitud visibles antes de enviar.
   133	- **T3 Mi credencial** — enlace personal del titular: ver, descargar, reportar pérdida.
   134	
   135	Panel (Filament): titulares, solicitudes, credenciales, tipos, plantillas con vista previa que usa el mismo
   136	dibujo que la credencial real, cola de impresión por lote, tablero de vencimientos, bitácora.
   137	
   138	### 5.6 Datos personales (Ley 21.719)
   139	
   140	| Dato | Finalidad | Visible al público | Conservación |
   141	|---|---|---|---|
   142	| Nombre, cargo o rubro, unidad | Identificar ante terceros | Solo si el tipo lo publica y la credencial está vigente | Mientras dure la relación + plazo del tipo |
   143	| Fotografía del rostro | Reconocimiento visual por una persona | Igual | Igual; supresión al eliminar al titular |
   144	| RUT, correo, teléfono | Gestión interna y avisos | Nunca | Cifrados; índice ciego para unicidad |
   145	| Registro de verificaciones | Detectar uso anómalo | Nunca | 90 días [C?] |
   146	
   147	- Base de licitud por tipo, declarada por el municipio (función pública para funcionarios e inspectores;
   148	  ejecución de un permiso para comerciantes; consentimiento para voluntarios) **[C?] validar con abogado**.
   149	- Aviso de privacidad en T1, T2 y T3; canal de derechos del municipio; el producto aporta la fuente ARCOP.
   150	- Registro de tratamiento del módulo completo antes del primer cliente.
   151	
   152	### 5.7 Seguridad
   153	
   154	IDOR entre municipios y entre tipos (pruebas de paso 0) · enumeración (R-C8, R-C12, R-C15) · suplantación de la
   155	página (R-C9, dominio e institución visibles) · subida de archivos (R-C18) · llave de firma por institución,
   156	guardada fuera de la base, con rotación y lista de llaves anteriores para credenciales ya impresas · MFA
   157	obligatoria en el panel, con vía de rescate operada, nunca desactivación · el cliente no decide ninguna URL que el
   158	servidor visite.
   159	
   160	### 5.8 Accesibilidad y rendimiento
   161	
   162	WCAG 2.2 AA en las tres caras públicas, comprobada con pruebas automáticas y recorrido por teclado; T1 con LCP
   163	< 2,5 s en 3G rápida, sin desplazamiento de diseño (imagen de la credencial con dimensiones fijas); `prefers-
   164	reduced-motion`; la credencial tiene alternativa textual completa (no depende de leer la imagen).
   165	
   166	## 6. Datos de ejemplo
   167	
   168	Municipio ficticio de paso 0; tres tipos de ejemplo («funcionario», «inspector», «comerciante con permiso»); 20
   169	titulares inventados con fotos generadas o ilustraciones, nunca fotos de personas reales.
   170	
   171	## 7. Riesgos
   172	
   173	- Publicar rostro y nombre a quien tenga el enlace: acotado por R-C10/R-C11 y por tipo; decisión final del cliente.
   174	- Promesa de valor probatorio: se dice «firma simple de la institución», nada más.
   175	- Reportes de pérdida falsos: por eso suspenden y no revocan (R-C16).
   176	- Impresión física fuera del producto: la cola por lote entrega archivos listos; integrar impresoras es v2.
   177	
   178	## 8. Carriles (cuando se apruebe)
   179	
   180	C-1 tipos y titulares · C-2 emisión, copia inmutable y estados · C-3 firma y QR · C-4 verificación pública (T1) ·
   181	C-5 solicitud y mi credencial (T2, T3) · C-6 plantillas e impresión por lote · C-7 avisos y tablero · C-8 datos
   182	personales (registro, ARCOP, retención). C-1 a C-3 en serie; el resto en paralelo.
   183	
   184	## 9. Preguntas para César
   185	
   186	1. **[C?]** ¿Tipos de titular de la primera versión? Propuesta: funcionario, inspector, comerciante con permiso.
   187	2. **[C?]** ¿Se aprueba que una credencial no vigente no muestre rostro ni nombre (R-C11)?
   188	3. **[C?]** ¿Firma simple de la institución (propuesta) o certificador acreditado?
   189	4. **[C?]** ¿Se registran las verificaciones y por cuánto tiempo (R-C14)?
   190	5. **[C?]** ¿La solicitud pública queda abierta o exige invitación o nómina previa? Propuesta: invitación por
   191	   defecto, abierta solo si el tipo lo activa.
   192	6. **[C?]** ¿Aprobación por una segunda persona por defecto, o solo en los tipos que lo pidan?
   193	7. **[C?]** Tres pantallas públicas nuevas (T1–T3): ¿se diseñan ahora en código para mostrártelas?
   194	
   195	## 10b. Crítica externa y enmiendas (1-dic)
   196	
   197	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   198	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación.
   199	
   200	| Objeción | Respuesta |
   201	|---|---|
   202	| R-C9 confianza en la clave | **R-C9b**: cada isla publica su juego de llaves públicas en una ruta fija de su dominio, con identificador de llave en cada QR. Rotación anual con solapamiento; una llave revocada aparece en la lista de revocación, que el verificador sin conexión descarga al sincronizar. Prueba: una credencial firmada con llave revocada se rechaza en línea y, tras sincronizar, también sin conexión |
   203	| T3 enlace como credencial plena | **R-C16b**: el enlace solo muestra la credencial. Descargarla exige además un código enviado al contacto registrado, y suspenderla exige eso más confirmación. El enlace vence a los 12 meses o al reemplazar la credencial, y la persona puede revocarlo |
   204	| R-C10 publicación configurable | **R-C10b**: lo mínimo publicable es estado, tipo, vigencia e institución. El nombre aparece abreviado por omisión, y ampliar exige que el administrador registre la base de licitud. RUT, domicilio y fecha de nacimiento **no son publicables** nunca, y el esquema del tipo lo impide |
   205	| R-C14 reidentificación | **R-C14b**: el origen de red se guarda truncado (/24 en IPv4, /48 en IPv6), con hora redondeada a 15 minutos y sin agente de usuario. Se borra a los 30 días (antes 90) y solo se conserva el conteo diario por credencial |
   206	| Dependencia de paso 0 | Aceptada: el plan se sella después de P0-9 y P0-10 |
   207	
   208	## 10. Sala limpia
   209	
   210	Redactada desde una descripción funcional sin implementación
   211	(`~/Dev/reports/personal/muni-producto/funcional-credenciales-qr.md`), la norma pública y la práctica general de
   212	credenciales verificables. Quien redactó no abrió el repositorio municipal. Las reglas R-C3, R-C4, R-C9, R-C11,
   213	R-C13, R-C14 y R-C16, los tipos de credencial, la suspensión, las causales y el papel del titular **no existen en
   214	el sistema leído**: son diseño nuevo. No se usó ningún nombre, texto, plantilla, tipografía ni dato municipal.

exec
/bin/bash -lc 'nl -ba docs/superpowers/specs/2026-12-01-muni-producto-atencion-vecino-design.md' in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
 succeeded in 0ms:
     1	# Producto para municipalidades — Atención al vecino (mesa de entrada ciudadana)
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. T1–T5 autorizadas para **diseñarse**
     6	  en la UI Hefesto y mostrarse a César antes de `main`. Las propuestas [A] quedan como decisión; las [C?] de
     7	  detalle que no contestó expresamente se resuelven con la opción propuesta y se le muestran con el diseño.
     8	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md`; piezas comunes (personas con PII cifrada,
     9	  máquinas de estado); módulo de cumplimiento (derechos del titular, registro de tratamiento).
    10	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    11	- Tamaño estimado sobre el núcleo: M–L (el inventario lo da como M; plazos, conversación con el vecino y
    12	  configuración por institución lo empujan hacia L).
    13	
    14	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    15	
    16	## 0. Hallazgos que cambian el encargo
    17	
    18	1. **Lo que vende este producto es el plazo.** Una mesa de entrada sin fecha comprometida, semáforo ni
    19	   escalamiento es un buzón con historial. El producto se diseña alrededor del **compromiso de respuesta**: cada
    20	   caso tiene un vencimiento calculado, visible para el vecino y para la jefatura.
    21	2. **Hay tres regímenes con plazo distinto que no se pueden mezclar**: atención general (plazo que fija cada
    22	   municipio), solicitud de acceso a información pública (Ley 20.285: plazo legal propio y canal propio) y
    23	   derechos sobre datos personales (Ley 21.719). El producto **reconoce** los dos últimos y los encamina; no
    24	   pretende reemplazar el portal de transparencia [A].
    25	3. **El vecino no puede quedar mudo.** Sin conversación de vuelta no se puede pedir un antecedente faltante, y el
    26	   caso se cierra mal o no se cierra. Se especifica conversación bidireccional por el enlace del caso.
    27	4. **La denuncia necesita reserva de identidad** desde la primera versión; tratarla como un reclamo más expone al
    28	   denunciante ante la unidad denunciada.
    29	5. **Todo lo organizativo es configuración del municipio**: niveles del organigrama, roles, tipos y materias,
    30	   plazos, formato de folio, textos. Nada de eso va en el código.
    31	
    32	## 1. Intención
    33	
    34	Que ningún caso planteado por un vecino se pierda, que el vecino sepa siempre en qué va y cuándo le responden, y
    35	que la municipalidad pueda demostrar qué hizo, en cuánto tiempo y quién tocó qué dato.
    36	
    37	## 2. Objetivos, no-objetivos y anti-objetivos
    38	
    39	- **O1** Ingreso sin cuenta en menos de 3 minutos desde un teléfono, accesible (WCAG 2.2 AA).
    40	- **O2** Todo caso tiene responsable, plazo y vencimiento desde que se clasifica.
    41	- **O3** Derivación a una o varias unidades, cada una con su parte, su plazo y su hilo.
    42	- **O4** Semáforo, recordatorios y escalamiento automáticos.
    43	- **O5** Conversación con el vecino y avisos por el canal que eligió.
    44	- **O6** Una respuesta oficial única, con documento formal verificable.
    45	- **O7** Reapertura con trazabilidad y encuesta de satisfacción al cierre.
    46	- **O8** Indicadores de cumplimiento de plazo y tiempos por etapa.
    47	- **O9** Configuración completa por institución, sin tocar código.
    48	- **O10** Privacidad completa: minimización, reserva de identidad, retención automática, derechos del titular.
    49	- No-objetivos (v1): asistente por mensajería instantánea, aplicación móvil nativa, clasificación con IA, portal
    50	  con identidad digital del Estado, integración con central telefónica, rutas de terreno.
    51	- Anti-objetivos: búsqueda pública por RUT o folio; mostrar al vecino la gestión interna; cualquier organigrama,
    52	  catálogo, formato de folio o texto de una municipalidad real como valor de fábrica.
    53	
    54	## 3. Restricciones
    55	
    56	- Ley 18.695 (funciones municipales) como marco de la atención; Ley 19.880 como referencia de procedimiento y
    57	  cómputo en días hábiles administrativos [A: plazos configurables con ese cómputo por omisión; **[C?]** validar
    58	  con abogado si algún tipo queda sujeto a plazo legal].
    59	- Ley 20.285: las solicitudes de acceso a información tienen régimen propio; el producto las detecta y deriva.
    60	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    61	  21.855); se diseña preparado para ella. Decreto N°1/2015 SEGPRES (accesibilidad); Ley 19.799 (firma
    62	  electrónica **simple** de la institución en el documento de respuesta) [A].
    63	- Tres capas: ingreso y seguimiento = cara pública; gestión = panel tras VPN o túnel; uso en terreno por PWA.
    64	
    65	## 4. Enfoques
    66	
    67	| | A · Buzón con derivación | B · Gestión de casos con compromiso de respuesta | C · Plataforma omnicanal con IA |
    68	|---|---|---|---|
    69	| Plazos y escalamiento | No | Sí, configurables | Sí |
    70	| Conversación con el vecino | No | Por el enlace del caso y correo | Todos los canales |
    71	| Esfuerzo | M | M–L | L+ |
    72	| Riesgo | Producto indiferenciado | Acotado | Dependencia de proveedores y datos fuera del país |
    73	
    74	**[A] Se propone B**, con los canales definidos como adaptadores para que C sea agregar adaptadores, no rehacer.
    75	
    76	## 5. Diseño
    77	
    78	### 5.1 Conceptos
    79	
    80	- **Caso**: lo que plantea el vecino. Tiene **tipo** (naturaleza: consulta, solicitud, reclamo, sugerencia,
    81	  reconocimiento, denuncia — catálogo editable) y **materia** (tema: árbol configurable con unidad sugerida y plazo).
    82	- **Asignación**: la parte del caso que corresponde a una unidad, con responsable, plazo y hilo propios.
    83	- **Mesa de entrada**: la función que recibe, clasifica, deriva y responde. Es un **permiso**, no un cargo fijo.
    84	- **Estructura orgánica**: árbol de unidades de profundidad libre, con vocabulario del perfil de institución.
    85	- **Calendario**: días hábiles, feriados nacionales y locales, horario de atención.
    86	
    87	### 5.2 Estados
    88	
    89	- Caso: `ingresado` → `en gestión` ⇄ `esperando al vecino` → `respondido` → `cerrado`; `respondido` →
    90	  `reabierto` → `en gestión`; `ingresado`|`en gestión` → `no admitido` (con fundamento) o `anulado` (error de
    91	  ingreso). El vecino ve estos estados con nombres llanos; nunca ve los de las asignaciones.
    92	- Asignación: `pendiente` → `en trabajo` → `informada` | `no corresponde` | `detenida` (con causa y fecha de
    93	  revisión obligatoria).
    94	- Mientras el caso espera al vecino, el reloj se detiene; sin respuesta en el plazo configurado, se responde con
    95	  lo disponible y se deja constancia.
    96	
    97	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
    98	
    99	| # | Regla |
   100	|---|---|
   101	| R-A1 | Todo caso clasificado tiene vencimiento calculado con el calendario de la institución; cambiar la materia lo recalcula y deja registro |
   102	| R-A2 | Cada asignación tiene su propio vencimiento, anterior al del caso |
   103	| R-A3 | Semáforo por caso y por asignación (en plazo, por vencer, vencido) expresado con texto e icono además de color |
   104	| R-A4 | Recordatorio al responsable antes del vencimiento y escalamiento a su jefatura al vencer; umbrales configurables |
   105	| R-A5 | Una asignación `detenida` exige causa y fecha de revisión; al llegar la fecha vuelve a la bandeja con aviso |
   106	| R-A6 | Una unidad ve solo sus asignaciones y su hilo; no ve los hilos de otras unidades del mismo caso |
   107	| R-A7 | Solo quien tiene la función de mesa de entrada emite la respuesta oficial; es obligatoria para pasar a `respondido` |
   108	| R-A8 | La respuesta puede emitirse sin que todas las unidades hayan informado, con constancia de cuáles faltaron |
   109	| R-A9 | El vecino puede pedir reapertura dentro de un plazo configurable, con motivo; la mesa de entrada la acepta o la rechaza con fundamento; una reapertura aceptada abre un nuevo plazo |
   110	| R-A10 | El caso pasa a `cerrado` al vencer el plazo de reapertura o al confirmar el vecino; desde ahí es inmutable |
   111	| R-A11 | El enlace personal del caso es la única credencial del vecino: no adivinable (≥128 bits), solo válido en el dominio del municipio; el folio solo no abre nada |
   112	| R-A12 | Recuperar un enlace perdido: el vecino indica folio y el contacto que registró; el enlace se envía solo a ese contacto y la respuesta en pantalla es idéntica exista o no |
   113	| R-A13 | El formulario público nunca modifica los datos de contacto de una persona ya registrada |
   114	| R-A14 | Reenviar el mismo ingreso no crea un caso duplicado |
   115	| R-A15 | Al ingresar, el sistema advierte casos abiertos similares en la misma ubicación; la mesa de entrada puede vincularlos y responderlos juntos |
   116	| R-A16 | Denuncia con identidad reservada: la identidad queda visible solo para quien tiene ese permiso; las unidades ven el caso sin identidad ni contacto; ningún documento ni exportación la incluye |
   117	| R-A17 | Un ingreso que es solicitud de acceso a información pública o ejercicio de derechos sobre datos se marca como tal, se informa al vecino del canal y plazo propios y se deriva a esa función; no corre por el flujo general |
   118	| R-A18 | El vecino elige canal de avisos (correo o SMS en v1) y lo que consiente recibir; el consentimiento queda registrado con fecha y es revocable desde el enlace |
   119	| R-A19 | Avisos al vecino: ingreso, derivación, pedido de antecedentes, respuesta, resultado de reapertura. Sin canal registrado, el folio y el enlace se muestran en pantalla y en un comprobante descargable |
   120	| R-A20 | El vecino responde y aporta antecedentes desde su enlace; sus mensajes los ve la mesa de entrada, que decide qué pasa a cada unidad |
   121	| R-A21 | El documento de respuesta lleva folio, institución, respuesta, evidencia seleccionada y código de verificación; se firma con la llave de la institución y se verifica en una página pública |
   122	| R-A22 | Solo se entrega al vecino la evidencia marcada para la respuesta, y solo cuando el caso está respondido |
   123	| R-A23 | Adjuntos: tipos y tamaños acotados, sin metadatos, revisados por antivirus; si no se pueden revisar, se rechazan |
   124	| R-A24 | La ubicación fijada por una persona prevalece sobre la calculada; la calculada se muestra como aproximada |
   125	| R-A25 | El mapa interno nunca muestra identidad; tiene tabla equivalente accesible |
   126	| R-A26 | Anular un caso exige motivo y lo hace una persona; restaurarlo, otra distinta |
   127	| R-A27 | Folio legible, único y sin saltos por institución, con formato configurable y sin tope de volumen |
   128	| R-A28 | Encuesta breve al cierre, opcional y sin identidad en los reportes |
   129	| R-A29 | Cada lectura de datos personales de un vecino y cada exportación quedan registradas con autor |
   130	| R-A30 | Retención automática: al vencer el plazo configurado por tipo, los datos personales del caso se suprimen y queda el caso estadístico; la bitácora tiene plazo propio y no conserva datos personales en claro |
   131	| R-A31 | Registrar un caso por teléfono o en persona informa el aviso de privacidad y deja constancia de ello |
   132	
   133	### 5.4 Roles y permisos
   134	
   135	Permisos independientes, aplicados en el servidor: recibir y registrar · clasificar y derivar · responder
   136	oficialmente · trabajar asignaciones de la propia unidad · ver identidad reservada · ver indicadores (propios o
   137	globales) · anular · restaurar · configurar · ver bitácora · administrar cuentas. Roles de fábrica editables: mesa
   138	de entrada, responsable de unidad, jefatura, dirección, administrador de la institución. El alcance por unidad
   139	sigue el árbol orgánico. Ausencias y reemplazos: una asignación a una persona ausente pasa a su reemplazo.
   140	
   141	### 5.5 Pantallas
   142	
   143	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   144	entra solo por tokens (paso 0, §5.1).
   145	
   146	Caras públicas (**parada con César por cada una antes de integrar**):
   147	
   148	- **T1 Ingresar un caso** — pasos cortos, sin cuenta, mapa opcional con alternativa de texto, sin CAPTCHA visual.
   149	- **T2 Mi caso** — estado, vencimiento, conversación, reapertura, descarga de la respuesta, preferencias de aviso.
   150	- **T3 Recuperar mi enlace** · **T4 Verificar un documento** · **T5 Encuesta**.
   151	
   152	Panel (Filament): bandejas por semáforo, ficha del caso con línea de tiempo, asignaciones e hilos, mapa con tabla
   153	equivalente, respuesta con vista previa, indicadores, configuración (estructura, materias y plazos, calendario,
   154	plantillas de respuesta, textos), bitácora. Terreno (PWA): mis asignaciones, evidencia con foto, sin conexión.
   155	
   156	### 5.6 Indicadores
   157	
   158	Cumplimiento de plazo (caso y asignación) · tiempos por etapa (hasta clasificar, hasta primera respuesta de unidad,
   159	hasta respuesta oficial) en mediana y percentil 90 · casos vencidos por unidad · reaperturas · satisfacción ·
   160	materias más frecuentes · concentración territorial. La responsabilidad se mide por asignación, no por caso.
   161	Informe periódico descargable con la identidad del municipio. Datos abiertos anonimizados: **[C?]**.
   162	
   163	### 5.7 Datos personales (Ley 21.719)
   164	
   165	| Dato | Finalidad | Tratamiento |
   166	|---|---|---|
   167	| RUT y nombre | Identificar al solicitante y responderle | Cifrados; índice ciego para unicidad |
   168	| Contacto | Avisos y respuesta | Cifrado; uso sujeto a lo consentido (R-A18) |
   169	| Descripción libre y adjuntos | Atender el caso | Cifrados; pueden contener datos sensibles o de terceros |
   170	| Ubicación del problema | Atender y analizar territorio | Puede ser el domicilio: nunca junto a la identidad en mapas ni reportes |
   171	| Identidad de un denunciante | Dar curso a la denuncia | Reservada (R-A16) |
   172	| Origen de red | Topes de uso y trazabilidad | Resumen no reversible, retención corta |
   173	
   174	- Bases de licitud propuestas [A, **[C?]** validar con abogado]: función legal del municipio para atender el caso;
   175	  consentimiento para avisos por canales opcionales y encuesta.
   176	- Geocodificación: el servicio lo elige y contrata cada municipio; solo sale el texto de la dirección del
   177	  problema; si el proveedor está fuera del país, queda declarado como transferencia internacional. Sin proveedor,
   178	  el producto funciona con punto en el mapa o dirección sin coordenadas.
   179	- Derechos del titular por la pieza de cumplimiento, también por vía digital con verificación de identidad.
   180	- Registro de tratamiento y lista de encargados completos antes del primer cliente.
   181	
   182	### 5.8 Seguridad
   183	
   184	IDOR entre municipios, entre unidades y entre vecinos (pruebas por recurso) · enumeración de enlaces y folios
   185	(R-A11, R-A12) · secuestro de avisos (R-A13) · subida de archivos (R-A23) · SSRF: el cliente nunca decide a qué
   186	servicio se conecta el servidor; los proveedores se configuran por institución desde una lista cerrada · topes de
   187	uso por cara pública · trampa silenciosa contra envíos automatizados · MFA obligatoria en el panel · inyección en
   188	documentos generados (el texto del vecino se escapa siempre).
   189	
   190	### 5.9 Accesibilidad y rendimiento
   191	
   192	WCAG 2.2 AA en T1–T5 con pruebas automáticas, teclado completo y lector de pantalla; modo claro y oscuro; área
   193	táctil de 44 px en terreno; `prefers-reduced-motion`; LCP < 2,5 s e INP < 200 ms en T1 y T2 con red móvil; el mapa
   194	se carga solo si el vecino lo pide y tiene dimensiones reservadas.
   195	
   196	## 6. Datos de ejemplo
   197	
   198	Municipio ficticio de paso 0, con estructura orgánica inventada, 12 materias de ejemplo con plazos ilustrativos,
   199	calendario con feriados nacionales, y 60 casos sintéticos repartidos en todos los estados.
   200	
   201	## 7. Riesgos
   202	
   203	- Prometer plazos que la norma no fija: los plazos son del municipio; el producto solo los calcula y los muestra.
   204	- Confundirse con el portal de transparencia: R-A17 lo evita.
   205	- Reserva de identidad mal aplicada: prueba dedicada por cada salida (pantalla, documento, exportación, correo).
   206	- SMS con costo por mensaje: módulo opcional con tope por institución.
   207	- Volumen de configuración: se entrega una configuración inicial sensata para no partir de cero.
   208	
   209	## 8. Carriles (cuando se apruebe)
   210	
   211	A-1 estructura orgánica, calendario y materias · A-2 caso, asignaciones y estados · A-3 plazos, semáforo y
   212	escalamiento · A-4 cara pública T1–T3 · A-5 conversación y avisos · A-6 respuesta, documento firmado y T4 · A-7
   213	reapertura y encuesta · A-8 indicadores e informe · A-9 privacidad (reserva, retención, registro de lecturas) ·
   214	A-10 terreno. A-1 a A-3 en serie; el resto en paralelo.
   215	
   216	## 9. Preguntas para César
   217	
   218	1. **[C?]** ¿Plazos configurables por municipio con cómputo en días hábiles (propuesta), sin anclarlos a una norma?
   219	2. **[C?]** ¿Denuncia con identidad reservada en la primera versión (propuesta) o también anónima?
   220	3. **[C?]** ¿El vecino sigue sin cuenta, con el enlace como credencial (propuesta), y el portal con identidad
   221	   digital queda para después?
   222	4. **[C?]** ¿Canales de la primera versión: web, registro por funcionario, correo y SMS? ¿Mensajería instantánea
   223	   en una versión posterior?
   224	5. **[C?]** ¿Firma simple de la institución en la respuesta (propuesta) y firma de conformidad del vecino fuera
   225	   de la primera versión?
   226	6. **[C?]** ¿Se publican datos abiertos anonimizados?
   227	7. **[C?]** Cinco pantallas públicas nuevas (T1–T5): ¿se diseñan ahora en código para mostrártelas?
   228	8. **[C?]** ¿Los derechos sobre datos personales van en la pieza transversal de cumplimiento (propuesta) y no
   229	   dentro de este producto?
   230	
   231	## 10b. Crítica externa y enmiendas (1-dic)
   232	
   233	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   234	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación igual que las reglas de 5.x.
   235	
   236	| Objeción | Respuesta |
   237	|---|---|
   238	| R-A12 no prueba posesión del contacto | **Rebatida en parte**: el enlace solo llega al contacto registrado, y recibirlo es la prueba de posesión. Se agrega **R-A12b**: el enlace recuperado nunca se muestra en pantalla; emitir uno nuevo revoca el anterior; el tope es de 3 solicitudes por folio y día, y 10 por origen y hora |
   239	| R-A21 firma ambigua | **R-A21b**: firma la institución con su llave del producto (firma electrónica simple, Ley 19.799), y el documento nombra al funcionario que aprobó la respuesta. La llave se custodia por isla y se rota al menos cada año; la página de verificación acepta las llaves vigentes y las retiradas con fecha, y rechaza las revocadas. Si un trámite exige firma avanzada, queda como integración aparte **[C?]** |
   240	| R-A27 folio sin saltos no probable | **R-A27 enmendada**: único y correlativo **por año**, asignado al confirmar el ingreso dentro de la misma transacción (secuencia por institución con bloqueo). Si la transacción se revierte no se consume número. Prueba: 50 ingresos concurrentes producen 50 folios consecutivos sin repetidos |
   241	| R-A30 supresión no demostrable | **R-A30b**: la supresión abarca datos del caso, adjuntos, PDFs, copia de avisos enviados, coordenadas y enlaces (que quedan revocados). Los respaldos caducan por rotación en un plazo máximo declarado en el registro de tratamiento. Cada supresión deja un acta sin datos personales. Prueba: tras suprimir, ninguna tabla, bucket ni índice de búsqueda devuelve el RUT ni el correo |
   242	| §5.9 accesibilidad incompleta | **§5.9 ampliado**: reflujo a 320 px y zoom al 400 % sin pérdida; prueba con lector de pantalla del flujo completo (ingreso, conversación, recuperación y encuesta); el mapa de T1 es opcional y la dirección escrita basta |
   243	
   244	## 10. Sala limpia
   245	
   246	Redactada desde una descripción funcional sin implementación
   247	(`~/Dev/reports/personal/muni-producto/funcional-atencion-vecinos.md`), la norma pública y la práctica general de
   248	gestión de casos ciudadanos. Quien redactó no abrió el repositorio municipal. **Son diseño nuevo, inexistente en
   249	el sistema leído**: plazos, calendario, semáforo, recordatorios y escalamiento; materias; asignación a
   250	responsables y reemplazos; conversación con el vecino; reapertura; reserva de identidad; recuperación del enlace;
   251	detección de similares; consentimiento de avisos; encuesta; retención automática; configuración por institución;
   252	estados del caso y de la asignación. No se tomó el organigrama, los roles, la lista de tipos, el formato de folio,
   253	los textos ni ningún documento de la municipalidad de origen.

exec
/bin/bash -lc 'nl -ba docs/superpowers/specs/2026-12-01-muni-producto-inventario-bienes-design.md' in /home/cesar/ai-worktrees/hefesto-scaffold-muni-producto-specs
 succeeded in 0ms:
     1	# Producto para municipalidades — Inventario de bienes con toma de inventario en terreno
     2	
     3	- Fecha: 2026-12-01 · Entidad: **Hefesto** · Base: `origin/develop a62d497a`
     4	- Estado: **aprobada por César el 1-dic** («apruebo todo», transmitido por el coordinador de Hefesto). Sin plan
     5	  sellado ni código: la construcción espera la revisión normativa externa. La PWA de terreno queda autorizada
     6	  para **diseñarse** en la UI Hefesto y mostrarse a César antes de `main`.
     7	- **Procedencia resuelta (César, 1-dic, vía coordinador de Hefesto):** la especificación y el «prompt maestro»
     8	  del inventario que están en la bóveda los redactó César **por su cuenta, fuera del encargo municipal**. Por eso
     9	  pueden usarse como fuente de esta sala limpia. La autorización cubre **solo esos dos documentos**: nunca el
    10	  código, las planillas, el brief del repo de origen ni datos municipales. Esta versión de la spec todavía no los
    11	  incorpora; se incorporan en una revisión posterior, citando cada aporte.
    12	- Depende de: `2026-12-01-muni-producto-paso0-aislamiento-design.md`; piezas comunes (personas, máquinas de
    13	  estado, inventario genérico del núcleo §1.0 si llega a existir); preset `terreno` (PWA sin conexión).
    14	- Marcas: **[V]** verificado · **[A]** decisión propuesta por el arquitecto · **[C?]** pregunta para César.
    15	- Tamaño estimado sobre el núcleo: M sin contabilidad; L con depreciación y conciliación.
    16	
    17	> Titularidad (Ley 17.336) y probidad siguen abiertas: **nada se publica ni se ofrece** hasta que César lo resuelva.
    18	
    19	## 0. Hallazgos que cambian el encargo
    20	
    21	1. **Procedencia a aclarar antes de construir** [V]: en la bóveda hay una especificación técnica y un «prompt
    22	   maestro» del inventario municipal (Markdown, sin autor en metadatos, con aspecto de descarga desde un asistente)
    23	   y dos planillas, una de ellas guardada por un funcionario municipal. **No se leyó ninguno para esta spec.** El
    24	   sistema de origen reproduce la planilla en sus listas de valores, en la forma del libro exportado y en listas de
    25	   normalización: esas partes se **quitaron** de la descripción funcional antes de redactar y aquí se rediseñan
    26	   desde la norma pública. Resuelto: la especificación y el «prompt maestro» son de César, fuera del encargo, y
    27	   pueden usarse (ver cabecera). Las planillas siguen vetadas.
    28	2. **El sistema de origen no está en producción ni tiene usuarios** [V]: varias de sus reglas son provisionales.
    29	   Sirve para entender el problema, no como referencia de práctica validada.
    30	3. **El producto es el ciclo de vida con respaldo documental**, no la lista de bienes: alta, cargo, traslado, toma
    31	   de inventario, baja y disposición final, cada paso con su acto, su responsable y su documento. Es lo que una
    32	   municipalidad debe poder mostrar a su unidad de control y a la Contraloría.
    33	4. **La toma de inventario debe terminar en un acta con faltantes y sobrantes.** Marcar una sala sin conciliar ni
    34	   firmar no deja nada exigible.
    35	5. **El responsable es una persona, no un texto**: sin eso no hay cargo, devolución ni cierre al dejar el puesto.
    36	6. **Cuidado con el nombre**: el núcleo ya planea una pieza «inventario» de existencias comerciales (stock). Esto es
    37	   **activo fijo / bienes de uso**: otro dominio. Se propone llamarlo «Bienes» para no confundirlos [A].
    38	
    39	## 1. Intención
    40	
    41	Que una municipalidad sepa en todo momento qué bienes tiene, dónde están, quién responde por cada uno y en qué
    42	condición, y pueda probarlo con documentos firmados y una toma de inventario periódica conciliada.
    43	
    44	## 2. Objetivos, no-objetivos y anti-objetivos
    45	
    46	- **O1** Identificación individual y única de cada bien, con etiqueta generada por el producto.
    47	- **O2** Cargo personal: cada bien tiene un responsable registrado, con actas de entrega y de devolución.
    48	- **O3** Historial inalterable de cada bien.
    49	- **O4** Toma de inventario planificada, en terreno, **sin conexión de verdad**, con conciliación y acta.
    50	- **O5** Baja formal con causal, autorización, acto que la respalda y destino del bien.
    51	- **O6** Traslados con solicitud, aprobación y constancia.
    52	- **O7** Importación asistida desde las planillas que cada municipio ya tiene, sin formato impuesto.
    53	- **O8** Datos contables listos para conciliar (v1 informativos y exportables; cálculo en v2 **[C?]**).
    54	- **O9** Configuración por institución: estructura, clases de bien, catálogos, formato de código, plantillas.
    55	- No-objetivos (v1): depreciación y valor libro calculados, integración con el sistema contable o con el portal de
    56	  compras públicas, mantenciones y seguros, inmuebles e intangibles, radiofrecuencia, agente de inventario
    57	  automático de computadores (módulo opcional posterior **[C?]**).
    58	- Anti-objetivos: listas de valores, formato de código, forma de libro, firmantes de acta o textos tomados de una
    59	  municipalidad real; lectura automática que sobrescriba lo anotado por una persona.
    60	
    61	## 3. Restricciones
    62	
    63	- Marco a verificar con un especialista antes de construir [**[C?]**]: normativa contable del sector municipal
    64	  dictada por la Contraloría General de la República (NICSP-CGR, bienes de uso), DL 1.263, DL 1.939 en lo
    65	  aplicable, Ley 18.695 (unidad de control, administración de bienes), Ley 18.883 (responsabilidad administrativa
    66	  por la custodia). **Las reglas R-B se escribieron desde el principio general; ninguna cita artículo.**
    67	- Ley 19.628 (vigente) y su reforma por la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley
    68	  21.855): el nombre del responsable es dato personal de un funcionario.
    69	- Decreto N°1/2015 SEGPRES: aunque el producto no tiene cara ciudadana, es un sistema del Estado; WCAG 2.2 AA en
    70	  panel y terreno, y documentos PDF etiquetados.
    71	- Sin cara pública: todo tras VPN o túnel; terreno por PWA con MFA.
    72	
    73	## 4. Enfoques
    74	
    75	| | A · Catastro con historial | B · Ciclo de vida documental | C · Gestión patrimonial completa |
    76	|---|---|---|---|
    77	| Cargo, traslado y baja formales | No | Sí | Sí |
    78	| Toma de inventario con acta | No | Sí | Sí |
    79	| Depreciación y conciliación contable | No | Datos listos, sin cálculo | Sí |
    80	| Esfuerzo | S–M | M | L |
    81	
    82	**[A] Se propone B**, con el modelo contable preparado para que C sea agregar cálculo y conectores.
    83	
    84	## 5. Diseño
    85	
    86	### 5.1 Conceptos
    87	
    88	- **Bien**: objeto inventariable con código único. Pertenece a una **clase** (mobiliario, equipo, vehículo,
    89	  maquinaria… catálogo editable) que define sus campos propios y cuáles identificadores son únicos.
    90	- **Lugar**: árbol de sedes, edificios y recintos; cada recinto depende de una unidad de la estructura orgánica.
    91	- **Responsable**: persona registrada que tiene el bien a su cargo. **Custodio de recinto**: quien responde por
    92	  los bienes de uso común de un recinto.
    93	- **Condición** (estado material) y **situación** (en uso, en bodega, en reparación, en préstamo, de baja…): dos
    94	  catálogos independientes, **propios de cada institución**, con un conjunto inicial neutro redactado por Hefesto.
    95	- **Movimiento**: evento inalterable del historial. **Campaña**: toma de inventario planificada sobre un conjunto
    96	  de recintos. **Documento**: acta generada, con su estado de firma.
    97	
    98	### 5.2 Estados
    99	
   100	- Bien: `registrado` → `en servicio` ⇄ `fuera de servicio` → `en proceso de baja` → `dado de baja` →
   101	  `dispuesto` (destino final registrado). `dado de baja` no se revierte: un error se corrige con un acto de
   102	  reversión explícito y autorizado.
   103	- Traslado: `solicitado` → `aprobado` → `recibido` | `rechazado` (con motivo) | `vencido`.
   104	- Baja: `propuesta` → `autorizada` → `ejecutada` | `rechazada`.
   105	- Campaña: `planificada` → `en curso` → `en conciliación` → `cerrada` (inmutable).
   106	- Recinto en campaña: `pendiente` → `en revisión` → `revisado`.
   107	- Marca por bien: `sin revisar` · `presente` · `presente con daño` · `no encontrado` · `encontrado en otro
   108	  recinto` · `sobrante` (está en el recinto y no figuraba ahí) · `sin registro` (no existe en el inventario).
   109	- Acta: `emitida` → `firmada` | `anulada`.
   110	- Etiqueta: `reservada` → `asignada` | `anulada` (nunca se reutiliza).
   111	
   112	### 5.3 Reglas de dominio (son los casos de aceptación del plan)
   113	
   114	| # | Regla |
   115	|---|---|
   116	| R-B1 | El código lo asigna el sistema, es único en la institución y nunca se reutiliza; dos altas simultáneas jamás reciben el mismo; el formato es configurable |
   117	| R-B2 | Los identificadores únicos de cada clase (serie, patente, chasis) se guardan normalizados y no se repiten |
   118	| R-B3 | El producto genera las etiquetas (QR y texto legible) en hojas imprimibles; las reservadas se consumen antes de crear nuevas |
   119	| R-B4 | Todo bien está en un recinto; su unidad es la del recinto; cambiar de recinto solo es posible mediante un traslado |
   120	| R-B5 | Todo bien en servicio tiene responsable o custodio de recinto; el tablero muestra los que no |
   121	| R-B6 | Cambiar de responsable genera acta de entrega al nuevo y de devolución del anterior; el bien no queda sin cargo entre ambas |
   122	| R-B7 | Al registrarse el término de funciones de una persona, sus bienes quedan pendientes de devolución y se avisa a la administración de bienes |
   123	| R-B8 | El acta de entrega agrupa bienes de un único responsable; una selección vacía, sin responsable o mixta se rechaza |
   124	| R-B9 | Las plantillas de acta y sus firmantes se configuran por institución; el producto registra si el acta fue firmada (firma electrónica simple en pantalla o carga del documento firmado) |
   125	| R-B10 | Un traslado dentro de la propia unidad lo ejecuta su encargado; hacia otra unidad requiere aprobación del destino o de la administración de bienes, según configuración; la solicitud tiene plazo y aviso |
   126	| R-B11 | La baja exige causal de un catálogo, antecedentes adjuntos, autorización de un rol distinto de quien la propone y referencia del acto administrativo que la respalda; luego se registra el destino final |
   127	| R-B12 | Nada se borra: un bien dado de baja permanece consultable con todo su historial |
   128	| R-B13 | El historial registra alta, cargo, traslado, verificación, cambio de condición o situación, baja y disposición, con autor, fecha y origen (escritorio, terreno, importación); una corrección es un evento nuevo |
   129	| R-B14 | Una campaña define recintos, responsables de la revisión y plazo; un recinto solo puede estar en una campaña en curso |
   130	| R-B15 | En terreno se puede abrir la aplicación, consultar los recintos asignados, marcar y dar altas **sin conexión**; al reconectar, cada operación se aplica una sola vez |
   131	| R-B16 | Si dos personas marcaron el mismo bien sin conexión, se conservan ambas marcas y la conciliación las muestra como conflicto; ninguna se pierde en silencio |
   132	| R-B17 | Marcar no mueve ni da de baja nada: produce diferencias que se resuelven en la conciliación |
   133	| R-B18 | La conciliación cruza las marcas de toda la campaña: un bien no encontrado en un recinto y sobrante en otro se propone como traslado a regularizar |
   134	| R-B19 | Cerrar la campaña genera el acta de toma de inventario con cobertura, faltantes, sobrantes, daños y regularizaciones; cerrada, es inmutable |
   135	| R-B20 | Lo que quedó sin revisar se informa como no revisado, nunca como faltante |
   136	| R-B21 | La importación acepta la planilla del municipio con un asistente que relaciona sus columnas con los campos; siempre con ensayo previo, todo o nada, informe de errores por fila y sin duplicar al repetirla |
   137	| R-B22 | Las exportaciones nunca contienen fórmulas y neutralizan textos que una hoja de cálculo interpretaría como fórmula; incluyen solo lo que la persona puede ver |
   138	| R-B23 | Una lectura automática (cámara u otra fuente) nunca reemplaza un dato puesto por una persona: completa vacíos o abre una diferencia que decide una persona |
   139	| R-B24 | Evidencia: varias fotos por evento, reducidas en el dispositivo, guardadas en privado; se rechaza lo que no es imagen; adjuntos documentales por bien y por acto |
   140	| R-B25 | Lo que una persona no puede ver se responde igual que lo que no existe |
   141	| R-B26 | El nombre del responsable solo lo ve quien lo necesita para su función; no viaja a terreno salvo que el rol lo requiera |
   142	| R-B27 | Los documentos generados se entregan solo a quien los pidió, con enlace que vence, y se conservan según el plazo de su tipo: las actas firmadas son parte del expediente y **no** se eliminan a corto plazo |
   143	| R-B28 | Datos contables por bien (fecha y valor de adquisición, vida útil, cuenta, orden de compra, proveedor con RUT validado): opcionales, exportables y nunca negativos ni con fecha futura |
   144	| R-B29 | Avisos: traslados pendientes, bajas por autorizar, actas sin firmar, campañas atrasadas, bienes sin responsable |
   145	
   146	### 5.4 Roles y permisos
   147	
   148	Permisos independientes, aplicados en el servidor: ver (todo o la propia unidad) · dar altas · editar · trasladar
   149	· aprobar traslados · proponer baja · autorizar baja · emitir actas · planificar campañas · revisar en terreno ·
   150	conciliar y cerrar campaña · importar · configurar · ver bitácora. Roles de fábrica editables: administración de
   151	bienes, encargado de unidad, revisor de terreno, autorizador, control (solo lectura con indicadores),
   152	administrador de la institución. «Mis bienes»: toda persona con cuenta ve lo que tiene a su cargo y puede
   153	confirmar o reportar una diferencia.
   154	
   155	### 5.5 Pantallas
   156	
   157	Todas las pantallas siguen la línea original de Hefesto con el kit `hefesto-laravel-ui`; la marca del municipio
   158	entra solo por tokens (paso 0, §5.1).
   159	
   160	Sin cara ciudadana. Panel (Filament): bienes con filtros y ficha con línea de tiempo, lugares y estructura,
   161	personas y cargos, traslados, bajas, campañas con avance en vivo y conciliación, actas, importación asistida,
   162	etiquetas, catálogos, tablero. Terreno (PWA, **pantallas nuevas: parada con César**): mis recintos, revisión por
   163	recinto con escáner, alta rápida y por lote, ficha, cola de sincronización visible. Claro y oscuro en ambas.
   164	
   165	### 5.6 Indicadores
   166	
   167	Cobertura de revisión por unidad y antigüedad de la última · faltantes y sobrantes por campaña · bienes sin
   168	responsable · traslados y bajas pendientes · actas sin firmar · distribución por condición y antigüedad.
   169	
   170	### 5.7 Datos personales (Ley 21.719)
   171	
   172	| Dato | Finalidad | Tratamiento |
   173	|---|---|---|
   174	| Nombre, RUT y unidad del responsable | Atribuir la custodia y emitir actas | Cifrados; visibles por función (R-B26); conservados mientras dure el cargo y el plazo del expediente |
   175	| Firma en pantalla | Constancia de entrega y devolución | Ligada al acta; no reutilizable |
   176	| Cuentas y bitácora | Acceso y trazabilidad | MFA obligatoria; bitácora con plazo propio |
   177	| Fotos (pueden captar personas o papeles) | Evidencia | Privadas; aviso al tomar la foto; retención por tipo |
   178	| RUT de proveedor (puede ser persona natural) | Trazabilidad de la compra | Solo en la ficha, por permiso |
   179	
   180	Base de licitud propuesta [A, **[C?]** validar]: función legal de administrar los bienes municipales. El
   181	historial conserva quién hizo cada acción: se define plazo y seudonimización al vencer. Los derechos del titular
   182	van por la pieza transversal de cumplimiento, no dentro de este producto.
   183	
   184	### 5.8 Seguridad
   185	
   186	IDOR entre municipios y entre unidades (R-B25, pruebas por recurso) · operaciones repetidas desde terreno
   187	(idempotencia por operación) · inyección de fórmulas (R-B22) y archivos de importación maliciosos (tipo, tamaño,
   188	filas) · subida de imágenes (R-B24) · MFA también en terreno · datos guardados en el dispositivo cifrados y
   189	borrados al cerrar sesión · límites por cuenta, no por dirección de red.
   190	
   191	### 5.9 Accesibilidad y rendimiento
   192	
   193	WCAG 2.2 AA en panel y terreno: información nunca solo por color, foco visible y no tapado por cabeceras fijas,
   194	menús que retienen el foco y cierran con `Esc`, área táctil de 44 px en terreno, alternativa al escáner (escribir
   195	el código), `prefers-reduced-motion`. Actas en PDF etiquetado y liviano. INP < 200 ms al marcar bienes en un
   196	teléfono de gama media con 500 bienes en el recinto.
   197	
   198	## 6. Datos de ejemplo
   199	
   200	Municipio ficticio de paso 0: 3 sedes, 40 recintos, 600 bienes sintéticos de 5 clases, 25 responsables inventados,
   201	una campaña cerrada con faltantes y sobrantes y una en curso. Catálogos iniciales redactados por Hefesto.
   202	
   203	## 7. Riesgos
   204	
   205	- **Procedencia** (hallazgo 1): la especificación y el «prompt maestro» quedan habilitados; las planillas y el
   206	  brief de arquitectura del repo de origen siguen vetados como fuente.
   207	- Reglas normativas sin verificar: R-B11 y R-B19 dependen de lo que exija la Contraloría; revisar con especialista.
   208	- Sin conexión real con conflictos: es lo más difícil de construir; va en un carril propio con pruebas dedicadas.
   209	- Confusión con el inventario de existencias del núcleo: nombres y prefijos distintos desde el inicio.
   210	- Importación libre: los datos de origen vienen sucios; el asistente debe mostrar el daño antes de guardar.
   211	
   212	## 8. Carriles (cuando se apruebe)
   213	
   214	B-1 estructura, lugares, clases y catálogos · B-2 bien, código, etiquetas e historial · B-3 personas, cargo y
   215	actas · B-4 traslados · B-5 bajas · B-6 campañas y conciliación · B-7 terreno sin conexión · B-8 importación
   216	asistida y exportación · B-9 tablero y avisos · B-10 privacidad y retención. B-1 y B-2 en serie; el resto en
   217	paralelo, B-7 con su propio plan.
   218	
   219	## 9. Preguntas para César
   220	
   221	1. ~~¿Quién redactó la especificación y el «prompt maestro» del inventario?~~ Resuelta: César, por su cuenta.
   222	2. **[C?]** ¿Clases de bien de la primera versión? Propuesta: mobiliario, equipo, vehículo y maquinaria.
   223	3. **[C?]** ¿Baja formal con autorización y acto administrativo desde la primera versión (propuesta)?
   224	4. **[C?]** ¿Contabilidad: campos informativos y exportables en v1 (propuesta) o depreciación desde el inicio?
   225	5. **[C?]** ¿Quién aprueba un traslado entre unidades por omisión: el destino o la administración de bienes?
   226	6. **[C?]** ¿El agente de inventario automático de computadores y la lectura de etiquetas con cámara son módulos
   227	   opcionales posteriores (propuesta) o parte del núcleo?
   228	7. **[C?]** ¿Nombre del producto «Bienes», para no confundirlo con el inventario de existencias del núcleo?
   229	8. **[C?]** ¿Se contrata la revisión normativa (Contraloría, contabilidad municipal) antes de construir?
   230	
   231	## 10b. Crítica externa y enmiendas (1-dic)
   232	
   233	Crítica de Codex en solo lectura (`~/Dev/reports/personal/muni-producto/critica-codex-specs-20261201.md`),
   234	veredicto CON_OBJECIONES. Las enmiendas pasan a ser casos de aceptación.
   235	
   236	| Objeción | Respuesta |
   237	|---|---|
   238	| R-B6/R-B9 traspaso no atómico | **R-B6b**: el traspaso es un solo movimiento con estados `propuesto` → `aceptado` \| `rechazado`. Mientras está `propuesto`, el responsable sigue siendo el anterior, así que nunca hay intervalo sin custodio. Al aceptar, se cierran devolución y entrega en la misma transacción. Rechazar exige motivo, y un traspaso sin respuesta a los 10 días hábiles se escala |
   239	| R-B16 conflictos sin conexión | **R-B16b**: los campos de autoridad (responsable, recinto, situación) solo cambian en línea. Sin conexión solo se registran marcas de revisión, condición observada, fotos y altas provisionales. Si dos marcas difieren en condición, gana la más reciente y la otra queda visible en la conciliación |
   240	| R-B27 enlaces de actas | **R-B27b**: el enlace no es enumerable (≥128 bits) y vale 7 días. Va ligado al destinatario, y abrirlo exige sesión del funcionario o un código enviado a su correo institucional |
   241	| R-B24 fotos | **R-B24b**: al subir una foto se eliminan EXIF y GPS. Se avisa en pantalla que no se fotografíen personas ni documentos, y el administrador puede marcar una foto para borrarla con registro |
   242	| R-B9/R-B11 fuerza probatoria | **R-B11b**: el acta registra identidad (sesión con MFA), cargo vigente del firmante y huella del documento. Se guarda inmutable y verificable por código. Si la baja de ciertos bienes exige firma avanzada, queda para la revisión normativa externa **[C?]** |
   243	| Dependencias abiertas | Aceptada: «inventario genérico» y preset `terreno` pasan a ser requisitos previos explícitos del plan, que no se sella antes |
   244	
   245	## 10. Sala limpia
   246	
   247	Redactada desde una descripción funcional **depurada**
   248	(`~/Dev/reports/personal/muni-producto/funcional-inventario-depurado.md`), de la que otro lector quitó antes las
   249	listas de valores, el formato de código, la forma del libro, los encabezados y firmantes de acta y las listas de
   250	normalización heredadas de la planilla municipal. Quien redactó no abrió el repositorio municipal, la
   251	especificación de la bóveda ni las planillas. **Son diseño nuevo, inexistente en el sistema leído**: responsable
   252	como persona, actas de devolución y firma, flujo de traslados, baja formal y disposición, campañas, conciliación,
   253	sobrantes, acta de toma de inventario, operación sin conexión completa, generación de etiquetas, importación
   254	asistida, clases de bien configurables, «mis bienes», avisos y todos los estados de 5.2.

codex
## SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md

### 1. Huecos de seguridad

1. **Alta.** El aislamiento entre islas todavía no está probado: la sonda de red, archivos, base y Redis queda pendiente y bloquea el cierre del paso 0. La aceptación no define condiciones de fallo, evidencia ni respuesta ante contaminación entre islas. (§0, líneas 42–43; §6, P0-9, línea 154; §7, líneas 160–163).

2. **Alta.** El acceso de soporte exige autorización, MFA y bitácora, pero no define expiración efectiva, revocación, alcance por recurso, terminación de sesiones ni control de accesos de emergencia. (§5.2, líneas 126–127; §6, P0-11, línea 156).

3. **Media.** El emblema se describe como mapa de bits “validado”, sin límites concretos de tamaño, dimensiones, reprocesamiento, almacenamiento privado, descarga segura ni protección contra archivos maliciosos. (§5.1, líneas 101–104).

4. **Media.** La no enumeración de identificadores solo exige responder “no encontrado”; no cubre igualdad de códigos HTTP, tiempos, tamaños de respuesta, cachés, logs ni límites de frecuencia. (§5.2, líneas 124–125; §6, P0-5, línea 150).

5. **Media.** No se especifica una superficie SSRF ni criterios para validar dominios configurables, resolver DNS o impedir redirecciones hacia redes privadas. (§5.1, líneas 101–104; §5.2, líneas 124–125).

### 2. Ley 21.719

1. **Alta.** No existe inventario de datos, base de licitud, minimización, conservación ni derechos para el perfil institucional, contactos, soporte, bitácoras, respaldos y datos operacionales. La spec solo declara obligaciones generales y delega el cumplimiento a otro módulo. (§3, líneas 66–70; §7, líneas 160–163).

2. **Alta.** Los plazos de exportación y supresión siguen abiertos: 30/60 días son solo una opción. La enmienda menciona rotación de respaldos, pero no fija un plazo máximo verificable. (§5.3, líneas 131–134; §11b, línea 208).

3. **Alta.** La ubicación del país de alojamiento está declarada, pero la transferencia internacional, su justificación y sus medidas contractuales quedan para una revisión futura. (§cabecera, líneas 15–17; §8, líneas 171–173).

4. **Media.** No hay criterios de aceptación para acceso, rectificación, supresión, oposición u otros derechos del titular; solo se menciona el módulo transversal de cumplimiento. (§7, líneas 160–163).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige `tenant_id`, scope y tenant fijo, pero la formulación principal de §5.2 no incorpora explícitamente `TenantFijo`; esa aclaración aparece solo en la enmienda posterior. Puede implementarse una ruta sin tenant si se toma únicamente el diseño principal. (§5.2, líneas 120–127; §11b, línea 206).

2. **Media.** El paso 0 afirma que no existe multi-tenencia en `develop`, mientras que las specs de credenciales, atención e inventario dependen de ese aislamiento ya resuelto. La dependencia queda reconocida, pero no hay contrato común verificable para tablas, archivos, colas, cachés, logs y PWA. (§0, líneas 30–35; §5.2, líneas 120–127; specs dependientes, cabeceras).

### 4. Requisitos no probables

1. **Alta.** P0-2 exige probar “cada recurso de cada producto”, pero no existe inventario cerrado de rutas, consultas, exportaciones, métricas, bitácoras, archivos, colas y operaciones de soporte. (§6, P0-2, línea 147; §11b, línea 209).

2. **Media.** P0-6 no define carga tipo, duración, percentiles, límites aceptables ni entorno para declarar conocido el costo de una isla. (§6, P0-6, línea 151).

3. **Media.** P0-7 y P0-8 no identifican el comando, parámetros, entorno, número de islas, comportamiento de rollback ni criterio de “sin trabajo manual”. (§6, P0-7–P0-8, líneas 152–153).

4. **Media.** P0-10 no define qué significa “exportación completa”, qué almacenes deben comprobarse ni cómo se verifica la eliminación de respaldos y copias cifradas. (§6, P0-10, línea 155; §11b, línea 208).

5. **Baja.** P0-11 no define los campos mínimos de la bitácora, su interfaz visible para el municipio ni el plazo de disponibilidad. (§6, P0-11, línea 156).

SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-credenciales-qr-design.md

### 1. Huecos de seguridad

1. **Alta.** La verificación offline descarga llaves públicas y listas de revocación, pero no define la raíz de confianza, autenticación de ese conjunto, protección contra sustitución, versionado ni comportamiento ante datos obsoletos. Un sitio falso podría publicar otra llave. (§5.3, R-C9, líneas 100–101; §10b, R-C9b, línea 202).

2. **Alta.** No se define protección contra clonación o reutilización de un QR válido: el contenido firmado no incluye explícitamente el identificador público ni un mecanismo de detección de duplicados, replay o copia física. (§5.3, R-C8–R-C9, líneas 100–101).

3. **Alta.** Las fotos y fondos solo se restringen a mapa de bits y dimensiones “acotadas”; faltan valores, límites de memoria, protección contra bombas de descompresión, cuotas, eliminación de metadatos y controles de descarga. (§5.3, R-C18, línea 110).

4. **Media.** “Topes de frecuencia” no define límites, claves, respuestas ante bloqueo ni protección específica para ataques distribuidos contra verificación, solicitudes y reportes de pérdida. (§5.3, R-C15, línea 107; §5.7, líneas 154–158).

5. **Media.** La prevención de SSRF solo dice que el cliente no decide la URL; no especifica allowlist técnica, bloqueo de IP privadas, validación de DNS, redirecciones ni egress. (§5.7, líneas 154–158).

6. **Media.** La verificación pública puede revelar nombre y rostro a cualquier persona que posea el identificador; no hay control adicional, expiración del enlace público ni protección contra cachés, indexación o referers. (§5.3, R-C8, R-C10–R-C11, líneas 100–104).

### 2. Ley 21.719

1. **Alta.** Las bases de licitud por tipo siguen pendientes de validación jurídica y no se define cómo se documenta, revisa o modifica la necesidad de cada campo público. (§5.6, líneas 147–150).

2. **Alta.** La conservación no cubre de forma completa credenciales vencidas, reemplazadas o revocadas, bitácoras, llaves antiguas, plantillas, avisos, solicitudes aprobadas y copias impresas. Solo hay un plazo concreto para fotos de solicitudes no aprobadas. (§5.3, R-C19–R-C21, líneas 111–113; §5.6, líneas 140–145).

3. **Alta.** Los derechos del titular se reducen a un canal del municipio y una fuente ARCOP; no se especifican solicitudes de acceso, rectificación, supresión, oposición, portabilidad, verificación de identidad, plazos ni excepciones. (§5.6, líneas 147–150).

4. **Media.** La supresión del titular conserva el historial de credenciales en estado revocado, pero no se define qué datos se anonimizan, qué identificadores permanecen ni cómo se compatibiliza esa conservación con minimización y supresión. (§5.3, R-C13, línea 105; §5.6, líneas 140–145).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige que los identificadores solo resuelvan bajo el dominio municipal; la verificación offline de un QR puede operar fuera de ese dominio, pero no se distingue formalmente autenticidad offline, contexto municipal y estado de tenant. (§5.2 del paso 0, líneas 120–127; §5.3, R-C8–R-C9, líneas 100–101).

2. **Media.** R-C4 indica que el público verá “reemplazada por una más reciente”, mientras R-C11 establece que una credencial no vigente solo muestra estado, institución, tipo y qué hacer. No se define si “reemplazada” es un estado admisible o información adicional. (§5.3, R-C4, R-C11, líneas 96, 103).

3. **Media.** El enlace personal se describe originalmente como suficiente para reportar pérdida, pero la enmienda exige código adicional para suspenderla; la regla principal no fue armonizada con la enmienda. (§5.3, R-C16, línea 108; §10b, R-C16b, línea 203).

### 4. Requisitos no probables

1. **Alta.** O1 no fija dispositivo, red, percentil, tamaño de respuesta ni condiciones para verificar “menos de 2 s”. (§2, O1, línea 35).

2. **Alta.** R-C9 no permite probar una verificación offline reproducible: faltan formato canónico firmado, versión, algoritmo normativo, validación temporal, confianza de llaves y sincronización fallida. (§5.3, R-C9, línea 101; §10b, R-C9b, línea 202).

3. **Media.** R-C10 y R-C11 dependen de campos configurables, pero no hay una matriz cerrada de campos permitidos, casos de credencial vencida, reemplazada, suspendida y revocada. (§5.3, R-C10–R-C12, líneas 102–105; §10b, línea 204).

4. **Media.** R-C14 exige un resumen no reversible del origen, pero no define método de irreversibilidad, exactitud del borrado en logs y respaldos ni prueba de que no pueda recomponerse. (§5.3, R-C14, línea 106; §10b, línea 205).

5. **Baja.** R-C18 y R-C19 no fijan tamaños, dimensiones, formatos operativos, plazos de ejecución de la tarea ni condiciones de alerta verificable. (§5.3, R-C18–R-C19, líneas 110–111).

SPEC 2026-12-01-muni-producto-credenciales-qr-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-atencion-vecino-design.md

### 1. Huecos de seguridad

1. **Alta.** El enlace del caso es una credencial bearer; no se define expiración, rotación, revocación, invalidación por cierre ni recuperación ante filtración del enlace principal. La enmienda solo regula enlaces recuperados. (§5.3, R-A11–R-A12, líneas 111–112; §10b, R-A12b, línea 238).

2. **Alta.** La reserva de identidad no tiene una matriz completa de salidas: pantallas, documentos, exportaciones, correos, SMS, logs, búsquedas similares y respaldos. La propia spec reconoce el riesgo, pero no lo convierte en criterio de aceptación. (§5.3, R-A16, línea 116; §7, línea 205).

3. **Alta.** Los adjuntos tienen tipos, tamaños y antivirus, pero no almacenamiento privado, descarga autorizada, desarme de contenido, protección contra archivos comprimidos maliciosos, límites de recursos ni control de documentos activos. (§5.3, R-A23, línea 123; §5.8, líneas 184–188).

4. **Alta.** El contacto para avisos puede quedar asociado al ingreso sin verificación de posesión; registrar consentimiento no impide secuestro o envío de información a un tercero. (§5.3, R-A18–R-A19, líneas 118–119).

5. **Media.** El proveedor de geocodificación se selecciona desde una lista cerrada, pero no se especifican bloqueo de red privada, validación de DNS, redirecciones, timeouts ni egress para evitar SSRF. (§5.7, líneas 176–178; §5.8, líneas 184–186).

6. **Media.** El folio es correlativo por año y participa en recuperación; no se define igualdad de respuestas frente a diferencias de tiempo, estado, tamaño, caché o errores. (§5.3, R-A11–R-A12 y R-A27, líneas 111–112, 127; §10b, líneas 238–240).

### 2. Ley 21.719

1. **Alta.** La base de licitud se formula genéricamente como función legal, aunque las descripciones libres y adjuntos pueden contener datos sensibles y datos de terceros. No se define base, minimización ni tratamiento para esas categorías. (§5.7, líneas 165–180).

2. **Alta.** La retención depende de plazos configurables por tipo y no fija valores, reglas de respaldo, conservación legal, bloqueo, excepciones ni responsables de aprobación. (§5.3, R-A30, línea 130; §10b, R-A30b, línea 241).

3. **Alta.** Los derechos del titular se delegan al módulo transversal sin criterios verificables para identidad, acceso, rectificación, supresión, oposición, respuesta y trazabilidad. (§5.7, líneas 174–180; §9, pregunta 8, líneas 228–229).

4. **Media.** La ubicación puede ser domicilio y se conserva junto con descripciones y adjuntos; no hay reglas de minimización, generalización o supresión de precisión cuando la ubicación exacta no sea necesaria. (§5.7, líneas 167–178).

5. **Media.** Geocodificación, correo, SMS y antivirus pueden involucrar encargados externos, pero no se exige inventario completo de encargados, contratos, países, subencargados ni transferencia internacional para todos ellos. (§5.7, líneas 176–180).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige aislamiento de tablas, archivos, cachés, colas, sesiones, búsquedas, respaldos y bitácoras; esta spec exige aislar casos, asignaciones, hilos, adjuntos, exportaciones y mapas, pero no declara cómo se aplica ese tenant fijo a cada uno. (§5.2 del paso 0, líneas 120–127; §5.3, R-A6, R-A16, R-A22 y R-A29, líneas 106, 116, 122, 129).

2. **Alta.** R-A10 declara el caso cerrado inmutable, mientras R-A30/R-A30b exige suprimir datos personales, adjuntos, PDFs, coordenadas y enlaces. No se define qué significa “inmutable” después de la supresión. (§5.3, R-A10, línea 110; R-A30, línea 130; §10b, línea 241).

3. **Media.** R-A6 limita a cada unidad a sus asignaciones e hilo, pero R-A7 y R-A20 atribuyen a la mesa de entrada acceso y control transversal de mensajes; no existe una excepción explícita en la matriz de permisos. (§5.3, R-A6–R-A7 y R-A20, líneas 106–107, 120; §5.4, líneas 133–139).

### 4. Requisitos no probables

1. **Alta.** R-A1 y R-A2 no fijan zona horaria, reglas de inicio y término, feriados modificados, cambios retroactivos de materia ni cálculo en fronteras de días hábiles. (§5.1, líneas 84–85; §5.3, R-A1–R-A2, líneas 101–102).

2. **Alta.** R-A14 no define qué constituye un ingreso duplicado ni cómo se evita fusionar casos legítimamente similares. (§5.3, R-A14–R-A15, líneas 114–115).

3. **Media.** R-A15 no define el algoritmo, umbral ni datos usados para detectar casos similares, con riesgo de falsos positivos y revelación de información. (§5.3, R-A15, línea 115).

4. **Media.** R-A21/R-A21b no especifican formato de firma, canonización, validación de llave, rotación, revocación ni pruebas de documentos falsificados. (§5.3, R-A21, línea 121; §10b, línea 239).

5. **Media.** R-A23 no fija tipos, tamaños, antivirus, timeout, cuarentena ni resultado esperado ante archivos no analizables. (§5.3, R-A23, línea 123).

6. **Media.** R-A29 y R-A30 no definen campos de auditoría, cobertura de exportaciones, eliminación de índices, copias de avisos ni prueba de que no quede PII en claro. (§5.3, R-A29–R-A30, líneas 129–130; §10b, línea 241).

7. **Baja.** O1, LCP e INP no fijan dispositivo, red, percentiles, tamaño de datos ni número de concurrentes para reproducir las mediciones. (§2, O1, línea 39; §5.9, líneas 192–194).

SPEC 2026-12-01-muni-producto-atencion-vecino-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-inventario-bienes-design.md

### 1. Huecos de seguridad

1. **Alta.** El IDOR entre municipios, unidades, recintos y personas se menciona como prueba, pero no se define una matriz de recursos para panel, PWA offline, sincronización, exportaciones, documentos, fotos, bitácoras e indicadores. (§5.4, líneas 146–153; §5.8, líneas 184–189).

2. **Alta.** La PWA conserva datos offline y solo indica cifrado y borrado al cerrar sesión; no define expiración de credenciales, claves locales, revocación offline, bloqueo por pérdida del dispositivo, borrado ante cierre forzado ni protección contra replay durante sincronización. (§5.3, R-B15–R-B16, líneas 130–131; §5.8, líneas 186–189; §10b, línea 239).

3. **Alta.** Las imágenes se rechazan si no son imágenes, pero no se definen tamaño, dimensiones, reprocesamiento, protección contra bombas de descompresión, cuotas, control de descargas ni tratamiento de documentos adjuntos. (§5.3, R-B24, línea 139; §10b, línea 241).

4. **Media.** R-B22 protege exportaciones contra fórmulas, pero R-B21 no define controles para fórmulas, macros, enlaces externos o contenido activo en planillas importadas. (§5.3, R-B21–R-B22, líneas 136–137).

5. **Media.** Los enlaces de actas tienen vencimiento y destinatario, pero no se especifican uso único, revocación, rate limiting, control de reenvío ni invalidación al cambiar permisos. (§5.3, R-B27, línea 142; §10b, línea 240).

6. **Media.** No se describe una superficie SSRF; tampoco se define una prohibición verificable para que importadores, documentos o futuras integraciones no acepten URLs remotas. (§5.3, R-B21 y R-B24, líneas 136, 139).

### 2. Ley 21.719

1. **Alta.** R-B12 exige que nada se borre y que el historial permanezca consultable completo, mientras §5.7 prevé seudonimización al vencer plazos. No se define cómo se cumple supresión, minimización o limitación de acceso del titular. (§5.3, R-B12–R-B13, líneas 127–128; §5.7, líneas 174–182).

2. **Alta.** La base de licitud queda propuesta y pendiente de validación; los derechos del titular se delegan completamente a otra pieza, sin flujo ni criterio de aceptación dentro del producto. (§5.7, líneas 180–182).

3. **Alta.** “Mientras dure el cargo y el plazo del expediente” y “retención por tipo” no son plazos determinados ni incluyen respaldos, fotos, documentos, bitácoras, firmas, datos de proveedores y copias offline. (§5.7, líneas 174–178).

4. **Media.** Las fotos pueden captar personas o papeles, y los datos de responsables, firmas y RUT de proveedores se conservan; no hay reglas de minimización, redacción, clasificación de terceros ni necesidad por campo. (§5.3, R-B24 y R-B26, líneas 139, 141; §5.7, líneas 174–178).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige separación de archivos, caché, colas, sesiones y bitácoras por isla; la PWA offline añade almacenamiento local y cola de sincronización, pero no define tenant, cifrado, alcance ni separación de ese almacenamiento. (§5.2 del paso 0, líneas 120–127; §5.5, líneas 160–163; §5.8, líneas 186–189).

2. **Alta.** “Nada se borra” es incompatible, salvo excepción explícita, con supresión o anonimización de datos personales al vencer la finalidad o por ejercicio de derechos. (§5.3, R-B12, línea 127; §5.7, líneas 180–182).

3. **Media.** R-B5 exige responsable o custodio para todo bien en servicio, pero R-B7 deja bienes pendientes de devolución al terminar funciones; no se define su estado operacional durante ese intervalo. (§5.3, R-B5–R-B7, líneas 120–122).

4. **Media.** R-B15 permite altas offline, mientras la enmienda posterior restringe los campos de autoridad a operación online y convierte las altas en provisionales; la regla principal no está consolidada. (§5.3, R-B15, línea 130; §10b, R-B16b, línea 239).

5. **Media.** R-B9 acepta firma simple en pantalla o documento cargado, pero R-B11b agrega identidad MFA, cargo vigente, huella y verificación por código; no se define si ambos mecanismos tienen el mismo valor ni cómo se valida el documento subido. (§5.3, R-B9, línea 124; §10b, línea 242).

### 4. Requisitos no probables

1. **Alta.** R-B15 no define protocolo de idempotencia, identificador de operación, reintentos, autenticación de la cola ni resultado esperado ante sincronización parcial. (§5.3, R-B15–R-B16, líneas 130–131; §10b, línea 239).

2. **Media.** R-B1 y R-B2 no definen gramática del código, normalización, colaciones, unicidad entre clases ni casos de concurrencia y restauración. (§5.3, R-B1–R-B2, líneas 116–117).

3. **Media.** R-B21 no define clave de importación, criterio de repetición, tamaño máximo, número de filas, formatos aceptados ni comportamiento ante una transacción parcialmente fallida. (§5.3, R-B21, línea 136).

4. **Media.** R-B22 no identifica qué prefijos, codificaciones, hojas y celdas deben neutralizarse ni cómo se prueba que una exportación no ejecutará contenido en los clientes. (§5.3, R-B22, línea 137).

5. **Media.** R-B24 usa “varias fotos”, “reducidas”, “privadas” y “por evento” sin valores de cantidad, calidad, tamaño, retención, permisos ni prueba de aislamiento. (§5.3, R-B24, línea 139; §10b, línea 241).

6. **Media.** R-B26 no define la matriz concreta que determina quién “necesita” ver el nombre del responsable; R-B25 tampoco especifica respuestas para cada consulta, filtro, exportación y documento. (§5.3, R-B25–R-B26, líneas 140–141; §5.4, líneas 148–153).

7. **Baja.** El requisito de INP no fija modelo de teléfono, navegador, red, cantidad de operaciones concurrentes ni percentil de medición. (§5.9, líneas 191–196).

SPEC 2026-12-01-muni-producto-inventario-bienes-design.md: OBJECIONES
tokens used
63.673
## SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md

### 1. Huecos de seguridad

1. **Alta.** El aislamiento entre islas todavía no está probado: la sonda de red, archivos, base y Redis queda pendiente y bloquea el cierre del paso 0. La aceptación no define condiciones de fallo, evidencia ni respuesta ante contaminación entre islas. (§0, líneas 42–43; §6, P0-9, línea 154; §7, líneas 160–163).

2. **Alta.** El acceso de soporte exige autorización, MFA y bitácora, pero no define expiración efectiva, revocación, alcance por recurso, terminación de sesiones ni control de accesos de emergencia. (§5.2, líneas 126–127; §6, P0-11, línea 156).

3. **Media.** El emblema se describe como mapa de bits “validado”, sin límites concretos de tamaño, dimensiones, reprocesamiento, almacenamiento privado, descarga segura ni protección contra archivos maliciosos. (§5.1, líneas 101–104).

4. **Media.** La no enumeración de identificadores solo exige responder “no encontrado”; no cubre igualdad de códigos HTTP, tiempos, tamaños de respuesta, cachés, logs ni límites de frecuencia. (§5.2, líneas 124–125; §6, P0-5, línea 150).

5. **Media.** No se especifica una superficie SSRF ni criterios para validar dominios configurables, resolver DNS o impedir redirecciones hacia redes privadas. (§5.1, líneas 101–104; §5.2, líneas 124–125).

### 2. Ley 21.719

1. **Alta.** No existe inventario de datos, base de licitud, minimización, conservación ni derechos para el perfil institucional, contactos, soporte, bitácoras, respaldos y datos operacionales. La spec solo declara obligaciones generales y delega el cumplimiento a otro módulo. (§3, líneas 66–70; §7, líneas 160–163).

2. **Alta.** Los plazos de exportación y supresión siguen abiertos: 30/60 días son solo una opción. La enmienda menciona rotación de respaldos, pero no fija un plazo máximo verificable. (§5.3, líneas 131–134; §11b, línea 208).

3. **Alta.** La ubicación del país de alojamiento está declarada, pero la transferencia internacional, su justificación y sus medidas contractuales quedan para una revisión futura. (§cabecera, líneas 15–17; §8, líneas 171–173).

4. **Media.** No hay criterios de aceptación para acceso, rectificación, supresión, oposición u otros derechos del titular; solo se menciona el módulo transversal de cumplimiento. (§7, líneas 160–163).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige `tenant_id`, scope y tenant fijo, pero la formulación principal de §5.2 no incorpora explícitamente `TenantFijo`; esa aclaración aparece solo en la enmienda posterior. Puede implementarse una ruta sin tenant si se toma únicamente el diseño principal. (§5.2, líneas 120–127; §11b, línea 206).

2. **Media.** El paso 0 afirma que no existe multi-tenencia en `develop`, mientras que las specs de credenciales, atención e inventario dependen de ese aislamiento ya resuelto. La dependencia queda reconocida, pero no hay contrato común verificable para tablas, archivos, colas, cachés, logs y PWA. (§0, líneas 30–35; §5.2, líneas 120–127; specs dependientes, cabeceras).

### 4. Requisitos no probables

1. **Alta.** P0-2 exige probar “cada recurso de cada producto”, pero no existe inventario cerrado de rutas, consultas, exportaciones, métricas, bitácoras, archivos, colas y operaciones de soporte. (§6, P0-2, línea 147; §11b, línea 209).

2. **Media.** P0-6 no define carga tipo, duración, percentiles, límites aceptables ni entorno para declarar conocido el costo de una isla. (§6, P0-6, línea 151).

3. **Media.** P0-7 y P0-8 no identifican el comando, parámetros, entorno, número de islas, comportamiento de rollback ni criterio de “sin trabajo manual”. (§6, P0-7–P0-8, líneas 152–153).

4. **Media.** P0-10 no define qué significa “exportación completa”, qué almacenes deben comprobarse ni cómo se verifica la eliminación de respaldos y copias cifradas. (§6, P0-10, línea 155; §11b, línea 208).

5. **Baja.** P0-11 no define los campos mínimos de la bitácora, su interfaz visible para el municipio ni el plazo de disponibilidad. (§6, P0-11, línea 156).

SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-credenciales-qr-design.md

### 1. Huecos de seguridad

1. **Alta.** La verificación offline descarga llaves públicas y listas de revocación, pero no define la raíz de confianza, autenticación de ese conjunto, protección contra sustitución, versionado ni comportamiento ante datos obsoletos. Un sitio falso podría publicar otra llave. (§5.3, R-C9, líneas 100–101; §10b, R-C9b, línea 202).

2. **Alta.** No se define protección contra clonación o reutilización de un QR válido: el contenido firmado no incluye explícitamente el identificador público ni un mecanismo de detección de duplicados, replay o copia física. (§5.3, R-C8–R-C9, líneas 100–101).

3. **Alta.** Las fotos y fondos solo se restringen a mapa de bits y dimensiones “acotadas”; faltan valores, límites de memoria, protección contra bombas de descompresión, cuotas, eliminación de metadatos y controles de descarga. (§5.3, R-C18, línea 110).

4. **Media.** “Topes de frecuencia” no define límites, claves, respuestas ante bloqueo ni protección específica para ataques distribuidos contra verificación, solicitudes y reportes de pérdida. (§5.3, R-C15, línea 107; §5.7, líneas 154–158).

5. **Media.** La prevención de SSRF solo dice que el cliente no decide la URL; no especifica allowlist técnica, bloqueo de IP privadas, validación de DNS, redirecciones ni egress. (§5.7, líneas 154–158).

6. **Media.** La verificación pública puede revelar nombre y rostro a cualquier persona que posea el identificador; no hay control adicional, expiración del enlace público ni protección contra cachés, indexación o referers. (§5.3, R-C8, R-C10–R-C11, líneas 100–104).

### 2. Ley 21.719

1. **Alta.** Las bases de licitud por tipo siguen pendientes de validación jurídica y no se define cómo se documenta, revisa o modifica la necesidad de cada campo público. (§5.6, líneas 147–150).

2. **Alta.** La conservación no cubre de forma completa credenciales vencidas, reemplazadas o revocadas, bitácoras, llaves antiguas, plantillas, avisos, solicitudes aprobadas y copias impresas. Solo hay un plazo concreto para fotos de solicitudes no aprobadas. (§5.3, R-C19–R-C21, líneas 111–113; §5.6, líneas 140–145).

3. **Alta.** Los derechos del titular se reducen a un canal del municipio y una fuente ARCOP; no se especifican solicitudes de acceso, rectificación, supresión, oposición, portabilidad, verificación de identidad, plazos ni excepciones. (§5.6, líneas 147–150).

4. **Media.** La supresión del titular conserva el historial de credenciales en estado revocado, pero no se define qué datos se anonimizan, qué identificadores permanecen ni cómo se compatibiliza esa conservación con minimización y supresión. (§5.3, R-C13, línea 105; §5.6, líneas 140–145).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige que los identificadores solo resuelvan bajo el dominio municipal; la verificación offline de un QR puede operar fuera de ese dominio, pero no se distingue formalmente autenticidad offline, contexto municipal y estado de tenant. (§5.2 del paso 0, líneas 120–127; §5.3, R-C8–R-C9, líneas 100–101).

2. **Media.** R-C4 indica que el público verá “reemplazada por una más reciente”, mientras R-C11 establece que una credencial no vigente solo muestra estado, institución, tipo y qué hacer. No se define si “reemplazada” es un estado admisible o información adicional. (§5.3, R-C4, R-C11, líneas 96, 103).

3. **Media.** El enlace personal se describe originalmente como suficiente para reportar pérdida, pero la enmienda exige código adicional para suspenderla; la regla principal no fue armonizada con la enmienda. (§5.3, R-C16, línea 108; §10b, R-C16b, línea 203).

### 4. Requisitos no probables

1. **Alta.** O1 no fija dispositivo, red, percentil, tamaño de respuesta ni condiciones para verificar “menos de 2 s”. (§2, O1, línea 35).

2. **Alta.** R-C9 no permite probar una verificación offline reproducible: faltan formato canónico firmado, versión, algoritmo normativo, validación temporal, confianza de llaves y sincronización fallida. (§5.3, R-C9, línea 101; §10b, R-C9b, línea 202).

3. **Media.** R-C10 y R-C11 dependen de campos configurables, pero no hay una matriz cerrada de campos permitidos, casos de credencial vencida, reemplazada, suspendida y revocada. (§5.3, R-C10–R-C12, líneas 102–105; §10b, línea 204).

4. **Media.** R-C14 exige un resumen no reversible del origen, pero no define método de irreversibilidad, exactitud del borrado en logs y respaldos ni prueba de que no pueda recomponerse. (§5.3, R-C14, línea 106; §10b, línea 205).

5. **Baja.** R-C18 y R-C19 no fijan tamaños, dimensiones, formatos operativos, plazos de ejecución de la tarea ni condiciones de alerta verificable. (§5.3, R-C18–R-C19, líneas 110–111).

SPEC 2026-12-01-muni-producto-credenciales-qr-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-atencion-vecino-design.md

### 1. Huecos de seguridad

1. **Alta.** El enlace del caso es una credencial bearer; no se define expiración, rotación, revocación, invalidación por cierre ni recuperación ante filtración del enlace principal. La enmienda solo regula enlaces recuperados. (§5.3, R-A11–R-A12, líneas 111–112; §10b, R-A12b, línea 238).

2. **Alta.** La reserva de identidad no tiene una matriz completa de salidas: pantallas, documentos, exportaciones, correos, SMS, logs, búsquedas similares y respaldos. La propia spec reconoce el riesgo, pero no lo convierte en criterio de aceptación. (§5.3, R-A16, línea 116; §7, línea 205).

3. **Alta.** Los adjuntos tienen tipos, tamaños y antivirus, pero no almacenamiento privado, descarga autorizada, desarme de contenido, protección contra archivos comprimidos maliciosos, límites de recursos ni control de documentos activos. (§5.3, R-A23, línea 123; §5.8, líneas 184–188).

4. **Alta.** El contacto para avisos puede quedar asociado al ingreso sin verificación de posesión; registrar consentimiento no impide secuestro o envío de información a un tercero. (§5.3, R-A18–R-A19, líneas 118–119).

5. **Media.** El proveedor de geocodificación se selecciona desde una lista cerrada, pero no se especifican bloqueo de red privada, validación de DNS, redirecciones, timeouts ni egress para evitar SSRF. (§5.7, líneas 176–178; §5.8, líneas 184–186).

6. **Media.** El folio es correlativo por año y participa en recuperación; no se define igualdad de respuestas frente a diferencias de tiempo, estado, tamaño, caché o errores. (§5.3, R-A11–R-A12 y R-A27, líneas 111–112, 127; §10b, líneas 238–240).

### 2. Ley 21.719

1. **Alta.** La base de licitud se formula genéricamente como función legal, aunque las descripciones libres y adjuntos pueden contener datos sensibles y datos de terceros. No se define base, minimización ni tratamiento para esas categorías. (§5.7, líneas 165–180).

2. **Alta.** La retención depende de plazos configurables por tipo y no fija valores, reglas de respaldo, conservación legal, bloqueo, excepciones ni responsables de aprobación. (§5.3, R-A30, línea 130; §10b, R-A30b, línea 241).

3. **Alta.** Los derechos del titular se delegan al módulo transversal sin criterios verificables para identidad, acceso, rectificación, supresión, oposición, respuesta y trazabilidad. (§5.7, líneas 174–180; §9, pregunta 8, líneas 228–229).

4. **Media.** La ubicación puede ser domicilio y se conserva junto con descripciones y adjuntos; no hay reglas de minimización, generalización o supresión de precisión cuando la ubicación exacta no sea necesaria. (§5.7, líneas 167–178).

5. **Media.** Geocodificación, correo, SMS y antivirus pueden involucrar encargados externos, pero no se exige inventario completo de encargados, contratos, países, subencargados ni transferencia internacional para todos ellos. (§5.7, líneas 176–180).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige aislamiento de tablas, archivos, cachés, colas, sesiones, búsquedas, respaldos y bitácoras; esta spec exige aislar casos, asignaciones, hilos, adjuntos, exportaciones y mapas, pero no declara cómo se aplica ese tenant fijo a cada uno. (§5.2 del paso 0, líneas 120–127; §5.3, R-A6, R-A16, R-A22 y R-A29, líneas 106, 116, 122, 129).

2. **Alta.** R-A10 declara el caso cerrado inmutable, mientras R-A30/R-A30b exige suprimir datos personales, adjuntos, PDFs, coordenadas y enlaces. No se define qué significa “inmutable” después de la supresión. (§5.3, R-A10, línea 110; R-A30, línea 130; §10b, línea 241).

3. **Media.** R-A6 limita a cada unidad a sus asignaciones e hilo, pero R-A7 y R-A20 atribuyen a la mesa de entrada acceso y control transversal de mensajes; no existe una excepción explícita en la matriz de permisos. (§5.3, R-A6–R-A7 y R-A20, líneas 106–107, 120; §5.4, líneas 133–139).

### 4. Requisitos no probables

1. **Alta.** R-A1 y R-A2 no fijan zona horaria, reglas de inicio y término, feriados modificados, cambios retroactivos de materia ni cálculo en fronteras de días hábiles. (§5.1, líneas 84–85; §5.3, R-A1–R-A2, líneas 101–102).

2. **Alta.** R-A14 no define qué constituye un ingreso duplicado ni cómo se evita fusionar casos legítimamente similares. (§5.3, R-A14–R-A15, líneas 114–115).

3. **Media.** R-A15 no define el algoritmo, umbral ni datos usados para detectar casos similares, con riesgo de falsos positivos y revelación de información. (§5.3, R-A15, línea 115).

4. **Media.** R-A21/R-A21b no especifican formato de firma, canonización, validación de llave, rotación, revocación ni pruebas de documentos falsificados. (§5.3, R-A21, línea 121; §10b, línea 239).

5. **Media.** R-A23 no fija tipos, tamaños, antivirus, timeout, cuarentena ni resultado esperado ante archivos no analizables. (§5.3, R-A23, línea 123).

6. **Media.** R-A29 y R-A30 no definen campos de auditoría, cobertura de exportaciones, eliminación de índices, copias de avisos ni prueba de que no quede PII en claro. (§5.3, R-A29–R-A30, líneas 129–130; §10b, línea 241).

7. **Baja.** O1, LCP e INP no fijan dispositivo, red, percentiles, tamaño de datos ni número de concurrentes para reproducir las mediciones. (§2, O1, línea 39; §5.9, líneas 192–194).

SPEC 2026-12-01-muni-producto-atencion-vecino-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-inventario-bienes-design.md

### 1. Huecos de seguridad

1. **Alta.** El IDOR entre municipios, unidades, recintos y personas se menciona como prueba, pero no se define una matriz de recursos para panel, PWA offline, sincronización, exportaciones, documentos, fotos, bitácoras e indicadores. (§5.4, líneas 146–153; §5.8, líneas 184–189).

2. **Alta.** La PWA conserva datos offline y solo indica cifrado y borrado al cerrar sesión; no define expiración de credenciales, claves locales, revocación offline, bloqueo por pérdida del dispositivo, borrado ante cierre forzado ni protección contra replay durante sincronización. (§5.3, R-B15–R-B16, líneas 130–131; §5.8, líneas 186–189; §10b, línea 239).

3. **Alta.** Las imágenes se rechazan si no son imágenes, pero no se definen tamaño, dimensiones, reprocesamiento, protección contra bombas de descompresión, cuotas, control de descargas ni tratamiento de documentos adjuntos. (§5.3, R-B24, línea 139; §10b, línea 241).

4. **Media.** R-B22 protege exportaciones contra fórmulas, pero R-B21 no define controles para fórmulas, macros, enlaces externos o contenido activo en planillas importadas. (§5.3, R-B21–R-B22, líneas 136–137).

5. **Media.** Los enlaces de actas tienen vencimiento y destinatario, pero no se especifican uso único, revocación, rate limiting, control de reenvío ni invalidación al cambiar permisos. (§5.3, R-B27, línea 142; §10b, línea 240).

6. **Media.** No se describe una superficie SSRF; tampoco se define una prohibición verificable para que importadores, documentos o futuras integraciones no acepten URLs remotas. (§5.3, R-B21 y R-B24, líneas 136, 139).

### 2. Ley 21.719

1. **Alta.** R-B12 exige que nada se borre y que el historial permanezca consultable completo, mientras §5.7 prevé seudonimización al vencer plazos. No se define cómo se cumple supresión, minimización o limitación de acceso del titular. (§5.3, R-B12–R-B13, líneas 127–128; §5.7, líneas 174–182).

2. **Alta.** La base de licitud queda propuesta y pendiente de validación; los derechos del titular se delegan completamente a otra pieza, sin flujo ni criterio de aceptación dentro del producto. (§5.7, líneas 180–182).

3. **Alta.** “Mientras dure el cargo y el plazo del expediente” y “retención por tipo” no son plazos determinados ni incluyen respaldos, fotos, documentos, bitácoras, firmas, datos de proveedores y copias offline. (§5.7, líneas 174–178).

4. **Media.** Las fotos pueden captar personas o papeles, y los datos de responsables, firmas y RUT de proveedores se conservan; no hay reglas de minimización, redacción, clasificación de terceros ni necesidad por campo. (§5.3, R-B24 y R-B26, líneas 139, 141; §5.7, líneas 174–178).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige separación de archivos, caché, colas, sesiones y bitácoras por isla; la PWA offline añade almacenamiento local y cola de sincronización, pero no define tenant, cifrado, alcance ni separación de ese almacenamiento. (§5.2 del paso 0, líneas 120–127; §5.5, líneas 160–163; §5.8, líneas 186–189).

2. **Alta.** “Nada se borra” es incompatible, salvo excepción explícita, con supresión o anonimización de datos personales al vencer la finalidad o por ejercicio de derechos. (§5.3, R-B12, línea 127; §5.7, líneas 180–182).

3. **Media.** R-B5 exige responsable o custodio para todo bien en servicio, pero R-B7 deja bienes pendientes de devolución al terminar funciones; no se define su estado operacional durante ese intervalo. (§5.3, R-B5–R-B7, líneas 120–122).

4. **Media.** R-B15 permite altas offline, mientras la enmienda posterior restringe los campos de autoridad a operación online y convierte las altas en provisionales; la regla principal no está consolidada. (§5.3, R-B15, línea 130; §10b, R-B16b, línea 239).

5. **Media.** R-B9 acepta firma simple en pantalla o documento cargado, pero R-B11b agrega identidad MFA, cargo vigente, huella y verificación por código; no se define si ambos mecanismos tienen el mismo valor ni cómo se valida el documento subido. (§5.3, R-B9, línea 124; §10b, línea 242).

### 4. Requisitos no probables

1. **Alta.** R-B15 no define protocolo de idempotencia, identificador de operación, reintentos, autenticación de la cola ni resultado esperado ante sincronización parcial. (§5.3, R-B15–R-B16, líneas 130–131; §10b, línea 239).

2. **Media.** R-B1 y R-B2 no definen gramática del código, normalización, colaciones, unicidad entre clases ni casos de concurrencia y restauración. (§5.3, R-B1–R-B2, líneas 116–117).

3. **Media.** R-B21 no define clave de importación, criterio de repetición, tamaño máximo, número de filas, formatos aceptados ni comportamiento ante una transacción parcialmente fallida. (§5.3, R-B21, línea 136).

4. **Media.** R-B22 no identifica qué prefijos, codificaciones, hojas y celdas deben neutralizarse ni cómo se prueba que una exportación no ejecutará contenido en los clientes. (§5.3, R-B22, línea 137).

5. **Media.** R-B24 usa “varias fotos”, “reducidas”, “privadas” y “por evento” sin valores de cantidad, calidad, tamaño, retención, permisos ni prueba de aislamiento. (§5.3, R-B24, línea 139; §10b, línea 241).

6. **Media.** R-B26 no define la matriz concreta que determina quién “necesita” ver el nombre del responsable; R-B25 tampoco especifica respuestas para cada consulta, filtro, exportación y documento. (§5.3, R-B25–R-B26, líneas 140–141; §5.4, líneas 148–153).

7. **Baja.** El requisito de INP no fija modelo de teléfono, navegador, red, cantidad de operaciones concurrentes ni percentil de medición. (§5.9, líneas 191–196).

SPEC 2026-12-01-muni-producto-inventario-bienes-design.md: OBJECIONES
