# ui-boton-estados — botón con estados, anti doble envío y peligro legible en oscuro

Carril 1 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (H-01, H-02, H-20).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-boton-estados` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4, illuminate ^13, Pest ^4, Livewire del vendor (llega con filament ^5.10.1), sin Tailwind en los
componentes. Convenciones: `DESIGN.md` y la skill `blade-livewire-design`.

> **Replan v2 (2026-11-30).** El constructor mostró en `bloqueo.md` que dos aserciones negativas de la Tarea 2 no
> podían pasar: `Blade::render()` reinicia `@once` y cada render trae el `<style>` del botón, que por contrato contiene
> `[aria-disabled="true"]` y `.hf-btn__spinner`. Esas dos aserciones (`$normal` y `$comun`) ahora miran el elemento sin
> el bloque de estilos, con el helper `botonSinEstilo()`. La Tarea 1 (commit `9cc955f`) se conserva; lo demás no cambia.

## Diagnóstico

- **H-01** `resources/views/components/button.blade.php:49`: `.hf-btn--danger:hover { background: var(--hf-danger-fg); color: #fff; }`.
  En `hefesto-ui.css` oscuro `--hf-danger-fg` es `#ef4444` (`resources/css/hefesto-ui.css:200` y `:263`): blanco encima
  mide 3,76:1, bajo el 4,5:1 de WCAG 1.4.3 para texto de 13,5 px. En `hefesto-ui-filament.css` oscuro es `#ff8195`
  (`resources/css/hefesto-ui-filament.css:185`): blanco encima mide todavía menos. Además `#fff` es un hex literal,
  contra DESIGN §1 y §10. Ningún test nombra `hf-btn--danger`.
- **H-02** `button.blade.php:1-7`: no hay `disabled`, `loading` ni `aria-busy`, y el `@once` (`:31-51`) no trae estilo
  `:disabled`. En Livewire un doble clic sobre `wire:click` manda dos peticiones.
- **H-20** `button.blade.php:40-49`: los cuatro `:hover` no van dentro de `@media (hover: hover)`; en táctil quedan pegados.
- `cursor:pointer` va en el `style` en línea (`button.blade.php:17`): un estado deshabilitado no puede cambiar el cursor
  desde una regla sin `!important`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son props nuevas y reglas CSS en un componente Blade anónimo: un arreglo de causa, sin jerarquías ni acoplamiento que un patrón resuelva.

## Tarea 1 — El peligro bajo el mouse se lee en los dos temas, y el hover solo existe donde hay mouse

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css`,
`resources/views/components/button.blade.php`, `tests/BotonEstadosTest.php` (nuevo), `DESIGN.md` (§2, fila «Estado»).

**Contrato:**

- Token nuevo `--hf-on-danger`: color del texto que va ENCIMA de un relleno `--hf-danger-fg`. Se declara en **todo bloque
  que hoy declara `--hf-danger-fg`**, en las dos hojas (claro, regla del sistema operativo, activadores de oscuro,
  `[data-hf-theme="light"]` e impresión). Valores de partida, que el test mide y que se pueden ajustar si no llegan:
  `hefesto-ui.css` claro `#ffffff`, oscuro `#0b0f14`; `hefesto-ui-filament.css` claro `#ffffff`, oscuro `#172231`;
  impresión `#ffffff`. Si alguna prueba existente del paquete exige paridad entre bloques, se cumple agregando el token,
  nunca relajando esa prueba.
- `.hf-btn--danger:hover` usa `color: var(--hf-on-danger)`. En el componente no queda ningún hex literal salvo el
  `#767676` de respaldo del foco.
- Todos los `:hover` de `.hf-btn` van dentro de `@media (hover: hover)`.
- `DESIGN.md` §2: `--hf-on-danger` se agrega a la fila «Estado» con una frase de para qué sirve.

**Test (escribirlo primero, tal cual, en `tests/BotonEstadosTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * H-01 / H-02 / H-20 de la auditoría del 2026-11-29. El botón de peligro bajo el
 * mouse medía 3,76:1 en oscuro (blanco literal sobre --hf-danger-fg), el botón no
 * sabía estar deshabilitado ni cargando, y sus :hover quedaban pegados en táctil.
 */

/** El fuente del botón sin comentarios de Blade ni de CSS. */
function fuenteDelBoton(): string
{
    $fuente = (string) file_get_contents(__DIR__.'/../resources/views/components/button.blade.php');
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $fuente);

    return (string) preg_replace('#/\*.*?\*/#s', '', $fuente);
}

/** Solo el bloque <style> del botón. */
function estiloDelBoton(): string
{
    expect((bool) preg_match('#<style\b[^>]*>(.*?)</style>#s', fuenteDelBoton(), $m))->toBeTrue(
        'El botón no tiene bloque <style>.'
    );

    return $m[1];
}

it('el texto del peligro bajo el mouse llega a 4,5:1 en las dos hojas y los dos temas', function () {
    foreach (paletasDelPaquete() as $nombre => [$hoja, $ancla]) {
        $bloque = bloqueTrasAncla($hoja, $ancla);
        $texto = tokenColor($bloque, $hoja, 'on-danger');
        $fondo = tokenColor($bloque, $hoja, 'danger-fg');

        expect($texto !== null && $fondo !== null)->toBeTrue(
            "No se pudieron resolver --hf-on-danger y --hf-danger-fg en {$nombre}."
        );
        expect(ratioContraste($texto, $fondo) >= 4.5)->toBeTrue(
            "--hf-on-danger sobre --hf-danger-fg mide ".round(ratioContraste($texto, $fondo), 2).":1 en {$nombre}."
        );
    }
});

it('el hover del peligro pinta su texto con --hf-on-danger y el botón no escribe colores literales', function () {
    $estilo = estiloDelBoton();

    expect((bool) preg_match('/\.hf-btn--danger[^{]*:hover[^{]*\{[^}]*color:\s*var\(--hf-on-danger\)/', $estilo))->toBeTrue(
        'El hover del peligro no usa --hf-on-danger.'
    );

    $sinRespaldoDelFoco = str_replace('#767676', '', fuenteDelBoton());
    expect((bool) preg_match('/#[0-9a-fA-F]{3,8}\b/', $sinRespaldoDelFoco))->toBeFalse(
        'El botón escribe un color literal (DESIGN §1).'
    );
});

it('ningún :hover del botón vive fuera de @media (hover: hover)', function () {
    $estilo = estiloDelBoton();
    $partes = preg_split('/@@?media\s*\(\s*hover:\s*hover\s*\)/', $estilo);

    expect(count($partes))->toBeGreaterThan(1, 'Falta el bloque @media (hover: hover).');
    expect(str_contains($partes[0], ':hover'))->toBeFalse('Hay un :hover antes del bloque @media (hover: hover).');
    expect(substr_count($estilo, ':hover'))->toBeGreaterThanOrEqual(4);
});
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-boton-estados 1 --rojo 'vendor/bin/pest tests/BotonEstadosTest.php'`
- Verde: `bash $S/verificar.sh ui-boton-estados 1 'vendor/bin/pest tests/BotonEstadosTest.php tests/ContrasteTokensTest.php tests/ImpresionGanaAlTemaTest.php tests/MovimientoReducidoEnPanelTest.php'`
  → salida esperada: todo en verde, 0 fallos.

**Criterios de aceptación:** los tres tests pasan; las pruebas de tokens e impresión existentes siguen verdes; el token
existe en cada bloque que declara `--hf-danger-fg`.

## Tarea 2 — El botón sabe estar deshabilitado y cargando, y no deja enviar dos veces

**Archivos:** `resources/views/components/button.blade.php`, `tests/BotonEstadosTest.php`.

**Contrato de props (todas aditivas; las existentes no cambian):**

| Prop | Tipo | Efecto |
|---|---|---|
| `disabled` | bool, `false` | `<button>`: atributo `disabled` y `aria-disabled="true"`. Con `href`: se rinde `<a>` **sin `href`**, con `role="link"` y `aria-disabled="true"`. |
| `loading` | bool, `false` | Todo lo de `disabled`, más `aria-busy="true"` y el indicador `<span class="hf-btn__spinner" aria-hidden="true">` antes del texto. El texto del slot sigue visible. |
| `target` | ?string, `null` | Nombre de la acción Livewire que este botón espera (`wire:target`). |

**Integración con Livewire (solo cuando se rinde `<button>`):** si los atributos traen algún `wire:click` (con o sin
modificadores), o `type="submit"`, o se pasó `target`, el botón emite `wire:loading.attr="disabled"`,
`wire:loading.class="hf-btn--cargando"` y el `<span class="hf-btn__spinner" aria-hidden="true">`. El `wire:target` sale,
en este orden, de: el `wire:target` que ya traiga el consumidor (no se duplica ni se pisa), la prop `target`, el valor
del `wire:click`. Con `type="submit"` y sin ninguno de los tres, no se emite `wire:target`. Un botón sin nada de eso no
emite ningún atributo `wire:`. Solo directivas que existen en Livewire 3 y 4 (DESIGN §10).

**CSS (en el `@once` del componente, DESIGN §7):**

- `.hf-btn:disabled, .hf-btn[aria-disabled="true"]`: `cursor: not-allowed`, sin sombra ni desplazamiento, con `color` y
  `background` escritos como `var(--hf-*)` de tokens con rama clara y oscura cuyo par mida ≥ 3:1 en las cuatro paletas
  (partida sugerida: `--hf-muted` sobre `--hf-surface-3`). Nada de `opacity` para atenuar. El hover no cambia un botón
  deshabilitado. Para que la regla gane, `cursor:pointer` sale del `style` en línea y pasa a la clase `.hf-btn`.
- `.hf-btn__spinner`: oculto por defecto; visible con `.hf-btn[aria-busy="true"]` y con `.hf-btn--cargando`. Gira con
  `var(--hf-dur-slow, 600ms)`, usa `currentColor`, y bajo `prefers-reduced-motion: reduce` no gira (`animation: none`)
  pero sigue visible.

**Test (agregar a `tests/BotonEstadosTest.php`, escribirlo primero):**

```php
/** El HTML que rinde el botón sin su bloque <style> (Blade::render reinicia @once y lo repite). */
function botonSinEstilo(string $blade): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade));
}

it('deshabilitado: el <button> lleva disabled y aria-disabled, y el enlace pierde su href', function () {
    $boton = Blade::render('<x-hefesto::button disabled>Guardar</x-hefesto::button>');
    expect((bool) preg_match('/<button\b[^>]*\sdisabled(?:=|\s|>)/', $boton))->toBeTrue('Falta el atributo disabled.');
    expect($boton)->toContain('aria-disabled="true"');

    $enlace = Blade::render('<x-hefesto::button href="/clientes" disabled>Ver</x-hefesto::button>');
    expect($enlace)->toContain('<a')->toContain('role="link"')->toContain('aria-disabled="true"');
    expect($enlace)->not->toContain('href=');

    $normal = botonSinEstilo('<x-hefesto::button :disabled="false">Guardar</x-hefesto::button>');
    expect($normal)->not->toContain('aria-disabled')->not->toContain(' disabled');
});

it('cargando: anuncia aria-busy, se deshabilita, muestra el indicador y conserva el texto', function () {
    $html = Blade::render('<x-hefesto::button loading>Guardando</x-hefesto::button>');

    expect($html)->toContain('aria-busy="true"')->toContain('aria-disabled="true"')->toContain('Guardando');
    expect((bool) preg_match('/<button\b[^>]*\sdisabled(?:=|\s|>)/', $html))->toBeTrue('Cargando no deshabilita.');
    expect((bool) preg_match('/<span[^>]*class="hf-btn__spinner"[^>]*aria-hidden="true"|<span[^>]*aria-hidden="true"[^>]*class="hf-btn__spinner"/', $html))
        ->toBeTrue('Falta el indicador oculto al lector.');
});

it('con wire:click se protege solo del doble envío', function () {
    $html = Blade::render('<x-hefesto::button wire:click="guardar">Guardar</x-hefesto::button>');
    expect($html)->toContain('wire:loading.attr="disabled"')
        ->toContain('wire:loading.class="hf-btn--cargando"')
        ->toContain('wire:target="guardar"')
        ->toContain('hf-btn__spinner');

    $conArgumento = Blade::render('<x-hefesto::button wire:click="anular(3)">Anular</x-hefesto::button>');
    expect($conArgumento)->toContain('wire:target="anular(3)"');

    $conProp = Blade::render('<x-hefesto::button wire:click="guardar" target="exportar">Exportar</x-hefesto::button>');
    expect($conProp)->toContain('wire:target="exportar"');
    expect(substr_count($conProp, 'wire:target='))->toBe(1);

    $delConsumidor = Blade::render('<x-hefesto::button wire:click="guardar" wire:target="guardar,subir">Guardar</x-hefesto::button>');
    expect($delConsumidor)->toContain('wire:target="guardar,subir"');
    expect(substr_count($delConsumidor, 'wire:target='))->toBe(1);
});

it('un submit se protege sin wire:target, y un botón común no emite nada de Livewire', function () {
    $submit = Blade::render('<x-hefesto::button type="submit">Enviar</x-hefesto::button>');
    expect($submit)->toContain('wire:loading.attr="disabled"')->not->toContain('wire:target');

    $comun = botonSinEstilo('<x-hefesto::button>Cancelar</x-hefesto::button>');
    expect($comun)->not->toContain('wire:')->not->toContain('hf-btn__spinner');

    $enlace = Blade::render('<x-hefesto::button href="/x" target="guardar">Ir</x-hefesto::button>');
    expect($enlace)->not->toContain('wire:loading');
});

it('el estado deshabilitado se pinta con tokens que miden 3:1 y sin opacidad', function () {
    $estilo = estiloDelBoton();

    expect((bool) preg_match('/\.hf-btn:disabled[^{]*\{([^}]*)\}/', $estilo, $m))->toBeTrue('Falta la regla .hf-btn:disabled.');
    $regla = $m[1];
    expect((bool) preg_match('/\.hf-btn\[aria-disabled="true"\]/', $estilo))->toBeTrue('Falta [aria-disabled="true"].');
    expect($regla)->toContain('not-allowed')->not->toContain('opacity');
    expect((bool) preg_match('/(?<![-a-z])color:\s*var\(--hf-([a-z0-9-]+)\)/', $regla, $texto))->toBeTrue('Sin color por token.');
    expect((bool) preg_match('/background(?:-color)?:\s*var\(--hf-([a-z0-9-]+)\)/', $regla, $fondo))->toBeTrue('Sin fondo por token.');

    foreach (paletasDelPaquete() as $nombre => [$hoja, $ancla]) {
        $bloque = bloqueTrasAncla($hoja, $ancla);
        $t = tokenColor($bloque, $hoja, $texto[1]);
        $f = tokenColor($bloque, $hoja, $fondo[1]);
        expect($t !== null && $f !== null)->toBeTrue("No se resuelven --hf-{$texto[1]} y --hf-{$fondo[1]} en {$nombre}.");
        expect(ratioContraste($t, $f) >= 3.0)->toBeTrue(
            "Deshabilitado mide ".round(ratioContraste($t, $f), 2).":1 en {$nombre}."
        );
    }
});

it('el indicador de carga respeta el movimiento reducido y el cursor ya no va en línea', function () {
    $estilo = estiloDelBoton();

    expect((bool) preg_match('/prefers-reduced-motion:\s*reduce\s*\)\s*\{[^}]*\.hf-btn__spinner[^}]*animation:\s*none/s', $estilo))
        ->toBeTrue('El indicador no se detiene con prefers-reduced-motion.');
    expect($estilo)->toContain('var(--hf-dur-slow');

    $html = Blade::render('<x-hefesto::button>Guardar</x-hefesto::button>');
    expect((bool) preg_match('/style="[^"]*cursor:/', $html))->toBeFalse('El cursor sigue en el style en línea.');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-boton-estados 2 --rojo 'vendor/bin/pest tests/BotonEstadosTest.php'`
- Verde: `bash $S/verificar.sh ui-boton-estados 2 'vendor/bin/pest tests/BotonEstadosTest.php tests/ComponentesRenderTest.php tests/FocoVisibleTest.php tests/GeneraVitrinaTest.php'`
  → todo verde.

**Criterios de aceptación:** los tests pasan; el HTML de un botón sin props nuevas solo cambia en que `cursor` sale del
`style`; ninguna prop existente cambia de nombre ni de valor por defecto.

## Tarea 3 — Medido en el navegador: contraste real, doble clic real, y la vitrina lo muestra

**Archivos:** `tests/navegador/boton-estados.py` (nuevo), `tests/navegador/boton-estados-livewire.php` y `.py` (nuevos),
`tests/BotonEstadosNavegadorTest.php` (nuevo), `tests/GeneraVitrinaTest.php` (entrada `button`), `README.md` (fila del
botón), `CHANGELOG.md`.

Seguir el patrón que ya existe, sin inventar otro: `tests/navegador/rotulo-del-atajo.py` + `tests/RotuloDelAtajoTest.php`
(banco estático en `build/`, cuatro páginas: dos hojas × dos temas) y
`tests/navegador/carga-anunciada-livewire.{php,py}` + `tests/CargaAnunciadaTest.php:568-593` (banco con Livewire real
servido por `php -S`, que el `.py` levanta y apaga solo). El test de Pest se salta con `markTestSkipped` si no existe
`.venv-a11y/bin/python`, igual que los otros.

**`boton-estados.py` mide, con estilos computados, en las cuatro páginas:**

1. El botón de peligro bajo el mouse (`hover()` real): contraste texto/fondo ≥ 4,5:1. En reposo también.
2. Deshabilitado: `cursor` computa `not-allowed`, un clic no dispara el `onclick` de prueba, contraste ≥ 3:1.
3. Cargando: `aria-busy="true"`, el indicador es visible; con `reduced_motion="reduce"` su `animation-name` es `none`
   y la transición del botón computa `0s`; sin la preferencia el indicador sí anima (si no, la comprobación es vacía).
4. Foco por teclado: `outline` de 3 px con ≥ 3:1 contra el fondo; un deshabilitado no recibe foco con Tab.
5. Área del botón `md` ≥ 24×24 px (WCAG 2.5.8); el 44 px de táctil es del carril `ui-tacto-y-movil`, no de este.
6. Sin desborde horizontal a 1440 y a 390 px, y sin errores de consola.
7. Guarda capturas (claro y oscuro, escritorio y 390 px) en el directorio de `--capturas` y **cierra cada contexto y
   cada navegador** en un `finally`.

**`boton-estados-livewire` reproduce el defecto:** un componente Livewire con un contador y una acción `guardar` que
espera 400 ms y suma 1. Dos botones: uno con `<x-hefesto::button wire:click="guardar">` y un `<button wire:click="guardar">`
plano de control. El `.py` hace doble clic rápido en cada uno y espera a que la red quede quieta:
el botón del kit deja el contador en **1** y durante la espera está `disabled` con la clase `hf-btn--cargando`;
el botón plano de control lo deja en **2** (prueba de que el banco de verdad detecta el doble envío). Al terminar la
petición el botón del kit vuelve a estar habilitado.

**Vitrina y documentación:** la entrada `button` de `tests/GeneraVitrinaTest.php:42` muestra además las variantes
`danger`, `disabled` y `loading`, para que la reja `npm run a11y:vitrina` las mida. `README.md`: la fila del botón
documenta `disabled`, `loading` y `target` con un ejemplo de `wire:click`. `CHANGELOG.md`: una entrada bajo la versión
en curso, en español, con el porqué.

**Verificación:**

- `bash $S/verificar.sh ui-boton-estados 3 'vendor/bin/pest tests/BotonEstadosNavegadorTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php'`
  → verde y **sin tests saltados en `BotonEstadosNavegadorTest`** (el entorno `.venv-a11y` está instalado en este worktree).
- `bash $S/verificar.sh ui-boton-estados 3 'npm run a11y:vitrina'` → 0 infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-boton-estados final`, lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-boton-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** los dos bancos pasan en Chromium; el control plano del banco Livewire da 2 y el del kit 1;
las capturas existen; ningún proceso de navegador ni `php -S` queda vivo al terminar.

## Tarea 4 — El estado deshabilitado no pisa a quien ya usa `aria-disabled` (replan v3, 2026-11-30)

**Diagnóstico (medido con la suite completa tras la Tarea 3):**

- `tests/AjustesDeCuentaTest.php:602-670` falla en `:621` («No se pudo leer el $base de button.blade.php»): ese candado
  lee el `$base` con la expresión `/\$base\s*=\s*(.*?);\s*\n\s*@endphp/s` y exige que `$base` escriba `border` y
  `cursor` en línea. La Tarea 2 metió código entre `$base` y `@endphp` y sacó `cursor` del `style`.
- `resources/views/components/ajustes-cuenta.blade.php:384-453`: «Eliminar mi cuenta» es un `<x-hefesto::button>` al
  que el consumidor le pone `aria-disabled="true"` como estado «en espera»: sigue enfocable, conserva los colores de
  peligro (medidos a 4,5:1) y se distingue por el borde discontinuo. La regla genérica
  `.hf-btn[aria-disabled="true"]` de la Tarea 2 lo repinta con `--hf-muted` sobre `--hf-surface-3`: regresión.
- Leyendo el componente: un botón `disabled` con `target` compartido recibe `wire:loading.attr="disabled"`; al terminar
  la petición de otro botón, Livewire le quita el `disabled`.

**Archivos:** `resources/views/components/button.blade.php`, `tests/BotonEstadosTest.php`,
`tests/navegador/boton-estados.py`, `tests/BotonEstadosNavegadorTest.php` (solo si el banco necesita el caso nuevo).
`tests/AjustesDeCuentaTest.php` y `ajustes-cuenta.blade.php` **no se tocan**: tienen que volver a pasar tal como están.

**Contrato (reemplaza lo que la Tarea 2 dice sobre el cursor y el selector):**

1. `cursor:pointer;` vuelve al `$base` en línea, y se borra la regla `.hf-btn { cursor: pointer; }`.
2. `$base = …;` es la **última sentencia** del bloque `@php` (la lógica nueva va antes), de modo que el candado de
   `AjustesDeCuentaTest` lo siga leyendo.
3. Cuando `disabled` o `loading` son verdaderos, el elemento lleva además la clase `hf-btn--inactivo`.
4. La regla del estado deshabilitado usa el selector `.hf-btn:disabled, .hf-btn.hf-btn--inactivo` (va después de los
   `:hover`, así el hover no cambia un botón deshabilitado) y declara `cursor: not-allowed !important` (el `!important`
   es obligatorio: le gana al `cursor` en línea). En el `<style>` del botón no queda ningún selector `[aria-disabled`.
   El atributo `aria-disabled="true"` se sigue emitiendo igual que en la Tarea 2.
5. Un botón con `disabled` o `loading` no emite `wire:loading.attr` ni `wire:loading.class` ni `wire:target`.

**Test (en `tests/BotonEstadosTest.php`; reemplaza las aserciones que contradice):**

- En «el estado deshabilitado se pinta con tokens…»: se quita la aserción que exige `[aria-disabled="true"]` y se agrega:

```php
    expect($estilo)->not->toContain('[aria-disabled')->toContain('.hf-btn.hf-btn--inactivo');
    expect((bool) preg_match('/cursor:\s*not-allowed\s*!important/', $regla))->toBeTrue('El cursor no le gana al style en línea.');
```

- En «el indicador de carga respeta el movimiento reducido…»: las dos últimas líneas (las del cursor) se reemplazan por:

```php
    $html = Blade::render('<x-hefesto::button>Guardar</x-hefesto::button>');
    expect((bool) preg_match('/style="[^"]*cursor:pointer/', $html))->toBeTrue('El cursor salió del style: rompe el candado de ajustes-cuenta.');
```

- Tests nuevos:

```php
it('deshabilitado y cargando llevan la clase hf-btn--inactivo, y un botón común no', function () {
    expect(botonSinEstilo('<x-hefesto::button disabled>Guardar</x-hefesto::button>'))->toContain('hf-btn--inactivo');
    expect(botonSinEstilo('<x-hefesto::button loading>Guardar</x-hefesto::button>'))->toContain('hf-btn--inactivo');
    expect(botonSinEstilo('<x-hefesto::button href="/x" disabled>Ver</x-hefesto::button>'))->toContain('hf-btn--inactivo');
    expect(botonSinEstilo('<x-hefesto::button>Guardar</x-hefesto::button>'))->not->toContain('hf-btn--inactivo');
});

it('un aria-disabled que pone el consumidor no cambia de clase ni pierde su variante', function () {
    $html = botonSinEstilo('<x-hefesto::button variant="danger" aria-disabled="true">Eliminar</x-hefesto::button>');

    expect($html)->toContain('aria-disabled="true"')->toContain('hf-btn--danger')
        ->not->toContain('hf-btn--inactivo')->not->toContain(' disabled');
});

it('un botón deshabilitado no deja que Livewire le quite el disabled', function () {
    $html = botonSinEstilo('<x-hefesto::button disabled wire:click="guardar" target="guardar">Guardar</x-hefesto::button>');

    expect($html)->toContain(' disabled')->not->toContain('wire:loading')->not->toContain('wire:target');
});
```

**Banco de navegador (`tests/navegador/boton-estados.py`):** donde hoy dependa del selector `[aria-disabled]` se
ajusta a `:disabled` / `.hf-btn--inactivo`. Caso nuevo, en las cuatro páginas: un
`<x-hefesto::button variant="danger" aria-disabled="true">` computa el mismo `color` y `background-color` que un
botón `danger` normal y recibe foco con Tab. El enlace deshabilitado computa `cursor: not-allowed`, y pasar el
puntero sobre un botón deshabilitado no cambia su `background-color`.

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-boton-estados 4 --rojo 'vendor/bin/pest tests/BotonEstadosTest.php tests/AjustesDeCuentaTest.php'`
- Verde: `bash $S/verificar.sh ui-boton-estados 4 'vendor/bin/pest tests/BotonEstadosTest.php tests/AjustesDeCuentaTest.php tests/BotonEstadosNavegadorTest.php tests/GeneraVitrinaTest.php tests/ComponentesRenderTest.php'` → todo verde, sin saltados.
- `bash $S/verificar.sh ui-boton-estados 4 'npm run a11y:vitrina'` → sin infracciones.

**Verificación final (reemplaza la de la Tarea 3):**

- `~/bin/carga-segura ui-boton-pest -- bash $S/verificar.sh ui-boton-estados final "vendor/bin/pest --compact --exclude-filter='salto, recorrido, foco bajo la cabecera'"` → 0 fallos.
  Ese único test excluido (`PlantillaDePantallaTest`, «en Chromium y Firefox: salto, recorrido, foco bajo la cabecera…»)
  falla igual en `origin/develop` sin tocar con Firefox 159 (`publica/firefox: Shift+Tab no vuelve por el mismo
  camino`): es previo y ajeno a este carril; lo midió el arquitecto el 2026-11-30 en un checkout limpio. Si
  `--exclude-filter` no existe en esta versión de Pest, se detiene y se escribe `bloqueo.md`.
- `./vendor/bin/phpstan analyse --memory-limit=2G`, `vendor/bin/pint --test`, `red-team-fuzzer .`,
  `universal-pattern-detector --with-semgrep .`, cada uno por `verificar.sh ui-boton-estados final`.

**Commit:** `fix(boton): el estado deshabilitado no pisa a quien ya usa aria-disabled`, con `git commit --only`.

## Tarea 5 — La protección no rompe a quien ya usa el botón (replan v4, 2026-11-30)

Sale de una revisión independiente del diff completo de la rama. Cada punto trae el escenario que falla hoy.

**Diagnóstico:**

1. `button.blade.php:9` — la prop `target` se traga el atributo HTML `target`:
   `<x-hefesto::button href="/doc.pdf" target="_blank">` ya no rinde `target="_blank"`. Rompe sin avisar.
2. `button.blade.php` (rama `$conLivewire`) — `wire:loading.attr="disabled"` deshabilita el botón enfocado: quien lo
   activó con Enter pierde el foco, que cae al `<body>`. El paquete ya midió y evita esto:
   `sesion-guardia.blade.php:473-474` y `ajustes-cuenta.blade.php:80`.
3. Un `type="submit"` sin objetivo recibe `wire:loading` sin `wire:target`: en Livewire 4 reacciona a **cualquier**
   petición del componente (un `wire:poll` lo deshabilita). Afecta a «Cerrar sesión» y «Eliminar mi cuenta» de
   `ajustes-cuenta.blade.php:278,379`. En un `<form wire:submit>` Livewire ya protege el envío por su cuenta.
4. El `wire:target` copiado del `wire:click` sobra (Livewire lo infiere del mismo elemento) y con `:wire:click`
   enlazado sale doblemente escapado, lo que apaga la protección en silencio.
5. `spinner.blade.php:32-34` documenta meter un `<x-hefesto::spinner wire:loading>` dentro del botón: ahora salen dos
   indicadores.
6. Un `<a>` deshabilitado con `wire:click` u `onclick` sigue ejecutando su acción con el mouse.
7. `CHANGELOG.md` dice que `cursor` pasó a la clase (falso desde la Tarea 4) y no declara nada de lo anterior.
8. `tests/BotonEstadosTest.php` («ningún :hover…») solo mira antes del `@media (hover: hover)`.

**Archivos:** `resources/views/components/button.blade.php`, `resources/views/components/spinner.blade.php` (solo el
comentario de uso), `tests/BotonEstadosTest.php`, `tests/navegador/boton-estados.py`,
`tests/navegador/boton-estados-livewire.{php,py}`, `tests/BotonEstadosNavegadorTest.php`, `tests/GeneraVitrinaTest.php`
(si la entrada usa `target`), `README.md`, `CHANGELOG.md`.

**Contrato (reemplaza lo que las Tareas 2 y 4 dicen sobre Livewire y sobre `target`):**

1. La prop se llama `loadingTarget` (en Blade: `loading-target`). `target` deja de ser prop: vuelve a ser un atributo
   HTML que pasa tal cual al elemento.
2. La protección de Livewire se emite **solo** cuando el `<button>` trae algún `wire:click` (con o sin modificadores)
   o se pasó `loading-target`, y no está `disabled` ni `loading`. Un `type="submit"` sin `loading-target` no emite
   ningún atributo `wire:`.
3. Lo que emite: `wire:loading.class="hf-btn--cargando"`, `wire:loading.attr="aria-disabled"` (Livewire escribe
   `aria-disabled="true"` y lo quita al terminar; **nunca** `disabled`), el `<span class="hf-btn__spinner">`, y un
   candado de clic con Alpine sobre el propio botón:
   `x-on:click.capture="$el.classList.contains('hf-btn--cargando') && ($event.preventDefault(), $event.stopImmediatePropagation())"`.
   Con eso un segundo clic o un segundo Enter mientras carga no llega a Livewire, y el botón conserva el foco.
   Si el consumidor ya trae su propio `x-on:click.capture` o `wire:loading.attr`, gana el del consumidor.
4. `wire:target` solo se emite cuando hay `loading-target` y el consumidor no trae `wire:target`. Nunca se copia del
   `wire:click`.
5. CSS: `.hf-btn--cargando { cursor: progress !important; }` (el botón que carga conserva los colores de su variante).
   `a.hf-btn.hf-btn--inactivo { pointer-events: none; }` (un enlace deshabilitado no ejecuta nada con el mouse; por
   teclado ya no es activable porque no tiene `href`). Bajo `@media (forced-colors: active)`, el estado deshabilitado
   usa `GrayText` en texto y borde.
6. Si el candado de Alpine no funciona en el banco con Livewire real (Livewire 4 instalado), el constructor **no
   improvisa otra técnica**: escribe `bloqueo.md` con lo medido.

**Tests (`tests/BotonEstadosTest.php`; se actualizan los de la Tarea 2 que usan `target` o esperan
`wire:loading.attr="disabled"`, y se agregan estos):**

```php
it('target vuelve a ser el atributo HTML del enlace', function () {
    $html = botonSinEstilo('<x-hefesto::button href="/doc.pdf" target="_blank" rel="noopener">Ver</x-hefesto::button>');

    expect($html)->toContain('target="_blank"')->toContain('rel="noopener"')->not->toContain('wire:');
});

it('con wire:click el botón se marca ocupado sin deshabilitarse y sin copiar el objetivo', function () {
    $html = botonSinEstilo('<x-hefesto::button wire:click="guardar">Guardar</x-hefesto::button>');

    expect($html)->toContain('wire:loading.attr="aria-disabled"')
        ->toContain('wire:loading.class="hf-btn--cargando"')
        ->toContain('x-on:click.capture=')
        ->toContain('hf-btn__spinner')
        ->not->toContain('wire:loading.attr="disabled"')
        ->not->toContain('wire:target');
});

it('loading-target fija el objetivo, y el wire:target del consumidor manda', function () {
    expect(botonSinEstilo('<x-hefesto::button wire:click="guardar" loading-target="exportar">Exportar</x-hefesto::button>'))
        ->toContain('wire:target="exportar"');

    $suyo = botonSinEstilo('<x-hefesto::button wire:click="guardar" loading-target="exportar" wire:target="guardar,subir">Guardar</x-hefesto::button>');
    expect($suyo)->toContain('wire:target="guardar,subir"');
    expect(substr_count($suyo, 'wire:target'))->toBe(1);
});

it('un submit sin objetivo no emite nada de Livewire', function () {
    expect(botonSinEstilo('<x-hefesto::button type="submit">Enviar</x-hefesto::button>'))
        ->not->toContain('wire:')->not->toContain('x-on:click')->not->toContain('hf-btn__spinner');
});

it('un :wire:click enlazado no produce un objetivo mal escapado', function () {
    $html = Blade::render('<x-hefesto::button :wire:click="$accion">Quitar</x-hefesto::button>', ['accion' => "quitar('x')"]);

    expect(botonSinEstilo('<x-hefesto::button wire:click="quitar(\'x\')">Quitar</x-hefesto::button>'))->not->toContain('wire:target');
    expect((string) preg_replace('#<style\b.*?</style>#s', '', $html))->not->toContain('wire:target')->not->toContain('&amp;amp;');
});

it('ningún :hover del botón queda fuera de un @media (hover: hover), ni antes ni después', function () {
    $estilo = (string) preg_replace('#/\*.*?\*/#s', '', estiloDelBoton());
    $sinBloques = $estilo;
    while (preg_match('/@@?media[^{]*\(\s*hover:\s*hover\s*\)[^{]*\{/', $sinBloques, $m, PREG_OFFSET_CAPTURE)) {
        $i = $m[0][1] + strlen($m[0][0]);
        $nivel = 1;
        while ($i < strlen($sinBloques) && $nivel > 0) {
            $nivel += $sinBloques[$i] === '{' ? 1 : ($sinBloques[$i] === '}' ? -1 : 0);
            $i++;
        }
        $sinBloques = substr($sinBloques, 0, $m[0][1]).substr($sinBloques, $i);
    }

    expect($sinBloques)->not->toContain(':hover');
    expect($estilo)->toContain(':hover');
});

it('el enlace deshabilitado no recibe el puntero y el estado se ve en colores forzados', function () {
    $estilo = estiloDelBoton();

    expect((bool) preg_match('/a\.hf-btn\.hf-btn--inactivo\s*\{[^}]*pointer-events:\s*none/', $estilo))->toBeTrue();
    expect((bool) preg_match('/forced-colors:\s*active\s*\)\s*\{[^}]*hf-btn--inactivo[^}]*GrayText/s', $estilo))->toBeTrue();
});
```

**Banco con Livewire real (`boton-estados-livewire.{php,py}`), además de lo que ya mide:**

- Con foco en el botón del kit, dos Enter seguidos mientras la acción demora: el contador queda en 1.
- Durante la petición y al terminar, `document.activeElement` sigue siendo ese botón, y nunca tiene el atributo
  `disabled`; durante la petición tiene `aria-disabled="true"` y al terminar ya no.
- Un `wire:poll` u otra acción del componente no cambia el botón de `type="submit"` del banco (ni clase ni atributo).
- Un `TimeoutError` de Playwright se trata como fallo (sale con código distinto de 0) y `servir()` espera al proceso
  tras `terminate()`; el log se cierra.

**Banco estático (`boton-estados.py`):** el enlace deshabilitado con `onclick` propio recibe un clic de mouse y su
contador queda en 0 (hoy solo lo reporta); `target="_blank"` llega al `<a>`.

**Documentación:** `spinner.blade.php` (comentario de uso): el botón ya trae su indicador con `wire:click`; el ejemplo
deja de anidar un `<x-hefesto::spinner>` dentro del botón. `README.md`: fila del botón con `disabled`, `loading`,
`loading-target`; una nota de dos líneas: `disabled="false"` escrito como cadena deshabilita (usar `:disabled`), y la
protección se apaga pasando un `wire:loading.attr` propio. `CHANGELOG.md`: corrige la frase del `cursor` y describe
el comportamiento final (ocupado con `aria-disabled`, sin `disabled`; `loading-target`).

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-boton-estados 5 --rojo 'vendor/bin/pest tests/BotonEstadosTest.php'`
- Verde: `bash $S/verificar.sh ui-boton-estados 5 'vendor/bin/pest tests/BotonEstadosTest.php tests/AjustesDeCuentaTest.php tests/BotonEstadosNavegadorTest.php tests/GeneraVitrinaTest.php tests/ComponentesRenderTest.php tests/VitrinaNavegableTest.php'` → todo verde, sin saltados.
- `bash $S/verificar.sh ui-boton-estados 5 'npm run a11y:vitrina'` → sin infracciones.
- Final, igual que en la Tarea 4 (suite completa con el mismo `--exclude-filter`, PHPStan, Pint y los dos escáneres),
  todo por `verificar.sh ui-boton-estados final` y la suite por `~/bin/carga-segura`.

**Commit:** `fix(boton): la protección contra el doble envío no quita el foco ni el target del enlace`.

## Fuera de alcance

- Área táctil de 44 px y campos de 16 px (carril `ui-tacto-y-movil`).
- El `{!! $icon !!}` de `button.blade.php:27` y el filtrado de `href` (carril `ui-iconos-y-urls-seguras`). No tocarlos.
- Formularios sin Livewire (un `<form>` HTML clásico): este carril no agrega JavaScript propio.
- Mover los estilos en línea a clases (H-04), renombrar props o tokens, y cualquier otro componente.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea, con Conventional Commits en
  español y sin atribución a ninguna IA.

PLAN_LISTO
