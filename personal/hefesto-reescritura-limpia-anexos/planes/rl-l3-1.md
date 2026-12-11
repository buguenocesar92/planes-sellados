# Plan rl-l3-1: finalidades y textos informativos (reescritura limpia de hefesto/laravel-shared, carril L3, parte 1)

Objetivo: escribir desde cero, en este repo sin historia, la parte de **finalidades del tratamiento** y **textos
informativos versionados** del módulo de privacidad (Ley 21.719) de `hefesto/laravel-shared` 1.0.0. Lo que sigue es el
CONTRATO que usan los sistemas de Hefesto. No hay código previo que mirar ni que copiar: no busques el paquete viejo,
ni otros repos, ni `vendor/hefesto`. Todo lo necesario está en este plan.

Prohibido escribir las palabras «muni», «municipal» o «Graneros» en código, comentarios, nombres o textos.

## Diagnóstico

El repo ya trae el esqueleto del carril L0 (composer.json `hefesto/laravel-shared`, `HefestoSharedServiceProvider`
auto-descubierto que hace `mergeConfigFrom` de `config/privacidad.php` y `loadMigrationsFrom(database/migrations)`,
`tests/TestCase.php` con Testbench sobre SQLite en memoria y `privacidad.sistema` fijado, Pest, PHPStan nivel 8, Pint).
`tests/Pest.php` de L0 ya aplica `Hefesto\Shared\Tests\TestCase` y `RefreshDatabase` a todo `tests/`
(`->in(__DIR__)`): los tests de este plan NO declaran `uses(...)`. Las migraciones de L0 usan `2026_08_01_*`; las de
este plan, `2026_08_10_*`. El CI del Xeon corre la suite en SQLite, MariaDB 11 y PostgreSQL 17.

Reglas de L0 que valen aquí: en `src/`, `config/` y `database/` **no** se usan los helpers globales `config()`,
`app()`, `auth()`, `now()`, `request()`: se usan `Illuminate\Support\Facades\Config`, `DB`, `Schema`,
`Illuminate\Support\Carbon::now()` o contratos inyectados. En `tests/` sí se pueden usar. `declare(strict_types=1);`
en todo archivo de `src/`. En PostgreSQL una transacción abortada no admite más consultas: todo test que espera un
`QueryException` termina en la sentencia que falla.

Uso real en los consumidores (por eso cada nombre de abajo es contrato y no se puede cambiar):
- `calify-fit-api:database/migrations/2026_11_14_000001_register_calify_health_purpose.php:18-37`: inserta con
  `DB::table('privacidad_finalidades')->insertOrIgnore([...])` las columnas `sistema`, `codigo`, `nombre`,
  `descripcion`, `base_licitud` (`'consentimiento'`), `excepcion_dato_sensible` (`'consentimiento_expreso'`),
  `es_accesoria`, `admite_nna`, `categorias_datos` (`'["salud"]'`), `activa`, `created_at`, `updated_at`. Esa
  migración tiene timestamp `2026_11_14`; otra de un panel (`2026_09_03_000000`) altera `privacidad_bitacora`. Por eso
  las migraciones de este plan llevan timestamp `2026_08_10_*`.
- `calify-fit-api:tests/Feature/Calify/HealthConsentServiceTest.php:35-51,70`: lee
  `Finalidad::query()->delSistema(...)->where('codigo', ...)->where('activa', true)->first()` y exige con `toBe`
  (estricto): `base_licitud === BaseLicitud::Consentimiento`, `categorias_datos === [CategoriaDato::Salud]` (un array,
  no una Collection), `excepcion_dato_sensible === ExcepcionDatoSensible::ConsentimientoExpreso`, booleanos reales;
  llama `validarInvariantes()` y espera que no lance; cuenta `1` fila tras dos `insertOrIgnore`; desactiva con
  `->update(['activa' => false])` por query builder (no puede haber trigger en esta tabla).
- `hefesto-laravel-arcop-panel:tests/BandejaTest.php:18-21`: `Finalidad::create([... 'base_licitud' => BaseLicitud::FuncionLegal, 'norma_habilitante' => '...'])`.
- `calify-fit-api:app/Support/Calify/HealthConsent.php:33,48` y `app/Console/Commands/PublishHealthConsentText.php:31,63`:
  `app(Textos::class)->vigente(string $codigo): ?TextoInformativo` y `->publicar(string $codigo, string $contenido): TextoInformativo`;
  leen `->version` (int estricto, va a una Data class tipada), `->hash` (sha256 hex, comparado con `hash_equals`),
  `->contenido`, `->vigente_desde->toIso8601String()` y `->getKey()`.
