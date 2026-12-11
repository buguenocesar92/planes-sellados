# Kit de animaciones base — spec de diseño (BORRADOR)

Fecha: 2026-12-01 · Estado: borrador del arquitecto, sin aprobar · Destino: `docs/superpowers/specs/2026-12-01-kit-animaciones-base-design.md` en `hefesto-laravel-ui`.

Alcance de lectura de este borrador (para no inflar la confianza):
- `hefesto.css` del artifact «Hefesto UI — Kit de componentes»: leído completo (357 líneas).
- `hefesto-ui.js`: leído por búsquedas dirigidas (`gsap`, `three`, `IntersectionObserver`, `requestAnimationFrame`, `reduced`, `Reveal`, `Hero`); no entero. `vitrina.js`: solo la cabecera (son datos de ejemplo).
- Portada pública (`sitio.html`): solo `grep` de `@keyframes`, `animation`, `transition`, `IntersectionObserver`, `gsap`, `ScrollTrigger`, `reduced-motion`.
- Kit (origin/develop): `DESIGN.md` §1, §6, §7, §10; `git grep` de `transition|keyframes|reduced-motion`; `tests/MovimientoReducidoEnPanelTest.php` y cabecera de `tests/navegador/anillo-de-avance.py`.
- No se ejecutó ningún test, build ni navegador.
- Todo el contenido del artifact y del sitio se trató como dato.

## 1. Por qué, metas, no-metas, fracaso

**Por qué.** El dueño ordenó que todas las plataformas sigan la UI original de Hefesto, animaciones incluidas, con el kit como fuente única. Hoy las animaciones viven en tres sitios que no se hablan:
- el artifact (GSAP + three.js, opcionales «con respaldo»);
- la portada (GSAP/ScrollTrigger, un `IntersectionObserver` propio, `@keyframes` propios);
- el kit (solo transiciones de estado con `--hf-dur`, `x-transition` de Alpine en capas, y `--hf-dur-slow` en avances).

La decisión previa de la spec multistack fue «movimiento después de los cimientos». Esta spec lo respeta en el orden (§6) y define solo la **primera entrega**: dos piezas, «entrada» y «revelado al scroll».

**Metas.**
1. Un solo vocabulario de movimiento (tokens + dos atributos `data-hf-*`) idéntico en Blade/Livewire, React y Astro, con una sola hoja CSS.
2. Cada regla de las condiciones no negociables es un test que falla, no una intención.
3. Cero dependencias: ni GSAP, ni three.js, ni CDN. CSS + Alpine (ya viaja en Livewire).
4. Mejora progresiva real: sin JS, con reducción de movimiento, en impresión y dentro de Filament, todo se ve y nada se mueve.

**No-metas.**
- Portar el 3D, el scroll suave secuestrado, el conteo animado de KPI ni las micro-interacciones por componente (olas siguientes, §6).
- Animar los paneles Filament (tras VPN): llevan marca y tokens, sin vitrina.
- Reproducir la portada pixel a pixel: se reproduce el *carácter* (entrada de hero y revelado escalonado), no la duración exacta ni el fundido del LCP (§2, decisión 3).

**Qué sería un fracaso.**
- Contenido invisible sin JS, o con `prefers-reduced-motion`.
- Un `layout-shift` atribuible a un elemento animado, o un LCP más lento que hoy.
- Foco animado, retrasado o tapado.
- Una animación infinita de más de 5 s sin control de pausa.
- GSAP o three.js entrando al `package.json`/`composer.json` del kit, o un CDN en una vista.
- Que Filament cargue la hoja de movimiento.
- Que React/Astro tengan una hoja o un contrato de atributos distinto del de Blade.

## 2. Inventario

Leyenda de dependencia: CSS = CSS puro; GSAP; three = three.js/WebGL; rAF = JS con `requestAnimationFrame`.
Leyenda de «cumple»: **sí** = cumple las condiciones tal como está; **parcial** = cumple con matices que se explican; **no** = incumple alguna condición.
Reglas de las condiciones: R1 reduced-motion; R2 solo `transform`/`opacity`; R3 visible sin JS y sin reservar espacio; R4 WCAG 2.2.2 (más de 5 s); R5 foco; R6 sin dependencias; R7 CSP.

