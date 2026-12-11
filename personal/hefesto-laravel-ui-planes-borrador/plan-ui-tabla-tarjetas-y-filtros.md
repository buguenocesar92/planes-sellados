# ui-tabla-tarjetas-y-filtros — la tabla de datos se vuelve tarjetas sin dejar de ser una tabla

Carril 5 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (P1-2 en `:54`; el carril en `:86`).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-tabla-tarjetas-y-filtros` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4, illuminate ^13 (vendor: laravel/framework 13.37.0), Pest ^4 (4.7.8), Livewire 4.4.8 del vendor
(llega con filament ^5.10.1), Alpine el de Livewire, sin Tailwind en los componentes. Convenciones: `DESIGN.md` y la
skill `blade-livewire-design`.

> **El carril L se partió en dos planes.** Este cubre solo **P1-2 (tabla → tarjetas)**. Los chips de filtros activos,
> «Limpiar» y las vistas guardadas (**P1-3, H-10**) van en `plan-ui-filtros-y-vistas.md`, slug `ui-filtros-y-vistas`,
> rama `feature/claude-ui-filtros-y-vistas`. No comparten archivos de componente: se pueden construir en cualquier
> orden. Motivo del corte: juntos eran 6 tareas, 5 componentes nuevos y 3 bancos de navegador.
>
> No depende del PR #12 (botón): los tests de este plan no usan `<x-hefesto::button>`.

## Diagnóstico

- **P1-2** `resources/views/components/data-table.blade.php:219-226`: la tabla vive dentro de `.hf-dt__scroll`, que es
  `overflow:auto` (`:294`), y cada celda es `white-space: nowrap` (`:306`). En un teléfono la única salida es arrastrar
  en horizontal. En el archivo no hay ninguna consulta de contenedor; la única del paquete está en
  `diff-campos.blade.php:336-339` (dentro de `@supports (container-type: inline-size)`, con umbral en px).
- **La tabla no escribe las filas.** El slot son los `<tr>` del anfitrión (`data-table.blade.php:267-270`). El componente
  no puede ponerle a una celda ni un rol ni el nombre de su columna: hoy no tiene de dónde.
- **La cabecera no se puede apagar.** El `<th>` lleva el enlace o el botón de orden (`data-table.blade.php:262`). Un
  `thead { display:none }` quita del árbol de accesibilidad los encabezados de columna y deja la vista de tarjetas sin
  forma de ordenar.
- **Decisión previa que este plan corrige, sin tocar sus archivos.** `record-list.blade.php:63-75` y
  `tests/ListaDeRegistrosTest.php:13-22` dicen que `record-list` no es el modo móvil de `data-table` porque «una sola
  marca que cambia de tabla a lista según el ancho no existe en CSS: convertirla exige el `display:block` que destruye
  la relación fila/columna para el lector». El candado `tests/ListaDeRegistrosTest.php:524-545` prohíbe consultas de
  contenedor, `aria-hidden` y `content: attr(data-label)` **en `record-list` y `record-item`**, no en `data-table`. Lo
  que faltaba en ese razonamiento es restituir los roles ARIA de tabla en el marcado, que es lo que hace este plan.
  `record-list`, `record-item` y su test no se tocan y siguen sirviendo para lo suyo (el servidor elige lista).
- **Reglas que una tarjeta tiene que vencer.** Columna y cabecera fijas: `data-table.blade.php:430`, `:439-448` y
  `:469-476` (especificidad 0,3,1 con `position:sticky` y fondo opaco). Franja de la fila con problema como
  `box-shadow` en la primera celda: `:331-333`. Impresión: `:353-373` (la tabla impresa es un acta y sigue siendo tabla).
- **Objetivo táctil.** `.hf-dt td a, .hf-dt td button` sube a 44 px con `pointer: coarse` (`:324-329`), pero el control
  de orden `.hf-dt__sort` solo declara `min-height:24px` (`:337`): en tarjetas queda como único control de orden.
- **`selectable` choca con las tarjetas.** La casilla de «marcar todo» vive en la cabecera
  (`data-table.blade.php:239-248`) y la franja y la columna fija cuentan con que la casilla sea la primera celda
  (`:391-396`). Queda fuera de este plan y se rechaza en voz alta.
- **Tests que leen el FUENTE de `data-table.blade.php` con expresiones regulares** (tienen que seguir verdes sin
  tocarlos): `tests/DensidadDeTablaTest.php:81-91` y `:354-378` (ninguna regla cuyo selector nombre `tr`, `td` o `th`
  puede declarar `height`), `:438-450` (colores literales); `tests/TablaAnchaYPaginacionTest.php:46-53` y `:350-363`;
  `tests/DataTableScrollRelativeTest.php:22-27`; `tests/ComponentesAccesibilidadTest.php:98-102` (exige el texto
  literal `.hf-dt__scroll { position:relative; overflow:auto;`); `tests/ComponentesDatosTest.php:146-147` (exige
  `<tbody class="hf-data-body">`); `tests/HojaImprimibleTest.php:341-352`; `tests/BarraDeLoteTest.php:39`.
- **Consumidores de `data-table` dentro del paquete:** `workbench/resources/views/formulario.blade.php:13` (con
  `wire-sort`) y `tests/GeneraVitrinaTest.php:218-229` (vitrina). `table-header.blade.php:13` solo lo nombra.
  `workbench/ejemplos.php` no tiene entrada de `data-table`. `sortable-table` es otro componente: pinta sus filas en el
  navegador con `<template x-for>` (`sortable-table.blade.php:391-414`) y no entra en este plan.
- **Herramientas comprobadas.** `@once` acepta una clave (`vendor/laravel/framework/src/Illuminate/View/Compilers/Concerns/CompilesConditionals.php:302-307`),
  así que un bloque de estilos puede emitirse una vez por umbral. El entorno `.venv-a11y` trae Playwright 1.65.2 con
  Chromium y Firefox; ningún banco de `tests/navegador/` lee hoy el árbol de accesibilidad.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son una prop, dos componentes Blade anónimos de marcado y un bloque de CSS condicional; no hay jerarquías de objetos ni comportamiento intercambiable que un patrón ordene.

## Decisiones de diseño (obligatorias para el constructor)

1. **Técnica: una sola marca, roles ARIA restituidos.** La tabla sigue siendo `<table>`; en ancho angosto el CSS cambia
   su `display`, y para que ningún navegador le quite la semántica cada elemento declara su rol (`table`, `rowgroup`,
   `row`, `columnheader`, `cell`). Descartado: doble DOM (tabla + lista con `aria-hidden`), que duplica ids, casillas y
   carga de Livewire; cambiar el marcado con JavaScript; reutilizar `record-list`.
2. **La tabla no reutiliza `record-list`/`record-item`.** Su API es de ranuras libres (`title`, `meta`, `actions`), no
   de columnas; no puede dar encabezados de columna, y su test prohíbe las consultas de contenedor.
3. **La etiqueta de cada dato es texto real**, no `::before { content: attr(data-label) }`: se puede seleccionar,
   traducir y buscar. En modo tabla está oculta con `display:none` (la columna ya la nombra).
4. **La etiqueta visible NO lleva `aria-hidden`.** En tarjetas un lector que anuncie encabezados de columna puede oír
   el nombre dos veces («Estado, Estado: Pagada»). Se prefiere esa redundancia a que un lector que no los anuncie deje
   al usuario sin nombre de columna. Si la prueba manual con lectores reales pide lo contrario, es un cambio aditivo.
5. **La cabecera queda en el árbol de accesibilidad** recortada a la vista (misma técnica que `.hf-sr`), nunca con
   `display:none`. Las columnas ordenables NO se recortan: en tarjetas son la barra de orden.
6. **El contenedor de consulta es `.hf-dt__scroll`**, que es del componente (los atributos del anfitrión van al
   `<table>`). El umbral va en px, como en `diff-campos`: en una consulta de contenedor `em` se mide contra la letra
   del contenedor y en `@media` contra la del navegador, y los dos caminos darían anchos distintos.
7. **Opt-in.** Sin la prop `cards` la tabla emite el mismo HTML de hoy; lo único nuevo para todas es una regla
   (`.hf-dt__rotulo { display:none; }`).

## Tarea 1 — La tabla declara sus roles y cada celda trae el nombre de su columna

**Archivos:** `resources/views/components/data-table.blade.php`, `resources/views/components/data-row.blade.php`
(nuevo), `resources/views/components/data-cell.blade.php` (nuevo), `tests/TablaEnTarjetasTest.php` (nuevo).

**Contrato de `data-table` (todo aditivo; ninguna prop existente cambia):**

| Prop | Tipo | Efecto |
|---|---|---|
| `cards` | `false` (defecto) · `true` o `'md'` · `'sm'` · `'lg'` | Activa la vista de tarjetas bajo un ancho del contenedor: `sm` 480 px, `md` 640 px, `lg` 800 px. Se resuelve en este orden: una cadena `sm`/`md`/`lg` es ese umbral; si no, lo que `filter_var(…, FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE)` lea como verdadero es `md` y como falso es apagado (así `cards` a secas y `:cards="true"` dan `md`, y `cards="false"` escrito como cadena queda apagado); cualquier otro valor (`xl`) lanza `InvalidArgumentException` cuyo mensaje nombra `sm`, `md` y `lg`. |

Con `cards` activo, y solo entonces:

- El envoltorio `.hf-dt__scroll` suma la clase `hf-dt__scroll--cards`.
- El `<table>` suma, juntas y en este orden, `hf-dt--cards hf-dt--cards-{sm|md|lg}`, y lleva `role="table"` y
  `aria-label` con el mismo texto del `<caption>`. Van en los valores por defecto del `merge()`: un `aria-label` o
  `aria-labelledby` del anfitrión gana.
- `<thead>` y `<tbody>` llevan `role="rowgroup"`; el `<tr>` de la cabecera, `role="row"`; cada `<th>`,
  `role="columnheader"` (conserva `scope="col"` y `aria-sort`).
- Un `<th>` ordenable (el que hoy recibe el enlace o el botón `.hf-dt__sort`) suma la clase `hf-dt__th--ctl`, y si hay
  al menos uno la tabla suma `hf-dt--ctl`.
- La fila del estado vacío lleva `role="row"` y su celda `role="cell"`.
- `cards` + `selectable` lanza `InvalidArgumentException` (el mensaje nombra `selectable`).
- `cards` con filas en el slot que no traigan `role="row"` o la clase `hf-dt__celda` lanza
  `InvalidArgumentException` (el mensaje nombra `data-row` y `data-cell`). Un slot vacío, o solo con comentarios de
  morph de Livewire, no lanza.

Sin `cards` no se emite ninguno de esos roles, clases ni atributos.

**`<x-hefesto::data-row>`** (sin props): emite `<tr data-hf-row role="row">` con los atributos del anfitrión
fusionados (`class="hf-row--danger"`, `wire:key`…) y el slot adentro. Sin bloque de estilos.

**`<x-hefesto::data-cell>`**:

| Prop | Tipo | Efecto |
|---|---|---|
| `label` | ?string, `null` | Nombre de la columna. Con texto, la celda emite `<span class="hf-dt__rotulo">` con ese texto escapado, antes del valor. Sin texto no emite el `<span>` (columna de acciones). Se convierte a texto con el mismo cuidado que `record-list.blade.php:17-20` (nunca `(string)` sobre un objeto cualquiera). |

Emite `<td role="cell" class="hf-dt__celda">` (atributos del anfitrión fusionados) y adentro, en este orden: el
`<span class="hf-dt__rotulo">` si corresponde y `<div class="hf-dt__valor">` con el slot. Sin `aria-hidden` y sin
`data-label`. Sin bloque de estilos: un `<style>` dentro de un `<tr>` es HTML inválido; el CSS lo trae `data-table`.

`label` ya es prop en medio paquete y no es atributo de `<td>`; `cards` no es atributo HTML (LECCIONES 2).

**Test (escribirlo primero, tal cual, en `tests/TablaEnTarjetasTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * P1-2 de la auditoría del 2026-11-29: `data-table` solo sabía desplazarse en
 * horizontal. Con `cards` se vuelve tarjetas bajo un ancho de su contenedor SIN
 * dejar de ser una tabla para el lector de pantalla: cada elemento declara su
 * rol y cada dato trae el nombre de su columna como texto real.
 *
 * Helpers con prefijo `tt`: Pest carga todos los archivos en el mismo proceso.
 * Todo mensaje va con expect(bool)->toBeTrue('mensaje'): en Pest el segundo
 * argumento de toContain() es otra aguja, no un mensaje.
 */

/** Dos facturas escritas con los componentes de fila y de celda. */
function ttFilas(): string
{
    $fila = fn (string $folio, string $cliente, string $estado, string $clase = '') => '<x-hefesto::data-row'.$clase.'>'
        .'<x-hefesto::data-cell label="Folio"><span class="hf-num">'.$folio.'</span></x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Cliente">'.$cliente.'</x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Estado">'.$estado.'</x-hefesto::data-cell>'
        .'<x-hefesto::data-cell><a href="#'.$folio.'">Ver</a></x-hefesto::data-cell>'
        .'</x-hefesto::data-row>';

    return $fila('F-1001', 'Ana Soto', 'Pagada').$fila('F-1002', 'Luis Pérez', 'Vencida', ' class="hf-row--danger"');
}

/** La tabla de facturas, con los atributos pedidos. */
function ttTabla(string $atributos = 'cards', ?string $filas = null): string
{
    return Blade::render(
        '<x-hefesto::data-table '.$atributos.' caption="Facturas" :columns="[\'Folio\', \'Cliente\', \'Estado\', \'\']">'
        .($filas ?? ttFilas()).'</x-hefesto::data-table>'
    );
}

/** El HTML sin los bloques <style> (Blade::render reinicia el bloque de una sola emisión y lo repite). */
function ttSinEstilo(string $html): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', $html);
}

