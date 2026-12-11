# ui-estado-y-onboarding — indicador de guardado y conexión que no miente, medidor de plan y guía de primeros pasos

Carril 7 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (P1-6, P2-1, P2-2, H-09).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-estado-y-onboarding` (worktree propio, base `origin/develop`).
Stack leído: PHP ^8.4 (8.4.28 en la máquina), illuminate ^13, Pest ^4, Livewire 4.4.8 en `vendor/` (llega con
filament ^5.10.1), Alpine 3.17.2 y axe-core 4.10.2 (`package.json`), sin Tailwind en los componentes.
Convenciones: `DESIGN.md`, `SKILL.md` y la skill `blade-livewire-design`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

**Qué entra:** cuatro componentes nuevos y un cambio de texto en dos existentes.

| Componente | Qué es | JS |
|---|---|---|
| `<x-hefesto::sync-status>` | Indicador de guardado y de conexión. Dice «Guardado» solo cuando el servidor lo confirmó. | Alpine |
| `<x-hefesto::usage-meter>` | Medidor de uso (`role="meter"`) con los números en texto. | ninguno |
| `<x-hefesto::plan-banner>` | Banner de página del plan: título por tramo, medidor y enlace de salida. | ninguno |
| `<x-hefesto::setup-checklist>` | Guía de primeros pasos con avance; se puede cerrar; no guarda nada. | Alpine |

**Preparación (antes de la Tarea 1):** worktree y rama según el `CLAUDE.md` del repo; `composer install`; `npm ci`
(Alpine para los bancos). Para la Tarea 4: `npm run a11y:instalar` y `.venv-a11y/bin/python -m playwright install firefox`.
Si alguno de los dos no se puede instalar, se escribe `bloqueo.md` con la salida; la Tarea 4 no se da por hecha con
pruebas saltadas.

**Reglas que valen para las cuatro tareas (salen de `LECCIONES.md` y de `DESIGN.md`):**

- Ningún color literal: solo `var(--hf-*)` de tokens que ya existen en **las dos** hojas (`tests/TemaFilamentTest.php:158`
  barre cada `var(--hf-…)` de los componentes y exige que el tema del panel lo defina). No se crea ningún token ni
  ninguna variable `--hf-*` nueva. El único hex admitido es el `#767676` de respaldo del foco (DESIGN §5).
- **Dónde va cada estilo (lección 7):** la maquetación fija puede ir en `style` en línea, como en el resto del kit. Todo
  lo que dependa de un estado, y **todo color**, va en reglas de clase dentro del `@once` del componente, con
  `<style{!! \Hefesto\Ui\Support\Nonce::attr() !!}>` (DESIGN §7). Así ninguna regla necesita `!important`.
- Ningún componente emite `<script>`. La interactividad es Alpine, el que trae Livewire. Solo `setTimeout` y
  `clearTimeout`; nada de `setInterval`, `requestAnimationFrame`, `fetch`, ni almacenamiento del navegador.
- Los textos del anfitrión viajan en atributos `data-*` y Alpine los lee de `$el.dataset`. Nunca se interpolan dentro
  de una expresión de Alpine (regla de `announcer.blade.php:70-72`). El texto se pinta con `x-text`, nunca con `x-html`.
- Dentro de un `x-data` no se escribe `{{` seguido (Blade lo toma por un `echo`): se separa `{ {`. Un comentario CSS no
  nombra directivas de Blade (DESIGN §8).
- El primer comentario `{{-- --}}` de cada vista empieza con una frase que describe el componente: de ahí sale la
  descripción de `registry.json` (`scripts/gen-registry.py:148-157`). Ese comentario no nombra tokens que el componente
  no use.
- Cada prop va en su línea de `@props`, con su comentario `//`, como en el resto del kit.
- Nombres de props: los componentes son nuevos, así que no hay consumidor que pase esos nombres como atributo HTML
  (lección 2). Se usa `title` y `label` como props porque `alert`, `card`, `progress` y `ring` ya lo hacen. `id`,
  `class`, `style`, `role` y `aria-*` no son props: pasan por `$attributes` a la raíz.
- Texto de interfaz en español de pyme. Props, clases y eventos en inglés (`hf-sync`, `hf-setup-dismiss`), como
  `hf-announce` y `hf-toast`.
- Commits locales por tarea con `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a
  ninguna IA. Sin push, sin PR, sin merge.

## Diagnóstico

- **H-09** `resources/views/components/topbar.blade.php:12`: los textos del estado son `'En línea'`, `'Degradado'` y
  `'Caído'`. El estado lo declara el servidor por la prop `status` (`:4`) y se pinta siempre en una insignia (`:46`).
  `resources/views/components/dashboard-shell.blade.php:103-104` repite el mismo mapa y no tiene `statusLabel`.
  `app-shell.blade.php:43` y `plantilla-pantalla.blade.php:235` pasan `status` hacia abajo.
- **H-09, lo que la auditoría no dice:** esa insignia es el estado del **sistema** que declara el servidor. No sabe
  nada de la conexión del navegador. Si se le suma un indicador de conexión al lado, una insignia verde «En línea» junto
  a «Sin conexión» es una pantalla que se contradice. Hoy `status` no se puede apagar: con `:status="null"` sale una
  insignia vacía en tono de peligro (`topbar.blade.php:11-12`).
- **Consumidor que lee el texto:** `tests/ArmazonDePanelTest.php:626-634` rinde `dashboard-shell` con
  `status="degraded"` y exige la palabra `Degradado` (`:634`). Es el único test que nombra esos textos (verificado con
  `grep -rn 'Degradado\|Caído\|En línea' tests workbench README.md`). `README.md:177` documenta la prop.
- **P1-6** no existe nada que escuche la conexión: `grep -rn 'navigator.onLine\|wire:offline\|offline.window' resources
  src` no devuelve nada. Tampoco existe un estado de guardado. Lo que sí existe y se reutiliza como **patrón**:
  - `announcer.blade.php:27-45`: las cinco reglas de una región viva (dos regiones fijas `:121-122`, vacías en el HTML
    inicial, `aria-live` sin `role`, vaciar → tick → escribir `:100-111`, ocultar recortando `:131`) y `wire:ignore`
    (`:115`). El anunciador es único por página (`:64-68`): un segundo anunciador queda inerte para siempre, y si el
    primero se desmonta la página queda muda. Por eso el indicador **no** incrusta un `<x-hefesto::announcer>`: lleva
    sus dos regiones propias, escritas con las mismas cinco reglas.
  - `busy-region.blade.php:29-31`: «lo que se anuncia es el resultado, nunca el proceso».
  - `spinner.blade.php`: el dibujo de «en curso», decorativo, con su guardia de movimiento reducido.
- **P2-2** no hay medidor: `grep -rn 'role="meter"\|<meter' resources src` no devuelve nada. `progress.blade.php:32` y
  `ring.blade.php:50` son `role="progressbar"`, que es avance de una tarea, no una cantidad dentro de un rango. De
  `ring.blade.php:37-38` sale la regla que se copia: `aria-valuemax` fijo en 100, `aria-valuenow` es el porcentaje ya
  acotado, y el texto real va en `aria-valuetext`. `progress.blade.php:17` vuelca `$attributes` en la raíz, así que un
  `aria-label` pasado como atributo cae también en un `<div>` sin rol: el nombre se le da con la prop `label` (`:5`,
  `:33`), no con el atributo.
- **P2-1** no hay guía de primeros pasos. Se reutiliza `<x-hefesto::progress>` para el avance. De `stepper.blade.php:1-7`
  se copia la forma de `steps` (texto suelto o arreglo con `label`, `hint`, `href`) y de `empty-state.blade.php:7-8` los
  nombres `actionHref` y `actionLabel`. De `error-summary.blade.php:109-129` sale la regla de resolver el foco con
  `document.getElementById`, nunca con `querySelector`.
- **Candados que un componente nuevo tiene que pasar sin que nadie lo agregue a mano:**
  `tests/TodosRendericanTest.php:39-52` (rinde cada vista con `propsObligatorias()` de
  `tests/Helpers/PropsObligatorias.php:4-29`), `tests/NonceCspEnLineaTest.php:33-76`, `tests/FocoVisibleTest.php:36-92`,
  `tests/TemaFilamentTest.php:150-178`, `tests/VitrinaNavegableTest.php:87-106` (una tarjeta por vista; los datos salen
  de `workbench/ejemplos.php`), `tests/SinRastrosDeDepuracionTest.php`, `tests/HojaImprimibleTest.php:434-449`
  (prohíbe `print-color-adjust: exact`) y `tests/ArchivosDePruebaIndependientesTest.php` (una función que usan dos
  archivos de prueba vive en `tests/Helpers/`). `tests/NavegacionDeclarativaTest.php:41` ya declara
  `fuenteSinComentarios()`: los helpers nuevos llevan prefijo `kit` para no chocar.
- **Vitrina de la reja:** `tests/GeneraVitrinaTest.php:34-277`. Las entradas nuevas van **al final**, después de
  `'brand-logo'` (`:275`): el reparto par/impar de la rejilla decide qué tarjeta cae sobre `--hf-surface-3` (`:98-103`).
- **Contraste, medido con las funciones del propio repo** (`tests/Pest.php`, `paletasDelPaquete()`), peor valor de las
  cuatro paletas: `--hf-muted` sobre `--hf-surface` 5,25 y sobre `--hf-bg` 5,02; `--hf-text` ≥ 12,6; `--hf-ok-fg`
  5,31/4,91; `--hf-warn-fg` 5,93/5,44; `--hf-danger-fg` 4,81/5,11; `--hf-info-fg` 4,92/5,23; `--hf-accent` 5,47/5,06
  (sobre superficie / sobre fondo). Sobre `--hf-surface-3`: acento 4,71, aviso 5,01, peligro 4,17 (sirven de relleno,
  3:1). `--hf-field-border` sobre `--hf-surface`, `-2`, `-3` y `--hf-bg`: 3,59 / 3,45 / 3,21 / 3,45 (sirve de límite).
  `--hf-muted` sobre los fondos de estado no llega a 4,5 (lo documenta `alert.blade.php:91-100`), y
  `--hf-field-border` sobre `--hf-warn-bg` baja a 2,38 en el panel oscuro: por eso el banner va sobre `--hf-surface`
  y no sobre un fondo de estado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. El indicador es una máquina de seis estados dentro de un literal de Alpine y los otros tres son plantillas Blade sin lógica: *State* (una clase por estado) pesaría más que el problema, y *Observer* ya lo dan los eventos del DOM (`hf-sync`, `online`, `offline`) sin escribir nada.

## Tarea 1 — El indicador dice «Guardado» solo cuando el servidor lo confirmó, y «Sin conexión» en texto

**Archivos:** `resources/views/components/sync-status.blade.php` (nuevo), `tests/Helpers/LecturaDelKit.php` (nuevo),
`tests/EstadoDeGuardadoTest.php` (nuevo), `workbench/ejemplos.php` (entrada `sync-status`),
`resources/views/components/topbar.blade.php`, `resources/views/components/dashboard-shell.blade.php`,
`tests/ArmazonDePanelTest.php` (**solo** la línea `:634`: `'Degradado'` pasa a `'Con demoras'`).

### Contrato de `<x-hefesto::sync-status>`

| Prop | Valor por defecto | Efecto |
|---|---|---|
| `state` | `null` | Estado inicial que pinta el servidor: `dirty`, `saving`, `saved` o `error`. Cualquier otro valor (también `offline` y `stale`, que solo decide el navegador) se trata como «sin estado». |
| `savedAt` | `null` | Hora del último guardado confirmado: `DateTimeInterface` o texto ISO 8601. Un texto que no es fecha no revienta: no se pinta hora. |
| `channel` | `null` | Nombre para separar indicadores. El componente solo atiende eventos cuyo `detail.channel` sea igual al suyo (sin `channel`, solo los que no traen canal). |
| `detailed` | `false` | Muestra además, a la vista, la frase explicativa (`offlineHint`, `staleHint`). Sin ella esa frase solo se anuncia. Para un pie de formulario; en la barra superior no cabe. |
| `dirtyLabel` | `Cambios sin guardar` | |
| `savingLabel` | `Guardando…` | |
| `savedLabel` | `Guardado` | |
| `errorLabel` | `No se pudo guardar` | |
| `staleLabel` | `Sin confirmar` | |
| `staleHint` | `El guardado no se confirmó. Revisa antes de salir.` | |
| `offlineLabel` | `Sin conexión` | |
| `offlineHint` | `Lo que cambies no se guarda hasta que vuelva la conexión.` | |
| `onlineLabel` | `Volvió la conexión` | Solo se anuncia; no queda a la vista. |
| `settle` | `1500` | Milisegundos que la red tiene que quedarse en un estado antes de anunciarlo. |
| `announceGap` | `10000` | Mínimo de milisegundos entre dos anuncios corteses. |
| `staleAfter` | `20000` | Milisegundos tras los que un «Guardando…» sin respuesta pasa a «Sin confirmar». `0` lo apaga. |

**Marcado (los nombres de clase y de atributo son contrato: los leen las pruebas y el banco):**

```html
<div class="hf-sync" data-vista="saved" :data-vista="vista" x-data="{ … }" wire:ignore
     x-on:hf-sync.window="recibir($event.detail || {})" x-on:offline.window="red(false)" x-on:online.window="red(true)"
     data-state="saved" data-channel="" data-settle="1500" data-gap="10000" data-stale="20000" data-…textos…>
  <span class="hf-sync__icono" aria-hidden="true">
    <span data-glifo="dirty"  x-show="vista === 'dirty'"  style="display:none">svg</span>
    <span data-glifo="saving" x-show="vista === 'saving'" style="display:none"><x-hefesto::spinner size="14px" /></span>
    <span data-glifo="saved"  x-show="vista === 'saved'">svg</span>
    <span data-glifo="error" …>svg</span> <span data-glifo="stale" …>svg</span> <span data-glifo="offline" …>svg</span>
  </span>
  <span class="hf-sync__texto" x-text="rotulo">Guardado</span>
  <time class="hf-sync__hora" datetime="2026-11-30T14:32:00-03:00">14:32</time>
  <span class="hf-sync__detalle" x-text="detalle"></span>            {{-- solo con `detailed` --}}
  <span class="hf-sr" x-ref="polite" aria-live="polite" aria-atomic="true"></span>
  <span class="hf-sr" x-ref="assertive" aria-live="assertive" aria-atomic="true"></span>
</div>
```

- `$attributes` (`id`, `class`, `style`) se fusiona en la raíz. Los manejadores pueden escribirse con `@` o con `x-on:`.
- El `<time>` existe siempre. Sin hora válida no lleva `datetime` y va vacío. La hora se pinta `H:i`. El servidor la
  pinta para quien no tiene JavaScript; al hidratar, Alpine la vuelve a formatear desde `datetime` con
  `toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit', hour12: false })`. Si la fecha no es válida,
  conserva el texto del servidor.
- Los seis dibujos son SVG en línea con `currentColor` y forma distinta entre sí (el color nunca va solo). El de
  `saving` es `<x-hefesto::spinner>`, que ya trae su guardia de movimiento reducido. En el servidor solo el del estado
  inicial queda sin `display:none`.
- El texto visible (`.hf-sync__texto`) **no** es región viva y no cuelga de ningún `role="status"`. Las dos regiones
  vivas existen vacías desde el HTML inicial, sin `role` ni `tabindex`, ocultas recortando con la clase `.hf-sr`, que
  se declara en el `@once` de este componente (DESIGN §7; la misma declaración de `announcer.blade.php:131`).
- CSS: texto con `--hf-muted`; en `offline`, `error` y `stale` con `--hf-text` y peso 600. Dibujos:
  `saved` `--hf-ok-fg`, `error` `--hf-danger-fg`, `stale` y `offline` `--hf-warn-fg`, `dirty` y `saving` `--hf-muted`.
  Una sola línea (`white-space: nowrap`), 13 px, sin transiciones. Las reglas cuelgan de `.hf-sync[data-vista="…"]`.

**Máquina de estados (el objeto de `x-data`; estos nombres son contrato porque la prueba lo ejecuta bajo node):**

- `init()`, `destroy()` (limpia todos sus relojes), `recibir(detalle)`, `red(enLinea)`.
- Propiedades legibles (dato o *getter*): `vista` (`idle`, `dirty`, `saving`, `saved`, `error`, `stale`, `offline`),
  `rotulo` (el texto visible) y `detalle` (la frase explicativa de `offline` y de `stale`; vacía en el resto).
