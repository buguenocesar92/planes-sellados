# ui-tacto-y-movil — campos que no hacen zoom en iOS y controles de 44 px con el dedo

Carril 2 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-05, H-06).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-tacto-y-movil` (worktree propio; base: la rama del carril 1,
`feature/claude-ui-boton-estados`, porque los dos tocan el `@once` del botón).
Convenciones: `DESIGN.md` (§1, §7, §10) y la skill `blade-livewire-design`.

> **Ajustes tras el carril 1 (2026-11-30), antes de sellar.** (1) La base ya no es la rama del botón sola: parte de
> `develop` cuando el PR #12 esté fusionado. (2) El botón escribe `padding` y `font-size` en el `style` en
> línea y `cursor:pointer` también (un candado de `AjustesDeCuentaTest` lo exige): la regla táctil del botón solo
> agrega `min-height`/`min-width`, que no están en línea, así que no necesita `!important`. (3) En los campos,
> antes de sacar `font-size` del `style` en línea hay que revisar qué pruebas leen el FUENTE del componente
> (lista en el diagnóstico al sellar); si alguna lo exige en línea, la regla táctil va con `!important` y el
> `style` no se toca. (4) Las aserciones negativas sobre HTML renderizado quitan antes el bloque `<style>`.
> (5) El banco no tabula fuera del documento para volver con Shift+Tab.

## Diagnóstico

- **H-05** `resources/views/components/input.blade.php:120`, `select.blade.php:98`, `textarea.blade.php:166`,
  `combobox.blade.php:421`: el control escribe `font-size:13.5px`. iOS Safari hace zoom al enfocar cualquier campo con
  fuente menor de 16 px. En `input`, `select` y `textarea` el tamaño va en el `style` en línea, así que una regla del
  `@once` no lo puede cambiar sin `!important`. `input-password` (`:178`) y `rut-input` (`:204`) envuelven
  `<x-hefesto::input>` y heredan el defecto.
- **H-05 (texto de apoyo)** ayuda y error a `font-size:11.5px`: `input.blade.php:137,141`, `select.blade.php:124,128`,
  `textarea.blade.php:186,190,203`, `combobox.blade.php:398,402,448,449`, `rut-input.blade.php:241`,
  `date-input.blade.php:221,266`.
- **H-06** área táctil: `button.blade.php:11-15` (`md` ≈ 35 px, `sm` ≈ 25 px), `pagination.blade.php:129` (`.hf-page`
  de 32 px), y `dropdown-item`, `nav-item`, `tabs` (`.hf-tab`) sin regla táctil. Solo `data-table.blade.php:327,407`,
  `sortable-table.blade.php:514`, `segmented.blade.php:184` y `bulk-bar.blade.php:214` tienen
  `@media (pointer: coarse)`: es el patrón a seguir.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son reglas CSS bajo una media query en el bloque de estilos de cada componente; no hay estructura de objetos que ordenar.

## Tarea 1 — Los campos miden 16 px con puntero grueso y el texto de apoyo sube a 12,5 px

**Archivos:** `resources/views/components/{input,select,textarea,combobox,rut-input,date-input}.blade.php`,
`tests/TactoYMovilTest.php` (nuevo).

**Contrato:**

- En el bloque de estilos de `input`, `select`, `textarea` y `combobox`: una regla dentro de
  `@media (pointer: coarse)` que deja el control en `font-size: 16px`. En escritorio (puntero fino) sigue en 13,5 px.
  Si el tamaño sigue en el `style` en línea, la regla táctil lleva `!important`; es preferible sacar el `font-size` del
  `style` en línea a la clase del control. La regla viaja en el `@once` de cada componente (DESIGN §7), no en
  `hefesto-ui.css`.
- Ayuda, error, contador y estado: ningún `font-size` menor de 12,5 px en esos seis archivos. La altura reservada
  (`min-height`/`line-height` de 15 px) sube en la misma proporción para que el error no desplace el formulario al
  aparecer (CLS). Si una prueba existente fija los 15 px, se actualiza al valor nuevo y se dice en el commit.

**Test (escribirlo primero en `tests/TactoYMovilTest.php`):**

```php
<?php

