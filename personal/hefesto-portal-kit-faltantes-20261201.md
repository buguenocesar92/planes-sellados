# Kit de UI de Hefesto: faltantes y ajustes que evidencia el lienzo del portal

Fecha: 2026-12-01. Solo lectura: no se editó ningún repo. Este archivo es el único artefacto.

## 0. Fuentes y cómo leer los números

- Kit: `/home/cesar/Dev/personal/hefesto-laravel-ui` (componentes Blade en `resources/views/components/`, CSS en `resources/css/hefesto-ui.css`, copia generada en `ds-bundle/_ds_bundle.css`; la hoja `hefesto-ui-filament.css` es aparte y usa otra nomenclatura de tokens, `--hf-t-*`).
- Lienzo: tres artboards `Main.dc.html` (portada, 358 líneas), `MiHefesto.dc.html` (468) y `LandingProducto.dc.html` (408), en `/tmp/claude-1000/-home-cesar-Dev/df01ed36-dafd-477b-8db4-3389ed715de2/scratchpad/artifact-files/cd94ea17-9b70-4827-90f4-600f5255cd90/project/`. Generador en `.../scratchpad/gen/` (`kit.css`, `*.tpl`). Las rutas `Main:N`, `Mi:N`, `Land:N` abajo son líneas de esos `.dc.html`.
- Portal: `/home/cesar/ai-worktrees/hefesto-portal-filament/resources` (abreviado `portal:`).
- Contrastes: calculados con `python3 -I` y la fórmula de luminancia relativa WCAG sobre los valores literales de `hefesto-ui.css` (claro: líneas 42-154; oscuro: 229-286). Script en `.../scratchpad/calc/c.py`. Los valores `rgba/opacity` se componen sobre el fondo real antes de medir.
- Tamaños: derivados del CSS (relleno + `font-size` + borde, `line-height:1` en el botón). Son aproximaciones de caja, no medición en navegador.

### Hallazgo transversal que condiciona todo

El lienzo NO usa los componentes Blade del kit: reescribe el CSS en `kit.css` (comentarios "(kit)", "falta en el kit"). Cada ajuste de abajo es una diferencia entre ese `kit.css` y el kit publicado. Además:

1. El kit duplica el bloque de tokens oscuros en tres sitios de `hefesto-ui.css` (media query 167-224, activadores explícitos 229-286, `data-hf-theme="light"` 291-347) más `hefesto-ui-filament.css`. Un token nuevo que dependa del tema hay que añadirlo en los tres bloques; uno invariante (marca) va solo en `:root` (líneas 33-39) más Filament.
2. El portal tiene dos mundos de tokens ajenos al kit: `sitio.css` (Blade, clases propias `header`, `plan-card`, `btn`) y la consola React (`Boton.tsx` documenta acento `#b74322`, naranja de marca). El lienzo y el kit usan acento verde azulado `#0f766e`. Antes de adoptar el kit en el portal hay que decidir si el acento del portal entra como override de `--hf-accent` (mecanismo "entidad") o si el verde azulado manda. No es un faltante del kit, pero bloquea la adopción.

## 1. Estado de cada ítem pedido

| Ítem | Veredicto | Evidencia |
|---|---|---|
| site-header (cabecera pública con menú de teléfono) | Confirmado por el lienzo | Main:188-217, Land:218-247; kit.css `.hf-site`, `.hf-menu`. Kit: solo `topbar.blade.php` (barra de panel, sticky 56px, sin nav ni menú) |
| passkey-prompt | Confirmado | Mi:194-201 (CSS, comentario "falta en el kit"), Mi:322-333 (HTML) |
| pricing-card | Confirmado | Land:190-201 (CSS, "falta en el kit"), Land:311-331 |
| feature-grid / step-cards | Confirmado | Land:178-189 (CSS), Land:288-309; también `hf-ways` Main:166-175 |
| cta-band | Confirmado | Main:180-182 (CSS), Main:300-309 |
| data-table, franjas verde/ámbar/azul/gris | Confirmado | kit.css `.hf-row--ok/warn/info/neutral` (Main:78-83). Kit: solo `hf-row--danger` (`data-table.blade.php:331-333`) |
| icon-button 44x44 con contador | Confirmado | Mi:170-173, Mi:304-308 |
| button `:disabled` | Confirmado | Main:49; uso real Mi:432. Kit `button.blade.php:36-50`: sin regla `:disabled` |
| button táctil 44px | Confirmado | Main:38 `min-height:44px`. Kit md ≈ 33,5px |
| accordion con `<details>` nativo (sin Alpine) | Confirmado como variante | Land:202-212, Land:336-349. El kit YA tiene `accordion.blade.php` + `accordion-item.blade.php`, pero con Alpine (`x-data`, `x-show`) |
| app-footer | Confirmado | Mi:221-223 (CSS), Mi:449-457 (HTML). Kit: solo `brand-footer` (pie de marca grande) |
| token `--hf-brand-on-dark` | Confirmado | Main:132-146 usa `#d9e6e8`, `#fff`, `rgba(255,255,255,.12)`; el kit también (`brand-footer.blade.php:70-82`) y `brand-bar.blade.php:36-45` usa `#e8f1f2` |
| borde del ghost 1,28:1 a `--hf-field-border` | Confirmado | Main:45. Kit `button.blade.php:42-43` |
| tema oscuro cambia a IBM Plex | Confirmado en el kit; el lienzo lo agrava | `hefesto-ui.css:214-215, 277-278`; lienzo carga solo IBM Plex (Main:9) |
| `<details>` no cierran con Esc | Confirmado en el lienzo; ya resuelto en el portal | Lienzo sin JS (Main:205-215). Portal `portal:js/sitio.js:151-165` |
| hero y escala tipográfica pública | Confirmado | Main:153-163, Land:166-175. Kit: sin `hero` ni tokens de escala display |
| selector de tema sin servidor | No aparece en el lienzo como UI (el tema es una prop del canvas, Main:352-356); la necesidad existe | Kit: `selector-tema.blade.php` exige POST + cookie + Alpine. Portal: `portal:js/sitio.js:66-100` (localStorage) y `portal:js/consola/components/ui/SelectorDeTema.tsx` |
| ajustes a `segmented` | No aparece en el lienzo | Kit `segmented.blade.php:176-186` (`.hf-seg-aplicar` 30px, 44px solo con puntero grueso) |
| brand-bar | No aparece en el lienzo (usa site-header). Ya existe en el kit: `brand-bar.blade.php` | — |
| brand-footer | Confirmado: el lienzo lo rediseña | Main:313-348 vs `brand-footer.blade.php` (ver A5) |
| tabs | No aparece en el lienzo. Ya existe: `tabs.blade.php` (`.hf-tab` relleno 10px, ≈33,5px de alto) | — |
| pagination | No aparece en el lienzo. Ya existe: `pagination.blade.php:129` (32x32) | — |
| breadcrumb | Confirmado, con ajuste de tamaño | Land:153-165, 225-230, 252-257 (min-height 44px). Kit `breadcrumb.blade.php:153` min-height 24px |

