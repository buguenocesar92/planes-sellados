# Plan: movimiento-cierre-defecto

Origen: hallazgos de la confirmación de seguridad del PR #6 (`feature/claude-calidad-mundial`, ya en `main`).

**Zona sensible (autorización / IDOR por fila del historial, con títulos que pueden ser nombres de personas).** La
aprobación del revisor queda PROVISIONAL y la confirma Claude (otra casa). `ARQ_REPLAN_AUTO=0`: el plan sellado no se
reescribe en ronda; un CAMBIOS se corrige en código, no editando este archivo.

Repo `buguenocesar92/hefesto-laravel-panel-base` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/panel-cierre-defecto`, rama `bugfix/claude-movimiento-cierre-defecto`, base `origin/main` @
`523cb2c` (merge del PR #6). Un commit por tarea.

Stack real (`composer.json`): PHP `^8.3`, `filament/filament ^5.12.2`, `bezhansalleh/filament-shield ~4.2.0`,
`spatie/laravel-activitylog ^4.12`, `illuminate/support ^12|^13`, Testbench `^9|^10|^11`, Pest `^3|^4`, PHPStan `^2`
nivel 8 sobre `src` sin baseline. El `vendor/` que se usa (ver Preparación) trae **Filament v5.12.4** y **Laravel
v13.45.0**; todas las líneas de `vendor/` citadas abajo se leyeron ahí.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.


## Datos de cliente: no

## Preparación (no es tarea; la hace el constructor antes de la Tarea 1)

El worktree no tiene `vendor/` ni `composer.lock` (ambos en `.gitignore`: `/vendor/` y `composer.lock`). Se reutiliza
el de `/home/cesar/ai-worktrees/calidad-hefesto-laravel-panel-base` (rama del PR #6, mismo `composer.json` byte a byte
—verificado con `diff` el 2-dic—, mismo sistema de archivos `/dev/nvme0n1p1`):

```bash
C=/home/cesar/ai-worktrees/calidad-hefesto-laravel-panel-base
test ! -e vendor && test ! -e composer.lock          # si existen, no se pisan: bloqueo.md
cmp composer.json "$C/composer.json"                 # distinto de 0 => bloqueo.md (no se resuelve nada)
cp "$C/composer.lock" composer.lock                  # ignorado por git: nunca se commitea
cp -al "$C/vendor" vendor                            # enlaces duros, NO symlink
test -f vendor/autoload.php
```

- **Nunca symlink:** el autoloader de Composer resuelve `src/` y `tests/` relativo a la ubicación real de
  `vendor/composer/`; con un symlink cargaría el `src` del otro worktree y los tests probarían otro código.
- Los enlaces duros comparten el archivo con el otro worktree: **prohibido editar cualquier cosa bajo `vendor/`**.
- Si `cp -al` fallara (enlace entre dispositivos): `~/bin/carga-segura panel-cierre-composer -- composer install
  --no-scripts --no-interaction` con el lock ya copiado (es la única forma permitida de `composer install`; nunca
  `composer update`). Si eso también falla: `bloqueo.md` con la salida literal.

**Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo: (1) tests puntuales `./vendor/bin/pest
tests/<Archivo>Test.php` (uno o varios archivos nombrados, nunca sin archivo); (2) `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`; (3) `vendor/bin/pint --test <archivos PHP del diff>`.
**Prohibido localmente:** `composer test`, `./vendor/bin/pest` sin archivo, PHPStan (`composer stan`, `phpstan
analyse`), `vendor/bin/pint` sin archivos, `composer update`, navegador, Playwright, docker. La suite completa,
PHPStan nivel 8 y Pint completo los valida el CI del PR (Verificación final).

Estilo de tests del repo (seguirlo): Pest con `it(...)`, `uses(TestCase::class)->in(__DIR__)` (`tests/Pest.php`),
Testbench con panel `prueba` por omisión (`tests/TestCase.php:50-57`), SQLite `:memory:` (`tests/TestCase.php:37-38`),
tablas creadas a mano en `beforeEach` (`tests/AlcanceEnSqlTest.php:42-80`), usuario `(new User)->forceFill(['id' =>
1])`, fixtures en `tests/Fixtures/`, precondiciones explícitas cuando el test dependería de un supuesto
(`tests/AlcanceEnSqlTest.php:179-186`).
**Ojo:** los archivos de Pest se cargan juntos en la suite completa; `tests/AlcanceEnSqlTest.php:25` y `:36` ya
declaran las funciones globales `sembrarUnoPropioBajoTreintaAjenos()` y `usarPanelCon()`. Los tests nuevos usan
nombres propios (`cierreUsarPanel`, `cierreRegistrar`, `tenancyUsarPanel`): redeclarar una función global es un
error fatal en el CI.

## Reglas de aislamiento (obligatorias)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si hiciera falta:
  `bloqueo.md` con el motivo y se detiene.
- Prohibido leer o crear archivos `.env` (de este repo o de cualquier otro), llaves o credenciales. Ningún valor de
  secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh` (es de solo anexar).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido `CARGA_MAX*`, `nice`/`ionice` o cualquier ajuste de prioridad. Nadie envuelve al constructor en
  `carga-segura`; solo el `composer install` de emergencia de la Preparación va por `~/bin/carga-segura`.