/** La causa real de lo que reventó al renderizar (el motor la envuelve en ViewException). */
function ttCausa(callable $accion): ?Throwable
{
    try {
        $accion();
    } catch (Throwable $e) {
        while ($e->getPrevious() !== null) {
            $e = $e->getPrevious();
        }

        return $e;
    }

    return null;
}

it('sin cards la tabla no gana roles, clases ni consultas de contenedor', function () {
    $html = Blade::render(
        '<x-hefesto::data-table caption="Facturas" :columns="[\'Folio\', \'Cliente\']">'
        .'<tr data-hf-row><td>F-1</td><td>Ana</td></tr></x-hefesto::data-table>'
    );
    $marcado = ttSinEstilo($html);

    expect($marcado)->not->toContain('role="table"')->not->toContain('role="rowgroup"')
        ->not->toContain('role="columnheader"')->not->toContain('hf-dt--cards')
        ->not->toContain('hf-dt__scroll--cards')->not->toContain('hf-dt__th--ctl');
    expect($marcado)->toContain('<tbody class="hf-data-body">');
    expect($html)->not->toContain('@container')->not->toContain('container-type');

    $apagada = ttSinEstilo(ttTabla(':cards="false"'));
    expect($apagada)->not->toContain('role="table"')->not->toContain('hf-dt--cards');

    $comoCadena = ttSinEstilo(ttTabla('cards="false"'));
    expect($comoCadena)->not->toContain('role="table"')->not->toContain('hf-dt--cards');
});