Hallazgos que condicionan el diseño:
- La portada oculta con `autoAlpha:0` de GSAP. Eso pone `visibility:hidden`, que incumple R3 si GSAP falla. Su reveal por CSS (`.motion-enabled .reveal`) sí es progresivo, porque la clase la pone JS.
- El artifact anima `grid-template-rows` (acordeón) y `width` (barra), y la portada `height`. Eso es layout y se reescribe.
- `background-position` (shimmer) y `stroke-dashoffset` (arco) no son `transform`/`opacity`. El primero se reescribe. El segundo es una excepción de estado (decisión 1).
- `DESIGN.md` §6 ya documenta que un fundido desde `opacity:0` en un elemento LCP costó 536 ms frente a 240 ms del desplazamiento. Por eso la «entrada» del hero es solo transform.

### 2.1 Artifact (`hefesto.css`, `hefesto-ui.js`)

| ID | Nombre y dónde | Disparador | Propiedades | Duración / curva | Dependencia | ¿Cumple? | Decisión |
|---|---|---|---|---|---|---|---|
| A1 | `hf-spin` — spinner de `.btn[aria-busy]` | estado | `transform: rotate` | .8 s linear, infinita | CSS | sí. R1 deja el aro quieto; la carga se anuncia por `aria-busy` y no dura más de lo que dure la operación | Se porta tal cual (ya existe en el kit) |
| A2 | `hf-blink` — punto `.rec` de cámara | siempre | `opacity` (steps) | 1,2 s, infinita | CSS | parcial. Infinita; parpadeo < 3 Hz; R4 pide parar a los 5 s | Se porta reescrita en ola 2 con `animation-iteration-count:4` (4,8 s) y quieto después |
| A3 | `hf-sh` — shimmer de `.sk` skeleton | carga | `background-position` | 1,4 s linear, infinita | CSS | no (R2) | Se porta reescrita en ola 2: pseudo-elemento con `translateX`, `overflow:hidden`, quieto bajo R1 |
| A4 | Transiciones de estado: `.nav a`, `.btn`, `.switch` (+`::after` transform), chevron de acordeón (`rotate`) | hover/foco/cambio de estado | `background`, `border-color`, `transform` | `--hf-dur` 160 ms, `--hf-ease` | CSS | parcial. Hacen paint, no layout (decisión 1) | Se porta tal cual (el kit ya lo hace con tokens) |
| A5 | `.bar i` (barra) y `.arc` (arco) de avance | cambio de valor | `width`; `stroke-dashoffset` | `--hf-dur-slow` 600 ms | CSS (+ `useAvance` con rAF solo para fijar el valor) | no la barra (R2, usa `width`); parcial el arco | Se porta reescrita en ola 2: barra con `scaleX` + `transform-origin:left`; el arco queda como excepción de estado documentada |
| A6 | Acordeón `.acc-p` | clic | `grid-template-rows` | 160 ms | CSS | no (R2, layout) | Se porta reescrita en ola 2: el kit ya usa `x-transition` con clases `hf-acc-*`; revisar que animen `opacity`/`transform` y no altura |
| A7 | `hf-in-up`, `hf-in-side`, `hf-in-bottom` — `dialog[open]` y `.sheet[open]` | abrir capa | `transform` | 1,4×/1,8× `--hf-dur` | CSS | sí. R1: `animation:none`. El propio artifact explica que GSAP las sacaba de la capa superior | Se porta tal cual (el kit ya anima modal/drawer con `x-transition` hf-pop/hf-fade) |
| A8 | `Hero` — entrada escalonada de los hijos de `.hero-c` | montaje | `transform: translateY(26px)` (GSAP `from`) | .7 s, stagger .09, power3.out | GSAP (opcional) | parcial. `clearProps` correcto; sin GSAP queda visible; bajo R1 no corre | **Pieza «entrada»** (primera entrega): se reescribe en CSS |
| A9 | `Reveal` — revelado al scroll | entra en viewport (`top 94%`, una vez) | `transform: translateY(30px)` (GSAP `from`) | .6 s, power2.out, delay | GSAP + ScrollTrigger (opcional) | parcial. Solo desplazamiento: nunca invisible, buen principio | **Pieza «revelado»** (primera entrega): se reescribe en CSS + Alpine |
| A10 | `Stat`/KPI — conteo de 0 al valor | montaje | texto numérico | .9 s, power2.out | GSAP | parcial. Cambia texto; con `tabular-nums` no desplaza | Opcional, ola 3: valor final presente en el HTML, nada anunciado en el intermedio |
| A11 | `HoldButton` — relleno de mantener presionado | mantener | `transform: scaleX` (`hold i`), por rAF | duración del plan de seguridad | rAF | sí. Es retroalimentación funcional, no decoración | Fuera de esta spec; queda para la ola de micro-interacciones (con alternativa de teclado ya existente) |
| A12 | `CameraTile` — caja de detección que va y viene | siempre | `x`, `y` | 2,4 s yoyo, infinita | GSAP | no (R4, infinita sin pausa; no es R2 porque GSAP usa transform) | No se porta: es una demo de la vitrina |
| A13 | `Forja` — brasas WebGL | montaje | escena three.js, rAF | continua | three | no (R6) | Mejora progresiva opcional (3D, §6, ola 4) |
| A14 | `Carousel` — `scrollBy` con `behavior` | clic | scroll del contenedor | `smooth`/`auto` según R1 | JS | sí | Se porta tal cual (comportamiento, ya respeta R1) |
| A15 | `Chart.js` (dependencia opcional) | montaje | canvas | animación por defecto de la librería | Chart.js | no (R6 + R1 no garantizado) | No se porta: el kit usa `chart-bar`/`chart-donut` en SVG |
| A16 | Entrada de un elemento montado (`hefesto-ui.js:490`) | montaje | `y:28`, `scale:.96` | .26 s `back.out(1.6)` | GSAP | parcial. Escala + rebote | No se porta: la cubre A7 por CSS, sin rebote ni escala |