- `calify-fit-api:tests/Feature/Calify/HealthConsentServiceTest.php:167-186`: la primera versión es `1`, cada
  publicación suma 1, `hash === hash('sha256', $contenido)` del contenido tal como llega (sin recortar), y cuenta filas
  de `privacidad_textos`.
- `calify-fit-api:tests/Feature/Calify/ConsentEndpointsTest.php:33`: con `travelTo`, `vigente_desde` es la hora congelada.
- `calify-fit-api:config/privacidad.php:10`: «las finalidades, los textos y la bitácora se filtran por» `privacidad.sistema`.

## Decisiones

(Tomadas por el arquitecto donde el uso de los consumidores no fija el comportamiento; siempre la opción más
protectora para el titular según la Ley 21.719.)
1. `Finalidad::validarInvariantes()` corre también en el evento `saving` del modelo (crear y actualizar con
   Eloquent). Reglas: (a) `sistema`, `codigo` y `nombre` no en blanco; (b) `base_licitud = FuncionLegal` exige
   `norma_habilitante` no en blanco; (c) si alguna categoría de `categorias_datos` es sensible, `excepcion_dato_sensible`
   es obligatoria; (d) `es_accesoria = true` exige `base_licitud = Consentimiento`; (e) `plazo_conservacion_meses` no
   nulo exige `norma_conservacion` no en blanco, y debe ser ≥ 1. Falla → `FinalidadInvalida` (extiende `\DomainException`).
2. Las columnas `norma_conservacion` (?string) y `plazo_conservacion_meses` (?int) se agregan para que el carril ARCOP
   (supresión) pueda decidir qué finalidades obligan a conservar datos. Este plan solo las crea y valida (regla e).
3. Los textos se separan por `privacidad.sistema` **y** por código; la numeración de versión va por (sistema, código).
   Si `privacidad.sistema` está en blanco, `Textos` lanza `\LogicException` (no se publica evidencia sin sistema).
4. `Textos::publicar` rechaza contenido o código en blanco (`\InvalidArgumentException`). Si el contenido es idéntico
   (mismo hash) a la última versión del código, devuelve esa versión sin crear otra. Publicar un contenido anterior
   después de otro distinto sí crea versión nueva.
5. Publicar NO escribe en la bitácora (un consumidor cuenta exactamente las entradas de una aceptación).
6. Un texto publicado es inmutable: el modelo lanza `\LogicException` al actualizar o borrar, y la base lo impide con
   trigger `BEFORE UPDATE` y `BEFORE DELETE` en SQLite, MariaDB/MySQL y PostgreSQL.
7. Enums con más casos que los que usan hoy los consumidores (ningún consumidor hace `match` sobre ellos); los valores
   de la tabla de la Tarea 1 son definitivos.

## Patrones de diseño (Refactoring Guru)

**No.** Son modelos Eloquent, enums y un servicio pequeño; un cast propio es la herramienta del framework, no un patrón
que haya que introducir.

## Tarea 1: enums de privacidad

Archivos a crear:
- `src/Privacidad/BaseLicitud.php`
- `src/Privacidad/CategoriaDato.php`
- `src/Privacidad/ExcepcionDatoSensible.php`
- `src/Privacidad/MedioDeConsentimiento.php`
- `tests/Privacidad/Consentimiento/EnumsDePrivacidadTest.php`

Todos `enum X: string` en `namespace Hefesto\Shared\Privacidad;`, con `declare(strict_types=1);`. Casos y valores EXACTOS:

| Enum | Caso → valor |
|---|---|
| `BaseLicitud` | `Consentimiento` → `consentimiento`; `FuncionLegal` → `funcion_legal`; `ObligacionLegal` → `obligacion_legal`; `Contrato` → `contrato`; `InteresVital` → `interes_vital`; `InteresLegitimo` → `interes_legitimo` |
| `CategoriaDato` | `Identificacion` → `identificacion`; `Contacto` → `contacto`; `Ubicacion` → `ubicacion`; `Financiero` → `financiero`; `Salud` → `salud`; `Biometrico` → `biometrico`; `OrigenEtnico` → `origen_etnico`; `Socioeconomico` → `socioeconomico`; `Creencias` → `creencias`; `VidaSexual` → `vida_sexual` |
| `ExcepcionDatoSensible` | `ConsentimientoExpreso` → `consentimiento_expreso`; `MandatoLegal` → `mandato_legal`; `InteresVital` → `interes_vital`; `PublicadoPorElTitular` → `publicado_por_el_titular` |
| `MedioDeConsentimiento` | `FirmaDigital` → `firma_digital`; `FirmaPapel` → `firma_papel`; `VerbalRegistrada` → `verbal_registrada` |

`CategoriaDato` agrega `public function esSensible(): bool` que devuelve `true` exactamente para `Salud`, `Biometrico`,
`OrigenEtnico`, `Socioeconomico`, `Creencias` y `VidaSexual` (con `match` exhaustivo, sin `default`).

Test COMPLETO `tests/Privacidad/Consentimiento/EnumsDePrivacidadTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\CategoriaDato;
use Hefesto\Shared\Privacidad\ExcepcionDatoSensible;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;

it('expone los valores que los consumidores guardan en la base', function () {
    expect(BaseLicitud::from('consentimiento'))->toBe(BaseLicitud::Consentimiento)
        ->and(BaseLicitud::FuncionLegal->value)->toBe('funcion_legal')
        ->and(CategoriaDato::Salud->value)->toBe('salud')
        ->and(ExcepcionDatoSensible::ConsentimientoExpreso->value)->toBe('consentimiento_expreso')
        ->and(MedioDeConsentimiento::FirmaDigital->value)->toBe('firma_digital')
        ->and(MedioDeConsentimiento::FirmaPapel->value)->toBe('firma_papel')
        ->and(MedioDeConsentimiento::VerbalRegistrada->value)->toBe('verbal_registrada');
});

it('tiene exactamente los casos acordados', function () {
    expect(array_map(fn ($c) => $c->value, BaseLicitud::cases()))->toBe([
        'consentimiento', 'funcion_legal', 'obligacion_legal', 'contrato', 'interes_vital', 'interes_legitimo',
    ])->and(count(CategoriaDato::cases()))->toBe(10)
        ->and(count(ExcepcionDatoSensible::cases()))->toBe(4)
        ->and(count(MedioDeConsentimiento::cases()))->toBe(3);
});

it('marca como sensibles solo las categorías de datos sensibles', function () {
    $sensibles = array_values(array_filter(CategoriaDato::cases(), fn (CategoriaDato $c) => $c->esSensible()));

    expect($sensibles)->toBe([
        CategoriaDato::Salud,
        CategoriaDato::Biometrico,
        CategoriaDato::OrigenEtnico,
        CategoriaDato::Socioeconomico,
        CategoriaDato::Creencias,
        CategoriaDato::VidaSexual,
    ]);
});
```

Verificación:
- Rojo (antes de crear los enums): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 1 --rojo 'vendor/bin/pest tests/Privacidad/Consentimiento/EnumsDePrivacidadTest.php'` → sale distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 1 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Privacidad/Consentimiento/EnumsDePrivacidadTest.php'` → 0, 3 tests pasados.

Criterios: 4 enums con los valores exactos; `esSensible` sin `default`. Commit:
`git commit --only -- src/Privacidad/BaseLicitud.php src/Privacidad/CategoriaDato.php src/Privacidad/ExcepcionDatoSensible.php src/Privacidad/MedioDeConsentimiento.php tests/Privacidad/Consentimiento/EnumsDePrivacidadTest.php -m "Enums de base de licitud, categorías, excepciones y medios de consentimiento"`
(antes `git add` de esos archivos nuevos).

## Tarea 2: tabla y modelo `Finalidad`

Archivos a crear:
- `database/migrations/2026_08_10_000001_create_privacidad_finalidades_table.php`
- `src/Privacidad/FinalidadInvalida.php` (`final class FinalidadInvalida extends \DomainException {}`)
- `src/Privacidad/Casts/ListaDeCategorias.php`
- `src/Privacidad/Modelos/Finalidad.php`
- `tests/Privacidad/Consentimiento/FinalidadTest.php`

