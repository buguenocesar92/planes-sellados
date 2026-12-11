# El contrato de diseño

Esto es lo que un componente de `hefesto-laravel-ui` promete y lo que no puede hacer. No es una guía
de estilo: es el contrato que hace posible que varios sistemas anfitriones compartan aspecto sin
coordinarse entre ellos, y que un adoptante cambie su identidad sin tocar un solo componente.

Las convenciones de *cómo se escribe* Blade, Livewire y Filament viven en la skill
`blade-livewire-design`, que es la fuente única. Acá va solo lo que es propio de este paquete.

## 1. Los componentes no tienen colores. Tienen tokens.

Un componente se estila con `style` en línea y `var(--hf-*)`, más un bloque `<style>` dentro de
`@once` cuando necesita pseudo-clases. Nunca escribe un color literal.

La razón no es purismo. Es que el paquete se entrega a organizaciones distintas, y la identidad de cada
una se cambia redefiniendo tokens en el host. Un `#0f766e` escrito dentro de un componente es un
color que ningún adoptante puede cambiar sin editar el paquete.

**La única excepción son los invariantes de marca**, y están enumerados: los cinco
`--hf-brand-*`. Son la franja y el fondo de la barra y el pie de marca; no cambian con el tema,
y cada organización los redefine una sola vez en su hoja.

## 2. El catálogo de tokens

Son 48. Cinco de marca y cuarenta y tres de tema.

### Marca — iguales en claro y en oscuro, a propósito

`--hf-brand-primary` `#44566c` (acero) · `--hf-brand-dark` `#223b59` · `--hf-brand-accent` `#feaf84`
(brasa clara) · `--hf-brand-ember` `#dd7f4b` (brasa) · `--hf-brand-gold` `#eab02c` (oro)

Son para franjas, bandas y fondos. **No sirven como color de texto sobre superficies claras**:
brasa y oro sobre el papel del panel quedan muy por debajo del 4,5:1. `--hf-brand-accent` sí sirve
como texto sobre `--hf-brand-dark` (6,3:1), que es donde lo usa el pie de marca. Si necesitas un
color legible como texto, es un token de estado, no un token de marca.

El nombre, el logo, el enlace de vuelta y el texto del pie **no son tokens**: viven en
`config/hefesto-ui.php` (`brand.*`) y los leen `brand-bar`, `brand-footer`, `brand-logo`, `hoja`,
`auth-shell`, `topbar`, `plantilla-pantalla` y el plugin `HefestoPanel`.

### Tema — cada uno tiene valor claro y valor oscuro

| Familia | Tokens |
|---|---|
| Superficie | `--hf-bg` `--hf-surface` `--hf-surface-2` `--hf-surface-3` `--hf-panel` |
| Texto | `--hf-text` `--hf-muted` `--hf-hint` |
| Borde | `--hf-border` `--hf-border-2` |
| Acento | `--hf-accent` `--hf-accent-strong` `--hf-accent-soft` `--hf-on-accent` |
| Estado | `--hf-{ok,warn,danger,info}-{fg,bg,border}` |
| Foco | `--hf-focus` `--hf-ring` |
| Sombra | `--hf-shadow` `--hf-shadow-md` `--hf-shadow-lg` `--hf-glow` |
| Radio | `--hf-radius-sm` `--hf-radius` `--hf-radius-lg` |
| Movimiento | `--hf-dur` `--hf-dur-slow` `--hf-ease` |
| Tipografía | `--hf-font-sans` `--hf-font-mono` |
| Layout | `--hf-topbar-h` |
| Placa del logo | `--hf-logo-plate` `--hf-logo-plate-fg` |

La placa del logo (`topbar`, `auth-shell`) **sigue clara en oscuro**, a propósito: un logo con
contorno oscuro (como `--hf-brand-dark`) se pierde sobre una superficie oscura. En oscuro pasa de
blanco a un gris apagado (80 % de blanco sobre `--hf-bg`) que no encandila y conserva el contorno
sobre 3:1.

Los radios, el easing y la duración **no cambian con el tema**: heredan de `:root`. Es correcto y
deliberado.

**Los tokens no se renombran ni se borran.** Varios sistemas los consumen. Agregar es libre; quitar
o renombrar rompe a alguien en silencio, porque un `var()` que no existe no da error: se descarta
la declaración completa y el elemento queda sin color.

## 3. La jerarquía de tema

