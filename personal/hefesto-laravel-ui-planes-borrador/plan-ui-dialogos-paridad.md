# ui-dialogos-paridad — modal, cajón y paleta apilan, cierran con Esc y atrapan el foco igual

Carril A de `diagnostico-modales-y-contraste.md`. Repo `hefesto-laravel-ui`. Rama sugerida:
`feature/claude-ui-dialogos-paridad`. Convenciones: `DESIGN.md` (§1, §5, §7, §10), `LECCIONES.md` y la skill
`blade-livewire-design`. Referencia de comportamiento: WAI-ARIA APG «Dialog (Modal)».
Slug del arquitecto: `ui-dialogos-paridad`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Regla del 2-dic.** En local solo se corre el test puntual de cada tarea, sin navegador ni Playwright, sin suites,
sin PHPStan completo, sin builds y sin Docker. Los comandos que incluyen un archivo con banco de navegador llevan
`test ! -e .venv-a11y && ` delante: así el banco se salta y nunca abre Chromium. La evidencia final es el CI del PR.

**Base obligatoria.** Se construye DESPUÉS de fusionar el barrido de CSS seguro (`feature/…css-seguro-barrido`), que
toca `modal.blade.php` y `drawer.blade.php`. Las líneas de abajo salen de ese worktree
(`/home/cesar/ai-worktrees/hefesto-laravel-ui-css-seguro-barrido`) para esos dos archivos y de origin/develop para el
resto. Antes de empezar, el constructor verifica con `grep -n` que los anclajes citados siguen donde se dice.

**Paleta.** La paleta del kit está cambiando (tema principal oscuro, coral). Este plan no cita ningún hexadecimal y
ninguna prueba mide contra un valor fijo: todo color se toma de `getComputedStyle` sobre `var(--hf-*)` ya resueltos
en el banco, y el banco corre en las dos hojas y los dos temas que existan (`data-hf-theme="light|dark"`).

## Diagnóstico

Las cuatro brechas son ciertas, cada una con su matiz.

1. **Apilado: cierta.** `modal.blade.php:243` (`.hf-modal__capa … z-index:200`) y `drawer.blade.php:38`
   (`style="position:fixed;inset:0;z-index:210;"`). Los dos se teletransportan a `<body>` (`modal.blade.php:130`,
   `drawer.blade.php:37`), así que son hermanos y gana el z-index: un modal abierto desde un cajón queda DEBAJO. El
   caso está previsto en el propio modal (`modal.blade.php:149-153`, comentario del `aria-hidden` heredado) y el banco
   actual (`tests/navegador/dialogo-de-confirmacion.py:425-456`, paso 10) solo mide foco y Esc, nunca quién se ve: por
   eso pasa en verde con el modal tapado. Escala actual: sidebar 150, drawer 210, modal 200, paleta 250
   (`command-palette.blade.php:81`), toast 300 (`toast-host.blade.php:317`), guardia y bloqueo 1000. El modal es el
   único fuera de orden (la paleta ya queda sobre el cajón). **Por confirmar en banco** que se ve tapado.
2. **Esc en `window`: cierta, en dos piezas.** `drawer.blade.php:34`
   (`@keydown.escape.window="open && (open = false)"`) y `command-palette.blade.php:55`
   (`@keydown.escape.window="open=false"`). Con modal sobre cajón el modal ya no propaga (`modal.blade.php:167`,
   `@keydown.escape.stop` en el propio elemento con `tabindex="-1"`, `:168`), por eso hoy el segundo Esc cierra el
   cajón; lo que falla es lo contrario: con la paleta abierta sobre un cajón, un Esc cierra los dos, y cualquier
   control de dentro que quiera retener Esc (un `popover`, `pii.blade.php:175`, `input-password.blade.php:176`) pierde
   contra el `window` del cajón. El `dropdown` ya lo hace bien (`dropdown.blade.php:198`) y su comentario
   (`dropdown.blade.php:83-85`, «`command-palette` y `modal` lo escuchan en window») quedó desfasado. `tooltip`
   (`tooltip.blade.php:158`) también escucha en `window`: no se toca (es un aviso efímero que debe cerrarse con
   cualquier Esc; con `.stop` en el diálogo de arriba ya no le llega mientras un diálogo tiene el foco, que es lo correcto).
3. **Foco inicial del cajón: cierta.** `drawer.blade.php:45` no tiene `x-effect`, ni `tabindex="-1"`, ni helpers en el
   `x-data` (`:34`, solo `{ open:false }`): si x-trap arma la trampa antes de que `x-show` pinte (15 ms,
   `vendor/livewire/livewire/dist/livewire.esm.js:7249-7251`, contra el siguiente `requestAnimationFrame`), el foco se
   queda en el disparador. El modal lo resuelve con `programarFoco/asegurarFoco` (`modal.blade.php:104-121`,
   `x-effect` en `:165`). Además, **ni el modal ni el cajón** tienen salida cuando no hay NADA enfocable
   (`modal.blade.php:116-119` reintenta 60 cuadros y se rinde; caso real: `role="alertdialog" :dismissable="false"`
   sin pie ni Cancelar): el APG pide que el foco caiga en el contenedor. El modal ya tiene `tabindex="-1"`
   (`modal.blade.php:168`); el cajón no. **Banco de navegador del cajón: no existe**; solo aparece como vecino en
   `dialogo-de-confirmacion.py` (`vecinos`).
4. **Sin plugin Focus la trampa desaparece en silencio: cierta.** Verificado en el vendor de Livewire **4.4.10**
   (`hefesto-laravel-ui-otp-error-accesible/vendor/livewire/livewire/dist/livewire.esm.js`): el plugin viaja
   empaquetado (`:5690` módulo `@alpinejs/focus`, `:7204` `Alpine.directive("trap", …)`, `:14366` `import_focus`,
   `:16004` `Alpine.plugin(import_focus.default)`). Livewire 4 SÍ lo trae. **Livewire 3: no pude verificarlo en disco**
   (ningún checkout de `~/Dev` tiene la v3 en `vendor/`; Context7 devolvió solo la doc 2.x); la documentación de
   Livewire 3 lo declara incluido, pero queda como duda abierta (DESIGN.md:239-243 lo da por hecho y el anfitrión que
   sigue en 3 lo usa). Donde NO hay Livewire (landing Blade, README según el diagnóstico en `README.md:293-294`:
   «Alpine 3 core (sin plugins)») `x-trap` es una directiva desconocida: Alpine la ignora sin error y el diálogo se
   abre igual (`x-show` es del núcleo). Hecho adicional que condiciona el respaldo: el `.inert` del plugin NO pone el
   atributo `inert` sino `aria-hidden` en los hermanos (`livewire.esm.js:7266-7272`, `setInert`), así que el fondo
   nunca fue inerte de verdad. **Detección sin `<script>`:** el plugin registra a la vez la directiva `trap` y la magia
   `$focus` (`:7100`); desde un `x-data` basta `this.$focus === undefined` para saber que falta. **Respaldo:** atributo
   HTML `inert` sobre los hijos de `<body>` que no contienen el diálogo mientras está abierto (cubre Tab y lector,
   que es lo que la trampa daba) + foco de ida y de vuelta + un único `console.warn` por página. Todo es expresión
   de Alpine: no se emite `<script>` (DESIGN §7 y §10; el Alpine «de Livewire» es el que evalúa).