- Prohibido empujar la rama, abrir PR, crear tags o releases (lo hace el arquitecto).
- Prohibido tocar el arnés de revisión (`~/.claude/skills/**`), `base.txt`, este `plan.md` y cualquier archivo de
  otro worktree (incluido el `vendor/` enlazado).
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega
  otro. Si un comando del plan no puede correr: `bloqueo.md` con la salida literal.
- Commits solo con `git commit --only -- <rutas>`, mensaje en español, sin `Co-Authored-By` ni atribución a IA.

## Diagnóstico

Verificado contra el worktree hoy (`523cb2c`) y el `vendor/` de la Preparación.

- **H1 (ALTA en zona sensible) — vigente.** `src/Widgets/MovimientoReciente.php:91-94`: si
  `$modelo->getConnectionName() !== (new Activity)->getConnectionName()` se omite la subconsulta `whereIn('subject_id',
  idsVisibles(...))` y el tipo entra a la consulta filtrado SOLO por `subject_type` (`:89`). Lo único que queda es
  `canView()` por fila (`:109-119`). En Filament 5.12.4, `Resource::canView()` (`vendor/filament/filament/src/Resources/
  Resource/Concerns/HasAuthorization.php:242-245`) termina en `get_authorization_response()`
  (`vendor/filament/filament/src/helpers.php:60-93`): sin policy y sin modo estricto
  (`Panel/Concerns/HasAuth.php:105`, `false` por omisión) devuelve `Response::allow()` (`helpers.php:91-92`). Un
  recurso que acota solo en `getEloquentQuery()` (lo que Filament recomienda, `Resources/Resource.php:94-97`) y cuyo
  modelo vive en otra conexión muestra entonces títulos ajenos. Shield no intercepta (`super_admin.define_via_gate =
  false` por omisión). Además el `filter` de `:109-119` busca el recurso en `$recursos` (`:116`), así que tampoco ahí
  hay cierre por conexión.
- **H1b (BAJA, mismo sitio).** La comparación de `:92` es entre nombres crudos: `Activity` fija su conexión con
  `config('activitylog.database_connection')` (`vendor/spatie/laravel-activitylog/src/Models/Activity.php:52-53`),
  que por omisión es `null`; un modelo con `protected $connection = 'sqlite'` (la conexión por omisión, nombrada
  explícitamente) da `'sqlite' !== null` y hoy pierde la subconsulta. Con el cierre por defecto, esa misma comparación
  cruda lo EXCLUIRÍA del feed sin motivo. Hay que comparar nombres resueltos (`null` → `DB::getDefaultConnection()`,
  `vendor/laravel/framework/src/Illuminate/Support/Facades/DB.php:20`).
- **H1c (trampa del arreglo).** Si se filtran los recursos antes de armar el `where(function …)` (`:76-97`) y no queda
  ninguno, el closure no agrega nada y Laravel DESCARTA el `where` anidado vacío
  (`vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:2152-2157`, `if (count($query->wheres))`): la
  consulta traería TODO el historial. Hoy no pasa porque `$recursos` no vacío siempre agrega al menos un `orWhere`.
  Tampoco sirve volver temprano con `collect()`: el test del log (`tests/AlcanceEnSqlTest.php:170-207`) pone el
  historial en una conexión rota (`'rota'`) con el recurso en la por omisión; si no se consulta, no hay error que
  avisar y la tarjeta diría «Todavía no hay movimiento» con el historial caído. Solución: la consulta corre igual con
  una condición imposible (`whereRaw('0 = 1')`).
- **H2 (guardiana) — tenancy de Filament sin test propio.** `Resources/Resource.php:99-113`: con el recurso acotado
  a tenant (`isScopedToTenant()`, `true` por omisión, `Resource/Concerns/BelongsToTenant.php:32` y `:83-86`) y el
  panel con tenancy, `getEloquentQuery()` agrega el scope global de tenant
  (`BelongsToTenant.php:42-66` → `whereBelongsTo`, que compila `"<tabla>"."<fk>" in (?)`,
  `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/QueriesRelationships.php:777-781`) **solo si**
  el modelo ya tiene registrado ese scope, lo que hace `Panel::bootTenancy()` (`vendor/filament/filament/src/
  Panel.php:117-137`, vía `BelongsToTenant::registerTenancyModelGlobalScope`, `:151-168`). `idsVisibles()`
  (`MovimientoReciente.php:170-177`) usa `toBase()`, que aplica los scopes del builder: hoy el filtro de tenant SÍ
  llega a la subconsulta (por eso el test de la Tarea 2 debería pasar ya), pero nada lo prueba y un cambio en
  `idsVisibles()` (p. ej. `withoutGlobalScopes()`) lo rompería en silencio.
  Detalle para el test: con tenant activo, `observeTenancyModelCreation` (`BelongsToTenant.php:170-198`) le asigna el
  tenant actual a todo registro nuevo; por eso se siembra ANTES de `Filament::setTenant()`. Y el eager de `subject`
  también pasa por el scope global del modelo, así que el `sobre` ajeno quedaría oculto igual por esa vía: la
  aserción que distingue un regreso en `idsVisibles()` es la del SQL.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.** Es un cierre por defecto de una condición (filtrar la colección de recursos antes de
  usarla en SQL y en PHP) más un test guardián; no hay variantes de algoritmo ni tres casos que justifiquen Strategy o
  Specification. Un método privado `conexionDe()` basta.

