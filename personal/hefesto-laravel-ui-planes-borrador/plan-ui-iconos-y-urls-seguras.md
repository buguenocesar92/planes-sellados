# ui-iconos-y-urls-seguras — iconos por nombre, destinos validados y tamaños CSS que no abren otra declaración

Carril 3 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-03, H-19).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-iconos-y-urls-seguras` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4, illuminate ^13 (instalado 13.37), Pest ^4 (4.7.8), Livewire del vendor (4.4.8, llega con
filament ^5.10.1), testbench-core 11.5. Sin Tailwind en los componentes. Convenciones: `DESIGN.md` y la skill
`blade-livewire-design`. PHPStan nivel 8 analiza solo `src/` (`phpstan.neon`).

Líneas verificadas contra `origin/develop` + el commit de documentación `832b69a` (no toca componentes).
Cada «explotable hoy» de abajo se comprobó renderizando el componente real con el valor hostil, no solo leyendo.

**Convive con el PR #12 (botón con estados).** Ese PR edita `button.blade.php`, la entrada `button` de
`tests/GeneraVitrinaTest.php:42`, la fila del botón del `README.md:184` y el `CHANGELOG.md`. Este carril toca del
botón **solo dos cosas**: una sentencia nueva al principio de su bloque `@php` y la línea del icono (`:27`). No
toca la entrada `button` de la vitrina ni la fila del botón del README. Si #12 ya está en `develop` al construir,
se parte de ahí y se conserva todo lo suyo.

## Diagnóstico

### A. Iconos impresos sin escapar (H-03)

Seis salidas `{!! !!}` reciben lo que venga en una prop de texto:

- `resources/views/components/button.blade.php:27` (`$icon`)
- `resources/views/components/dropdown-item.blade.php:36` (`$icon`)
- `resources/views/components/input.blade.php:110` (`$icon`; el comentario de `:64-75` documenta el eco crudo «en vez
  de cerrarse»)
- `resources/views/components/nav-item.blade.php:15` (`$icon`)
- `resources/views/components/nav-grupo.blade.php:78` (`$icono`)
- `resources/views/components/empty-state.blade.php:52` (`$resolvedIcon`, que es `$icon ?? dibujo por defecto`, `:37`)

Y hay un séptimo camino que no es una prop: `nav-menu.blade.php:180` y `:193` pasan `$nodo['icono']` de un **arreglo
de datos** a `nav-grupo` y `nav-item` (el comentario de `:127` lo documenta como «SVG en crudo»). Es la vía más
probable hacia un valor no confiable: un menú armado desde la base o desde configuración.

**Explotable hoy, con una condición:** que el sistema consumidor pase a `icon`/`icono` (o a `items[].icono`) un
valor que no escribió el desarrollador. Renderizado real: `<x-hefesto::button :icon="$i">` con
`<svg onload=alert(1)></svg>` o `<img src=x onerror=alert(1)>` sale tal cual dentro del `<span>`; lo mismo en los
otros cinco y en `nav-menu`. Es XSS almacenado que se ejecuta al pintar, sin clic.

**No son hallazgo** (glifos fijos del kit, verificado):

- `alert.blade.php:90` imprime `$glifo`, que sale del catálogo de `:56-61` o de la ranura `icon` (`:67-78`); una
  prop de texto que no es nombre nunca se imprime. Lo vigila `tests/AlertaRolEIconoTest.php:184-200` y `:232-238`.
- `pantalla-resultado.blade.php:197` imprime `$dibujos[$tonoResuelto]`: tabla fija (`:69-…`) indexada por un tono
  validado con `in_array(..., true)` (`:67`).

**Cómo viaja hoy un SVG propio sin riesgo:** la ranura `<x-slot:icon>` ya funciona en los seis (la variable del
slot pisa a la prop) y un `HtmlString` también. Lo que falta es que la **cadena** deje de imprimirse cruda.

**Consumidores internos y candados que hay que respetar** (lección 3):

- Dentro del paquete nadie pasa `icon`/`icono` salvo `nav-menu` (arriba). `workbench/` y `src/` no los usan.
- `tests/CabeceraDeTablaTest.php:349-353` pasa `icon="<svg data-mio></svg>"` a `empty-state` y exige que `data-mio`
  llegue al HTML: es la única prueba que fija el comportamiento que se depreca. Se cambia en la Tarea 2 (el mismo
  SVG por la ranura). `:296-299` exige que los dos modos tengan dibujos por defecto distintos: se mantiene.
- `tests/AjustesDeCuentaTest.php:602-670` lee el `$base` de `button.blade.php` con
  `/\$base\s*=\s*(.*?);\s*\n\s*@endphp/s`: `$base = …;` tiene que seguir siendo la **última sentencia** del `@php`.
- `tests/NavegacionDeclarativaTest.php` lee el fuente de `nav-grupo`; no nombra el icono.
- `input.blade.php:119` decide `padding-left:36px` con `$icon`: una ranura vacía hoy deja el hueco sin dibujo.

### B. Destinos que aceptan `javascript:` (H-19)

`{{ }}` escapa HTML pero no mira el esquema. Renderizado real con `" \tJaVaScRiPt:alert(1)"`: el valor llega intacto
al `href` o al `action` en **24 componentes**:

| Componente | Línea(s) | Valor |
|---|---|---|
| `button` | `:10`, `:24` | `href` |
| `dropdown-item` | `:8`, `:24` | `href` |
| `nav-item` (y `nav-menu:192`, que delega) | `:9` | `href` |
| `empty-state` | `:69`, `:73-74` | `actionHref` |
| `record-item` | `:83`, `:148` | `href` |
| `breadcrumb` | `:107`, `:130-131` | `items[].url` |
| `tabs-ruta` | `:59-61`, `:220` | `items[].href` |
| `stepper` | `:103-108`, `:128` | `steps[].href` |
| `asistente` | `:242-247`, `:333`, `:449` | `prevHref`, `action` |
| `pantalla-resultado` | `:230-237` | `printHref`, `exitHref` |
| `pantalla-bloqueo` | `:386`, `:413-417` | `accion`, `otroUrl` |
| `formulario-tramite` | `:238`, `:368` | `action`, `cancelHref` |
| `filter-bar` | `:28` | `action` |
| `selector-tema` | `:74` | `action` |
| `ajustes-cuenta` | `:275`, `:334` | `sessionsAction`, `dangerAction` |
| `sesion-guardia` | `:84-85`, `:302`, `:407`, `:416`, `:425` | `renovarUrl`, `salirUrl`, `ingresarUrl` |
| `brand-bar`, `brand-footer` | `:11`, `:20`, `:30` / `:13`, `:49` | `home` o `config('hefesto-ui.brand.home_url')` |
| `error-page` | `:41` | `home` |
| `skip-link` | `:32` | `target` |
| `pagination` | `:41`, `:62`, `:96`, `:109`, `:117` | lo que devuelve `url($p)` |
| `data-table` | `:262` | lo que devuelve `sortUrl(...)` |
| `agenda-horas` | `:210-213`, `:489`, `:500` | lo que devuelve `mesUrl(...)` |
| `command-palette` | `:14-17`, `:48`, `:124` | `items[].url` |

**Explotable hoy, con la misma condición** (un destino no confiable): XSS con un clic sobre el enlace o al enviar
el formulario. Dos sumideros no necesitan `<a>`: `command-palette.blade.php:48` hace `window.location.href=r.url`
(Enter sobre el ítem) y `:124` liga `:href="item.url || '#'"` en Alpine; `sesion-guardia.blade.php:302` hace
`window.location.assign(this.ingresarUrl)`.

**El filtro que ya existe se salta.** `stepper.blade.php:106` y `asistente.blade.php:245` usan
`/^[\s\x00-\x1f]*(javascript|vbscript|data):/i`. El navegador borra tabuladores y saltos de línea de **cualquier
parte** de la URL antes de leer el esquema: `"java\tscript:alert(1)"` y `"java\nscript:alert(1)"` pasan ese filtro
y salen en el `href` (comprobado). `tests/AsistenteDePasosTest.php:566-570` solo prueba el espacio inicial.

`data-table.blade.php:262` (`wire:click`) usa `Js::from()`; el JSON de la paleta va por `{{ }}`: sin inyección ahí.

### C. Valores CSS interpolados en `style` (H-19)

`{{ }}` y `->merge()` escapan las comillas (no se puede salir del atributo; comprobado con
`1px" onmouseover="alert(1)`), pero un `;` abre otra declaración. Con `10px;background:url(https://evil.test/x)`:

| Componente | Línea | Valor | Hoy |
|---|---|---|---|
| `skeleton` | `:11` | `width`, `height`, `rounded` | inyecta (las tres) |
| `drawer` | `:41` | `width` | inyecta |
| `modal` | `:188` | `maxWidth` | inyecta |
| `popover` | `:94` | `width` | inyecta |
| `dropdown` | `:247` | `width` | inyecta |
| `app-shell` | `:49` | `maxWidth` | inyecta |
| `data-table` | `:221`, `:262` | `maxHeight`, `columns[].align` | inyecta (las dos) |
| `sortable-table` | `:329`, `:385` | `columns[].align` | inyecta |
| `chart-donut` | `:31` → `:47`, `:62`; `:38`, `:55` | `segments[].color`; `size` | inyecta |
| `chart-bar` | `:32` | `height` | inyecta |
| `ring` | `:52`, `:61` | `size` | no inyecta: revienta con «A non-numeric value» (500) |
| `combobox` | `:51` → `:294`, `:362` | el `id` del consumidor en `anchor-name:--…` | inyecta |

**Explotable hoy, con la condición de siempre, y de alcance bajo:** no ejecuta script. Permite pedir un recurso a
otro host (`background:url(…)`: fuga de IP y de «esta página se abrió») y tapar la interfaz
(`position:fixed;inset:0`).

**No son hallazgo:** `kpi`, `stat`, `rating`, `timeline`, `progress`, `badge`, `alert`, `avatar`, `dropdown-item` y
`pantalla-resultado` sacan el color de una tabla fija con respaldo; `popover.blade.php:45` y el id derivado del
`name` en `combobox:63-69` ya se sanean; `spinner.blade.php:42` ya valida su tamaño con una expresión regular
(precedente, lo fija `tests/CargaAnunciadaTest.php:177`).

### D. Lo que el kit NO tiene

Ninguna fuente de datos de usuario: no hay `request()`, `session()`, `old()` ni `x-html`/`innerHTML` en las vistas
ni en `src/` (los `request()` que aparecen son comentarios). **No hay XSS explotable dentro del kit sin que el
consumidor entregue el valor.**

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres clases de funciones puras y estáticas (lista blanca
  y validación) y un reemplazo mecánico en las vistas; `Icon::resolve()` distingue tres casos con un `if`. Una
  Strategy o una Chain of Responsibility para tres ramas fijas agregaría clases sin quitar acoplamiento.

## Decisiones de diseño (las que el constructor NO reabre)

1. **Iconos: el TIPO es la marca de confianza.** Una cadena es un **nombre** del catálogo; un `Htmlable`
   (`HtmlString`, `svg('heroicon-o-home')` de blade-icons, o la ranura `<x-slot:icon>`, que es un `ComponentSlot`)
   es marcado que el desarrollador declaró confiable y pasa tal cual. Es la convención de Laravel para `{{ }}`.
   Cubre también a `nav-menu`, cuyos nodos son arreglos y no pueden llevar ranuras: `'icono' => 'home'` o
   `'icono' => new HtmlString($svg)`.
2. **HTML en la cadena: camino deprecado que se valida, no que se repara.** Si la cadena es un SVG de **dibujo
   plano** (gramática estricta de la Tarea 1) se imprime igual que entró y se emite `E_USER_DEPRECATED`; si no lo
   es, no se dibuja nada. No se «limpia»: lo que sale es exactamente lo que se validó.
   - Descartado **rechazar toda cadena con HTML** (lo que hizo `alert`): en los sistemas que ya pasan
     `icon="<svg …>"` un botón de solo icono quedaría vacío al subir de versión.
   - Descartado **sanear con DOM** (parsear, filtrar, volver a serializar): es la familia de fallos mXSS, exige
     `ext-dom` y es mucho más código que validar una gramática cerrada.
   - Descartado **seguir imprimiendo crudo con aviso**: no cierra el hallazgo.
   - Descartado **un juego de iconos de terceros**: `docs/THIRD_PARTY_NOTICES.md:8` declara que ningún archivo del
     paquete copia marcado ajeno. El catálogo es propio y pequeño.
3. **Un destino rechazado nunca lanza excepción ni se registra.** `SafeUrl::check()` devuelve `null` y el
   componente degrada: donde «sin URL» ya tiene un dibujo definido (botón → `<button>`, miga → texto, acción →
   no se ofrece) se usa ese; donde el enlace es obligatorio, `SafeUrl::href()` pone el respaldo (`#`, o `/` para
   «inicio»).
   - Descartada la **excepción en `local`**: un valor hostil ya guardado tumbaría la página que lo lista (el
     atacante cambia un XSS por una caída elegida por él), y un comportamiento distinto por entorno hace que las
     pruebas mientan.
   - Descartado **registrar el rechazo**: un valor guardado escribiría una línea por cada vista de la página, y la
     URL puede llevar tokens o datos personales (Ley 21.719, minimización). Quien quiera enterarse valida en la
     entrada con el mismo `SafeUrl::check()`, que es API pública.
4. **`SafeUrl` valida el esquema, no el host.** `https://otro.sitio` y `//otro.sitio` pasan: son navegación
   legítima y el kit no conoce el origen de la aplicación (no lee `request()`, regla de `nav-menu:110`). No es
   defensa contra redirección abierta; se documenta así.
5. **`command-palette`: dos barreras.** En el servidor, cada `url` pasa por `SafeUrl::check()` antes de entrar al
   JSON. En Alpine, un método `segura(u)` decide con el **analizador del propio navegador**
   (`new URL(u, document.baseURI).protocol`), no con otra expresión regular: cubre el día en que alguien llene
   `items` desde el cliente (el carril de H-08 propone «recientes» en `localStorage`).
6. **CSS: lista blanca de caracteres y de funciones; lo inválido cae al valor por defecto del componente.**
   Nada de `!important` ni reglas nuevas en los `@once`: solo cambia el valor que se interpola (lección 7: no hay
   pelea entre `style` en línea y clases).
7. **Ninguna prop se renombra ni cambia de valor por defecto** (DESIGN §10). No hay props nuevas, así que la
   lección 2 no aplica. Ningún componente emite `<script>` y no se agrega ningún color literal (lección 11).

## Tarea 1 — Tres clases puras: `SafeUrl`, `CssValue` e `Icon`

**Archivos:** `src/Support/SafeUrl.php`, `src/Support/CssValue.php`, `src/Support/Icon.php` (nuevos, `final`, solo
métodos estáticos, sin estado, sin leer `config()` ni `request()`), `tests/Helpers/EntradasHostiles.php` (nuevo),
`tests/UrlSeguraTest.php`, `tests/ValorCssTest.php`, `tests/CatalogoDeIconosTest.php` (nuevos).

### Contrato de `Hefesto\Ui\Support\SafeUrl`

- `public static function check(mixed $url): ?string` — el destino normalizado, o `null`.
- `public static function href(mixed $url, string $fallback = '#'): string` — `check($url) ?? $fallback`.

Pasos de `check`, en este orden:

1. `int`/`float` se convierten a cadena; un `Stringable` también. Cualquier otro tipo (`null`, `bool`, arreglo,
   objeto sin `__toString`) → `null`.
2. Más de 2048 bytes o UTF-8 inválido → `null`.
3. Se **borran** todos los `\t`, `\n` y `\r`, estén donde estén (lo mismo que hace el navegador). Después se
   recortan de los dos extremos los bytes `0x00`–`0x20`.
4. Vacía → `null`. Si queda algún byte `0x00`–`0x1F`, un `0x7F` o una barra invertida `\` → `null`.
5. Si empieza por un esquema (`/^[A-Za-z][A-Za-z0-9+.\-]*:/`):
   - `http` o `https` (sin distinguir mayúsculas): solo si después de los dos puntos viene `//` y un carácter que
     no sea `/`, `?`, `#` ni espacio. Si no, `null`.
   - `mailto` o `tel`: solo si hay algo después de los dos puntos.
   - cualquier otro esquema → `null`.
6. Sin esquema es una referencia relativa y se acepta: `/ruta`, `ruta/x`, `./x`, `../`, `?q=1`, `#ancla`, `#` y
   también `//host/ruta`.
7. Devuelve la cadena **normalizada** (la del paso 3), sin tocar mayúsculas ni codificación.

Consecuencia documentada: una ruta relativa cuyo primer segmento lleva dos puntos (`folio:123`) se lee como
esquema y se rechaza; se escribe `./folio:123`.

### Contrato de `Hefesto\Ui\Support\CssValue`

- `dimension(mixed $value, ?string $fallback = null): ?string`
- `color(mixed $value, ?string $fallback = null): ?string`
- `keyword(mixed $value, array $allowed, ?string $fallback = null): ?string` (`@param list<string> $allowed`)
- `pixels(mixed $value, int $fallback, int $min = 1, int $max = 4096): int`

`dimension` y `color` comparten una regla; solo cambian los caracteres, las funciones y el largo:

| | Caracteres permitidos | Funciones permitidas | Largo máximo |
|---|---|---|---|
| `dimension` | `A-Z a-z 0-9` espacio `. , % + - * / ( )` | `calc`, `min`, `max`, `clamp`, `var` | 64 |
| `color` | `A-Z a-z 0-9` espacio `. , % # + - / ( )` | `var`, `rgb`, `rgba`, `hsl`, `hsla`, `hwb`, `lab`, `lch`, `oklab`, `oklch`, `color`, `color-mix` | 80 |

Regla: `int`/`float` se convierten a cadena; lo que no sea cadena → respaldo. Se recorta. Se devuelve el valor
recortado solo si: no está vacío, no pasa del largo, todos sus caracteres están en la lista, no contiene `/*` ni
`*/`, los paréntesis cierran bien (profundidad máxima 3) y **todo identificador pegado a un `(`**
(`/([A-Za-z-][A-Za-z0-9-]*)\(/`) está en la lista de funciones, en minúsculas. Un `(` de agrupación sin
identificador delante es válido. En cualquier otro caso devuelve `$fallback`.

`keyword`: cadena recortada y en minúsculas; si está en `$allowed` la devuelve, si no `$fallback`.

`pixels`: acepta un `int`; un `float` finito (redondeado); o una cadena que, recortada, sean de 1 a 5 dígitos.
Lo aceptado se acota a `[$min, $max]`. Todo lo demás (incluido `bool`) → `$fallback`.

### Contrato de `Hefesto\Ui\Support\Icon`

- `names(): array` (`@return list<string>`) — los nombres del catálogo.
- `svg(string $name, int $size = 16): ?string` — el `<svg>` del catálogo, o `null` si el nombre no existe.
- `resolve(mixed $icon, int $size = 16): ?\Illuminate\Contracts\Support\Htmlable` — lo que el componente imprime.
- `isPlainSvg(string $html): bool` — la gramática del camino deprecado.

**Catálogo: exactamente estos 24 nombres.** `search`, `plus`, `check`, `x`, `chevron-up`, `chevron-down`,
`chevron-left`, `chevron-right`, `arrow-left`, `arrow-right`, `download`, `pencil`, `trash`, `home`, `user`,
`calendar`, `file`, `filter`, `menu`, `more`, `inbox`, `info`, `warning`, `printer`.

Cada dibujo es **propio**, hecho con primitivas sobre una grilla de 24: como mucho 4 figuras (`path`, `circle`,
`ellipse`, `rect`, `line`, `polyline`, `polygon`); los `d` solo usan `M L H V A Z` (sin curvas Bézier) y miden a lo
más 160 caracteres. **Prohibido copiar un `d` de Lucide, Feather, Heroicons, Tabler o cualquier otro juego.**
`search` e `inbox` reutilizan los dibujos que el kit ya tiene en `empty-state.blade.php:33-34`; `x`, `chevron-*`,
`info` y `warning` se redibujan a 24 con el mismo motivo que ya usan `drawer` (cruz), `nav-grupo.blade.php:80`
(cheurón) y `alert.blade.php:57-60`.

`svg($name, $size)` envuelve el dibujo así, con `$size` acotado a `[8, 96]`:
`<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"
stroke-linejoin="round" width="N" height="N" aria-hidden="true" focusable="false">…</svg>` (en una línea).

`resolve($icon, $size)`:

| Entrada | Devuelve |
|---|---|
| `null`, `bool`, número, arreglo, objeto que no sea `Htmlable` ni `Stringable` | `null` |
| `Htmlable` (incluye `ComponentSlot` y `HtmlString`) | el mismo objeto; `null` si su `toHtml()` es vacío o solo espacios |
| cadena (o `Stringable`), recortada, que es un nombre del catálogo | `HtmlString` con `svg($nombre, $size)` |
| cadena que contiene `<` y cumple `isPlainSvg()` | `HtmlString` con la cadena **tal cual**, y `E_USER_DEPRECATED` |
| cadena que contiene `<` y no la cumple | `null`, y `E_USER_DEPRECATED` |
| cualquier otra cadena (vacía, nombre desconocido) | `null`, sin aviso |

El aviso se emite con `trigger_error(..., E_USER_DEPRECATED)`; el mensaje empieza por `hefesto-ui:` y nombra las
tres salidas (nombre del catálogo, `<x-slot:icon>`, `Htmlable`). Sin deduplicar. En producción Laravel lo manda
al canal `deprecations`, que por defecto no escribe nada; nunca lanza.

`isPlainSvg($html)` — verdadero solo si, recortando **únicamente** espacio, tabulador y saltos de línea (ojo: el
`trim()` sin segundo argumento también quita `\0`):

- mide entre 1 y 8192 bytes y solo tiene ASCII imprimible (`0x20`–`0x7E`) más `\t`, `\n`, `\r`;
- es **un solo** elemento `<svg>…</svg>` (o `<svg …/>`), sin nada antes ni después;
- dentro solo hay espacios en blanco y elementos de esta lista, en minúsculas y bien cerrados: `g` (anidable) y las
  figuras `path`, `circle`, `ellipse`, `rect`, `line`, `polyline`, `polygon`. Una figura va autocerrada
  (`<path …/>`) o con su cierre (`<path …></path>`) y no tiene hijos. Sin `<svg>` anidado. Sin texto, sin
  comentarios, sin CDATA, sin entidades;
- cada atributo va como `nombre="valor"` o `nombre='valor'` (nunca sin valor ni sin comillas) y su nombre, exacto,
  está en: `xmlns`, `xmlns:xlink`, `viewBox`, `width`, `height`, `fill`, `stroke`, `stroke-width`,
  `stroke-linecap`, `stroke-linejoin`, `stroke-miterlimit`, `stroke-dasharray`, `stroke-dashoffset`,
  `stroke-opacity`, `fill-opacity`, `fill-rule`, `clip-rule`, `opacity`, `transform`, `class`, `role`,
  `aria-hidden`, `focusable`, `d`, `cx`, `cy`, `r`, `rx`, `ry`, `x`, `y`, `x1`, `y1`, `x2`, `y2`, `points`,
  `pathLength`, `vector-effect`, `data-slot`;
- el valor solo usa `A-Z a-z 0-9`, espacios en blanco y `. , + - _ % # : / [ ]`; en `transform`, además `( )` (y
  ahí sin `_ % # : / [ ]`).

Queda fuera a propósito: `on*`, `href`, `xlink:href`, `style`, `id`, `name`, cualquier `data-*` distinto de
`data-slot` (son gatillos de htmx, Bootstrap y similares), `x-*`, `wire:*`, `@*`, y los elementos `script`,
`style`, `a`, `use`, `image`, `foreignObject`, `animate`, `set`, `title`, `desc`.

### Test — `tests/Helpers/EntradasHostiles.php` (escribirlo primero, tal cual)

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| Entradas hostiles compartidas (carril ui-iconos-y-urls-seguras)
|--------------------------------------------------------------------------
|
| Las usan CatalogoDeIconosTest, IconosSinHtmlCrudoTest, EnlacesSegurosTest y
| DimensionesCssTest. Viven acá porque una función que usa más de un archivo de
| prueba no puede vivir dentro de otro (ArchivosDePruebaIndependientesTest).
*/

/** El HTML que rinde un Blade, sin sus bloques <style> (Blade::render reinicia el once y los repite). */
function htmlSinEstilos(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade, $datos));
}

