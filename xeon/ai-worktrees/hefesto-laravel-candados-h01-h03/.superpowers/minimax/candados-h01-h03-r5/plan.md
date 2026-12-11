# Plan candados-h01-h03-r3 — tres candados que dan verde sin detectar lo que prometen

Repo: `hefesto-laravel-candados` (entidad Hefesto). Worktree `~/ai-worktrees/hefesto-laravel-candados-h01-h03-r3`,
rama `feature/candados-h01-h03-r3` desde `origin/develop` @ `641ef01`. Origen: auditoría
`~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-candados-20261201.md`, hallazgos ALTA H-01, H-02, H-03.

Línea base medida antes de planificar: `./vendor/bin/pest` → 161 passed (585 assertions).
Versiones instaladas: laravel/framework v13.45.0, filament/filament v5.12.4, pestphp/pest v4.7.8,
nikic/php-parser v5.10.0 (hoy solo transitivo, vía phpunit/php-code-coverage).

## Estado al re-sellar (r4, 2-dic)

Este plan es el de `candados-h01-h03-r3` (sellado sobre 042d912), re-sellado como `candados-h01-h03-r4` con la verificación final adaptada al régimen del 2-dic. Las Tareas 1 a 4 ya están construidas en estos commits de la rama `feature/candados-h01-h03-r3` (PR #17):
- 0cfa2ef security(candados): NingunResourceSinAutorizacion exige cada habilidad del CRUD que Filament consulta
- fdd1078 security(candados): SeedersSinCredencialesEnProduccion analiza el árbol sintáctico
- 2feb51b security(candados): NadieEmiteCookieDeRecordar analiza las llamadas de acceso
- 1988e70 docs(candados): CHANGELOG de H-01..H-03
- 7bf0f36 style(candados): pint en NingunResourceSinAutorizacion
El rojo de cada tarea quedó registrado en `candados-h01-h03-r3/verificacion.txt`. Allí también quedó `pint --test` en exit 1 por tres archivos de tests copiados literalmente del plan: se agrega la Tarea 5 (solo formato). En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Estado al re-sellar (r5, 2-dic)

Este plan es el de `candados-h01-h03-r4` (sellado sobre 5adde84), re-sellado como `candados-h01-h03-r5` con la verificación final adaptada al régimen del 2-dic. No se reconstruye código. Las tareas ya están construidas en estos commits de la rama `feature/candados-h01-h03-r3-rb` (PR #21):
- 9c3c281 security(candados): NingunResourceSinAutorizacion exige cada habilidad del CRUD que Filament consulta
- e8e75f6 security(candados): SeedersSinCredencialesEnProduccion analiza el árbol sintáctico
- 629ada1 security(candados): NadieEmiteCookieDeRecordar analiza las llamadas de acceso
- abda38c docs(candados): CHANGELOG de H-01..H-03
- 522814c style(candados): pint en NingunResourceSinAutorizacion
- f69d82e style(candados): formato de pint en los tests de H-01..H-03
El rojo de cada tarea quedó registrado en `candados-h01-h03-r4/verificacion.txt`. En este slug se registran desde cero los verdes puntuales de cada tarea y la verificación final.

## Diagnóstico

### H-01 `NingunResourceSinAutorizacion`
- `src/Candados/NingunResourceSinAutorizacion.php:82`: basta `Gate::getPolicyFor($modelo) !== null` para pasar.
- `src/Candados/NingunResourceSinAutorizacion.php:86` y `:130-139`: basta que el Resource sobreescriba `canViewAny()`.
- Filament 5 (`vendor/filament/filament/src/helpers.php`, `get_authorization_response()`): con
  `$shouldCheckPolicyExistence = true` (valor por omisión del Resource) solo consulta la policy si
  `method_exists($policy, $accion)`; si no existe el método y el panel no es estricto, cae a `callBeforeCallbacks` y
  devuelve `Response::allow()`. `Resources/Resource/Concerns/HasAuthorization.php`: `canEdit` → `update`, `canDelete` →
  `delete`, `canDeleteAny` → `deleteAny`, `canCreate` → `create`, `canView` → `view`, `canRestore(Any)` /
  `canForceDelete(Any)` → `restore(Any)` / `forceDelete(Any)`; `$shouldSkipAuthorization = true` concede todo.
- La propia fixture «que cumple» `tests/Fixtures/App/Policies/PoliticaDeOtroModeloDePaquete.php:12-18` solo tiene
  `viewAny()`, y `tests/Fixtures/App/Filament/Resources/ResourceSinPolicyConCanViewAnyPropio.php:20-23` solo
  sobreescribe `canViewAny()`: las dos son el caso defectuoso real y hoy el test las da por correctas
  (`tests/Candados/NingunResourceSinAutorizacionTest.php:24-29` y `:45-49`). Se reclasifican: dejan de ser «cumple».

### H-02 `SeedersSinCredencialesEnProduccion`
- `src/Candados/SeedersSinCredencialesEnProduccion.php:26` `SIEMBRA = 'Hash::make('` y `:65`: sin esa cadena el seeder
  se salta. No ve `User::factory()->create()` (el `DatabaseSeeder` por omisión de Laravel 11+: la contraseña
  `password` la pone la factory y la hashea el cast), `bcrypt(`, `'password' => 'secreto'`, `DB::table()->insert`.
- `:40` `GUARDIAS` y `:125-144`: la guardia es la mera PRESENCIA de la cadena en el archivo, en cualquier sentido:
  invertida (`if (app()->environment('production')) { siembra }`), sin cortar el flujo, o en un comentario.
- `:152-171`: la lista se acepta sin mirar el `!` ni qué hace el `if`.

### H-03 `NadieEmiteCookieDeRecordar`
- `src/Candados/NadieEmiteCookieDeRecordar.php:26-31`: cuatro regex. `\$\w+\s*,` exige una variable simple seguida de
  coma como primer argumento, así que no ven `Auth::login($user, true)` (posicional),
  `Auth::attempt([...], $request->filled('remember'))` (array literal),
  `Auth::attempt($this->only([...]), $this->remember)` (el `LoginForm` de Breeze-Livewire),
  `Auth::loginUsingId($id, true)` ni `remember: $variable`.
- Los mensajes que hoy exige `tests/Candados/NadieEmiteCookieDeRecordarTest.php:24-26` se conservan literalmente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de causa (pasar de buscar texto a analizar el
  árbol sintáctico o el comportamiento real de Filament) dentro de la clase de cada candado; no hay tres variantes
  intercambiables ni acoplamiento probado que justifique una abstracción. El parseo con `nikic/php-parser` se repite en
  dos clases: dos usos no justifican extraer un helper.

## Reglas para el constructor (obligatorias)

- Los tests de aceptación de abajo se copian **literalmente**. No se cambian, no se renombran, no se borran casos de
  los `->with([...])`. Si uno parece incorrecto, escribir `bloqueo.md` con el motivo, no editarlo.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` (debe fallar) → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` (verde) → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`), **sin `Co-Authored-By` ni atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  prohibido editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree
  (incluida la skill `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`.
- **Prohibido docker** y cualquier inspección de contenedores o procesos ajenos (`docker inspect`, `ps e`, `/proc/*/environ`).
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores.
- **Prohibido editar `verificacion.txt` a mano**: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: `./vendor/bin/pest` (Pest 4) con los comandos literales de este plan; nada de cambiar
  de runner, de `phpunit.xml` ni de opciones para hacer pasar un test.

## Tarea 1 — H-01: el candado exige cada habilidad del CRUD que Filament consulta

Comportamiento de Filament 5.12.4 (el instalado) que fija el diseño, verificado en
`vendor/filament/filament/src/Resources/Resource/Concerns/HasAuthorization.php`:
- `getAuthorizationResponse()` devuelve `allow()` si `shouldSkipAuthorization()`; si no, `get_authorization_response()`.
- Solo `getCreateAuthorizationResponse`, `getEditAuthorizationResponse` y `getViewAuthorizationResponse` consultan un
  override de `canCreate()`/`canEdit()`/`canView()` (`getAuthorizationResponseUsingMethodOverride`, que solo puede
  DENEGAR). `canViewAny()` se consulta por `canAccess()`. **`canDelete()`, `canDeleteAny()`, `canRestore*()` y
  `canForceDelete*()` sobreescritos NO se consultan nunca**: `DeleteAction` y compañía llaman a
  `getDeleteAuthorizationResponse()` etc., que van directo a la policy. Sobreescribir esos `can*()` no autoriza nada.
- Por eso, sin policy, la autorización a mano legítima de esas habilidades es sobreescribir
  `get{X}AuthorizationResponse()` (o `getAuthorizationResponse()` entero).
- Los Resources registrados como `MiResource::make('clave')` van a `$panel->getResourceConfigurations()`, no a
  `getResources()` (`Panel/Concerns/HasComponents.php:466-477`); Filament los une así (`:624-630`).

Archivos:
- `src/Candados/NingunResourceSinAutorizacion.php` (modificar)
- `tests/Candados/NingunResourceSinAutorizacionTest.php` (reemplazar entero por el de abajo)
- `tests/Fixtures/App/Policies/PoliticaDeOtroModeloDePaquete.php` (modificar: las seis habilidades)
- `tests/Fixtures/App/Policies/PoliticaSoloViewAny.php` (nuevo: el defecto real)
- `tests/Fixtures/App/Filament/Resources/ResourceSinPolicyConCanViewAnyPropio.php` (solo docblock: pasa a «No cumple»)
- `tests/Fixtures/App/Filament/Resources/ResourceQueAutorizaTodoAMano.php` (nuevo)
- `tests/Fixtures/App/Filament/Resources/ResourceQueSobreescribeCanDelete.php` (nuevo: la trampa de Filament 5)
- `tests/Fixtures/App/Filament/Resources/ResourceSinComprobarPolicy.php` (nuevo)
- `tests/Fixtures/App/Filament/Resources/ResourceConPapelera.php` (nuevo)
- `tests/Fixtures/App/Filament/Resources/ResourceQueSaltaLaAutorizacion.php` (nuevo)
- `tests/Fixtures/App/Models/ModeloConPapelera.php` (nuevo)

Fixtures (cuerpo exacto de las clases; cada archivo con `declare(strict_types=1);`, el namespace de su carpeta,
los `use` que correspondan y un docblock en español como las fixtures vecinas):

```php
// tests/Fixtures/App/Policies/PoliticaDeOtroModeloDePaquete.php — CUMPLE: las seis del CRUD
class PoliticaDeOtroModeloDePaquete
{
    public function viewAny(): bool { return true; }
    public function view(): bool { return true; }
    public function create(): bool { return true; }
    public function update(): bool { return true; }
    public function delete(): bool { return true; }
    public function deleteAny(): bool { return true; }
}

// tests/Fixtures/App/Policies/PoliticaSoloViewAny.php — NO CUMPLE: el patrón que hoy pasa en verde
class PoliticaSoloViewAny
{
    public function viewAny(): bool { return true; }
}

// tests/Fixtures/App/Models/ModeloConPapelera.php
class ModeloConPapelera extends Model
{
    use SoftDeletes;
    protected $table = 'modelos_con_papelera';
    protected $guarded = [];
}

// tests/Fixtures/App/Filament/Resources/ResourceConPapelera.php
class ResourceConPapelera extends Resource
{
    protected static ?string $model = ModeloConPapelera::class;
}

// tests/Fixtures/App/Filament/Resources/ResourceQueSaltaLaAutorizacion.php
class ResourceQueSaltaLaAutorizacion extends Resource
{
    protected static ?string $model = OtroModeloDePaquete::class;
    protected static bool $shouldSkipAuthorization = true;
}

// tests/Fixtures/App/Filament/Resources/ResourceSinComprobarPolicy.php — CUMPLE: Gate::inspect deniega lo no definido
class ResourceSinComprobarPolicy extends Resource
{
    protected static ?string $model = ModeloDePaquete::class;
    protected static bool $shouldCheckPolicyExistence = false;
}

// tests/Fixtures/App/Filament/Resources/ResourceQueSobreescribeCanDelete.php — NO CUMPLE (sin policy)
// canDelete()/canDeleteAny() devuelven false, pero Filament 5 nunca los consulta.
class ResourceQueSobreescribeCanDelete extends Resource
{
    protected static ?string $model = ModeloDePaquete::class;
    public static function canViewAny(): bool { return true; }
    public static function canView(Model $record): bool { return true; }
    public static function canCreate(): bool { return true; }
    public static function canEdit(Model $record): bool { return true; }
    public static function canDelete(Model $record): bool { return false; }
    public static function canDeleteAny(): bool { return false; }
}

// tests/Fixtures/App/Filament/Resources/ResourceQueAutorizaTodoAMano.php — CUMPLE sin policy
class ResourceQueAutorizaTodoAMano extends Resource
{
    protected static ?string $model = ModeloDePaquete::class;
    public static function canViewAny(): bool { return true; }
    public static function canView(Model $record): bool { return true; }
    public static function canCreate(): bool { return true; }
    public static function canEdit(Model $record): bool { return true; }
    public static function getDeleteAuthorizationResponse(Model $record): Response { return Response::deny(); }
    public static function getDeleteAnyAuthorizationResponse(): Response { return Response::deny(); }
}
```
(`Model` = `Illuminate\Database\Eloquent\Model`, `Response` = `Illuminate\Auth\Access\Response`.)

Test de aceptación — reemplaza entero `tests/Candados/NingunResourceSinAutorizacionTest.php`:

```php
<?php

declare(strict_types=1);

use Filament\Facades\Filament;
use Filament\Resources\ResourceConfiguration;
use Hefesto\Candados\Candados\NingunResourceSinAutorizacion;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceConPapelera;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceConPolicyRegistrada;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceQueAutorizaTodoAMano;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceQueSaltaLaAutorizacion;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceQueSobreescribeCanDelete;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceSinComprobarPolicy;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceSinPolicyConCanViewAnyPropio;
use Hefesto\Candados\Tests\Fixtures\App\Filament\Resources\ResourceSinPolicyNiCanViewAny;
use Hefesto\Candados\Tests\Fixtures\App\Models\ModeloConPapelera;
use Hefesto\Candados\Tests\Fixtures\App\Models\ModeloDePaquete;
use Hefesto\Candados\Tests\Fixtures\App\Models\OtroModeloDePaquete;
use Hefesto\Candados\Tests\Fixtures\App\Models\Usuario;
use Hefesto\Candados\Tests\Fixtures\App\Policies\PoliticaDeOtroModeloDePaquete;
use Hefesto\Candados\Tests\Fixtures\App\Policies\PoliticaSoloViewAny;
use Illuminate\Support\Facades\Gate;
use PHPUnit\Framework\AssertionFailedError;

/**
 * Sin modo estricto, Filament concede toda habilidad que la policy no
 * declara (helpers.php, get_authorization_response(): si el método no existe
 * cae a Response::allow()). Por eso no basta con que haya una policy: tiene que
 * tener cada método que las páginas y acciones del Resource consultan.
 */
function fallaDelCandadoDeResources(): string
{
    try {
        (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
    } catch (AssertionFailedError $falla) {
        return $falla->getMessage();
    }

    throw new AssertionFailedError('el candado quedó en verde: no detectó el Resource sin autorización real');
}

it('pasa cuando la policy registrada cubre las seis habilidades del CRUD', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaDeOtroModeloDePaquete::class);
    Filament::getCurrentOrDefaultPanel()->resources([ResourceConPolicyRegistrada::class]);

    (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
});

it('H-01: marca en rojo una policy registrada sin update ni delete, que Filament de verdad deja pasar', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaSoloViewAny::class);
    Filament::getCurrentOrDefaultPanel()->resources([ResourceConPolicyRegistrada::class]);

    // El hueco es real: con la policy incompleta, quien pasa viewAny edita y borra.
    $this->actingAs(Usuario::factory()->make());
    expect(ResourceConPolicyRegistrada::canEdit(new OtroModeloDePaquete))->toBeTrue()
        ->and(ResourceConPolicyRegistrada::getDeleteAuthorizationResponse(new OtroModeloDePaquete)->allowed())->toBeTrue();

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceConPolicyRegistrada::class)
        ->and($mensaje)->toContain(PoliticaSoloViewAny::class)
        ->and($mensaje)->toContain('«view»')
        ->and($mensaje)->toContain('«create»')
        ->and($mensaje)->toContain('«update»')
        ->and($mensaje)->toContain('«delete»')
        ->and($mensaje)->toContain('«deleteAny»')
        ->and($mensaje)->not->toContain('«viewAny»');
});

