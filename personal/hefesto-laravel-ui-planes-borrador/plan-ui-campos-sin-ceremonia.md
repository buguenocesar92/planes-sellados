# ui-campos-sin-ceremonia — el error llega solo, el campo siempre tiene nombre y hay un campo de monto en pesos

Carril 4 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-07, P2-6).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-campos-sin-ceremonia` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4, illuminate ^13, Pest ^4, PHPStan nivel 8 solo sobre `src/`, Livewire del vendor (4.4.8, llega con
filament ^5.10.1), Alpine el que trae Livewire. Convenciones: `DESIGN.md` y la skill `blade-livewire-design`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

No toca `button.blade.php` (PR #12) ni los tamaños de fuente y de área táctil (carril `ui-tacto-y-movil`).

## Diagnóstico

Verificado leyendo `develop` (commit `832b69a`).

- **H-07, error a mano — cierto.** Los ocho componentes con mensaje propio solo conocen el error si se lo pasan:
  `input.blade.php:5,57-59,121,139`, `select.blade.php:7,52-54,99,126`, `textarea.blade.php:4,62-64,167,188`,
  `checkbox.blade.php:23,66-68,156`, `switch.blade.php:6,45-47,80`, `radio-group.blade.php:7,59,110,123`,
  `checkbox-group.blade.php:25,81,196`, `combobox.blade.php:15,130,309,400`. Ninguno mira la bolsa.
- **El paquete ya sabe leer la bolsa compartida**, en dos sitios y con el mismo código copiado:
  `error-summary.blade.php:18-31` y `asistente.blade.php:268-280`. Lo que falta es que el campo haga lo mismo.
  Livewire comparte su bolsa con las vistas durante el render (`View::share('errors', …)`, leído en
  `vendor/livewire/livewire/src/Features/SupportValidation/SupportValidation.php:33-48`), así que el mismo camino
  sirve dentro de un componente Livewire.
- **Tres envoltorios reenvían el error al `input`:** `rut-input.blade.php:209`, `input-password.blade.php:183`,
  `date-input.blade.php:184,201,247`. Trampa real en `rut-input`: su Alpine guarda `serverError: @js((bool) $error)`
  (`:143`), repinta el borde con eso (`:198`) y ata `x-bind:aria-invalid` a eso (`:223`). Si el error lo resolviera
  solo el `input` de adentro, Alpine le **quitaría** el `aria-invalid` y el borde rojo al montar.
- **Casillas que comparten nombre.** `checkbox.blade.php:27` (`value` de fábrica `'1'`) y `checkbox-group.blade.php:45`
  (cada casilla del grupo se llama `name[]`). Un error de `dias` no puede repetirse debajo de cada casilla.
- **H-07, rótulo — cierto, con un matiz.** `label` admite `null` y no se emite: `input.blade.php:2,102`,
  `select.blade.php:2,84`, `textarea.blade.php:2,144`, `switch.blade.php:2,68`, `radio-group.blade.php:3,93`,
  `combobox.blade.php:3,276`. En `checkbox` el texto del slot también cuenta como rótulo (`checkbox.blade.php:98`):
  ahí la auditoría se queda corta, no es un defecto. `checkbox-group` ya exige `legend` (`:3`) y `rut-input`,
  `date-input` e `input-password` traen rótulo de fábrica.
- **El propio banco del paquete corre en `local` y tiene campos sin rótulo:** `testbench.yaml:18` (`APP_ENV=local`),
  `workbench/resources/views/formulario.blade.php:6` (`radio-group`) y `:9` (`textarea`). `workbench/ejemplos.php` no
  trae ejemplo de `textarea`, `checkbox`, `switch` ni `radio-group`, así que la vitrina los rinde pelados
  (`workbench/routes/web.php:46-64`; la excepción se atrapa en `:66-72`).
- **P2-6, campo de monto — cierto que falta** (no hay ningún componente de monto en `resources/views/components/`).
  **La receta de la auditoría («valor crudo en el input oculto») se descarta**: el paquete ya decidió, medido, que un
  campo con formato viaja en UN solo input (`rut-input.blade.php:19-34`: con el oculto, sin JS llega al servidor el
  valor viejo; con dos campos, Alpine y `wire:model` pelean). El valor crudo se entrega igual, por otro camino (Tarea 3).
- **Ya existe el patrón para enlazar un valor que vive en Alpine:** `x-modelable` en `calendar.blade.php:122`,
  `otp-input.blade.php:27` y `rating`, con candado en `tests/ComponentesLivewireTest.php:35-41`. Y el patrón
  `init()`/`destroy()` para escuchar al formulario: `input-password.blade.php:120-135`.
- **Pruebas que leen estos componentes y tienen que seguir verdes sin tocarse:** `tests/CamposConErrorTest.php`
  (`:318` props públicas, `:414` bordes del RUT), `tests/CamposChilenosTest.php:164`, `tests/CampoDeClaveTest.php:93-103`,
  `tests/ComponentesFormularioTest.php`, `tests/ComponentesLivewireTest.php`, `tests/GrupoDeCasillasTest.php`,
  `tests/TextareaYCasillaTest.php`, `tests/BuscadorEnListaLargaTest.php`, `tests/AnuncioYResumenTest.php:409-419`
  (comparte una `MessageBag` suelta, no un `ViewErrorBag`), `tests/FormularioDeTramiteTest.php`,
  `tests/AsistenteDePasosTest.php` y el banco `tests/navegador/asistente-livewire.php:53,107` (un `addError('medico')`
  con un `input name="medico"`: desde este carril ese campo además muestra su mensaje).
- **Nombres de función en las pruebas:** son globales y `tests/ArchivosDePruebaIndependientesTest.php` prohíbe usar
  una función declarada en otro `*Test.php`. `fuenteSinComentarios`, `motivoDe` y el dataset `controles` ya existen:
  este plan usa los prefijos `csc…` y `monto…`, y de los compartidos solo `fuenteDeLaVista()` (`tests/Helpers/`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una función de apoyo que nueve vistas llaman igual (como ya hacen con `Nonce::attr()`) y un componente Blade nuevo que envuelve a `input`; no hay jerarquía ni familia de objetos que un patrón ordene.

## Tarea 1 — El campo encuentra su error solo

**Archivos:** `src/Support/Campo.php` (nuevo), `resources/views/components/{input,select,textarea,checkbox,switch,radio-group,checkbox-group,combobox,rut-input}.blade.php`,
`tests/CamposSinCeremoniaTest.php` (nuevo). `input-password.blade.php` y `date-input.blade.php` **no se tocan**
(reenvían `:error` al `input`, que ya resuelve).

**Contrato:**

- `Hefesto\Ui\Support\Campo` (clase `final`, métodos estáticos, PHPStan nivel 8):
  - `clave(?string $name): string` — el `name` del HTML convertido a clave de validación:
    `items[0][rut]` → `items.0.rut`, `dias[]` → `dias`, `null` → `''`.
  - `error(mixed $error, ?string $name, ComponentAttributeBag $attributes, array $claves = []): string` — el mensaje
    que el campo debe mostrar, o `''`.
    1. Si `$error` **no es `null`**, manda el consumidor: se devuelve como cadena (`false` y `''` dan `''`). No se
       mira la bolsa. Así `:error="$errors->first('x')"` sigue funcionando igual que hoy, y `:error="false"` apaga
       la búsqueda.
    2. Si es `null`, se busca el primer mensaje no vacío en la bolsa compartida, probando en este orden: el valor de
       cada atributo cuyo nombre empieza por `wire:model` (con o sin modificadores), `clave($name)`, y las `$claves`
       extra. Las claves vacías o que no son cadena se saltan.
    3. La bolsa se lee con `View::shared('errors')` (no con la variable `$errors`: fuera de una petición no existe y
       la vista reventaría). Acepta `ViewErrorBag` (bolsa `default`), `MessageBag` suelta y `MessageProvider`;
       cualquier otra cosa, o nada compartido, da `''` sin error.
- En cada una de las nueve vistas, **la primera sentencia del primer bloque `@php`** (antes de calcular `$hfAria` y
  antes de filtrar `$attributes`) es `$error = \Hefesto\Ui\Support\Campo::error(…);`. El resto de la vista no cambia:
  ya pregunta `$error ?`.
  - `input`, `select`, `textarea`, `switch`, `radio-group`: `Campo::error($error, $name, $attributes)`.
  - `combobox`: además la clave `$model` → `Campo::error($error, $name, $attributes, [$model])`.
  - `checkbox-group`: además el comodín de sus ítems → `[Campo::clave($name).'.*']`.
  - `checkbox`: solo busca en la bolsa la casilla **suelta** (`value` de fábrica `'1'` y `name` que no termina en
    `[]`). En cualquier otro caso un `null` se trata como `false`: el error de un conjunto lo dice el grupo, una vez.
  - `rut-input`: resuelve él y le pasa el resultado al `input` (`''` cuenta como «el consumidor decidió»), para que
    `serverError` y `x-bind:aria-invalid` vean el mismo error.
- El mensaje se imprime escapado (`{{ }}`), como hoy. Sin `<script>`, sin CSS nuevo, sin props nuevas.
- No se agrega prop para bolsas con nombre (`@error('x', 'login')`): quien las use pasa `:error` a mano.

**Test (escribirlo primero, tal cual, en `tests/CamposSinCeremoniaTest.php`):**

```php
<?php