/** Los avisos E_USER_DEPRECATED que emite $accion. El manejador se quita siempre al salir. */
function avisosDeDeprecacion(callable $accion): array
{
    $avisos = [];

    set_error_handler(function (int $nivel, string $mensaje) use (&$avisos): bool {
        $avisos[] = $mensaje;

        return true;
    }, E_USER_DEPRECATED);

    try {
        $accion();
    } finally {
        restore_error_handler();
    }

    return $avisos;
}

/** Destinos hostiles para probar un componente entero. Todos llevan «alert(1)» para poder buscarlo. */
function urlsHostiles(): array
{
    return [
        'javascript:alert(1)',
        'JaVaScRiPt:alert(1)',
        " \tjavascript:alert(1)",
        "java\tscript:alert(1)",
        "java\nscript:alert(1)",
        "\x01javascript:alert(1)",
        'data:text/html,<script>alert(1)</script>',
        'vbscript:alert(1)',
    ];
}

/** SVG de dibujo plano: lo único que el camino deprecado deja pasar. */
function iconosPlanos(): array
{
    return [
        '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="24" height="24"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3" stroke-linecap="round"/></svg>',
        '<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon" class="size-6">'."\n  "
            .'<path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12l8.954-8.955a1.126 1.126 0 011.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75" />'."\n".'</svg>',
        "<svg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' class='lucide lucide-x w-5 h-5 sm:w-6'><line x1='18' y1='6' x2='6' y2='18'></line><polyline points='6 6 18 18'/></svg>",
        '<svg viewBox="0 0 20 20" fill="currentColor"><g transform="translate(1 1) rotate(-45 10 10)" opacity=".8"><rect x="2" y="2" width="16" height="16" rx="3"/><ellipse cx="10" cy="10" rx="4" ry="2"/><polygon points="1,1 2,2 3,1" fill-rule="evenodd" clip-rule="evenodd"/></g></svg>',
        '<svg viewBox="0 0 24 24"></svg>',
        '  <svg viewBox="0 0 24 24" fill="#0b0f14" focusable="false" role="img"><path d="M0 0h24v24H0z"/></svg>  ',
    ];
}