it('con cards cada elemento de la tabla declara su rol y la tabla conserva su nombre', function () {
    $html = ttSinEstilo(ttTabla());

    expect((bool) preg_match('/<table\b(?=[^>]*role="table")(?=[^>]*aria-label="Facturas")[^>]*>/', $html))
        ->toBeTrue('El <table> no declara role="table" con su nombre.');
    expect($html)->toContain('<caption');
    expect((bool) preg_match('/<thead\b[^>]*role="rowgroup"/', $html))->toBeTrue('El <thead> no es rowgroup.');
    expect((bool) preg_match('/<tbody\b[^>]*role="rowgroup"/', $html))->toBeTrue('El <tbody> no es rowgroup.');
    expect(preg_match_all('/<tr\b[^>]*role="row"/', $html))->toBe(3);
    expect(preg_match_all('/<tr\b[^>]*data-hf-row/', $html))->toBe(2);
    expect(preg_match_all('/<th\b(?=[^>]*role="columnheader")(?=[^>]*scope="col")[^>]*>/', $html))->toBe(4);
    expect(preg_match_all('/<td\b[^>]*role="cell"/', $html))->toBe(8);
    expect((bool) preg_match('/<tr\b(?=[^>]*data-hf-row)(?=[^>]*role="row")(?=[^>]*class="[^"]*hf-row--danger)[^>]*>/', $html))
        ->toBeTrue('La fila con problema perdió su clase o su rol.');
});

it('la clase del umbral sale junto a hf-dt--cards y el envoltorio se marca como contenedor', function () {
    $casos = ['cards' => 'md', ':cards="true"' => 'md', 'cards="md"' => 'md', 'cards="sm"' => 'sm', 'cards="lg"' => 'lg'];

    foreach ($casos as $atributo => $umbral) {
        $html = ttSinEstilo(ttTabla($atributo));

        expect((bool) preg_match('/<table\b[^>]*class="[^"]*\bhf-dt--cards hf-dt--cards-'.$umbral.'\b/', $html))
            ->toBeTrue("Con {$atributo} falta «hf-dt--cards hf-dt--cards-{$umbral}» en el <table>.");
        expect((bool) preg_match('/<div\b[^>]*class="[^"]*\bhf-dt__scroll--cards\b/', $html))
            ->toBeTrue("Con {$atributo} el envoltorio no lleva hf-dt__scroll--cards.");
    }
});

it('cada dato lleva el nombre de su columna como texto real, antes del valor', function () {
    $html = ttSinEstilo(ttTabla());

    expect((bool) preg_match(
        '/<td\b[^>]*>\s*<span class="hf-dt__rotulo">Cliente<\/span>\s*<div class="hf-dt__valor">\s*Ana Soto\s*<\/div>\s*<\/td>/',
        $html
    ))->toBeTrue('La celda no trae el rótulo «Cliente» como texto antes del valor.');

    expect(substr_count($html, 'class="hf-dt__rotulo"'))->toBe(6);
    expect(preg_match_all('/<td\b[^>]*class="[^"]*\bhf-dt__celda\b/', $html))->toBe(8);
    expect($html)->not->toContain('data-label');
    expect((bool) preg_match('/hf-dt__rotulo"[^>]*aria-hidden/', $html))->toBeFalse('El rótulo no puede ir aria-hidden.');
    expect((bool) preg_match('/content\s*:\s*attr\(/i', ttTabla()))->toBeFalse('El rótulo no puede salir de contenido generado.');
});

it('el rótulo de la celda se escapa y la celda sin rótulo no emite el span', function () {
    $html = Blade::render('<x-hefesto::data-cell :label="$l">v</x-hefesto::data-cell>', ['l' => '<img src=x onerror=alert(1)>']);

    expect($html)->toContain('&lt;img')->not->toContain('<img');

    $sinRotulo = Blade::render('<x-hefesto::data-cell><a href="#x">Ver</a></x-hefesto::data-cell>');
    expect($sinRotulo)->not->toContain('hf-dt__rotulo')->toContain('role="cell"')->toContain('hf-dt__valor');

    $objeto = Blade::render('<x-hefesto::data-cell :label="$l">v</x-hefesto::data-cell>', ['l' => new stdClass]);
    expect($objeto)->not->toContain('hf-dt__rotulo');
});

it('una columna ordenable queda marcada como control y la tabla lo sabe', function () {
    $filas = '<x-hefesto::data-row><x-hefesto::data-cell label="Folio">F-1</x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Cliente">Ana</x-hefesto::data-cell></x-hefesto::data-row>';

    $ordenable = ttSinEstilo(Blade::render(
        '<x-hefesto::data-table cards caption="Facturas" sort="folio" direction="asc" '
        .':sortUrl="fn ($c, $d) => \'?orden=\'.$c.\'&dir=\'.$d" '
        .':columns="[[\'label\' => \'Folio\', \'sort\' => \'folio\'], \'Cliente\']">'.$filas.'</x-hefesto::data-table>'
    ));

    expect((bool) preg_match('/<table\b[^>]*class="[^"]*\bhf-dt--ctl\b/', $ordenable))->toBeTrue('La tabla no lleva hf-dt--ctl.');
    expect(preg_match_all('/<th\b[^>]*class="[^"]*\bhf-dt__th--ctl\b/', $ordenable))->toBe(1);
    expect((bool) preg_match(
        '/<th\b(?=[^>]*hf-dt__th--ctl)(?=[^>]*aria-sort="ascending")(?=[^>]*role="columnheader")[^>]*>/',
        $ordenable
    ))->toBeTrue('El encabezado ordenable perdió aria-sort o su rol.');

    $simple = ttSinEstilo(ttTabla());
    expect($simple)->not->toContain('hf-dt--ctl')->not->toContain('hf-dt__th--ctl');
});

it('el estado vacío también es fila y celda', function () {
    $html = ttSinEstilo(ttTabla('cards', ''));

    expect($html)->toContain('Sin resultados para este filtro.');
    expect(preg_match_all('/<tr\b[^>]*role="row"/', $html))->toBe(2);
    expect((bool) preg_match('/<td\b(?=[^>]*role="cell")(?=[^>]*colspan="4")[^>]*>/', $html))
        ->toBeTrue('La celda del estado vacío no declara role="cell".');
});