it('H-01: también revisa los Resources registrados con ::make() (ResourceConfiguration)', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaSoloViewAny::class);
    Filament::getCurrentOrDefaultPanel()->resources([ResourceConfiguration::make(ResourceConPolicyRegistrada::class, 'otra')]);

    expect(fallaDelCandadoDeResources())->toContain(ResourceConPolicyRegistrada::class);
});

it('H-01: marca en rojo un Resource sin policy que solo sobreescribe canViewAny()', function (): void {
    Filament::getCurrentOrDefaultPanel()->resources([ResourceSinPolicyConCanViewAnyPropio::class]);

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceSinPolicyConCanViewAnyPropio::class)
        ->and($mensaje)->toContain(ModeloDePaquete::class)
        ->and($mensaje)->toContain('«update»')
        ->and($mensaje)->toContain('«delete»')
        ->and($mensaje)->not->toContain('«viewAny»');
});

it('H-01: sobreescribir canDelete() no autoriza nada en Filament 5 y el candado no lo acepta', function (): void {
    Filament::getCurrentOrDefaultPanel()->resources([ResourceQueSobreescribeCanDelete::class]);

    // canDelete() dice false, pero DeleteAction pregunta a getDeleteAuthorizationResponse().
    $this->actingAs(Usuario::factory()->make());
    expect(ResourceQueSobreescribeCanDelete::getDeleteAuthorizationResponse(new ModeloDePaquete)->allowed())->toBeTrue();

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceQueSobreescribeCanDelete::class)
        ->and($mensaje)->toContain('«delete»')
        ->and($mensaje)->toContain('«deleteAny»')
        ->and($mensaje)->not->toContain('«update»')
        ->and($mensaje)->not->toContain('«viewAny»');
});