- Regiones por `this.$refs.polite` y `this.$refs.assertive`; textos y números por `this.$el.dataset`.

Reglas:

1. **`saved` solo entra por un evento `hf-sync` con `state: 'saved'`** (o por la prop `state="saved"` que pintó el
   servidor). No existe ningún reloj, ninguna respuesta de red y ningún otro camino que lleve a `saved`. El componente
   no mira las peticiones de Livewire: una respuesta correcta de un `wire:poll` no es un guardado.
2. `recibir()` descarta el evento si el canal no coincide. Acepta solo `dirty`, `saving`, `saved` y `error`. Con
   `saved` guarda la hora (`detail.at` si viene; si no, la del navegador al recibirlo). Con `error` guarda
   `detail.message` como texto.
3. `saving` arma un reloj de `staleAfter`. Si vence y el estado sigue en `saving`, pasa a `stale`. Cualquier otro
   estado lo desarma. Un `state="saving"` pintado por el servidor arma el mismo reloj en `init()`.
4. Conexión: dos banderas. La del navegador nace de `navigator.onLine === false` en `init()` y cambia con
   `red(false)` y `red(true)`, que confían en el tipo del evento. La del anfitrión cambia con un evento `hf-sync`
   que traiga la clave `online` (`false` marca sin conexión, `true` la quita). Con cualquiera de las dos, `vista` es
   `offline` y gana a todo lo demás. El estado de guardado se conserva por debajo.
5. El componente **nunca afirma «Conectado»**: `navigator.onLine === true` solo dice que hay interfaz de red. En
   línea no muestra nada sobre la conexión.
6. Anuncios. Nunca se anuncia `dirty` ni `saving`. Cortés: `saved` (el rótulo), `stale` (`staleHint`), sin conexión
   (`offlineLabel` + `. ` + `offlineHint`) y vuelta (`onlineLabel`). Asertivo e inmediato: `error` (el mensaje, o
   `errorLabel` si no vino).
7. Antiparpadeo de la red: cada cambio reinicia un reloj de `settle`. Al vencer, se anuncia solo si el estado
   asentado es distinto del último que se anunció (al cargar se da por anunciado «en línea»). Un corte más corto que
   `settle` no produce ningún anuncio.
8. Cola cortés: un solo mensaje pendiente, gana el último. Entre dos escrituras corteses pasan al menos `announceGap`
   milisegundos. La primera sale sin espera.
9. Cada escritura sigue el ciclo de `announcer`: vaciar, esperar 60 ms, escribir, y vaciar a los 5 s si el texto no
   cambió.

**Uso que se documenta (el componente no adivina nada; el anfitrión avisa):**

```blade
<x-hefesto::topbar system="Ventas" :status="null">
    <x-hefesto::sync-status />
</x-hefesto::topbar>

<input wire:model.blur="nombre" x-on:input="$dispatch('hf-sync', { state: 'dirty' })">
<button type="button" wire:click="guardar" x-on:click="$dispatch('hf-sync', { state: 'saving' })">Guardar</button>
```

```php
public function guardar(): void
{
    $this->cliente->update($this->validate());                              // primero se guarda
    $this->dispatch('hf-sync', state: 'saved', at: now()->toAtomString());  // después se dice
}
```

### Contrato del cambio en `topbar` y `dashboard-shell`

- Textos por defecto: `online` → `En línea` (no cambia), `degraded` → `Con demoras`, `offline` → `Fuera de servicio`.
  Un valor desconocido se sigue pintando tal cual.
- `status` nulo, `false` o vacío: **no se pinta la insignia**. Es lo que se usa junto a `sync-status`.
- `dashboard-shell` gana la prop `statusLabel` (texto propio), igual a la que `topbar` ya tiene (`topbar.blade.php:5`).
- `app-shell` y `plantilla-pantalla` no se tocan: ya pasan `status` hacia abajo.

### `tests/Helpers/LecturaDelKit.php` (crear primero, tal cual)

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
|--------------------------------------------------------------------------
| Lectura de componentes para las pruebas del carril ui-estado-y-onboarding
|--------------------------------------------------------------------------
|
| Las usan cuatro archivos de prueba, así que viven acá (lo exige
| `ArchivosDePruebaIndependientesTest`). Prefijo `kit` porque
| `NavegacionDeclarativaTest` ya declara `fuenteSinComentarios()`.
|
| `Blade::render()` reinicia el bloque de estilos de cada componente y lo repite
| en cada render: una aserción negativa sobre el HTML completo choca con el CSS.
| Por eso todo se mira SIN los bloques <style>, y el CSS se lee del fuente.
*/

/** El HTML que rinde un Blade, sin sus bloques <style>. */
function kitHtmlSinEstilo(string $blade, array $datos = []): string
{
    return (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render($blade, $datos));
}

/** Ese HTML ya analizado con el parser HTML5 de PHP 8.4. No sirve para los armazones, que emiten su propio <html>. */
function kitDom(string $blade, array $datos = []): Dom\HTMLDocument
{
    return Dom\HTMLDocument::createFromString(
        '<!doctype html><html lang="es"><body>'.kitHtmlSinEstilo($blade, $datos).'</body></html>',
        LIBXML_NOERROR,
    );
}

/** El texto de un elemento con los espacios colapsados; cadena vacía si no existe. */
function kitTexto(?Dom\Element $elemento): string
{
    return $elemento === null ? '' : trim((string) preg_replace('/\s+/u', ' ', (string) $elemento->textContent));
}

/** El fuente de un componente sin comentarios de Blade ni de CSS. */
function kitFuente(string $componente): string
{
    $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', fuenteDeLaVista($componente));

    return (string) preg_replace('#/\*.*?\*/#s', '', $fuente);
}

/** El CSS de los bloques <style> de un componente, sin comentarios. */
function kitEstilo(string $componente): string
{
    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', kitFuente($componente), $m);

    return implode("\n", $m[1]);
}

/** El cuerpo de la primera regla cuyo selector es EXACTAMENTE `$selector`; cadena vacía si no hay. */
function kitRegla(string $css, string $selector): string
{
    preg_match_all('/([^{}]+)\{([^{}]*)\}/', $css, $reglas, PREG_SET_ORDER);

    foreach ($reglas as [, $selectores, $cuerpo]) {
        foreach (explode(',', $selectores) as $uno) {
            if (trim((string) preg_replace('/\s+/', ' ', $uno)) === $selector) {
                return trim($cuerpo);
            }
        }
    }

    return '';
}

/** El token `--hf-*` que una regla usa en una propiedad (`$propiedad` es un trozo de expresión regular). */
function kitTokenDe(string $cuerpo, string $propiedad): ?string
{
    return preg_match('/(?<![-a-z])'.$propiedad.':[^;]*?var\(--hf-([a-z0-9-]+)/', $cuerpo, $m) ? $m[1] : null;
}

/** Los tokens que el componente usa como color de texto o de dibujo (`color:`), en línea o en su CSS. */
function kitTokensDeColor(string $componente): array
{
    preg_match_all('/(?<![-a-z])color:\s*var\(--hf-([a-z0-9-]+)/', kitFuente($componente), $m);

    return array_values(array_unique($m[1]));
}

/**
 * El peor contraste de `--hf-$texto` sobre `--hf-$fondo` entre las cuatro paletas, con el nombre de esa paleta.
 * Un token que no se puede resolver cuenta como 0.
 *
 * @return array{0: float, 1: string}
 */
function kitPeorContraste(string $texto, string $fondo): array
{
    $peor = [INF, 'ninguna paleta'];

    foreach (paletasDelPaquete() as $nombre => [$hoja, $ancla]) {
        $bloque = bloqueTrasAncla($hoja, $ancla);
        $a = tokenColor($bloque, $hoja, $texto);
        $b = tokenColor($bloque, $hoja, $fondo);
        $ratio = ($a === null || $b === null) ? 0.0 : ratioContraste($a, $b);

        if ($ratio < $peor[0]) {
            $peor = [$ratio, $nombre];
        }
    }

    return $peor;
}

/** El CSS dado sin sus bloques `@media (hover: hover)`: en lo que queda no puede haber ningún `:hover`. */
function kitFueraDeHover(string $css): string
{
    while (preg_match('/@@?media[^{]*\(\s*hover:\s*hover\s*\)[^{]*\{/', $css, $m, PREG_OFFSET_CAPTURE)) {
        $i = $m[0][1] + strlen($m[0][0]);
        $nivel = 1;

        while ($i < strlen($css) && $nivel > 0) {
            $nivel += $css[$i] === '{' ? 1 : ($css[$i] === '}' ? -1 : 0);
            $i++;
        }

        $css = substr($css, 0, $m[0][1]).substr($css, $i);
    }

    return $css;
}

/**
 * El reloj falso con que se ejecuta bajo node el `x-data` REAL de un componente (el mismo patrón de
 * `ejecutaEnElHost()` en `AvisosFlotantesTest`): los temporizadores corren cuando `avanzar(ms)` pasa por encima.
 */
function kitRelojFalsoJs(): string
{
    return <<<'JS'
    let ahora = 0;
    let sec = 0;
    let pendientes = [];

    globalThis.setTimeout = (fn, ms) => {
        const id = ++sec;
        pendientes.push({ id, en: ahora + (Number(ms) || 0), fn });
        return id;
    };
    globalThis.clearTimeout = (id) => { pendientes = pendientes.filter(t => t.id !== id); };
    Date.now = () => ahora;

    const avanzar = (ms) => {
        const limite = ahora + ms;

        for (;;) {
            let prox = null;

            for (const t of pendientes) {
                if (t.en <= limite && (prox === null || t.en < prox.en || (t.en === prox.en && t.id < prox.id))) { prox = t; }
            }

            if (! prox) { break; }

            pendientes = pendientes.filter(t => t !== prox);
            ahora = prox.en;
            prox.fn();
        }

        ahora = limite;
    };
    JS;
}

/** Ejecuta un script bajo node y devuelve lo que imprimió como JSON. Falla si node no está o el script revienta. */
function kitEjecutaEnNode(string $script): mixed
{
    $node = trim((string) shell_exec('command -v node 2>/dev/null'));

    expect($node !== '')->toBeTrue(
        'No hay node en esta máquina y el comportamiento del componente es JavaScript: sin ejecutarlo, la prueba no comprobaría nada.'
    );

    $base = (string) tempnam(sys_get_temp_dir(), 'hf-kit-');
    $archivo = $base.'.js';
    file_put_contents($archivo, $script);

    $salida = [];
    $codigo = 0;
    exec(escapeshellarg($node).' '.escapeshellarg($archivo).' 2>&1', $salida, $codigo);
    @unlink($archivo);
    @unlink($base);

    $texto = implode("\n", $salida);

    expect($codigo)->toBe(0, "El `x-data` no es JavaScript válido o reventó al ejecutarse:\n".$texto);

    return json_decode($texto, true, 512, JSON_THROW_ON_ERROR);
}

/** Los `data-*` de un elemento con las claves como las ve `dataset` en el navegador. */
function kitDataset(Dom\Element $elemento): array
{
    $dataset = [];

    foreach ($elemento->attributes as $atributo) {
        if (str_starts_with($atributo->name, 'data-')) {
            $dataset[lcfirst(str_replace('-', '', ucwords(substr($atributo->name, 5), '-')))] = $atributo->value;
        }
    }

    return $dataset;
}
```

### Test (escribirlo primero, tal cual, en `tests/EstadoDeGuardadoTest.php`)

```php
<?php

/*
 * P1-6 y H-09 de la auditoría del 2026-11-29. No había nada que dijera si lo que la
 * persona escribió quedó guardado, ni si el navegador perdió la conexión, y la barra
 * superior decía «Degradado» y «Caído».
 *
 * La regla que manda en este archivo: el indicador NO PUEDE MENTIR. «Guardado» solo
 * existe cuando el servidor lo confirmó; «Sin conexión» se dice en texto; un parpadeo
 * de la red no llena de anuncios al lector de pantalla.
 *
 * `toContain('valor', 'mensaje')` NO sirve en Pest (el segundo argumento es otra
 * aguja): los mensajes van con `expect(bool)->toBeTrue('mensaje')`.
 */

/** La raíz `.hf-sync` del indicador ya rendido. */
function indicadorDeGuardado(string $atributos = '', array $datos = []): Dom\Element
{
    $raiz = kitDom('<x-hefesto::sync-status '.$atributos.' />', $datos)->querySelector('.hf-sync');

    expect($raiz !== null)->toBeTrue('El indicador no rinde un elemento .hf-sync.');

    return $raiz;
}

/**
 * Ejecuta `$codigo` con el `x-data` REAL del indicador vivo en `s` y devuelve lo que retorne.
 * Hay además `avanzar(ms)` (reloj falso) y `escrito.polite` / `escrito.assertive`: los textos
 * no vacíos que se escribieron en cada región viva, en orden.
 */
function ejecutaElIndicador(string $codigo, string $atributos = '', bool $enLinea = true): mixed
{
    $raiz = indicadorDeGuardado($atributos);

    $script = kitRelojFalsoJs()."\n"
        .'const escrito = { polite: [], assertive: [] };'."\n"
        .'const region = (clave) => { let valor = ""; return { get textContent() { return valor; }, set textContent(t) { valor = t; if (t !== "") { escrito[clave].push(t); } } }; };'."\n"
        .'const regiones = { polite: region("polite"), assertive: region("assertive") };'."\n"
        .'Object.defineProperty(globalThis, "navigator", { value: { onLine: '.($enLinea ? 'true' : 'false').' }, configurable: true, writable: true });'."\n"
        .'globalThis.window = globalThis;'."\n"
        .'const s = '.$raiz->getAttribute('x-data').';'."\n"
        .'s.$refs = regiones;'."\n"
        .'s.$el = { isConnected: true, dataset: '.json_encode(kitDataset($raiz), JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR).' };'."\n"
        .'s.$root = s.$el;'."\n"
        .'s.$nextTick = (fn) => setTimeout(fn, 0);'."\n"
        .'s.$dispatch = () => {};'."\n"
        .'s.$watch = () => {};'."\n"
        .'if (typeof s.init === "function") { s.init(); }'."\n"
        .'const out = (function () { '.$codigo.' })();'."\n"
        .'process.stdout.write(JSON.stringify(out === undefined ? null : out));';

    return kitEjecutaEnNode($script);
}

// ---------------------------------------------------------------------------
// 1. Lo que pinta el servidor
// ---------------------------------------------------------------------------

it('rinde en texto el estado que declara el servidor, y sin estado no afirma nada', function () {
    $sinEstado = indicadorDeGuardado();

    expect($sinEstado->getAttribute('data-vista'))->toBe('idle');
    expect(kitTexto($sinEstado->querySelector('.hf-sync__texto')))->toBe('');

    $textos = ['dirty' => 'Cambios sin guardar', 'saving' => 'Guardando…', 'saved' => 'Guardado', 'error' => 'No se pudo guardar'];

    foreach ($textos as $estado => $texto) {
        $raiz = indicadorDeGuardado('state="'.$estado.'"');

        expect($raiz->getAttribute('data-vista'))->toBe($estado);
        expect(kitTexto($raiz->querySelector('.hf-sync__texto')))->toBe($texto);
    }

    // «offline» y «stale» solo los decide el navegador; un estado inventado no se pinta.
    foreach (['offline', 'stale', 'conectado'] as $ajeno) {
        $raiz = indicadorDeGuardado('state="'.$ajeno.'"');

        expect($raiz->getAttribute('data-vista'))->toBe('idle');
        expect(kitTexto($raiz->querySelector('.hf-sync__texto')))->toBe('');
    }
});