/** Lo que NUNCA puede llegar al HTML por una prop de icono. */
function iconosHostiles(): array
{
    return [
        // Los tres clásicos.
        '<svg onload=alert(1)></svg>',
        '<img src=x onerror=alert(1)>',
        '<script>alert(1)</script>',
        // Manejadores y esquemas escondidos dentro de un SVG que parece sano.
        '<svg onload="alert(1)" viewBox="0 0 24 24"></svg>',
        '<svg><script>alert(1)</script></svg>',
        '<svg viewBox="0 0 24 24"><path d="M1 1" onclick="alert(1)"/></svg>',
        '<svg><a href="javascript:alert(1)"><path d="M0 0"/></a></svg>',
        '<svg><a xlink:href="javascript:alert(1)"><path d="M0 0"/></a></svg>',
        '<svg><foreignObject><img src=x onerror=alert(1)></foreignObject></svg>',
        '<svg><use href="//evil.test/x.svg#a"/></svg>',
        '<svg><animate onbegin="alert(1)" attributeName="x" dur="1s"/></svg>',
        '<svg><set attributeName="onmouseover" to="alert(1)"/></svg>',
        '<svg class="a" onfocus=alert(1) autofocus tabindex=1></svg>',
        '<SVG onload=alert(1)></SVG>',
        // CSS y recursos de otro host.
        '<svg style="background:url(//evil.test/x)"></svg>',
        '<svg><style>*{background:url(//evil.test/x)}</style></svg>',
        '<svg fill="url(https://evil.test/x.svg#p)"></svg>',
        '<svg><image href="https://evil.test/x.png"/></svg>',
        '<svg><path d="M0 0" style="x:expression(alert(1))"/></svg>',
        // Algo más antes o después del dibujo.
        '<svg></svg><img src=x onerror=alert(1)>',
        '<svg></svg><svg></svg>',
        'search<svg onload=alert(1)>',
        '<svg viewBox="0 0 24 24" ></svg onload=alert(1)>',
        "<svg viewBox=\"0 0 24 24\"><path d=\"M0 0\"/></svg>\x00",
        // Texto, comentarios, entidades.
        '<svg>hola</svg>',
        '<svg><title>alert(1)</title></svg>',
        '<svg><!-- x --></svg>',
        '<svg><![CDATA[<script>alert(1)</script>]]></svg>',
        '<svg fill="&quot; onload=alert(1)"></svg>',
        '<svg viewBox="0 0 24 24"><path d="é"/></svg>',
        // Atributos que son gatillos de otras bibliotecas, o que pisan el DOM.
        '<svg viewBox=0></svg>',
        '<svg id="config"></svg>',
        '<svg name="x"></svg>',
        '<svg data-mio></svg>',
        '<svg data-hx-on="alert(1)"></svg>',
        '<svg data-bs-toggle="tooltip"></svg>',
        '<svg x-data="{}" x-init="alert(1)"></svg>',
        '<svg wire:click="borrar"></svg>',
        '<svg @click="alert(1)"></svg>',
        '<svg fill="rotate(45)"></svg>',
        // Mal formado.
        '<svg><path d="M0 0"></svg>',
        '<svg><g><path d="M0 0"/></svg>',
        '<path d="M0 0"/>',
        '<svg><path d="M0 0"><circle r="1"/></path></svg>',
        '<svg><svg></svg></svg>',
        '<svg viewBox="0 0 24 24"',
        '<math><mtext></mtext></math>',
        '<svg viewBox="0 0 24 24"><path d="'.str_repeat('M0 0 ', 2000).'"/></svg>',
    ];
}
```

### Test — `tests/UrlSeguraTest.php` (escribirlo primero, tal cual)

```php
<?php

use Hefesto\Ui\Support\SafeUrl;

/*
 * H-19 de la auditoría del 2026-11-29. `{{ }}` escapa HTML pero no mira el esquema:
 * un `href="javascript:…"` llegaba intacto en 24 componentes, y el filtro que ya
 * tenían `stepper` y `asistente` se saltaba con un tabulador en medio del esquema.
 */

/** Lo que SafeUrl debe rechazar. */
function urlsRechazadas(): array
{
    return [
        // El esquema ejecutable y sus disfraces.
        'javascript:alert(1)',
        'JaVaScRiPt:alert(1)',
        ' javascript:alert(1)',
        "\tjavascript:alert(1)",
        "\n\r javascript:alert(1)",
        "\x00javascript:alert(1)",
        "\x01\x1f javascript:alert(1)",
        "java\tscript:alert(1)",
        "java\nscript:alert(1)",
        "java\r\nscript:alert(1)",
        "javascript\t:alert(1)",
        "java\x00script:alert(1)",
        'javascript://%0aalert(1)',
        'javascript:void(0)',
        // data: y vbscript:.
        'data:text/html,<script>alert(1)</script>',
        'DATA:text/html;base64,PHNjcmlwdD5hbGVydCgxKTwvc2NyaXB0Pg==',
        'data:image/svg+xml,<svg onload=alert(1)>',
        'vbscript:msgbox(1)',
        'VBScript:alert(1)',
        // Esquemas que no son de la lista.
        'file:///etc/passwd',
        'blob:https://ejemplo.cl/1',
        'ftp://ejemplo.cl/x',
        'ws://ejemplo.cl',
        'about:blank',
        'view-source:https://ejemplo.cl',
        'intent://ejemplo.cl#Intent;end',
        'folio:123',
        // http(s) sin host de verdad.
        'https:evil.test',
        'http:/evil.test',
        'https://',
        'https:///ruta',
        // Barras invertidas: el navegador las lee como «/», el servidor no.
        '\\\\evil.test',
        '/\\evil.test',
        'https:\\\\evil.test',
        // Esquemas permitidos pero vacíos, y basura.
        'mailto:',
        'tel:',
        "\x7f",
        "\xC3\x28",
        '',
        '   ',
        "\t\n",
    ];
}

/** Entrada => lo que SafeUrl devuelve. */
function urlsAceptadas(): array
{
    return [
        '/clientes' => '/clientes',
        '/clientes?estado=1&orden=2#fila-3' => '/clientes?estado=1&orden=2#fila-3',
        'clientes/4' => 'clientes/4',
        './folio:123' => './folio:123',
        '../' => '../',
        '?page=2' => '?page=2',
        '#ancla' => '#ancla',
        '#' => '#',
        'https://ejemplo.cl/a?b=1' => 'https://ejemplo.cl/a?b=1',
        'HTTPS://Ejemplo.CL/' => 'HTTPS://Ejemplo.CL/',
        'http://localhost:8000/x' => 'http://localhost:8000/x',
        '//cdn.ejemplo.cl/x.pdf' => '//cdn.ejemplo.cl/x.pdf',
        'mailto:persona@ejemplo.cl' => 'mailto:persona@ejemplo.cl',
        'MAILTO:a@b.cl?subject=Hola' => 'MAILTO:a@b.cl?subject=Hola',
        'tel:+56912345678' => 'tel:+56912345678',
        'tel:600 123 4567' => 'tel:600 123 4567',
        '  /con-espacios  ' => '/con-espacios',
        "/a\tb" => '/ab',
        '/ruta:con:dos-puntos' => '/ruta:con:dos-puntos',
        '1:2' => '1:2',
        '/trámites/año' => '/trámites/año',
        '/buscar?q=javascript:alert(1)' => '/buscar?q=javascript:alert(1)',
    ];
}

it('rechaza los esquemas ejecutables con todos sus disfraces', function () {
    foreach (urlsRechazadas() as $url) {
        expect(SafeUrl::check($url) === null)->toBeTrue(
            'SafeUrl dejó pasar '.json_encode($url, JSON_INVALID_UTF8_SUBSTITUTE | JSON_UNESCAPED_UNICODE).'.'
        );
    }
});

it('lo que no es texto no es un destino', function () {
    foreach ([null, true, false, [], ['javascript:alert(1)'], new stdClass] as $valor) {
        expect(SafeUrl::check($valor) === null)->toBeTrue('SafeUrl aceptó un '.gettype($valor).'.');
    }
});

it('acepta http, https, mailto, tel, rutas relativas, anclas y //host, y devuelve el destino normalizado', function () {
    foreach (urlsAceptadas() as $url => $esperado) {
        expect(SafeUrl::check((string) $url))->toBe(
            $esperado,
            'SafeUrl no devolvió lo esperado para '.json_encode((string) $url, JSON_UNESCAPED_UNICODE).'.'
        );
    }

    expect(SafeUrl::check(5))->toBe('5');
    expect(SafeUrl::check(new class
    {
        public function __toString(): string
        {
            return '/desde-un-objeto';
        }
    }))->toBe('/desde-un-objeto');
});

it('href() pone el respaldo cuando el destino se rechaza, y nunca lanza', function () {
    expect(SafeUrl::href('/clientes'))->toBe('/clientes');
    expect(SafeUrl::href('javascript:alert(1)'))->toBe('#');
    expect(SafeUrl::href("java\tscript:alert(1)", '/'))->toBe('/');
    expect(SafeUrl::href(null, '/inicio'))->toBe('/inicio');
    expect(SafeUrl::href(['x']))->toBe('#');
});

it('no pasa de 2048 bytes', function () {
    expect(SafeUrl::check('/'.str_repeat('a', 2047)))->toBe('/'.str_repeat('a', 2047));
    expect(SafeUrl::check('/'.str_repeat('a', 2048)) === null)->toBeTrue('SafeUrl aceptó un destino de más de 2048 bytes.');
});
```

### Test — `tests/ValorCssTest.php` (escribirlo primero, tal cual)

```php
<?php

use Hefesto\Ui\Support\CssValue;

/*
 * H-19: `width`, `height`, `rounded`, `maxWidth`, `maxHeight`, `align`, `color` y
 * `size` se interpolaban en un `style`. Las comillas ya iban escapadas, pero un
 * «;» abría otra declaración (`background:url(…)` hacia otro host).
 */

it('dimension deja pasar tamaños, palabras clave y las cinco funciones de la lista', function () {
    $validos = [
        '100%', '14px', '0', '1.5rem', '60vh', '92vw', '12ch', 'auto', 'none', 'fit-content', 'var(--hf-radius-sm)',
        'calc(100vh - 200px)', 'calc((100% - 16px) / 2)', 'min(92vw, 520px)', 'max(320px, 40vw)',
        'clamp(280px, 40vw, 560px)', 'calc(var(--hf-topbar-h) + 8px)', '999px',
    ];

    foreach ($validos as $valor) {
        expect(CssValue::dimension($valor, 'RESPALDO'))->toBe($valor, "dimension rechazó «{$valor}».");
    }

    expect(CssValue::dimension(' 320px ', 'RESPALDO'))->toBe('320px');
    expect(CssValue::dimension(320, 'RESPALDO'))->toBe('320');
});

it('dimension cae al respaldo ante cualquier cosa que abra otra declaración', function () {
    $hostiles = [
        '10px;background:url(https://evil.test/x)', '10px;position:fixed', '1px" onmouseover="alert(1)',
        'url(https://evil.test/x)', 'expression(alert(1))', 'calc(1px', '1px)', '10px/*', '*/10px', '10px !important',
        'var(--x);color:red', '1px}body{display:none', '<script>', '10px\\3b color:red', 'attr(data-x)',
        'env(safe-area-inset-top)', 'image-set(x)', 'CALC(1px)', '#fff', 'a:b', str_repeat('1', 65), '', '   ',
        null, [], true,
    ];

    foreach ($hostiles as $valor) {
        expect(CssValue::dimension($valor, 'RESPALDO'))->toBe(
            'RESPALDO',
            'dimension dejó pasar '.json_encode($valor).'.'
        );
    }

    expect(CssValue::dimension('10px;color:red') === null)->toBeTrue('Sin respaldo, lo inválido tiene que ser null.');
});