## 2. Ajustes a componentes existentes (accesibilidad primero)

### A1. button: estado `:disabled` / `aria-disabled`

- Nombre: `button` (variantes existentes), añadir estado.
- Dónde se usa: Main:49 (CSS); Mi:432 `<button disabled aria-describedby="consumo-ayuda">Exportar CSV</button>` con ayuda en texto "Exportar se habilita cuando cargue el consumo" (Mi:430). Kit: `resources/views/components/button.blade.php:35-50` no tiene regla.
- Stack: Blade (landing y Livewire), Astro (CSS puro), React (la consola ya lo tiene aparte: `portal:js/consola/components/ui/Boton.tsx:35-37`, `disabled:opacity-60`, `aria-disabled:opacity-70`).
- Estados: rest/hover/focus ya existen; falta `disabled` y `aria-disabled="true"`. Regla del lienzo: fondo `--hf-surface-3`, texto `--hf-muted`, borde `--hf-border-2`, sin sombra, sin `transform`, `cursor:not-allowed`; el `:hover` no debe aplicarse (hoy `.hf-btn--primary:hover` pisaría el fondo, hay que anular el hover en deshabilitado).
- Contenido real: "Exportar CSV".
- WCAG: 1.4.3 y 1.4.11 exentan los componentes inactivos, pero el texto se mantiene legible: `--hf-muted` sobre `--hf-surface-3` = 5,41:1 claro, 4,55:1 oscuro. Borde `--hf-border-2` sobre superficie = 1,38:1 / 1,64:1 (aceptado por la excepción; el texto del botón es lo que identifica). Decisión de diseño que el kit debe fijar: `disabled` real saca el botón del orden de tabulación; la consola React usa `aria-disabled` + `aria-busy` para "ocupado" y bloquea el clic (`Boton.tsx:12-16`). El kit necesita la misma distinción: `loading` ≠ `disabled`.
- Implementación local: React `Boton.tsx` (ocupado/spinner). Blade: ninguna.

### A2. button: objetivo táctil 44px (WCAG 2.5.8 AA es 24px; el ecosistema fija 44)

- Dónde: Main:38 `.hf-btn{min-height:44px;padding:11px 20px;font-size:15px}` y Main:39 `.hf-btn--md{padding:9px 16px;font-size:14px}`. Kit `button.blade.php:11-15`: sm `6px 12px / 12.5px`, md `9px 16px / 13.5px`, lg `11px 20px / 15px`.
- Medido (caja = 2x relleno vertical + `font-size` + 2 de borde, `line-height:1`): sm ≈ 26,5px, md ≈ 33,5px, lg ≈ 39px. Ninguno llega a 44. El lienzo pasa `min-height:44px` a todos los tamaños (incluido `md`, que solo cambia relleno y fuente).
- Propuesta: `md` y `lg` con `min-height:44px`; `sm` con `min-height:24px` documentado como excepción (tablas densas) y 44px bajo `@media (pointer:coarse)` (patrón que ya usa `data-table.blade.php:366-368` y `segmented.blade.php:184-186`). Tamaños en `rem`/`px` en el CSS, no `style` en línea (los `style` en línea del kit impiden sobrescribir desde fuera).
- Stack: Blade, Astro, React (`Boton.tsx:31` ya tiene `min-h-[44px] min-w-[44px]`).
- WCAG 2.5.8 (24px mínimo), 2.5.5 AAA (44px). Texto: relleno actual deja el área clicable bajo 44 en altura.

### A3. button ghost: borde a 3:1, y hover del danger en oscuro

- Ghost. Dónde: Main:45 usa `border-color:var(--hf-field-border)` y hover con borde `--hf-accent`. Kit `button.blade.php:42-43`: `--hf-border` (rest) y `--hf-border-2` (hover).
- Medido sobre `--hf-surface`: `--hf-border` 1,28:1 claro / 1,43:1 oscuro; `--hf-border-2` (hover del kit) 1,61:1 / 1,90:1; `--hf-field-border` 3,73:1 / 3,74:1; sobre `--hf-surface-2` (fondo del hover) 3,45:1 / 3,45:1; peor caso sobre `--hf-surface-3` 3,22:1 / 3,24:1. Criterio: 1.4.11 Contraste no textual (3:1), el borde es lo único que delimita un botón sin relleno. Es el mismo razonamiento que el kit ya documentó para campos (`hefesto-ui.css:54-62`).
- Danger (hallazgo extra, no estaba en la lista): `button.blade.php:49` pone `color:#fff` literal sobre `--hf-danger-fg` en hover. Claro: 6,34:1 correcto. Oscuro: `#ffffff` sobre `#ef4444` = 3,76:1, falla 4,5:1 (1.4.3). Propuesta: token `--hf-on-danger` (claro `#ffffff` 6,34:1; oscuro `#0b0f14` sobre `#ef4444` = 5,11:1).
- Stack: Blade, Astro, React (`Boton.tsx:51` ya usa `borde-control`).

