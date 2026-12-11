# style-css-seguro-barrido — ningún componente deja escribir CSS por sus props

Repo `hefesto-laravel-ui`, rama `bugfix/claude-style-css-seguro-barrido`, worktree propio. Base: la rama
`bugfix/claude-skeleton-css-seguro` (PR #17), que ya corrige el esqueleto; este carril corrige el resto.
Convenciones: `DESIGN.md` y la skill `blade-livewire-design`. Zona sensible (inyección).

## Diagnóstico

Blade escapa el valor como atributo HTML, no como CSS: un `;` dentro de una prop interpolada en `style` cierra la
declaración y abre otras (tapar la pantalla, pedir una URL ajena). Lectura de código del 2026-12-01 (sin ejecutar):
quedan 19 interpolaciones en 13 componentes de `resources/views/components/`.

| Tipo | Archivo:línea · origen del valor |
|---|---|
| Medida CSS | `sidebar.blade.php:174` prop `width` · `popover.blade.php:94` prop `width` · `app-shell.blade.php:49` prop `maxWidth` · `dropdown.blade.php:247` prop `width` · `modal.blade.php:188` prop `maxWidth` · `drawer.blade.php:41` prop `width` · `brand-stripe.blade.php:20` prop `height` · `data-table.blade.php:221` prop `maxHeight` |
| Número que termina en `px` | `ring.blade.php:52` prop `size` · `chart-donut.blade.php:38` prop `size` · `chart-bar.blade.php:32` prop `height` |
| Alineación | `data-table.blade.php:262` `columns[*].align` · `sortable-table.blade.php:329` y `:385` `columns[*].align` · `sortable-table.blade.php:359` y `:414` `c.align` en `:style` de Alpine (las columnas viajan crudas por el `json_encode` de `sortable-table.blade.php:47`) |
| Color libre | `chart-donut.blade.php:62` `segments[*].color` (y `:48`, atributo `stroke`) |
| Identificador | `combobox.blade.php:294` y `:362`: el `id` del consumidor (`combobox.blade.php:51`, sin sanear) dentro de `anchor-name:--…` y `position-anchor:--…` |

Patrones ya correctos en el repo: `spinner.blade.php:41` (regex de medida con respaldo), `popover.blade.php:45`
(identificador saneado), y los colores que salen de un mapa por `tone`.

Los números de línea son de la base de esta rama: reverificarlos antes de editar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una clase utilitaria de funciones puras de validación; no hay
  jerarquía ni colaboración de objetos que ordenar.

## Tarea 1 — `Hefesto\Ui\Support\CssSeguro`

**Archivos:** `src/Support/CssSeguro.php` (nuevo, `final`, solo métodos estáticos), `tests/CssSeguroTest.php` (nuevo).

**Contrato** (funciones puras; nunca lanzan; lo que no cumple devuelve `$porOmision`; toda cadena pasa por `trim`):

- `medida(mixed $valor, string $porOmision): string` — acepta, completo y anclado:
  `^\d+(\.\d+)?(px|rem|em|%|ch|vw|vh|dvh|svh|lvh)?$` (un número sin unidad distinto de cero se emite con `px`;
  `int` y `float` se tratan como su cadena), `^var\(--hf-[a-z0-9-]+\)$`, o los literales `auto` y `none`.
- `numero(mixed $valor, int|float $porOmision, int|float $min = 0, int|float $max = 10000): int|float` — acepta
  `int`, `float` o cadena que cumpla `^\d+(\.\d+)?$`; acota a `[min, max]`; devuelve `int` si el valor es entero.
- `alineacion(mixed $valor, string $porOmision = 'left'): string` — lista cerrada `left|center|right|start|end`.
- `color(mixed $valor, string $porOmision): string` — acepta `#` + 3, 4, 6 u 8 hexadecimales;
  `^var\(--hf-[a-z0-9-]+\)$`; o `^(rgb|rgba|hsl|hsla|oklch|oklab)\([0-9a-zA-Z.,%\/ -]+\)$`.
- `identificador(mixed $valor): string` — reemplaza cada tramo fuera de `[A-Za-z0-9_-]` por `-`; lo que no es
  cadena ni número devuelve `''`.

**Test (escribirlo primero, tal cual):**

```php
<?php

use Hefesto\Ui\Support\CssSeguro;

/*
 * Lista blanca única para todo valor que un componente interpola dentro de
 * `style`. Blade escapa HTML, no CSS: un `;` abre declaraciones nuevas.
 */

dataset('ataques', [
    'cierra y agrega' => ['1px;position:fixed;inset:0'],
    'pide una url' => ['1px;background:url(https://externo.example/x)'],
    'var con respaldo malicioso' => ['var(--hf-x,1px;position:fixed)'],
    'var ajena al sistema' => ['var(--otra)'],
    'función arbitraria' => ['expression(alert(1))'],
    'salto de línea' => ["14px\n;position:fixed"],
    'cierra la etiqueta' => ['1px</style><script>alert(1)</script>'],
    'comillas' => ['1px";onload="x'],
    'calc' => ['calc(100% - 1px)'],
    'vacío' => [''],
    'nulo' => [null],
    'arreglo' => [['1px']],
    'booleano' => [true],
    'objeto' => [new stdClass],
]);

it('medida: un valor fuera de la lista vuelve al valor por omisión', function (mixed $ataque) {
    expect(CssSeguro::medida($ataque, '240px'))->toBe('240px');
})->with('ataques');

it('medida: acepta las formas legítimas', function (mixed $valor, string $esperado) {
    expect(CssSeguro::medida($valor, '1px'))->toBe($esperado);
})->with([
    ['320px', '320px'], ['60%', '60%'], ['1.5rem', '1.5rem'], ['60vh', '60vh'], ['80dvh', '80dvh'],
    ['40ch', '40ch'], [' 12em ', '12em'], ['120', '120px'], [120, '120px'], [1.5, '1.5px'], ['0', '0'], [0, '0'],
    ['var(--hf-radius-lg)', 'var(--hf-radius-lg)'], ['auto', 'auto'], ['none', 'none'],
]);

it('numero: lo que no es un número vuelve al valor por omisión', function (mixed $ataque) {
    expect(CssSeguro::numero($ataque, 96))->toBe(96);
})->with('ataques');

it('numero: acepta números y los acota', function (mixed $valor, int|float $esperado) {
    expect(CssSeguro::numero($valor, 96, 8, 1000))->toBe($esperado);
})->with([
    [150, 150], ['150', 150], [12.5, 12.5], ['12.5', 12.5], [2, 8], [99999, 1000], ['-5', 96], ['1e3', 96], ['0x1A', 96],
]);

it('alineacion: solo la lista cerrada', function (mixed $valor, string $esperado) {
    expect(CssSeguro::alineacion($valor))->toBe($esperado);
})->with([
    ['left', 'left'], ['center', 'center'], ['right', 'right'], ['start', 'start'], ['end', 'end'], [' right ', 'right'],
    ['justify', 'left'], ['left;position:fixed', 'left'], ['RIGHT', 'left'], [null, 'left'], [['right'], 'left'],
]);

it('alineacion: respeta el valor por omisión que se le pide', function () {
    expect(CssSeguro::alineacion('x;y', 'right'))->toBe('right');
});

it('color: un valor fuera de la lista vuelve al valor por omisión', function (mixed $ataque) {
    expect(CssSeguro::color($ataque, 'var(--hf-accent)'))->toBe('var(--hf-accent)');
})->with('ataques');

it('color: rechaza lo que parece color pero inyecta', function (string $ataque) {
    expect(CssSeguro::color($ataque, 'var(--hf-accent)'))->toBe('var(--hf-accent)');
})->with([
    ['red;position:fixed'], ['red'], ['url(x)'], ['rgb(0,0,0);x:y'], ['#12'], ['#12345'], ['#ggg'],
    ['rgb(0,0,0) url(x)'], ['rgb(var(--x))'], ['#fff;background:url(//externo.example/x)'],
]);

it('color: acepta las formas legítimas', function (string $valor) {
    expect(CssSeguro::color($valor, 'var(--hf-accent)'))->toBe($valor);
})->with([
    ['#fff'], ['#FFFA'], ['#0A7C6B'], ['#0A7C6Bcc'], ['var(--hf-danger-fg)'], ['rgb(10, 124, 107)'],
    ['rgba(10,124,107,.5)'], ['hsl(170 85% 26%)'], ['oklch(62% 0.12 180)'], ['oklch(62% 0.12 180 / 50%)'],
]);

it('identificador: deja solo letras, dígitos, guion y guion bajo', function (mixed $valor, string $esperado) {
    expect(CssSeguro::identificador($valor))->toBe($esperado);
})->with([
    ['comuna', 'comuna'], ['hf-titular_2', 'hf-titular_2'], ['a;position:fixed', 'a-position-fixed'],
    ['items[0][id]', 'items-0-id-'], [' x ', 'x'], [42, '42'], [null, ''], [['a'], ''],
]);
```

**Verificación:**
- Rojo: `bash $S/verificar.sh style-css-seguro-barrido 1 --rojo 'vendor/bin/pest tests/CssSeguroTest.php'`.
- Verde: `bash $S/verificar.sh style-css-seguro-barrido 1 'vendor/bin/pest tests/CssSeguroTest.php'` → 0 fallos.

## Tarea 2 — Medidas y números: once componentes pasan por `CssSeguro`

**Archivos:** las vistas `sidebar`, `popover`, `app-shell`, `dropdown`, `modal`, `drawer`, `brand-stripe`,
`data-table`, `ring`, `chart-donut`, `chart-bar`; `tests/EstilosEnLineaSegurosTest.php` (nuevo).

**Contrato:** en el bloque `@php` de cada vista la prop se normaliza con `CssSeguro::medida` (o `::numero` en
`ring`, `chart-donut` y `chart-bar`, con `min` 8 y `max` 2000) y el respaldo es **el valor por omisión que declara
su `@props`**. Nombres y valores por omisión de las props no cambian. En `data-table`, `maxHeight` vacío sigue sin
emitir `style`; un `maxHeight` inválido tampoco lo emite. En `ring` y `chart-donut` la aritmética
(`round($size / …)`) se hace sobre el número ya normalizado.

**Test (escribirlo primero; las aserciones no se cambian; si un componente exige otro atributo para rendir, se
agrega al fragmento Blade y nada más):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * Ningún componente deja escribir CSS por una prop. El ataque lleva una marca
 * (`--hf-inyectado`) y un host ajeno: si cualquiera de los dos llega al HTML,
 * el valor pasó sin validar. Barrido del 2026-12-01 (el esqueleto tiene su
 * propia prueba en EsqueletoCssSeguroTest).
 */

const ATAQUE_CSS = '1px;--hf-inyectado:1;background:url(//externo.example/x)';

/** Rinde el fragmento y quita los <style> del paquete (no llevan datos del consumidor). */
function htmlSinHojas(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b[^>]*>.*?</style>#s', '', Blade::render($blade, $datos));
}

dataset('medidas', [
    'sidebar' => ['<x-hefesto::sidebar id="s" label="Navegación" :width="$v"><a href="#">Inicio</a></x-hefesto::sidebar>', '320px', '--sb-w:320px', '--sb-w:240px'],
    'popover' => ['<x-hefesto::popover label="Filtros" :width="$v"><p>x</p></x-hefesto::popover>', '400px', '--mpop-ancho: 400px', '--mpop-ancho: 320px'],
    'app-shell' => ['<x-hefesto::app-shell system="Sistema" :max-width="$v"><p>x</p></x-hefesto::app-shell>', '900px', 'max-width:900px', 'max-width:1200px'],
    'dropdown' => ['<x-hefesto::dropdown label="Acciones" :width="$v"><x-hefesto::dropdown-item href="#">Ver</x-hefesto::dropdown-item></x-hefesto::dropdown>', '18rem', 'min-width:18rem', 'min-width:220px'],
    'modal' => ['<x-hefesto::modal title="Confirmar" :max-width="$v"><p>x</p></x-hefesto::modal>', '640px', 'max-width:640px', 'max-width:480px'],
    'drawer' => ['<x-hefesto::drawer title="Detalle" :width="$v"><p>x</p></x-hefesto::drawer>', '30rem', 'width:30rem', 'width:400px'],
    'brand-stripe' => ['<x-hefesto::brand-stripe :height="$v" />', '8px', '--franja-alto:8px', '--franja-alto:5px'],
    'ring' => ['<x-hefesto::ring :value="3" :max="4" label="Cupos" :size="$v" />', 120, 'width:120px;height:120px', 'width:96px;height:96px'],
    'ring sin cifra' => ['<x-hefesto::ring :value="3" :max="4" label="Cupos" :show-value="false" :size="$v" />', 120, 'width:120px;height:120px', 'width:96px;height:96px'],
    'chart-donut' => ['<x-hefesto::chart-donut :segments="[[\'label\' => \'A\', \'value\' => 1]]" :size="$v" />', 200, 'width:200px;height:200px', 'width:150px;height:150px'],
    'chart-bar' => ['<x-hefesto::chart-bar :data="[3, 5]" :height="$v" />', 220, 'height:220px', 'height:160px'],
]);

it('una medida maliciosa no llega al HTML y vuelve al valor por omisión', function (string $blade, mixed $legitimo, string $esperado, string $porOmision) {
    $html = htmlSinHojas($blade, ['v' => ATAQUE_CSS]);

    expect($html)
        ->not->toContain('--hf-inyectado')
        ->not->toContain('externo.example')
        ->toContain($porOmision);
})->with('medidas');

it('una medida legítima se emite tal cual', function (string $blade, mixed $legitimo, string $esperado, string $porOmision) {
    expect(htmlSinHojas($blade, ['v' => $legitimo]))->toContain($esperado);
})->with('medidas');

it('data-table: un alto máximo malicioso no emite style, uno legítimo sí', function () {
    $blade = '<x-hefesto::data-table caption="Patentes" :columns="[\'Rol\']" :max-height="$v"><tr><td>1</td></tr></x-hefesto::data-table>';

    expect(htmlSinHojas($blade, ['v' => ATAQUE_CSS]))
        ->not->toContain('--hf-inyectado')
        ->not->toContain('externo.example')
        ->not->toContain('max-height:');

    expect(htmlSinHojas($blade, ['v' => '60vh']))->toContain('max-height:60vh');
});
```

**Verificación:**
- Rojo: `bash $S/verificar.sh style-css-seguro-barrido 2 --rojo 'vendor/bin/pest tests/EstilosEnLineaSegurosTest.php'`.
- Verde: `bash $S/verificar.sh style-css-seguro-barrido 2 'vendor/bin/pest tests/EstilosEnLineaSegurosTest.php tests/CssSeguroTest.php tests/PlantillasCompilanTest.php tests/ComponentesRenderTest.php tests/GeneraVitrinaTest.php'`.

## Tarea 3 — Alineación de columnas, color de segmentos e id del combobox

**Archivos:** `data-table`, `sortable-table`, `chart-donut`, `combobox`; se agrega a
`tests/EstilosEnLineaSegurosTest.php`.

**Contrato:**

- `sortable-table`: las columnas se normalizan **antes** del `json_encode` (cada `align` presente pasa por
  `CssSeguro::alineacion`), de modo que el Blade y el `:style` de Alpine reciben el valor ya limpio.
- `data-table`: el `align` de cada columna pasa por `CssSeguro::alineacion`.
- `chart-donut`: el `color` de cada segmento pasa por `CssSeguro::color`, con respaldo en el color del mapa de
  tonos que ya se usa cuando el segmento no trae color; vale para el `style` de la leyenda y para `stroke`.
- `combobox`: el atributo `id` conserva lo que pasó el consumidor (Blade lo escapa); el nombre de ancla
  (`anchor-name` y `position-anchor`) se arma con `CssSeguro::identificador`.

**Test (agregar tal cual):**

```php
it('la alineación de una columna no deja inyectar', function (string $blade) {
    $columnas = [['key' => 'rol', 'label' => 'Rol', 'align' => 'left;--hf-inyectado:1;background:url(//externo.example/x)']];
    $html = htmlSinHojas($blade, ['c' => $columnas, 'f' => [['rol' => '1']]]);

    // Vale también para el JSON que Alpine recibe en sortable-table.
    expect($html)->not->toContain('hf-inyectado')->not->toContain('externo.example');
})->with([
    'data-table' => ['<x-hefesto::data-table caption="Patentes" :columns="$c"><tr><td>1</td></tr></x-hefesto::data-table>'],
    'sortable-table' => ['<x-hefesto::sortable-table caption="Patentes" :columns="$c" :rows="$f" />'],
]);

it('la alineación legítima se conserva', function (string $blade) {
    $html = htmlSinHojas($blade, ['c' => [['key' => 'rol', 'label' => 'Rol', 'align' => 'right']], 'f' => [['rol' => '1']]]);

    expect($html)->toContain('text-align:right');
})->with([
    'data-table' => ['<x-hefesto::data-table caption="Patentes" :columns="$c"><tr><td>1</td></tr></x-hefesto::data-table>'],
    'sortable-table' => ['<x-hefesto::sortable-table caption="Patentes" :columns="$c" :rows="$f" />'],
]);

it('chart-donut: el color de un segmento no deja inyectar', function () {
    $blade = '<x-hefesto::chart-donut :segments="$s" />';

    $html = htmlSinHojas($blade, ['s' => [['label' => 'A', 'value' => 1, 'color' => 'red;--hf-inyectado:1;background:url(//externo.example/x)']]]);
    expect($html)->not->toContain('hf-inyectado')->not->toContain('externo.example');

    expect(htmlSinHojas($blade, ['s' => [['label' => 'A', 'value' => 1, 'color' => '#0A7C6B']]]))
        ->toContain('background:#0A7C6B')
        ->toContain('stroke="#0A7C6B"');
});

it('combobox: el nombre de ancla solo lleva caracteres de identificador', function () {
    $html = htmlSinHojas('<x-hefesto::combobox name="titular" label="Titular" :id="$v" :options="[]" />', ['v' => 'a;--hf-inyectado:1']);
    $html = html_entity_decode($html, ENT_QUOTES);

    expect(preg_match('/anchor-name:(--[^;"]*)/', $html, $ancla))->toBe(1);
    expect(preg_match('/position-anchor:(--[^;"]*)/', $html, $posicion))->toBe(1);

    expect($ancla[1])->toMatch('/^--[A-Za-z0-9_-]+$/')->toBe($posicion[1]);
    expect($html)->not->toMatch('/(anchor-name|position-anchor):[^"]*;--hf-inyectado/');
});

it('combobox: un id normal arma el mismo nombre de ancla que antes', function () {
    $html = htmlSinHojas('<x-hefesto::combobox name="titular" label="Titular" id="comuna" :options="[]" />');

    expect($html)->toContain('anchor-name:--comuna')->toContain('position-anchor:--comuna');
});
```

**Verificación:** rojo y verde con los mismos comandos de la tarea 2, con número de tarea `3`.

## Tarea 4 — El esqueleto usa la misma clase, y una guarda impide la recaída

**Archivos:** `skeleton.blade.php`, `tests/EstilosEnLineaGuardaTest.php` (nuevo), `CHANGELOG.md`.

**Contrato:**

- `skeleton` reemplaza su validación propia por `CssSeguro::medida`. `tests/EsqueletoCssSeguroTest.php` no se toca
  y sigue verde. El `spinner` no se toca (su gramática exige unidad y cambiarla alteraría su salida).
- Test de guarda: recorre `resources/views/components/*.blade.php`; por cada `style="…"` y cada `'style' => "…"`
  extrae las expresiones interpoladas (`{{ … }}`, `{$…}`, `{!! … !!}`); falla, nombrando archivo y expresión, si la
  expresión no figura en una lista de permitidas declarada en el propio test como
  `['archivo.blade.php' => ['expresión' => 'por qué es segura']]`. La lista inicial la arma el constructor con lo
  que hoy existe, y cada entrada dice de dónde sale el valor (mapa por tono, `CssSeguro::…`, cast numérico, ternario
  de literales). Una segunda prueba falla si la lista nombra una expresión que ya no existe (no se pudre).
- `CHANGELOG.md`, `## [Sin publicar]` → `### Seguridad`: componentes afectados, formas aceptadas por tipo de valor,
  y que un valor fuera de la lista vuelve al valor por omisión (quien pasaba `calc(…)` usa el atributo `style`).

**Verificación:**
- Rojo: `bash $S/verificar.sh style-css-seguro-barrido 4 --rojo 'vendor/bin/pest tests/EstilosEnLineaGuardaTest.php'`
  (con la lista vacía falla por cada interpolación).
- Verde: `bash $S/verificar.sh style-css-seguro-barrido 4 'vendor/bin/pest tests/EstilosEnLineaGuardaTest.php tests/EsqueletoCssSeguroTest.php tests/EstilosEnLineaSegurosTest.php'`.

## Verificación final (lo pesado con `~/bin/carga-segura <nombre> --`, sin subir `CARGA_MAX_*`)

- `bash $S/verificar.sh style-css-seguro-barrido final '~/bin/carga-segura ui-barrido-pest -- vendor/bin/pest --compact'` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** los tests pasan; el HTML de cada componente sin la prop, y con los valores de la
vitrina, es el mismo de antes.

## Fuera de alcance

- El `style` que el consumidor pasa como atributo (`$attributes->merge`): es intencional.
- Aceptar `calc(…)`, `min(…)` o `clamp(…)` en una medida.
- Buscar sistemas consumidores que alimenten estas props con datos de usuario, y el contagio a `laravel-muni-ui`
  (otra entidad: se avisa, no se toca).
- Mover estilos en línea a clases (lo hace el kit).
- `.githooks/` y `.env`: no se tocan. Sin push, sin PR, sin merge (los hace el arquitecto): commit local por tarea
  con `git commit --only -- <rutas>`, Conventional Commits en español (`security: …`) y sin atribución a ninguna IA.
- `vendor/` de este worktree es una copia prestada: no se actualiza ni se commitea.

PLAN_LISTO
