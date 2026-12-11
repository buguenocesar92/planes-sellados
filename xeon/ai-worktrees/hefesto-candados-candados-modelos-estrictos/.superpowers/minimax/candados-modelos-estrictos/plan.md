# Plan candados-modelos-estrictos — ningún modelo abierto a asignación masiva y Eloquent estricto fuera de producción (CAN-W03 + CAN-W04)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-modelos-estrictos`, rama `feature/candados-modelos-estrictos` desde
`origin/develop` @ `641ef01`. Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`, tabla
fila 7, carril 2, Anexo C «CAN-W03» y «CAN-W04».

Versión objetivo: candados 0.3.0 (la sube el release). Los dos candados nuevos **no entran en `Candados::todos()`**:
el scaffold hoy solo activa `preventLazyLoading`, así que W04 pondría en rojo todas las suites el día que se instala.

## Diagnóstico

- El paquete no mira modelos: `grep -rn "guarded\|unguard\|shouldBeStrict\|preventLazyLoading" src/` no da
  resultados (`641ef01`).
- Laravel 13 (vendor 13.45.0, verificado):
  - `GuardsAttributes::isFillable()` (`Database/Eloquent/Concerns/GuardsAttributes.php:201-224`): si el atributo está
    en `fillable` → sí; si está en `guarded` → no; si no, **solo** si `fillable` está vacío. Por eso un modelo está
    abierto cuando `getFillable() === []` y `getGuarded() !== ['*']`: sin lista blanca, todo lo que no esté en la
    lista negra se llena. `guarded = []` con `fillable` no vacío no abre nada más que lo listado.
  - Valores por omisión: `$fillable = []`, `$guarded = ['*']` (`:19`, `:26`): un modelo que no declara nada está
    cerrado.
  - Laravel 13 trae atributos de clase `#[Fillable]`, `#[Guarded]` y `#[Unguarded]`
    (`Database/Eloquent/Attributes/*.php`), aplicados al construir la instancia (`GuardsAttributes.php:50-58`). Por
    eso el candado **instancia** el modelo y pregunta a `getGuarded()`/`getFillable()`: ve atributos, herencia y
    traits, que una regla sintáctica (Semgrep `laravel-dangerous-model-construction`, que solo mira
    `$guarded = [];` en la propia clase) no ve.
  - `Model::unguard()` / `reguard()` / `isUnguarded()` son estáticos globales (`GuardsAttributes.php:147-170`);
    con `unguard()` activo `getGuarded()` devuelve `[]` para todos (`:108-113`).
  - `Model::shouldBeStrict()` (`Database/Eloquent/Model.php:600`) activa las tres protecciones; se consultan con
    `preventsLazyLoading()`, `preventsSilentlyDiscardingAttributes()` y `preventsAccessingMissingAttributes()`
    (`Model.php:2711`, `:2731`, `:2741`).