Migración (clase anónima `return new class extends Migration`), `up()` empieza con
`if (Schema::hasTable('privacidad_finalidades')) { return; }` y crea:

```php
Schema::create('privacidad_finalidades', function (Blueprint $t) {
    $t->id();
    $t->string('sistema', 100);
    $t->string('codigo', 100);
    $t->string('nombre');
    $t->text('descripcion')->nullable();
    $t->string('base_licitud', 40);
    $t->string('excepcion_dato_sensible', 40)->nullable();
    $t->boolean('es_accesoria')->default(false);
    $t->boolean('admite_nna')->default(false);
    $t->json('categorias_datos')->nullable();
    $t->boolean('activa')->default(true);
    $t->string('norma_habilitante')->nullable();
    $t->string('norma_conservacion')->nullable();
    $t->unsignedInteger('plazo_conservacion_meses')->nullable();
    $t->timestamps();
    $t->unique(['sistema', 'codigo']);
});
```
`down()`: `Schema::dropIfExists('privacidad_finalidades');`. Sin triggers.

Cast `Hefesto\Shared\Privacidad\Casts\ListaDeCategorias implements Illuminate\Contracts\Database\Eloquent\CastsAttributes`:
- `get`: `null` o `''` → `[]`; si no, `json_decode($valor, true, flags: JSON_THROW_ON_ERROR)` y devuelve
  `array_values(array_map(fn ($v) => CategoriaDato::from((string) $v), $lista))` (tipo `list<CategoriaDato>`).
- `set`: acepta `null` (→ `null`) o un array de `CategoriaDato|string`; normaliza a valores string
  (`$c instanceof CategoriaDato ? $c->value : CategoriaDato::from($c)->value`) y devuelve
  `json_encode(array_values($valores), JSON_THROW_ON_ERROR)`.

Modelo `Hefesto\Shared\Privacidad\Modelos\Finalidad extends Illuminate\Database\Eloquent\Model`:
- `protected $table = 'privacidad_finalidades';`
- `$fillable`: `sistema, codigo, nombre, descripcion, base_licitud, excepcion_dato_sensible, es_accesoria, admite_nna, categorias_datos, activa, norma_habilitante, norma_conservacion, plazo_conservacion_meses`.
- `$attributes = ['es_accesoria' => false, 'admite_nna' => false, 'activa' => true];`
- `casts()`: `base_licitud` → `BaseLicitud::class`, `excepcion_dato_sensible` → `ExcepcionDatoSensible::class`,
  `categorias_datos` → `ListaDeCategorias::class`, `es_accesoria`/`admite_nna`/`activa` → `'boolean'`,
  `plazo_conservacion_meses` → `'integer'`.
- `public function scopeDelSistema(Builder $query, string $sistema): Builder` → `where('sistema', $sistema)`.
  (Método público con prefijo `scope`: debe poder llamarse como `Finalidad::query()->delSistema('x')`.)
- `protected static function booted(): void { static::saving(fn (Finalidad $f) => $f->validarInvariantes()); }`
- `public function validarInvariantes(): void` con las reglas (a)–(e) de «Decisiones», en ese orden, cada una con un
  mensaje en español que nombre el código de la finalidad. «En blanco» = `trim((string) $valor) === ''`.
  Las categorías se leen de `$this->categorias_datos` (ya casteadas).