it('color deja pasar hex, nombres, tokens y funciones de color, y nada más', function () {
    $validos = [
        '#fff', '#0b0f14', '#0b0f14cc', 'red', 'transparent', 'currentColor', 'var(--hf-accent)', 'rgb(10 20 30)',
        'rgba(10, 20, 30, .5)', 'hsl(210 40% 50%)', 'oklch(62% 0.19 255)', 'oklch(62% 0.19 255 / 50%)',
        'color-mix(in srgb, var(--hf-accent) 55%, transparent)',
    ];

    foreach ($validos as $valor) {
        expect(CssValue::color($valor, 'RESPALDO'))->toBe($valor, "color rechazó «{$valor}».");
    }

    $hostiles = [
        'red;background:url(https://evil.test/x)', 'url(https://evil.test/x)', 'red" onx="1', 'expression(1)',
        'var(--x);x:y', 'red/*', 'image(red)', 'rgb(1,2,3', str_repeat('a', 81), '', null,
    ];

    foreach ($hostiles as $valor) {
        expect(CssValue::color($valor, 'RESPALDO'))->toBe('RESPALDO', 'color dejó pasar '.json_encode($valor).'.');
    }
});

it('keyword solo devuelve una palabra de la lista', function () {
    $alineaciones = ['left', 'right', 'center', 'start', 'end', 'justify'];

    expect(CssValue::keyword('right', $alineaciones))->toBe('right');
    expect(CssValue::keyword(' RIGHT ', $alineaciones))->toBe('right');
    expect(CssValue::keyword('left;background:red', $alineaciones) === null)->toBeTrue();
    expect(CssValue::keyword('left;background:red', $alineaciones, 'left'))->toBe('left');
    expect(CssValue::keyword(null, $alineaciones) === null)->toBeTrue();
    expect(CssValue::keyword(['left'], $alineaciones) === null)->toBeTrue();
});

it('pixels devuelve un entero acotado o el respaldo', function () {
    expect(CssValue::pixels(96, 10))->toBe(96);
    expect(CssValue::pixels('64', 10))->toBe(64);
    expect(CssValue::pixels(' 64 ', 10))->toBe(64);
    expect(CssValue::pixels(63.6, 10))->toBe(64);

    foreach (['96;background:url(x)', 'abc', null, '-5', '1e3', [], true, '123456'] as $valor) {
        expect(CssValue::pixels($valor, 10))->toBe(10, 'pixels dejó pasar '.json_encode($valor).'.');
    }

    expect(CssValue::pixels(0, 10))->toBe(1);
    expect(CssValue::pixels(-3, 10))->toBe(1);
    expect(CssValue::pixels(99999, 10))->toBe(4096);
    expect(CssValue::pixels(2000, 10, 16, 1024))->toBe(1024);
});
```

### Test — `tests/CatalogoDeIconosTest.php` (escribirlo primero, tal cual)

```php
<?php

use Hefesto\Ui\Support\Icon;
use Illuminate\Contracts\Support\Htmlable;
use Illuminate\Support\HtmlString;
use Illuminate\View\ComponentSlot;

/*
 * H-03 de la auditoría del 2026-11-29. Seis componentes imprimían la prop `icon`
 * con un eco crudo. Ahora una cadena es un NOMBRE de este catálogo; el SVG propio
 * viaja como Htmlable (ranura o HtmlString), y el HTML dentro de la cadena es un
 * camino deprecado que solo deja pasar un dibujo plano.
 */

/** Los 24 nombres acordados. */
function nombresDelCatalogo(): array
{
    return [
        'arrow-left', 'arrow-right', 'calendar', 'check', 'chevron-down', 'chevron-left', 'chevron-right', 'chevron-up',
        'download', 'file', 'filter', 'home', 'inbox', 'info', 'menu', 'more', 'pencil', 'plus', 'printer', 'search',
        'trash', 'user', 'warning', 'x',
    ];
}

it('el catálogo trae exactamente los 24 dibujos acordados', function () {
    $nombres = Icon::names();
    sort($nombres);

    expect($nombres)->toBe(nombresDelCatalogo());
    expect(Icon::svg('no-existe') === null)->toBeTrue('Un nombre que no está en el catálogo tiene que dar null.');
});

it('cada dibujo es un SVG de trazo, propio y simple, sin nada ejecutable', function () {
    foreach (Icon::names() as $nombre) {
        $svg = (string) Icon::svg($nombre, 18);

        expect(Icon::isPlainSvg($svg))->toBeTrue("«{$nombre}» no pasa la gramática de dibujo plano.");

        foreach (['<svg ', 'viewBox="0 0 24 24"', 'fill="none"', 'stroke="currentColor"', 'width="18"', 'height="18"', 'aria-hidden="true"'] as $aguja) {
            expect(str_contains($svg, $aguja))->toBeTrue("«{$nombre}» no trae {$aguja}.");
        }

        $figuras = preg_match_all('/<(path|circle|ellipse|rect|line|polyline|polygon)\b/', $svg);
        expect($figuras >= 1 && $figuras <= 4)->toBeTrue("«{$nombre}» tiene {$figuras} figuras: van de 1 a 4.");

        preg_match_all('/\sd="([^"]*)"/', $svg, $trazos);

        foreach ($trazos[1] as $d) {
            expect(preg_match('/[CcSsQqTt]/', $d))->toBe(0, "«{$nombre}» usa curvas Bézier: el catálogo es de trazos simples.");
            expect(strlen($d) <= 160)->toBeTrue("«{$nombre}» tiene un trazo de ".strlen($d).' caracteres.');
        }
    }

    $dibujos = array_map(fn (string $n) => Icon::svg($n), Icon::names());
    expect(count(array_unique($dibujos)))->toBe(count($dibujos), 'Hay dos nombres con el mismo dibujo.');
});

it('el tamaño del dibujo se acota entre 8 y 96', function () {
    expect(str_contains((string) Icon::svg('search', 0), 'width="8" height="8"'))->toBeTrue();
    expect(str_contains((string) Icon::svg('search', 9999), 'width="96" height="96"'))->toBeTrue();
    expect(str_contains((string) Icon::svg('search'), 'width="16" height="16"'))->toBeTrue();
});

it('resolve: un nombre da el dibujo, y un Htmlable o una ranura pasan tal cual', function () {
    $porNombre = Icon::resolve('search', 15);
    expect($porNombre)->toBeInstanceOf(Htmlable::class);
    expect($porNombre->toHtml())->toBe(Icon::svg('search', 15));
    expect(Icon::resolve('  search  ', 15)?->toHtml())->toBe(Icon::svg('search', 15));

    expect(Icon::resolve(new HtmlString('<svg data-propio="1"></svg>'))?->toHtml())->toBe('<svg data-propio="1"></svg>');
    expect(Icon::resolve(new ComponentSlot('<svg data-ranura="1"></svg>'))?->toHtml())->toBe('<svg data-ranura="1"></svg>');
});

it('resolve: lo que no es nombre ni marcado declarado no dibuja nada', function () {
    $nada = [
        null, '', '   ', false, true, 0, 15, [], new stdClass, 'no-existe', 'Search',
        new HtmlString(''), new HtmlString("  \n"), new ComponentSlot('   '),
    ];

    foreach ($nada as $valor) {
        expect(Icon::resolve($valor) === null)->toBeTrue('resolve dibujó algo para '.json_encode($valor).'.');
    }
});

it('la gramática de dibujo plano acepta los SVG de trazo habituales', function () {
    foreach (iconosPlanos() as $n => $svg) {
        expect(Icon::isPlainSvg($svg))->toBeTrue("El SVG plano #{$n} se rechazó: {$svg}");
    }

    expect(Icon::isPlainSvg('<svg transform="rotate(45)"></svg>'))->toBeTrue();
});

it('la gramática de dibujo plano rechaza todo lo demás', function () {
    foreach (iconosHostiles() as $n => $html) {
        expect(Icon::isPlainSvg($html))->toBeFalse('El vector hostil #'.$n.' pasó: '.json_encode(substr($html, 0, 80)));
    }

    expect(Icon::isPlainSvg(''))->toBeFalse();
});

it('HTML en la cadena: un dibujo plano pasa y avisa; lo hostil no dibuja nada', function () {
    $plano = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor"><path d="M4 12h16"/></svg>';
    $resuelto = null;

    $avisos = avisosDeDeprecacion(function () use ($plano, &$resuelto) {
        $resuelto = Icon::resolve($plano);
    });

    expect($resuelto?->toHtml())->toBe($plano, 'El dibujo plano no salió tal cual entró.');
    expect(count($avisos))->toBe(1, 'El camino deprecado no avisó exactamente una vez.');
    expect(str_starts_with($avisos[0], 'hefesto-ui:'))->toBeTrue('El aviso no dice de dónde viene.');

    foreach (iconosHostiles() as $n => $html) {
        $resuelto = 'sin tocar';

        avisosDeDeprecacion(function () use ($html, &$resuelto) {
            $resuelto = Icon::resolve($html);
        });

        expect($resuelto === null)->toBeTrue('resolve dibujó el vector hostil #'.$n.': '.json_encode(substr($html, 0, 80)));
    }

    expect(avisosDeDeprecacion(fn () => Icon::resolve('search')))->toBe([], 'Un nombre del catálogo no tiene por qué avisar.');
    expect(avisosDeDeprecacion(fn () => Icon::resolve(new HtmlString('<svg></svg>'))))->toBe([], 'Un Htmlable no tiene por qué avisar.');
});
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-iconos-y-urls-seguras 1 --rojo 'vendor/bin/pest tests/UrlSeguraTest.php tests/ValorCssTest.php tests/CatalogoDeIconosTest.php'`
- Verde: `bash $S/verificar.sh ui-iconos-y-urls-seguras 1 'vendor/bin/pest tests/UrlSeguraTest.php tests/ValorCssTest.php tests/CatalogoDeIconosTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinBaselineTest.php'`
  → todo verde.
- `bash $S/verificar.sh ui-iconos-y-urls-seguras 1 './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores, sin
  `ignoreErrors` nuevos y sin baseline.

**Criterios de aceptación:** los tres archivos pasan; PHPStan nivel 8 limpio sobre `src/`; ninguna de las tres
clases lee `config()`, `request()` ni escribe en el log; ningún componente cambia todavía.

## Tarea 2 — Los seis componentes dibujan por nombre y dejan de imprimir la prop

**Archivos:** `resources/views/components/{button,dropdown-item,input,nav-item,nav-grupo,empty-state,nav-menu}.blade.php`,
`tests/IconosSinHtmlCrudoTest.php` (nuevo), `tests/CabeceraDeTablaTest.php` (solo `:350-353`).

**Contrato:**

- En cada uno de los seis, el icono se obtiene con `\Hefesto\Ui\Support\Icon::resolve(…, N)` y se imprime con
  `{{ }}` (un `Htmlable` no se vuelve a escapar). **No queda ningún `{!!` que imprima `$icon`, `$icono` ni
  `$resolvedIcon`.** Tamaño `N`: `button` 15, `dropdown-item` 15, `input` 16, `nav-item` 18, `nav-grupo` 18,
  `empty-state` 24.
- Si `resolve` devuelve `null`, el `<span>` contenedor **no se emite**.
- `button`: el icono se resuelve en la misma línea donde se imprime (o antes de `$base`). `$base = …;` sigue
  siendo la última sentencia del `@php` (candado de `AjustesDeCuentaTest.php:621`).
- `input`: el `padding-left:36px` de `:119` depende del icono **resuelto**, no de `$icon`. El comentario de
  `:64-75` se reescribe: ya no hay eco crudo.
- `empty-state`: los dibujos por defecto salen del catálogo (`inbox` para `mode="no-data"`, `search` para el
  resto), a 24. Un icono que no resuelve cae en el dibujo por defecto del modo. Las variables `$magnifier` y
  `$tray` (`:33-34`) desaparecen.
- `nav-menu`: no cambia de comportamiento (sigue pasando `$nodo['icono']`); se corrige el comentario de `:127`
  para decir que `icono` es un nombre del catálogo o un `HtmlString`.
- Los comentarios de las props (`button:5`, `dropdown-item:3`, `input:7`, `nav-item:3`, `nav-grupo:8-10`,
  `empty-state:4`) pasan a decir «nombre del catálogo; SVG propio por la ranura». Son la descripción que
  `npm run registro` escribe en `registry.json`.