En orden de aplicación, tal como está escrita en `resources/css/hefesto-ui.css`:

1. **`:root`** define el claro. Es el punto de partida.
2. **`@media screen and (prefers-color-scheme: dark)`** aplica el oscuro al elemento raíz, salvo
   que la raíz lleve un activador explícito de claro. **El `screen and` no es decorativo**: el
   navegador informa la preferencia del sistema también al imprimir, y esta regla puntúa 0,4,0
   contra el 0,1,0 del `:root` del bloque de impresión. Sin él, cualquier funcionario con el
   sistema en oscuro imprimía un acta con 177 textos a 1,23:1 sin tocar nada. Una hoja de papel no
   tiene modo oscuro. Lo vigila `tests/ImpresionGanaAlTemaTest.php`.
3. **`[data-hf-theme="dark"]`, `[data-theme="dark"]`, `.dark`** activan el oscuro en cualquier
   elemento. Los tres existen para convivir con todo el ecosistema a la vez: Filament pone `.dark`,
   las PWA usan `data-theme`, y el paquete usa el suyo. No hay que elegir uno.
4. **`[data-hf-theme="light"]`** congela el claro, y es el único que lo congela de verdad.
   `.light` y `[data-theme="light"]` solo excluyen la regla del sistema operativo; no traen valores.

**Trampa conocida:** sobre `:root`, la regla del sistema operativo tiene más especificidad que los
activadores explícitos. Hoy no se nota porque los valores son idénticos byte a byte, pero si algún
día divergen, en la raíz ganaría el sistema operativo y no el activador. Si tocas esos bloques,
mantenlos idénticos o arregla la especificidad primero.

**Dentro de un panel Filament no pongas `data-hf-theme`.** El panel ya pone `.dark` en el `<html>`
y el tema del paquete define ahí los `--hf-*` a partir de su propia paleta.

## 4. La regla del `.dark`, que es la que más se incumple

> Toda regla que fije un color para el modo claro necesita su contraparte para el oscuro.

No es una recomendación de prolijidad. En `hefesto-ui-filament.css` las reglas llevan `!important` y
ganan sobre las de Filament, que vienen con `:where(.dark, .dark *)` y especificidad cero a
propósito. Sin la contraparte, **la variante clara se aplica también en oscuro** y el texto queda
sobre un fondo para el que no fue pensado.

Una regla cumple el contrato si su color sale de un token que tiene ambas ramas. Solo hace falta
escribir una contraparte explícita cuando el valor es un literal.

Para superficies oscuras, reutiliza lo que ya existe en vez de inventar tonos: `--hf-t-sb-txt` para
texto principal, `--hf-t-sb-mut` para atenuado, `--hf-t-brasa-br` para acento.

Hay una prueba que vigila esto (`tests/TemaFilamentTest.php`) y la reja de accesibilidad lo mide en
un navegador real. Las dos son más confiables que mirar una captura: los dos defectos que costaron
caro en este paquete —la etiqueta de KPI en 1,22:1 y la pestaña activa en 1,52:1— pasaron todas las
revisiones visuales que se les hicieron, porque «tenue» y «ausente» se parecen mucho en una imagen.

## 5. El indicador de foco es un `outline`, no una sombra

`--hf-ring` es una `box-shadow` y **se pierde dentro de Filament**: medido en un panel
real, el foco de un input se computaba `oklab(0 0 0 / 0) 0px 0px 0px 0px`, porque la cadena de
sombras de Tailwind y Filament la sobrescribe.

El indicador real es:

```css
outline: 3px solid var(--hf-focus, var(--hf-accent, #767676));
outline-offset: 2px;
```

El `#767676` es el tercer respaldo y solo aparece si la hoja de tokens no se cargó. Es el gris
canónico de doble tema: 4,54:1 sobre blanco y 4,62:1 sobre negro, por encima del 3:1 que exige
1.4.11 en cualquiera de los dos modos.

`--hf-ring` sigue valiendo como halo decorativo encima del outline. No como único indicador.

## 6. El movimiento se apaga solo

Toda transición usa `var(--hf-dur)` y `var(--hf-ease)`. `--hf-dur` pasa a `0 ms` bajo
`prefers-reduced-motion: reduce`, así que un componente que respeta el token respeta la preferencia
sin escribir una sola media query.