it('una errata se dice en voz alta', function () {
    $umbral = ttCausa(fn () => ttTabla('cards="xl"'));
    expect($umbral)->toBeInstanceOf(InvalidArgumentException::class);
    $mensaje = $umbral?->getMessage() ?? '';
    expect(str_contains($mensaje, 'sm') && str_contains($mensaje, 'md') && str_contains($mensaje, 'lg'))
        ->toBeTrue('El mensaje no dice los valores válidos: '.$mensaje);

    $lote = ttCausa(fn () => ttTabla('cards selectable'));
    expect($lote)->toBeInstanceOf(InvalidArgumentException::class);
    expect(str_contains($lote?->getMessage() ?? '', 'selectable'))->toBeTrue('El mensaje no nombra selectable.');

    $crudas = ttCausa(fn () => ttTabla('cards', '<tr data-hf-row><td>F-1</td><td>Ana</td><td>Pagada</td><td></td></tr>'));
    expect($crudas)->toBeInstanceOf(InvalidArgumentException::class);
    $mensaje = $crudas?->getMessage() ?? '';
    expect(str_contains($mensaje, 'data-row') && str_contains($mensaje, 'data-cell'))
        ->toBeTrue('El mensaje no dice con qué se escriben las filas: '.$mensaje);

    expect(ttCausa(fn () => ttTabla('cards', '')))->toBeNull();
    expect(ttCausa(fn () => ttTabla('cards', '<!--[if BLOCK]><![endif]--><!--[if ENDBLOCK]><![endif]-->')))->toBeNull();
});
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 1 --rojo 'vendor/bin/pest tests/TablaEnTarjetasTest.php'`
- Verde: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 1 'vendor/bin/pest tests/TablaEnTarjetasTest.php tests/ComponentesDatosTest.php tests/ComponentesAccesibilidadTest.php tests/ComponentesFormularioTest.php tests/DensidadDeTablaTest.php tests/TablaAnchaYPaginacionTest.php tests/DataTableScrollRelativeTest.php tests/BarraDeLoteTest.php tests/TodosRendericanTest.php tests/ListaDeRegistrosTest.php'`
  → todo en verde, 0 fallos (los tests de navegador de esos archivos pueden tardar; no se saltan).

**Criterios de aceptación:** los ocho tests pasan; los archivos de test existentes pasan sin editarlos; el HTML de una
tabla sin `cards` no cambia.

**Commit:** `feat(tabla): data-table declara roles y trae data-row y data-cell para la vista de tarjetas`.

## Tarea 2 — Bajo el ancho del contenedor la tabla se pinta como tarjetas, con respaldo y sin llegar al papel

**Archivos:** `resources/views/components/data-table.blade.php`, `tests/TablaEnTarjetasTest.php`.

**Contrato del CSS:**

1. **Regla base, en el bloque de estilos principal de `data-table`, para todas las tablas:**
   `.hf-dt__rotulo { display:none; }`. Es la única regla nueva que recibe una tabla sin `cards`.
2. **Bloque de tarjetas: uno por umbral usado en la página**, emitido solo si la tabla pidió `cards`, dentro de un
   bloque de una sola emisión con clave (`'hf-dt-cards-'.$umbral`) y con
   `<style{!! \Hefesto\Ui\Support\Nonce::attr() !!}>`. Va **después** de todos los bloques de estilos que hoy tiene el
   archivo. Su forma exacta (los textos de las cabeceras son literales; `640px` es 480/640/800 según `sm`/`md`/`lg`, y
   `-md` es el sufijo del umbral):

   ```css
   @media screen {
       @supports (container-type: inline-size) {
           .hf-dt__scroll--cards { container-type:inline-size; container-name:hf-dt; }
           @container hf-dt (max-width: 640px) { /* REGLAS */ }
       }
       @supports not (container-type: inline-size) {
           @media (max-width: 640px) { /* REGLAS */ }
       }
   }
   ```

   Las REGLAS son las mismas en los dos caminos: se escriben **una sola vez** (una cadena PHP dentro del `@php` del
   componente, con el sufijo del umbral como único dato variable) y se imprimen dos veces. El sufijo y el ancho salen
   de un mapa constante (`sm`/`md`/`lg`), nunca de un valor del anfitrión. Fuera de ese bloque no hay `@container`,
   `container-type` ni selectores `hf-dt--cards`.
   Ojo con DESIGN §8: dentro de un `<style>` no se nombra ninguna directiva de Blade en un comentario CSS.
3. **Las REGLAS** (todas con el prefijo `.hf-dt--cards-{umbral}`, abreviado `R`):
   - `R`, `R tbody`, `R tr`: `display:block`. `R tbody` con relleno; cada `R [data-hf-row]` es la tarjeta: borde
     `1px solid var(--hf-border)`, `border-radius:var(--hf-radius)`, fondo `var(--hf-surface)`, separación entre
     tarjetas. Sin `height` fija en ninguna regla de fila o celda (WCAG 1.4.12).
   - `R [data-hf-row] > td`: `display:flex`, sin borde inferior, `white-space:normal`, `overflow-wrap:anywhere`.
     Gana a `[data-hf-row] td` por especificidad. El `style` en línea del anfitrión (`text-align:right`) se respeta.
   - `R .hf-dt__rotulo`: `display:block`, ancho fijo a la izquierda (`flex:0 0 38%`), `color:var(--hf-muted)`,
     misma tipografía que la cabecera (11 px, 700, mayúsculas). `R .hf-dt__valor`: `flex:1 1 auto; min-width:0`.
   - Cabecera: `R thead` es `display:block`. `R thead th:not(.hf-dt__th--ctl)` se recorta a la vista con la técnica de
     `.hf-sr` (`position:absolute; width:1px; height:1px; overflow:hidden; clip-path:inset(50%)`); **ningún** `thead` ni
     `th` recibe `display:none`. Si la tabla es `.hf-dt--ctl`, la fila de cabecera es una barra `display:flex;
     flex-wrap:wrap` con los `th.hf-dt__th--ctl` visibles (sin fondo ni borde de celda).
     El `height:1px` del recorte es la misma excepción que ya tiene `.hf-sr`; como las REGLAS viven en una cadena PHP,
     la guarda de `tests/DensidadDeTablaTest.php:354-378` (que lee los `<style>` del fuente) no las ve. No se toca.
   - Fijas: `R thead th`, `R td:first-child` y `R td:nth-child(2)` llevan `position:static !important` y sin sombra de
     separación (el `!important` es obligatorio: las reglas de `:430-448` puntúan más).
   - Franja: `R [data-hf-row].hf-row--danger { border-left:3px solid var(--hf-danger-fg); }` y su primera celda sin
     `box-shadow` (`!important`). Se conserva el color y el peso del primer dato.
   - Celda con `colspan` (estado vacío): `display:block`.
   - Táctil, anidado dentro de las REGLAS: `@media (pointer: coarse) { R .hf-dt__sort { min-height:44px; min-width:44px; } }`.
   - Solo `var(--hf-*)` que ya existan en las dos hojas. Ningún color literal. Ninguna transición nueva.
