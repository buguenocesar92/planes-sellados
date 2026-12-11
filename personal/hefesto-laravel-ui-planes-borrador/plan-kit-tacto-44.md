# kit-tacto-44 — objetivos de 44 px con el dedo y borde visible en el botón fantasma

BORRADOR (2026-12-01). Repo `hefesto-laravel-ui`, rama `feature/claude-kit-tacto-44`, worktree propio, base
`origin/develop` (`3100f62`) **con el PR #18 ya fusionado** (`bugfix/claude-filament-foco-visible`: solo toca
`hefesto-ui-filament.css:292+`, `CHANGELOG.md` y pruebas propias; este plan no edita ninguna hoja de `resources/css/`
salvo lo dicho en «Compatibilidad»). Convenciones: `DESIGN.md` (§1, §5, §6, §7, §10), `LECCIONES.md` (las 13) y la
skill `blade-livewire-design`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Reemplaza la Tarea 2 de `plan-ui-tacto-y-movil.md` (heredado). De ese plan **se reutiliza**: el patrón
`@media (pointer: coarse)` + `min-height`/`min-width` (sin `!important`, porque esas dos propiedades no están en el
`style` en línea del botón), el lector de bloques táctiles con conteo de llaves y el banco con `has_touch` +
`is_mobile` que comprueba primero `matchMedia('(pointer: coarse)')`. **Se descarta**: su Tarea 1 (campos a 16 px y
texto de apoyo: otro carril, toca `rut-input` y `date-input`, hoy fuera de alcance), `dropdown-item` y `nav-item`
(no los pidió el portal; quedan anotados), su base (`feature/claude-ui-boton-estados` ya está en develop) y su
prueba «no se filtra» hecha con `str_replace` (frágil: acá se recorta por posición).

## Diagnóstico

Verificado leyendo `origin/develop`; las medidas son cálculo (relleno + línea + borde), no navegador.

| Ítem reportado | Veredicto | Evidencia y medida |
|---|---|---|
| `button` sin 44 px táctil | **Cierto** | `button.blade.php:14-18` y `:51-55`: `line-height:1`, borde 1 px. Alto = 2·relleno + fuente + 2: `sm` 26,5 px · `md` 33,5 px · `lg` 39 px (con ícono de 15 px, `:73`: `sm` 29 · `md` 35). No hay `@media (pointer: coarse)` en el archivo. |
| `button` sin estado `:disabled` | **Falso: no se planifica** | `button.blade.php:88` ya declara `.hf-btn:disabled, .hf-btn.hf-btn--inactivo { cursor:not-allowed !important; background:var(--hf-surface-3); color:var(--hf-muted); … }` y `:96-98` el de colores forzados. Contraste `--hf-muted`/`--hf-surface-3`: 5,41 (ui claro) · 4,55 (ui oscuro) · 4,63 (panel claro) · 6,87 (panel oscuro). Lo vigilan `tests/BotonEstadosTest.php:77-97` y el banco `tests/navegador/boton-estados.py:143-150`. |
| Borde del fantasma 1,28:1 (dato del portal) | **Cierto, y peor** | `.hf-btn--ghost { border-color: var(--hf-border) }` (`:76`) es **inerte**: el `border:1px solid transparent` del `style` en línea (`:53`) le gana. El borde computado es transparente (1,00:1). 1,28:1 es lo que daría `--hf-border` sobre `--hf-surface` si llegara a aplicarse. Ya documentado en `input-password.blade.php:199-213` y `tests/CampoDeClaveTest.php:129-139`. `--hf-field-border` mide, sobre `bg`/`surface`/`surface-2`/`surface-3`: 3,45/3,73/3,45/3,22 (ui claro) · 3,97/3,74/3,45/3,24 (ui oscuro) · 3,52/3,83/3,45/3,24 (panel claro) · 4,01/3,59/3,74/3,21 (panel oscuro). Mínimo 3,21 ≥ 3:1. |
| `tabs` 32–40 px | **Cierto** | `tabs.blade.php:95`: `padding:10px 14px; font-size:13.5px`, sin `line-height` ni mínimo. Alto = 20 + 13,5·línea: 36,2 px (línea 1,2) a 37,6 px (DM Sans, 1,302). Una etiqueta de una letra mide ≈ 37 px de ancho. |
| paginación 32–40 px | **Cierto** | `pagination.blade.php:129`: `min-width:32px; height:32px` (**altura fija**). 32×32 con `box-sizing:border-box` (Tailwind), 34 de alto sin él. |
| `breadcrumb` 32–40 px | **Cierto (es menos)** | `breadcrumb.blade.php:153`: `min-height:24px`, línea 15 px. El enlace mide 24 px de alto: cumple 2.5.8, no la regla de 44. |