## Tarea 1 — H1/H1b/H1c: un tipo de sujeto en otra conexión queda fuera del feed (cerrado por defecto)

**Archivos:** `src/Widgets/MovimientoReciente.php`, `tests/CierrePorDefectoTest.php` (nuevo),
`tests/Fixtures/TramiteEnOtraBase.php` (nuevo), `tests/Fixtures/TramiteEnOtraBaseResource.php` (nuevo),
`tests/Fixtures/TramiteConConexionExplicita.php` (nuevo), `tests/Fixtures/TramiteConConexionExplicitaResource.php`
(nuevo), `README.md`, `CHANGELOG.md`.

**Contrato exacto.**

1. `use Illuminate\Support\Facades\DB;` en `MovimientoReciente.php`.
2. En `cambios()`, después del `if ($recursos->isEmpty())` (`:65-67`) y antes de la consulta:

```php
            // Cerrado por defecto: la subconsulta de alcance solo puede ir en
            // la misma conexión que el historial. Un tipo de sujeto que vive en
            // otra base no se muestra, ni lo propio ni lo ajeno: sin el filtro
            // en SQL quedaría solo «canView()», y en Filament 5 un modelo sin
            // policy y sin modo estricto deja pasar cualquier registro.
            $conexionDelHistorial = self::conexionDe(new Activity);
            $admitidos = $recursos->filter(
                fn (string $recurso): bool => self::conexionDe(new ($recurso::getModel())) === $conexionDelHistorial,
            );
```

3. El `where(function (Builder $consulta) …)` recorre `$admitidos` (no `$recursos`), conserva el resto del cuerpo y
   el `orWhere` de cada tipo queda SIN el `if` de conexión: siempre `where('subject_type', …)` +
   `whereIn('subject_id', self::idsVisibles($visibles, $modelo))`. Al final del closure:

```php
                    // Sin ningún tipo admitido, un «where» anidado vacío Laravel
                    // lo descarta y la consulta traería TODO el historial. Se
                    // consulta igual (un historial caído se sigue avisando),
                    // pero sin poder devolver filas.
                    if ($admitidos->isEmpty()) {
                        $consulta->whereRaw('0 = 1');
                    }
```

   (el `use` del closure pasa a `use ($admitidos)`).
4. El `->filter(...)` de `:109-119` busca el recurso en `$admitidos`, no en `$recursos`.
5. Método privado nuevo (contrato exacto):

```php
    /**
     * El nombre real de la conexión de un modelo: «null» es la por omisión.
     *
     * Se resuelve antes de comparar: un modelo que nombra explícitamente la
     * conexión por omisión vive en la misma base que el historial, y compararlo
     * en crudo («sqlite» contra «null») lo dejaría fuera del feed sin motivo.
     */
    private static function conexionDe(Model $modelo): string
    {
        return $modelo->getConnectionName() ?? DB::getDefaultConnection();
    }
```

6. El docblock de `MARGEN_DE_FILTRO` (`:39-51`) agrega una frase: «Un recurso cuyo modelo vive en otra conexión que el
   historial no entra al feed (ver `cambios()`).»
7. `README.md`, tras la línea 18 («`canView()` sigue mandando.»), dentro del mismo ítem:
   «Un recurso cuyo modelo vive en otra conexión de base de datos que el historial de actividad no aparece en el feed
   (cerrado por defecto): ahí el alcance no puede comprobarse en SQL y la policy sola no basta.»
8. `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Corregido`, al final: «"Movimiento reciente" ya no muestra
   actividad de modelos que viven en otra conexión que el historial: antes quedaban filtrados solo por `canView()`,
   que en Filament 5 sin policy deja pasar todo (cerrado por defecto).»

PHPStan nivel 8 tiene que pasar sin `@phpstan-ignore` nuevos (lo valida el CI); si un tipo local no cierra, se ajusta
con anotaciones `@var` como las existentes, no con ignores.