it('detecta un Resource sin policy y sin canViewAny propio, nombrando el Resource y el modelo', function (): void {
    Filament::getCurrentOrDefaultPanel()->resources([ResourceSinPolicyNiCanViewAny::class]);

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceSinPolicyNiCanViewAny::class)
        ->and($mensaje)->toContain(ModeloDePaquete::class)
        ->and($mensaje)->toContain('«viewAny»');
});

it('pasa cuando el Resource sin policy autoriza a mano lo que Filament de verdad consulta', function (): void {
    Filament::getCurrentOrDefaultPanel()->resources([ResourceQueAutorizaTodoAMano::class]);

    (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
});

it('pasa con checkPolicyExistence(false): Gate deniega lo que no está definido', function (): void {
    Filament::getCurrentOrDefaultPanel()->resources([ResourceSinComprobarPolicy::class]);

    $this->actingAs(Usuario::factory()->make());
    expect(ResourceSinComprobarPolicy::canEdit(new ModeloDePaquete))->toBeFalse();

    (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
});

it('con SoftDeletes exige también restore, restoreAny, forceDelete y forceDeleteAny', function (): void {
    Gate::policy(ModeloConPapelera::class, PoliticaDeOtroModeloDePaquete::class);
    Filament::getCurrentOrDefaultPanel()->resources([ResourceConPapelera::class]);

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceConPapelera::class)
        ->and($mensaje)->toContain('«restore»')
        ->and($mensaje)->toContain('«restoreAny»')
        ->and($mensaje)->toContain('«forceDelete»')
        ->and($mensaje)->toContain('«forceDeleteAny»')
        ->and($mensaje)->not->toContain('«delete»');
});

it('H-01: un método de policy no público no cubre la habilidad', function (): void {
    $politica = new class
    {
        public function viewAny(): bool { return true; }
        public function view(): bool { return true; }
        public function create(): bool { return true; }
        private function update(): bool { return false; }
        public function delete(): bool { return true; }
        public function deleteAny(): bool { return true; }
    };
    Gate::policy(OtroModeloDePaquete::class, $politica::class);
    Filament::getCurrentOrDefaultPanel()->resources([ResourceConPolicyRegistrada::class]);

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain('«update»')
        ->and($mensaje)->not->toContain('«delete»');
});

it('pasa con una policy incompleta si el panel activa strictAuthorization(): ahí Filament lanza en vez de conceder', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaSoloViewAny::class);
    Filament::getCurrentOrDefaultPanel()
        ->strictAuthorization()
        ->resources([ResourceConPolicyRegistrada::class]);

    // La exención es real: en modo estricto Filament falla cerrado ante el método que falta
    // (vendor/filament/filament/src/helpers.php, get_authorization_response).
    $this->actingAs(Usuario::factory()->make());
    expect(fn () => ResourceConPolicyRegistrada::getDeleteAuthorizationResponse(new OtroModeloDePaquete))
        ->toThrow(\LogicException::class, 'Strict authorization mode is enabled')
        ->and(fn () => ResourceConPolicyRegistrada::getEditAuthorizationResponse(new OtroModeloDePaquete))
        ->toThrow(\LogicException::class, 'Strict authorization mode is enabled');

    (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
});

it('marca en rojo un Resource que se salta la autorización, aunque el panel sea estricto', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaDeOtroModeloDePaquete::class);
    Filament::getCurrentOrDefaultPanel()
        ->strictAuthorization()
        ->resources([ResourceQueSaltaLaAutorizacion::class]);

    $mensaje = fallaDelCandadoDeResources();

    expect($mensaje)->toContain(ResourceQueSaltaLaAutorizacion::class)
        ->and($mensaje)->toContain('skipAuthorization');
});

it('no marca en rojo un panel sin Resources', function (): void {
    (new NingunResourceSinAutorizacion)->todoResourceAutorizaDeVerdad();
});

// --- Lista explícita opcional: modelo => policy exacta ---------------------

it('con lista explícita, pasa cuando el modelo resuelve a la policy exacta esperada', function (): void {
    Gate::policy(OtroModeloDePaquete::class, PoliticaDeOtroModeloDePaquete::class);

    (new NingunResourceSinAutorizacion(politicasExactas: [
        OtroModeloDePaquete::class => PoliticaDeOtroModeloDePaquete::class,
    ]))->lasPoliticasExactasEstanRegistradas();
});

it('con lista explícita, detecta un modelo que no resuelve a ninguna policy', function (): void {
    expect(fn () => (new NingunResourceSinAutorizacion(politicasExactas: [
        ModeloDePaquete::class => PoliticaDeOtroModeloDePaquete::class,
    ]))->lasPoliticasExactasEstanRegistradas())
        ->toThrow(AssertionFailedError::class, ModeloDePaquete::class);
});
```

Contrato de la implementación (`src/Candados/NingunResourceSinAutorizacion.php`; firma pública sin cambios):

```php
/**
 * habilidad de la policy => [método get*AuthorizationResponse del Resource, can*() que Filament SÍ consulta o null]
 */