Consumidores internos (LECCIÓN 3): `<x-hefesto::button>` en `pii.blade.php:215`, `input-password.blade.php:218`
(los dos pasan `style="min-height:…;border-color:var(--hf-field-border);"`), `modal.blade.php:216` (fantasma),
`record-list.blade.php:59` (fantasma), `ajustes-cuenta.blade.php:278,302,379`, `error-page.blade.php:41`;
`<x-hefesto::tabs>` en `ajustes-cuenta.blade.php:224`. Pruebas que leen el FUENTE: `tests/AjustesDeCuentaTest.php:617-628`
(lee `$base` con `/\$base\s*=\s*(.*?);\s*\n\s*@endphp/s` y exige `border` y `cursor` ahí), `tests/BotonEstadosTest.php:13-29,99-108`
(exige `cursor:pointer` en el `style`), `tests/CampoDeClaveTest.php:118-143`, `tests/MigasDeRutaTest.php:152-170`
(la PRIMERA regla que contiene `.hf-crumb ` debe traer `min-height` ≥ 24, `overflow-wrap:anywhere` y `min-width:0`),
`tests/TablaAnchaYPaginacionTest.php:58,420` (`.hf-page--off`), `tests/SolapasDeRutaTest.php:182` (`.hf-tab--on::after`),
y los barridos de todos los componentes (`FocoVisibleTest`, `NonceCspEnLineaTest`, `TemaFilamentTest:155`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son reglas CSS bajo una media query y un mapa de una entrada en la vista; no hay estructura de objetos que ordenar.

## Compatibilidad con carriles en curso (leer antes de la Tarea 1)

- **`kit-cimientos-boton` (sellado, rama `feature/claude-kit-cimientos-boton`, hoy sin cambios en el botón).** Mueve
  el CSS del botón a `resources/css/components/button.css` y borra `$base`. Las pruebas de este plan leen el CSS del
  botón con `tactoCss()`, que usa esa hoja si existe y si no el `<style>` de la vista. Si al crear el worktree
  `resources/css/components/button.css` existe: (1) las reglas de la Tarea 1 van en esa hoja (sin `@@`); (2) la
  Tarea 2 se implementa como regla de clase `.hf-btn--ghost { border-color: var(--hf-field-border); }` (ya no hay
  `style` en línea que la mate) y se actualiza la prueba de ese carril que la prohíbe
  (`tests/ContratoBotonTest.php`, «las variantes no declaran el border-color…») para que siga prohibiendo `danger` y
  `:hover` y permita `ghost`: esa prueba dice que revivir el borde «es una decisión de diseño aparte», y esta es esa
  decisión. Si algo de esto no calza, el constructor escribe `bloqueo.md` y no improvisa.
- **`!important`:** ninguna regla nueva lo lleva. Consecuencia aceptada: `pii` (`min-height:28px`) e
  `input-password` (`min-height:32px`) fijan su alto en el `style` y **no** suben a 44 px con el dedo. Queda anotado
  en «Fuera de alcance».

## Tarea 1 — El botón mide 44×44 con puntero grueso

**Archivos:** `resources/views/components/button.blade.php`, `tests/TactoObjetivosTest.php` (nuevo).

**Contrato:**

- En el bloque de estilos del botón, una regla nueva: `@@media (pointer: coarse) { .hf-btn { min-height: 44px; min-width: 44px; } }`
  (el archivo escapa `@@media`: seguir su convención, `:81,96,99`). Vale para los tres tamaños y para el `<a>`.
- No cambia: props, `$sizes`, `$base`, clases, atributos, ni ningún tamaño con puntero fino. Sin `height`. Sin
  `!important`. Sin `style` nuevo.

**Test (escribirlo primero; archivo completo de esta tarea):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * WCAG 2.2 AA 2.5.8 pide 24×24; la regla de la casa es 44×44 con el dedo
 * (`@media (pointer: coarse)`), sin altura fija. Reporte de los lienzos del
 * 2026-12-01: botón 26–39 px, pestañas ≈ 37, paginación 32, migas 24.
 */

/** CSS del componente sin comentarios: su hoja propia si existe, si no los <style> de la vista. */
function tactoCss(string $componente): string
{
    $hoja = __DIR__.'/../resources/css/components/'.$componente.'.css';

    if (is_file($hoja)) {
        $css = (string) file_get_contents($hoja);
    } else {
        $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/'.$componente.'.blade.php');
        $vista = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $vista);
        preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $vista, $m);
        $css = implode("\n", $m[1]);
    }

    return (string) preg_replace('#/\*.*?\*/#s', '', $css);
}