### A4. data-table: franjas de estado ok / warn / info / neutral, y selector

- Dónde: kit.css Main:78-83 (`--hf-row-stripe` + modificadores `hf-row--danger|warn|ok|info|neutral`); uso Main:290-294 (warn y neutral), Mi:358-360 y 418-420 (ok, warn), Land:276-279 (danger, warn, info, ok). Kit `data-table.blade.php:331-333` solo `hf-row--danger`.
- Diferencias a absorber, todas visibles en el lienzo:
  1. Variable CSS `--hf-row-stripe` en vez de una regla por estado (el kit repite `box-shadow` por estado y por modo de columna fija, líneas 442-474; con 5 estados explotaría).
  2. El lienzo aplica la franja a `[data-hf-row] > :first-child` porque la primera celda es un `<th scope="row">` (Main:290). El kit usa `td:first-child` (`data-table.blade.php:332`, 396, 446, 473): con `<th scope="row">` la franja no se pinta. Hay que cubrir `th` y `td`.
  3. El kit pinta además el TEXTO de la primera celda en rojo y negrita para `danger` (línea 333). El lienzo no recolorea el texto (el estado lo lleva el `badge`). Decidir una sola política.
  4. Impresión: el kit sustituye la franja por borde sólido + marca `(*)` solo para `danger` (`data-table.blade.php:371-372`). Para los otros estados hay que dar el mismo respaldo con marca de texto distinta (el color no puede ser el único portador sobre papel, 1.4.1; el kit ya prohíbe `print-color-adjust: exact`, `hefesto-ui.css:366`).
- Contraste de la franja contra la superficie (1.4.11, 3:1; en el lienzo cada franja va acompañada de `badge` con texto, así que no es el único portador):

  | Franja | Claro `#fff` | Claro hover `#f5f6f8` | Oscuro `#111620` | Oscuro hover `#181e2a` |
  |---|---|---|---|---|
  | danger | 6,34 | 5,86 | 4,81 | 4,44 |
  | warn | 5,93 | 5,48 | 8,43 | 7,77 |
  | ok | 5,31 | 4,91 | 7,95 | 7,33 |
  | info | 6,32 | 5,85 | 4,92 | 4,54 |
  | neutral (`--hf-field-border`) | 3,73 | 3,45 | 3,74 | 3,45 |

  Todas cumplen 3:1. Gris/neutral es el más justo; no bajarlo de `--hf-field-border`.
- Contenido real: "Panel ARCOP · Ley N° 21.719 · Piloto", "Signudoc · Firma de documentos · Piloto", "POS · Comercio · En desarrollo" (Main:290-294); "Sitio web · Funcionando", "Studio · Pago pendiente" (Mi:358-360); "N° 10.482 · Noviembre 2026 · $ 71.390 · Por pagar" (Mi:418).
- Stack: Blade (landing y paneles), Astro (tabla estática de productos), React (`portal:js/consola/components/ui/Tabla.tsx` tiene su propio manejo; igualar estados).
- Estados de fila: rest, hover (`--hf-surface-2`), `aria-busy` (Mi:361, fila de esqueleto).

### A5. Token `--hf-brand-on-dark` y ajustes de `brand-footer` / `brand-bar`

- Dónde: Main:132-146 y Main:313-348 (HTML del pie), kit `brand-footer.blade.php:70-82`, `brand-bar.blade.php:36-45`.
- Literales sueltos hoy: `#d9e6e8` (texto del pie), `#fff` (nombre), `rgba(255,255,255,.12)` (divisor), `#e8f1f2` (barra); el comentario del propio kit admite que los mide contra `--hf-brand-dark` (`hefesto-ui.css:28-32`). No hay token y, como la marca es invariante en claro y oscuro, no deben cambiar con el tema.
- Propuesta de tokens invariantes (solo `:root`, junto a líneas 33-39, y en `hefesto-ui-filament.css`): `--hf-brand-on-dark` (`#d9e6e8`), `--hf-brand-on-dark-strong` (`#ffffff`), `--hf-brand-on-dark-divider` (`rgba(255,255,255,.12)`; o sólido equivalente), y que `#e8f1f2` de la barra se unifique con uno de ellos.
- Medidas sobre `--hf-brand-dark` `#223b59`: `#e8f1f2` 9,95:1; `#fff` 11,43:1; `#d9e6e8` 8,94:1; `--hf-brand-accent` `#feaf84` 6,35:1. Con opacidad compuesta: texto del pie a `.85` = 6,95:1; `sys` a `.75` (kit) 5,79:1; legal a `.7` (kit) 5,29:1; el lienzo sube legal y `sys` a `.85` (6,95:1). Separador de la barra a `.55` = 4,21:1 (decorativo). Divisor `.12` = 1,45:1 (decorativo, no exigido).
- Cambios del lienzo sobre el pie del kit (Main:132-146 vs kit):
  1. Encabezados `h2` y no `h4` (el kit salta de nivel de encabezado: `brand-footer.blade.php:42,50`), con nombre accesible en cada `nav` (`aria-labelledby`, Main:324-340).
  2. Enlaces en `<ul><li>` dentro de `<nav>`, y no `<p><a>`; objetivo `min-height:44px` y 14px (kit: texto 12,5px inline, sin alto mínimo).
  3. Texto 13px / legal 12,5px en vez de 12,5 / 11,5.
  4. Especificidad: el lienzo escribe `.hf-page .hf-brand-footer__col a` (Main:142-143) porque `.hf-page a:not([class])` (0,2,1) le gana a `.hf-brand-footer__col a` (0,1,1) y los enlaces del pie salían con el verde del acento sobre azul oscuro. El kit tiene el mismo riesgo con cualquier hoja anfitriona.
  5. Foco: `.hf-brand-footer a:focus-visible{outline-color:var(--hf-brand-accent)}` (Main:144). El `--hf-focus` claro (`#0f766e`) sobre `#223b59` mide 2,09:1 (falla 3:1, 1.4.11/2.4.7); en oscuro `#f59e0b` mide 5,32:1. `--hf-brand-accent` sobre el fondo de marca mide 6,35:1. El kit no lo hace ni en `brand-footer` ni en `brand-bar`: hoy sus enlaces enfocados en tema claro tienen foco de 2,09:1.
  6. Cierre legal envuelto en `<div>` interno (Main:347) para centrar al ancho máximo; el kit lo hace con `max-width` en el mismo elemento y el borde superior queda sin el ancho completo.