**Consumidores dentro del paquete** (`grep -rn '<x-hefesto::modal\|<x-hefesto::drawer\|command-palette' resources/views src tests`):
solo `resources/views/components/ajustes-cuenta.blade.php:287` (modal `alertdialog` de cierre de sesión ajena;
menciones en `:74` y en `bulk-bar.blade.php:45`, comentarios). Tests que leen el FUENTE o el HTML de estos
componentes y que el cambio NO puede romper: `DialogosCoherentesTest.php` (`:53-59` acepta Esc en window del cajón: se
endurece aquí), `DialogoDeConfirmacionTest.php` (`:163` modal sin `keydown.escape.window`; `:240` y `:268`
`x-effect="open\s*&&\s*programarFoco\(\$el\)"` exacto; `:252` `setTimeout(...,N)` con N > 15; `:547-571` sin colores
literales y sin `{{ $…` dentro del `x-data` del modal), `ComponentesNavegacionTest.php:40-45`
(`x-trap.inert.noscroll="open"` del cajón), `ComponentesAccesibilidadTest.php:29`, `ComponentesRenderTest.php:19-49`,
`RotuloDelAtajoTest.php:287-317` (paleta: `autofocus`, `x-trap.inert.noscroll="open && trap"`, `$watch('open'… $nextTick`),
`BordeDeSuperficieTest.php:168-180` (sombra de los flotantes), `GeneraVitrinaTest.php:200-339` (la vitrina rinde modal,
drawer y paleta con Alpine y Focus reales), `PantallaDeBloqueoTest.php:385-410` (alturas de guardia y bloqueo; solo
menciona «modal y drawer (200)» en un comentario, no lo mide). Banco existente que debe seguir en verde:
`tests/navegador/dialogo-de-confirmacion.py` (paso 10: alertdialog sobre cajón) y `rotulo-del-atajo.py`.

**Estilos con interpolación.** Este plan NO agrega ni modifica ningún `style` con interpolación: el z-index del modal
vive en la clase `.hf-modal__capa` (sin interpolación) y el del cajón es un literal. La guarda
`INTERPOLACIONES_PERMITIDAS` de `tests/EstilosEnLineaGuardaTest.php` no cambia. Si el constructor llegara a interpolar
algo dentro de un `style`, DEBE avisarlo en `bloqueo.md` y detenerse: habría que actualizar esa lista, y ese archivo
está fuera de alcance.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**. Una «pila de capas compartida» (Mediator o Chain of Responsibility) se evaluó: los casos concretos son solo tres relaciones de orden (cajón < modal < paleta < avisos) y el cierre de Esc por elemento, que el navegador ya resuelve burbujeando desde el foco; con una escala de z-index y `.stop` no hay estado compartido que coordinar. El respaldo sin plugin se comparte como un fragmento de texto de Alpine en una clase de apoyo (`RespaldoDeFoco`), que es reutilización, no un patrón.

## Tarea 1 — El modal queda sobre el cajón y Esc cierra solo la capa de arriba

**Archivos:** `resources/views/components/modal.blade.php`, `resources/views/components/drawer.blade.php`,
`resources/views/components/command-palette.blade.php`, `resources/views/components/dropdown.blade.php` (solo el
comentario), `tests/DialogosCoherentesTest.php` (comentario y aserción), `tests/DialogosParidadTest.php` (nuevo).

**Contrato** (sin cambiar props públicas):

- `.hf-modal__capa` pasa de `z-index:200` a `z-index:220`. Escala resultante: cajón 210 < modal 220 < paleta 250 <
  avisos 300 < guardia y bloqueo 1000. Nada más cambia de valor.
- `drawer`: el `@keydown.escape.window` de la raíz (`:34`) se elimina. El elemento con `role="dialog"` (`:45`) gana
  `tabindex="-1"` y `@keydown.escape.stop="open = false"`, con un comentario Blade `{{-- --}}` que explique el porqué
  (mismo razonamiento que `modal.blade.php:154-160`). El indicador de foco no cambia (el contenedor se enfoca solo
  con el ratón).
- `command-palette`: el `@keydown.escape.window` de la raíz (`:55`) se elimina. El elemento con `role="dialog"`
  (`:93`) gana `tabindex="-1"` y `@keydown.escape.stop="open=false"`. El atajo `@keydown.window` de la raíz (`:54`)
  NO se toca. `x-trap.inert.noscroll="open && trap"` y `$watch('open'` se conservan tal cual (los lee
  `RotuloDelAtajoTest.php:317`).
- `dropdown.blade.php:83-85`: el comentario deja de decir que `command-palette` y `modal` escuchan en `window`
  (ahora ninguno de los tres, solo `tooltip`). Sin cambio de código.
- `DialogosCoherentesTest.php`: se actualiza el comentario de `:53-56` y la aserción exige que NINGUNO de los dos
  diálogos contenga `keydown.escape.window` (hoy lo acepta).

**Test de aceptación (escribirlo primero) — `tests/DialogosParidadTest.php`:**