Test COMPLETO `tests/Privacidad/Consentimiento/FinalidadTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\BaseLicitud;
use Hefesto\Shared\Privacidad\CategoriaDato;
use Hefesto\Shared\Privacidad\ExcepcionDatoSensible;
use Hefesto\Shared\Privacidad\FinalidadInvalida;
use Hefesto\Shared\Privacidad\Modelos\Finalidad;
use Illuminate\Support\Facades\DB;

function l3InsertarFinalidadDeSalud(string $sistema = 's', string $codigo = 'c'): void
{
    DB::table('privacidad_finalidades')->insertOrIgnore([
        'sistema' => $sistema,
        'codigo' => $codigo,
        'nombre' => 'Datos de salud',
        'descripcion' => null,
        'base_licitud' => 'consentimiento',
        'excepcion_dato_sensible' => 'consentimiento_expreso',
        'es_accesoria' => true,
        'admite_nna' => false,
        'categorias_datos' => '["salud"]',
        'activa' => true,
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

it('lee con casts estrictos una finalidad insertada por query builder', function () {
    l3InsertarFinalidadDeSalud();

    $f = Finalidad::query()->delSistema('s')->where('codigo', 'c')->where('activa', true)->first();

    expect($f)->toBeInstanceOf(Finalidad::class)
        ->and($f->sistema)->toBe('s')
        ->and($f->codigo)->toBe('c')
        ->and($f->base_licitud)->toBe(BaseLicitud::Consentimiento)
        ->and($f->categorias_datos)->toBe([CategoriaDato::Salud])
        ->and($f->excepcion_dato_sensible)->toBe(ExcepcionDatoSensible::ConsentimientoExpreso)
        ->and($f->es_accesoria)->toBeTrue()
        ->and($f->admite_nna)->toBeFalse()
        ->and($f->activa)->toBeTrue();

    $f->validarInvariantes();
});

it('no duplica con insertOrIgnore el mismo sistema y código', function () {
    l3InsertarFinalidadDeSalud();
    l3InsertarFinalidadDeSalud();
    l3InsertarFinalidadDeSalud('otro');

    expect(DB::table('privacidad_finalidades')->count())->toBe(2);
});

it('filtra por sistema', function () {
    l3InsertarFinalidadDeSalud('s');

    expect(Finalidad::query()->delSistema('otro')->count())->toBe(0)
        ->and(Finalidad::query()->delSistema('s')->count())->toBe(1);
});

it('permite desactivar una finalidad por query builder', function () {
    l3InsertarFinalidadDeSalud();

    DB::table('privacidad_finalidades')->where('codigo', 'c')->update(['activa' => false]);

    expect(Finalidad::query()->where('codigo', 'c')->first()->activa)->toBeFalse();
});

it('crea una finalidad de función legal con sus valores por defecto', function () {
    $f = Finalidad::create([
        'sistema' => 's',
        'codigo' => 'r',
        'nombre' => 'Registro',
        'base_licitud' => BaseLicitud::FuncionLegal,
        'norma_habilitante' => 'Ley 19.880',
    ])->refresh();

    expect($f->activa)->toBeTrue()
        ->and($f->es_accesoria)->toBeFalse()
        ->and($f->admite_nna)->toBeFalse()
        ->and($f->categorias_datos)->toBe([])
        ->and($f->excepcion_dato_sensible)->toBeNull()
        ->and($f->base_licitud)->toBe(BaseLicitud::FuncionLegal);
});

it('guarda las categorías como lista de valores', function () {
    $f = Finalidad::create([
        'sistema' => 's',
        'codigo' => 'k',
        'nombre' => 'Contacto',
        'base_licitud' => BaseLicitud::Contrato,
        'categorias_datos' => [CategoriaDato::Contacto, 'identificacion'],
    ]);

    expect(DB::table('privacidad_finalidades')->where('id', $f->getKey())->value('categorias_datos'))
        ->toBe('["contacto","identificacion"]')
        ->and($f->refresh()->categorias_datos)->toBe([CategoriaDato::Contacto, CategoriaDato::Identificacion]);
});

it('rechaza una función legal sin norma habilitante', function (?string $norma) {
    expect(fn () => Finalidad::create([
        'sistema' => 's',
        'codigo' => 'r',
        'nombre' => 'Registro',
        'base_licitud' => BaseLicitud::FuncionLegal,
        'norma_habilitante' => $norma,
    ]))->toThrow(FinalidadInvalida::class);

    expect(DB::table('privacidad_finalidades')->count())->toBe(0);
})->with([null, '', '   ']);

it('rechaza datos sensibles sin excepción que los habilite', function () {
    expect(fn () => Finalidad::create([
        'sistema' => 's',
        'codigo' => 'salud',
        'nombre' => 'Salud',
        'base_licitud' => BaseLicitud::Consentimiento,
        'categorias_datos' => [CategoriaDato::Salud],
    ]))->toThrow(FinalidadInvalida::class);
});

it('rechaza una finalidad accesoria que no se funda en el consentimiento', function () {
    expect(fn () => Finalidad::create([
        'sistema' => 's',
        'codigo' => 'acc',
        'nombre' => 'Accesoria',
        'base_licitud' => BaseLicitud::Contrato,
        'es_accesoria' => true,
    ]))->toThrow(FinalidadInvalida::class);
});

it('rechaza un plazo de conservación sin norma o menor que uno', function (?string $norma, int $meses) {
    expect(fn () => Finalidad::create([
        'sistema' => 's',
        'codigo' => 'cons',
        'nombre' => 'Conservación',
        'base_licitud' => BaseLicitud::ObligacionLegal,
        'norma_conservacion' => $norma,
        'plazo_conservacion_meses' => $meses,
    ]))->toThrow(FinalidadInvalida::class);
})->with([
    'sin norma' => [null, 12],
    'norma en blanco' => ['  ', 12],
    'plazo cero' => ['Código Tributario art. 17', 0],
]);

it('acepta un plazo de conservación con su norma', function () {
    $f = Finalidad::create([
        'sistema' => 's',
        'codigo' => 'cons',
        'nombre' => 'Conservación',
        'base_licitud' => BaseLicitud::ObligacionLegal,
        'norma_conservacion' => 'Código Tributario art. 17',
        'plazo_conservacion_meses' => 72,
    ])->refresh();

    expect($f->plazo_conservacion_meses)->toBe(72);
});

it('rechaza sistema, código o nombre en blanco', function (string $campo) {
    $datos = ['sistema' => 's', 'codigo' => 'x', 'nombre' => 'X', 'base_licitud' => BaseLicitud::Contrato];
    $datos[$campo] = '  ';

    expect(fn () => Finalidad::create($datos))->toThrow(FinalidadInvalida::class);
})->with(['sistema', 'codigo', 'nombre']);

it('valida también al actualizar con Eloquent', function () {
    $f = Finalidad::create([
        'sistema' => 's',
        'codigo' => 'u',
        'nombre' => 'U',
        'base_licitud' => BaseLicitud::Contrato,
    ]);

    $f->base_licitud = BaseLicitud::FuncionLegal;

    expect(fn () => $f->save())->toThrow(FinalidadInvalida::class);
    expect(Finalidad::query()->find($f->getKey())->base_licitud)->toBe(BaseLicitud::Contrato);
});
```

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 2 --rojo 'vendor/bin/pest tests/Privacidad/Consentimiento/FinalidadTest.php'` → distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 2 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Privacidad/Consentimiento'` → 0.