it('la hora del último guardado va en un <time> que una máquina puede leer', function () {
    $hora = indicadorDeGuardado('state="saved" saved-at="2026-11-30T14:32:00-03:00"')->querySelector('time.hf-sync__hora');

    expect($hora !== null)->toBeTrue('Falta el <time class="hf-sync__hora">.');
    expect($hora->getAttribute('datetime'))->toBe('2026-11-30T14:32:00-03:00');
    expect(kitTexto($hora))->toBe('14:32');

    $conObjeto = indicadorDeGuardado('state="saved" :saved-at="$cuando"', [
        'cuando' => new DateTimeImmutable('2026-11-30 09:05:00', new DateTimeZone('-03:00')),
    ])->querySelector('time.hf-sync__hora');

    expect($conObjeto->getAttribute('datetime'))->toBe('2026-11-30T09:05:00-03:00');
    expect(kitTexto($conObjeto))->toBe('09:05');

    // Una fecha que no es fecha no revienta ni inventa una hora. El <time> sigue ahí: lo llena el evento.
    foreach (['state="saved" saved-at="no-es-una-fecha"', 'state="saved"', ''] as $atributos) {
        $vacio = indicadorDeGuardado($atributos)->querySelector('time.hf-sync__hora');

        expect($vacio !== null)->toBeTrue('El <time> tiene que existir siempre.');
        expect($vacio->hasAttribute('datetime'))->toBeFalse();
        expect(kitTexto($vacio))->toBe('');
    }
});

it('las regiones vivas existen vacías desde el HTML inicial, y el texto visible no es región viva', function () {
    $raiz = indicadorDeGuardado('state="saved"');
    $prioridades = [];

    foreach ($raiz->querySelectorAll('[aria-live]') as $region) {
        $prioridades[] = $region->getAttribute('aria-live');

        expect(kitTexto($region))->toBe('');
        expect($region->hasAttribute('role'))->toBeFalse();
        expect($region->hasAttribute('tabindex'))->toBeFalse();
        expect($region->getAttribute('aria-atomic'))->toBe('true');
        expect($region->getAttribute('x-ref'))->toBe($region->getAttribute('aria-live'));
        expect(str_contains((string) $region->getAttribute('class'), 'hf-sr'))->toBeTrue('La región no se oculta recortando.');
    }

    sort($prioridades);
    expect($prioridades)->toBe(['assertive', 'polite']);

    // Si el texto visible fuera región viva, cada parpadeo de la red se anunciaría.
    $texto = $raiz->querySelector('.hf-sync__texto');
    expect($texto->closest('[aria-live], [role="status"], [role="alert"]'))->toBeNull();

    // El morph de Livewire no puede pisar el estado que vive en el navegador.
    expect($raiz->hasAttribute('wire:ignore'))->toBeTrue();

    $oculta = kitRegla(kitEstilo('sync-status'), '.hf-sr');
    expect(str_contains($oculta, 'clip-path'))->toBeTrue('La clase .hf-sr no viaja con el componente (DESIGN §7).');
    expect((bool) preg_match('/display:\s*none|visibility:\s*hidden/', $oculta))->toBeFalse();
});

it('cada estado tiene su dibujo, oculto al lector, y el servidor solo deja a la vista el del estado inicial', function () {
    $raiz = indicadorDeGuardado('state="saved"');

    expect($raiz->querySelector('.hf-sync__icono')?->getAttribute('aria-hidden'))->toBe('true');

    $glifos = [];

    foreach ($raiz->querySelectorAll('.hf-sync__icono [data-glifo]') as $glifo) {
        $nombre = (string) $glifo->getAttribute('data-glifo');
        $glifos[] = $nombre;
        $oculto = (bool) preg_match('/display:\s*none/', (string) $glifo->getAttribute('style'));

        expect($oculto)->toBe($nombre !== 'saved', "El dibujo «{$nombre}» no nace como corresponde al estado inicial.");
        expect($glifo->hasAttribute('x-show'))->toBeTrue("El dibujo «{$nombre}» no se alterna con x-show.");
    }

    sort($glifos);
    expect($glifos)->toBe(['dirty', 'error', 'offline', 'saved', 'saving', 'stale']);

    // «En curso» reutiliza el dibujo del kit, que ya respeta el movimiento reducido.
    expect($raiz->querySelector('[data-glifo="saving"] .hf-spinner') !== null)->toBeTrue('«Guardando» no usa <x-hefesto::spinner>.');
});

it('escucha el evento del anfitrión y los dos de la red, y pinta el texto con x-text', function () {
    $raiz = indicadorDeGuardado();
    $escucha = [];

    foreach ($raiz->attributes as $atributo) {
        $escucha[] = (string) preg_replace('/^(@|x-on:)/', '', $atributo->name);
    }

    foreach (['hf-sync.window', 'online.window', 'offline.window'] as $evento) {
        expect(in_array($evento, $escucha, true))->toBeTrue("La raíz no escucha «{$evento}».");
    }

    expect($raiz->querySelector('.hf-sync__texto')?->hasAttribute('x-text'))->toBeTrue();

    $fuente = kitFuente('sync-status');

    foreach (['x-html', 'innerHTML', 'setInterval', 'requestAnimationFrame', 'localStorage', 'sessionStorage', 'fetch(', 'XMLHttpRequest', 'Livewire.hook', '$wire', 'wire:offline', 'wire:show', '@island'] as $prohibido) {
        expect(str_contains($fuente, $prohibido))->toBeFalse("El indicador usa «{$prohibido}».");
    }
});

it('los textos del anfitrión viajan en data-* y nunca dentro de una expresión de Alpine', function () {
    $atributos = 'offline-label="Sin se\'ñal" error-label="\'+alert(1)+\'"';
    $raiz = indicadorDeGuardado($atributos);
    $elementos = [$raiz, ...iterator_to_array($raiz->querySelectorAll('*'))];

    foreach ($elementos as $elemento) {
        foreach ($elemento->attributes as $atributo) {
            if (preg_match('/^(x-|@|:)/', $atributo->name)) {
                expect(str_contains($atributo->value, 'alert(1)') || str_contains($atributo->value, "se'ñal"))
                    ->toBeFalse("El texto del anfitrión entró en «{$atributo->name}».");
            }
        }
    }

    $datos = implode('|', kitDataset($raiz));
    expect(str_contains($datos, "Sin se'ñal") && str_contains($datos, "'+alert(1)+'"))->toBeTrue('Los textos no viajan en data-*.');

    expect(ejecutaElIndicador('s.red(false); return s.rotulo;', $atributos))->toBe("Sin se'ñal");
    expect(ejecutaElIndicador('s.recibir({ state: "error" }); return s.rotulo;', $atributos))->toBe("'+alert(1)+'");
});

// ---------------------------------------------------------------------------
// 2. Lo que hace: el `x-data` real, ejecutado bajo node con un reloj falso
// ---------------------------------------------------------------------------

it('«Guardando» nunca se vuelve «Guardado» por su cuenta: sin confirmación pasa a «Sin confirmar»', function () {
    [$alEmpezar, $antes, $despues, $mucho, $anuncios] = ejecutaElIndicador(
        's.recibir({ state: "saving" });
         const alEmpezar = [s.vista, s.rotulo];
         avanzar(19999);
         const antes = s.vista;
         avanzar(2);
         const despues = [s.vista, s.rotulo, s.detalle];
         avanzar(3600000);
         return [alEmpezar, antes, despues, s.vista, escrito.polite];'
    );

    expect($alEmpezar)->toBe(['saving', 'Guardando…']);
    expect($antes)->toBe('saving');
    expect($despues)->toBe(['stale', 'Sin confirmar', 'El guardado no se confirmó. Revisa antes de salir.']);
    expect($mucho)->toBe('stale', 'Una hora después sin respuesta del servidor el indicador dice «Guardado».');
    expect($anuncios)->toBe(['El guardado no se confirmó. Revisa antes de salir.']);

    // El «saving» que pinta el servidor arma el mismo reloj; con stale-after="0" el anfitrión lo apaga.
    expect(ejecutaElIndicador('avanzar(20001); return s.vista;', 'state="saving"'))->toBe('stale');
    expect(ejecutaElIndicador('s.recibir({ state: "saving" }); avanzar(3600000); return s.vista;', 'stale-after="0"'))->toBe('saving');
});

it('solo el evento del servidor confirma el guardado, y cinco autoguardados seguidos se anuncian una vez por intervalo', function () {
    [$vista, $primero, $trasCinco, $alFinal] = ejecutaElIndicador(
        's.recibir({ state: "saving" });
         s.recibir({ state: "saved", at: "2026-11-30T14:32:00-03:00" });
         avanzar(100);
         const primero = [...escrito.polite];
         for (let i = 0; i < 5; i++) { avanzar(1000); s.recibir({ state: "saving" }); s.recibir({ state: "saved" }); }
         avanzar(100);
         const trasCinco = escrito.polite.length;
         avanzar(20000);
         return [s.vista, primero, trasCinco, escrito.polite.length];'
    );

    expect($vista)->toBe('saved');
    expect($primero)->toBe(['Guardado']);
    expect($trasCinco)->toBe(1, 'Cada autoguardado se anunció: el lector de pantalla queda saturado.');
    expect($alFinal)->toBe(2);

    // Confirmado a tiempo, el reloj de «Sin confirmar» no dispara después.
    expect(ejecutaElIndicador('s.recibir({ state: "saving" }); s.recibir({ state: "saved" }); avanzar(3600000); return s.vista;'))->toBe('saved');
});

it('un parpadeo de la red se ve en el texto pero no se anuncia', function () {
    [$vistas, $rotulo, $cortes, $urgentes] = ejecutaElIndicador(
        'const vistas = [];
         s.red(false); vistas.push(s.vista); const rotulo = s.rotulo; avanzar(400);
         s.red(true); vistas.push(s.vista); avanzar(400);
         s.red(false); avanzar(300); s.red(true); avanzar(5000);
         return [vistas, rotulo, escrito.polite, escrito.assertive];'
    );

    expect($vistas)->toBe(['offline', 'idle']);
    expect($rotulo)->toBe('Sin conexión');
    expect($cortes)->toBe([], 'Un corte más corto que `settle` se anunció.');
    expect($urgentes)->toBe([]);
});

it('una caída sostenida se anuncia una vez, con lo que significa, y la vuelta también', function () {
    [$antes, $trasCaida, $pronto, $todo, $vista, $rotulo] = ejecutaElIndicador(
        's.red(false);
         avanzar(1499);
         const antes = escrito.polite.length;
         avanzar(100);
         const trasCaida = [...escrito.polite];
         s.red(true);
         avanzar(1600);
         const pronto = escrito.polite.length;
         avanzar(10000);
         return [antes, trasCaida, pronto, escrito.polite, s.vista, s.rotulo];'
    );

    expect($antes)->toBe(0);
    expect(count($trasCaida))->toBe(1);
    expect(str_contains($trasCaida[0], 'Sin conexión') && str_contains($trasCaida[0], 'no se guarda'))->toBeTrue(
        'El anuncio de la caída no dice qué pasa con los cambios.'
    );
    expect($pronto)->toBe(1, 'La vuelta se anunció antes de que pasara `announce-gap`.');
    expect(count($todo))->toBe(2);
    expect($todo[1])->toBe('Volvió la conexión');
    expect([$vista, $rotulo])->toBe(['idle', ''], 'En línea el indicador no afirma nada sobre la conexión.');
});

it('nace sin conexión si el navegador ya lo está, y sin conexión gana al estado de guardado sin perderlo', function () {
    [$alNacer, $anuncios, $alVolver, $porAnfitrion, $alFinal] = ejecutaElIndicador(
        'const alNacer = [s.vista, s.rotulo, s.detalle];
         avanzar(2000);
         const anuncios = [...escrito.polite];
         s.red(true);
         const alVolver = s.vista;
         s.recibir({ online: false });
         const porAnfitrion = s.vista;
         s.recibir({ online: true });
         return [alNacer, anuncios, alVolver, porAnfitrion, s.vista];',
        'state="saved"',
        false
    );

    expect($alNacer)->toBe(['offline', 'Sin conexión', 'Lo que cambies no se guarda hasta que vuelva la conexión.']);
    expect(count($anuncios))->toBe(1);
    expect($alVolver)->toBe('saved');
    expect($porAnfitrion)->toBe('offline', 'El anfitrión no puede marcar que perdió al servidor.');
    expect($alFinal)->toBe('saved');
});

it('el error se anuncia por la región asertiva, de inmediato, y su mensaje es texto', function () {
    [$conMensaje, $sinMensaje, $urgentes, $cortes] = ejecutaElIndicador(
        's.recibir({ state: "error", message: "<b>El folio ya existe</b>" });
         avanzar(100);
         const conMensaje = [s.vista, s.rotulo];
         s.recibir({ state: "error" });
         avanzar(100);
         return [conMensaje, s.rotulo, escrito.assertive, escrito.polite];'
    );

    expect($conMensaje)->toBe(['error', '<b>El folio ya existe</b>']);
    expect($sinMensaje)->toBe('No se pudo guardar');
    expect($urgentes)->toBe(['<b>El folio ya existe</b>', 'No se pudo guardar']);
    expect($cortes)->toBe([]);
});

it('avisa que hay cambios sin guardar aunque antes dijera «Guardado»', function () {
    expect(ejecutaElIndicador('s.recibir({ state: "dirty" }); avanzar(60000); return [s.vista, s.rotulo, escrito.polite];', 'state="saved"'))
        ->toBe(['dirty', 'Cambios sin guardar', []]);
});

it('solo atiende a su canal y solo a los estados del contrato', function () {
    $pasos = ejecutaElIndicador(
        'const v = [];
         s.recibir({ state: "saved" }); v.push(s.vista);
         s.recibir({ state: "saved", channel: "otro" }); v.push(s.vista);
         s.recibir({ state: "offline", channel: "factura" }); v.push(s.vista);
         s.recibir({ state: "stale", channel: "factura" }); v.push(s.vista);
         s.recibir(null); v.push(s.vista);
         s.recibir({ state: "saved", channel: "factura" }); v.push(s.vista);
         return v;',
        'channel="factura"'
    );

    expect($pasos)->toBe(['idle', 'idle', 'idle', 'idle', 'idle', 'saved']);

    // Sin canal propio no atiende eventos con canal.
    expect(ejecutaElIndicador('s.recibir({ state: "saved", channel: "factura" }); return s.vista;'))->toBe('idle');
});

it('al desmontarse no deja relojes vivos', function () {
    expect(ejecutaElIndicador(
        's.red(false); s.recibir({ state: "saving" }); s.recibir({ state: "error" }); s.destroy(); avanzar(3600000);
         return [escrito.polite.length, escrito.assertive.length];'
    ))->toBe([0, 0]);
});

// ---------------------------------------------------------------------------
// 3. Cómo se ve
// ---------------------------------------------------------------------------

it('no escribe colores literales, y todo color que usa se lee sobre la barra y sobre el fondo', function () {
    $fuente = str_replace('#767676', '', kitFuente('sync-status'));

    expect((bool) preg_match('/#[0-9a-fA-F]{3,8}\b/', $fuente))->toBeFalse('El indicador escribe un color literal (DESIGN §1).');
    expect((bool) preg_match('/\b(rgba?|hsla?|oklch)\(/', $fuente))->toBeFalse('El indicador escribe una función de color.');
    expect(str_contains($fuente, 'transition'))->toBeFalse('El indicador anima: no tiene guardia de movimiento reducido.');

    $tokens = kitTokensDeColor('sync-status');
    expect(count($tokens))->toBeGreaterThanOrEqual(4);

    foreach ($tokens as $token) {
        foreach (['surface' => 4.5, 'bg' => 4.5, 'surface-3' => 3.0] as $fondo => $minimo) {
            [$ratio, $paleta] = kitPeorContraste($token, $fondo);

            expect($ratio >= $minimo)->toBeTrue(
                "--hf-{$token} sobre --hf-{$fondo} mide ".round($ratio, 2).":1 en {$paleta} (mínimo {$minimo})."
            );
        }
    }

    // El texto de los estados que piden atención no depende del color del dibujo.
    $estilo = kitEstilo('sync-status');

    foreach (['offline', 'error', 'stale'] as $vista) {
        expect((bool) preg_match('/\.hf-sync\[data-vista="'.$vista.'"\][^{]*\.hf-sync__texto/', $estilo))
            ->toBeTrue("El texto de «{$vista}» no tiene regla propia.");
    }
});

// ---------------------------------------------------------------------------
// 4. La barra superior: palabras de usuario, y la insignia se puede apagar (H-09)
// ---------------------------------------------------------------------------