- Defectos reales:
  - `hefesto-scaffold/app/Providers/AppServiceProvider.php:277` solo hace
    `Model::preventLazyLoading(! app()->isProduction())`: faltan las otras dos. Un `fill()` con una columna mal
    escrita se descarta en silencio y un atributo que no se cargó en el `select` devuelve `null` sin avisar.
  - Las propias fixtures del paquete `tests/Fixtures/App/Models/ModeloDePaquete.php:24`,
    `OtroModeloDePaquete.php:16` y `Usuario.php:19` declaran `protected $guarded = [];` sin `fillable`: son el
    modelo abierto real (copiado del patrón habitual). No se cambian (las usan otros candados); el test de este
    carril las usa como **caso defectuoso existente** y confirma que el candado las detecta, y que
    `UsuarioFactory.php`, que vive en la misma carpeta y no es un modelo, no da falso positivo.
  - `Model::unguard()` en un `AppServiceProvider` o en `boot()` (consejo extendido en blogs) deja todos los modelos
    abiertos en el proceso. Dentro de `DatabaseSeeder` no se arrastra: `SeedCommand.php:88` envuelve el seeder en
    `Model::unguarded()`, que hace `reguard()` en el `finally` (`GuardsAttributes.php:184-189`); el candado no promete
    detectar el seeder.
  - Hueco que `getGuarded()` no ve: un modelo que redeclara `protected static $unguarded = true;` queda abierto porque
    `isFillable()` lee `static::$unguarded` (`GuardsAttributes.php:203`), pero `getGuarded()` lee `self::$unguarded`
    (`:110`). Lo mismo con un override de `isFillable()` o `getGuarded()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos candados con la forma de los once existentes (clase
  `final` que extiende `Candado`, `registrar()` y un método público por comprobación); dos clases no justifican
  abstraer nada.

## Reglas para el constructor (obligatorias)

- Preparación (una vez): `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `require`. No commitear `composer.lock`.
- Los tests de aceptación se copian **literalmente**. Si uno parece incorrecto, escribir
  `.superpowers/minimax/candados-modelos-estrictos/bloqueo.md` con el motivo y la salida literal; no editarlo.
- Orden por tarea: fixtures + test → `verificar.sh <slug> <N> --rojo '<comando>'` → código mínimo →
  `verificar.sh <slug> <N> '<comando>'` → commit `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Commits en español, Conventional Commits (`security(candados): …`), **sin `Co-Authored-By` ni atribución a IA**.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo.
- No tocar `tests/TestCase.php`, `tests/TestCaseNoCumple.php`, `tests/Pest.php` ni las fixtures existentes de
  `tests/Fixtures/App/Models/`. El estado estático de Eloquent se restaura en el propio test con `afterEach`.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:160-164`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `NingunModeloAbiertoAAsignacionMasiva`

Archivos:
- `src/Candados/NingunModeloAbiertoAAsignacionMasiva.php` (nuevo)
- `tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php` (nuevo, literal)
- Fixtures nuevas (namespace = carpeta bajo `Hefesto\Candados\Tests\Fixtures\Modelos\…`, `declare(strict_types=1);`,
  docblock en español que diga qué caso real representan):
  - `tests/Fixtures/Modelos/Cumple/ConFillable.php` — `protected $fillable = ['nombre', 'correo'];`
  - `tests/Fixtures/Modelos/Cumple/SinDeclarar.php` — no declara nada (queda `['*']`).
  - `tests/Fixtures/Modelos/Cumple/ConGuardedTotal.php` — `protected $guarded = ['*'];` explícito.
  - `tests/Fixtures/Modelos/Cumple/GuardedVacioConFillable.php` — `protected $guarded = [];` y `protected $fillable = ['nombre'];`
  - `tests/Fixtures/Modelos/Cumple/Base/ModeloBaseAbierto.php` — `abstract`, `protected $guarded = [];` (las
    abstractas no se instancian ni se evalúan).
  - `tests/Fixtures/Modelos/Cumple/NoEsModelo.php` — una clase cualquiera que no extiende `Model`.
  - `tests/Fixtures/Modelos/NoCumple/GuardedListaNegra.php` — `protected $guarded = ['id', 'es_administrador'];`
    sin `fillable`: cualquier otra columna, presente o futura, queda llenable.
  - `tests/Fixtures/Modelos/NoCumple/GuardedVacio.php` — `protected $guarded = [];` (lo que ve Semgrep).
  - `tests/Fixtures/Modelos/NoCumple/Base/BaseAbierta.php` — `abstract`, `protected $guarded = [];`
  - `tests/Fixtures/Modelos/NoCumple/HeredaGuardedVacio.php` — `extends Base\BaseAbierta`, sin declarar nada (lo que
    Semgrep no ve).
  - `tests/Fixtures/Modelos/NoCumple/ConAtributoUnguarded.php` — `#[\Illuminate\Database\Eloquent\Attributes\Unguarded]`
    sobre la clase.
  - `tests/Fixtures/Modelos/NoCumple/RedeclaraUnguarded.php` — `protected $fillable = ['nombre'];` y
    `protected static $unguarded = true;` (abre el modelo sin que `getGuarded()` lo muestre).
  - `tests/Fixtures/Modelos/NoCumple/SobrescribeIsFillable.php` — `protected $fillable = ['nombre'];` y
    `public function isFillable($key) { return true; }` (con el tipo de retorno `bool`).
  - `tests/Fixtures/Modelos/NoCumple/SobrescribeGetGuarded.php` — `protected $fillable = ['nombre'];` y
    `public function getGuarded() { return []; }` (con el tipo de retorno `array`).
  Todas las clases modelo extienden `Illuminate\Database\Eloquent\Model` (o la base de su carpeta) y declaran
  `protected $table` con un nombre cualquiera; no tocan la base de datos.

