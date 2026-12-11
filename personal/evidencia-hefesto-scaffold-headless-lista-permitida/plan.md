# Plan: API headless con lista permitida explícita (fallo cerrado)

Worktree: `/tmp/ai-worktrees/hefesto-scaffold-headless-allowlist`, rama `fix/headless-lista-permitida` (base `origin/develop` cbd1046).
`$S` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ahí está `verificar.sh`).

## Diagnóstico

- `app/Services/HeadlessApi/FilamentResourceInspector.php:57-71` recorre TODO `app/Filament/Resources/*Resource.php`
  (`scanFilamentResourceClasses`, `:306-338`) y publica cada uno que pase `isExposed()`.
- `isExposed()` (`:282-301`) abre por defecto: si `headless.allowed_resources` está vacío, publica todo lo que no
  esté en `excluded_resources`; si NO está vacío, la lista permitida manda y la exclusión ni se consulta
  (`:290-292` retorna antes de leer `excluded_resources`).
- `config/headless.php:39-47`: `excluded_resources` = users, usuarios, activities, auditoria, headless-api-tokens;
  `allowed_resources` = `[]`. Resultado: hoy `onboarding-tours` (privado del panel) sale publicado en un proyecto
  recién generado, y cualquier Resource nuevo del backoffice (p. ej. cobros) queda en `/api/v1/schema` y
  `/api/v1/resources/{slug}` para el token `read:ssg` del build de Astro, sin pasar por policies.
- `app/Providers/AppServiceProvider.php:303` y `:311-319` enganchan `AutoHeadlessRebuildObserver` a cada modelo de
  `discover()`: hereda la misma apertura (un recurso privado dispara rebuilds del sitio público).
- `extra_models` (`FilamentResourceInspector.php:73-93`) pasa por el mismo `isExposed()`.
- `AutoFilamentApiController.php:123,177,200,232,264` usa `findResource()`: un recurso no publicado ya responde
  404 `resource_not_found` (`:329`). No hay que tocar el controlador.
- Tests que hoy dependen de la publicación implícita de `onboarding-tours`:
  `tests/Feature/HeadlessApiAutoEndpointsTest.php` (beforeEach `:15-21`; el test de rebuild `:311-344` depende del
  observador enganchado en el arranque) y `tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php` (beforeEach `:21-27`,
  depende del observador del arranque). Los de Reintentos/Relevo/SkipLocked/Webhook insertan filas del outbox a mano.
- El scaffold no trae ningún recurso público por diseño: sus cuatro Resources (User, Activity, HeadlessApiToken,
  OnboardingTour) son del panel. Ningún preset agrega Resources de Filament. Por eso el proyecto generado nace con
  `allowed_resources => []`: nada publicado hasta que el proyecto lo declare.