it('la barra dice el estado del sistema con palabras de usuario', function () {
    $textos = ['online' => 'En línea', 'degraded' => 'Con demoras', 'offline' => 'Fuera de servicio'];

    foreach ($textos as $estado => $texto) {
        $vistas = [
            'topbar' => '<x-hefesto::topbar system="Ventas" status="'.$estado.'" />',
            'app-shell' => '<x-hefesto::app-shell system="Ventas" status="'.$estado.'">x</x-hefesto::app-shell>',
            'dashboard-shell' => '<x-hefesto::dashboard-shell system="Ventas" status="'.$estado.'">x</x-hefesto::dashboard-shell>',
        ];

        foreach ($vistas as $nombre => $blade) {
            $html = kitHtmlSinEstilo($blade);

            expect(str_contains($html, $texto))->toBeTrue("«{$nombre}» con status={$estado} no dice «{$texto}».");
            expect(str_contains($html, 'Degradado') || str_contains($html, 'Caído'))->toBeFalse("«{$nombre}» sigue hablando en jerga.");
        }
    }

    $propio = kitHtmlSinEstilo('<x-hefesto::dashboard-shell system="Ventas" status="degraded" status-label="Mantención a las 22:00">x</x-hefesto::dashboard-shell>');
    expect(str_contains($propio, 'Mantención a las 22:00'))->toBeTrue('dashboard-shell no acepta status-label.');
    expect(str_contains($propio, 'Con demoras'))->toBeFalse();
});

it('con status nulo la barra no pinta insignia: así no contradice al indicador de conexión', function () {
    $vistas = [
        '<x-hefesto::topbar system="Ventas" :status="null"><x-hefesto::sync-status state="saved" /></x-hefesto::topbar>',
        '<x-hefesto::app-shell system="Ventas" :status="null"><x-slot:topbar><x-hefesto::sync-status state="saved" /></x-slot:topbar>x</x-hefesto::app-shell>',
        '<x-hefesto::dashboard-shell system="Ventas" :status="null"><x-slot:topbar><x-hefesto::sync-status state="saved" /></x-slot:topbar>x</x-hefesto::dashboard-shell>',
    ];

    foreach ($vistas as $blade) {
        $html = kitHtmlSinEstilo($blade);

        expect(str_contains($html, 'En línea'))->toBeFalse('Con status nulo se sigue pintando la insignia.');
        expect(str_contains($html, 'class="hf-sync'))->toBeTrue('El indicador no llegó a la barra.');
        expect(str_contains($html, 'Guardado'))->toBeTrue();
    }

    // Sin tocar nada, la insignia sigue ahí: el cambio es aditivo.
    expect(str_contains(kitHtmlSinEstilo('<x-hefesto::topbar system="Ventas" />'), 'En línea'))->toBeTrue();
});
```

**Entrada de `workbench/ejemplos.php`** (antes del `];` final, `:120`):

```php
    'sync-status' => '<x-hefesto::sync-status state="saved" saved-at="2026-11-30T14:32:00-03:00" /> '
        .'<x-hefesto::sync-status state="dirty" /> <x-hefesto::sync-status state="error" />',
```

**Verificación:**

- Rojo antes del código: `bash $S/verificar.sh ui-estado-y-onboarding 1 --rojo 'vendor/bin/pest tests/EstadoDeGuardadoTest.php'`
- Verde: `bash $S/verificar.sh ui-estado-y-onboarding 1 'vendor/bin/pest tests/EstadoDeGuardadoTest.php tests/ArmazonDePanelTest.php tests/FranjaDeMarcaTest.php tests/TodosRendericanTest.php tests/NonceCspEnLineaTest.php tests/FocoVisibleTest.php tests/TemaFilamentTest.php tests/VitrinaNavegableTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinRastrosDeDepuracionTest.php tests/PlantillasCompilanTest.php tests/PlantillaDePantallaTest.php'`
  → todo verde. Si `PlantillaDePantallaTest` falla solo en «salto, recorrido, foco bajo la cabecera» con Firefox, es
  el fallo previo de `develop` que registra el plan del botón: se anota en `bloqueo.md` con la salida y no se toca.

**Criterios de aceptación:** las pruebas pasan; en `ArmazonDePanelTest.php` cambia una sola palabra; un `topbar` sin
props nuevas rinde igual que antes salvo los dos textos; ningún token nuevo.

**Commit:** `feat(estado): indicador de guardado y conexión que solo dice «Guardado» cuando el servidor lo confirmó`.

## Tarea 2 — El uso del plan es un medidor con los números en texto, y el banner no sabe de precios

**Archivos:** `resources/views/components/usage-meter.blade.php` (nuevo),
`resources/views/components/plan-banner.blade.php` (nuevo), `tests/MedidorDeUsoTest.php` (nuevo),
`tests/Helpers/PropsObligatorias.php` (dos entradas), `workbench/ejemplos.php` (dos entradas).

### Contrato de `<x-hefesto::usage-meter>` (Blade puro: sin `x-data`, sin eventos)

| Prop | Valor por defecto | Efecto |
|---|---|---|
| `used` | (obligatoria) | Cantidad usada. Lo que no es número cuenta como 0; un negativo, como 0. |
| `limit` | `null` | Tope. `null` es «sin límite». Cero, negativo o no numérico: no hay barra y no se afirma nada del límite. |
| `label` | `Uso` | Rótulo visible y nombre accesible del medidor. |
| `unit` | `''` | Unidad en plural («documentos»). |
| `unitSingular` | `null` | Unidad en singular, para «Queda 1 documento.». |
| `decimals` | `0` | Decimales de las cifras. |
| `warnAt` | `80` | Porcentaje desde el que el tramo es `warn`. |
| `dangerAt` | `100` | Porcentaje desde el que el tramo es `danger`. |
| `valueText` | `null` | Frase ya redactada por el anfitrión («1,2 GB de 5 GB») que reemplaza a la de cifras. |

```html
<div class="hf-meter hf-meter--warn" data-tone="warn">
  <div class="hf-meter__cabecera">
    <span class="hf-meter__rotulo">Documentos de este mes</span>
    <span class="hf-meter__valor">80 de 100 documentos</span>
  </div>
  <div class="hf-meter__pista" role="meter" aria-valuemin="0" aria-valuemax="100" aria-valuenow="80"
       aria-valuetext="80 de 100 documentos" aria-label="Documentos de este mes">
    <div class="hf-meter__relleno" style="width:80%"></div>
  </div>
  <p class="hf-meter__estado">Queda poco: 20 documentos.</p>
</div>
```

- Cifras con `number_format($n, $decimals, ',', '.')`. Texto: «{usado} de {límite} {unidad}».
- `aria-valuemax` es 100 fijo y `aria-valuenow` el porcentaje redondeado y acotado a 0–100 (la regla de
  `ring.blade.php:37-38`). El ancho del relleno es ese mismo porcentaje acotado. El texto dice siempre la cifra real,
  aunque pase del tope.
- Tramo (`data-tone` y clase `hf-meter--{tramo}`): `danger` si el porcentaje ≥ `dangerAt`; `warn` si ≥ `warnAt`;
  si no, `normal`.
- Frase de estado, que es lo que dice en palabras lo que el color insinúa:
  `normal` «Quedan {n} {unidad}.» (con `unitSingular` y n = 1: «Queda 1 {singular}.»); `warn` «Queda poco: {n}
  {unidad}.»; usado igual al tope «Llegaste al límite.»; usado sobre el tope «Te pasaste del límite por {n} {unidad}.».
  Con `valueText` las frases no llevan cifras: nada en `normal`, «Queda poco.», «Llegaste al límite.», «Te pasaste del
  límite.». Sin unidad no queda un espacio antes del punto.
- Sin límite: no hay `.hf-meter__pista` ni `.hf-meter__estado`. El valor dice «{usado} {unidad} · sin límite» solo
  cuando `limit` es `null`; con un límite inválido dice solo «{usado} {unidad}».
- CSS (selectores exactos, la regla base antes que cualquier `@media`): `.hf-meter__pista` con
  `background: var(--hf-surface-3)` y `border: 1px solid var(--hf-field-border)`; `.hf-meter__relleno` con
  `background: var(--hf-accent)`; `.hf-meter--warn .hf-meter__relleno` con `--hf-warn-fg`;
  `.hf-meter--danger .hf-meter__relleno` con `--hf-danger-fg`. Rótulo `--hf-muted`, valor y frase `--hf-text`. Cifras
  con `font-variant-numeric: tabular-nums`. Sin transición. Bajo `@media (forced-colors: active)` el relleno lleva
  `forced-color-adjust: none` y `background: Highlight`, para que no desaparezca.
- Sin región viva: se lee cuando la persona llega a él (misma decisión que `ring.blade.php:40-42`).

### Contrato de `<x-hefesto::plan-banner>` (Blade puro)

| Prop | Valor por defecto | Efecto |
|---|---|---|
| `used`, `limit`, `label`, `unit`, `unitSingular`, `decimals`, `warnAt`, `dangerAt`, `valueText` | como en el medidor (`label`: `Uso del plan`) | Pasan tal cual a un `<x-hefesto::usage-meter>` interno. |
| `plan` | `null` | Nombre del plan. Se pinta con `<x-hefesto::badge tone="neutral" :dot="false">`. |
| `title` | `null` | Título. Por defecto según el tramo: «Uso de tu plan», «Te queda poco en tu plan», «Llegaste al límite de tu plan». |
| `actionHref` | `null` | URL de salida. Sin ella no hay botón. |
| `actionLabel` | `Ver planes` | Rótulo del botón. |

```html
<section class="hf-plan hf-plan--warn" data-tone="warn" aria-label="Te queda poco en tu plan">
  <span class="hf-plan__icono" aria-hidden="true">svg distinto por tramo</span>
  <div class="hf-plan__cuerpo">
    <div class="hf-plan__titulo">Te queda poco en tu plan <badge>Plan Inicial</badge></div>
    <x-hefesto::usage-meter … />
    <div class="hf-plan__texto">{{ $slot }}</div>          {{-- solo si el slot trae algo --}}
  </div>
  <div class="hf-plan__accion"><x-hefesto::button :href="$actionHref" size="sm">Ver planes</x-hefesto::button></div>
</section>
```

- **No contiene lógica de precios ni de cobro.** Recibe cantidades y una URL. No conoce planes, monedas ni montos, y
  no decide a dónde lleva el botón. La única cuenta que hace es la del medidor (cuánto queda).
- El tramo es el mismo del medidor y se calcula con la misma regla.
- `.hf-plan` con `background: var(--hf-surface)`, `border: 1px solid var(--hf-border)` y franja izquierda de 3 px
  cuyo color sale del tramo (`--hf-info-fg`, `--hf-warn-fg`, `--hf-danger-fg`) por clase. Título y dibujo con el
  mismo token del tramo. Va sobre `--hf-surface` y no sobre un fondo de estado (ver Diagnóstico).
- `display:flex; flex-wrap:wrap`: a 390 px el botón baja debajo del cuerpo.
- Sin región viva por defecto: llega con la página (doctrina de `alert.blade.php:8-24`). Si el anfitrión lo inserta
  después y quiere anuncio, le pasa `role="status"`.

### Test (escribirlo primero, tal cual, en `tests/MedidorDeUsoTest.php`)

```php
<?php

/*
 * P2-2 de la auditoría del 2026-11-29: no había cómo decir «usaste 80 de 100
 * documentos». Un medidor no es una barra de progreso (role=meter, no progressbar),
 * los números van en texto, el tramo se dice con palabras, y el banner del plan
 * no sabe nada de precios: recibe cantidades y una URL.
 */

/** La raíz `.hf-meter` del medidor ya rendido. */
function medidorDeUso(string $atributos, array $datos = []): Dom\Element
{
    $raiz = kitDom('<x-hefesto::usage-meter '.$atributos.' />', $datos)->querySelector('.hf-meter');

    expect($raiz !== null)->toBeTrue('El medidor no rinde un elemento .hf-meter.');

    return $raiz;
}

/** La raíz `.hf-plan` del banner ya rendido. */
function bannerDePlan(string $atributos, string $cuerpo = ''): Dom\Element
{
    $raiz = kitDom('<x-hefesto::plan-banner '.$atributos.'>'.$cuerpo.'</x-hefesto::plan-banner>')->querySelector('.hf-plan');

    expect($raiz !== null)->toBeTrue('El banner no rinde un elemento .hf-plan.');

    return $raiz;
}

it('es un medidor de verdad: role=meter con nombre, rango fijo y el mismo texto que se ve', function () {
    $raiz = medidorDeUso(':used="80" :limit="100" label="Documentos de este mes" unit="documentos"');
    $pista = $raiz->querySelector('[role="meter"]');

    expect($pista !== null)->toBeTrue('No hay ningún elemento con role="meter".');
    expect($pista->getAttribute('aria-valuemin'))->toBe('0');
    expect($pista->getAttribute('aria-valuemax'))->toBe('100');
    expect($pista->getAttribute('aria-valuenow'))->toBe('80');
    expect($pista->getAttribute('aria-valuetext'))->toBe('80 de 100 documentos');
    expect($pista->getAttribute('aria-label'))->toBe('Documentos de este mes');

    expect($raiz->querySelector('[role="progressbar"]'))->toBeNull();
    expect(kitTexto($raiz->querySelector('.hf-meter__rotulo')))->toBe('Documentos de este mes');
    expect(kitTexto($raiz->querySelector('.hf-meter__valor')))->toBe('80 de 100 documentos');
});

it('dice el tramo con palabras y acota la barra sin acotar la cifra', function (int $usado, string $tramo, string $frase, string $ahora) {
    $raiz = medidorDeUso(':used="'.$usado.'" :limit="100" label="Documentos de este mes" unit="documentos"');
    $pista = $raiz->querySelector('[role="meter"]');

    expect($raiz->getAttribute('data-tone'))->toBe($tramo);
    expect(str_contains((string) $raiz->getAttribute('class'), 'hf-meter--'.$tramo))->toBeTrue();
    expect(kitTexto($raiz->querySelector('.hf-meter__estado')))->toBe($frase);
    expect($pista->getAttribute('aria-valuenow'))->toBe($ahora);
    expect($pista->getAttribute('aria-valuetext'))->toBe($usado.' de 100 documentos');
    expect((bool) preg_match('/(^|;)\s*width:\s*'.$ahora.'%/', (string) $raiz->querySelector('.hf-meter__relleno')?->getAttribute('style')))
        ->toBeTrue("El relleno no mide {$ahora} %.");
})->with([
    'holgado' => [20, 'normal', 'Quedan 80 documentos.', '20'],
    'queda poco' => [80, 'warn', 'Queda poco: 20 documentos.', '80'],
    'en el límite' => [100, 'danger', 'Llegaste al límite.', '100'],
    'pasado del límite' => [120, 'danger', 'Te pasaste del límite por 20 documentos.', '100'],
]);

it('los umbrales los fija el anfitrión, y el singular se dice bien', function () {
    expect(medidorDeUso(':used="60" :limit="100" :warn-at="50"')->getAttribute('data-tone'))->toBe('warn');
    expect(medidorDeUso(':used="60" :limit="100" :warn-at="50" :danger-at="60"')->getAttribute('data-tone'))->toBe('danger');

    $uno = medidorDeUso(':used="99" :limit="100" :warn-at="100" unit="documentos" unit-singular="documento"');
    expect(kitTexto($uno->querySelector('.hf-meter__estado')))->toBe('Queda 1 documento.');

    // Sin unidad no queda un espacio colgando antes del punto.
    expect(kitTexto(medidorDeUso(':used="20" :limit="100"')->querySelector('.hf-meter__estado')))->toBe('Quedan 80.');
});

it('las cifras van en formato chileno, y una frase ya redactada reemplaza a la de cifras', function () {
    $miles = medidorDeUso(':used="1500" :limit="12000" unit="correos"');
    expect(kitTexto($miles->querySelector('.hf-meter__valor')))->toBe('1.500 de 12.000 correos');
    expect(kitTexto($miles->querySelector('.hf-meter__estado')))->toBe('Quedan 10.500 correos.');

    $decimales = medidorDeUso(':used="1.2" :limit="5" :decimals="1" unit="GB"');
    expect(kitTexto($decimales->querySelector('.hf-meter__valor')))->toBe('1,2 de 5,0 GB');

    $redactado = medidorDeUso(':used="4.6" :limit="5" value-text="4,6 GB de 5 GB"');
    expect(kitTexto($redactado->querySelector('.hf-meter__valor')))->toBe('4,6 GB de 5 GB');
    expect($redactado->querySelector('[role="meter"]')?->getAttribute('aria-valuetext'))->toBe('4,6 GB de 5 GB');
    expect($redactado->querySelector('[role="meter"]')?->getAttribute('aria-valuenow'))->toBe('92');
    expect(kitTexto($redactado->querySelector('.hf-meter__estado')))->toBe('Queda poco.');
});