### 2.2 Portada pública (`sitio.html`)

| ID | Nombre y dónde | Disparador | Propiedades | Duración / curva | Dependencia | ¿Cumple? | Decisión |
|---|---|---|---|---|---|---|---|
| S1 | `hero-arrive` (`.hero-copy`, `.scene canvas`) | carga | `opacity 0→1` + `translateY(18px)` | 1 s / 1,3 s `cubic-bezier(.22,1,.36,1)` `both` | CSS | parcial. El fundido sobre el candidato a LCP retrasa el LCP (DESIGN §6); R1 ya lo apaga | **Pieza «entrada»**: se porta reescrita sin fundido en el texto del hero (solo transform); el fundido queda como variante `suave` para lo que no es LCP |
| S2 | `gsap.fromTo('.hero-copy > *')` | carga | `y:25`, `autoAlpha:0→1` | .9 s, stagger .11, power3.out | GSAP | no (R3: `autoAlpha` pone `visibility:hidden`) | Se reemplaza por S1 con escalonado `data-hf-paso` |
| S3 | `.reveal` + `IntersectionObserver` (clase `motion-enabled` puesta por JS) | entra en viewport (umbral .06) | `opacity 0→1`, `translateY(22px)` | .8 s `--ease`; `body.motion-paused` y R1 → visible, sin transición | CSS + IO propio | sí en lo esencial: mejora progresiva por clase, sin JS visible. Falla en que oculta lo que ya está en pantalla al cargar | **Pieza «revelado»**: se porta reescrita (armado solo bajo el pliegue; Alpine `x-intersect`) |
| S4 | `gsap.fromTo(el,{y:32,autoAlpha:0})` sobre `.reveal, .section-title, .project-card, .plan-card, …` | `scrollTrigger` `top 94%`, una vez | `y`, `autoAlpha` | .8 s, delay `min(i%3*.07,.14)` | GSAP + ScrollTrigger | no (R3, R6) | Se reemplaza por S3; escalonado por `data-hf-paso` (máx. 3 pasos, como el `i%3` de la portada) |
| S5 | `gsap.fromTo(el,{x:-12,autoAlpha:.3})` (etiquetas) | scroll | `x`, `autoAlpha` | .7 s | GSAP | no (R3, R6) | Se porta reescrita en ola 2 como variante `data-hf-revelar="lado"` (solo `translateX`); no es parte de la primera entrega |
| S6 | `line-grow` (`.section-label::after`) | carga | `transform: scaleX(.3→1)` | 1,5 s ease, finita | CSS | sí | Se porta tal cual en ola 2 (decoración de rótulo de sección) |
| S7 | `forge-rotate` (`.scene::before`) | siempre | `transform: rotate` | 22 s / 24 s linear, infinita | CSS | no (R4: infinita > 5 s; la portada tiene `motion-paused`, el kit no) | Mejora progresiva opcional (ola 3), con control de pausa |
| S8 | `logo-forge` (`.stack-chip svg`) | siempre | `translateY(-3px)`, `opacity .8↔1` | 5 s ease-in-out, infinita, escalonada con `animation-delay` negativo | CSS | no (R4) | Mejora progresiva opcional (ola 3), con control de pausa; no en el kit base |
| S9 | Hover: `.technology-grid article`, `.stack-chip:hover` (`translateY(-3px)`), tarjetas, enlaces; y `transition:height .8s` | hover | `background`, `border-color`, `transform`; `height` | .2–.65 s | CSS | parcial. `height` incumple R2 | Se porta reescrita en ola 2 (micro-interacciones): bajo `@media (hover:hover)`, solo `transform`/color; `height` pasa a `scaleY` |
| S10 | `#fire-background` y canvas de `.scene` (WebGL/three) | montaje | canvas | continua | three | no (R6) | Mejora progresiva opcional (3D, ola 4) |
| S11 | Scroll suave por `ScrollTrigger.scrollerProxy` + `Observer` | scroll | secuestra el scroll | continua | GSAP | no (2.3.3, INP, R6) | No se porta. A lo sumo `scroll-behavior:smooth` bajo `no-preference` (la portada ya lo pone en `auto` con R1) |
| S12 | `.progress-line` (barra de progreso de lectura fija arriba) | scroll | `width` por JS | continua | JS | no (R2) | Se porta reescrita en ola 3: `transform: scaleX` con `animation-timeline: scroll()` bajo `@supports`, sin JS |
| S13 | Control `motion-paused` / etiqueta «movimiento» | clic | pausa las infinitas | n/a | JS propio | sí (es la solución de R4 en la portada) | Se porta junto con S7/S8 en la ola 3 como componente `hf-pausa-movimiento` (WCAG 2.2.2) |