/** [lo que va dentro de los @media (pointer: coarse), el resto del CSS]. */
function tactoPartes(string $css): array
{
    $dentro = '';
    $fuera = '';
    $desde = 0;

    while (preg_match('/@@?media[^{]*\(\s*pointer:\s*coarse\s*\)[^{]*\{/', $css, $m, PREG_OFFSET_CAPTURE, $desde)) {
        $fuera .= substr($css, $desde, $m[0][1] - $desde);
        $i = $m[0][1] + strlen($m[0][0]);
        $inicio = $i;
        $nivel = 1;

        while ($i < strlen($css) && $nivel > 0) {
            $nivel += $css[$i] === '{' ? 1 : ($css[$i] === '}' ? -1 : 0);
            $i++;
        }

        $dentro .= substr($css, $inicio, $i - $inicio - 1)."\n";
        $desde = $i;
    }

    return [$dentro, $fuera.substr($css, $desde)];
}

/** Declaraciones de todas las reglas cuya lista de selectores contiene exactamente $selector. */
function tactoDeclaraciones(string $css, string $selector): string
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);
    $junto = '';

    foreach ($reglas as [, $selectores, $cuerpo]) {
        $lista = array_map(fn (string $s): string => trim((string) preg_replace('/\s+/', ' ', $s)), explode(',', $selectores));

        if (in_array($selector, $lista, true)) {
            $junto .= $cuerpo.';';
        }
    }

    return $junto;
}

it('el botón mide 44×44 con puntero grueso y no cambia con puntero fino', function () {
    [$grueso, $fino] = tactoPartes(tactoCss('button'));
    $regla = tactoDeclaraciones($grueso, '.hf-btn');

    expect((bool) preg_match('/min-height:\s*44px/', $regla) && (bool) preg_match('/min-width:\s*44px/', $regla))->toBeTrue(
        '<x-hefesto::button> no declara min-height y min-width de 44px para .hf-btn bajo @media (pointer: coarse).'
    );
    expect((bool) preg_match('/min-(height|width):\s*44px/', $fino))->toBeFalse('El botón fija 44px también con puntero fino.');
    expect((bool) preg_match('/(?<![a-z-])height\s*:/', tactoDeclaraciones($grueso.$fino, '.hf-btn')))->toBeFalse(
        'El botón fija una altura: el objetivo se asegura con min-height.'
    );
    expect($regla)->not->toContain('!important');
});

