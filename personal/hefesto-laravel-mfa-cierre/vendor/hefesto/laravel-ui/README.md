# hefesto/laravel-ui

Sistema de diseño y componentes Blade de **Hefesto** para Laravel 13: tokens de color con
temas claro y oscuro, 90 componentes anónimos `<x-hefesto::*>` (paneles de datos, formularios,
navegación, armazones de página, diálogos accesibles), un tema para Filament 5 y el panel de
solicitudes ARCOP (Ley 21.719) sobre `hefesto/laravel-shared`.

El objetivo de accesibilidad es **WCAG 2.2 AA** en los dos temas: la suite mide contraste,
foco visible, área táctil, movimiento reducido y estructura de cada componente.

## Requisitos

- PHP 8.4+, Laravel 13.
- `hefesto/laravel-shared` ^0.2 (dependencia de ejecución: la usa el panel ARCOP).
  La v0.2 es la que declara `BuscaTitulares::comoSeBusca()`, el método que el
  formulario de solicitudes de privacidad muestra como ayuda del selector: con
  la v0.1 el formulario revienta en runtime con «Call to undefined method».
- Tailwind CSS v4 si el sistema compila el CSS del paquete (usa `@theme`, `@custom-variant`,
  `@source`). La hoja de tokens es CSS plano y también funciona sin Tailwind.
- Alpine 3 (el que trae Livewire) para los componentes interactivos.
- Filament 5 solo si se usa el plugin `HefestoPanel` o el panel ARCOP.

## Instalación

El paquete y `hefesto/laravel-shared` son privados. En el `composer.json` del sistema:

```json
"repositories": {
    "hefesto-ui": { "type": "vcs", "url": "https://github.com/buguenocesar92/hefesto-laravel-ui.git" },
    "hefesto-shared": { "type": "vcs", "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git" }
}
```

```bash
composer require hefesto/laravel-ui:^0.1
```

El token de GitHub va en `auth.json` o en `COMPOSER_AUTH`, nunca en el repositorio.

Para desarrollar el paquete en local, los dos repos van lado a lado
(`~/Dev/hefesto-laravel-ui` y `~/Dev/hefesto-laravel-shared`): el `composer.json` de este repo
declara `hefesto-laravel-shared` como repositorio `vcs` (GitHub privado). Para enlazar la copia
local sin commitear nada: `composer config repositories.local-shared path ../hefesto-laravel-shared`
(revertir con `git checkout composer.json`).

### CSS

En `resources/css/app.css`:

```css
@import "tailwindcss";
@import "../../vendor/hefesto/laravel-ui/resources/css/hefesto-ui.css";
@source "../../vendor/hefesto/laravel-ui/resources/views/**/*.blade.php";
```

Para personalizar los tokens por proyecto, publica la hoja y edítala:

```bash
php artisan vendor:publish --tag=hefesto-ui-css   # → resources/css/vendor/hefesto-ui.css
```

### Marca

Nombre, logo, enlace al sitio principal y texto del pie salen de `config/hefesto-ui.php`. Se
publica o se define por entorno:

```bash
php artisan vendor:publish --tag=hefesto-ui-config
```

| Clave | Variable de entorno | Por omisión |
|---|---|---|
| `brand.name` | `HEFESTO_UI_BRAND_NAME` | `APP_NAME`, o «Hefesto» |
| `brand.logo` | `HEFESTO_UI_BRAND_LOGO` | `null` → marca neutra (yunque) |
| `brand.logo_alt` | `HEFESTO_UI_BRAND_LOGO_ALT` | «Logo de {name}» |
| `brand.home_url` | `HEFESTO_UI_BRAND_HOME_URL` | `/` |
| `brand.home_label` | `HEFESTO_UI_BRAND_HOME_LABEL` | «Ir al sitio principal» |
| `brand.footer_text` | `HEFESTO_UI_BRAND_FOOTER_TEXT` | `null` (no se imprime) |
| `brand.contact.{address,phone,email}` | `HEFESTO_UI_BRAND_{ADDRESS,PHONE,EMAIL}` | `null` (no se imprime) |

Los **colores** de marca no van en la configuración: son los tokens `--hf-brand-primary`,
`--hf-brand-dark`, `--hf-brand-accent`, `--hf-brand-ember` y `--hf-brand-gold`, y se redefinen
en la hoja del sistema. La paleta neutra que trae el paquete es acero, brasa y oro.

### Filament

```php
use Hefesto\Ui\Filament\HefestoPanel;

->plugin(HefestoPanel::make()->departamento('Operaciones'))
```

```bash
php artisan vendor:publish --tag=hefesto-ui-filament --force
```

El plugin inyecta el tema (`public/vendor/hefesto-ui/filament.css`), la franja de marca, el pie
de la barra lateral con el logo y el nombre configurados, y el primario acero. `conColores(false)`
deja la paleta de Filament en paz.

### Al actualizar el paquete en un sistema

Subir la versión **no republica nada**: el tema de Filament y sus scripts son copias en
`public/vendor/hefesto-ui/` y ahí se quedan hasta volver a publicarlos.

```bash
composer update hefesto/laravel-ui
php artisan vendor:publish --tag=hefesto-ui-filament --force
npm run build   # si el sistema compila el CSS del paquete
```