- Stack: Blade y Astro (el pie es público); no aplica a React (la consola no lleva pie de marca).
- Contenido real del pie: "Hefesto / Ingeniería desde Chile.", columnas "Hefesto" (Plataforma, Estudio a medida, Productos), "Legal" (Términos, Privacidad, Subencargados, Seguridad), "Tus datos" ("Acceso, rectificación, supresión, oposición y portabilidad de tus datos personales (Ley N° 21.719): se piden desde Mi Hefesto…"), "© 2026 Hefesto · Ingeniería desde Chile".
- Implementación local: `portal:views/components/sitio/pie.blade.php` (otro diseño, "Hefesto Studio").

### A6. Tipografía: el tema oscuro cambia la familia a IBM Plex

- Dónde: `hefesto-ui.css:214-215` y `277-278` (`--hf-font-sans: 'IBM Plex Sans'` en oscuro; `'DM Sans'` en claro, líneas 140-141); README del kit línea 120 lo presenta como decisión ("terminal de datos"). Lienzo: Main:9 enlaza solo IBM Plex Mono/Sans por Google Fonts; no carga DM Sans, así que el modo claro del lienzo cae a `system-ui` y el modo oscuro usa Plex: la misma pantalla cambia de letra al cambiar de tema. El kit no entrega `@font-face` (no hay fuentes en el repo).
- Problemas: (a) layout shift entre temas (CLS, métrica del repo < 0,1); (b) en el portal público una marca con dos tipografías según el tema; (c) en Astro hay que cargar dos familias.
- Decisión que hay que tomar (no es un defecto con una sola respuesta): fijar una `--hf-font-sans` común a los dos temas y dejar la mono por tema, o mantener el cambio solo en sistemas "terminal". Recomendación: una familia en las páginas públicas; la identidad "terminal" queda para paneles.
- Stack: los tres.

### A7. Otros mínimos táctiles detectados en el kit (el lienzo los sube a 44px)

| Componente | Kit | Lienzo |
|---|---|---|
| `nav-item` | relleno 9px/11px, sin `min-height`, 13,5px: ≈ 36-39px de alto (`nav-item.blade.php:22`) | `min-height:44px`, 14,5px (Main:94) |
| `input` / `select` | relleno 10px/12px, 13,5px: ≈ 40px (`input.blade.php:119`, `select.blade.php:97`) | `.hf-input` `min-height:44px`, 14px (Mi:177) |
| `breadcrumb` | `min-height:24px` (`breadcrumb.blade.php:153`) | `min-height:44px` (Land:158) |
| enlaces del pie | texto inline | `min-height:44px` (Main:142) |
| `pagination` | 32x32 (`pagination.blade.php:129`) | no aparece en el lienzo |
| `tabs` | ≈ 33,5px de alto (`tabs.blade.php:95`) | no aparece en el lienzo |
| `segmented` / `.hf-seg-aplicar` | 30px, 44px solo con `pointer:coarse` (`segmented.blade.php:177,184-186`) | no aparece en el lienzo |

Criterio: 2.5.8 (24px) se cumple en todos; 44px es la regla del repo. Para tabs, pagination y segmented el lienzo no aporta evidencia: decidirlo por consistencia, no por este lienzo.

### A8. Cierre con Esc en `<details>`

- Dónde: menús del lienzo Main:205-215, Mi:271-295 (`<details class="hf-menu">`), sin JS: abrir con Enter/Espacio funciona, Esc no cierra ni devuelve el foco al `summary`.
- Criterio: 2.1.1 Teclado y patrón de menú de APG (el panel abierto debe cerrar con Esc y devolver el foco; 1.4.13 contenido al foco/hover descartable).
- Ya resuelto en el portal: `portal:js/sitio.js:151-165` (`Escape` cierra, devuelve foco a `summary`, y cada enlace cierra el menú).
- Propuesta: pieza JS mínima del kit (≈ 10 líneas, vanilla, sin Alpine) para `.hf-menu`; mismo código en Astro.
- Stack: Blade, Astro. React usa un `Modal`/menú propio (`Modal.tsx:121` ya maneja Esc).

## 3. Componentes nuevos

Para cada uno: nombre sugerido, dónde se usa, stack, estados, contenido real, WCAG, implementación local.

### B1. `site-header` (+ `menu-disclosure`)