private const array HABILIDADES = [
    'viewAny' => ['getViewAnyAuthorizationResponse', 'canViewAny'],
    'view' => ['getViewAuthorizationResponse', 'canView'],
    'create' => ['getCreateAuthorizationResponse', 'canCreate'],
    'update' => ['getEditAuthorizationResponse', 'canEdit'],
    'delete' => ['getDeleteAuthorizationResponse', null],
    'deleteAny' => ['getDeleteAnyAuthorizationResponse', null],
];
/** Solo si el modelo usa SoftDeletes (class_uses_recursive). */
private const array HABILIDADES_DE_PAPELERA = [
    'restore' => ['getRestoreAuthorizationResponse', null],
    'restoreAny' => ['getRestoreAnyAuthorizationResponse', null],
    'forceDelete' => ['getForceDeleteAuthorizationResponse', null],
    'forceDeleteAny' => ['getForceDeleteAnyAuthorizationResponse', null],
];
```
Algoritmo de `todoResourceAutorizaDeVerdad()`:
1. Por cada `Filament::getPanels()`, los Resources son
   `array_unique([...$panel->getResources(), ...array_map(fn (ResourceConfiguration $c): string => $c->getResource(), $panel->getResourceConfigurations())])`.
2. Por cada Resource con `class_exists`: si `$resource::shouldSkipAuthorization()` es `true` → fallo que nombra el
   Resource y contiene la palabra `skipAuthorization`; se pasa al siguiente. **Esto va antes del paso 3.**
3. Si `$panel->isAuthorizationStrict()` → el Resource se da por bueno (Filament lanza `LogicException` ante un método
   ausente: falla cerrado). Si `$resource::shouldCheckPolicyExistence()` es `false` → también (Gate deniega lo no
   definido).
4. `$policy = Gate::getPolicyFor($modelo)`. Habilidades exigidas = `HABILIDADES` + `HABILIDADES_DE_PAPELERA` si
   `in_array(SoftDeletes::class, class_uses_recursive($modelo), true)`.
5. Una habilidad está cubierta si: `$policy !== null && method_exists($policy, $habilidad) && (new \ReflectionMethod($policy, $habilidad))->isPublic()`
   (un método privado o protegido no lo invoca Gate; crítica de Copilot ronda 3); o el Resource declara su
   propio `getAuthorizationResponse` o su propio `get*AuthorizationResponse` de esa habilidad; o la habilidad tiene
   `can*()` consultado (no `null`) y el Resource lo declara. «Declarar» = `method_exists` y
   `ReflectionMethod::getDeclaringClass()->getName() !== Filament\Resources\Resource::class` (generaliza el actual
   `declaraSuPropioCanViewAny`).
6. Si falta alguna, UN fallo por Resource que nombre: el Resource, el modelo, la policy resuelta (su clase, o «ninguna
   policy»), y cada habilidad faltante escrita **entre comillas latinas `«habilidad»`** (es lo que miran los tests;
   ninguna otra parte del mensaje puede contener `«` seguido de un nombre de habilidad). Debe decir que Filament
   concede (`Response::allow()`), que sobreescribir `canDelete()`/`canDeleteAny()`/`canRestore*()`/`canForceDelete*()`
   no autoriza nada en Filament 5, y cómo arreglarlo: métodos en la policy, `get*AuthorizationResponse()` en el
   Resource, o `->strictAuthorization()` en el panel.
7. `Assert::assertSame([], $fallos, …)` al final, incondicional (como hoy).
- Actualizar el docblock de la clase con lo anterior (incluida la frase «Verifica que cada habilidad que Filament
  consulta tenga quien la decida; no prueba que la decisión sea correcta: eso es tarea de los tests de cada policy»), y el texto del `it()` de `registrar()` (hoy «…o autoriza con su
  propio canViewAny()») por: `'todo Resource de Filament autoriza cada habilidad que Filament consulta (policy, get*AuthorizationResponse() o panel estricto)'`.
  `lasPoliticasExactasEstanRegistradas()` no cambia.

Verificación:
- Rojo (con fixtures y test ya escritos, antes del código):
  `bash $S/verificar.sh candados-h01-h03-r5 1 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/NingunResourceSinAutorizacionTest.php'`
- Verde: `bash $S/verificar.sh candados-h01-h03-r5 1 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/NingunResourceSinAutorizacionTest.php'`
  → 15 passed, 0 failed.

Criterios de aceptación: el archivo pasa entero; la policy solo-`viewAny`, el Resource solo-`canViewAny`, el que
sobreescribe `canDelete()`, el `::make()` y el que salta la autorización quedan en rojo; la policy completa, el Resource
que autoriza con `get*AuthorizationResponse()`, `checkPolicyExistence(false)` y el panel estricto quedan en verde.

## Tarea 2 — H-02: el candado de seeders analiza el código, no busca cadenas

Archivos:
- `composer.json`: agregar a `require`, en orden alfabético (`sort-packages: true`: entre `laravel/framework` y
  `pestphp/pest`), `"nikic/php-parser": "^5.0"` (hoy llega transitivo vía phpunit/php-code-coverage; el paquete pasa a
  usarlo en `src/`, así que se declara). NO correr `composer update`: v5.10.0 ya está instalada y `composer.lock` está en
  `.gitignore` (no se versiona). Comprobar con `composer validate --no-check-publish`.
- `src/Candados.php:81-84`: `seedersSinCredencialesEnProduccion(?string $rutaDeSeeders = null, array $modelosConCredenciales = ['User', 'Usuario'])`
  reenvía el segundo parámetro al constructor (con `@param list<string>`).
- `src/Candados/SeedersSinCredencialesEnProduccion.php` (reescribir la detección)
- `tests/Candados/SeedersSinCredencialesEnProduccionTest.php` (AGREGAR al final el bloque de abajo; no tocar lo existente)

Test de aceptación — agregar al final de `tests/Candados/SeedersSinCredencialesEnProduccionTest.php`:

```php
/*
 * H-02 (auditoría 2026-12-01): solo se reconocía `Hash::make(` como siembra y
 * bastaba que la cadena `environment('production')` apareciera en cualquier
 * parte, aunque fuera para sembrar justo en producción o en un comentario.
 */
function directorioDeSeedersH02(array $archivos): string
{
    $ruta = sys_get_temp_dir().'/seeders-h02-'.uniqid();
    mkdir($ruta);

    foreach ($archivos as $nombre => $codigo) {
        file_put_contents($ruta.'/'.$nombre, $codigo);
    }

    return $ruta;
}

function seederH02(string $clase, string $cuerpo, string $extra = ''): string
{
    return "<?php\nnamespace Database\\Seeders;\nuse App\\Models\\User;\nuse Illuminate\\Database\\Seeder;\n"
        ."use Illuminate\\Support\\Facades\\DB;\nuse Illuminate\\Support\\Facades\\Hash;\n"
        ."use Illuminate\\Support\\Facades\\Hash as Cifrado;\n"
        ."class {$clase} extends Seeder\n{\n    public function run(): void\n    {\n{$cuerpo}\n    }\n{$extra}\n}\n";
}

it('H-02: detecta el DatabaseSeeder por omisión de Laravel y la guardia invertida (casos reales de la auditoría)', function (): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02([
        'DatabaseSeeder.php' => seederH02('DatabaseSeeder', "User::factory()->create(['name' => 'Test User', 'email' => 'test@example.com']);"),
        'AdminSeeder.php' => seederH02('AdminSeeder', "if (app()->environment('production')) {\n    User::create(['email' => 'admin@example.test', 'password' => Hash::make('admin')]);\n}"),
    ]));

    expect(fn () => $candado->ningunSeederSiembraCredencialesSinExcluirProduccion())
        ->toThrow(AssertionFailedError::class, 'siembran credenciales también en producción: AdminSeeder.php, DatabaseSeeder.php');
});

it('H-02: detecta cada forma de sembrar una credencial sin excluir producción', function (string $cuerpo): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02(['DemoSeeder.php' => seederH02('DemoSeeder', $cuerpo)]));

    expect(fn () => $candado->ningunSeederSiembraCredencialesSinExcluirProduccion())
        ->toThrow(AssertionFailedError::class, 'siembran credenciales también en producción: DemoSeeder.php');
    expect(fn () => $candado->laGuardiaDeEntornoVaAntesDeLaPrimeraContrasena())
        ->toThrow(AssertionFailedError::class, 'DemoSeeder.php: siembra una contraseña antes de mirar el entorno');
})->with([
    'factory del modelo User' => ["User::factory()->create(['email' => 'admin@example.test']);"],
    'factory del modelo Usuario' => ["\\App\\Models\\Usuario::factory()->count(3)->create();"],
    'UserFactory::new()' => ["\\Database\\Factories\\UserFactory::new()->create();"],
    'bcrypt' => ["\$clave = bcrypt('secreto');"],
    'password_hash' => ["\$clave = password_hash('secreto', PASSWORD_BCRYPT);"],
    'app(hash)->make' => ["\$clave = app('hash')->make('secreto');"],
    'Hash con alias' => ["\$clave = Cifrado::make('secreto');"],
    'password en claro con cast hashed' => ["User::create(['email' => 'a@example.test', 'password' => 'secreto']);"],
    'DB::table insert' => ["DB::table('users')->insert(['email' => 'a@example.test', 'password' => 'x']);"],
    'asignación a ->password' => ["\$u = new User;\n\$u->password = 'secreto';\n\$u->save();"],
    'setAttribute password' => ["\$u = new User;\n\$u->setAttribute('password', 'secreto');"],
    'guardia invertida' => ["if (app()->environment('production')) { User::create(['password' => Hash::make('admin')]); }"],
    'lista negada que siembra' => ["if (! app()->environment(['local'])) { \$c = Hash::make('admin'); }"],
    'isProduction que siembra' => ["if (app()->isProduction()) { \$c = Hash::make('admin'); }"],
    'comodín que también es producción' => ["if (app()->environment('prod*', 'local')) { \$c = Hash::make('admin'); }"],
    'nullsafe no corta en producción' => ["if (\$this->app?->isProduction()) { return; }\n\$c = Hash::make('admin');"],
    'guardia solo en un comentario' => ["// if (app()->isProduction()) { return; }\n\$c = Hash::make('admin');"],
    'guardia que no corta el flujo' => ["if (app()->isProduction()) { logger('producción'); }\n\$c = Hash::make('admin');"],
]);

it('H-02: la guardia que llega después de la siembra es guardia tardía', function (): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02(['DemoSeeder.php' => seederH02(
        'DemoSeeder',
        "\$c = Hash::make('admin');\nif (app()->isProduction()) { return; }",
    )]));

    expect(fn () => $candado->laGuardiaDeEntornoVaAntesDeLaPrimeraContrasena())
        ->toThrow(AssertionFailedError::class, 'DemoSeeder.php: siembra una contraseña antes de mirar el entorno');
});

it('H-02: un método privado que siembra y se llama antes de la guardia sigue en rojo', function (string $llamada): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02(['DemoSeeder.php' => seederH02(
        'DemoSeeder',
        "{$llamada}\nif (app()->isProduction()) { return; }\n\$this->sembrar();",
        "    private function sembrar(): void\n    {\n        User::create(['password' => Hash::make('demo')]);\n    }\n",
    )]));

    expect(fn () => $candado->ningunSeederSiembraCredencialesSinExcluirProduccion())
        ->toThrow(AssertionFailedError::class, 'siembran credenciales también en producción: DemoSeeder.php');
})->with([
    'con $this antes de la guardia' => ['$this->sembrar();'],
    'con self:: antes de la guardia, aunque $this llegue después' => ['self::sembrar();'],
    'con static:: antes de la guardia' => ['static::sembrar();'],
    'dentro de la rama de producción' => ['if (app()->isProduction()) { $this->sembrar(); }'],
]);

it('H-02: acepta las guardias que de verdad excluyen producción, sin falsos positivos', function (string $cuerpo, string $extra = ''): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02(['DemoSeeder.php' => seederH02('DemoSeeder', $cuerpo, $extra)]));

    $candado->ningunSeederSiembraCredencialesSinExcluirProduccion();
    $candado->laGuardiaDeEntornoVaAntesDeLaPrimeraContrasena();

    expect(true)->toBeTrue();
})->with([
    'return temprano con isProduction' => ["if (app()->isProduction()) { return; }\nUser::factory()->create();"],
    'return temprano sin llaves' => ["if (App::environment('production')) return;\n\$c = bcrypt('demo');"],
    'throw temprano' => ["if (app()->environment('production')) { throw new \\RuntimeException('no en producción'); }\nUser::create(['password' => 'demo']);"],
    'abort_if' => ["abort_if(app()->isProduction(), 403);\n\$c = Hash::make('demo');"],
    'throw_unless con lista' => ["throw_unless(app()->environment(['local', 'testing']), \\RuntimeException::class);\n\$c = Hash::make('demo');"],
    'bloque positivo con lista' => ["if (app()->environment(['local', 'testing'])) { User::factory()->create(); }"],
    'bloque con isLocal' => ["if (app()->isLocal()) { \$c = Hash::make('demo'); }"],
    'elseif local' => ["if (app()->runningUnitTests()) { logger('x'); } elseif (app()->environment('local')) { \$c = Hash::make('demo'); }"],
    'bloque con isProduction negado' => ["if (! app()->isProduction()) { \$c = Hash::make('demo'); }"],
    'rama else de isProduction' => ["if (app()->isProduction()) { logger('nada'); } else { \$c = Hash::make('demo'); }"],
    'comparación estricta con production' => ["if (app()->environment() === 'production') { return; }\n\$c = Hash::make('demo');"],
    'método privado llamado tras la guardia' => [
        "if (app()->isProduction()) { return; }\n\$this->sembrar();",
        "    private function sembrar(): void\n    {\n        User::create(['password' => Hash::make('demo')]);\n    }\n",
    ],
    'método privado llamado con self:: tras la guardia' => [
        "if (app()->isProduction()) { return; }\nself::sembrar();",
        "    private static function sembrar(): void\n    {\n        User::create(['password' => Hash::make('demo')]);\n    }\n",
    ],
    'factory de un modelo sin credenciales' => ["\\App\\Models\\Categoria::factory(10)->create();"],
    'clave password con un booleano' => ["\$opciones = ['password' => false, 'email' => true];"],
]);

it('H-02: un seeder que no se puede analizar falla nombrando el archivo', function (): void {
    $candado = new SeedersSinCredencialesEnProduccion(directorioDeSeedersH02(['RotoSeeder.php' => "<?php\nclass RotoSeeder {\n"]));

    expect(fn () => $candado->ningunSeederSiembraCredencialesSinExcluirProduccion())
        ->toThrow(AssertionFailedError::class, 'RotoSeeder.php');
});

it('H-02: la lista de modelos con credenciales es configurable y se respeta', function (): void {
    $directorio = directorioDeSeedersH02(['AdminSeeder.php' => seederH02(
        'AdminSeeder',
        "\\App\\Models\\Administrador::factory()->create();",
    )]);

    (new SeedersSinCredencialesEnProduccion($directorio))->ningunSeederSiembraCredencialesSinExcluirProduccion();

    expect(fn () => (new SeedersSinCredencialesEnProduccion($directorio, ['User', 'Administrador']))->ningunSeederSiembraCredencialesSinExcluirProduccion())
        ->toThrow(AssertionFailedError::class, 'siembran credenciales también en producción: AdminSeeder.php');
});
```

Los tests existentes del archivo **siguen pasando sin cambios**, en particular:
- `detecta el seeder que siembra credenciales sin mirar nunca el entorno` sobre `tests/Fixtures/NoCumple/database/seeders`
  espera el mensaje que contiene `siembran credenciales también en producción: SinGuardiaSeeder.php`: por eso el
  primer método NO lista los archivos cuya siembra sin proteger es **tardía** (ver contrato) — `GuardiaTardiaSeeder.php`
  lo caza el segundo método.
- Una lista que incluye `production` o `staging` (`environment(['production'])`, `environment(['local', 'production'])`,
  `environment('local', 'production')`) **no** es guardia (se mantiene 0.1.1; es conservador a propósito).

Contrato de la implementación (firmas públicas, constructor y nombres de los dos `it()` de `registrar()` sin cambios
salvo el segundo parámetro opcional nuevo):
- Constructor: `public function __construct(private readonly ?string $rutaDeSeeders = null, private readonly array $modelosConCredenciales = ['User', 'Usuario'])` (con `@param list<string>`).
- Parsear cada `*.php` con `(new PhpParser\ParserFactory)->createForNewestSupportedVersion()`; recorrer con
  `PhpParser\NodeVisitor\NameResolver` y `PhpParser\NodeVisitor\ParentConnectingVisitor`. Error de parseo →
  `Assert::fail` con el nombre del archivo.
- «Clase llamada X» = el nombre resuelto es `X` o termina en `\X` (con NameResolver, un alias `Hash as Cifrado` resuelve a
  `Illuminate\Support\Facades\Hash`).
- **Siembra** (cualquiera de estos nodos):
  - `StaticCall` `make` sobre clase llamada `Hash`; `MethodCall` `make` cuyo `var` es `FuncCall` `app` con primer
    argumento string `hash`;
  - `FuncCall` `bcrypt` o `password_hash`;
  - `ArrayItem` con clave `String_` igual a `password` cuyo valor NO es `ConstFetch` `true`/`false`/`null`;
  - `Assign` cuyo lado izquierdo es `PropertyFetch`/`NullsafePropertyFetch` llamado `password`;
  - `MethodCall` `setAttribute` con primer argumento string `password`;
  - `StaticCall` `factory` sobre clase cuyo último segmento está en `$modelosConCredenciales`;
  - `StaticCall` `new` sobre clase cuyo último segmento es `<modelo>Factory` con `<modelo>` en `$modelosConCredenciales`.
- **Llamada de entorno válida**: `MethodCall` o `StaticCall` (NUNCA `NullsafeMethodCall`) con nombre
  `environment`/`isProduction`/`isLocal`, receptor cualquiera.
- **esProduccion(expr)** (verdadera en producción): `isProduction()` sin argumentos; `environment('production')` con UN
  solo argumento string exactamente `production`; `Identical`/`Equal` entre `environment()` sin argumentos (o
  `FuncCall` `config('app.env')`) y el string `production`, en cualquier lado; `BooleanNot(x)` con `noProduccion(x)`;
  `BooleanOr` con algún lado esProduccion; `BooleanAnd` con los dos lados esProduccion.
- **noProduccion(expr)** (falsa en producción): `isLocal()` sin argumentos; `environment(...)` cuyos argumentos son todos
  strings literales (sueltos o un único array literal), al menos uno, ninguno igual a `production` ni `staging` y
  **ninguno con `*`** (Laravel usa `Str::is`: `prod*` también es producción); `NotIdentical`/`NotEqual` entre
  `environment()`/`config('app.env')` y `production`; `BooleanNot(x)` con `esProduccion(x)`; `BooleanAnd` con algún lado
  noProduccion; `BooleanOr` con los dos lados noProduccion.
- **Sentencia de corte** (early exit): un `If_` cuyo `cond` es esProduccion, sin `elseifs`, y cuyas `stmts` terminan en
  `Return_` o en `Expression` de `Throw_`; o una `Expression` de `FuncCall` `abort_if`/`throw_if` con primer argumento
  esProduccion, o `abort_unless`/`throw_unless` con primer argumento noProduccion.
- **Una siembra está protegida** si, subiendo por sus ancestros, se cumple alguna:
  1. está en las `stmts` de un `If_` o de un `ElseIf_` cuyo `cond` es noProduccion;
  2. está en el `Else_` de un `If_` cuyo `cond` es esProduccion;
  3. en alguna lista de sentencias que la contiene, una sentencia ANTERIOR es una sentencia de corte;
  4. el ancestro es un `ClassMethod` distinto de `run` y TODAS las llamadas a ese método en la misma clase —
     `$this->m(…)`, `self::m(…)`, `static::m(…)` y `NombreDeLaClase::m(…)` — (al menos una) están protegidas por 1-3
     o recursivamente por 4 (con conjunto de visitados; **un ciclo resuelve a NO protegida**, falla cerrado).
     Ninguna llamada → no protegida. Los nombres de métodos, funciones y clases se comparan sin distinguir mayúsculas
     (`strtolower`), como hace PHP.
  Los comentarios no son nodos: una guardia comentada no cuenta.
- **Siembra tardía**: no protegida, pero en alguna lista de sentencias que la contiene hay una sentencia de corte
  POSTERIOR.
- `ningunSeederSiembraCredencialesSinExcluirProduccion()`: lista (ordenada por nombre de archivo) los archivos con al
  menos una siembra no protegida y **no tardía**; mensaje `'siembran credenciales también en producción: '.implode(', ', $archivos)`.
- `laGuardiaDeEntornoVaAntesDeLaPrimeraContrasena()`: los archivos con al menos una siembra no protegida (tardía o no),
  una línea por archivo `"{$archivo}: siembra una contraseña antes de mirar el entorno"`; la aserción
  `assertSame([], …)` sigue incondicional después del bucle.
- Docblock de la clase actualizado: qué cuenta como siembra y como guardia; que cada seeder se protege a sí mismo (una
  guardia en `DatabaseSeeder` no cubre al seeder que llama con `$this->call()`); que `isProduction()` no excluye
  `staging` (comportamiento heredado).

Verificación:
- Rojo: `bash $S/verificar.sh candados-h01-h03-r5 2 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/SeedersSinCredencialesEnProduccionTest.php'`
- Verde: `bash $S/verificar.sh candados-h01-h03-r5 2 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/SeedersSinCredencialesEnProduccionTest.php'`
  → 0 failed (todos los casos de los `->with()` incluidos).

Criterios de aceptación: todo el archivo verde, incluidos los tests previos sin modificar.

## Tarea 3 — H-03: el candado de la cookie de recordar analiza las llamadas

Archivos:
- `src/Candados/NadieEmiteCookieDeRecordar.php` (reescribir la detección; constructor, `registrar()` y el método público
  sin cambios de firma)
- `tests/Candados/NadieEmiteCookieDeRecordarTest.php` (AGREGAR al final el bloque de abajo; no tocar lo existente)

Test de aceptación — agregar al final de `tests/Candados/NadieEmiteCookieDeRecordarTest.php`:

```php
/*
 * H-03 (auditoría 2026-12-01): las regex exigían `$variable,` como primer
 * argumento y `remember: true` literal. Las formas más comunes de pedir la
 * cookie pasaban en verde, incluida la del Login de Filament 5 copiado.
 */
function directorioConLoginH03(string $codigo): string
{
    $dir = sys_get_temp_dir().'/app-h03-'.uniqid();
    mkdir($dir);
    file_put_contents($dir.'/Login.php', "<?php\nuse Illuminate\\Support\\Facades\\Auth as Acceso;\n{$codigo}\n");

    return $dir;
}

it('H-03: detecta las formas posicionales y con array de pedir la cookie (casos reales de la auditoría)', function (string $codigo, string $descripcion): void {
    $candado = new NadieEmiteCookieDeRecordar([directorioConLoginH03($codigo)]);

    expect(fn () => $candado->ningunCodigoDelSistemaVuelveAPedirLaCookieDeRecordar())
        ->toThrow(AssertionFailedError::class, 'Login.php → '.$descripcion);
})->with([
    'Auth::login posicional' => ['Auth::login($user, true);', 'Auth::login($usuario, true) con segundo argumento'],
    'auth()->login posicional' => ['auth()->login($u, true);', 'Auth::login($usuario, true) con segundo argumento'],
    'Auth con alias' => ['Acceso::login($u, true);', 'Auth::login($usuario, true) con segundo argumento'],
    'Auth::guard()->login con variable' => ['Auth::guard("web")->login($u, $recordar);', 'Auth::login($usuario, true) con segundo argumento'],
    'Auth::loginUsingId posicional' => ['Auth::loginUsingId($id, true);', 'Auth::loginUsingId($id, true) con segundo argumento'],
    'attempt con array literal' => ['Auth::attempt(["email" => $e, "password" => $p], $request->filled("remember"));', 'Auth::attempt($credenciales, …) con segundo argumento'],
    'LoginForm de Breeze-Livewire' => ['Auth::attempt($this->only(["email", "password"]), $this->remember);', 'Auth::attempt($credenciales, …) con segundo argumento'],
    'guard() de Laravel UI' => ['$this->guard()->attempt($this->credentials($request), $request->filled("remember"));', '->attempt($credenciales, …) con segundo argumento'],
    'guard de Fortify como propiedad' => ['$this->guard->login($user, $request->filled("remember"));', 'Auth::login($usuario, true) con segundo argumento'],
    'Login de Filament 5 copiado' => ['$authGuard = Filament::auth();' . "\n" . '$authGuard->attemptWhen($credentials, [fn () => true], $data["remember"] ?? false);', '->attemptWhen(…, …, $recordar) con tercer argumento'],
    'app(auth)->login' => ['app("auth")->login($u, true);', 'Auth::login($usuario, true) con segundo argumento'],
    'guard en una propiedad con otro nombre' => ['$this->sessionGuard->login($u, true);', 'Auth::login($usuario, true) con segundo argumento'],
    'argumentos desempaquetados' => ['Auth::login(...[$user, true]);', 'Auth::login($usuario, true) con segundo argumento'],
    'remember con nombre y variable' => ['Auth::login($u, remember: $request->remember);', 'Auth::login(…, remember: true)'],
    'attemptWhen con tercer argumento' => ['Auth::attemptWhen($c, [fn () => true], true);', '->attemptWhen(…, …, $recordar) con tercer argumento'],
    'boolean con argumento nombrado' => ['$r = $request->boolean(key: "remember");', "\$request->boolean('remember')"],
]);

it('H-03: no marca las llamadas que no piden la cookie', function (string $codigo): void {
    (new NadieEmiteCookieDeRecordar([directorioConLoginH03($codigo)]))->ningunCodigoDelSistemaVuelveAPedirLaCookieDeRecordar();

    expect(true)->toBeTrue();
})->with([
    'Auth::login sin recordar' => ['Auth::login($user);'],
    'Auth::login con false' => ['Auth::login($user, false);'],
    'attempt con false' => ['Auth::attempt($credenciales, false);'],
    'remember: false' => ['Auth::login($user, remember: false);'],
    'attempt de un solo argumento' => ['Auth::attempt($this->only(["email", "password"]));'],
    'attemptWhen sin tercer argumento' => ['Filament::auth()->attemptWhen($c, [fn () => true]);'],
    'RateLimiter::attempt' => ['RateLimiter::attempt("enviar:".$id, 5, fn () => true);'],
    'cliente externo con login de dos argumentos' => ['$ftp->login("usuario", "clave");'],
    'remember con nombre en una llamada que no es de acceso' => ['$cache->put("k", 1, remember: true);'],
    'la llamada solo en un comentario' => ['// Auth::login($user, true);'],
]);

it('H-03: un archivo que no se puede analizar falla nombrando el archivo', function (): void {
    $candado = new NadieEmiteCookieDeRecordar([directorioConLoginH03('function (')]);

    expect(fn () => $candado->ningunCodigoDelSistemaVuelveAPedirLaCookieDeRecordar())
        ->toThrow(AssertionFailedError::class, 'Login.php');
});
```

Contrato de la implementación:
- Parsear cada `*.php` de los directorios con `createForNewestSupportedVersion()` y `NameResolver`; error de parseo →
  `Assert::fail` nombrando el archivo con `nombreLegible()`.
- Descripciones (constantes, textos EXACTOS):
  - `NOMBRADO = 'Auth::login(…, remember: true)'`
  - `LOGIN = 'Auth::login($usuario, true) con segundo argumento'`
  - `LOGIN_POR_ID = 'Auth::loginUsingId($id, true) con segundo argumento'`
  - `ATTEMPT_ESTATICO = 'Auth::attempt($credenciales, …) con segundo argumento'`
  - `ATTEMPT = '->attempt($credenciales, …) con segundo argumento'`
  - `ATTEMPT_WHEN = '->attemptWhen(…, …, $recordar) con tercer argumento'`
  - `LEE_EL_CAMPO = "\$request->boolean('remember')"`
- «Falso literal» = `ConstFetch` cuyo nombre en minúsculas es `false`. Todo otro valor (variable, `true`, llamada,
  `?? false`) cuenta como pedir la cookie.
- **Métodos de acceso**: `login`, `loginUsingId`, `attempt`, `attemptWhen`.
- **Receptor de autenticación** de una llamada:
  - `StaticCall` sobre una clase cuyo nombre resuelto es `Illuminate\Support\Facades\Auth` o termina en `Auth` (alias
    incluido, gracias a `NameResolver`);
  - `MethodCall`/`NullsafeMethodCall` cuyo `var` es: (a) `FuncCall` `auth`, o `FuncCall` `app` con primer argumento
    string `auth` o `ClassConstFetch` de una clase que termina en `Guard` o `StatefulGuard`; (b) `MethodCall`/
    `StaticCall`/`NullsafeMethodCall` llamado `auth` o `guard`; (c) `Variable`/`PropertyFetch`/
    `NullsafePropertyFetch`/`StaticPropertyFetch` cuyo nombre, en minúsculas, contiene `auth` o `guard`
    (`$authGuard`, `$this->sessionGuard`, `$this->auth`).
- Por cada llamada (método, estática o nullsafe) a un **método de acceso**, UN hallazgo como máximo, en este orden:
  1. si tiene un argumento con nombre `remember` que no es falso literal → `NOMBRADO` (cualquier receptor; solo
     métodos de acceso, así `remember:` en otra llamada no cuenta);
  2. si el receptor es de autenticación y algún argumento está desempaquetado (`...`) → el texto del método
     (`login`→`LOGIN`, `loginUsingId`→`LOGIN_POR_ID`, `attempt`→`ATTEMPT_ESTATICO`/`ATTEMPT`, `attemptWhen`→`ATTEMPT_WHEN`);
  3. receptor de autenticación, `login`, posicional índice 1 no falso → `LOGIN`;
  4. ídem `loginUsingId` → `LOGIN_POR_ID`;
  5. ídem `attempt` → `ATTEMPT_ESTATICO` si es `StaticCall` (sobre `Auth`), si no `ATTEMPT`;
  6. ídem `attemptWhen` con posicional índice 2 no falso → `ATTEMPT_WHEN`.
- Aparte (se conserva de 0.1.1): toda llamada `MethodCall` o `NullsafeMethodCall` a `boolean` cuyo primer argumento
  posicional, o el argumento con nombre `key`, es el string `remember` → `LEE_EL_CAMPO`.
- Los argumentos se leen con `$llamada->getRawArgs()` filtrando `PhpParser\Node\Arg` (nunca `getArgs()`, que lanza con
  un first-class callable `Auth::login(...)`; una llamada first-class no es hallazgo). Nombres comparados sin distinguir
  mayúsculas.
- Formato de cada hallazgo `nombreLegible($archivo).' → '.$descripcion`; sin duplicados
  (`array_values(array_unique(...))`); mensaje final igual que hoy.
- Docblock de la clase actualizado (qué llamadas mira y por qué el receptor importa: `RateLimiter::attempt`,
  `$ftp->login`; y que la garantía se acota a los directorios analizados, sin componentes Volt de
  `resources/views/livewire/**`).

Verificación:
- Rojo: `bash $S/verificar.sh candados-h01-h03-r5 3 --rojo 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/NadieEmiteCookieDeRecordarTest.php'`
- Verde: `bash $S/verificar.sh candados-h01-h03-r5 3 'XDEBUG_MODE=off ./vendor/bin/pest tests/Candados/NadieEmiteCookieDeRecordarTest.php'`
  → 0 failed.

Criterios de aceptación: todo el archivo verde, incluidos los cuatro tests previos sin modificar (sus mensajes exactos).

## Tarea 4 — CHANGELOG y verificación completa

Archivos: `CHANGELOG.md` (sección `## [Sin publicar]`, subsección `### Seguridad`, una viñeta por candado: qué
detecta ahora y que puede poner en rojo suites que antes pasaban; nombrar la nueva dependencia directa
`nikic/php-parser`). No tocar la versión: la sube el release.

## Tarea 5 — Formato de Pint en los tests copiados del plan

Solo formato, sin cambiar ninguna aserción: `~/bin/carga-segura candados-h01-h03-r4-pint -- ./vendor/bin/pint tests/Candados/NingunResourceSinAutorizacionTest.php tests/Candados/SeedersSinCredencialesEnProduccionTest.php tests/Candados/NadieEmiteCookieDeRecordarTest.php`.
Comprobar con `git diff -w --stat` que solo cambian espacios, comillas y llaves. Commit `style(candados): formato de pint en los tests de H-01..H-03` con `--only` de esos tres archivos.
Verificación: `bash $S/verificar.sh candados-h01-h03-r5 5 './vendor/bin/pint --test'` → exit 0.

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y «Pest + PHPStan + Pint + audit (8.5)»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #21 en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh candados-h01-h03-r5 final 'gh pr checks 21 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 21 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 21 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos):
```bash
bash $S/verificar.sh candados-h01-h03-r5 final './vendor/bin/pint --test'
bash $S/verificar.sh candados-h01-h03-r5 final 'composer audit'
bash $S/verificar.sh candados-h01-h03-r5 final '~/bin/carga-segura candados-h01-h03-r5-rtf -- red-team-fuzzer .'
bash $S/verificar.sh candados-h01-h03-r5 final '~/bin/carga-segura candados-h01-h03-r5-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Crítica del plan (registro)

- Copilot (zona sensible; regla vigente de dev-8a), ronda 1 sobre la v3: OBJECIONES con 6 puntos. Aplicado: (2) test
  de que `$modelosConCredenciales` se respeta (un `Administrador::factory()` pasa con la lista por omisión y falla con
  `['User', 'Administrador']`); (3) el docblock de `NingunResourceSinAutorizacion` aclara que el candado verifica que
  cada habilidad consultada por Filament tenga quien la decida (policy o override), no que la decisión sea correcta:
  eso lo prueban las policies de cada sistema. Ya cubierto: (4) llamada al mismo helper antes y después de la guardia
  (casos `self::`/`$this` del dataset «método privado… sigue en rojo»). No aplicado, con motivo: (1) `isProduction()`
  sin excluir staging es el contrato heredado de 0.1.1 y el nombre del candado es «en producción»; sigue en Fuera de
  alcance; (5) Volt sigue en Fuera de alcance (la garantía de H-03 se acota a `app/` y `routes/`, y así lo dice el
  docblock); (6) `$S` y los escáneres están definidos en la skill y en el Xeon, no en los adjuntos.
- Copilot, ronda 2: OBJECIONES con 6 puntos. Aplicado: (2) el test del panel estricto demuestra que Filament lanza
  `LogicException` («Strict authorization mode is enabled») en `getDeleteAuthorizationResponse` y
  `getEditAuthorizationResponse` con la policy incompleta (verificado en `vendor/filament/filament/src/helpers.php`).
  No aplicado, con motivo: (1) `canView/canCreate/canEdit` sobreescritos SÍ autorizan en Filament 5, porque se consultan
  antes que la policy y pueden denegar; un override con lógica real es una forma legítima de autorizar, y lo que el
  candado no puede juzgar estáticamente es si esa lógica es correcta (lo dice el docblock); (4) `remember:` con nombre
  ya se limita a los métodos de acceso (`login`, `loginUsingId`, `attempt`, `attemptWhen`); un `login(…, remember:
  true)` sobre otro receptor es casi seguro autenticación y el falso negativo es peor que el falso positivo; (3), (5) y
  (6) repiten la ronda 1 y siguen con el mismo motivo.
- Copilot, ronda 3 (tope de 3 rondas alcanzado): OBJECIONES con 6 puntos. Aplicado: (2) un método de policy no público
  no cubre la habilidad (`ReflectionMethod::isPublic()`), con un test nuevo (Tarea 1 pasa a 15 tests). No aplicado, con
  motivo y en Fuera de alcance: (1) un `getAuthorizationResponse()` propio que devuelve `allow()` en un panel estricto y
  un `Gate::before` que concede: el candado no juzga la lógica de los overrides ni de los callbacks globales; (3) `throw`
  dentro de un `try/catch` que lo absorba; (4) siembra delegada a otra clase, trait o función; (5) receptores cuyo
  nombre contiene «auth» pero no son de autenticación (falso positivo aceptado frente al falso negativo); (6) repite la
  reproducibilidad.

- DeepSeek: no se envió (falso positivo del freno de secretos por los `'password' => 'x'` de los tests).
- Gemini (agy, «Gemini 4 Neon (High)», en bwrap de solo lectura), ronda 2 sobre la v2: `::make()` sin
  `$configurationClass`, conteo de tests, `composer update` innecesario, ciclos y mayúsculas en la regla 4, fachada
  `Candados`, texto del `it()`, first-class callables y `boolean` nullsafe. Incorporado en la v3.
- Gemini, ronda 1 sobre la v1, objetó: test existente de NoCumple roto por el
  nuevo contrato de H-02, `canDelete()` que Filament 5 no consulta, `ResourceConfiguration`, aserciones por subcadena,
  comodines `prod*`, `isLocal`/`elseif`/`abort_if`, nullsafe, `self::`, `UserFactory::new()`/`password_hash`/alias,
  receptor `$authGuard` del Login de Filament 5 y desempaquetado. Todo incorporado en esta versión salvo lo que figura
  en «Fuera de alcance».

## Fuera de alcance

- H-04 a H-08 (ProxiesDeConfianza, ErroresNoSalenDelPais, HigieneDeLaEtapaDeAssets, PwaSinRestosDelScaffold,
  CookieDeRecordarInerte): van en el slug aparte `candados-h04-h08` (ver `siguientes.md`).
- H-01: recorrer RelationManagers, exigir `reorder`/`replicate`, `assertNotEmpty` de Resources recorridos, y meter el
  candado en `Candados::todos()` (H-10).
- H-03: recorrer componentes Volt en `resources/views/livewire/**`; llamadas indirectas (`call_user_func`, guard guardado
  en una variable sin `auth`/`guard` en el nombre).
- H-01: overrides de `getAuthorizationResponse()` que conceden todo y `Gate::before` que concede (el candado no juzga
  la lógica). H-02: `throw` absorbido por un `try/catch` del mismo seeder; siembra delegada a otra clase, trait o función.
- H-02: `isProduction()` como guardia no excluye `staging` (comportamiento heredado de 0.1.1, la fixture Cumple lo usa);
  `environment(['production', 'staging'])` como corte sigue sin reconocerse (conservador); SQL crudo
  (`DB::insert('INSERT INTO users …')`).
- H-02: comprobación por comportamiento (correr `db:seed` con `APP_ENV=production`).
- El gemelo municipal `laravel-muni-candados` (otra entidad: no se toca desde aquí).
- Subir versión, tag y release (los hace el arquitecto tras el merge a develop).

PLAN_LISTO

## Rehecho como r2 (2-dic 04:00)
El primer constructor (slug `candados-h01-h03`, rama `feature/candados-h01-h03`) dejó en `verificacion.txt` un bloque
`VERIFICAR inicio tarea=final` (la suite con carga-segura) sin su `fin` y luego se quedó esperando ese bloque. Por la
regla de dev-8c, un inicio sin fin manda el slug a r2: se rehace aquí desde `3b2c592`.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Reglas adicionales para este constructor (mandan sobre los pasos de la Tarea 4 que impliquen carga):
- Un `verificar.sh` a la vez, nunca en paralelo ni en segundo plano; espera a que termine antes del siguiente.
- `verificacion.txt` solo crece por `verificar.sh`: nunca borrarlo, moverlo, truncarlo ni regenerarlo.
- En local, solo los tests puntuales de cada tarea y `pint --test`, con `~/bin/carga-segura`. La suite completa,
  PHPStan, composer audit y los detectores los corre el CI del PR (los registra el arquitecto en `final`).

## Rehecho como r3 (2-dic 05:00)
El constructor de r2 (sonnet) lanzó `verificar.sh` en primer plano; esperó más de 10 minutos el cupo de carga-segura
y el tiempo límite de su herramienta lo mató, dejando `VERIFICAR inicio tarea=1 rojo=1` sin `fin`. Slug a r3.
Su trabajo sin commit (tests y fixtures de la Tarea 1) quedó en el árbol: revísalo y aprovéchalo si cumple el plan.
- Lanza cada `verificar.sh` en segundo plano (run_in_background) y espera a que termine antes de seguir; nunca en
  primer plano con tiempo límite, porque la espera de cupo de carga-segura puede pasar de 10 minutos.