**Fixture nuevo.** `tests/Fixtures/TramiteEnOtraBase.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Illuminate\Database\Eloquent\Model;

/**
 * Un trámite guardado en otra base («otra»), como el módulo de un sistema que
 * vive en una conexión aparte del historial de actividad.
 */
class TramiteEnOtraBase extends Model
{
    protected $connection = 'otra';

    protected $table = 'tramites_otra';

    protected $fillable = ['titulo', 'propietario_id'];
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteEnOtraBaseResource.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Filament\Resources\Resource;
use Illuminate\Database\Eloquent\Builder;

/**
 * Acota su listado al dueño en «getEloquentQuery()», como pide Filament, y NO
 * tiene policy ni redefine «canView()»: en Filament 5 sin modo estricto eso
 * deja pasar cualquier registro. Es el caso del hallazgo del PR #6.
 */
class TramiteEnOtraBaseResource extends Resource
{
    protected static ?string $model = TramiteEnOtraBase::class;

    public static function canViewAny(): bool
    {
        return true;
    }

    public static function getEloquentQuery(): Builder
    {
        return parent::getEloquentQuery()->where('propietario_id', auth()->id());
    }
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteConConexionExplicita.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

/** El mismo trámite, pero nombrando explícitamente la conexión por omisión de las pruebas. */
class TramiteConConexionExplicita extends Tramite
{
    protected $connection = 'sqlite';
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteConConexionExplicitaResource.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

/** «TramiteAcotadoResource» sobre el modelo que nombra la conexión por omisión. */
class TramiteConConexionExplicitaResource extends TramiteAcotadoResource
{
    protected static ?string $model = TramiteConConexionExplicita::class;
}
```

**Test de aceptación (hoy fallan los tres).** `tests/CierrePorDefectoTest.php`:

```php
<?php

use Filament\Facades\Filament;
use Filament\Panel;
use Filament\PanelRegistry;
use Hefesto\PanelBase\Tests\Fixtures\Tramite;
use Hefesto\PanelBase\Tests\Fixtures\TramiteAcotadoResource;
use Hefesto\PanelBase\Tests\Fixtures\TramiteConConexionExplicita;
use Hefesto\PanelBase\Tests\Fixtures\TramiteConConexionExplicitaResource;
use Hefesto\PanelBase\Tests\Fixtures\TramiteEnOtraBase;
use Hefesto\PanelBase\Tests\Fixtures\TramiteEnOtraBaseResource;
use Hefesto\PanelBase\Widgets\MovimientoReciente;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Spatie\Activitylog\Models\Activity;

/**
 * Registra un panel con esos recursos y lo deja como el actual.
 *
 * @param  list<class-string>  $recursos
 */
function cierreUsarPanel(string $id, array $recursos): void
{
    app(PanelRegistry::class)->register(Panel::make()->id($id)->resources($recursos));
    Filament::setCurrentPanel($id);
}

function cierreRegistrar(string $tipo, int $id): void
{
    Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => $tipo, 'subject_id' => $id]);
}

beforeEach(function () {
    // Una segunda base, como la de un módulo que vive aparte del historial.
    config()->set('database.connections.otra', ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '']);

    // Mismas tablas que «AlcanceEnSqlTest»: activitylog publica sus migraciones, no las corre.
    Schema::create('activity_log', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('log_name')->nullable();
        $tabla->text('description');
        $tabla->nullableMorphs('subject', 'subject');
        $tabla->nullableMorphs('causer', 'causer');
        $tabla->json('properties')->nullable();
        $tabla->timestamps();
        $tabla->index('log_name');
    });

    Schema::create('tramites', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('titulo');
        $tabla->unsignedBigInteger('propietario_id');
        $tabla->timestamps();
    });

    Schema::connection('otra')->create('tramites_otra', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('titulo');
        $tabla->unsignedBigInteger('propietario_id');
        $tabla->timestamps();
    });

    $this->actingAs((new User)->forceFill(['id' => 1]));
});

afterEach(function () {
    DB::disableQueryLog();
    DB::flushQueryLog();
    Schema::dropIfExists('activity_log');
    Schema::dropIfExists('tramites');
    Schema::connection('otra')->dropIfExists('tramites_otra');
    DB::purge('otra');
});

it('un tipo de sujeto en otra conexión no aparece, ni lo ajeno ni lo propio, y los demás tipos siguen', function () {
    cierreUsarPanel('cierre-mixto', [TramiteAcotadoResource::class, TramiteEnOtraBaseResource::class]);

    $propio = Tramite::create(['titulo' => 'Solicitud propia', 'propietario_id' => 1]);
    $ajeno = Tramite::create(['titulo' => 'Solicitud ajena', 'propietario_id' => 2]);
    $propioEnOtra = TramiteEnOtraBase::create(['titulo' => 'Solicitud propia en otra base', 'propietario_id' => 1]);
    $ajenoEnOtra = TramiteEnOtraBase::create(['titulo' => 'Solicitud ajena en otra base', 'propietario_id' => 2]);

    cierreRegistrar(Tramite::class, $propio->id);
    cierreRegistrar(Tramite::class, $ajeno->id);
    cierreRegistrar(TramiteEnOtraBase::class, $propioEnOtra->id);
    cierreRegistrar(TramiteEnOtraBase::class, $ajenoEnOtra->id);

    // Precondición: sin policy ni modo estricto, Filament 5 deja pasar «canView()»
    // con un registro ajeno. Si esto cambiara, el test no probaría nada.
    expect(TramiteEnOtraBaseResource::canView($ajenoEnOtra))->toBeTrue();

    expect((new MovimientoReciente)->cambios()->pluck('sobre')->all())
        // hoy: ['Solicitud ajena en otra base', 'Solicitud propia en otra base', 'Solicitud propia']
        ->toBe(['Solicitud propia']);
});

it('si ningún tipo comparte conexión con el historial, el feed queda vacío, sin error y sin traer todo', function () {
    cierreUsarPanel('cierre-solo-otra', [TramiteEnOtraBaseResource::class]);

    $propioEnOtra = TramiteEnOtraBase::create(['titulo' => 'Solicitud propia en otra base', 'propietario_id' => 1]);
    $ajenoEnOtra = TramiteEnOtraBase::create(['titulo' => 'Solicitud ajena en otra base', 'propietario_id' => 2]);
    cierreRegistrar(TramiteEnOtraBase::class, $propioEnOtra->id);
    cierreRegistrar(TramiteEnOtraBase::class, $ajenoEnOtra->id);

    DB::flushQueryLog();
    DB::enableQueryLog();

    $widget = new MovimientoReciente;
    $filas = $widget->cambios()->all();
    $consultas = array_column(DB::getQueryLog(), 'query'); // solo la conexión por omisión

    expect($filas)->toBe([]) // hoy: las dos filas de la otra base
        ->and($widget->huboError)->toBeFalse()
        // La consulta del historial corre igual (así un historial caído se
        // sigue avisando), pero con una condición imposible.
        ->and($consultas)->toHaveCount(1)
        ->and($consultas[0])->toContain('"activity_log"')
        ->and($consultas[0])->toContain('0 = 1');
});

it('un modelo que nombra explícitamente la conexión por omisión sigue en el feed y filtrado en SQL', function () {
    cierreUsarPanel('cierre-explicita', [TramiteConConexionExplicitaResource::class]);

    $propio = TramiteConConexionExplicita::create(['titulo' => 'Solicitud propia', 'propietario_id' => 1]);
    $ajeno = TramiteConConexionExplicita::create(['titulo' => 'Solicitud ajena', 'propietario_id' => 2]);
    cierreRegistrar(TramiteConConexionExplicita::class, $propio->id);
    cierreRegistrar(TramiteConConexionExplicita::class, $ajeno->id);

    DB::flushQueryLog();
    DB::enableQueryLog();

    $sobre = (new MovimientoReciente)->cambios()->pluck('sobre')->all();
    $historial = DB::getQueryLog()[0]['query'];

    expect($sobre)->toBe(['Solicitud propia'])
        // hoy: sin subconsulta («sqlite» !== null); con una comparación cruda el
        // arreglo lo dejaría fuera del feed.
        ->and($historial)->toContain('in (select "tramites"."id" from "tramites"');
});
```