```php
<?php

use Hefesto\Ui\Support\RespaldoDeFoco;
use Illuminate\Support\Facades\Blade;

/*
 * PARIDAD DE LOS TRES DIÁLOGOS (modal, drawer, command-palette): apilado, Escape
 * por elemento, respaldo del foco inicial y respaldo sin el plugin Focus. Como en
 * DialogosCoherentesTest, las aserciones van con expect(bool)->toBeTrue('mensaje').
 */

/** Fuente de un componente sin comentarios de Blade ni de CSS. */
function paridadFuente(string $componente): string
{
    $fuente = (string) file_get_contents(__DIR__.'/../resources/views/components/'.$componente.'.blade.php');
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $fuente);

    return (string) preg_replace('#/\*.*?\*/#s', '', $fuente);
}

function paridadRender(string $componente): string
{
    return match ($componente) {
        'modal' => Blade::render('<x-hefesto::modal id="m-paridad" title="Detalle"><p>Contenido</p></x-hefesto::modal>'),
        'drawer' => Blade::render('<x-hefesto::drawer id="d-paridad" title="Detalle"><p>Contenido</p></x-hefesto::drawer>'),
        'command-palette' => Blade::render('<x-hefesto::command-palette :items="[[\'label\' => \'Inicio\', \'url\' => \'/\']]" />'),
    };
}

/** Etiqueta de apertura del elemento con rol de diálogo. */
function paridadDialogo(string $html): string
{
    preg_match('/<div[^>]*\brole="(?:dialog|alertdialog)"[^>]*>/s', $html, $m);

    return $m[0] ?? '';
}

/** Valor del primer x-data del HTML, ya decodificado. */
function paridadXData(string $html): string
{
    preg_match('/x-data="([^"]*)"/s', $html, $m);

    return html_entity_decode($m[1] ?? '', ENT_QUOTES | ENT_HTML5);
}

function paridadZ(string $componente): ?int
{
    $fuente = paridadFuente($componente);

    $patron = match ($componente) {
        'modal' => '/\.hf-modal__capa\s*\{[^}]*z-index:\s*(\d+)/',
        'toast-host' => '/position:fixed;z-index:(\d+)/',
        default => '/position:fixed;inset:0;z-index:(\d+)/',
    };

    return preg_match($patron, $fuente, $m) ? (int) $m[1] : null;
}

it('apila: el modal queda sobre el cajón, la paleta sobre el modal y los avisos sobre todos', function () {
    $drawer = paridadZ('drawer');
    $modal = paridadZ('modal');
    $paleta = paridadZ('command-palette');
    $avisos = paridadZ('toast-host');

    foreach (['drawer' => $drawer, 'modal' => $modal, 'command-palette' => $paleta, 'toast-host' => $avisos] as $nombre => $z) {
        expect($z)->not->toBeNull("No se pudo leer el z-index de «{$nombre}».");
    }

    expect($modal > $drawer)->toBeTrue(
        "El modal (z-index {$modal}) queda DEBAJO del cajón ({$drawer}): una confirmación abierta desde un cajón no se ve."
    );
    expect($paleta > $modal)->toBeTrue("La paleta ({$paleta}) tiene que quedar sobre el modal ({$modal}).");
    expect($avisos > $paleta)->toBeTrue("Los avisos ({$avisos}) tienen que quedar sobre la paleta ({$paleta}).");
});

it('Escape se escucha en el elemento del diálogo, con .stop y tabindex="-1", nunca en window', function (string $componente) {
    expect(str_contains(paridadFuente($componente), 'keydown.escape.window'))->toBeFalse(
        "«{$componente}» escucha Escape en window: con dos capas abiertas cierra las dos de un golpe."
    );
    expect((bool) preg_match('/keydown\.window\.escape/', paridadFuente($componente)))->toBeFalse(
        "«{$componente}» escucha Escape en window (forma `.window.escape`)."
    );

    $dialogo = paridadDialogo(paridadRender($componente));

    expect((bool) preg_match('/@keydown\.escape\.stop="open\s*=\s*false"/', $dialogo))->toBeTrue(
        "El elemento con rol de diálogo de «{$componente}» no cierra con `@keydown.escape.stop`: el Escape llegaría a la capa de abajo."
    );
    expect(str_contains($dialogo, 'tabindex="-1"'))->toBeTrue(
        "El diálogo de «{$componente}» no lleva tabindex=\"-1\": tras un clic en texto del panel el foco cae en <body> y Escape deja de oírse."
    );
})->with(['modal', 'drawer', 'command-palette']);

it('el atajo de la paleta sigue escuchándose en window y el trap no cambia', function () {
    $fuente = paridadFuente('command-palette');

    expect((bool) preg_match('/@keydown\.window="if\(!\$event\.defaultPrevented/', $fuente))->toBeTrue(
        'El atajo Ctrl/⌘+tecla de la paleta dejó de escucharse en window.'
    );
    expect((bool) preg_match('/x-trap\.inert\.noscroll="open\s*&&\s*trap"/', $fuente))->toBeTrue(
        'La paleta cambió su expresión de x-trap: la trampa compite con el frame de x-show.'
    );
});

it('dropdown ya no dice que modal y paleta escuchan Escape en window', function () {
    $fuente = (string) preg_replace('/\s+/', ' ', (string) file_get_contents(__DIR__.'/../resources/views/components/dropdown.blade.php'));

    expect(str_contains($fuente, 'lo escuchan en window'))->toBeFalse(
        'El comentario de dropdown describe un Escape en window que modal y la paleta ya no tienen.'
    );
});
```