/*
 * H-05 / H-06 de la auditoría del 2026-11-29: en el teléfono los campos hacían
 * zoom al enfocarse (13,5 px en iOS) y los controles medían menos de 44 px.
 */

/** El fuente de una vista sin comentarios de Blade ni de CSS. */
function fuenteSinComentarios(string $componente): string
{
    $fuente = (string) file_get_contents(__DIR__.'/../resources/views/components/'.$componente.'.blade.php');
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $fuente);

    return (string) preg_replace('#/\*.*?\*/#s', '', $fuente);
}

/** Todo lo que el componente declara dentro de sus @media (pointer: coarse). */
function reglasTactiles(string $componente): string
{
    $fuente = fuenteSinComentarios($componente);
    $junto = '';
    $desde = 0;
    while (preg_match('/@@?media[^{]*\(\s*pointer:\s*coarse\s*\)[^{]*\{/', $fuente, $m, PREG_OFFSET_CAPTURE, $desde)) {
        $i = $m[0][1] + strlen($m[0][0]);
        $nivel = 1;
        $inicio = $i;
        while ($i < strlen($fuente) && $nivel > 0) {
            $nivel += $fuente[$i] === '{' ? 1 : ($fuente[$i] === '}' ? -1 : 0);
            $i++;
        }
        $junto .= substr($fuente, $inicio, $i - $inicio - 1)."\n";
        $desde = $i;
    }

    return $junto;
}

it('los campos suben a 16 px con puntero grueso', function (string $componente) {
    expect((bool) preg_match('/font-size:\s*(?:16px|max\(\s*16px)/', reglasTactiles($componente)))->toBeTrue(
        "<x-hefesto::{$componente}> no fija 16 px bajo @media (pointer: coarse): iOS hace zoom al enfocar."
    );
})->with(['input', 'select', 'textarea', 'combobox']);

it('ningún texto de apoyo de los campos baja de 12,5 px', function (string $componente) {
    preg_match_all('/font-size:\s*([0-9.]+)px/', fuenteSinComentarios($componente), $m);
    $chicos = array_filter(array_map('floatval', $m[1]), fn (float $px) => $px < 12.5);

    expect($chicos)->toBe([], "<x-hefesto::{$componente}> escribe texto de ".implode(', ', $chicos).' px.');
})->with(['input', 'select', 'textarea', 'combobox', 'rut-input', 'date-input']);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-tacto-y-movil 1 --rojo 'vendor/bin/pest tests/TactoYMovilTest.php'`
- Verde: `bash $S/verificar.sh ui-tacto-y-movil 1 'vendor/bin/pest tests/TactoYMovilTest.php tests/CamposConErrorTest.php tests/ComponentesFormularioTest.php tests/CamposChilenosTest.php tests/CampoDeClaveTest.php tests/ContrasteMensajeErrorTest.php'` → todo verde.

**Criterios de aceptación:** los tests pasan; en escritorio el control sigue computando 13,5 px.

## Tarea 2 — 44 px con el dedo en lo que se toca

**Archivos:** `resources/views/components/{button,pagination,dropdown-item,nav-item,tabs}.blade.php`,
`tests/TactoYMovilTest.php`.

**Contrato:** cada uno de esos cinco componentes declara, en su bloque de estilos y dentro de
`@media (pointer: coarse)`, `min-height: 44px` para su elemento interactivo (y `min-width: 44px` donde el elemento
puede ser más angosto que eso: la página de la paginación y el botón de solo icono). El contenido sigue centrado en
vertical. Con puntero fino nada cambia de tamaño. `dropdown-item` hoy no tiene clase propia en su elemento: se le
agrega una (`hf-dropdown-item`), sin quitar nada. El botón `sm` también llega a 44 px con puntero grueso.

**Test (agregar a `tests/TactoYMovilTest.php`):**

```php
it('lo que se toca mide 44 px con puntero grueso', function (string $componente) {
    expect((bool) preg_match('/min-height:\s*44px/', reglasTactiles($componente)))->toBeTrue(
        "<x-hefesto::{$componente}> no garantiza 44 px de alto bajo @media (pointer: coarse)."
    );
})->with(['button', 'pagination', 'dropdown-item', 'nav-item', 'tabs']);