- `tests/CabeceraDeTablaTest.php:350-353`: el SVG de la prueba deja de ir en la prop (era justo el camino que se
  depreca, y `data-mio` no es un atributo de dibujo) y va por la ranura. El resto de la prueba no cambia:

```php
    $html = vacioHtml(
        'title="Sin patentes" description="Todavía no se ingresa ninguna."',
        '<x-slot:icon><svg data-mio></svg></x-slot:icon> <p data-slot>Detalle adicional</p><x-slot:actions><button type="button">Crear</button></x-slot:actions>'
    );
```

**Test — `tests/IconosSinHtmlCrudoTest.php` (escribirlo primero, tal cual):**

```php
<?php

use Hefesto\Ui\Support\Icon;
use Illuminate\Support\HtmlString;

/*
 * H-03: `button`, `dropdown-item`, `input`, `nav-item`, `nav-grupo` y `empty-state`
 * imprimían la prop del icono con un eco crudo, y `nav-menu` les pasaba el `icono`
 * de un arreglo de datos. Un valor que no escribió el desarrollador era XSS.
 */

/** nombre => [Blade, tamaño del dibujo, cuántos <svg> salen con icono, cuántos sin icono]. */
function componentesConIcono(): array
{
    return [
        'button' => ['<x-hefesto::button :icon="$i">Guardar</x-hefesto::button>', 15, 1, 0],
        'dropdown-item' => ['<x-hefesto::dropdown-item :icon="$i">Editar</x-hefesto::dropdown-item>', 15, 1, 0],
        'input' => ['<x-hefesto::input label="RUT" name="rut" :icon="$i" />', 16, 1, 0],
        'nav-item' => ['<x-hefesto::nav-item href="/inicio" :icon="$i">Inicio</x-hefesto::nav-item>', 18, 1, 0],
        // El cheurón del grupo es un <svg> propio del componente.
        'nav-grupo' => ['<x-hefesto::nav-grupo titulo="Operaciones" :icono="$i">Contenido</x-hefesto::nav-grupo>', 18, 2, 1],
        // El vacío siempre dibuja algo: sin icono válido, el dibujo por defecto del modo.
        'empty-state' => ['<x-hefesto::empty-state :icon="$i" />', 24, 1, 1],
        'nav-menu (enlace)' => ['<x-hefesto::nav-menu :items="[[\'etiqueta\' => \'Inicio\', \'href\' => \'/\', \'icono\' => $i]]" />', 18, 1, 0],
        'nav-menu (grupo)' => ['<x-hefesto::nav-menu :items="[[\'etiqueta\' => \'Operaciones\', \'icono\' => $i, \'items\' => [[\'etiqueta\' => \'Rondas\', \'href\' => \'/rondas\']]]]" />', 18, 2, 1],
    ];
}

/** nombre => Blade con un %s donde va el contenido de la ranura del icono. */
function componentesConRanuraDeIcono(): array
{
    return [
        'button' => '<x-hefesto::button><x-slot:icon>%s</x-slot:icon> Guardar</x-hefesto::button>',
        'dropdown-item' => '<x-hefesto::dropdown-item><x-slot:icon>%s</x-slot:icon> Editar</x-hefesto::dropdown-item>',
        'input' => '<x-hefesto::input label="RUT" name="rut"><x-slot:icon>%s</x-slot:icon></x-hefesto::input>',
        'nav-item' => '<x-hefesto::nav-item href="/inicio"><x-slot:icon>%s</x-slot:icon> Inicio</x-hefesto::nav-item>',
        'nav-grupo' => '<x-hefesto::nav-grupo titulo="Operaciones"><x-slot:icono>%s</x-slot:icono> Contenido</x-hefesto::nav-grupo>',
        'empty-state' => '<x-hefesto::empty-state><x-slot:icon>%s</x-slot:icon> Detalle</x-hefesto::empty-state>',
    ];
}

/** Los vectores que se prueban contra cada componente entero (la lista completa va contra Icon). */
function iconosHostilesBreves(): array
{
    return [
        '<svg onload=alert(1)></svg>',
        '<img src=x onerror=alert(1)>',
        '<script>alert(1)</script>',
        '<svg viewBox="0 0 24 24"><path d="M1 1" onclick="alert(1)"/></svg>',
        '<svg><a href="javascript:alert(1)"><path d="M0 0"/></a></svg>',
        '<svg><foreignObject><img src=x onerror=alert(1)></foreignObject></svg>',
        '<svg><use href="//evil.test/x.svg#a"/></svg>',
        '<svg viewBox="0 0 24 24"></svg><img src=x onerror=alert(1)>',
        'search<svg onload=alert(1)>',
    ];
}

it('un nombre del catálogo dibuja el icono del kit', function (string $blade, int $tamano, int $conIcono, int $sinIcono) {
    $html = htmlSinEstilos($blade, ['i' => 'pencil']);

    expect(str_contains($html, (string) Icon::svg('pencil', $tamano)))->toBeTrue(
        "No aparece el dibujo «pencil» a {$tamano}px."
    );
    expect(substr_count($html, '<svg'))->toBe($conIcono);
})->with(componentesConIcono());

it('el HTML hostil en la prop no llega a la página', function (string $blade, int $tamano, int $conIcono, int $sinIcono) {
    foreach (iconosHostilesBreves() as $vector) {
        $html = '';
        avisosDeDeprecacion(function () use ($blade, $vector, &$html) {
            $html = htmlSinEstilos($blade, ['i' => $vector]);
        });

        foreach (['alert(1)', 'onload', 'onerror', '<script', '<img', 'evil.test', 'javascript:'] as $huella) {
            expect(str_contains($html, $huella))->toBeFalse("«{$huella}» llegó al HTML con el vector {$vector}");
        }

        expect(substr_count($html, '<svg'))->toBe($sinIcono, "Quedó un <svg> de más con el vector {$vector}");
    }
})->with(componentesConIcono());

it('la forma literal del atributo tampoco pasa', function () {
    $html = '';
    avisosDeDeprecacion(function () use (&$html) {
        $html = htmlSinEstilos('<x-hefesto::button icon="<svg onload=alert(1)></svg>">Guardar</x-hefesto::button>');
    });

    expect(str_contains($html, 'onload'))->toBeFalse('`icon="<svg onload=…>"` escrito en la vista llegó al HTML.');
    expect(str_contains($html, 'Guardar'))->toBeTrue();
});

it('sin icono válido no queda un contenedor vacío, y el vacío cae en su dibujo por defecto', function (string $blade, int $tamano, int $conIcono, int $sinIcono) {
    foreach ([null, '', 'no-existe'] as $valor) {
        expect(substr_count(htmlSinEstilos($blade, ['i' => $valor]), '<svg'))->toBe($sinIcono);
    }
})->with(componentesConIcono());

it('empty-state toma sus dibujos por defecto del catálogo', function () {
    $hostil = '';
    avisosDeDeprecacion(function () use (&$hostil) {
        $hostil = htmlSinEstilos('<x-hefesto::empty-state :icon="$i" />', ['i' => '<svg onload=alert(1)></svg>']);
    });

    expect(str_contains($hostil, (string) Icon::svg('search', 24)))->toBeTrue('Un icono rechazado no cayó en el dibujo por defecto.');
    expect(str_contains(htmlSinEstilos('<x-hefesto::empty-state />'), (string) Icon::svg('search', 24)))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::empty-state mode="no-data" />'), (string) Icon::svg('inbox', 24)))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::empty-state mode="no-matches" />'), (string) Icon::svg('search', 24)))->toBeTrue();
});

it('la ranura sigue siendo el camino del SVG propio', function (string $blade) {
    $propio = '<svg data-propio="1" viewBox="0 0 24 24"><path d="M4 12h16"/></svg>';

    expect(str_contains(htmlSinEstilos(sprintf($blade, $propio)), $propio))->toBeTrue(
        'El SVG de la ranura no salió tal cual lo escribió el desarrollador.'
    );
})->with(componentesConRanuraDeIcono());

it('una ranura en blanco se trata como «sin icono»', function () {
    $sinIcono = array_map(fn (array $fila) => $fila[3], componentesConIcono());

    foreach (componentesConRanuraDeIcono() as $nombre => $blade) {
        $html = htmlSinEstilos(sprintf($blade, '   '));

        expect(substr_count($html, '<svg'))->toBe($sinIcono[$nombre], "«{$nombre}» dejó un hueco con la ranura en blanco.");
    }
});

it('un Htmlable pasa tal cual, también dentro de los datos de nav-menu', function (string $blade) {
    $html = htmlSinEstilos($blade, ['i' => new HtmlString('<svg data-propio="1"></svg>')]);

    expect(str_contains($html, '<svg data-propio="1"></svg>'))->toBeTrue('El HtmlString no llegó al HTML.');
})->with(componentesConIcono());

it('el SVG plano en la cadena sigue dibujándose, con aviso de deprecación', function (string $blade) {
    $plano = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor"><path d="M4 12h16"/></svg>';
    $html = '';

    $avisos = avisosDeDeprecacion(function () use ($blade, $plano, &$html) {
        $html = htmlSinEstilos($blade, ['i' => $plano]);
    });

    expect(str_contains($html, $plano))->toBeTrue('Una vista que ya pasaba un SVG de trazo perdió su icono.');
    expect(count($avisos) >= 1)->toBeTrue('El camino deprecado no avisó.');
    expect(str_starts_with($avisos[0], 'hefesto-ui:'))->toBeTrue();
})->with(componentesConIcono());

it('el campo solo deja el hueco del icono cuando hay icono', function () {
    expect(str_contains(htmlSinEstilos('<x-hefesto::input label="RUT" name="rut" icon="search" />'), 'padding-left:36px'))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::input label="RUT" name="rut" />'), 'padding-left:36px'))->toBeFalse();
    expect(str_contains(htmlSinEstilos('<x-hefesto::input label="RUT" name="rut" icon="no-existe" />'), 'padding-left:36px'))->toBeFalse();
    expect(str_contains(htmlSinEstilos('<x-hefesto::input label="RUT" name="rut"><x-slot:icon>   </x-slot:icon></x-hefesto::input>'), 'padding-left:36px'))->toBeFalse();
});

it('en todo el paquete, los únicos ecos crudos son el nonce y dos tablas fijas de glifos', function () {
    $permitidos = [
        '*' => ['\Hefesto\Ui\Support\Nonce::attr()'],
        'alert' => ['$glifo'],
        'pantalla-resultado' => ['$dibujos[$tonoResuelto]'],
    ];
    $fuera = [];

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $ruta) {
        $nombre = basename($ruta, '.blade.php');
        $fuente = (string) preg_replace(['/\{\{--.*?--\}\}/s', '#/\*.*?\*/#s'], '', (string) file_get_contents($ruta));

        preg_match_all('/\{!!\s*(.*?)\s*!!\}/s', $fuente, $ecos);

        foreach ($ecos[1] as $expresion) {
            if (! in_array($expresion, array_merge($permitidos['*'], $permitidos[$nombre] ?? []), true)) {
                $fuera[] = "{$nombre}: {$expresion}";
            }
        }
    }

    expect($fuera)->toBe([], "Hay ecos crudos que no están en la lista:\n  ".implode("\n  ", $fuera));
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-iconos-y-urls-seguras 2 --rojo 'vendor/bin/pest tests/IconosSinHtmlCrudoTest.php'`
- Verde: `bash $S/verificar.sh ui-iconos-y-urls-seguras 2 'vendor/bin/pest tests/IconosSinHtmlCrudoTest.php tests/CabeceraDeTablaTest.php tests/AjustesDeCuentaTest.php tests/NavegacionDeclarativaTest.php tests/AlertaRolEIconoTest.php tests/ComponentesRenderTest.php tests/ComponentesFormularioTest.php tests/ComponentesNavegacionTest.php tests/TodosRendericanTest.php tests/PlantillasCompilanTest.php tests/GeneraVitrinaTest.php'`
  → todo verde.

**Criterios de aceptación:** los tests pasan; `CabeceraDeTablaTest` solo cambia en esas cuatro líneas;
`AjustesDeCuentaTest` pasa sin tocarse; un componente sin icono rinde el mismo HTML que antes (salvo los dibujos
por defecto de `empty-state`, que ahora llevan `stroke-width="1.8"` y los atributos del catálogo).

## Tarea 3 — Todo destino pasa por `SafeUrl`, también en Alpine

**Archivos:** los 23 componentes de la tabla de abajo, `tests/EnlacesSegurosTest.php` (nuevo).
`tests/AsistenteDePasosTest.php`, `tests/GuardiaDeSesionTest.php`, `tests/ComponentesDatosTest.php`,
`tests/RotuloDelAtajoTest.php` y `tests/SolapasDeRutaTest.php` **no se tocan**: tienen que seguir pasando.