**Verificación.**

```bash
bash $S/verificar.sh movimiento-cierre-defecto 1 --rojo './vendor/bin/pest tests/CierrePorDefectoTest.php'
bash $S/verificar.sh movimiento-cierre-defecto 1 './vendor/bin/pest tests/CierrePorDefectoTest.php'
bash $S/verificar.sh movimiento-cierre-defecto 1 './vendor/bin/pest tests/AlcanceEnSqlTest.php tests/AlcanceDeMovimientoTest.php tests/MovimientoRecienteTest.php tests/ReintentoConTopeTest.php'
```

- Rojo (test + fixtures escritos, `src/` sin tocar) → Pest sale 1 (aserciones fallidas) o 2 (errores); ambos son rojo
  válido. Fallan los tres casos: el 1.º muestra las dos filas de la otra base, el 2.º devuelve dos filas y su consulta
  no lleva `0 = 1`, el 3.º no tiene la subconsulta. Si la **precondición** del 1.º falla (`canView` da `false`), NO es
  el rojo esperado: `bloqueo.md` con la salida.
- Verde → los tres casos pasan, salida 0.
- Regresión (tercer comando) → salida 0. Incluye el test del log con el historial en `'rota'`
  (`tests/AlcanceEnSqlTest.php:170-207`), que depende de que la consulta siga corriendo con `0 = 1`, y los dos
  `database.default = 'no-existe'` (`tests/MovimientoRecienteTest.php:33`, `tests/ReintentoConTopeTest.php:124`), que
  dependen de resolver `null` a la conexión por omisión.

**Criterios de aceptación.** Ningún tipo en otra conexión aparece; los tipos de la conexión del historial siguen con
subconsulta + `canView()`; la consulta nunca corre sin el `where` de tipos; nada nuevo en el log. Prohibido
`CARGA_MAX*` y `nice`; localmente solo los comandos de arriba.