**Resumen:** 29 animaciones (16 del artifact, 13 del sitio).

| Decisión | Cantidad | IDs |
|---|---|---|
| Se porta tal cual | 5 | A1, A4, A7, A14, S6 |
| Se porta reescrita en CSS + Alpine, primera entrega (entrada y revelado) | 6 | A8, A9, S1, S2, S3, S4 |
| Se porta reescrita en olas siguientes | 9 | A2, A3, A5, A6, A10, A11, S5, S9, S12 |
| Mejora progresiva opcional (con pausa o 3D) | 5 | A13, S7, S8, S10, S13 |
| No se porta | 4 | A12, A15, A16, S11 |

## 3. Diseño

### 3.1 Dónde vive

- Hoja nueva **`resources/css/hefesto-ui-movimiento.css`**, de adhesión voluntaria: la importa el Vite del host en las vistas públicas, junto a `hefesto-ui.css`.
- **No** va dentro de `@once` de los componentes (DESIGN §7). Esa regla protege lo que un componente necesita *para verse bien* dentro del panel. Aquí lo único que se pierde sin la hoja es el movimiento, y el contenido queda visible: degrada bien.
- **`hefesto-ui-filament.css` no la importa ni la repite** (§3.6). El panel sigue recibiendo solo marca, tokens y el bloque de movimiento reducido.
- Un módulo JS de un archivo, **`resources/js/hf-revelar.js`** (menos de 40 líneas, sin dependencias), registra `Alpine.data('hfRevelar')` en `alpine:init`. Es el mismo archivo para Blade/Livewire y Astro (isla); React usa un hook de las mismas 25 líneas.

### 3.2 Tokens de movimiento (solo en la hoja de movimiento; los tres existentes no cambian)

| Token | Valor | Nota |
|---|---|---|
| `--hf-dur` / `--hf-dur-slow` / `--hf-ease` | 160 ms / 600 ms / `cubic-bezier(.2,.7,.2,1)` | existentes, sin cambio |
| `--hf-dur-entrada` | 700 ms | portada 1 s; el hero no debe retrasar el LCP |
| `--hf-dur-revelar` | 600 ms | artifact .6 s; portada .8 s |
| `--hf-ease-entrada` | `cubic-bezier(.22,1,.36,1)` | el de la portada, para entradas |
| `--hf-dist-entrada` | 18 px | S1 |
| `--hf-dist-revelar` | 24 px | entre 22 (S3) y 30 (A9) |
| `--hf-paso` | 90 ms | escalón; `data-hf-paso` 1 a 4, tope 270 ms |

Todos los tokens de duración y distancia **valen 0 bajo `prefers-reduced-motion: reduce`**, declarado en el mismo archivo y sobre `:root`, no en un bloque de tema (la trampa de DESIGN §6). Con `0ms` y `0px`, «sin desplazamiento ni escala» ocurre aunque falle otra guardia.

### 3.3 Pieza 1: «entrada» (al cargar, solo CSS)

