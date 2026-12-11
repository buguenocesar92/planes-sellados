# ui-filtros-y-vistas — filtros activos a la vista, «Limpiar» y vistas guardadas que el servidor guarda

Segunda mitad del carril 5 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-10 en `:35`,
P1-3 en `:55`, el carril en `:86`). La primera mitad (tabla → tarjetas) está en `plan-ui-tabla-tarjetas-y-filtros.md`.
Repo `hefesto-laravel-ui`, slug `ui-filtros-y-vistas`, rama `feature/claude-ui-filtros-y-vistas` (worktree propio, base
`origin/develop`). Stack leído: PHP ^8.4, illuminate ^13 (vendor: laravel/framework 13.37.0), Pest ^4 (4.7.8),
Livewire 4.4.8 del vendor (llega con filament ^5.10.1), Alpine el de Livewire. Convenciones: `DESIGN.md` y la skill
`blade-livewire-design`.

> No comparte archivos de componente con el plan de tarjetas: se construyen en cualquier orden. Sí comparten
> `README.md`, `CHANGELOG.md`, `docs/PENDIENTE.md`, `tests/GeneraVitrinaTest.php` y `workbench/ejemplos.php`: el que
> llegue segundo rebasa.
> Convive con el PR #12 (botón): `filter-bar` pasa a usar `<x-hefesto::button type="submit">`, que en `develop` y en
> ese PR rinde un `<button type="submit" class="hf-btn hf-btn--primary">` sin atributos `wire:`.

## Diagnóstico

- **H-10** `resources/views/components/filter-bar.blade.php:45-47`: «Aplicar» es un `<button>` con todo su estilo en
  línea, `border:none` y sin regla `:hover` ni `:focus-visible`; el archivo (50 líneas) no tiene bloque de estilos y no
  usa `<x-hefesto::button>`. No hay «Limpiar» (`:44-49` solo tiene el envío y la ranura `actions`) ni resumen de lo
  que está filtrado. Las únicas ranuras son `submitLabel` (`:46`) y `actions` (`:48`).
- **P1-3** En `resources/views/components/` (90 archivos) no existe nada para mostrar filtros activos ni vistas
  guardadas; `grep` de `hf-fc`, `filter-chip` y `saved-view` en `resources`, `src`, `tests` y `workbench` no devuelve
  nada.
- **`filter-bar` nunca pasó por la reja:** no tiene entrada en `ejemplosDeVitrina()` (`tests/GeneraVitrinaTest.php:34`
  en adelante) ni en `workbench/ejemplos.php`.
- **Quién usa o cita `filter-bar` dentro del paquete:** ninguna vista. Tests: `tests/ComponentesDatosTest.php:68-74`
  (CSRF y `_method`; tiene que seguir verde sin tocarlo). Solo lo nombran `tests/CabeceraDeTablaTest.php:30` y `:221`,
  `tests/PanelFlotanteTest.php:35` y `:389`, `tests/GrupoDeCasillasTest.php:348`. Documentado en `README.md:186`.
- **Los formularios no se anidan:** `table-header.blade.php:23-25`. `filter-bar` es un `<form>` (`:26-34`), así que
  nada de lo que se meta en su ranura puede ser otro `<form>`, y un campo con `name` ahí dentro viaja en el envío.
- **Ya existe la lista de enlaces con «actual» y contador:** `tabs-ruta.blade.php:215-240` (`nav` > `ul[role=list]` >
  `a` con `aria-current="page"`, `badge` y `badgeLabel`). Su regla de «actual» incluye antepasados
  (`tabs-ruta.blade.php:80-125`): la clave `clientes` queda marcada estando en `clientes.grandes`. Un ítem con
  `'activo' => true|false` declarado se salta esa regla (`:72`, `:102`, `:112-113`).
- **Un `<style>` no puede ir dentro de un `<ul>`:** `record-list.blade.php:96-101`. El chip va dentro de una lista, así
  que su CSS lo emite el contenedor.
- **`<x-hefesto::input>`** deja pasar los atributos al `<input>` (`input.blade.php:112-125`), encadena el
  `aria-describedby` del consumidor (`:54-62`), toma el `id` que se le pase (`:29`) y solo emite `name` si lo recibe
  (`:115`). Reserva el id `{id}-error` para su propio error de servidor (`:44`).
- **Eventos del kit:** todos son `CustomEvent` con prefijo `hf-` y `detail` (`toast-host.blade.php:315`,
  `modal.blade.php:115-116`, `announcer.blade.php:114`).
- **Bancos que sirven de molde:** estático con Alpine horneado, `tests/DensidadDeTablaTest.php:661-763` y
  `fuenteDeAlpine()` en `tests/Helpers/FuentesEnDisco.php:53-74`; con Livewire real,
  `tests/navegador/carga-anunciada-livewire.{php,py}` y `tests/CargaAnunciadaTest.php:575-600`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Avisar al anfitrión con un `CustomEvent` es el mecanismo de eventos que ya trae el navegador (y que el kit ya usa con `hf-toast`); no hay clases, suscriptores propios ni jerarquías que escribir. Lo demás son componentes Blade anónimos de marcado.

## Decisiones de diseño (obligatorias para el constructor)

1. **El kit no guarda nada.** `saved-views` no escribe `localStorage`, `sessionStorage`, cookies ni base de datos, no
   hace peticiones y no es un `<form>`. Muestra las vistas que el servidor le pasa y emite `hf-view-save` y
   `hf-view-delete`; el anfitrión guarda (por ejemplo con `x-on:hf-view-save="$wire.guardarVista($event.detail.name)"`).
   El evento lleva solo el nombre o la clave: el kit no lee ni reenvía los filtros.
2. **Las vistas son enlaces.** Elegir una vista es navegar a su URL. La lista reutiliza `<x-hefesto::tabs-ruta>`; cada
   ítem se le pasa con `'activo'` declarado (igualdad exacta de clave), para no heredar la regla de antepasados.
3. **Cada chip es un control entero**, enlace (`href`) o botón (sin `href`, con el `wire:click` o `x-on:click` del
   anfitrión). Su nombre accesible sale de su contenido —«Quitar filtro Estado: Pagada»—, con «Quitar filtro» oculto a
   la vista; sin `aria-label`, para que el nombre contenga el texto visible (WCAG 2.5.3) y se pueda traducir.
4. **El foco no se pierde al quitar un chip con Livewire.** Si el chip que se activó desaparece del DOM, el foco pasa
   al chip que quedó en su lugar, o al control «Limpiar», o al grupo. Cuando desaparece el último chip el componente
   deja de emitirse y ya no puede hacerlo: ese caso es del anfitrión y se documenta.
5. **Props nuevas en inglés** (H-15) y ninguna con nombre de atributo HTML que el anfitrión necesite pasar
   (LECCIONES 2). Excepciones medidas: `label` (prop en medio paquete), `href` (como en `button`) e `id` (como en
   `modal` y `stat`). El valor del chip va en el slot, no en una prop `value`.
6. **Sobre etiquetas de componente se escribe `x-on:` y `x-bind:`**, nunca `@` ni `:` (Blade los interpreta).

## Tarea 1 — «Aplicar» es el botón del kit, y la barra sabe limpiar y mostrar sus chips

**Archivos:** `resources/views/components/filter-bar.blade.php`, `tests/FiltrosActivosTest.php` (nuevo).

**Contrato (aditivo; `action`, `method`, `submitLabel` y `actions` no cambian):**