Commit: `git commit --only -- src/Widgets/MovimientoReciente.php tests/CierrePorDefectoTest.php tests/Fixtures/TramiteEnOtraBase.php tests/Fixtures/TramiteEnOtraBaseResource.php tests/Fixtures/TramiteConConexionExplicita.php tests/Fixtures/TramiteConConexionExplicitaResource.php README.md CHANGELOG.md`
con mensaje `fix(widgets): movimiento reciente cierra por defecto los modelos de otra conexión` y un cuerpo con el
porqué (sin la subconsulta solo quedaba `canView()`, que sin policy deja pasar todo).

## Tarea 2 — H2: test guardián de tenancy de Filament

**Archivos:** `tests/TenancyDeMovimientoTest.php` (nuevo), `tests/Fixtures/Empresa.php` (nuevo),
`tests/Fixtures/TramiteDeEmpresa.php` (nuevo), `tests/Fixtures/TramiteDeEmpresaResource.php` (nuevo). `src/` NO se
toca en esta tarea.

**Fixture nuevo.** `tests/Fixtures/Empresa.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Illuminate\Database\Eloquent\Model;

/** El tenant de las pruebas de tenancy de Filament. */
class Empresa extends Model
{
    protected $table = 'empresas';

    protected $fillable = ['nombre'];
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteDeEmpresa.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

/**
 * Trámite que pertenece a una empresa. «empresa» es la relación de pertenencia
 * que Filament espera por omisión para el tenant «Empresa» (el nombre de la
 * clase en camelCase).
 */
class TramiteDeEmpresa extends Model
{
    protected $table = 'tramites_empresa';

    protected $fillable = ['titulo', 'empresa_id'];

    /** @return BelongsTo<Empresa, $this> */
    public function empresa(): BelongsTo
    {
        return $this->belongsTo(Empresa::class);
    }
}
```

**Fixture nuevo.** `tests/Fixtures/TramiteDeEmpresaResource.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\PanelBase\Tests\Fixtures;

use Filament\Resources\Resource;
use Illuminate\Database\Eloquent\Model;

/**
 * Recurso acotado a tenant (el valor por omisión de Filament) que deja pasar
 * todo en «canView()»: la única barrera entre empresas es el filtro de tenant
 * que «getEloquentQuery()» pone en SQL.
 */
class TramiteDeEmpresaResource extends Resource
{
    protected static ?string $model = TramiteDeEmpresa::class;

    public static function canViewAny(): bool
    {
        return true;
    }

    public static function canView(Model $record): bool
    {
        return true;
    }
}
```

**Test de aceptación (guardián: se espera que pase ya con el código de la Tarea 1).** `tests/TenancyDeMovimientoTest.php`:

```php
<?php

use Filament\Facades\Filament;
use Filament\Panel;
use Filament\PanelRegistry;
use Hefesto\PanelBase\Tests\Fixtures\Empresa;
use Hefesto\PanelBase\Tests\Fixtures\TramiteDeEmpresa;
use Hefesto\PanelBase\Tests\Fixtures\TramiteDeEmpresaResource;
use Hefesto\PanelBase\Widgets\MovimientoReciente;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Foundation\Auth\User;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Spatie\Activitylog\Models\Activity;

/**
 * Un panel con tenancy por «Empresa», ya arrancado: «bootTenancy()» es lo que
 * registra el scope global de tenant en el modelo del recurso; sin él,
 * «getEloquentQuery()» no filtra por tenant.
 */
function tenancyUsarPanel(string $id): void
{
    $panel = Panel::make()->id($id)->tenant(Empresa::class)->resources([TramiteDeEmpresaResource::class]);

    app(PanelRegistry::class)->register($panel);
    Filament::setCurrentPanel($id);
    $panel->bootTenancy();
}

/** Una empresa propia y una ajena, con un trámite y su actividad cada una. */
function tenancySembrar(): array
{
    $mia = Empresa::create(['nombre' => 'Mi empresa']);
    $otra = Empresa::create(['nombre' => 'Otra empresa']);

    // Se siembra ANTES de fijar el tenant: con tenant activo, Filament le
    // asigna el tenant actual a todo registro nuevo del recurso.
    $propio = TramiteDeEmpresa::create(['titulo' => 'Solicitud de mi empresa', 'empresa_id' => $mia->id]);
    $ajeno = TramiteDeEmpresa::create(['titulo' => 'Solicitud de otra empresa', 'empresa_id' => $otra->id]);

    foreach ([$propio, $ajeno] as $tramite) {
        Activity::create(['log_name' => 'default', 'description' => 'created', 'subject_type' => TramiteDeEmpresa::class, 'subject_id' => $tramite->id]);
    }

    return [$mia, $otra, $ajeno];
}

beforeEach(function () {
    Schema::create('activity_log', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('log_name')->nullable();
        $tabla->text('description');
        $tabla->nullableMorphs('subject', 'subject');
        $tabla->nullableMorphs('causer', 'causer');
        $tabla->json('properties')->nullable();
        $tabla->timestamps();
        $tabla->index('log_name');
    });

    Schema::create('empresas', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('nombre');
        $tabla->timestamps();
    });

    Schema::create('tramites_empresa', function (Blueprint $tabla) {
        $tabla->id();
        $tabla->string('titulo');
        $tabla->unsignedBigInteger('empresa_id');
        $tabla->timestamps();
    });

    $this->actingAs((new User)->forceFill(['id' => 1]));
});

afterEach(function () {
    DB::disableQueryLog();
    DB::flushQueryLog();
    Filament::setTenant(null, true);
    // El scope global de tenant queda registrado en el modelo (estático): sin
    // limpiarlo, el de este panel sobrevive al test.
    Model::clearBootedModels();
    Schema::dropIfExists('activity_log');
    Schema::dropIfExists('empresas');
    Schema::dropIfExists('tramites_empresa');
});

it('con un tenant activo el feed no muestra lo de otro tenant y la subconsulta lleva el filtro de tenant', function () {
    tenancyUsarPanel('tenancy-feed');
    [$mia, , $ajeno] = tenancySembrar();

    Filament::setTenant($mia, true);

    // Precondición: «canView()» deja pasar el registro ajeno; la única barrera es el tenant en SQL.
    expect(TramiteDeEmpresaResource::canView($ajeno))->toBeTrue();

    DB::flushQueryLog();
    DB::enableQueryLog();

    $sobre = (new MovimientoReciente)->cambios()->pluck('sobre')->all();
    $historial = DB::getQueryLog()[0]['query'];

    expect($sobre)->toBe(['Solicitud de mi empresa'])
        ->and($historial)->toContain('in (select "tramites_empresa"."id" from "tramites_empresa"')
        ->and($historial)->toMatch('/"tramites_empresa"\."empresa_id" in \((\?|\d+)\)/');
});

it('al cambiar de tenant el feed cambia con él', function () {
    tenancyUsarPanel('tenancy-cambio');
    [, $otra] = tenancySembrar();

    Filament::setTenant($otra, true);

    DB::flushQueryLog();
    DB::enableQueryLog();

    $sobre = (new MovimientoReciente)->cambios()->pluck('sobre')->all();
    $historial = DB::getQueryLog()[0]['query'];

    expect($sobre)->toBe(['Solicitud de otra empresa'])
        ->and($historial)->toMatch('/"tramites_empresa"\."empresa_id" in \((\?|\d+)\)/');
});
```