(En esta tarea el archivo todavía NO importa `RespaldoDeFoco` en uso: el `use` es inocuo hasta la Tarea 3; el
constructor lo deja escrito desde ya.)

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-dialogos-paridad 1 --rojo 'vendor/bin/pest tests/DialogosParidadTest.php'` → falla:
  z-index del modal 200 < 210; Esc en `window` en drawer y paleta; comentario de dropdown.
- Verde: `bash $S/verificar.sh ui-dialogos-paridad 1 'vendor/bin/pest tests/DialogosParidadTest.php tests/DialogosCoherentesTest.php'` → todo verde.
  La regresión (`DialogoDeConfirmacionTest`, `ComponentesNavegacionTest`, `ComponentesAccesibilidadTest`,
  `ComponentesRenderTest`, `RotuloDelAtajoTest`, `BordeDeSuperficieTest`, `PantallaDeBloqueoTest`) la corre el CI con
  la suite completa, no el constructor.

**Criterios de aceptación:** los tests pasan; `grep -rn 'keydown.escape.window' resources/views/components/{modal,drawer,command-palette}.blade.php` no devuelve nada; las props públicas no cambian.

**Commit:** `git commit --only -- resources/views/components/modal.blade.php resources/views/components/drawer.blade.php resources/views/components/command-palette.blade.php resources/views/components/dropdown.blade.php tests/DialogosCoherentesTest.php tests/DialogosParidadTest.php -m "Dialogos: el modal queda sobre el cajon y Escape cierra solo la capa de arriba"` (español, sin atribución).

## Tarea 2 — El cajón respalda su foco inicial y los dos caen en el contenedor si no hay nada enfocable

**Archivos:** `resources/views/components/drawer.blade.php`, `resources/views/components/modal.blade.php`,
`tests/DialogosParidadTest.php`.

**Contrato:**

- `drawer`: el `x-data` pasa de `{ open:false }` a un objeto con `open`, `primeroTabulable(dialogo)`,
  `programarFoco(dialogo)` y `asegurarFoco(dialogo, intento = 0)`, con la misma lógica y los mismos nombres que
  `modal.blade.php:97-121` (espera de 40 ms > 15 ms de x-trap, no pisa un foco que ya está dentro, espera a que el
  destino sea visible con `getClientRects().length`, quita el `aria-hidden` que dejó la trampa de otro diálogo).
  El diálogo (`:45`) gana `x-effect="open && programarFoco($el)"` (texto exacto) y conserva
  `x-trap.inert.noscroll="open"` (lo lee `ComponentesNavegacionTest.php:40`). Sin flechas `=>` en atributos del
  elemento etiquetado (las pruebas leen la etiqueta con una expresión que se corta en `>`; las flechas van solo
  dentro del `x-data`, como en el modal). Nada del anfitrión entra al `x-data` (solo literales; ni `{{ $… }}`).
- Salida común cuando no hay destino enfocable: en `asegurarFoco` de AMBOS, si el diálogo ya es visible
  (`dialogo.getClientRects().length`), no hay destino y se agotaron 3 intentos, el foco va al propio contenedor:
  `dialogo.focus({ preventScroll: true })` (tiene `tabindex="-1"`). Con destino invisible se siguen reintentando los
  60 cuadros de siempre. En el modal el `dialogo` que recibe `$el` es la capa `hf-modal__capa`, que ya lleva
  `tabindex="-1"`; en el cajón es el panel con `role="dialog"` de la Tarea 1.
- El cajón no gana props ni eventos (`hf-drawer-open` queda fuera de alcance).

**Test de aceptación (agregar a `tests/DialogosParidadTest.php`):**

```php
it('el cajón respalda el foco inicial igual que el modal', function () {
    $html = paridadRender('drawer');
    $xData = paridadXData($html);

    expect((bool) preg_match('/x-effect="open\s*&&\s*programarFoco\(\$el\)"/', paridadDialogo($html)))->toBeTrue(
        'El diálogo del cajón no programa el respaldo del foco (x-effect con programarFoco($el)) al abrirse.'
    );
    expect(str_contains($xData, 'programarFoco('))->toBeTrue('El x-data del cajón no define programarFoco.');
    expect(str_contains($xData, 'dialogo.contains(document.activeElement)'))->toBeTrue(
        'El respaldo del cajón no comprueba si el foco ya está dentro: pisaría el de x-trap y rompería el retorno al cerrar.'
    );
    expect(str_contains($xData, 'getClientRects().length'))->toBeTrue(
        'El respaldo del cajón no espera a que el destino sea visible: focus() sobre un display:none no hace nada.'
    );
    expect(str_contains($xData, "removeAttribute('aria-hidden')"))->toBeTrue(
        'El cajón no limpia el aria-hidden que le deja la trampa de otro diálogo.'
    );
    expect((bool) preg_match('/setTimeout\([^,]+,\s*(\d+)\)/', $xData, $m) && (int) $m[1] > 15)->toBeTrue(
        'El respaldo del cajón tiene que correr DESPUÉS de los 15 ms de x-trap.'
    );
    expect(str_contains(paridadDialogo($html), 'x-trap.inert.noscroll="open"'))->toBeTrue(
        'El cajón perdió su x-trap.inert.noscroll.'
    );
});

it('si no hay nada enfocable, el foco cae en el contenedor con tabindex="-1" (modal y cajón)', function (string $componente) {
    $html = paridadRender($componente);
    $xData = paridadXData($html);

    expect((bool) preg_match('/dialogo\.focus\(\s*\{\s*preventScroll:\s*true\s*\}\s*\)/', $xData))->toBeTrue(
        "«{$componente}» no tiene salida si el diálogo no tiene ningún elemento enfocable: el foco se queda en el disparador (APG: debe ir al contenedor)."
    );
    expect(str_contains($xData, 'dialogo.getClientRects().length'))->toBeTrue(
        "«{$componente}» enfocaría el contenedor aunque todavía no se haya mostrado."
    );
    expect(str_contains(paridadDialogo($html), 'tabindex="-1"'))->toBeTrue(
        "El contenedor de «{$componente}» no es enfocable (falta tabindex=\"-1\")."
    );
})->with(['modal', 'drawer']);