Contrato (`final class NingunModeloAbiertoAAsignacionMasiva extends Candado`):

```php
/**
 * @param  string|null  $directorio  por omisión `app/Models` en la raíz
 * @param  string  $espacio  el namespace que corresponde a ese directorio (PSR-4)
 * @param  array<class-string, string>  $excepciones  modelo => motivo escrito por el que queda abierto
 */
public function __construct(
    private readonly ?string $directorio = null,
    private readonly string $espacio = 'App\\Models',
    private readonly array $excepciones = [],
) {}

public function registrar(): void; // dos it(), con estos títulos:
// 'ningún modelo de Eloquent queda abierto a asignación masiva'
// 'nadie apaga la protección de asignación masiva para todos los modelos'

public function ningunModeloQuedaAbierto(): void;
public function nadieDesactivaLaProteccionGlobal(): void;
```

Reglas exactas:
1. Directorio inexistente → `Assert::fail("no existe el directorio de modelos en «{$dir}»")`.
2. Recorre recursivamente los `*.php`; la clase es `$espacio.'\\'.` + ruta relativa sin `.php` con `/` → `\`.
   Se salta (sin fallo) lo que no es `class_exists`, no es subclase de `Model` o es abstracto.
3. Instancia con `new $clase()` dentro de `try/catch (\Throwable $e)`; si falla, se agrega
   `{Clase}: no se pudo instanciar sin argumentos ({$e::class})` a `$fallos` (solo la clase de la excepción: el
   mensaje puede traer credenciales de una conexión y acabaría en el log del CI) y se sigue con el resto.
   Abierto ⇔ `getFillable() === [] && getGuarded() !== ['*']` (sin lista blanca, todo lo que no esté en la lista
   negra se llena: `isFillable()`, `GuardsAttributes.php:201-224`). Aparte (3b), es «protección sobrescrita» si la propiedad estática `unguarded` está
   declarada en una clase distinta de `Model` (`(new \ReflectionProperty($clase, 'unguarded'))->getDeclaringClass()
   ->getName() !== Model::class`), **o** `isFillable` o `getGuarded` están declarados en una clase distinta de
   `Model` (`(new \ReflectionMethod($clase, 'isFillable'))->getDeclaringClass()->getName()`). En ese caso la línea es
   `{Clase}: sobrescribe la protección de asignación masiva y el candado no puede verificarla` (no afirma que esté
   abierto); si aplica 3b se informa solo esa línea para ese modelo. Las dos clases de línea se eximen igual, con motivo en `$excepciones`. Los `Pivot` nacen con
   `guarded = []` (`GuardsAttributes.php:52`) y también cuentan como abiertos: se eximen con motivo en `$excepciones`.
4. Un modelo abierto listado en `$excepciones` con motivo no vacío tras `trim()` se acepta. Con motivo vacío es un
   fallo (`{Clase}: excepción sin motivo`).
4b. Una clave de `$excepciones` que no corresponde a un modelo abierto o con protección sobrescrita encontrado en el directorio es un fallo
   `{Clase}: excepción sobrante` (una lista blanca que no falla al sobrar se pudre).
5. Fallo por modelo: `{Clase}: queda abierto a asignación masiva (fillable vacío y guarded distinto de ['*'])`. Encabezado:
   `hay modelos abiertos a asignación masiva:`; consejo final: declarar `$fillable` (o `#[Fillable]`) con las
   columnas que de verdad se llenan desde un formulario. Un solo `Assert::assertSame([], $fallos, …)`. Una lista
   negra en `guarded` (p. ej. `['id']`) sin `fillable` **es abierto**: no protege columnas futuras.