use Hefesto\Ui\Support\Campo;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\View;
use Illuminate\Support\MessageBag;
use Illuminate\Support\ViewErrorBag;
use Illuminate\View\ComponentAttributeBag;

/*
 * H-07 de la auditoría del 2026-11-29. Cada campo pedía el error a mano
 * (`:error="$errors->first('x')"`) y aceptaba rendirse sin nombre accesible.
 */

/** Lo que rinde un campo SIN su bloque de estilos: Blade::render lo repite en cada llamada y trae `[aria-invalid…]`. */
function cscSinEstilo(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade, $datos));
}

/** Comparte la bolsa como ShareErrorsFromSession y como Livewire: un ViewErrorBag con la bolsa `default`. */
function cscCompartirErrores(array $mensajes): void
{
    View::share('errors', (new ViewErrorBag)->put('default', new MessageBag($mensajes)));
}

/** Cada campo del paquete con `name="correo"`, y si marca `aria-invalid` en un control. */
function cscCampos(): array
{
    return [
        'input' => ['<x-hefesto::input label="Correo" name="correo" />', true],
        'select' => ['<x-hefesto::select label="Correo" name="correo" :options="[\'a\' => \'A\']" />', true],
        'textarea' => ['<x-hefesto::textarea label="Correo" name="correo" />', true],
        'switch' => ['<x-hefesto::switch label="Correo" name="correo" />', true],
        'checkbox' => ['<x-hefesto::checkbox label="Correo" name="correo" />', true],
        'radio-group' => ['<x-hefesto::radio-group label="Correo" name="correo" :options="[\'a\' => \'A\']" />', true],
        'combobox' => ['<x-hefesto::combobox label="Correo" name="correo" :options="[]" />', true],
        'checkbox-group' => ['<x-hefesto::checkbox-group legend="Correo" name="correo" :options="[\'a\' => \'A\']" />', false],
        'rut-input' => ['<x-hefesto::rut-input label="Correo" name="correo" />', true],
        'input-password' => ['<x-hefesto::input-password label="Correo" name="correo" />', true],
        'date-input' => ['<x-hefesto::date-input label="Correo" name="correo" />', true],
    ];
}

it('traduce el name del HTML a la clave de validación', function () {
    expect(Campo::clave('rut'))->toBe('rut')
        ->and(Campo::clave('items[0][rut]'))->toBe('items.0.rut')
        ->and(Campo::clave('direccion[calle]'))->toBe('direccion.calle')
        ->and(Campo::clave('dias[]'))->toBe('dias')
        ->and(Campo::clave(null))->toBe('');
});

it('resuelve en orden: lo que pasa el consumidor, wire:model, name y claves extra', function () {
    cscCompartirErrores(['form.correo' => ['Del modelo.'], 'correo' => ['Del name.'], 'extra' => ['Extra.']]);

    $conModelo = new ComponentAttributeBag(['wire:model.live' => 'form.correo']);
    $sinNada = new ComponentAttributeBag;

    expect(Campo::error('Mío', 'correo', $conModelo))->toBe('Mío')
        ->and(Campo::error(null, 'correo', $conModelo))->toBe('Del modelo.')
        ->and(Campo::error(null, 'correo', $sinNada))->toBe('Del name.')
        ->and(Campo::error(null, null, $sinNada, ['', null, 'extra']))->toBe('Extra.')
        ->and(Campo::error(false, 'correo', $conModelo))->toBe('')
        ->and(Campo::error('', 'correo', $conModelo))->toBe('')
        ->and(Campo::error(null, 'no-existe', $sinNada))->toBe('');
});

it('con name y sin la prop error, el campo muestra el primer mensaje de la bolsa', function (string $blade, bool $marcaInvalido) {
    cscCompartirErrores(['correo' => ['El correo es obligatorio.', 'Segundo mensaje.']]);

    $html = cscSinEstilo($blade);

    expect(substr_count($html, 'El correo es obligatorio.'))->toBe(1, 'El mensaje tiene que salir una sola vez.');
    expect($html)->not->toContain('Segundo mensaje.');
    expect((bool) preg_match('/aria-describedby="[^"]*-error\b/', $html))->toBeTrue('El mensaje no queda atado al control.');
    expect(str_contains($html, 'aria-invalid="true"'))->toBe($marcaInvalido);
})->with(cscCampos());

