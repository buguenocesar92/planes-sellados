# Cruce lienzo 3C vs kit `hefesto-laravel-ui` (12 piezas)

Solo lectura, 2026-12-01. Lienzo: `~/Dev/reports/personal/lienzo-3c-20261201/gen/` (`forms.css`, `app.css`, `kit.css`, `*.tpl`).
Kit: `~/ai-worktrees/_lectura-hefesto-laravel-ui` en origin/develop, `resources/views/components/*.blade.php` y
`resources/css/hefesto-ui.css`. Spec multistack leída en `origin/feature/docs-claude-kit-multistack-spec`.

## Hallazgos que cambian la lectura

1. **El lienzo usa otra paleta, no la del kit.** `kit.css` del lienzo (líneas 10-32) define coral sobre casi negro y crema. El
   `hefesto-ui.css` de develop es teal/ámbar (`--hf-accent` `#0f766e` en claro, `#f59e0b` en oscuro, líneas 91 y 191). El borrador
   `plan-ui-dialogos-paridad.md` ya avisa que la paleta del kit está cambiando. Nada de la paleta del lienzo se porta al kit: va por la entidad.
2. **El diálogo del lienzo no es un `<dialog>`.** `forms.css:46-57` es una maqueta estática (`.hf-stage`, `.hf-dialog` son `div`).
   Lo de `showModal()` solo existe como nota en `ArcopAutoservicio.tpl:283`. La sesión no probó foco ni inercia.
3. **`x-hefesto::field` no es lo que parece.** `field.blade.php` es una envoltura de la `filter-bar` (etiqueta en mayúsculas de 11 px). El
   campo completo del lienzo ya lo cubren `input`, `textarea`, `select`, `checkbox` y `radio-group`.
4. **Ya hay borradores que tocan esto**, en `~/Dev/reports/personal/hefesto-laravel-ui-planes-borrador/`: `plan-kit-tacto-44.md`
   (botón; deja `checkbox`, `radio-group`, `accordion` y `switch` fuera, líneas 509-510), `plan-ui-dialogos-paridad.md` y
   `diagnostico-modales-y-contraste.md` (§D: el modal no está en ninguna ola y la decisión de `<dialog>` está pendiente de César).
   Este cruce no los duplica.

## Pieza por pieza

### 1. Campo con etiqueta arriba, ayuda, contador y error escrito — B

- Lienzo: `forms.css:16-26` (`.hf-fld`, `__label` 14.5 px, `__hint`, `.hf-counter`, `__err` con icono, `[aria-invalid]`); uso en `ArcopAutoservicio.tpl:125-126`; `.hf-input` con `min-height:44px` en `app.css:24`.
- Kit:
  - `input.blade.php` (props `label, name, type, error, hint, icon, required, requiredText, requiredTextVisible`): etiqueta arriba con `for`, ayuda y error con id propio, `aria-describedby`, `aria-invalid`, región `role="status"` desde el primer render, error con icono (`:139-144`).
  - `textarea.blade.php` (prop `maxlength`, contador `:105-124`): contador y aviso al cruzar umbral, más completo que el del lienzo, que es texto fijo.
  - Contraseña: `input-password.blade.php`.
- Falta, lo mínimo:
  - (a) Alto de 44 px: el `style` del input da relleno 10 px y fuente 13.5 px, unos 40 px. Va con la densidad global (`kit-tokens-base`) como `min-height: var(--hf-target-min)`. Un `@media (pointer: coarse)` en clase, como hace `plan-kit-tacto-44.md`.
  - (b) Tamaños de texto: etiqueta 12.5 px, ayuda y error 11.5 px, contra 14.5 / 13 / 13.5 px del lienzo. Se resuelve con el token de densidad, no con una prop nueva.
  - (c) `maxlength` con contador en `input`: solo si una pantalla lo pide; el lienzo lo usa únicamente en textarea, que ya lo tiene.
  - (d) La parte del error por Livewire va en `plan-ui-campos-sin-ceremonia.md`.