Para saber si un sistema quedó atrás:

```bash
diff public/vendor/hefesto-ui/filament.css vendor/hefesto/laravel-ui/resources/css/hefesto-ui-filament.css
```

## Temas

Dos presets de arranque: `light` (institucional sereno, teal, DM Sans) y `dark` (terminal de
datos, ámbar). El tema oscuro se activa con **cualquiera** de estos mecanismos:

| Mecanismo | Para qué |
|-----------|----------|
| `<html class="dark">` | Filament y la estrategia de clase de Tailwind |
| `<html data-hf-theme="dark">` | Atributo propio: congela un tema fijo |
| `<html data-theme="dark">` | Convención de otras UI / PWA-SPA |
| `@media (prefers-color-scheme: dark)` | PWA/SPA que sigue el sistema operativo |

Jerarquía: claro por omisión → oscuro por preferencia del sistema operativo → activadores de
clase/atributo → `data-hf-theme` explícito. Dentro de un panel Filament no se pone
`data-hf-theme`: los componentes siguen el `.dark` del panel.

Toda regla que fije `color` en `hefesto-ui-filament.css` necesita su contraparte `.dark` (las
reglas llevan `!important` y ganarían también en oscuro); la suite lo exige.

## Uso

```blade
<x-hefesto::app-shell system="Rentas" subtitle="Organización Demo" status="online">
    <div style="display:flex;gap:12px;flex-wrap:wrap;margin-bottom:18px;">
        <x-hefesto::kpi :value="$total" label="Resultado del filtro" />
        <x-hefesto::kpi :value="$morosos" label="Morosas" tone="danger" />
    </div>

    <x-hefesto::data-table :columns="['Razón social', 'RUT', 'Estado']">
        @foreach ($filas as $fila)
            <tr data-hf-row>
                <td>{{ $fila['razon_social'] }}</td>
                <td class="hf-num">{{ $fila['rut'] }}</td>
                <td><x-hefesto::badge :tone="$fila['morosa'] ? 'danger' : 'ok'">{{ $fila['morosa'] ? 'Morosa' : 'Al día' }}</x-hefesto::badge></td>
            </tr>
        @endforeach
    </x-hefesto::data-table>
</x-hefesto::app-shell>
```

## Componentes

| Componente | Props principales |
|-----------|-------------------|
| `<x-hefesto::app-shell>` | `theme` (light/dark), `system`, `subtitle`, `status`, `title`, `maxWidth` |
| `<x-hefesto::topbar>` | `system`, `subtitle`, `status` (online/degraded/offline), `logo` (slot) |
| `<x-hefesto::page-header>` | `title`, `subtitle`, `eyebrow`; slot `actions` |
| `<x-hefesto::stat>` | `value`, `label`, `tone`, `delta`, `deltaDir` (up/down), `spark` (array→sparkline), `hint` |
| `<x-hefesto::kpi>` | `value`, `label`, `tone` (neutral/ok/warn/danger/info), `hint` |
| `<x-hefesto::badge>` | `tone`, `dot` |
| `<x-hefesto::alert>` | `tone` (ok/warn/danger/info), `title`, `icon` (slot HTML) |
| `<x-hefesto::card>` | `title`, `subtitle`, `flush`; slot `actions` |
| `<x-hefesto::button>` | `variant` (primary/ghost/subtle/danger), `size` (sm/md/lg), `href`, `icon`, `type` |
| `<x-hefesto::segmented>` | `name`, `options` (array), `value`, `label` — radios reales sin JS; o slot |
| `<x-hefesto::filter-bar>` | `action`, `method`; slots `submitLabel`, `actions` |
| `<x-hefesto::field>` | `label`; el control (input/select) va en el slot |
| `<x-hefesto::data-table>` | `columns`, `empty`, `caption`, `label`, `stickyHeader`, `stickyColumn`, `maxHeight`, `density`; el slot son los `<tr data-hf-row>` |
| `<x-hefesto::pagination>` | `current`, `total`, `url` (closure fn(\$p)), `info`, `paginator` (LengthAwarePaginator) |

### Interactivos (requieren Alpine 3)

| Componente | Props principales |
|-----------|-------------------|
| `<x-hefesto::dropdown>` | `align` (start/end), `width`, `label`; ítems `<x-hefesto::dropdown-item>`. La ranura `trigger` es el **contenido** del botón, no el botón: si le pasas un `<button>` o un `<a>` propio, el componente no lo envuelve y le estampa el ARIA encima |
| `<x-hefesto::dropdown-item>` | `href`, `icon`, `tone` (default/danger) |
| `<x-hefesto::modal>` | `title`, `maxWidth`; slots `trigger`, `footer` |
| `<x-hefesto::tabs>` | `tabs` (array de labels), `default`, `id`, `label`, `activation` (auto\|manual); paneles `<x-hefesto::tab-panel :index>` |
| `<x-hefesto::tab-panel>` | `index` — panel de `<x-hefesto::tabs>`; se enlaza solo con su pestaña |
| `<x-hefesto::skip-link>` | `target` (por defecto `#hf-contenido`) — va de primero en el `<body>`; los tres armazones ya lo traen |
| `<x-hefesto::sortable-table>` | `columns`, `rows`, `empty`, `searchable`, `caption`, `selectable`, `rowKey`, `selectionScope`, `selectionTotal`, `selectionName` — orden por teclado con formato chileno, `aria-sort` y selección en lote |
| `<x-hefesto::file-dropzone>` | `name`, `accept`, `label`, `hint`, `multiple`, `maxMb` — arrastrar y soltar con quitar y validación |
| `<x-hefesto::toast-host>` | `position`; colocar UNA vez. Disparar: `$dispatch('hf-toast', {tone, title, message})` |

