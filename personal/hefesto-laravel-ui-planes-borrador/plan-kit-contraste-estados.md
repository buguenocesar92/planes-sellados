# kit-contraste-estados — el error se lee en oscuro y el estado elegido no depende solo del tono

BORRADOR (2026-12-01). Corrige A1, A2 y A3 de `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-ui-20261201.md`
(WCAG 2.2 AA 1.4.3, 1.4.1 y 1.4.11). Repo `hefesto-laravel-ui`, rama `feature/claude-kit-contraste-estados` en worktree
propio bajo `~/ai-worktrees/`, base `origin/develop`. Los `archivo:línea` son de develop `3100f62`: reverificarlos al
sellar. Convenciones: `DESIGN.md` (§1, §7, §8, §10) y la skill `blade-livewire-design`.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

No se agrega ningún token, ninguna prop y ningún `style` con interpolación. Todo el arreglo son clases y reglas en el
bloque de estilos de cada componente (DESIGN §7), con tokens que ya existen en las dos hojas y en los dos temas.

## Diagnóstico

Razones calculadas con la fórmula de luminancia relativa W3C sobre los hex de las dos hojas (`hefesto-ui.css:42-155` claro,
`:231-289` oscuro; `hefesto-ui-filament.css:7-125` claro, `:141-200` oscuro), resolviendo `var()` y `color-mix()` igual que
`tokenColor()` de `tests/Pest.php:171`.

- **A1 (1.4.3)** `resources/views/components/rut-input.blade.php:235-246`: la región del veredicto del dígito verificador
  pinta `color:var(--hf-danger-fg)` en su `style` (`:241`) sin fondo propio. `date-input.blade.php:215-226` hace lo mismo
  con el aviso de orden del rango (`:221`). El texto mide 11,5 px, así que necesita 4,5:1. Medido, `--hf-danger-fg` sobre
  la superficie del anfitrión:

  | Paleta | `bg` | `surface` | `surface-2` | `surface-3` | sobre `--hf-danger-bg` |
  |---|---|---|---|---|---|
  | `hefesto-ui.css` claro | 5,86 | 6,34 | 5,86 | 5,46 | 5,48 |
  | `hefesto-ui.css` oscuro | 5,11 | 4,81 | **4,44** | **4,17** | 4,75 |
  | filament claro | 7,18 | 7,82 | 7,05 | 6,61 | 6,10 |
  | filament oscuro | 7,85 | 7,04 | 7,33 | 6,29 | 5,17 |

  Falla solo en el oscuro de `hefesto-ui.css`, sobre `surface-2` y `surface-3` (tarjeta y sección de formulario). Con el
  fondo propio pasa en las cuatro. `input.blade.php:141`, `select.blade.php:128` y `combobox.blade.php:402` ya llevan
  `background:var(--hf-danger-bg);border-radius:var(--hf-radius-sm);padding:2px 6px;`. `tests/ContrasteMensajeErrorTest.php:24-31`
  solo vigila `input`, `select` y `switch`. Diferencia con esos tres: la región de `rut-input` y `date-input` existe
  siempre y reserva su alto (`min-height:15px`), esté o no el mensaje; un fondo fijo dejaría una barra roja vacía.
- **A2 (1.4.1, 1.4.11)** `rating.blade.php:29` (solo lectura) y `:44-54` (interactivo) escriben el mismo glifo `★` para
  la estrella marcada y la sin marcar. Solo cambia el color: `.hf-star` usa `--hf-hint` (`:63`) y `.hf-star--on` usa
  `--star` (`:70`), que sale de `tone` (`:10`). Diferencia entre los dos estados:

  | Paleta | `accent` | `warn` | `ok` |
  |---|---|---|---|
  | `hefesto-ui.css` claro | 1,04 | 1,12 | 1,01 |
  | `hefesto-ui.css` oscuro | 1,57 | 1,57 | 1,48 |
  | filament claro | 1,41 | 1,11 | 1,15 |
  | filament oscuro | 1,76 | 1,99 | 1,80 |

  El rango real es 1,01 a 1,99:1 (la auditoría midió solo `accent` en el panel y dio 1,76 como techo). Cada estado sí
  pasa 3:1 contra las cuatro superficies (peor caso: `--hf-hint` 4,51:1), así que el defecto es solo la falta de una
  señal que no sea el tono.
- **A3 (1.4.11, 1.4.1)** `segmented.blade.php:136` pinta el contenedor con `--hf-surface-2`; la opción elegida
  (`.hf-seg--on` en `:218`, `.hf-seg:has(input:checked)` en `:213`) se marca con relleno `--hf-surface`, texto
  `--hf-text` y `--hf-shadow`; las demás (`.hf-seg`, `:188-191`) van sin relleno y con `--hf-muted`:

  | Paleta | relleno contra contenedor | texto elegido contra no elegido |
  |---|---|---|
  | `hefesto-ui.css` claro | 1,08 | 2,68 |
  | `hefesto-ui.css` oscuro | 1,08 | 2,81 |
  | filament claro | 1,11 | 2,52 |
  | filament oscuro | 1,04 | 1,95 |

  Ninguna señal llega a 3:1 y la sombra desaparece con colores forzados. `selector-tema.blade.php:158` rinde un
  `<x-hefesto::segmented>` y repite el par de reglas de la elegida en `:224-227` (solo `background`, `color` y
  `box-shadow`): hereda el defecto y heredará el arreglo sin tocarlo.
- **Consumidores internos (lección 3).** `selector-tema.blade.php:158` es el único componente que rinde `segmented`.
  `date-input.blade.php:177,194` se rinde a sí mismo en modo simple. `busy-region.blade.php:55` y `app-shell.blade.php:13`
  solo los nombran en comentarios. Vitrina y banco: `workbench/ejemplos.php:54,56,112`,
  `workbench/resources/views/formulario.blade.php:4-5`, `tests/GeneraVitrinaTest.php:59,91,92`.