**Contrato:** el valor se valida **una vez, al principio del `@php` del componente** (o donde se calcula), y todo
lo que viene después —atributos, `@js(...)`, condiciones— usa el valor ya validado. `C` = `SafeUrl::check()`;
`H(x)` = `SafeUrl::href(valor, x)`.

| Componente | Valor | Regla | Si se rechaza |
|---|---|---|---|
| `button` | `href` | `C`, como **primera sentencia** del `@php` | se rinde `<button>` (la rama «sin href» que ya existe) |
| `dropdown-item` | `href` | `C` | se rinde `<button>` |
| `nav-item` | `href` | `H('#')` | `href="#"` |
| `empty-state` | `actionHref` | `C` | no se ofrece la acción |
| `record-item` | `href` | `C` (→ `''` en `$destino`) | el título es texto |
| `breadcrumb` | `items[].url` | `C` (→ `''`) | la miga es texto |
| `tabs-ruta` | `items[].href` | `C` (→ `''`) | la solapa no se dibuja (regla de `:61`) |
| `stepper` | `steps[].href` | `C`; **se borra** la expresión regular de `:106` | el paso no es enlace |
| `asistente` | `prevHref`, `action` | `C`; **se borra** la expresión regular de `:245` | sin enlace «Anterior»; sin atributo `action` |
| `pantalla-resultado` | `printHref`, `exitHref` | `C` | no se ofrece ese botón |
| `pantalla-bloqueo` | `accion`, `otroUrl` | `C` | sin `action`; sin salida |
| `formulario-tramite` | `action`, `cancelHref` | `C` | sin `action`; sin «Cancelar» |
| `filter-bar`, `selector-tema` | `action` | `C` | sin atributo `action` |
| `ajustes-cuenta` | `sessionsAction`, `dangerAction` | `C` | la rama «sin ella no hay botón» que ya existe |
| `sesion-guardia` | `renovarUrl`, `salirUrl`, `ingresarUrl` | `C` | la rama «sin esa URL» que ya existe |
| `brand-bar`, `brand-footer` | `$inicio` | `H('/')` | `href="/"` |
| `error-page` | `home` | `H('/')` antes de pasarlo al botón | `href="/"` |
| `skip-link` | `target` | `H('#hf-contenido')` | `href="#hf-contenido"` |
| `pagination` | cada `$link($p)` | `H('#')` | `href="#"` |
| `data-table` | cada `$sortUrl(...)` | `H('#')` | `href="#"` |
| `agenda-horas` | cada `$mesUrl(...)` | `C` en `:210-213` | la rama «sin `mesUrl`» que ya existe |
| `command-palette` | `items[].url` | `C` al armar `$itemsJson` (`:14-17`); además `segura()` en Alpine | el ítem queda sin destino |

`nav-menu` no cambia: delega en `nav-item`.

**`command-palette`, parte de Alpine** (`:36-50`, `:124`):

- El `x-data` gana un método `segura(u)`: devuelve `u` solo si es una cadena no vacía y
  `new URL(u, document.baseURI).protocol` es `http:`, `https:`, `mailto:` o `tel:`; si no, o si `new URL` lanza,
  devuelve `null`.
- `:124` pasa a `:href="segura(item.url) || '#'"`.
- `go()` navega solo si `segura(r.url)` da un destino. `window.location.href=r.url` desaparece.
- Ningún texto del anfitrión entra en una expresión de Alpine (regla de `file-dropzone`); el JSON sigue yendo por
  `{{ }}`. No se agrega ningún `<script>`.

**Test — `tests/EnlacesSegurosTest.php` (escribirlo primero, tal cual):**

```php
<?php

/*
 * H-19: `{{ }}` escapa HTML pero no mira el esquema. Un `javascript:` llegaba al
 * `href` o al `action` de 24 componentes, y el filtro de `stepper` y `asistente`
 * se saltaba con un tabulador en medio de la palabra.
 */

/** Cada sumidero de URL del paquete, con `$u` donde va el destino. */
function sumiderosDeUrl(): array
{
    return [
        'button' => ['<x-hefesto::button :href="$u">Ir</x-hefesto::button>'],
        'dropdown-item' => ['<x-hefesto::dropdown-item :href="$u">Ir</x-hefesto::dropdown-item>'],
        'nav-item' => ['<x-hefesto::nav-item :href="$u">Ir</x-hefesto::nav-item>'],
        'nav-menu' => ['<x-hefesto::nav-menu :items="[[\'etiqueta\' => \'A\', \'href\' => $u]]" />'],
        'empty-state' => ['<x-hefesto::empty-state :action-href="$u" />'],
        'record-item' => ['<x-hefesto::record-item :href="$u"><x-slot:title>Aviso de corte</x-slot:title></x-hefesto::record-item>'],
        'breadcrumb' => ['<x-hefesto::breadcrumb :items="[[\'label\' => \'Inicio\', \'url\' => $u], [\'label\' => \'Actual\']]" />'],
        'tabs-ruta' => ['<x-hefesto::tabs-ruta :items="[[\'etiqueta\' => \'A\', \'href\' => $u], [\'etiqueta\' => \'B\', \'href\' => \'/b\']]" />'],
        'stepper' => ['<x-hefesto::stepper :steps="[[\'label\' => \'Uno\', \'href\' => $u], \'Dos\']" :current="1" />'],
        'asistente' => ['<x-hefesto::asistente :steps="[\'Uno\', \'Dos\']" :current="1" :action="$u" :prev-href="$u">x</x-hefesto::asistente>'],
        'pantalla-resultado' => ['<x-hefesto::pantalla-resultado title="Listo" :print-href="$u" :exit-href="$u" />'],
        'pantalla-bloqueo (post)' => ['<x-hefesto::pantalla-bloqueo nombre="María Soto" :accion="$u" :otro-url="$u" />'],
        'pantalla-bloqueo (get)' => ['<x-hefesto::pantalla-bloqueo nombre="María Soto" :otro-url="$u" otro-metodo="get" />'],
        'formulario-tramite' => ['<x-hefesto::formulario-tramite title="Solicitud" :action="$u" :cancel-href="$u" :csrf="false">x</x-hefesto::formulario-tramite>'],
        'filter-bar' => ['<x-hefesto::filter-bar :action="$u">x</x-hefesto::filter-bar>'],
        'selector-tema' => ['<x-hefesto::selector-tema :action="$u" />'],
        'ajustes-cuenta' => ['<x-hefesto::ajustes-cuenta :sessions="[[\'id\' => \'s1\', \'device\' => \'Firefox\', \'detail\' => \'Rancagua\', \'current\' => false]]" :sessions-action="$u" :danger-action="$u" danger-word="ELIMINAR" />'],
        'sesion-guardia' => ['<x-hefesto::sesion-guardia expira-en="2026-09-13T15:30:00-03:00" :renovar-url="$u" :salir-url="$u" :ingresar-url="$u" />'],
        'brand-bar' => ['<x-hefesto::brand-bar :home="$u" />'],
        'brand-footer' => ['<x-hefesto::brand-footer :home="$u" />'],
        'error-page' => ['<x-hefesto::error-page :home="$u" />'],
        'skip-link' => ['<x-hefesto::skip-link :target="$u" />'],
        'pagination' => ['<x-hefesto::pagination :current="2" :total="3" :url="fn ($p) => $u" />'],
        'data-table' => ['<x-hefesto::data-table :columns="[[\'label\' => \'Folio\', \'sort\' => \'folio\']]" :sort-url="fn ($k, $d) => $u"><tr><td>1</td></tr></x-hefesto::data-table>'],
        'agenda-horas' => ['<x-hefesto::agenda-horas mes="2026-09" :mes-url="fn ($m) => $u" />'],
        'command-palette' => ['<x-hefesto::command-palette :items="[[\'label\' => \'A\', \'url\' => $u]]" />'],
    ];
}

/** El fuente de un componente sin comentarios de Blade ni de bloque. */
function fuenteSinComentariosDe(string $ruta): string
{
    return (string) preg_replace(['/\{\{--.*?--\}\}/s', '#/\*.*?\*/#s'], '', (string) file_get_contents($ruta));
}

it('ningún sumidero deja pasar un esquema ejecutable', function (string $blade) {
    foreach (urlsHostiles() as $url) {
        $html = htmlSinEstilos($blade, ['u' => $url]);

        expect(str_contains($html, 'alert(1)'))->toBeFalse(
            'El destino '.json_encode($url).' llegó al HTML.'
        );
        expect((bool) preg_match('/(?:javascript|vbscript)\s*:/i', $html))->toBeFalse();
    }
})->with(sumiderosDeUrl());

it('un destino legítimo llega intacto a cada sumidero', function (string $blade) {
    $html = htmlSinEstilos($blade, ['u' => '/clientes?x=1#y']);

    expect(str_contains($html, '/clientes?x=1#y'))->toBeTrue('El destino legítimo se perdió.');
})->with(sumiderosDeUrl());

it('el botón conserva http, https, mailto, tel, relativas, anclas y //host', function () {
    $casos = [
        'https://ejemplo.cl/a?b=1&c=2' => 'href="https://ejemplo.cl/a?b=1&amp;c=2"',
        'http://localhost:8000/x' => 'href="http://localhost:8000/x"',
        'mailto:persona@ejemplo.cl' => 'href="mailto:persona@ejemplo.cl"',
        'tel:+56912345678' => 'href="tel:+56912345678"',
        '/clientes' => 'href="/clientes"',
        'clientes/4' => 'href="clientes/4"',
        '?page=2' => 'href="?page=2"',
        '#ancla' => 'href="#ancla"',
        '//cdn.ejemplo.cl/x.pdf' => 'href="//cdn.ejemplo.cl/x.pdf"',
        '  /con-espacios  ' => 'href="/con-espacios"',
    ];

    foreach ($casos as $url => $esperado) {
        $html = htmlSinEstilos('<x-hefesto::button :href="$u">Ir</x-hefesto::button>', ['u' => $url]);

        expect(str_contains($html, '<a') && str_contains($html, $esperado))->toBeTrue(
            "Con «{$url}» el botón no rinde {$esperado}."
        );
    }

    // Una entidad no es un esquema: queda como ruta relativa y `{{ }}` la sigue escapando.
    $entidad = htmlSinEstilos('<x-hefesto::button :href="$u">Ir</x-hefesto::button>', ['u' => 'javascript&colon;alert(1)']);
    expect(str_contains($entidad, 'href="javascript&amp;colon;alert(1)"'))->toBeTrue();
});

it('un destino rechazado degrada sin dejar un enlace roto', function () {
    $u = ['u' => "java\tscript:alert(1)"];
    $sinAncla = fn (string $html) => preg_match('/<a\b/', $html) === 0;

    $boton = htmlSinEstilos('<x-hefesto::button :href="$u">Ir</x-hefesto::button>', $u);
    expect(str_contains($boton, '<button') && $sinAncla($boton) && ! str_contains($boton, 'href='))->toBeTrue(
        'El botón con destino rechazado no cayó en <button>.'
    );

    $item = htmlSinEstilos('<x-hefesto::dropdown-item :href="$u">Ir</x-hefesto::dropdown-item>', $u);
    expect(str_contains($item, '<button') && $sinAncla($item))->toBeTrue('El ítem con destino rechazado no cayó en <button>.');

    expect(str_contains(htmlSinEstilos('<x-hefesto::nav-item :href="$u">Ir</x-hefesto::nav-item>', $u), 'href="#"'))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::brand-bar :home="$u" />', $u), 'href="/"'))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::brand-footer :home="$u" />', $u), 'href="/"'))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::error-page :home="$u" />', $u), 'href="/"'))->toBeTrue();
    expect(str_contains(htmlSinEstilos('<x-hefesto::skip-link :target="$u" />', $u), 'href="#hf-contenido"'))->toBeTrue();

    expect($sinAncla(htmlSinEstilos('<x-hefesto::empty-state :action-href="$u" />', $u)))->toBeTrue(
        'El vacío ofrece una acción que no lleva a ninguna parte.'
    );

    $ficha = htmlSinEstilos('<x-hefesto::record-item :href="$u"><x-slot:title>Aviso de corte</x-slot:title></x-hefesto::record-item>', $u);
    expect($sinAncla($ficha) && str_contains($ficha, 'Aviso de corte'))->toBeTrue('La ficha perdió el título o dejó un enlace.');

    $solapas = htmlSinEstilos('<x-hefesto::tabs-ruta :items="[[\'etiqueta\' => \'Hostil\', \'href\' => $u], [\'etiqueta\' => \'Sana\', \'href\' => \'/b\']]" />', $u);
    expect(str_contains($solapas, 'href="/b"') && ! str_contains($solapas, 'Hostil'))->toBeTrue(
        'Una solapa sin destino válido no se dibuja; la sana sí.'
    );

    $tramite = htmlSinEstilos('<x-hefesto::formulario-tramite title="Solicitud" :action="$u" :cancel-href="$u" :csrf="false">x</x-hefesto::formulario-tramite>', $u);
    expect(str_contains($tramite, 'action=') || str_contains($tramite, 'hf-ftr__cancelar'))->toBeFalse(
        'El formulario conservó un action o un «Cancelar» sin destino válido.'
    );

    $guardia = htmlSinEstilos('<x-hefesto::sesion-guardia expira-en="2026-09-13T15:30:00-03:00" :renovar-url="$u" :salir-url="$u" :ingresar-url="$u" />', $u);
    expect(str_contains($guardia, 'action=') || str_contains($guardia, 'href='))->toBeFalse(
        'La guardia de sesión conservó un formulario o un enlace sin destino válido.'
    );
});

it('la paleta de comandos filtra sus destinos en el servidor y en Alpine', function () {
    $html = htmlSinEstilos('<x-hefesto::command-palette :items="$i" />', ['i' => [
        ['label' => 'Hostil', 'url' => 'javascript:alert(1)'],
        ['label' => 'Clientes', 'url' => '/clientes'],
        ['label' => 'Correo', 'url' => 'mailto:persona@ejemplo.cl'],
    ]]);

    expect(str_contains($html, 'alert(1)'))->toBeFalse('El destino hostil viaja en el JSON de la paleta.');
    expect(str_contains($html, 'Hostil') && str_contains($html, 'Clientes'))->toBeTrue('La paleta perdió un ítem: solo se le quita el destino.');
    expect(str_contains($html, 'mailto:persona@ejemplo.cl'))->toBeTrue();

    $fuente = fuenteSinComentariosDe(__DIR__.'/../resources/views/components/command-palette.blade.php');

    expect(str_contains($fuente, 'SafeUrl::check'))->toBeTrue('La paleta no valida sus destinos en el servidor.');
    expect(str_contains($fuente, ':href="item.url'))->toBeFalse('El enlace de Alpine sigue ligado a item.url sin filtrar.');
    expect((bool) preg_match('/:href="segura\(item\.url\)\s*\|\|\s*\'#\'"/', $fuente))->toBeTrue(
        'El enlace de la opción no pasa por segura().'
    );
    expect((bool) preg_match('/window\.location\.href\s*=\s*r\.url/', $fuente))->toBeFalse('go() sigue navegando a r.url sin filtrar.');
    expect((bool) preg_match('/go\(\)\s*\{[^}]*segura\(r\.url\)/', $fuente))->toBeTrue('go() no pasa por segura().');
    expect(str_contains($fuente, 'new URL('))->toBeTrue('segura() no usa el analizador de URL del navegador.');
});

it('queda una sola regla: stepper y asistente ya no llevan su propia expresión regular', function () {
    foreach (['stepper', 'asistente'] as $nombre) {
        $fuente = fuenteSinComentariosDe(__DIR__.'/../resources/views/components/'.$nombre.'.blade.php');

        expect(str_contains($fuente, 'javascript|vbscript'))->toBeFalse("«{$nombre}» conserva el filtro que se saltaba con un tabulador.");
        expect(str_contains($fuente, 'SafeUrl::'))->toBeTrue();
    }
});

it('todo componente que interpola un destino nombra a SafeUrl', function () {
    $delegan = ['nav-menu' => 'pasa `href` a nav-item, que es quien lo valida'];
    $sin = [];
    $vistos = 0;

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $ruta) {
        $nombre = basename($ruta, '.blade.php');
        $fuente = fuenteSinComentariosDe($ruta);

        if (preg_match('/\b(?:href|action|formaction)="\{\{|(?<![\w-]):href="/', $fuente) !== 1) {
            continue;
        }

        $vistos++;

        if (! isset($delegan[$nombre]) && ! str_contains($fuente, 'SafeUrl::')) {
            $sin[] = $nombre;
        }
    }

    expect($vistos >= 25)->toBeTrue("El candado solo vio {$vistos} componentes con destino: la expresión dejó de reconocerlos.");
    expect($sin)->toBe([], 'Interpolan un destino sin pasar por SafeUrl: '.implode(', ', $sin));
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-iconos-y-urls-seguras 3 --rojo 'vendor/bin/pest tests/EnlacesSegurosTest.php'`
- Verde: `bash $S/verificar.sh ui-iconos-y-urls-seguras 3 'vendor/bin/pest tests/EnlacesSegurosTest.php tests/AsistenteDePasosTest.php tests/GuardiaDeSesionTest.php tests/PantallaDeBloqueoTest.php tests/PantallaDeResultadoTest.php tests/FormularioDeTramiteTest.php tests/SelectorDeTemaTest.php tests/AjustesDeCuentaTest.php tests/MigasDeRutaTest.php tests/SolapasDeRutaTest.php tests/ListaDeRegistrosTest.php tests/AgendaDeHorasTest.php tests/RotuloDelAtajoTest.php tests/ComponentesDatosTest.php tests/ComponentesNavegacionTest.php tests/TablaAnchaYPaginacionTest.php tests/SkipLinkTest.php tests/FranjaDeMarcaTest.php tests/TodosRendericanTest.php tests/PlantillasCompilanTest.php'`
  → todo verde. Los bancos de navegador que esos archivos lancen también corren (no se aceptan saltados si
  `.venv-a11y` está instalado en el worktree).