```blade
{{-- Modal --}}
<x-hefesto::modal title="Dar de baja la patente">
    <x-slot:trigger><x-hefesto::button variant="danger">Dar de baja</x-hefesto::button></x-slot:trigger>
    Se marcará <b>{{ $patente->razon_social }}</b> como cesada.
    <x-slot:footer>
        <x-hefesto::button variant="ghost" x-on:click="open=false">Cancelar</x-hefesto::button>
        <x-hefesto::button x-on:click="open=false; $dispatch('hf-toast',{tone:'ok',message:'Patente dada de baja'})">Confirmar</x-hefesto::button>
    </x-slot:footer>
</x-hefesto::modal>

{{-- Toast: colocar el host una vez, disparar desde cualquier parte --}}
<x-hefesto::toast-host />
<button x-on:click="$dispatch('hf-toast',{tone:'ok',title:'Guardado',message:'Cambios guardados.'})">Guardar</button>
```

### Formularios, navegación y plantillas de página

| Componente | Props principales |
|-----------|-------------------|
| `<x-hefesto::input>` | `label`, `name`, `type`, `error`, `hint`, `icon`, `required` |
| `<x-hefesto::select>` | `label`, `name`, `options`, `selected`, `placeholder`, `error` |
| `<x-hefesto::switch>` | `label`, `name`, `checked`, `description` (Alpine) |
| `<x-hefesto::textarea>` | `label`, `name`, `error`, `hint`, `required`, `rows`, `maxlength` — contador en texto |
| `<x-hefesto::checkbox>` | `label`, `name`, `checked`, `description`, `error`, `required`, `value` — nunca premarcada |
| `<x-hefesto::checkbox-group>` | `name` y `legend` (obligatorias), `options`, `selected`, `hint`, `error`, `required` — fieldset con legend; el error del grupo se dice una vez, no una por casilla |
| `<x-hefesto::rut-input>` | props de `input` — formatea 12.345.678-9 y valida el dígito verificador |
| `<x-hefesto::date-input>` | props de `input`, más `min`/`max` — control nativo, ayuda en dd-mm-aaaa |
| `<x-hefesto::error-summary>` | `errors` — resumen tras un envío fallido; recibe el foco y enlaza cada campo |
| `<x-hefesto::announcer>` | — región viva compartida; va una vez por página, en el armazón |
| `<x-hefesto::table-header>` | `title`, `level`, `total`, `filtered`, `unit`, `countLabel`; ranuras `search`, `filters`, `actions` |
| `<x-hefesto::diff-campos>` | `changes`, `caption`, `empty`, `nilLabel` y los cuatro encabezados — tabla antes/después por campo; el estado se lee en texto, no en el color |
| `<x-hefesto::sidebar>` | `width`; slot con `<x-hefesto::nav-section>` + `<x-hefesto::nav-item>` (colapsa en móvil) |
| `<x-hefesto::nav-item>` | `href`, `icon`, `active`, `badge` |
| `<x-hefesto::nav-section>` | `title` |
| `<x-hefesto::nav-menu>` | `items` (obligatoria), `actual`, `label` — pinta el menú desde un árbol. El anfitrión pasa el árbol **ya filtrado** y el permiso **ya evaluado**: el paquete no consulta `Gate` ni `request()` |
| `<x-hefesto::nav-grupo>` | `titulo` (obligatoria), `abierto`, `icono` — sección plegable con `aria-expanded` real; el plegado va `inert` |
| `<x-hefesto::breadcrumb>` | `items` (array de `['label','url'?]`) |
| `<x-hefesto::tooltip>` | `text`, `placement`, `describe`/`as` (Alpine) — la burbuja va `aria-hidden` por defecto: el nombre del botón va en su `aria-label`, no acá |
| `<x-hefesto::popover>` | `id`, `label`, `align`, `width`, `closeLabel`; ranuras `trigger` y contenido — panel flotante sobre el atributo nativo `popover`; el slot admite un `<form method="get">` entero |
| `<x-hefesto::avatar>` | `name` (iniciales), `src`, `size`, `tone` |
| `<x-hefesto::progress>` | `value`, `max`, `tone`, `label`, `showValue` |
| `<x-hefesto::skeleton>` | `width`, `height`, `rounded` (shimmer) |
| `<x-hefesto::empty-state>` | `title`, `description`, `icon`; slot `actions` |
| `<x-hefesto::timeline>` | `items` — claves `title`, `time`, `description`, `tone`, `toneLabel`, `actor`, `current`, `datetime`, `detail`; hito auditable, sin Alpine |
| `<x-hefesto::command-palette>` | `items`, `placeholder`, `hotkey` — ⌘K/Ctrl+K (Alpine) |
| `<x-hefesto::combobox>` | `name` (obligatoria), `options`, `value`, `selectedLabel`, `search`, `model`, `searchModel`, `hint`, `error` — buscar y elegir en una lista larga; el valor vive en un input oculto, no en Alpine |
| `<x-hefesto::auth-shell>` | `theme`, `title`, `system`, `subtitle`, `logo`; slots `aside`, `head` — layout login/registro |
| `<x-hefesto::dashboard-shell>` | `theme`, `system`, `subtitle`, `status`, `user`; slots `sidebar`, `topbar` — layout de panel |
| `<x-hefesto::error-page>` | `code`, `title`, `message`, `home`, `theme` — 403/404/500/503 |
| `<x-hefesto::hoja>` | `organization` (por omisión, el nombre de la marca), `unit`, `type`, `folio`, `date`, `verification`, `crest`, `printable`, `level`; ranuras `emisor`, `titular`, `firma`, `actions` y cuerpo libre — la hoja carta que sale por impresora |