- Nombre: `x-hefesto::site-header` (ranuras: `brand`, `nav`, `actions`, `breadcrumb`, `menu`) y `hf-menu` como pieza reutilizable (también la usa el panel, Mi:271).
- Dónde: Main:188-217, Land:218-247 (CSS: `.hf-site` Main:110-114, `.hf-menu` 102-107, `.hf-site__*`, y el cambio de modo por `@container pagina (min-width:880px)` Main:148-151). Mi:269-309 es el equivalente de panel (`.hf-ds__top`).
- Comportamiento: sticky, `min-height:64px`, franja de marca arriba (`brand-stripe`), nav en línea desde 880px del contenedor, `<details>` con panel absoluto bajo 880px; el panel móvil repite los enlaces e incluye los dos botones (Main:207-214). Dos `nav` con nombres distintos ("Principal", "Principal en teléfono"). En Land, la miga de pan se muestra en el header sobre 880px y bajo el hero en móvil (Land:225-230 / 252-257).
- Estados: rest, hover, focus (`outline` 3px `--hf-focus`), `aria-current="page"`, menú cerrado/abierto, panel abierto; no hay loading/empty/error.
- Contenido real: marca "Hefesto"; enlaces "Plataforma", "A medida", "Productos", "Precios"; botones "Ingresar" (ghost) y "Conversemos" (primary); móvil "Ingresar a Mi Hefesto".
- WCAG: 2.4.1 saltar bloques (`skip-link` ya existe en el kit); 2.4.7/2.4.11 foco no tapado: el lienzo fija `scroll-padding-top` en `html` (Main:17: 96px) y `scroll-margin-top:96px` en `<main>` (Main:219), el kit no lo hace con ningún header fijo; 2.5.8 con 44px (`.hf-site__brand` y `summary` 44px); 1.4.11 borde del `summary` con `--hf-field-border` 3,73:1; panel móvil con `--hf-overlay-border` 3,73:1 (`hefesto-ui.css:76`); 1.4.10 reflujo a 320px (`flex-wrap`).
- Stack: Blade (hoy), Astro (corte futuro; debe ser HTML + CSS + 10 líneas JS, sin Alpine), React no (la consola tiene `Marco`, `portal:js/consola/components/ui/Marco.tsx:89-164`).
- Implementación local: `portal:views/components/sitio/cabecera.blade.php:30-80` (`<details data-menu-movil>` línea 63, conmutador de tema líneas 55-59 y 71-75, selector de idioma 45-53). Es una cabecera con otro diseño y otras clases, pero la lógica (idioma por URL, `aria-current`, `details`) es reutilizable.

### B2. `icon-button` con contador

- Nombre: `x-hefesto::icon-button` (props `label`, `count`, `haspopup`, `expanded`).
- Dónde: Mi:170-173 (CSS), Mi:304-308 (campana con contador "2"), Mi:308 (avatar como botón de cuenta, `aria-haspopup="menu"`, `aria-expanded="false"`). Kit: no existe (`.hf-ds__burger` en `dashboard-shell.blade.php:33` es una pieza privada de 44px sin contador).
- Estados: rest, hover (`--hf-surface-2` + borde `--hf-border-2`), focus (hereda `outline`), active, `aria-expanded` abierto, `disabled`; contador: 0 (se oculta), 1-99, "99+".
- Contenido real: `aria-label="Avisos, 2 sin leer"` con contador visual `aria-hidden` (Mi:306), `aria-label="Cuenta de Carolina Muñoz"` con iniciales "CM".
- WCAG: objetivo 44x44 (`min-width/min-height`, Mi:170); 4.1.2 el nombre accesible incluye el número (el contador visual está oculto para no leerlo dos veces); 1.4.3 contador `--hf-on-accent` sobre `--hf-accent` a 10,5px: 5,47:1 claro / 8,95:1 oscuro; 1.4.11: el hover con `--hf-border-2` sobre superficie da 1,61:1 / 1,90:1 pero el icono (16,87:1) es el portador, y el borde en reposo es transparente: aceptable para un icono sin relleno, no para un botón con borde visible. Si el botón lleva borde en reposo debe usar `--hf-field-border`.
- Stack: Blade, Astro (poco), React (la consola no tiene `IconButton`; el panel de Mi Hefesto lo necesita porque es Inertia).
- Implementación local: ninguna.

### B3. `passkey-prompt`

- Nombre: `x-hefesto::passkey-prompt` (props `rol`, `onCreate`, `onDismiss`; estado `idle|creating|error|done`).
- Dónde: Mi:194-201 (CSS), Mi:322-333 (HTML). `<section class="hf-card hf-passkey" aria-labelledby>`, `border-left:3px solid var(--hf-info-border)`.
- Variantes y estados: recomendada (la del lienzo), obligatoria (sin botón "después"), dispositivo no compatible (ocultar o texto alternativo), `creating` (botón `aria-busy` + texto de estado `role="status"`), `error` (alerta con reintento, igual que Mi:435-442), `done` (se reemplaza por confirmación), "Recordármelo después" persistido.
- Contenido real: badge "Recomendado para Dueña" (sic, tal cual está en el lienzo), título "Protege tu cuenta con una llave de acceso", texto "Entra con la huella, el rostro o el PIN de tu dispositivo, sin contraseña que se pueda robar. La huella nunca sale de tu equipo.", botones "Crear llave de acceso" y "Recordármelo después". Corregir el texto del badge antes de implementar ("Recomendado para la dueña" o el rol real).
- WCAG: 1.4.11 borde izquierdo `--hf-info-border` (Mi:195) sobre superficie: claro 6,32:1 (pasa); OSCURO `#1e3a5f` sobre `#111620` = 1,57:1 (FALLA 3:1; el borde de tarjeta no es la única señal porque hay título, icono y badge, pero el acento lateral desaparece en oscuro). Corrección: usar `--hf-info-fg` (`#3b82f6`, 4,92:1) para la franja. Mismo problema en los demás `--hf-*-border` oscuros (p. ej. `--hf-ok-border` `#166534` = 2,54:1): son bordes de `badge`/`alert` y deben revisarse con la misma vara. Icono `--hf-info-fg` sobre `--hf-info-bg` 5,45:1 / 4,75:1; 3.3.8 Autenticación accesible: la llave de acceso es el mecanismo accesible (sin prueba cognitiva); 4.1.3 estado anunciado; WebAuthn exige HTTPS y gesto del usuario.
- Stack: React/Inertia (Mi Hefesto lo necesita; lógica WebAuthn en cliente), Blade solo como maqueta del paquete.
- Implementación local: ninguna (`passkey`/`webauthn` no aparecen en `portal:resources`, `routes` ni `app`). Hay MFA en `portal:views/livewire/verificar-mfa.blade.php`.