**Criterios de aceptación:** los tests pasan; un destino legítimo rinde byte a byte el mismo `href`/`action` que
antes (salvo los espacios de los extremos); ningún componente lanza por un destino rechazado.

## Tarea 4 — Tamaños y colores validados, medido en el navegador, y documentado

**Archivos:** `resources/views/components/{skeleton,drawer,modal,popover,dropdown,app-shell,data-table,sortable-table,chart-donut,chart-bar,ring,combobox}.blade.php`,
`tests/DimensionesCssTest.php` (nuevo), `tests/navegador/iconos-y-urls.py` (nuevo),
`tests/IconosYUrlsNavegadorTest.php` (nuevo), `tests/GeneraVitrinaTest.php` (entradas `input`, `empty-state`,
`dropdown` y `nav-menu`; **no** la entrada `button`), `README.md`, `DESIGN.md` (§10), `SKILL.md`, `CHANGELOG.md`,
`docs/THIRD_PARTY_NOTICES.md`, `docs/PENDIENTE.md` (fila `:24`).

**Contrato de CSS** (`D` = `CssValue::dimension`, `P` = `CssValue::pixels`):

| Componente | Valor | Regla |
|---|---|---|
| `skeleton:11` | `width`, `height`, `rounded` | `D` con respaldo `100%`, `14px`, `var(--hf-radius-sm)` |
| `drawer:41` | `width` | `D(…, '400px')` |
| `modal:188` | `maxWidth` | `D(…, '480px')` |
| `popover:94` | `width` | `D(…, '320px')` |
| `dropdown:247` | `width` | `D(…, '220px')` |
| `app-shell:49` | `maxWidth` | `D(…, '1200px')` |
| `data-table:221` | `maxHeight` | `D(…)` sin respaldo: inválido ⇒ no se emite el `style` |
| `data-table:262` | `columns[].align` | `CssValue::keyword` con `left right center start end justify`; inválido ⇒ sin `style` |
| `sortable-table:329`, `:385` | `columns[].align` | la misma lista, respaldo `left` |
| `chart-donut:31` | `segments[].color` | `CssValue::color`, respaldo el color del tono (`$toneColor[...]`) |
| `chart-donut:38`, `:55` | `size` | `P(…, 150, 16, 1024)` |
| `chart-bar:32` | `height` | `P(…, 160, 16, 2048)` |
| `ring:52`, `:61` | `size` | `P(…, 96, 16, 1024)` |
| `combobox:294`, `:362` | nombre del ancla | el `id` saneado con `/[^A-Za-z0-9_-]+/` → `-` (como `popover:45`); el `id` HTML no cambia |

Solo cambia el valor interpolado: ningún selector, ninguna regla nueva, ningún `!important`. `spinner` no se toca.

**Test — `tests/DimensionesCssTest.php` (escribirlo primero, tal cual):**