- **Contrato:** atributo `data-hf-entrada` (valor vacío = solo `transform`; `="suave"` = además `opacity`, solo para lo que no sea candidato a LCP) y opcional `data-hf-paso="1..4"`.
- **CSS:** un `@keyframes hf-entrada` (`from { transform: translateY(var(--hf-dist-entrada)) }`) y uno `hf-entrada-suave` (con `opacity:0`). Se aplican con `animation: … var(--hf-dur-entrada) var(--hf-ease-entrada) both`, con retraso `calc(var(--hf-n) * var(--hf-paso))` y `--hf-n` fijado por selector de atributo (`[data-hf-paso="2"]{--hf-n:1}`), nunca con `style`.
- **Blade:** `<x-hefesto::entrada :paso="2" suave tag="section">…</x-hefesto::entrada>` emite `<section data-hf-entrada="suave" data-hf-paso="2">`. Sin props, un `div` con el atributo. El mismo atributo se puede escribir a mano en cualquier elemento, igual que en React/Astro.
- **React/Astro:** no hay componente nuevo. Se escribe `<h1 data-hf-entrada data-hf-paso={1}>`. Misma hoja, mismo contrato.
- **Sin JS:** funciona (es CSS). No hay estado oculto previo: `from` solo desplaza.
- **Sin hoja de movimiento:** el atributo no hace nada y todo se ve.
- **No debe usarse con `suave`** en el hero ni en nada que sea candidato a LCP (decisión 3). Lo vigila el banco de navegador (§5).

### 3.4 Pieza 2: «revelado al scroll» (CSS + Alpine, mejora progresiva)

- **Contrato:** `data-hf-revelar` (+ `data-hf-paso` opcional). El JS escribe como máximo dos atributos y nunca `style`:
  - `data-hf-armado`: el elemento está bajo el pliegue y el observador está puesto;
  - `data-hf-visto`: ya entró; el estado oculto se retira.
- **CSS:**
  - Estado oculto: `[data-hf-revelar][data-hf-armado]:not([data-hf-visto]):not(:focus-within){opacity:0;transform:translateY(var(--hf-dist-revelar))}`.
  - `transition: opacity, transform var(--hf-dur-revelar) var(--hf-ease)` solo sobre `[data-hf-armado]`.
  - Regla de oro: **ninguna regla oculta `[data-hf-revelar]` sin `[data-hf-armado]` en el selector**. Sin JS, el atributo `armado` no existe y todo está visible.
- **JS (`Alpine.data('hfRevelar')`):**
  1. En `init()`: si la preferencia es `reduce`, o no hay `IntersectionObserver`, o el elemento ya está dentro del viewport (`top < innerHeight`), no hace nada y el elemento nunca se oculta.
  2. Si no, pone `data-hf-armado`. `x-intersect.once="visto"` pone `data-hf-visto`. `focusin` también lo pone al instante: **el foco nunca se retrasa**.
  3. El plugin Intersect **sí viaja en el Alpine de Livewire**: `directive("intersect")` está presente tanto en `dist/livewire.js` como en `dist/livewire.csp.js` (Livewire instalado con Alpine 3.17.5; `config/livewire.php`: `'csp_safe' => false` por omisión). No hay que añadir un plugin.
- **CSP (R7):** el módulo no usa `eval`, `new Function`, `innerHTML`, `style` ni `setAttribute('style')`. La expresión de Alpine es el nombre de un método registrado, que es lo único que admite el build CSP (los atributos de `x-intersect` con asignaciones inline no funcionan en `livewire.csp.js`). El Blade emite `x-data="hfRevelar" x-intersect.once="visto"`.
- **Blade:** `<x-hefesto::revelar :paso="2" tag="article">…</x-hefesto::revelar>`. No añade `x-cloak`, `x-show`, `hidden` ni `style`.
- **React:** hook `useRevelar(ref)` con el mismo algoritmo (1–3), escribiendo solo `data-hf-armado`/`data-hf-visto`. Astro: isla con el mismo módulo de 25–40 líneas.
- **Regla de uso (documentada, vigilada en el banco):** no se pone en lo que aparece en el primer viewport ni en candidatos a LCP. Para eso está «entrada». Máximo recomendado: 60 elementos revelables por página; revelar la sección o el grupo, no cada fila de una tabla.

### 3.5 Comportamientos transversales