Criterios: columnas y unicidad exactas; `categorias_datos` es `list<CategoriaDato>`; invariantes en `saving`; PHPStan
nivel 8 sin errores ni baseline. Commit con `git commit --only -- <los 5 archivos>`, mensaje
«Finalidades del tratamiento con sus invariantes legales».

## Tarea 3: textos informativos versionados

Archivos a crear:
- `database/migrations/2026_08_10_000002_create_privacidad_textos_table.php`
- `src/Privacidad/Modelos/TextoInformativo.php`
- `src/Privacidad/Textos.php`
- `tests/Privacidad/Consentimiento/TextosTest.php`

Migración: `if (Schema::hasTable('privacidad_textos')) { return; }`, luego

```php
Schema::create('privacidad_textos', function (Blueprint $t) {
    $t->id();
    $t->string('sistema', 100);
    $t->string('codigo', 100);
    $t->unsignedInteger('version');
    $t->char('hash', 64);
    $t->longText('contenido');
    $t->dateTime('vigente_desde');
    $t->unique(['sistema', 'codigo', 'version']);
});
```
y después los triggers según `DB::connection()->getDriverName()`:
- `'sqlite'`:
  `DB::unprepared("CREATE TRIGGER privacidad_textos_sin_update BEFORE UPDATE ON privacidad_textos BEGIN SELECT RAISE(ABORT, 'privacidad_textos es inmutable'); END;");`
  y el mismo con `privacidad_textos_sin_delete BEFORE DELETE`.
- `'mysql'`, `'mariadb'`:
  `DB::unprepared("CREATE TRIGGER privacidad_textos_sin_update BEFORE UPDATE ON privacidad_textos FOR EACH ROW SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'privacidad_textos es inmutable'");`
  y el mismo con `privacidad_textos_sin_delete BEFORE DELETE`.