| `<x-hefesto::stat>` | `value`, `label`, `tone` (neutral/ok/warn/danger/info), `delta`, `deltaDir` (up/down), `spark` (array→sparkline), `hint`, `id` — cifra atada a su rótulo con `role="group"` + `aria-labelledby`; `deltaDir` pone «subió»/«bajó» en texto oculto delante del delta y la flecha de 12 px (sin `deltaDir` el delta es neutro, sin sentido inventado). El rótulo recibe `{id}-rotulo`; sin `id` se deriva `hf-stat-{slug del rótulo}-rotulo`, así que dos stats con el mismo rótulo en una página necesitan `id` propio o repiten id. No emite región viva: si la cifra se refresca por polling, el anuncio es contrato del host |
| `<x-hefesto::alert>` | `tone` (ok/warn/danger/info), `title`, `icon` (nombre del catálogo: ok/warn/danger/info; un SVG propio va en `<x-slot:icon>`, que es marcado del desarrollador y jamás datos del vecino), `role` (sin valor por defecto: el recuadro es contenido; el consumidor pone `status` o `alert` solo cuando el mensaje de verdad se anuncia) — recuadro de aviso fijo con glifo propio por tono, cuerpo a 4,5:1 en las cuatro paletas |
| `<x-hefesto::calendar>` | `name`, `min`, `value` (cadena `Y-m-d` o `DateTimeInterface`; lo inválido se descarta entero) — calendario de mes en Alpine: elige un día, escribe la fecha ISO en un campo oculto y se entrelaza con `wire:model`/`x-model` en las dos direcciones (`x-modelable`); los días previos a `min` llevan `aria-disabled` y tachado, cada día su fecha larga en `aria-label` y el título del mes es `aria-live` |
| `<x-hefesto::command-palette>` | `items`, `placeholder`, `hotkey` — ⌘K/Ctrl+K (Alpine core + focus). Sin `trigger` pinta su propio botón con el atajo rotulado desde `hotkey` en `<kbd class="hf-kbd">` (Ctrl o ⌘ según la plataforma; el lector oye «Control K» / «Comando K») |
| `<x-hefesto::modal>` | `title`, `maxWidth`, `role` (`dialog` \| `alertdialog`), `dismissable` (por defecto `true`; en `false` no hay × ni cierre al clic en el fondo: se elige entre la acción y Cancelar), `describedby` (id propio; un `alertdialog` sin él apunta al cuerpo), `initialFocus` (`cancelar` pone un botón Cancelar propio, primero en el pie, y lo enfoca; o un selector CSS dentro del diálogo), `cancelLabel`; slots `trigger`, `footer`. Escape siempre cancela y solo cierra el diálogo que tiene el foco (un consumidor puede retenerlo con `@keydown.escape.stop` en su campo). Servidor-primero: con un `id` propio se abre y cierra por evento de navegador —`$this->dispatch('hf-modal-open', id: 'anular-4821')` / `hf-modal-close`—, sin depender de Livewire. **Dentro de un panel Filament no va este componente: una acción destructiva se confirma con `->requiresConfirmation()` y su `schema` (motivo obligatorio incluido), que es donde viven las acciones de los nueve sistemas.** |
| `<x-hefesto::spinner>` | `size` — el dibujo de una carga, decorativo (`aria-hidden`, SVG en línea por la CSP estricta, gira solo sin movimiento reducido); solo no cumple nada: va dentro de `busy-region` o en un botón con `wire:loading` |
| `<x-hefesto::busy-region>` | `target`, `loading`, `status`, `delay`, `busy`; ranura `status` — región `role="status"` persistente y vacía más `aria-busy` sobre el contenido que Livewire reemplaza; anuncia el RESULTADO ya redactado por el anfitrión, nunca el proceso; retardo nativo `.delay.long` (300 ms), cero Alpine; `busy` va atado al dato (`:busy="$total === null"`), nunca fijo; fuera de los paneles Filament (`x-filament::loading-section` ya lo resuelve) |
| `<x-hefesto::selector-tema>` | `action` (obligatoria: ruta POST del anfitrión con CSRF y throttle que guarda la cookie), `value` (sistema/claro/oscuro, o light/dark/null), `name`, `label`, `hint`, `submitLabel`, `enabled` — selector de tema sistema/claro/oscuro sobre `segmented`, persistido en una cookie que lee el anfitrión y pasa como `theme` al armazón (nunca localStorage); con Alpine aplica al instante y guarda por fetch, sin JS es un POST con botón Guardar. Desactivable por sistema con `:enabled="false"` (discapacidad, tema fijo). **Prohibido dentro de paneles Filament**: el panel ya trae su conmutador con persistencia propia y serían dos verdades que se pisan al recargar |
| `<x-hefesto::sesion-guardia>` | `expiraEn` (obligatoria, ISO absoluto del servidor), `renovarUrl`, `salirUrl`, `ingresarUrl`, `avisarA` (s, 300), `dialogoA` (s, 60), `duracion` (SESSION_LIFETIME en s), `ahora`, `id` — avisa antes de que caduque la sesión, prorroga solo con un clic (POST con `@csrf` a `renovarUrl`) y en T=0 tapa la pantalla con un velo opaco. **Sin `renovarUrl` solo avisa y bloquea, no prorroga.** Alpine + plugin Focus |
| `<x-hefesto::toast-host>` | `position` (bottom-right / bottom-left / top-right / top-left); colocar UNA vez, y solo en vistas públicas Blade: **dentro de un panel Filament no se usa, ahí manda `Notification::make()`** (dos pilas de avisos en la misma esquina son peor accesibilidad que una). Disparar: `$dispatch('hf-toast', {tone, title, message, duration})`. `danger` y `warn` no se autocierran nunca; `ok` e `info` viven entre 5 y 20 s, con pausa al puntero y mientras contengan el foco (WCAG 2.2.1); `duration: 0` significa «no autocerrar» y una `duration` por debajo de 5 s se sube al piso |
| `<x-hefesto::data-table>` | `columns`, `empty`, `caption`, `label`, `stickyHeader`, `stickyColumn`, `maxHeight`, `density`, `densidad` (`comoda` por defecto o `compacta`) — el slot son los `<tr data-hf-row>`; la fila compacta también se hereda de `<html data-hf-densidad="compacta">`, y `densidad` se pasa con un valor literal de la vista: una grafía inválida revienta, así que el valor del usuario va por el atributo del `<html>`, nunca enchufado a la prop |
| `<x-hefesto::breadcrumb>` | `items` (arreglo de `['label','url'?]`; también texto suelto, `Collection` o `Arrayable` por miga) — pinta la ruta como `nav` > `ol[role=list]` > `li`: la última miga nunca es enlace aunque traiga `url` y es la que lleva `aria-current="page"`, el enlace va subrayado y no solo coloreado (1.4.1), las migas sin etiqueta se descartan y si no queda ninguna no se emite el landmark, y en papel la ruta no se imprime. Se compone dentro del slot `migas` de `<x-hefesto::page-header>` |
| `<x-hefesto::tabs-ruta>` | `items` (solapas ya resueltas: `etiqueta`, `href`, `clave?`, `activo?`, `badge?`, `badgeLabel?`, `ver?`, `navegar?`), `actual`, `label`, `navegar` — solapas que SON navegación: `<nav>` con nombre + `<ul role="list">` + `<a href>` reales + un solo `aria-current="page"`. La regla en una línea: **¿al elegir cambia la URL? entonces `tabs-ruta`**; si no cambia, es `<x-hefesto::tabs>` (con URL, ARIA prohíbe `role="tablist"`). Sin flechas, sin roving tabindex, sin Alpine. El anfitrión resuelve: el paquete no consulta `request()`, `Auth`, `Gate` ni `route()`, y `ver` es filtro cosmético |
| `<x-hefesto::description-list>` + `<x-hefesto::description-item>` | lista: `label` (nombre accesible, opcional), `stacked` (fuerza una columna); par: `label` (obligatoria), `mono` (`.hf-num` para RUT, folios y montos), `empty` (texto del dato ausente) — la ficha como pares dato-valor con semántica real `<dl>/<dt>/<dd>`: dos columnas en escritorio y una en el teléfono (o con `stacked`, para el drawer angosto), el valor por slot (admite badge, enlace o botón), `.hf-num` declarada por el propio componente y `@media print` que no parte el par entre dos hojas |
| `<x-hefesto::record-list>` | `label`; dentro van `<x-hefesto::record-item>` (`href`, `tone`, `toneLabel`, `folio`, `folioLabel`, `navegar`; ranuras `title`, `meta`, `actions` y cuerpo libre) — los mismos registros como lista de fichas cuando la tabla no cabe: `role="list"`, banda de estado con su palabra, folio en `.hf-num`, objetivo táctil de 44 px; sin Alpine |
| `<x-hefesto::input-password>` | props de `input`, más `autocomplete` (solo `current-password` o `new-password`; cualquier otro valor revienta al renderizar), `showLabel`, `hideLabel` — envuelve `input` y le agrega el alternador Mostrar/Ocultar con `aria-pressed` y nombre accesible que cambia; nace oculta, se vuelve a ocultar al enviar el formulario y al salir el foco, y no recuerda el estado |
| `<x-hefesto::pantalla-resultado>` | `title`, `message`, `folio`, `folioLabel`, `copyLabel`, `tone` (`ok`/`warn`/`danger`/`info`), `printHref`, `printLabel`, `exitHref`, `exitLabel`, `autofocus`; ranura de prosa — el cierre de un trámite: foco al `<h1>`, folio copiable con confirmación EN TEXTO (portapapeles → `execCommand` → selección) y un solo camino de salida, que es lo último enfocable. Sin `print-href` no hay botón de imprimir y sin `exit-href` no hay salida. `autofocus="false"` cuando la pantalla es una tarjeta dentro de otra página |
| `<x-hefesto::pantalla-bloqueo>` | `nombre` (obligatoria), `cargo`, `avatar`, `modo` (`capa` \| `pagina`), `abierto`, `inactividad` (s, 0 = apagado), `accion`, `campo`, `etiqueta`, `error`, `titulo`, `mensaje`, `entrar`, `otroUrl`, `otroRotulo`, `otroMetodo` (`post` \| `get`), `autofoco`, `id` — bloquea la sesión SIN cerrarla: velo OPACO, quién está conectado y un solo campo de contraseña para volver, con salida a «entrar como otro usuario». **Escape NO cierra** (el manejador existe igual, en el diálogo, y la región viva lo explica). En `capa` es un diálogo modal teleportado con `x-trap.inert` (Alpine + plugin Focus) que se bloquea solo por inactividad o por evento de navegador (`hf-bloqueo-abrir`/`hf-bloqueo-cerrar`, con `detail.id` opcional); en `pagina` es la misma tarjeta con `<h1>`, sin Alpine y sin velo, para meter dentro de `auth-shell`. El desbloqueo es un POST con `@csrf` que funciona sin JavaScript, y la salida también lo es (con `otro-metodo="get"` pasa a enlace). **No emite «Recordarme» ni ningún `name="remember"`: la contraseña la valida el anfitrión contra el usuario de la sesión en curso, con throttle, nunca por cookie.** Conviviendo con `sesion-guardia` en la misma pantalla cede el frente —pintura y árbol de accesibilidad— a la capa que tiene el foco. Bloquear en el navegador protege de la mirada del público, no de quien tiene el teclado: para datos que no pueden quedar ni en el DOM, cerrar sesión |
| `<x-hefesto::pii>` | `label` (obligatoria), `masked`, `name`, `revealed`, `showLabel`, `hideLabel`, `pendingLabel`; el valor va por slot (admite badge, enlace `tel:`, botón de copiar) — el dato personal se sirve ENMASCARADO y solo se abre con un gesto; al revelarlo dispara el evento DOM `hf-pii-revelado` (burbujea; `detail`: `campo`, `etiqueta`, `id`, `diferido`) para que el anfitrión lo lleve a SU bitácora: el paquete ofrece el gesto, el host prueba el cumplimiento (acá no hay Livewire, Eloquent ni auth con que registrar nada). Sin slot queda en **modo diferido** —el valor no viaja en el HTML, que es la única minimización real de la Ley 21.719— y el host responde al evento devolviendo la vista con el valor y `revealed`. Nace tapado también sin JavaScript (el valor lleva `display:none` en línea y el control `x-cloak`); Escape lo vuelve a tapar sin cerrar el drawer que lo contiene; al imprimir, el control desaparece y sale lo que esté en pantalla |
| `<x-hefesto::formulario-tramite>` | `title`, `subtitle`, `action`, `method`, `requisitos`, `errors`, `submit-label`, `cancel-href` — el trámite de mesón: resumen de errores arriba con foco, columna lateral de requisitos que se refresca sola, y CSRF y `enctype` emitidos solos |
| `<x-hefesto::formulario-seccion>` | `legend`, `description`, `columns` — un grupo de campos: `<fieldset>`/`<legend>` (o `<div>` si no hay rótulo) y rejilla de dos columnas que colapsa a una en el teléfono |
| `<x-hefesto::ajustes-cuenta>` | `id`, `label`, `default`, `perfilLabel`/`seguridadLabel`/`preferenciasLabel`/`peligroLabel`, `sessions` (array ya redactado: `id`/`device`/`detail`/`current`), `sessionsAction`, `sessionsTitle`, `sessionsDescription`, `sessionsEmpty`, `currentLabel`, `closeLabel`, `closeExplanation`, `dangerAction`, `dangerWord`, `dangerTitle`, `dangerDescription`, `dangerLabel`, `dangerName`, `dangerMethod` (post/put/patch/delete), `dangerHint`; ranuras `perfil`, `seguridad`, `preferencias`, `peligro` — La pantalla de «Mi cuenta» en pestañas de verdad (`<x-hefesto::tabs>`, con ←/→): las tarjetas de cada sección las pone el anfitrión, cada una con su propio guardar; el componente aporta el cierre de una sesión ajena por POST con `@csrf` y confirmación en `alertdialog`, y la zona de peligro con puerta (`aria-disabled`, nunca `disabled`). Sin JS los paneles se revelan por `<noscript>` y los dos formularios siguen alcanzables. |
| `<x-hefesto::bulk-bar>` | `for` (id de la tabla), `label`, `countSingular`, `countPlural` (`:n` = número), `clearLabel`, `emptyAnnounce`; slot = acciones — barra de acciones en lote para `data-table selectable`. Es `role=region` + `aria-live=polite`, cuenta las casillas `data-hf-pick` marcadas y expone a la ranura `loteN`, `loteIds`, `loteTexto` y `loteLimpiar()`. Escape deselecciona. Enter nunca envía una acción: emite una guarda de envío implícito, así que va ANTES de la tabla dentro del form. Solo actúa sobre lo marcado y visible, nunca «todo el filtro». **ShouldQueue, autorización y bitácora son del anfitrión: el paquete no puede garantizarlas.** Para `sortable-table` se usa su ranura `bulk`, no esta barra |
| `<x-hefesto::agenda-horas>` | `name`, `mes` (`Y-m`), `value` (día `Y-m-d`), `franjas` (`['Y-m-d' => [['inicio'=>'HH:MM','fin','estado'=>'libre\|tomada\|bloqueada','valor','detalle']]]`), `dias` (carga ya calculada), `franja`, `label`, `accion`, `operacion` (`reservar\|reagendar\|bloquear`), `error`, `mesUrl` (callable → enlaces) o `mesEvento` (bool), slot `acciones` — mes como rejilla APG (flechas, Inicio/Fin, RePág/AvPág; las flechas no salen del mes) con la carga de cada día en su nombre accesible y, al elegir un día, sus franjas como radios reales. La hora elegida es siempre del día elegido: cambiar de día la suelta. No reserva: emite `hf-agenda:accion` `{operacion, dia, franja}` y el servidor decide (doble reserva). Livewire: `wire:model` ata SOLO la hora; el día y el mes van por `x-on:hf-agenda:dia="$wire.set('dia', $event.detail.dia)"` y `mes-evento x-on:hf-agenda:mes="$wire.set('mes', $event.detail.mes)"` (mientras llega el mes la rejilla queda `aria-busy` con «Cargando junio de 2026…»; a los 15 s sin respuesta, error en texto). Sin `mesUrl` ni `mesEvento` no hay ‹ ›. **Ley 21.719:** el `detalle` de TODOS los días enviados se publica en el HTML: manda solo el mes a la vista y textos ya redactados (nunca nombre ni RUN de quien reservó). |
| `<x-hefesto::asistente>` | steps, current, title, action, method, nav-name, skippable, errors, next-attrs/prev-attrs/skip-attrs, focus-step — trámite largo por pasos en un <form> real: solo el paso actual en el DOM, Enter envía el paso (valida), el foco va al encabezado del paso nuevo también dentro de Livewire, avance con progressbar y región viva, resumen de errores con foco con y sin JS, y el stepper con estados de error y omitido |
| `<x-hefesto::plantilla-pantalla>` | `title` (obligatorio), `armazon` (dashboard/app), `system`, `system-subtitle`, `document-title`, `subtitle`, `eyebrow`, `:migas`, `aviso`, `aviso-tone`, `aviso-title`, `theme`, `status`, `user`, `:announcer`; ranuras `sidebar`, `topbar`, `head`, `actions`, `pie` — el punto de partida de toda pantalla nueva: arma dashboard-shell o app-shell con el enlace de salto, las migas sobre un único `<h1>`, la región de mensajes (el aviso del servidor se ve y se anuncia una sola vez), la región nombrada con el título, el contenido y el pie de la pantalla, y reserva el alto del topbar sticky para que el foco no quede tapado |
| `--hf-overlay-border` (token) | sin props — el borde de toda superficie que flota (popover, dropdown, modal, drawer, command-palette, toast-host, sesion-guardia, sidebar superpuesta). Llega a 3:1 sobre bg/surface/surface-2/surface-3/panel en las dos hojas y en papel; los componentes lo leen con respaldo a `--hf-border` |
| `<x-hefesto::ring>` | value, max=100, size=96, tone, label, showValue=true — anillo de avance con role=progressbar en el contenedor del arco: aria-valuenow es el porcentaje acotado, aria-valuemax vale 100 fijo y aria-valuetext dice «N %». Toma el nombre de label, o «Progreso» si no hay (gana un aria-label o aria-labelledby del consumidor). El svg y la cifra van aria-hidden, no hay región viva y el arco anima con --hf-dur-slow |
| `<x-hefesto::brand-logo>` | `size`, `src`, `alt` — el logo de `config('hefesto-ui.brand.logo')`, o una marca neutra (un yunque sobre `--hf-brand-dark`) si no hay logo; dentro de `topbar` y `auth-shell` va sobre la placa `--hf-logo-plate` |
| `<x-hefesto::brand-bar>` | `system`, `name`, `home`, `homeLabel`, `sticky` — barra de marca sobre la página, con la franja |
| `<x-hefesto::brand-footer>` | `system`, `name`, `home`, `address`, `phone`, `email`, `text`; ranura `links` — pie de marca; lo que no está configurado no se imprime |
| `<x-hefesto::brand-stripe>` | `height` — franja de tres bandas con `--hf-brand-ember`, `--hf-brand-primary` y `--hf-brand-gold`, hecha de bordes para salir también en papel |
Casi todos respetan `prefers-reduced-motion` y tienen `:focus-visible`. **Casi, no todos:**
`docs/GAP-ANALYSIS.md` lista los que no, medidos uno por uno. El indicador de foco real es un
`outline` con `var(--hf-focus)`; el anillo `--hf-ring` va encima como halo, porque dentro de
Filament la cadena de sombras se come la `box-shadow`.
Los interactivos usan **Alpine 3 core** (sin plugins): en los sistemas con Filament ya viene
incluido; en apps sin Filament, `npm i alpinejs` y `Alpine.start()`. El CSS del paquete trae
la regla `[x-cloak]` para evitar el flash inicial.