- **Pruebas que leen estos componentes y deben seguir en verde.**
  `tests/ComponentesDatosTest.php:127-137` (cuenta `hf-star--ro hf-star--on`, `role="radio"`, `aria-checked`),
  `tests/ComponentesAccesibilidadTest.php:43-50` (exige `min-width:24px`, `min-height:24px` y `color:var(--hf-hint)` en
  `rating`), `tests/SegmentedFocoRespaldoTest.php` (todo `:has()` dentro de `@supports`, respaldo de foco fuera),
  `tests/SelectorDeTemaTest.php:396-415` (reglas `:has()` de `selector-tema`), `tests/BarraDeLoteTest.php:420-427`
  (`.hf-seg-grupo`, `.hf-seg-aplicar`), `tests/CamposChilenosTest.php:140-203` (regiones vivas de `rut-input`),
  `tests/CamposConErrorTest.php:416-430` (`paint()` de `rut-input`), `tests/navegador/selector-tema.py:96-98,505`
  (lee la clase `hf-seg--on`).
- **Restricciones de la suite.** `tests/ArchivosDePruebaIndependientesTest.php`: un archivo de prueba no llama funciones
  declaradas en otro. Ya existen como funciones globales `contraste()` (`ContrasteMensajeErrorTest.php:34`),
  `reglasCss()`, `cssSegmented()` y `partirPorSupports()` (`SegmentedFocoRespaldoTest.php:30-101`): los ayudantes
  nuevos llevan prefijo `cde` para no chocar. Se reutilizan los compartidos: `ratioContraste`, `bloqueTrasAncla`,
  `tokenColor` (`tests/Pest.php`), `paletasDelPaquete()` (`tests/Helpers/PaletasYTonosDeAlerta.php:22`),
  `fuenteDeLaVista()` y `fuenteDeAlpine()` (`tests/Helpers/FuentesEnDisco.php:25,53`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son clases y reglas CSS en el bloque de estilos de tres componentes Blade; no hay estructura de objetos que ordenar.

## Tarea 1 — El aviso propio de `rut-input` y `date-input` lleva su fondo de error (A1)

**Archivos:** `resources/views/components/rut-input.blade.php`, `resources/views/components/date-input.blade.php`,
`tests/ContrasteDeEstadosTest.php` (nuevo).

**Contrato:**

- La región del veredicto (`rut-input`, la del `data-message` en `:235-242`) y la del aviso de orden (`date-input`,
  `:215-222`) reciben la clase `hf-campo-aviso` siempre, y `hf-campo-aviso--on` cuando hay mensaje:
  - desde el servidor, con `@class([...])` según `$hfRutDvError` / `$hfDateOrderError` (funciona sin JS);
  - desde Alpine, con `x-bind:class="{ 'hf-campo-aviso--on': message }"` (mismo patrón que `rating.blade.php:50-51`:
    clase del servidor más `:class` de objeto, que la quita cuando deja de cumplirse).
- En el bloque de estilos de **cada uno** de los dos componentes (DESIGN §7, se repite a propósito):
  `.hf-campo-aviso { padding:2px 6px; border-radius:var(--hf-radius-sm); }` y
  `.hf-campo-aviso--on { background:var(--hf-danger-bg); }`. El relleno va siempre para que la región mida lo mismo con
  y sin mensaje (no hay salto al aparecer el aviso); el fondo solo con mensaje (sin barra roja vacía).
- **No se toca el atributo `style` de esas regiones** (`rut-input.blade.php:241`, `date-input.blade.php:221`): el color
  del texto sigue ahí. Esa misma línea la edita el carril `ui-tacto-y-movil` (tamaño de letra y alto reservado); dejarla
  intacta evita el conflicto. Como el `style` no declara `background` ni `padding`, la clase no compite con él y no hace
  falta `!important` (lección 7).
- No cambia: props, ids, `role="status"`, `aria-live`, `data-message`, el icono, el texto del mensaje, el eco de fecha
  del modo simple (`date-input.blade.php:262-267`, usa `--hf-muted`, no es un error), ni el mensaje `error` del
  servidor, que ya lo pinta `input` con su fondo.
- Los comentarios dentro del bloque de estilos no nombran directivas de Blade con arroba (DESIGN §8).

**Test (escribirlo primero; archivo nuevo `tests/ContrasteDeEstadosTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * A1 / A2 / A3 de la auditoría del 2026-12-01: el aviso propio de rut-input y
 * date-input quedaba en 4,17:1 en oscuro, la estrella marcada de rating se
 * distinguía de la vacía solo por el tono (1,01 a 1,99:1) y la opción elegida de
 * segmented no llegaba a 3:1 contra las demás. Todo se mide con los tokens
 * REALES de las dos hojas y los dos temas, no buscando cadenas.
 */

/** El CSS del bloque de estilos de un componente, sin comentarios. */
function cdeCss(string $componente): string
{
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista($componente));
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $fuente, $m);

    return (string) preg_replace('#/\*.*?\*/#s', '', implode("\n", $m[1]));
}

/**
 * `a:b;c:d` como mapa. Sirve para el cuerpo de una regla y para un atributo style.
 *
 * @return array<string, string>
 */
function cdePares(string $texto): array
{
    $pares = [];

    foreach (explode(';', $texto) as $par) {
        if (str_contains($par, ':')) {
            [$propiedad, $valor] = explode(':', $par, 2);
            $pares[trim($propiedad)] = trim($valor);
        }
    }

    return $pares;
}

/**
 * Las declaraciones de todas las reglas cuyo selector es EXACTAMENTE `$selector`
 * (dentro o fuera de un bloque condicional), acumuladas en orden de aparición.
 *
 * @return array<string, string>
 */
function cdeDeclaraciones(string $css, string $selector): array
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);
    $declaraciones = [];

    foreach ($reglas as [, $selectores, $cuerpo]) {
        $lista = array_map(
            fn (string $s) => trim((string) preg_replace('/\s+/', ' ', $s)),
            explode(',', $selectores),
        );

        if (in_array($selector, $lista, true)) {
            $declaraciones = array_merge($declaraciones, cdePares($cuerpo));
        }
    }

    return $declaraciones;
}

/** El nombre del token `--hf-*` que usa un valor CSS, o null si no usa ninguno. */
function cdeToken(?string $valor): ?string
{
    return preg_match('/var\(\s*--hf-([a-z0-9-]+)\s*[,)]/', (string) $valor, $m) ? $m[1] : null;
}

/** El valor de un atributo de una etiqueta de apertura, o cadena vacía. */
function cdeAtributo(string $etiqueta, string $nombre): string
{
    return preg_match('/\s'.preg_quote($nombre, '/').'="([^"]*)"/', $etiqueta, $m)
        ? html_entity_decode($m[1])
        : '';
}

/**
 * El color de `--hf-{$token}` en una de las paletas de `paletasDelPaquete()`.
 *
 * @param  array{0: string, 1: string}  $paleta
 */
function cdeColor(array $paleta, string $token): string
{
    [$hoja, $ancla] = $paleta;
    $color = tokenColor(bloqueTrasAncla($hoja, $ancla), $hoja, $token);

    expect($color)->not->toBeNull("No se pudo resolver --hf-{$token} en una de las paletas.");

    return (string) $color;
}

/** El HTML de un componente sin su bloque de estilos (Blade::render lo repite en cada render). */
function cdeSinEstilo(string $blade): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade));
}

/** La etiqueta de apertura de la región de aviso propia del campo: la que lleva `data-message`. */
function cdeRegionDeAviso(string $blade): string
{
    expect((bool) preg_match('/<div\b[^<>]*\bdata-message="[^"]*"[^<>]*>/', cdeSinEstilo($blade), $m))->toBeTrue(
        'El componente no rinde su región de aviso (la del data-message).'
    );

    return $m[0] ?? '';
}

/**
 * Lo que el componente le fija a una etiqueta: las reglas de sus clases y,
 * encima, su style en línea (que gana a cualquier clase).
 *
 * @return array<string, string>
 */
function cdePintura(string $etiqueta, string $css): array
{
    $pintura = [];

    foreach (preg_split('/\s+/', cdeAtributo($etiqueta, 'class'), -1, PREG_SPLIT_NO_EMPTY) ?: [] as $clase) {
        $pintura = array_merge($pintura, cdeDeclaraciones($css, '.'.$clase));
    }

    return array_merge($pintura, cdePares(cdeAtributo($etiqueta, 'style')));
}

it('el aviso propio del campo llega a 4,5:1 en las dos hojas y los dos temas, lo ponga donde lo ponga el anfitrión', function (string $componente, string $conAviso) {
    $pintura = cdePintura(cdeRegionDeAviso($conAviso), cdeCss($componente));

    $texto = cdeToken($pintura['color'] ?? null);
    $fondo = cdeToken($pintura['background'] ?? $pintura['background-color'] ?? null);

    expect($texto)->not->toBeNull("El aviso de «{$componente}» no pinta su texto con un token.");

    $fallos = [];

    foreach (paletasDelPaquete() as $nombre => $paleta) {
        // Con fondo propio el contraste lo fija el componente. Sin él lo decide la
        // superficie donde el anfitrión ponga el campo, y hay que medirlas todas.
        $detras = $fondo !== null ? [$fondo] : ['bg', 'surface', 'surface-2', 'surface-3'];

        foreach ($detras as $superficie) {
            $ratio = ratioContraste(cdeColor($paleta, (string) $texto), cdeColor($paleta, $superficie));

            if ($ratio < 4.5) {
                $fallos[] = sprintf('%s: --hf-%s sobre --hf-%s = %.2f:1', $nombre, $texto, $superficie, $ratio);
            }
        }
    }

    expect($fallos)->toBe([],
        "El aviso de «{$componente}» (11,5 px) no llega a 4,5:1 (WCAG 1.4.3):\n  ".implode("\n  ", $fallos)
    );
})->with([
    'rut-input con dígito verificador malo' => ['rut-input', '<x-hefesto::rut-input name="rut" value="12.345.678-9" />'],
    'date-input con el rango al revés' => ['date-input', '<x-hefesto::date-input range name="periodo" from-value="2026-12-10" to-value="2026-12-01" />'],
]);

it('sin aviso la región no pinta fondo de error, y Alpine lo enciende y lo apaga con el mensaje', function (string $componente, string $sinAviso) {
    $etiqueta = cdeRegionDeAviso($sinAviso);
    $pintura = cdePintura($etiqueta, cdeCss($componente));

    expect(isset($pintura['background']) || isset($pintura['background-color']))->toBeFalse(
        "«{$componente}» pinta el fondo de error aunque no haya mensaje: queda una barra roja vacía bajo el campo."
    );

    // El veredicto del cliente llega después del render: la clase tiene que seguir a `message`.
    $enlace = cdeAtributo($etiqueta, 'x-bind:class').cdeAtributo($etiqueta, ':class');

    expect(str_contains($enlace, 'message'))->toBeTrue(
        "La región de «{$componente}» no enlaza su clase con el mensaje de Alpine: el aviso que aparece ".
        'al salir del campo quedaría sin fondo propio.'
    );
})->with([
    'rut-input con RUT válido' => ['rut-input', '<x-hefesto::rut-input name="rut" value="12.345.678-5" />'],
    'date-input con el rango en orden' => ['date-input', '<x-hefesto::date-input range name="periodo" from-value="2026-12-01" to-value="2026-12-10" />'],
]);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-contraste-estados 1 --rojo 'vendor/bin/pest tests/ContrasteDeEstadosTest.php'` →
  falla: la primera prueba lista `hefesto-ui.css · oscuro` con 4,44:1 (`surface-2`) y 4,17:1 (`surface-3`) en los dos
  componentes; la segunda falla por el enlace de Alpine.
- Verde: `bash $S/verificar.sh kit-contraste-estados 1 'vendor/bin/pest tests/ContrasteDeEstadosTest.php'`
  → todo verde. Las pruebas de regresión (`CamposChilenosTest`, `CamposConErrorTest`, `ContrasteMensajeErrorTest`,
  `ComponentesFormularioTest`, `FormularioDeTramiteTest`, `PlantillasCompilanTest`, `TodosRendericanTest`) las corre
  el CI con la suite completa, no el constructor.

**Criterios de aceptación:** las cuatro pruebas nuevas pasan; con mensaje el aviso mide 4,75:1 o más en las cuatro
paletas; sin mensaje no hay fondo; el `style` de las dos regiones queda byte a byte como estaba.

## Tarea 2 — La estrella vacía es un contorno y la marcada va rellena (A2)

**Archivos:** `resources/views/components/rating.blade.php`, `tests/ContrasteDeEstadosTest.php`.

**Contrato:**

- El glifo deja de escribirse en el marcado (`rating.blade.php:29` y `:54`) y lo pone el bloque de estilos según el
  estado, con estos selectores exactos: `.hf-star::before { content:"☆"; }` (U+2606, contorno) y
  `.hf-star--on::before { content:"★"; }` (U+2605, rellena). Así el servidor, el `:class` de Alpine (`:51`) y la
  vista previa al pasar el mouse cambian la forma con la misma clase que ya cambian hoy, sin tocar el `x-data`.
- No cambia: props, `--star` en el `style` (ya existe, no es nuevo), colores (`--hf-hint` sin marcar, `--star`
  marcada), `role`, `aria-label`, `aria-checked`, `tabindex`, el objetivo de 24×24, el foco, el campo oculto ni las
  transiciones (la forma cambia al instante; no hay movimiento nuevo que apagar con `prefers-reduced-motion`).
- El `<span>` de solo lectura sigue `aria-hidden` y el `<button>` conserva su `aria-label`: el contenido generado no
  cambia lo que anuncia el lector.
- Se actualiza el comentario de `:61-62` para decir que la forma, y no solo el tono, lleva el estado.

**Test (agregar a `tests/ContrasteDeEstadosTest.php`):**

```php
it('la estrella marcada y la sin marcar se distinguen por la forma, no solo por el tono', function (string $tono) {
    $css = cdeCss('rating');
    $html = cdeSinEstilo('<x-hefesto::rating :value="3" readonly tone="'.$tono.'" />');

    preg_match_all('#(<span\b[^<>]*\bhf-star\b[^<>]*>)(.*?)</span>#s', $html, $estrellas, PREG_SET_ORDER);

    expect(count($estrellas))->toBe(5, 'rating en solo lectura no rinde sus cinco estrellas.');

    // La forma de una estrella: su texto y, si no trae, el contenido generado de su estado.
    $glifoDelEstilo = function (bool $marcada) use ($css): string {
        $declaraciones = cdeDeclaraciones($css, '.hf-star::before');

        if ($marcada) {
            $declaraciones = array_merge($declaraciones, cdeDeclaraciones($css, '.hf-star--on::before'));
        }

        return trim($declaraciones['content'] ?? '', " \"'");
    };

    $formas = ['marcada' => [], 'sin marcar' => []];
    $tokenMarcada = null;

    foreach ($estrellas as [, $etiqueta, $texto]) {
        $clases = preg_split('/\s+/', cdeAtributo($etiqueta, 'class'), -1, PREG_SPLIT_NO_EMPTY) ?: [];
        $marcada = in_array('hf-star--on', $clases, true);
        $glifo = trim(strip_tags($texto));

        $formas[$marcada ? 'marcada' : 'sin marcar'][] = $glifo !== '' ? $glifo : $glifoDelEstilo($marcada);

        if ($marcada) {
            $tokenMarcada = cdeToken(cdePares(cdeAtributo($etiqueta, 'style'))['--star'] ?? null);
        }
    }

    $llena = array_values(array_unique($formas['marcada']));
    $vacia = array_values(array_unique($formas['sin marcar']));
    $tokenVacia = cdeToken(cdeDeclaraciones($css, '.hf-star')['color'] ?? null);

    expect(count($formas['marcada']))->toBe(3)->and(count($formas['sin marcar']))->toBe(2);
    expect(count($llena) === 1 && count($vacia) === 1 && $llena[0] !== '' && $vacia[0] !== '')->toBeTrue(
        'Cada estado tiene que dibujar un glifo, y el mismo en todas sus estrellas.'
    );
    expect($tokenMarcada !== null && $tokenVacia !== null)->toBeTrue('rating no pinta sus estrellas con tokens.');

    $formaDistinta = $llena[0] !== $vacia[0];
    $fallos = [];

    foreach (paletasDelPaquete() as $nombre => $paleta) {
        $colorLlena = cdeColor($paleta, (string) $tokenMarcada);
        $colorVacia = cdeColor($paleta, (string) $tokenVacia);
        $entreEstados = ratioContraste($colorLlena, $colorVacia);

        // 1.4.1: si la forma es la misma, el tono tendría que separar los estados a 3:1.
        if (! $formaDistinta && $entreEstados < 3.0) {
            $fallos[] = sprintf('%s: misma forma (%s) y %.2f:1 entre marcada y sin marcar', $nombre, $llena[0], $entreEstados);
        }

        // 1.4.11: cada estado se sigue viendo contra las cuatro superficies.
        foreach (['bg', 'surface', 'surface-2', 'surface-3'] as $superficie) {
            foreach (['marcada' => $colorLlena, 'sin marcar' => $colorVacia] as $estado => $color) {
                $ratio = ratioContraste($color, cdeColor($paleta, $superficie));

                if ($ratio < 3.0) {
                    $fallos[] = sprintf('%s: la estrella %s sobre --hf-%s = %.2f:1', $nombre, $estado, $superficie, $ratio);
                }
            }
        }
    }

    expect($fallos)->toBe([],
        "rating tono «{$tono}»: el estado de la estrella depende solo del color (WCAG 1.4.1 / 1.4.11):\n  ".implode("\n  ", $fallos)
    );
})->with(['accent', 'warn', 'ok']);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-contraste-estados 2 --rojo 'vendor/bin/pest tests/ContrasteDeEstadosTest.php --filter="la estrella marcada"'`
  → falla en los tres tonos y las cuatro paletas con «misma forma (★)» y razones entre 1,01 y 1,99:1.
- Verde: `bash $S/verificar.sh kit-contraste-estados 2 'vendor/bin/pest tests/ContrasteDeEstadosTest.php'`
  → todo verde. La regresión (`ComponentesDatosTest`, `ComponentesAccesibilidadTest`, `ComponentesLivewireTest`,
  `BuscadorEnListaLargaTest`, `FocoVisibleTest`, `PlantillasCompilanTest`, `TodosRendericanTest`) va al CI.

**Criterios de aceptación:** la prueba pasa en los tres tonos; el HTML sigue trayendo cinco `.hf-star` con las mismas
clases y atributos ARIA; ningún color cambió.

## Tarea 3 — La opción elegida de `segmented` lleva un borde propio (A3)

**Archivos:** `resources/views/components/segmented.blade.php`, `tests/ContrasteDeEstadosTest.php`.
**No se toca `selector-tema.blade.php`.**

**Contrato (solo el bloque de estilos, `:188-218`):**

- La elegida gana un borde que las demás no tienen: `.hf-seg--on` (`:218`) y `.hf-seg:has(input:checked)` (`:213`)
  agregan `border:2px solid var(--hf-accent);padding:4px 12px;`. La regla que apaga la que dejó el servidor,
  `.hf-seg--on:has(input:not(:checked))` (`:214`), agrega `border:0;padding:6px 14px;`. `.hf-seg` (`:188-191`) sigue
  sin borde y con `padding:6px 14px`: borde más relleno suman lo mismo, así que la píldora no cambia de tamaño.
- Por qué borde presente o ausente y no un borde transparente en todas: con colores forzados un borde transparente se
  vuelve visible en todas las opciones y la señal se pierde. La presencia del borde es la señal que no depende del
  color; además mide, contra el contenedor y contra su propio relleno, 5,06 y 5,47 (claro), 7,77 y 8,43 (oscuro),
  6,77 y 7,52 (filament claro), 9,54 y 9,16 (filament oscuro): sobre 3:1 en las cuatro.
- Las reglas con `:has()` siguen dentro de su `@supports selector(:has(*))` (`:208-217`); `.hf-seg--on` sigue fuera,
  como respaldo. El foco (`:200-201,215-216`) no cambia: su `outline` de 3 px va 2 px hacia adentro del borde, así
  que elegida y enfocada se siguen distinguiendo.
- La `transition` de `.hf-seg` (`:191`) no se toca: el borde aparece al instante, sin movimiento nuevo.
- No cambia: props, marcado, `x-data`, autoenvío, botón de respaldo, relleno, color del texto ni sombra.
- `selector-tema`: hereda el borde porque rinde `segmented` y sus reglas propias (`selector-tema.blade.php:224-227`)
  no declaran `border` ni `padding`. La trampa de especificidad de `selector-tema.blade.php:191-198` (`color-scheme`)
  la arregla el plan `kit-tokens-base`; este plan no la toca.

**Test (agregar a `tests/ContrasteDeEstadosTest.php`):**

```php
/**
 * Lo que ocupa una píldora por lado: relleno más borde, en píxeles (vertical, horizontal).
 *
 * @param  array<string, string>  $declaraciones
 * @return array{0: float, 1: float}
 */
function cdeCaja(array $declaraciones): array
{
    preg_match_all('/([0-9.]+)px/', $declaraciones['padding'] ?? '', $relleno);
    $borde = preg_match('/^([0-9.]+)px/', $declaraciones['border'] ?? '', $b) ? (float) $b[1] : 0.0;

    return [
        (float) ($relleno[1][0] ?? 0) + $borde,
        (float) ($relleno[1][1] ?? $relleno[1][0] ?? 0) + $borde,
    ];
}

it('la opción elegida de segmented lleva un borde propio que llega a 3:1 contra el contenedor y contra su relleno', function () {
    $css = cdeCss('segmented');
    $html = cdeSinEstilo('<x-hefesto::segmented name="estado" value="pend" :options="[\'todos\' => \'Todos\', \'pend\' => \'Pendientes\']" />');

    expect((bool) preg_match('/<div role="radiogroup"[^<>]*>/', $html, $grupo))->toBeTrue('segmented no rinde su radiogroup.');
    expect(substr_count($html, 'hf-seg--on'))->toBe(1, 'El servidor tiene que marcar exactamente una opción.');

    $base = cdeDeclaraciones($css, '.hf-seg');
    $elegida = array_merge($base, cdeDeclaraciones($css, '.hf-seg--on'));

    $contenedor = cdeToken(cdePares(cdeAtributo($grupo[0] ?? '', 'style'))['background'] ?? null);
    $relleno = cdeToken($elegida['background'] ?? null);
    $textoElegida = cdeToken($elegida['color'] ?? null);
    $textoResto = cdeToken($base['color'] ?? null);
    $borde = cdeToken($elegida['border'] ?? $elegida['border-color'] ?? null);

    expect($contenedor !== null && $relleno !== null && $textoElegida !== null && $textoResto !== null)->toBeTrue(
        'segmented no pinta el contenedor, el relleno o el texto con tokens.'
    );

    // La señal es que el borde EXISTA solo en la elegida: un borde transparente en
    // todas se vuelve visible con colores forzados y deja de distinguir nada.
    expect(isset($base['border']) || isset($base['border-color']))->toBeFalse(
        'Las opciones no elegidas no pueden llevar borde propio.'
    );

    $fallos = [];

    foreach (paletasDelPaquete() as $nombre => $paleta) {
        $fondo = cdeColor($paleta, (string) $contenedor);
        $pildora = cdeColor($paleta, (string) $relleno);

        if ($borde === null) {
            $fallos[] = sprintf(
                '%s: la elegida no tiene borde; el relleno difiere %.2f:1 del contenedor y el texto %.2f:1 del no elegido',
                $nombre,
                ratioContraste($pildora, $fondo),
                ratioContraste(cdeColor($paleta, (string) $textoElegida), cdeColor($paleta, (string) $textoResto)),
            );

            continue;
        }

        foreach (['el contenedor' => $fondo, 'su relleno' => $pildora] as $junto => $color) {
            $ratio = ratioContraste(cdeColor($paleta, $borde), $color);

            if ($ratio < 3.0) {
                $fallos[] = sprintf('%s: el borde --hf-%s contra %s = %.2f:1', $nombre, $borde, $junto, $ratio);
            }
        }

        // El texto sigue legible en los dos estados (1.4.3).
        if (ratioContraste(cdeColor($paleta, (string) $textoResto), $fondo) < 4.5) {
            $fallos[] = $nombre.': el texto de la opción no elegida baja de 4,5:1 sobre el contenedor';
        }

        if (ratioContraste(cdeColor($paleta, (string) $textoElegida), $pildora) < 4.5) {
            $fallos[] = $nombre.': el texto de la opción elegida baja de 4,5:1 sobre su relleno';
        }
    }

    expect($fallos)->toBe([],
        "La opción elegida de segmented no se distingue a 3:1 por nada que no sea el tono (WCAG 1.4.11 / 1.4.1):\n  ".implode("\n  ", $fallos)
    );
});

it('el borde sigue al radio marcado y la píldora no cambia de tamaño al elegirla', function () {
    $css = cdeCss('segmented');

    $base = cdeDeclaraciones($css, '.hf-seg');
    $servidor = cdeDeclaraciones($css, '.hf-seg--on');
    $marcada = cdeDeclaraciones($css, '.hf-seg:has(input:checked)');
    $apagada = cdeDeclaraciones($css, '.hf-seg--on:has(input:not(:checked))');

    expect(cdeToken($servidor['border'] ?? null))->not->toBeNull('`.hf-seg--on` no declara el borde de la elegida.');
    expect($marcada['border'] ?? null)->toBe($servidor['border'] ?? null,
        'Con wire:model o sin JS manda el radio marcado: `.hf-seg:has(input:checked)` tiene que llevar el mismo borde.'
    );
    expect((bool) preg_match('/^(0|none)\b/', $apagada['border'] ?? ''))->toBeTrue(
        'La opción que el servidor dejó marcada conserva el borde cuando el radio marcado ya es otro: se verían dos elegidas.'
    );

    $tamano = cdeCaja($base);

    expect(cdeCaja(array_merge($base, $servidor)))->toBe($tamano, 'La opción elegida mide distinto que las demás: el grupo salta al elegir.');
    expect(cdeCaja(array_merge($base, $marcada)))->toBe($tamano, 'La opción marcada por :has() mide distinto que las demás.');
    expect(cdeCaja(array_merge($base, $servidor, $apagada)))->toBe($tamano, 'La opción apagada no vuelve a su tamaño.');
});

it('selector-tema hereda el borde de segmented sin redeclararlo', function () {
    $html = cdeSinEstilo('<x-hefesto::selector-tema action="/preferencias/tema" value="oscuro" />');

    expect(substr_count($html, 'class="hf-seg hf-seg--on"'))->toBe(1, 'selector-tema no marca exactamente una opción.');

    $propio = cdeCss('selector-tema');

    foreach (['.hf-tema .hf-seg:has(input:checked)', '.hf-tema .hf-seg--on:not(:has(input:checked))'] as $selector) {
        $declaraciones = cdeDeclaraciones($propio, $selector);

        expect($declaraciones)->not->toBe([], "selector-tema ya no declara «{$selector}»: revisa esta prueba.");
        expect(isset($declaraciones['border']) || isset($declaraciones['border-color']) || isset($declaraciones['padding']))->toBeFalse(
            "«{$selector}» pisa el borde o el relleno que segmented le da a la opción elegida."
        );
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-contraste-estados 3 --rojo 'vendor/bin/pest tests/ContrasteDeEstadosTest.php --filter="segmented|radio marcado"'`
  → fallan las dos primeras: «la elegida no tiene borde» con 1,08 / 2,68, 1,08 / 2,81, 1,11 / 2,52 y 1,04 / 1,95.
  (La de `selector-tema` es un candado y ya pasa hoy.)
- Verde: `bash $S/verificar.sh kit-contraste-estados 3 'test ! -e .venv-a11y && vendor/bin/pest tests/ContrasteDeEstadosTest.php tests/SegmentedFocoRespaldoTest.php tests/SelectorDeTemaTest.php'`
  → todo verde. `SelectorDeTemaTest` trae un banco de navegador: el `test ! -e .venv-a11y` garantiza que localmente
  se salta y no abre Chromium (va porque la tarea fija el candado de `selector-tema`). `BarraDeLoteTest`,
  `ComponentesDatosTest`, `ComponentesLivewireTest`, `FocoVisibleTest` y `PlantillasCompilanTest` van al CI.

**Criterios de aceptación:** las pruebas pasan; `selector-tema.blade.php` no aparece en el diff; el borde de la elegida
mide 5,06:1 o más contra el contenedor en las cuatro paletas.

## Tarea 4 — Medido en un navegador, en las dos hojas y los dos temas

**Archivos:** `tests/ContrasteDeEstadosNavegadorTest.php` (nuevo), `tests/navegador/contraste-de-estados.py` (nuevo),
`tests/ContrasteDeEstadosBancoEstaticoTest.php` (nuevo), `CHANGELOG.md` (tres líneas bajo `## [Sin publicar]`).

**Regla del 2-dic.** El banco se escribe completo, pero ni el constructor ni el CI lo ejecutan hoy: en local no se
abre navegador y el CI (`.github/workflows/ci.yml`) no instala `.venv-a11y` (Playwright/Chromium), así que la prueba
de navegador se **salta** en los dos lados. El rojo/verde local de esta tarea es la prueba estática
`tests/ContrasteDeEstadosBancoEstaticoTest.php` (abajo), que falla mientras falten el script del banco, sus
contextos o las líneas del `CHANGELOG.md`.

Mismo patrón que `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` (lección 9): banco estático
en `build/contraste-de-estados/` (ignorado por git), cuatro páginas (dos hojas × dos temas), se salta con motivo si no
está `.venv-a11y/bin/python`. Alpine se hornea con `fuenteDeAlpine()` como en `tests/GuardiaDeSesionTest.php:507`.

**Test (escribirlo primero; archivo nuevo `tests/ContrasteDeEstadosNavegadorTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * A1 / A2 / A3 MEDIDOS EN EL NAVEGADOR. `tests/ContrasteDeEstadosTest.php` calcula
 * el contraste con los tokens; acá se mide lo que de verdad se pinta: el fondo
 * compuesto detrás del aviso, la tinta de cada estrella y el borde computado de
 * la opción elegida, en las dos hojas y los dos temas (DESIGN §7).
 */

/** El Python del entorno de la reja (`npm run a11y:instalar`), o null si no está. */
function cdePythonDelBanco(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/contraste-de-estados/', function () {
    $dir = __DIR__.'/../build/contraste-de-estados';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $alpine = fuenteDeAlpine();

    // La tarjeta va sobre --hf-surface-3: el peor caso que midió la auditoría.
    $piezas = Blade::render(
        '<section id="tarjeta" class="banco-tarjeta">'
        .'<x-hefesto::rut-input name="rut_malo" value="12.345.678-9" />'
        .'<x-hefesto::rut-input name="rut_bueno" value="12.345.678-5" />'
        .'<p id="tras-rut">Este párrafo no se mueve cuando aparece el aviso.</p>'
        .'<x-hefesto::date-input range name="periodo" from-value="2026-12-10" to-value="2026-12-01" />'
        .'</section>'
        .'<p id="estrellas">'
        .'<x-hefesto::rating id="ro-accent" :value="3" readonly /> '
        .'<x-hefesto::rating id="ro-warn" :value="3" readonly tone="warn" /> '
        .'<x-hefesto::rating id="ro-ok" :value="3" readonly tone="ok" /> '
        .'<x-hefesto::rating id="rw" :value="2" name="nota" />'
        .'</p>'
        .'<form id="form-seg" method="get" action="#">'
        .'<x-hefesto::segmented id="seg" name="estado" value="pend" :autosubmit="false" label="Filtrar por estado"'
        .' :options="[\'todos\' => \'Todos\', \'pend\' => \'Pendientes\', \'cerr\' => \'Cerrados\']" />'
        .'</form>'
        .'<x-hefesto::selector-tema action="#" value="sistema" />'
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

        // El armazón no aporta ni un color: todo sale de los tokens.
        $armazon = 'body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}'
            .'.banco-tarjeta{background:var(--hf-surface-3);padding:16px;margin-bottom:16px}';

        $guion = $alpine !== null ? '<script data-banco="alpine-core">'.$alpine.'</script>' : '';

        $cuerpo = $panel
            ? '<body class="fi-body"><div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'
                .'<section class="fi-section">'.$piezas.'</section></main></div>'.$guion.'</body>'
            : '<body><main id="hf-contenido" tabindex="-1">'.$piezas.'</main>'.$guion.'</body>';

        $pagina = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($oscuro ? ' class="dark"' : '').' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de contraste de estados — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .$cuerpo.'</html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);

        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
        expect(str_contains($pagina, 'data-banco="alpine-core"'))->toBeTrue(
            'El banco salió sin Alpine: corre `npm install`; sin él no se mide el aviso que aparece al salir del campo.'
        );
    }
});

it('en Chromium: el aviso, las estrellas y la opción elegida se distinguen de verdad en las cuatro páginas', function () {
    $python = cdePythonDelBanco();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: la verificación en navegador se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/contraste-de-estados.py').' '
        .escapeshellarg(__DIR__.'/../build/contraste-de-estados').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/contraste-de-estados/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador del contraste de estados falló:\n".$salida);
    // Una línea de medición por página: un script que no mide nada también sale con 0.
    expect(substr_count($salida, 'aviso rut='))->toBe(4, "Faltan mediciones:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $nombre) {
        foreach (['escritorio', '390'] as $vista) {
            expect(is_file(__DIR__.'/../build/contraste-de-estados/capturas/contraste-'.$nombre.'-'.$vista.'.png'))
                ->toBeTrue("Falta la captura {$nombre}/{$vista}.");
        }
    }
});
```

**`tests/navegador/contraste-de-estados.py` mide en Chromium, en las cuatro páginas** (reutiliza la forma de
`boton-estados.py`: `contraste()` con capas de fondo compuestas, argumentos `[banco] --capturas DIR`, salida 0 / 1 con
lista de fallos / 2 sin banco). Imprime por página una línea
`<página>: aviso rut=<r> aviso fecha=<r> tinta llena/vacía=<x> borde elegida=<r>`.

1. **A1.** En `#hf-rut-rut_malo-dv` y `#hf-date-periodo_to-order`: color del texto contra el fondo compuesto ≥ 4,5:1.
   En `#hf-rut-rut_bueno-dv`: fondo transparente. Después, con el foco puesto de forma explícita en `#hf-rut-rut_bueno`
   (lección 10), se escribe `12.345.678-9` y se sale del campo: aparece el fondo, el contraste es ≥ 4,5:1 y `#tras-rut`
   no cambió su `top` (el aviso no desplaza nada). Se vuelve a escribir `12.345.678-5` y se sale: el fondo desaparece.
2. **A2.** Para cada grupo de solo lectura (`#ro-accent`, `#ro-warn`, `#ro-ok`): el `content` computado de `::before`
   de una estrella marcada es distinto del de una sin marcar. La tinta se mide dibujando cada glifo en un `<canvas>`
   con la fuente computada de la estrella y contando píxeles opacos: marcada ≥ 1,5 veces la sin marcar, y las dos
   mayores que cero (si la fuente del equipo no trae ☆ y pinta dos cuadros iguales, esto falla y se reporta). En `#rw`:
   clic en la cuarta estrella deja cuatro con glifo relleno y `aria-checked="true"` solo en la cuarta; flecha izquierda
   baja a tres; el foco por teclado computa `outline` de 3 px.
3. **A3.** En `#seg`: exactamente una opción computa `border-top-width` > 0 y es la del radio marcado; su color de
   borde mide ≥ 3:1 contra el fondo del contenedor y contra su propio relleno; todas las opciones miden el mismo alto
   (± 0,5 px). Clic en «Cerrados»: el borde se mueve, el ancho del grupo no cambia. En `form.hf-tema`: exactamente una
   opción con borde, la marcada (solo estado inicial: elegir ahí cambiaría el tema de la página del banco).
4. **Sin JS** (`java_script_enabled=False`): en `#seg` y en `form.hf-tema`, clic en otra opción deja exactamente una
   con borde (el camino de `:has()`), y el aviso de `rut_malo` conserva su fondo y su contraste.
5. **Colores forzados** (`forced_colors="active"`): sigue habiendo exactamente una opción con borde en `#seg`, y el
   `content` de la estrella marcada sigue siendo distinto del de la vacía.
6. **Movimiento reducido** (`reduced_motion="reduce"`): `transition-duration` de `.hf-seg` y de `button.hf-star`
   computa `0s`; sin la preferencia no es `0s` (si no, la comprobación sería vacía).
7. En escritorio (1440×900) y teléfono (390×844): sin desborde horizontal y sin errores de consola. Capturas
   `contraste-<página>-escritorio.png` y `contraste-<página>-390.png` en `--capturas`. Cada contexto y cada navegador
   se cierran en un `finally`; un `TimeoutError` cuenta como fallo.

Si alguna medición no se puede hacer en el banco (por ejemplo, la tinta en `<canvas>`), el constructor escribe
`bloqueo.md` con lo que vio; no improvisa otra técnica ni relaja el umbral.

**Prueba estática (escribirla antes que el `.py`; archivo nuevo `tests/ContrasteDeEstadosBancoEstaticoTest.php`):**

```php
<?php

/*
 * EL BANCO DE CONTRASTE DE ESTADOS EXISTE Y CUBRE LO QUE PROMETE, SIN ABRIR
 * NAVEGADOR. Ni el constructor ni el CI ejecutan hoy el banco (no hay
 * `.venv-a11y`): esta prueba lee el script y el CHANGELOG para que el banco no
 * quede a medias ni se pierda en silencio. La medición real queda para el CI
 * que instale Chromium.
 */

function cdeLeer(string $relativa): string
{
    $ruta = __DIR__.'/../'.$relativa;

    expect(is_file($ruta))->toBeTrue("Falta {$relativa}.");

    return (string) file_get_contents($ruta);
}

it('el script del banco mide A1, A2 y A3 en los contextos pedidos y cierra lo que abre', function () {
    $py = cdeLeer('tests/navegador/contraste-de-estados.py');

    foreach ([
        'aviso rut=', 'aviso fecha=', 'tinta llena/vacía=', 'borde elegida=',
        '#hf-rut-rut_malo-dv', '#hf-date-periodo_to-order', '#hf-rut-rut_bueno-dv', '#tras-rut',
        '#ro-accent', '#ro-warn', '#ro-ok', '#rw', '#seg', 'form.hf-tema',
        'java_script_enabled=False', 'forced_colors', 'reduced_motion',
        '--capturas', 'finally', 'TimeoutError', 'canvas',
    ] as $pieza) {
        expect($py)->toContain($pieza);
    }

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $pagina) {
        expect($py)->toContain($pagina);
    }
});

it('la prueba de navegador se salta con motivo y exige las cuatro mediciones y las ocho capturas', function () {
    $php = cdeLeer('tests/ContrasteDeEstadosNavegadorTest.php');

    expect($php)
        ->toContain('markTestSkipped')
        ->toContain('.venv-a11y/bin/python')
        ->toContain("substr_count(\$salida, 'aviso rut=')")
        ->toContain("['escritorio', '390']");
});

it('el CHANGELOG nombra los tres arreglos bajo Sin publicar', function () {
    $changelog = cdeLeer('CHANGELOG.md');
    $inicio = strpos($changelog, '## [Sin publicar]');

    expect($inicio)->not->toBeFalse('Falta la sección «## [Sin publicar]».');

    $resto = substr($changelog, (int) $inicio + strlen('## [Sin publicar]'));
    $fin = strpos($resto, "\n## [");
    $seccion = $fin === false ? $resto : substr($resto, 0, $fin);

    expect($seccion)->toContain('rut-input')->toContain('date-input')
        ->toContain('rating')->toContain('segmented');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-contraste-estados 4 --rojo 'vendor/bin/pest tests/ContrasteDeEstadosBancoEstaticoTest.php'`
  → falla: no existen el `.py`, la prueba de navegador ni las líneas del `CHANGELOG.md`.
- Verde: `bash $S/verificar.sh kit-contraste-estados 4 'vendor/bin/pest tests/ContrasteDeEstadosBancoEstaticoTest.php'`
  → todo verde.
- `tests/ContrasteDeEstadosNavegadorTest.php` y `npm run a11y:vitrina` **no** se corren en local. El CI corre la
  primera dentro de la suite y hoy se salta (sin `.venv-a11y`); la vitrina no está en el CI.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-contraste-estados/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-contraste-estados final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-contraste-estados final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-contraste-estados final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh kit-contraste-estados final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo; los bancos de navegador
  (`ContrasteDeEstadosNavegadorTest`, `SelectorDeTemaTest`, `BarraDeLoteTest`…) se **saltan** ahí porque el CI no
  instala `.venv-a11y`.

**Criterios de aceptación:** la prueba estática pasa; el banco y su prueba de navegador quedan escritos completos
(cuatro páginas, contextos sin JS, colores forzados y movimiento reducido, ocho capturas declaradas) aunque hoy se
salten; no se exigen capturas locales; el `CHANGELOG.md` nombra los tres arreglos.

## Fuera de alcance

- NO se tocan `tests/EstilosEnLineaGuardaTest.php`, `src/Support/CssSeguro.php`, `spinner`, las tablas
  (`sortable-table`, data table), `otp-input.blade.php` (otras sesiones los tienen en curso), ni `.githooks/`, `.env`.
- Este plan **no agrega ningún `style` con interpolación** ni edita los atributos `style` que ya existen: no hay nada
  que anotar en `INTERPOLACIONES_PERMITIDAS` al rebasar. Si el constructor creyera necesitar uno, se detiene y escribe
  `bloqueo.md`.
- **No hay tokens nuevos**, así que no cambian `hefesto-ui.css` ni `hefesto-ui-filament.css`. Si en revisión se pidiera
  un token nuevo, tendría que declararse en las dos hojas y en claro y oscuro (los cuatro bloques de tema de
  `hefesto-ui.css` más `:root` y `.dark` de la de Filament); lo vigilan `tests/ContrasteTokensTest.php` («el tema del
  panel también declara el token», `:130-139`), `tests/CamposConErrorTest.php:363` y `tests/TemaFilamentTest.php`.
  Eso sería otro plan.
- `selector-tema.blade.php` no se toca: ni sus reglas de la opción elegida (`:224-227`) ni la trampa de especificidad
  de `:191-198`, que es del plan `kit-tokens-base`.
- El `style` de las regiones de aviso (`rut-input.blade.php:241`, `date-input.blade.php:221`), su tamaño de letra y su
  alto reservado: son del carril `ui-tacto-y-movil`. El eco de fecha del modo simple tampoco.
- Sumar `rut-input` y `date-input` a `tests/ContrasteMensajeErrorTest.php` (busca una cadena en el `style`; la prueba
  nueva mide el contraste). Cambiar colores, tokens o la API pública (props) de cualquier componente. La rama de slot
  de `segmented` más allá de lo que hereda por la clase `hf-seg--on`.
- Reglas `@media (forced-colors: active)` propias: el arreglo no las necesita (no usa colores de sistema).
- La medición en navegador (banco `contraste-de-estados`, capturas y `npm run a11y:vitrina`) queda pendiente de un job
  de CI que instale Playwright/Chromium (`.venv-a11y`); este plan no lo crea.
- Sin push, sin PR, sin merge (los hace el arquitecto). Commits locales por tarea con `git commit --only -- <rutas>`,
  mensajes en español con el porqué, sin atribución a ninguna IA. El constructor no edita la skill ni el arnés de
  revisión.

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