- Laravel v13.42.0: `Model::observe()` registra `"<Observer>@<evento>"` en `"eloquent.<evento>: <Modelo>"`
  (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasEvents.php:100,194`) y
  `Dispatcher::getRawListeners()` (`Events/Dispatcher.php:931`) los devuelve tal cual: con eso el test comprueba si el
  observador está enganchado.

Decisión de arquitectura (César, fija): **fallo cerrado**. Se publica solo lo que esté en `allowed_resources`; lista
vacía (o que no sea arreglo) = nada; `excluded_resources` sigue restando aunque el recurso esté permitido; el
observador de rebuild solo se engancha a modelos de recursos publicados. La lista permitida compara contra el
**slug canónico** del descriptor (no contra los alias): un segundo Resource sobre el mismo modelo, o un alias
derivado del nombre del modelo, no se publica por arrastre. La exclusión sigue comparando contra todos los alias
(restar de más es seguro). La lista vive en `config/headless.php` como arreglo literal versionado, **sin variable de
entorno**: publicar un recurso es un cambio de código revisado en un PR, no un `.env`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es invertir una condición (abrir por defecto → cerrar por
  defecto) y extraer el registro del observador a una clase pública para poder probarlo; no hay tres variantes ni
  acoplamiento probado que justifiquen un patrón. Un arreglo de causa no es un patrón.

## Tarea 1: lista permitida con fallo cerrado en el inspector y en el observador

Archivos (solo estos):
- `tests/Feature/HeadlessListaPermitidaTest.php` (nuevo, contenido exacto abajo).
- `app/Services/HeadlessApi/FilamentResourceInspector.php` (solo `isExposed()` y un helper privado nuevo).
- `app/Services/HeadlessApi/ObservadoresDeRebuild.php` (nuevo).
- `app/Providers/AppServiceProvider.php` (solo `registrarObservadoresHeadless()` y sus `use`).
- `config/headless.php` (solo el bloque `excluded_resources`/`allowed_resources` y su comentario).
- `tests/Feature/HeadlessApiAutoEndpointsTest.php` y `tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php`
  (solo lo indicado en el paso 4).

1. **Test primero.** Crear `tests/Feature/HeadlessListaPermitidaTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\OnboardingTour;
use App\Models\User;
use App\Observers\AutoHeadlessRebuildObserver;
use App\Services\HeadlessApi\FilamentResourceInspector;
use App\Services\HeadlessApi\ObservadoresDeRebuild;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

uses(RefreshDatabase::class);

/*
 * La API headless publica SOLO lo que nombra headless.allowed_resources (fallo
 * cerrado): un Resource nuevo del panel no queda publicado por existir.
 * excluded_resources resta encima de la lista permitida. El observador de
 * rebuild solo se engancha a los modelos de recursos publicados.
 */
beforeEach(function (): void {
    config()->set('headless.enabled', true);
    config()->set('headless.require_tunnel_or_vpn_for_api', true);
    config()->set('headless.vpn_cidrs', ['100.64.0.0/10']);
    config()->set('headless.writable_resources', []);
    config()->set('headless.publication_filters', []);
    config()->set('headless.extra_models', []);
    config()->set('headless.excluded_resources', ['users', 'usuarios', 'activities', 'auditoria', 'headless-api-tokens']);

    OnboardingTour::query()->create([
        'name' => 'Tour privado del panel',
        'system' => 'tour-privado',
        'role' => 'operador',
        'surface' => 'panel',
        'active' => true,
    ]);
});

/** @return list<string> */
function slugsPublicadosEnElEsquema(TestCase $caso): array
{
    $emitido = HeadlessApiToken::issue('lista-permitida-esquema', ['read:ssg']);

    /** @var list<array{slug: string}> $recursos */
    $recursos = $caso->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($emitido['plainTextToken'])
        ->getJson('/api/v1/schema')
        ->assertOk()
        ->json('resources');

    return array_values(array_map(static fn (array $r): string => $r['slug'], $recursos));
}

function pedirRecursoHeadless(TestCase $caso, string $ruta): \Illuminate\Testing\TestResponse
{
    $emitido = HeadlessApiToken::issue('lista-permitida-recurso', ['read:ssg']);

    return $caso->withServerVariables(['REMOTE_ADDR' => '100.64.0.15'])
        ->withToken($emitido['plainTextToken'])
        ->getJson($ruta);
}

/** @param class-string $modelo */
function rebuildEnganchadoA(string $modelo): bool
{
    $crudos = app('events')->getRawListeners()["eloquent.created: {$modelo}"] ?? [];

    return in_array(AutoHeadlessRebuildObserver::class.'@created', $crudos, true);
}

it('no publica un recurso del panel que no está en la lista permitida', function (): void {
    config()->set('headless.allowed_resources', ['otro-recurso-publico']);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->not->toContain('onboarding-tours');

    pedirRecursoHeadless($this, '/api/v1/resources/onboarding-tours')
        ->assertNotFound()
        ->assertJsonPath('error', 'resource_not_found');
    pedirRecursoHeadless($this, '/api/v1/resources/onboarding-tours/tour-privado')
        ->assertNotFound()
        ->assertJsonPath('error', 'resource_not_found');

    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse();
});

it('publica un recurso que está en la lista permitida y le engancha el rebuild', function (): void {
    config()->set('headless.allowed_resources', ['onboarding-tours']);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->toBe(['onboarding-tours']);

    pedirRecursoHeadless($this, '/api/v1/resources/onboarding-tours')
        ->assertOk()
        ->assertJsonPath('resource', 'onboarding-tours')
        ->assertJsonPath('total', 1);

    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeTrue();
});

it('la lista permitida compara el slug canónico, no los alias derivados del modelo', function (): void {
    config()->set('headless.allowed_resources', ['onboarding-tour']);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->toBe([]);
    pedirRecursoHeadless($this, '/api/v1/resources/onboarding-tour')->assertNotFound();
    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse();
});

it('un recurso permitido y excluido a la vez no se publica: la exclusión resta', function (): void {
    config()->set('headless.allowed_resources', ['onboarding-tours', 'users']);
    config()->set('headless.excluded_resources', ['users', 'onboarding-tours']);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->toBe([]);
    pedirRecursoHeadless($this, '/api/v1/resources/onboarding-tours')->assertNotFound();
    pedirRecursoHeadless($this, '/api/v1/resources/users')->assertNotFound();
    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse()
        ->and(rebuildEnganchadoA(User::class))->toBeFalse();
});

it('con la lista permitida vacía no se publica nada aunque nada esté excluido', function (): void {
    config()->set('headless.allowed_resources', []);
    config()->set('headless.excluded_resources', []);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->toBe([])
        ->and(app(FilamentResourceInspector::class)->discover())->toBe([]);

    foreach (['onboarding-tours', 'users', 'activities', 'headless-api-tokens'] as $slug) {
        pedirRecursoHeadless($this, "/api/v1/resources/{$slug}")->assertNotFound();
    }

    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse()
        ->and(rebuildEnganchadoA(User::class))->toBeFalse()
        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();
});

it('una lista permitida mal configurada (no arreglo) no publica nada', function (): void {
    config()->set('headless.allowed_resources', 'onboarding-tours');
    config()->set('headless.excluded_resources', []);
    app(ObservadoresDeRebuild::class)->registrar();

    expect(slugsPublicadosEnElEsquema($this))->toBe([]);
    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse();
});

it('los modelos de extra_models también pasan por la lista permitida', function (): void {
    config()->set('headless.extra_models', ['tours-extra' => OnboardingTour::class]);
    config()->set('headless.excluded_resources', []);

    config()->set('headless.allowed_resources', []);
    expect(slugsPublicadosEnElEsquema($this))->toBe([]);

    config()->set('headless.allowed_resources', ['tours-extra']);
    expect(slugsPublicadosEnElEsquema($this))->toBe(['tours-extra']);
});

it('un segundo descriptor sobre el mismo modelo no se publica por arrastre ni duplica el observador', function (): void {
    // extra_models crea un segundo descriptor del modelo OnboardingTour, con
    // slug propio («tours-extra») y los alias del modelo (incluye «onboarding-tours»).
    config()->set('headless.extra_models', ['tours-extra' => OnboardingTour::class]);
    config()->set('headless.excluded_resources', []);

    config()->set('headless.allowed_resources', ['onboarding-tours']);
    expect(slugsPublicadosEnElEsquema($this))->toBe(['onboarding-tours']);
    pedirRecursoHeadless($this, '/api/v1/resources/tours-extra')->assertNotFound();

    config()->set('headless.allowed_resources', ['onboarding-tours', 'tours-extra']);
    app(ObservadoresDeRebuild::class)->registrar();

    $crudos = app('events')->getRawListeners()['eloquent.created: '.OnboardingTour::class] ?? [];
    $enganches = array_filter($crudos, static fn (mixed $l): bool => $l === AutoHeadlessRebuildObserver::class.'@created');
    expect($enganches)->toHaveCount(1);
});

it('registrar dos veces no duplica el observador', function (): void {
    config()->set('headless.allowed_resources', ['onboarding-tours']);
    app(ObservadoresDeRebuild::class)->registrar();
    app(ObservadoresDeRebuild::class)->registrar();

    $crudos = app('events')->getRawListeners()['eloquent.created: '.OnboardingTour::class] ?? [];
    $enganches = array_filter($crudos, static fn (mixed $l): bool => $l === AutoHeadlessRebuildObserver::class.'@created');
    expect($enganches)->toHaveCount(1);
});

it('el arranque de la app (AppServiceProvider::boot) engancha el rebuild según la lista permitida', function (): void {
    // El arranque real de este test ya corrió con la config entregada (lista
    // vacía): el test de la config entregada prueba que no enganchó nada. Acá se
    // vuelve a arrancar UNA vez con la lista llena. boot() acumula otros
    // listeners y render hooks, pero esta instancia de la app se descarta al
    // terminar el test y aquí solo se mira el observador.
    $proveedor = app()->getProvider(\App\Providers\AppServiceProvider::class);
    expect($proveedor)->not->toBeNull();

    config()->set('headless.allowed_resources', ['onboarding-tours']);
    $proveedor->boot();

    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeTrue();
});

it('la configuración que trae el proyecto publica exactamente su lista permitida y nada del panel', function (): void {
    /** @var array{allowed_resources: mixed, excluded_resources: mixed} $entregada */
    $entregada = require base_path('config/headless.php');
    config()->set('headless.allowed_resources', $entregada['allowed_resources']);
    config()->set('headless.excluded_resources', $entregada['excluded_resources']);

    // Sin llamar al registrador: lo que cuenta es lo que enganchó el arranque.
    expect(rebuildEnganchadoA(OnboardingTour::class))->toBeFalse()
        ->and(rebuildEnganchadoA(User::class))->toBeFalse()
        ->and(rebuildEnganchadoA(HeadlessApiToken::class))->toBeFalse();

    $publicados = slugsPublicadosEnElEsquema($this);
    $permitidos = is_array($entregada['allowed_resources']) ? $entregada['allowed_resources'] : [];

    // Nada fuera de la lista declarada (un recurso nuevo del panel, p. ej. cobros, no aparece solo).
    expect(array_diff($publicados, $permitidos))->toBe([])
        ->and($publicados)
        ->not->toContain('onboarding-tours')
        ->not->toContain('users')
        ->not->toContain('activities')
        ->not->toContain('headless-api-tokens');
});
```

   Nota: el último test viaja al proyecto generado y sigue válido cuando el proyecto declare su lista (exige
   «publicado ⊆ permitido»). La igualdad estricta con `[]` es del scaffold y la fija el test de Generador de la
   Tarea 2. El test del arranque vuelve a llamar `AppServiceProvider::boot()` una vez; si `boot()` no tolera esa segunda
   llamada en testing (excepción ajena a este cambio), NO cambies el provider para acomodarlo: `bloqueo.md` con el
   error literal.

   Registrar el rojo (debe fallar porque `ObservadoresDeRebuild` no existe y porque hoy la lista vacía publica todo;
   si falla por un error de sintaxis del test, NO lo reescribas: `bloqueo.md` con el error literal):
   `bash $S/verificar.sh headless-lista-permitida 1 --rojo 'TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh allowlist tests/Feature/HeadlessListaPermitidaTest.php'`

2. **`FilamentResourceInspector::isExposed()`** queda con esta semántica exacta (firma igual, privada):
   ```php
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
   ```
   Actualizar el docblock de la clase (`:13-17`): ya no «publica sin configuración manual»; descubre los Resources y
   **publica solo los de `headless.allowed_resources`** (fallo cerrado). Nada más cambia en el archivo.

3. **Registro del observador.** Nuevo `app/Services/HeadlessApi/ObservadoresDeRebuild.php`:
   ```php
   <?php

   declare(strict_types=1);

   namespace App\Services\HeadlessApi;

   use App\Observers\AutoHeadlessRebuildObserver;

   /**
    * Engancha el observador de rebuild SOLO a los modelos de recursos publicados
    * (headless.allowed_resources menos headless.excluded_resources). Un modelo
    * privado del panel nunca dispara un rebuild del sitio público.
    */
   final class ObservadoresDeRebuild
   {
       public function __construct(private readonly FilamentResourceInspector $inspector) {}

       public function registrar(): void
       {
           // Un modelo con dos descriptores publicados se engancha una sola vez.
           $modelos = array_unique(array_map(
               static fn (array $descriptor): string => $descriptor['model_class'],
               array_values($this->inspector->discover()),
           ));

           foreach ($modelos as $modelo) {
               if ($this->yaEnganchado($modelo)) {
                   continue;
               }

               $modelo::observe(AutoHeadlessRebuildObserver::class);
           }
       }

       /**
        * Idempotente sin estado propio: mira los listeners del dispatcher del
        * modelo (cambia con cada instancia de la app, así que no hay caché que
        * se filtre entre tests ni entre arranques).
        *
        * @param  class-string<\Illuminate\Database\Eloquent\Model>  $modelo
        */
       private function yaEnganchado(string $modelo): bool
       {
           $eventos = $modelo::getEventDispatcher();

           if (! $eventos instanceof \Illuminate\Events\Dispatcher) {
               return false;
           }

           $crudos = $eventos->getRawListeners()["eloquent.created: {$modelo}"] ?? [];

           return in_array(AutoHeadlessRebuildObserver::class.'@created', $crudos, true);
       }
   }
   ```
   En `AppServiceProvider::registrarObservadoresHeadless()` (`:311-319`) el cuerpo pasa a ser
   `$this->app->make(ObservadoresDeRebuild::class)->registrar();` y su docblock (`:306-310`) dice que engancha solo los
   modelos de recursos publicados por la lista permitida. Quitar los `use` que queden sin uso
   (`AutoHeadlessRebuildObserver`, `FilamentResourceInspector`, si ya no se usan en el archivo; comprobar con grep) y
   agregar `use App\Services\HeadlessApi\ObservadoresDeRebuild;`. Nada más cambia en el provider.

4. **Config y tests existentes.**
   - `config/headless.php:39-47`: `excluded_resources` igual; `allowed_resources` sigue `[]` literal (sin `env()`),
     con un comentario encima que diga: fallo cerrado; solo se publica (schema, resources y rebuild) lo que esté acá por
     su slug canónico; vacío = nada publicado; `excluded_resources` resta aunque esté permitido; publicar un recurso es
     un cambio de código revisado, nunca una variable de entorno; el scaffold no trae recursos públicos.
   - `tests/Feature/HeadlessApiAutoEndpointsTest.php`: en el `beforeEach` (`:15-21`) agregar
     `config()->set('headless.allowed_resources', ['onboarding-tours']);`. En el test «dispara automáticamente el
     rebuild…» (`:311`), después de los `config()->set` y antes de crear el tour, agregar
     `app(\App\Services\HeadlessApi\ObservadoresDeRebuild::class)->registrar();` (o con `use` arriba). Nada más.
   - `tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php`: en el `beforeEach` (`:21-27`) agregar
     `config()->set('headless.allowed_resources', ['onboarding-tours']);` y luego
     `app(ObservadoresDeRebuild::class)->registrar();` (con su `use`). Nada más.
   - Si al correr la suite Feature completa otro test falla porque dependía de la publicación implícita, la corrección
     es declarar `allowed_resources` (y registrar el observador si lo necesita) **en ese test**; nunca abrir el código de
     producción. Anotar cada uno en el mensaje de commit.

5. **Verde:**
   - `bash $S/verificar.sh headless-lista-permitida 1 'TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh allowlist tests/Feature/HeadlessListaPermitidaTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/HeadlessRebuildOutboxAtomicidadTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessRebuildWebhookTest.php tests/Feature/HeadlessRebuildOutboxRelevoTest.php tests/Feature/HeadlessRebuildOutboxReintentosTest.php tests/Feature/HeadlessRebuildOutboxSkipLockedTest.php tests/Feature/HeadlessRebuildOutboxComandoTest.php'`
     → `exit=0`, 0 failed (los 11 tests nuevos pasan).
   - `bash $S/verificar.sh headless-lista-permitida 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `exit=0`.
   - `bash $S/verificar.sh headless-lista-permitida 1 'TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh allowlist --pint'`
     → `exit=0` (si Pint reformatea, commitear el formato).
6. Commit local: `git commit --only -- <los archivos de esta tarea>`, mensaje en español, p. ej.
   «fix(headless): publica solo los recursos de la lista permitida (fallo cerrado)». Sin `Co-Authored-By`.

Criterios de aceptación: recurso no listado → ausente del schema, 404 `resource_not_found` en index y show, sin
observador; listado → presente y con observador; listado y excluido → ausente; lista vacía o no-arreglo → nada;
alias no canónico → nada; `extra_models` sujetos a la lista; un segundo descriptor del mismo modelo (probado con `extra_models`) no se publica por arrastre y el observador se engancha una sola vez por modelo aunque se registre dos veces; el arranque (`AppServiceProvider::boot`) engancha según la lista; la config entregada publica ⊆ su lista y nada del panel.

## Tarea 2: el proyecto generado nace sin recursos publicados, y la documentación del cambio rompiente

Archivos (solo estos): `tests/Generador/HeadlessNaceSinRecursosPublicadosTest.php` (nuevo), `CHANGELOG.md`,
`README.md`, `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md`, `docs/CONTRATO-CMS-ASTRO.md`.

1. Test (no viaja al proyecto generado; `tests/Generador` está excluido por `generador/Operaciones/Exclusiones.php:100`).
   Contenido exacto de `tests/Generador/HeadlessNaceSinRecursosPublicadosTest.php`:

```php
<?php

declare(strict_types=1);

/*
 * El scaffold no trae recursos públicos por diseño: sus Resources (usuarios,
 * auditoría, tokens headless, tours de onboarding) son del panel. Por eso todo
 * proyecto generado nace con la lista permitida de la API headless vacía y sin
 * variable de entorno que la abra: publicar un recurso es un cambio de código.
 */
it('el scaffold entrega la API headless con la lista permitida vacía y literal', function (): void {
    $fuente = (string) file_get_contents(base_path('config/headless.php'));

    expect($fuente)->toMatch("/'allowed_resources'\\s*=>\\s*\\[\\s*\\]\\s*,/")
        ->and($fuente)->not->toContain('HEFESTO_HEADLESS_ALLOWED_RESOURCES');

    /** @var array{allowed_resources: mixed} $config */
    $config = require base_path('config/headless.php');

    expect($config['allowed_resources'])->toBe([]);
});
```

   Este test pasa ya con la Tarea 1 (no hay rojo que registrar: es un candado contra la regresión). Registrar:
   `bash $S/verificar.sh headless-lista-permitida 2 './vendor/bin/pest tests/Generador/HeadlessNaceSinRecursosPublicadosTest.php'` → `exit=0`.

2. Documentación (texto en español, sin inventar comandos ni versiones):
   - `CHANGELOG.md`, bajo `## Sin publicar`, primera subsección nueva:
     `### Rompiente: la API headless solo publica la lista permitida (fallo cerrado)`. Debe decir: qué cambió (antes
     se publicaba todo Resource no excluido y una lista no vacía ignoraba la exclusión; ahora solo
     `headless.allowed_resources`, por slug canónico, y la exclusión resta); que el observador de rebuild sigue la
     misma lista; que un proyecto generado nace con la lista vacía; y **qué hacer en un sistema ya generado**:
     (a) traerse `isExposed()`/`slugsDeConfig()` del inspector, `ObservadoresDeRebuild` y el cambio de
     `AppServiceProvider`; (b) poner en `allowed_resources` los slugs canónicos que el frontend Astro consume hoy
     (los de `frontend-astro`/`getStaticPaths()`), y nada más; (c) comprobar con `GET /api/v1/schema` que solo salen
     esos; (d) los tests que dependían de la publicación implícita declaran la lista en su `beforeEach`; (e) un
     proyecto que no actualice queda publicando todo lo no excluido.
   - `README.md` sección «API headless y CMS dinámico» (`:251-264`): cambiar «Los recursos Filament pueden exponerse
     automáticamente» por la regla nueva (se descubren automáticamente pero solo se publican los de
     `allowed_resources`; vacío = nada; la exclusión resta; publicar es un cambio de código).
   - `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md:18`: misma corrección en una frase.
   - `docs/CONTRATO-CMS-ASTRO.md`: junto a `:6` (`GET /api/v1/schema`), una línea: el esquema lista solo los recursos
     de `headless.allowed_resources`.
3. Commit local con `git commit --only -- <archivos de esta tarea>`, mensaje en español. Sin `Co-Authored-By`.

## Tarea 3: verificación integral (sin cambios de código)

Ningún archivo nuevo ni modificado. Antes de cada suite: `awk '/MemAvailable/{exit !($2>8000000)}' /proc/meminfo`
(≥ 8 GB libres; si no, esperar). Una suite a la vez. Si algo sale rojo por causa de este cambio, volver a la tarea que
corresponde; si es ajeno y preexistente, comprobarlo contra `origin/develop` y dejarlo escrito en `verificacion.txt`.

Contenedores de prueba propios de este carril (ya corren): `hefesto-allowlist-pruebas-mariadb` y
`hefesto-allowlist-pruebas-redis` (red `hefesto-allowlist-pruebas`, alias `db` y `redis`). NO usar ningún otro
contenedor de base y NUNCA los `scaffold-laravel-filament-pwa-*` ni los de `hefesto-portal-*`.

- `bash $S/verificar.sh headless-lista-permitida final './vendor/bin/pest --testsuite=Generador'` → `exit=0`, 0 failed.
- `bash $S/verificar.sh headless-lista-permitida final 'TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh allowlist --testsuite=Unit'` → `exit=0`.
- `bash $S/verificar.sh headless-lista-permitida final 'TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh allowlist --testsuite=Feature'` → `exit=0`, 0 failed.
- `bash $S/verificar.sh headless-lista-permitida final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `exit=0`.
- `bash $S/verificar.sh headless-lista-permitida final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh headless-lista-permitida final 'universal-pattern-detector --with-semgrep .'` → `exit=0`.
- Proyecto generado (lo que de verdad nace de `scaffold new`). El token se pasa solo en el entorno del comando,
  nunca impreso ni escrito; `GH_TOKEN` de la cuenta `buguenocesar92`; nunca `gh auth switch`:
  ```bash
  G=/tmp/ai-worktrees/gen-allowlist; rm -rf "$G"; mkdir -p "$G"
  COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user buguenocesar92)\"}}" php bin/scaffold new "Allowlist Prueba" "$G" --shared=hefesto --no-up --no-git --no-assets
  ```
  Si el generado no trae `vendor/`, `composer -d $P install --no-interaction --no-progress` con el mismo
  `COMPOSER_AUTH` en el entorno. Registrar:
  `bash $S/verificar.sh headless-lista-permitida final 'P=/tmp/ai-worktrees/gen-allowlist/allowlist-prueba; grep -Eq "'"'"'allowed_resources'"'"'[[:space:]]*=>[[:space:]]*\[[[:space:]]*\]," $P/config/headless.php && test -f $P/tests/Feature/HeadlessListaPermitidaTest.php && test -f $P/app/Services/HeadlessApi/ObservadoresDeRebuild.php && test ! -e $P/tests/Generador/HeadlessNaceSinRecursosPublicadosTest.php && TEST_AISLADO_DB=hefesto-allowlist-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local $P/tools/dev/test-aislado.sh allowgen'`
  → `exit=0`, 0 failed. El generado no tiene `.git` (`--no-git`): `test-aislado.sh` imprime
  `fatal: no es un repositorio git` y sigue (usa el `vendor/` propio del generado). Comprobado: en
  `tools/dev/test-aislado.sh:54` el `git rev-parse` falla DENTRO de `$(dirname "$(…)")` y el estado de la asignación es
  el de `dirname` (0), así que `set -e` no corta; así corrió el 21-nov la suite de un generado `--no-git`
  (`~/Dev/reports/personal/evidencia-hefesto-scaffold-integracion-20261121/suite-generado-final.log`: primera línea
  `fatal: …`, luego 841 passed). Esta comprobación de la Tarea 3 (generar y correr la suite del generado) es la que
  prueba la generación; el test de Generador de la Tarea 2 es un candado sobre la plantilla que se copia. Si el directorio del slug no es
  `allowlist-prueba`, ajustar `P` y dejarlo escrito en `verificacion.txt`.
- `git status --porcelain` limpio al terminar (salvo `.superpowers/`, ignorado).

## Fuera de alcance

- `~/Dev/personal/calify-fit-api`, `hefesto-portal`, cotizador y cualquier otro proyecto ya generado (otro carril
  arregla la exposición puntual; acá solo se documenta qué deben cambiar).
- `AutoFilamentApiController`, rutas, middleware, tokens, `writable_resources`, `publication_filters`, OpenAPI
  (`schemas/openapi/headless-v1.json` y su copia del preset), el preset `astro-react` y su `snapshot.json`.
- Agregar una variable de entorno para la lista permitida.
- `composer.json`/`composer.lock`, Dockerfile, workflows de CI, la skill del arquitecto.

PLAN_LISTO