- Cómo usarlo hoy: `<x-hefesto::textarea name="detalle" label="…" hint="…" :maxlength="1000" :error="$errors->first('detalle')" required>`; `<x-hefesto::input … :error=…>`.

### 2. Grupo radio / casilla de 44 px — B

- Lienzo: `forms.css:29-36` (`.hf-choices` en grilla, `.hf-choice` tarjeta con borde y `:has(input:checked)`, `min-height:44px`; `.hf-check` 44 px, input de 20 px).
- Kit:
  - `radio-group.blade.php`: fieldset y legend nativos, `options` con `label` y `description`, `inline`, `hint`, `error`, `required`. Pero `min-height:24px` (`:145`) y radio de 18 px (`:150`).
  - `checkbox-group.blade.php`: mismo contrato. `checkbox.blade.php`: zona `.hf-checkbox-hit` de 24x24 (`:173`) y fila sin alto mínimo.
- Falta, lo mínimo:
  - Alto de la fila a `max(24px, var(--hf-target-min))`, con 44 en `pointer: coarse` y en el modo terreno. Es el mismo mecanismo que `plan-kit-tacto-44.md` (que deja estos tres fuera).
  - Variante opcional `variant="card"` en `radio-group` y `checkbox-group` (opción con borde, `:has(:checked)`). El lienzo la usa en ARCOP (derechos, tipo de entrega). Como el estado seleccionado ya lo da el control nativo, el color no es el único portador.
- Uso hoy: `<x-hefesto::radio-group name="derecho" label="…" :options="[…=>['label'=>…,'description'=>…]]" required>`.

### 3. Bloque de datos de solo lectura — B

- Lienzo: `forms.css:38-41` (`.hf-ro`, `dl` en grilla `auto-fit`, borde punteado, fondo `--hf-surface-2`), usado en `ArcopAutoservicio.tpl:140-144`.
- Kit: `description-list` (props `label, stacked`) y `description-item` (props `label, mono, empty`; `—` más texto para el lector cuando no hay dato). Rejilla de dos columnas desde 40 em, `dt`/`dd` hijos directos, mono tabular con `mono`, sin dato accesible.
- Falta, lo mínimo: una variante `variant="boxed"` (o `tone="readonly"`) en `description-list`: borde punteado, fondo `surface-2`, padding, columnas `auto-fit`. Es CSS en el `@once` del componente, sin prop de datos.
- Observación: el lienzo envuelve cada par en un `<div>` dentro del `<dl>`. Es HTML válido, pero el kit exige `dt`/`dd` directos y lo cubre con pruebas; migrar al componente del kit y no copiar el marcado.
- Uso hoy: `<x-hefesto::description-list label="Identidad verificada"><x-hefesto::description-item label="Titular">…</x-hefesto::description-item>…</x-hefesto::description-list>`; el contenedor visual lo da `x-hefesto::card`.

### 4. Badge con icono (el estado no va solo en color) — B

- Lienzo: `forms.css:12-14` (`.hf-badge--ico::before{display:none}`, `svg` de 12 px); usado en toda la tabla de sesiones y de auditoría, p. ej. `SeguridadCuenta.tpl:88,98,158,218-222` y `ArcopAutoservicio.tpl:165,223-226`.
- Kit: `badge.blade.php`, props `tone` (`neutral|ok|warn|danger|info`) y `dot` (punto de color). Solo hay punto, que es color puro y no cumple 1.4.1 si el texto no basta.
- Falta, lo mínimo: prop `icon` (nombre del componente `Icon` de la primera ola: `check`, `alerta`, `reloj`, `info`, `x`) o un slot `icon`; con `icon` el punto no se emite. Aviso: el texto del slot es obligatorio y el icono lleva `aria-hidden="true"`. Un icono por tono por defecto (`ok`→check, `warn`→alerta, `danger`→x/alerta, `info`→info, `neutral`→ninguno) hace que el uso sea `<x-hefesto::badge tone="ok" icon>Activa</x-hefesto::badge>`.
- El lienzo ya usa el vocabulario `ok, info, neutral, warn, danger` del que habla la spec §6 (Badge y franja de fila).
- Ola: primera, carril «Básicos» (Badge). Ahí el cambio es gratis; después hay que remigrar.