Un avance que recorre un trayecto (el arco de `ring` y de `chart-donut`, el relleno de `progress`,
la barra de `chart-bar`) usa `var(--hf-dur-slow)`, que vale `600 ms`. Con `--hf-dur` (`160 ms`)
el arco salta en vez de avanzar. Se declara solo en `:root` y nunca en un bloque de tema: ahí
rearmaría los `600 ms` dentro de un contenedor `.dark` o `[data-hf-theme]` anidado, donde el
bloque de movimiento reducido sobre `:root` ya no alcanza.

**Las dos hojas bajan ahora `--hf-dur` y `--hf-dur-slow` a `0 ms` con la preferencia.** Hasta
el 2026-09-15 `hefesto-ui-filament.css` bajaba solo `--hf-dur-slow`, así que **dentro de un panel
Filament la preferencia de movimiento reducido no llegaba a ningún componente del paquete**, en los
varios sistemas: medido en Chromium y Firefox, la transición de `<x-hefesto::button>` computaba
`0.16s` con `prefers-reduced-motion: reduce`. Lo vigila `tests/MovimientoReducidoEnPanelTest.php`,
que además exige que las dos hojas apaguen el mismo conjunto de tokens y que ningún bloque de tema
rearme la duración.

Aun así, el componente que anima conserva su guardia dentro de su `@once`
(`@media (prefers-reduced-motion: reduce) { .clase { transition: none !important } }`, con
`!important` cuando la transición va en `style`), y el `var()` lleva respaldo (`var(--hf-dur-slow,
600ms)`): un sistema que actualiza el paquete **sin republicar el tema** sigue con la hoja vieja, y
esa guardia es lo único que lo protege mientras tanto.

Un componente que anima con una duración fija —`transition: width .5s`— **ignora la preferencia**.
Eso es un defecto, no un detalle. Los cuatro que lo hacían (`ring`, `progress`, `chart-donut` y
`chart-bar`) ya pasaron a `--hf-dur-slow`, y `tests/AnilloDeAvanceTest.php` impide que vuelva.

Corolario del ecosistema: los números de un KPI cuentan desde cero, la tarjeta no. Lo que empieza
invisible no cuenta como pintado y el LCP se va con la animación; medido, el desvanecido costaba
536 ms contra 240 ms del desplazamiento.

## 7. Por qué los componentes repiten su CSS, y por qué no hay que «arreglarlo»

Varios componentes declaran la misma utilidad en su propio bloque `@once`: la de ocultar algo
visualmente sin sacarlo del árbol de accesibilidad. Parece duplicación que pide limpieza. **No lo
es, y moverla a `hefesto-ui.css` rompería el paquete dentro de los paneles.**

El motivo es el modelo de distribución. `HefestoPanel` inyecta en un panel Filament **solo**
`vendor/hefesto-ui/filament.css`; `hefesto-ui.css` no se carga ahí, lo compila el Vite del sistema
anfitrión para sus vistas públicas. Un componente que dependiera de una clase declarada únicamente
en `hefesto-ui.css` se vería sin esa clase dentro del panel, sin un solo error en consola.

Ese error ya ocurrió, y salió caro: los componentes leían `--hf-*`, esos tokens solo existían en
`hefesto-ui.css`, y dentro del panel renderizaban con el tamaño correcto y sin color. La barra de un
gráfico salía con `background:none` porque un degradado con una variable vacía es inválido y se
descarta. Nadie lo vio hasta que alguien escribió a mano un gráfico de barras que ya existía.

La regla, entonces: **lo que un componente necesita para verse bien viaja con el componente**, en su
`@once`. Los tokens sí van al CSS, porque el tema del panel los puentea a propósito.

## 8. Cinco trampas de Blade que ya se pisaron

Las cuatro primeras fallan **en silencio**: no lanzan excepción, no aparecen en consola, y lo que se ve es
casi lo que se esperaba.

- **El derrame de atributos solo se compila si la expresión empieza literalmente por
  `$attributes`.** `{{ $miBolsa }}` sobre una etiqueta de componente deja la etiqueta sin compilar
  y la imprime como texto en la página. No hay error: hay un `<x-hefesto::input …/>` literal en el
  HTML.
- **`@js(...)` no se compila dentro de la etiqueta de un componente**, aunque sí en HTML plano. Y un
  `@js` escrito en un comentario fuera de un bloque `@php` revienta con
  `compileJs(): Argument #1 must be of type string, null given`.