4. Requisito de uso (va al README en la Tarea 3): el envoltorio toma su ancho del padre. Dentro de un ítem de flex el
   padre necesita `flex:1; min-width:0`; dentro de un elemento que se ajusta a su contenido el contenedor mide cero.

**Test (agregar a `tests/TablaEnTarjetasTest.php`, escribirlo primero):**

```php
/** Todo el CSS que trae un HTML en sus <style>, sin comentarios. */
function ttEstilos(string $html): string
{
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $html, $m);

    return (string) preg_replace('#/\*.*?\*/#s', '', implode("\n", $m[1]));
}

/**
 * Dónde está el primer bloque `cabecera { … }` de $css, contando llaves (los
 * bloques anidan): [inicio de la cabecera, llave que abre, llave que cierra].
 *
 * @return array{int, int, int}|null
 */
function ttRango(string $css, string $cabecera): ?array
{
    $inicio = strpos($css, $cabecera);

    if ($inicio === false) {
        return null;
    }

    $abre = strpos($css, '{', $inicio + strlen($cabecera));

    if ($abre === false || trim(substr($css, $inicio + strlen($cabecera), $abre - $inicio - strlen($cabecera))) !== '') {
        return null;
    }

    $nivel = 0;

    for ($i = $abre, $n = strlen($css); $i < $n; $i++) {
        if ($css[$i] === '{') {
            $nivel++;
        } elseif ($css[$i] === '}' && --$nivel === 0) {
            return [$inicio, $abre, $i];
        }
    }

    return null;
}

/** El contenido del bloque, o null si no existe. */
function ttBloque(string $css, string $cabecera): ?string
{
    $r = ttRango($css, $cabecera);

    return $r === null ? null : substr($css, $r[1] + 1, $r[2] - $r[1] - 1);
}

/** El CSS sin ese bloque. */
function ttSinBloque(string $css, string $cabecera): string
{
    $r = ttRango($css, $cabecera);

    return $r === null ? $css : substr($css, 0, $r[0]).substr($css, $r[2] + 1);
}

/** Las reglas de tarjeta del umbral md, tal como llegan por la consulta de contenedor. */
function ttReglasDeTarjeta(): string
{
    $pantalla = (string) ttBloque(ttEstilos(ttTabla('cards')), '@media screen');
    $soporta = (string) ttBloque($pantalla, '@supports (container-type: inline-size)');

    return (string) ttBloque($soporta, '@container hf-dt (max-width: 640px)');
}

it('el rótulo nace oculto en toda tabla, también en la que no pidió tarjetas', function () {
    $sinTarjetas = ttEstilos(ttTabla(''));
    expect((bool) preg_match('/display:\s*none/', reglaCss($sinTarjetas, '.hf-dt__rotulo')))
        ->toBeTrue('Sin la regla base, una data-cell en una tabla común mostraría el rótulo dos veces.');

    $base = ttSinBloque(ttEstilos(ttTabla('cards')), '@media screen');
    expect((bool) preg_match('/display:\s*none/', reglaCss($base, '.hf-dt__rotulo')))->toBeTrue('Falta la regla base del rótulo.');
});

it('la consulta de contenedor va dentro de @supports, tiene respaldo por ancho de ventana con las MISMAS reglas y nada llega al papel', function () {
    $css = ttEstilos(ttTabla('cards'));

    $pantalla = ttBloque($css, '@media screen');
    expect($pantalla)->not->toBeNull('Las tarjetas no están atadas a @media screen: se imprimirían como tarjetas.');

    $soporta = ttBloque((string) $pantalla, '@supports (container-type: inline-size)');
    $noSoporta = ttBloque((string) $pantalla, '@supports not (container-type: inline-size)');
    expect($soporta !== null && $noSoporta !== null)->toBeTrue('Falta uno de los dos caminos (@supports / @supports not).');

    $contenedor = reglaCss((string) $soporta, '.hf-dt__scroll--cards');
    expect((bool) preg_match('/container-type:\s*inline-size/', $contenedor))->toBeTrue('El envoltorio no es contenedor de consulta.');
    expect((bool) preg_match('/container-name:\s*hf-dt\b/', $contenedor))->toBeTrue('El contenedor no se llama hf-dt.');

    $porContenedor = ttBloque((string) $soporta, '@container hf-dt (max-width: 640px)');
    $porVentana = ttBloque((string) $noSoporta, '@media (max-width: 640px)');
    expect($porContenedor !== null && $porVentana !== null)->toBeTrue('Falta la consulta de contenedor o su respaldo de ventana.');

    $plano = fn (?string $x): string => trim((string) preg_replace('/\s+/', ' ', (string) $x));
    expect($plano($porContenedor))->not->toBe('');
    expect($plano($porVentana))->toBe($plano($porContenedor));

    $fuera = ttSinBloque($css, '@media screen');
    expect(str_contains($fuera, '@container') || str_contains($fuera, 'container-type') || str_contains($fuera, 'hf-dt--cards'))
        ->toBeFalse('Hay reglas de tarjeta o de contenedor fuera del bloque @media screen.');
});

it('cada umbral trae su bloque una sola vez, y solo los que la página usa', function () {
    $tabla = fn (string $u): string => '<x-hefesto::data-table cards="'.$u.'" caption="Tabla '.$u.'" :columns="[\'Folio\']">'
        .'<x-hefesto::data-row><x-hefesto::data-cell label="Folio">F-1</x-hefesto::data-cell></x-hefesto::data-row>'
        .'</x-hefesto::data-table>';

    $css = ttEstilos(Blade::render($tabla('sm').$tabla('lg').$tabla('lg')));

    expect(substr_count($css, '@container hf-dt (max-width: 480px)'))->toBe(1);
    expect(substr_count($css, '@media (max-width: 480px)'))->toBe(1);
    expect(substr_count($css, '@container hf-dt (max-width: 800px)'))->toBe(1);
    expect(substr_count($css, '@media (max-width: 800px)'))->toBe(1);
    expect(substr_count($css, '(max-width: 640px)'))->toBe(0);
    expect(str_contains($css, '.hf-dt--cards-sm') && str_contains($css, '.hf-dt--cards-lg'))->toBeTrue('Faltan los selectores del umbral.');
    expect($css)->not->toContain('.hf-dt--cards-md');
});

it('en tarjetas el rótulo se ve, la cabecera sigue en el árbol y nada sale de contenido generado', function () {
    $r = ttReglasDeTarjeta();

    expect($r)->not->toBe('');

    $rotulo = reglaCss($r, '.hf-dt--cards-md .hf-dt__rotulo');
    expect((bool) preg_match('/display:\s*block/', $rotulo))->toBeTrue('En tarjetas el rótulo no se muestra.');
    expect((bool) preg_match('/color:\s*var\(--hf-muted\)/', $rotulo))->toBeTrue('El rótulo no usa --hf-muted.');

    $recorte = reglaCss($r, 'th:not(.hf-dt__th--ctl)');
    expect((bool) preg_match('/position:\s*absolute/', $recorte) && (bool) preg_match('/clip-path:\s*inset\(50%\)/', $recorte))
        ->toBeTrue('Los encabezados que no son control no se recortan a la vista.');
    expect((bool) preg_match('/(thead|\bth\b)[^{}]*\{[^{}]*display:\s*none/', $r))
        ->toBeFalse('La cabecera se apaga con display:none: sale del árbol de accesibilidad.');
    expect((bool) preg_match('/content\s*:\s*attr\(/i', $r))->toBeFalse('El rótulo sale de contenido generado.');
});

it('la tarjeta envuelve el texto, suelta lo fijo, pinta la franja como borde y da 44 px al orden en táctil', function () {
    $r = ttReglasDeTarjeta();

    expect((bool) preg_match('/white-space:\s*normal/', $r))->toBeTrue('Las celdas siguen en nowrap.');
    expect((bool) preg_match('/overflow-wrap:\s*anywhere/', $r))->toBeTrue('Un dato largo sin espacios desborda la tarjeta.');
    expect((bool) preg_match('/position:\s*static\s*!important/', $r))->toBeTrue('La cabecera o la columna fija siguen pegadas.');
    expect((bool) preg_match('/\[data-hf-row\]\.hf-row--danger\s*\{[^}]*border-left:\s*3px solid var\(--hf-danger-fg\)/', $r))
        ->toBeTrue('La fila con problema no pinta su franja como borde de la tarjeta.');

    $tactil = ttBloque($r, '@media (pointer: coarse)');
    expect($tactil !== null && (bool) preg_match('/\.hf-dt__sort[^{]*\{[^}]*min-height:\s*44px/', (string) $tactil))
        ->toBeTrue('El control de orden no llega a 44 px con puntero grueso.');
});

it('las tarjetas no escriben colores literales ni leen tokens que el panel no define', function () {
    $css = ttEstilos(ttTabla('cards'));

    $literales = array_values(array_filter(
        preg_match_all('/#[0-9a-fA-F]{3,8}\b/', $css, $m) ? $m[0] : [],
        fn (string $hex) => strtolower($hex) !== '#767676',
    ));
    expect($literales)->toBe([]);

    preg_match_all('/var\((--hf-[a-z0-9-]+)/', ttReglasDeTarjeta(), $tokens);
    expect($tokens[1])->not->toBe([]);

    foreach (array_unique($tokens[1]) as $token) {
        expect(str_contains(cssHefestoUi(), $token.':') && str_contains(cssHefestoUiFilament(), $token.':'))
            ->toBeTrue("Las tarjetas leen {$token}, que no está en las dos hojas.");
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 2 --rojo 'vendor/bin/pest tests/TablaEnTarjetasTest.php'`
- Verde: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 2 'vendor/bin/pest tests/TablaEnTarjetasTest.php tests/DensidadDeTablaTest.php tests/TablaAnchaYPaginacionTest.php tests/DataTableScrollRelativeTest.php tests/ComponentesAccesibilidadTest.php tests/HojaImprimibleTest.php tests/ImpresionGanaAlTemaTest.php tests/NonceCspEnLineaTest.php tests/TemaFilamentTest.php tests/FocoVisibleTest.php tests/PlantillasCompilanTest.php'`
  → todo verde.

**Criterios de aceptación:** los tests pasan; los candados existentes sobre el fuente de `data-table` pasan sin
editarlos; las REGLAS existen una sola vez en el fuente.

**Commit:** `feat(tabla): bajo el ancho de su contenedor data-table se pinta como tarjetas`.

## Tarea 3 — Medido en el navegador: se ve como tarjetas y el árbol de accesibilidad sigue diciendo «tabla»

**Archivos:** `tests/TablaEnTarjetasNavegadorTest.php` (nuevo), `tests/navegador/tabla-en-tarjetas.py` (nuevo),
`tests/GeneraVitrinaTest.php` (entrada `data-table`, `:218-229`, y entradas nuevas `data-row` y `data-cell`),
`workbench/ejemplos.php` (claves `data-table`, `data-row`, `data-cell`), `README.md` (fila de `data-table` en `:267`,
filas nuevas, y el conteo de componentes de `:4`, que pasa de 90 a 92), `CHANGELOG.md`, `docs/PENDIENTE.md` (fila del
carril).

Seguir el patrón que ya existe, sin inventar otro: `tests/ListaDeRegistrosTest.php:766-889` +
`tests/navegador/lista-de-registros.py` (banco estático en `build/`, cuatro páginas: `claro`, `oscuro`, `panel-claro`,
`panel-oscuro`; Chromium y Firefox; el test se salta con `markTestSkipped` si no existe `.venv-a11y/bin/python`).
Las capturas van a `<banco>/capturas/`, como en `tests/navegador/campo-de-clave.py:372-400`.

**Test (escribirlo primero, tal cual, en `tests/TablaEnTarjetasNavegadorTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * Lo que un test de Blade no puede ver de la tabla en tarjetas: que de verdad
 * cambia por el ancho de su CONTENEDOR, que cada dato muestra su rótulo, y que
 * el árbol de accesibilidad de Chromium sigue diciendo «tabla, fila, encabezado
 * de columna, celda» cuando se pinta como tarjetas. El banco sale a
 * build/tabla-en-tarjetas/ (ignorado por git) y lo mide
 * tests/navegador/tabla-en-tarjetas.py.
 */