**Firma del sistema:** la morosidad no es un badge redondo suelto — una fila
`<tr data-hf-row class="hf-row--danger">` pinta una franja de estado en el borde
izquierdo (banda de libro mayor), y los RUT/cifras usan `.hf-num` (mono tabular).


## Panel ARCOP (Ley 21.719)

El ciclo de solicitudes ARCOP —recepción en el mesón y resolución fundada, con
sus plazos, su bitácora y su semáforo de vencimiento— viene como plugin de
panel, para que los sistemas del ecosistema lo hereden en vez de escribirlo cada
uno. La maquinaria legal vive en `hefesto/laravel-shared`
(`Hefesto\Shared\Privacidad`); acá vive la pantalla.

```php
use Hefesto\Ui\Filament\Privacidad\PanelArcopPlugin;

->plugin(
    PanelArcopPlugin::make()
        // Obligatorio: quién es el titular y cómo se lo busca en ESTE sistema.
        ->titulares(BuscadorDePersonas::class)
        // Opcional: por defecto usa los nombres que genera Shield para el
        // recurso (view_any_solicitud, create_solicitud) más
        // resolver_solicitud_arcop.
        ->permisos(resolver: Permisos::RESOLVER_SOLICITUD_ARCOP)
        // Cómo se llama, en el mesón de este sistema, lo que el solicitante
        // presenta para acreditar su identidad.
        ->credencial(
            etiqueta: 'RUN leído de la cédula',
            ayuda: 'El de la cédula que el solicitante tiene en la mano, no el que dicta.',
            comoSeAcredita: 'La identidad se acredita con la cédula en el mesón.',
        )
        // Qué deja de hacer este sistema cuando un bloqueo queda vigente.
        ->alcanceDelCese(CeseDeTratamiento::queCesa())
)
```

