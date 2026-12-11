# Plan md-php-validador — Filament valida en servidor con el Validator y LaravelRules::for rechaza claves extra

Worktree `~/ai-worktrees/hefesto-md-php-validador` · rama `fix/md-php-validador` (desde `origin/develop`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico (barrido de dev-41, confirmado leyendo el código)

- **M-1 (media).** `FilamentMapper::fieldComponent` (`packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php:64-105`)
  solo traduce `required`, largo, rango e `in` a métodos de Filament. `HasDeclarativeSchema::declarativeForm`
  (`HasDeclarativeSchema.php:50-53`) no agrega nada más. Resultado: un panel Filament hidratado desde el manifiesto
  guarda sin ejecutar en servidor `rut_mod11`, `ean13_gs1`, `regex`, `future_date`, `after_field` ni `required_if`.
  El docblock (`FilamentMapper.php:29-31`, `HasDeclarativeSchema.php:20-23`) promete que «la validación de servidor la
  hace siempre el Validator», y no es cierto salvo que el Resource llame a mano a `declarativeValidateOrFail`.
- **B-1 (baja).** `LaravelRules::for` (`packages/hefesto-php/src/Declarativo/Laravel/LaravelRules.php:19-29`) solo
  rechaza claves fuera del manifiesto si además se registra `LaravelRules::after()`. Con `$request->all()` y un modelo
  `$guarded = []` entra asignación masiva (`es_admin`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** Se reutiliza `DeclarativeFieldRule` (ya delega en el Validator).

## Contrato

- **M-1.** `HasDeclarativeSchema::declarativeForm(Schema $schema)` deja todos los campos de formulario
  (`Filament\Forms\Components\Field`, incluidos los anidados en `Wizard`/`Step`/`Fieldset`) con una regla de servidor que
  ejecuta `Validator::validate($manifest, <estado completo del formulario>, <now>, partial: false)` y falla el campo con
  el mensaje de `DeclarativeFieldRule::MENSAJES` de la primera regla fallida de ESE campo. Recomendación (no
  obligatoria): un `->rule(...)` por campo con una regla data-aware que lea los datos bajo el `statePath` del
  contenedor del formulario (en Filament la data del validador viene anidada, p. ej. `['data' => [...]]`), o
  `DeclarativeFieldRule` con un prefijo de ruta. Consultar la API real de Filament 5 en `vendor/filament` (o context7)
  antes de elegir; no inventar métodos. Para `lat_lng` (`gps_pin`, subcampos `x.lat`/`x.lng`) basta con que el error
  del Validator sobre el campo `x` quede en `x.lat` o en `x`.
- `FilamentMapper::formComponents` puede seguir siendo «solo presentación» si la regla se agrega en `declarativeForm`;
  en ese caso el docblock de `FilamentMapper` se corrige para decir que la validación la agrega `declarativeForm`.
- **B-1 (re-plan del arquitecto, 27-nov, ratifica la resolución del bloqueo).** `LaravelRules::for` falla cerrado
  ante claves fuera del manifiesto aunque no se registre `after()`. El error `unknown_field` cae en la PROPIA clave
  desconocida (no en un campo del manifiesto), como el del hook `after()`, para que la paridad con los vectores
  (`ui_validacion-0023`) siga siendo por construcción. Implementación ya hecha en `1668288`: `DeclarativeFieldRule`
  implementa `ValidatorAwareRule` y agrega el error con `$validator->errors()->add($clave, …)`; `after()` no lo duplica.
  **Falta (esta ronda):** si la regla corre sin validador asignado (`$this->validator === null`), debe fallar cerrado
  con `$fail(<mensaje unknown_field de la primera clave desconocida>)` en vez de no hacer nada; con un test unitario
  que llame a `DeclarativeFieldRule::validate()` directamente (sin `setValidator`), con `setData` de un payload con
  `es_admin`, y compruebe que `$fail` se llamó con un mensaje que contiene `es_admin`.
  El test «rechaza claves fuera del manifiesto (asignación masiva)» queda con `->keys())->toBe(['es_admin'])` (sin
  cambios) y el de paridad con los vectores no se toca. Borrar `bloqueo.md` al terminar.

## Tarea 1 — Filament ejecuta el Validator del contrato al guardar

Fixture nuevo `packages/hefesto-php/tests/Declarativo/Filament/Fixtures/FormularioFicha.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Php\Tests\Declarativo\Filament\Fixtures;

use Filament\Schemas\Concerns\InteractsWithSchemas;
use Filament\Schemas\Contracts\HasSchemas;
use Filament\Schemas\Schema;
use Livewire\Component;

/** Formulario Livewire con el esquema declarativo de ficha_comercio, como lo montaría un panel. */
final class FormularioFicha extends Component implements HasSchemas
{
    use InteractsWithSchemas;

    /** @var array<string, mixed> */
    public ?array $data = [];

    /** @var array<string, mixed>|null */
    public ?array $guardado = null;

    public function mount(): void
    {
        $this->form->fill();
    }

    public function form(Schema $schema): Schema
    {
        return FichaResourceFalso::declarativeForm($schema)->statePath('data');
    }

    public function save(): void
    {
        $this->guardado = $this->form->getState();
    }

    public function render(): string
    {
        return '<div>{{ $this->form }}</div>';
    }
}
```

Test nuevo `packages/hefesto-php/tests/Declarativo/Filament/ValidacionServidorTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Php\Tests\Declarativo\Filament\FilamentTestCase;
use Hefesto\Php\Tests\Declarativo\Filament\Fixtures\FormularioFicha;
use Livewire\Livewire;

uses(FilamentTestCase::class);

// Livewire cifra el snapshot: el test necesita una APP_KEY propia (aleatoria, nunca una real).
beforeEach(fn () => config(['app.key' => 'base64:'.base64_encode(random_bytes(32))]));

const FICHA_FORM = ['rut' => '12.345.678-5', 'sku' => 'ABC-1234', 'categoria' => 'almacen',
    'abre_en' => '2099-11-26T08:00:00-03:00', 'cierra_en' => '2099-11-26T20:00:00-03:00', 'despacho' => false];

it('un formulario válido guarda', function () {
    Livewire::test(FormularioFicha::class)
        ->set('data', FICHA_FORM)
        ->call('save')
        ->assertHasNoErrors()
        ->assertSet('guardado.rut', '12.345.678-5');
});

it('un RUT con dígito verificador inválido no guarda: rut_mod11 corre en servidor', function () {
    Livewire::test(FormularioFicha::class)
        ->set('data', ['rut' => '12.345.678-9'] + FICHA_FORM)
        ->call('save')
        ->assertHasErrors(['data.rut'])
        ->assertSet('guardado', null);
});

it('un sku fuera del regex no guarda', function () {
    Livewire::test(FormularioFicha::class)
        ->set('data', ['sku' => 'abc'] + FICHA_FORM)
        ->call('save')
        ->assertHasErrors(['data.sku'])
        ->assertSet('guardado', null);
});

it('cierra_en anterior a abre_en no guarda: after_field corre en servidor', function () {
    Livewire::test(FormularioFicha::class)
        ->set('data', ['cierra_en' => '2099-11-26T07:00:00-03:00'] + FICHA_FORM)
        ->call('save')
        ->assertHasErrors(['data.cierra_en'])
        ->assertSet('guardado', null);
});
```

Notas para el constructor:
- `FICHA_FORM` debe ser válido según `schemas/modulos/ficha_comercio.ui.schema.json`. Si el manifiesto exige otros
  campos u otro formato (p. ej. `despacho` requerido_if, `sku` con otro regex, `abre_en`/`cierra_en` con
  `future_date`/`after_field` distinto de lo supuesto), ajustar SOLO los valores de `FICHA_FORM` y de los casos
  inválidos para que cada test pruebe la regla que nombra (rut_mod11, regex, after_field), y anotar el ajuste en
  `reporte.md`. Si el manifiesto no tiene regla `after_field` entre `cierra_en` y `abre_en`, reemplazar ese test por
  uno de una regla entre campos que sí declare (`required_if` u otra) y anotarlo.
- Si `FilamentTestCase` no registra la vista o el componente Livewire, registrarlo en el propio test
  (`Livewire::component(...)`) sin tocar `FilamentTestCase` salvo que sea imprescindible; anotarlo.
- Los tests de `FilamentMapperTest.php` y `StepUpEnResourceTest.php` deben seguir en verde sin cambios.

Rojo: antes del cambio fallan los tres tests de reglas (el de RUT, el de sku y el de cierra_en) porque el
formulario guarda igual.

Verificación:
- `bash $S/verificar.sh md-php-validador 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Filament/ValidacionServidorTest.php'`
- `bash $S/verificar.sh md-php-validador 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo'`

## Tarea 2 — LaravelRules::for rechaza claves extra sin after()

Agregar a `packages/hefesto-php/tests/Declarativo/LaravelRulesTest.php` (usa los imports ya presentes):

```php
it('sin after() igual rechaza claves fuera del manifiesto (falla cerrado)', function () {
    $m = Manifest::fromFile(Sello::ruta('remate_cierre'));
    $fabrica = new Factory(new Translator(new ArrayLoader, 'es'));
    $v = $fabrica->make(REMATE_VALIDO + ['es_admin' => true], LaravelRules::for($m, false, '2026-11-26T12:00:00Z'));

    expect($v->fails())->toBeTrue()
        ->and(implode(' ', $v->errors()->all()))->toContain('es_admin')
        ->and(implode(' ', $v->errors()->all()))->toContain('no está permitido');
});

it('sin after() un payload válido sigue pasando', function () {
    $m = Manifest::fromFile(Sello::ruta('remate_cierre'));
    $fabrica = new Factory(new Translator(new ArrayLoader, 'es'));

    expect($fabrica->make(REMATE_VALIDO, LaravelRules::for($m, false, '2026-11-26T12:00:00Z'))->passes())->toBeTrue();
});
```

Y actualizar la aserción del test «rechaza claves fuera del manifiesto (asignación masiva)» como dice el contrato.

Rojo: antes del cambio falla «sin after() igual rechaza claves fuera del manifiesto».

Verificación:
- `bash $S/verificar.sh md-php-validador 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/LaravelRulesTest.php'`
- `bash $S/verificar.sh md-php-validador 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'`

## Tarea final

- `bash $S/verificar.sh md-php-validador final 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales por tarea, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- `Validator.php` y las reglas del contrato (no cambian), el sync (`Declarativo/Sync`), data-py, clientes JS.
- `packages/hefesto-php/vendor/` (copiado para correr tests; no se commitea).
- Cualquier archivo fuera de `packages/hefesto-php/src/Declarativo/{Filament,Laravel}/` y `packages/hefesto-php/tests/Declarativo/`.

PLAN_LISTO