it('sin name, la clave sale del wire:model: un formulario Livewire no pasa nada', function (string $blade) {
    cscCompartirErrores(['form.correo' => ['Revisa el correo.']]);

    expect(cscSinEstilo($blade))->toContain('Revisa el correo.')->toContain('aria-invalid="true"');
})->with([
    'input' => ['<x-hefesto::input label="Correo" wire:model="form.correo" />'],
    'input con modificadores' => ['<x-hefesto::input label="Correo" wire:model.live.debounce.300ms="form.correo" />'],
    'select' => ['<x-hefesto::select label="Correo" wire:model="form.correo" :options="[\'a\' => \'A\']" />'],
    'textarea' => ['<x-hefesto::textarea label="Correo" wire:model.blur="form.correo" />'],
    'switch' => ['<x-hefesto::switch label="Correo" wire:model="form.correo" />'],
    'radio-group' => ['<x-hefesto::radio-group label="Correo" wire:model="form.correo" :options="[\'a\' => \'A\']" />'],
    'rut-input' => ['<x-hefesto::rut-input label="Correo" wire:model="form.correo" />'],
    'combobox por su prop model' => ['<x-hefesto::combobox label="Correo" name="titular" model="form.correo" :options="[]" />'],
]);

it('un name con corchetes busca su clave con puntos, y solo la suya', function () {
    cscCompartirErrores(['items.0.rut' => ['Falta el RUT de la fila 1.']]);

    expect(cscSinEstilo('<x-hefesto::input label="RUT" name="items[0][rut]" />'))->toContain('Falta el RUT de la fila 1.');
    expect(cscSinEstilo('<x-hefesto::input label="RUT" name="items[1][rut]" />'))->not->toContain('Falta el RUT');
});

it('lo que pasa el consumidor manda: su mensaje, o ninguno', function () {
    cscCompartirErrores(['correo' => ['De la bolsa.']]);

    expect(cscSinEstilo('<x-hefesto::input label="Correo" name="correo" error="El mío." />'))
        ->toContain('El mío.')->not->toContain('De la bolsa.');

    foreach (['error=""', ':error="false"', ':error="$aMano"'] as $apagado) {
        expect(cscSinEstilo('<x-hefesto::input label="Correo" name="correo" '.$apagado.' />', ['aMano' => '']))
            ->not->toContain('De la bolsa.')->not->toContain('aria-invalid="true"');
        expect(cscSinEstilo('<x-hefesto::select label="Correo" name="correo" :options="[]" '.$apagado.' />', ['aMano' => '']))
            ->not->toContain('De la bolsa.')->not->toContain('aria-invalid="true"');
    }
});

it('sin bolsa compartida no revienta, y una MessageBag suelta también sirve', function () {
    foreach (cscCampos() as [$blade]) {
        expect(cscSinEstilo($blade))->not->toContain('aria-invalid="true"');
    }

    View::share('errors', new MessageBag(['correo' => ['Bolsa suelta.']]));

    expect(cscSinEstilo('<x-hefesto::input label="Correo" name="correo" />'))->toContain('Bolsa suelta.');
});

it('el error de un conjunto de casillas lo dice el grupo una vez, no cada casilla', function () {
    cscCompartirErrores(['dias' => ['Elige al menos un día.'], 'tipos.1' => ['Tipo no válido.'], 'acepta' => ['Debes aceptar.']]);

    $sueltas = cscSinEstilo('<x-hefesto::checkbox name="dias[]" value="lun" label="Lunes" />'
        .'<x-hefesto::checkbox name="dias[]" value="mar" label="Martes" />');
    expect($sueltas)->not->toContain('Elige al menos un día.');

    $enlazada = cscSinEstilo('<x-hefesto::checkbox wire:model="dias" value="lun" label="Lunes" />');
    expect($enlazada)->not->toContain('Elige al menos un día.');

    $grupo = cscSinEstilo('<x-hefesto::checkbox-group legend="Días" name="dias" :options="[\'lun\' => \'Lunes\', \'mar\' => \'Martes\']" />');
    expect(substr_count($grupo, 'Elige al menos un día.'))->toBe(1);

    $porItem = cscSinEstilo('<x-hefesto::checkbox-group legend="Tipos" name="tipos[]" :options="[\'a\' => \'A\', \'b\' => \'B\']" />');
    expect(substr_count($porItem, 'Tipo no válido.'))->toBe(1);

    expect(cscSinEstilo('<x-hefesto::checkbox name="acepta" label="Acepto" />'))->toContain('Debes aceptar.');
});

it('el RUT se entera del error de la bolsa: Alpine no le quita el aria-invalid al montar', function () {
    cscCompartirErrores(['rut' => ['El RUT ya está registrado.']]);

    $html = cscSinEstilo('<x-hefesto::rut-input name="rut" />');

    expect($html)->toContain('El RUT ya está registrado.')->toContain('aria-invalid="true"');
    expect((bool) preg_match('/serverError:\s*true/', $html))->toBeTrue(
        'rut-input no sabe del error: su x-bind:aria-invalid lo borraría al montar.'
    );
});

it('el rango de fechas muestra el error de cada extremo por su name', function () {
    cscCompartirErrores(['hasta' => ['La fecha final es obligatoria.']]);

    expect(cscSinEstilo('<x-hefesto::date-input range from-name="desde" to-name="hasta" />'))
        ->toContain('La fecha final es obligatoria.');
});

it('un mensaje de la bolsa se imprime escapado', function () {
    cscCompartirErrores(['correo' => ['<b>malo</b>']]);

    expect(cscSinEstilo('<x-hefesto::input label="Correo" name="correo" />'))
        ->toContain('&lt;b&gt;malo&lt;/b&gt;')->not->toContain('<b>malo</b>');
});

it('los nueve componentes con mensaje propio resuelven el error por el mismo camino', function (string $componente) {
    expect(fuenteDeLaVista($componente))->toContain('Campo::error(');
})->with(['input', 'select', 'textarea', 'checkbox', 'switch', 'radio-group', 'checkbox-group', 'combobox', 'rut-input']);
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-campos-sin-ceremonia 1 --rojo 'vendor/bin/pest tests/CamposSinCeremoniaTest.php'`
- Verde: `bash $S/verificar.sh ui-campos-sin-ceremonia 1 'vendor/bin/pest tests/CamposSinCeremoniaTest.php tests/CamposConErrorTest.php tests/CamposChilenosTest.php tests/ComponentesFormularioTest.php tests/ComponentesLivewireTest.php tests/GrupoDeCasillasTest.php tests/TextareaYCasillaTest.php tests/BuscadorEnListaLargaTest.php tests/AnuncioYResumenTest.php tests/FormularioDeTramiteTest.php tests/AsistenteDePasosTest.php tests/ArchivosDePruebaIndependientesTest.php tests/TodosRendericanTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-campos-sin-ceremonia 1 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.

**Criterios de aceptación:** los tests pasan; ninguna prueba existente se edita; el HTML de un campo que ya recibe
`error` (o que no tiene error en la bolsa) es idéntico al de hoy.

**Commit:** `feat(campos): el campo toma su error de la bolsa compartida`, con `git commit --only -- <rutas>`.

## Tarea 2 — En `local`, un campo sin nombre accesible no se rinde