**Rojo de un test guardián.** Con el código real el test pasa (H2): no hay rojo natural. El rojo se registra con
una **mutación controlada** de `idsVisibles()` en un worktree temporal, sin tocar la rama ni el worktree real: se
crea un worktree desacoplado en `HEAD` (que ya contiene la Tarea 1), se copian con `cp` desde el working tree los
cuatro archivos nuevos de esta tarea (estén o no commiteados), se enlaza `vendor` con `cp -al`, se aplica la mutación
`$visibles->toBase()->reorder()` → `$visibles->withoutGlobalScopes()->toBase()->reorder()` en
`src/Widgets/MovimientoReciente.php` del temporal (quita el scope de tenant de la subconsulta), se comprueba con
`grep -q` que la mutación quedó aplicada, se corre el test y se borra el temporal. Detalles fijos (los mismos de los
planes r2 del repo):

- Ruta `mktemp -d -p "$HOME/ai-worktrees" .rojo-cierre-2-XXXXXX` + `/b`, no `/tmp`: `/tmp` es tmpfs (otro sistema de
  archivos, `cp -al` falla) y se borra al reiniciar.
- `vendor` con `cp -al`, NUNCA symlink (el autoloader cargaría el `src` sin mutar y el rojo saldría verde). La
  mutación toca solo `src/` del temporal, que son archivos propios del checkout temporal, no enlaces.
- `git -c core.hooksPath=/dev/null …`: ningún hook corre al crear el temporal.
- Salida 90 = no se pudo crear el temporal; 91 = no se pudieron copiar los archivos o `vendor`, o la mutación no
  quedó aplicada. **90 y 91 NO son un rojo válido** aunque `verificar.sh --rojo` los acepte: se diagnostica y se
  repite. Rojo válido = Pest sale 1 o 2.
- Si el comando se corta a medias: `git worktree prune` y `rmdir` del `.rojo-*` vacío. Nunca `rm -rf` con variables.

**Verificación.**

```bash
bash $S/verificar.sh movimiento-cierre-defecto 2 --rojo 'd=$(mktemp -d -p "$HOME/ai-worktrees" .rojo-cierre-2-XXXXXX) || exit 90; t="$d/b"; git -c core.hooksPath=/dev/null worktree add -q --detach "$t" HEAD || { rmdir "$d"; exit 90; }; { cp tests/TenancyDeMovimientoTest.php "$t/tests/" && cp tests/Fixtures/Empresa.php tests/Fixtures/TramiteDeEmpresa.php tests/Fixtures/TramiteDeEmpresaResource.php "$t/tests/Fixtures/" && cp -al vendor "$t/vendor" && sed -i "s/\$visibles->toBase()->reorder()/\$visibles->withoutGlobalScopes()->toBase()->reorder()/" "$t/src/Widgets/MovimientoReciente.php" && grep -q "withoutGlobalScopes()->toBase()" "$t/src/Widgets/MovimientoReciente.php"; } || { git worktree remove --force "$t"; rmdir "$d"; exit 91; }; (cd "$t" && ./vendor/bin/pest tests/TenancyDeMovimientoTest.php); r=$?; git worktree remove --force "$t"; rmdir "$d"; exit $r'
bash $S/verificar.sh movimiento-cierre-defecto 2 './vendor/bin/pest tests/TenancyDeMovimientoTest.php'
```