it('el x-data del cajón no recibe texto del anfitrión', function () {
    expect((bool) preg_match('/\{\{\s*\$/', paridadXData(Blade::render(
        '<x-hefesto::drawer id="d-x" title="O\'Higgins &quot;uno&quot;"><p>x</p></x-hefesto::drawer>'
    ))))->toBeFalse('Hay un `{{ $… }}` dentro del x-data del cajón: un apóstrofo tumba el Alpine de la página.');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-dialogos-paridad 2 --rojo 'vendor/bin/pest tests/DialogosParidadTest.php --filter="respalda el foco|cae en el contenedor|no recibe texto"'`.
- Verde: `bash $S/verificar.sh ui-dialogos-paridad 2 'vendor/bin/pest tests/DialogosParidadTest.php'` → todo verde.

**Criterios de aceptación:** los tests pasan; `DialogoDeConfirmacionTest.php:240`, `:252` y `:268` no se tocan y su
verde lo da el CI del PR; el modal sigue pasando el foco inicial al Cancelar.

**Commit:** `git commit --only -- resources/views/components/drawer.blade.php resources/views/components/modal.blade.php tests/DialogosParidadTest.php -m "Dialogos: el cajon respalda su foco inicial y ambos caen en el contenedor sin enfocables"`.

## Tarea 3 — Sin el plugin Focus: aviso en consola y fondo realmente inerte

**Archivos:** `src/Support/RespaldoDeFoco.php` (nuevo; clase de apoyo, NO un componente),
`resources/views/components/{modal,drawer,command-palette}.blade.php`, `tests/DialogosParidadTest.php`.

**Contrato:**

- `Hefesto\Ui\Support\RespaldoDeFoco::alpine(): string` devuelve, como constante de texto sin ningún dato del
  anfitrión, el método de Alpine `respaldoSinPlugin(raiz, abierto)` terminado en coma, para pegarlo con `{!! !!}`
  DENTRO del `x-data` de los tres componentes (nunca dentro de la etiqueta de un componente Blade, DESIGN §8). Reglas
  del texto: solo comillas simples (cabe en un atributo con comillas dobles), sin `"`, sin `<script`, sin `{{`.
  Comportamiento:
  1. `if (this.$focus !== undefined) return;` — con el plugin presente no hace nada (los diálogos se comportan
     exactamente como hoy).
  2. Al abrir (`abierto` verdadero y la raíz aún sin marcar): un único `console.warn` por página (bandera
     `window.__hfSinFocus`) con el texto «hefesto-ui: falta el plugin Focus de Alpine (x-trap); los diálogos usan un
     respaldo con inert. Instala @alpinejs/focus o carga Livewire»; guarda `document.activeElement` en la propia
     raíz (`raiz._hfPrevio`, propiedad del nodo, NO del `x-data`, para no crear dependencias reactivas); pone el
     atributo `inert` a cada hijo directo de `<body>` que no contenga la raíz y no lo tenga ya (`raiz._hfAislados`);
     y, un cuadro después, si el foco no está dentro de la raíz, enfoca `[autofocus]` de la raíz si existe.
  3. Al cerrar (y la raíz marcada): quita `inert` SOLO de los que puso ella y devuelve el foco a `raiz._hfPrevio` si
     sigue en el documento (equivale al `returnFocus` de x-trap).
- En cada componente: `{!! \Hefesto\Ui\Support\RespaldoDeFoco::alpine() !!}` dentro del `x-data`, y en el VELO
  (el hijo del contenedor que ya tiene `x-show="open"`: `hf-modal__veil`, `hf-drawer__velo`, `hf-cmdk__velo`) un
  `x-effect="respaldoSinPlugin($el.parentElement, open)"`. Va en el velo y no en el diálogo para no tocar los
  `x-effect` que ya leen `DialogoDeConfirmacionTest.php:240/268`; `$el.parentElement` es el contenedor teletransportado
  que cuelga de `<body>`.
- Sin `<script>` en ningún componente. Sin interpolaciones nuevas en `style`.

**Test de aceptación (agregar a `tests/DialogosParidadTest.php`):**

```php
it('RespaldoDeFoco::alpine() es texto fijo, cabe en un atributo y no emite script', function () {
    $js = RespaldoDeFoco::alpine();

    expect(str_contains($js, '"'))->toBeFalse('El respaldo usa comillas dobles: rompería el atributo x-data.');
    expect(str_contains($js, '<script'))->toBeFalse('El respaldo emite un <script>: el kit solo usa Alpine (DESIGN §7 y §10).');
    expect(str_contains($js, '{{'))->toBeFalse('El respaldo contiene `{{`: Blade lo compilaría.');
    expect(str_contains($js, 'respaldoSinPlugin('))->toBeTrue('Falta el método respaldoSinPlugin.');
    expect(str_contains($js, '$focus'))->toBeTrue('El respaldo no detecta el plugin por la magia $focus.');
    expect(str_contains($js, "setAttribute('inert'"))->toBeTrue('El respaldo no aísla el fondo con el atributo inert.');
    expect(str_contains($js, "removeAttribute('inert')"))->toBeTrue('El respaldo no suelta el fondo al cerrar.');
    expect(str_contains($js, 'console.warn('))->toBeTrue('El respaldo no avisa en consola.');
    expect(str_contains($js, '__hfSinFocus'))->toBeTrue('El aviso no se limita a una vez por página.');
    expect(trim($js))->toEndWith(',');
});

it('modal, cajón y paleta enlazan el respaldo en su x-data y en el velo, sin <script>', function (string $componente) {
    $html = paridadRender($componente);

    expect(str_contains(paridadXData($html), 'respaldoSinPlugin('))->toBeTrue(
        "El x-data de «{$componente}» no trae el respaldo sin plugin Focus."
    );
    expect(str_contains($html, 'x-effect="respaldoSinPlugin($el.parentElement, open)"'))->toBeTrue(
        "«{$componente}» no activa el respaldo cuando se abre."
    );
    expect(str_contains(paridadFuente($componente), '<script'))->toBeFalse("«{$componente}» emite un <script>.");
    expect(str_contains($html, 'x-trap.inert.noscroll'))->toBeTrue("«{$componente}» perdió su x-trap: el respaldo es solo un respaldo.");
})->with(['modal', 'drawer', 'command-palette']);

it('no entra texto del anfitrión al x-data de la paleta por el respaldo', function () {
    $html = Blade::render('<x-hefesto::command-palette placeholder="Busca \'algo\'" :items="[]" />');

    expect((bool) preg_match('/\{\{\s*\$/', paridadXData($html)))->toBeFalse(
        'Hay un `{{ $… }}` sin resolver dentro del x-data de la paleta.'
    );
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-dialogos-paridad 3 --rojo 'vendor/bin/pest tests/DialogosParidadTest.php --filter="RespaldoDeFoco|enlazan el respaldo|por el respaldo"'` (falla por clase inexistente y falta de enlace).
- Verde: `bash $S/verificar.sh ui-dialogos-paridad 3 'vendor/bin/pest tests/DialogosParidadTest.php'` → todo verde.

**Criterios de aceptación:** los tests pasan; con el plugin presente el HTML de los tres sigue igual (la vitrina
`GeneraVitrinaTest` y los bancos existentes los corre el CI); PHPStan nivel 8 de la clase lo da el CI
(`phpstan analyse --memory-limit=1G`), no se corre en local.

**Commit:** `git commit --only -- src/Support/RespaldoDeFoco.php resources/views/components/modal.blade.php resources/views/components/drawer.blade.php resources/views/components/command-palette.blade.php tests/DialogosParidadTest.php -m "Dialogos: respaldo con inert y aviso cuando falta el plugin Focus de Alpine"`.

## Tarea 4 — Banco de navegador: cajón → confirmación → Esc por capas, con y sin plugin Focus

**Archivos:** `tests/DialogosParidadNavegadorTest.php` (nuevo), `tests/navegador/dialogos-paridad.py` (nuevo).
Patrón: `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` (banco estático en `build/`,
`.venv-a11y/bin/python`, se SALTA sin él) y, para tener Alpine real, la carga de `dialogo-de-confirmacion` con
`fuenteDeAlpine()` y `fuenteDeFocus()` de `tests/Helpers/FuentesEnDisco.php` (Focus ANTES del núcleo; nunca de un CDN).
No hay Livewire de por medio: no hace falta `boton-estados-livewire.{php,py}`. Cada función auxiliar de estos dos
archivos lleva prefijo propio (no reutilizar funciones de otros `*Test.php`, LECCIONES/`Pest.php`).

**Contrato del banco:** cinco páginas en `build/dialogos-paridad/` (ignorado por git): `claro`, `oscuro`
(`hefesto-ui.css`), `panel-claro`, `panel-oscuro` (`hefesto-ui-filament.css`, DOM mínimo `body.fi-body`) y `sin-focus`
(hoja `hefesto-ui.css`, tema claro, **sin** el script del plugin Focus, solo el núcleo de Alpine). Piezas, todas con
`id` propio: un `drawer#banco-cajon` (disparador `#banco-cajon-abrir`) cuyo contenido incluye un campo
`#banco-cajon-campo` y un `modal#banco-confirmar` `role="alertdialog" :dismissable="false" initial-focus="cancelar"`
con disparador `#banco-confirmar-abrir` y acción `#banco-confirmar-si` en el pie; un `modal#banco-sin-foco`
`role="alertdialog" :dismissable="false"` con solo texto (sin pie, sin Cancelar: nada enfocable); una
`command-palette` con disparador `#banco-paleta-abrir`; y un campo `#banco-primero` y un botón `#banco-fondo` en el
fondo de la página. Ningún color se escribe a mano: el armazón usa `var(--hf-bg)`, `var(--hf-text)`.

**`dialogos-paridad.py`** (devuelve 0 si todo pasa; 1 con la lista de fallos; 2 si falta el banco; un `TimeoutError`
de Playwright es un fallo): para cada página × navegador (`chromium`, `firefox`) × viewport (1440×900 y 390×844),
contexto con `reduced_motion="reduce"`; `try/finally` que cierra página, contexto y navegador. Imprime una línea
`OK <página> [<navegador> <ancho>]` por combinación que pasa. Esperar `window.Alpine.version` antes de medir; foco
explícito (LECCIONES 10: no tabular fuera del documento esperando volver con Shift+Tab). En las cuatro páginas con
plugin:

1. Clic en `#banco-cajon-abrir`: el foco queda dentro del cajón (en su `×` o en lo primero tabulable).
2. Clic en `#banco-confirmar-abrir` (dentro del cajón): el foco cae en `button[data-hf-cancel]`; **el modal queda
   arriba**: `document.elementFromPoint(cx, cy)` en el centro del panel del modal devuelve un nodo dentro de
   `#banco-confirmar-title`'s `[role=alertdialog]`; el z-index computado del modal es mayor que el del cajón; ningún
   ancestro del modal conserva `aria-hidden="true"` (lo estampó la trampa del cajón).
3. Doce `Tab` y doce `Shift+Tab`: `document.activeElement` siempre queda dentro del `alertdialog`.
4. Un `Escape`: el modal se cierra; el cajón sigue abierto y visible; el foco vuelve a `#banco-confirmar-abrir`.
5. Ctrl+K (paleta sobre cajón): `elementFromPoint` en el centro de la paleta devuelve un nodo de la paleta; `Escape`
   cierra solo la paleta; el cajón sigue abierto con el foco dentro.
6. Un `Escape`: el cajón se cierra; el foco vuelve a `#banco-cajon-abrir`.
7. Carrera forzada: `requestAnimationFrame = cb => setTimeout(() => cb(performance.now()), 120)`; abrir el cajón: el
   foco acaba dentro del cajón (respaldo de la Tarea 2); cerrar con Escape y que el foco vuelva al disparador.
8. Abrir `#banco-sin-foco` por `window.dispatchEvent(new CustomEvent('hf-modal-open', { detail: { id: 'banco-sin-foco' } }))`:
   `document.activeElement` es el propio `[role=alertdialog]` (tabindex -1); Escape lo cierra.
9. Sin errores de consola ni de página; sin desborde horizontal (`scrollWidth <= innerWidth`) con el modal abierto a 390 px.
10. Con `reduced_motion="reduce"`, `getComputedStyle(.hf-drawer).transitionDuration` es `0s`; un segundo contexto con
    `no-preference` repite los pasos 1 a 6 esperando 400 ms de asentamiento tras cada apertura y debe dar lo mismo.
11. El foco se ve: tras el paso 2 el `outline-width` computado de `button[data-hf-cancel]` es ≥ 3 px y su `outline-style`
    no es `none`; no se compara ningún color contra un hexadecimal (cualquier razón de contraste se calcula con los
    `rgb()` computados del banco).

En la página `sin-focus` (sin plugin): captura `console.warn` y exige que aparezca **exactamente una vez** un mensaje que
contenga «plugin Focus» tras abrir cajón y luego modal; con el cajón abierto `main#hf-contenido` tiene el atributo
`inert` y doce `Tab` jamás dejan el foco sobre `#banco-primero` ni `#banco-fondo`; al abrir el modal desde el cajón el
contenedor del cajón también queda `inert`; `Escape` cierra el modal y quita ESE `inert` pero deja el del `main`; el foco
vuelve a `#banco-confirmar-abrir`; el segundo `Escape` cierra el cajón, ningún elemento queda con `inert` y el foco vuelve
a `#banco-cajon-abrir`. Capturas (solo Chromium, páginas con plugin): `capturas/<página>-<ancho>.png` con el modal sobre
el cajón (8 archivos).

**Test de aceptación — `tests/DialogosParidadNavegadorTest.php` (completo):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * LOS TRES DIÁLOGOS, MEDIDOS EN EL NAVEGADOR (carril ui-dialogos-paridad).
 * `tests/DialogosParidadTest.php` lee HTML y fuente como texto. Que el modal se vea
 * sobre el cajón, que Escape cierre solo la capa de arriba, que Tab no se escape y
 * que sin el plugin Focus el fondo quede inerte solo se mide con Alpine real.
 * Banco estático en `build/dialogos-paridad/`; se SALTA —no se finge— sin `.venv-a11y`.
 */

function dialogosParidadPython(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

function dialogosParidadPiezas(): string
{
    return Blade::render(
        '<input id="banco-primero" aria-label="Campo de referencia"> <button type="button" id="banco-fondo">Botón del fondo</button>'
        .'<x-hefesto::drawer id="banco-cajon" title="Solicitud 2024-118 — Rosa Contreras">'
        .'<x-slot:trigger><x-hefesto::button variant="ghost" id="banco-cajon-abrir">Ver solicitud</x-hefesto::button></x-slot:trigger>'
        .'<p>Ingresada el 8 de septiembre por Ventanilla Única.</p>'
        .'<input id="banco-cajon-campo" aria-label="Observación">'
        .'<x-hefesto::modal id="banco-confirmar" title="¿Anular la solicitud 2024-118?" role="alertdialog" :dismissable="false" initial-focus="cancelar">'
        .'<x-slot:trigger><x-hefesto::button variant="danger" id="banco-confirmar-abrir">Anular solicitud</x-hefesto::button></x-slot:trigger>'
        .'<p>La solicitud quedará anulada. No se puede deshacer.</p>'
        .'<x-slot:footer><x-hefesto::button variant="danger" id="banco-confirmar-si">Anular</x-hefesto::button></x-slot:footer>'
        .'</x-hefesto::modal>'
        .'</x-hefesto::drawer>'
        .'<x-hefesto::modal id="banco-sin-foco" title="Aviso" role="alertdialog" :dismissable="false"><p>Solo texto, nada enfocable.</p></x-hefesto::modal>'
        .'<x-hefesto::command-palette :items="[[\'label\' => \'Bandeja de entrada\', \'url\' => \'#bandeja\']]">'
        .'<x-slot:trigger><x-hefesto::button variant="ghost" id="banco-paleta-abrir">Buscar (Ctrl+K)</x-hefesto::button></x-slot:trigger>'
        .'</x-hefesto::command-palette>'
    );
}

it('genera el banco de navegador en build/dialogos-paridad/, con plugin Focus en cuatro páginas y sin él en una', function () {
    $focus = fuenteDeFocus();
    $alpine = fuenteDeAlpine();

    expect($focus !== null && $alpine !== null)->toBeTrue(
        'Sin Alpine o sin el plugin Focus en node_modules: corre `npm install`; sin ellos no se puede medir la trampa.'
    );

    $dir = __DIR__.'/../build/dialogos-paridad';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $piezas = dialogosParidadPiezas();
    $paginas = [
        'claro' => ['light', 'hefesto-ui.css', false, true],
        'oscuro' => ['dark', 'hefesto-ui.css', false, true],
        'panel-claro' => ['light', 'hefesto-ui-filament.css', true, true],
        'panel-oscuro' => ['dark', 'hefesto-ui-filament.css', true, true],
        'sin-focus' => ['light', 'hefesto-ui.css', false, false],
    ];

    foreach ($paginas as $nombre => [$tema, $hoja, $panel, $conFocus]) {
        $css = (string) file_get_contents(__DIR__.'/../resources/css/'.$hoja);
        $armazon = 'body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}[x-cloak]{display:none!important}';
        $contenido = '<h1>Banco: diálogos apilados — '.$nombre.'</h1>'.$piezas;
        $cuerpo = $panel
            ? '<body class="fi-body"><div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'.$contenido.'</main></div>'
            : '<body><main id="hf-contenido" tabindex="-1">'.$contenido.'</main>';

        $html = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($tema === 'dark' ? ' class="dark"' : '').' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco — diálogos — '.$nombre.'</title><style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .$cuerpo
            .($conFocus ? '<script data-banco="alpine-focus">'.$focus.'</script>' : '')
            .'<script data-banco="alpine-core">'.$alpine.'</script></body></html>';

        file_put_contents($dir.'/'.$nombre.'.html', $html);

        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
        expect(str_contains($html, 'data-banco="alpine-focus"'))->toBe($conFocus, 'El banco '.$nombre.' trae el plugin Focus cuando no debía (o no lo trae cuando debía).');
        expect(str_contains($html, 'id="banco-confirmar"'))->toBeTrue('El banco '.$nombre.' no trae la confirmación dentro del cajón.');
    }
});

// Prueba estática (sin navegador): lo que el banco va a medir ya está en el HTML y la hoja que se le hornean.
// Es el rojo/verde local de la Tarea 4; sale rojo en cualquier commit anterior a las Tareas 1 a 3.
it('el banco lleva lo que el navegador mide: Escape por capa, respaldo enlazado y el modal sobre el cajón', function () {
    $piezas = dialogosParidadPiezas();
    $fuentes = $piezas.(string) file_get_contents(__DIR__.'/../resources/css/hefesto-ui.css');

    expect(str_contains($piezas, 'keydown.escape.window'))->toBeFalse(
        'El banco trae un Escape escuchado en window: cerraría el modal y el cajón con una sola pulsación.'
    );
    expect(substr_count($piezas, 'respaldoSinPlugin('))->toBeGreaterThanOrEqual(4,
        'Cajón, los dos modales y la paleta no enlazan todos el respaldo sin plugin Focus.'
    );

    preg_match('/\.hf-modal__capa\s*\{[^}]*z-index:\s*(\d+)/', $fuentes, $modal);

    expect((int) ($modal[1] ?? 0))->toBeGreaterThan(210,
        'El modal del banco no queda sobre el cajón (z-index 210): la confirmación se vería tapada.'
    );
});

it('en Chromium y Firefox: el modal queda sobre el cajón, Escape cierra capa por capa y el foco vuelve; sin plugin Focus el fondo queda inerte', function () {
    $python = dialogosParidadPython();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la verificación se salta, no se da por hecha.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/dialogos-paridad.py').' '
        .escapeshellarg(__DIR__.'/../build/dialogos-paridad').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/dialogos-paridad/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador de los diálogos falló:\n".$salida);
    // 5 páginas × 2 navegadores × 2 anchos: un script que no mide nada también sale con 0.
    expect(preg_match_all('/^OK /m', $salida))->toBe(20, "Faltan combinaciones medidas:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $nombre) {
        foreach (['1440', '390'] as $ancho) {
            expect(is_file(__DIR__.'/../build/dialogos-paridad/capturas/'.$nombre.'-'.$ancho.'.png'))
                ->toBeTrue("Falta la captura {$nombre}/{$ancho}.");
        }
    }
});
```

**Verificación:**

El rojo/verde local de esta tarea depende SOLO de la prueba estática «el banco lleva lo que el navegador mide»; el caso
de navegador queda escrito completo para un CI que instale Playwright (hoy el CI no lo instala y lo **salta**).

- Rojo (ANTES de las Tareas 1 a 3): como ya están commiteadas, el constructor hace `git worktree add
  ~/ai-worktrees/dialogos-rojo <commit anterior a la Tarea 1>` con `vendor` enlazado, copia allí solo
  `tests/DialogosParidadNavegadorTest.php` y, desde ese worktree, corre `bash $S/verificar.sh ui-dialogos-paridad 4 --rojo 'test ! -e .venv-a11y && vendor/bin/pest tests/DialogosParidadNavegadorTest.php --filter="lo que el navegador mide"'`
  → falla por `keydown.escape.window` y z-index 200. Deja el resultado en `verificacion.txt` y borra el worktree.
- Verde: `bash $S/verificar.sh ui-dialogos-paridad 4 'test ! -e .venv-a11y && vendor/bin/pest tests/DialogosParidadNavegadorTest.php'`
  → la generación del banco y la prueba estática en verde; el caso de navegador, saltado (esperado en local).
- La regresión (`DialogoDeConfirmacionTest`, `RotuloDelAtajoTest`, `GuardiaDeSesionTest`, `PantallaDeBloqueoTest`)
  la corre el CI con la suite completa.

**Criterios de aceptación:** la prueba estática pasa y el banco se genera en `build/dialogos-paridad/` (cinco páginas);
`dialogos-paridad.py` queda escrito según el contrato (dos hojas × dos temas × dos navegadores × 1440 y 390, foco
explícito en Firefox). No se exigen capturas ni ejecución del banco en local: la medición en navegador queda para un job
de CI que instale Playwright/Chromium.

**Commit:** `git commit --only -- tests/DialogosParidadNavegadorTest.php tests/navegador/dialogos-paridad.py -m "Dialogos: banco de navegador con cajon, confirmacion y paleta apilados, con y sin plugin Focus"`.

## Tarea 5 — Documentación y CHANGELOG

**Archivos:** `README.md` (filas de `modal` y `command-palette`, y la nota de Alpine/Focus si ya existe tras el
carril `plan-ui-api-y-docs-coherentes`; no se duplica su corrección de `README.md:293-294`), `DESIGN.md` (§10, la viñeta
del plugin Focus), `CHANGELOG.md` (bajo `## [Sin publicar]`, sección `### Corregido`), `tests/DialogosParidadTest.php`.

**Contrato:** README: en la fila del modal, «queda sobre un cajón abierto (z-index 220, cajón 210, paleta 250)» y que
cajón, modal y paleta cierran con Escape solo la capa que tiene el foco; en la de la paleta, el mismo dato. DESIGN §10:
tras «El de Focus (`x-trap`) sí viaja» agregar que, si falta (página Blade sin Livewire), `modal`, `drawer` y
`command-palette` caen en un respaldo con `inert` y avisan una vez por consola; y que `x-trap.inert` del plugin pone
`aria-hidden`, no `inert`. CHANGELOG, en español y con el porqué: el modal quedaba bajo el cajón; Escape en `window`
cerraba dos capas; el cajón sin respaldo de foco; sin salida al contenedor; respaldo sin plugin Focus. No hay versión
publicada ni cambio de props.

**Test de aceptación (agregar a `tests/DialogosParidadTest.php`):**

```php
it('documenta el apilado, el Escape por capa y el respaldo sin plugin Focus', function () {
    $readme = (string) file_get_contents(__DIR__.'/../README.md');
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');
    $cambios = (string) file_get_contents(__DIR__.'/../CHANGELOG.md');

    preg_match('/## \[Sin publicar\](.*?)\n## \[/s', $cambios, $seccion);
    $sinPublicar = $seccion[1] ?? '';

    expect(str_contains($readme, 'z-index 220'))->toBeTrue('El README no dice que el modal queda sobre el cajón.');
    expect(str_contains($design, 'respaldo con `inert`'))->toBeTrue('DESIGN §10 no documenta el respaldo sin el plugin Focus.');
    expect(str_contains($design, 'aria-hidden'))->toBeTrue('DESIGN no aclara que x-trap.inert pone aria-hidden y no inert.');
    expect(str_contains($sinPublicar, 'plugin Focus'))->toBeTrue('El CHANGELOG no recoge el respaldo sin plugin Focus bajo [Sin publicar].');
    expect(str_contains($sinPublicar, 'cajón'))->toBeTrue('El CHANGELOG no recoge el arreglo del cajón bajo [Sin publicar].');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-dialogos-paridad 5 --rojo 'vendor/bin/pest tests/DialogosParidadTest.php --filter="documenta el apilado"'`.
- Verde: `bash $S/verificar.sh ui-dialogos-paridad 5 'vendor/bin/pest tests/DialogosParidadTest.php'` → todo verde.

**Criterios de aceptación:** el texto del README, DESIGN y CHANGELOG describe lo implementado, sin cifras inventadas.

**Commit:** `git commit --only -- README.md DESIGN.md CHANGELOG.md tests/DialogosParidadTest.php -m "Dialogos: documenta el apilado, el Escape por capa y el respaldo sin plugin Focus"`.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/ui-dialogos-paridad/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh ui-dialogos-paridad final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh ui-dialogos-paridad final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh ui-dialogos-paridad final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto
  (salida 1 = se corrige).
- `git diff --stat origin/develop...HEAD` limitado a los archivos de este plan; `git status` sin sobrantes.

**Arquitecto (tras publicar la rama y abrir el PR `<N>` contra `develop`):**

- `bash $S/verificar.sh ui-dialogos-paridad final 'gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks <N> -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → todos los checks en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0), y
  `gh pr view <N> -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid` igual a `git rev-parse HEAD`.
  El CI (`.github/workflows/ci.yml`, `ubuntu-24.04` o el Xeon según `RUNNER_CI`) corre `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo. No instala `.venv-a11y`
  (Playwright/Chromium): `DialogosParidadNavegadorTest` y los demás bancos se **saltan** ahí, no se dan por medidos;
  `npm run a11y:vitrina` tampoco corre.

Cierre: informe corto en `~/Dev/reports/personal/hefesto-laravel-ui-ui-dialogos-paridad.md` y aviso por
`avisar-telegram` solo con estado y nombres, tras `revisar` con salida 0.

## Fuera de alcance

- `tests/EstilosEnLineaGuardaTest.php` y `src/Support/CssSeguro.php`: no se tocan. Este plan no interpola nada nuevo en
  un `style`; si una tarea lo hiciera, habría que actualizar `INTERPOLACIONES_PERMITIDAS` y eso se escala, no se hace aquí.
- `spinner`, tablas, `otp-input`, `.githooks/`, `.env`: no se tocan.
- No se crean componentes nuevos ni versión React (`src/Support/RespaldoDeFoco.php` es una clase de texto de apoyo, no un
  componente). No hay props nuevas ni renombradas; `hf-drawer-open/close`, `dismissable` e `initial-focus` del cajón, `100dvh` del
  modal, ids por defecto repetidos, área táctil de la ×, `<dialog>` nativo y el `tooltip` quedan para otros carriles.
- La medición en navegador (banco `dialogos-paridad.py`, sus capturas y `npm run a11y:vitrina`) queda pendiente de un
  job de CI que instale Playwright/Chromium (`.venv-a11y`); este plan no lo crea.
- El constructor no hace push, PR ni merge (los hace el arquitecto tras la tarea final). Commits locales por tarea con `git commit --only -- <rutas>`, en español y sin atribución
  a ninguna IA. `CHANGELOG.md` solo bajo `## [Sin publicar]`.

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