**Archivos:** `src/Support/Campo.php`, `config/hefesto-ui.php`,
`resources/views/components/{input,select,textarea,checkbox,switch,radio-group,combobox}.blade.php`,
`workbench/resources/views/formulario.blade.php`, `workbench/ejemplos.php`, `tests/CamposSinCeremoniaTest.php`.

**Contrato:**

- `Campo::exigirRotulo(string $componente, mixed $rotulo, ComponentAttributeBag $attributes, ?string $name = null): void`.
  Lanza `InvalidArgumentException` (la misma clase que ya usa `input-password.blade.php:70`) **solo si se cumplen las
  tres**: la aplicación está en `local` (`App::environment('local')`), `config('hefesto-ui.fields.require_label', true)`
  es verdadero, y el campo no tiene nombre accesible. Tiene nombre si `$rotulo` (convertido a cadena y recortado) no
  está vacío, o si los atributos traen `aria-label`, `aria-labelledby` o `title` no vacíos.
  En `testing`, `production` o cualquier otro entorno no hace nada: ni excepción, ni log, ni atributo.
- El mensaje, en español y con el arreglo a la vista:
  `<x-hefesto::input> sin nombre accesible (name="rut"). Pásale label="…", o aria-label / aria-labelledby si el rótulo visible está en otro elemento. Esta comprobación solo corre en APP_ENV=local; se apaga con HEFESTO_UI_REQUIRE_LABEL=false.`
  (sin `name`, se omite el paréntesis).
- `config/hefesto-ui.php` gana la clave `'fields' => ['require_label' => env('HEFESTO_UI_REQUIRE_LABEL', true)]`,
  con su comentario. El proveedor ya hace `mergeConfigFrom` (`src/HefestoUiServiceProvider.php:19`): un sistema con
  la configuración publicada vieja recibe el valor por defecto sin republicar.
- La llamada va justo después de la de `Campo::error` (en `checkbox`, después de calcular `$hfEtiqueta`):
  - `input`: `$label`, y **no se llama** si `type` es `hidden`.
  - `select`, `textarea`, `radio-group`, `combobox`: `$label`.
  - `checkbox`: `$hfEtiqueta` (rótulo o texto del slot).
  - `switch`: `$label`, y si está vacío `$description` (va dentro del mismo `<label>`).
- Ningún valor por defecto cambia. `aria-label`, `aria-labelledby` y `title` siguen pasando al control como hoy.
- `workbench/resources/views/formulario.blade.php`: el `radio-group` y el `textarea` reciben `label` (cada etiqueta de
  campo sigue en una sola línea). `workbench/ejemplos.php`: se agregan ejemplos con rótulo para `textarea`,
  `checkbox`, `switch` y `radio-group` (texto de pyme: «Notas del pedido», «Acepto las condiciones», «Avisarme por
  correo», «Forma de pago»).

**Test (agregar al final de `tests/CamposSinCeremoniaTest.php`, escribirlo primero):**