| Prop / ranura | Tipo | Efecto |
|---|---|---|
| `clearUrl` | ?string, `null` | Con URL, después de «Aplicar» sale `<x-hefesto::button variant="ghost" :href="$clearUrl">` con el texto de `clearLabel`. Sin ella no sale nada. |
| `clearLabel` | string, `'Limpiar filtros'` | Texto de ese enlace. |
| ranura `chips` | opcional | Si viene con contenido, se emite al final del `<form>` dentro de `<div class="hf-fb__chips" style="flex:1 0 100%;…">` (el atributo `class` primero). Sin ranura, o vacía, ese `<div>` no existe. |

- «Aplicar» pasa a ser `<x-hefesto::button type="submit">{{ $submitLabel ?? 'Aplicar' }}</x-hefesto::button>`. En el
  fuente no queda ningún `<button>` con `style` propio.
- El `<form>`, el CSRF y `_method` quedan como están. El componente sigue sin bloque de estilos propio.

**Test (escribirlo primero, tal cual, en `tests/FiltrosActivosTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * H-10 y P1-3 de la auditoría del 2026-11-29: la barra de filtros tenía un botón
 * hecho a mano, sin «Limpiar» y sin decir qué estaba filtrado.
 *
 * Helpers con prefijo `fa`: Pest carga todos los archivos en el mismo proceso.
 * Todo mensaje va con expect(bool)->toBeTrue('mensaje').
 */

/** El HTML que rinde un Blade, sin los bloques <style> (cada render los repite). */
function faSinEstilo(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade, $datos));
}

/** El texto de un fragmento: sin etiquetas y con los espacios colapsados. */
function faTexto(string $html): string
{
    return trim((string) preg_replace('/\s+/u', ' ', html_entity_decode(strip_tags($html), ENT_QUOTES | ENT_HTML5)));
}

it('Aplicar es el botón del kit y el fuente ya no trae un botón hecho a mano', function () {
    $html = faSinEstilo('<x-hefesto::filter-bar>x</x-hefesto::filter-bar>');

    expect((bool) preg_match('/<button\b(?=[^>]*type="submit")(?=[^>]*class="[^"]*\bhf-btn hf-btn--primary\b)[^>]*>\s*Aplicar\s*<\/button>/', $html))
        ->toBeTrue('«Aplicar» no es un <x-hefesto::button type="submit">. HTML: '.$html);
    expect((bool) preg_match('/<button\b[^>]*style=/', fuenteDeLaVista('filter-bar')))
        ->toBeFalse('filter-bar sigue escribiendo un <button> con estilo propio.');

    $propio = faSinEstilo('<x-hefesto::filter-bar><x-slot:submitLabel>Buscar</x-slot:submitLabel>x</x-hefesto::filter-bar>');
    expect($propio)->toContain('Buscar')->not->toContain('Aplicar');
});

it('Limpiar aparece solo con clear-url y es un enlace real', function () {
    expect(faSinEstilo('<x-hefesto::filter-bar>x</x-hefesto::filter-bar>'))->not->toContain('Limpiar');

    $html = faSinEstilo('<x-hefesto::filter-bar clear-url="/facturas">x</x-hefesto::filter-bar>');
    expect((bool) preg_match('/<a\b(?=[^>]*href="\/facturas")(?=[^>]*class="[^"]*\bhf-btn hf-btn--ghost\b)[^>]*>\s*Limpiar filtros\s*<\/a>/', $html))
        ->toBeTrue('«Limpiar filtros» no es un enlace del kit a clear-url. HTML: '.$html);

    $propio = faSinEstilo('<x-hefesto::filter-bar clear-url="/facturas" clear-label="Borrar todo">x</x-hefesto::filter-bar>');
    expect($propio)->toContain('Borrar todo')->not->toContain('Limpiar filtros');
});

it('la ranura chips va dentro del formulario, en su propia línea, y sin ranura no deja rastro', function () {
    $html = faSinEstilo('<x-hefesto::filter-bar><x-slot:chips><span id="mis-chips">c</span></x-slot:chips>x</x-hefesto::filter-bar>');

    expect((bool) preg_match('/<div class="hf-fb__chips"[^>]*>\s*<span id="mis-chips">c<\/span>\s*<\/div>\s*<\/form>/', $html))
        ->toBeTrue('La ranura chips no sale al final del <form> dentro de .hf-fb__chips. HTML: '.$html);
    expect((bool) preg_match('/<div class="hf-fb__chips"[^>]*style="[^"]*flex:\s*1 0 100%/', $html))
        ->toBeTrue('La fila de chips no ocupa su propia línea.');

    expect(faSinEstilo('<x-hefesto::filter-bar>x</x-hefesto::filter-bar>'))->not->toContain('hf-fb__chips');
    expect(faSinEstilo('<x-hefesto::filter-bar><x-slot:chips>  </x-slot:chips>x</x-hefesto::filter-bar>'))->not->toContain('hf-fb__chips');
});

it('el formulario conserva método, CSRF y verbo suplantado', function () {
    $get = faSinEstilo('<x-hefesto::filter-bar clear-url="/f">x</x-hefesto::filter-bar>');
    expect($get)->toContain('method="get"')->not->toContain('_token');

    $put = faSinEstilo('<x-hefesto::filter-bar method="put">x</x-hefesto::filter-bar>');
    expect($put)->toContain('method="post"')->toContain('name="_token"')->toContain('name="_method" value="PUT"');
    expect(substr_count($put, '<form'))->toBe(1);
});
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-filtros-y-vistas 1 --rojo 'vendor/bin/pest tests/FiltrosActivosTest.php'`
- Verde: `bash $S/verificar.sh ui-filtros-y-vistas 1 'vendor/bin/pest tests/FiltrosActivosTest.php tests/ComponentesDatosTest.php tests/CabeceraDeTablaTest.php tests/FocoVisibleTest.php tests/TodosRendericanTest.php'`
  → todo en verde, 0 fallos.

**Criterios de aceptación:** los cuatro tests pasan; `ComponentesDatosTest` pasa sin editarlo; ninguna prop ni ranura
existente cambia.

**Commit:** `fix(filtros): la barra usa el botón del kit y gana Limpiar y la fila de chips`.

## Tarea 2 — Los filtros activos se ven como chips que se quitan de a uno

**Archivos:** `resources/views/components/filter-chips.blade.php` (nuevo),
`resources/views/components/filter-chip.blade.php` (nuevo), `tests/FiltrosActivosTest.php`.

**Uso:**

```blade
<x-hefesto::filter-chips clear-url="{{ route('facturas.index') }}">
    <x-hefesto::filter-chip label="Estado" href="{{ $urlSinEstado }}">Pagada</x-hefesto::filter-chip>
    <x-hefesto::filter-chip label="Desde" wire:click="quitarFiltro('desde')">01-11-2026</x-hefesto::filter-chip>
</x-hefesto::filter-chips>
```

**Contrato de `filter-chips` (el grupo):**

| Prop / ranura | Tipo | Efecto |
|---|---|---|
| `label` | string, `'Filtros activos'` | Nombre accesible del grupo. |
| `clearUrl` | ?string, `null` | Con URL emite `<a class="hf-fc__limpiar" href="…">` con el texto de `clearLabel`. |
| `clearLabel` | string, `'Limpiar filtros'` | Texto de ese enlace. |
| ranura `clear` | opcional | Reemplaza al enlace (para Livewire: un `<x-hefesto::button wire:click="…">`). Sin `clearUrl` y sin ranura no hay control de limpiar. |

- Emite `<div class="hf-fc" role="group" aria-label="{label}" tabindex="-1" x-data="…">` (el `x-data` va **al final** de la
  etiqueta: su código puede traer un `>` y los tests leen los demás atributos antes), adentro
  `<ul role="list" class="hf-fc__lista">` con el slot, y después el control de limpiar. Los atributos del anfitrión se
  fusionan en el `<div>`.
- **Sin chips no emite nada** (slot vacío o solo con comentarios de morph de Livewire, como
  `data-table.blade.php:127`). El bloque de estilos sí sale, fuera de esa condición, como en `record-list`.
- **Foco (Alpine, en el `x-data` del grupo):** al activarse un chip dentro del grupo se recuerda su posición; si en la
  siguiente mutación de la lista ese nodo ya no está y el foco quedó en `<body>` o en un nodo fuera del documento, el
  foco pasa al chip que ocupa esa posición, si no al último chip, si no al control de limpiar, si no al grupo. Solo
  actúa tras una activación dentro del grupo: una mutación ajena (un `wire:poll`) nunca mueve el foco. Sin plugins de
  Alpine que no viajen con Livewire (DESIGN §10).
- **CSS, en el bloque de una sola emisión del grupo** (con `Nonce::attr()`): chip con `min-height:24px`, borde
  `1px solid var(--hf-border)`, fondo `var(--hf-surface-2)`, texto `var(--hf-text)`; `:focus-visible` con
  `outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px`; todo `:hover` dentro de
  `@media (hover: hover)`; `@media (pointer: coarse)` sube chip y enlace de limpiar a `min-height:44px`; la transición
  usa `var(--hf-dur)` y lleva su guardia `@media (prefers-reduced-motion: reduce) { .hf-fc__chip { transition:none !important; } }`;
  los chips envuelven (`flex-wrap:wrap`) y un valor largo se parte (`overflow-wrap:anywhere`). Ningún color literal
  salvo el `#767676` del foco. Ninguna regla sobre `[aria-disabled]` (LECCIONES 4).

**Contrato de `filter-chip` (cada filtro):**

| Prop | Tipo | Efecto |
|---|---|---|
| `label` | ?string, `null` | Nombre del campo («Estado»). Con texto, el chip dice «Estado: valor»; sin él, solo el valor. |
| `href` | ?string, `null` | Con URL el chip es `<a href>`. Sin ella es `<button type="button">` y recibe los atributos del anfitrión (`wire:click`, `x-on:click`). |
| `removeLabel` | string, `'Quitar filtro'` | Texto oculto a la vista que abre el nombre del control. |

- El valor es el slot (texto del anfitrión, ya escapado por él).
- Emite `<li class="hf-fc__item">` y adentro el control con clase `hf-fc__chip`, cuyo contenido es, en este orden:
  `<span class="hf-fc__sr">{removeLabel} </span>`, `<span class="hf-fc__campo">{label}:</span>` si hay `label`,
  `<span class="hf-fc__valor">` con el slot, y `<span class="hf-fc__x" aria-hidden="true">×</span>`. El texto del
  control, sin el `×`, se lee exactamente «Quitar filtro Estado: Pagada». Sin `aria-label`.
- Sin bloque de estilos (va dentro de un `<ul>`).

**Test (agregar a `tests/FiltrosActivosTest.php`, escribirlo primero):**

```php
/** El grupo con dos chips: uno enlace y uno botón de Livewire. */
function faChips(string $atributos = '', ?string $chips = null): string
{
    return faSinEstilo(
        '<x-hefesto::filter-chips '.$atributos.'>'.($chips ?? (
            '<x-hefesto::filter-chip label="Estado" href="/facturas?desde=2026-11-01">Pagada</x-hefesto::filter-chip>'
            .'<x-hefesto::filter-chip label="Desde" wire:click="quitarFiltro(\'desde\')">01-11-2026</x-hefesto::filter-chip>'
        )).'</x-hefesto::filter-chips>'
    );
}

/** Los controles de chip de un HTML, cada uno con su etiqueta completa. */
function faControles(string $html): array
{
    preg_match_all('#<(a|button)\b[^>]*class="[^"]*\bhf-fc__chip\b[^"]*"[^>]*>.*?</\1>#s', $html, $m);

    return $m[0];
}

/** El nombre que un lector toma del contenido del control: sin lo que va aria-hidden. */
function faNombre(string $control): string
{
    return faTexto((string) preg_replace('#<span\b[^>]*aria-hidden="true"[^>]*>.*?</span>#s', '', $control));
}

/** El CSS de un componente en sus <style>, sin comentarios de Blade ni de CSS. */
function faCss(string $componente): string
{
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista($componente));
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $fuente, $m);

    return (string) preg_replace('#/\*.*?\*/#s', '', implode("\n", $m[1]));
}

it('cada chip es un enlace o un botón real y su nombre dice qué quita', function () {
    $controles = faControles(faChips());

    expect($controles)->toHaveCount(2);

    expect(str_starts_with($controles[0], '<a'))->toBeTrue('El chip con href no es un enlace.');
    expect($controles[0])->toContain('href="/facturas?desde=2026-11-01"')->not->toContain('aria-label');
    expect(faNombre($controles[0]))->toBe('Quitar filtro Estado: Pagada');

    expect(str_starts_with($controles[1], '<button'))->toBeTrue('El chip sin href no es un botón.');
    expect((bool) preg_match('/^<button\b[^>]*type="button"/', $controles[1]))->toBeTrue('El botón del chip puede enviar el formulario de filtros.');
    expect($controles[1])->toContain('wire:click="quitarFiltro(')->not->toContain('aria-label')->not->toContain('href=');
    expect(faNombre($controles[1]))->toBe('Quitar filtro Desde: 01-11-2026');

    foreach ($controles as $control) {
        expect((bool) preg_match('#<span\b[^>]*aria-hidden="true"[^>]*>\s*×\s*</span>#u', $control))
            ->toBeTrue('La × no está, o no va oculta al lector.');
    }
});

it('un chip sin rótulo se nombra con su valor, y el texto de quitar se puede cambiar', function () {
    $solo = faControles(faChips('', '<x-hefesto::filter-chip href="/x">Vencidas</x-hefesto::filter-chip>'));
    expect(faNombre($solo[0] ?? ''))->toBe('Quitar filtro Vencidas');

    $otro = faControles(faChips('', '<x-hefesto::filter-chip label="Estado" href="/x" remove-label="Sacar">Pagada</x-hefesto::filter-chip>'));
    expect(faNombre($otro[0] ?? ''))->toBe('Sacar Estado: Pagada');
});

it('el rótulo del chip se escapa', function () {
    $html = faSinEstilo(
        '<x-hefesto::filter-chips><x-hefesto::filter-chip :label="$l" href="/x">v</x-hefesto::filter-chip></x-hefesto::filter-chips>',
        ['l' => '<img src=x onerror=alert(1)>']
    );

    expect($html)->toContain('&lt;img')->not->toContain('<img');
});

it('el grupo tiene nombre, la lista es una lista y Limpiar es un control real', function () {
    $html = faChips('clear-url="/facturas"');

    expect((bool) preg_match('/<div\b(?=[^>]*class="[^"]*\bhf-fc\b)(?=[^>]*role="group")(?=[^>]*aria-label="Filtros activos")(?=[^>]*tabindex="-1")(?=[^>]*x-data=)[^>]*>/', $html))
        ->toBeTrue('El grupo no declara rol, nombre, tabindex o x-data. HTML: '.$html);
    expect((bool) preg_match('/<ul\b(?=[^>]*role="list")(?=[^>]*class="[^"]*\bhf-fc__lista\b)[^>]*>/', $html))->toBeTrue('La lista no es ul[role=list].');
    expect(substr_count($html, '<li'))->toBe(2);
    expect((bool) preg_match('/<a\b(?=[^>]*href="\/facturas")(?=[^>]*class="[^"]*\bhf-fc__limpiar\b)[^>]*>\s*Limpiar filtros\s*<\/a>/', $html))
        ->toBeTrue('«Limpiar filtros» no es un enlace a clear-url.');

    expect(faChips())->not->toContain('Limpiar');
    expect(faChips('label="Filtros de facturas"'))->toContain('aria-label="Filtros de facturas"');

    $conRanura = faSinEstilo(
        '<x-hefesto::filter-chips><x-hefesto::filter-chip href="/x">Vencidas</x-hefesto::filter-chip>'
        .'<x-slot:clear><button type="button" id="limpiar-propio">Limpiar todo</button></x-slot:clear></x-hefesto::filter-chips>'
    );
    expect($conRanura)->toContain('id="limpiar-propio"')->not->toContain('hf-fc__limpiar');
});

it('sin chips el grupo no emite nada', function () {
    expect(trim(faChips('clear-url="/facturas"', '')))->toBe('');
    expect(trim(faChips('', '<!--[if BLOCK]><![endif]--><!--[if ENDBLOCK]><![endif]-->')))->toBe('');
});

it('el CSS del chip vive en el grupo y cumple foco, tamaño, hover y movimiento', function () {
    expect(fuenteDeLaVista('filter-chip'))->not->toBe('');
    expect(str_contains(fuenteDeLaVista('filter-chip'), '<style'))->toBeFalse('El chip va dentro de un <ul>: no puede emitir <style>.');

    $css = faCss('filter-chips');

    expect((bool) preg_match('/\.hf-fc__chip\s*\{[^}]*min-height:\s*24px/', $css))->toBeTrue('El chip no garantiza 24 px de alto.');
    expect((bool) preg_match('/\.hf-fc__chip\s*\{[^}]*border:\s*1px solid var\(--hf-border\)/', $css))->toBeTrue('El chip no tiene borde (colores forzados).');
    expect((bool) preg_match('/\.hf-fc__chip:focus-visible[^{]*\{[^}]*outline:\s*3px solid var\(--hf-focus, var\(--hf-accent, #767676\)\)/', $css))
        ->toBeTrue('El foco del chip no es el outline del contrato (DESIGN §5).');
    expect((bool) preg_match('/@media\s*\(pointer:\s*coarse\)\s*\{(?:[^{}]*\{[^{}]*\})*?[^{}]*\.hf-fc__chip[^{}]*\{[^{}]*min-height:\s*44px/', $css))
        ->toBeTrue('El chip no llega a 44 px con puntero grueso.');
    expect((bool) preg_match('/prefers-reduced-motion:\s*reduce\s*\)\s*\{[^}]*\.hf-fc__chip[^}]*transition:\s*none/s', $css))
        ->toBeTrue('El chip no apaga su transición con movimiento reducido.');
    expect((bool) preg_match('/\.hf-fc__sr\s*\{[^}]*clip-path:\s*inset\(50%\)/', $css))->toBeTrue('«Quitar filtro» no se oculta con la técnica del kit.');
    expect($css)->not->toContain('[aria-disabled');

    $sinHover = $css;
    while (preg_match('/@media[^{]*\(\s*hover:\s*hover\s*\)[^{]*\{/', $sinHover, $m, PREG_OFFSET_CAPTURE)) {
        $i = $m[0][1] + strlen($m[0][0]);
        $nivel = 1;
        while ($i < strlen($sinHover) && $nivel > 0) {
            $nivel += $sinHover[$i] === '{' ? 1 : ($sinHover[$i] === '}' ? -1 : 0);
            $i++;
        }
        $sinHover = substr($sinHover, 0, $m[0][1]).substr($sinHover, $i);
    }
    expect($css)->toContain(':hover');
    expect($sinHover)->not->toContain(':hover');

    $literales = array_values(array_filter(
        preg_match_all('/#[0-9a-fA-F]{3,8}\b/', $css, $m) ? $m[0] : [],
        fn (string $hex) => strtolower($hex) !== '#767676',
    ));
    expect($literales)->toBe([]);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-filtros-y-vistas 2 --rojo 'vendor/bin/pest tests/FiltrosActivosTest.php'`
- Verde: `bash $S/verificar.sh ui-filtros-y-vistas 2 'vendor/bin/pest tests/FiltrosActivosTest.php tests/TodosRendericanTest.php tests/FocoVisibleTest.php tests/NonceCspEnLineaTest.php tests/TemaFilamentTest.php tests/ImpresionGanaAlTemaTest.php tests/BordeDeSuperficieTest.php tests/PlantillasCompilanTest.php'`
  → todo verde.

**Criterios de aceptación:** los tests pasan; los candados que recorren todos los componentes siguen verdes; el chip no
emite `<style>`.

**Commit:** `feat(filtros): chips de filtros activos que se quitan de a uno, con Limpiar`.

## Tarea 3 — Vistas guardadas: el kit las muestra y avisa; el servidor guarda

**Archivos:** `resources/views/components/saved-views.blade.php` (nuevo), `tests/VistasGuardadasTest.php` (nuevo).

**Uso:**

```blade
<x-hefesto::saved-views
    id="vistas-facturas" :views="$vistas" :current="$vistaActual"
    x-on:hf-view-save="$wire.guardarVista($event.detail.name)"
    x-on:hf-view-delete="$wire.eliminarVista($event.detail.key)" />
```

**Contrato:**

| Prop | Tipo | Efecto |
|---|---|---|
| `views` | array, `[]` | Vistas ya resueltas por el servidor. Cada una: `key` (string), `label` (texto), `href` (URL de la lista con esa vista aplicada), `count` (?int), `countLabel` (?string, «facturas»), `own` (bool: la creó el usuario y la puede eliminar). Una vista sin `label` o sin `href` se descarta. |
| `current` | ?string, `null` | `key` de la vista que se está mirando. Igualdad exacta. |
| `id` | string, `'hf-vistas'` | Id del componente y semilla de los ids internos. Dos en la misma página necesitan ids distintos (DESIGN §10: sin `uniqid()`). |
| `label` | string, `'Vistas guardadas'` | Nombre accesible del `<nav>` de vistas. |
| `saveable` | bool, `true` | Muestra «Guardar vista». |
| `maxLength` | int, `60` | Tope del nombre (`maxlength` del campo). |
| `saveLabel`, `nameLabel`, `confirmLabel`, `cancelLabel`, `deleteLabel`, `emptyNameError` | string | `'Guardar vista'`, `'Nombre de la vista'`, `'Guardar'`, `'Cancelar'`, `'Eliminar vista'`, `'Escribe un nombre para la vista.'` |

- Raíz: `<div id="{id}" class="hf-sv" x-data="…">`, con los atributos del anfitrión fusionados (ahí escucha los eventos).
- **Lista:** si hay vistas, `<x-hefesto::tabs-ruta class="hf-sv__vistas">` con `label`, y los ítems convertidos
  (`label`→`etiqueta`, `href`, `key`→`clave`, `count`→`badge`, `countLabel`→`badgeLabel`) y
  `'activo' => (string) $key === (string) $current` declarado en **todos**. Sin `navegar`.
- **Guardar** (solo con `saveable`): `<x-hefesto::button variant="ghost" size="sm">` con `aria-expanded` (falso al
  servir, enlazado con `x-bind:`), `aria-controls="{id}-guardar"` y `x-ref`. Abre el panel
  `<div id="{id}-guardar" role="group" aria-label="{saveLabel}" x-show="…" style="display:none;">` (el `x-show`
  del panel y el del aviso son una variable simple, sin el carácter `>`), que contiene:
  `<x-hefesto::input id="{id}-nombre" :label="$nameLabel" maxlength="{maxLength}" autocomplete="off">` **sin `name`**
  (dentro de `filter-bar` viajaría en la URL), el aviso `<p id="{id}-nombre-aviso" role="alert" x-show="…" style="display:none;">`
  con `emptyNameError`, y dos `<x-hefesto::button size="sm">`: confirmar y cancelar (`variant="ghost"`).
  El campo lleva `x-bind:aria-invalid` y `x-bind:aria-describedby` apuntando al aviso **solo mientras el aviso se
  muestra**. El panel no es un `<form>`.
- **Comportamiento (Alpine):** abrir lleva el foco al campo. Enter en el campo o clic en confirmar: si el nombre
  recortado está vacío, muestra el aviso, marca el campo inválido, deja el foco en el campo y **no emite**; si no,
  emite `hf-view-save` con `detail: { name }` (recortado), cierra, vacía el campo y devuelve el foco al botón
  «Guardar vista». Enter se cancela siempre (`preventDefault`): no puede enviar el formulario que lo contenga.
  Escape o «Cancelar» cierran y devuelven el foco al botón; Escape solo detiene la propagación si el panel estaba
  abierto (criterio de `data-table.blade.php:146-149`).
- **Eliminar:** solo si la vista actual es `own`. `<x-hefesto::button variant="ghost" size="sm">` con el texto
  `{deleteLabel} «{label de la vista}»` y `data-hf-view-key="{key}"`; al activarse emite `hf-view-delete` con
  `detail: { key }` leído de `$el.dataset.hfViewKey`. La clave **nunca** se interpola dentro de una expresión de
  Alpine. El kit no confirma ni borra: lo hace el anfitrión (modal `alertdialog` o «Deshacer»).
- Los eventos burbujean desde dentro de la raíz. Nombres con el prefijo `hf-` del kit.
- **Lo que el fuente no puede contener** (fuera de comentarios de Blade y de `/* */`; tampoco en comentarios `//`):
  `localStorage`, `sessionStorage`, `indexedDB`, `document.cookie`, `fetch(`, `XMLHttpRequest`, `sendBeacon`,
  `$wire`, ninguna directiva `wire:`, ningún `<form` y ningún atributo `name=`.
- Sin vistas y con `saveable` apagado no emite nada. Sin vistas y con `saveable`, solo el control de guardar.
- CSS mínimo en su bloque de una sola emisión (disposición con `flex-wrap`, aviso con `color:var(--hf-danger-fg)`);
  los controles son componentes del kit y traen su foco y su tamaño. Ningún color literal.

**Seguridad (va al README en la Tarea 4):** el nombre lo escribe el usuario y la clave la puede falsificar cualquiera
desde la consola. El anfitrión valida el nombre (largo, contenido), guarda y elimina **solo vistas del usuario
autenticado** (si no, es un IDOR), limita la frecuencia, y arma los `href` de las vistas en el servidor con claves de
filtro conocidas, nunca con una URL que venga del cliente.

**Test (escribirlo primero, tal cual, en `tests/VistasGuardadasTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * P1-3 de la auditoría del 2026-11-29: no había «vistas guardadas» (Pendientes,
 * Vencidas, Mis clientes grandes). El kit las MUESTRA y AVISA con eventos; no
 * guarda nada: ni en el navegador ni en el servidor.
 *
 * Helpers con prefijo `vg`. Todo mensaje va con expect(bool)->toBeTrue('mensaje').
 */

/** Dos vistas fijas del sistema y una creada por el usuario. */
function vgVistas(): array
{
    return [
        ['key' => 'pendientes', 'label' => 'Pendientes', 'href' => '/facturas?vista=pendientes', 'count' => 12, 'countLabel' => 'facturas'],
        ['key' => 'vencidas', 'label' => 'Vencidas', 'href' => '/facturas?vista=vencidas'],
        ['key' => 'v-7', 'label' => 'Mis clientes grandes', 'href' => '/facturas?vista=v-7', 'own' => true],
    ];
}

/** El componente rendido, sin sus bloques <style>. */
function vgHtml(?string $actual = 'v-7', string $atributos = '', ?array $vistas = null): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render(
        '<x-hefesto::saved-views id="vistas" :current="$actual" :views="$vistas" '.$atributos.' />',
        ['actual' => $actual, 'vistas' => $vistas ?? vgVistas()]
    ));
}

/** El texto de un HTML: sin etiquetas y con los espacios colapsados. */
function vgTexto(string $html): string
{
    return trim((string) preg_replace('/\s+/u', ' ', html_entity_decode(strip_tags($html), ENT_QUOTES | ENT_HTML5)));
}

/** El fuente del componente sin comentarios de Blade ni de bloque. */
function vgFuente(): string
{
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista('saved-views'));

    return (string) preg_replace('#/\*.*?\*/#s', '', $fuente);
}

it('las vistas son enlaces reales y solo la actual lleva aria-current', function () {
    $html = vgHtml();

    expect((bool) preg_match('/<nav\b[^>]*aria-label="Vistas guardadas"/', $html))->toBeTrue('Las vistas no están en un <nav> con nombre.');
    expect((bool) preg_match('/<a\b(?=[^>]*href="\/facturas\?vista=pendientes")[^>]*>/', $html))->toBeTrue('«Pendientes» no es un enlace.');
    expect((bool) preg_match('/<a\b(?=[^>]*href="\/facturas\?vista=v-7")(?=[^>]*aria-current="page")[^>]*>/', $html))
        ->toBeTrue('La vista actual no lleva aria-current.');
    expect(substr_count($html, 'aria-current="page"'))->toBe(1);
    expect($html)->toContain('12 facturas');

    expect(substr_count(vgHtml(null), 'aria-current'))->toBe(0);
});

it('la vista actual es la de clave IGUAL, no la que sea antepasada', function () {
    $vistas = [
        ['key' => 'clientes', 'label' => 'Clientes', 'href' => '/f?vista=clientes'],
        ['key' => 'otra', 'label' => 'Otra', 'href' => '/f?vista=otra'],
    ];

    expect(substr_count(vgHtml('clientes.grandes', '', $vistas), 'aria-current'))->toBe(0);
    expect(substr_count(vgHtml('clientes', '', $vistas), 'aria-current="page"'))->toBe(1);
});

it('el kit no guarda nada: ni almacenamiento del navegador, ni red, ni formulario, ni Livewire', function () {
    $fuente = vgFuente();

    expect($fuente)->not->toBe('');

    foreach (['localStorage', 'sessionStorage', 'indexedDB', 'document.cookie', 'fetch(', 'XMLHttpRequest', 'sendBeacon', '$wire', 'wire:', '<form'] as $prohibido) {
        expect(str_contains($fuente, $prohibido))->toBeFalse("saved-views contiene «{$prohibido}»: el kit no persiste ni envía nada.");
    }

    expect((bool) preg_match('/\sname=/', $fuente))->toBeFalse('saved-views emite un atributo name: dentro de filter-bar viajaría en la URL.');

    $html = vgHtml();
    expect((bool) preg_match('/<input\b[^>]*\sname=/', $html))->toBeFalse('El campo del nombre lleva name.');
    expect($html)->not->toContain('<form')->not->toContain('wire:');
});

it('guardar y eliminar avisan con eventos, y la clave nunca entra en una expresión de Alpine', function () {
    $html = vgHtml();

    expect($html)->toContain('hf-view-save')->toContain('hf-view-delete');
    expect(vgTexto($html))->toContain('Eliminar vista «Mis clientes grandes»');
    expect((bool) preg_match('/<button\b[^>]*data-hf-view-key="v-7"/', $html))->toBeTrue('La clave no viaja en data-hf-view-key.');

    expect(vgHtml('pendientes'))->not->toContain('Eliminar vista')->not->toContain('data-hf-view-key');

    $rara = [['key' => "x');alert(1);//", 'label' => 'Rara', 'href' => '/f', 'own' => true]];
    $html = vgHtml("x');alert(1);//", '', $rara);

    expect($html)->toContain('data-hf-view-key="x&#039;);alert(1);//"');

    preg_match_all('/\s(?:x-[a-z]+(?::[a-zA-Z.:-]+)?|@[a-zA-Z.:-]+|:[a-zA-Z-]+)="([^"]*)"/', $html, $alpine);
    expect($alpine[1])->not->toBe([]);

    foreach ($alpine[1] as $expresion) {
        expect(str_contains($expresion, 'alert(1)'))->toBeFalse('La clave de la vista quedó dentro de una expresión de Alpine: '.$expresion);
    }
});

it('el campo del nombre tiene etiqueta, tope, aviso en texto y no tiene name', function () {
    $html = vgHtml();

    expect((bool) preg_match('/<button\b(?=[^>]*aria-controls="vistas-guardar")(?=[^>]*aria-expanded="false")[^>]*>/', $html))
        ->toBeTrue('«Guardar vista» no declara aria-controls y aria-expanded.');
    expect(vgTexto($html))->toContain('Guardar vista');
    expect((bool) preg_match('/<div\b(?=[^>]*id="vistas-guardar")(?=[^>]*role="group")(?=[^>]*x-show=)(?=[^>]*display:\s*none)[^>]*>/', $html))
        ->toBeTrue('El panel de guardar no nace oculto o no es un grupo.');
    expect((bool) preg_match('/<label\b[^>]*for="vistas-nombre"[^>]*>\s*Nombre de la vista/', $html))->toBeTrue('El campo no tiene etiqueta visible.');
    expect((bool) preg_match('/<input\b(?=[^>]*id="vistas-nombre")(?=[^>]*maxlength="60")(?=[^>]*x-bind:aria-invalid=)(?=[^>]*x-bind:aria-describedby=)[^>]*>/', $html))
        ->toBeTrue('El campo no trae id, tope o los enlaces de estado inválido.');
    expect((bool) preg_match('/<p\b(?=[^>]*id="vistas-nombre-aviso")(?=[^>]*role="alert")(?=[^>]*display:\s*none)[^>]*>\s*Escribe un nombre para la vista\.\s*<\/p>/', $html))
        ->toBeTrue('El aviso de nombre vacío no está como texto, o no nace oculto.');

    expect((bool) preg_match('/<input\b[^>]*maxlength="40"/', vgHtml('v-7', ':max-length="40"')))->toBeTrue('max-length no llega al campo.');
});

it('saveable apagado quita el control, y sin vistas ni control no emite nada', function () {
    $sinGuardar = vgHtml('v-7', ':saveable="false"');
    expect($sinGuardar)->toContain('<nav')->not->toContain('<input')->not->toContain('vistas-guardar');
    expect(vgTexto($sinGuardar))->not->toContain('Guardar vista');

    expect(trim(vgHtml(null, ':saveable="false"', [])))->toBe('');

    $soloGuardar = vgHtml(null, '', []);
    expect($soloGuardar)->not->toContain('<nav');
    expect(vgTexto($soloGuardar))->toContain('Guardar vista');
});

it('una vista sin rótulo o sin URL se descarta, y el rótulo se escapa', function () {
    $vistas = [
        ['key' => 'a', 'label' => '', 'href' => '/f?vista=a'],
        ['key' => 'b', 'label' => 'Sin URL'],
        ['key' => 'c', 'label' => '<img src=x onerror=alert(1)>', 'href' => '/f?vista=c'],
    ];
    $html = vgHtml(null, '', $vistas);

    expect(preg_match_all('/<a\b/', $html))->toBe(1);
    expect($html)->toContain('&lt;img')->not->toContain('<img');
});

it('saved-views no escribe colores literales', function () {
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', vgFuente(), $m);
    $css = implode("\n", $m[1]);

    $literales = array_values(array_filter(
        preg_match_all('/#[0-9a-fA-F]{3,8}\b/', $css, $h) ? $h[0] : [],
        fn (string $hex) => strtolower($hex) !== '#767676',
    ));
    expect($literales)->toBe([]);
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-filtros-y-vistas 3 --rojo 'vendor/bin/pest tests/VistasGuardadasTest.php'`
- Verde: `bash $S/verificar.sh ui-filtros-y-vistas 3 'vendor/bin/pest tests/VistasGuardadasTest.php tests/SolapasDeRutaTest.php tests/TodosRendericanTest.php tests/FocoVisibleTest.php tests/NonceCspEnLineaTest.php tests/TemaFilamentTest.php tests/CamposConErrorTest.php tests/PlantillasCompilanTest.php'`
  → todo verde.

**Criterios de aceptación:** los ocho tests pasan; `tabs-ruta` e `input` no se editan; el componente rinde sin
Livewire instalado.

**Commit:** `feat(vistas): vistas guardadas que avisan con eventos y no guardan nada`.

## Tarea 4 — Medido en el navegador: nombres reales, foco que no se pierde y nada guardado

**Archivos:** `tests/FiltrosYVistasNavegadorTest.php` (nuevo), `tests/navegador/filtros-y-vistas.py` (nuevo),
`tests/navegador/filtros-y-vistas-livewire.php` y `.py` (nuevos), `tests/GeneraVitrinaTest.php` (entradas
`filter-bar`, `filter-chips`, `filter-chip`, `saved-views`), `workbench/ejemplos.php` (las mismas claves),
`README.md` (fila de `filter-bar` en `:186`, tres filas nuevas, la nota de seguridad, y el conteo de componentes de
`:4`, que suma 3), `CHANGELOG.md`, `docs/PENDIENTE.md`.

Seguir los moldes del diagnóstico, sin inventar otro. El test se salta con `markTestSkipped` si no existe
`.venv-a11y/bin/python`, y el de Livewire además si no existe la clase `Livewire\Livewire`.

**Test (escribirlo primero, tal cual, en `tests/FiltrosYVistasNavegadorTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;
use Livewire\Livewire;

/*
 * Lo que un test de Blade no puede ver de los chips y las vistas guardadas: el
 * nombre accesible que de verdad calcula el navegador, el foco después de quitar
 * un chip, que guardar una vista emite un evento y no escribe nada en el
 * navegador. Banco estático en build/filtros-y-vistas/ (ignorado por git) y
 * banco con Livewire real servido por `php -S`.
 */

it('genera el banco de navegador en build/filtros-y-vistas/', function () {
    $dir = __DIR__.'/../build/filtros-y-vistas';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $vistas = [
        ['key' => 'pendientes', 'label' => 'Pendientes', 'href' => '#vista-pendientes', 'count' => 12, 'countLabel' => 'facturas'],
        ['key' => 'vencidas', 'label' => 'Vencidas', 'href' => '#vista-vencidas'],
        ['key' => 'v-7', 'label' => 'Mis clientes grandes', 'href' => '#vista-v-7', 'own' => true],
    ];

    $chipBoton = fn (string $rotulo, string $valor): string => '<x-hefesto::filter-chip label="'.$rotulo.'" '
        .'x-on:click="$el.closest(\'li\').remove()">'.$valor.'</x-hefesto::filter-chip>';

    $cuerpo = Blade::render(
        '<section data-caso="barra"><h2>barra</h2>'
        .'<x-hefesto::filter-bar action="#" clear-url="#sin-filtros">'
        .'<x-hefesto::input name="q" label="Buscar" />'
        .'<x-slot:chips><x-hefesto::filter-chips clear-url="#sin-filtros">'
        .'<x-hefesto::filter-chip label="Estado" href="#sin-estado">Pagada</x-hefesto::filter-chip>'
        .'<x-hefesto::filter-chip label="Cliente" href="#sin-cliente">Comercial Los Aromos Limitada y Compañía</x-hefesto::filter-chip>'
        .'<x-hefesto::filter-chip href="#sin-vencidas">Vencidas</x-hefesto::filter-chip>'
        .'</x-hefesto::filter-chips></x-slot:chips>'
        .'</x-hefesto::filter-bar></section>'
        .'<section data-caso="botones"><h2>botones</h2>'
        .'<x-hefesto::filter-chips label="Filtros de prueba">'
        .$chipBoton('Desde', '01-11-2026').$chipBoton('Hasta', '30-11-2026').$chipBoton('Sucursal', 'Rancagua')
        .'<x-slot:clear><button type="button" id="limpiar-prueba">Limpiar filtros</button></x-slot:clear>'
        .'</x-hefesto::filter-chips></section>'
        .'<section data-caso="vistas"><h2>vistas</h2>'
        .'<x-hefesto::saved-views id="vistas" current="v-7" :views="$vistas" /></section>'
        .'<section data-caso="vistas-fijas"><h2>vistas-fijas</h2>'
        .'<x-hefesto::saved-views id="fijas" current="pendientes" :views="$vistas" :saveable="false" /></section>',
        ['vistas' => $vistas],
    );

    $alpine = fuenteDeAlpine();

    expect($alpine)->not->toBeNull(
        'Sin Alpine el banco no sirve: ni el panel de guardar ni el foco de los chips se pueden medir. '
        .'Falta node_modules/alpinejs (npm install).'
    );

    /* El banco anota los eventos que el kit emite: es lo único que «recibe» el anfitrión. */
    $oyente = 'window.hfEventos=[];["hf-view-save","hf-view-delete"].forEach(function(n){'
        .'window.addEventListener(n,function(e){window.hfEventos.push({tipo:n,detalle:e.detail});});});';

    $armazon = 'body{margin:0;padding:16px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}'
        .'h2{font-size:12px;font-weight:700;margin:16px 0 6px;color:var(--hf-muted)}'
        .'#limpiar-prueba{color:var(--hf-text);background:none;border:0;font:inherit;text-decoration:underline}';

    $paginas = [
        'claro' => ['light', cssHefestoUi(), false],
        'oscuro' => ['dark', cssHefestoUi(), false],
        'panel-claro' => ['light', cssHefestoUiFilament(), true],
        'panel-oscuro' => ['dark', cssHefestoUiFilament(), true],
    ];

    foreach ($paginas as $nombre => [$tema, $css, $panel]) {
        $hoja = $panel ? 'hefesto-ui-filament.css' : 'hefesto-ui.css';

        $contenido = $panel
            ? '<body class="fi-body"><div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'.$cuerpo.'</main></div>'
            : '<body><main id="hf-contenido" tabindex="-1">'.$cuerpo.'</main>';

        $pagina = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($tema === 'dark' ? ' class="dark"' : '')
            .' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco filtros y vistas — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .$contenido.'<script>'.$oyente.'</script><script>'.$alpine.'</script></body></html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);
    }

    foreach (array_keys($paginas) as $nombre) {
        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
    }
});

/** El Python del entorno de la reja (`npm run a11y:instalar`), o null si no está. */
function pythonDeLaRejaFiltros(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('en Chromium y Firefox: los chips se nombran solos, el foco no se pierde al quitar uno y guardar una vista solo emite un evento', function () {
    $python = pythonDeLaRejaFiltros();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la verificación se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg((string) $python).' '.escapeshellarg(__DIR__.'/navegador/filtros-y-vistas.py').' '
        .escapeshellarg(__DIR__.'/../build/filtros-y-vistas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador de filtros y vistas falló:\n".$salida);
    expect(str_contains($salida, 'Quitar filtro Estado: Pagada'))->toBeTrue("El guion no reportó el nombre accesible de los chips:\n".$salida);

    foreach (['claro-escritorio.png', 'claro-telefono.png', 'oscuro-escritorio.png', 'oscuro-telefono.png'] as $captura) {
        expect(is_file(__DIR__.'/../build/filtros-y-vistas/capturas/'.$captura))->toBeTrue('Falta la captura '.$captura.'.');
    }
});

it('con Livewire real: quitar un chip no deja el foco en el body y la vista la guarda el servidor', function () {
    $python = pythonDeLaRejaFiltros();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: el banco con Livewire real se salta, no se da por hecho.');
    }

    if (! class_exists(Livewire::class)) {
        $this->markTestSkipped('Sin livewire/livewire en vendor (llega con filament/filament) no hay banco con Livewire real.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        'PHP_BINARY='.escapeshellarg(PHP_BINARY).' '
        .escapeshellarg((string) $python).' '.escapeshellarg(__DIR__.'/navegador/filtros-y-vistas-livewire.py').' 2>&1',
        $lineas,
        $codigo,
    );

    expect($codigo)->toBe(0, "El banco con Livewire real falló:\n".implode("\n", $lineas));
});

it('la reja de accesibilidad pasa sobre el banco de filtros y vistas en los dos temas', function () {
    $python = pythonDeLaRejaFiltros();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la reja se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        'cd '.escapeshellarg(dirname(__DIR__)).' && '.escapeshellarg((string) $python).' '
        .escapeshellarg(__DIR__.'/../scripts/a11y-check.py').' '
        .escapeshellarg(__DIR__.'/../build/filtros-y-vistas/claro.html').' '
        .escapeshellarg(__DIR__.'/../build/filtros-y-vistas/panel-claro.html').' 2>&1',
        $lineas,
        $codigo,
    );

    expect($codigo)->toBe(0, "La reja de accesibilidad falla sobre filtros y vistas:\n".implode("\n", array_slice($lineas, -40)));
});
```

**`tests/navegador/filtros-y-vistas.py` mide, en Chromium y Firefox, en las cuatro páginas, a 1440×900, 390×780 y
320×780, con `reduced_motion` en `reduce` y `no-preference`:**

1. **Nombre accesible real (solo Chromium, sesión CDP con `Accessibility.getFullAXTree`).** En `barra` hay un nodo
   `group` «Filtros activos» con tres `link` de nombres exactos `Quitar filtro Estado: Pagada`,
   `Quitar filtro Cliente: Comercial Los Aromos Limitada y Compañía` y `Quitar filtro Vencidas`, y un `link`
   `Limpiar filtros`; en `botones`, tres `button` (`Quitar filtro Desde: 01-11-2026`…). El guion imprime esos nombres.
   No usar `aria_snapshot()`: lo calcula Playwright, no el navegador. En Firefox se compara el texto del control.
2. **Barra.** «Aplicar» es `.hf-btn`, mide ≥ 24×24, y con foco de teclado su `outline` computa 3 px sólido con ≥ 3:1
   contra el fondo. «Limpiar filtros» es un `<a>` con `href`. No se hace clic en «Aplicar» (saldría de la página).
3. **Chips.** Texto ≥ 4,5:1 contra el fondo del chip en reposo; en Chromium, con `hover()` real, también. Cada chip
   mide ≥ 24×24; el foco de teclado computa el `outline` de 3 px con ≥ 3:1. A 390 y 320 los chips envuelven y el
   documento no se desplaza en horizontal (WCAG 1.4.10), con el valor largo incluido.
4. **Foco al quitar (caso `botones`).** Foco puesto con `focus()` en el segundo chip, Enter: quedan dos chips y
   `document.activeElement` es el chip que ocupó su lugar («Sucursal»), nunca `<body>`. Se repite hasta el último:
   al quitar el último el foco queda en `#limpiar-prueba`. Control del banco: una mutación de la lista hecha desde el
   guion sin activar ningún chip (quitar un `<li>` con `evaluate`) con el foco en otro elemento no mueve el foco.
5. **Vistas.** Tres enlaces en un `nav` «Vistas guardadas»; solo «Mis clientes grandes» tiene `aria-current="page"`.
   Tab hasta «Guardar vista», Enter: el panel se ve, `aria-expanded="true"` y el foco está en `#vistas-nombre`. Enter
   con el campo vacío: el aviso se ve, `aria-invalid="true"`, `aria-describedby` apunta al aviso, el foco sigue en el
   campo y `window.hfEventos` sigue vacío. Escribir «  Deuda sobre un millón  » y Enter: `window.hfEventos` tiene
   exactamente un `hf-view-save` con `detalle.name === "Deuda sobre un millón"`, el panel se cierra y el foco vuelve
   a «Guardar vista». Abrir y Escape: se cierra, foco en el botón, sin evento. Activar «Eliminar vista «Mis clientes
   grandes»»: un `hf-view-delete` con `detalle.key === "v-7"`. En `vistas-fijas` no hay botón de guardar ni de eliminar.
6. **Nada guardado.** Al terminar todas las interacciones: `localStorage.length === 0`,
   `sessionStorage.length === 0`, `document.cookie === ""`, y el guion no vio ninguna petición que no sea la del
   propio archivo (`pagina.on("request")`).
7. **Táctil.** En un contexto de Chromium con `has_touch=True, is_mobile=True` a 390: si
   `matchMedia('(pointer: coarse)').matches`, chips y «Limpiar filtros» miden ≥ 44 px de alto; si no coincide, la
   salida dice «pointer: coarse no emulable: 44 px no medido» y no cuenta como fallo.
8. **Movimiento.** Con `reduce`, la transición del chip computa `0s`; sin la preferencia, no es `0s` (si no, la
   comprobación es vacía).
9. Sin errores de consola. Capturas `claro|oscuro|panel-claro|panel-oscuro` × `escritorio|telefono` en
   `<banco>/capturas/`, con el panel de guardar abierto. Cada contexto y cada navegador se cierran en un `finally`; un
   `TimeoutError` es fallo. Devuelve 0, 1 (con la lista de fallos) o 2 (sin banco).

**`filtros-y-vistas-livewire.{php,py}` (molde: `carga-anunciada-livewire.{php,py}`; el `.py` levanta `php -S`, mide
en Chromium y lo apaga y espera en un `finally`):** un componente Livewire con `$filtros = ['estado' => 'Pagada',
'desde' => '01-11-2026', 'sucursal' => 'Rancagua']`, `$vistas` (dos fijas) y las acciones `quitar(string $clave)`,
`limpiar()`, `guardarVista(string $nombre)` (valida largo ≤ 60 y agrega la vista al arreglo del componente: el
servidor guarda) y `eliminarVista(string $clave)`. La vista pinta `<x-hefesto::filter-chips>` con un chip por filtro
(`wire:click="quitar('…')"`, con `wire:key`), la ranura `clear` con `wire:click="limpiar"`, y `<x-hefesto::saved-views>`
con `x-on:hf-view-save="$wire.guardarVista($event.detail.name)"`. Además un `wire:poll.2s` sobre un contador ajeno.
Mide:

- Foco en el chip «Desde», Enter, esperar a que la red quede quieta: quedan dos chips y `document.activeElement` es
  un chip del grupo (no `<body>`). Lo mismo con clic de mouse.
- Con el foco en un campo de texto ajeno al grupo, dejar pasar dos ciclos del `wire:poll`: el foco no se mueve.
- Quitar el último chip: el grupo desaparece del DOM. El guion imprime dónde quedó el foco (informativo: es el caso
  que el README declara como del anfitrión).
- Guardar una vista «Deuda alta»: tras la respuesta aparece un enlace «Deuda alta» en el `nav`, el panel está cerrado
  y el foco está en «Guardar vista». `localStorage` y `sessionStorage` siguen vacíos.

Si el rescate del foco no funciona con el morph de Livewire 4, el constructor **no improvisa otra técnica**: escribe
`bloqueo.md` con lo medido.

**Vitrina y documentación:**

- `tests/GeneraVitrinaTest.php` y `workbench/ejemplos.php`: `filter-bar` con un campo, `clear-url` y la ranura `chips`;
  `filter-chips` con tres chips; `filter-chip` rendido dentro de su grupo (un `<li>` suelto es HTML inválido);
  `saved-views` con tres vistas. Datos de pyme (facturas, clientes), ficticios.
- `README.md`: fila de `filter-bar` con `clearUrl`, `clearLabel` y la ranura `chips`; filas de `filter-chips`,
  `filter-chip` y `saved-views` con sus props y los dos eventos; un ejemplo con Livewire y otro con enlaces GET; la
  nota de seguridad de la Tarea 3; y dos notas de una línea: al quitar el último chip el grupo desaparece y el foco lo
  mueve el anfitrión; el conteo «X de Y» lo anuncia la región viva de `table-header`.
- `CHANGELOG.md`: entrada bajo «Sin publicar», en español, con el porqué; «no hay que republicar nada».
  `docs/PENDIENTE.md`: la fila del carril refleja lo hecho.

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-filtros-y-vistas 4 --rojo 'vendor/bin/pest tests/FiltrosYVistasNavegadorTest.php'`
- Verde: `bash $S/verificar.sh ui-filtros-y-vistas 4 'vendor/bin/pest tests/FiltrosYVistasNavegadorTest.php tests/FiltrosActivosTest.php tests/VistasGuardadasTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/TodosRendericanTest.php'`
  → verde y **sin tests saltados en `FiltrosYVistasNavegadorTest`** (instalar `.venv-a11y` en el worktree con
  `npm run a11y:instalar` y `npm install` antes de empezar).
- `bash $S/verificar.sh ui-filtros-y-vistas 4 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-filtros-y-vistas final`, lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-filtros-pest -- bash $S/verificar.sh ui-filtros-y-vistas final "vendor/bin/pest --compact --exclude-filter='salto, recorrido, foco bajo la cabecera'"`
  → 0 fallos. Ese único test excluido (`PlantillaDePantallaTest`) viene del plan del carril 1, que lo midió fallando
  en `origin/develop` sin tocar con Firefox 159; es previo y ajeno. Si `--exclude-filter` no existe en esta versión de
  Pest, o falla cualquier otro test que este plan no toca, se detiene y se escribe `bloqueo.md`.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** los dos bancos pasan; los nombres accesibles que calcula Chromium son los del contrato;
tras guardar una vista el almacenamiento del navegador está vacío; ningún proceso de navegador ni `php -S` queda vivo.

**Commit:** `test(filtros): mide en el navegador chips, foco y vistas guardadas`, con `git commit --only -- <rutas>`.

## Fuera de alcance

- La tabla en tarjetas (P1-2): plan `ui-tabla-tarjetas-y-filtros`.
- Guardar, renombrar, ordenar o compartir vistas; recordar la última vista; persistir filtros en sesión. Todo eso es
  del anfitrión: el kit no trae migración, modelo, ruta ni almacenamiento del navegador.
- Un camino sin JavaScript para guardar una vista (formulario POST propio): el componente no es un `<form>`.
- Confirmar el borrado de una vista (modal o «Deshacer», carril `ui-deshacer-y-subidas`) y mover el foco cuando
  desaparece el último chip.
- Armar chips a partir de la petición (`request()`): el anfitrión decide qué filtros hay y con qué URL se quitan.
- Filtrar `javascript:` en los `href` (carril `ui-iconos-y-urls-seguras`), los 16 px del campo en el teléfono y el
  área táctil del botón (carril `ui-tacto-y-movil`), `disabled`/`loading` del botón (PR #12).
- Editar `tabs-ruta`, `input`, `button`, `table-header` o `data-table`. Renombrar props o tokens.
- Prueba con lectores de pantalla reales: es manual; los dos bancos quedan servibles para hacerla.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea, con Conventional Commits en
  español y sin atribución a ninguna IA.

PLAN_LISTO