### 5. Diálogo modal (`<dialog>` nativo con `showModal`) — A en uso, B en un extra

- Lienzo: `forms.css:46-57` más el marcado de `ArcopAutoservicio.tpl:255-283` (icono en baldosa de peligro, lista con iconos `.hf-ilist`, campo «escribe SUPRIMIR», casilla de entendimiento, botón deshabilitado hasta que se cumpla).
- Kit: `modal.blade.php` (props `title, maxWidth, role (dialog|alertdialog), dismissable, describedby, initialFocus ('cancelar' o selector), cancelLabel`; slots `trigger`, `footer`).
  - Hoy: Alpine con `x-data { open }`; `x-trap.inert.noscroll` (plugin Focus) atrapa foco, bloquea el scroll y devuelve el foco; Escape cierra (`:159`); `role="dialog|alertdialog"` y `aria-modal="true"` (`:161-162`); teletransportado a `<body>`; abre por evento de navegador `hf-modal-open` y cierra con `hf-modal-close`; fondo con `.hf-modal__veil`, `z-index:200` (`:243-246`).
  - `alertdialog` ya apunta `aria-describedby` al cuerpo, sin cierre por fondo y con foco en Cancelar.
- Cómo se usa lo que pide el lienzo: `<x-hefesto::modal id="suprimir" title="¿Solicitar la supresión…?" role="alertdialog" :dismissable="false" initial-focus="#confirma">` y en el `footer` solo la acción. Foco inicial en un selector: ya soportado.
- Falta, lo mínimo: (a) la puerta «escribe la palabra y marca la casilla» existe solo dentro de `ajustes-cuenta` (`dangerWord`); conviene extraerla a un `confirm-word` reutilizable o a una prop `confirmWord` del modal que habilite el botón con `aria-disabled` y `aria-describedby`; (b) baldosa de icono en la cabecera (prop `icon` + `tone`, es CSS).
- Pieza `.hf-ilist` (lista con viñeta de icono, `forms.css:42-45`) no está en las 12 y no existe en el kit; es un listado pequeño, ver «Piezas fuera de las 12».

**Si migrar a `<dialog>` (sin decidir).** Las brechas ya están en `diagnostico-modales-y-contraste.md` §D (decisión de César pendiente).
- Pro: capa superior real (sin `z-index` ni teletransporte a `body`, que el propio `popover.blade.php:60-62` llama frágil bajo Livewire), fondo inerte de verdad, Esc y devolución de foco del navegador, `::backdrop`; quita la dependencia del plugin Focus de Alpine.
- Pro: convergencia con los cinco stacks y con los repos que ya usan `<dialog>` (ordenia y arcop, según el diagnóstico).
- Contra: `toast-host` (`z-index:300`) y `sesion-guardia` (`z-index:1000`) quedarían bajo la capa superior y también inertes; hay que moverlos a un popover o a otro `<dialog>`.
- Contra: Livewire al remorfear puede perder el estado «abierto» del `<dialog>` (hace falta `wire:ignore.self` o reabrir con `showModal()` tras el morph); hay que volver a escribir las pruebas del banco (hoy miden `x-trap`).
- Contra: sigue haciendo falta JS mínimo (`showModal()`, cierre por clic en el fondo y bloqueo de scroll con `:has(dialog[open])`), y los diálogos apilados dependen del orden de apertura. Sin decidir: no cambia el contrato de props, así que se puede hacer sin romper a los consumidores.