it('sin límite no hay medidor, y no afirma «sin límite» si el dato vino mal', function () {
    $libre = medidorDeUso(':used="80" unit="documentos"');
    expect($libre->querySelector('[role="meter"]'))->toBeNull();
    expect($libre->querySelector('.hf-meter__estado'))->toBeNull();
    expect(kitTexto($libre->querySelector('.hf-meter__valor')))->toBe('80 documentos · sin límite');

    $cero = medidorDeUso(':used="80" :limit="0" unit="documentos"');
    expect($cero->querySelector('[role="meter"]'))->toBeNull();
    expect(kitTexto($cero->querySelector('.hf-meter__valor')))->toBe('80 documentos');

    // La vitrina del workbench rellena las props obligatorias con texto: no puede reventar.
    $basura = medidorDeUso('used="Ejemplo de used" limit="Ejemplo de limit"');
    expect($basura->querySelector('[role="meter"]'))->toBeNull();
    expect(kitTexto($basura->querySelector('.hf-meter__valor')))->toBe('0');

    expect(medidorDeUso(':used="-5" :limit="100"')->querySelector('[role="meter"]')?->getAttribute('aria-valuenow'))->toBe('0');
});

it('escapa lo que recibe y conserva id y class del consumidor en la raíz', function () {
    $raiz = medidorDeUso(':used="1" :limit="2" id="uso-docs" class="mio" label="<b>Docs</b>" unit="<i>u</i>"');

    expect($raiz->getAttribute('id'))->toBe('uso-docs');
    expect(str_contains((string) $raiz->getAttribute('class'), 'mio'))->toBeTrue();
    expect($raiz->querySelector('b, i'))->toBeNull();
    expect(kitTexto($raiz->querySelector('.hf-meter__rotulo')))->toBe('<b>Docs</b>');
});

it('el relleno se distingue de la pista y la pista de lo que tiene alrededor, en las cuatro paletas (1.4.11)', function () {
    $estilo = kitEstilo('usage-meter');
    $pista = kitRegla($estilo, '.hf-meter__pista');
    $fondoDePista = kitTokenDe($pista, 'background(?:-color)?');
    $bordeDePista = kitTokenDe($pista, 'border(?:-color)?');

    expect($fondoDePista !== null && $bordeDePista !== null)->toBeTrue('La pista no declara fondo y borde por token en la regla `.hf-meter__pista`.');

    foreach (['surface', 'surface-2', 'surface-3', 'bg'] as $alrededor) {
        [$ratio, $paleta] = kitPeorContraste($bordeDePista, $alrededor);
        expect($ratio >= 3.0)->toBeTrue("El borde de la pista sobre --hf-{$alrededor} mide ".round($ratio, 2).":1 en {$paleta}.");
    }

    foreach (['.hf-meter__relleno', '.hf-meter--warn .hf-meter__relleno', '.hf-meter--danger .hf-meter__relleno'] as $selector) {
        $relleno = kitTokenDe(kitRegla($estilo, $selector), 'background(?:-color)?');

        expect($relleno !== null)->toBeTrue("Falta la regla `{$selector}` con su fondo por token.");

        [$ratio, $paleta] = kitPeorContraste($relleno, $fondoDePista);
        expect($ratio >= 3.0)->toBeTrue("`{$selector}` contra la pista mide ".round($ratio, 2).":1 en {$paleta}.");
    }

    // En colores forzados los fondos se reemplazan: sin esto el relleno desaparece.
    $forzados = preg_split('/@@?media\s*\(\s*forced-colors:\s*active\s*\)/', $estilo);
    expect(count($forzados))->toBe(2);
    expect(str_contains($forzados[1], '.hf-meter__relleno') && str_contains($forzados[1], 'forced-color-adjust'))->toBeTrue();
});

it('ninguno de los dos tiene JavaScript, región viva, animación ni colores literales', function (string $componente) {
    $fuente = kitFuente($componente);

    foreach (['x-data', 'x-on:', 'wire:', 'aria-live', 'role="status"', 'role="alert"', 'transition', 'animation', 'print-color-adjust'] as $prohibido) {
        expect(str_contains($fuente, $prohibido))->toBeFalse("«{$componente}» usa «{$prohibido}».");
    }

    $sinRespaldo = str_replace('#767676', '', $fuente);
    expect((bool) preg_match('/#[0-9a-fA-F]{3,8}\b/', $sinRespaldo))->toBeFalse("«{$componente}» escribe un color literal.");
    expect((bool) preg_match('/\b(rgba?|hsla?|oklch)\(/', $sinRespaldo))->toBeFalse("«{$componente}» escribe una función de color.");
})->with(['usage-meter', 'plan-banner']);

it('el banner arma su título según el tramo, nombra el plan y contiene un solo medidor', function (int $usado, string $tramo, string $titulo) {
    $banner = bannerDePlan('plan="Plan Inicial" :used="'.$usado.'" :limit="100" unit="documentos" label="Documentos de este mes"');

    expect($banner->localName)->toBe('section');
    expect($banner->getAttribute('data-tone'))->toBe($tramo);
    expect(str_contains((string) $banner->getAttribute('class'), 'hf-plan--'.$tramo))->toBeTrue();
    expect($banner->getAttribute('aria-label'))->toBe($titulo);
    expect(str_contains(kitTexto($banner->querySelector('.hf-plan__titulo')), $titulo))->toBeTrue();
    expect(str_contains(kitTexto($banner), 'Plan Inicial'))->toBeTrue();
    expect(count($banner->querySelectorAll('[role="meter"]')))->toBe(1);
    expect($banner->querySelector('[role="meter"]')?->getAttribute('aria-valuetext'))->toBe($usado.' de 100 documentos');
    expect($banner->querySelector('.hf-plan__icono')?->getAttribute('aria-hidden'))->toBe('true');
})->with([
    'holgado' => [20, 'normal', 'Uso de tu plan'],
    'queda poco' => [80, 'warn', 'Te queda poco en tu plan'],
    'en el límite' => [100, 'danger', 'Llegaste al límite de tu plan'],
]);

it('el dibujo del banner cambia de forma con el tramo, no solo de color', function () {
    $dibujos = [];

    foreach ([20, 80, 100] as $usado) {
        $dibujos[] = trim((string) bannerDePlan(':used="'.$usado.'" :limit="100"')->querySelector('.hf-plan__icono')?->innerHTML);
    }

    expect(in_array('', $dibujos, true))->toBeFalse('Algún tramo no tiene dibujo.');
    expect(count(array_unique($dibujos)))->toBe(3);
});

it('la salida es un enlace a la URL que da el anfitrión, y sin URL no hay botón', function () {
    $con = bannerDePlan(':used="100" :limit="100" action-href="/planes" action-label="Subir de plan"');
    expect(kitTexto($con->querySelector('a[href="/planes"]')))->toBe('Subir de plan');

    expect(kitTexto(bannerDePlan(':used="100" :limit="100" action-href="/planes"')->querySelector('a[href="/planes"]')))->toBe('Ver planes');

    expect(bannerDePlan(':used="100" :limit="100"')->querySelector('a, button'))->toBeNull();
});

it('acepta un título propio y texto del anfitrión, y escapa lo que recibe', function () {
    $banner = bannerDePlan(
        'title="Tu prueba termina en 3 días" plan="<b>Pro</b>" :used="2" :limit="5" id="plan" role="status"',
        'Tu plan se renueva el 1 de diciembre.'
    );

    expect($banner->getAttribute('aria-label'))->toBe('Tu prueba termina en 3 días');
    expect($banner->getAttribute('id'))->toBe('plan');
    expect($banner->getAttribute('role'))->toBe('status');
    expect($banner->querySelector('b'))->toBeNull();
    expect(str_contains(kitTexto($banner), '<b>Pro</b>'))->toBeTrue();
    expect(str_contains(kitTexto($banner), 'Tu plan se renueva el 1 de diciembre.'))->toBeTrue();
});

it('ni el medidor ni el banner saben de precios ni de cobro', function (string $componente) {
    $fuente = kitFuente($componente);

    expect((bool) preg_match('/\b(precio|precios|price|pricing|cobro|cobrar|billing|checkout|pagar|pago|pagos|moneda|currency|monto|CLP|UF)\b/iu', $fuente, $m))
        ->toBeFalse("«{$componente}» habla de cobro: «".($m[0] ?? '').'».');
    expect((bool) preg_match('/\$\s?\d/', $fuente))->toBeFalse("«{$componente}» escribe un monto.");
})->with(['usage-meter', 'plan-banner']);

it('todo texto y dibujo del banner se lee sobre su fondo, y la franja se ve, en las cuatro paletas', function () {
    $estilo = kitEstilo('plan-banner');
    $fondo = kitTokenDe(kitRegla($estilo, '.hf-plan'), 'background(?:-color)?');

    expect($fondo !== null)->toBeTrue('La regla `.hf-plan` no declara su fondo por token.');

    $tokens = array_values(array_unique([...kitTokensDeColor('plan-banner'), ...kitTokensDeColor('usage-meter')]));
    expect(count($tokens))->toBeGreaterThanOrEqual(4);

    foreach ($tokens as $token) {
        [$ratio, $paleta] = kitPeorContraste($token, $fondo);
        expect($ratio >= 4.5)->toBeTrue("--hf-{$token} sobre --hf-{$fondo} mide ".round($ratio, 2).":1 en {$paleta}.");
    }

    foreach (['normal', 'warn', 'danger'] as $tramo) {
        $franja = kitTokenDe(kitRegla($estilo, '.hf-plan--'.$tramo), 'border-left-color');

        expect($franja !== null)->toBeTrue("Falta la franja del tramo «{$tramo}» en la regla `.hf-plan--{$tramo}`.");

        [$ratio, $paleta] = kitPeorContraste($franja, $fondo);
        expect($ratio >= 3.0)->toBeTrue("La franja de «{$tramo}» mide ".round($ratio, 2).":1 en {$paleta}.");
    }
});
```

**Entradas de `tests/Helpers/PropsObligatorias.php`** (dentro del arreglo de `propsObligatorias()`):

```php
        // El medidor y el banner no adivinan cuánto se usó.
        'usage-meter' => ':used="80" :limit="100"',
        'plan-banner' => ':used="80" :limit="100"',
```

**Entradas de `workbench/ejemplos.php`:**

```php
    'usage-meter' => '<x-hefesto::usage-meter :used="80" :limit="100" unit="documentos" label="Documentos de este mes" />',
    'plan-banner' => '<x-hefesto::plan-banner plan="Plan Inicial" :used="80" :limit="100" unit="documentos"'
        .' label="Documentos de este mes" action-href="#planes">Tu plan se renueva el 1 de diciembre.</x-hefesto::plan-banner>',
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-estado-y-onboarding 2 --rojo 'vendor/bin/pest tests/MedidorDeUsoTest.php'`
- Verde: `bash $S/verificar.sh ui-estado-y-onboarding 2 'vendor/bin/pest tests/MedidorDeUsoTest.php tests/EstadoDeGuardadoTest.php tests/TodosRendericanTest.php tests/NonceCspEnLineaTest.php tests/FocoVisibleTest.php tests/TemaFilamentTest.php tests/VitrinaNavegableTest.php tests/HojaImprimibleTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinRastrosDeDepuracionTest.php tests/PlantillasCompilanTest.php'`
  → todo verde.

**Criterios de aceptación:** las pruebas pasan; ninguno de los dos componentes tiene `x-data`; el banner no nombra
ningún concepto de cobro.

**Commit:** `feat(plan): medidor de uso con role=meter y banner de plan sin lógica de precios`.

## Tarea 3 — La guía de primeros pasos recibe todo por props, se puede cerrar y no guarda nada

**Archivos:** `resources/views/components/setup-checklist.blade.php` (nuevo), `tests/PrimerosPasosTest.php` (nuevo),
`tests/Helpers/PropsObligatorias.php` (una entrada), `workbench/ejemplos.php` (una entrada).

### Contrato de `<x-hefesto::setup-checklist>`

| Prop | Valor por defecto | Efecto |
|---|---|---|
| `steps` | (obligatoria) | Lista de pasos. Cada uno es un texto (pendiente) o un arreglo `['label' => …, 'done' => bool, 'hint' => ?, 'href' => ?]`. Un ítem sin `label` de texto se salta. Si no es iterable o queda vacía, **el componente no rinde nada**. |
| `title` | `Primeros pasos` | Título. |
| `doneTitle` | `Ya tienes lo básico listo` | Título cuando todos los pasos están hechos. |
| `description` | `null` | Texto bajo el título. |
| `dismissible` | `true` | Pinta el botón de cerrar. |
| `dismissLabel` | `Ocultar guía` | Texto visible del botón. |
| `dismissedMessage` | `Guía de primeros pasos oculta.` | Lo que queda a la vista, y se anuncia, al cerrar. |
| `focusAfter` | `null` | `id` del elemento que recibe el foco al cerrar. Sin él, o si ese `id` no existe, el foco va al aviso. |

```html
<div class="hf-setup" x-data="{ cerrada: false, cerrar() { … } }" data-dismissed="Guía de primeros pasos oculta." data-focus-after="">
  <section class="hf-setup__panel" x-show="! cerrada" aria-label="Primeros pasos">
    <header class="hf-setup__cabecera">
      <div><div class="hf-setup__titulo">Primeros pasos</div><p class="hf-setup__descripcion">…</p></div>
      <button type="button" class="hf-setup__cerrar" x-on:click="cerrar()">Ocultar guía</button>
    </header>
    <x-hefesto::progress :value="2" :max="4" label="2 de 4 listos" tone="accent" />
    <ol class="hf-setup__lista">
      <li class="hf-setup__paso hf-setup__paso--done" data-done="true">
        <span class="hf-setup__marca" aria-hidden="true">svg de visto</span>
        <div><span class="hf-sr">Listo: </span><a class="hf-setup__enlace" href="/clientes/crear">Agrega tu primer cliente</a></div>
      </li>
      <li class="hf-setup__paso" data-done="false">
        <span class="hf-setup__marca" aria-hidden="true"></span>
        <div><span class="hf-sr">Pendiente: </span><span class="hf-setup__rotulo">Invita a tu contador</span>
             <span class="hf-setup__ayuda">…hint…</span></div>
      </li>
    </ol>
  </section>
  <p class="hf-setup__aviso" x-ref="aviso" role="status" tabindex="-1"></p>
</div>
```

- `$attributes` (`id`, `class`, y los `x-on:` del anfitrión) se fusiona en la raíz.
- **El kit no persiste nada.** `cerrar()` (una sola vez, aunque se llame dos): pone `cerrada` en `true`, emite
  `this.$dispatch('hf-setup-dismiss')`, mueve el foco y escribe el aviso. Que la guía no vuelva a aparecer es
  decisión y trabajo del anfitrión, que escucha ese evento. Al recargar sin que el anfitrión haya hecho nada, la guía
  vuelve.
- Foco al cerrar: si `data-focus-after` nombra un `id` que existe (`document.getElementById`), va ahí; si no, al
  aviso `this.$refs.aviso`. El aviso existe vacío desde el HTML inicial, **fuera** del panel que se oculta, con
  `role="status"` y `tabindex="-1"`. Su texto se escribe después de un tick (primero vacío, luego el mensaje), que es
  lo que lo hace anunciarse. Vacío no ocupa alto (`.hf-setup__aviso:empty`).
- Estado de cada paso en palabras («Listo: », «Pendiente: »), ocultas a la vista con `.hf-sr` (declarada en el
  `@once` de este componente), y en forma: visto dentro de un aro `--hf-ok-fg` frente a un aro vacío con borde
  `--hf-field-border`. El color nunca va solo.
- Con `href`, el rótulo del paso **es** el enlace (cada enlace tiene un texto distinto), esté hecho o no. Sin
  `href` es texto. El esquema de la URL no se filtra acá: es del carril `ui-iconos-y-urls-seguras`.
- Avance: `<x-hefesto::progress>` con `label` «{hechos} de {total} listos» (el nombre se le da por la prop, no por
  `aria-label`; ver Diagnóstico) y `tone="ok"` cuando está todo hecho.
- CSS: `.hf-setup__panel` con `background: var(--hf-surface)` y borde `--hf-border`. `.hf-setup__cerrar` y
  `.hf-setup__enlace` con `min-height: 44px`. Foco de `.hf-setup__cerrar`, `.hf-setup__enlace` y `.hf-setup__aviso`
  con `outline: 3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset: 2px` bajo `:focus-visible`.
  Todo `:hover` dentro de `@media (hover: hover)`. El enlace va subrayado. Sin transiciones.
- En Livewire no lleva `wire:ignore`: los pasos tienen que poder actualizarse con el morph.

**Uso que se documenta:**

```blade
<x-hefesto::setup-checklist :steps="$pasos" x-on:hf-setup-dismiss="$wire.ocultarGuia()" />
```

```php
public function ocultarGuia(): void
{
    auth()->user()->update(['guia_oculta_en' => now()]);   // lo guarda el sistema, no el kit
    $this->skipRender();                                   // el aviso «Guía oculta» conserva el foco
}
```

Si el anfitrión prefiere repintar y sacar la guía en esa misma respuesta, pasa `focus-after="hf-contenido"`.

### Test (escribirlo primero, tal cual, en `tests/PrimerosPasosTest.php`)

```php
<?php