Lo que el sistema adoptante tiene que poner de su lado:

1. `PRIVACIDAD_SISTEMA` en el `.env` (aísla sus solicitudes de las de los demás
   sistemas: `privacidad_solicitudes` es una tabla compartida por el ecosistema).
2. Un modelo que implemente `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`.
3. Un buscador que implemente `Hefesto\Ui\Filament\Privacidad\Contratos\BuscaTitulares`.
4. Un `VerificadorIdentidad` enlazado en el contenedor: el panel no decide cómo
   se acredita la identidad, solo le entrega el contexto del mostrador.
5. Sus permisos, si no usa los nombres por defecto.

### Lo que este plugin NO hace, y hay que leerlo antes de montarlo

**Heredar el panel da la superficie para recibir y resolver solicitudes; no hace
que el sistema cumpla.** El candado que hace cesar de verdad un tratamiento —qué
pantalla, qué CSV, qué correo y qué job dejan de tocar a esa persona— depende del
mapeo tratamiento→finalidad de cada sistema, y este paquete no lo conoce ni lo
puede ejecutar. Lo habitual es una clase propia del sistema (por ejemplo
`App\Privacidad\CeseDeTratamiento`) que se escribe junto con el panel: sin ella el panel
promete un cese que no ocurre.

Un sistema que monte este plugin y no escriba su candado va a certificarle por
escrito a un titular un cese que no ocurre. Por eso `alcanceDelCese()` arranca sin
declarar, y mientras no se declare el aviso al funcionario dice exactamente eso:
que este sistema no declaró qué deja de hacer y que hay que confirmarlo antes de
decirle al titular que su tratamiento cesó.

## JavaScript de infraestructura

`resources/js/` trae módulos para importar desde el Vite del sistema (Echo/Reverb, Leaflet y el
mapa de personas, el observador de FilePond y el nombre accesible de los selects de Filament).
Ver `resources/js/README.md`.

## Desarrollo

```bash
composer install          # instala shared por VCS (o la copia local, ver arriba)
npm ci                    # Alpine y axe-core para los bancos de navegador y la reja a11y
composer test             # Pest
composer stan             # PHPStan nivel 8 sobre src/
composer lint             # Pint
vendor/bin/testbench serve   # vitrina en http://127.0.0.1:8000/vitrina
```

La reja de accesibilidad en navegador (`npm run a11y:vitrina`) necesita Python con Playwright:
`npm run a11y:instalar` la prepara en `.venv-a11y/`.

El contrato de diseño (tokens, jerarquía de tema, qué puede y qué no puede hacer un componente)
está en `DESIGN.md`; la guía para construir pantallas, en `SKILL.md`.

## Licencia

Software propietario. Copyright (c) 2026 César Bugueño. Todos los derechos reservados. Ver
`LICENSE`. Los avisos de terceros están en `docs/THIRD_PARTY_NOTICES.md`.