```php
/** La causa REAL de lo que reventó al rendir: Blade lo envuelve todo en ViewException. */
function cscCausa(string $blade): ?Throwable
{
    try {
        Blade::render($blade);
    } catch (Throwable $e) {
        while ($e->getPrevious() !== null) {
            $e = $e->getPrevious();
        }

        return $e;
    }

    return null;
}

/** Cada campo que hoy acepta rendirse sin rótulo, y el nombre con que se nombra en el mensaje. */
function cscSinRotulo(): array
{
    return [
        'input' => ['<x-hefesto::input name="run" />', 'input'],
        'select' => ['<x-hefesto::select name="run" :options="[\'a\' => \'A\']" />', 'select'],
        'textarea' => ['<x-hefesto::textarea name="run" />', 'textarea'],
        'switch' => ['<x-hefesto::switch name="run" />', 'switch'],
        'checkbox' => ['<x-hefesto::checkbox name="run" />', 'checkbox'],
        'radio-group' => ['<x-hefesto::radio-group name="run" :options="[\'a\' => \'A\']" />', 'radio-group'],
        'combobox' => ['<x-hefesto::combobox name="run" :options="[]" />', 'combobox'],
    ];
}

it('fuera de local un campo sin rótulo se rinde igual que siempre', function (string $blade) {
    expect(app()->environment())->toBe('testing');
    expect(cscCausa($blade))->toBeNull();

    app()['env'] = 'production';
    expect(cscCausa($blade))->toBeNull();
})->with(cscSinRotulo());

it('en local un campo sin nombre accesible no se rinde y dice cómo arreglarlo', function (string $blade, string $componente) {
    app()['env'] = 'local';

    $causa = cscCausa($blade);

    expect($causa)->toBeInstanceOf(InvalidArgumentException::class);
    expect($causa->getMessage())
        ->toContain('<x-hefesto::'.$componente.'>')
        ->toContain('name="run"')
        ->toContain('label=')
        ->toContain('aria-label')
        ->toContain('HEFESTO_UI_REQUIRE_LABEL');
})->with(cscSinRotulo());

it('en local, cualquier forma válida de nombrar el campo lo deja pasar', function (string $blade) {
    app()['env'] = 'local';

    expect(cscCausa($blade))->toBeNull();
})->with([
    'label' => ['<x-hefesto::input name="run" label="RUN" />'],
    'aria-label' => ['<x-hefesto::input name="q" aria-label="Buscar cliente" />'],
    'aria-labelledby' => ['<x-hefesto::select name="q" aria-labelledby="titulo-filtro" :options="[]" />'],
    'title' => ['<x-hefesto::textarea name="q" title="Notas internas" />'],
    'grupo de radios con aria-label' => ['<x-hefesto::radio-group name="pago" aria-label="Forma de pago" :options="[\'a\' => \'A\']" />'],
    'buscador con label' => ['<x-hefesto::combobox name="cliente" label="Cliente" :options="[]" />'],
    'casilla con el texto en el slot' => ['<x-hefesto::checkbox name="acepta">Acepto las condiciones</x-hefesto::checkbox>'],
    'interruptor con descripción' => ['<x-hefesto::switch name="avisos" description="Avisarme por correo" />'],
    'campo oculto' => ['<x-hefesto::input type="hidden" name="token" />'],
    'rut-input de fábrica' => ['<x-hefesto::rut-input name="rut" />'],
    'date-input de fábrica' => ['<x-hefesto::date-input name="fecha" />'],
    'date-input en rango' => ['<x-hefesto::date-input range />'],
    'input-password de fábrica' => ['<x-hefesto::input-password />'],
    'checkbox-group' => ['<x-hefesto::checkbox-group name="docs" legend="Documentos" :options="[\'a\' => \'A\']" />'],
]);

it('el aria-label del consumidor sigue llegando al control', function () {
    app()['env'] = 'local';

    expect(cscSinEstilo('<x-hefesto::input name="q" aria-label="Buscar cliente" />'))
        ->toMatch('/<input\b[^>]*aria-label="Buscar cliente"/');
});

it('la exigencia viene encendida y se apaga por configuración', function () {
    expect(config('hefesto-ui.fields.require_label'))->toBeTrue();

    app()['env'] = 'local';
    config(['hefesto-ui.fields.require_label' => false]);

    expect(cscCausa('<x-hefesto::input name="run" />'))->toBeNull();
});

it('el banco de trabajo del paquete, que corre en local, nombra todos sus campos', function () {
    $raiz = dirname(__DIR__);
    $campos = 0;

    // En ese archivo cada etiqueta de componente ocupa una línea.
    foreach (preg_split('/\R/', (string) file_get_contents($raiz.'/workbench/resources/views/formulario.blade.php')) ?: [] as $linea) {
        if (! preg_match('/<x-hefesto::(input|select|textarea|switch|checkbox|radio-group|combobox)\b/', $linea)) {
            continue;
        }

        $campos++;
        expect((bool) preg_match('/\s(label|aria-label|aria-labelledby|title)="[^"]+"/', $linea))->toBeTrue(
            'Campo sin nombre accesible en workbench/formulario: '.trim($linea)
        );
    }

    expect($campos)->toBeGreaterThanOrEqual(5);

    app()['env'] = 'local';
    $ejemplos = require $raiz.'/workbench/ejemplos.php';

    foreach (['input', 'select', 'textarea', 'checkbox', 'switch', 'radio-group', 'combobox', 'rut-input', 'checkbox-group'] as $componente) {
        expect($ejemplos)->toHaveKey($componente);
        expect(cscCausa($ejemplos[$componente]))->toBeNull("El ejemplo de «{$componente}» no se rinde en local.");
    }
});

it('los siete campos que aceptaban quedarse sin rótulo pasan por la misma comprobación', function (string $componente) {
    expect(fuenteDeLaVista($componente))->toContain('Campo::exigirRotulo(');
})->with(['input', 'select', 'textarea', 'checkbox', 'switch', 'radio-group', 'combobox']);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-campos-sin-ceremonia 2 --rojo 'vendor/bin/pest tests/CamposSinCeremoniaTest.php'`
- Verde: `bash $S/verificar.sh ui-campos-sin-ceremonia 2 'vendor/bin/pest tests/CamposSinCeremoniaTest.php tests/CamposConErrorTest.php tests/ComponentesFormularioTest.php tests/ComponentesLivewireTest.php tests/TodosRendericanTest.php tests/PlantillasCompilanTest.php tests/VitrinaNavegableTest.php tests/GeneraVitrinaTest.php tests/AjustesDeCuentaTest.php tests/CampoDeClaveTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-campos-sin-ceremonia 2 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.

**Criterios de aceptación:** los tests pasan; en `testing` y `production` el HTML de todos los campos es idéntico al
de la Tarea 1; ninguna prueba existente se edita.

**Commit:** `feat(campos): en local, un campo sin nombre accesible avisa en vez de rendirse mudo`.

## Tarea 3 — Campo de monto en pesos (`<x-hefesto::money-input>`)

**Archivos:** `resources/views/components/money-input.blade.php` (nuevo), `src/Support/Monto.php` (nuevo),
`resources/views/components/input.blade.php` (prop `prefixText`), `tests/CampoDeMontoTest.php` (nuevo).

**Decisión de fondo:** un solo `<input>` visible, con su `name` y el valor con puntos, igual que `rut-input`.
**No hay input oculto.** El número crudo llega así:

- **Livewire / Alpine:** el componente declara `x-modelable="monto"`; `wire:model*` y `x-model*` se sacan del input y
  van a la raíz. La propiedad recibe un entero (`1234567`) o `null` si el campo está vacío.
- **Formulario clásico con JS:** el componente escucha el evento `formdata` del `<form>` que lo contiene y reemplaza
  SU entrada por los dígitos (`monto=1234567`). No toca el DOM, así que un morph de Livewire no lo desarma.
- **Sin JS:** viaja lo que se ve (`1.234.567`). Nunca un valor viejo ni un campo ausente. El servidor lo deja en
  entero con `Monto::normalizar()`.

**Contrato de `Hefesto\Ui\Support\Monto`** (clase `final`, estática, PHPStan nivel 8):

- `normalizar(mixed $valor): mixed` — `null`, `''` y solo espacios → `null`. Un entero, un float sin decimales, o una
  cadena con la forma `^\s*\$?\s*(\d{1,3}(\.\d{3})+|\d+)\s*$` de hasta 15 dígitos → `int`. **Cualquier otra cosa se
  devuelve intacta** (`'12,5'`, `'-500'`, `'12.34'`, `'abc'`, `12.5`, un arreglo): así la regla `integer` del
  anfitrión la rechaza, en vez de guardarse un monto inventado.
- `conPuntos(mixed $valor): string` — si `normalizar()` da un entero, ese entero con punto de miles (`1.234.567`,
  `0`); si da `null`, `''`; si no, el valor original como cadena (para repintar lo que la persona escribió).

**Contrato de `input.blade.php` (aditivo):** prop nueva `prefixText` (`prefix-text`, `null` por defecto): texto corto
que se muestra dentro del campo, antes del valor. Se rinde como
`<span class="hf-input__prefix" aria-hidden="true">…</span>` (escapado, color por token, sin puntero) en el mismo
contenedor relativo donde hoy va el icono, y el `<input>` gana un `padding-left` en su `style` que deja libre el
texto. Si se pasa `icon`, el prefijo no se rinde. Sin la prop, el HTML del `input` no cambia en nada.
No se llama `prefix`: es un atributo de RDFa y Blade se lo tragaría.

**Contrato de `money-input.blade.php`:**

| Prop | Por defecto | Efecto |
|---|---|---|
| `label` | `'Monto'` | rótulo del campo |
| `name` | `null` | name del input visible; también base del id (lo deriva `input`) |
| `value` | `null` | monto inicial: entero o cadena; se muestra con `Monto::conPuntos()` |
| `error` | `null` | igual que en `input` (Tarea 1) |
| `hint` | `'En pesos chilenos, sin decimales.'` | ayuda; `hint=""` la quita |
| `required` | `false` | marca el campo como obligatorio |

- Envuelve `<x-hefesto::input>` (no escribe su propio `<input>` ni su propia `<label>`), como `rut-input`. Le pasa
  `type="text"`, `inputmode="numeric"`, `prefix-text="$"`, la clase `hf-num` (que declara también en su propio bloque
  de estilos, DESIGN §7 y §9) y el resto de los atributos del consumidor, **menos** `wire:model*`, `x-model*`, `type`,
  `value` e `inputmode`.
- Raíz: `<div class="hf-monto" x-data="{ monto: …, … }" x-modelable="monto">` más los `wire:model*`/`x-model*` del
  consumidor. `monto` arranca con el entero de `value`, o `null` (va con `@js`, que sí compila en HTML plano).
- Resuelve el error él mismo con `Campo::error($error, $name, $attributes)` **antes** de mover el `wire:model` a la
  raíz, y se lo pasa al `input`.
- Comportamiento de Alpine (núcleo, sin plugins; se mide en la Tarea 4):
  - Al escribir: se descarta todo lo que venga después de la primera coma, se dejan solo dígitos (tope 15, sin ceros
    a la izquierda), `monto` pasa a ser ese entero o `null`, y el texto se repinta con puntos **solo si el cursor
    está al final** (misma regla que `rut-input`, para no mover el punto de inserción). Al salir del campo se repinta
    siempre.
  - El punto de miles se pone con una expresión regular, **no con `toLocaleString`** (depende del motor).
  - Si `monto` cambia desde afuera (Livewire) y no coincide con lo escrito, el campo muestra el valor nuevo con puntos.
  - `init()` engancha `formdata` en el `<form>` más cercano y `destroy()` lo suelta (patrón de
    `input-password.blade.php:120-135`). El manejador solo corrige la entrada de este campo; con `montos[]` repetido,
    cada campo corrige la suya (una forma que cumple: reemplazar, entre los valores de ese `name`, el que es igual al
    texto visible por sus dígitos).
  - Los atributos que llegan al `<input>` son llamadas a métodos (`x-on:input="alEscribir($event)"`): ninguno
    contiene el carácter `>`. Ningún texto del anfitrión entra en una expresión de Alpine.
- Sin `<script>`, sin `uniqid()`, sin colores literales, sin directivas exclusivas de un major de Livewire. El primer
  comentario Blade del archivo es la descripción que lee `npm run registro`.
- Fuera: negativos, decimales, otras monedas, UF.

**Test (escribirlo primero, tal cual, en `tests/CampoDeMontoTest.php`):**

```php
<?php