```php
<?php

/*
 * H-19: los tamaños y colores que llegan por prop se interpolaban en `style`. Las
 * comillas ya iban escapadas; un «;» abría otra declaración.
 */

/** Cada sumidero de CSS del paquete, con `$v` donde va el valor. */
function sumiderosDeCss(): array
{
    return [
        'skeleton' => ['<x-hefesto::skeleton :width="$v" :height="$v" :rounded="$v" />'],
        'drawer' => ['<x-hefesto::drawer :width="$v">x</x-hefesto::drawer>'],
        'modal' => ['<x-hefesto::modal :max-width="$v">x</x-hefesto::modal>'],
        'popover' => ['<x-hefesto::popover label="Filtros" :width="$v">x</x-hefesto::popover>'],
        'dropdown' => ['<x-hefesto::dropdown :width="$v">x</x-hefesto::dropdown>'],
        'app-shell' => ['<x-hefesto::app-shell :system="\'Licencias\'" :max-width="$v">x</x-hefesto::app-shell>'],
        'data-table' => ['<x-hefesto::data-table :columns="[[\'label\' => \'A\', \'align\' => $v]]" :max-height="$v"><tr><td>1</td></tr></x-hefesto::data-table>'],
        'sortable-table' => ['<x-hefesto::sortable-table :columns="[[\'key\' => \'a\', \'label\' => \'A\', \'align\' => $v]]" :rows="[[\'a\' => 1]]" />'],
        'chart-donut (color)' => ['<x-hefesto::chart-donut :segments="[[\'label\' => \'a\', \'value\' => 1, \'color\' => $v]]" />'],
        'chart-donut (size)' => ['<x-hefesto::chart-donut :segments="[]" :size="$v" />'],
        'chart-bar' => ['<x-hefesto::chart-bar :data="[1, 2]" :height="$v" />'],
        'ring' => ['<x-hefesto::ring :value="50" :size="$v" />'],
    ];
}

it('ningún valor de tamaño o color abre otra declaración ni tumba el render', function (string $blade) {
    $hostiles = [
        '10px;background:url(https://evil.test/x)',
        '10px" onmouseover="alert(1)',
        'url(https://evil.test/x)',
        'expression(alert(1))',
    ];

    foreach ($hostiles as $valor) {
        $html = htmlSinEstilos($blade, ['v' => $valor]);

        foreach (['evil.test', 'alert(1)', 'expression(', 'onmouseover'] as $huella) {
            expect(str_contains($html, $huella))->toBeFalse("«{$huella}» llegó al HTML con el valor {$valor}");
        }
    }
})->with(sumiderosDeCss());

it('skeleton deja pasar los tamaños legítimos y cae a sus valores por defecto con los demás', function () {
    foreach (['60%', '80px', '12rem', '60vh', 'calc(100vh - 200px)', 'min(92vw, 520px)', 'var(--hf-radius-sm)'] as $v) {
        $html = htmlSinEstilos('<x-hefesto::skeleton :width="$v" :height="$v" :rounded="$v" />', ['v' => $v]);

        expect(str_contains($html, "width:{$v};height:{$v};border-radius:{$v};"))->toBeTrue("skeleton perdió «{$v}».");
    }

    $hostil = htmlSinEstilos('<x-hefesto::skeleton :width="$v" :height="$v" :rounded="$v" />', ['v' => '1px;position:fixed']);
    expect(str_contains($hostil, 'width:100%;height:14px;border-radius:var(--hf-radius-sm);'))->toBeTrue(
        'Con un valor inválido skeleton no volvió a sus valores por defecto.'
    );
});

it('cada componente conserva su valor legítimo y vuelve al de fábrica con uno inválido', function () {
    $malo = ['v' => '1px;position:fixed'];
    $casos = [
        // [Blade con valor legítimo, lo que debe aparecer, Blade con $v, lo que debe aparecer con un valor inválido]
        ['<x-hefesto::drawer width="520px">x</x-hefesto::drawer>', 'width:520px;', '<x-hefesto::drawer :width="$v">x</x-hefesto::drawer>', 'width:400px;'],
        ['<x-hefesto::modal max-width="640px">x</x-hefesto::modal>', 'max-width:640px;', '<x-hefesto::modal :max-width="$v">x</x-hefesto::modal>', 'max-width:480px;'],
        ['<x-hefesto::dropdown width="280px">x</x-hefesto::dropdown>', 'min-width:280px;', '<x-hefesto::dropdown :width="$v">x</x-hefesto::dropdown>', 'min-width:220px;'],
        ['<x-hefesto::app-shell :system="\'Licencias\'" max-width="960px">x</x-hefesto::app-shell>', 'max-width:960px;', '<x-hefesto::app-shell :system="\'Licencias\'" :max-width="$v">x</x-hefesto::app-shell>', 'max-width:1200px;'],
        ['<x-hefesto::popover label="Filtros" width="400px">x</x-hefesto::popover>', '--mpop-ancho: 400px;', '<x-hefesto::popover label="Filtros" :width="$v">x</x-hefesto::popover>', '--mpop-ancho: 320px;'],
        ['<x-hefesto::ring :value="50" size="64" />', 'width:64px;height:64px;', '<x-hefesto::ring :value="50" :size="$v" />', 'width:96px;height:96px;'],
        ['<x-hefesto::chart-bar :data="[1, 2]" :height="200" />', 'height:200px;', '<x-hefesto::chart-bar :data="[1, 2]" :height="$v" />', 'height:160px;'],
        ['<x-hefesto::chart-donut :segments="[]" :size="120" />', 'width:120px;height:120px;', '<x-hefesto::chart-donut :segments="[]" :size="$v" />', 'width:150px;height:150px;'],
        ['<x-hefesto::sortable-table :columns="[[\'key\' => \'a\', \'label\' => \'A\', \'align\' => \'right\']]" :rows="[[\'a\' => 1]]" />', 'text-align:right;', '<x-hefesto::sortable-table :columns="[[\'key\' => \'a\', \'label\' => \'A\', \'align\' => $v]]" :rows="[[\'a\' => 1]]" />', 'text-align:left;'],
    ];

    foreach ($casos as [$bueno, $aparece, $conMalo, $porDefecto]) {
        expect(str_contains(htmlSinEstilos($bueno), $aparece))->toBeTrue("Se perdió «{$aparece}» en {$bueno}");
        expect(str_contains(htmlSinEstilos($conMalo, $malo), $porDefecto))->toBeTrue("No volvió a «{$porDefecto}» en {$conMalo}");
    }
});

it('la tabla conserva su alto y su alineación, y no inventa estilo con valores inválidos', function () {
    $buena = htmlSinEstilos('<x-hefesto::data-table :columns="[[\'label\' => \'Monto\', \'align\' => \'right\']]" max-height="60vh"><tr><td>1</td></tr></x-hefesto::data-table>');
    expect(str_contains($buena, 'max-height:60vh;') && str_contains($buena, 'text-align:right;'))->toBeTrue();

    $mala = htmlSinEstilos(
        '<x-hefesto::data-table :columns="[[\'label\' => \'Monto\', \'align\' => $v]]" :max-height="$v"><tr><td>1</td></tr></x-hefesto::data-table>',
        ['v' => '1px;position:fixed']
    );
    expect(str_contains($mala, 'max-height') || str_contains($mala, 'text-align'))->toBeFalse(
        'Con valores inválidos la tabla tiene que quedar como si no se hubieran pasado.'
    );
});

it('el anillo de segmentos conserva un color legítimo y cae al del tono con uno inválido', function () {
    $bueno = htmlSinEstilos('<x-hefesto::chart-donut :segments="[[\'label\' => \'a\', \'value\' => 1, \'color\' => \'#0b7285\']]" />');
    expect(str_contains($bueno, 'stroke="#0b7285"') && str_contains($bueno, 'background:#0b7285;'))->toBeTrue();

    $malo = htmlSinEstilos(
        '<x-hefesto::chart-donut :segments="[[\'label\' => \'a\', \'value\' => 1, \'tone\' => \'ok\', \'color\' => $v]]" />',
        ['v' => 'red;background:url(https://evil.test/x)']
    );
    expect(str_contains($malo, 'stroke="var(--hf-ok-fg)"') && str_contains($malo, 'background:var(--hf-ok-fg);'))->toBeTrue(
        'Con un color inválido el segmento no cayó al color de su tono.'
    );
});

it('el buscador no arma el nombre de su ancla con el id en crudo', function () {
    $html = htmlSinEstilos('<x-hefesto::combobox name="titular_id" :id="$v" :options="[\'a\' => \'Ana\']" />', ['v' => 'x;background:url(https://evil.test/x)']);

    expect((bool) preg_match('/anchor-name:--[A-Za-z0-9_-]+;"/', $html))->toBeTrue('anchor-name no quedó como un identificador limpio.');
    expect((bool) preg_match('/position-anchor:--[A-Za-z0-9_-]+;"/', $html))->toBeTrue('position-anchor no quedó como un identificador limpio.');
    expect((bool) preg_match('/anchor[^"]*background/', $html))->toBeFalse();

    $normal = htmlSinEstilos('<x-hefesto::combobox name="titular_id" :options="[\'a\' => \'Ana\']" />');
    expect(str_contains($normal, 'anchor-name:--hf-titular_id;') && str_contains($normal, 'position-anchor:--hf-titular_id;'))->toBeTrue(
        'El ancla de un buscador normal cambió de nombre.'
    );
});
```

**Banco de navegador.** Seguir el patrón que ya existe, sin inventar otro: `tests/navegador/rotulo-del-atajo.py` +
`tests/RotuloDelAtajoTest.php:384-470` (banco estático en `build/iconos-y-urls/`, cuatro páginas: dos hojas × dos
temas; el test de Pest se salta con `markTestSkipped('motivo')` si falta `.venv-a11y/bin/python` o `node_modules`,
igual que ese). El banco hornea, en cada página:

- **A. Catálogo:** los seis componentes con `icon="search"` (`icono` en `nav-grupo`), más un botón con
  `<x-slot:icon>` y un `nav-menu` con `'icono' => 'home'`.
- **B. Hostil:** los seis componentes y `nav-menu` con cada vector de `iconosHostilesBreves()`; `button`,
  `nav-item`, `dropdown-item`, `breadcrumb`, `stepper` y `record-item` con cada destino de `urlsHostiles()`;
  `skeleton`, `drawer` y `chart-donut` con `10px;background:url(https://evil.test/x)`.
- **C. Paleta:** un `command-palette` con tres ítems: uno con `javascript:alert(1)`, uno con
  `"java\tscript:alert(1)"` y uno sano que apunta a `#destino`.

**`iconos-y-urls.py` mide, en las cuatro páginas:**

1. **Ningún diálogo** en toda la corrida (`page.on("dialog")` cuenta como fallo): al cargar, y después de hacer
   clic en cada enlace y botón de la sección B.
2. Ninguna petición sale hacia `evil.test` (`page.on("request")`).
3. Sección A: cada icono del catálogo mide lo que dice el contrato (15, 15, 16, 18, 18 y 24 px, tolerancia 0,5),
   su trazo computa el mismo color que el texto de su contenedor y ese color mide ≥ 3:1 contra el fondo
   (WCAG 1.4.11), en claro y en oscuro.
4. Sección B: ningún `<a>` conserva un `href` cuyo `protocol` (leído con `new URL(a.href)`) sea distinto de
   `http:`, `https:`, `mailto:` o `tel:`; los componentes sin icono válido no dejan un hueco (el contenedor del
   icono no existe).
5. Sección C: se abre la paleta con el foco puesto **explícitamente** en su disparador y Enter (lección 10); con
   las flechas se llega a cada ítem hostil y Enter no dispara diálogo ni cambia `location.href`; su `<a>` tiene
   `href` terminado en `#`. Sobre el ítem sano, Enter deja `location.hash === '#destino'` (prueba de que `go()`
   sigue navegando).
6. Sin desborde horizontal a 1440 y a 390 px, y sin errores de consola.
7. Guarda capturas (claro y oscuro, escritorio y 390 px) en el directorio de `--capturas`, **cierra cada contexto
   y cada navegador en un `finally`**, y un `TimeoutError` cuenta como fallo.

Si algo no funciona en el banco, el constructor escribe `bloqueo.md`; no improvisa otra técnica (lección 9).

**Vitrina y documentación:**

- `tests/GeneraVitrinaTest.php`: la entrada `input` (`:51`) suma un campo con `icon="search"`; `empty-state`
  (`:60`) suma uno con `mode="no-data"`; `dropdown` (`:148`) pone `icon="pencil"` en un ítem; `nav-menu` (`:140`)
  pone `'icono' => 'home'` en un nodo. La entrada `button` (`:42`) no se toca (la edita el PR #12).
- `README.md`: subsección nueva bajo «Componentes», «Iconos, destinos y tamaños seguros»: la lista de los 24
  nombres, los tres caminos (`icon="search"`, `<x-slot:icon>`, `HtmlString`/`svg()`), el camino deprecado, qué
  acepta `SafeUrl` (y que **no** protege de redirección abierta) y qué acepta `CssValue`. Se corrigen las filas
  `:196` (`dropdown-item`), `:225` (`input`), `:238` (`nav-item`), `:241` (`nav-grupo`) y `:248` (`empty-state`).
  La fila `:184` (`button`) no se toca.
- `DESIGN.md` §10, tres viñetas nuevas: no imprimir una prop con eco crudo (cadena = nombre, `Htmlable` = marcado
  declarado); todo `href`/`action` pasa por `SafeUrl`; todo valor de prop que entra a un `style` pasa por
  `CssValue`.
- `SKILL.md`, sección «La regla dura»: una línea con lo mismo, para quien arma pantallas.
- `CHANGELOG.md`, bajo «[Sin publicar]»: «Seguridad» (iconos, destinos, CSS, con el porqué) y «Deprecado» (HTML
  en la cadena de `icon`/`icono`; se retira en una versión menor posterior que decide César).
- `docs/THIRD_PARTY_NOTICES.md`: una línea que diga que el catálogo de iconos es propio y no copia ningún juego.
- `docs/PENDIENTE.md:24`: la fila del carril pasa a «hecho», con la rama.

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-iconos-y-urls-seguras 4 --rojo 'vendor/bin/pest tests/DimensionesCssTest.php'`
- Verde: `bash $S/verificar.sh ui-iconos-y-urls-seguras 4 'vendor/bin/pest tests/DimensionesCssTest.php tests/IconosYUrlsNavegadorTest.php tests/TablaAnchaYPaginacionTest.php tests/OrdenYLoteTest.php tests/TablaOrdenableAccesibleTest.php tests/DataTableScrollRelativeTest.php tests/DialogosCoherentesTest.php tests/DialogoDeConfirmacionTest.php tests/PanelFlotanteTest.php tests/AnilloDeAvanceTest.php tests/BuscadorEnListaLargaTest.php tests/CargaAnunciadaTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/SinSaltasSinMotivoTest.php'`
  → verde y **sin tests saltados en `IconosYUrlsNavegadorTest`**.
- `bash $S/verificar.sh ui-iconos-y-urls-seguras 4 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-iconos-y-urls-seguras final`, lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-iconos-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto. Los vectores viven en
  `tests/`: si un escáner los marca, se reporta con la ruta; no se debilita un vector para callarlo.

**Criterios de aceptación:** los tests pasan; el banco pasa en Chromium sin un solo diálogo ni petición a
`evil.test`; las capturas existen; ningún proceso de navegador queda vivo; un valor CSS legítimo rinde el mismo
`style` que antes.

## Fuera de alcance

- **Token CSRF hacia otro origen.** `sesion-guardia.blade.php:257-262` manda `X-CSRF-TOKEN` y `_token` a
  `renovarUrl`, y los formularios con `@csrf` (`pantalla-bloqueo:417`, `ajustes-cuenta:275`/`:334`,
  `selector-tema:131`/`:154`, `formulario-tramite`, `asistente`) envían el token a su `action`. `SafeUrl` deja pasar
  `https://otro.sitio` a propósito (decisión 4), así que un `action` no confiable y absoluto filtraría el token.
  Cerrar eso exige conocer el origen de la aplicación: es otro carril.
- `src` de imágenes (`avatar:28`, `brand-logo:29`, `hoja` `crestSrc`, `pantalla-bloqueo` `avatar`): un `<img>` no
  ejecuta `javascript:` y `data:image/…` es legítimo ahí.
- Lo que el consumidor pasa por `$attributes` (su propio `onclick`, `style` o `href` sobre un componente sin esa
  prop): es marcado suyo.
- Unificar el catálogo de `alert` (`:56-61`) con `Icon`, y pasar `alert:90` y `pantalla-resultado:197` a `{{ }}`.
- Un componente `<x-hefesto::icon>`; más de 24 dibujos; esquemas configurables (`sms:`, `whatsapp:`).
- Retirar el camino deprecado del HTML en la cadena.
- `spinner` (ya valida), H-04 (CSP y `style` en línea), H-08 (búsqueda y acciones de la paleta), H-15 (idioma de
  las props; `icono` conserva su nombre).
- La entrada `button` de la vitrina, la fila del botón en el README y todo lo demás que trae el PR #12.
- `.githooks/`, y push, PR o merge (los hace el arquitecto).

PLAN_LISTO