it('los 44 px del botón no viajan en el style en línea', function () {
    $html = (string) preg_replace('#<style\b[^>]*>.*?</style>#s', '', Blade::render('<x-hefesto::button size="sm">Guardar</x-hefesto::button>'));

    expect($html)->not->toContain('44px');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-tacto-44 1 --rojo 'vendor/bin/pest tests/TactoObjetivosTest.php'` → falla la primera
  prueba con «no declara min-height y min-width de 44px…» (la segunda ya pasa: es candado).
- Verde: `bash $S/verificar.sh kit-tacto-44 1 'vendor/bin/pest tests/TactoObjetivosTest.php'` → 0 fallos.
  La regresión (`BotonEstadosTest`, `AjustesDeCuentaTest`, `CampoDeClaveTest`, `DatoSensibleTest`,
  `FocoVisibleTest`, `NonceCspEnLineaTest`) la corre el CI con la suite completa, no el constructor.

**Criterios de aceptación:** pruebas en verde; el `$base` sigue siendo la última sentencia antes de `@endphp`.

## Tarea 2 — El botón fantasma tiene un límite de 3:1

**Archivos:** `resources/views/components/button.blade.php`, `tests/TactoObjetivosTest.php`.

**Contrato:**

- En el `@php`, antes de `$base`: `$bordes = ['ghost' => 'border-color:var(--hf-field-border);'];`, y `$base` termina
  en `.($sizes[$size] ?? $sizes['md']).($bordes[$variant] ?? '');`. Va **en línea** (LECCIÓN 7): una regla de clase
  no le gana al `border:1px solid transparent` del mismo `style`, y `!important` pelearía con los
  `border-color … !important` de `ajustes-cuenta.blade.php:452`. El `style` del consumidor se agrega después y sigue
  ganando. Es un valor fijo del mapa, **sin interpolación de props**.
- En el bloque de estilos, `.hf-btn--ghost` pasa a `border-color: var(--hf-field-border)` (coherencia; sigue inerte
  hasta `kit-cimientos-boton`). `.hf-btn--ghost:hover` y `.hf-btn--danger` no se tocan. El hover se sigue
  comunicando por el fondo.
- No cambia: `primary`, `subtle`, `danger`; el deshabilitado (conserva el borde: sigue viéndose dónde está); props.
- Si `resources/css/components/button.css` existe, aplicar «Compatibilidad».

**Test (agregar a `tests/TactoObjetivosTest.php`):**

```php
/** El `style` de la etiqueta raíz del botón ya renderizado. */
function tactoStyleDelBoton(string $blade): string
{
    $html = (string) preg_replace('#<style\b[^>]*>.*?</style>#s', '', Blade::render($blade));
    preg_match('/<(?:button|a)\b[^>]*>/', $html, $etiqueta);

    return preg_match('/\sstyle="([^"]*)"/', $etiqueta[0] ?? '', $m) ? html_entity_decode($m[1]) : '';
}

/** El color de borde que gana en la variante: el último del style si el style escribe borde; si no, el de la clase. */
function tactoBordeDe(string $variante): string
{
    $style = tactoStyleDelBoton('<x-hefesto::button variant="'.$variante.'">Cancelar</x-hefesto::button>');

    if (preg_match('/(?<![a-z-])border(?:-color)?\s*:/', $style)) {
        preg_match_all('/(?<![a-z-])border(?:-color)?\s*:\s*([^;]+)/', $style, $m);

        return trim((string) end($m[1]));
    }

    return preg_match('/border-color:\s*([^;]+)/', tactoDeclaraciones(tactoCss('button'), '.hf-btn--'.$variante), $m) ? trim($m[1]) : '';
}

it('el botón fantasma dibuja su límite con el token de borde de control', function () {
    expect(tactoBordeDe('ghost'))->toBe('var(--hf-field-border)');
});

it('las demás variantes no ganan un borde nuevo', function (string $variante) {
    expect(tactoBordeDe($variante))->not->toContain('--hf-field-border');
})->with(['primary', 'subtle', 'danger']);

it('el style del consumidor sigue ganándole al borde del fantasma', function () {
    $style = tactoStyleDelBoton('<x-hefesto::button variant="ghost" style="border-color:var(--hf-danger-fg);">Quitar</x-hefesto::button>');
    preg_match_all('/border-color:\s*([^;]+)/', $style, $m);

    expect(trim((string) end($m[1])))->toBe('var(--hf-danger-fg)');
});

it('--hf-field-border mide 3:1 sobre toda superficie, en las dos hojas y los dos temas', function () {
    foreach (paletasDelPaquete() as $nombre => [$hoja, $ancla]) {
        $bloque = bloqueTrasAncla($hoja, $ancla);
        $borde = tokenColor($bloque, $hoja, 'field-border');

        expect($borde)->not->toBeNull("No se resuelve --hf-field-border en {$nombre}.");

        foreach (['bg', 'surface', 'surface-2', 'surface-3'] as $superficie) {
            $fondo = tokenColor($bloque, $hoja, $superficie);

            expect($fondo)->not->toBeNull("No se resuelve --hf-{$superficie} en {$nombre}.");
            expect(ratioContraste((string) $borde, (string) $fondo) >= 3.0)->toBeTrue(
                "{$nombre}: --hf-field-border sobre --hf-{$superficie} mide ".round(ratioContraste((string) $borde, (string) $fondo), 2).':1.'
            );
        }
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-tacto-44 2 --rojo 'vendor/bin/pest tests/TactoObjetivosTest.php --filter=fantasma'`
  → falla «el botón fantasma dibuja su límite…» (hoy devuelve `1px solid transparent`). Las otras tres son candados
  y ya pasan.
- Verde: `bash $S/verificar.sh kit-tacto-44 2 'vendor/bin/pest tests/TactoObjetivosTest.php'` → 0 fallos.
  La regresión (`BotonEstadosTest`, `AjustesDeCuentaTest`, `CampoDeClaveTest`, `DatoSensibleTest`,
  `DialogoDeConfirmacionTest`, `ListaDeRegistrosTest`, `ComponentesRenderTest`, `GeneraVitrinaTest`; varias traen
  banco de navegador) la corre el CI con la suite completa, no el constructor.

**Criterios de aceptación:** pruebas en verde (las de la tarea en local; la regresión en el CI del PR);
`AjustesDeCuentaTest` («el estado en espera le gana al style») sigue leyendo `$base` sin tocar esa prueba.

## Tarea 3 — Pestañas, paginación y migas: 44×44 con el dedo y sin altura fija

**Archivos:** `resources/views/components/{tabs,pagination,breadcrumb}.blade.php`, `tests/TactoObjetivosTest.php`.

**Contrato** (cada regla en el `@once` de su componente, DESIGN §7; estos tres archivos escriben `@media` sin escapar):

- `pagination`: en `.hf-page`, `height:32px` pasa a `min-height:32px` (con puntero fino sigue midiendo 32). Regla
  nueva `@media (pointer: coarse) { .hf-page { min-height:44px; min-width:44px; } }`.
- `tabs`: `@media (pointer: coarse) { .hf-tab { min-height:44px; min-width:44px; } }`. La raya de `.hf-tab--on::after`
  no cambia.
- `breadcrumb`: `@media (pointer: coarse) { a.hf-crumb { min-height:44px; min-width:44px; } }`, **después** de las
  reglas actuales (la primera regla `.hf-crumb ` no se toca: la leen `MigasDeRutaTest:152-170`). Solo el enlace; la
  miga actual y las de texto no son objetivos.
- Nada cambia con puntero fino salvo que la paginación deja de tener altura fija. Sin `!important`. Sin props nuevas.

**Test (agregar a `tests/TactoObjetivosTest.php`):**

```php
dataset('objetivos táctiles', [
    'tabs' => ['tabs', '.hf-tab'],
    'pagination' => ['pagination', '.hf-page'],
    'breadcrumb' => ['breadcrumb', 'a.hf-crumb'],
]);

it('con puntero grueso el objetivo sube a 44×44', function (string $componente, string $selector) {
    [$grueso] = tactoPartes(tactoCss($componente));
    $regla = tactoDeclaraciones($grueso, $selector);

    expect((bool) preg_match('/min-height:\s*44px/', $regla) && (bool) preg_match('/min-width:\s*44px/', $regla))->toBeTrue(
        "<x-hefesto::{$componente}> no declara min-height y min-width de 44px para {$selector} bajo @media (pointer: coarse)."
    );
    expect($regla)->not->toContain('!important');
})->with('objetivos táctiles');

it('los 44 px no se filtran al puntero fino y ningún objetivo fija su altura', function (string $componente, string $selector) {
    [$grueso, $fino] = tactoPartes(tactoCss($componente));

    expect((bool) preg_match('/min-(height|width):\s*44px/', $fino))->toBeFalse("<x-hefesto::{$componente}> fija 44px con puntero fino.");

    foreach (array_unique([$selector, ltrim($selector, 'a')]) as $s) {
        expect((bool) preg_match('/(?<![a-z-])height\s*:/', tactoDeclaraciones($grueso.$fino, $s)))->toBeFalse(
            "<x-hefesto::{$componente}> fija `height` en {$s}: un texto ampliado al 200 % se corta (usar min-height)."
        );
    }
})->with('objetivos táctiles');

it('con puntero fino la paginación y las migas no bajan de 24 px', function (string $componente, string $selector) {
    [, $fino] = tactoPartes(tactoCss($componente));
    $regla = tactoDeclaraciones($fino, $selector);

    expect((bool) preg_match('/min-height:\s*(\d+)px/', $regla, $m) && (int) $m[1] >= 24)->toBeTrue(
        "<x-hefesto::{$componente}> no reserva 24px de alto en {$selector} (WCAG 2.2 AA 2.5.8)."
    );
})->with([
    'pagination' => ['pagination', '.hf-page'],
    'breadcrumb' => ['breadcrumb', '.hf-crumb'],
]);

it('la paginación conserva sus 32 px con puntero fino', function () {
    [, $fino] = tactoPartes(tactoCss('pagination'));
    $regla = tactoDeclaraciones($fino, '.hf-page');

    expect((bool) preg_match('/min-height:\s*32px/', $regla) && (bool) preg_match('/min-width:\s*32px/', $regla))->toBeTrue(
        'La página ya no reserva 32×32 con puntero fino.'
    );
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-tacto-44 3 --rojo 'vendor/bin/pest tests/TactoObjetivosTest.php'` → fallan «con
  puntero grueso…» (los tres), «…ningún objetivo fija su altura» y «…no bajan de 24 px» y «…conserva sus 32 px»
  (solo `pagination`, por `height:32px`).
- Verde: `bash $S/verificar.sh kit-tacto-44 3 'vendor/bin/pest tests/TactoObjetivosTest.php'` → 0 fallos.
  La regresión (`MigasDeRutaTest`, `TablaAnchaYPaginacionTest`, `ComponentesNavegacionTest`,
  `ComponentesAccesibilidadTest`, `PatronPestanasTest`, `SolapasDeRutaTest`, `AjustesDeCuentaTest`,
  `FocoVisibleTest`, `NonceCspEnLineaTest`) la corre el CI con la suite completa, no el constructor.

**Criterios de aceptación:** pruebas en verde (las de la tarea en local; la regresión en el CI del PR); ninguna prueba
existente se debilita.

## Tarea 4 — Medido en el navegador, con y sin puntero grueso

**Archivos:** `tests/TactoObjetivosNavegadorTest.php` (nuevo), `tests/navegador/tacto-objetivos.py` (nuevo),
`DESIGN.md` (§10: una viñeta), `CHANGELOG.md` (`## [Sin publicar]` → `### Corregido`).

Patrón de `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` (LECCIONES 9 y 10): banco
estático en `build/tacto-objetivos/` (ignorado por git), dos hojas × dos temas, se **salta** sin `.venv-a11y`.
Solo Chromium: `is_mobile` no existe en Firefox. **Regla del 2-dic:** el banco y su `.py` se escriben completos, pero
el constructor **no** los ejecuta en local (sin navegador); el rojo y el verde de la tarea salen de la tercera prueba,
estática. El CI de hoy no instala `.venv-a11y`, así que ahí también se salta (ver «Fuera de alcance»).

**`tacto-objetivos.py`** (argumentos como `boton-estados.py`: `[banco] [--capturas DIR]`; reutiliza su sonda de capas
de fondo y su fórmula de contraste; sale 0 si todo pasa, 1 con la lista de fallos, 2 si faltan páginas). Para cada
una de las cuatro páginas abre dos contextos, cada uno cerrado en su `finally`, y el navegador en el suyo; un
`TimeoutError` es un fallo:

1. **Fino** — `viewport` 1440×900. Comprueba que `matchMedia('(pointer: coarse)').matches` es `false`. Cada objetivo
   (`#t-sm`, `#t-md`, `#t-lg`, `#t-fantasma`, `#t-enlace`, `#tacto-tab-0`, `#tacto-tab-1`, todo `a.hf-page`, todo
   `a.hf-crumb`) mide ≥ 24×24 con `getBoundingClientRect` (tolerancia 0,5 px); `#t-md` mide **menos** de 44 de alto
   y un `a.hf-page` exactamente 32 ± 2 (prueba de que nada se filtró).
2. **Grueso** — `viewport` 390×844, `has_touch=True`, `is_mobile=True`. Comprueba primero que
   `matchMedia('(pointer: coarse)').matches` es `true`; si no, es un fallo («la medición sería vacía») y el
   constructor escribe `bloqueo.md`. Los mismos objetivos miden ≥ 44×44 (tolerancia 0,5 px).
3. En los dos contextos: borde de `#t-fantasma` (`border-top-color` computado, compuesto sobre el fondo efectivo)
   ≥ 3:1, y el de `#t-fantasma-off` (deshabilitado) también; el contenido de un `.hf-page` no se corta
   (`scrollHeight <= clientHeight`); sin desborde horizontal; sin errores de consola ni de página.
4. Foco por teclado en los dos contextos: `document.activeElement.blur()` y luego `Tab` hasta 20 veces anotando el
   `id` o la clase del elemento activo (LECCIÓN 10: no se tabula fuera del documento ni se vuelve con Shift+Tab).
   Tienen que aparecer `t-md`, `t-fantasma`, la pestaña activa, un `a.hf-page` y un `a.hf-crumb`; en cada uno,
   `outline-style` distinto de `none`, `outline-width` `3px` y contraste del `outline-color` contra el fondo
   efectivo ≥ 3:1. `#t-fantasma-off` no recibe foco.
5. Contexto extra por página con `reduced_motion="reduce"` (1440×900): `transition-duration` de `#t-md`,
   `#tacto-tab-1`, un `a.hf-page` y un `a.hf-crumb` computa solo `0s`.
6. Capturas `tacto-<pagina>-fino.png` y `tacto-<pagina>-grueso.png` en `--capturas`.
7. Una línea por página y contexto, con este formato exacto:
   `tacto <pagina> <fino|grueso>: md=<ancho>x<alto> tab=<alto> pagina=<ancho>x<alto> miga=<alto> borde=<r>:1 foco=<r>:1`.

**Test (escribirlo primero):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * Objetivos táctiles medidos con estilos computados: tests/TactoObjetivosTest.php
 * lee el CSS como texto y no ve cuánto mide de verdad un botón con el dedo.
 * Banco estático en build/tacto-objetivos/ (dos hojas × dos temas), recorrido por
 * tests/navegador/tacto-objetivos.py. Se SALTA —no se finge— sin .venv-a11y.
 */

function pythonDelBancoDeTacto(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/tacto-objetivos/', function () {
    $dir = __DIR__.'/../build/tacto-objetivos';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $piezas = Blade::render(
        '<p><x-hefesto::button id="t-sm" size="sm">Sí</x-hefesto::button> '
        .'<x-hefesto::button id="t-md">Guardar</x-hefesto::button> '
        .'<x-hefesto::button id="t-lg" size="lg">Continuar</x-hefesto::button> '
        .'<x-hefesto::button id="t-fantasma" variant="ghost">Cancelar</x-hefesto::button> '
        .'<x-hefesto::button id="t-fantasma-off" variant="ghost" disabled>Cancelar</x-hefesto::button> '
        .'<x-hefesto::button id="t-enlace" href="#clientes" size="sm">Ver</x-hefesto::button></p>'
        .'<x-hefesto::tabs id="tacto" label="Ficha del cliente" :tabs="[\'A\', \'Documentos\', \'Historial\']">'
        .'<x-hefesto::tab-panel :index="0">Datos</x-hefesto::tab-panel>'
        .'</x-hefesto::tabs>'
        .'<x-hefesto::breadcrumb :items="[[\'label\' => \'Inicio\', \'url\' => \'#inicio\'], [\'label\' => \'Clientes\', \'url\' => \'#clientes\'], [\'label\' => \'Ana Soto\']]" />'
        .'<x-hefesto::pagination :current="3" :total="9" :url="fn ($p) => \'#pagina-\'.$p" info="Mostrando 21–30 de 87" />'
    );

    $paginas = [
        'claro' => ['light', cssHefestoUi(), false],
        'oscuro' => ['dark', cssHefestoUi(), false],
        'panel-claro' => ['light', cssHefestoUiFilament(), true],
        'panel-oscuro' => ['dark', cssHefestoUiFilament(), true],
    ];

    foreach ($paginas as $nombre => [$tema, $css, $panel]) {
        $oscuro = $tema === 'dark';
        $hoja = $panel ? 'hefesto-ui-filament.css' : 'hefesto-ui.css';
        $armazon = 'body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}';

        $cuerpo = $panel
            ? '<body class="fi-body"><div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'
                .'<section class="fi-section">'.$piezas.'</section></main></div></body>'
            : '<body><main id="hf-contenido" tabindex="-1">'.$piezas.'</main></body>';

        file_put_contents($dir.'/'.$nombre.'.html',
            '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($oscuro ? ' class="dark"' : '').' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de objetivos táctiles — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'.$cuerpo.'</html>'
        );
    }

    foreach (array_keys($paginas) as $nombre) {
        $html = (string) file_get_contents($dir.'/'.$nombre.'.html');

        expect($html)->toContain('id="t-fantasma"')->toContain('id="tacto-tab-1"')->toContain('class="hf-page"')->toContain('class="hf-crumb"');
    }
});

it('en Chromium: 44×44 con puntero grueso, 24×24 sin él, borde del fantasma y foco de 3:1, en las cuatro páginas', function () {
    $python = pythonDelBancoDeTacto();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: la verificación en navegador se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/tacto-objetivos.py').' '
        .escapeshellarg(__DIR__.'/../build/tacto-objetivos').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/tacto-objetivos/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador de los objetivos táctiles falló:\n".$salida);
    // 4 páginas × 2 punteros: un script que no mide nada también sale con 0.
    expect(preg_match_all('/^tacto \S+ (fino|grueso): md=/m', $salida))->toBe(8, "Faltan mediciones:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $nombre) {
        foreach (['fino', 'grueso'] as $puntero) {
            expect(is_file(__DIR__.'/../build/tacto-objetivos/capturas/tacto-'.$nombre.'-'.$puntero.'.png'))
                ->toBeTrue("Falta la captura {$nombre}/{$puntero}.");
        }
    }
});

// Estática (sin navegador): es la prueba que el constructor corre en local. Falla mientras falten el script del banco
// o la documentación de la tarea.
it('el banco de tacto y su documentación existen sin abrir un navegador', function () {
    $script = __DIR__.'/navegador/tacto-objetivos.py';

    expect(is_file($script))->toBeTrue('Falta tests/navegador/tacto-objetivos.py.');

    $py = (string) file_get_contents($script);

    expect($py)
        ->toContain('(pointer: coarse)')
        ->toContain('is_mobile')
        ->toContain('has_touch')
        ->toContain('finally')
        ->toContain('tacto ');

    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');

    expect($design)->toContain('No fijar `height` en un objetivo');

    $changelog = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');
    $inicio = strpos($changelog, '## [Sin publicar]');

    expect($inicio)->not->toBeFalse('CHANGELOG.md no tiene la sección «## [Sin publicar]».');

    $resto = substr($changelog, (int) $inicio + strlen('## [Sin publicar]'));
    $fin = strpos($resto, "\n## [");
    $sinPublicar = $fin === false ? $resto : substr($resto, 0, $fin);

    expect($sinPublicar)->toContain('44×44')->toContain('--hf-field-border');
});
```

Nota para el constructor: el banco no carga Alpine (los `aria-selected` y `tabindex` vienen estáticos,
`tabs.blade.php:78-79`; `tab-panel` recibe `:index`, `tab-panel.blade.php:2`); el panel es enfocable y cuenta como
una parada más de `Tab`.

**Documentación:** `DESIGN.md` §10, viñeta nueva: «No fijar `height` en un objetivo: `min-height`, y 44×44 bajo
`@media (pointer: coarse)` (2.5.8 pide 24×24; la casa, 44 con el dedo)». `CHANGELOG.md`: botón, pestañas, paginación
y migas miden 44×44 con puntero grueso; la paginación ya no fija su altura; el botón fantasma dibuja su borde con
`--hf-field-border` (antes transparente).

**Verificación:**

- Rojo (antes de escribir el `.py`, la viñeta de `DESIGN.md` y el `CHANGELOG.md`): `bash $S/verificar.sh kit-tacto-44 4 --rojo 'vendor/bin/pest tests/TactoObjetivosNavegadorTest.php --filter=documentación'`
  → falla «el banco de tacto y su documentación existen…» (falta el script).
- Verde: `bash $S/verificar.sh kit-tacto-44 4 'test ! -e .venv-a11y && vendor/bin/pest tests/TactoObjetivosNavegadorTest.php'`
  → 0 fallos; la prueba de Chromium sale **saltada** (es lo esperado en local: el `test ! -e .venv-a11y` garantiza
  que no se abre navegador). `BotonEstadosNavegadorTest` (regresión) la corre el CI.

**Criterios de aceptación:** las pruebas estáticas en verde en local; el `.py` cierra cada contexto y el navegador en
un `finally` (otras sesiones pueden tener navegadores propios: no se cuenta con `pgrep`). No se exigen capturas
locales: las ocho capturas y las ocho líneas `tacto …` son del banco, que mide el CI cuando tenga un job con
Playwright/Chromium.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-tacto-44/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-tacto-44 final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-tacto-44 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh kit-tacto-44 final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh kit-tacto-44 final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo.
- El CI no instala `.venv-a11y` (Playwright/Chromium): `TactoObjetivosNavegadorTest` genera el banco pero su prueba
  de Chromium se **salta**, no se da por medida. `npm run a11y:vitrina` tampoco corre (ni en local ni en el CI).

## Fuera de alcance

- No tocar: `tests/EstilosEnLineaGuardaTest.php`, `src/Support/CssSeguro.php`, `spinner`, tablas (`data-table`,
  `sortable-table`), `otp-input`, `segmented` (plan `kit-contraste-estados`), `rating`, `rut-input`, `date-input`,
  `selector-tema`, `.githooks/`, `.env`, ni las hojas `resources/css/hefesto-ui*.css`.
- El estado `:disabled` del botón (ya existe y está medido). Los 44 px de `pii` e `input-password` (fijan
  `min-height` en su `style`), de `dropdown-item`, `nav-item`, `tabs-ruta`, `accordion`, `checkbox`, `switch`,
  `radio-group` y `calendar`: si el banco muestra algo, se anota en el informe; no se arregla acá.
- Campos a 16 px y texto de apoyo (Tarea 1 del plan heredado). Revivir el borde de `danger` o del `:hover`.
- Props nuevas o renombradas; `!important` nuevo; cualquier `style` con interpolación de props (no se agrega
  ninguno: el borde del fantasma sale de un mapa fijo).
- La medición en navegador (banco `tacto-objetivos.py`, ocho capturas, `npm run a11y:vitrina`) queda pendiente de un
  job de CI que instale Playwright/Chromium (`.venv-a11y`); este plan no lo crea.
- Sin push, sin PR, sin merge (los hace el arquitecto). Commit local por tarea con `git commit --only -- <rutas>`,
  mensaje en español, sin atribución a ninguna IA. `CHANGELOG.md` bajo `## [Sin publicar]`.
- `vendor/` y `.venv-a11y/` prestados no se actualizan ni se commitean.

## Prohibiciones del entorno (regla fija desde el 1-dic, ampliada el 2-dic)

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma salvo que el plan traiga una línea `## Docker permitido`
  (este no la trae), e inspeccionar contenedores, procesos o servicios ajenos
  (`docker inspect`, `ps e`, `/proc/*/environ`, `systemctl show-environment` y similares).
- Prohibido leer el entorno, archivos `.env`, credenciales o llaves de otros repos, servicios o usuarios.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`, nunca a mano.
- En local, solo el test puntual de cada tarea: sin suite completa, sin PHPStan completo, sin builds (`npm run …`),
  sin `carga-segura`, sin navegador ni Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y`.
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