### B4. `pricing-card`

- Nombre: `x-hefesto::pricing-card` (props `label`, `value`, `note`, `featured`, `aPedido`, ranura `action`).
- Dónde: Land:190-201 (CSS), Land:311-331 (HTML, versión "A cotizar"). Estructura: tarjeta con `border-top:3px solid var(--hf-accent)`, etiqueta en mayúsculas, valor 32px/800, nota, botón a ancho completo.
- Estados/variantes: precio fijo ("$ 29.990 al mes" con moneda), "A cotizar / a pedido" (el del lienzo), destacado (plan central), con período de prueba, no disponible (registro sin respuesta: el portal muestra `role="status"` en lugar de inventar precios), cargando (esqueleto), CTA deshabilitado si el registro está cerrado.
- Contenido real: "Panel ARCOP", "A cotizar", "Valor mensual + IVA, según la instalación.", botón "Quiero evaluar el Panel ARCOP". Lista asociada "Para cotizar te preguntaremos" (Land:317-322).
- WCAG: 1.4.3 etiqueta `--hf-muted` sobre superficie 6,28:1 / 5,25:1; borde superior `--hf-accent` 5,47:1 / 8,43:1; la información del precio nunca va solo por color; 1.4.4 reflujo/zoom con `flex-wrap` (`flex:1 1 320px`).
- Stack: Blade (landing), Astro (precios públicos). Datos del precio SIEMPRE desde el registro (regla del portal: `planes.blade.php:4-9`), nunca escritos a mano.
- Implementación local: `portal:views/components/sitio/planes.blade.php:12-64` (`plan-card`, `featured`, `aPedido`, días de prueba, fallback "no disponibles") y `portal:views/sitio/partials/plans.blade.php:8-18`. Es la referencia funcional; el kit aporta el marco visual.

### B5. `feature-grid` y `step-cards`

- Nombre: `x-hefesto::feature-grid` (ítem con `letter|icon`, `title`, `text`) y `x-hefesto::step-cards` (lista `<ol>` con número).
- Dónde: Land:178-189 (CSS "falta en el kit: feature-grid"), Land:288-297 (derechos A/R/S/O/P), Land:300-309 (4 pasos). Variante relacionada `hf-ways` (Main:166-175, 241-272): dos tarjetas de entrada con tile, etiqueta "01 / Hefesto Plataforma", lista con checks y CTA, `margin-top:auto` para alinear el botón.
- Estados: rest, hover opcional (`.hf-card:hover` ya sube la sombra), tarjeta enlace (las de `hf-ways` no son enlaces completos: el CTA es el único destino).
- Contenido real: "A Acceso: Saber qué datos suyos tienes y para qué los usas.", "R Rectificación", "S Supresión", "O Oposición", "P Portabilidad"; pasos "01 Recibir la solicitud", "02 Verificar a quien pide", "03 Responder con fundamento", "04 Dejar registro".
- WCAG: tile de la letra `--hf-accent` sobre `--hf-accent-soft` 5,25:1 / 7,60:1; texto secundario 14px `--hf-muted` 6,28:1; marcado semántico `ul`/`ol` (el lienzo usa `<ul>` y `<ol>`, no `div`); decorativos con `aria-hidden`; orden numérico visible y no solo por color.
- Stack: Blade, Astro. No React.
- Implementación local: `portal:views/sitio/partials/process.blade.php`, `portal:views/sitio/partials/platform.blade.php` (otro diseño).

### B6. `cta-band`

- Nombre: `x-hefesto::cta-band` (ranuras `title`, `text`, `actions`).
- Dónde: Main:180-182 (CSS), Main:300-309. Es un `hf-card` con fondo `--hf-surface-2`, flex que envuelve.
- Estados: único; con una o dos acciones.
- Contenido real: "¿Tienes una idea que merece tomar forma?" / "Cuéntanos qué necesitas. Te respondemos con alcance y precio antes de empezar." / botones "Conversemos" y "Ya tengo cuenta".
- WCAG: texto `--hf-muted` sobre `--hf-surface-2` 5,81:1 claro / 4,84:1 oscuro (el más justo de la lista: no bajar `--hf-muted` ni oscurecer el fondo de la banda); encabezado `h2` (no `div`).
- Stack: Blade, Astro. Los CTA de Mi Hefesto son botones normales.
- Implementación local: `portal:views/maquetas/componentes/cta.blade.php` es OTRA cosa (sección de maquetas para clientes del Estudio, no del sitio).

### B7. `accordion` sobre `<details>` nativo