it('genera el banco de navegador en build/tabla-en-tarjetas/', function () {
    $dir = __DIR__.'/../build/tabla-en-tarjetas';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $columnas = ['Folio', 'Cliente', 'Estado', 'Monto', ''];
    $ordenables = [['label' => 'Folio', 'sort' => 'folio'], ['label' => 'Cliente', 'sort' => 'cliente'], 'Estado', 'Monto', ''];

    $fila = fn (int $i): string => '<x-hefesto::data-row'.($i === 2 ? ' class="hf-row--danger"' : '').'>'
        .'<x-hefesto::data-cell label="Folio"><span class="hf-num">F-'.(1000 + $i).'</span></x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Cliente">Comercial Los Aromos Limitada '.$i.'</x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Estado">'.($i === 2 ? 'Vencida' : 'Pagada').'</x-hefesto::data-cell>'
        .'<x-hefesto::data-cell label="Monto"><span class="hf-num">$ 1.240.'.(100 + $i).'</span></x-hefesto::data-cell>'
        .'<x-hefesto::data-cell><a href="#ver-'.$i.'">Ver</a></x-hefesto::data-cell>'
        .'</x-hefesto::data-row>';

    $tres = implode('', array_map($fila, range(1, 3)));
    $doce = implode('', array_map($fila, range(1, 12)));

    $tabla = fn (string $atributos, string $nombre, string $filas, string $cols = '$columnas'): string => '<x-hefesto::data-table '.$atributos
        .' caption="'.$nombre.'" :columns="'.$cols.'">'.$filas.'</x-hefesto::data-table>';

    /* Cada caso va en un [data-caso] y el guion lo busca por ese nombre. El
       <caption> de cada tabla es único: por él se la encuentra en el árbol. */
    $caso = fn (string $nombre, string $blade, string $estilo = ''): string => '<section data-caso="'.$nombre.'"><h2>'.$nombre.'</h2>'
        .'<div'.($estilo !== '' ? ' style="'.$estilo.'"' : '').'>'.$blade.'</div></section>';

    /* La misma marca que emite el componente pero SIN roles: solo informa qué
       hace este Chromium con una tabla en display:block sin ARIA. No decide. */
    $sinRoles = '<div class="hf-dt__scroll hf-dt__scroll--cards" tabindex="0" role="region" aria-label="Sin roles">'
        .'<table class="hf-dt hf-dt--cards hf-dt--cards-md"><caption class="hf-sr">Sin roles</caption>'
        .'<thead><tr><th scope="col">Folio</th><th scope="col">Cliente</th></tr></thead>'
        .'<tbody class="hf-data-body"><tr data-hf-row><td>F-1</td><td>Ana Soto</td></tr></tbody></table></div>';

    $cuerpo = Blade::render(
        $caso('ancha', $tabla('cards', 'Facturas ancha', $tres))
        .$caso('angosta', $tabla('cards', 'Facturas angosta', $tres), 'width:320px;max-width:100%')
        .$caso('control', $tabla('', 'Facturas control', $tres), 'width:320px;max-width:100%')
        .$caso('umbral-sm', $tabla('cards="sm"', 'Facturas sm', $tres), 'width:560px;max-width:100%')
        .$caso('umbral-md', $tabla('cards="md"', 'Facturas md', $tres), 'width:560px;max-width:100%')
        .$caso('umbral-lg', $tabla('cards="lg"', 'Facturas lg', $tres), 'width:720px;max-width:100%')
        .$caso('flex', '<div style="display:flex;gap:16px"><div style="flex:1;min-width:0">'
            .$tabla('cards', 'Facturas flex', $tres).'</div><aside style="flex:0 0 200px">Resumen</aside></div>')
        .$caso('ordenable', $tabla(
            'cards sort="folio" direction="asc" :sortUrl="fn ($c, $d) => \'#orden-\'.$c.\'-\'.$d"',
            'Facturas ordenable', $tres, '$ordenables'
        ))
        .$caso('vacia', $tabla('cards', 'Facturas vacia', ''))
        .$caso('fija', $tabla('cards sticky-header sticky-column max-height="240px"', 'Facturas fija', $doce))
        .$caso('sin-roles', $sinRoles, 'width:320px;max-width:100%'),
        ['columnas' => $columnas, 'ordenables' => $ordenables],
    );

    $paginas = [
        'claro' => ['light', cssHefestoUi(), false],
        'oscuro' => ['dark', cssHefestoUi(), false],
        'panel-claro' => ['light', cssHefestoUiFilament(), true],
        'panel-oscuro' => ['dark', cssHefestoUiFilament(), true],
    ];

    /* El armazón no aporta colores propios. El enlace de la celda va sin estilar
       (peor caso del objetivo táctil) y toma el color del texto: el azul por
       defecto del navegador ensuciaría la medición de contraste en oscuro. */
    $armazon = 'body{margin:0;padding:16px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}'
        .'h2{font-size:12px;font-weight:700;margin:16px 0 6px;color:var(--hf-muted)}'
        .'[data-caso] td a{color:var(--hf-text)}';

    foreach ($paginas as $nombre => [$tema, $css, $panel]) {
        $hoja = $panel ? 'hefesto-ui-filament.css' : 'hefesto-ui.css';

        $contenido = $panel
            ? '<body class="fi-body"><div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'.$cuerpo.'</main></div></body>'
            : '<body><main id="hf-contenido" tabindex="-1">'.$cuerpo.'</main></body>';

        $pagina = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($tema === 'dark' ? ' class="dark"' : '')
            .' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco tabla en tarjetas — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .$contenido.'</html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);
    }

    foreach (array_keys($paginas) as $nombre) {
        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
    }
});