- Rojo (mutación) → Pest sale 1 o 2: en los dos casos falla la aserción del filtro de tenant en el SQL
  (`toMatch(...empresa_id...)`). El `sobre` puede seguir pasando porque el eager de `subject` también aplica el scope
  global del modelo (H2): por eso la aserción que manda es la del SQL. Salida 90/91 no vale.
- Verde → el mismo archivo en el worktree real, los dos casos pasan, salida 0.
- **Si el verde falla en el worktree real**, la tenancy NO llega a la subconsulta: es un hallazgo nuevo, no se
  arregla en esta tarea; `bloqueo.md` con la salida literal y se para.

**Criterios de aceptación.** Solo se agregan tests y fixtures; `src/` intacto en esta tarea. Prohibido `CARGA_MAX*` y
`nice`; localmente solo los comandos de arriba.

Commit: `git commit --only -- tests/TenancyDeMovimientoTest.php tests/Fixtures/Empresa.php tests/Fixtures/TramiteDeEmpresa.php tests/Fixtures/TramiteDeEmpresaResource.php`
con mensaje `test(widgets): movimiento reciente respeta el tenant de Filament en la subconsulta`.

## Verificación final

**Local (constructor)**, cada uno por separado y sin `carga-segura`:

```bash
bash $S/verificar.sh movimiento-cierre-defecto final 'red-team-fuzzer .'
bash $S/verificar.sh movimiento-cierre-defecto final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh movimiento-cierre-defecto final 'vendor/bin/pint --test src/Widgets/MovimientoReciente.php tests/CierrePorDefectoTest.php tests/TenancyDeMovimientoTest.php tests/Fixtures/TramiteEnOtraBase.php tests/Fixtures/TramiteEnOtraBaseResource.php tests/Fixtures/TramiteConConexionExplicita.php tests/Fixtures/TramiteConConexionExplicitaResource.php tests/Fixtures/Empresa.php tests/Fixtures/TramiteDeEmpresa.php tests/Fixtures/TramiteDeEmpresaResource.php'
```

Salida esperada: 0 en los tres. Escáner con salida 1 = hallazgo alto: se corrige con un commit acotado
(`git commit --only -- <rutas>`) y se repite el test puntual de la tarea afectada; los escáneres no prueban ausencia
de vulnerabilidades. Pint distinto de 0: `vendor/bin/pint <los mismos archivos>`, commit acotado de estilo y se repite
el comando literal. (`vendor/` y `composer.lock` están en `.gitignore`: los escáneres y `git status` no deben
mostrarlos; si aparecen, `bloqueo.md`.)

**Remota (evidencia del CI de GitHub).** La registra el ARQUITECTO después de empujar la rama y abrir el PR `P` contra
`main`; el constructor NO empuja, no abre PR y no corre este comando. `P` se reemplaza por el número del PR:

```bash
bash $S/verificar.sh movimiento-cierre-defecto final 'gh pr checks P -R buguenocesar92/hefesto-laravel-panel-base --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-panel-base --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks P -R buguenocesar92/hefesto-laravel-panel-base --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'
```

Ese CI (`.github/workflows/ci.yml`) corre `composer test` (suite completa, incluidos los dos archivos nuevos y la
detección de funciones globales duplicadas entre archivos de Pest), `composer stan` (PHPStan nivel 8 sobre `src`) y
`vendor/bin/pint --test` (todo el repo).

## Fuera de alcance

- Mostrar en el feed los modelos de otra conexión (p. ej. resolver los ids visibles en su propia conexión y pasarlos
  como lista): queda para un plan propio si algún sistema lo necesita; hoy se cierran.
- Cambiar la autorización por omisión de Filament (modo estricto, policies) o de Shield.
- Paginar el feed, cambiar `MARGEN_DE_FILTRO`, vistas Blade, CSS u otros widgets.
- Subir versiones o tocar `composer.json`, `phpstan.neon`, `.github/workflows/*`; `composer update`.
- Archivos `.env`, tags, releases, push y PR (push/PR los hace el arquitecto).
- Suite completa, PHPStan y Pint completo en local (los valida el CI del PR).
- **Riesgo declarado:** `Model::clearBootedModels()` en el `afterEach` de la Tarea 2 limpia los scopes globales de
  todos los modelos; los demás tests los vuelven a registrar al arrancar (`booted()`), así que no debería afectar la
  suite, pero solo el CI lo prueba.

PLAN_LISTO