- Nombre: `x-hefesto::accordion` con modo `native` (sin Alpine) o componente nuevo `faq`.
- Dónde: Land:202-212 (CSS), Land:336-349 (3 preguntas). Kit: `accordion.blade.php` y `accordion-item.blade.php` YA EXISTEN (ítems con Alpine `x-data`, `x-show`, `aria-expanded`), no hay que crear otro; falta la variante nativa.
- Por qué: en la landing pública y en Astro no se carga Alpine/Livewire (regla del repo: Alpine viene dentro de Livewire y no se instala aparte). `<details>` da teclado, foco y estado sin JS; `summary` es el control.
- Estados: cerrado, abierto (chevron rota 180°, `[open]`), hover, focus (`outline` interior `-3px`), `prefers-reduced-motion` (la transición del chevron; el kit usa `--hf-dur` que ya baja a 0, `hefesto-ui.css:349-352`), varios abiertos a la vez (nativo permite; `name` en `<details>` da modo exclusivo).
- Contenido real: "¿Qué significa que esté en piloto?", "¿Hefesto certifica que cumplo la ley?" ("No. El Panel ARCOP es una herramienta técnica…"), "¿Qué proveedores tratan los datos de las solicitudes?" (con enlaces a `/legal/subencargados` y `/legal/privacidad`).
- WCAG: 2.5.8/44px: `min-height:52px` en la cabecera (Land:205); 1.4.3 texto del cuerpo 14,5px `--hf-muted` 6,28:1 / 5,25:1; 4.1.2 `summary` expone expandido/colapsado de forma nativa.
- Stack: Blade y Astro (el caso de uso real). React: Radix/propio, no nativo.
- Implementación local: `portal:views/sitio/partials/faq.blade.php:21-28` (`<details>` + `<summary>`). Mismo patrón.

### B8. `app-footer`

- Nombre: `x-hefesto::app-footer` (variante compacta del pie, para el área privada).
- Dónde: Mi:221-223 (CSS), Mi:449-457. `border-top`, fondo superficie, una línea de enlaces; enlaces con `min-height:44px`.
- Contenido real: "© 2026 Hefesto", "Privacidad", "Subencargados", "Términos", "Mis datos (Ley N° 21.719)".
- WCAG: 13px `--hf-muted` 6,28:1 / 5,25:1; enlaces 44px; `<footer>` landmark; el enlace "Mis datos" cumple el acceso a derechos ARCOP (Ley 21.719) desde cualquier pantalla.
- Stack: React/Inertia (Mi Hefesto), y Blade para el paquete. Distinto de `brand-footer` (que es el de la web pública).
- Implementación local: ninguna en la consola (`Marco.tsx` no tiene pie).

### B9. Selector de tema sin servidor

- Nombre: `x-hefesto::theme-switcher` (o modo `client` de `selector-tema`) y su par React.
- Dónde: el lienzo no tiene control de tema (el tema es una prop del canvas, Main:352-356, y se aplica con `data-hf-theme` y `data-theme` en `.hf-page`, Main:185). Evidencia indirecta: los tres artboards se diseñan en claro y oscuro.
- Kit hoy: `selector-tema.blade.php` requiere Alpine, una ruta POST con CSRF, cookie leída en servidor y `theme` en el armazón (comentario líneas 15-35). Eso es inviable en Astro estático y en la landing pública sin sesión.
- Portal hoy: `portal:js/sitio.js:66-100` (conmutador `data-tema-opcion`, `aria-pressed`, localStorage `hefesto-tema`, atributo `data-tema` en `<html>`; el kit usa `data-hf-theme`), con grupos `hidden` hasta que carga el JS (`cabecera.blade.php:55,71`); React: `SelectorDeTema.tsx` (radiogroup APG, flechas, "✓" además del color).
- Propuesta: un único contrato `data-hf-theme` + `localStorage` (sin servidor) y `prefers-color-scheme` por defecto (`hefesto-ui.css:167`); script pequeño en el `<head>` con `nonce` para evitar parpadeo (el kit descarta esto por la CSP, `selector-tema.blade.php:19-22`: hay que decidir entre parpadeo o un script con nonce; el portal evita el script en línea porque carga `sitio.js` externo).
- Estados: Sistema/Claro/Oscuro, elegido (`aria-pressed` o `radio`), sin JS (oculto, manda el sistema), guardando (no aplica sin servidor).
- WCAG: 1.4.1 el elegido lleva "✓" o `aria-checked`, no solo color; 2.5.8; 4.1.2; `prefers-reduced-motion` irrelevante.
- Stack: Blade/Astro (JS plano), React (`SelectorDeTema.tsx` ya cumple).

### B10. `hero` y escala tipográfica pública

- Nombre: `x-hefesto::hero` + tokens `--hf-fs-display`, `--hf-fs-h1`, `--hf-fs-h2`, `--hf-fs-lead`.
- Dónde: Main:153-163 (CSS) y 220-239; Land:166-175 y 250-286.
- Valores del lienzo: Main h1 `clamp(40px,6vw,72px)`, `line-height:1.02`, peso 800, `letter-spacing:-.03em`; texto de apoyo 18px, `max-width:56ch`; Land h1 `clamp(34px,4.6vw,56px)`, texto 17,5px, `max-width:60ch`; títulos de sección `clamp(26px,3vw,32px)` (Main:165) y `clamp(24px,3vw,30px)` (Land:177); `hf-ph h1` de panel `clamp(24px,3vw,30px)` (Mi:183). El kit solo define radios, sombras y duraciones; no define escala tipográfica.
- Estados: con panel de datos (`.hf-facts`, Main:159-163 / `dl` en tarjeta) o con vista previa (Land:269-283 figura con tabla de ejemplo marcada "Vista ilustrativa"); sin CTA secundario; con migas.
- Contenido real: "Forjamos tu siguiente versión.", "Sistemas para hacer crecer tu negocio. Diseño e ingeniería para transformar lo que imaginas en herramientas que puedes usar.", CTAs "Explorar la plataforma" / "Forjar mi proyecto"; hechos: "Plataforma por suscripción", "Proyectos a medida", "Experiencia +8 años".
- WCAG: 1.4.4 y 1.4.10 reflujo con `clamp` y `flex-wrap`; 1.4.8 (AAA) medida ≤ 80ch (56ch/60ch, bien); 2.4.6 un único `h1` por página; LCP < 2,5s: texto, sin imagen obligatoria (el hero del portal usa canvas three.js y logo en imagen: `portal:views/sitio/partials/hero.blade.php:12-42`); datos de "vista ilustrativa" declarados en `<caption>` (Land:273).
- Stack: Blade, Astro. No React.
- Implementación local: `portal:views/sitio/partials/hero.blade.php` (otro diseño con forja three.js).