use Hefesto\Ui\Support\Monto;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\View;
use Illuminate\Support\MessageBag;
use Illuminate\Support\ViewErrorBag;

/*
 * P2-6 de la auditoría del 2026-11-29: no había campo de monto. El paquete ya
 * decidió que un campo con formato viaja en UN input (rut-input): acá igual,
 * y el número crudo sale por x-modelable (Livewire) y por `formdata` (form clásico).
 */

/** Lo que rinde el componente sin sus bloques de estilo (Blade::render los repite en cada llamada). */
function montoSinEstilo(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade, $datos));
}

/** La etiqueta del único <input> que rinde el campo. */
function montoInput(string $html): string
{
    expect(preg_match_all('/<input\b[^>]*>/', $html, $m))->toBe(1, 'El campo de monto tiene que rendir un solo <input>.');

    return $m[0][0];
}

it('normaliza un monto escrito a un entero, y deja intacto lo que no es un monto', function (mixed $entrada, mixed $esperado) {
    expect(Monto::normalizar($entrada))->toBe($esperado);
})->with([
    'entero' => [1234567, 1234567],
    'dígitos' => ['1234567', 1234567],
    'con puntos' => ['1.234.567', 1234567],
    'con signo peso' => ['$ 1.234.567', 1234567],
    'con espacios' => ['  2.500 ', 2500],
    'cero' => ['0', 0],
    'ceros a la izquierda' => ['007', 7],
    'float sin decimales' => [1234.0, 1234],
    'nulo' => [null, null],
    'vacío' => ['', null],
    'solo espacios' => ['   ', null],
    'con decimales' => ['12,5', '12,5'],
    'miles y decimales' => ['1.234,56', '1.234,56'],
    'puntos mal puestos' => ['12.34', '12.34'],
    'negativo' => ['-500', '-500'],
    'letras' => ['abc', 'abc'],
    'float con decimales' => [12.5, 12.5],
    'más de 15 dígitos' => ['1234567890123456', '1234567890123456'],
]);

it('pinta el monto con punto de miles, y devuelve tal cual lo que no entiende', function () {
    expect(Monto::conPuntos(1234567))->toBe('1.234.567')
        ->and(Monto::conPuntos('1234567'))->toBe('1.234.567')
        ->and(Monto::conPuntos('$ 1.234.567'))->toBe('1.234.567')
        ->and(Monto::conPuntos(0))->toBe('0')
        ->and(Monto::conPuntos(999))->toBe('999')
        ->and(Monto::conPuntos(null))->toBe('')
        ->and(Monto::conPuntos(''))->toBe('')
        ->and(Monto::conPuntos('12,5'))->toBe('12,5');
});

it('rinde un solo campo de texto numérico, con el monto con puntos y el signo peso de adorno', function () {
    $html = montoSinEstilo('<x-hefesto::money-input name="monto" :value="1234567" />');
    $input = montoInput($html);

    expect($input)
        ->toContain('type="text"')
        ->toContain('inputmode="numeric"')
        ->toContain('name="monto"')
        ->toContain('id="hf-monto"')
        ->toContain('value="1.234.567"');
    expect((bool) preg_match('/class="[^"]*\bhf-num\b/', $input))->toBeTrue('El monto no va en mono tabular (DESIGN §9).');
    expect((bool) preg_match('/style="[^"]*padding-left:/', $input))->toBeTrue('El valor quedaría debajo del signo peso.');

    expect($html)
        ->toContain('for="hf-monto"')
        ->toContain('Monto')
        ->toContain('En pesos chilenos, sin decimales.')
        ->toContain('class="hf-monto"')
        ->toContain('x-modelable="monto"')
        ->not->toContain('type="hidden"');
    expect((bool) preg_match('/<span[^>]*class="hf-input__prefix"[^>]*aria-hidden="true"[^>]*>\s*\$\s*<\/span>/', $html))
        ->toBeTrue('Falta el signo peso como adorno oculto al lector.');
    expect((bool) preg_match('/\bmonto:\s*1234567\b/', $html))->toBeTrue('El estado de Alpine no parte con el entero.');
    expect((bool) preg_match('/aria-describedby="[^"]*hf-monto-hint/', $input))->toBeTrue('La ayuda no queda atada al campo.');
});

it('acepta el monto como cadena, vacío, u obligatorio', function () {
    expect(montoInput(montoSinEstilo('<x-hefesto::money-input name="monto" value="2500" />')))->toContain('value="2.500"');

    $vacio = montoSinEstilo('<x-hefesto::money-input name="monto" />');
    expect((bool) preg_match('/\bmonto:\s*null\b/', $vacio))->toBeTrue();
    expect(montoInput($vacio))->not->toContain('value="1');

    expect((bool) preg_match('/<input\b[^>]*\brequired\b/', montoSinEstilo('<x-hefesto::money-input name="monto" required />')))->toBeTrue();
    expect(montoSinEstilo('<x-hefesto::money-input name="monto" hint="" />'))->not->toContain('En pesos chilenos');
    expect(montoSinEstilo('<x-hefesto::money-input name="total" label="Total de la factura" />'))->toContain('Total de la factura');
});

it('repinta tal cual lo que no es un monto, para que la persona vea lo que escribió', function () {
    $html = montoSinEstilo('<x-hefesto::money-input name="monto" value="12,5" />');

    expect(montoInput($html))->toContain('value="12,5"');
    expect((bool) preg_match('/\bmonto:\s*null\b/', $html))->toBeTrue();
});