- `'pgsql'`:
  `DB::unprepared("CREATE OR REPLACE FUNCTION privacidad_textos_inmutable() RETURNS trigger LANGUAGE plpgsql AS \$\$ BEGIN RAISE EXCEPTION 'privacidad_textos es inmutable'; END; \$\$;");`
  y `DB::unprepared('CREATE TRIGGER privacidad_textos_sin_cambios BEFORE UPDATE OR DELETE ON privacidad_textos FOR EACH ROW EXECUTE FUNCTION privacidad_textos_inmutable();');`
- otro driver: nada.
`down()`: borra los triggers (`DROP TRIGGER IF EXISTS ...`; en pgsql `DROP TRIGGER IF EXISTS privacidad_textos_sin_cambios ON privacidad_textos` y `DROP FUNCTION IF EXISTS privacidad_textos_inmutable()`) y `Schema::dropIfExists('privacidad_textos')`.

Modelo `TextoInformativo extends Model`: `$table = 'privacidad_textos'`, `public $timestamps = false;`,
`$fillable = ['sistema', 'codigo', 'version', 'hash', 'contenido', 'vigente_desde']`,
`casts()`: `version` → `'integer'`, `vigente_desde` → `'datetime'`.
`booted()`: `static::updating(...)` y `static::deleting(...)` lanzan
`new \LogicException('Un texto informativo publicado no se modifica ni se borra: publica una versión nueva.')`.

Servicio `Hefesto\Shared\Privacidad\Textos` (clase no final, sin dependencias de constructor):
- `public function vigente(string $codigo): ?TextoInformativo` → la fila de mayor `version` con
  `sistema = $this->sistema()` y ese código, o `null`.
- `public function publicar(string $codigo, string $contenido): TextoInformativo`:
  1. `trim($codigo) === ''` o `trim($contenido) === ''` → `\InvalidArgumentException` («El texto informativo necesita código y contenido.»).
  2. `$sistema = $this->sistema()`; `$hash = hash('sha256', $contenido)` (contenido tal cual, sin recortar).
  3. Dentro de `DB::transaction`: `$ultima = TextoInformativo::query()->where('sistema', $sistema)->where('codigo', $codigo)->orderByDesc('version')->lockForUpdate()->first();`
     si `$ultima !== null && hash_equals($ultima->hash, $hash)` → devolver `$ultima`; si no,
     `TextoInformativo::create([... 'version' => ($ultima?->version ?? 0) + 1, 'vigente_desde' => Carbon::now()])`
     (`Illuminate\Support\Carbon`).
  4. No escribe en la bitácora.
- `private function sistema(): string`: `trim((string) Config::get('privacidad.sistema'))`; si es `''` →
  `\LogicException('Falta privacidad.sistema: declara el nombre del sistema en config/privacidad.php.')`.