/*
 * P2-1 de la auditoría del 2026-11-29: no había guía de primeros pasos. Recibe los
 * pasos y su estado por props, dice el estado de cada uno con palabras, se puede
 * cerrar con un botón de verdad y NO guarda nada: avisa con un evento y el sistema
 * anfitrión decide si la guarda.
 */

/** Los cuatro pasos de ejemplo: dos hechos, uno con ayuda y enlace, uno como texto suelto. */
function pasosDeEjemplo(): array
{
    return [
        ['label' => 'Crea tu empresa', 'done' => true],
        ['label' => 'Agrega tu primer cliente', 'done' => true, 'href' => '/clientes/crear'],
        ['label' => 'Emite tu primer documento', 'hint' => 'Toma menos de un minuto.', 'href' => '/documentos/crear'],
        'Invita a tu contador',
    ];
}

/** La raíz `.hf-setup` de la guía ya rendida. */
function guiaDePasos(?array $pasos = null, string $atributos = ''): Dom\Element
{
    $raiz = kitDom('<x-hefesto::setup-checklist :steps="$pasos" '.$atributos.' />', ['pasos' => $pasos ?? pasosDeEjemplo()])
        ->querySelector('.hf-setup');

    expect($raiz !== null)->toBeTrue('La guía no rinde un elemento .hf-setup.');

    return $raiz;
}

/**
 * Ejecuta `$codigo` con el `x-data` REAL de la guía vivo en `s`. Hay además `avanzar(ms)`,
 * `eventos` (los nombres emitidos con $dispatch), `focos` (quién recibió el foco) y
 * `escrito` (los textos no vacíos escritos en el aviso). `$ids` son los id que existen en la página.
 */
function ejecutaLaGuia(string $codigo, string $atributos = '', array $ids = []): mixed
{
    $raiz = guiaDePasos(null, $atributos);

    $script = kitRelojFalsoJs()."\n"
        .'const eventos = []; const focos = []; const escrito = [];'."\n"
        .'const aviso = { _t: "", get textContent() { return this._t; }, set textContent(t) { this._t = t; if (t !== "") { escrito.push(t); } }, focus() { focos.push("aviso"); } };'."\n"
        .'const ids = '.json_encode(array_values($ids), JSON_THROW_ON_ERROR).';'."\n"
        .'globalThis.window = globalThis;'."\n"
        .'globalThis.document = { getElementById: (id) => ids.includes(id) ? { focus() { focos.push(id); } } : null };'."\n"
        .'const s = '.$raiz->getAttribute('x-data').';'."\n"
        .'s.$refs = { aviso };'."\n"
        .'s.$el = { isConnected: true, dataset: '.json_encode(kitDataset($raiz), JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR).' };'."\n"
        .'s.$root = s.$el;'."\n"
        .'s.$nextTick = (fn) => setTimeout(fn, 0);'."\n"
        .'s.$dispatch = (nombre) => { eventos.push(nombre); };'."\n"
        .'if (typeof s.init === "function") { s.init(); }'."\n"
        .'const out = (function () { '.$codigo.' })();'."\n"
        .'process.stdout.write(JSON.stringify(out === undefined ? null : out));';

    return kitEjecutaEnNode($script);
}

it('rinde cada paso con su estado en palabras, su dibujo oculto al lector y el avance contado', function () {
    $raiz = guiaDePasos();
    $pasos = iterator_to_array($raiz->querySelectorAll('ol.hf-setup__lista > li'));

    expect(count($pasos))->toBe(4);
    expect(array_map(fn (Dom\Element $li) => $li->getAttribute('data-done'), $pasos))->toBe(['true', 'true', 'false', 'false']);

    foreach ($pasos as $i => $li) {
        expect($li->querySelector('.hf-setup__marca')?->getAttribute('aria-hidden'))->toBe('true');
        expect(str_starts_with(kitTexto($li), $i < 2 ? 'Listo:' : 'Pendiente:'))->toBeTrue('El paso '.($i + 1).' no dice su estado con palabras.');
        expect(str_contains((string) $li->getAttribute('class'), 'hf-setup__paso--done'))->toBe($i < 2);
    }

    // El dibujo de «listo» y el de «pendiente» no son el mismo: la forma también distingue.
    expect(trim((string) $pasos[0]->querySelector('.hf-setup__marca')?->innerHTML))->not->toBe('');
    expect(trim((string) $pasos[0]->querySelector('.hf-setup__marca')?->innerHTML))
        ->not->toBe(trim((string) $pasos[3]->querySelector('.hf-setup__marca')?->innerHTML));

    expect(kitTexto($pasos[3]))->toBe('Pendiente: Invita a tu contador');
    expect(str_contains(kitTexto($pasos[2]), 'Toma menos de un minuto.'))->toBeTrue();

    $barra = $raiz->querySelector('[role="progressbar"]');
    expect($barra?->getAttribute('aria-valuenow'))->toBe('50');
    expect($barra?->getAttribute('aria-label'))->toBe('2 de 4 listos');
    expect(str_contains(kitTexto($raiz), '2 de 4 listos'))->toBeTrue('El avance no está en texto visible.');
    expect($raiz->querySelector('[role="meter"]'))->toBeNull();
});

it('con href el rótulo del paso es el enlace, y sin href es texto', function () {
    $pasos = iterator_to_array(guiaDePasos()->querySelectorAll('ol.hf-setup__lista > li'));

    expect($pasos[0]->querySelector('a'))->toBeNull();
    expect(kitTexto($pasos[1]->querySelector('a.hf-setup__enlace[href="/clientes/crear"]')))->toBe('Agrega tu primer cliente');
    expect(kitTexto($pasos[2]->querySelector('a.hf-setup__enlace[href="/documentos/crear"]')))->toBe('Emite tu primer documento');
    expect($pasos[3]->querySelector('a'))->toBeNull();
});

it('el título es el de la guía, y cambia cuando está todo hecho', function () {
    $raiz = guiaDePasos(null, 'description="Cuatro pasos para dejar tu cuenta andando."');
    $panel = $raiz->querySelector('section.hf-setup__panel');

    expect($panel?->getAttribute('aria-label'))->toBe('Primeros pasos');
    expect(kitTexto($raiz->querySelector('.hf-setup__titulo')))->toBe('Primeros pasos');
    expect(str_contains(kitTexto($panel), 'Cuatro pasos para dejar tu cuenta andando.'))->toBeTrue();

    $lista = guiaDePasos([['label' => 'Crea tu empresa', 'done' => true], ['label' => 'Emite un documento', 'done' => true]]);

    expect(kitTexto($lista->querySelector('.hf-setup__titulo')))->toBe('Ya tienes lo básico listo');
    expect($lista->querySelector('section.hf-setup__panel')?->getAttribute('aria-label'))->toBe('Ya tienes lo básico listo');
    expect($lista->querySelector('[role="progressbar"]')?->getAttribute('aria-valuenow'))->toBe('100');
    expect($lista->querySelector('[role="progressbar"]')?->getAttribute('aria-label'))->toBe('2 de 2 listos');

    expect(kitTexto(guiaDePasos(null, 'title="Deja lista tu ferretería"')->querySelector('.hf-setup__titulo')))->toBe('Deja lista tu ferretería');
});

it('se cierra con un botón de verdad, con texto, y se puede pedir sin botón', function () {
    $raiz = guiaDePasos();
    $boton = $raiz->querySelector('button.hf-setup__cerrar');

    expect($boton !== null)->toBeTrue('No hay botón de cerrar.');
    expect($boton->getAttribute('type'))->toBe('button');
    expect(kitTexto($boton))->toBe('Ocultar guía');
    expect($boton->hasAttribute('x-on:click') || $boton->hasAttribute('@click'))->toBeTrue('El botón no cierra nada.');
    expect($boton->closest('.hf-setup__panel') !== null)->toBeTrue();

    expect($raiz->hasAttribute('x-data'))->toBeTrue();
    expect($raiz->querySelector('.hf-setup__panel')?->hasAttribute('x-show'))->toBeTrue();

    expect(guiaDePasos(null, ':dismissible="false"')->querySelector('button'))->toBeNull();
    expect(kitTexto(guiaDePasos(null, 'dismiss-label="No mostrar más"')->querySelector('button.hf-setup__cerrar')))->toBe('No mostrar más');
});

it('el aviso de cierre existe vacío desde el inicio, fuera del panel que se oculta', function () {
    $raiz = guiaDePasos();
    $aviso = $raiz->querySelector('.hf-setup__aviso');

    expect($aviso !== null)->toBeTrue('Falta el aviso.');
    expect($aviso->getAttribute('role'))->toBe('status');
    expect($aviso->getAttribute('tabindex'))->toBe('-1');
    expect($aviso->getAttribute('x-ref'))->toBe('aviso');
    expect(kitTexto($aviso))->toBe('');
    expect($aviso->closest('.hf-setup__panel'))->toBeNull();

    expect(str_contains(kitRegla(kitEstilo('setup-checklist'), '.hf-sr'), 'clip-path'))->toBeTrue('La clase .hf-sr no viaja con el componente.');
});

it('al cerrar avisa al anfitrión con un evento, deja el aviso a la vista y le da el foco', function () {
    [$cerrada, $eventos, $focos, $escrito, $deInmediato] = ejecutaLaGuia(
        'const antes = s.cerrada;
         s.cerrar();
         const deInmediato = escrito.length;
         avanzar(500);
         return [[antes, s.cerrada], eventos, focos, escrito, deInmediato];'
    );

    expect($cerrada)->toBe([false, true]);
    expect($eventos)->toBe(['hf-setup-dismiss']);
    expect($focos)->toBe(['aviso']);
    expect($escrito)->toBe(['Guía de primeros pasos oculta.']);
    expect($deInmediato)->toBe(0, 'El aviso se escribió sin dejar un tick: un lector de pantalla no lo anuncia.');

    // Dos llamadas, un solo evento: el anfitrión no guarda dos veces.
    expect(ejecutaLaGuia('s.cerrar(); s.cerrar(); avanzar(500); return [eventos.length, focos.length, escrito.length];'))->toBe([1, 1, 1]);
});

it('el foco va al id que pide el anfitrión si existe, y si no, al aviso', function () {
    $codigo = 's.cerrar(); avanzar(500); return focos;';

    expect(ejecutaLaGuia($codigo, 'focus-after="hf-contenido"', ['hf-contenido']))->toBe(['hf-contenido']);
    expect(ejecutaLaGuia($codigo, 'focus-after="no-existe"', ['hf-contenido']))->toBe(['aviso']);
});

it('los textos del anfitrión viajan en data-* y nunca dentro de una expresión de Alpine', function () {
    $atributos = 'dismissed-message="Listo, no la ver\'as m\'as"';
    $raiz = guiaDePasos(null, $atributos);
    $elementos = [$raiz, ...iterator_to_array($raiz->querySelectorAll('*'))];

    foreach ($elementos as $elemento) {
        foreach ($elemento->attributes as $atributo) {
            if (preg_match('/^(x-|@|:)/', $atributo->name)) {
                expect(str_contains($atributo->value, "ver'as"))->toBeFalse("El texto del anfitrión entró en «{$atributo->name}».");
            }
        }
    }

    expect(ejecutaLaGuia('s.cerrar(); avanzar(500); return escrito;', $atributos))->toBe(["Listo, no la ver'as m'as"]);
});

it('el kit no guarda nada ni llama al servidor', function () {
    $fuente = kitFuente('setup-checklist');

    foreach (['localStorage', 'sessionStorage', 'indexedDB', 'document.cookie', 'fetch(', 'XMLHttpRequest', 'sendBeacon', '$wire', 'wire:click', 'wire:ignore', 'setInterval', 'querySelector', 'x-html', 'innerHTML', 'wire:show', 'wire:sort', '@island', 'transition', 'uniqid'] as $prohibido) {
        expect(str_contains($fuente, $prohibido))->toBeFalse("La guía usa «{$prohibido}».");
    }

    expect(str_contains($fuente, 'hf-setup-dismiss'))->toBeTrue();
    expect(str_contains($fuente, 'getElementById'))->toBeTrue();
});

it('sin pasos no rinde nada, y un dato mal formado no revienta', function () {
    expect(trim(kitHtmlSinEstilo('<x-hefesto::setup-checklist :steps="[]" />')))->toBe('');
    expect(trim(kitHtmlSinEstilo('<x-hefesto::setup-checklist steps="Ejemplo de steps" />')))->toBe('');
    expect(trim(kitHtmlSinEstilo('<x-hefesto::setup-checklist :steps="$pasos" />', ['pasos' => [null, 42, ['done' => true]]])))->toBe('');

    $raiz = guiaDePasos([null, 42, ['done' => true], ['label' => '<i>Uno</i>', 'href' => '/a?x=1&y=2', 'hint' => '<b>ya</b>'], '']);
    $pasos = iterator_to_array($raiz->querySelectorAll('ol.hf-setup__lista > li'));

    expect(count($pasos))->toBe(1);
    expect($raiz->querySelector('i, b'))->toBeNull();
    expect(kitTexto($pasos[0]->querySelector('a')))->toBe('<i>Uno</i>');
    expect($pasos[0]->querySelector('a')?->getAttribute('href'))->toBe('/a?x=1&y=2');
    expect($raiz->querySelector('[role="progressbar"]')?->getAttribute('aria-label'))->toBe('0 de 1 listos');
});

it('conserva id, class y los x-on del anfitrión en la raíz', function () {
    $raiz = guiaDePasos(null, 'id="guia" class="mia" x-on:hf-setup-dismiss="avisar()"');

    expect($raiz->getAttribute('id'))->toBe('guia');
    expect(str_contains((string) $raiz->getAttribute('class'), 'mia') && str_contains((string) $raiz->getAttribute('class'), 'hf-setup'))->toBeTrue();
    expect($raiz->getAttribute('x-on:hf-setup-dismiss'))->toBe('avisar()');
});

it('lo que se toca mide 44 px, el foco se ve con outline y el hover solo existe donde hay mouse', function () {
    $estilo = kitEstilo('setup-checklist');

    foreach (['.hf-setup__cerrar', '.hf-setup__enlace'] as $selector) {
        expect((bool) preg_match('/min-height:\s*44px/', kitRegla($estilo, $selector)))->toBeTrue("`{$selector}` no llega a 44 px de alto.");
    }

    foreach (['.hf-setup__cerrar:focus-visible', '.hf-setup__enlace:focus-visible', '.hf-setup__aviso:focus-visible'] as $selector) {
        expect(str_contains(kitRegla($estilo, $selector), 'outline: 3px solid var(--hf-focus, var(--hf-accent, #767676))'))
            ->toBeTrue("`{$selector}` no declara el outline del sistema.");
    }

    expect(str_contains(kitFueraDeHover($estilo), ':hover'))->toBeFalse('Hay un :hover fuera de @media (hover: hover).');
    expect((bool) preg_match('/text-decoration:\s*underline/', kitRegla($estilo, '.hf-setup__enlace')))->toBeTrue('El enlace solo se distingue por color.');
    expect(kitRegla($estilo, '.hf-setup__aviso:empty') !== '')->toBeTrue('El aviso vacío ocupa alto.');
});