it('wire:model y x-model van a la raíz, que es donde vive el número, y no al input', function () {
    $html = montoSinEstilo('<x-hefesto::money-input name="monto" wire:model.live="monto" placeholder="0" />');

    expect(substr_count($html, 'wire:model.live="monto"'))->toBe(1);
    expect(montoInput($html))->not->toContain('wire:model')->toContain('placeholder="0"');

    $alpine = montoSinEstilo('<x-hefesto::money-input name="monto" x-model="total" />');
    expect(substr_count($alpine, 'x-model="total"'))->toBe(1);
    expect(montoInput($alpine))->not->toContain('x-model=');
});

it('toma su error de la bolsa por name o por wire:model, y el del consumidor manda', function () {
    View::share('errors', (new ViewErrorBag)->put('default', new MessageBag([
        'monto' => ['El monto es obligatorio.'],
        'form.total' => ['El total no puede ser cero.'],
    ])));

    $porName = montoSinEstilo('<x-hefesto::money-input name="monto" />');
    expect(substr_count($porName, 'El monto es obligatorio.'))->toBe(1);
    expect(montoInput($porName))->toContain('aria-invalid="true"');

    expect(montoSinEstilo('<x-hefesto::money-input wire:model="form.total" />'))->toContain('El total no puede ser cero.');

    expect(montoSinEstilo('<x-hefesto::money-input name="monto" error="Supera el cupo." />'))
        ->toContain('Supera el cupo.')->not->toContain('El monto es obligatorio.');
});

it('en local se rinde con su rótulo de fábrica', function () {
    app()['env'] = 'local';

    expect(Blade::render('<x-hefesto::money-input name="monto" />'))->toContain('Monto');
});

it('input acepta un texto de adorno antes del valor, escapado, y sin él no cambia', function () {
    $con = montoSinEstilo('<x-hefesto::input label="Valor" name="valor" prefix-text="UF" />');
    expect((bool) preg_match('/<span[^>]*class="hf-input__prefix"[^>]*aria-hidden="true"[^>]*>\s*UF\s*<\/span>/', $con))->toBeTrue();
    expect((bool) preg_match('/<input\b[^>]*style="[^"]*padding-left:/', $con))->toBeTrue();

    $malicioso = montoSinEstilo('<x-hefesto::input label="Valor" name="valor" prefix-text="<b>x</b>" />');
    expect($malicioso)->toContain('&lt;b&gt;x&lt;/b&gt;')->not->toContain('<b>x</b>');

    $sin = montoSinEstilo('<x-hefesto::input label="Valor" name="valor" />');
    expect($sin)->not->toContain('hf-input__prefix');
    expect((bool) preg_match('/<input\b[^>]*style="[^"]*padding-left:/', $sin))->toBeFalse('Sin adorno, el campo no debe cambiar su relleno.');
});