### 6. Fila de ajustes — C

- Lienzo: `SeguridadCuenta.tpl:18-26` (`.hf-set`, `.hf-set__row`, baldosa de icono 40 px, bloque de texto `h3` + `p`, estado y acciones a la derecha); marcado en `:84-110`.
- Kit: nada equivalente. `ajustes-cuenta` es una pantalla entera (pestañas, sesiones, zona de peligro). `record-item` tiene franja de tono, folio y `actions`, pero no baldosa de icono ni badge, y su semántica es «registro de una lista». `switch.blade.php` es el control, no la fila.
- Pieza: `<x-hefesto::setting-row>` y `<x-hefesto::setting-list>`.
  - Props: `title`, `description`, `icon` (nombre del `Icon`), `tone`.
  - Slots: `status` (un `badge` con icono), `actions`.
  - Estados: normal, con aviso (`tone="warn"`), deshabilitada (`aria-disabled`).
  - Accesibilidad: la lista es un `<ul role="list">` (misma corrección WebKit que `record-list`); el título es un encabezado del nivel que pase el anfitrión (prop `heading="h3"`); el icono es `aria-hidden`; los botones de `actions` son `x-hefesto::button`; área táctil 44 px según densidad.
- Ola: la primera «estados + formularios + formato chileno» de las siguientes (spec, decisión 8). No está en la primera ni la segunda.

### 7. Bloque de códigos de respaldo (copiar y descargar) — C

- Lienzo: `SeguridadCuenta.tpl:27-31` y `:112-135` (`.hf-codes`, `ol` con `aria-label`, número en `span aria-hidden`, alerta «Guárdalos ahora», botones «Copiar códigos» y «Descargar .txt»; los botones son maqueta sin comportamiento).
- Kit: nada. `otp-input` es para escribir un código, no para mostrarlos. Sí existen `alert`, `button`, `announcer` (anuncio al lector) y `toast-host`.
- Pieza: `<x-hefesto::backup-codes :codes="$codes" filename="codigos-respaldo.txt">`.
  - Props: `codes` (lista de cadenas ya generadas por el servidor), `label` (nombre accesible), `filename`, `copyLabel`, `downloadLabel`, `warning` (slot o texto; por defecto «No volverás a verlos»).
  - Estados: mostrado una vez, copiado (anuncia «Copiados» por `announcer`, no solo cambia el icono), descargado, y vacío (no emite nada).
  - Accesibilidad: `ol` con nombre, numeración `aria-hidden`, botones con foco visible y texto; sin `user-select:none`.
  - Seguridad: los códigos se dibujan solo en esa respuesta y no pasan por `localStorage`, logs ni query string; `Cache-Control: no-store` en la página; la descarga se arma en el cliente con `Blob` (sin ruta de servidor que los reexponga) y el JS va con el nonce del kit; el servidor guarda solo el hash. La prueba tiene que fijar que el marcado no lleva los códigos en un atributo `data-*` ni en una expresión Alpine (LECCIONES: texto del anfitrión nunca dentro de `x-data`).
- Ola: «estados + formularios», junto a seguridad de cuenta. Esfuerzo M por el JS más las pruebas de seguridad.

### 8. Marca «DATO PENDIENTE» — B (o C chica)

- Lienzo: `CentroDeConfianza.tpl:34-35` (`.hf-pend`: mono, color `warn-fg`, fondo `warn-bg`, borde punteado `warn-border`), 17 apariciones en la misma plantilla (`:141-165`).
- Kit: `badge tone="warn"` da color y fuente, pero sin borde punteado ni texto fijo.
- Ajuste mínimo: prop `variant="pending"` en `badge` (borde punteado, sin punto ni icono) con texto por defecto «DATO PENDIENTE» si el slot va vacío. Es la marca de gobierno de contenido: lleva el texto escrito, el color es el tercer canal.
- Propuesta de control: una prueba o `check.py` que falle el build de producción si queda una marca (el lienzo ya tiene `check.py`, no revisado a fondo). Es lo importante, porque Ley 21.719 pide que el centro de confianza no publique datos sin confirmar.
- Ola: la de Badge (primera) como variante; S.