it('no escribe colores literales, y todo texto y dibujo se lee sobre el panel, en las cuatro paletas', function () {
    $fuente = str_replace('#767676', '', kitFuente('setup-checklist'));

    expect((bool) preg_match('/#[0-9a-fA-F]{3,8}\b/', $fuente))->toBeFalse('La guía escribe un color literal (DESIGN §1).');
    expect((bool) preg_match('/\b(rgba?|hsla?|oklch)\(/', $fuente))->toBeFalse('La guía escribe una función de color.');

    $estilo = kitEstilo('setup-checklist');
    $fondo = kitTokenDe(kitRegla($estilo, '.hf-setup__panel'), 'background(?:-color)?');

    expect($fondo !== null)->toBeTrue('La regla `.hf-setup__panel` no declara su fondo por token.');

    $tokens = kitTokensDeColor('setup-checklist');
    expect(count($tokens))->toBeGreaterThanOrEqual(3);

    foreach ($tokens as $token) {
        [$ratio, $paleta] = kitPeorContraste($token, $fondo);
        expect($ratio >= 4.5)->toBeTrue("--hf-{$token} sobre --hf-{$fondo} mide ".round($ratio, 2).":1 en {$paleta}.");
    }

    // El aro del paso pendiente es su único límite: 3:1 (1.4.11).
    $aro = kitTokenDe(kitRegla($estilo, '.hf-setup__marca'), 'border(?:-color)?');
    expect($aro !== null)->toBeTrue('La regla `.hf-setup__marca` no declara su borde por token.');

    [$ratio, $paleta] = kitPeorContraste($aro, $fondo);
    expect($ratio >= 3.0)->toBeTrue('El aro del paso pendiente mide '.round($ratio, 2).":1 en {$paleta}.");
});
```

**Entrada de `tests/Helpers/PropsObligatorias.php`:**

```php
        // La guía no inventa pasos: sin ellos no rinde nada.
        'setup-checklist' => ':steps="[[\'label\' => \'Crea tu empresa\', \'done\' => true], [\'label\' => \'Emite tu primer documento\']]"',
```

**Entrada de `workbench/ejemplos.php`:**

```php
    'setup-checklist' => '<x-hefesto::setup-checklist description="Cuatro pasos para dejar tu cuenta andando." :steps="['
        .'[\'label\' => \'Crea tu empresa\', \'done\' => true],'
        .'[\'label\' => \'Agrega tu primer cliente\', \'done\' => true, \'href\' => \'#clientes\'],'
        .'[\'label\' => \'Emite tu primer documento\', \'hint\' => \'Toma menos de un minuto.\', \'href\' => \'#documentos\'],'
        .'\'Invita a tu contador\','
        .']" />',
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-estado-y-onboarding 3 --rojo 'vendor/bin/pest tests/PrimerosPasosTest.php'`
- Verde: `bash $S/verificar.sh ui-estado-y-onboarding 3 'vendor/bin/pest tests/PrimerosPasosTest.php tests/MedidorDeUsoTest.php tests/EstadoDeGuardadoTest.php tests/TodosRendericanTest.php tests/NonceCspEnLineaTest.php tests/FocoVisibleTest.php tests/TemaFilamentTest.php tests/VitrinaNavegableTest.php tests/AnilloDeAvanceTest.php tests/ArchivosDePruebaIndependientesTest.php tests/SinRastrosDeDepuracionTest.php tests/PlantillasCompilanTest.php'`
  → todo verde.

**Criterios de aceptación:** las pruebas pasan; `progress.blade.php` no se toca; el fuente de la guía no nombra ningún
almacenamiento ni `$wire`.

**Commit:** `feat(guia): guía de primeros pasos que se puede cerrar y no guarda nada`.

## Tarea 4 — Medido en el navegador y con Livewire real; la vitrina y el README lo muestran

**Archivos:** `tests/EstadoYOnboardingNavegadorTest.php` (nuevo), `tests/navegador/estado-y-onboarding.py` (nuevo),
`tests/navegador/estado-y-onboarding-livewire.php` y `.py` (nuevos), `tests/GeneraVitrinaTest.php` (cuatro entradas al
final de `ejemplosDeVitrina()`), `README.md`, `CHANGELOG.md`, `docs/PENDIENTE.md` (la fila del carril).

Se sigue el patrón que ya existe, sin inventar otro: banco estático en `build/` con cuatro páginas (dos hojas × dos
temas) como `tests/RotuloDelAtajoTest.php:389-470` + `tests/navegador/rotulo-del-atajo.py`, y banco con Livewire real
servido por `php -S` como `tests/navegador/carga-anunciada-livewire.{php,py}` + `tests/CargaAnunciadaTest.php:568-600`
(el `.py` levanta el servidor, lo mide y lo apaga). Alpine sale de `fuenteDeAlpine()`
(`tests/Helpers/FuentesEnDisco.php:53`), nunca de un CDN. Cada contexto y cada navegador se cierran en un `finally`;
un `TimeoutError` de Playwright es un fallo (código distinto de 0); `servir()` espera al proceso tras `terminate()`.
Si algo no funciona en el banco, el constructor escribe `bloqueo.md` con lo medido; no improvisa otra técnica.

### Test (escribirlo primero, tal cual, en `tests/EstadoYOnboardingNavegadorTest.php`)

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * EL INDICADOR, EL MEDIDOR, EL BANNER Y LA GUÍA, MEDIDOS EN EL NAVEGADOR.
 *
 * Las otras tres pruebas del carril leen HTML y CSS como texto y ejecutan el
 * `x-data` bajo node. Lo que importa de verdad —que un corte de red real cambie el
 * texto, que el anuncio no se repita, que «Guardado» aparezca DESPUÉS de la
 * respuesta del servidor y nunca antes, que al cerrar la guía el foco no se pierda,
 * que nada quede guardado en el navegador— solo se mide con Alpine corriendo y con
 * Livewire real. Dos bancos, el mismo patrón de `RotuloDelAtajoTest` y
 * `CargaAnunciadaTest`:
 *
 *   · estático, en `build/estado-y-onboarding/` (ignorado por git): cuatro páginas,
 *     dos hojas × dos temas (DESIGN §7), recorridas por
 *     `tests/navegador/estado-y-onboarding.py`;
 *   · con el Livewire del vendor servido por `php -S`:
 *     `tests/navegador/estado-y-onboarding-livewire.{php,py}`.
 *
 * Se SALTAN —no se fingen— sin `.venv-a11y`, sin Alpine en disco o sin Livewire.
 */

/** El Python del entorno de la reja (`npm run a11y:instalar`), o null si no está. */
function pythonDelBancoDeEstado(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

it('genera el banco de navegador en build/estado-y-onboarding/', function () {
    $dir = __DIR__.'/../build/estado-y-onboarding';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $alpine = fuenteDeAlpine();

    // Relojes cortos para medir en tiempo real: la red se asienta en 300 ms, los
    // anuncios corteses se separan 1200 ms y «Guardando» caduca a los 1500 ms.
    $relojes = 'settle="300" announce-gap="1200" stale-after="1500"';

    $pasos = "[['label' => 'Crea tu empresa', 'done' => true],"
        ." ['label' => 'Agrega tu primer cliente', 'done' => true, 'href' => '#clientes'],"
        ." ['label' => 'Emite tu primer documento', 'hint' => 'Toma menos de un minuto.', 'href' => '#documentos'],"
        ." 'Invita a tu contador']";

    $barra = Blade::render(
        '<x-hefesto::topbar id="barra" system="Ventas" subtitle="Ferretería El Roble" :status="null" :franja="false">'
        .'<x-hefesto::sync-status id="sync" '.$relojes.' />'
        .'<button type="button" id="vecino">Ayuda</button>'
        .'</x-hefesto::topbar>'
    );

    $piezas = Blade::render(
        '<h1>Banco de estado y primeros pasos</h1>'
        .'<p><x-hefesto::sync-status id="sync-pie" channel="pie" detailed '.$relojes.' /></p>'
        .'<div class="banco-grid">'
        .'<x-hefesto::usage-meter id="m-normal" :used="20" :limit="100" unit="documentos" label="Documentos de este mes" />'
        .'<x-hefesto::usage-meter id="m-aviso" :used="80" :limit="100" unit="documentos" label="Documentos de este mes" />'
        .'<x-hefesto::usage-meter id="m-limite" :used="100" :limit="100" unit="documentos" label="Documentos de este mes" />'
        .'<x-hefesto::usage-meter id="m-pasado" :used="120" :limit="100" unit="documentos" label="Documentos de este mes" />'
        .'<x-hefesto::usage-meter id="m-libre" :used="80" unit="documentos" label="Documentos de este mes" />'
        .'</div>'
        .'<x-hefesto::plan-banner id="plan-aviso" plan="Plan Inicial" :used="80" :limit="100" unit="documentos"'
        .' label="Documentos de este mes" action-href="#planes">Tu plan se renueva el 1 de diciembre.</x-hefesto::plan-banner>'
        .'<x-hefesto::plan-banner id="plan-limite" plan="Plan Inicial" :used="100" :limit="100" unit="documentos"'
        .' label="Documentos de este mes" action-href="#planes" action-label="Subir de plan" />'
        .'<x-hefesto::setup-checklist id="guia" description="Cuatro pasos para dejar tu cuenta andando." :steps="'.$pasos.'" />'
        .'<button type="button" id="despues">Siguiente control</button>'
        .'<p>Guías cerradas: <output id="escucha" x-data="{ n: 0 }" x-on:hf-setup-dismiss.window="n++" x-text="n">0</output></p>'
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

        // El armazón no aporta ni un color: fondo y texto salen de los tokens.
        $armazon = 'body{margin:0;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}'
            .'main{padding:24px;display:grid;gap:20px;max-width:960px}h1{font-size:20px;margin:0}'
            .'.banco-grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fill,minmax(260px,1fr))}';

        $cuerpo = $panel
            ? '<body class="fi-body">'.$barra.'<div class="fi-main-ctn"><main class="fi-main" id="hf-contenido" tabindex="-1">'
                .'<section class="fi-section">'.$piezas.'</section></main></div>'
            : '<body>'.$barra.'<main id="hf-contenido" tabindex="-1">'.$piezas.'</main>';

        $pagina = '<!doctype html><html lang="es" data-hf-theme="'.$tema.'"'.($oscuro ? ' class="dark"' : '').' data-vitrina-hoja="'.$hoja.'">'
            .'<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">'
            .'<title>Banco de estado y primeros pasos — '.$nombre.'</title>'
            .'<style>'.$css.'</style><style>'.$armazon.'</style></head>'
            .$cuerpo
            .($alpine !== null ? '<script>'.$alpine.'</script>' : '<!-- SIN ALPINE -->')
            .'</body></html>';

        file_put_contents($dir.'/'.$nombre.'.html', $pagina);
    }

    foreach (array_keys($paginas) as $nombre) {
        expect(is_file($dir.'/'.$nombre.'.html'))->toBeTrue('No se escribió el banco '.$nombre.'.');
    }

    expect($alpine !== null)->toBeTrue(
        'No hay copia de Alpine en disco (`npm ci` o `scripts/.cache`): el banco se escribió sin hidratar y no sirve para medir.'
    );
});

it('en Chromium y Firefox: la red, el guardado, el medidor, el banner y la guía, en las cuatro páginas', function () {
    $python = pythonDelBancoDeEstado();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay navegador: la verificación se salta, no se da por hecha.');
    }

    if (fuenteDeAlpine() === null) {
        $this->markTestSkipped('Sin Alpine en disco (npm ci) el banco sale sin hidratar y no hay nada que medir: se salta, no se da por hecha.');
    }

    $capturas = __DIR__.'/../build/estado-y-onboarding/capturas';
    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/estado-y-onboarding.py').' '
        .escapeshellarg(__DIR__.'/../build/estado-y-onboarding').' '
        .'--navegadores chromium,firefox --capturas '.escapeshellarg($capturas).' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "La verificación en navegador falló:\n".$salida);

    // Cuatro páginas × dos navegadores: un script que no mide nada también sale con 0.
    foreach ([
        'red: parpadeo=0 caida=1 vuelta=1',
        'guardado: sin-confirmar=stale confirmado=saved error=asertivo',
        'barra: vecino-dx=0 desborde-390=0',
        'medidor: role=meter relleno-ok contraste-ok',
        'banner: boton-visible-390 foco-ok',
        'guia: cerrada foco=aviso evento=1 siguiente=despues',
        'guia: almacenamiento=0 peticiones=0 recarga=vuelve',
        'movimiento: reduce=none normal=gira',
    ] as $marca) {
        expect(substr_count($salida, $marca))->toBe(8, "Falta la medición «{$marca}» en alguna página o navegador:\n".$salida);
    }

    // El corte de red REAL (no el evento sintético) y los colores forzados se miden en Chromium.
    expect(substr_count($salida, 'red-real: offline=ok online=ok'))->toBe(4, "Falta el corte de red real:\n".$salida);
    expect(substr_count($salida, 'forzados: relleno-visible'))->toBe(4, "Falta la medición en colores forzados:\n".$salida);

    foreach (['claro', 'oscuro', 'panel-claro', 'panel-oscuro'] as $nombre) {
        foreach (['1440', '390'] as $ancho) {
            expect(is_file($capturas.'/estado-'.$nombre.'-'.$ancho.'.png'))->toBeTrue("Falta la captura {$nombre}/{$ancho}.");
        }
    }
});

it('con Livewire real: «Guardado» llega después de la respuesta del servidor, y una respuesta sin confirmación no lo marca', function () {
    $python = pythonDelBancoDeEstado();

    if ($python === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) no hay Chromium: el banco con Livewire real se salta, no se da por hecho.');
    }

    if (! class_exists(Livewire\Livewire::class)) {
        $this->markTestSkipped('Sin livewire/livewire en vendor (llega con filament/filament, dependencia de desarrollo) no hay banco con Livewire real.');
    }

    $lineas = [];
    $codigo = 0;

    // El mismo php que corre la suite levanta el servidor.
    exec(
        'PHP_BINARY='.escapeshellarg(PHP_BINARY).' '
        .escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/estado-y-onboarding-livewire.py').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "El banco con Livewire real falló:\n".$salida);

    foreach ([
        'livewire: guardado tras la respuesta (servidor=1)',
        'livewire: respuesta sin confirmar=stale',
        'livewire: red cortada=stale',
        'livewire: error del servidor=asertivo',
        'livewire: el morph conserva el estado',
        'livewire: la guía se actualiza con el morph',
        'livewire: guía cerrada sobrevive al morph',
        'livewire: el anfitrión guardó (ocultar=1) foco=aviso',
        'livewire: guía retirada foco=hf-contenido',
    ] as $marca) {
        expect(str_contains($salida, $marca))->toBeTrue("Falta la medición «{$marca}»:\n".$salida);
    }
});
```

### Qué mide `tests/navegador/estado-y-onboarding.py`

Argumentos: `[directorio del banco] [--navegadores chromium,firefox] [--capturas DIR]`. Devuelve 0 si todo pasa, 1 con
la lista de fallos, 2 si falta el banco. Recorre las cuatro páginas en cada navegador, a 1440 y a 390 px. Cada
medición imprime **una línea por página y navegador** con la marca exacta que cuenta la prueba de arriba. Antes de
tocar nada instala un `MutationObserver` que anota, con su instante, cada texto no vacío que entra en cada región
viva de `#sync`.

1. **`red: parpadeo=0 caida=1 vuelta=1`** — con eventos sintéticos (`window.dispatchEvent(new Event('offline'))`), que
   son los mismos que escucha Livewire:
   - al cargar, `#sync` tiene `data-vista="idle"`, texto vacío, y sus dos regiones vivas están en el árbol de
     accesibilidad, vacías, midiendo ≤ 1 px (ni `display:none` ni `visibility:hidden`);
   - `offline` y `online` separados por 150 ms: el texto visible llegó a decir «Sin conexión», y a los 900 ms no hay
     ninguna escritura en las regiones;
   - `offline` sostenido: una escritura cortés que contiene «Sin conexión» y «no se guarda», no antes de 300 ms;
     después `online`: una escritura «Volvió la conexión», separada al menos 1200 ms de la anterior. Dos en total;
   - en línea, el texto visible vuelve a estar vacío: el indicador no dice «Conectado».