6. `nadieDesactivaLaProteccionGlobal()`: se implementa con `Assert::assertFalse(Model::isUnguarded(), $mensaje)`;
   el mensaje contiene `Model::unguard()` y explica que abre todos los modelos del proceso (en un provider o en
   `boot()`); el arreglo es `Model::unguarded(fn () => …)` acotado, o nada.
7. Antes de comprobar modelos, si `Model::isUnguarded()` es `true`, `ningunModeloQuedaAbierto()` falla con el mismo
   mensaje de la regla 6 (con la protección global apagada, la lectura por modelo no significa nada).

Test de aceptación (`tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\NingunModeloAbiertoAAsignacionMasiva;
use Hefesto\Candados\Tests\Fixtures\App\Models\ModeloDePaquete;
use Hefesto\Candados\Tests\Fixtures\App\Models\OtroModeloDePaquete;
use Hefesto\Candados\Tests\Fixtures\App\Models\Usuario;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\ConAtributoUnguarded;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\GuardedListaNegra;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\GuardedVacio;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\HeredaGuardedVacio;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\RedeclaraUnguarded;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\SobrescribeGetGuarded;
use Hefesto\Candados\Tests\Fixtures\Modelos\NoCumple\SobrescribeIsFillable;
use Illuminate\Database\Eloquent\Model;
use PHPUnit\Framework\AssertionFailedError;

afterEach(function (): void {
    Model::reguard();
});

$fixtures = dirname(__DIR__).'/Fixtures';
$espacio = 'Hefesto\\Candados\\Tests\\Fixtures';

it('pasa con modelos que declaran fillable, guarded total o nada', function () use ($fixtures, $espacio): void {
    (new NingunModeloAbiertoAAsignacionMasiva(
        directorio: $fixtures.'/Modelos/Cumple',
        espacio: $espacio.'\\Modelos\\Cumple',
    ))->ningunModeloQuedaAbierto();
});

it('detecta guarded vacío, el heredado de una base, el atributo #[Unguarded] y el $unguarded redeclarado', function () use ($fixtures, $espacio): void {
    try {
        (new NingunModeloAbiertoAAsignacionMasiva(
            directorio: $fixtures.'/Modelos/NoCumple',
            espacio: $espacio.'\\Modelos\\NoCumple',
        ))->ningunModeloQuedaAbierto();
        test()->fail('el candado no detectó los modelos abiertos');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, GuardedVacio::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, HeredaGuardedVacio::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, ConAtributoUnguarded::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, GuardedListaNegra::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, RedeclaraUnguarded::class.': sobrescribe la protección'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, SobrescribeIsFillable::class.': sobrescribe la protección'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, SobrescribeGetGuarded::class.': sobrescribe la protección'))->toBeTrue($mensaje);
        // La base abstracta no se evalúa por sí sola.
        expect(str_contains($mensaje, 'BaseAbierta:'))->toBeFalse($mensaje);
    }
});

it('detecta los modelos abiertos que ya existían en las fixtures del paquete, sin tocar la factory', function () use ($fixtures, $espacio): void {
    try {
        (new NingunModeloAbiertoAAsignacionMasiva(
            directorio: $fixtures.'/App/Models',
            espacio: $espacio.'\\App\\Models',
        ))->ningunModeloQuedaAbierto();
        test()->fail('el candado no detectó los modelos abiertos de las fixtures existentes');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, ModeloDePaquete::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, OtroModeloDePaquete::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, Usuario::class.': queda abierto'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'UsuarioFactory'))->toBeFalse($mensaje);
    }
});

it('acepta un modelo abierto con excepción y motivo, y rechaza la excepción sin motivo', function () use ($fixtures, $espacio): void {
    $abiertos = [
        GuardedVacio::class => 'tabla de staging que solo llena un importador',
        HeredaGuardedVacio::class => 'idem',
        ConAtributoUnguarded::class => 'idem',
        GuardedListaNegra::class => 'idem',
        RedeclaraUnguarded::class => 'idem',
        SobrescribeIsFillable::class => 'idem',
        SobrescribeGetGuarded::class => 'idem',
    ];

    (new NingunModeloAbiertoAAsignacionMasiva(
        directorio: $fixtures.'/Modelos/NoCumple',
        espacio: $espacio.'\\Modelos\\NoCumple',
        excepciones: $abiertos,
    ))->ningunModeloQuedaAbierto();

    expect(fn () => (new NingunModeloAbiertoAAsignacionMasiva(
        directorio: $fixtures.'/Modelos/NoCumple',
        espacio: $espacio.'\\Modelos\\NoCumple',
        excepciones: [GuardedVacio::class => '  '] + $abiertos,
    ))->ningunModeloQuedaAbierto())
        ->toThrow(AssertionFailedError::class, GuardedVacio::class.': excepción sin motivo');

    expect(fn () => (new NingunModeloAbiertoAAsignacionMasiva(
        directorio: $fixtures.'/Modelos/NoCumple',
        espacio: $espacio.'\\Modelos\\NoCumple',
        excepciones: ['App\\Models\\YaNoExiste' => 'motivo viejo'] + $abiertos,
    ))->ningunModeloQuedaAbierto())
        ->toThrow(AssertionFailedError::class, 'App\\Models\\YaNoExiste: excepción sobrante');
});

it('detecta Model::unguard() global, que abre todos los modelos', function () use ($fixtures, $espacio): void {
    (new NingunModeloAbiertoAAsignacionMasiva)->nadieDesactivaLaProteccionGlobal();

    Model::unguard();

    expect(fn () => (new NingunModeloAbiertoAAsignacionMasiva)->nadieDesactivaLaProteccionGlobal())
        ->toThrow(AssertionFailedError::class, 'Model::unguard()');

    expect(fn () => (new NingunModeloAbiertoAAsignacionMasiva(
        directorio: $fixtures.'/Modelos/Cumple',
        espacio: $espacio.'\\Modelos\\Cumple',
    ))->ningunModeloQuedaAbierto())
        ->toThrow(AssertionFailedError::class, 'Model::unguard()');
});

it('falla claro si no existe el directorio de modelos', function () use ($fixtures): void {
    expect(fn () => (new NingunModeloAbiertoAAsignacionMasiva(directorio: $fixtures.'/Modelos/no-existe'))->ningunModeloQuedaAbierto())
        ->toThrow(AssertionFailedError::class, 'no existe el directorio de modelos');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh candados-modelos-estrictos 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php'`
- Verde: `bash $S/verificar.sh candados-modelos-estrictos 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/NingunModeloAbiertoAAsignacionMasivaTest.php'`
  → 6 passed.

## Tarea 2 — Candado `EloquentEstrictoFueraDeProduccion`

Archivos:
- `src/Candados/EloquentEstrictoFueraDeProduccion.php` (nuevo)
- `tests/Candados/EloquentEstrictoFueraDeProduccionTest.php` (nuevo, literal)

Contrato (`final class EloquentEstrictoFueraDeProduccion extends Candado`, sin parámetros de constructor):

```php
public function registrar(): void; // un it(): 'Eloquent corre en modo estricto fuera de producción'
public function eloquentEstrictoFueraDeProduccion(): void;
```

Reglas exactas:
1. Si `! (Container::getInstance() instanceof \Illuminate\Foundation\Application)` → `Assert::fail('este candado tiene que registrarse en un test que
   arranca Laravel (tests/Feature)')`. Se usa esa misma instancia para lo siguiente. Se evalúa en el proceso de la
   suite (que nunca es producción). Si `$app->isProduction()` → `Assert::fail` que
   diga que el candado no se corre con `APP_ENV=production`.
2. Para cada protección apagada, un fallo con su nombre entre comillas latinas: `«preventLazyLoading»` (si
   `! Model::preventsLazyLoading()`), `«preventSilentlyDiscardingAttributes»`, `«preventAccessingMissingAttributes»`.
   Ninguna otra parte del mensaje puede contener `«` seguido de uno de esos nombres. Termina con un único
   `Assert::assertSame([], $fallos, $mensaje)` (sin `Assert::fail` condicional: el test que cumple quedaría «risky»).
3. El mensaje explica el vector de cada una (N+1; columna mal escrita descartada en silencio en `fill()`; atributo no
   cargado que devuelve `null`) y el arreglo: `Model::shouldBeStrict(! app()->isProduction());` en
   `AppServiceProvider::boot()`.

Test de aceptación (`tests/Candados/EloquentEstrictoFueraDeProduccionTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\EloquentEstrictoFueraDeProduccion;
use Illuminate\Database\Eloquent\Model;
use PHPUnit\Framework\AssertionFailedError;

afterEach(function (): void {
    // Estado estático de Eloquent y entorno: sin esto se arrastran a otras pruebas.
    Model::shouldBeStrict(false);
    app()['env'] = 'testing';
});

it('pasa con Model::shouldBeStrict() fuera de producción', function (): void {
    app()['env'] = 'testing';
    Model::shouldBeStrict(! app()->isProduction());

    (new EloquentEstrictoFueraDeProduccion)->eloquentEstrictoFueraDeProduccion();
});

it('detecta el AppServiceProvider real del scaffold, que solo previene la carga perezosa', function (): void {
    // hefesto-scaffold/app/Providers/AppServiceProvider.php:277, tal cual.
    Model::preventLazyLoading(! app()->isProduction());

    try {
        (new EloquentEstrictoFueraDeProduccion)->eloquentEstrictoFueraDeProduccion();
        test()->fail('el candado no detectó las dos protecciones apagadas');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«preventSilentlyDiscardingAttributes»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventAccessingMissingAttributes»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventLazyLoading»'))->toBeFalse($mensaje);
        expect(str_contains($mensaje, 'shouldBeStrict'))->toBeTrue($mensaje);
    }
});

it('distingue cada protección: con solo preventSilentlyDiscardingAttributes faltan las otras dos', function (): void {
    Model::preventSilentlyDiscardingAttributes(true);

    try {
        (new EloquentEstrictoFueraDeProduccion)->eloquentEstrictoFueraDeProduccion();
        test()->fail('el candado no detectó las dos protecciones apagadas');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«preventLazyLoading»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventAccessingMissingAttributes»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventSilentlyDiscardingAttributes»'))->toBeFalse($mensaje);
    }
});

it('detecta las tres protecciones apagadas en un Laravel recién instalado', function (): void {
    try {
        (new EloquentEstrictoFueraDeProduccion)->eloquentEstrictoFueraDeProduccion();
        test()->fail('el candado no detectó Eloquent sin modo estricto');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();

        expect(str_contains($mensaje, '«preventLazyLoading»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventSilentlyDiscardingAttributes»'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '«preventAccessingMissingAttributes»'))->toBeTrue($mensaje);
    }
});

it('se niega a correr con APP_ENV=production', function (): void {
    Model::shouldBeStrict(true);
    app()['env'] = 'production';

    expect(fn () => (new EloquentEstrictoFueraDeProduccion)->eloquentEstrictoFueraDeProduccion())
        ->toThrow(AssertionFailedError::class, 'APP_ENV=production');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh candados-modelos-estrictos 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/EloquentEstrictoFueraDeProduccionTest.php'`
- Verde: `bash $S/verificar.sh candados-modelos-estrictos 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/EloquentEstrictoFueraDeProduccionTest.php'`
  → 5 passed.

## Tarea 3 — Fachada, README y CHANGELOG

Archivos: `src/Candados.php`, `README.md`, `CHANGELOG.md`.

- Dos métodos en la fachada, **fuera** de `todos()`, con el párrafo «**No está en `todos()` todavía, a propósito.**»
  y su motivo (W04: el scaffold solo activa una de las tres protecciones; W03: no hay medición de modelos abiertos en
  los sistemas):

```php
/**
 * @param  array<class-string, string>  $excepciones
 */
public static function ningunModeloAbiertoAAsignacionMasiva(
    ?string $directorio = null,
    string $espacio = 'App\\Models',
    array $excepciones = [],
): void {
    (new NingunModeloAbiertoAAsignacionMasiva($directorio, $espacio, $excepciones))->registrar();
}

public static function eloquentEstrictoFueraDeProduccion(): void
{
    (new EloquentEstrictoFueraDeProduccion)->registrar();
}
```

- README, dos filas en «Qué vigila cada candado»:
  - `ningunModeloAbiertoAAsignacionMasiva`: ningún modelo de `app/Models` queda con `guarded` y `fillable` vacíos
    (incluye herencia, `#[Unguarded]` y `$unguarded` redeclarado), y nadie deja `Model::unguard()` global activo
    (provider o `boot()`). Una lista negra en `guarded` sin `fillable` cuenta como abierta. Fuera de `todos()`.
  - `eloquentEstrictoFueraDeProduccion`: `Model::shouldBeStrict()` activo en la suite (las tres protecciones).
    Fuera de `todos()`.
- CHANGELOG `## [Sin publicar]` → `### Seguridad`: una viñeta por candado, diciendo que no entran en `todos()`.

- Test de adopción `tests/Adopcion/ModelosEstrictosTest.php` (nuevo, literal): prueba la fachada y los títulos de
  `registrar()`.

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;
use Illuminate\Database\Eloquent\Model;

beforeEach(function (): void {
    Model::shouldBeStrict(true);
});

afterEach(function (): void {
    Model::shouldBeStrict(false);
    Model::reguard();
});

Candados::ningunModeloAbiertoAAsignacionMasiva(
    directorio: dirname(__DIR__).'/Fixtures/Modelos/Cumple',
    espacio: 'Hefesto\\Candados\\Tests\\Fixtures\\Modelos\\Cumple',
);

Candados::eloquentEstrictoFueraDeProduccion();
```

Verificación:
- `bash $S/verificar.sh candados-modelos-estrictos 3 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion'` → verde, 3 tests más que antes.

## Tarea final — Verificación completa

- `bash $S/verificar.sh candados-modelos-estrictos final './vendor/bin/pint --test'`
- `bash $S/verificar.sh candados-modelos-estrictos final 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- `bash $S/verificar.sh candados-modelos-estrictos final 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest'`
  → todo verde, 14 tests más que la línea base de develop (6 + 5 + 3 de adopción).
- `bash $S/verificar.sh candados-modelos-estrictos final 'composer audit --format=plain'`
- `bash $S/verificar.sh candados-modelos-estrictos final 'red-team-fuzzer .'`
- `bash $S/verificar.sh candados-modelos-estrictos final 'universal-pattern-detector --with-semgrep .'`
  (Semgrep puede marcar `laravel-dangerous-model-construction` en las fixtures bajo `tests/Fixtures/Modelos/**` y
  `tests/Fixtures/App/Models/**`: son casos de prueba a propósito. Si eso da salida 1, la salida queda registrada por `verificar.sh` (nunca a mano en `verificacion.txt`) y se explica en `reporte.md` con la regla y las rutas, sin tocar las
  fixtures; si marca algo en `src/`, se corrige.)

Criterios de aceptación: los seis comandos con salida 0 (o la constancia de arriba solo para rutas bajo `tests/Fixtures/Modelos/**` y `tests/Fixtures/App/Models/**`);
`git status` limpio salvo `.superpowers/`.

## Dependencias y choques con otros carriles

- Sin dependencia de código con `candados-h01-h03` ni `candados-h04-h08`. H-01 toca
  `tests/Fixtures/App/Models/ModeloConPapelera.php` (nuevo) en la carpeta que el test 3 recorre: si H-01 se fusiona
  antes, ese modelo nuevo **también** aparecerá en el mensaje si queda abierto. El test 3 solo exige que aparezcan los
  tres existentes y que no aparezca la factory, así que sigue valiendo; si `ModeloConPapelera` declara `guarded = []`
  saldrá listado, lo que es correcto.
- Compartidos con todos los carriles: `src/Candados.php`, `README.md`, `CHANGELOG.md` (choques textuales, se
  resuelven con rebase conservando ambas partes).

## Crítica del plan (registro)

- 2026-12-01, Opus en subagente de solo lectura (antes de que Copilot fuera el crítico designado; vale según dev-8a):
  9 objeciones, incorporadas: salida de Semgrep para todas las fixtures de modelos; aserción única (sin tests
  «risky»); test de adopción de la fachada; `guarded` en lista negra aceptado y documentado (opción b, decisión de
  César pendiente); excepción sobrante es fallo (test); candado estricto sin Laravel arrancado falla claro;
  instanciación en `try/catch`; `$unguarded` redeclarado y overrides de `isFillable`/`getGuarded` (fixture y test);
  el seeder ya no se promete (`SeedCommand` hace `reguard()`).
- 2026-12-01, Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1: 5 objeciones. Incorporadas: comprobación
  de Laravel con `instanceof Application`; el fallo de instanciación nombra solo la clase de la excepción (no su
  mensaje); fixtures y test para los overrides de `isFillable()` y `getGuarded()`; test de `APP_ENV=production` y
  entorno fijado en el test que cumple. Rechazadas con motivo: inspeccionar sin ejecutar constructores (el candado
  corre sobre el código propio del sistema, que la suite ya instancia; el caso sin Laravel arrancado no se prueba
  porque exigiría desmontar el contenedor de Testbench a mitad de suite) y definir `$S` (lo define la skill,
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- Ronda 2 de Copilot: 5 objeciones. Incorporadas: la lista negra en `guarded` sin `fillable` pasa a ser abierta
  (segunda vez que se objeta; se toma la opción a del registro de Opus; el candado está fuera de `todos()`, así que
  no rompe a nadie hasta que César decida activarlo); los overrides se informan como «protección sobrescrita», no
  como abiertos; test que distingue cada protección. Rechazadas: instanciar sin ejecutar constructores (ver ronda 1)
  y `$S`.
- Sellado con `ARQ_CRITICA_PLAN=0`: la crítica automática de la skill (DeepSeek) se omite porque la crítica de zona
  sensible ya la hicieron Opus y Copilot (dos rondas), registradas arriba, según la regla de dev-8a.

## Fuera de alcance

- Cambiar `hefesto-scaffold` para activar `shouldBeStrict` (va en el repo del scaffold, otro carril).
- Corregir las fixtures existentes con `guarded = []` (las usan otros candados; son el caso real que este detecta).
- Modelos con constructor que exige argumentos: se informan como «no se pudo instanciar», sin fixture propia.
- Columnas sensibles dentro de `fillable` (p. ej. `es_administrador` llenable desde un formulario): necesita una
  lista de nombres por sistema; es otra regla.
- Meter los candados en `todos()` (CAN-W19, decisión de César).
- El gemelo municipal `laravel-muni-candados`.
- Subir versión, tag y release.

PLAN_LISTO