### 9. Índice de página — C

- Lienzo: `CentroDeConfianza.tpl:21-26` (`.hf-toc`, `ol` con enlaces numerados a anclas, grilla `auto-fit`, alto 56 px) y marcado `:121`.
- Kit: `breadcrumb`, `tabs-ruta`, `nav-*`, `skip-link`. Nada de índice dentro de la página.
- Pieza: `<x-hefesto::page-index label="En esta página" :items="[['href'=>'#practicas','label'=>'Prácticas'],…]">`.
  - `nav aria-label` con `ol`; número generado por CSS (`counter`), no en el texto; `href` solo a ancla (`#…`), validado, para no abrir redirecciones; cada ancla destino necesita `scroll-margin-top` (el lienzo lo resuelve con `scroll-padding-top:72px`, `app.css:1`).
  - Estados: enlace, foco visible, `aria-current="location"` si se activa seguimiento al desplazar (opcional, con JS; sin él funciona).
  - Alto 44 px mínimo. Es Blade puro: sirve a la capa 1 (landing SEO) sin Alpine.
- Ola: no está en ninguna. Propongo un lote «páginas de contenido público» (índice, grilla de características, FAQ) tras la segunda ola.

### 10. Grilla de características — C

- Lienzo: `CentroDeConfianza.tpl:27-33` (`.hf-feats` en grilla, `.hf-feat` tarjeta con baldosa de icono, `h3`, texto); marcado `:140-143`. La grilla de derechos de ARCOP (`ArcopAutoservicio.tpl:18-29`, `.hf-rights`) es una variante con letra en vez de icono y pie con plazo.
- Kit: `card` y `kpi`, nada de grilla ni baldosa.
- Pieza: `<x-hefesto::feature-grid>` con `<x-hefesto::feature icon="…" title="…" heading="h3">`.
  - Props de `feature`: `icon` o `mark` (letra), `title`, `heading` (nivel); slot: cuerpo; slot opcional `footer` (el plazo de ARCOP).
  - Lista `ul role="list"`; columnas por `minmax(min(100%,250px),1fr)`; alturas iguales; baldosa decorativa (`aria-hidden`).
  - Sin estados interactivos (no es un enlace); si lleva `href`, el título es el enlace y toda la tarjeta no es clicable aparte.
- Ola: lote de contenido público; S.

### 11. Lista de documentos — A

- Lienzo: `CentroDeConfianza.tpl:47-52` (`.hf-docs`, `.hf-doc`: nombre y descripción a la izquierda, badge o marca pendiente y enlace a la derecha); marcado `:227-230`.
- Kit: `record-list` y `record-item` cubren la estructura: `role="list"`, `title` (enlace con `href`), `meta`, slot `actions`, y `tone` es opcional (sin él no hay franja). Texto del estado siempre emitido.
- Cómo usarlo:
  ```blade
  <x-hefesto::record-list label="Documentos legales">
    <x-hefesto::record-item href="/privacidad.pdf">
      <x-slot:title>Política de privacidad</x-slot:title>
      <x-slot:meta>Qué datos tratamos, para qué y por cuánto tiempo · PDF</x-slot:meta>
      <x-slot:actions><x-hefesto::badge tone="ok" icon>Vigente</x-hefesto::badge></x-slot:actions>
    </x-hefesto::record-item>
  </x-hefesto::record-list>
  ```
- Detalle: los documentos pendientes van con la marca de la pieza 8 en `actions`. El `border-top` y el padding de 18 px del lienzo son de maqueta; basta el estilo propio de `record-item`.

### 12. FAQ en dos columnas — B