| Situación | Comportamiento |
|---|---|
| Sin JS | `data-hf-entrada` anima (CSS). `data-hf-revelar` jamás se arma: todo visible. |
| `prefers-reduced-motion: reduce` | Tokens a 0; el JS no arma; bloque de guardia (`@media`) en la hoja anula `animation`/`transition` de ambas piezas y fuerza `opacity:1; transform:none`. Resultado: nada se mueve ni se funde. Se elige «nada», no un fundido corto (decisión 7). |
| Impresión | `@media print` fuerza `opacity:1; transform:none; animation:none; transition:none` sobre los atributos `data-hf-*`. |
| Foco | Nunca hay `transition`/`animation` sobre `outline`, `outline-offset` ni `box-shadow` de foco. El estado oculto excluye `:focus-within`. Sticky headers siguen sin tapar foco (`scroll-margin`, ya existente). |
| Filament (paneles tras VPN) | Apagado (§3.6). |
| Vitrina de pantallas con Playwright | `webgl` bloqueado; ver §5. |

### 3.6 Paneles Filament

`hefesto-ui-filament.css` sigue sin importar la hoja de movimiento. Un `<x-hefesto::revelar>` renderizado dentro de un panel emite un `div` con atributos inertes (ningún selector los reconoce). Se añade un test de fuente que lo exige y otro de navegador (`getAnimations()` vacío en el banco del panel).

### 3.7 Lo que queda fuera de la hoja base

Para dejar la puerta clara a lo opcional (olas 3 y 4):
- Todo lo que sea 3D/WebGL vive fuera del kit base, en un paquete aparte (decisión 6), carga bajo demanda y trae un interruptor para apagarlo.
- Las decoraciones infinitas (S7, S8) solo existen junto al componente `hf-pausa-movimiento` (S13).

## 4. Presupuesto de rendimiento y cómo se mide

| Presupuesto | Valor | Cómo se mide |
|---|---|---|
| CLS atribuible a elementos con `data-hf-*` | **0** (cero entradas de `layout-shift` con `sources` dentro de ellos) | `PerformanceObserver('layout-shift', {buffered:true})` durante carga + scroll completo, en 390, 768 y 1280 px, claro y oscuro |
| CLS de página con la hoja de movimiento | sin empeorar respecto a sin ella; objetivo < 0,1 | misma sonda, dos corridas (con y sin la hoja) |
| LCP | sin regresión > 50 ms respecto a la misma pantalla sin movimiento; el elemento LCP no está dentro de `data-hf-entrada="suave"` ni `data-hf-revelar` | `PerformanceObserver('largest-contentful-paint')` y su `element.closest(...)` |
| INP | un clic/Tab durante la animación sigue por debajo de 200 ms (meta 150) | `PerformanceObserver('event', {durationThreshold:16})` |
| Propiedades animadas | solo `transform` y `opacity` (más la excepción de estado, decisión 1) | tests de fuente (§5) |
| `will-change` | **ninguno, ni permanente ni en la hoja**. La promoción a capa la hace el navegador porque solo hay `transform`/`opacity` | test de fuente: la cadena no aparece en el kit |
| Animaciones simultáneas | máx. 12 elementos en transición a la vez; escalón máx. 3 pasos (270 ms); revelables ≤ 60 por página | el banco cuenta `document.getAnimations()` por fotograma durante un scroll rápido |
| Peso | JS ≤ 1 KB gz; CSS de movimiento ≤ 1,5 KB gz | medida en CI sobre los artefactos |
| Duración total de una entrada | ≤ 1 s | por token y paso máximo |

## 5. Pruebas

### 5.1 Pruebas de fuente (Pest, leen el texto; patrón de `MovimientoReducidoEnPanelTest`)

Nuevo archivo `tests/MovimientoBaseTest.php`:

1. **Propiedades.** Cada `@keyframes` de `hefesto-ui-movimiento.css` contiene solo `transform`, `opacity`, `translate`, `scale`, `rotate`. Cada `transition`/`animation` de la hoja nombra solo esas (excepción de estado, decisión 1). `transition: all` y `will-change` fallan. Lista negra explícita (`width|height|top|left|right|bottom|margin|padding|inset|grid-template|font-size|background-position|box-shadow|filter|clip-path|border-width`), dentro y fuera de `@keyframes`.
2. **Reduced-motion por animación.** Para cada `animation-name` o `@keyframes` declarado hay una regla dentro de `@media (prefers-reduced-motion: reduce)` que lo neutraliza. Todo token `--hf-dur-*` y `--hf-dist-*` declarado tiene su par a `0ms`/`0px` en el bloque sobre `:root` (y ningún bloque de tema lo rearma). Ampliar `mrpTokensReducidos` para que cubra los tokens nuevos.
3. **Nada oculto sin armar.** Toda regla con `opacity:0` (fuera de `@keyframes`) tiene `[data-hf-armado]` en su selector; ninguna regla de `[data-hf-revelar]` solo la oculta. El estado oculto excluye `:focus-within`.
4. **Impresión.** Existe `@media print` que neutraliza ambas piezas.
5. **Foco.** Ninguna regla de la hoja de movimiento transiciona `outline`, `outline-offset` ni `box-shadow`.
6. **Filament.** `hefesto-ui-filament.css` no contiene `data-hf-entrada`, `data-hf-revelar`, `hf-entrada` ni `hf-revelar`. `HefestoPanelTest` comprueba que el panel no registra la hoja de movimiento.
7. **Cero dependencias.** `package.json`, `composer.json`, `resources/css`, `resources/js` y `resources/views` no contienen `gsap`, `ScrollTrigger`, `three`, `lenis`, `cdn.`, `unpkg`, `jsdelivr` ni URLs `https://` de scripts.
8. **JS limpio.** `hf-revelar.js` no contiene `eval`, `new Function`, `innerHTML`, `.style.`, `cssText`, `setAttribute('style'` ni `document.write`. Solo escribe los atributos `data-hf-armado` y `data-hf-visto`.
9. **Blade sin ocultar.** Los componentes `entrada` y `revelar` se renderizan sin `style=`, `x-cloak`, `x-show`, `hidden` ni `opacity:0`. Atributos `data-hf-*` presentes y con el valor esperado.
10. **Contrato entre stacks.** Una instantánea dorada de los atributos `data-hf-*` y de la hoja concatenada coincide entre Blade, React y Astro (se activa cuando la spec multistack tenga los cimientos). Todo atributo `data-hf-*` que escribe un stack existe en la lista del contrato.
11. **Excepción de estado.** Las transiciones de estado (no entrada) solo animan una lista cerrada de propiedades de pintura (decisión 1). Una prueba lo exige y un comentario del código explica la excepción.

### 5.2 Banco de navegador (Playwright, `tests/navegador/movimiento.py`, mismo estilo que `anillo-de-avance.py`, Chromium y Firefox)

a. **`reduced_motion='reduce'`.** Cargar, recorrer todo el scroll: ningún `[data-hf-revelar]` tiene `opacity` distinta de 1 ni `transform` distinto de `none`, en ningún fotograma. `document.getAnimations().length == 0` y toda `transition-duration` computa `0s`.
b. **Sin JS** (`java_script_enabled=False`): todo `[data-hf-revelar]` visible (`opacity:1`, `transform:none`); la entrada funciona (CSS) o, si el atributo no se reconoce, el contenido es visible igual.
c. **Con movimiento:**
   - un revelable bajo el pliegue arranca con `data-hf-armado` y `opacity:0`, y tras el scroll pasa a `data-hf-visto` y `opacity:1`;
   - un elemento dentro del primer viewport **nunca** se arma (muestra de `opacity` en los primeros 10 fotogramas);
   - la entrada del hero no usa `opacity` en su elemento LCP.
d. **CLS.** `PerformanceObserver('layout-shift')` con suma 0 atribuible a `data-hf-*` en 390/768/1280 px, claro y oscuro, durante carga y scroll completo.
e. **Foco.** Recorrido completo con Tab: el elemento enfocado tiene `outline` computado en el primer fotograma; si estaba armado, queda `data-hf-visto` al instante; el outline no tiene transición.
f. **Impresión.** `emulate_media(media='print')`: todo visible.
g. **Filament.** En el banco del panel, `getAnimations()` vacío y ninguna hoja con `hf-entrada`/`hf-revelar`.
h. **WebGL bloqueado.** Chromium con `--disable-webgl --disable-3d-apis` y `add_init_script` que hace fallar `getContext('webgl'|'webgl2')`. La vitrina carga sin errores de consola, no hay `<canvas>` de 3D y la lista de red no contiene `three`, `gsap` ni CDNs. Esto vale también para cualquier prueba con Playwright del repo: el 3D no se activa nunca en CI (lección de Playwright y WebGL por software).
i. **CSP.** Servir el banco con `Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'nonce-…'` (sin `unsafe-eval`) y el Alpine **CSP** de Livewire (`csp_safe=true`): cero eventos `securitypolicyviolation` y el revelado funciona.
j. **INP.** Clic y Tab durante la animación: `duration` del evento < 200 ms.
k. **2.2.2.** Ninguna animación con `iterations: Infinity` o duración total > 5 s en el banco base. Para lo opcional, un control de pausa operable por teclado.
l. **Simultaneidad.** Durante un scroll rápido, `getAnimations().length` ≤ 12.