## 4. Otras piezas del lienzo sin equivalente en el kit (menores)

- `section-header` (eyebrow + título `h2` + bajada + contador): `.hf-th` Main:176-179 y 274-282 ("5 productos"); y `.hf-sec` / `.hf-sec__title` (Main:164-165). El kit tiene `page-header` (panel), no el de sección pública.
- `check-list` (`hf-checks`, Main:172-175): lista con icono de visto en `--hf-ok-fg`; el icono es decorativo, el texto lleva el sentido.
- `fact-list` (`hf-facts`, Main:159-163): `<dl>` en tarjeta.
- Disclosure de panel (`hf-ds`, `dashboard-shell`): el lienzo cambia el layout con `container-type:inline-size` en `.hf-page` y `@container pagina (...)` (Main:18, 148-151; Mi:224-232) en vez de media queries. Es un ajuste de arquitectura CSS: funciona igual en Blade/Astro y se comporta bien dentro de un iframe o un panel; el kit hoy usa media queries. Decidirlo una vez para todos los componentes responsivos.
- `.hf-field` con etiqueta oculta en móvil (Mi:229-231) para el selector de negocio: patrón de "etiqueta solo visible por encima de 560px"; el `label` sigue en el árbol (WCAG 3.3.2 / 2.5.3).
- `hf-skel` (Mi:361 fila de carga) y `hf-alert` (Mi:435) ya existen en el kit (`skeleton.blade.php`, `alert.blade.php`); el lienzo solo los combina bien: fila con `aria-busy="true"` y `<span class="hf-sr">Cargando un sistema</span>`.

## 5. Contraste: hoja de resultados clave

| Medición | Claro | Oscuro | Criterio |
|---|---|---|---|
| Ghost, borde actual `--hf-border` / hover `--hf-border-2` sobre superficie | 1,28 / 1,61 | 1,43 / 1,90 | 1.4.11 (falla) |
| Ghost con `--hf-field-border` sobre superficie / `surface-3` | 3,73 / 3,22 | 3,74 / 3,24 | 1.4.11 (pasa) |
| Danger hover: `#fff` sobre `--hf-danger-fg` | 6,34 | 3,76 | 1.4.3 (falla en oscuro) |
| Disabled: `--hf-muted` sobre `--hf-surface-3` | 5,41 | 4,55 | exento; legible |
| Foco `--hf-focus` sobre superficie / `surface-3` | 5,47 / 4,71 | 8,43 / 7,31 | 1.4.11 |
| Primario `--hf-on-accent` sobre `--hf-accent` / hover | 5,47 / 7,58 | 8,95 / 6,03 | 1.4.3 |
| `--hf-muted` sobre `surface-2` (banda CTA) | 5,81 | 4,84 | 1.4.3 |
| `--hf-hint` sobre `surface-3` | 4,55 | 4,67 | 1.4.3 |
| Marca: `#e8f1f2` / `#fff` / `#d9e6e8` / `--hf-brand-accent` sobre `#223b59` | 9,95 / 11,43 / 8,94 / 6,35 | igual (invariante) | 1.4.3 |
| Marca: pie legal `.7` (kit) / `.85` (lienzo) | 5,29 / 6,95 | igual | 1.4.3 |
| Franja de marca ember / oro / acero sobre blanco | 2,91 / 1,95 / 7,52 | acero sobre `#111620`: 2,41 | decorativa; el texto la acompaña |

## 6. Orden de trabajo recomendado

Primero, correcciones de accesibilidad sobre componentes que ya existen (cada una es un cambio chico y los demás ítems dependen de ellas):

1. **button**: `:disabled`/`aria-disabled` (A1) y `min-height:44px` en md/lg con excepción documentada para sm (A2). Añadir `--hf-on-danger` y arreglar el hover danger en oscuro (A3).
2. **button ghost**: borde `--hf-field-border` (A3).
3. **data-table**: `--hf-row-stripe` con los cinco estados, selector que cubra `th`/`td`, respaldo de impresión para todos los estados (A4).
4. **Tokens de marca sobre fondo oscuro**: `--hf-brand-on-dark` (+ strong y divisor) y reescribir `brand-footer` / `brand-bar` con ellos, encabezados `h2`, enlaces 44px, foco con `--hf-brand-accent` (A5).
5. Decisión de tipografía: una familia sans en los dos temas, o formalizar el cambio (A6). Sube de prioridad porque afecta el CLS de toda la web pública.
6. Mínimos de 44px de `nav-item`, `input`, `select`, `breadcrumb` (A7) y cierre con Esc de los `<details>` (A8).

Después, los componentes que necesitan las pantallas siguientes, en este orden (de lo que más pantallas desbloquea a lo menos):

7. `site-header` + `hf-menu` (B1): desbloquea la portada y toda página pública, y arrastra A8.
8. `cta-band` (B6) y `feature-grid`/`step-cards` (B5): son solo CSS + marcado, sin comportamiento.
9. `pricing-card` (B4): la lógica de precios ya existe en el portal; el kit aporta el marco.
10. `accordion` nativo (B7).
11. `icon-button` con contador (B2) y `app-footer` (B8): Mi Hefesto, Inertia/React.
12. `passkey-prompt` (B3): depende del flujo WebAuthn del backend, que hoy no existe en el portal; medir antes el borde `--hf-info-border` en oscuro.
13. Selector de tema sin servidor (B9) y `hero` con escala tipográfica (B10).

Fuera de alcance de este informe: implementar, tocar tokens o publicar el bundle (`ds-bundle/_ds_needs_recompile` existe: tras cambiar `hefesto-ui.css` hay que recompilar). No se midió en navegador; los tamaños son derivados del CSS.