- Lienzo: `CentroDeConfianza.tpl:55-66` (`.hf-acc` sobre `<details>` nativo y `summary`, `min-height:64px`, texto de 17-19 px; `.hf-faq2` grilla de dos columnas con `gap:0 48px`, `align-items:start`) y uso en `:241`.
- Kit: `accordion` y `accordion-item` (Alpine; `items`, `multiple`, `default`). Botones con `aria-expanded` y región por panel; paneles con `x-show` y `x-cloak`, y la propia nota del componente: «sin JS solo se ve el panel `open`». Caja con borde, texto de 13.5 px, alto de cabecera de unos 49 px (relleno 15 px).
- Ajustes mínimos:
  - (a) prop `columns="2"` (grilla de dos columnas desde cierto ancho, `align-items:start`, un acordeón por columna para que abrir un ítem no empuje al vecino), sin romper el `x-data` único.
  - (b) variante `variant="plain"` (sin caja, filetes, tipografía grande) para la landing.
  - (c) Evaluar basarlo en `<details name>` nativo para la capa Blade SEO: funciona sin JS, el contenido es visible para quien no ejecuta scripts, y `name` da el modo exclusivo. Es el cambio de mayor tamaño (M); si no se hace, el FAQ de una página pública queda oculto sin JS.
- Alto táctil: pasa a `max(44px, …)` con el token (`plan-kit-tacto-44.md` lo dejó fuera).

## Piezas fuera de las 12 (anotadas para no perderlas)

- `.hf-ilist` (lista con viñeta de icono, `forms.css:42-45`): C chica, `x-hefesto::icon-list`; S.
- `.hf-passkey` (`app.css:41-48`, aviso para registrar llave): sería una variante de `alert` o `card`; la sesión misma lo marca como faltante.
- `.hf-stage`, `.hf-dialog*`, `.hf-focusnote`, `.hf-state` (`forms.css:9-11`, `46-57`): solo maqueta del lienzo; no portar.
- Colisión de nombre: `forms.css:8` define `.hf-row` (flex envolvente) y `kit.css:136-140` / `data-table.blade.php:331` usan `.hf-row--danger|warn|ok|info|neutral` como modificadores de la fila de tabla. No chocan hoy (la `tr` solo lleva el modificador) pero la base BEM significa otra cosa. Renombrar la utilidad a `.hf-cluster`.
- `.hf-pass` (`forms.css:27-28`, campo más botón): ya lo cubre `input-password`.

## Revisión de `gen/forms.css`: tokens y literales

- **Colores literales: ninguno.** No hay `#hex`, `rgb()` ni `hsl()` en `forms.css`. Hay un `color-mix(in srgb, var(--hf-bg) 55%, var(--hf-surface-3))` (`:47`), que solo lee tokens y es válido.
- **Tokens inventados (que no existen en `resources/css/hefesto-ui.css`): uno.**
  - `--hf-accent-fg` en `forms.css:33` (`.hf-choice:has(input:checked)`) y `:35` (`accent-color`). El kit solo define `--hf-accent`, `--hf-accent-strong` y `--hf-accent-soft` (`hefesto-ui.css:91-93,191-193`).
  - Lo define la hoja `kit.css` del lienzo (línea 13 y 30) como el acento apto para texto (en claro `#6e3827`, en oscuro `var(--hf-accent)`).