it('la regla táctil no se filtra al puntero fino', function (string $componente) {
    $fuente = fuenteSinComentarios($componente);
    $sinTactil = str_replace(reglasTactiles($componente), '', $fuente);

    expect(str_contains($sinTactil, 'min-height: 44px') || str_contains($sinTactil, 'min-height:44px'))->toBeFalse(
        "<x-hefesto::{$componente}> fija 44 px también en escritorio."
    );
})->with(['button', 'pagination', 'dropdown-item', 'nav-item', 'tabs']);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-tacto-y-movil 2 --rojo 'vendor/bin/pest tests/TactoYMovilTest.php'`
- Verde: `bash $S/verificar.sh ui-tacto-y-movil 2 'vendor/bin/pest tests/TactoYMovilTest.php tests/BotonEstadosTest.php tests/ComponentesNavegacionTest.php tests/MenuDesplegableAccesibleTest.php tests/ComponentesRenderTest.php'` → todo verde.

## Tarea 3 — Medido en un navegador con pantalla táctil

**Archivos:** `tests/navegador/tacto-y-movil.py` (nuevo), `tests/TactoYMovilNavegadorTest.php` (nuevo), `README.md`
(una nota en la sección de accesibilidad), `CHANGELOG.md`.

Mismo patrón que `tests/navegador/rotulo-del-atajo.py` + `tests/RotuloDelAtajoTest.php` (banco estático en `build/`,
dos hojas × dos temas; se salta sin `.venv-a11y/bin/python`). El banco rinde: `input` (con ayuda y con error), `select`,
`textarea`, `combobox`, `rut-input`, `input-password`, `button` (`sm`, `md`, `lg`, deshabilitado), `pagination`,
un `dropdown` abierto con sus ítems, `nav-item` y `tabs`.

**`tacto-y-movil.py` mide en Chromium, en las cuatro páginas:**

1. Contexto táctil (`has_touch=True, is_mobile=True`, 390×844): primero comprueba que
   `matchMedia('(pointer: coarse)').matches` es verdadero (si no, falla: la medición sería vacía). Cada campo computa
   `font-size` ≥ 16 px, incluidos los que envuelven a `input`. Cada control de la Tarea 2 mide ≥ 44 px de alto
   (`getBoundingClientRect`), y ≥ 44 px de ancho la página de paginación.
2. Contexto de escritorio (1440×900, sin touch): los campos computan 13,5 px y el botón `md` mide menos de 44 px
   (prueba de que la regla no se filtró).
3. En los dos contextos: ayuda y error ≥ 12,5 px; al aparecer el error el campo siguiente no se desplaza (la altura
   reservada alcanza); sin desborde horizontal a 390 px; sin errores de consola; foco visible por teclado (outline de
   3 px) en un campo y en un botón.
4. Con `reduced_motion="reduce"` las transiciones de campo y botón computan `0s`.
5. Capturas (claro y oscuro, táctil y escritorio) en `--capturas`; cada contexto y cada navegador se cierran en un
   `finally`.

**Verificación:**

- `bash $S/verificar.sh ui-tacto-y-movil 3 'vendor/bin/pest tests/TactoYMovilNavegadorTest.php'` → verde, sin saltados.
- `bash $S/verificar.sh ui-tacto-y-movil 3 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (por `verificar.sh ui-tacto-y-movil final`; lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-tacto-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** el banco pasa en los dos contextos; las capturas existen; no queda ningún navegador vivo.

## Fuera de alcance

- Tablas, `segmented` y `bulk-bar` (ya tienen su regla táctil). `checkbox`, `switch`, `radio-group`, `accordion`,
  `calendar`, `otp-input`: si el banco muestra que no llegan a 44 px, se anota en el informe; no se arreglan acá.
- Cambiar tamaños en escritorio, mover estilos en línea a clases más allá del `font-size` del control (H-04), tokens
  nuevos, y los `{!! !!}` de iconos.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: commits locales por tarea, Conventional Commits en español y
  sin atribución a ninguna IA.

PLAN_LISTO