/** El Python del entorno de la reja (`npm run a11y:instalar`), o null si no está. */
function pythonDeLaRejaTarjetas(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('en Chromium y Firefox: cambia por el ancho del contenedor, cada dato muestra su rótulo y el árbol de accesibilidad sigue siendo una tabla', function () {
    $python = pythonDeLaRejaTarjetas();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la verificación se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg((string) $python).' '.escapeshellarg(__DIR__.'/navegador/tabla-en-tarjetas.py').' '
        .escapeshellarg(__DIR__.'/../build/tabla-en-tarjetas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador de la tabla en tarjetas falló:\n".$salida);
    expect(str_contains($salida, 'árbol de accesibilidad'))->toBeTrue("El guion no reportó el árbol de accesibilidad:\n".$salida);

    foreach (['claro-escritorio.png', 'claro-telefono.png', 'oscuro-escritorio.png', 'oscuro-telefono.png'] as $captura) {
        expect(is_file(__DIR__.'/../build/tabla-en-tarjetas/capturas/'.$captura))->toBeTrue('Falta la captura '.$captura.'.');
    }
});

it('la reja de accesibilidad pasa sobre el banco de tarjetas en los dos temas', function () {
    $python = pythonDeLaRejaTarjetas();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la reja se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        'cd '.escapeshellarg(dirname(__DIR__)).' && '.escapeshellarg((string) $python).' '
        .escapeshellarg(__DIR__.'/../scripts/a11y-check.py').' '
        .escapeshellarg(__DIR__.'/../build/tabla-en-tarjetas/claro.html').' '
        .escapeshellarg(__DIR__.'/../build/tabla-en-tarjetas/panel-claro.html').' 2>&1',
        $lineas,
        $codigo,
    );

    expect($codigo)->toBe(0, "La reja de accesibilidad falla sobre la tabla en tarjetas:\n".implode("\n", array_slice($lineas, -40)));
});
```

**`tests/navegador/tabla-en-tarjetas.py` mide, en Chromium y Firefox, en las cuatro páginas y a tres anchos
(escritorio 1440×900, teléfono 390×780, estrecho 320×780), con `reduced_motion` en `reduce` y `no-preference`:**

1. **Modo por caso.** «Tarjetas» = el `display` computado de la primera `td` de datos no es `table-cell` y su rótulo
   tiene caja con alto y ancho mayores que cero; «tabla» = `table-cell` y rótulo sin caja. Esperado a 1440: `ancha`,
   `flex`, `ordenable`, `fija`, `vacia`, `umbral-sm` (contenedor de 560 px sobre 480) en tabla; `angosta`, `umbral-md`
   (560 bajo 640) y `umbral-lg` (720 bajo 800) en tarjetas. A 390 y a 320: todos los casos con `cards` en tarjetas.
   `control` es tabla siempre y nunca muestra rótulos. Ese contraste entre `ancha` y `angosta` a 1440 es la prueba de
   que decide el contenedor y no la ventana.
2. **Rótulos (en tarjetas).** Cada celda con rótulo: el texto del rótulo es igual al del encabezado de la misma
   columna; rótulo y valor no se solapan; el rótulo y el valor miden ≥ 4,5:1 contra el fondo efectivo de la tarjeta.
3. **Árbol de accesibilidad real (solo Chromium).** Con una sesión CDP (`contexto.new_cdp_session(pagina)`,
   `Accessibility.enable`, `Accessibility.getFullAXTree`), descartando los nodos `ignored`, para `ancha` a 1440
   (tabla), `ancha` a 390 (tarjetas) y `angosta` a 1440 (tarjetas): existe un nodo de rol `table` cuyo nombre es el
   `<caption>`; bajo él hay 4 `row` (1 de cabecera + 3), 5 `columnheader` con nombres `Folio`, `Cliente`, `Estado`,
   `Monto`, `Acciones`, y 15 `cell`. La secuencia de roles de `ancha` es la misma a 1440 y a 390. En tarjetas, el
   nombre de cada celda con rótulo contiene el rótulo y el valor. Para `ordenable` a 390: el `columnheader` «Folio»
   tiene `sort` ascendente y contiene un `link`. Para `vacia`: 2 `row` y 1 `cell` con el texto del vacío. El guion
   imprime una línea que empieza con `árbol de accesibilidad` por cada tabla medida, y otra con los roles que
   encontró en `sin-roles` (informativa: no cuenta como fallo). No usar `aria_snapshot()` para esto: lo calcula
   Playwright desde el DOM, no es el árbol del navegador. En Firefox este punto no se mide y la salida lo dice.
4. **Sin desplazamiento horizontal** del documento a 390 y a 320 (WCAG 1.4.10), y en tarjetas el marco
   `.hf-dt__scroll` tampoco desborda (`scrollWidth <= clientWidth`). Un folio de 60 caracteres sin espacios, inyectado
   en una celda desde el guion, no rompe esa condición.
5. **Teclado (caso `ordenable`, a 390).** El foco se pone con `focus()` en el marco de la tabla (no se tabula desde
   fuera del documento, LECCIONES 10) y se avanza con Tab: marco → orden «Folio» → orden «Cliente» → «Ver» de cada
   fila, en ese orden. Cada parada tiene caja visible dentro de la ventana, `outline` computado de 3 px sólido con
   ≥ 3:1 contra el fondo, y mide ≥ 24×24 px. Ninguna parada cae en un elemento recortado. Enter sobre «Folio» cambia
   el `hash` a `#orden-folio-desc`.
6. **Franja.** En tarjetas, la fila `hf-row--danger` computa `border-left-width: 3px`, su color mide ≥ 3:1 contra el
   fondo de la tarjeta y la primera celda no tiene `box-shadow`.
7. **Fijas.** En `fija` en tarjetas, ninguna celda ni encabezado computa `position: sticky`.
8. **Papel.** Con `emulate_media(media="print")` a 390: la primera `td` de `ancha` computa `table-cell` y el rótulo
   no tiene caja.
9. **Táctil.** En un contexto de Chromium con `has_touch=True, is_mobile=True` a 390: si
   `matchMedia('(pointer: coarse)').matches`, los controles de orden y los enlaces de celda miden ≥ 44×44 px; si no
   coincide, la salida dice «pointer: coarse no emulable: 44 px no medido» y no cuenta como fallo.
10. **Movimiento.** La tarjeta computa `transition-duration: 0s` con y sin la preferencia (no hay transición nueva).
11. Sin errores de consola. Capturas `claro|oscuro|panel-claro|panel-oscuro` × `escritorio|telefono` en
    `<banco>/capturas/`. Cada contexto y cada navegador se cierran en un `finally`; un `TimeoutError` es fallo (código
    distinto de 0). Devuelve 0 si todo pasa, 1 con la lista de fallos, 2 si el banco no está.

Si el árbol de Chromium no muestra `table`/`row`/`columnheader`/`cell` en tarjetas con los roles puestos, o el nombre
de la tabla no llega, el constructor **no improvisa otra técnica**: escribe `bloqueo.md` con el árbol volcado.

**Vitrina y documentación:**

- `tests/GeneraVitrinaTest.php`: a la entrada `data-table` se le agrega una tercera tabla con `cards`, escrita con
  `data-row`/`data-cell`; entradas `data-row` y `data-cell` que rinden esa misma tabla (una fila o una celda sueltas
  son HTML inválido). `workbench/ejemplos.php`: las mismas tres claves.
- `README.md`: `data-table` documenta `cards` (`sm`/`md`/`lg`, anchos en px, opt-in); filas de `data-row` y
  `data-cell`; cuatro notas de una línea: las filas se escriben con `data-row`/`data-cell`; el contenedor toma su ancho
  del padre (`flex:1; min-width:0` dentro de un flex); impresa sigue siendo tabla; `cards` no admite `selectable`.
  Texto de ejemplo de pyme (facturas, clientes), no municipal.
- `CHANGELOG.md`: entrada bajo «Sin publicar», en español, con el porqué y la frase «no hay que republicar nada: el
  CSS viaja en el componente». `docs/PENDIENTE.md`: la fila del carril pasa a «Tarjetas: hecho. Filtros y vistas: plan
  `ui-filtros-y-vistas`».

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 3 --rojo 'vendor/bin/pest tests/TablaEnTarjetasNavegadorTest.php'`
- Verde: `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 3 'vendor/bin/pest tests/TablaEnTarjetasNavegadorTest.php tests/TablaEnTarjetasTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/TodosRendericanTest.php'`
  → verde y **sin tests saltados en `TablaEnTarjetasNavegadorTest`** (instalar `.venv-a11y` en el worktree con
  `npm run a11y:instalar` y `npm install` antes de empezar).
- `bash $S/verificar.sh ui-tabla-tarjetas-y-filtros 3 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-tabla-tarjetas-y-filtros final`, lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-tabla-pest -- bash $S/verificar.sh ui-tabla-tarjetas-y-filtros final "vendor/bin/pest --compact --exclude-filter='salto, recorrido, foco bajo la cabecera'"`
  → 0 fallos. Ese único test excluido (`PlantillaDePantallaTest`) viene del plan del carril 1, que lo midió fallando
  en `origin/develop` sin tocar con Firefox 159; es previo y ajeno. Si `--exclude-filter` no existe en esta versión de
  Pest, o falla cualquier otro test que este plan no toca, se detiene y se escribe `bloqueo.md`.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** el banco pasa en Chromium y Firefox; el árbol de accesibilidad de Chromium tiene la misma
secuencia de roles en tabla y en tarjetas; las capturas existen; ningún proceso de navegador queda vivo.

**Commit:** `test(tabla): mide en el navegador la vista de tarjetas y su árbol de accesibilidad`, con
`git commit --only -- <rutas>`.

## Fuera de alcance

- Chips de filtros activos, «Limpiar», vistas guardadas y el botón de `filter-bar` (P1-3, H-10): plan
  `ui-filtros-y-vistas`.
- `cards` junto con `selectable` (acciones en lote en tarjetas): se rechaza con excepción; pide su propio carril,
  porque «marcar todo» vive en la cabecera y `bulk-bar` cuenta con esa marca.
- `sortable-table` (filas pintadas en el navegador), `record-list`, `record-item` y `tests/ListaDeRegistrosTest.php`:
  no se tocan.
- Un encabezado de fila (`<th scope="row">`) como título de la tarjeta, ocultar columnas en tarjetas, y un umbral
  libre en px.
- Los `:hover` de la tabla fuera de `@media (hover: hover)` y el área táctil general (carril `ui-tacto-y-movil`); el
  `max-height` interpolado en `style` (`data-table.blade.php:221`, carril `ui-iconos-y-urls-seguras`).
- Renombrar props (`density`/`densidad`, H-15) o tokens, y mover estilos en línea a clases (H-04).
- Prueba con lectores de pantalla reales (VoiceOver en iOS, TalkBack, NVDA): es manual y no la reemplaza el banco; el
  banco queda servible para hacerla.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea, con Conventional Commits en
  español y sin atribución a ninguna IA.

PLAN_LISTO