- **`:atributo="null"` sobre un componente hijo no desaparece: gana.** Pisa el valor que el hijo
  calcula por su cuenta, así que un `:aria-invalid="null"` apaga el `aria-invalid` que el hijo
  emitía por el error del servidor. Los atributos condicionales van por `->merge()`, nunca escritos
  a mano antes del derrame.
- **Una directiva escrita como TEXTO dentro de un comentario CSS se compila igual.** El comentario
  de Blade `{{-- --}}` sí protege —`compileString()` borra los comentarios ANTES de compilar
  directivas y etiquetas de componente, así que ahí puedes escribir tanto `@once` como
  `<x-hefesto::algo>` sin riesgo—, pero un `/* */` dentro de un bloque `<style>` **no es un comentario
  de Blade**: es texto que Blade compila. Un comentario CSS que dice «esto reescribiría el `@once`
  entero»
  abre un segundo bloque `@once` que nadie cierra, y el componente muere con
  `unexpected end of file, expecting endif`. Peor: el error apunta al archivo compilado, no a la
  línea del comentario. Si hay que nombrar una directiva en prosa, se escapa con `@@` o se
  reescribe («el bloque de estilos»).
- **`$attributes->merge()` reemplaza, no concatena**, salvo en `class` y `style`. Para encadenar un
  `aria-describedby` del consumidor hay que leerlo con `->get()`, unirlo a mano y sacarlo de la
  bolsa con `->except()` antes de fusionar. Sin el `except`, el valor de la bolsa gana y los ids
  que puso el componente se pierden.

## 9. La firma del sistema

Tres cosas hacen que una pantalla se reconozca como de este ecosistema y no como un panel genérico:

- **La franja de estado en el borde de la fila.** Una fila con problema es
  `<tr data-hf-row class="hf-row--danger">`, que pinta una banda vertical a la izquierda, como
  un libro mayor. No es una insignia redonda suelta.
- **Las cifras y los RUT en mono tabular**, con `.hf-num`. Una columna de montos que no alinea
  las unidades es una columna que no se puede leer de un vistazo.
- **El cinturón institucional** de siete colores en las franjas, no en el texto.

## 10. Lo que no se hace

- **No escribir un color literal** en un componente, salvo `transparent`, `currentColor` e
  `inherit`. Si necesitas un tono nuevo, se agrega como token en el paquete, no en el host.
- **No usar un nombre de variable que no existe.** Como se escribe `var(--x, respaldo)`, un nombre
  mal escrito funciona de casualidad en claro y da 1,1:1 en oscuro. Comprueba contra la lista real,
  no de memoria.
- **No usar CSS moderno sin `@supports`.** `:has()`, `color-mix()`, anchor positioning y las
  animaciones por scroll van como mejora progresiva. Hoy hay un componente cuyo único indicador de
  foco depende de `:has()` sin respaldo, y es el que está documentado como «radios reales sin JS».
- **No depender de un plugin de Alpine que no viaje en el bundle de Livewire.** El de Focus
  (`x-trap`) sí viaja. Cualquier otro es una dependencia nueva para varios sistemas.
- **No usar directivas exclusivas de un major de Livewire.** Los componentes se instalan tanto en
  Livewire 4 como en `un sistema anfitrión`, que sigue en Livewire 3. Nada de `@island`, `wire:show`,
  `wire:sort` ni `#[Transition]` dentro del paquete.
- **No generar ids con `uniqid()`.** Cambian en cada render, rompen el `for` de la etiqueta y
  ensucian el diffing de Livewire. El id sale del `name`, y el consumidor puede pasar el suyo.
- **No comunicar un estado solo con color.** Ni en una insignia, ni en un gráfico, ni en el ítem
  activo de un menú. Siempre hay texto, forma o `aria-current` acompañando.
- **No renombrar props ni tokens.** Todo cambio es aditivo mientras la versión sea 0.x y haya varios
  sistemas consumiendo.

## 11. Antes de dar por terminado un componente

- La reja pasa: `npm run a11y:vitrina`, que mide los componentes REALES en los dos temas.
  (`npm run a11y` mide además `demo/*.html`, que hoy arrastra deuda conocida y sale en rojo:
  sirve para ver el estado completo, no como candado por commit.)
- Hay una prueba que falla si el defecto vuelve.
- Se ve en las dos combinaciones de tema y en ancho de escritorio y de teléfono.
- Se recorre entero con el teclado, y el foco se ve en cada parada.
- Los estados existen: carga, vacío, error, con datos, y con datos extremos.
- Tiene fila en el README y sección en una demo.