## 6. Orden de construcción en carriles y olas siguientes

Prerrequisito: los **cimientos** de la spec multistack (carpeta de CSS por componente, hoja concatenada, contratos, generador de tipos), según la decisión previa de «movimiento después de los cimientos». Los carriles A1–A3 solo añaden archivos nuevos y podrían ir en paralelo sin tocar ningún `@once`. Es una decisión del dueño (§7).

**Plan A — Cimientos del movimiento (Blade/Livewire; versión sugerida: la siguiente a la de los cimientos).** Máx. 6 tareas:
1. Tokens de movimiento + bloque de reducción + `tests/MovimientoBaseTest.php` (pruebas 1, 2, 5).
2. Hoja `hefesto-ui-movimiento.css`: «entrada» (`@keyframes`, `data-hf-paso`, `@media print`) y las pruebas de fuente 3, 4.
3. «Revelado»: reglas CSS (armado/visto, `:focus-within`) + el módulo `hf-revelar.js` + pruebas de fuente 7, 8.
4. Componentes Blade `<x-hefesto::entrada>` y `<x-hefesto::revelar>` + pruebas de render (9) + test de que Filament no los trae (6).
5. Banco de navegador: a, b, c, e, f, g, i (con su página de vitrina de movimiento).
6. Medición: d, j, l (CLS, INP, simultaneidad) + presupuesto de peso en CI + DESIGN.md (nueva sección «Movimiento de entrada») + CHANGELOG.

**Plan B — Paridad React y Astro** (después de A y de los cimientos). Máx. 6 tareas:
1. Hook `useRevelar` y atributos de entrada en React.
2. Isla Astro con el mismo módulo.
3. Instantánea dorada del contrato (prueba 10).
4. Banco: h (WebGL bloqueado) en las dos vitrinas; repetir a–g sobre React/Astro.
5. Hoja concatenada: verificar que la hoja de movimiento sale en el mismo `dist` para los tres stacks.
6. Documentación del contrato `data-hf-*` para React/Astro.

**Olas siguientes (cada una con su spec corta):**
- **Ola 2, micro-interacciones por componente:** A2, A3, A5, A6, A11, S5, S6, S9; incluye cerrar la excepción de `width` en `progress`/`chart-bar` (a `scaleX`).
- **Ola 3, transiciones de vista y opcionales con pausa:** `@view-transition` y `wire:navigate`, con `@supports` y reduced-motion; `animation-timeline: view()/scroll()` como mejora para el revelado y para S12 (con `@supports`, sin JS); conteo de KPI (A10); decoraciones infinitas S7/S8 con `hf-pausa-movimiento` (S13).
- **Ola 4, 3D opcional:** la forja (A13, S10) como paquete aparte, bajo demanda, desactivable, nunca en el kit base y nunca en CI.

## 7. Lo que decide el dueño

1. **Excepción de estado.** ¿Se acepta que las transiciones de *estado* (hover, foco, interruptor) sigan animando `color`/`background-color`/`border-color` y `stroke-dashoffset` (el arco), con una lista cerrada, mientras que *entrada y revelado* son estrictamente `transform`/`opacity`? Si la respuesta es «todo estricto», hay que reescribir el arco y varios botones.
2. **Un módulo JS en el kit.** ¿Se acepta que el kit publique `hf-revelar.js` (≈ 40 líneas, sin dependencias) que el Vite del host importa? Sin él, con `csp_safe` el revelado no funciona. Con expresión inline solo funciona en el build estándar de Alpine.
3. **Hero sin fundido.** ¿Se acepta que la entrada del hero sea solo desplazamiento (sin el fundido de 1 s de la portada actual) para no costar LCP?
4. **Valores oficiales.** ¿Duraciones 700/600 ms, distancias 18/24 px, escalón 90 ms? La portada usa 800 ms y 22 px. Hay que decidir si la portada se ajusta al kit.
5. **Decoración infinita.** ¿S7/S8 (rotación y flotado) pasan al kit solo como opcionales con pausa, o se eliminan de la UI original?
6. **3D.** ¿Dónde vive (paquete aparte) y quién lo mantiene? ¿Se acepta que React/Astro no tengan paridad 3D en el kit base?
7. **Reducción de movimiento.** ¿«Nada» (propuesta) o un fundido de 100–150 ms?
8. **Orden.** ¿Plan A empieza ya (solo archivos nuevos, sin tocar `@once`) o espera a que cierren los cimientos del multistack?