it('compone sobre input, corrige el envío con formdata y no trae script, oculto ni formato dependiente del motor', function () {
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista('money-input'));
    $fuente = (string) preg_replace('#/\*.*?\*/#s', '', $fuente);

    expect($fuente)
        ->toContain('<x-hefesto::input')
        ->toContain('x-modelable="monto"')
        ->toContain('formdata')
        ->toContain('destroy()')
        ->toContain('Campo::error(')
        ->toContain('Nonce::attr()')
        ->not->toContain('<script')
        ->not->toContain('<label')
        ->not->toContain('type="hidden"')
        ->not->toContain('toLocaleString')
        ->not->toContain('uniqid');
    expect((bool) preg_match('/#[0-9a-fA-F]{3,8}\b/', $fuente))->toBeFalse('El campo de monto escribe un color literal (DESIGN §1).');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-campos-sin-ceremonia 3 --rojo 'vendor/bin/pest tests/CampoDeMontoTest.php'`
- Verde: `bash $S/verificar.sh ui-campos-sin-ceremonia 3 'vendor/bin/pest tests/CampoDeMontoTest.php tests/CamposSinCeremoniaTest.php tests/CamposConErrorTest.php tests/CamposChilenosTest.php tests/CampoDeClaveTest.php tests/TodosRendericanTest.php tests/PlantillasCompilanTest.php tests/NonceCspEnLineaTest.php tests/FocoVisibleTest.php tests/SinRastrosDeDepuracionTest.php tests/ArchivosDePruebaIndependientesTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-campos-sin-ceremonia 3 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.

**Criterios de aceptación:** los tests pasan; un `<x-hefesto::input>` sin `prefix-text` rinde el mismo HTML que antes;
ninguna prueba existente se edita.

**Commit:** `feat(campos): campo de monto en pesos, con el número crudo para Livewire y para el formulario`.

## Tarea 4 — Medido en el navegador, con Livewire real, y a la vista en la vitrina

**Archivos:** `tests/navegador/campos-sin-ceremonia.py` (nuevo), `tests/navegador/campos-sin-ceremonia-livewire.php`
y `.py` (nuevos), `tests/CamposSinCeremoniaNavegadorTest.php` (nuevo), `tests/GeneraVitrinaTest.php` (entrada
`money-input`), `workbench/ejemplos.php` (entrada `money-input`), `README.md`, `SKILL.md`, `CHANGELOG.md`.

Seguir los patrones que ya están en `develop`, sin inventar otro: banco estático de cuatro páginas (dos hojas × dos
temas) como `tests/RotuloDelAtajoTest.php:389-434` + `tests/navegador/rotulo-del-atajo.py`; contexto sin JavaScript
como `tests/navegador/campo-de-clave.py:340`; banco con Livewire real servido por `php -S`, que el `.py` levanta y
apaga solo, como `tests/navegador/carga-anunciada-livewire.{php,py}` + `tests/CargaAnunciadaTest.php:575-600`.
Alpine sale de `node_modules`, nunca de un CDN. El test de Pest se salta con `markTestSkipped` si no existe
`.venv-a11y/bin/python`. Chromium y Firefox. Cada contexto y cada navegador se cierran en un `finally`; un
`TimeoutError` cuenta como fallo; ningún `php -S` queda vivo. El foco se pone explícito, nunca tabulando fuera del
documento. Si algo de esto no funciona en el banco, el constructor escribe `bloqueo.md`; no improvisa otra técnica.

**Banco estático (`build/campos-sin-ceremonia/`, lo genera el test de Pest).** Antes de rendir, el generador comparte
una bolsa con un error para `correo`. La página trae un `<form method="get">` con: un `input` de `correo` **sin**
`:error`; un `money-input name="monto" :value="1500"`; dos `money-input name="montos[]"`; y un
`input prefix-text="UF"`. `campos-sin-ceremonia.py` mide, en las cuatro páginas, a 1440 y a 390 px:

1. Escribir `1234567` tecla por tecla en el monto deja `1.234.567` y el cursor al final.
2. Escribir `1.234,56` en un monto vacío deja `1.234` (los decimales se descartan a la vista, no se pegan al número).
3. Con el cursor en medio del texto, escribir un dígito no mueve el cursor al final; al salir del campo queda con puntos.
4. Enviar el formulario de verdad (clic en el botón) y leer la URL: `monto=1234567`, y con `1000` y `2500` en los dos
   `montos[]`, llegan `1000` y `2500` en ese orden, sin puntos.
5. En un contexto con `java_script_enabled=False`: el monto se ve `1.500`, el formulario se envía y la URL trae
   `monto=1.500` (viaja lo que se ve; ni vacío ni ausente).
6. El signo `$` y el `UF`: contraste ≥ 4,5:1 contra el fondo del campo, y el texto escrito empieza a la derecha del
   adorno (no se montan).
7. El `correo` muestra su mensaje sin que nadie se lo pasara: `aria-invalid="true"`, cada id de `aria-describedby`
   existe, el mensaje mide ≥ 4,5:1 y va con su icono (el color no es el único aviso).
8. Teclado: `Tab` recorre los campos en orden; el foco es un `outline` de 3 px con ≥ 3:1 contra el fondo.
9. Sin desborde horizontal a 1440 ni a 390; el campo mide ≥ 24 px de alto (el 44 px táctil es de `ui-tacto-y-movil`).
10. Con `reduced_motion="reduce"` la transición del campo computa `0s`; sin la preferencia no (si no, la medida es vacía).
11. Sin errores de consola. Guarda capturas (claro y oscuro, escritorio y 390 px) en el directorio de `--capturas`.

**Banco con Livewire real (`campos-sin-ceremonia-livewire.{php,py}`).** Un componente con `public string $correo = ''`
y `public ?int $monto = null`; `guardar()` valida `correo` (`required|email`) y `monto` (`required|integer|min:1000`)
con mensajes en español; `fijar()` pone `$this->monto = 2500000`. La vista usa
`<x-hefesto::input label="Correo" wire:model="correo" />` (sin `name` y sin `:error`),
`<x-hefesto::money-input label="Monto" wire:model="monto" />`, dos botones y un `<pre id="servidor">` con el valor y
el tipo de `monto` tal como los tiene el servidor. El `.py` mide:

- Escribir `1234567` y pulsar «Guardar» con el correo vacío: el servidor tiene `monto` = `1234567` de tipo entero; el
  error del correo aparece debajo de su campo (texto, `aria-invalid="true"`, `aria-describedby` que resuelve) y el
  monto sigue mostrando `1.234.567` después del morph.
- «Fijar»: el campo pasa a mostrar `2.500.000` sin tocarlo.
- Vaciar el monto y «Guardar»: el servidor tiene `null` y el error del monto aparece debajo del campo de monto.
- Corregir el correo y el monto y «Guardar»: los dos mensajes desaparecen y ningún campo queda con `aria-invalid`.
- El foco no se pierde: tras cada ida y vuelta, `document.activeElement` no es el `<body>`.

**Vitrina y documentación:**

- `tests/GeneraVitrinaTest.php` y `workbench/ejemplos.php`: entrada `money-input`
  (`<x-hefesto::money-input label="Total de la factura" name="vt_total" :value="1234567" />`), para que la reja
  `npm run a11y:vitrina` lo mida en los dos temas.
- `README.md`: fila de `money-input`; `prefix-text` en la fila de `input`; el conteo de componentes pasa de 90 a 91
  (`README.md:4` y `:22`); y una sección corta «Formularios sin ceremonia» con: el error sale solo de la bolsa (por
  `wire:model` o por `name`), cómo apagarlo (`:error="false"`), que las bolsas con nombre siguen a mano, la regla del
  rótulo en `local` y su variable `HEFESTO_UI_REQUIRE_LABEL`, y el monto: propiedad Livewire `?int`, y en un
  formulario clásico `Monto::normalizar()` en `prepareForValidation()` más la regla `integer` (**no `numeric`**: con
  `numeric`, un `12.500` escrito sin JS se guardaría como doce y medio).
- `SKILL.md`: cuatro líneas en «Lo que se rompe si no lo sabes»: no pasar `:error` a mano, todo campo lleva `label`,
  los montos van con `money-input`.
- `CHANGELOG.md`, bajo «Sin publicar»: qué cambió y por qué, que no hay que republicar nada, y el aviso de que en
  `local` un campo sin nombre accesible ahora lanza una excepción (con la forma de apagarlo).

**Verificación:**

- `bash $S/verificar.sh ui-campos-sin-ceremonia 4 'vendor/bin/pest tests/CamposSinCeremoniaNavegadorTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/AsistenteDePasosTest.php'`
  → verde y **sin tests saltados en `CamposSinCeremoniaNavegadorTest`**.
- `bash $S/verificar.sh ui-campos-sin-ceremonia 4 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-campos-sin-ceremonia final`; lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-campos-pest -- bash $S/verificar.sh ui-campos-sin-ceremonia final 'vendor/bin/pest --compact'` → 0 fallos.
  Si el único rojo es el test previo de `PlantillaDePantallaTest` («salto, recorrido, foco bajo la cabecera», Firefox),
  se comprueba que falla igual en `origin/develop` sin tocar, se repite con
  `--exclude-filter='salto, recorrido, foco bajo la cabecera'` y se dice en el informe. No se arregla acá.
- `bash $S/verificar.sh ui-campos-sin-ceremonia final './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh ui-campos-sin-ceremonia final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh ui-campos-sin-ceremonia final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh ui-campos-sin-ceremonia final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Criterios de aceptación:** los dos bancos pasan en Chromium y Firefox; las capturas existen; ningún proceso de
navegador ni `php -S` queda vivo; el banco `asistente-livewire` sigue verde con el mensaje nuevo bajo su campo.

**Commit:** `test(campos): mide en navegador el error automático y el campo de monto, y los documenta`.

## Fuera de alcance

- `button.blade.php` (PR #12) y cualquier uso de `loading`/`loading-target`.
- Tamaño de fuente de 16 px en móvil y área táctil de 44 px (carril `ui-tacto-y-movil`). El adorno del campo usa el
  mismo tamaño que el control tenga en `develop` el día que se construya.
- El `{!! $icon !!}` de `input.blade.php:110` (carril `ui-iconos-y-urls-seguras`). No tocarlo.
- Bolsas de error con nombre, campo de número genérico, decimales, negativos, otras monedas y UF.
- `error-summary` y `asistente`: siguen leyendo la bolsa con su propio código; no se refactorizan hacia `Campo`.
- `field.blade.php`, `file-dropzone`, `otp-input`, `segmented`, `rating` y `calendar` (no tienen prop `error`).
- Mover estilos en línea a clases (H-04), renombrar props o tokens, y la frase vieja de `SKILL.md:143` sobre
  `uniqid()` (carril `ui-api-y-docs-coherentes`).
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea, con Conventional Commits en
  español y sin atribución a ninguna IA.

PLAN_LISTO