2. **`guardado: sin-confirmar=stale confirmado=saved error=asertivo`** — con eventos `hf-sync` en `window`:
   - `saving`: texto «Guardando…», el dibujo de carga visible, ninguna escritura en las regiones. Sin más eventos, a
     los ~1500 ms `data-vista` es `stale` y el texto «Sin confirmar». En ningún momento pasó por `saved`;
   - `saved` con `at`: texto «Guardado», el `<time>` visible con `datetime` igual al enviado y texto `HH:MM`, y una
     escritura cortés «Guardado»;
   - `error` con `message: '<img src=x onerror="window.__xss=1">'`: el texto visible es ese literal, no se creó ningún
     `<img>` dentro de `#sync`, `window.__xss` no existe, y la escritura fue en la región asertiva;
   - `dirty` después de `saved`: «Cambios sin guardar»;
   - un `saved` con `channel: 'pie'` cambia `#sync-pie` y no `#sync`; con `#sync-pie` sin conexión se ve la frase
     «Lo que cambies no se guarda hasta que vuelva la conexión.».
3. **`barra: vecino-dx=0 desborde-390=0`** — el rectángulo de `#vecino` es idéntico antes y después de que `#sync`
   pase de vacío a «No se pudo guardar» (el indicador crece hacia el espacio libre, no empuja a sus vecinos); la
   altura de `#barra` no cambia; a 390 px, con el texto más largo, `document.documentElement.scrollWidth` no supera
   al ancho de la ventana. Contraste computado del texto de cada estado ≥ 4,5:1 y de cada dibujo ≥ 3:1 contra el
   fondo efectivo.
4. **`medidor: role=meter relleno-ok contraste-ok`** — el árbol de accesibilidad expone cada medidor con rol `meter`,
   su nombre y su `aria-valuetext`; el ancho del relleno sobre el de la pista coincide con el porcentaje (±1 px) y en
   `#m-pasado` no la desborda; relleno contra pista ≥ 3:1 y borde de la pista contra el fondo efectivo ≥ 3:1, con
   colores computados; todos los textos ≥ 4,5:1; `#m-libre` no tiene ningún `role="meter"`.
5. **`forzados: relleno-visible`** (solo Chromium, contexto con `forced_colors="active"`) — el color de fondo
   computado del relleno de `#m-aviso` es distinto del de su pista.
6. **`banner: boton-visible-390 foco-ok`** — a 390 px el botón de `#plan-aviso` queda entero dentro de la ventana y el
   banner no desborda; con Tab el botón muestra `outline` de 3 px con ≥ 3:1 contra el fondo; el botón mide ≥ 24×24 px
   (los 44 px son del carril `ui-tacto-y-movil`); título y dibujo de cada tramo ≥ 4,5:1.
7. **`guia: cerrada foco=aviso evento=1 siguiente=despues`** — con el foco puesto de forma explícita en el primer
   enlace de `#guia` (lección 10: no se tabula desde fuera del documento): Tab recorre los enlaces y llega a «Ocultar
   guía»; cada parada muestra `outline` de 3 px con ≥ 3:1; los enlaces y el botón miden ≥ 44 px de alto. Enter sobre
   «Ocultar guía»: el panel computa `display: none`, `#escucha` dice `1`, el aviso es visible con «Guía de primeros
   pasos oculta.», `document.activeElement` es el aviso, y el siguiente Tab cae en `#despues`.
8. **`guia: almacenamiento=0 peticiones=0 recarga=vuelve`** — después de todo lo anterior `localStorage` y
   `sessionStorage` están vacíos, `document.cookie` es `''`, la página no hizo ninguna petición de red (se cuentan con
   `page.on("request")`, sin contar el propio documento), y al recargar la guía vuelve a estar a la vista.
9. **`movimiento: reduce=none normal=gira`** — con `reduced_motion="reduce"` el dibujo de «Guardando…» computa
   `animation-name: none`; sin la preferencia sí anima (si no, la comprobación sería vacía).
10. **`red-real: offline=ok online=ok`** (solo Chromium) — `context.set_offline(True)`: `data-vista` pasa a `offline`
    en menos de 2 s; `context.set_offline(False)`: vuelve. Si Chromium sin ventana no dispara los eventos con
    `set_offline`, se escribe `bloqueo.md`: no se cambia por otra técnica ni se borra la medición.
11. Sin errores de consola en ninguna página. Capturas `estado-{página}-{1440|390}.png` en `--capturas`, con el
    indicador sin conexión, los medidores, el banner y la guía abierta.

### Qué mide el banco con Livewire real

`estado-y-onboarding-livewire.php` (misma armazón que `carga-anunciada-livewire.php:157-210`) registra tres componentes:

- **`BancoFicha`**: contador `guardados`; acciones `guardar()` (espera 400 ms, suma 1 y despacha
  `hf-sync` con `state: 'saved'` y `at`), `silencio()` (espera 300 ms y **no** despacha nada: una respuesta correcta que
  no confirma ningún guardado), `fallar()` (espera 200 ms y despacha `state: 'error'` con `message: 'El folio ya
  existe'`) y `refrescar()` (solo repinta). Su vista trae `<x-hefesto::sync-status id="sync" stale-after="1500" />`
  **dentro** del componente Livewire y botones `<button>` planos (no `<x-hefesto::button>`, que cambia en el PR #12)
  con `wire:click` y `x-on:click="$dispatch('hf-sync', { state: 'saving' })"`.
- **`BancoGuia`**: `pasos` y un contador `ocultar`; `completar()` marca hecho el siguiente paso; `ocultar()` suma 1 y
  llama a `$this->skipRender()`. Vista: `<x-hefesto::setup-checklist id="guia" :steps="$pasos"
  x-on:hf-setup-dismiss="$wire.ocultar()" />`.
- **`BancoGuiaRetirada`**: `oculta`; `ocultar()` la pone en `true` y repinta **sin** la guía. Vista con
  `focus-after="hf-contenido"`.

`estado-y-onboarding-livewire.py` (Chromium) anota con `performance.now()` cada cambio de `data-vista` de `#sync` y el
instante de cada respuesta de la ruta de actualización de Livewire, e imprime estas marcas:

1. `livewire: guardado tras la respuesta (servidor=1)` — clic en «Guardar»: de inmediato «Guardando…»; `saved` aparece
   en un instante igual o posterior al de la respuesta, nunca antes; el contador del servidor queda en 1.
2. `livewire: respuesta sin confirmar=stale` — clic en «Silencio»: la respuesta llega bien y el indicador **sigue** en
   `saving`; a los 1500 ms pasa a `stale`. Nunca `saved`.
3. `livewire: red cortada=stale` — con `page.route` abortando la ruta de actualización de Livewire, clic en «Guardar»:
   `saving` y después `stale`. Nunca `saved`. (Los errores de consola de este paso no cuentan.)
4. `livewire: error del servidor=asertivo` — clic en «Fallar»: «El folio ya existe» a la vista y en la región asertiva.
5. `livewire: el morph conserva el estado` — tras un guardado, clic en «Refrescar»: el indicador sigue en «Guardado»
   con la misma hora (`wire:ignore` hace su trabajo).
6. `livewire: la guía se actualiza con el morph` — clic en «Completar»: el paso siguiente pasa a `data-done="true"` y
   el avance a «3 de 4 listos».
7. `livewire: guía cerrada sobrevive al morph` — en una segunda instancia de `BancoGuia` cuyo `ocultar()` no existe en
   la vista (sin el `x-on`), «Ocultar guía» y después «Completar»: el panel sigue oculto y el aviso sigue a la vista.
8. `livewire: el anfitrión guardó (ocultar=1) foco=aviso` — «Ocultar guía» en `BancoGuia`: el contador del servidor
   queda en 1 y `document.activeElement` es el aviso.
9. `livewire: guía retirada foco=hf-contenido` — «Ocultar guía» en `BancoGuiaRetirada`: la guía ya no está en el DOM y
   `document.activeElement` es `#hf-contenido`, no el `<body>`.

Si la 7 falla (el morph de Livewire 4 vuelve a mostrar el panel), el constructor escribe `bloqueo.md` con lo medido.

### Vitrina, README, CHANGELOG

**`tests/GeneraVitrinaTest.php`**, al final de `ejemplosDeVitrina()`, después de `'brand-logo'` (`:275`). Van al final
para no correr el reparto par/impar de la rejilla:

```php
        // Carril ui-estado-y-onboarding. El indicador sin conexión no lo puede pintar el
        // servidor: se provoca por su canal, para no apagar a los otros de la página.
        'sync-status' => '<x-hefesto::sync-status state="saved" saved-at="2026-11-30T14:32:00-03:00" /> '
            .'<x-hefesto::sync-status state="dirty" /> <x-hefesto::sync-status state="saving" :stale-after="0" /> '
            .'<x-hefesto::sync-status state="error" /> '
            .'<div x-data x-init="$nextTick(() => window.dispatchEvent(new CustomEvent(\'hf-sync\', { detail: { channel: \'vitrina-sin-red\', online: false } })))">'
            .'<x-hefesto::sync-status channel="vitrina-sin-red" detailed /></div>',
        'usage-meter' => '<x-hefesto::usage-meter :used="20" :limit="100" unit="documentos" label="Documentos de este mes" />'
            .'<x-hefesto::usage-meter :used="80" :limit="100" unit="documentos" label="Correos de este mes" />'
            .'<x-hefesto::usage-meter :used="120" :limit="100" unit="documentos" label="Usuarios" />'
            .'<x-hefesto::usage-meter :used="80" unit="documentos" label="Clientes" />',
        'plan-banner' => '<x-hefesto::plan-banner plan="Plan Inicial" :used="20" :limit="100" unit="documentos" label="Documentos de este mes" />'
            .'<x-hefesto::plan-banner plan="Plan Inicial" :used="80" :limit="100" unit="documentos" label="Correos de este mes" action-href="#planes">Tu plan se renueva el 1 de diciembre.</x-hefesto::plan-banner>'
            .'<x-hefesto::plan-banner plan="Plan Inicial" :used="100" :limit="100" unit="documentos" label="Usuarios" action-href="#planes" action-label="Subir de plan" />',
        'setup-checklist' => '<x-hefesto::setup-checklist description="Cuatro pasos para dejar tu cuenta andando." :steps="['
            .'[\'label\' => \'Crea tu empresa\', \'done\' => true],'
            .'[\'label\' => \'Agrega tu primer cliente\', \'done\' => true, \'href\' => \'#clientes\'],'
            .'[\'label\' => \'Emite tu primer documento\', \'hint\' => \'Toma menos de un minuto.\', \'href\' => \'#documentos\'],'
            .'\'Invita a tu contador\','
            .']" />',
```

Los rótulos de los medidores son distintos entre sí a propósito: dos medidores con el mismo nombre en la misma página
no se distinguen en un lector de pantalla.

**`README.md`:**

- `:22`: «Componentes» pasa al número real (`ls resources/views/components/*.blade.php | wc -l`).
- `:177`, fila de `topbar`: `status` (online/degraded/offline, o `null` para no pintar la insignia), `statusLabel`.
  En la fila de `dashboard-shell`, `statusLabel`.
- Tabla «Interactivos (requieren Alpine 3)» (`:191`): filas de `sync-status` y `setup-checklist`, con sus props y,
  en una frase cada una, lo que **no** hacen: el indicador no mira la red de Livewire ni afirma «Conectado»; la guía
  no guarda nada.
- Tabla de `:221`, junto a `progress` (`:246`): filas de `usage-meter` y `plan-banner`.
- Una sección corta «Guardado, conexión y primeros pasos» con los dos ejemplos de «Uso que se documenta» de las
  Tareas 1 y 3, y estas cuatro advertencias, tal cual:
  1. «Guardado» solo aparece si el servidor despacha `hf-sync` con `state: 'saved'`. Se despacha **después** de
     guardar. Si la validación falla, se despacha `state: 'error'`; si no se despacha nada, a los 20 s el indicador
     dice «Sin confirmar».
  2. Junto al indicador, la barra va con `:status="null"`: la insignia es el estado del sistema que declara el
     servidor y no sabe nada de la conexión del navegador.
  3. El medidor y el banner reciben cantidades. No calculan precios ni cobran: el botón lleva a la URL que les pases.
  4. La guía avisa con `hf-setup-dismiss` y no guarda nada: si el sistema no lo guarda, vuelve al recargar.
- No se tocan las filas repetidas (H-13): son del carril `ui-api-y-docs-coherentes`.

**`CHANGELOG.md`**, bajo «[Sin publicar]» (`:6`):

- «Agregado»: los cuatro componentes, una línea cada uno con el porqué.
- «Cambiado»: `topbar` y `dashboard-shell` dicen «Con demoras» y «Fuera de servicio» donde decían «Degradado» y
  «Caído»; quien quiera el texto anterior lo pasa por `status-label`. `status` nulo ya no pinta una insignia vacía.
- Una línea final: no cambió ninguna hoja ni ningún token, así que no hay nada que republicar.

**`docs/PENDIENTE.md:23`:** la fila del carril pasa a decir qué corrige de verdad («Indicador de guardado y conexión,
medidor de plan y guía de primeros pasos») y su estado («Construido en `feature/claude-ui-estado-y-onboarding`, sin
publicar»).

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-estado-y-onboarding 4 --rojo 'vendor/bin/pest tests/EstadoYOnboardingNavegadorTest.php'`
- Verde: `bash $S/verificar.sh ui-estado-y-onboarding 4 'vendor/bin/pest tests/EstadoYOnboardingNavegadorTest.php tests/GeneraVitrinaTest.php tests/VitrinaNavegableTest.php tests/SinSaltasSinMotivoTest.php'`
  → verde y **sin pruebas saltadas en `EstadoYOnboardingNavegadorTest`**.
- `bash $S/verificar.sh ui-estado-y-onboarding 4 'npm run a11y:vitrina'` → sin infracciones nuevas.

**Verificación final (todo por `verificar.sh ui-estado-y-onboarding final`, lo pesado con `~/bin/carga-segura <nombre> --`):**

- `~/bin/carga-segura ui-estado-pest -- bash $S/verificar.sh ui-estado-y-onboarding final 'vendor/bin/pest --compact'`
  → 0 fallos. Si el único fallo es «salto, recorrido, foco bajo la cabecera» de `PlantillaDePantallaTest` (Firefox,
  previo en `develop` según el plan del botón), se repite con
  `--exclude-filter='salto, recorrido, foco bajo la cabecera'` y se deja escrito en el informe que ese test quedó
  fuera y por qué. Cualquier otro fallo se arregla.
- `bash $S/verificar.sh ui-estado-y-onboarding final './vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh ui-estado-y-onboarding final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh ui-estado-y-onboarding final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh ui-estado-y-onboarding final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Criterios de aceptación:** los dos bancos pasan; las capturas existen; ningún proceso de navegador ni `php -S` queda
vivo al terminar; la reja no suma infracciones; el README, el CHANGELOG y `PENDIENTE.md` dicen lo que el código hace.

**Commit:** `test(estado): mide en navegador y con Livewire real el indicador, el medidor y la guía`.

## Fuera de alcance

- **Guardar por el anfitrión.** El kit no guarda cambios, no reintenta, no encola nada para cuando vuelva la conexión
  y no persiste el cierre de la guía. Tampoco escucha las peticiones de Livewire.
- **Precios, planes y cobro.** El banner no conoce montos ni decide a dónde lleva su botón.
- **El botón** (`button.blade.php`, props `disabled`, `loading`, `loading-target`): va en el PR #12. Este carril no lo
  toca; el banner usa solo `href` y `size`, que no cambian.
- **44 px en botones y 16 px en campos** (carril `ui-tacto-y-movil`). Acá solo se exige 44 px en los dos controles
  propios de la guía.
- **Filtrar el esquema de las URL** (`href` de los pasos, `actionHref` del banner) y el `{!! $icon !!}` de otros
  componentes: carril `ui-iconos-y-urls-seguras`.
- **Idioma de las props, filas repetidas del README, el «54 componentes» de `SKILL.md`** y `GAP-ANALYSIS`: carril
  `ui-api-y-docs-coherentes`.
- **Tiempo relativo** («Guardado hace 1 min»): necesita un reloj que se refresque y, si no lo hace, miente. Se pinta
  la hora.
- **Centro de notificaciones, deshacer y progreso de subidas:** otros carriles.
- `progress`, `ring`, `announcer`, `busy-region`, `empty-state`, `stepper`, `app-shell` y `plantilla-pantalla` no se
  editan. No se crea ningún token ni se toca ninguna hoja de `resources/css/`.
- Prueba manual con NVDA y VoiceOver del banco con Livewire real: queda para una persona.
- `.githooks/`: no se toca. Sin push, sin PR, sin merge: solo commits locales por tarea, con Conventional Commits en
  español y sin atribución a ninguna IA.

PLAN_LISTO