Test COMPLETO `tests/Privacidad/Consentimiento/TextosTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonInterface;
use Hefesto\Shared\Privacidad\Modelos\TextoInformativo;
use Hefesto\Shared\Privacidad\Textos;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;

beforeEach(function () {
    config(['privacidad.sistema' => 'sistema-a']);
});

it('devuelve null si nunca se publicó el código', function () {
    expect(app(Textos::class)->vigente('c'))->toBeNull();
});

it('publica la versión 1 con el hash del contenido tal cual llega', function () {
    $this->travelTo(now()->startOfSecond());

    $t = app(Textos::class)->publicar('c', ' Texto A ');

    expect($t)->toBeInstanceOf(TextoInformativo::class)
        ->and($t->version)->toBe(1)
        ->and($t->hash)->toBe(hash('sha256', ' Texto A '))
        ->and(strlen($t->hash))->toBe(64)
        ->and($t->contenido)->toBe(' Texto A ')
        ->and($t->vigente_desde)->toBeInstanceOf(CarbonInterface::class)
        ->and($t->vigente_desde->equalTo(now()))->toBeTrue()
        ->and(app(Textos::class)->vigente('c')->getKey())->toBe($t->getKey());
});

it('suma una versión por publicación y la vigente es la última', function () {
    $textos = app(Textos::class);
    $textos->publicar('c', 'Texto uno');
    $v2 = $textos->publicar('c', 'Texto dos');
    $otro = $textos->publicar('otro', 'X');

    expect($v2->version)->toBe(2)
        ->and($otro->version)->toBe(1)
        ->and($textos->vigente('c')->getKey())->toBe($v2->getKey())
        ->and($textos->vigente('c')->contenido)->toBe('Texto dos')
        ->and(DB::table('privacidad_textos')->count())->toBe(3);
});

it('no crea versión si el contenido es idéntico al vigente', function () {
    $textos = app(Textos::class);
    $a = $textos->publicar('c', 'A');
    $otra = $textos->publicar('c', 'A');

    expect($otra->getKey())->toBe($a->getKey())
        ->and(DB::table('privacidad_textos')->count())->toBe(1);
});

it('publica como versión nueva un contenido anterior', function () {
    $textos = app(Textos::class);
    $textos->publicar('c', 'A');
    $textos->publicar('c', 'B');

    expect($textos->publicar('c', 'A')->version)->toBe(3);
});

it('separa los textos por sistema', function () {
    app(Textos::class)->publicar('c', 'A');
    config(['privacidad.sistema' => 'sistema-b']);

    expect(app(Textos::class)->vigente('c'))->toBeNull()
        ->and(app(Textos::class)->publicar('c', 'B')->version)->toBe(1);
});

it('rechaza contenido o código en blanco', function (string $codigo, string $contenido) {
    expect(fn () => app(Textos::class)->publicar($codigo, $contenido))->toThrow(InvalidArgumentException::class);
    expect(DB::table('privacidad_textos')->count())->toBe(0);
})->with([
    'contenido vacío' => ['c', ''],
    'contenido en blanco' => ['c', "  \n"],
    'código en blanco' => [' ', 'Texto'],
]);

it('exige privacidad.sistema', function () {
    config(['privacidad.sistema' => '  ']);

    expect(fn () => app(Textos::class)->publicar('c', 'A'))->toThrow(LogicException::class);
});

it('impide modificar o borrar un texto publicado desde el modelo', function () {
    $t = app(Textos::class)->publicar('c', 'A');

    expect(fn () => $t->update(['contenido' => 'otro']))->toThrow(LogicException::class)
        ->and(fn () => $t->delete())->toThrow(LogicException::class);
});

// Cada test termina en la sentencia que falla (en PostgreSQL la transacción queda abortada).
it('la base impide modificar un texto publicado', function () {
    $t = app(Textos::class)->publicar('c', 'A');

    expect(fn () => DB::table('privacidad_textos')->where('id', $t->getKey())->update(['contenido' => 'z']))
        ->toThrow(QueryException::class);
});

it('la base impide borrar un texto publicado', function () {
    $t = app(Textos::class)->publicar('c', 'A');

    expect(fn () => DB::table('privacidad_textos')->where('id', $t->getKey())->delete())
        ->toThrow(QueryException::class);
});
```

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 3 --rojo 'vendor/bin/pest tests/Privacidad/Consentimiento/TextosTest.php'` → distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 3 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'` → 0, suite completa verde.

Criterios: versión por (sistema, código), hash sin normalizar, inmutable en modelo y base (SQLite probado aquí;
MariaDB y PostgreSQL los prueba el CI del Xeon con el mismo test); `git grep -n -E "(^|[^:>$[:alnum:]_])(config|now|app|auth|request)\(" -- src database`
no devuelve nada. Commit con `git commit --only -- <los 4 archivos>`,
mensaje «Textos informativos versionados e inmutables».

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-1 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! git grep -n -i -E "(^|[^[:alpha:]])muni|graneros" -- src tests database && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
→ 0, sin hallazgos ALTO.

## Fuera de alcance

- Consentimientos, su tabla y `Bitacora::desvincular` (plan `rl-l3-2`).
- Bitácora, `RegistroDeEvidencia`, `TitularDeDatos`, `BuscaTitulares`, provider, config y CI (carril L0): no los
  modifiques; si algo de L0 falta o falla, detente y repórtalo en vez de reescribirlo.
- Solicitudes ARCOP, supresión y el uso de `norma_conservacion`/`plazo_conservacion_meses` (carril L4).
- `composer.lock` y `.composer-home/` no se commitean.
- No leer ni buscar código fuera de este repo (ni `~/Dev`, ni `vendor/hefesto`, ni otros paquetes de privacidad).

PLAN_LISTO