- **Resto de `var(--hf-*)` de `forms.css`:** todos existen en el kit (`bg, surface, surface-2, surface-3, text, muted, border, border-2, field-border, danger-fg, danger-bg, danger-border, radius, radius-sm, radius-lg, overlay-border, shadow-lg, dur, ease, font-mono`).
- **Token que existe y no se usó:** `forms.css:26` pinta el error con `--hf-danger-fg`; el kit tiene `--hf-field-border-error`, que es el que lee `input.blade.php`. Corregir para igualar.
- **Fuera de `forms.css`, mismas hojas del lienzo:**
  - `--hf-accent-fg`: `app.css:21,57,64,67`, `CentroDeConfianza.tpl:26,30,46,62`, `ArcopAutoservicio.tpl:21`.
  - `--hf-accent-display`: no existe en el kit.
  - `--hf-wordmark` (valores `#242820`, `#e2e2d6`, `#cbcdc3` en `kit.css`): no existe en el kit.
  - `--hf-row-stripe`: no existe en el kit; propiedad local que declaran `.hf-row--*` en `kit.css:136-140`. El kit pinta la franja con `box-shadow` directo en `data-table.blade.php:331-333`.
  - `--hf-kpi-accent`: propiedad local con respaldo (`app.css:36-40`), aceptable como patrón de componente.
- **Propuesta de tokens:** `--hf-accent-fg` y `--hf-accent-display` entran en `kit-tokens-base` como alias semánticos de `--hf-accent` (capa semántica de la spec §«Propuestas», decisión 6) con un valor propio por tema solo donde el contraste lo exija; `--hf-wordmark` es de marca y va en la entidad, no en el kit. Los 44 px usan un token de densidad (`--hf-target-min`), no una constante.

## Tabla resumen

| Pieza | Clase | Acción | Esfuerzo |
|---|---|---|---|
| 1 Campo con ayuda, contador y error | B | Alto 44 y tamaños por densidad; `textarea` ya tiene contador | S |
| 2 Radio y casilla de 44 px | B | `min-height` por token y variante `card` | S |
| 3 Datos de solo lectura | B | `variant="boxed"` en `description-list` | S |
| 4 Badge con icono | B | Prop `icon` (con el `Icon` de la primera ola) | S |
| 5 Modal | A (uso) / B | Usar `alertdialog`; extraer `confirm-word` e icono de cabecera | M |
| 6 Fila de ajustes | C | `setting-row` y `setting-list` | S |
| 7 Códigos de respaldo | C | `backup-codes` con copia, descarga y pruebas de seguridad | M |
| 8 DATO PENDIENTE | B | `badge variant="pending"` y comprobación de build | S |
| 9 Índice de página | C | `page-index` (nav, solo anclas) | S |
| 10 Grilla de características | C | `feature-grid` y `feature` | S |
| 11 Lista de documentos | A | `record-list` y `record-item` con `actions` | S |
| 12 FAQ en dos columnas | B | `columns`, `variant="plain"`, evaluar `<details>` nativo | M |

## Qué construir primero (ajustes B antes que piezas C)

1. Tokens `--hf-accent-fg`, `--hf-accent-display` y `--hf-target-min` en `kit-tokens-base` (sin ellos, los ajustes de abajo no tienen de dónde leer).
2. Badge: prop `icon` y `variant="pending"` (piezas 4 y 8), dentro del carril «Básicos» de la primera ola.
3. `radio-group`, `checkbox-group`, `checkbox` y `input`: 44 px por token (piezas 1 y 2); coordinar con `plan-kit-tacto-44.md`, que los dejó fuera.
4. `description-list` `variant="boxed"` (pieza 3).
5. `accordion`: `columns`, `variant="plain"` y decisión sobre `<details>` (pieza 12).
6. Documentar la pieza 11 con `record-list` (solo ejemplo en README, sin código) y quitar `.hf-doc` del lienzo.
7. Modal: `confirm-word` e icono de cabecera (pieza 5); la migración a `<dialog>` queda como decisión de César dentro de `diagnostico-modales-y-contraste.md` §D.
8. Piezas C pequeñas, en un lote: `setting-row`, `feature-grid`, `page-index`, `icon-list` (S cada una).
9. `backup-codes` (pieza 7), al final por pedir pruebas de seguridad y de anuncio al lector.

Pendiente de verificar (no se ejecutó nada): que las piezas B no rompan las pruebas de paridad por snapshot del kit, y la medida real de alturas (los 40 px del input salen de relleno más línea, no de un banco).
